---
type: topic
title: "代码驱动的数学/物理/机器人讲解视频流水线（Audio-First）"
date: 2026-12-26
status: done
leverage: high
tags: [topic, video, manim, remotion, mujoco, workflow]
---

# 代码驱动的数学/物理/机器人讲解视频流水线（Audio-First）

> **视觉交互版（`ink_wash_xuan` 水墨宣纸淡墨山水）**：[打开离线交互页（拨墨观势体验 Manim 八倍提速山形变化）](../03_Visuals/interactive/2026-12-30_video_pipeline_xuan.html)
>
> ![[2026-12-30_video_pipeline_xuan.webp]]

## 1. 为什么硬核技术科普应选「代码驱动」而非像素级视频生成？

数学推导、坐标系变换、机器人运动学与滤波算法对几何精度和因果一致性要求极高，像素级生成模型容易出现公式乱码与物理幻觉。采用代码驱动的程序化动画可实现 **100% 几何可控、公式矢量高清、零边际成本反复微调**。

## 2. 两条互补的成熟技术路线

- **路线 A（现代 3D/科技交互风）：Remotion + Three.js + KaTeX**
  - 适合机械臂雅可比矩阵、可操作度椭圆、奇异点、SE(3) 姿态变换与实时矩阵/卡片联动；无头 Chrome 可通过 `swangle` / `angle-egl` 实现秒级关键帧渲染。
- **路线 B（真实物理仿真 + 动态公式风）：MuJoCo（GPU EGL 离屏渲染）+ Manim + FFmpeg 双屏合成**
  - 适合卡尔曼滤波、动力学控制与强化学习策略对比；真实物理引擎输出无穿模轨迹，右侧 Manim 同步驱动概率分布与公式演化。

## 3. 实测关键提速与质量闭环技巧

1. **音频先行（Audio-First）**：先用 `edge-tts` 生成分段中文旁白并测量每段精确时长写入时间轴 JSON，再驱动视频帧与字幕严格对齐，彻底避免音画脱节。
2. **Manim 渲染 8 倍提速法**：严禁在 `always_redraw` 中每帧重建 Pango 中文 `Text` 对象（极慢，~3 it/s）；应将静态文字预创建，动态数值改用 `DecimalNumber` 刷新，速度可直接飙升至 `25+ it/s`。
3. **关键帧视觉自检**：全片渲染前先抽取 3–4 张代表性关键帧自查裁切、文字重叠、特殊 Unicode 组合符（如 `x̂` 在部分 CJK 字体下缺字）与 3D 补光，修净后再出 1080p 成片。

## 配套 Skill

- 已沉淀为全局可复用 Skill：`code-video-explainer`（含音频先行时间轴生成与关键帧抽检脚本）。
