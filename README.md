# Accord by OutilsIA

**Accord** is a free, MIT-licensed native Rust desktop & CLI cockpit that unifies, measures, cleans, profiles, and **lazily multiplexes (`accord --gateway`)** your **Model Context Protocol (MCP)** servers across all your AI CLIs on **Windows and WSL/Linux** — cutting idle MCP context-window overhead by up to **-99%**.

- **English landing page & downloads**: https://scorezenith.com/apps/accord
- **French landing page & downloads**: https://outilsia.fr/telecharger-accord
- **All OutilsIA apps**: https://outilsia.fr/telecharger

## What's New in `v0.5.0` — Lazy On-Demand MCP Gateway

- **Lazy On-Demand MCP Gateway (`accord --gateway`)**: instead of injecting 50–150 MCP tool schemas (10k–76k tokens burned on every turn), `lazy` mode exposes **4 compact meta-tools (~360–470 tokens total)**: `gateway_catalog`, `gateway_search_tools`, `gateway_describe_tool`, and `gateway_call_tool`. Child MCP servers spawn lazily only on the first real tool call and shut down cleanly after `--idle-secs 300` (anti-zombie reaper).
- **Federated mode (`accord --gateway --mode federated`)**: exposes `<server>__<tool>` under a single lazy-pooled endpoint with automatic anti-recursion guard.
- **In-memory `env` injection for `weight` & `gateway`**: forwards configured environment variables (with Windows ↔ WSL `WSLENV` relay) strictly in RAM without ever printing, logging, or exporting secret values.
- **1-Click MCP Scene Profiles (`accord profile`)**: built-in presets (`minimal`, `code`, `complet`) plus custom profiles saved in `~/.config/accord/profiles.toml`, applied non-destructively with automatic `.bak_accord_*` backups.
- **Unified Windows + WSL MCP Matrix & Zombie Cleaner**: reads Claude Code, Codex, Gemini / Antigravity, OpenCode, Cursor, and Grok Build simultaneously; measures per-tool token weight & latency; detects and cleans duplicate zombie MCP processes.
- **Built-in read-only meta-MCP server (`accord --mcp-stdio`)**: 6 read-only inspection tools.

## Downloads (`0.5.0`)

- **Windows x64 (ZIP · 3.7 MB)**: https://outilsia.fr/download/accord/0.5.0/windows
- **Windows x64 Portable (EXE · 8.2 MB)**: https://outilsia.fr/download/accord/0.5.0/windows-portable
- **Linux x64 (tar.gz · 5.7 MB)**: https://outilsia.fr/download/accord/0.5.0/linux
- **SHA-256 & manifest**: https://outilsia.fr/static/downloads/accord/0.5.0/SHA256SUMS.txt

> Note: Windows executables are not Authenticode-signed yet; verify checksums against `SHA256SUMS.txt`.

---

Built in France by Chris Drakkeng — **OutilsIA** ([outilsia.fr](https://outilsia.fr)), the software brand of [ScoreZenith](https://scorezenith.com).
