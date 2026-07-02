# Nexent 功能开发阅读指南

## 功能 1：对话式智能体生成（易用性增强）

### 当前状态
该功能**已部分实现**为基于表单的流程，配合自然语言反馈优化——尚未达到真正的多轮对话式交互。用户描述需求，LLM 通过 SSE 流式并行生成 6 个提示词段落，用户可通过自然语言反馈逐段优化。

### 阅读顺序（后端 → 前端）

#### 第 1 步：理解数据模型
阅读以下文件以了解生成和优化的对象：
- `backend/consts/model.py:426` — `GeneratePromptRequest`：输入字段（task_description、agent_id、model_id、tool_ids、sub_agent_ids、knowledge bases）
- `backend/consts/model.py:485` — `OptimizePromptSectionRequest`：含 `mode`（general/insert/select）——这是自然语言反馈入口
- `backend/consts/model.py:542` — `AgentInfoRequest`：包含所有提示词段落的完整智能体

#### 第 2 步：后端 API 层
- `backend/apps/prompt_app.py:26` — `POST /prompt/generate`（SSE 流式，**核心生成端点**）
- `backend/apps/prompt_app.py:53` — `POST /prompt/optimize`（**对话式反馈端点**）
- `backend/apps/prompt_app.py:155` — `POST /prompt/optimize/from_debug`（从调试 QA 对进行全量提示词优化）
- `backend/apps/agent_app.py:137` — `POST /agent/get_creating_sub_agent_id`（创建新智能体外壳）

#### 第 3 步：后端 Service 层（真正的逻辑）
- `backend/services/prompt_service.py:69` — `gen_system_prompt_streamable()`：SSE 封装
- `backend/services/prompt_service.py:99` — `generate_and_save_system_prompt_impl()`：**主编排器**，解析工具/子智能体，调用生成器，再生成问候语
- `backend/services/prompt_service.py:459` — `generate_system_prompt()`：**核心生成器**，启动 6 个并行 LLM 线程（duty、constraint、few_shots、var_name、display_name、description）
- `backend/services/prompt_service.py:566` — `_start_generation_threads()`：并发 LLM 调用
- `backend/services/prompt_service.py:652` — `_stream_results()`：产出流式结果
- `backend/services/prompt_service.py:376` — `optimize_prompt_section_impl()`：**自然语言反馈优化器**——接收用户反馈+段落内容，调用 LLM
- `backend/services/prompt_service.py:925` — `PromptOptimizationService` 类：统一入口，含 Jiuwen SDK + nexent 原生回退
- `backend/services/agent_service.py` — `get_creating_sub_agent_info_impl()`、`update_agent_info_impl()`（搜索这些函数名）
- `backend/agents/create_agent_info.py:659` — `create_agent_config()`：从数据库组装完整运行时配置

#### 第 4 步：提示词模板（LLM 指令）
- `backend/prompts/utils/prompt_generate_zh.yaml` / `prompt_generate_en.yaml` — 6 个生成线程各自的系统提示词模板
- `backend/prompts/utils/prompt_optimize_zh.yaml` / `prompt_optimize_en.yaml` — 优化模板
- `backend/prompts/utils/greeting_generate_zh.yaml` — 问候语 + 示例问题
- `backend/utils/prompt_template_utils.py:59` — `get_prompt_template()`：加载这些 YAML 文件
- `backend/utils/llm_utils.py:58` — `call_llm_for_system_prompt()`：实际执行 LLM 调用的函数

#### 第 5 步：前端——生成流程
- `frontend/app/[locale]/agents/components/AgentSelectorHeader.tsx:672` — "新建智能体"按钮 → 调用 `enterCreateMode()`
- `frontend/app/[locale]/agents/components/agentInfo/AgentGenerateDetail.tsx` — **主 UI**：业务描述文本框（第 659 行）、模型选择器、生成按钮（第 745 行）、各提示词段落标签页、优化按钮（第 307 行）
- `frontend/hooks/agent/useAgentGeneration.ts:69` — `handleGenerateAgent()`：编排 SSE 调用和流式字段更新
- `frontend/services/promptService.ts:22` — `generatePromptStream()`：`/prompt/generate` 的 SSE 读取器
- `frontend/services/promptService.ts:74` — `optimizePromptSection()`：调用 `/prompt/optimize`
- `frontend/stores/agentConfigStore.ts` — Zustand 状态管理：`isCreatingMode`、`isGenerating`、`enterCreateMode()`
- `frontend/const/agentConfig.ts:49` — `GENERATE_PROMPT_STREAM_TYPES`：8 种流类型
- `frontend/lib/agentGenerationCache.ts` — 流式结果的 localStorage 缓存（30 分钟 TTL）

#### 第 6 步：前端——优化（自然语言反馈部分）
- `frontend/app/[locale]/agents/components/agentInfo/PromptOptimizeModal.tsx` — **对话式反馈 UI**：3 种模式（general/insert/select），左右对比修改前后
- `frontend/app/[locale]/agents/components/agentInfo/DebugOptimizeModal.tsx` — 基于调试的全量提示词优化
- `frontend/app/[locale]/agents/components/agentInfo/DebugPromptCompareModal.tsx` — 对比视图

#### 第 7 步：相关——技能创建智能体
- `backend/agents/skill_creation_agent.py:14` — 创建内部 `__skill_creator__` 智能体，通过对话交互式生成技能——**这是现有代码中最接近对话式多轮创建流程的模式**，作为参考研究

---

## 功能 2：人在回路（Human-in-the-Loop）

### 当前状态
**尚无专门的 HITL 功能。** 代码库中现有：
- **停止/中断**机制（粗粒度中止，非暂停后追问）
- **自我验证**系统（自动检查，非人工确认）
- **单向 SSE** 流式管道（无双向通道）

### 阅读顺序（先理解执行循环，再定位插入点）

#### 第 1 步：智能体执行循环（关键——HITL 暂停将插入此处）
- `sdk/nexent/core/agents/core_agent.py:551` — `run()`：主入口，流式时调用 `_run_stream()`
- `sdk/nexent/core/agents/core_agent.py:684` — `_run_stream()`：**核心循环**——迭代 `while not returned_final_answer and not stop_event.is_set()`。HITL 暂停将插入步骤之间。
- `sdk/nexent/core/agents/core_agent.py:363` — `_step_stream()`：单步 ReAct（模型输出 → 解析代码 → 执行 → 观察）
- `sdk/nexent/core/agents/core_agent.py:702` — `stop_event.is_set()` 检查——**这是你要为 `pause_event` 或 `human_input_event` 复制的模式**
- `sdk/nexent/core/agents/core_agent.py:792` — 停止时将 `<user_break>` 设为最终答案

#### 第 2 步：智能体工厂与线程桥接
- `sdk/nexent/core/agents/nexent_agent.py:384` — `create_single_agent()`：构建 CoreAgent，含全部工具/子智能体
- `sdk/nexent/core/agents/nexent_agent.py:508` — `agent_run_with_observer()`：用监控封装 `agent.run()`，迭代流式步骤（第 530 行），检查 `stop_event`（第 592 行）
- `sdk/nexent/core/agents/run_agent.py:149` — `agent_run_thread()`：在独立线程中运行智能体
- `sdk/nexent/core/agents/run_agent.py:205` — `agent_run()`：异步生成器，轮询 observer 并产出给后端 SSE——**这是 SDK 线程与后端之间的桥梁**

#### 第 3 步：Observer（通信骨干——扩展此以支持 HITL 信号）
- `sdk/nexent/core/utils/observer.py:8` — `ProcessType` 枚举：所有消息类型（MODEL_OUTPUT_THINKING、MODEL_OUTPUT_CODE、FINAL_ANSWER、ERROR、VERIFICATION 等）——**在此添加 `HUMAN_INPUT_REQUEST` / `HUMAN_CONFIRMATION`**
- `sdk/nexent/core/utils/observer.py:115` — `MessageObserver` 类
- `sdk/nexent/core/utils/observer.py:301` — `add_message()`：向队列添加类型化消息
- `sdk/nexent/core/utils/observer.py:336` — `Message` 类：可携带 HITL 载荷

#### 第 4 步：验证系统（最接近 HITL 的现有模式）
这是自动自验证，但在架构上它是你扩展为人工确认的模式：
- `sdk/nexent/core/agents/verification.py:67` — `VerificationController`
- `sdk/nexent/core/agents/verification.py:206` — `verify_before_tool_call()`：执行前检查——**高风险操作检测将放在此处**
- `sdk/nexent/core/agents/verification.py:272` — `verify_after_tool_call()`：执行后检查
- `sdk/nexent/core/agents/verification.py:107` — `emit()`：将验证结果作为 `ProcessType.VERIFICATION` 发送给 observer
- `sdk/nexent/core/agents/verification.py:428` — 在 `core_agent.py` 中：当 `severity == "blocking"` 时，抛出 `AgentExecutionError` 强制重试——**这是最接近"暂停"的模式**
- `sdk/nexent/core/agents/agent_model.py:150` — `AgentVerificationConfig`：扩展为 `human_in_the_loop_enabled`、`human_approval_events`、`human_confirm_high_risk`

#### 第 5 步：后端流式管道（HITL 事件流向前端的通道）
- `backend/apps/agent_app.py:55` — `POST /agent/run`：返回 `StreamingResponse`（SSE）——**主通道，当前为单向**
- `backend/apps/agent_app.py:82` — `GET /agent/stop/{conversation_id}`：**唯一的现有中断机制**
- `backend/services/agent_service.py:855` — `_stream_agent_chunks()`：**中央 SSE 管道**——迭代 `agent_run()`，持久化数据块，发布到 StreamingChannel，产出 SSE 事件。HITL 事件将作为特殊数据块类型在此发出。
- `backend/services/agent_service.py:2912` — `run_agent_stream()`：流式设置，处理正常 + 恢复模式
- `backend/services/streaming_channel.py` — `StreamingChannel` + `StreamingChannelManager`：带历史缓冲的发布/订阅——**扩展为双向 HITL 的理想基础设施**
- `backend/agents/agent_run_manager.py:39` — `register_agent_run()` / `stop_agent_run()`：`stop_event` 模式——**为 `pause_event` 复制此模式**

#### 第 6 步：前端——聊天界面与流处理
- `frontend/app/[locale]/chat/internal/chatInterface.tsx:60` — `ChatInterface`：主聊天组件
- `frontend/app/[locale]/chat/internal/chatInterface.tsx:280` — `handleSend()`：发起 SSE 流
- `frontend/app/[locale]/chat/internal/chatInterface.tsx:1311` — `handleStop()`：**唯一的用户中断 UI**——中止 AbortController，调用 `stop()`
- `frontend/app/[locale]/chat/streaming/chatStreamHandler.tsx:308` — `handleStreamResponse()`：**逐行处理 SSE 流**——在此添加 `HUMAN_INPUT_REQUEST` 新分支
- `frontend/app/[locale]/chat/streaming/chatStreamHandler.tsx:498` — 消息类型 switch/case——**在此添加 HITL 分支**
- `frontend/app/[locale]/chat/streaming/chatStreamHandler.tsx:64` — `processUserBreakTag()`：处理 `<user_break>`
- `frontend/app/[locale]/chat/components/chatInput.tsx:870` — 停止按钮 UI——**需在"发送"和"回应智能体提问"模式间切换**
- `frontend/app/[locale]/chat/streaming/taskWindow.tsx:1197` — 验证显示——**HITL 确认对话框的渲染模式参考**
- `frontend/services/conversationService.ts:887` — `runAgent()`：SSE 读取器——**需扩展以将人工响应回传后端**
- `frontend/services/conversationService.ts:180` — `stop()`：调用 `GET /agent/stop/{id}`

#### 第 7 步：OpenAIModel 流式（模型级中断）
- `sdk/nexent/core/models/openai_llm.py:302` — `__call__()` 设 `stream=True`：迭代 API 数据块
- `sdk/nexent/core/models/openai_llm.py:368` — 流式中的 `stop_event.is_set()` 检查——展示模型级中断的工作方式
- `sdk/nexent/core/models/openai_llm.py:89` — `stop_event`：共享的 `threading.Event`

---

## 开发前阅读策略建议

1. **第 1 天——后端模型与 API 层面**：阅读每个功能的第 1-2 步。理解请求/响应结构和 HTTP 端点。

2. **第 2 天——后端 Service 层**：阅读每个功能的第 3 步。功能 1 重点关注 `prompt_service.py`（6 线程并行生成 + 优化）。功能 2 重点关注 `core_agent.py` 的 `_run_stream()` 循环。

3. **第 3 天——SDK 核心**：功能 2 需通读 `core_agent.py`、`nexent_agent.py`、`run_agent.py` 和 `observer.py`，理解线程 → observer → SSE 桥接。功能 1 阅读文件 `create_agent_info.py`，理解智能体配置组装。

4. **第 4 天——提示词模板与验证系统**：功能 1 阅读 YAML 模板，了解现有 LLM 指令。功能 2 仔细阅读 `verification.py`——它是 HITL 的架构模板。

5. **第 5 天——前端**：阅读每个功能的第 5-6 步。功能 1 追踪从按钮点击 → SSE → 流式字段更新 → 优化弹窗的生成流程。功能 2 追踪聊天流处理器的消息类型 switch，理解新的 HITL 分支应插入何处。

6. **第 6 天——基础设施**：功能 2 仔细阅读 `streaming_channel.py` 和 `agent_run_manager.py`——这是你将扩展用于双向通信和暂停/恢复事件的基础设施组件。
