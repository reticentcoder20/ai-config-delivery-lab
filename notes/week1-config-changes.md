# Week 1: How plain Kubernetes handles config changes

Setup: 3-node kind cluster, nginx Deployment (3 replicas) serving index.html from a ConfigMap.

## 1. What happens when a mounted ConfigMap changes?

When I updated the ConfigMap from "version 1" to "version 2", the running pods picked up
the new file on their own: no restart, no new pods, no new rollout revision. Each node's
kubelet refreshes mounted ConfigMaps on its own schedule, so for a short window some pods
served version 1 and others version 2.

Why it's risky:
- Every pod gets the change, not a controlled slice first
- Nothing checks health before or after the change
- No revision is recorded, so there is nothing to roll back to
- Apps that read config only at startup silently keep the old config, so the
  cluster and the app disagree with no signal

## 2. What do a config-hash rollout and a readiness probe protect against?

Config-hash rollout: stamping a hash of the ConfigMap onto the pod template turns every
config change into a new Deployment revision. The change now rolls out gradually as new
pods, shows up in `kubectl rollout history`, and can be undone with `kubectl rollout undo`.
Config becomes a versioned, reversible change, like code.

Readiness probe: Kubernetes only sends traffic to a pod once its health check passes. When
I pushed a change whose health check failed (probe pointed at a missing /healthz page), the
new pod sat at 0/1 READY. With maxUnavailable at 0, Kubernetes refused to remove any
healthy old pod, so the 3 old pods kept serving and the bad release could not take the
app down.

Together they protect against changes that fail to start or fail an explicit health check.

## 3. What can't Kubernetes catch or fix by itself?

- A change that passes readiness but degrades the service: higher latency, more errors,
  wrong behavior. Kubernetes would roll it to 100% of pods without noticing.
- No automatic rollback. The bad rollout simply stalled; I had to notice it and run
  `kubectl rollout undo` myself.
- No staged exposure or bake time: no "send 5% of traffic, watch metrics for 10 minutes,
  then continue."

This gap (health-signal analysis, staged waves, automatic rollback) is what progressive
delivery tools like Argo Rollouts add on top of Kubernetes, and it's the focus of the
next weeks of this project.