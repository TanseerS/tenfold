# Tenfold

**Every 10x breaks something new.**

A live Control Room for pushing real traffic at AWS and watching it scale, break and recover. From 100 to 1 million users, one 10x at a time.

## Folders

| Folder | Purpose |
|---|---|
| `workload-service/` | The API being scaled. Each endpoint stresses one real resource |
| `control-api/` | Backend for the Control Room. Reads AWS and Prometheus data, drives load tests, pushes live updates over WebSocket |
| `control-room/` | React UI to watch and control everything |
| `load-agent/` | Runs k6 tests on the Load Generator when told to by the Control API |
| `load-tests/` | k6 scripts: baseline, load, stress, spike, soak |
| `monitoring/` | Prometheus and Grafana configuration |
| `.github/workflows/` | GitHub Actions deploys |
| `docs/` | Phase-by-phase docs and change logs |

## Phases

| Phase | Target | Primary learning | Status | Docs |
|---|---|---|---|---|
| 1 | 100 users | Single server, baseline, first bottleneck | In progress | [Phase 1](docs/phase-01/phase-01.md) |
| 2 | 1,000 users | ALB, EC2 Auto Scaling | Not started | |
| 3 | 10,000 users | RDS, Redis, database optimization | Not started | |
| 4 | 25,000 users | Docker, ECR, ECS | Not started | |
| 5 | 50,000 users | Kubernetes fundamentals, EKS | Not started | |
| 6 | 100,000 users | HPA, Karpenter, autoscaling | Not started | |
| 7 | 250,000 users | CloudFront, WAF, edge caching | Not started | |
| 8 | 500,000 users | SQS, background workers, event-driven design | Not started | |
| 9 | 750,000 users | Aurora, read replicas, advanced DB scaling | Not started | |
| 10 | 1 million users | Full system scalability testing | Not started | |
| 11 | Expert | Chaos engineering, reliability, disaster recovery | Not started | |
