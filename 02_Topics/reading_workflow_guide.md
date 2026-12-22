---
type: topic
title: "AI-Native 论文与文章阅读工作流（无 Zotero 极简版）"
date: 2026-12-22
status: done
tags: [topic, workflow, reading]
---

# AI-Native 论文与文章阅读工作流（无 Zotero 极简版）

> 面向算法与系统研发工程师：**不囤 PDF 尸体、不维护两套数据库**，用 `Obsidian (second_brain) + Obsidian Web Clipper + NotebookLM + Antigravity Agent` 跑通「一键收集 → AI 协同精读 → 结构化沉淀 → 跨设备免费同步」。

---

## 一、四环极简流水线

1. **发现与一键剪藏（Capture）**
   - **技术博客 / 公众号网页版 / 知乎 / GitHub**：浏览器点击 **Obsidian Web Clipper**，自动剪成干净 Markdown 落入 `00_Inbox/Clippings/`。
   - **arXiv / alphaXiv 论文**：
     - 浏览器点 **Obsidian Web Clipper** 自动命中 `arXiv / alphaXiv 论文一键收藏` 模板，直接建档到 `02_Topics/Papers/`；
     - 或者更直接：把链接/本地 PDF 直接发给 Antigravity，说一句 **“精读这篇论文存入 Obsidian”**（自动触发 `reading-digest` Skill）。
2. **重度多篇对比研读（Synthesize）**
   - 同主题有 5–10 篇 PDF 需要横向对比时，直接扔进 **NotebookLM**（充分利用 Google AI Ultra 高配额度），零幻觉做跨论文对比问答或音频速览。
   - 特别值得永久留底的 PDF 原件，统一放进 **Google Drive 的 `Papers/` 文件夹**，只把分享链接填进笔记头部的 `drive_pdf:` 字段，绝不把几十 MB 的 PDF 塞进 Git 仓库。
3. **单篇深度拆解与入库（Digest）**
   - 在 Antigravity 里直接召唤 `reading-digest` Skill：
     - `帮我精读这篇论文 <arXiv/alphaXiv链接或PDF路径>，写进 Obsidian`
     - `帮我消化一下 Clippings 里新收藏的几篇文章`
     - `对比一下我 Papers 库里关于 XX 的几篇笔记`
   - Agent 会按研发视角（第一性原理、输入输出与频率、工程隐坑、脱敏启发）写入 `02_Topics/Papers/`，并在公司机自动跑 `check-sanitize` 防泄露。
4. **跨设备免费同步与回顾（Sync & Recall）**
   - Obsidian 内置 `Git` 插件自动在 Ubuntu / Windows / 未来 macOS 间同步纯文本 Markdown；
   - 打开 [[Dashboard]] 即可通过 Dataview 看到所有论文与待消化文章，按 `Omnisearch` 快捷键实现中英文秒级全文检索；
   - 个人秘书（`daily-secretary`）巡检时也会自动留意堆积未消化的 `Clippings/` 并提醒你挑高价值的精读。

---

## 二、1 分钟配置 Obsidian Web Clipper（只需做一次）

1. 在 Chrome / Edge 商店安装官方免费扩展：**Obsidian Web Clipper**。
2. 点开扩展图标 → 右上角 **齿轮设置 → Templates → Import**，依次导入本仓库预置好的两份 JSON 模板：
   - `04_Templates/web_clipper/article-clipper.json`（通用技术文章/公众号剪藏 → 落入 `00_Inbox/Clippings/`）
   - `04_Templates/web_clipper/arxiv-paper-clipper.json`（打开 `arxiv.org/abs/*` 或 `alphaxiv.org/abs/*` 自动触发 → 落入 `02_Topics/Papers/`）
3. 在插件设置中把目标仓库（Vault）名称填为 `second_brain` 即可（Windows / Ubuntu / macOS 均适用）。
