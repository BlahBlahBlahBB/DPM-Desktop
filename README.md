# DPM Desktop

[![Latest Preview](https://img.shields.io/badge/Latest%20Preview-v1.0.3%20Build%205-f59e0b?logo=github)](https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/tag/v1.0.3-preview)

![Platform](https://img.shields.io/badge/macOS-15%2B%20%7C%20Apple%20Silicon-111827?logo=apple)
![MCP Runtime](https://img.shields.io/badge/MCP-v0.5.0-2563eb)
![Tools](https://img.shields.io/badge/MCP%20Tools-94-2563eb)
![Maturity](https://img.shields.io/badge/Maturity-Preview-f59e0b)

**面向 Adobe Illustrator 的原生 macOS MCP 桌面管理工具。**

DPM Desktop 将已有的 [Illustrator MCP](https://github.com/BlahBlahBlahBB/design-production-mcp) 封装为自包含的桌面 App，让 Codex、WorkBuddy（腾讯）等支持 MCP 的客户端连接本机 Illustrator。保留原有 94 项工具及业务工作流，无需单独安装 Node.js 或 npm，无需为普通设计任务在 App 内再次审批。

**快速入口：** [下载 1.0.3 Preview](https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/download/v1.0.3-preview/DPM-Desktop-1.0.3-Preview-macOS-arm64.dmg) · [发布说明](https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/tag/v1.0.3-preview) · [原版 Illustrator MCP](https://github.com/BlahBlahBlahBB/design-production-mcp)

**Agent 连接教程：** [Codex 一键配置](#连接-codex) · [WorkBuddy 配置教程](#workbuddy-setup)

> **当前版本：DPM Desktop 1.0.3 Preview（Build 5）**
>
> 这是供本地体验与跨设备测试的 Preview 版本，不是经过 Apple 公证的正式稳定发行版。当前采用 ad-hoc 签名，仅支持 Apple Silicon；另一台 Mac 的安装和业务兼容性尚待验证。本版本支持 Sparkle 应用内更新、可选登录启动及正式 Logo。DPM Desktop 是独立项目，不是 Adobe 或 OpenAI 官方产品。

<br>

## 📂 Download

### 最新：1.0.3 Preview · Build 5 · Apple Silicon

<a href="https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/download/v1.0.3-preview/DPM-Desktop-1.0.3-Preview-macOS-arm64.dmg"><img src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-1.0.3%20Preview-black?style=for-the-badge&logo=apple" alt="下载 DPM Desktop 1.0.3 Preview"></a>

- [查看发布说明](https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/tag/v1.0.3-preview) · [SHA-256 校验文件](https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/download/v1.0.3-preview/SHA256SUMS.txt)
- 首次安装包：79.15 MB（79,149,332 字节）；包含 App、MCP Runtime / Node.js 及 Sparkle 更新框架。
- 版本：1.0.3；Build：5；MCP Runtime：v0.5.0；工具：94 项。
- 本版更新：Sparkle 自动检查与手动检查更新、可选登录启动、关于页作者信息及界面精简。

**从 1.0.2 或更早版本升级，需要手动安装一次 1.0.3。** 后续版本可在 App 的「设置 → 更新」中检查更新。

下载后在终端校验：

```bash
shasum -a 256 ~/Downloads/DPM-Desktop-1.0.3-Preview-macOS-arm64.dmg
```

预期 SHA-256：

```text
fd1ce61ec52a14e33fc842e4bd13e8769d1ab46aed12e0c9cbe383814009f418
```

发布端已完成 DMG 和更新 ZIP 的匿名下载及哈希校验；GitHub 发布资产的 digest 与构建记录一致。校验值不匹配时不要安装。

Sparkle 使用独立的[签名更新 ZIP](https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/download/v1.0.3-preview/DPM-Desktop-1.0.3-Preview-macOS-arm64.zip)（52.48 MB）与[Preview 更新源](https://raw.githubusercontent.com/BlahBlahBlahBB/DPM-Desktop/main/updates/preview/appcast.xml)，普通首次安装请选择 DMG，不必手动下载 ZIP。

### 历史版本

- [v1.0.2 Preview · Build 4](https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/tag/v1.0.2-preview) · [校验文件](https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/download/v1.0.2-preview/SHA256SUMS.txt)
- [v1.0.1 Preview · Build 3](https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/tag/v1.0.1-preview) · [校验文件](https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/download/v1.0.1-preview/SHA256SUMS.txt)
- [v1.0.0 Preview · Build 1](https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/tag/v1.0.0-preview) · [校验文件](https://github.com/BlahBlahBlahBB/DPM-Desktop/releases/download/v1.0.0-preview/SHA256SUMS.txt)

<br>

## 📥 安装与使用

### 首次安装

1. 从本页 GitHub Release 下载 DMG。
2. 打开 DMG，将 `DPM Desktop.app` 拖入 `Applications`。
3. 从「应用程序」启动 DPM Desktop。
4. 在概览或连接页检查 Illustrator 识别状态与 MCP 服务状态。App 会尝试自动启动 MCP 服务；正常握手后应显示发现 94 项工具。
5. 在连接页配置支持 MCP 的客户端。

当前版本未使用 Developer ID 签名、Apple Notarization 或 Stapling。macOS Gatekeeper 可能警告或阻止启动。仅在确认下载来源、SHA-256 一致且设备管理策略允许的情况下，参考 [Apple 官方单 App 放行说明](https://support.apple.com/zh-cn/102445)。不要关闭全局 Gatekeeper，也不要绕过公司设备管理策略。

首次实际控制 Illustrator 时，macOS 可能请求自动化权限。在信任该应用的前提下允许；若此前拒绝，可前往「系统设置 → 隐私与安全性 → 自动化」检查相应授权。MCP 握手成功并不等于 Illustrator 已获得自动化权限。

### 连接 Codex

1. 确保本机 Codex 已安装并登录，且其 CLI 支持 HTTP MCP 和 `--bearer-token-env-var`。
2. 打开 DPM Desktop 的「连接 → 配置 Codex」，阅读确认信息后按提示配置。
3. 完全退出并重新打开 Codex，使其加载 MCP 配置。
4. 在 Codex 的 MCP 服务器列表中确认 `dpm-desktop` 已启用，再让 Codex 使用该服务器查询 `illustrator_status` 和 `get_document_info`。

自 1.0.2 起，一键配置会新增或复用 `dpm-desktop`，并回读核对名称、启用状态、Streamable HTTP、URL 和 Bearer 环境变量引用（`DPM_DESKTOP_TOKEN`）。同名冲突时保留现有配置，不直接覆盖。新增、复用、冲突和失败分别提示。App 的 MCP 握手状态不等同于 Codex 已连接。

本机已验证首次添加、重复复用、隔离冲突保护及重启 Codex 桌面后的 94 项工具发现和原生读取。旧版用户如仍有历史 DPM 连接，可核对后手动移除不再使用的条目，避免重复连接同一 Runtime；新版不会自动删除其他 MCP 配置。当前实现使用用户会话环境凭证；macOS 注销或重新登录后可能需要再次配置。不要将访问令牌发送给他人或粘贴到公开日志、截图和 Issue。第二台 Mac 的完整流程仍待验证。

<a name="workbuddy-setup"></a>

### 连接 WorkBuddy（腾讯）

已在 DPM Desktop 1.0.3 Preview / Build 5 与 Illustrator 31.0.0 的本机环境完成 WorkBuddy 原生 MCP 连接、读取及指定设计写入验证（2026-12-07），无需修改 DPM Desktop 或安装额外桥接程序。

1. 在同一台 Mac 上启动 DPM Desktop、Illustrator 和 WorkBuddy。
2. 在 WorkBuddy 打开「MCP 服务管理 → 配置 MCP」。本机实测配置路径为 `~/.workbuddy/mcp.json`。
3. 将下方 `dpm-desktop` 条目加入现有 `mcpServers` 对象；若当前配置为空，可直接使用整个示例。不要覆盖其他 MCP 服务。
4. 从 DPM Desktop 的连接页复制完整访问令牌，替换示例中的 `Bearer YOUR_TOKEN` 整段内容。默认复制值已包含 `Bearer` 前缀，不要重复添加。
5. 保存配置；必要时重新打开 WorkBuddy。确认服务已连接，然后使用原生工具查询 `illustrator_status` 和 `get_document_info`。

```json
{
  "mcpServers": {
    "dpm-desktop": {
      "type": "streamableHttp",
      "url": "http://127.0.0.1:43136/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN"
      },
      "timeout": 60000
    }
  }
}
```

以 App 实际显示的地址为准。示例中的令牌仅为占位符；不要公开真实令牌或含有令牌的配置文件。该方式为本机连接，不适用于直接从另一台设备或纯云端服务访问回环地址。

#### 验证连接

保存配置后，保持 DPM Desktop 和 Illustrator 运行，在 WorkBuddy 新会话中发送以下指令：

```text
仅使用 dpm-desktop 原生 MCP 工具。
确认连接状态及发现的工具数量。
调用 illustrator_status 和 get_document_info。
报告实际工具名称及执行结果。
不使用终端或其他工具替代执行。
不创建、修改或保存任何 Illustrator 文档。
```

预期发现 94 项工具，两个读取接口均成功返回。如果连接失败，先确认 DPM Desktop 的 MCP 服务已验证、URL 与 App 显示一致、Authorization 值包含且仅包含一次 Bearer 前缀，再重新加载 WorkBuddy 配置。不要公开真实访问令牌。

### Agent 兼容性实测

| 客户端 | 连接与工具发现 | 原生读取 | 原生写入 |
| --- | --- | --- | --- |
| Codex | 通过，94 项 | 通过 | 已验证指定设计案例 |
| WorkBuddy | 通过，94 项 | 通过 | 已验证指定设计案例（含超时后回读恢复） |
| 其他兼容 HTTP MCP 的客户端 | 待实测 | 待实测 | 待实测 |

WorkBuddy 首次只读测试实际调用 `mcp__dpm-desktop__illustrator_status` 与 `mcp__dpm-desktop__get_document_info`，均成功返回数据。随后通过原生 MCP 完成独立测试文档的设计写入：新建 800×800 RGB 文档、400×400 橙色无描边正方形（#FF6B00）、白色 36 pt 文字及精确居中，最终回读确认属性。测试共 13 次工具调用，其中 4 次写入、9 次只读或诊断；未保存测试文档，未操作原有设计文档。两轮均未使用终端或其他工具替代执行。

写入测试中，`create_text_frame` 和一次 `get_document_structure` 返回 SIGTERM，状态接口一度返回不可用，随后回读恢复并确认文字已创建，无需重复写入。另有 `get_typography_metrics` 返回字号 null/mixed，而 `get_text_frame_detail` 返回 36 pt 的读取差异。上述异常原因尚未完全确认。任务精确耗时未测量。94 项工具可被发现，不代表每项工具均已通过 WorkBuddy 实际调用验证。Illustrator 31.0.0 仍有上游未验证版本警告。

建议不同 Agent 顺序使用同一 Illustrator 实例，避免并发写入。

### 连接其他 MCP 客户端

从连接页复制本机 MCP 地址和访问令牌，按客户端实际支持的 Streamable HTTP MCP 配置方式填写。当前 Preview 的默认地址为：

```text
http://127.0.0.1:43136/mcp
```

HTTP 认证使用 `Authorization: Bearer <你的本机访问令牌>`。以 App 实际显示的地址为准。访问令牌用于本机 MCP 连接，并非软件激活码。

自 1.0.1 起，App 将本机访问令牌保存于当前用户专属文件（权限 `0600`，目录 `0700`），启动时不再读取或写入 Keychain。文件权限限制其他普通用户访问，但不能提供 Keychain 同等级的同用户进程隔离。若旧令牌无法继续使用并生成了新令牌，需要更新客户端配置。复制时请按客户端要求选择完整 `Bearer` 值或原始令牌，避免重复添加前缀。

当前服务仅用于本机连接，不提供远程 MCP 服务。除上表已记录的实测范围外，其他客户端的兼容性仍待验证。

### 更新与退出

- 从 1.0.2 或更早版本升级：完全退出旧版 App，从 GitHub 下载 1.0.3 DMG，替换「应用程序」中的 App。
- 从 1.0.3 起：在「设置 → 更新」开启自动检查，或点击「检查更新」。Sparkle 下载并验证签名更新包，按提示安装及重启。
- 受控实机升级测试已确认：原有访问令牌、Codex 配置、MCP 服务器名称与端点保持不变，服务重启后可以恢复连接并发现 94 项工具，正常情况下不需要重新配置 Codex。
- 可在「设置 → 通用」开启「登录 Mac 时打开 DPM」，默认关闭；登录项注册及注销已经过本机验证，实际重新登录后的启动行为仍需确认。

避免在更新时同时运行多个控制同一 Illustrator 实例的 DPM Runtime；进行软件升级前应结束正在执行的设计任务。若客户端保留了已断开的连接，先尝试重新连接。

<br>

## 📑 简介

DPM Desktop 是原版 Illustrator MCP 的 macOS 管理外壳，而不是另一个设计工具或业务审批系统。

它负责 Illustrator 环境识别、MCP 服务启停、本机认证连接、客户端配置和运行诊断。设计任务由 Agent 使用原版 MCP 工具完成，Illustrator 保持可编辑的原生文档结构。

原版 MCP 的 Core 工作流直接面向当前文档。需要保护原稿、保留 MASTER 或建立 Work Copy 时，使用原版 Production 工作流；普通设计操作不强制建立工作副本。执行写入、保存及覆盖等操作前，仍应确认 Agent 的目标文档与任务范围。

<br>

## 📗 主要功能

![DPM Desktop 历史版本连接页面实机截图](assets/connection.jpg)

*历史版本实机截图（1.0.0 界面基线，仅用于展示原有布局）；1.0.2 已更换正式 Logo 并改进 Codex 配置。*

### 原生 macOS 管理界面

- 概览：Illustrator 识别及 MCP 服务状态。
- 连接：本机 MCP URL、Bearer Token、复制连接信息、Codex 配置入口。
- 诊断：运行环境与服务信息。
- 设置：语言、外观、可选登录启动、许可证及 Sparkle 更新检查。
- 关于：正式 Logo、版本、构建编号、Runtime 版本及作者链接。
- 支持浅色与深色外观；启动时尝试自动启动 MCP 服务。

### 94 项原版 Illustrator MCP 工具

完整接入 v0.5.0 的原版工具注册表和业务实现，主要涵盖：

- 文档与画板读取、管理。
- 基础图形、矢量路径、颜色及对象操作。
- 文字、字体、段落与自适应文字排版。
- 对齐、分布、分组、图层及对象组织。
- 素材放置与批量生产。
- 工作副本、保存与 PNG / PDF 等导出能力。

具体支持的操作及参数以原版 MCP 工具 schema 为准。94 项工具全部接入，不代表每个工具及所有参数分支都经过新版 App 的独立实机验证。

### 真实设计生产案例

| 验收案例 | 已验证结果 |
| --- | --- |
| 批量姓名贴 | 10 个姓名与 10 个画板匹配，文字水平居中，AI 与 PDF 读回姓名一致 |
| 二维码嵌入 | 5 张独立二维码素材批量放置，导出 PNG 解码获得 5 个预期 URL |
| Smart Text | 短、中、长文本写入，长文触发文字框增长及下方对象重排，保持 20 pt 间距 |
| 保存与导出 | 工作副本、AI、10 张姓名贴 PNG、10 页 PDF，原始模板哈希保持一致 |
| Codex 原生 MCP | Illustrator 状态及文档信息读取通过 |
| WorkBuddy 原生 MCP | 94 项工具发现、状态及文档读取、独立文档图形与文字创建及居中通过；含超时后回读恢复 |

上述生产验证来自使用相同原版 Runtime 的 Plan B QA 基线；1.0.0 安装包已完成本机安装、签名及 MCP 握手烟测，1.0.1 Build 3 已完成本机启动及 Agent 原生读写验证；1.0.2 Build 4 已完成本机安装、正式 MCP 命名迁移、Codex 一键配置及桌面端原生读取验证；1.0.3 Build 5 已完成受控 Sparkle 升级、连接连续性及正式安装后的 MCP 工具发现验证。尚未在第二台 Mac 重跑上述业务案例。

<br>

## ⚠️ 系统要求

- macOS 15.0 或更新版本。
- Apple Silicon Mac（arm64）；暂不支持 Intel / x86_64。
- 已安装 Adobe Illustrator 桌面版。
- 使用 Codex 时需已安装并登录 Codex，或使用其他兼容 HTTP MCP 的客户端。

安装封装后的 App 不需要单独安装 Node.js、npm、Xcode 或 Swift 开发工具链。Illustrator 与 Agent 自身的安装、账户及授权要求仍然适用。

本机实测 Illustrator 31.0.0（Illustrator 2027）；原版 MCP 上游仍会提示该版本未经过维护者验证。本机指定流程通过不代表所有 Illustrator 版本均已认证。

<br>

## ⚠️ Preview 已知限制

- 当前为 ad-hoc 签名、未公证测试包，Gatekeeper 可能拦截。
- Illustrator 后台文字创建可能出现延迟或 30 秒超时；写入可能已发生。遇到超时应先回读实际文档状态，避免直接重复写入，必要时将 Illustrator 切换到前台。焦点状态尚未证实为唯一根因。
- 多个 HTTP 客户端共享原版进程的 workflow 状态，建议单 Agent 顺序执行，避免并行操作同一 Illustrator 实例。
- Smart Text 自动重排成功后，`modify_object` 的响应可能仍返回重排前的高度；后续布局计算前应重新读取最终对象或画板信息。
- macOS 注销或重新登录后，Codex 的会话凭证可能需要重新配置。
- 正式更新源已上线，发布端验签及版本检查通过；最终版 App 的「检查更新」弹窗已由用户确认正常，登录启动开关可用，真实注销/登录自动启动仍待验证。
- 另一台 Mac 实际安装与生产验证仍待完成；暂不承诺所有 macOS / Illustrator / MCP 客户端组合的兼容性。
- 旧版 DPM MCP 配置可能需要用户主动清理，避免重复连接；新版不会自动删除其他客户端配置。

<br>

## 💾 技术架构

```text
Codex / WorkBuddy / 支持 HTTP MCP 的 Agent
                │
     Loopback HTTP + Bearer
                │
           DPM Desktop
     SwiftUI / AppKit 管理外壳
                │
      内嵌 Node.js + MCP SDK
                │
   原版 Illustrator MCP v0.5.0
         94 项工具注册表
                │
    ExtendScript / AppleEvent
                │
         Adobe Illustrator
```

DPM Desktop 保留原版业务 handler，不为桌面封装重新迁移工具。原版 Runtime 固定于提交 [`861c779`](https://github.com/BlahBlahBlahBB/design-production-mcp/commit/861c7796951e57dbeacc67c47683df20615e9e49)（v0.5.0）。本机认证使用回环 HTTP 与 Bearer Token；App 管理凭证及 Runtime 生命周期。

原版 MCP 源码及其 MIT 许可证见 [design-production-mcp](https://github.com/BlahBlahBlahBB/design-production-mcp) · [LICENSE](https://github.com/BlahBlahBlahBB/design-production-mcp/blob/861c7796951e57dbeacc67c47683df20615e9e49/LICENSE)。该链接仅说明原版 MCP 的许可，不将桌面外壳自动声明为 MIT。本目录收录 [Runtime 和第三方许可声明](licenses/THIRD-PARTY-NOTICES.md)，供查阅。

<br>

## 📌 Release scope

**v1.0.3-preview · Build 5**

- 新增 Sparkle 2.10.1 自动检查及手动检查更新，独立 Preview 更新源及签名更新归档。
- 受控真实升级完成下载、签名验证、App 替换及重启；篡改更新包被拒绝，原有凭据及 Codex 配置保留。
- 新增可选 macOS 登录启动、关于页作者及链接，移除关于页底部冗余文字，保留 App 内第三方许可文件。
- 公开 DMG / ZIP 下载哈希、线上签名校验、正式安装后 94 项工具发现通过；原版 Runtime 与业务 handler 保持不变。
- 正式更新源仅包含 1.0.3 Build 5。用户已确认实际界面检查更新及登录启动开关正常；Developer ID、公证、真实登录启动及跨设备验证仍待完成。
- 2026-12-07 补充 WorkBuddy 本机连接兼容性：发现 94 项工具，原生状态和文档读取及指定设计写入通过；执行中出现超时及读取差异，已记录；无 App 或 Runtime 修改。

**v1.0.2-preview · Build 4（历史基线）**

- 集成正式 Logo 和 macOS App 图标；默认 MCP 名称为 `dpm-desktop`。
- 一键配置支持回读验证、新增与复用区分、同名冲突保护；本机完成 Codex 桌面端重启后的原生连接与 94 项工具发现。
- 最终 DMG 本机安装、许可证、凭据泄漏检查及原版 Runtime 一致性通过；业务 handler 未修改。
- 发布资产大小和 digest 与本地记录一致，发布端匿名下载校验通过。
- 正式 Developer ID 签名、公证、第二台 Mac 及注销后凭据继承验证仍待完成。

**v1.0.1-preview · Build 3（历史基线）**

- 移除启动流程的 Keychain 依赖，保留自动启动及原有 94 项 MCP 工具。
- 本机用户实测：启动无 Keychain 密码弹窗、Bearer 展示、MCP 原生读取及设计写入最终完成。
- Illustrator 后台文字创建仍存在已知延迟或超时限制；未修改原版业务 handler。
- 本地分发检查通过；GitHub 资产大小及 digest 与本地构建记录一致，完整匿名下载复验尚待完成。
- 当时正式 Logo 与一键配置完整验证尚待完成（已在 1.0.2 本机完成）；公证和跨设备验证仍待完成。

**v1.0.0-preview · Build 1（历史基线）**

- 原有 macOS 多页面界面与自动启动行为保留。
- 原版 MCP v0.5.0：94/94 descriptor 一致，业务 handler 修改数为 0。
- 本机 HTTP Bearer、服务启动 / 停止 / 重启及 SSE 排空验证通过（集成基线）。
- 本机生产案例及 Codex 原生读取验证通过（业务验收基线）。
- DMG 校验、只读挂载、复制安装、签名复验与内嵌 Runtime 握手通过（本次安装包）。
- 当时正式 Developer ID / 公证、第二台 Mac 实测和最终 Logo 尚未完成。

问题反馈：[GitHub Issues](https://github.com/BlahBlahBlahBB/DPM-Desktop/issues)。建议附上 macOS 版本、处理器架构、Illustrator 版本、DPM 版本及脱敏诊断信息。请勿上传访问令牌、私有设计稿或未脱敏的本地日志。
