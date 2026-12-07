---
type: guide
project: "[[pycraftcore]]"
tags: [guide, pycraftcore, mcp]
updated: 2026-12-06
---

# pycraftcore - Use MCP ports

> `pycraftcore.mcp` says what an MCP client and server do, with no library import; `pycraftcore.mcp_sdk` is those ports on the official MCP SDK. Code built on the ports changes library by changing only where it builds them.

**Where:** in your service's repository · **All guides:** [[pycraftcore guides]]

```python
from pycraftcore.mcp import ServedTool, ToolCallError
from pycraftcore.mcp_sdk import SdkMcpClient, SdkToolServer, create_app, create_server, mcp_path

client = SdkMcpClient(connector, operation, logger)  # McpClient
tools = await client.list_tools()  # [RemoteTool(name, description, input_schema, output_schema)]
result = await client.call_tool("find", {"limit": 5})  # CallResult; result.text joins its text

server = create_server(name="toolbox", version="1.3.0")
SdkToolServer(server).add_tool(ServedTool("echo", "Repeat text.", EchoInput, EchoOutput, handler))
app = create_app(api, {mcp_path(connector): server}, connector, routes=[actuator_router(actuator)])
```

- `SdkMcpClient` opens a session per call over the connector's transport (`streamable_http` or `sse`), with the connector's auth, the operation's `headers` and the request id. It retries the connection (3 attempts, 0.5 s doubling to 5 s by default) and raises `McpUnavailableException`, naming the causes, when the server can't be reached.
- A `ServedTool`'s schemas come from its pydantic models; its handler gets the arguments as a dict and raises `ToolCallError` for an error the client should see.
- `create_server` makes the SDK's spans skip notifications. `create_app` serves each server at its path (stateless, JSON answers), accepts only the connector's host and `allowed_hosts`, and adds gzip, the request id and your `routes`, `middleware` and `lifespan` (entered after the servers'). It's built on `web_starlette`, the minimal fourth toolkit ([[pycraftcore web toolkits]]).
- `model_from_schema(name, schema)` turns a JSON Schema into a pydantic model — enum, const, unions, bounds, patterns, `$ref` and nested objects (as TypedDicts) kept; it never validates more strictly than the schema.

[[Agent runtime]] reaches the toolbox through `SdkMcpClient`; [[Agent toolbox]] serves its scoped tools through `SdkToolServer`/`create_app`.

## Why it works
- [[pycraftcore decisions]] · [[Model Context Protocol]] · [[pycraftcore modules]]
