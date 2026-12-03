# DPM Desktop 1.0.2 Preview · Build 4

发布于 2026-12-03，适用于 Apple Silicon（arm64）、macOS 15.0 或更新版本。

## 更新内容

- 正式 Logo 及 macOS App 图标。
- 默认 MCP 服务器名称：`dpm-desktop`；Bearer 环境变量引用：`DPM_DESKTOP_TOKEN`。
- 改进 Codex 一键配置及回读验证，区分新增、复用、冲突和失败，不覆盖不匹配的同名配置。
- 保留原版 MCP v0.5.0 和 94 项工具，业务 handler 未修改。
- 保留 1.0.1 的本地访问令牌机制；本机历史配置清理是开发设备迁移，不是安装后自动删除用户的其他配置。

## 验证与下载

- 本机安装、自动启动、Codex 原生连接及读取、94 项工具发现通过。
- 最终 DMG 静态分发检查通过；GitHub 资产大小及 SHA-256 与本地记录一致；发布端匿名下载复验通过。
- [安装包](https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/download/v1.0.2-preview/DPM-Desktop-1.0.2-Preview-macOS-arm64.dmg)（54,434,793 字节）
- [SHA256SUMS.txt](https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/download/v1.0.2-preview/SHA256SUMS.txt)
- SHA-256：`96df68e61e6006b4afc38bf5ea6afdc5e5976683588a1857f9f459ec263a20b1`
- [GitHub Release](https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/tag/v1.0.2-preview)

## 已知限制

当前仍是 ad-hoc 签名、未公证 Preview。第二台 Mac 实测、注销后凭据继承及自动更新尚未验证。Illustrator 后台文字创建可能延迟或超时，超时后应先回读实际状态，避免重复写入；必要时切换 Illustrator 至前台。保留此前已知兼容性限制。

---

# DPM Desktop 1.0.1 Preview · Build 3

本次 Preview 基于正式源码提交 `a4fcd908c1c2f25694cdf2c1c5a4e394a2eaec3d`，保留 1.0.0 历史版本。

## 主要更新

- 取消启动时的 Keychain 依赖。
- 自动初始化本地访问令牌。
- 默认复制包含 `Bearer` 前缀的令牌，并支持单独复制原始令牌。
- 保留原版 MCP v0.5.0 与 94 项工具，业务 handler 不变。

## 已知限制

- Illustrator 后台文字创建可能出现延迟或超时。超时后应先回读对象状态，避免重复写入；必要时可将 Illustrator 切换至前台。
- 不将后台状态描述为已证实的唯一根因。
- 继续保留未公证、系统兼容性、凭据存储及其他 1.0.0 Preview 重要说明。

## 下载

- [DPM-Desktop-1.0.1-Preview-macOS-arm64.dmg](https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/download/v1.0.1-preview/DPM-Desktop-1.0.1-Preview-macOS-arm64.dmg)
- [SHA256SUMS.txt](https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/download/v1.0.1-preview/SHA256SUMS.txt)

---

# DPM Desktop 1.0.0 Preview

首个可下载的桌面测试版。原有 DPM Desktop macOS 多页面界面与原版 Illustrator MCP v0.5.0 集成，无需单独安装 Node.js 或 npm。此版本不是正式稳定发行版。

## 主要功能

- 自动识别 Illustrator，启动、停止及重启本机 MCP 服务。
- 回环 HTTP MCP、Bearer 认证及 Codex 配置入口。
- 完整接入原版 94 项工具，不改写业务 handler。
- 保留普通 Core 设计操作与按需使用的原版 Production 工作流。
- 原生概览、连接、诊断、设置和关于页面；支持系统浅色与深色外观。

## 验证范围

- 同一 Runtime 的集成基线：真实 Illustrator 31.0.0 读取、HTTP 认证、94/94 descriptor、SSE 排空、服务启停及重启通过。
- 同一 Runtime 的生产基线：10 人姓名贴、5 张二维码素材嵌入、Smart Text 重排、AI 保存、PNG / PDF 导出及 Codex 原生读取通过。
- 本次 DMG：只读挂载、复制安装、App / Node ad-hoc 签名复验、自包含 MCP 握手与正常退出通过。
- 第二台 Mac 的安装和生产测试、最终安装包的一键配置真实写入尚未完成。

## 下载与安装

适用于 Apple Silicon（arm64）、macOS 15.0 或更新版本。下载 `DPM-Desktop-1.0.0-Preview-macOS-arm64.dmg`（76,803,596 字节）和 `SHA256SUMS.txt`，校验后将 App 拖入 Applications。首次控制 Illustrator 时可能需要 macOS 自动化权限。首次启动受 Gatekeeper 拦截时，先核实来源及校验值，再按设备策略和 [Apple 官方说明](https://support.apple.com/zh-cn/102445) 处理。

## 已知限制

- 当前为 ad-hoc 签名、未公证测试包，不保证无警告安装；临时 D 图标尚未替换。
- Intel Mac 未支持；Illustrator 31.0.0 的上游兼容性提示仍存在。
- 多个客户端共享原版 workflow 状态，建议单 Agent 顺序使用。
- Smart Text 重排后，`modify_object` 可能返回旧高度；请重新读取最终布局信息。
- Codex 会话凭证在 macOS 注销或重新登录后可能需要重新配置。

原版 MCP：[design-production-mcp v0.5.0](https://github.com/BlahBlahBlahBB/design-production-mcp/commit/861c7796951e57dbeacc67c47683df20615e9e49)。
