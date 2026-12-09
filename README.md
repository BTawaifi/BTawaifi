# Boutros Tawaifi

**Senior Full-Stack Engineer | Real-Time Data | TypeScript, Node.js, React, Go**

[Portfolio and CVs](https://btawaifi-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/boutros-tawaifi) · boutros.m.tawaifi@gmail.com

I own Orbit Sports Data’s live football and basketball platform from architecture to production (at Orbit since 2021): 50K+ reported matches across 70+ countries.

React apps handle live reporting and match analytics, and Angular tools support live coverage operations. Customer feeds go out over REST, WebSocket, and RabbitMQ.

Event-driven ingestion detects duplicates with Redis and reconciles provider corrections against match state. A Go and Node.js pipeline stores live market snapshots in PostgreSQL/TimescaleDB. Replay tooling reruns captured provider updates under simulated network failures before release, and I handle AWS releases, database migrations, and production troubleshooting.

Orbit’s code is private. The projects below are public.

## Selected engineering work

### [Codebase MCP Bridge](https://github.com/BTawaifi/codebase-mcp-bridge) [![CI](https://github.com/BTawaifi/codebase-mcp-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/BTawaifi/codebase-mcp-bridge/actions/workflows/ci.yml)
A TypeScript Model Context Protocol server that gives AI coding tools controlled access to a repository: batched search and read, patches with rollback, Git, and allowlisted validation, over stdio or OAuth-protected HTTP. Tested in CI on Node 22 and 24.

### [Audio DeSilencer](https://github.com/BTawaifi/Audio-DeSilencer)
A Python package and CLI that shortens long silent pauses in audio without re-processing what is kept. Installable with `pip`, with configurable thresholds and FFmpeg-backed format support. 28 stars on GitHub.

### [PaneInk](https://github.com/BTawaifi/PaneInk-Releases)
Drawing overlay for annotating apps, released for Windows, Linux, macOS and Android 16+. The desktop builds have pressure-sensitive vector ink, click-through control and monitor-aware snapshots copied to the clipboard. Written in .NET.
