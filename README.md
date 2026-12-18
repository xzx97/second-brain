# Second Brain（个人知识库与探索项目）

本目录是 **三合一单目录** 设计：
1. **Obsidian Vault**：在 Obsidian 中选择「打开本地文件夹作为仓库」指向本目录即可使用。
2. **Antigravity 独立探索项目**：在 Antigravity 侧边栏 `Projects` 中添加本目录，专门承接非业务线的技术探索、论文深挖与个人秘书巡检。
3. **跨设备同步仓（Ubuntu / Windows / macOS）**：已初始化为标准 Git 仓库，未来可二选一开启同步：
   - **路线 A（推荐，全自动化最稳）**：在 GitHub 新建一个私有仓库（例如 `second-brain`），绑定远程后在 Obsidian 安装 `Obsidian Git` 插件（或由个人秘书自动同步）：
     ```bash
     git remote add origin git@github.com:<your-user>/second-brain.git
     git push -u origin main
     ```
   - **路线 B（直接利用 Google Drive 空间）**：在 Obsidian 中安装社区插件 `Remotely Save`，登录 Google Drive 并开启端到端加密。

## 公私隔离说明
- 本目录 (`second_brain/`) **只存脱敏后的通用技术认知、论文笔记、个人工具手册与好奇心待深挖清单**。
- 公司电脑上的完整工作日报、内网服务器配置与项目源码级复盘，单独存放在同级目录 `../work_local/`（不纳入本 Git 仓库，永不跨机同步）。
