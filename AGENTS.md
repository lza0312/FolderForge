# AGENTS.md · FolderForge

## 项目定位
Windows 文件夹「外显名 / 图标 / 链接」管理工具，Python + tkinter，PyInstaller 打包成单文件 exe。归 `D:\AI\AIA\Dev`（开发新软件）。原名 Folder Studio，2026-12-05 改名 FolderForge；源码 `folder_tool.py`。

## 来源与归位
- 原散落于 `D:\AI\AIA\0data\WorkBuddy\2026-11-12-19-58-00\`（软件工作区时间戳目录），2026-12-02 归位到本目录。
- 保留原 `.git` 历史（含 tag v2.3），未改写提交。
- 原工作日志备份于 `0data\WorkBuddy\Dev\.workbuddy\memory\2026-11-12-from-folderforge.md`。

## 关键文件
- `folder_tool.py`：主程序（tkinter，约 145 KB）。
- `FolderForge.exe`：已打包成品（约 30 MB），位于项目根。
- `FolderForge.spec`：PyInstaller 配置；`app.ico` 窗口图标；`ico/`：三种链接角标资源。
- `folder_forge_links.json`：链接记录持久化；`folder_forge_settings.json`：设置。
- `启动.bat` / `以管理员启动.bat`：运行入口（符号链接需管理员权限）。

## 构建与运行
- 运行：`FolderForge.exe`，或 `python folder_tool.py`（需 Python 3.12 + pillow）。
- 构建：`pyinstaller --onefile --windowed --icon app.ico --name FolderForge folder_tool.py`。

## 约定
- 硬链接 / Junction 普通权限可用；符号链接需管理员，程序内有"以管理员重启"入口。
- `desktop.ini` 用 A+H+S 属性、ANSI/GBK 编码，与系统自建一致。
- 换 AI 前更新 `HANDOFF.md`；一次性试验文件放 `D:\AI\AIA\0data\temp\FolderForge\`。
