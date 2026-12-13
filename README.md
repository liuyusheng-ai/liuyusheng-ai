## 刘雨生

北京建筑大学 人工智能本科 · 2027 届 · 方向：**AI Agent / 大模型应用开发**

我做能上线、可评测、有安全边界的 Agent 系统。

**作品集** [liuyusheng-ai.github.io](https://liuyusheng-ai.github.io) · **邮箱** liuyusheng_ai@163.com

### 项目

| 项目 | 做了什么 | 评测结果 |
| --- | --- | --- |
| [多角色行业研究报告 Agent](https://github.com/liuyusheng-ai/langgraph-mcp-research-agent) | LangGraph 编排 Planner / Researcher / Writer，接入网页搜索、本地 RAG、MCP 三类工具，生成带编号引用的报告；Harness 做调用预算、超时重试、重复调用拦截和按 run_id 断点恢复 | 自建 30 题集（本地模型 + 真实搜索，另一系列模型评判引用忠实度），100/101 句获支持（99%）。按运行状态统计，不可回答题拒答 5/5 |
| [自然语言数据分析（Text-to-SQL）Agent](https://github.com/liuyusheng-ai/langgraph-text-to-sql-agent) | 问题理解 → Schema 检索 → SQL 生成 → 安全校验 → 执行 → 结果解释 6 节点图；SQL 校验或执行失败时限次自修复，超时不重试，输出 Plotly 图表配置 | 对抗用例 52/52 拦截；BIRD 500 条标准 SQL 误拦截 0 条；BIRD Mini-Dev 分层抽 150 题，剔除 1 题标准 SQL 超时，执行准确率 37.6%（56/149，本地 Qwen3.5 4B，全量表结构 + 自修复） |
| 肉牛养殖智能辅助系统（实习项目，代码保密） | RAG 知识库（444 份资料）+ 基于 ReAct 和 Skill 路由的业务 Agent；财务数据按岗位三级授权，金额由程序计算、模型只负责解释 | 12 套近 400 条 Agentic/Skill 评测用例。真实模型评测 60 条，整体通过率 98.3%（59/60），高风险问题拦截 22/22 |

进行中：多 Agent 上市公司研究系统（并行专家 + 多空辩论 + 数字溯源）。

### 技术栈

Python · LangGraph · RAG · MCP · Ollama · FastAPI · Django/DRF · SQLAlchemy · PostgreSQL · Celery/Redis · Vue 3 · Docker · GitHub Actions · Pytest
