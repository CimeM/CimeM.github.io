---
layout: post
current: post
navigation: True
title: "Practical Kubernetes Cluster Hardening"
date: 2026-12-21 10:00:00
tags: kubernetes security devops
class: post-template
subclass: 'kubernetes security'
author: martin
published: true
keywords: ["kubernetes cluster hardening", "kubernetes RBAC", "service accounts", "kubernetes API security", "Kubernetes upgrades"]
---

A cluster rarely needs more privileges when it is first deployed. The extra permissions usually appear later: a deployer that also gets pod shell access, a default service account shared by every application, or an API endpoint left reachable because "public" was the simple setup.

The default should be to start with denied and missing capabilities, then add narrowly scoped access where a workload or operator demonstrates a need.

**Index**

1. [RBAC](#1-rbac)
2. [Disable default service-account tokens](#2-disable-default-service-account-tokens)
3. [Protect the Kubernetes API](#3-protect-the-kubernetes-api)
4. [Upgrade the cluster](#4-upgrade-the-cluster)

## 1. RBAC

The deployer should be able to update a Deployment without receiving permission to read every Secret in the namespace. That is the useful distinction between a Kubernetes Role and the convenience of a wildcard rule.

```text
Identity -> binding -> Role or ClusterRole -> allowed actions
```

Prefer identity-provider groups over individual users. Binding a role to a group keeps membership changes outside Kubernetes and makes offboarding repeatable. A `RoleBinding` is namespace-scoped; a `ClusterRoleBinding` applies cluster-wide.

This Role allows deploy operations and read-only access to Pods and one named ConfigMap:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: orders-deployer
  namespace: orders-prod
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "patch", "update"]
  - apiGroups: ["apps"]
    resources: ["replicasets"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["configmaps"]
    resourceNames: ["orders-public-config"]
    verbs: ["get", "list"]
```

This RoleBinding grants it to an identity-provider group:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: orders-deployer-binding
  namespace: orders-prod
subjects:
  - kind: Group
    name: "oidc:k8s-orders-deployers"
    apiGroup: rbac.authorization.k8s.io
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: orders-deployer
```

The group name must match the claim produced by the authentication system. A `RoleBinding` can reference a `ClusterRole`, but its permissions still apply only inside the binding namespace.

`resourceNames` is best treated carefully. A `list` request is accepted only when it also uses a `metadata.name` field selector, so `kubectl get configmap orders-public-config` is the predictable form.

### Test what the identity can do

To test whether an identity can update Deployments:

```bash
kubectl auth can-i patch deployments \
  --namespace=orders-prod \
  --as=oidc:alice \
  --as-group=oidc:k8s-orders-deployers
```

For a real binding, impersonation is unnecessary: run the command as the test identity. Impersonation flags are useful for validation in a controlled environment but require permission to impersonate users and groups.

Test a denial:

```bash
kubectl auth can-i get secrets \
  --namespace=orders-prod \
  --as=oidc:alice \
  --as-group=oidc:k8s-orders-deployers
```

For a wider review, use `kubectl auth can-i --list`. It shows effective permissions, but it is not a substitute for reviewing the bindings and Roles that produced them.

### The privileges that deserve extra scrutiny

Several common rules need particular attention:

- `pods/exec` and node or kubelet proxy access provide operational reach that is close to privileged administration.
- Permission to create or update `RoleBindings` and `ClusterRoleBindings` can grant permissions to others.
- Permission to create or update `ClusterRoles` can also enable escalation if the rule grants access to sensitive resources or wildcard actions.
- `ValidatingWebhookConfiguration` and `MutatingWebhookConfiguration` changes can affect admission for the entire cluster.
- Wildcards and the `escalate` or `bind` RBAC verbs are not harmless shorthand.

Tools such as `kubectl-who-can`, `rakkess`, `rbac-tool`, KubiScan, Kubescape, and the Trivy Operator can inventory permissions and highlight risky bindings.

I would use an identity-provider group and a small set of purpose-built Roles rather than build a single "developer" role and expand it whenever someone reports a 403.

## 2. Disable default service-account tokens

Every namespace has a default ServiceAccount. When a Pod does not set `serviceAccountName`, it receives that account. The problem is not the default account itself; it is inheriting broad and accidental bindings from a shared identity.

Since Kubernetes 1.24, new projected ServiceAccount tokens are bound to their Pod and expire. This is better than an auto-created Secret containing a long-lived credential, but a projected token is still a usable API credential while its Pod can read it. Audit any remaining legacy token Secrets and remove them only after confirming that no integration relies on them.

My preference is policy, not documentation: workloads that do not call Kubernetes should not receive a mounted token by default.

Disable it on a dedicated or default ServiceAccount:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: payments-api
  namespace: payments-prod
automountServiceAccountToken: false
```

Or override it on a Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: payments-api
  namespace: payments-prod
spec:
  serviceAccountName: payments-api
  automountServiceAccountToken: false
  containers:
    - name: payments-api
      image: example/payments-api:1.0
```

The Pod setting overrides the ServiceAccount setting. Use false for workloads that neither call the Kubernetes API nor receive cloud credentials through the provider's Kubernetes identity integration. Provider-specific pod identity requirements can differ.

A Kyverno mutation policy can set the Pod field to false in namespaces where workloads do not need mounted ServiceAccount tokens:

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: disable-automount
spec:
  rules:
    - name: disable-automount
      match:
        any:
          - resources:
              kinds: ["Pod"]
      mutate:
        patchStrategicMerge:
          spec:
            automountServiceAccountToken: false
```

Do not apply this blindly to workloads that need ServiceAccount credentials. Use namespace or workload exclusions for those cases, and pair the policy with a review of Pod mounts, effective RBAC permissions, and remaining legacy Secrets:

```bash
kubectl get pods --all-namespaces \
  -o jsonpath='{range .items[*]}{.metadata.namespace}{"\t"}{.metadata.name}{"\t"}{.spec.serviceAccountName}{"\n"}{end}'

kubectl auth can-i --list \
  --as=system:serviceaccount:payments-prod:payments-api
```

For workloads that do call the API, create a dedicated ServiceAccount and bind only the verbs and resources that the workload uses.

## 3. Protect the Kubernetes API

An API endpoint should be treated as a privileged management surface, not as ordinary application infrastructure.

On a managed cluster, EKS, GKE, and AKS control API server flags and network exposure through provider settings. There is no local kube-apiserver flag file to edit. On a self-managed cluster, you configure those flags directly and are responsible for the control-plane firewall and certificates.

### Network exposure

Keep the endpoint private when operators do not need public access. If it must be public, restrict the source ranges to corporate VPN or bastion addresses. Provider-specific endpoints and firewall rules should enforce this outside the cluster.

NetworkPolicy rules restrict traffic between Pods and are not a replacement for control-plane endpoint controls. Use both:

- private endpoints or provider firewall rules for the API server;
- NetworkPolicy for workload-to-workload traffic;
- egress controls where the platform supports them.

Test reachability from a trusted network and a network that should not have access. The test should include the API endpoint itself, not only application workloads.

### Authentication

Do not use `system:masters` for humans or routine automation. The group bypasses RBAC entirely. A certificate carrying `system:masters` remains privileged even if you remove a RoleBinding or delete a user entry.

For self-managed clusters, disable anonymous authentication if no workload depends on it. Health probes and kubeadm flows can use unauthenticated `/livez`, `/readyz`, and `/healthz` endpoints, so newer Kubernetes releases also allow anonymous authentication to remain enabled while restricting which paths it serves. Make that distinction explicit in the cluster configuration rather than disabling anonymous access blindly.

Managed providers apply the same objective through their authentication and endpoint settings. Follow the provider's supported configuration instead of assuming a local API server flag is available.

### Audit and denial testing

Enable an API audit policy that records auth failures and security-sensitive resource changes. This policy is a useful starting point for a self-managed or hosted control plane:

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
  - level: Metadata
    resources:
      - group: "rbac.authorization.k8s.io"
        resources: ["roles", "rolebindings", "clusterroles", "clusterrolebindings"]
  - level: Metadata
    resources:
      - group: ""
        resources: ["secrets", "serviceaccounts"]
  - level: RequestResponse
    verbs: ["create", "update", "patch", "delete"]
    resources:
      - group: "admissionregistration.k8s.io"
        resources: ["validatingwebhookconfigurations", "mutatingwebhookconfigurations"]
  - level: Metadata
    omitStages: ["RequestReceived"]
```

Validate it with a denied request. In the API audit log, look for the source identity and a response status of `403`, for example:

```json
{
  "user": {"username": "oidc:alice"},
  "verb": "get",
  "responseStatus": {"code": 403},
  "objectRef": {"namespace": "orders-prod", "resource": "secrets"}
}
```

The example is illustrative, not the complete shape of every Kubernetes audit backend. Alert on unexpected 401 and 403 spikes, unusual impersonation, and changes to RBAC or admission resources.

## 4. Upgrade the cluster

The difficult upgrade is rarely the patch that changes one worker node. It is the first skipped minor release that makes an API, webhook, or add-on incompatibility visible in production.

Upstream Kubernetes supports the latest three minor releases, with each minor supported for roughly 14 months. Managed providers can impose earlier deadlines or different support windows, so the provider's support matrix is the authoritative schedule for a managed cluster.

My upgrade rule is simple:

- test the target minor in pre-production;
- upgrade the control plane one minor at a time;
- never skip a minor release;
- run patch upgrades promptly after compatibility checks;
- upgrade add-ons before or alongside the control plane according to vendor compatibility guidance;
- drain worker nodes in batches and keep enough capacity to recover.

Before an upgrade:

1. Back up cluster state and application data. Self-managed clusters need a tested etcd backup and restore procedure.
2. Check deprecated APIs with migration tools and API server audit logs.
3. Review and test admission webhooks against the target version.
4. Check CNI, CSI, ingress, monitoring, and policy-controller compatibility.
5. Record the current node, add-on, and control-plane versions.

Upgrade order depends on the platform. For a self-managed cluster, upgrade the control plane components according to the upstream supported sequence. For a managed cluster, follow the provider's node pool and control-plane workflow.

Afterward, verify workloads, persistent storage, DNS, ingress, admission, metrics, and audit logs. A successful kubelet upgrade is not enough to prove that the cluster's supporting components still work.
