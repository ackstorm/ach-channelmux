# Changelog

All notable changes are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed

- Relay: a file download Slack drops midway answers 500, and a socket or protocol error on a
  daemon connection closes that connection. Either one stopped the relay process, dropping
  every daemon and its open modals and file links until the pod restarted.
- Relay: only files Slack hosts (`files.slack.com`) are proxied. An external file (Google
  Drive, an app's remote file) keeps its own URL, and the bot token is never sent to its host.
- Relay: in a channel, the session step of the picker reaches the channel owner's daemon
  whoever presses Start.
- Dashboard: LLM spend and requests count every user with Slack-agent traffic, not only
  those whose daemon connected since the relay last restarted; the tokens column, which
  counted all of a user's LiteLLM clients, is gone.

### Added

- Relay: with `START_URL` set, the offline notice (DM, channel thread and Home tab) carries a
  *Start workspace* button. The relay calls that endpoint with the owner's email until their
  daemon connects and shows its progress on the notice; the notice then goes away and the
  message it answered is delivered. A Home tab opened while offline is drawn by the daemon
  when it connects.
- `coder/`: the backend for Coder, moved here from the `mychat` repository. It creates and
  starts a user's chat workspace, serves the web channel (one URL to each user's chat app),
  and answers the relay's `START_URL` on an internal port.
- Prometheus usage metrics in the relay, per owner email, on `METRICS_PORT` (default 9090,
  kept off the ingress): messages, threads, commands and clicks, files, Slack calls,
  daemon connections and relay log events. Counts only, no message text.
- Chart: `metrics.serviceMonitor` (metrics-only Service and ServiceMonitor) and
  `metrics.dashboards` (Grafana dashboard ConfigMap; LLM spend per user from LiteLLM).

### Removed

- The relay's working notice (`🥧 *Baking…*` while 👀 is on a message) and its
  `workingNoticeMs`, `slowWorkingAfterMs` and `slowWorkingNoticeMs` options: only
  cc-connect set 👀, and the daemon shows Slack's own status instead.
- Examples no longer set the OpenCode model (`CC_CONNECT_MODEL`, `OPENCODE_MODEL`):
  the agent's default model is its own configuration.

## [0.1.0] - 2026-10-04

First public release: Socket Mode facade with hot standby, Web API allowlist scoped to
the owner's DM, file proxy, interactivity relay, working notice, session preamble,
offline notice, and token resolution through a configurable endpoint.
