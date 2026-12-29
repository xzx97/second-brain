---
type: topic
title: "Ubuntu Wayland 环境下 ROS 2 rviz2、默认应用劫持与投屏兼容避坑指南"
date: 2026-12-26
status: done
leverage: medium
tags: [topic, linux, ubuntu, wayland, ros2, desktop]
---

# Ubuntu Wayland 环境下 ROS 2 `rviz2`、默认应用劫持与投屏兼容避坑指南

## 1. ROS 2 `rviz2` 在纯 Wayland 会话下启动崩溃（OGRE GLX 限制）

- **现象**：在 Niri / Sway 等 Wayland 合成器中全局导出 `QT_QPA_PLATFORM="wayland;xcb"` 后，运行 `ros2 launch` 打开 `rviz2` 加载 URDF 直接报错退出：`RenderingAPIException: Invalid parentWindowHandle ... in GLXWindow::create`。
- **根因**：`rviz2` 底层的 OGRE 渲染器当前仅支持 X11 GLX 上下文，Qt 窗口若优先走原生 Wayland 则无法创建 GLX 句柄。
- **解法**：不要把 `QT_QPA_PLATFORM=wayland` 粗暴设为全局默认，或为 `rviz2` 包装局部环境变量 `QT_QPA_PLATFORM=xcb`。

## 2. 默认浏览器改完不生效 & 重复应用条目排查

- **修改默认应用被回滚/截胡**：检查 `~/.config/mimeapps.list` 文件头是否混入损坏字符导致 GLib 写回失败；同时留意 Electron/PWA 桌面文件是否声明了 `x-scheme-handler/http;x-scheme-handler/https;` 并在字典序上截胡。
- **设置面板出现两个同名 Chrome**：官方安装包会在 `/usr/share/applications/` 同时放 `google-chrome.desktop` 与用于 Portal 兼容的 `com.google.Chrome.desktop`；在用户级 `~/.local/share/applications/` 中对多余副本覆写 `Hidden=true` 即可干净去重。

## 3. 无根 XWayland 下的 X11 会议投屏硬约束与务实替代

- 在 `xwayland-satellite` 等无根（rootless）XWayland 架构中，依赖抓取 X11 根窗口的老式 X11 会议桌面客户端无法共享屏幕，且 X11 层的 `override_redirect` 透明浮窗容易引起周边 X11 窗口失焦或点击偏移。
- **工程权衡**：若工作环境强依赖 X11 会议投屏与桌面合规组件，可在标准 **GNOME Wayland** 底座上叠加 **`PaperWM`（无限横向卷轴平铺）+ `Open Bar` + `Burn My Windows`**，以极小维护成本获得 ~88% Niri 卷轴平铺手感与 100% 办公/研发工具零摩擦兼容。
