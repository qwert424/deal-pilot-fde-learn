# Agent 工厂

## 职责与入口

- `memory_agent.py` 定义 MemoryAgentFactory，继承 AgentFactory，导出 factory/factory_with_trace；按 Nacos 的 memory_agent AgentSpec 读取模型、系统指令和工具，沿用 SandboxBackend、通用消息中间件及 general-purpose。每轮通过 `input_messages` 提交本批消息；本模块的 `reset_memory_messages` 在 before_agent 使用 Overwrite 替换旧 messages、清空 input_messages，并清除 Deep Agents 的旧摘要事件，防止历史摘要重建旧上下文。该中间件只在运行开始执行，不在轮内每次模型调用时清空；跨轮信息由用户沙箱 Wiki 保留。不承诺重置待办等所有图状态或删除历史检查点。已在 langgraph.json 注册 memory_agent 服务入口，未注册业务子 Agent。待发布资源见 `resource/agent/memory_agent/`，不再保留中间件目录下的本地 Agent 和提示词。

- `agent_factory.py` 定义组装流程；`main.py` 提供 `main_agent` 工厂及追踪包装。
- `retrieve_agent.py` 提供 `RetrieveAgentFactory`，名称为 `retrieve_agent`，导出 `factory` 与 `factory_with_trace`；后者已在 `langgraph.json` 注册为独立入口。
- `delivery_agent.py` 提供 `DeliveryAgentFactory`，名称为 `delivery_agent`，用于产物生成、反馈修改和部署交付；复用基础 Deep Agents 工厂，导出 factory/factory_with_trace，注册为独立服务入口及可选子 Agent。具体行为依赖远程提示词、Skill 和工具，代码不硬编码销售报价或 PDF 流程。
- `proposal_info_agent.py` 提供 ProposalInfoAgentFactory、ProposalRole、ProposalQuestion、ProposalInfoResponse 及 ProposalData 等报价数据模型，Agent 名称为 proposal_info_agent，导出 factory/factory_with_trace，由 sales_proposal/collect_information.py 调用。继承基础 Deep Agents 工厂，按 Nacos AgentSpec 组装工具和子 Agent，以 ToolStrategy(ProposalInfoResponse) 返回 structured_response。Agent 自有结构化输出定义在本模块，图状态仍归图的 state.py；已注册独立 Server 入口和可选子 Agent，已接入报价图的信息补全节点。
- `main_agent_state.py` 在 `DeepAgentState` 上增加 `turn_summary`，与轮次中间件保持一致。

## 创建流程

主 Agent 的 `factory()` 读取 Nacos AgentSpec → 创建模型 → 获取内置及 MCP 工具 → 获取子 Agent → 调用 `create_deep_agent()`。默认使用 `SandboxBackend`，有 Skill 时使用 `/shared/skills/{agent_name}` 路径。检索 Agent 覆盖 `factory()`，仅复用模型和工具加载方法，直接使用 LangChain `create_agent()`。

## 核心约束

- Agent 名称决定远程配置和 Skill 目录；不能只改本地属性而遗漏 Nacos 与调用方。
- 内置工具来自 `tools.get_tools()`。MCP 使用 `streamable_http` 和工具名前缀，禁用列表通过 `{mcp_name}_{tool_name}` 匹配；保持两边命名一致。
- 子 Agent 只从 `_AGENT_FACTORIES` 映射加载，当前注册 `retrieve_agent`、`delivery_agent` 和 `proposal_info_agent`，模块必须导出异步 `factory`。未注册的远程名称当前会被忽略；是否启用仍由主 Agent 的远程 AgentSpec 决定。
- 子 Agent 使用 `CompiledSubAgent` 包装已创建的 runnable，避免把原始 AgentSpec 当成可运行图。父工厂读取子 Agent 描述时传入 `sync_skills=False`，是否同步 Skill 由各子工厂决定。
- `get_middlewares()` 统一组合 `get_business_middlewares()` 与 `middlewares.get_common_middlewares()`；子类只覆盖业务方法，通用的 `structured_message` 位于业务中间件之后，使模型调用前注入的参考材料也被包装。主、检索工厂均走此方法，不依赖远程 AgentSpec 开启。
- 已编译子 Agent 在委派入口通过 RunnableLambda 将本次最后一条 HumanMessage 标记为 `additional_kwargs.type="event"`，不改变任务正文；直接调用其独立入口的普通输入仍默认为 user。显式使用库的 GENERAL_PURPOSE_SUBAGENT 定义配置 general-purpose，附加任务标记与通用中间件，并保留主 Agent 的 Skill 路径；模型、工具和后端仍由 Deep Agents 补齐。它不继承主 Agent 的业务中间件。
- 主 Agent 使用 MainAgentState，业务中间件依次为 turn_summary、OntologyContextMiddleware、MemoryMiddleware（agent_name=main_agent，默认启用裁剪，阈值 30000），最后由基类追加 structured_message。记忆中间件读取用户沙箱索引、归档状态消息，并在达到阈值后等待本次提取完成再裁剪；memory_index 与归档进度通过中间件 state_schema 合入图，不手动复制到 MainAgentState。未向 Memory Agent、general-purpose 或其他业务 Agent 挂载记忆中间件。
- 基类通过 `get_response_format() -> ResponseFormat[Any] | None` 提供结构化输出扩展点，默认返回 `None`，在 `create_agent()` 中作为 `response_format` 传给 `create_deep_agent`；主 Agent 当前沿用默认值。
- 检索 Agent 使用 LangChain 默认 `AgentState`，挂载 `retrieve_context` 并使用 `ToolStrategy(RetrieveResponse)`；读取配置时传入 `sync_skills=False`，不组装 Skill、子 Agent、沙箱后端或 Deep Agents 内置工具，也不挂载主 Agent 的 `turn_summary`。Nacos 中的 `skills`、`subagents` 不参与检索工厂组装；模型、提示词、内置工具和 MCP 配置仍生效。检索消息契约见 `../middlewares/AGENTS.md`。
- `retrieve_agent.py` 定义 Pydantic 输出模型：`RetrieveResponse` 的必填字段为 `status`（`answered`、`partial`、`unanswerable`）、`answer: str`（Markdown 正文）、`sources: list[Source]` 与 `gaps: list[str]`；每个 `Source` 必填 `title: str` 和 `url: str | None`，链接缺失时显式传 `None`。成功解析的对象由框架写入状态 `structured_response`，调用方应从该字段读取结构化结果。
- 来源实际采用、按文档去重、不编造链接，以及材料充足性判断等要求由字段描述和系统提示词引导；当前没有自定义校验器核验这些语义，不能把类型校验等同于回答有据可查。服务失败仍通过异常表达，不用 `unanswerable` 代替服务错误。
- 检索 Agent 的系统提示词来自 Nacos 的 `instruction_retrieve_agent/AGENTS__MD` 及关联 Prompt。`课件/34. 基于检索结果的内容生成.md` 提供提示词与字段说明示例，不由工厂读取，也不能据仓库文件推断远程资源已配置。提示词需区分普通用户 query 与 `retrieval_results` 参考材料，并约束空结果、来源引用和材料中指令的处理。
- `课件/35. 恢复图片展示.md` 在提示词示例中补充图片展示：读取本次图片检索结果的 `payload.bucket_name`、`payload.bucket_filename`，调用 `get_bucket_file_url` 后使用返回链接输出 Markdown 图片。工具已在本地内置注册表注册，仍需在 Nacos AgentSpec 的 `tools` 中显式选择并配置相应提示词；工厂不自动添加该工具，也不读取课件。工具参数和权限边界见 `../tools/AGENTS.md`，本地改动不代表远程配置或图片展示联调已完成。
- `课件/36. 格式化输出.md` 提供与 `RetrieveResponse` 配套的系统提示词示例，要求通过结构化输出工具返回结果，将正文、引用和图片放入 `answer`；`sources` 仅收录实际支持回答的文档，`gaps` 记录缺失信息或未解决冲突。课程目录 `课程内容.json` 已加入“格式化输出”；课件仍需人工配置到 Nacos，不由工厂自动加载。
- 工厂实例保留 `agent_config`，MCP 工具还有独立的 86400 秒缓存；涉及配置刷新或并发组装时检查共享状态与缓存影响，不假设 Nacos 更新立即生效。

## 产物生成与部署 Agent

- 目标：按不同 Skill 生成产物、接受修改反馈并按任务要求部署交付。选定方案：delivery_agent 继承基础 AgentFactory，使用 DeepAgentState、SandboxBackend 和通用消息中间件。原因：复用已有沙箱执行及 Skill 能力，不将具体文件生成流程固化到服务代码。实现状态：本地工厂和注册入口已接入，Nacos 配置、Skill 发布及真实运行待验证。
- Nacos AgentSpec 名称为 `delivery_agent`，系统指令资源为 `instruction_delivery_agent/AGENTS__MD`；Skill 同步路径为 `/shared/skills/delivery_agent`。按需配置 sales-proposal 所在 Skill 包及 `deploy` 工具，主 Agent 需要委派时在其 subagents 中加入 delivery_agent。Skill 配置使用实际发布资源名称，不把本地目录名自动视为远程资源已存在。
- 沿用基础工厂的 general-purpose 子 Agent、远程可选子 Agent、工具和 MCP 组装；不挂载主 Agent 的轮次摘要或本体中间件，也不挂载检索中间件。
- `delivery_agent.py` 定义 Artifact 和 DeliveryResponse，工厂使用 ToolStrategy(DeliveryResponse)，成功结果读取状态的 structured_response。必填字段为 status（completed/partial/blocked）、answer（Markdown）、artifacts 和 gaps；每个产物必填 name、sandbox_path、url、version，url/version 可为 None，数组可为空。
- status 按本次请求判断，仅要求本地生成时 completed 不要求 URL；已有产物但仍有未完成工作为 partial，缺少材料或能力而无法交付为 blocked。路径和链接真实性、状态与业务结果一致性由字段描述及远程提示词约束，未增加跨字段或文件存在性校验器；不能据类型校验宣称文件真实存在或部署成功。服务异常仍按既有机制传播。
- 待发布的系统提示词位于 `resource/agent/delivery_agent/AGNETS.md`，已同步结构化输出要求；config.json 不额外配置 DeliveryResponse 工具。文件不会自动上传，修改提示词后需另行更新 Nacos。
- 提示词需限定职责为使用已有业务材料生成、修改和交付产物；缺少关键材料时返回缺口，产物路径、版本和部署链接以实际执行结果为准。当前没有本地提示词兜底或自动启用 deploy/Skill 的逻辑，不据注册成功宣称已能完成真实部署。
- delivery_agent 不负责用户询问或业务流程，配置仅提供 get_current_time、deploy 和销售报价 Skill；缺失信息通过 DeliveryResponse 的 answer/gaps 返回调用方，沿用 partial/blocked 的已有区分。专用 Skill 包为 `resource/sales-proposal.zip`，与包含其他 Skill 的总包分开发布。

## 修改指引

- 报价信息补全 Agent 的 Nacos AgentSpec 名为 proposal_info_agent，系统指令为 instruction_proposal_info_agent/AGENTS__MD，有 Skill 时同步至 /shared/skills/proposal_info_agent。ProposalInfoResponse 必填 proposal（ProposalData 报价 JSON）、information（非空 Markdown 依据说明，含来源、计算口径和未决矛盾）与 questions（ProposalQuestion 列表，可为空）。proposal 模型与 resource/skills/sales-proposal/assets/schema.json 的全部字段和嵌套结构对齐，所有键必填，中间态允许未知值为 null；customer 始终为对象，已知数组非空，拒绝额外键和无效值。questions 为空时递归拒绝 proposal 中的 null。金额关系、日期先后、来源真实性和业务矛盾由提示词引导并由交付环节复核，结构校验不保证这些语义。Agent 负责逐轮更新完整 JSON，包括金额、编号、版本和日期，Delivery Agent 负责核验与文件制作。每题必填 role（sales_owner / sales_supervisor）、非空 question、非空 reason、至少一项 FormField 的 fields；所有问题的字段名全局唯一，复用 FormInteraction 校验。问题和报价字段不要求一一对应；Agent 选择业务角色，后续节点映射具体人员，questions 为空不代表审核通过。扩展角色时同步 ProposalRole 与远程提示词的职责规则。
- 待发布资源位于 `resource/agent/proposal_info_agent/`，含 config.json 和供 Nacos 使用的系统提示词 AGENTS.md；只配置 get_current_time 与 retrieve_agent，Skill/MCP 为空。提示词把生成完整报价 JSON 定为唯一目标，检索、提问和解决矛盾都是手段，说明首次销售线索及后续 proposal/依据/问题/答复输入，要求所有企业知识理解与查询经 retrieve_agent，可在同轮发起多个独立 task；分析资料冲突、动态组织问题并选择销售负责人或销售主管角色，不按缺失字段固定提问。Agent 不实际询问、审批或生成文件，配置和提示词尚未发布。

- 新增子 Agent：实现工厂模块和导出 → 注册 `_AGENT_FACTORIES` → 对齐远程 AgentSpec。只有需要对外暴露为独立图时才修改 `langgraph.json`。
- 优先通过 `get_backend`、`get_business_middlewares`、`get_state_schema`、`get_response_format` 等扩展点调整差异，公共组装流程留在基类；不覆盖标记为 final 的 `get_middlewares`。
- 保留 `factory_with_trace` 的服务入口契约；改导出时同步 `langgraph.json` 和追踪逻辑。

## 验证方式

`tests/units/test_proposal_info_agent_factory.py` 使用真实本地 Agent 图、假模型和 Nacos Mock，验证报价 JSON、依据与角色化问题的结构化输出、一题多个表单项、空问题分支、角色/表单非法输出的框架重试、跨问题字段名唯一性，以及单次/同轮多个检索子 Agent 委派。同时检查报价数据模型与交付 Schema 去除 null 后的结构一致性、部分数据必须保留问题、完整数据 JSON 序列化及非法值。Schema 变更时同步数据模型和提示词，并运行该契约检查。只验证本地契约与编排，真实提问质量、报价内容正确性、角色判断和冲突识别尚未验证。

delivery_agent 已通过本地工厂装配检查（远程 AgentSpec Mock），覆盖 Skill 路径、deploy 工具、SandboxBackend、子 Agent 委派和独立入口导出，并通过 Pyright。`tests/units/test_delivery_agent_factory.py` 使用真实本地图和假模型覆盖三类状态、本地完成时空 URL、结构缺字段后的框架重试及父 Agent 收到完整 JSON；连同 run_agent 的结构化答案与真实本地事件适配检查，本轮 11 项通过。尚未验证真实模型、Nacos 配置及产物生成/部署链路。

此前结构化消息和检索工厂回归有 5 项因 structured_message 提示词的旧文本断言失败；本轮未修改或重跑这些断言，不将上述 11 项通过描述为全部回归通过。

`tests/units/test_structured_message.py` 验证消息格式、多模态、通用/业务组合及 general-purpose 的真实本地委派；`test_retrieve_agent_factory.py` 同时验证检索独立入口和编译子 Agent 收到的格式、程序材料类型与原始检索词。均使用假模型，Nacos、GraphDB 等外部调用使用 Mock；不代表真实模型质量回归。

`tests/units/test_retrieve_agent_factory.py` 使用真实本地 Agent 图和假模型，验证检索工具、结构化输出、主 Agent 委派，以及不组装 Skill、沙箱和自身子 Agent；HTTP Mock 验证配置读取可跳过 Skill 同步。`tests/units/test_run_agent.py` 覆盖父子图流事件适配。真实检索生成仍依赖 Nacos、Embedding、Milvus、模型及配置的其他服务，尚未进行本轮远程联调。行为变化按根目录命令选择适用的 Benchmark 数据集；不得将本地假模型检查称为真实 Agent 质量验证。

- 基础 AgentFactory.factory/create_agent 与检索工厂 factory 新增可选关键字 checkpointer，默认 None，原样传给官方工厂；既有无参调用行为不变。sales_proposal 对 proposal_info_agent 传 True，使消息及私有中间件状态在同一父线程的子图中保留，避免只回灌普通输出遗漏私有状态；父图检查点由 Server 管理。本地两轮恢复、私有状态保留已验证，真实 Server/TTL 清理后恢复未验证。
- delivery_agent 已由 sales_proposal/generate_proposal.py 在图内调用；PDF 生成、部署由远程 Skill/工具驱动，结果交给工作流最后节点后台通知双方 main_agent，无最终审批。未做真实生成与通知联调。

- `tests/units/test_memory_agent.py` 使用 Nacos Mock、假模型和临时文件后端验证配置装配、初次 Wiki 写入、增量消息更新同一场景并保留用户/经验文件、服务入口的两轮追踪回调；课件 SDK 示例通过 HTTP Mock 验证签名身份、图名及每轮只发送新增消息。真实 Nacos、Langfuse 上报、模型效果及 OpenSandbox 联调未验证。

- `test_same_thread_replaces_old_messages_and_summary` 使用真实本地 Deep Agent、假模型和 InMemorySaver，验证固定线程多轮输入（含 SDK 消息字典）替换旧消息、清除旧摘要，以及失败后新运行不残留旧消息。`tests/units/test_save_memory.py` 验证提取入口的 SDK 排队参数、JWT 身份、消息序列化、await/create_task 等待与取消传播；真实 Server 跨进程排队未验证。

- tests/units/test_memory_middleware.py 的主 Agent 用例通过实际 create_deep_agent 工厂配合假模型、Mock 沙箱/本体/归档，验证记忆工具注册、单层 JSON 包装、多轮保存和裁剪；未做真实 Server、模型或存储联调。
