# INTP 好奇心与待深挖雷达（Curiosity Backlog）

> 记录平时在开发、论文或杂问中闪现、但当时没空展开的**高潜力技术火花**。
> 每日个人秘书巡检时会自动补充新火花，并按 **「主线杠杆 × 知识体系深度」** 推荐最值得深挖的选题。

---

## 🔥 高优先 · 值得系统深挖（高杠杆 / 可沉淀为核心护城河）

|  状态  | 选题                                       | 灵感来源            | 为什么值得深挖（系统价值）                                            | 30 分钟切入点                                                           |
| :--: | :--------------------------------------- | :-------------- | :------------------------------------------------------- | :----------------------------------------------------------------- |
| `待挖` | **RUA（Robot-Use Agent）与 Spotter 异常盯防机制** | 微内核架构与社区 RUA 对标 | 将慢速 VLM 规划与高频安全控制/事件中断（`on_event`）解耦，是下一代具身编排核心范式        | 拆解 `Fast-RUA` / `FlashRUA` 的 Spotter 状态机与中断恢复设计                    |
| `待挖` | **VLA 动作监督范式：`cmd` vs `state` 与接触力学预紧**  | 真机抓握预紧力与跨机零点分析  | 刚体接触下实测角与指令角的物理差值决定了闭环抓握力，同时涉及跨硬件个体零点标定与自适应阻抗            | 梳理位置控制/阻抗控制下的指令监督建模，以及硬件个体零点在线补偿方法                                 |
| `待挖` | **空间 6D 连续姿态轨迹的数学编码（SE(3) / Lie Group）** | 末端/相机轨迹编码调研     | 跨机器人、跨视角、跨帧率的连续轨迹统一表征，是世界模型与多本体 VLA 的底层数学基石              | 对比 6D 旋转连续表示、SE(3) 李代数插值与时间对齐编码器                                   |
| `待挖` | **Rust + PyO3 + DLPack 零拷贝跨语言数据面**       | 统一推理底座语言边界设计    | 既保留 Rust 控制核的无 GC/无 GIL 确定性，又能零拷贝把张量喂给 Python/PyTorch 生态 | 写一个 50 行最小 Demo 验证 Rust 托管缓冲区 → PyO3 → PyTorch `from_dlpack` 零拷贝链路 |
| `待挖` | **「机器人作为计算机外设」的沙漏体系架构（Robot Peripheral Protocol）** | 具身范式演进思考（System 0~2 / RUA） | 跳出「本体 × 任务」端到端拟合的组合爆炸，借鉴 ISA / USB / POSIX 信号与 MCP 定义 `Manifest / Skills / Interrupts / Safety Envelope` 四层契约，直接承接大模型 Agent 智力红利 | 起草 `v0.1` 协议草案，并用「数字-物理长程任务 / 强接触操作 / 断网与外力扰动」三类边界用例做反证压力测试 |
| `待挖` | **任务编排 Slot 与异构 VLA 技能阶段的接口解耦（Skill-Slot Contract）** | 多权重 VLA 混编与跨模型交接实践 | 解决单流程强绑定单模型及跨模型阶段定义漂移导致的边界跳变，为「多专家策略 + 确定性状态机」热插拔混编提供可组合抽象 | 抽象统一 Stage Slot 的前置守卫、执行契约与退出判定协议，设计防跨权重边界状态机双跳机制 |
| `待挖` | **流匹配 VLA 推理步数折中与端到端闭环延迟分解** | 真机高频控制抖动排查与 $\pi$ 系列 RTC 研习 | 量化相机曝光传输、图像解码与扩散/流匹配去噪各段延迟占比，平衡离线轨迹精度与闭环控制平滑度 | 在验证集上绘制 `denoise_steps = 1/2/4/10` 误差-耗时 Pareto 曲线，并与 RTC 异步流修复（Inpainting）做机制对比 |
| `待挖` | **Flow Matching 离线 Loss 陷阱与「偏心视觉伺服纠偏」的 Bayes 熵下限** | 仿真多色抓取 OOD 成功率从 80% 跃升至 97.8% 实验 | 注入受控偏心悬停与纠偏示教后，尽管离线 Flow Loss 因条件分布熵下限反而更高，但闭环 OOD 成功率大幅提升——揭示了状态覆盖与恢复轨迹（Recovery DAgger）的底层价值 | 从条件向量场期望误差推导多峰/扰动数据的 Bayes 熵下界，总结面向真机遥操作的最小成本纠偏采数范式 |
| `待挖` | **VLA 推理期 CUDA Graph / `torch.compile` 消除小 Kernel Launch 瓶颈** | `openpi` 源码精读与单卡 Eager BF16 耗时剖析 | 实测 300M 动作专家 10 步去噪在 Eager 模式下因 180 次小 Kernel Launch 反占 65% 延迟（远超 2.5B VLM Prefill 的 16%）；打通静态图捕获是真机压低 VLA 延迟至 50 ms 级的关键护城河 | 在去噪循环外层对比 `torch.compile(mode="reduce-overhead")` 与显式 `CUDAGraph`，用 `torch.profiler` 量化 CPU Launch 空泡消除收益 |
| `待挖` | **机器人推理与高频传感器录像的零拷贝异步解耦（Zero-Copy Async Telemetry）** | 30Hz 相机实录掉成 ~3Hz 卡顿日志的零阻塞改造 | 把录像与遥测采集从策略步进循环解耦，通过共享只读缓冲区回调在零阻塞推理下保真留存原生 30Hz/200Hz 数据，是事后逐帧归因与数据飞轮回流的关键基建 | 对比 Rust `Arc<Vec<u8>>` 广播通道与共享内存 RingBuffer 在多路高频视频落盘时的背压（Backpressure）与防丢帧策略 |
| `待挖` | **多传感器异构时间戳对齐（NTP 时钟偏差 vs 相机管线固有相位差）** | 新推理机多相机倒挂与跨流百毫秒偏差实测 | 即使主从机 NTP 误差归零，多路相机仍常因驱动打标时机（SOF 曝光 vs 用户态读取）和编解码链路差异存在 >100 ms 相对相位差，直接决定 30Hz 高频 VLA 的观测对齐上限 | 用外部快速运动/闪烁标定源实测各路相机相对本体关节的固有管线延迟，区分并建立独立于 NTP 的 Sensor Offset 补偿表 |
| `待挖` | **ChunkResume 块对齐适配 Chunk-Relative Delta + `fixed_noise` 流匹配策略** | 精读 `arXiv:2612.46317`（Resume, Don't Restart） | 在 0.15 ms 执行层即可跳过 $\delta=\ell+d$ 重复动作并复测 $r_{\mathrm{track}}$ 卡阻信号，但需先将 Delta 动作还原到统一绝对坐标系并排除灵巧手稳态预紧关节 | 在离线录包与仿真里对比「直接重启 vs RTC vs ChunkResume+RTC+`fixed_noise`」在 30Hz 闭环下的节拍提速与切块抖动 |

---

## 🌱 观察池 · 通用工程与兴趣探索（周末有空随时挑着玩）

| 状态 | 选题 | 灵感来源 | 简注 |
| :---: | :--- | :--- | :--- |
| `观察` | **Agent-Based 长期记忆架构（Tiered Memory + Graph/MOC）** | 会话管理与个人秘书搭建 | 探索本地 Markdown + 轻量索引如何避免“记忆腐烂（Memory Rot）” |
| `观察` | **单文件 HTML/WebGL 极简图形渲染技巧** | 之前聊过的单文件 Web 3A 游戏 | 纯兴趣探索：程序化纹理/着色器/几何压缩如何把完整 3D 场景塞进单个 HTML |
| `观察` | **AI Agent 时代的极简终端阅读与调试工具栈** | 终端工作站升级与插件内存泄漏排查 | 写代码重心向 Agent 迁移后，梳理以高速阅读、LSP 跳转、终端预览和零泄漏长驻会话为核心的 Neovim/Yazi/复用器配置哲学 |
| `观察` | **人机协同实时轨迹平滑微调（Shared Autonomy Smooth Nudging）** | 双臂耦合周期轨迹在线 6-DOF 位置微调实践 | 梳理策略执行期叠加热调偏移时，限速斜坡与五次多项式平滑切入如何兼顾实时响应、加速度连续与双臂刚体保姿约束 |
| `观察` | **滚动平铺桌面体系与 Wayland/X11 研发兼容性权衡（Niri vs GNOME PaperWM）** | Ubuntu 24.04 Niri / GNOME PaperWM + theme-switch 工作站演进 | 总结水平滚动工作区（论文 × 源码 × 终端并排零挤压）、`chezmoi` 跨机复现，以及 Wayland 下 OGRE/GLX 与 X11 会议投屏兼容边界的工程选型 |
| `观察` | **Agent 工程化闭环护栏设计（短会话冷启动 + Hooks 拦截 + 领域 Skill 复利）** | 开发者 Agent 工作流全景诊断（高建设度 × 低闭环度） | 探索「1 特性/故障 = 1 短会话（30k–100k 上下文黄金区）+ 外部状态文件冷启动 + `hooks.json` 安全拦截」的个人 AI 杠杆闭环 |

---

## ✅ 已深挖毕业（归档至 `02_Topics/`）

- `2026-12-29` — [代码驱动的数学/物理/机器人讲解视频流水线（Audio-First）](../02_Topics/programmatic_tech_video_pipeline.md)（已同步封装为 `code-video-explainer` Skill 并产出 1080p Blender 实片）
- `2026-12-29` — 批量毕业 6 篇工程专题：[VLA 延迟调优](../02_Topics/vla_closed_loop_latency_tuning.md) · [机器人外设与 Slot 架构](../02_Topics/robot_peripheral_and_slot_architecture.md) · [Flow Matching Loss 陷阱](../02_Topics/vla_flow_matching_loss_vs_ood.md) · [ROS 2 RMW 避坑](../02_Topics/ros2_rmw_shell_mismatch_pitfall.md) · [Chrony 离线时钟同步](../02_Topics/robot_lan_chrony_ntp_sync.md) · [Wayland/ROS 2 桌面避坑](../02_Topics/ubuntu_wayland_ros2_desktop_pitfalls.md)
- `2026-12-24` — [Pi0 到 Pi0.5 (`openpi`) 架构精读与闭环工程实战](../02_Topics/Papers/2026-12-24_pi0_to_pi05_openpi_deep_dive.md)
- `2026-12-18` — [Ubuntu 全局主题一键切换手册（theme-switch）](../02_Topics/ubuntu_theme_switch_guide.md)
