# Agent接入工作流

![Agent 接入工作流工具、本体中间件和 workflow Skill](assets/agent-workflow-tools.png)

## 入参校验和转换

![Agent 业务输入经过校验与转换，再由工作流服务校验完整输入并启动图](assets/agent-workflow-input-contracts.png)

## 资源隔离

![启动时将关联用户写入工作流线程元数据，查询时按当前认证用户筛选并倒序分页返回](assets/agent-workflow-user-filter.png)

