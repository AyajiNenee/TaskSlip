# TaskSlip

**轻量、零打扰的 macOS 原生顶部悬浮小时任务条，专为 AI Agent 协同专注学习打造。**

![macOS](https://img.shields.io/badge/macOS-13.0%2B%20Apple%20Silicon-007AFF?style=flat-square&logo=apple)
![SwiftUI](https://img.shields.io/badge/SwiftUI%20%2B%20AppKit-Pure%20Native-34C759?style=flat-square&logo=swift)
![License](https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square)

---

## 核心特性

- **全天候常驻菜单栏（`LSUIElement`）**：纯原生 SwiftUI + AppKit（约 1.2 MB），零 Electron 负担；支持 `compact` / `expanded` / `mini` 三种显示模式、自定义吸附位置与专注倒计时。
- **跨项目独立管理**：不同学习科目或开发项目各自维护独立 JSON 清单（`~/Library/Application Support/TaskSlip/`），互不覆盖，1 秒内热重载。
- **4 种 AI Agent 原生接入通道**：
  1. **全局 CLI**（`taskslip`）：支持终端的任意 Agent 一行命令推任务、切项目、勾步骤、开倒计时，未启动时自动拉起 App。
  2. **本机回环 HTTP API**（`127.0.0.1:17321`）：毫秒级状态读写与控制。
  3. **全局 stdio MCP Server**（`taskslip-mcp`）：开箱接入 Antigravity / Claude / Codex / Hermes 等客户端。
  4. **JSON 热重载**：直接编辑项目任务 JSON 即刻生效。
- **与百题斩联动**：配合 [Baitizhan](https://github.com/azaleakita/Baitizhan) 实现「小时复习计划 ↔ 对应章节题库」自动同步。

---

## 快速开始

### 方式一：直接下载成品安装包（推荐）
前往本仓库右侧 **[Releases](../../releases)** 下载 `TaskSlip-2.4-arm64.dmg`，打开后将 `TaskSlip.app` 拖入 `/Applications` 即可。

> **提示**：应用为本地 Ad-hoc 签名，首次打开若提示“无法验证开发者”，请在 `/Applications` 中对 `TaskSlip.app` **右键 → 打开**。

### 方式二：从源码编译（macOS 13.0+，Apple Silicon）
需要 Apple Command Line Tools（`xcode-select --install`）：
```bash
# 编译 TaskSlip.app
bash build.sh

# （可选）打包为 DMG 安装镜像
bash package_dmg.sh
```

### 安装全局 CLI 与 MCP 软链
```bash
mkdir -p ~/.local/bin
ln -sf "/Applications/TaskSlip.app/Contents/Resources/bin/taskslip" ~/.local/bin/taskslip
ln -sf "/Applications/TaskSlip.app/Contents/Resources/bin/taskslip_mcp.py" ~/.local/bin/taskslip-mcp
```

---

## AI Agent 接入指南

详见 [AGENT_INTEGRATION.md](./AGENT_INTEGRATION.md)（包含 CLI 命令速查、HTTP API 文档与 Claude / Codex / Antigravity 的 MCP 配置片段）。

---

## 开源协议

基于 [MIT License](./LICENSE) 开源。
