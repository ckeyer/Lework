<div align="center">

<!--
  素材说明：
  - badge（license / go / web / website）：仓库内置自包含 SVG，见 docs/images/badges/，不依赖外网。
  - logo：docs/images/logo.png（原始素材见 docs/images/logo.svg）。
-->
<img src="./docs/images/logo.png" width="120" height="120" alt="Lework" />

# Lework

把多台电脑上的 AI 编码助手，收进一个手机也能用的窗口。

> **当前阶段面向个人用户：单用户、多节点。**

[![License](./docs/images/badges/license.svg)](./LICENSE)
![Go](./docs/images/badges/go.svg)
![Web](./docs/images/badges/web.svg)
[![Website](./docs/images/badges/website.svg)](https://lework.ai/)

**目录** · [Lework 是什么](#lework-是什么) · [能做什么](#能做什么) · [下载](#下载) · [快速开始](#快速开始) · [遇到问题](#遇到问题) · [相关文档](#相关文档) · [贡献指南](#贡献指南) · [社区与支持](#社区与支持) · [许可证](#许可证)

</div>

---

## Lework 是什么

Lework 让你在一个地方管理多台电脑上的 OpenCode / Codex：

- 每台电脑装一个 `lework agent`，由它启动并照看本机的编码助手；
- 手机 App 和电脑客户端都能看到所有电脑、项目和会话，随时派任务、看进度、处理审批；
- 电脑不需要开放端口，也不需要 SSH，agent 会主动连出去。

**适合谁**：有两台以上电脑（笔记本、工作站、服务器）的个人开发者或研究者；想在外面用手机跟进家里机器的任务；不想为每台机器各开一个终端窗口。

**它不做什么**：Lework 不自己运行 AI，也不保存一份独立的会话状态。任务怎么执行、消息和 Diff 长什么样，都以对应的执行引擎为准。

## 能做什么

| 你想要的 | Lework 提供 |
|---|---|
| 一个地方看所有电脑 | 电脑列表、在线状态、项目与最近会话 |
| 随时派任务 | 在手机或电脑客户端新建会话，选电脑和项目目录 |
| 不用一直盯着 | 实时消息、工具调用、权限审批，审批可推送 |
| 看改了什么 | Diff、文件浏览与下载、会话内终端 |
| 按计划执行 | 定时任务，到点自动运行 |
| 跨机器整理 | 同一项目聚合到不同电脑上的检出目录 |

## 下载

当前稳定版为 **v0.18.7**，最新版本号以
[LATEST.txt](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/LATEST.txt) 为准。
换版本时把链接里的 `0.18.7` 替换成目标版本即可；也可以从
[GitHub Releases](https://github.com/insmtx/lework/releases/latest) 下载全部产物。

### 电脑客户端

| 平台 | 安装包 |
|---|---|
| macOS（Apple 芯片） | [Lework-0.18.7-mac-arm64.dmg](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/darwin/arm64/Lework-0.18.7-mac-arm64.dmg) |
| macOS（Intel） | [Lework-0.18.7-mac-x64.dmg](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/darwin/x64/Lework-0.18.7-mac-x64.dmg) |
| Windows x64 | [Lework-0.18.7-win-x64.exe](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/win32/x64/Lework-0.18.7-win-x64.exe) |
| Linux x64 | [Lework-0.18.7-linux-amd64.deb](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/linux/x64/Lework-0.18.7-linux-amd64.deb) |

### 手机客户端（Android）

COS 不直接提供 `.apk`，Android 安装包以 zip 分发，解压后安装：

- [lework-android-0.18.7.zip](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/android/lework-android-0.18.7.zip)

### 服务端 / 节点程序

单文件程序，同时包含 `lework serve`（控制面）和 `lework agent`（节点），控制面界面已内嵌。
每台要管理的电脑都需要一份。

| 平台 | 包 |
|---|---|
| Linux amd64 | [lework-linux_amd64-0.18.7.tar.gz](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/server/lework-linux_amd64-0.18.7.tar.gz) |
| Linux arm64 | [lework-linux_arm64-0.18.7.tar.gz](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/server/lework-linux_arm64-0.18.7.tar.gz) |
| macOS arm64 | [lework-darwin_arm64-0.18.7.tar.gz](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/server/lework-darwin_arm64-0.18.7.tar.gz) |
| macOS amd64 | [lework-darwin_amd64-0.18.7.tar.gz](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/server/lework-darwin_amd64-0.18.7.tar.gz) |
| Windows amd64 | [lework-windows_amd64-0.18.7.zip](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/server/lework-windows_amd64-0.18.7.zip) |

校验和：[0.18.7/SHA256SUMS.txt](https://leros-1395325824.cos.ap-beijing.myqcloud.com/application/0.18.7/SHA256SUMS.txt)

> macOS 从网上下载的二进制首次运行可能被拦截，可执行 `xattr -d com.apple.quarantine ./lework`，或右键选择打开。

## 快速开始

开始前，请先在每台要管理的电脑上安装好 [OpenCode](https://opencode.ai/)（或 Codex）。Lework 通过它们执行任务。

### 方式一：使用官方控制面（推荐第一次使用）

不需要自己部署数据库和消息队列，装好客户端和 agent 就能用。

1. **安装客户端**：手机装 Android 包，或电脑装桌面端。
2. **安装节点程序**：在每台要管理的电脑上下载并解压「服务端 / 节点程序」，得到 `lework`。
3. **启动 agent**：

   ```bash
   ./lework agent
   ```

   它会自动连接官方控制面。第一次启动会打印二维码和 5 位配对码。
4. **配对电脑**：打开 App 或桌面端，注册/登录账号（控制面地址填 `http://le.ckeyer.com`），扫码或输入配对码，把这台电脑加入账号。
5. **开始使用**：在客户端里选电脑 → 选项目目录 → 描述任务。消息、工具调用、审批和 Diff 都会回到客户端里。

> 二维码被日志刷掉时，运行 `./lework agent claim` 会重新打印。

### 方式二：自己部署控制面

适合想把数据放在自己服务器上的用户。需要一台能运行 PostgreSQL 和 NATS（启用 JetStream）的机器。

1. **准备依赖**：PostgreSQL 与启用 JetStream 的 NATS，记下连接地址。
2. **启动控制面**：在服务器上解压「服务端 / 节点程序」后运行：

   ```bash
   ./lework serve \
     --listen 127.0.0.1:8787 \
     --nats-url nats://127.0.0.1:4222 \
     --database-url postgres://lework@127.0.0.1:5432/lework
   ```

3. **登录**：浏览器打开 `http://127.0.0.1:8787/`。空库首次启动会创建管理员 `admin` / `admin123`，请先修改密码。
4. **接入其他电脑**：在其他电脑上安装同一份程序并启动 agent，指向你的控制面：

   ```bash
   ./lework agent --control-plane-url ws://127.0.0.1:8787/api/agent/connect
   ```

5. **配对**：用和方式一相同的扫码/配对码流程，把电脑加入账号。

远程访问、反向代理、开机自启和更多配置见 [控制面运维](docs/operations/control-plane.md)。

## 遇到问题

- 安装、启动、连接、配对失败：先看 [排障文档](docs/operations/troubleshooting.md)；
- 手机端页面、通知与升级：[Android 手机端](docs/operations/mobile.md)；
- 仍无法解决：到 [GitHub Issues](https://github.com/insmtx/lework/issues) 提问，附上系统、版本和日志。

## 相关文档

| 文档 | 内容 |
|---|---|
| [docs/product/overview.md](docs/product/overview.md) | 产品定位与核心概念 |
| [docs/product/roadmap.md](docs/product/roadmap.md) | I0–I5 路线与退出标准 |
| [docs/product/current-limitations.md](docs/product/current-limitations.md) | 当前能力边界（I1-B） |
| [docs/architecture/overview.md](docs/architecture/overview.md) | 目标架构 |
| [docs/architecture/as-built.md](docs/architecture/as-built.md) | 当前实现基线 |
| [docs/architecture/agent-runtime.md](docs/architecture/agent-runtime.md) | lework agent 与 OpenCode 边界 |
| [docs/operations/control-plane.md](docs/operations/control-plane.md) | 安装、启动、浏览器协议 |
| [docs/operations/mobile.md](docs/operations/mobile.md) | 移动端页面、登录、配对、推送与升级 |
| [docs/operations/troubleshooting.md](docs/operations/troubleshooting.md) | 排障 |
| [docs/operations/release.md](docs/operations/release.md) | 发版与下载产物布局 |
| [docs/operations/project-structure.md](docs/operations/project-structure.md) | 仓库结构索引 |
| [docs/README.md](docs/README.md) | 文档规范与索引 |
| [docs/frontend/overview.md](docs/frontend/overview.md) | 控制面前端架构 |
| [lework.ai](https://lework.ai/) | Lework 官网 |

## 贡献指南

我们欢迎各种形式的贡献——Issue、文档、代码、使用反馈。

- **提 Issue**：前往 [GitHub Issues](https://github.com/insmtx/lework/issues) 报告缺陷或提出功能建议；
- **提 PR**：先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，按其中的流程 Fork、建分支、提交变更；
- **开发约定**：动手前请阅读根目录 [AGENTS.md](AGENTS.md)（仓库结构、工程与代码规范）。

## 社区与支持

- 使用问题 / 缺陷报告：[GitHub Issues](https://github.com/insmtx/lework/issues)
- 功能需求与讨论：[GitHub Discussions](https://github.com/insmtx/lework/discussions)
- 产品官网：[lework.ai](https://lework.ai/)

## 许可证

Lework 依据 **[Lework Open Source License](./LICENSE)** 授权：以 Apache License 2.0 为基础，附加若干商业使用条件（英文文本具有法律效力）。涉及多租户 SaaS、LOGO 与版权信息等特定情形时，需联系维护者取得商业许可，详见 LICENSE 文件。
