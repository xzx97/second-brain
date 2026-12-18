# Second Brain 控制台（Dashboard）

> 快捷入口：[[00_Inbox/curiosity_backlog|✨ INTP 好奇心深挖雷达]] ｜ [[00_Inbox/sanitized_staging|🛡️ 脱敏待审草稿区]] ｜ [[AGENTS|📜 Agent 脱敏与协作规范]]

---

## 📚 主题与论文知识库（`02_Topics`）

```dataview
TABLE type AS "类型", status AS "状态", date AS "日期"
FROM "02_Topics"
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

---

## 🌱 待整理收件箱（`00_Inbox`）

```dataview
LIST
FROM "00_Inbox"
SORT file.mtime DESC
```
