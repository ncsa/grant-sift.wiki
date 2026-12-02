Grant Sift watches funding calls for a research group: it reads funders' listings every night, scores each call against the group's profile and collaborator roster, and serves the result as a dashboard and as an MCP server for Claude.

**Start here:**

- **Using it?** Read [Dashboard or Claude?](https://github.com/ncsa/grant-sift/wiki/Grant-Sift-Use-Cases), then [set up Grant Sift in Claude](https://github.com/ncsa/grant-sift/wiki/Grant-Sift-in-Claude:-setup).
- **Running it?** [Deploy on a VM](https://github.com/ncsa/grant-sift/wiki/Grant-Sift:-deploy-on-a-VM) with Docker Compose, or on Kubernetes with the [Helm chart](https://github.com/ncsa/grant-sift/blob/main/helm/grant-sift/README.md).

## Pages

| Page | For | What it covers | Updated |
|---|---|---|---|
| [Dashboard or Claude?](https://github.com/ncsa/grant-sift/wiki/Grant-Sift-Use-Cases) | Researchers | The two ways to use Grant Sift, and which suits what | 2026-11-06 |
| [Grant Sift in Claude: setup](https://github.com/ncsa/grant-sift/wiki/Grant-Sift-in-Claude:-setup) | Researchers | Connecting Claude Code or Claude Desktop to the MCP server | 2026-10-04 |
| [Deploy on a VM](https://github.com/ncsa/grant-sift/wiki/Grant-Sift:-deploy-on-a-VM) | Operators | Docker Compose on one VM: secrets, seeding a database, an existing Caddy, the nightly run | 2026-12-01 |
| [How authentication works](https://github.com/ncsa/grant-sift/wiki/Grant-Sift:-how-authentication-works) | Operators, developers | Keycloak, oauth2-proxy and the app; browser and MCP login flows; troubleshooting | 2026-12-01 |
| [Profile and roster](https://github.com/ncsa/grant-sift/wiki/Grant-Sift:-profile-and-roster) | Operators | Who an instance is for, digests, the collaborator roster and how to build it, a second instance | 2026-12-01 |
| [How it works](https://github.com/ncsa/grant-sift/wiki/Grant-Sift:-how-it-works) | Developers | Sources, scoring, feedback, roster matching, data model, stale sources, model fallback, chat, Idea match, MCP | 2026-12-01 |
| [Cost and model benchmarks](https://github.com/ncsa/grant-sift/wiki/Grant-Sift:-cost-and-model-benchmarks) | Developers | Prompt caching, thinking off, roster size, model choice on Lumen | 2026-12-01 |
| [Roadmap](https://github.com/ncsa/grant-sift/wiki/Grant-Sift:-roadmap) | Everyone | What is next, what is parked, what is deliberately not built | 2026-12-01 |

## In the repository

| Document | For | What it covers |
|---|---|---|
| [README](https://github.com/ncsa/grant-sift/blob/main/README.md) | Developers | What it is, running it, commands, tech overview |
| [Helm chart](https://github.com/ncsa/grant-sift/blob/main/helm/grant-sift/README.md) | Operators | Kubernetes deployment, Keycloak clients, the nightly pipeline |
| [Grafana](https://github.com/ncsa/grant-sift/blob/main/helm/grant-sift/GRAFANA.md) | Operators | Telemetry, the stats API, the Ops & Signal board |
| [Docker Compose stack](https://github.com/ncsa/grant-sift/blob/main/docker/compose/README.md) | Operators | The compose stack's services and settings |
