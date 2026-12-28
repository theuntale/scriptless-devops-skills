---
name: kubernetes-ops
description: "Operate and debug workloads on Kubernetes: reading pod state and events, probes, resource requests and limits, disruption budgets, RBAC least privilege, rollouts and rollbacks, Helm and Kustomize changes, cluster upgrades. Use when a pod is Pending, crashing or not ready, or before changing a manifest or chart. Not for building images (containers-docker) or cluster provisioning."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Kubernetes operations

Checked: 2026-12. Kubernetes documentation: `kubectl diff` reference (`-k` takes a kustomization directory; exit 0 no differences, 1 differences found, above 1 an error). Probes, `kubectl debug`, `kubectl auth can-i`, PodDisruptionBudgets and the version skew policy were checked in the kubernetes.io documentation sources. Resource names are stable across versions; check feature and API versions against the docs for your cluster version.

## Purpose and boundaries
Find why a workload is unhealthy and change it safely. Out of scope: building images, choosing a cloud provider's managed service, cluster bootstrap.

## Inputs to ask for
Cluster and namespace (confirm the current context first), workload name, what changed recently, whether it is production, how changes are delivered (kubectl, Helm, Kustomize, GitOps).

## Steps
1. **Confirm where you are.** `kubectl config current-context` and `kubectl get ns`. Wrong-cluster mistakes are the classic outage: state the context in your report.
2. **Read the state (all read-only).** `kubectl get pods -n <ns> -o wide`, then `kubectl describe pod <pod> -n <ns>` (events at the bottom, last state, reason, exit code), `kubectl logs <pod> -n <ns> --previous` for a crashed container, `kubectl get events -n <ns> --sort-by=.lastTimestamp | tail -30`. If the log says a dependency refuses or cannot be reached (for example "connection refused" to a database), the fault is usually that dependency, not this pod: also read `kubectl get svc,endpointslices -n <ns>` (the older Endpoints API is deprecated since Kubernetes 1.33) and the dependency's pods before touching this workload.
3. **Map the status to a cause.** Before deleting or recreating a pod, record `lastState.terminated` (reason, exit code, finished time) from `kubectl get pod <pod> -n <ns> -o yaml`. Exit 137 means the container was killed with SIGKILL: confirm the reason field says `OOMKilled` and check node conditions before blaming the memory limit. If one replica fails, suspect its node; if every new replica fails after a rollout, suspect the shared image or config.
   - `Pending`: scheduling (requests too large, taints, no volume, node pressure): events say which.
   - `ImagePullBackOff`: wrong name or tag, registry credentials, network.
   - `CrashLoopBackOff`: application error, bad config or secret (check that the variable names the app reads match what the manifest supplies; a validating app exits at once on a missing one), failing liveness probe, out of memory (`OOMKilled`, exit 137).
   - Running but not Ready: the readiness probe fails; the pod receives no traffic, check the EndpointSlices of the service.
4. **Probes.** Liveness restarts a container, readiness gates traffic, startup protects slow starters by holding off the other two until it succeeds. A liveness probe that depends on a database or another service turns a dependency outage into a restart storm: keep liveness local to the process.
5. **Resources.** Set requests (scheduling and baseline) and memory limits on every container; be careful with CPU limits on latency-sensitive services (throttling). Compare real usage (`kubectl top pod`, if metrics are installed) before changing numbers.
6. **Availability.** Two or more replicas for anything that must stay up, a PodDisruptionBudget so node drains do not take all replicas, spread across nodes or zones where it matters.
7. **RBAC and access.** Namespaced roles with the least verbs; avoid cluster-admin for workloads and for routine use; one service account per workload; check with `kubectl auth can-i`.
8. **Change through the delivery path.** For Helm: `helm template` (core) or the `helm diff` plugin (a separate install, check it is approved) and read it before `helm upgrade`. For Kustomize: `kubectl diff -k` first. For GitOps: change the repository, not the cluster. Direct `kubectl edit` on a managed resource is reverted or causes drift.
9. **Mutating, one at a time and after the diff:** `kubectl apply`, `kubectl rollout restart`, `kubectl rollout undo`, `kubectl scale`, `kubectl delete`. During an incident prefer a rollback over forward-fixing, then investigate: `kubectl rollout undo` for a workload you apply by hand, `helm rollback` for a Helm release, and for GitOps a `git revert` of the change (a manual `rollout undo` there is reverted by the sync).
10. **Upgrades.** Read the release notes and deprecated API list; upgrade one minor version at a time, control plane before nodes, and respect the documented version skew limits. Back up cluster state and check that workloads have disruption budgets first.

Stop if the context is not the intended cluster, or the diff shows changes you cannot explain.

## Verify
`kubectl rollout status deploy/<name> -n <ns>` completes; pods are Ready with restart count not climbing; the service has endpoints; the error signal that started the investigation has gone and stays gone for several minutes.

## Failure modes
- Wrong context or namespace.
- Deleting a pod to "fix" it hides the cause; the `--previous` logs and events are lost.
- Raising limits to stop OOM kills without finding a leak.
- Liveness and readiness pointing at the same slow endpoint.
- Rolling out a chart with a changed immutable field fails halfway.

## Human gate
Ask before: deleting any resource, scaling to zero, editing production directly, draining or cordoning nodes, changing RBAC or network policies, rolling back production, upgrading the cluster, anything touching secrets or persistent volumes.

## Ask your AI
"Given this `kubectl describe` and logs output, name the most likely cause and the next two read-only commands to confirm it. Propose the smallest manifest change as a diff. Do not apply, delete or restart anything."
