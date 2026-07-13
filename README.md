<div align="center">

# Insidious Fiddler

**Software engineer building systems, developer tools, and self-hosted infrastructure.**

I work mostly in Go, Rust, Zig, and TypeScript, usually somewhere near Linux,
networks, runtimes, or data.

</div>

## What I build

I like software that sits at the seams: runtimes that make concurrency easier,
parsers for undocumented formats, infrastructure people can run themselves,
and developer tools that turn awkward workflows into dependable ones.

My current work centers on:

- systems programming, language runtimes, compilers, and native tooling
- self-hosted services and developer infrastructure
- game server administration, replay formats, and simulation tooling
- practical AI tooling that stays observable and under the user's control

## Selected projects

| Project | What it does | Core stack |
| --- | --- | --- |
| [zgt](https://github.com/Codycody31/zgt) | M:N runtime for stackful, cooperatively scheduled tasks, with structured cancellation, synchronization, native networking, `std.Io`, and a versioned C ABI | Zig |
| [gobullmq](https://github.com/Codycody31/gobullmq) | Redis-backed job queue pinned to BullMQ v4.12.2, allowing Go and Node.js processes to share queues and workers | Go, Redis, Lua |
| [Squad Aegis](https://github.com/Codycody31/squad-aegis) | Control plane for multiple Squad servers with RBAC, RCON, audit trails, workflows, and an extensible plugin model | Go, Vue, Nix |
| [squadreplay](https://github.com/Codycody31/squad-replay) | Library-first parser and CLI for Squad UE5 replay files, including typed JSON and binary bundle formats | Rust |
| [tokr](https://github.com/Codycody31/tokr) | Local usage ledger for Codex and Claude Code that tracks models, tokens, sessions, and cost without copying conversation content | Rust, SQLite |
| [nc-bfcc](https://github.com/Codycody31/nc-bfcc) | Brainfuck-to-x86-64 compiler written in NC Lang that emits statically linked ELF binaries directly | NC Lang, x86-64 |

## Elsewhere

- [nproc.asm](https://github.com/Codycody31/nproc.asm), a GNU-compatible `nproc` implementation in Linux x86-64 assembly
- [AssemblyWebServer](https://github.com/Codycody31/AssemblyWebServer), a small HTTP server written in x86-64 assembly
- [samsung-tv-rs](https://github.com/Codycody31/samsung-tv-rs), an async Rust library for discovering and controlling Samsung TVs
- [llmbench](https://github.com/Codycody31/llmbench), a compact load tester for OpenAI-compatible and Ollama chat endpoints

## Toolbox

**Languages:** Go, Rust, Zig, TypeScript, JavaScript, C/C++, Python, and x86-64 assembly

**Systems and infrastructure:** Linux, Nix, Docker, Redis, PostgreSQL, SQLite,
S3-compatible storage and Git-based delivery

**Recurring interests:** compilers, runtimes, networking, self-hosting,
observability, developer experience, game tooling, and flight simulation
