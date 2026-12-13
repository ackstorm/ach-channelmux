# Coder backend

The workspace backend for [Coder](https://coder.com): it knows which workspace is a user's,
creates it, starts it and says when it is ready. Two channels use it:

- **Web** (`mychat`): one URL that takes each user to their own chat app.
- **Slack**: the relay's `START_URL`, behind the *Start workspace* button of its offline notice.

## Web

`https://mychat.<domain>/` logs the user in through an OIDC provider (Dex), finds their
chat workspace in Coder (creating the Coder user and workspace on the first visit), starts
it if it is stopped, shows the progress, and redirects to the workspace's chat app
(`CHAT_APP`, by default [OpenChamber](https://github.com/openchamber/openchamber)) at the
address Coder gives that app. It is never in the data path: Coder serves the app.

The chat workspace is the user's workspace whose template parameter `CHAT_PARAM` is true:
a running one first, then the one whose latest build is oldest.

A user who reloads the app of a stopped workspace is sent here too (`deploy/chat-app-resume.yaml`,
an Istio EnvoyFilter on the gateway that turns Coder's "Workspace Offline" page into a
redirect to `mychat/?next=<url>`); mychat starts that workspace and returns to the same URL.

## Slack

Set the relay's `START_URL` to `http://chat-router.coder.svc:8081/`. Each `POST {"email", "name"}`
moves that user's chat workspace one step, as the web page's polls do (account and workspace
created on the first click), and answers `{"stage", "text"}`. Only emails in `EMAIL_DOMAIN`.
It has no login: it listens on its own port, which the `HTTPRoute` does not publish. Keep it
unreachable from workspaces (a NetworkPolicy on their egress).

The daemon must run in the chat workspace, or it never connects: the template that
`CHAT_TEMPLATE` names installs it (`examples/coder/`).

## Parts

| File | What |
|---|---|
| `server.py` | The router: Python standard library only, runs on `python:3.13-alpine` from a ConfigMap. |
| `deploy/secrets.yaml` | The Coder API key (generated in the cluster) and the OIDC client secret. |
| `deploy/service-account-job.yaml` | Writes the Coder service account `chat-router` and its API key into Coder's database. |
| `deploy/deployment.yaml`, `deploy/httproute.yaml` | The router and its route on the Gateway API. |
| `deploy/chat-app-resume.yaml` | The "Workspace Offline" redirect on the gateway. |
| `kustomization.yaml` | What Flux applies (`path: ./coder`). |

## Deploying

Applied by Flux from this repository (a `GitRepository` plus a `Kustomization` with
`path: ./coder`). It expects, from Flux `postBuild` substitution:

| Variable | Example |
|---|---|
| `GENAI_BASE_DOMAIN` | `example.com`: mychat, auth (Dex) and coder live under it |
| `GENAI_LIBRECHAT_DEX_SECRET` | secret of the Dex client `chat` |
| `MYCHAT_EMAIL_DOMAIN` | `example.com`: only users of this email domain get in |
| `MYCHAT_TEMPLATE` | Coder template for new chat workspaces |
| `MYCHAT_THEME` | page skin: `dark` (default), `light`, `pastel`, `red` |

And in the cluster: Coder in namespace `coder` (service `coder`, CloudNativePG cluster
`coder-pg`), an Istio Gateway `external-gateway` in `istio-ingress` with an `https`
listener, the [secret-generator](https://github.com/mittwald/kubernetes-secret-generator)
and [Reloader](https://github.com/stakater/Reloader).

## Tests

`make test` runs them, against a fake Coder API; no cluster needed:

```
cd coder && uv run --with pytest pytest -q
```
