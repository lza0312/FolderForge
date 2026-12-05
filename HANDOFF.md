# HANDOFF.md · FolderForge

> 交接单：换 AI / 换会话前更新。真相源在此，WorkBuddy 侧 `.workbuddy/memory` 只是当日流水。

## 当前状态
- **阶段**：可用（成品 exe 已打包，tag v2.3）。
- **位置**：`D:\AI\AIA\Dev\FolderForge\`（2026-12-02 从软件工作区时间戳目录归位；2026-12-05 由 Folder Studio 改名为 FolderForge，目录 / exe / 配置文件 / 仓库同步改名）。
- **仓库**：项目自带 `.git`，含未提交变更请以实际 `git status` 为准；本工作区根不是 git 仓库。

## 已完成
- 外显名 / 悬浮提示 / 图标（`desktop.ini`，A+H+S，GBK）。
- 四类链接：符号链接 / 目录联接 / 硬链接 / 快捷方式，支持拖拽识别。
- 链接记录持久化、扫描磁盘收集、状态刷新、解除链接。
- 三种链接角标（蓝/绿/琥珀），可自定义。
- 界面缩放 60%–200%，扫描跳过名单。

## 待办 / 已知问题
- 无明确待办。符号链接在普通权限下会失败，属系统限制，程序内提供管理员重启入口。

## 关键路径
- 源码 `folder_tool.py`；成品 `FolderForge.exe`；配置 `folder_forge_settings.json` / `folder_forge_links.json`。

## 换 AI 提示
- 先读本文件与 `AGENTS.md`，不要依赖散落在软件工作区的旧记忆。
- 完整历史见 `D:\AI\AIA\0data\WorkBuddy\Dev\.workbuddy\memory\2026-11-12-from-folderforge.md`。
