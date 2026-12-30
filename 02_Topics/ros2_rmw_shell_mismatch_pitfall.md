---
type: topic
title: "ROS 2 多机部署中异构 Shell 导致的 RMW 静默断联排查清单"
date: 2026-12-24
status: done
leverage: medium
tags: [topic, ros2, dds, networking, troubleshooting]
---

# ROS 2 多机部署中异构 Shell 导致的 RMW 静默断联排查清单

> **视觉交互版（`retro_pixel_os` Classic OS ↔ GameBoy 复古像素诊断机）**：[打开离线交互页（可切换 Shell/显式导出与双复古皮肤）](../03_Visuals/interactive/2026-12-30_ros2_rmw_pixel_triage.html)
>
> ![[2026-12-30_ros2_rmw_pixel_triage.webp]]

## 1. 典型故障症状

- 机器人端硬件节点进程均已正常拉起、无明显报错日志，相机等个别模块甚至还能看到数据；
- 但上位机/推理机向机械臂下发控制指令或调用 Service 时**完全无响应（单向丢包/静默失联）**。

## 2. 常见隐蔽根因：Shell 切换导致的 RMW 环境变量漂移

许多部署文档默认将 `RMW_IMPLEMENTATION=rmw_cyclonedds_cpp` 与 `CYCLONEDDS_URI` 写入 `~/.bashrc`，而若在远端机切换使用 **`zsh`**（或非交互 SSH / `tmux`）启动硬件脚本，且 `~/.zshrc` 未同步导出这两项，就会出现：

- 脚本内显式声明了 `RMW_IMPLEMENTATION` 的子进程（如相机节点）运行在 **CycloneDDS**；
- 继承父 Shell 默认环境的控制节点（如机械臂 `bringup`）静默回退到 ROS 2 默认的 **FastDDS**，与对端 CycloneDDS 彻底无法互通。

## 3. 根治规范与排障首查命令

- **零隐式依赖原则**：所有机器人硬件与推理启动脚本必须在脚本头部显式 `export RMW_IMPLEMENTATION`、`CYCLONEDDS_URI` 与 `ROS_DOMAIN_ID`（不依赖用户的 `~/.bashrc` 或 `~/.zshrc`）。
- **排障首查命令**：遇到节点在线却不通，第一时间核对收发两端实际进程的真实环境变量：

```bash
tr '\0' '\n' < /proc/<pid>/environ | grep -E 'ROS_|RMW_|CYCLONE|FASTRTPS'
```
