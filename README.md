# VersionCite

版本感知的中文可溯源 RAG 知识库：研究并评测文档更新后，**答案新鲜度**与**引用新鲜度**是否同步。

> 项目状态：阶段 0（仓库初始化）完成，W1 尚未开始。

## 解决什么问题

普通 RAG 在文档更新后，即使答案用上了新事实，引用也可能仍然指向旧版本文档；反过来，引用版本正确也不代表答案一定用了当前事实。本项目把这两个“新鲜度”拆开评测：

- 答案是否正确使用了当前版本的事实；
- 引用是否指向当前版本、且其正文支持答案；
- “答案正确但引用旧版本”的比例有多高；
- version filter、prompt 约束、recency order、全量重建/增量更新等轻量机制的效果和代价。

## 当前方案

- 语料：自写合成的中文技术文档 / API 手册（虚构的“青舟云对象存储开放平台”），不包含版权或隐私内容。
- 版本语义：只做“当前最新版本”；旧版本只作对照和审计。
- 索引：Chroma（向量检索 + metadata filter）+ SQLite（文档/版本/chunk 元数据）。
- 模型：Ollama `bge-m3`（embedding）+ `qwen2.5:7b` / `qwen2.5:1.5b`（生成）。
- 评测：受控事实、确定性精确匹配、引用版本校验、Wilson 95% CI、按 fact 配对的 bootstrap。

## 相关研究

本项目不宣称新算法，也不宣称最早提出“答案新鲜度”或“生命周期忠实性”。相关工作和差异会持续记录在项目文档中，主要参考：

- [StaleBench](https://github.com/KaranSinghDev/StaleBench)
- [Lifecycle Faithfulness](https://aclanthology.org/2026.groundlm-1.18/)
- [verifiable-rag / rag-rack](https://github.com/firish/rag-rack)

## 当前状态

阶段 0：仓库已建立。接下来进入 W1：复核定稿、搭最小环境与评测规范。

结果表目前尚未产生；后续只在冻结的 test 集上报告正式数字。
