# Learning Log

## 2026-11-15
- Set up WSL2, Docker Desktop, kind, kubectl, helm on Surface
- Issues hit: Docker engine not running (npipe error); docker.sock permission denied (fixed by adding user to docker group + wsl --shutdown)

## 2026-12-16
## Session 3 findings
- Mounted ConfigMap changes skip rollouts: pods update unevenly, no health check, no rollback
- Config-hash annotation turns config changes into versioned rolling updates
- Readiness probes stop rollouts that fail health checks; old pods keep serving
- Gap: Kubernetes can't catch a change that passes readiness but hurts latency or errors,
  and never rolls back on its own; I had to run rollout undo by hand

## 2026-12-16
## Week 2 Session 1
- Argo Rollouts install failed for 4 CRDs: "metadata.annotations: Too long".
  Cause: client-side kubectl apply stores the whole object in an annotation (256 KB limit).
  Fix: kubectl apply --server-side --force-conflicts
- Controller runs in its own namespace (argo-rollouts)
- kubectl plugin: kubectl argo rollouts ...
- Dashboard at localhost:3100

## 2026-12-17
## Week 2, Session 2: first canary
- Versioned ConfigMaps (v4, v5, v6): stable and canary must read different config,
  and old versions stay untouched as rollback targets
- Rollout = Deployment + strategy steps; first revision skips canary steps
- pause: {} waits for a human; pause with duration = bake time
- abort returns traffic to stable but leaves the Rollout Degraded until
  the desired state in the file is reverted

  ## Week 2, Session 3: automated analysis
- AnalysisTemplate with a Job provider: a curl check against web-canary, 3 measurements
- Good change (v7): analysis passed, rollout promoted itself to 100%
- Bad change (v8): pod passed readiness (HTTP 200) but served "ERROR";
  analysis failed and Argo aborted and rolled back on its own
- This closes the Week 1 gap: Kubernetes alone would have rolled v8 to 100%
- Still open: the check tests content, not real health signals (latency, error rate);
  Week 3 replaces it with Prometheus metrics

  