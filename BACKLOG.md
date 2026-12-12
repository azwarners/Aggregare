# Aggregare Backlog

Capture improvement ideas and deployment friction here without interrupting current work. Review and promote actionable entries to GitHub issues when prioritized.

## Installer usability

- [ ] **Derive the default Kanidm trusted HTTPS origin from the identity FQDN.** (2026-12-12)
  - Observed: `install.sh` prompts separately for the identity FQDN and trusted HTTPS origin even though the latter can normally be inferred.
  - Proposed: Default to `https://<identity-fqdn>`, display the derived value in the prompt, and accept it on Enter. Allow an explicit override for nonstandard deployments (e.g., a custom HTTPS port), subject to existing validation.
