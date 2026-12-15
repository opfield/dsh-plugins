---
{
  "id": "og4wf4sa",
  "file_name": "og4wf4sa_dsh_auth_upgrade",
  "tags": [
    "auth",
    "dsh",
    "mcp-hub",
    "multi-repo",
    "opfield",
    "upgrade",
    "webserver"
  ],
  "layer": "deep",
  "ref": null,
  "created_at": 1797350778858,
  "updated_at": 1797350778858
}
---
Since DSH v0.2.2-rc.2 (upgrade guide connection-page-peer), `ctx.connection.requestRejection` no longer exists. `webServer.register` routes default to `auth: 'required'` and the WebServer admits the request itself, passing the Peer as an optional trailing handler argument. Calling the removed method throws a TypeError inside the handler, and the WebServer answers every request with HTTP 400. Symptom seen: the mcp-hub settings page showed "HTTP 400" for every server (status and action routes). Fix used in mcp-hub, opfield and multi-repo route guards: call `connection.requestRejection?.(req)` so older DSH still checks and newer DSH relies on WebServer admission. Host plugin code changes need a DSH restart (or plugin re-enable) to take effect.
