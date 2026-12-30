---
type: topic
title: "「机器人作为计算机外设」与多策略 Slot 解耦架构备忘"
date: 2026-12-23
status: done
leverage: high
tags: [topic, architecture, robotics, rua, agent]
---

# 「机器人作为计算机外设」与多策略 Slot 解耦架构备忘

> **视觉交互版（`editorial_atelier` 钢笔淡彩杂志风）**：[打开离线交互页（含沙漏四层协议切换）](../03_Visuals/interactive/2026-12-30_robot_peripheral_atelier.html)
>
> ![[2026-12-30_robot_peripheral_atelier.webp]]

## 1. 沙漏模型：把机器人抽象为计算机的「智能外设」

参考计算机从专用军用机走向通用生态的演进规律（ISA / POSIX / USB / OpenGL 构成的沙漏架构），具身智能摆脱「本体 × 任务」组合爆炸的关键在于分层解耦：让通用数字大脑（LLM / Coding Agent）专注逻辑、规划与数字工具协同，而将机器人定义为标准接口的特殊外设。

面向智能外设的极简协议（Robot Peripheral Protocol）应至少定义 4 个核心面：

- **`Manifest`**：本体自由度、传感器拓扑与可用技能清单自描述；
- **`Primitives & Neural Skills`**：统一封装确定性几何原语与学习型神经技能（如 VLA/RL 策略），显式声明超时与成功/失败终止条件；
- **`Interrupts & Telemetry`**：异步遥测状态流与标准化物理异常中断码（碰撞、丢物、限位触发）；
- **`Safety Envelope`**：不可被上层 Agent 覆盖的底层硬实时安全约束（关节限位、力矩阈值、急停）。

## 2. 多策略混编的 Slot-Skill 契约解耦与状态机防双跳

在实际长程作业中，单一模型往往无法通吃所有阶段，常见需求是在同一条任务流水线内混编多个不同权重或不同执行器（如左手/右手专精策略、不同阶段模型）：

- **编排与实现解耦**：任务流程中的每个阶段应抽象为标准 **Slot**，模型或控制器仅作为可插拔的 **Skill 实现**，通过统一匹配契约对齐输入观测、动作空间与阶段退出判定，避免流程逻辑与特定模型内部阶段编号硬耦合。
- **跨权重/跨执行器边界防双跳原则**：当人工干预或调度器触发「推进至下一阶段」且跨越不同模型权重或执行器边界时，必须显式隔离旧执行器的残留完成信号（`Done` 状态），避免切入新 Slot 后立即被陈旧完成态消费而触发「连续跳过下一环节」的状态机双跳缺陷。

## 延伸深挖

- 关联好奇心雷达：[[00_Inbox/curiosity_backlog|Robot Peripheral Protocol v0.1 草案 & Skill-Slot Contract]]
