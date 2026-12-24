# Text to SQL

![检索 Agent 通过业务 API、向量检索、SPARQL、文件检索与 SQL 工具访问不同后端](assets/retrieval-agent-backends.png)

## 实现方案

![检索主 Agent 委派 Sub Agents，Text to SQL Agent 注入领域本体并调用带护栏的工具；服务端绑定可信执行身份，数据库通过 RLS 限定授权行后完成聚合与结果返回](assets/text-to-sql-subagent-rls.png)

