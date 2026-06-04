# MindFlow Agent 系统完全指南

## 目录
1. [概述](#概述)
2. [核心架构](#核心架构)
3. [Agent 角色](#agent-角色)
4. [任务流程](#任务流程)
5. [关键特性](#关键特性)
6. [事件系统](#事件系统)
7. [技能系统](#技能系统)
8. [与笔记工作区的集成](#与笔记工作区的集成)
9. [深度研究](#深度研究)
10. [开发指南](#开发指南)

---

## 概述

MindFlow 的 Agent 系统是一个**多角色、基于 Forge 框架的智能工作流引擎**。它将本地笔记库、LLM、工具调用和人工审批机制整合在一起，使用户能在编辑笔记时启动智能工作流。

### 核心能力

- ✅ **多意图识别**：自动判断用户意图（聊天、编辑、创建、搜索、复杂任务等）
- ✅ **流式响应**：实时推送 LLM 输出、思考过程、工具调用等
- ✅ **工具调用**：支持 Agent 调用工具完成任务，支持人工审批
- ✅ **上下文注入**：自动获取当前笔记、文件树、RAG 结果、WikiLinks 等
- ✅ **多角色协作**：8 种 Agent 角色分工合作完成复杂任务
- ✅ **技能扩展**：支持加载内置、用户、工作区三层级的自定义技能
- ✅ **深度研究**：专门的研究工作流模块

---

## 核心架构

### 分层设计

```
┌─────────────────────────────────────┐
│      前端（React/TypeScript）        │
│   - AI Chat UI                      │
│   - 编辑建议展示                    │
│   - 流式响应渲染                    │
└──────────┬──────────────────────────┘
           │ WebSocket / Tauri API
           ↓
┌─────────────────────────────────────┐
│  后端（Rust/Tauri）- Agent Module   │
│                                      │
│  ┌──────────────────────────────┐   │
│  │   Forge Loop（执行引擎）      │   │
│  │  - 状态机驱动                 │   │
│  │  - 异步任务处理               │   │
│  │  - 权限验证                   │   │
│  └──────────────────────────────┘   │
│                                      │
│  ┌──────────────────────────────┐   │
│  │   LLM Client（多提供商）      │   │
│  │  - OpenAI                    │   │
│  │  - Anthropic                 │   │
│  │  - Gemini                    │   │
│  │  - 其他兼容 API              │   │
│  └──────────────────────────────┘   │
│                                      │
│  ┌──────────────────────────────┐   │
│  │   工具注册表                  │   │
│  │  - 文件操作                   │   │
│  │  - RAG 检索                   │   │
│  │  - WikiLink 解析              │   │
│  │  - 自定义技能                 │   │
│  └──────────────────────────────┘   │
└─────────────────────────────────────┘
           ↓
┌─────────────────────────────────────┐
│   本地系统与外部服务                 │
│  - 文件系统访问                      │
│  - 向量数据库（RAG）                 │
│  - 笔记索引                          │
└─────────────────────────────────────┘
```

### 关键文件结构

```
src-tauri/src/agent/
├── types.rs              # 核心数据结构
├── mod.rs                # 模块定义
├── commands.rs           # Tauri 命令（约 44KB）
├── forge_loop.rs         # Forge 执行循环（约 19KB）
├── llm_client.rs         # LLM 客户端（约 70KB）
├── skills.rs             # 技能注册系统
├── debug_log.rs          # 调试日志
└── deep_research/        # 深度研究工作流

src/services/ai/
├── ai.ts                 # AI 服务业务逻辑
└── ai.test.ts            # 测试文件
```

---

## Agent 角色

Agent 系统定义了 **8 种专业角色**，每种角色承担特定职责：

### 1. Coordinator（协调器）
- **职责**：理解用户的任务意图
- **输入**：用户的自然语言请求
- **输出**：意图分类、任务分解建议
- **场景**：复杂任务的入口点

### 2. Planner（规划器）
- **职责**：分解复杂任务为多个步骤
- **输入**：理解后的任务意图
- **输出**：详细的执行计划（Windsurf 风格）
- **场景**：多步骤工作流

### 3. Executor（执行器）
- **职责**：执行计划中的每个步骤
- **输入**：计划步骤
- **输出**：步骤执行结果
- **场景**：具体任务执行

### 4. Editor（编辑器）
- **职责**：编辑和修改笔记
- **输入**：编辑指令、Diff 建议
- **输出**：修改后的笔记内容
- **场景**：笔记修改、格式调整

### 5. Researcher（研究员）
- **职责**：搜索和提取相关信息
- **输入**：搜索查询
- **输出**：相关文件、引用、摘要
- **场景**：RAG 检索、信息采集

### 6. Writer（写作者）
- **职责**：创建和生成内容
- **输入**：内容需求、模板
- **输出**：新笔记、总结、报告
- **场景**：内容创建、笔记生成

### 7. Organizer（整理者）
- **职责**：组织和管理文件结构
- **输入**：文件、分类规则
- **输出**：整理后的文件结构
- **场景**：知识库组织、标签管理

### 8. Reporter（报告者）
- **职责**：汇总和总结结果
- **输入**：执行过程、中间结果
- **输出**：最终报告、总结
- **场景**：任务完成、结果展示

---

## 任务流程

### 意图分类系统

Agent 通过自动识别用户意图来决定处理路径：

```rust
pub enum TaskIntent {
    Chat,      // 简单聊天 → 直接 LLM 调用
    Edit,      // 编辑笔记 → Editor Agent
    Create,    // 创建内容 → Writer Agent
    Organize,  // 整理文件 → Organizer Agent
    Search,    // 搜索研究 → Researcher Agent
    Flashcard, // 生成闪卡 → 专门流程
    Complex,   // 复杂任务 → Planner → Executor → Reporter
}
```

### 完整流程图

```
用户请求
   ↓
┌──────────────────────────┐
│  Coordinator Agent       │
│  意图识别 & 分类         │
└──────┬───────────────────┘
       │
    ┌──┴──────────────────────────────┬─────────────┬──────────────┐
    ↓                                  ↓             ↓              ↓
  Chat                            Edit/Create      Search        Complex
  │                               │                │              │
  ├→ 直接 LLM 调用                ├→ Editor        ├→ RAG 检索    ├→ Planner
  │  支持流式响应                 │  WikiLink      │  过滤结果    │  生成计划
  └→ 返回回复                     │                │              │
                                  └→ Diff 预览    └→ 返回引用    ├→ Executor
                                  └→ 应用修改                    │  逐步执行
                                                                  │
                                                                 ├→ Reporter
                                                                 │  总结结果
                                                                 └→ 返回输出
```

### Agent 状态机

```rust
pub enum AgentStatus {
    Idle           // 空闲状态
    ↓
    Running        // 运行中
    ├→ WaitingApproval  // 等待人工审批
    │  ↓
    │  Running (继续)
    │
    └→ Completed   // 任务完成
       或
       Error       // 执行错误
       或
       Aborted     // 中止
}
```

---

## 关键特性

### 1. 流式响应

Agent 支持**完全流式输出**，实时推送各类事件：

```rust
pub enum AgentEvent {
    // 内容流
    MessageChunk { content: String, agent: AgentType },      // 消息内容
    ReasoningDelta { content: String, agent: AgentType },    // 思考过程
    ReasoningDone { request_id: String },                    // 思考完成
    
    // 状态流
    StatusChange { status: AgentStatus },                    // 状态变化
    TokenUsage { prompt_tokens, completion_tokens, ... },    // Token 统计
    
    // 工具流
    ToolCall { tool: ToolCall },                             // 工具调用
    ToolResult { result: ToolResult },                       // 工具结果
    WaitingApproval { tool, request_id },                    // 待审批
    
    // 计划流
    PlanUpdated { plan: Plan },                              // 计划更新
    
    // 错误与调试
    Error { message: String },                               // 错误信息
    PromptStack { ... },                                     // 提示词栈
    Heartbeat { timestamp },                                 // 心跳
}
```

### 2. 上下文注入

Agent 自动收集并注入丰富的上下文信息：

```rust
pub struct TaskContext {
    pub workspace_path: String,                // 工作区路径
    pub active_note_path: Option<String>,      // 当前笔记路径
    pub active_note_content: Option<String>,   // 当前笔记内容
    pub file_tree: Option<String>,             // 文件树结构
    pub rag_results: Vec<RagResult>,          // RAG 搜索结果
    pub resolved_links: Vec<ResolvedLink>,    // 解析的 WikiLinks
    pub history: Vec<Message>,                // 对话历史（多轮）
    pub skills: Vec<SkillContext>,            // 加载的技能
    pub mobile_session_id: Option<String>,    // 移动端会话
}
```

### 3. 计划系统（Windsurf 风格）

Agent 支持**显式计划**，按步骤执行：

```rust
pub struct Plan {
    pub steps: Vec<PlanStep>,           // 计划步骤列表
    pub explanation: Option<String>,    // 计划说明
}

pub struct PlanStep {
    pub step: String,           // 步骤描述
    pub status: PlanStepStatus, // 状态：Pending/InProgress/Completed
}
```

**特点**：
- 每次更新发送完整计划
- 前端可实时展示进度
- 支持用户干预和审批

### 4. 工具调用与审批

```rust
pub struct ToolCall {
    pub id: String,
    pub name: String,
    pub params: HashMap<String, serde_json::Value>,
}

pub struct ToolResult {
    pub tool_call_id: String,
    pub success: bool,
    pub content: String,
    pub error: Option<String>,
}
```

**审批流程**：
1. Agent 想要调用工具 → 发送 `WaitingApproval` 事件
2. 前端提示用户审批
3. 用户同意/拒绝
4. Agent 继续/中止执行

### 5. LLM 多提供商支持

```rust
pub struct AgentConfig {
    pub provider: String,      // openai, anthropic, gemini, 等
    pub model: String,         // gpt-4o-mini, claude-3.5-sonnet, 等
    pub api_key: String,
    pub base_url: Option<String>,      // 自定义 API 端点
    pub temperature: f32,
    pub thinking_mode: ThinkingMode,   // Auto/Thinking/Instant
    pub max_tokens: usize,
    pub max_plan_iterations: usize,    // 0 = 无限制
    pub max_steps: usize,              // 0 = 无限制
    pub auto_approve: bool,            // 自动审批工具调用
    pub locale: String,                // zh-CN, en-US, 等
}
```

---

## 事件系统

### 事件流向

```
Rust 后端 (forge_loop)
   ├→ LLM 处理
   ├→ 工具调用
   ├→ 状态更新
   └→ AgentEvent 生成
        ↓
   TauriEventSink
        ↓
   emit_agent_event_payload()
        ↓
前端 (WebSocket / IPC)
   ├→ 更新 UI 状态
   ├→ 渲染流式内容
   └→ 处理用户交互
```

### 核心事件详解

| 事件类型 | 用途 | 数据 | 频率 |
|---------|------|------|------|
| `MessageChunk` | 流式消息内容 | content, agent | 高频 |
| `ReasoningDelta` | 流式思考过程 | content, agent | 中频 |
| `ToolCall` | 工具调用通知 | tool{id,name,params} | 按需 |
| `WaitingApproval` | 等待人工审批 | tool, request_id | 按需 |
| `PlanUpdated` | 计划更新 | 完整 Plan 对象 | 按需 |
| `StatusChange` | 状态变化 | AgentStatus | 低频 |
| `TokenUsage` | Token 统计 | prompt/completion/total | 最后 |
| `Complete` | 任务完成 | result 文本 | 一次 |
| `Error` | 执行错误 | message | 异常 |

---

## 技能系统

### 概述

**Skills** 是 Agent 能够调用的**文本提示技能集合**，支持三层级加载和覆盖：

```
加载优先级（高到低）：
┌─────────────────────────────┐
│ 工作区技能                   │  $WORKSPACE/.mindflow/skills/
│ （可覆盖用户和内置技能）     │
├─────────────────────────────┤
│ 用户技能                     │  ~/.appdata/skills/
│ （可覆盖内置技能）           │
├─────────────────────────────┤
│ 内置技能                     │  <app_resources>/skills/
│ （应用默认提供）             │
└─────────────────────────────┘
```

### 技能文件结构

每个技能是一个目录，包含：

```
my-skill/
├── skill.json          # 技能元信息
├── SKILL.md            # 技能文档（可选）
└── [其他资源]

### skill.json 格式：
{
  "name": "analyze-code",
  "title": "代码分析",
  "description": "分析代码质量和问题",
  "version": "1.0.0",
  "tags": ["code", "analysis"],
  "prompt": "你是一个代码分析专家...",
  "runtime": "text",
  "permissions": {...}
}
```

### 技能注册与加载

```rust
// 列出所有可用技能
pub fn list_skills(app: &AppHandle, workspace_path: Option<&str>) -> Vec<SkillInfo>

// 读取特定技能详情
pub fn read_skill(
    app: &AppHandle,
    workspace_path: Option<&str>,
    name: &str,
) -> Result<SkillDetail, String>

// 技能信息结构
pub struct SkillInfo {
    pub name: String,
    pub title: String,
    pub description: Option<String>,
    pub version: Option<String>,
    pub tags: Option<Vec<String>>,
    pub source: String,  // "builtin", "user", "workspace"
}

pub struct SkillDetail {
    pub info: SkillInfo,
    pub prompt: String,              // 实际可用的提示词
    pub markdown: Option<String>,    // 文档
}
```

### 如何创建自定义技能

**第一步**：在工作区创建技能目录
```bash
mkdir -p .mindflow/skills/my-skill
```

**第二步**：编写 `skill.json`
```json
{
  "name": "my-skill",
  "title": "我的自定义技能",
  "description": "用于特定场景的技能",
  "version": "1.0.0",
  "tags": ["custom"],
  "prompt": "你是一个专家，擅长...",
  "runtime": "text"
}
```

**第三步**：（可选）编写 `SKILL.md` 文档
```markdown
# 我的自定义技能

这个技能用于...

## 使用示例

当用户要求...时，你应该...
```

**第四步**：在 Agent 配置中加载此技能
- 工作区技能会自动发现和加载
- 无需重启应用即可生效

---

## 与笔记工作区的集成

### 上下文自动采集

Agent 能够自动获取当前工作区的上下文：

#### 1. 当前活动笔记
```rust
pub active_note_path: Option<String>,      // 文件路径
pub active_note_content: Option<String>,   // 完整内容
```
用途：
- 直接在当前笔记基础上进行编辑
- 传递上下文给 LLM

#### 2. 文件树结构
```rust
pub file_tree: Option<String>,  // 目录树文本表示
```
示例：
```
📁 My Notes/
├── 📄 Journal/
│   ├── 2024-01-15.md
│   └── 2024-01-14.md
├── 📄 Projects/
│   ├── ProjectA.md
│   └── ProjectB.md
└── 📄 Learning/
    └── Rust.md
```

#### 3. RAG 搜索结果
```rust
pub struct RagResult {
    pub file_path: String,      // 文件路径
    pub content: String,        // 匹配的内容片段
    pub score: f32,            // 相关性评分
    pub heading: Option<String>,// 所在标题
}
```

#### 4. WikiLink 解析
```rust
pub struct ResolvedLink {
    pub link_name: String,     // 链接名称，如 [[MyNote]]
    pub file_path: String,     // 解析后的真实路径
    pub content: String,       // 链接目标的完整内容
}
```

用途：
- 自动跟踪双链引用
- 构建知识图谱上下文

### 编辑工作流

```
用户在编辑器中：
1. 选中文本或打开笔记
2. 启动 AI Agent
        ↓
Agent 接收：
├── 当前笔记内容
├── 选中的文本范围
├── 工作区文件树
└── 相关的 RAG 结果
        ↓
Agent 处理（基于意图）：
├── 如果是编辑 → Editor Agent
│   └─ 返回 Diff 建议
├── 如果是创建 → Writer Agent
│   └─ 返回新内容
└── 如果是搜索 → Researcher Agent
   └─ 返回相关笔记
        ↓
前端渲染：
├── Diff 预览
├── 应用建议按钮
└── 引用来源展示
```

### 文件引用解析

```typescript
// 前端支持的文件引用格式
@file("notes/my-note.md")   // 指定文件
@[[MyNote]]                  // WikiLink 格式
```

---

## 深度研究

### 概述

**Deep Research** 是一个专门的研究工作流，用于：
- 深入探索复杂主题
- 多轮信息采集和综合
- 生成研究报告

### 工作流

```
Deep Research 请求
   ↓
┌────────────────────────┐
│ 1. 问题分解            │
│    - 识别关键问题      │
│    - 确定搜索方向      │
└────────┬───────────────┘
         ↓
┌────────────────────────┐
│ 2. 多轮搜索            │
│    - RAG 本地搜索      │
│    - 提取相关段落      │
│    - 评估内容质量      │
└────────┬───────────────┘
         ↓
┌────────────────────────┐
│ 3. 信息综合            │
│    - 整理引用          │
│    - 关联相关内容      │
│    - 生成摘要          │
└────────┬───────────────┘
         ↓
┌────────────────────────┐
│ 4. 报告生成            │
│    - 组织结构          │
│    - 添加引用          │
│    - 生成最终报告      │
└────────────────────────┘
```

### 位置与扩展

```
src-tauri/src/agent/deep_research/
├── mod.rs
├── graph.rs          # 研究工作流图
├── nodes/            # 各个处理节点
└── tools/            # 搜索工具
```

---

## 开发指南

### 添加新的 Agent 角色

1. **编辑 `types.rs`**

```rust
#[derive(Debug, Clone, Serialize, Deserialize, PartialEq)]
pub enum AgentType {
    // ... 现有角色
    MyCustomAgent,  // 新角色
}
```

2. **实现角色逻辑**

在 `forge_loop.rs` 中添加对应的处理分支

3. **定义提示词**

在 `prompts` 配置中为新角色添加 system prompt

### 添加新的工具/技能

**方式 A：内置工具**

编辑 `src-tauri/src/forge_runtime/tools/` 中的模块

**方式 B：文本技能**

1. 创建 `.mindflow/skills/my-tool/`
2. 编写 `skill.json` 和 `SKILL.md`
3. 在 Agent 配置中启用

### 处理自定义事件

前端监听事件示例：

```typescript
// 监听 Agent 事件
eventEmitter.on('agent-event', (event: AgentEvent) => {
  switch(event.type) {
    case 'message_chunk':
      appendToOutput(event.data.content);
      break;
    case 'plan_updated':
      updatePlanDisplay(event.data.plan);
      break;
    case 'waiting_approval':
      showApprovalDialog(event.data.tool);
      break;
    // ...
  }
});
```

### 配置 Agent

```rust
let config = AgentConfig {
    provider: "openai".to_string(),
    model: "gpt-4o-mini".to_string(),
    api_key: "sk-...".to_string(),
    temperature: 0.7,
    thinking_mode: ThinkingMode::Auto,
    max_tokens: 4096,
    max_plan_iterations: 0,  // 无限制
    max_steps: 0,            // 无限制
    auto_approve: false,     // 需要人工审批
    locale: "zh-CN".to_string(),
};
```

### 调试技巧

1. **查看完整对话历史**
   ```rust
   println!("{:?}", state.messages);  // 在 forge_loop 中
   ```

2. **追踪提示词栈**
   ```rust
   // 监听 PromptStack 事件
   AgentEvent::PromptStack { 
       provider, 
       base_system, 
       system_prompt, 
       built_in_agent, 
       workspace_agent,
       skills_index
   }
   ```

3. **检查 Token 使用**
   ```rust
   // 监听 TokenUsage 事件
   AgentEvent::TokenUsage {
       prompt_tokens,
       completion_tokens,
       total_tokens
   }
   ```

4. **启用调试日志**
   ```rust
   // 查看 debug_log.rs 模块
   debug_log::log_agent_state(&state);
   ```

---

## 常见场景

### 场景 1：用户要求编辑当前笔记

```
用户输入："把这段改成更简洁的表达"
   ↓
Coordinator 识别意图 → Edit
   ↓
Editor Agent 调用 LLM
   ├─ 注入：当前笔记内容、选中文本
   └─ 注入：编辑提示词
   ↓
返回 Diff 建议
   ├─ originalContent
   ├─ newContent
   └─ description
   ↓
前端展示预览，用户点击"应用"
   ↓
笔记更新
```

### 场景 2：用户请求复杂任务

```
用户输入："帮我整理这个月的日记，提取关键事项，生成总结"
   ↓
Coordinator 识别意图 → Complex
   ↓
Planner Agent 分解任务：
   Step 1: 搜索四月日记（Researcher）
   Step 2: 提取关键事项（Executor）
   Step 3: 生成总结（Writer）
   ↓
逐步执行每个步骤
   ├─ 前端实时显示计划进度
   ├─ 用户可在关键步骤前审批工具调用
   └─ 显示观察结果（observations）
   ↓
Reporter 汇总最终结果
   ↓
返回完整的总结报告
```

### 场景 3：启用自定义技能

```
工作区结构：
.mindflow/
└── skills/
    └── research-expert/
        ├── skill.json
        └── SKILL.md

Agent 启动时：
1. 扫描三个技能位置
2. 发现 research-expert 技能
3. 加载提示词到 skills_index
4. 在 Researcher Agent 的 system prompt 中注入
5. 提升相关搜索能力
```

---

## 参考资源

### 核心文件大小与复杂度

| 文件 | 大小 | 复杂度 | 说明 |
|-----|------|--------|------|
| commands.rs | 44KB | ⭐⭐⭐⭐ | Tauri 命令入口，最复杂 |
| llm_client.rs | 70KB | ⭐⭐⭐⭐⭐ | LLM 调用、流式处理、多提供商 |
| forge_loop.rs | 19KB | ⭐⭐⭐ | Forge 执行引擎 |
| types.rs | 12KB | ⭐⭐ | 数据结构定义 |
| skills.rs | <5KB | ⭐ | 技能加载和管理 |

### 相关测试

```bash
# 运行 Agent 评估
npm run test:agent-eval

# 运行所有测试
npm run test:run
```

### 配置示例

见 `.env.example` 和 `tauri.conf.json`

---

## 总结

MindFlow Agent 是一个**完整的智能工作流系统**，具有以下特点：

✅ **多角色设计** - 8 种 Agent 专业分工  
✅ **意图驱动** - 自动识别任务类型  
✅ **流式交互** - 实时响应和进度展示  
✅ **上下文感知** - 自动采集笔记库信息  
✅ **可扩展** - 支持自定义技能和工具  
✅ **人机协作** - 工具调用人工审批机制  
✅ **多提供商** - 支持主流 LLM 服务  
✅ **本地优先** - 数据不离开用户本地  

这使 MindFlow 成为一个**真正的个人知识助手**，而不仅仅是一个笔记工具。
