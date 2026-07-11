# FoundReach — AGPL-3.0 Source Notice

This repository is a fork of **SearXNG** (https://github.com/searxng/searxng),
a privacy-respecting metasearch engine, licensed under **AGPL-3.0**.

FoundReach operates SearXNG as part of its research / open-web search backend.
In compliance with **AGPL-3.0 §13** (network-use copyleft), we publish here the
complete corresponding source of the version we run.

## What FoundReach changed
FoundReach runs SearXNG essentially unmodified. Operational changes are limited
to configuration — `settings.yml` (enabled engines, instance name, autocomplete
provider) and a thin `Dockerfile`. No changes were made to SearXNG's application
code. Any brand relabeling shown to end users is applied at a separate
reverse-proxy layer and contains **no SaaS secrets**.

## Upstream & credit
- Upstream project: https://github.com/searxng/searxng
- License: **AGPL-3.0** — see `LICENSE` (retained, unmodified).
- All original copyright and license notices are preserved.

## Source offer (AGPL §13)
The corresponding source of the running version is this repository. For
questions or the exact deployed revision: **legal@foundrreach.io**.
