# ScholarFetch

知网文献自动检索下载工具：主题检索下载、PDF 与 CAJ 回退、核心期刊筛选

- 当前版本：**1.1.0.14**（build 14）
- 最近更新：默认检索改按“主题”并支持 and/与 自动拆词；修复加载中途抢跑误判“0 条结果”、单页无页码框及核心筛选后勾选框消失导致误报；修复下载接管期连接中止误显“加载失败”并污染问题日志（仅限等下载接收期豁免 9 号连接中止）。已在本机学校 VPN 按“人机协同and教研 + 下载 PDF + 仅核心期刊 + 前 100 条”真机实测 12/12 PDF 全过、问题日志 0 新增误报。

## 下载

| 用途 | 文件 |
|---|---|
| 首次安装（推荐，双击即装） | [ScholarFetch-1.1.0.14-win-x64-Setup.exe](https://github.com/xmuhl-tools/ScholarFetch-updates/releases/download/v1.1.0.14/ScholarFetch-1.1.0.14-win-x64-Setup.exe) |
| 便携版 / 自动更新载荷 | [ScholarFetch-1.1.0.14-win-x64.zip](https://github.com/xmuhl-tools/ScholarFetch-updates/releases/download/v1.1.0.14/ScholarFetch-1.1.0.14-win-x64.zip) |

## 安装与使用

- **安装包**：双击运行 → 确认/修改安装位置（默认 `%USERPROFILE%\ScholarFetch`）→ 自动创建桌面快捷方式。
  程序与数据（配置、模板、日志、输出）都放在安装目录内；卸载 = 删除安装目录与快捷方式，不写注册表。
- **便携版**：把 exe 放进任意可写目录直接运行；配置与数据保存在程序目录的子目录内。

## 校验（sha256）

```text
ScholarFetch-1.1.0.14-win-x64.zip
  3c0b67a07e6c2d659834335364d8b33766eba3ef94a89986d89d98edf599bc2a
ScholarFetch-1.1.0.14-win-x64-Setup.exe
  64626cd451969811fc17afb50d9f540b77fbbb7446de23eac954966083e7b78d
```

## 自动更新

程序启动时会读取本仓库的更新清单 [`update.json`](update.json)（镜像通道见清单内 `mirrors`），
按 build 号比较；发现新版本时提示下载，校验 sha256 后自动替换并重启。手动检查入口在程序主界面。

---
本文件由发布流程自动生成/更新（portable-app-release 技能，2026-12-27），请勿手工改动。
