# Cluster Readiness

Cluster Readiness is an admin-only page that checks each Kubernetes environment for the prerequisites Portainer-Run deployments depend on, and gives administrators a way to remove an environment from self-service entirely.

## What it checks

For each environment, Cluster Readiness reports on:

* **Ingress controller availability**
* **LoadBalancer provisioning**
* **Storage class configuration**
* **Node health**
* **GPU node availability**

Checks run when you click **Run checks**. Each check reports a plain-English result, so an administrator doesn't need to interpret raw cluster state to know whether an environment is actually ready for business builders to deploy onto.

## App network sandbox

An **App network sandbox** column shows, for each environment, the state of the [app network sandbox](settings.md#app-network):

* **Network policy**: whether the cluster enforces Kubernetes NetworkPolicy: **Enforced**, **DNS blocked**, **Not enforced**, **Unknown** or **Not tested**. Portainer-Run finds out by running short-lived test pods in the `portainer-run-netpol-probe` namespace; **View test log** shows what they did. No test pods run in a disabled environment. KubeSolo's built-in bridge network doesn't apply policies, so the sandbox has no effect there.
* **Egress proxy**: the state of the proxy that lets sandboxed apps reach allowed domains: **Off** (it runs only while the sandbox is on), **Ready**, **Starting**, **Outdated** or **Missing**. For an outdated or missing proxy, use **Apply again** in [Settings](settings.md#app-network).
* **Apps**: how many apps are in the sandbox, and how many are out of step with the current setting.

## Disabling an environment

Administrators can disable an environment directly from this page. Once disabled:

* It's hidden from all dropdowns and views for non-admin users.
* It's blocked from receiving new deployments for **everyone**, including admins.
* Non-admin users see a notice on [Applications](../applications.md) if environments have been hidden from them.

This is the mechanism to use if a cluster isn't ready yet (missing storage class, no ingress controller) or shouldn't be self-serve for policy reasons, rather than relying on users to know not to deploy there.

## Where this state lives

Disabled state is stored in a ConfigMap (`portainer-run-config`, in the `kube-system` namespace) and persists across Portainer-Run restarts. On startup, the server tries each connected environment in turn to find one with access to `kube-system`. The first that succeeds is used for both reads and writes of this state.

## How this interacts with MCP

MCP deploys never use an environment an admin has disabled here, so an AI coding tool deploying via [MCP](../mcp.md) sees the same restricted environment list a human user would see in the UI.
