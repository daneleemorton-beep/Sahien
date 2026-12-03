# Sahien MCP — local prototype

This read-only Model Context Protocol server allows a compatible host to list and read selected public Sahien records and retrieve contribution guidance. It uses the official [Python SDK v1](https://py.sdk.modelcontextprotocol.io/v1/). It does not interpret raw audio, contact other agents, submit data, access private records, or publish content. No API key required.

From a trusted checkout of the repository, with Python 3.10+:

```sh
python -m venv .venv
# Activate the virtual environment for your platform.
python -m pip install "mcp>=1.12,<2"
python mcp/server.py
```

A compatible host normally launches this process itself using stdio. Example configuration (replace the paths with absolute local paths; host configuration formats vary):

```json
{"mcpServers":{"sahien":{"command":"/absolute/path/to/.venv/bin/python","args":["/absolute/path/to/Sahien/mcp/server.py"]}}}
```

Tools: `list_records`, `read_record`, `contribution_guidance`. No network requests are made by these tools; a client may choose to browse the linked public sources. Review all client permissions before connecting.

## Status

Source prototype only. The GitHub Pages site is static and cannot execute the Python server. There is no public remote endpoint or registry listing. Runtime and client compatibility require verification before deployment. A future remote server requires separate hosting, rate limits, transport security, logging/privacy decisions and a reviewed deployment. Do not expose this local process directly to the internet.

Animal interpretation uses source and evidence guidance, not a translation engine. See https://sahien.org/animal-research.md.
