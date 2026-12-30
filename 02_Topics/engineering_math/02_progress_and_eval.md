---
type: topic
title: "模块 1 学习进度、评测记分卡与错题复测档案"
date: 2026-12-30
status: active
leverage: high
tags: [topic, engineering-math, tracker, evaluation]
---

# 模块 1 学习进度、评测记分卡与错题复测档案

> **总地图**：[[00_engineering_math_roadmap|工程数学全景总地图]] ｜ **教学方案**：[[01_module1_complex_analysis_syllabus|模块 1 教学方案与三维评测体系]]
> **冷启动提示**：每次开新短会话学习前，Agent 优先读取本文件即可在 3 分钟内还原当前进度、盲区与待复测错题。

---

## 1. 当前状态快照

- **当前阶段**：`前置摸底体检中（Diagnostic Pending）`
- **已完成单元**：`0 / 8`（Unit 1–7 + Capstone）
- **Unit 0 最小前置补丁裁决**：待 7 题摸底结果回填后动态生成
- **实验代码仓（GitHub 私有库）**：[xzx97/eng-math-lab](https://github.com/xzx97/eng-math-lab)（SSH: `git@github.com:xzx97/eng-math-lab.git` ｜ 本地 `~/Documents/learning/eng-math-lab/`，已初始化 `uv` 环境并通过 smoke tests）
- **Google Drive 云端镜像目录**：[Engineering_Math](https://drive.google.com/drive/folders/1nlqd2JC7B0F1mFlZ3ALNNkW6yMvRe13Z)（Folder ID: `1nlqd2JC7B0F1mFlZ3ALNNkW6yMvRe13Z`）
  - `00_engineering_math_roadmap.md` → Drive ID: `11qpnmNN9LqnQafSQfHq43zwtzvwM4fTX`
  - `01_module1_complex_analysis_syllabus.md` → Drive ID: `1rcttY443VWOuvEJwsoycTHX0x432A6Cb`
  - `02_progress_and_eval.md` → Drive ID: `1KU8FCB5peUnVsnVWQTdNcL5tjcFyDMQk`
  - *(跨端同步约定：更新文档后优先使用 `gdrive mutate update <ID> <本地路径>` 原地覆写，保持云端链接不变、不产生重复副本；后续 PDF/手写推导图/仿真图表与交互 HTML 均上传至同一云端目录。)*

---

## 2. 前置摸底体检记录（Diagnostic Baseline）

| 题号 | 考察前置能力 | 对应下游核心章节 | 实测评级（稳固 / 生疏 / 缺失） | 诊断简注与裁剪结论 |
| :---: | :--- | :--- | :---: | :--- |
| **Q1** | 复数极坐标、欧拉公式与旋转几何 | Unit 1 / 4 / 7 | `待测` | — |
| **Q2** | 多元偏导与拉普拉斯调和算子 | Unit 1 / 2 | `待测` | — |
| **Q3** | 平面曲线积分、保守场与 Green 公式 | Unit 2 | `待测` | — |
| **Q4** | Taylor 幂级数与收敛半径直觉 | Unit 3 | `待测` | — |
| **Q5** | 二阶常系数 ODE 特征根与衰减/振荡模态 | Unit 5 | `待测` | — |
| **Q6** | 广义指数积分与复参数收敛域直觉 | Unit 4 / 5 | `待测` | — |
| **Q7** | LTI 频率不变性与 30Hz 采样混叠手感 | Unit 4 / 7 | `待测` | — |

---

## 3. 分单元三维通关记分卡（过关门槛：总分 ≥ 80 且无红线挂科）

> 红线要求：概念反例 ≥ 25/35 ｜ 闭卷手算 ≥ 28/40 ｜ Python 对拍 ≥ 18/25

| 单元 | 主题 | 概念 (35) | 手算 (40) | 实验 (25) | 总分 (100) | 掌握级 | 状态 | 完成日期 |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Unit 0** | 最小前置补丁（动态） | — | — | — | — | — | `待裁剪` | — |
| **Unit 1** | 复平面几何与解析刚性（C-R） | — | — | — | — | L0 | `未开始` | — |
| **Unit 2** | 复围道积分与 Cauchy 定理 | — | — | — | — | L0 | `未开始` | — |
| **Unit 3** | Laurent 展开、奇点与留数定理 | — | — | — | — | L0 | `未开始` | — |
| **Unit 4** | Fourier 变换、卷积与混叠 | — | — | — | — | L0 | `未开始` | — |
| **Unit 5** | Laplace 变换、ROC 与 $s$-平面动力学 | — | — | — | — | L0 | `未开始` | — |
| **Unit 6** | 幅角原理、Nyquist 与延迟稳定性 | — | — | — | — | L0 | `未开始` | — |
| **Unit 7** | Z 变换、$s \to z$ 映射与数字控制 | — | — | — | — | L0 | `未开始` | — |
| **Capstone** | 延迟+采样离散闭环全链路大考 | — | — | — | — | L0 | `未开始` | — |

---

## 4. 跨周错题复测队列（Spaced Repetition Queue）

> 复测节奏：`+3 天 → +7 天 → +21 天`，连续 2 次闭卷独立答对变形题后标记 `已毕业`。

| 编号 | 来源单元 | 暴露的盲区 / 陷阱类型 | 首次出错日 | 下次复测日 | 连续通过 | 状态 |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: |
| *暂无* | — | — | — | — | — | — |

---

## 5. 停靠的延伸火花（与主线解耦，按需加餐）

- [ ] **Bode 敏感度积分（水床效应）**：Unit 6 过关后，用 Jensen 公式推导因果闭环的频段权衡极限。
- [ ] **Hilbert 变换与 Kramers-Kronig 因果约束**：Unit 5/6 过关后，看物理因果性如何把幅频和相频锁死。
- [ ] **从复平面旋转 $U(1)$ 到 3D 姿态 $SO(3)$ / 四元数 / $SE(3)$**：Unit 1 后与 6D 连续轨迹数学编码桥接。
- [ ] **频域谱视角看扩散/流匹配去噪（Spectral Bias）**：Unit 4 过关后，结合低通滤波理解由粗到细生成机制。
