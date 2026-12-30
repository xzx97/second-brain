---
type: topic
title: "机器人离线内网多机 Chrony NTP 主从时钟同步与漂移排查"
date: 2026-12-25
status: done
leverage: medium
tags: [topic, linux, chrony, ntp, robotics, ops]
---

# 机器人离线内网多机 Chrony NTP 主从时钟同步与漂移排查

> **视觉交互版（`bento_precision` 便当浅色 ↔ Linear 暗黑双态）**：[打开离线交互页（含漂移收敛模拟器与瀑布流探针）](../03_Visuals/interactive/2026-12-30_chrony_ntp_bento.html)
>
> ![[2026-12-30_chrony_ntp_bento.webp]]

## 1. 为什么几十秒级时钟漂移会直接击穿真机闭环监控？

在「板载主控机 ↔ 独立 GPU 推理机」直连的离线局域网架构中，传感器曝光时间戳（Header Stamp）由板载机打标，而推理延迟统计、观测帧龄（`obs_age_ms`）与超时熔断判定往往在推理机侧用本机 `wall clock` 做差值。一旦两侧未锁定同一 NTP 时钟源，即使硬件直连延迟仅数毫秒，系统时钟漂移几十秒也会导致监控报出数万毫秒虚假帧龄或触发安全超时拦截。

## 2. 离线内网标准主从拓扑（Chrony `local stratum` 模式）

无需公网时钟源，只需指定机器人主控机作为局域网孤岛主时钟（NTP Master）：

- **主控机（NTP Master）**：在 `/etc/chrony/conf.d/robot_master_server.conf` 配置：
  - `local stratum 10`（即使无上游公网 NTP 也对外宣告可信时间基准）；
  - `allow <ROBOT_LAN_SUBNET>`（仅放行机器人直连网段访问 UDP `123`）。
- **推理机（NTP Client）**：配置 `server <MASTER_IP> iburst prefer`，并开启 `makestep 1.0 3` 允许大偏差时快速步进对齐（大偏差渐进 slew 收敛速率仅约 ~90–100 ms/s，几十秒漂移需数分钟才追平，必要时可 `chronyc makestep` 强制瞬时对齐，注意避开正在运行的实时控制循环）。

## 3. 常见回归坑点与双场景共存实践

- **回归坑点**：板载机执行系统恢复/镜像回滚，或切换数采主机脚本时，`/etc/chrony/conf.d/` 下的自定义主时钟配置极易被重命名禁用（如 `.disabled-YYYYMMDD`），导致切回推理机后 UDP `123` 关闭、时钟再次产生数百毫秒至数十秒漂移。
- **双场景无冲突共存**：可在主控机同时保留上游 `server <UPSTREAM_HOST> iburst prefer` 与 `local stratum 10` + `allow <ROBOT_LAN_SUBNET>`——连上游数采机时自动跟踪上游，切回离线推理机时无缝退守为局域网孤岛主时钟，避免切机脚本反复禁用配置。
- **两行排障命令**：

```bash
# 客户端看是否锁源与偏差（确认存在 ^* <MASTER_IP> 且 Reach = 377）
chronyc sources -v && chronyc tracking

# 服务端看是否开放 UDP 123 与放行网段
ss -ulnp | grep :123 && ls -la /etc/chrony/conf.d/
```
