# Aggregare Backlog

Capture improvement ideas and deployment friction here without interrupting current work. Review and promote actionable entries to GitHub issues when prioritized.

## Installer usability

- [ ] **Derive the default Kanidm trusted HTTPS origin from the identity FQDN.** (2026-12-12)
  - Observed: `install.sh` prompts separately for the identity FQDN and trusted HTTPS origin even though the latter can normally be inferred.
  - Proposed: Default to `https://<identity-fqdn>`, display the derived value in the prompt, and accept it on Enter. Allow an explicit override for nonstandard deployments (e.g., a custom HTTPS port), subject to existing validation.

- [ ] **Clarify Kanidm TLS certificate choices and recommended defaults.** (2026-12-12)
  - Present generated self-signed certificates and administrator-supplied certificates as explicit alternatives. Explain prerequisites, client trust requirements, and the recommended production option; retain a secure default.

- [ ] **Correct misleading Ansible controller terminology in installer prompts.** (2026-12-12)
  - Refer to the local target host when requesting certificate and key paths, consistent with the current local installation architecture. Future distributed inference and client nodes are a separate design concern.

- [ ] **Automate DNS discovery and guide or provision local name resolution.** (2026-12-12)
  - Discover existing resolvers, search domains, and host addresses; validate the selected identity hostname immediately and explain failures with actionable retry instructions.
  - Support authorized integration with existing DNS infrastructure where feasible; otherwise offer an optional managed DNS service and client configuration guidance. Investigate existing solutions before implementing; do not silently take over network DNS.
