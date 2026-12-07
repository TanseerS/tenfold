# Phase 1: 100 Users

**Goal:** Find out how much one server can handle, and exactly what breaks first when it can't.

**Status:** In progress

## Objectives

| Objective | Meaning |
|---|---|
| Set a baseline | Normal latency and throughput on one server |
| Find the limit | Max RPS per endpoint before failure |
| Find the real bottleneck | Prove with evidence what failed first |
| Fix what one server can fix | Tune and retest |
| Prove why one server isn't enough | The reason for Phase 2 |
| Working Control Room | Watch it all happen live |

## Architecture

```
                 Browser
                    |
        +-----------+------------+
        |                        |
 Control Room (S3)       Control API (WebSocket)
                                 |
 +-------------------------------+------------------+
 |               Monitoring EC2                     |
 |   Control API  |  Prometheus  |  Grafana         |
 +-------------------------------+------------------+
        | scrapes metrics         | tells Load Agent to run tests
        v                         v
 +----------------------+   +----------------------+
 |       App EC2        |   |  Load Generator EC2  |
 |  Nginx               |<--|  Load Agent + k6     |
 |  Workload Service    |   +----------------------+
 |  PostgreSQL          |
 |  Exporters           |
 +----------------------+
```

## Steps

| # | Step | Status |
|---|---|---|
| 1 | Create the tenfold GitHub repo with the folder structure | In review |
| 2 | Write the README | In review |
| 3 | Set up an AWS Budget alert | Not started |
| 4 | Create the VPC, subnets, route tables and Internet Gateway | Not started |
| 5 | Create security groups | Not started |
| 6 | Create IAM roles | Not started |
| 7 | Create an EC2 key pair | Not started |
| 8 | Launch the App EC2 | Not started |
| 9 | Launch the Monitoring EC2 | Not started |
| 10 | Launch the Load Generator EC2 | Not started |
| 11 | Install Nginx, Node.js, PostgreSQL and exporters on the App EC2 | Not started |
| 12 | Build the Workload Service | Not started |
| 13 | Deploy the Workload Service behind Nginx | Not started |
| 14 | Seed the database (around 1 million rows) | Not started |
| 15 | Install Prometheus and connect it to the App EC2 | Not started |
| 16 | Install Grafana and build the Phase 1 dashboard | Not started |
| 17 | Install k6 and the Load Agent on the Load Generator | Not started |
| 18 | Write k6 scripts (baseline, load, stress, spike, soak) | Not started |
| 19 | Build the Control API | Not started |
| 20 | Build the Control Room UI | Not started |
| 21 | Host the Control Room on S3 | Not started |
| 22 | Set up GitHub Actions for code deploys | Not started |
| 23 | Run baseline tests | Not started |
| 24 | Run load tests | Not started |
| 25 | Run stress tests until it breaks | Not started |
| 26 | Run spike and soak tests | Not started |
| 27 | Investigate the bottleneck with evidence | Not started |
| 28 | Fix it | Not started |
| 29 | Retest and compare with the baseline | Not started |
| 30 | Write the Phase 1 docs | Not started |
| 31 | Review Phase 1 before moving to Phase 2 | Not started |

## Change Log

Every change made during Phase 1 is recorded here, newest at the bottom.

| Date | Step | Change | Files |
|---|---|---|---|
| 2026-12-03 | 2 | Renamed `Readme.md` to `README.md`. Wrote the project overview with a status table for all phases | `README.md` |
| 2026-12-03 | 2 | Created this Phase 1 file to track steps and changes | `docs/phase-01/phase-01.md` |
| 2026-12-03 | 1 | Root tooling: npm workspaces (control-room, control-api, workload-service, load-agent), Node 22 pin, editor config, git ignore rules, root env note | `package.json`, `package-lock.json`, `.nvmrc`, `.editorconfig`, `.gitignore`, `.env.example` |
| 2026-12-03 | 1 | Scaffolded `control-room` with Vite 8, React 19, TypeScript. Removed demo content, oxlint, template README and template `.gitignore`. App renders only "Tenfold Control Room". Added empty `components`, `hooks`, `services`, `types` | `control-room/*` |
| 2026-12-03 | 1 | Scaffolded `control-api`, `workload-service`, `load-agent`: package.json (dev, build, start), strict tsconfig, Fastify dependency, comment-only `src/index.ts`, empty `.env.example`, empty source folders | `control-api/*`, `workload-service/*`, `load-agent/*` |
| 2026-12-03 | 1 | Empty folders for k6 scripts, Prometheus, Grafana and GitHub Actions | `load-tests/*`, `monitoring/*`, `.github/workflows/` |
| 2026-12-03 | 1 | README trimmed to name, tagline, description, folder table and phases table | `README.md` |
| 2026-12-03 | 1 | Ran `npm install` from root and `npm run build` for all workspaces. No errors | none |

### Step 1 versions

| Package | Version |
|---|---|
| Node.js | 22 (local 22.22.0) |
| npm | 10.9.4 |
| TypeScript | ~7.0.2 |
| Vite | ^8.4.0 |
| React | ^19.3.1 |
| Fastify | ^5.12.8 |
| tsx | ^4.23.15 |
| @types/node | ^22.20.7 |

## Done When

- [ ] Control Room shows live data from the real EC2 instance
- [ ] Baseline numbers are recorded for every endpoint
- [ ] Breaking point is found for each endpoint
- [ ] At least one bottleneck is identified with evidence, fixed and retested
- [ ] There is clear evidence of what one server cannot fix
- [ ] Phase 1 docs are written
