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

  # Week 2: Progressive delivery with Argo Rollouts

Setup: same kind cluster; the nginx Deployment replaced by an Argo Rollout (4 replicas),
with web-stable and web-canary Services and versioned ConfigMaps (v4 to v8).

## What Argo Rollouts closed from the Week 1 gaps

| Week 1 gap | What closed it |
| --- | --- |
| No staged exposure: a change went to every pod | Canary steps: 25%, then 50%, then 100% |
| No bake time | pause steps: indefinite (wait for a human) or timed |
| A change that passes readiness but is wrong rolls out fully | Automated analysis during the canary: v8 returned HTTP 200 (readiness passed) but served "ERROR"; the analysis caught it |
| No automatic rollback | A failed analysis made Argo abort on its own and keep traffic on stable |

## Design lessons

- **Config must be versioned and immutable.** Editing one shared ConfigMap would have
  changed the stable pods too and made the canary meaningless. Each version got its
  own ConfigMap, and old versions stayed untouched as rollback targets.
- **Abort fixes traffic, not intent.** After an abort, the Rollout showed Degraded until
  I reverted the desired version in the file. Something has to revert the change at
  its source, or the next apply re-ships it.
- **The analysis is only as good as its signal.** My check tested page content, which
  caught this specific failure. Real services fail in ways a content check misses.

## Still open (next weeks)

- Real health signals: latency, error rate, saturation, from Prometheus (Week 3)
- AI-specific signals: time to first token, tokens per second, KV cache usage (Week 5)
- Fleet-style rollout across many nodes in waves, beyond one service's replicas (Week 6)
## 2026-12-18: Week 3, Session 1 (Prometheus)
- Installed Prometheus with Helm, server only (values in monitoring/prometheus-values.yaml)
- Prometheus scrapes metrics from apps; PromQL queries them
- rate(counter[1m]) = per-second rate; sum by (label) = group by
- p95 latency = histogram_quantile(0.95, sum by (le) (rate(..._bucket[5m])))

### First p95 query returned ~13s, which was misleading
- Cause: /api/v1/notifications/live is a long-lived UI stream (~44s "duration");
  mixing all handlers let it skew the percentile
- Fix: filter it out with a label filter: {handler!="/api/v1/notifications/live"} -> ~0.095s

### Lessons for choosing rollout health signals
- Scope: filter to requests that represent real users; one long-lived
  connection can make a healthy service look broken (false alarm)
- Resolution: 0.095 just means "under the smallest bucket (0.1s)";
  buckets must be fine-grained around the threshold you gate on
- NaN = no requests in the window; a quiet canary returns NaN, so the
  analysis needs an explicit rule for it, or it may pass by default
