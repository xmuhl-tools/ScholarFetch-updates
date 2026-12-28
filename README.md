# ScholarFetch

知网文献自动检索下载工具：主题检索下载、PDF 与 CAJ 回退、核心期刊筛选

- 当前版本：**1.1.0.15**（build 15）
- 最近更新：新增「起始篇号」：填 21 会跳过前 20 篇，从第 21 篇开始下载，中断或完成验证后不用从头重下；超过检索总数会明确提示。下载间隔默认从 2 秒提高到 10 秒，界面「下载间隔」可选 3/5/8/10/15/20 秒或手输 1~120 秒。修正验证后的原列表恢复核对：条目指纹改用稳定字段，并忽略核心筛选勾选框状态变化，减少“无法确认原列表”误停。已在本机真机实测起始 6 下载 7 篇 PDF、起始 21 跨页跳过前 20 篇、起始 99 超总数提示，均通过；单测 592/0×2、布局 0 违规。

## 下载

| 用途 | 文件 |
|---|---|
| 首次安装（推荐，双击即装） | [ScholarFetch-1.1.0.15-win-x64-Setup.exe](https://github.com/xmuhl-tools/ScholarFetch-updates/releases/download/v1.1.0.15/ScholarFetch-1.1.0.15-win-x64-Setup.exe) |
| 便携版 / 自动更新载荷 | [ScholarFetch-1.1.0.15-win-x64.zip](https://github.com/xmuhl-tools/ScholarFetch-updates/releases/download/v1.1.0.15/ScholarFetch-1.1.0.15-win-x64.zip) |

## 安装与使用

- **安装包**：双击运行 → 确认/修改安装位置（默认 `%USERPROFILE%\ScholarFetch`）→ 自动创建桌面快捷方式。
  程序与数据（配置、模板、日志、输出）都放在安装目录内；卸载 = 删除安装目录与快捷方式，不写注册表。
- **便携版**：把 exe 放进任意可写目录直接运行；配置与数据保存在程序目录的子目录内。

## 校验（sha256）

```text
ScholarFetch-1.1.0.15-win-x64.zip
  79a1c137f0b378c361d661ea2af249bf0129b509c0f7236d88b95f6527688ae0
ScholarFetch-1.1.0.15-win-x64-Setup.exe
  5d6f49d245204f83bdc806e1c25c6ba9fdd4cbb265dfb58e76e7bf077c96c7d1
```

## 自动更新

程序启动时会读取本仓库的更新清单 [`update.json`](update.json)（镜像通道见清单内 `mirrors`），
按 build 号比较；发现新版本时提示下载，校验 sha256 后自动替换并重启。手动检查入口在程序主界面。

---
本文件由发布流程自动生成/更新（portable-app-release 技能，2026-12-28），请勿手工改动。
