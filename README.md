# CodexSwitch

CodexSwitch 是一个原生 macOS 应用，用来管理多个 Codex CLI 账号、快速切换当前 `~/.codex/auth.json`，并在桌面界面里查看真实额度与使用情况。

本项目为闭源项目，但发布版 app 可以免费使用。

## 下载

请从 GitHub Releases 下载最新版 DMG：

https://github.com/bjfqdclf/CodexSwitch-MAC/releases/latest

下载后打开 DMG，将 `CodexSwitch.app` 拖入 `Applications` 文件夹即可。

## 系统要求

- macOS 14.0 或更高版本
- 已安装 Codex CLI
- 至少完成过一次 `codex login`

CodexSwitch 会优先查找以下位置的 Codex CLI：

- `/opt/homebrew/bin/codex`
- `/usr/local/bin/codex`
- 当前 shell 的 `PATH`

## 主要功能

- 管理多个 Codex CLI 账号
- 在多个账号之间快速切换，无需手动替换 `~/.codex/auth.json`
- 将每个账号保存为本地认证快照
- 导入当前 Codex 登录状态
- 为指定账号重新登录并绑定
- 查看真实 Codex 额度与使用情况
- 汇总看板展示账号状态、额度状态和最近操作记录
- 菜单栏常驻入口，支持快速切换账号和刷新额度
- 支持本地认证快照备份与恢复
- 提供 CLI 登录状态、OAuth token、快照文件等诊断信息

## 第一次使用

CodexSwitch 使用的是 Codex CLI 官方登录流程，不会替代或绕过 `codex login`。

推荐流程：

1. 先在终端安装并登录 Codex CLI
2. 打开 CodexSwitch
3. 导入当前登录，或新增一个账号占位
4. 给账号设置容易识别的名称或头像
5. 为其他账号重复执行登录与绑定流程
6. 之后通过主窗口或菜单栏快速切换账号

当你点击“为此账号登录”时，CodexSwitch 会拉起 Terminal 执行 `codex login`。登录完成后回到 app，再更新或确认绑定。

## 本地数据

CodexSwitch 会读取和写入本机的 Codex CLI 认证文件：

- `~/.codex/auth.json`
- `~/.codex/AuthSnapshots/`

账号快照只保存在你的 Mac 本地。请不要把 `~/.codex/AuthSnapshots/` 里的文件分享给其他人，因为这些文件包含敏感登录信息。

## 安全与签名

正式发布的 DMG 会使用 Apple Developer ID 签名，并提交 Apple notarization。下载后 macOS 应能正常识别开发者签名。

请只从本仓库 Releases 页面下载 CodexSwitch：

https://github.com/bjfqdclf/CodexSwitch-MAC/releases

## 当前版本

- App 版本：`1.0.1 (2)`
- 最低系统：`macOS 14.0`
- 架构：Universal，支持 `arm64` 与 `x86_64`
- 技术栈：SwiftUI / AppKit 原生 macOS 应用

## 分发说明

CodexSwitch 是闭源免费软件。你可以免费使用发布版 app，但源码不开放，也不授权再分发或修改。
