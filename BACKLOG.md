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

- [ ] **Persist and restore all installer answers across interrupted installations.** (2026-12-12)
  - Observed: rerunning `install.sh` after a deployment failure prompts again for identity FQDN/origin, chat model, coding endpoint URL, and coding model because these values are only recovered from completed deployment configuration.
  - Save validated answers to protected installer progress as they are collected, restore them on retry, and preserve explicit override and reset behavior. Test interrupted first-install recovery before the identity and application configurations exist.

## Open WebUI configuration

- [ ] **Replace mandatory chat-only hardening with configurable Open WebUI capabilities.** (2026-12-12)
  - `ansible/playbooks/open-webui.yml` disables plugins, direct integrations/connections, code execution/interpreter, memories, subagents, automations, web search, image generation, and built-in tools; it also reapplies persisted chat-only model defaults via `tools/aggregare-open-webui-chat-only`.
  - Allow administrators to enable desired tools, plugins and integrations explicitly, with sensible secure defaults and least privilege. Ensure reapplication preserves authorized capability settings rather than resetting them to chat-only; verify existing model/tool assignments and durable data are preserved.

## Engineering integrations

- [ ] **Integrate Codebase Memory MCP (CMM) into Aggregare deployment.** (2026-12-12)
  - Support reuse of an existing CMM service or optional declarative deployment, including configurable repository roots, persistent indexes, endpoint configuration, and index refresh guidance.
  - Provide authorized CMM access to Open WebUI agents and Redless execution profiles independently; verify indexed repository lookup works and that Redless can use it to reduce unnecessary source ingestion. Preserve workspace-specific correctness and avoid exposing unrestricted repository access.
