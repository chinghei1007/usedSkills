Source: ui-fix-loop/SKILL.md at backup ~/.agents/skill-backups/2026-10-13-structural-round-baseline/, moved 2026-10-13.

```mermaid
flowchart TD
  A[Set the canvas path] --> B[Add the approval widget]
  B --> C[Check the canvas server]
  C --> D[Verify the decision API]
  D --> E[Expose the server with Tailscale]
  E --> F[Read the decision]
```

## The canvas

- Path: `~/.agents/ui-fix-canvas/<repo>/<issue-slug>.html`. This keeps scratch files outside every repository. Use a lowercase-hyphen `<repo>` slug, such as `ai-leave-management-frontend`. For dispatch, it must also exist in the watcher's `REPOS` map. Root-level pages are rejected. A non-conforming segment makes every Approve POST return 404 "unknown canvas".
- Every canvas includes the approval widget: add `<script src="/canvas-approval.js"></script>` before `</body>`. It renders per-question status, steering, and Approve / Request-changes actions. Each selection group has option pills and an inline custom-answer form with Submit. A submitted custom answer counts exactly like a pill choice. Legacy `approval-answer` fields remain valid for questions without useful options.
- **Decision hooks.** After saving, the widget dispatches a `ui-fix-loop:decision` CustomEvent on `document`. Its detail contains canvas, status, comment, steering, answers, and record. It also calls `window.uiFixLoopApprovalCallback(record)` when defined. Set the callback before the widget loads. A non-2xx POST renders a save failure. Callback errors are logged without undoing the saved decision.

## Serving the canvas (server.py + Tailscale)

- The canvas server normally runs under launchd (`com.kxxwxxg.canvas.server`, port 8791, localhost). Before presenting a canvas, require both `~/.agents/ui-fix-canvas/server.py` and `~/.agents/ui-fix-canvas/canvas-approval.js`. Start the server by hand only when launchd is down. It extends a static server with a decision API. Do not use bare `python3 -m http.server`; it has no decision API.
- Before handing the URL to the user, prove the canvas is wired: `GET /api/decision?canvas=<repo>/<slug>` → `{"status":"pending"}`. This catches an unwired button, a bad repository segment, or a mistyped id. A 404 "unknown canvas" means approval cannot work.
- Browsers in agent sessions can only open http(s) pages: open `http://localhost:8791/<repo>/<issue-slug>.html`. Screenshot it for the user when presenting.
- Expose the server to the user's tailnet with `tailscale serve --bg 8791`. The resulting URL is `https://<machine>.<tailnet>.ts.net/<repo>/<issue-slug>.html`. This machine is `mk1a3zpmacbook-pro.tail490654.ts.net`. If serving is disabled, show its enable link. After the user opens it, retry the command.
- The agent learns the decision by reading the `.decision.json` file or GET-ing the API on localhost. A chat reply approving is equally valid — the widget is a convenience, not the only channel.
- Dashboard login requires a JSON body plus an `Origin` header. Use the token in `~/.conductor/dashboard-token`; form data returns 415. The tailnet board on port 8443 needs no token because tailnet identity authenticates.
