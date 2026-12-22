# FreeBSD rc.d service

`higgsfield_mcp` runs the standalone MCP server as a supervised background
service using FreeBSD `daemon(8)`. It requires Python 3.12 or newer and the
dependencies from `requirements-mcp.txt` installed for that interpreter.

Copyright (c) 2026 Richard Knuchel. Licensed under the BSD 2-Clause License; see [LICENSE](../../LICENSE).

Install the application and its virtual environment in stable locations, then
copy the service script to `/usr/local/etc/rc.d/higgsfield_mcp` and make it
executable. For example, install the repository under
`/usr/local/share/higgsfield` and set `higgsfield_mcp_python` to the virtual
environment interpreter there. Create a dedicated unprivileged `higgsfield`
user and group. Create the input and output directories owned by that account;
the MCP server only accepts local media paths under its configured input
directory and stores downloaded output under its output directory.

Create `/usr/local/etc/higgsfield-mcp.env` readable only by the service user
(mode `0600`), containing the provider credentials as plain `NAME=value`
entries:

```text
HF_API_KEY_ID=your-key-id
HF_API_KEY_SECRET=your-key-secret
```

The service binds to `127.0.0.1:8765` by default, so it is not exposed to the
network. For a remote deployment, configure a trusted TLS reverse proxy and
authentication, then set `higgsfield_mcp_host` to a reachable interface. The
server requires `HIGGSFIELD_MCP_BEARER_TOKEN` whenever it binds beyond
loopback. Supply this token through FreeBSD's `higgsfield_mcp_env` environment
setting in `/etc/rc.conf.d/higgsfield_mcp`, with the file readable only by
root (mode `0600`):

```sh
higgsfield_mcp_env="HIGGSFIELD_MCP_BEARER_TOKEN=replace-with-a-long-random-token"
```

Keep the token and API credentials out of command-line arguments.

Add configuration to `/etc/rc.conf` (adjust paths for the installation):

```sh
higgsfield_mcp_enable="YES"
higgsfield_mcp_run_user="higgsfield"
higgsfield_mcp_script="/usr/local/share/higgsfield/HiggsfieldAPI-MCP.py"
higgsfield_mcp_python="/usr/local/share/higgsfield/.venv/bin/python"
higgsfield_mcp_env_file="/usr/local/etc/higgsfield-mcp.env"
higgsfield_mcp_input_dir="/var/db/higgsfield-mcp/input"
higgsfield_mcp_output_dir="/var/db/higgsfield-mcp/output"
higgsfield_mcp_host="127.0.0.1"
higgsfield_mcp_port="8765"
higgsfield_mcp_endpoint="/mcp"
```

For loopback-only deployments, no bearer-token environment setting is needed.

Start, stop, and inspect the service with:

```sh
service higgsfield_mcp start
service higgsfield_mcp status
service higgsfield_mcp stop
```

`daemon(8)` writes its supervisor PID to `/var/run/higgsfield_mcp.pid` and
appends server output to `/var/log/higgsfield_mcp.log`. The optional
`higgsfield_mcp_extra_args` setting passes additional MCP server options, such as
`--allowed-host` or `--allowed-origin`; keep it limited to trusted values.
