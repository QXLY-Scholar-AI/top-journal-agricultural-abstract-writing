# 参考语料说明

本目录的两份 JSONL 是用户整理的2026年文章摘要结构化语料：

- 《中国农村经济》：89条
- 《农业经济问题》：98条
- 合计：187条

每行一个 JSON 对象，主要字段包括 `journal`、`year`、`issue`、`title`、`authors`、`abstract_summary`、`keywords`、`pages`、`source` 和 `abstract_status`。

其中 `abstract_summary` 是根据文章详情页摘要整理出的规范化摘要，不是逐字原文。`pages` 为“待补”的记录只表示页码未从截图中确认，不影响其用于结构分析。
