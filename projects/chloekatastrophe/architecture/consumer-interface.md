# One Chloe consumer interface

This is the discovery page for Codex, the Chloe plugin, Anna Dot, Creator OS,
Chloe Live, FrikFan, and Image Studio. The identity, approved memories, and
reference assets come from the published Chloe revision in this repository.

## Discover the service

| Interface | Local installation on Allen’s Mac |
| --- | --- |
| Status view | `http://127.0.0.1:18769/` |
| Canon and task status JSON | `GET http://127.0.0.1:18769/health` |
| MCP | `POST http://127.0.0.1:18769/mcp` |

Local MCP calls use JSON-RPC and an `Authorization: Bearer` header issued
for each consumer by the service operator. Keep credentials in the runtime
secret store. Use `initialize` and `tools/list` to discover capabilities.
The installed service binds to loopback. Hosted consumers need an operator-
configured authenticated endpoint before connecting. For a hosted consumer,
`127.0.0.1` refers to its own host.

## Read identity and memories

1. Call `get_canon_revision` and check that the index is current.
2. Call `load_project_context` with `project: chloekatastrophe`.
3. Use `search_knowledge` for relevant memories and retain their source and
   canon status. Carry the source revision through the request. If responses
   disagree on the revision, reload the context before generating.
4. For portraits, use `get_asset_image` with the approved reference asset ID
   and the same commit SHA. Pass the returned image bytes to the renderer.
   Follow the [approved reference workflow](../assets/chloe-model-v1/references/USAGE.md).

Submit proposed memories through Git review. Task results and chat history
do not enter the published memory store on their own.

## Coordinate work

A caller uses `submit_chloe_task` with an assignee, acceptance criteria, and
optional dependency IDs. A worker uses `list_chloe_tasks`, then
`claim_chloe_task` with the task ID. After executing through its authorized
tools, the worker uses `complete_chloe_task` with its result and optional
artifact links. The submitting surface uses `get_chloe_task` to retrieve
the result. A submission queues work. Workers need their own polling or
launch integration.

The loopback installation has passed an authenticated cross-client task
handoff and a canon read. The live client applications have not yet been
verified against the service. Only trusted clients belong on the local
gateway because its task lookup currently permits any authenticated client
to fetch a known task ID.
