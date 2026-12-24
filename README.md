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

### 4.0.3 经典设置与 AE4 联动

点击 Logo 或按住 Shift 点击机工图标，在「外观与布局」「循环参数」「AE4 增强」「技能优先级」之间切换。技能优先级与原生页共用拖拽排序。

- 循环参数和增强选项默认跟随 AE4。带星号的参数已在本机单独保存。AE4 或时间轴改动同一项后，该项自动交回 AE4。也可点击「本页跟随 AE4」清除本页覆盖。
- 「AE4 增强」可查看全局开关。受限制的 QT 会熄灭，右上角实心点代表本地已开，空心点代表本地已关。修改 QT 不会改写全局开关。
- 「跟随 AE4 副本模式」默认开启。切换日常或高难时联动减伤、AOE 和爆发药，之后仍可单独调整。在「AE4 增强」可关闭模式联动。
- 远敏自动速行位于 AE4「共通技能 → 动作使用与控制」，脱战移动时触发。经典「循环参数」另有副本脱战自动速行，建议只开一处。

### 4.0.2 恢复 AE3 独立悬浮窗

输入 `/ae hub`，打开 **经典悬浮窗**，点击「弹出独立窗口」。机工状态图标、Logo、QT 和热键各自独立，默认在屏幕左上方。已有经典布局的玩家首次升级时默认弹出。

| 操作 | 功能 |
|---|---|
| 左键点击机工图标 | 暂停或恢复 LccMch 自动循环。AE4 全局启停仍由状态栏控制。 |
| 右键点击机工图标 | 停手或恢复。也可输入 `/Lcc_Mch resume` 解除本地暂停和停手。 |
| 中键点击机工图标或点击右上角的加减号 | 收起或展开其他经典浮窗。 |
| 右键拖动窗口，左键拖动按钮 | 分别移动窗口或调整按钮顺序。 |
| Shift + 左键点击 QT 或热键 | 隐藏单个按钮。 |
| 点击 Logo 或 Shift + 左键点击机工图标 | 打开设置，恢复隐藏的按钮、重置位置或切换主题。 |

- 可按等级和高难／日随自动隐藏按钮。高难和日随分别保存布局与 QT 预设。
- 「加热野火一套」「攒资源」「高难模式」支持单键联动。经典 QT 显示循环使用的值，原生开关保留 AE4 保存的值。点击「跟随 AE4」清除临时调整。全局启停和键盘绑定仍由 AE4 管理。

### 在线安装与更新

打开 AEAssist4 → 战斗循环 → 外部 ACR，添加以下仓库地址，刷新后安装 **Lcc Machinist**。

```text
https://raw.githubusercontent.com/spqrwk/LccTools-DalamudRepo/main/acr-repo.json
```

外部 ACR 安装器只更新循环文件，保留玩家的浮窗设置。上面的 `pluginmaster.json` 供 Dalamud 插件安装器使用。

### 首次安装并使用四图标布局

1. [下载包含默认布局的 4.0.3 完整包](https://raw.githubusercontent.com/spqrwk/LccTools-DalamudRepo/main/acr/LccMch/LccMch-v4.0.3-DefaultLayout.zip)。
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
