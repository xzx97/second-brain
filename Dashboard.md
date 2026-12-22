# Second Brain 控制台（Dashboard）

> 快捷入口：[[00_Inbox/curiosity_backlog|✨ INTP 好奇心深挖雷达]] ｜ [[00_Inbox/sanitized_staging|🛡️ 脱敏待审草稿区]] ｜ [[02_Topics/reading_workflow_guide|📖 论文与文章阅读工作流]] ｜ [[AGENTS|📜 Agent 规范]]

---

## 📄 论文精读库（`02_Topics/Papers`）

```dataview
TABLE area AS "领域", status AS "状态", rating AS "价值(1-5)", date AS "日期", source AS "原文"
FROM "02_Topics/Papers"
SORT date DESC, file.mtime DESC
```

---

## 📥 待消化剪藏与文章（`00_Inbox/Clippings`）

```dataview
TABLE status AS "状态", date AS "收藏日期", source AS "来源"
FROM "00_Inbox/Clippings"
WHERE status != "done"
SORT file.mtime DESC
LIMIT 15
```

---

## 📚 技术专题与工具手册（`02_Topics`）

```dataview
TABLE type AS "类型", status AS "状态", date AS "日期"
FROM "02_Topics" AND -"02_Topics/Papers"
SORT file.mtime DESC
```

---

## 🗓️ 最近每日认知简报（`01_Daily`）

```dataview
LIST
FROM "01_Daily"
SORT file.name DESC
LIMIT 10
```
