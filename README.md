# Boutros Tawaifi

**Senior full-stack engineer | Real-time data | TypeScript, Node.js, React, Go**

[Portfolio and CVs](https://btawaifi-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/boutros-tawaifi) · boutros.m.tawaifi@gmail.com

I own Orbit Sports Data’s live football and basketball platform end to end (at Orbit since 2021).

- 17,000+ matches and 13M+ match events recorded across 70+ countries
- 100+ active reporters a month
- 70–150 ms API request/response; 95% of event saves complete in 51 ms or less on the server
- 3,000+ automated tests on the core API

Customer feeds go out over REST, WebSocket and RabbitMQ, and a Go and Node.js pipeline records live market data.

Orbit’s code is private. The projects below are public.

## Selected engineering work

### [Codebase MCP Bridge](https://github.com/BTawaifi/codebase-mcp-bridge) [![CI](https://github.com/BTawaifi/codebase-mcp-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/BTawaifi/codebase-mcp-bridge/actions/workflows/ci.yml)
A Model Context Protocol server that gives AI coding tools controlled access to a repository: batched search and read, patches with rollback, Git, and allowlisted validation, over stdio or OAuth-protected HTTP. Tested in CI on Node 22 and 24.

### [Audio DeSilencer](https://github.com/BTawaifi/Audio-DeSilencer)
A Python package and CLI that shortens long silent pauses in audio without re-processing what is kept. Installable with `pip`, with configurable thresholds and FFmpeg-backed format support. 28 stars on GitHub.

### FreeSpace Open (C++ game engine)
[4 merged pull requests](https://github.com/scp-fs2open/fs2open.github.com/pulls?q=is%3Apr+author%3ABTawaifi+is%3Amerged):
- an On Ship Damage script hook;
- afterburner cooldowns on the mission clock;
- no pause on lost focus in noninteractive runs;
- equality on the subsystem scripting handle.

3 more are open: a [headless fixed-step simulation mode](https://github.com/scp-fs2open/fs2open.github.com/pull/7897), seeded RNG for repeatable runs, and a [parallel batch runner](https://github.com/scp-fs2open/fs2open.github.com/pull/7898).

### [PaneInk](https://github.com/BTawaifi/PaneInk-Releases)
Drawing overlay for annotating apps, released for Windows, Linux, macOS and Android 16+. The desktop builds have pressure-sensitive vector ink, click-through control and monitor-aware snapshots copied to the clipboard. Written in .NET.

### [FreeSpace RTS: Fleet Command](https://github.com/BTawaifi/RTS-fleet-command)
A real-time fleet-command mod for FreeSpace Open, written in Lua: up to 12 AI or player factions, capital-ship and fighter piloting, a station economy, and AI tuned from hundreds of headless replays. Released on GitHub.
