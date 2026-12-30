---
title: "A pod needs more memory, but you can't restart it"
date: 2026-12-30T08:45:00+08:00
draft: false
tags: ["kubernetes", "troubleshooting"]
summary: "A pod is close to its memory limit and a restart would hurt. Here is how to resize it while it runs, and the trap on the next rollout."
---

## The issue

A pod is close to its memory limit and will soon be OOMKilled. Raising the limit on the Deployment replaces the pod, which you don't want right now. So you patch the pod directly:

```bash
kubectl patch pod <pod> -p \
  '{"spec":{"containers":[{"name":"api","resources":{"limits":{"memory":"1Gi"}}}]}}'
```

Kubernetes refuses:

```text
spec: Forbidden: pod updates may not change fields other than
`spec.containers[*].image`, ...
```

## Why it happens

Most of a pod's spec can't change after it is created. CPU and memory can, but only through a separate path called the `resize` subresource. It has been stable since Kubernetes 1.35.

## The solution

**1. Send the same patch to `resize`** (needs `kubectl` 1.32 or later):

```bash
kubectl patch pod <pod> --subresource resize -p \
  '{"spec":{"containers":[{"name":"api","resources":{"limits":{"memory":"1Gi"}}}]}}'
```

**2. Check that the node applied it.** An accepted patch isn't proof:

```bash
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[0].resources}'
kubectl describe pod <pod>
```

If you see `PodResizePending`, read the reason:

- `Deferred`: the node has no room now. The kubelet keeps retrying.
- `Infeasible`: this node can't do it. Plan a rollout instead.

**3. Update the Deployment too.** This is the trap. The resize changes only that one pod. The Deployment still has the old limit, so the next rollout brings it back. Change it in Git or your manifest, and roll it out when a restart is safe.

## Good to know

- **It can still restart the container** if its `resizePolicy` for memory is `RestartContainer`.
- **The QoS class can't change.** A Guaranteed pod needs requests and limits raised together.
- **The app may not use the new memory.** A JVM with a fixed `-Xmx`, for example, keeps its old heap size.

## Next time

Alert when memory stays near the limit, for example above 85%, so you can fix it before the OOMKill.

Source: [Kubernetes docs, Resize CPU and Memory Resources assigned to Containers](https://kubernetes.io/docs/tasks/configure-pod-container/resize-container-resources/)
