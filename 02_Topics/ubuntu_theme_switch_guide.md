---
type: topic
title: "Ubuntu 全局主题一键切换手册（theme-switch）"
date: 2026-12-18
status: done
tags: [topic, linux, desktop]
---

# Ubuntu 全局主题一键切换手册（`theme-switch`）

> 本手册整合自 Ubuntu 桌面极客主题统一配置记录，记录 **`theme-switch` 一键联动切换框架** 的命令用法、覆盖范围、自定义扩展方式、Antigravity 客户端深浅色联动色值及常见问题修复。

---

## 一、核心命令速查

总控脚本位置：`~/.local/bin/theme-switch`（还原脚本：`~/.local/bin/desktop-theme-reset`）

```bash
# 1. 查看所有可用预设（* 表示当前生效）
theme-switch list

# 2. 一键全局切换（内置 5 套完整预设）
theme-switch terminal-geek     # 终端极客暗黑（极客黑 #0B0F14 + 荧光绿 #00E676）
theme-switch catppuccin-mocha  # Catppuccin Mocha（柔和暗紫蓝）
theme-switch nord-dark         # Nord Dark（北欧极光冷静蓝）
theme-switch terminal-amber    # 复古琥珀金 CRT 终端风
theme-switch macos-light       # macOS 简约浅白（白底 + 苹果蓝 + 浅色光标/图标）

# 3. 一键还原 Ubuntu 原始默认外观与各软件备份配置
theme-switch reset
```

---

## 二、一键联动的 11 个组件与文件位置

一条 `theme-switch <preset>` 命令同步刷新以下全部组件：

| 组件 | 联动内容 | 关键配置 / 资产路径 |
| :--- | :--- | :--- |
| **GNOME 系统界面** | 深/浅色模式、GTK 主题、图标、字体抗锯齿（`Noto Sans CJK SC` + `JetBrainsMono Nerd Font`） | `gsettings org.gnome.desktop.interface` |
| **壁纸与锁屏** | 同步深浅模式与锁屏 2560×1600 专属壁纸 | `~/.config/unified-themes/wallpapers/` |
| **光标与图标** | `Bibata-Modern-Classic`（暗）/ `Bibata-Modern-Ice`（浅）；`Tela-green-dark` 等图标 | `~/.local/share/icons/` |
| **GTK3 / GTK4 & 文件管理器** | 覆盖 `gtk.css`（含失焦 `backdrop` 色），并自动 `nautilus -q` 刷新后台常驻进程 | `~/.config/gtk-3.0/gtk.css`、`~/.config/gtk-4.0/gtk.css` |
| **GNOME Shell 与 Dock** | 顶栏、控制中心、通知样式及底部悬浮胶囊 Dock（智能隐藏） | `~/.themes/Terminal-Geek/gnome-shell/gnome-shell.css` |
| **IBus 中文输入法** | 候选框配色、边框与字体同步（通过 `Customize IBus` 扩展） | `~/.config/ibus/themes/` |
| **WezTerm** | 动态引入 `active_theme.lua`，切主题自动热重载（保留原 `Ctrl+Shift+U/O` 快捷键） | `~/.config/terminal_config/wezterm/wezterm.lua` |
| **GNOME Terminal** | 同步背景、光标反显、字体与 16 色调色板 | GNOME Terminal Profile |
| **Zellij** | 同步 `unified-themes.kdl` 与 `config.kdl` 中的当前 `theme` | `~/.config/zellij/themes/unified-themes.kdl` |
| **Starship** | 提示符颜色方案同步联动 | `~/.config/starship.toml` |
| **VS Code** | 同步主题名、精细配色与 `JetBrainsMono Nerd Font` 字体 | `~/.config/Code/User/settings.json` |

### 已配套安装的 5 个 GNOME 46 扩展
- `User Themes`：允许加载自定义 GNOME Shell 顶栏/通知主题
- `Blur my Shell`：顶栏、悬浮 Dock、概览页毛玻璃模糊
- `Astra Monitor`：顶栏实时 CPU / 内存 / GPU / 网速监控
- `Space Bar`：左上角数字工作区指示条（`1 2 3 4`）
- `Clipboard Indicator`：顶栏剪贴板历史

*(注：在 Wayland 下首次安装扩展需注销重登一次激活；激活后执行 `theme-switch` 全部实时生效。所有被修改软件的原始配置均有 `.bak` 备份。)*

---

## 三、如何新增自定义配色预设

所有预设定义存放在 `~/.config/unified-themes/presets/` 下（当前状态记录在 `~/.config/unified-themes/current_theme`）：
1. 复制任一现有模板（例如 `~/.config/unified-themes/presets/terminal-geek.json`）并改名（如 `cyber-purple.json`）；
2. 按需修改其中的 `name`、色值、字体及壁纸文件名（壁纸放入 `~/.config/unified-themes/wallpapers/`）；
3. 直接运行 `theme-switch list` 与 `theme-switch cyber-purple` 即可全局生效。

---

## 四、Antigravity 客户端联动说明与色值表

Antigravity 2.0 桌面端目前不提供外部 CLI 或配置文件修改自定义色值，但原生支持 **跟随系统深浅色自动切换（`Follow System`）**。

只需在 Antigravity 客户端按 `Ctrl + ,` → **Settings → Appearance** 中：
1. 顶部 **Theme** 选择 **跟随系统（最左侧显示器图标）**；
2. 一次性填好 **Dark Theme** 与 **Light Theme** 的 3 项色值，之后执行 `theme-switch terminal-geek` ↔ `theme-switch macos-light` 时，客户端会自动同步切换：

| 槽位 / 预设 | Background | Foreground | Accent |
| :--- | :--- | :--- | :--- |
| **Dark Theme · `terminal-geek`**（默认暗黑极客） | `#0B0F14` | `#D8E6DF` | `#00E676` |
| **Light Theme · `macos-light`**（简约浅白） | `#FAFAFA` | `#1D1D1F` | `#007AFF` |
| 备选暗色 · `catppuccin-mocha` | `#1E1E2E` | `#CDD6F4` | `#89B4FA` |
| 备选暗色 · `nord-dark`（或直接选内置 `Nord`） | `#2E3440` | `#ECEFF4` | `#88C0D0` |
| 备选暗色 · `terminal-amber` | `#120E08` | `#F5DEB3` | `#FFB000` |

*(每次执行 `theme-switch` 时，终端也会自动打印当前预设对应的这 3 个色值方便复制。)*

---

## 五、已知避坑记录

- **切换主题后文件管理器（Files / Nautilus）未刷新**：Nautilus 作为 GTK4 常驻后台进程（`nautilus --gapplication-service`）会缓存旧 `gtk.css`；`theme-switch` 已内置 `nautilus -q` 自动退出旧后台进程，重新打开窗口即可看到最新主题。
