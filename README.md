# ScholarFetch

ScholarFetch 更新发布通道：Windows x64 学术文献检索下载工具（便携包 + 安装包）。

- 当前版本：**1.1.0.8**（build 8）
- 最近更新：界面全新改版：分区布局与微软雅黑字体，新增模型设置可添加/切换多个 OpenAI 兼容模型；勾选 PDF 转 Markdown 自动联动下载 PDF 版本；修复下载中断残留误判、付费墙恢复、慢速下载超时、核心筛选计数、自更新中文路径编码等可靠性问题。

## 下载

| 用途 | 文件 |
|---|---|
| 首次安装（推荐，双击即装） | [ScholarFetch-1.1.0.8-win-x64-Setup.exe](https://github.com/xmuhl-tools/ScholarFetch-updates/releases/download/v1.1.0.8/ScholarFetch-1.1.0.8-win-x64-Setup.exe) |
| 便携版 / 自动更新载荷 | [ScholarFetch-1.1.0.8-win-x64.zip](https://github.com/xmuhl-tools/ScholarFetch-updates/releases/download/v1.1.0.8/ScholarFetch-1.1.0.8-win-x64.zip) |

## 安装与使用

- **安装包**：双击运行 → 确认/修改安装位置（默认 `%USERPROFILE%\ScholarFetch`）→ 自动创建桌面快捷方式。
  程序与数据（配置、模板、日志、输出）都放在安装目录内；卸载 = 删除安装目录与快捷方式，不写注册表。
- **便携版**：把 exe 放进任意可写目录直接运行；配置与数据保存在程序目录的子目录内。

## 校验（sha256）

```text
ScholarFetch-1.1.0.8-win-x64.zip
  5676f30a9b9fa3ed7347afb3dc3d54d0a7e75e63c9ff8318d26e19afa76fecb3
ScholarFetch-1.1.0.8-win-x64-Setup.exe
  949ec71c9a4125d7dabbf05d59aa5c552f2a81ac17f7f280c9e595d0149b7fbe
```

## 自动更新

程序启动时会读取本仓库的更新清单 [`update.json`](update.json)（镜像通道见清单内 `mirrors`），
按 build 号比较；发现新版本时提示下载，校验 sha256 后自动替换并重启。手动检查入口在程序主界面。

---
本文件由发布流程自动生成/更新（portable-app-release 技能，2026-12-26），请勿手工改动。
