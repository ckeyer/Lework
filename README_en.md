<div align="center">

<!--
  Asset notes:
  - Badges (license / go / web / website): self-contained SVGs bundled in the repo at docs/images/badges/ — no external network dependency.
  - Logo: docs/images/logo.png (original source: docs/images/logo.svg).
-->
<img src="./docs/images/logo.png" width="120" height="120" alt="Lework" />

# Lework

All your machines' AI coding assistants, in one window — phone included.

> **Current stage serves individual users: single-user, multi-node.**

[![License](./docs/images/badges/license.svg)](./LICENSE)
![Go](./docs/images/badges/go.svg)
![Web](./docs/images/badges/web.svg)
[![Website](./docs/images/badges/website.svg)](https://lework.ai/)

**Contents** · [What is Lework](#what-is-lework) · [What you can do](#what-you-can-do) · [Download](#download) · [Quick Start](#quick-start) · [Troubleshooting](#troubleshooting) · [Documentation](#documentation) · [Contributing](#contributing) · [Community & Support](#community--support) · [License](#license)

</div>

---

## What is Lework

Lework lets you manage OpenCode / Codex on several machines from one place:

- Install `lework agent` on each machine; it starts and supervises the local coding assistant;
- The mobile app and desktop app show every machine, project, and session, so you can send tasks, follow progress, and handle approvals from anywhere;
- Machines open no inbound ports and need no SSH — the agent connects outbound.

**Who it is for**: individual developers and researchers with two or more machines (laptop, workstation, server); people who want to follow a home machine's tasks from their phone; anyone tired of one terminal window per machine.

**What it is not**: Lework does not run AI itself, and it does not keep a second copy of session state. How a task runs, and what its messages and diffs look like, come from the owning engine.

## What you can do

| What you want | What Lework gives you |
|---|---|
| See all machines in one place | Machine list, online status, projects, recent sessions |
| Send tasks anytime | Create sessions from mobile or desktop, pick a machine and project directory |
| Stop watching the screen | Live messages, tool calls, permission approvals; approvals can push |
| See what changed | Diff, file browsing and download, session-level terminal |
| Run on a schedule | Scheduled tasks that fire automatically |
| Work across machines | One project aggregated across checkouts on different machines |

## Download

The current stable version is **v0.18.7**. The latest version number is always in
[LATEST.txt](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/LATEST.txt).
To fetch another version, replace `0.18.7` in the links below. All artifacts are also on
[GitHub Releases](https://github.com/insmtx/lework/releases/latest).

### Desktop app

| Platform | Installer |
|---|---|
| macOS (Apple silicon) | [Lework-0.18.7-mac-arm64.dmg](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/darwin/arm64/Lework-0.18.7-mac-arm64.dmg) |
| macOS (Intel) | [Lework-0.18.7-mac-x64.dmg](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/darwin/x64/Lework-0.18.7-mac-x64.dmg) |
| Windows x64 | [Lework-0.18.7-win-x64.exe](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/win32/x64/Lework-0.18.7-win-x64.exe) |
| Linux x64 | [Lework-0.18.7-linux-amd64.deb](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/linux/x64/Lework-0.18.7-linux-amd64.deb) |

### Mobile app (Android)

COS does not serve `.apk` files directly, so the Android build is distributed as a
zip; unzip it to install:

- [lework-android-0.18.7.zip](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/android/lework-android-0.18.7.zip)

### Server / node binary

A single-file program containing both `lework serve` (control plane) and `lework agent`
(node), with the control plane UI embedded. Each managed machine needs one copy.

| Platform | Archive |
|---|---|
| Linux amd64 | [lework-linux_amd64-0.18.7.tar.gz](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/server/lework-linux_amd64-0.18.7.tar.gz) |
| Linux arm64 | [lework-linux_arm64-0.18.7.tar.gz](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/server/lework-linux_arm64-0.18.7.tar.gz) |
| macOS arm64 | [lework-darwin_arm64-0.18.7.tar.gz](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/server/lework-darwin_arm64-0.18.7.tar.gz) |
| macOS amd64 | [lework-darwin_amd64-0.18.7.tar.gz](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/server/lework-darwin_amd64-0.18.7.tar.gz) |
| Windows amd64 | [lework-windows_amd64-0.18.7.zip](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/server/lework-windows_amd64-0.18.7.zip) |

Checksums: [0.18.7/SHA256SUMS.txt](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/SHA256SUMS.txt)

> A macOS binary downloaded from the internet may be blocked on first run. Use
> `xattr -d com.apple.quarantine ./lework`, or right-click and choose Open.

## Quick Start

First, install [OpenCode](https://opencode.ai/) (or Codex) on every machine you want to manage. Lework uses them to run tasks.

### Option 1: Use the official control plane (recommended for first-time users)

No database or message queue to deploy. Install the clients and the agent, and you are ready.

1. **Install a client**: the Android app on your phone, or the desktop app on your computer.
2. **Install the node binary**: download and unpack the server / node archive on each managed machine to get `lework`.
3. **Start the agent**:

   ```bash
   ./lework agent
   ```

   It connects to the official control plane automatically. On first start it prints a QR code and a 5-digit pairing code.
4. **Pair the machine**: open the app or desktop client, sign up or sign in (control plane address: `http://le.ckeyer.com`), then scan the code or enter the pairing code to add the machine to your account.
5. **Start using it**: in the client, pick a machine → pick a project directory → describe the task. Messages, tool calls, approvals, and diffs all come back to the client.

> If the logs scroll past the QR code, run `./lework agent claim` to print it again.

### Option 2: Self-host the control plane

For users who want their data on their own server. You need a machine that can run PostgreSQL and NATS with JetStream enabled.

1. **Prepare the dependencies**: PostgreSQL and NATS with JetStream; note their addresses.
2. **Start the control plane**: unpack the server / node archive on the server, then run:

   ```bash
   ./lework serve \
     --listen 127.0.0.1:8787 \
     --nats-url nats://127.0.0.1:4222 \
     --database-url postgres://lework@127.0.0.1:5432/lework
   ```

3. **Sign in**: open `http://127.0.0.1:8787/` in a browser. An empty database creates the administrator `admin` / `admin123` on first start; change that password first.
4. **Add other machines**: install the same program on each machine and start the agent pointing at your control plane:

   ```bash
   ./lework agent --control-plane-url ws://127.0.0.1:8787/api/agent/connect
   ```

5. **Pair**: use the same QR code / pairing code flow as Option 1 to add the machine to your account.

Remote access, reverse proxy, autostart, and more configuration: [Control plane operations](docs/operations/control-plane.md).

## Troubleshooting

- Install, startup, connection, or pairing failures: start with the [troubleshooting guide](docs/operations/troubleshooting.md);
- Mobile pages, notifications, and updates: [Android app](docs/operations/mobile.md);
- Still stuck: ask on [GitHub Issues](https://github.com/insmtx/lework/issues) with your OS, version, and logs.

## Documentation

| Document | Content |
|---|---|
| [docs/product/overview.md](docs/product/overview.md) | Product positioning and core concepts |
| [docs/product/roadmap.md](docs/product/roadmap.md) | I0–I5 roadmap and exit criteria |
| [docs/product/current-limitations.md](docs/product/current-limitations.md) | Current capability boundary (I1-B) |
| [docs/architecture/overview.md](docs/architecture/overview.md) | Target architecture |
| [docs/architecture/as-built.md](docs/architecture/as-built.md) | As-built baseline |
| [docs/architecture/agent-runtime.md](docs/architecture/agent-runtime.md) | lework agent and OpenCode boundary |
| [docs/operations/control-plane.md](docs/operations/control-plane.md) | Install, startup, browser protocol |
| [docs/operations/mobile.md](docs/operations/mobile.md) | Mobile pages, login, pairing, push, updates |
| [docs/operations/troubleshooting.md](docs/operations/troubleshooting.md) | Troubleshooting |
| [docs/operations/release.md](docs/operations/release.md) | Releases and download artifact layout |
| [docs/operations/project-structure.md](docs/operations/project-structure.md) | Repository structure index |
| [docs/README.md](docs/README.md) | Documentation rules and index |
| [docs/frontend/overview.md](docs/frontend/overview.md) | Control-plane frontend architecture |
| [lework.ai](https://lework.ai/) | Lework website |

## Contributing

We welcome all forms of contribution — Issues, documentation, code, and usage feedback.

- **File an Issue**: report bugs or suggest features at [GitHub Issues](https://github.com/insmtx/lework/issues);
- **Submit a PR**: read [CONTRIBUTING.md](CONTRIBUTING.md) first, then fork, branch, and open a pull request;
- **Development conventions**: before you start, read [AGENTS.md](AGENTS.md) at the repo root (repository structure, engineering and code conventions).

## Community & Support

- Usage questions / bug reports: [GitHub Issues](https://github.com/insmtx/lework/issues)
- Feature requests & discussions: [GitHub Discussions](https://github.com/insmtx/lework/discussions)
- Official website: [lework.ai](https://lework.ai/)

## License

Lework is licensed under the **[Lework Open Source License](./LICENSE)**: based on Apache License 2.0, with additional commercial-use conditions (the English text is legally binding). For specific cases such as multi-tenant SaaS, the LOGO and copyright information, contact the maintainer for a commercial license — see the LICENSE file for details.
