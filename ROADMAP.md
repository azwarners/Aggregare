# Aggregare — Living roadmap

**Reviewed:** 2026-12-06. Directional snapshot, not a delivery promise or authorization to execute. GitHub issues track actionable work; newer approved decisions supersede older proposals. Verify branch and implementation evidence before claiming completion.

## Responsibility

Declarative Ansible composition of independently useful self-hosted services. Disposable compute, durable state, declarative configuration. Aggregare installs/configures integrations; it is not the agent runtime, memory store or scheduler.

## Current state

Chat bundle (Open WebUI, Ysparr, Apmatia), starter catalog, identity deployment and Redless task tooling have existing implementation evidence; full factory and newer integrations remain open or require verification.

## Next direction

Finish factory integration (#94–#98), then credential isolation (#99); preserve post-vacation gate on operating partner (#100). Evaluate declarative CMM/Supergateway, wiki, shared Filex workspace, backup/recovery, monitoring (#78–#80) and independently useful capabilities. Long-term move scheduling/run ownership to appropriate services rather than growing Ansible into a runtime.

## Open issue references

- [#100 — Introduce configurable Open WebUI operating partner and native agent management deployment](https://github.com/azwarners/Aggregare/issues/100)
- [#99 — P0 after factory MVP: isolate GitHub App private key from Redless Bash tool](https://github.com/azwarners/Aggregare/issues/99)
- [#98 — Factory 4/4: test and document the three-line factory end to end](https://github.com/azwarners/Aggregare/issues/98)
- [#97 — Factory 3/4: publish assessments and verified implementations back to GitHub](https://github.com/azwarners/Aggregare/issues/97)
- [#96 — Factory 2/4: add assessment, GPU and Xeon polling modes to the existing queue](https://github.com/azwarners/Aggregare/issues/96)
- [#95 — Factory 1/4: GitHub App authentication and controlled GitHub operations](https://github.com/azwarners/Aggregare/issues/95)
- [#94 — Factory integration: GitHub-backed Redless assessment and two implementation queues](https://github.com/azwarners/Aggregare/issues/94)
- [#93 — PoC: chat with two Apmatia agents in one Matrix room (blocked by #92)](https://github.com/azwarners/Aggregare/issues/93)
- [#92 — Catalog and deploy Matrix + Element by default for private group chat](https://github.com/azwarners/Aggregare/issues/92)
- [#91 — Expose catalog CLI/API/MCP capabilities through the existing deployment registry](https://github.com/azwarners/Aggregare/issues/91)
- [#90 — Deploy optional Sage Wiki knowledge base with persistent storage and local LLM support](https://github.com/azwarners/Aggregare/issues/90)
- [#89 — Bound Redless issue assessments with escalating model-call countdown and mandatory finalization](https://github.com/azwarners/Aggregare/issues/89)
- [#88 — Refresh deployment-report verification: reproducible commands, test dependencies, dev VM proof](https://github.com/azwarners/Aggregare/issues/88)
- [#87 — Ensure site.yml generates deployment report after all application playbooks](https://github.com/azwarners/Aggregare/issues/87)
- [#86 — Fix stale bind address causing incorrect deployment-report service endpoints](https://github.com/azwarners/Aggregare/issues/86)
- [#85 — Deployment report: remove plaintext first-login passwords without breaking credential handoff](https://github.com/azwarners/Aggregare/issues/85)
- [#83 — Shell Script of Power: add read-only issue assessment and persistent action plans](https://github.com/azwarners/Aggregare/issues/83)
- [#82 — Add catalog categories and selective noninteractive Ansible installs for integration testing](https://github.com/azwarners/Aggregare/issues/82)
- [#81 — Deploy optional LAN-only Stalwart mail server with CardDAV support](https://github.com/azwarners/Aggregare/issues/81)
- [#80 — Monitoring 3/3 [LOW PRIORITY]: connect existing Grafana deployment to Prometheus](https://github.com/azwarners/Aggregare/issues/80)
- [#79 — Monitoring 2/3: deploy Prometheus Server and scrape node_exporter](https://github.com/azwarners/Aggregare/issues/79)
- [#78 — Monitoring 1/3: deploy Prometheus node_exporter with Ansible](https://github.com/azwarners/Aggregare/issues/78)
- [#77 — Install the original working Shell Script of Power in Aggregare for immediate iteration](https://github.com/azwarners/Aggregare/issues/77)
- [#76 — Fix aggregare-models runtime propagation, rollback, and Redless verification](https://github.com/azwarners/Aggregare/issues/76)
- [#75 — Redless task CLI 4/4: play-test installed command and verify persistence](https://github.com/azwarners/Aggregare/issues/75)
- [#71 — TRACKING: Repeatable Redless task-running CLI and operator documentation](https://github.com/azwarners/Aggregare/issues/71)
- [#70 — Add optional self-hosted AgentWorld 2D RPG and LAN browser smoke test](https://github.com/azwarners/Aggregare/issues/70)
- [#69 — Add optional LAN Luanti dedicated voxel game server (VoxeLibre starter world)](https://github.com/azwarners/Aggregare/issues/69)
- [#68 — Add optional LAN-accessible Chess MCP game server and browser client](https://github.com/azwarners/Aggregare/issues/68)
- [#67 — Aggregare pipeline 4/4: independent fresh-context review and human verification report](https://github.com/azwarners/Aggregare/issues/67)
- [#66 — Aggregare pipeline 3/4: implementation GREEN/refactor and documentation stages](https://github.com/azwarners/Aggregare/issues/66)
- [#65 — Aggregare pipeline 2/4: fresh-context issue analysis and test-first RED stage](https://github.com/azwarners/Aggregare/issues/65)
- [#63 — Smoke-test the reviewed ARFD batch on the installed Redless runner](https://github.com/azwarners/Aggregare/issues/63)
- [#62 — Redless queue 5/6: optional scheduling disabled by default](https://github.com/azwarners/Aggregare/issues/62)
- [#61 — Verify installed Redless queue configuration, permissions and reporting](https://github.com/azwarners/Aggregare/issues/61)
- [#60 — Redless queue 3/6: durable manifest, duplicate prevention and crash recovery](https://github.com/azwarners/Aggregare/issues/60)
- [#59 — Verify and harden sequential execution in the installed Redless queue](https://github.com/azwarners/Aggregare/issues/59)
- [#58 — Hand off a reviewed ARFD work queue to the installed Redless runner](https://github.com/azwarners/Aggregare/issues/58)
- [#57 — Redless install 5/5: verify Aggregare deployment, permissions, reboot and no-regressions](https://github.com/azwarners/Aggregare/issues/57)
- [#52 — Add standalone SillyTavern Ansible installation and smoke test](https://github.com/azwarners/Aggregare/issues/52)
- [#51 — PoC: optional Matrix chat deployment and LLM Markdown rendering smoke test](https://github.com/azwarners/Aggregare/issues/51)

## Maintenance

Update this overview when ownership, implementation status or direction changes. Keep the README concise, preserve detailed design documents, and mark superseded plans rather than silently treating them as current.
