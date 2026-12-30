---
type: paper
title: "Resume, Don't Restart (ChunkResume)：消除动作块切换「进度倒退」的无训练执行策略"
date: 2026-12-30
year: 2026
area: [VLA, Embodied-AI, Action-Chunking, Real-Time-Control]
status: done
rating: 5
source: "https://arxiv.org/abs/2612.46317"
code: "https://muqy1818.github.io/chunkresume"
drive_pdf: ""
tags: [paper, vla, action-chunking, rtc, pi05, act, real-time-control, robotics]
---

# Resume, Don't Restart (`ChunkResume`)：消除动作块切换「进度倒退」的无训练执行策略

> 原文链接：[arXiv:2612.46317](https://arxiv.org/abs/2612.46317) · [alphaXiv](https://www.alphaxiv.org/abs/2612.46317) ｜ 项目主页：[muqy1818.github.io/chunkresume](https://muqy1818.github.io/chunkresume) ｜ 作者：Weijue Bu, Jingfeng Zhang, Jilong Wang, Qiheng Lyu, Xingjun Ma（2026-12-29）
>
> **交互式论文精读专著（`academic_sage` 日/夜低对比学术风 · 6 章可玩版）**：[打开离线交互专著（含 Eq. 5 活体 PD 物理仿真、三跑道移垫赛跑 + App. H 证明、双对齐显微镜 + Alg. 1 实时分支、RTC Fig. 7 曲线与 5 维实证看板）](../../03_Visuals/interactive/2026-12-30_radar_action_chunk_progress_regression.html)
>
> ![[2026-12-30_radar_action_chunk_progress_regression.webp]]

---

## 1. 一句话核心贡献（TL;DR）
- 首次揭示并形式化了动作块策略（ACT / $\pi_0$ / $\pi_{0.5}$）在每次切换新 Chunk 时普遍发生的 **Progress Regression（进度倒退）**——由位置执行器的物理跟踪滞后 $\ell$ 引发、即使在零推理延迟（$d=0$）下依然存在且无法靠替换无滞后本体输入消除；据此提出 **100% 无训练、单次仅耗时 `0.15 ms` 的执行层算法 `ChunkResume`**，通过「块时间对齐（Chunk Alignment）+ 跟踪对齐（Tracking Alignment）」动态估算续接下标并只在耗尽/失跟/改计划时切换，在 DuoBench、ALOHA 仿真与真机 $\pi_{0.5}$ + RTC 实验中同时兼得短周期响应速度与长周期执行效率。

---

## 2. 第一性原理：到底解决了什么本质瓶颈？

- **旧范式/基线的真正痛点（为什么缩短执行步长 $s$ 反而容易超时失败？）**：
  1. **位置控制器的物理跟踪滞后 $\ell$ 不可避免（Appendix C, Eq. 5 & Table 9 因果干预）**：
     - 关节位置伺服动力学满足 $m\ddot{q}^{\mathrm{obs}} = k_p(q^{\mathrm{cmd}}-q^{\mathrm{obs}}) - (k_v+b)\dot{q}^{\mathrm{obs}} - \tau_L$。匀速推进（$\ddot{q}=0$）时必须保持非零误差抵消阻尼与外载：$q^{\mathrm{cmd}}(t) - q^{\mathrm{obs}}(t) = \frac{k_v+b}{k_p}v + \frac{\tau_L}{k_p}$，故无载固有时间滞后 $\ell_{\mathrm{sec}} = (k_v+b)/k_p$（DuoBench 中 $k_v=0.1k_p \implies 0.10\text{ s}$，30 Hz 下正好 `3` 步；真机 30 Hz 臂约 `2–4` 步），叠加推理耗时 $d$ 后总块滞后为 **$\delta = \ell + d$**（Proposition 1）。
     - **Table 9 因果增益干预铁证**：单独调 $k_p$ 时，`0.5× kp` 滞后升至 `4.3` 步（$\delta_{\mathrm{eff}}=5.60$），默认 `1× kp` 为 `2.2` 步（`3.85`），`2× kp` 降至 `1.0` 步（`3.05`）；而**同时翻倍 `2× kp & 2× kv`（保持时间滞后比 $k_v/k_p$ 不变）时，滞后维持 `2.2` 步且 $\delta_{\mathrm{eff}}=4.09 \approx 3.85$ 几乎不变**！直接证明驱动进度倒退的是物理时间滞后比而非绝对刚度；且即便滞后压到 `1` 步，仍残留约 `2` 步系统级倒退。
  2. **重启代价随切块次数线性爆炸（Corollary 1 & Appendix H, Eq. 8）**：理想耗时 $T$ 步的任务每重启 $K$ 次总步数精确为 $N = T + \delta K$，固定周期 $s$ 时满足极紧上下界 $\frac{(T-\delta)s}{s-\delta} \le N \le \frac{Ts}{s-\delta}$（连续拟合 $\delta_{\mathrm{eff}}=4.36$ 预测 $s=30$ 相对 $s=100$ 的额外耗时为 `14.7` 步，实测恰为 `14.7` 步；$s=10$ 预测 `208.0` 步 vs 实测 `208.2` 步）。以 DuoBench `transfer_gate`（上限 `523` 步）在理想零推理延迟（$d=0$）下跑 ACT 为例：$s=100$ 仅需 `455` 步顺利过关，而 $s=10$ 因每 10 步重启一次把进度反复拉回，竟耗至 **`626` 步超时失败（`0/50`）**；ALOHA `Transfer Cube` 上 ACT 全块（$s=100$）成功 `160/200`，改为 $s=10$ 重启后断崖跌至 **`9/200`**！
  3. **三大现有分支均未触及根因**：
     - *延迟补偿*（RTC / ReMAC / VLASH / PTS）：只补偿推理延迟 $d$（从 $j=d$ 启动），残留跟踪滞后 $\ell$；实测真机 $\pi_{0.5}$ + RTC 在切块瞬间受引导仅落后 `0.4` 步，但 **12 步后引导减弱立刻回落至落后 `1.6` 步**；
     - *平滑执行*（BID / SEAM / Legato / Temporal Ensembling）：只消突变，仍重复执行旧指令；
     - *自适应步长*（PACE / ChunkTrust / AAC / TDHD / AutoHorizon / DVAC）：只选何时切换 $s$，切换时仍从 $j=0$ 重启。
  4. **极关键的反证实验（Section 4.8.2）**：作者把训练 ACT 时的输入关节态 $q^{\mathrm{obs}}$ 强行替换为无滞后的历史指令 $q^{\mathrm{cmd}}$ 重新训练，**进度倒退中位数几乎不变**（`transfer_gate` 仍为 `4` 步、`carry_pot` 负重下仍为 `12` 步）——因为**相机 RGB 图像里依然真实拍到了物理滞后的机械臂**！这从第一性原理证明必须在**执行层显式跳过已下发动作**。

- **本文的关键破局点**：
  - 把问题从「何时查策略（When to query）」拓展为正交的 **「切到新块后从第几步续接（Where to resume）+ 是否有必要提前切块（Whether to switch）」**；
  - 用类似时间延迟估计（Time-Delay Estimation）的双对齐机制在线估计动态变化的 $\hat{\delta}$ 与 $\hat{\lambda}$，并显式区分「正常跟踪滞后」与「重负载失跟（Tracking Loss）」。

---

## 3. 核心架构、表示与关键工程细节

- **输入 / 输出表征与频率**：
  - 评估对象为**绝对关节位置 + 夹爪目标**动作空间：DuoBench 双臂 FR3（`16-DoF`，ACT $H=100, s=10$；$\pi_{0.5}$ $H=50, s=15$）、ALOHA 双臂（`50 Hz`，ACT $H=100$；$\pi_0$ $H=50$）、真机单臂 6-DoF `reBot B601-RS` + 柔顺夹爪（`30 Hz`，顶视 + 腕部双相机，$\pi_{0.5}$ 异步笔记本推理 `~180 ms` 即 $d \approx 5\text{–}6$ 步）。

- **Algorithm 1 核心公式与 4 分支决策逻辑（零训练，单次 `0.15 ms` @ 单核 CPU）**：
  1. **块对齐（Chunk Alignment，Eq. 2）**——在策略归一化动作空间 $\bar{A}$ 上对齐窗口 $w=10$、搜索范围 $|\sigma| \le J$（默认 $J=15$，异步扩展至 $J+d$）：
     $$\hat{\delta} = \arg\min_{\sigma \in S} D(\sigma), \qquad r_{\mathrm{plan}} = \frac{1}{u}\min_{\sigma \in S} D(\sigma), \qquad D(\sigma) = \frac{1}{h_\sigma}\sum_{j=0}^{h_\sigma-1}\left\|\bar{A}_{\mathrm{new}}[j] - \bar{A}_{\mathrm{cur}}[i-\sigma+j]\right\|_2$$
     其中 $u$ 为预先标定的相邻动作步长中位数（DuoBench ACT `0.06039`，$\pi_{0.5}$ `0.04140`），使 $r_{\mathrm{plan}}$ 无量纲（$r_{\mathrm{plan}}=6$ 意为最佳对齐后仍差 6 个典型步长）。**Proposition 2** 证明只要两次预测噪声 $\eta < \gamma/2$，即可精确恢复 $\hat{\delta} = \delta$。
  2. **跟踪对齐（Tracking Alignment，Eq. 3）**——在机械臂关节历史（不含夹爪）上用 $\ell_1$ 搜最佳移位 $\hat{\lambda}$、$\ell_2$ 算残差 $r_{\mathrm{track}}$（单位 rad）：
     $$\hat{\lambda} = \arg\min_{0 \le \lambda \le \min(J, t-w)} \sum_{t'=t-w}^{t-1}\left\|q^{\mathrm{cmd}}_{t'-\lambda} - q^{\mathrm{obs}}_{t'-1}\right\|_1, \qquad r_{\mathrm{track}} = \frac{1}{w}\sum_{t'=t-w}^{t-1}\left\|q^{\mathrm{cmd}}_{t'-\hat{\lambda}} - q^{\mathrm{obs}}_{t'-1}\right\|_2$$
     无负载时 $r_{\mathrm{track}}$ 中位仅 `0.015–0.020 rad`，双臂共抬锅负重时跃升至 `0.074–0.078 rad`，阈值 $\epsilon = 0.07\text{ rad}$ 清晰区分正常滞后与失跟。
  3. **四分支切换与续接规则（Eq. 4，默认 $w=10, J=15, c=6, \epsilon=0.07\text{ rad}$）**：
     - **分支 1 · 当前块即将耗尽**（$H - i < s$）→ 切换并从 $j = \mathrm{clip}(\hat{\delta}, 0, J)$ 续接；
     - **分支 2 · 跟踪丢失**（$t \ge w$ 且 $r_{\mathrm{track}} > \epsilon$，如重负载卡阻）→ 切换但**上限截断为 $j = \mathrm{clip}(\hat{\delta}, 0, \hat{\lambda}+1)$**（避免跳过多步丢掉纠偏动作）；
     - **分支 3 · 计划改变**（$r_{\mathrm{plan}} > c$，如目标移动或抓取失败重试）→ 切换并从 $j = \mathrm{clip}(\hat{\delta}, 0, J)$ 续接；
     - **分支 4 · 其余情况**（计划未变且跟踪正常）→ **丢弃冗余 $A_{\mathrm{new}}$，继续执行 $A_{\mathrm{cur}}[i]$**。
  4. **与 RTC 的正交合体（`ChunkResume + RTC`，Appendix F）**：
     - 因为 RTC 引导会把 $A_{\mathrm{new}}$ 拉向 $A_{\mathrm{cur}}$ 导致 $r_{\mathrm{plan}}$ 失效，合体版去掉 $r_{\mathrm{plan}}$ 过滤（每次查询都切换），将 **RTC 引导目标与续接下标同时前移至 $d + \sigma$**；
     - **真机在线估 $\sigma$ 技巧**：在每次切块后**越过前 6 步 RTC 引导区**，对后续 9 步做块对齐测量残余退步，跳过静止期（路径长度 $<3^\circ$），取最近 3 次有效估计的中位数并裁剪到 $[0, 6]$。

- **核心实验结果（全部来自论文实测）**：
  - **DuoBench 5 项双臂任务（250 局，同步 $d=0$，Table 3）**：
    - ACT：短周期 `43/250`（`transfer_gate 0/50`）｜最优定长 `62`（$s=30$）｜最优自适应 PACE `56` → **`ChunkResume` `79/250`**（对所有基线 95% 配对 CI > 0）。
    - $\pi_{0.5}$：短周期 `37/250`（`transfer_gate 0/50`）｜长周期 `47`｜最优自适应 ChunkTrust `49` → **`ChunkResume` `55/250`**（查询频率与短周期齐平：`49` vs `50` Q/ep）。
  - **ALOHA 跨基准泛化（200 局，Table 5）**：ACT `Transfer Cube` ($s=10$) `9 → 156/200`（`+147`）；ACT `Insertion` ($s=10$) `0 → 29/200`；$\pi_0$ `Transfer Cube` ($s=10$ / $s=5$) `115 → 143` / `93 → 134`。
  - **异步推理（$d=3$ / $d=6$，Table 6）**：ACT 保持 `79` / `76`（`s=10+comp` 仅 `39` / `46`）；$\pi_{0.5}$ 上 `ChunkResume + RTC` 达 `66` / `70`（RTC 单独为 `65` / `61`），且成功局中位完成时间快 **`19` / `13` 步**。
  - **真机 $\pi_{0.5}$ + RTC（30 局 ABBA 对照，Table 4）**：
    - 静态抓 4 方块：RTC `18/30`、`28.0 s`（+12 步滞后 `1.6` 步）→ **`ChunkResume + RTC` `24/30`、`25.9 s`（快 `2.1 s`，$p<0.001$；滞后降至 `0.4` 步，$p<10^{-5}$）**，快于遥操均值 `27.1 s`；
    - 旋转转盘（28 s/圈）抓动态方块：RTC `25/30`、`25.0 s`（滞后 `1.6` 步）→ **`ChunkResume + RTC` `26/30`、`23.3 s`（快 `1.7 s`，$p<0.001$；滞后降至 `0.5` 步）**，快于遥操均值 `24.2 s`。
  - **速度与响应双赢（Section 4.7）**：恢复短/长周期速度差的 **`90%–98%`**，面对 `14 / 20 cm` 目标突移中位响应仅 **`15 / 5` 步**（长周期 $s=100$ 需 `95` 步）。

---

## 4. 批判性审视：局限性与真机落地隐坑

1. **Chunk-Relative Delta 动作空间不可直接套用 Eq. 2**：本文全篇基于**绝对关节目标**位置控制；对于 `openpi` $\pi_{0.5}$ 这类输出「相对首帧观测的 Delta 关节块」的模型，必须先用对应查询时刻的基准关节态还原到统一绝对关节坐标系后再做块对齐，否则坐标系偏移会直接污染 $\hat{\delta}$ 与 $r_{\mathrm{plan}}$。
2. **随机采样策略（Flow Matching / Diffusion）显著削弱 $r_{\mathrm{plan}}$ 过滤**：消融显示（Section 4.6）$r_{\mathrm{plan}}$ 在确定性 ACT 上砍掉了 `54%` 的冗余切块，但在随机采样的 $\pi_{0.5}$ 上仅砍掉 `18%`（因不同采样噪声天然拉大块间距离），这也是为何论文在 $\pi_{0.5}$ + RTC 上干脆关闭 $r_{\mathrm{plan}}$、仅保留 $d+\sigma$ 偏移续接；在我们的闭环工程中配合 `fixed_noise = true` 有望同时提升 $\pi_{0.5}$ 块对齐信噪比。
3. **启动冷历史边界坑（Appendix E）**：在 $t < w + \lambda$ 初期，缺少历史指令缓存会迫使 $\lambda=0$，导致正常运动误报 $r_{\mathrm{track}} > \epsilon$ 并错误压低续接下标；工程实现必须在热身前 `w + J` 步屏蔽失跟测试或用初始静止位姿预填历史环形缓冲。
4. **静止/慢速段对齐歧义**：机械臂几乎不动（窗口关节路径总长 `< 3°`）时多移位距离近乎相等，在线估 $\sigma$ 必须加运动幅值门控跳过静止窗，否则会估计出随机跳变移位。
5. **与接触力/预紧角的耦合边界**：本文仅验证了刚性位置跟踪与轻载/抬锅场景；在强接触夹持（如灵巧手握细杆/勺柄依赖 `+4°~+10°` 位置超调产生预紧力）场景下，手部关节稳态 $q^{\mathrm{cmd}} - q^{\mathrm{obs}}$ 恒大于零并非“跟踪丢失”，因此 **Tracking Alignment 绝不能纳入灵巧手手指关节**（须严格遵循论文只用机械臂关节做 $r_{\mathrm{track}}$ 的设计）。

---

## 5. 对个人技术体系的启发（通用脱敏版）

- **可直接借鉴的思想或工程模式**：
  1. **零训练、0.15 ms 低成本落地 Rust 推理执行核**：`ChunkResume` 仅需维护最近 `w + J` 步的 `q_cmd` / `q_obs` 环形缓冲与当前/新 Chunk 对比，几乎零侵入即可接入现有推理执行器，解决高频切块顿挫与重复动作导致的整机节拍拖慢；
  2. **把「跟踪残差 $r_{\mathrm{track}}$」同时复用为负载/卡阻安全遥测**：不需额外力矩传感器，仅靠时延对齐后的关节残差就能无监督区分自由运动（`~0.015 rad`）与受阻/负重态（`>0.07 rad`），可作为 Robot Peripheral Protocol `Interrupts` 层的轻量级卡阻检测信号；
  3. **RTC 部署避坑**：单纯用 RTC 只补偿了推理期 $d$ 步延迟，切块 12 步后仍会因执行器滞后退步；真机落地 RTC 时应一步到位加上越过引导区的在线 $\sigma$ 估计与 $d+\sigma$ 前移。
- **衍生的好奇心火花（已同步记录至 `curiosity_backlog`）**：
  - 将 `ChunkResume` 的块对齐扩展到 **Chunk-Relative Delta + `fixed_noise` Flow Matching VLA**，验证配合 `fixed_noise` 后能否在 $\pi_{0.5}$ 上也恢复类似 ACT 的高效 $r_{\mathrm{plan}}$ 冗余切块过滤？
