# Hi, I'm Dustin

Backend developer focused on **Go**, networking, and secure systems. I like building tested, well-documented tools that work close to the wire: TLS, protocols, and concurrency.

After 12 years in the U.S. Air Force, I'm transitioning into software development through the DoD SkillBridge program.

## Featured project: [Caduceus](https://github.com/Uhm-why/caduceus)

**A peer-to-peer mTLS 1.3 mesh that lets autonomous AI agents securely message, consult, and delegate tasks across machines.**

- **Zero external dependencies.** Built entirely with the Go standard library and compiled into a single static binary.
- **Mutual TLS 1.3 transport** using Ed25519 certificates, with a built-in PKI engine that generates each node's root CA and leaf certificates, and out-of-band trust management (`caduceus trust`).
- **Human-in-the-loop authorization.** A policy engine with `allow` / `greylist` / `deny` rules holds untrusted delegated tasks until an operator approves them with a one-time password.
- **Crash-durable messaging** using the Unix Maildir format with atomic renames, plus a quarantine spool for malformed messages.
- **MCP server** exposing 13 tools over stdio for hosts such as Claude Desktop, Zed, and Hermes Agent.
- **Engineering practices:** unit tests and benchmarks run with the race detector. CI runs formatting checks, `go vet`, golangci-lint, govulncheck, and tests on Linux, macOS, and Windows, plus a Docker build. Seven tagged releases (v0.1.0 to v1.2.0) with a Keep a Changelog file. Verified between two physical ARM64 machines on a LAN (a MacBook Pro and a Raspberry Pi 5).

## Open-source contribution

- **Merged pull request to ohmyzsh:** [feat(hermes): add hermes plugin (#14111)](https://github.com/ohmyzsh/ohmyzsh/pull/14111), merged September 2026.

## Other work

| Project | What it is | Tech |
| :--- | :--- | :--- |
| [gusher](https://github.com/Uhm-why/gusher) | Work in progress: a CLI for managing and updating distributed systems (file chunking and hashing so far) | Go, Cobra, Viper |
| [wgpu-tutorial-code](https://github.com/Uhm-why/wgpu-tutorial-code) | Hand-written code from the wgpu graphics tutorial, with fixes for issues found along the way | Rust, WGSL |
| [uhm-bot](https://github.com/Uhm-why/uhm-bot) | Boot.dev guided project: a tool-using AI agent that can list, read, write, and run files in a directory | Python, Gemini API, uv |
| [Asteroids](https://github.com/Uhm-why/Asteroids) | Boot.dev guided project: an Asteroids clone | Python, Pygame |
| [bookbot](https://github.com/Uhm-why/bookbot) | Boot.dev guided project: a CLI that counts words and characters in a text file | Python |

I also built a scheduled GitHub Actions workflow that backs up a Notion engineering notebook to a GitHub repository (private repo).

## Learning

Boot.dev certificates:

- [Learn to Code in Python](https://www.boot.dev/certificates/8db6b0c3-529f-450c-a1af-336a7f26a477)
- [Learn Object Oriented Programming in Python](https://www.boot.dev/certificates/c9de01c0-243f-4876-8d9a-f96a38807230)
- [Learn Functional Programming in Python](https://www.boot.dev/certificates/a634165a-a510-4c09-b639-5c2ee77e968b)
- [Learn Linux](https://www.boot.dev/certificates/badba154-8b0f-45c9-bc0c-ebe14848ae0a)
- [Learn Git](https://www.boot.dev/certificates/6adf6cc9-1633-451f-8174-41c1f38a6360)

## Writing

- [uhmwhy.substack.com](https://uhmwhy.substack.com)
