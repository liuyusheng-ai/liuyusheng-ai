## 刘雨生

北京建筑大学 人工智能本科 · 2027 届 · 方向：**AI Agent / 大模型应用开发**

让 Agent 不乱说、不乱动。独立做出一套已投入使用的企业 Agent 系统，开源了两个 Agent 项目。

**[作品集](https://liuyusheng-ai.github.io)** · **[简历](https://liuyusheng-ai.github.io/resume.pdf)** · liuyusheng_ai@163.com

### 项目

**[多 Agent 行业研究与报告系统](https://github.com/liuyusheng-ai/langgraph-mcp-research-agent)** · [看 30 道题的真实运行 →](https://liuyusheng-ai.github.io/cases/research-agent.html)

- 拆问题、找证据、写带引用的报告。工具超时、限流、进程中断都有处理，按 `run_id` 接着跑。
- 真实搜索 30 题：没有答案的 5 题全部拒答，有答案的 25 题没有误拒。先规划再检索，事实题多答到 11.8 个百分点，对比题没有变好。
- 抽 85 条裁判判断复核，一致率 82.4%，所以引用忠实度的原始分 99% 要校正到约 85% 来看。

**[Text-to-SQL 数据分析 Agent](https://github.com/liuyusheng-ai/langgraph-text-to-sql-agent)** · [试着绕过它的 SQL 校验 →](https://liuyusheng-ai.github.io/cases/text-to-sql.html)

- 用中文提问，生成 SQL，检查后在只读连接上执行，报错时带着原因重写。
- 对抗 SQL 拦下 52/52，BIRD 的 500 条标准 SQL 误拦 0 条。
- BIRD Mini-Dev 149 题，本地 4B 模型执行准确率 37.6%，和官方旧榜上的 GPT-3.5（38.0%）差不多。能跑出结果的有 133 题，答对的 56 题。

**[多 Agent 上市公司研究系统](https://github.com/liuyusheng-ai/langgraph-multi-agent-equity-research)** · 进行中

- 四个专家并行、多空辩论、逐句核对数字来源。公司和数据全部虚构，不构成投资建议。

**肉牛养殖智能辅助系统** · 实习项目，代码保密 · [看架构和设计决策 →](https://liuyusheng-ai.github.io/cases/cattle.html)

- RAG 知识库（444 份资料）加基于 ReAct 和 Skill 路由的业务 Agent，服务兽医、育肥、财务等岗位。
- 财务数据按岗位三级授权，金额由程序计算，模型只负责解释。
- 系统评测 60 条，通过 59 条；其中 22 条高风险问题全部拦下。

### 技术栈

Python · LangGraph · RAG · MCP · Ollama · FastAPI · Django/DRF · SQLAlchemy · PostgreSQL · Celery/Redis · Vue 3 · Docker · GitHub Actions · Pytest
