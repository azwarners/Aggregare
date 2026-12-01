# Redless MCP deployment

The default Redless role installs the pinned Redless revision with queue,
outbound MCP and research extras. It retains the existing one-shot CLI.
Three systemd services are enabled: redless-research, redless-worker and
redless-mcp. The worker uses the existing configured coding endpoint.
One CPU lane serves both profiles, research (no native tools) and coding
(trusted native tools). No paid search account is necessary.

Inventory overrides:

```yaml
redless_timezone: America/Phoenix
redless_mcp_bind: 127.0.0.1
redless_mcp_port: 8765
redless_research_port: 8766
redless_cancel_verify_idle_timeout_seconds: 0
```

For Open WebUI on another host, explicitly bind the gateway to the VM's
trusted LAN address and restrict access by firewall or encrypted proxy.
Do not expose raw bearer-authenticated HTTP to untrusted networks. Research
always listens on loopback. The gateway bearer token can be retrieved by
the administrator with `sudo cat /etc/aggregare/redless-mcp/gateway.token`.
Use Streamable HTTP and the configured gateway address with /mcp in
Open WebUI. Never paste the token into a chat or issue.

Credentials are generated once per installation and retained on reapply
and ordinary removal. The queue and result workspaces persist under the
Redless home. Snapshot rollback may roll back credentials and jobs.
Explicit data purge removes them. Gateway and research tokens are distinct;
all team callers sharing the gateway token share job ownership. The
services run as the existing Redless account; Bash is not a security
sandbox and trusted coding tasks can access worker-owned files and secrets.
Do not enable coding for untrusted callers.

Reapply stops accepting jobs and drains the worker when a managed service
configuration or pinned revision changes. A long inference can delay
a graceful upgrade; perform upgrades when idle. Existing machine CLI
and legacy issue queue remain available but do not coordinate the MCP
lane; avoid simultaneous use against the same dedicated model endpoint.
Idle verification is opt-in for exclusive llama-server dispatch only.

Installation verifies imports, configuration and authenticated discovery
without launching inference. Verify live search, time, cancellation,
restart persistence, and a harmless coding task on aggregare-dev before
promoting to production. The deployment does not configure Open WebUI's
MCP connection automatically.
