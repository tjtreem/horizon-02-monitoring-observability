# Horizon 02 — Monitoring & Observability

## Project Overview

Horizon 02 extends [Horizon 01](https://github.com/tjtreem/horizon-01-devsecops-lifecycle) by introducing independent monitoring, observability and automated incident notification for an existing containerized Go application and PostgreSQL database.

The project demonstrates how an existing deployment can evolve to support operational visibility, failure detection and incident investigation.

## Engineering Objectives

- Monitor application availability and database connectivity.
- Collect application and infrastructure performance metrics.
- Provide system-wide visualization and component-level investigation.
- Detect service degradation and failures automatically.
- Deliver actionable mobile notifications.
- Verify incident detection and recovery through controlled testing.
- Measure the resource overhead of the monitoring infrastructure.

## Proposed Technology Stack

| Technology | Responsibility |
|---|---|
| Docker Compose | Independent monitoring environment |
| Prometheus | Metrics collection and historical storage |
| Grafana | Visualization and alert management |
| Blackbox Exporter | External availability monitoring |
| cAdvisor | Container resource monitoring |
| Slack | Mobile incident notifications |

Technology selections remain subject to feasibility verification.

## Project Plan

### Stage 1 — Architecture and Feasibility

- [x] Requirements discovery
- [x] High-level architectural design
- [x] Preliminary technology selection
- [x] Repository initialization
- [ ] Architecture documentation
- [ ] Acceptance criteria
- [ ] Technical feasibility verification

### Stage 2 — Implementation and Verification

- [ ] Deploy independent monitoring infrastructure
- [ ] Implement application instrumentation
- [ ] Configure metrics collection
- [ ] Build operational dashboards
- [ ] Configure alerting and mobile notifications
- [ ] Conduct controlled failure and recovery testing
- [ ] Measure resource consumption
- [ ] Finalize operational documentation
- [ ] Publish project results

## Project Documentation

| Document | Description |
|---|---|
| [Architecture](docs/architecture.md) | Requirements, design decisions and acceptance criteria |
| [Verification](docs/verification.md) | Feasibility findings, test evidence and measured outcomes |
| [Operations](docs/operations.md) | Operating procedures and incident response |

## Scope and Limitations

The application and monitoring infrastructure operate in separate Docker Compose stacks on a shared physical host.

Host-level failure detection, centralized logging, distributed tracing and automated remediation are outside the scope of this project.

## Author

Timothy Treem

Horizon Engineering Portfolio — Project 02
