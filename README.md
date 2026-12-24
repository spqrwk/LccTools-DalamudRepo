# LCC Tools Dalamud Repository

本仓库发布编译并混淆后的 Dalamud 插件，以及 [AEAssist4 外部 ACR 安装包](#aeassist4-外部-acr--lcc-machinist)，不包含源代码。

## 添加仓库

在 Dalamud 设置的“自定义插件仓库”中添加：

```text
https://raw.githubusercontent.com/spqrwk/LccTools-DalamudRepo/main/pluginmaster.json
```

然后在插件安装器中搜索 `LCC Tools`。

## 直接下载

- [latest.zip](plugins/lccTools/latest.zip)

## AEAssist4 外部 ACR · Lcc Machinist

机工士 PvE 循环，支持多套起手、四项工具技能拖拽排序、加热野火与攒资源联动、13 个热键。已在 AEAssist4 1.4.1 上做模拟验证。

### 4.0.1 新增可选的 AE3 经典界面

- 在线更新后，输入 `/ae hub`，打开 **经典 QT** 或 **经典热键**，点击「弹出独立窗口」。两块面板默认内嵌，不影响原有浮窗。
- 点击 Logo 切换毛玻璃或米色纸感，调整图标显隐和列数。拖动按钮可以排序，高难和日随可以分别保存布局与 QT 预设。
- 「加热野火一套」「攒资源」「高难模式」支持单键联动。经典 QT 显示循环使用的值，原生开关保留 AE4 保存的值。点击「跟随 AE4」清除临时调整。全局启停和键盘绑定仍由 AE4 管理。

### 在线安装与更新

打开 AEAssist4 → 战斗循环 → 外部 ACR，添加以下仓库地址，刷新后安装 **Lcc Machinist**。

```text
https://raw.githubusercontent.com/spqrwk/LccTools-DalamudRepo/main/acr-repo.json
```

外部 ACR 安装器只更新循环文件，保留玩家的浮窗设置。上面的 `pluginmaster.json` 供 Dalamud 插件安装器使用。

### 首次安装并使用四图标布局

1. [下载包含默认布局的 4.0.1 完整包](https://raw.githubusercontent.com/spqrwk/LccTools-DalamudRepo/main/acr/LccMch/LccMch-v4.0.1-DefaultLayout.zip)。
2. 关闭游戏后，将压缩包里的 `ACR` 和 `CombatRoutine` 文件夹合并到 `pluginConfigs/AEAssist4/` 下。已有个人布局时保留原有的 `overlay-layout.json`。
3. 启动游戏，在 AEAssist4 中选择 **Lcc Machinist**。机工热键默认显示爆发药、极限技、冲刺和内丹，另 9 个键盘绑定仍可使用。机工开关分三列，底部两排是联动按钮。若浮窗超出屏幕，可在 AEAssist4 浮窗设置中重置位置。

后续可直接通过上面的外部 ACR 仓库更新。

## 命令

- `/lcc`、`/lcctools`：打开工具箱。
- `/lcctp`：MagicCode 激活后传送至鼠标指向位置。

## 维护者更新流程

1. 在插件项目 `lccTools.csproj` 中提高 `<Version>`，完成普通版、混淆版构建和功能回归。
2. 运行 `D:\weiyue\lccTools\prepare-release.ps1 -Changelog '本次更新内容'`；更新日志为必填项。
3. 检查本仓库中 `pluginmaster.json` 和 `plugins/lccTools/latest.zip` 的改动。
4. 使用 GitHub Desktop 提交并推送 `main`。
5. 验证仓库主页、`pluginmaster.json`、图标和 ZIP 均可公网访问，并核对远程 ZIP 与本地 SHA-256 一致。
