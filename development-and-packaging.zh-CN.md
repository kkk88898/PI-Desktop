# 开发、打包、模型与扩展指南

本指南对应仓库 `0.24.0` 版本。除非特别说明，命令均在仓库根目录执行。升级上游版本后，请重新核对 `package.json`、`apps/desktop/package.json` 和[发布手册](docs/spec/06-delivery/06-release-runbook.md)。[English version](development-and-packaging.md)。

## 1. 环境准备与启动

需要 Node.js `>=22.19`、pnpm `>=10`（仓库的 `packageManager` 固定为 pnpm `12.8.1`）、带 Cargo 的稳定版 Rust 工具链，以及目标操作系统的构建工具。安装包包含原生 Rust Host 程序和 Electron 原生依赖，建议分别在 Windows、macOS、Linux 原生环境构建，不要假定跨系统打包的产物可直接运行。

首次拉取代码后执行：

```bash
corepack enable
pnpm install
cargo build -p host-core
pnpm build:js
pnpm dev
```

`pnpm dev` 启动桌面开发环境；其 `predev` 脚本会构建工作区依赖和 Rust Host。首次运行可能下载 Electron。需要快速生成未安装的生产模式目录时，可运行 `pnpm pack`：它会构建依赖、Release 版 Rust Host、Agent Sidecar 和 Electron 代码，再调用 electron-builder 的 `--dir` 模式。产物位于 `apps/desktop/release/`。

常用检查：

```bash
pnpm typecheck
pnpm lint
pnpm test
```

`pnpm test` 还会运行 `cargo test -p host-core`。改动范围较小时，先执行受影响包的检查；验证和 worktree 规则见 [AGENTS.md](AGENTS.md)。

## 2. 桌面端打包

准备好工具链后，在**对应的原生操作系统**执行命令。下表依据 `apps/desktop/package.json`，各命令会自行构建 Release 版 Rust Host 和 Agent Sidecar。分发前应检查实际生成文件。

| 构建系统 | 命令 | 配置的格式 | 产物目录 |
| --- | --- | --- | --- |
| Windows x64 | `pnpm --filter @pi-desktop/desktop dist:win` | NSIS 安装程序、ZIP、便携版 EXE | `apps/desktop/release/` |
| macOS 原生 arm64 或 x64 | `pnpm --filter @pi-desktop/desktop dist:mac` | DMG、ZIP | `apps/desktop/release/` |
| Linux 原生架构 | `pnpm --filter @pi-desktop/desktop dist:linux` | AppImage、DEB、RPM | `apps/desktop/release/` |

### Windows 打包

安装带 MSVC 目标的 Windows Rust 工具链和对应的 Visual Studio C++ 构建工具。安装项目依赖前，先确认 `node --version`、`pnpm --version`、`cargo --version` 均可执行。Windows 脚本会调用 `scripts/build-desktop-release.mjs win`，当前配置的目标架构为 x64。应在干净的 Windows 环境验证 NSIS 安装、首次启动、Rust Host 启动、模型连接与更新行为。ZIP 和便携版 EXE 也已配置，但安装与更新行为不同于 NSIS。

### macOS 打包

Apple Silicon 产物在 arm64 Mac 构建，Intel 产物在 x64 Mac 构建。本地 `dist:mac` 带有 `--publish never`；未签名产物适合开发验证，不等于可公开分发的签名版本。[发布手册](docs/spec/06-delivery/06-release-runbook.md)说明了 `scripts/release-macos.sh` 的 Developer ID 签名、公证流程及环境变量。不要将签名凭据写入仓库。还应检查 Rust 二进制与 Electron 产物架构一致，并在干净的 Mac 上验证 Gatekeeper 行为。

### Linux 打包

在装有 Rust、Electron 及 Rust crate 所需原生库的 Linux 主机上构建。`dist:linux` 目标格式为 AppImage、DEB、RPM。分别在对应发行版环境验证桌面集成、权限、Host 启动及原生依赖。[发布手册](docs/spec/06-delivery/06-release-runbook.md)覆盖项目的 x64 与 arm64 发布通道；本地构建默认面向当前主机架构，除非发布通道明确准备了另一架构的原生构建机。

## 3. Web 访问

仓库中的 WebUI 是**依附正在运行的桌面端的局域网界面**，不是可单独部署的云端 Web 应用。先启动桌面端，进入**设置 → 系统 → 局域网 WebUI**，选择私有 IPv4 网卡或回环地址及端口并启用。然后在桌面端选择**添加设备**，在浏览器打开显示的地址，输入一次性配对码。配对码最长有效五分钟。配对有效期间浏览器可重连；桌面端停止后 WebUI 不可用。

局域网 WebUI 当前使用选定本地网卡上的明文 HTTP，不应直接暴露到公网。工具操作遵循桌面会话的权限策略；Plan 和 Goal 审批仍在桌面端完成。配对、设备移除、权限与功能范围见 [WebUI 产品规格](docs/spec/01-product/03-lan-webui-mvp.md)。独立公网 Web 服务需要另行设计架构与安全边界。

## 4. 对接模型

在桌面端的服务商／模型设置中选择内置服务商，或创建兼容接口的自定义服务商；填写接口地址和凭据，测试连接，选择模型，再设为默认模型或在会话中切换。凭据应通过应用的凭据流程录入，不要提交到项目仓库或写进 Skill。模型名称与能力会变化，固定模型目录发布前应向服务商核对。

本项目首版只使用 DeepSeek 时，选择内置 DeepSeek 服务商，配置 API Key，接口地址为 `https://api.deepseek.com`。仓库已有 `deepseek-flash` 和 `deepseek-v4-pro` 的模型支持。建议先用 `deepseek-flash` 验证流式对话和需要权限确认的工具任务，再按需启用 `deepseek-v4-pro`。模型 ID 与地址见 [DeepSeek API 文档](https://api-docs.deepseek.com/guides/codex)。新部署不要使用已退役的 `deepseek-chat`、`deepseek-reasoner` 名称。若要求界面及运行时**只能**选择 DeepSeek，仍需修改产品代码；未修改的上游桌面端保留其他服务商。

接入自定义 OpenAI 兼容网关时，按网关文档填写 Base URL、API 风格、密钥、模型 ID、上下文窗口、输出上限和工具／推理能力。作为 Agent 模型投入使用前，应验证流式输出、工具调用往返、取消和错误处理。仓库的规则见[服务商与模型规格](docs/spec/03-runtime/11-provider-model-system.md)。

## 5. Skill 与 Pi Extension

**Skill** 适合承载可复用的指令与工作流程。仓库支持的便捷方式是**插件 → 从模板新建插件 → `skill-pack`**。Skill 是带有名称和描述 front matter 的 Markdown 文件；插件清单将它列入 `contributes.skills`，并申请 `agent.prompt.inject` 权限。缺少该权限时 Skill 会被忽略。Agent 先获得简短目录，需要时再加载正文。每个插件最多贡献 32 个 Skill，单文件不超过 128 KiB，描述不超过 240 个字符。格式示例见[插件开发文档](docs/plugin-development.md#62-skill)。

当能力需要新增工具、钩子或命令时，使用 **Pi Extension**。在**插件**页面选择**导入 Pi Extension**，导入受支持的文件或目录。导入前按[插件开发文档](docs/plugin-development.md)核对支持的 `ExtensionAPI` 子集。Extension 可执行代码，需要明确的信任和权限；部署前先在开发环境验证。

## 6. 桌面插件

插件可添加面板、命令、Agent 工具、Skill、服务商、MCP 服务、主题和后台服务。插件由 `manifest.json`、可执行的 JavaScript 入口、可选的界面资源、贡献声明和最小权限组成。入口运行在独立 Node 进程中；面板运行在受沙箱保护的 Electron 窗口中。宿主 API 受权限控制，但插件进程直接使用的 Node API 并非操作系统级沙箱，因此只安装可信代码。

可在应用中通过**插件 → 从模板新建插件**创建。模板包括 `panel-basic`、`agent-tool-basic`、`skill-pack`、`full-demo`。也可以从仓库根目录使用 CLI：

```bash
pnpm --filter @pi-desktop/plugin-devkit... build
pnpm pi-plugin init panel-basic ../my-first-plugin --id local.my-first-plugin --name "My First Plugin"
pnpm pi-plugin check ../my-first-plugin
pnpm pi-plugin pack ../my-first-plugin
```

开发期间通过**插件 → 加载开发插件**载入目录；分发检查时通过**安装插件包**安装 `pack` 产生的 `.piplug`。包内必须包含编译后的 JavaScript 与资源，应用加载插件时不会编译 TypeScript 或安装依赖。插件 ID 应保持稳定，因为授权、设置和更新均以它为键。清单字段、权限、生命周期、打包和排错见[完整插件文档](docs/plugin-development.md)。

## 7. 交付前检查

分发产物前，确认干净安装后 Rust Host 与 Agent Sidecar 能启动；目标模型可以流式输出和调用工具；权限提示正常；会话重启后仍可读取；插件和 Skill 权限经过审核；文件与日志中没有 API Key、钉钉密钥或签名凭据。当前开发中的钉钉认证服务尚未接入桌面登录界面，在该集成和测试完成前，不应把上游桌面安装包描述为已支持钉钉登录。
