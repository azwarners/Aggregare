# Aggregare

## Architecture snapshot — 2026-12-06

Declarative Ansible composition of independently useful self-hosted services. Disposable compute, durable state, declarative configuration. Aggregare installs/configures integrations; it is not the agent runtime, memory store or scheduler.

**Current state:** Chat bundle (Open WebUI, Ysparr, Apmatia), starter catalog, identity deployment and Redless task tooling have existing implementation evidence; full factory and newer integrations remain open or require verification.

**Direction:** Finish factory integration (#94–#98), then credential isolation (#99); preserve post-vacation gate on operating partner (#100). Evaluate declarative CMM/Supergateway, wiki, shared Filex workspace, backup/recovery, monitoring (#78–#80) and independently useful capabilities. Long-term move scheduling/run ownership to appropriate services rather than growing Ansible into a runtime.

See [ROADMAP.md](ROADMAP.md) and [GitHub Issues](https://github.com/azwarners/Aggregare/issues). The snapshot distinguishes current capabilities from plans; it is not a release or deployment verification.


## Vision and Philosophy

Aggregare composes independently useful applications and infrastructure tools into a coherent, self-hosted environment for human and intelligent-agent collaboration.

Its architectural philosophy draws upon established enterprise systems administration practices:

**Disposable compute. Durable state. Declarative configuration.**

Aggregare aims to make its deployments replaceable rather than precious. Rebuilding, upgrading, recovering, or migrating a host should not require reconstructing the user's applications, configuration, data, or accumulated knowledge.

### Foundational Principles

- **Reproducible infrastructure:** Provision and configure systems through declarative automation rather than undocumented manual intervention.
- **Portable application state:** Separate persistent application data and configuration from replaceable operating systems and application installations.
- **Composition over reinvention:** Integrate mature, independently useful applications rather than unnecessarily duplicating their capabilities.
- **Human-agent collaboration:** Provide shared environments, workspaces, and capabilities accessible to both people and authorized intelligent agents.
- **Local ownership:** Preserve control over infrastructure, computation, configuration, and data.
- **Incremental evolution:** Deliver useful capabilities progressively without introducing unnecessary architectural complexity.
- **Operational resilience:** Design for recovery, migration, upgrades, and hardware replacement from the beginning.

The long-term objective is an environment in which an administrator can provision a new host, reconnect persistent storage, apply Aggregare's configuration, and resume operations without losing application state or accumulated knowledge.

Infrastructure should be replaceable. The work performed upon it should endure.

## Implemented features and boundaries

**Available today:** Ubuntu Server/Ansible-oriented installation scaffolding; a default bundle with Open WebUI, Ysparr, Apmatia, Redless, Memos, HabitSync, Vikunja, OpenIPE, Sidecaravan shared team memory, and Ladcemas-Lite; published Apmatia starter-agent discovery through Ysparr; documented application and composition contracts; a selectable identity provider (`kanidm`, `external_oidc`, or `none`), with pinned Kanidm service deployment and persisted endpoint settings; identity requirement inspection via `./tools/aggregare-auth`; and tests covering configuration and contracts.

**Administrator supplied:** DNS records, trusted TLS certificates and private keys, and any reverse-proxy/router/firewall configuration needed to reach the selected Kanidm endpoint. Selecting `external_oidc` records the provider choice without installing an external provider. Application OIDC clients and the guided Phase 3 client remain future work.

For a current checkout, review [the Ubuntu Server deployment guide](docs/deployment/aggregare-server.md), then run `./install.sh` on a suitable Ubuntu Server test host. It installs the default applications together; later additions to that baseline are additive. The installer asks for a reachable external OpenAI-compatible llama.cpp endpoint; Aggregare does not download models or install an inference server. Apmatia runs locally with persistent state and publishes its five prompt-only starter agents through Ysparr. Prefer a disposable VM for initial evaluation; review the playbooks and inventory before applying changes.

After installation, read the persistent deployment report from any directory with `aggregare report`. The authoritative Markdown report is `/var/lib/aggregare/deployment-report.md`; interactive installs also create `~/Aggregare-Report.md` when available. See the [deployment report guide](docs/deployment/deployment-report.md).

Change the HabitSync local password from your home directory with `cd ~/Aggregare && ./tools/aggregare-habitsync-password`. It prompts without echoing the password, preserves the installer's LAN setting, updates the service, removes the superseded initial login handoff, and refreshes the deployment report without the new password.

For Redless task execution, see the [Redless task guide](docs/deployment/redless-task.md).

After Ysparr is installed, use `sudo aggregare-models status` to inspect saved
chat/coding selections, live endpoint probes, and effective runtime state. Use
`sudo aggregare-models set chat --url URL --model ID` or the corresponding
`coding` command to make a validated change; the command updates Ysparr and the
installed Redless coding profile atomically and rolls back on failure. See the
[deployment guide](docs/deployment/aggregare-server.md) for same-model mode and
the complete operator procedure.

Aggregare composes independently useful applications and infrastructure tools into one coherent platform.

Ubuntu is the initial reference host platform, and Ansible is the initial/default configuration engine for that implementation. Aggregare is not defined as an operating system, Linux distribution, custom kernel, or custom ISO. Its application and composition contracts should avoid unnecessary platform coupling so additional host platforms or deployment backends can be added later when there is a concrete need.

Aggregare owns the application catalog, presets, installation/configuration composition, and stack-level integration conventions. It does not replace the applications or execution systems it composes.

## Install Aggregare on Ubuntu Server

Ready to set up a server? From an Ubuntu Server 26.04 checkout, run `./install.sh` to install the Aggregare default system bundle: AI chat, Memos, HabitSync, Vikunja, OpenIPE, Sidecaravan, and Ladcemas-Lite. The installer always requires a TTY for host-time, identity, LAN, and initial model selection prompts. It collects separate chat and coding model endpoints for Ysparr; reruns reuse the saved protected settings. Choose `kanidm`, `external_oidc`, or `none` at the identity prompt. For Kanidm, also provide an administrator-selected identity FQDN, HTTPS origin, and matching certificate chain/private key; the installer checks DNS and TLS before deployment. The endpoint is saved under `/etc/aggregare/identity.json` and reused on reapply. Apmatia's first-user password is generated once and stored root-only in `/etc/aggregare/apmatia-credentials.json`. For unattended Ansible runs, set the Ysparr upstream variables in protected inventory variables. See the [step-by-step installation guide](docs/deployment/aggregare-server.md) for details.

The shared contracts and end-to-end examples are in
[`docs/contracts/phase-1.md`](docs/contracts/phase-1.md). The Phase 2 catalog
and direct Ansible usage are documented in
[`docs/contracts/phase-2.md`](docs/contracts/phase-2.md).
Phase 2.5 login requirements and secure credential setup are in
[`docs/contracts/phase-2.5.md`](docs/contracts/phase-2.5.md); the current live
results are in [`docs/contracts/phase-2.5-verification.md`](docs/contracts/phase-2.5-verification.md).
Inspect app login requirements with `./tools/aggregare-auth`. The
[Phase 2.5 HTTPS and OIDC guide](docs/deployment/phase-2.5-https-oidc.md)
covers temporary HTTPS and the separate dev and prod inventory model.

Validate the contracts, catalog, and Ansible YAML with
`python3 -m unittest discover -s tests` after installing `requirements-dev.txt`.
