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