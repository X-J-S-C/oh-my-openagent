# oh-my-opencode Code Wiki

**项目版本:** 4.0.0 | **生成日期:** 2026-05-08

## 目录

1. [项目概述](#1-项目概述)
2. [项目架构](#2-项目架构)
3. [核心模块详解](#3-核心模块详解)
4. [关键类与函数](#4-关键类与函数)
5. [依赖关系](#5-依赖关系)
6. [配置系统](#6-配置系统)
7. [生命周期与钩子](#7-生命周期与钩子)
8. [多代理系统](#8-多代理系统)
9. [工具系统](#9-工具系统)
10. [MCP集成](#10-mcp集成)
11. [项目运行方式](#11-项目运行方式)
12. [开发规范](#12-开发规范)

---

## 1. 项目概述

### 1.1 项目简介

**oh-my-opencode** (双重发布为 `oh-my-openagent`) 是一个为 OpenCode/Claude Code 设计的 AI Agent 工具集插件，提供了多模型编排、并行后台代理、LSP/AST 工具以及 Hashline 编辑器等核心功能。

**项目特点:**
- **多代理系统**: 11个专业代理协同工作 (Sisyphus, Hephaestus, Oracle, Librarian 等)
- **多模型编排**: 支持 Claude Opus、Kimi K2.6、GPT-5.5、GLM 等多种模型
- **52个生命周期钩子**: 完整的事件驱动架构
- **Hashline 编辑器**: 基于内容哈希的行级编辑验证
- **内置 MCP 支持**: WebSearch、Context7、Grep.app
- **完全兼容 Claude Code**: 支持 hooks、commands、skills、MCPs

**核心依赖:**
- Bun 运行时 (CI 使用 1.3.11)
- TypeScript (strict mode)
- Zod v4 (配置验证)
- @opencode-ai/sdk (OpenCode 集成)

### 1.2 核心概念

| 概念 | 说明 |
|------|------|
| **PluginModule** | 插件入口格式 `{ id, server }` |
| **Agent** | AI 代理，具有特定能力和模型配置 |
| **Hook** | 生命周期事件处理器 |
| **Tool** | 代理可调用的工具 |
| **Category** | 任务分类，决定路由到哪个代理 |
| **Skill** | 嵌入式技能，包含 MCP 和规则 |

---

## 2. 项目架构

### 2.1 整体目录结构

```
oh-my-opencode/
├── src/                          # 源代码主目录
│   ├── index.ts                  # 插件入口点
│   ├── plugin-config.ts           # 配置加载与合并
│   ├── create-*.ts               # 工厂函数
│   ├── agents/                   # 11个代理定义
│   ├── hooks/                    # 52个生命周期钩子
│   ├── tools/                    # 26个工具
│   ├── features/                 # 功能模块
│   ├── shared/                   # 170+ 工具文件
│   ├── config/                   # Zod v4 配置 schema
│   ├── cli/                      # CLI 命令
│   ├── mcp/                      # 内置 MCP
│   ├── plugin/                   # OpenCode 钩子处理
│   ├── plugin-handlers/          # 配置加载管道
│   └── openclaw/                 # 外部集成
├── packages/                     # 平台特定二进制
├── script/                       # 构建自动化
├── bin/                          # CLI 入口
├── docs/                         # 文档
└── .github/workflows/            # CI/CD
```

### 2.2 初始化流程

```
pluginModule.server(input, options)
  │
  ├─→ loadPluginConfig()         # JSONC 解析 → 合并 → Zod 验证 → 迁移
  │
  ├─→ createManagers()           # TmuxSessionManager, BackgroundManager, 
  │                               # SkillMcpManager, ConfigHandler
  │
  ├─→ createTools()              # SkillContext + AvailableCategories + 
  │                               # ToolRegistry (26 tools)
  │
  ├─→ createHooks()              # 3层: Core(43) + Continuation(7) + Skill(2) = 52 hooks
  │
  └─→ createPluginInterface()    # 10个 OpenCode 钩子处理 → PluginInterface
```

### 2.3 OpenCode 钩子处理器 (10个)

| 处理器 | 用途 |
|--------|------|
| `config` | 6阶段: provider → plugin-components → agents → tools → MCPs → commands |
| `tool` | 26个注册工具 |
| `chat.message` | 首消息变体、会话设置、关键词检测 |
| `chat.params` | Anthropic 努力级别、思维模式、运行时回退 |
| `chat.headers` | Copilot x-initiator 头注入 |
| `event` | 会话生命周期、openclaw 调度、运行时回退 |
| `tool.execute.before` | 预工具钩子 |
| `tool.execute.after` | 后工具钩子 |
| `experimental.chat.messages.transform` | 上下文注入、思维块验证 |
| `experimental.session.compacting` | 上下文与待办事项保留 |

---

## 3. 核心模块详解

### 3.1 src/index.ts - 插件入口

**职责:** 作为插件的主入口，协调整个初始化流程。

**关键流程:**

```typescript
const serverPlugin: Plugin = async (input, _options): Promise<Hooks> => {
  installAgentSortShim()
  initConfigContext("opencode", null)
  injectServerAuthIntoClient(input.client)
  
  // 1. 加载配置
  const pluginConfig = loadPluginConfig(input.directory, input)
  
  // 2. 初始化 OpenClaw (可选)
  if (pluginConfig.openclaw) {
    await initializeOpenClaw(pluginConfig.openclaw)
  }
  
  // 3. 创建管理器
  const managers = createManagers({ ctx, pluginConfig, ... })
  
  // 4. 创建工具
  const toolsResult = await createTools({ ctx, pluginConfig, managers })
  
  // 5. 创建钩子
  const hooks = createHooks({ ctx, pluginConfig, managers, ... })
  
  // 6. 创建插件接口
  const pluginInterface = createPluginInterface({ ... })
  
  return { ...pluginInterface, ... }
}
```

### 3.2 src/plugin-config.ts - 配置管理

**职责:** 加载、合并和验证 JSONC 配置文件。

**多级配置合并:**

```
项目配置 (.opencode/oh-my-opencode.jsonc) 
    ↓ 合并
用户配置 (~/.config/opencode/oh-my-opencode.jsonc)
    ↓ 合并
默认配置 (OhMyOpenCodeConfigSchema defaults)
```

**合并规则:**
- `agents`, `categories`, `claude_code`: 深度合并 (防止原型污染)
- `disabled_*` 数组: Set 并集 (去重)
- 其他字段: 直接覆盖

**关键函数:**

| 函数 | 说明 |
|------|------|
| `loadPluginConfig()` | 加载并合并多级配置 |
| `mergeConfigs()` | 深度合并配置对象 |
| `parseConfigPartially()` | 部分解析，容忍无效字段 |
| `loadConfigFromPath()` | 从指定路径加载配置 |

### 3.3 src/agents/ - 多代理系统

#### 3.3.1 代理清单

| 代理 | 模型 | 温度 | 模式 | 用途 |
|------|------|------|------|------|
| **Sisyphus** | claude-opus-4-7 max | 0.1 | all | 主编排器，计划和委托 |
| **Hephaestus** | gpt-5.5 medium | 0.1 | all | 自主深度工作者 |
| **Oracle** | gpt-5.5 high | 0.1 | subagent | 只读咨询 |
| **Librarian** | gpt-5.4-mini-fast | 0.1 | subagent | 外部文档/代码搜索 |
| **Explore** | gpt-5.4-mini-fast | 0.1 | subagent | 上下文 grep |
| **Multimodal-Looker** | gpt-5.3-codex medium | 0.1 | subagent | PDF/图片分析 |
| **Metis** | claude-opus-4-7 max | **0.3** | subagent | 预计划顾问 |
| **Momus** | gpt-5.5 xhigh | 0.1 | subagent | 计划审查 |
| **Atlas** | claude-sonnet-4-6 | 0.1 | primary | 待办事项编排器 |
| **Prometheus** | claude-opus-4-7 max | 0.1 | - | 战略规划器 (内部) |
| **Sisyphus-Junior** | claude-sonnet-4-6 | 0.1 | all | 类别生成执行器 |

#### 3.3.2 工具限制

| 代理 | 拒绝的工具 |
|------|----------|
| Oracle | write, edit, task, call_omo_agent |
| Librarian | write, edit, task, call_omo_agent |
| Explore | write, edit, task, call_omo_agent |
| Multimodal-Looker | 除 read 外全部禁止 |
| Atlas | task, call_omo_agent |
| Momus | write, edit, task |

#### 3.3.3 代理模式

- **primary**: 尊重 UI 选择的模型，使用回退链
- **subagent**: 使用自己的回退链，忽略 UI 选择
- **all**: 在两种上下文都可用

#### 3.3.4 模型解析流程

```
1. 用户覆盖 (agent config)
    ↓
2. 类别默认 (category model requirements)
    ↓
3. 提供商回退 (provider fallback)
    ↓
4. 系统默认 (system default)
```

### 3.4 src/hooks/ - 生命周期钩子

#### 3.4.1 钩子层级

```
┌─────────────────────────────────────────────────┐
│  Tier 1: Session Hooks (24) - create-session-hooks.ts  │
│  会话生命周期事件 (session.created/idle/error)   │
├─────────────────────────────────────────────────┤
│  Tier 2: Tool Guard Hooks (14) - create-tool-guard-hooks.ts  │
│  工具执行前后拦截 (tool.execute.before/after)    │
├─────────────────────────────────────────────────┤
│  Tier 3: Transform Hooks (5) - create-transform-hooks.ts    │
│  消息转换 (messages.transform)                  │
├─────────────────────────────────────────────────┤
│  Tier 4: Continuation Hooks (7) - create-continuation-hooks.ts │
│  会话延续 (session.compacted/idle)              │
├─────────────────────────────────────────────────┤
│  Tier 5: Skill Hooks (2) - create-skill-hooks.ts │
│  技能相关 (chat.message)                        │
└─────────────────────────────────────────────────┘
```

#### 3.4.2 核心钩子

| 钩子 | 事件 | 用途 |
|------|------|------|
| contextWindowMonitor | session.idle | 跟踪上下文窗口使用 |
| preemptiveCompaction | session.idle | 在达到限制前触发压缩 |
| sessionRecovery | session.error | 自动重试可恢复错误 |
| sessionNotification | session.idle | 完成时的系统通知 |
| thinkMode | chat.params | 模型变体切换 |
| runtimeFallback | event | API 错误时自动切换模型 |
| todoContinuationEnforcer | session.idle | 强制继续未完成的待办 |
| atlasHook | event | 主编排器 |
| ralphLoop | event | 自引用开发循环 |

#### 3.4.3 复杂钩子系统

**atlas (~1976 LOC)**
- 主编排器，处理 boulder 会话
- 决策门: 会话类型 → 中止检查 → 失败计数 → 后台任务 → 代理匹配 → 计划完整性 → 冷却

**todo-continuation-enforcer (~2061 LOC)**
- "Boulder" 机制
- 2秒倒计时提示 → 继续注入
- 指数退避: 30s 基础，×2 每失败，最多 5 次连续失败后暂停 5 分钟

**ralph-loop (~1687 LOC)**
- 通过 `/ralph-loop` 命令的自引用开发循环
- 状态持久化到 `.sisyphus/ralph-loop.local.md`
- 检测 `<promise>DONE</promise>` 输出

---

## 4. 关键类与函数

### 4.1 配置相关

#### OhMyOpenCodeConfigSchema

```typescript
// src/config/schema/oh-my-opencode-config.ts
export const OhMyOpenCodeConfigSchema = z.object({
  $schema: z.string().optional(),
  agents: z.record(AgentOverrideConfigSchema).optional(),
  categories: CategoriesSchema.optional(),
  disabled_agents: z.array(z.string()).optional(),
  disabled_hooks: z.array(HookNameSchema).optional(),
  disabled_mcps: z.array(z.string()).optional(),
  // ... 32+ 字段
})
```

#### AgentOverrideConfig

```typescript
// src/config/schema/agent-overrides.ts
export const AgentOverrideConfigSchema = z.object({
  model: z.string().optional(),
  variant: z.string().optional(),
  temperature: z.number().optional(),
  prompt: z.string().optional(),
  prompt_append: z.string().optional(),
  skills: z.array(z.string()).optional(),
  tools: z.record(z.boolean()).optional(),
  category: z.string().optional(),
  // ... 21+ 字段
})
```

### 4.2 代理相关

#### AgentFactory

```typescript
// src/agents/types.ts
export type AgentFactory = ((model: string) => AgentConfig) & {
  mode: AgentMode;  // "primary" | "subagent" | "all"
}

export type AgentMode = "primary" | "subagent" | "all"
```

#### 代理工厂模式

```typescript
// src/agents/sisyphus.ts 示例
const createSisyphusAgent: AgentFactory = (model: string) => ({
  instructions: "...",  // 详细的代理指令
  model,
  temperature: 0.1,
  tools: { /* 工具配置 */ },
})
createSisyphusAgent.mode = "all"
```

### 4.3 工具相关

#### ToolRegistry

```typescript
// src/plugin/tool-registry.ts
export interface ToolDefinition {
  name: string
  description: string
  inputSchema: z.ZodType
  handler: ToolHandler
  permission?: string
}

export function createToolRegistry(args: {
  ctx: PluginContext
  pluginConfig: OhMyOpenCodeConfig
  managers: Managers
  skillContext: SkillContext
  availableCategories: AvailableCategory[]
}): { filteredTools: ToolsRecord; taskSystemEnabled: boolean }
```

### 4.4 钩子工厂

```typescript
// src/hooks/create-hooks.ts
export function createHooks(args: {
  ctx: PluginContext
  pluginConfig: OhMyOpenCodeConfig
  modelCacheState: ModelCacheState
  backgroundManager: BackgroundManager
  isHookEnabled: (hookName: HookName) => boolean
  safeHookEnabled: boolean
  mergedSkills: LoadedSkill[]
  availableSkills: AvailableSkill[]
})
```

---

## 5. 依赖关系

### 5.1 核心依赖

```json
{
  "@ast-grep/cli": "^0.41.1",
  "@ast-grep/napi": "^0.41.1",
  "@clack/prompts": "^0.11.0",
  "@code-yeongyu/comment-checker": "^0.7.0",
  "@modelcontextprotocol/sdk": "^1.25.2",
  "@opencode-ai/plugin": "^1.4.0",
  "@opencode-ai/sdk": "^1.4.0",
  "commander": "^14.0.2",
  "detect-libc": "^2.0.0",
  "diff": "^8.0.3",
  "js-yaml": "^4.1.1",
  "jsonc-parser": "^3.3.1",
  "picocolors": "^1.1.1",
  "picomatch": "^4.0.4",
  "posthog-node": "^5.29.2",
  "vscode-jsonrpc": "^8.2.0"
}
```

### 5.2 依赖说明

| 依赖 | 用途 |
|------|------|
| `@opencode-ai/sdk` | OpenCode 插件 SDK |
| `@opencode-ai/plugin` | OpenCode 插件接口 |
| `@ast-grep/napi` | AST 感知代码搜索和重写 |
| `@modelcontextprotocol/sdk` | MCP 协议实现 |
| `zod` | 配置验证 |
| `@clack/prompts` | 交互式 CLI 提示 |
| `posthog-node` | 匿名遥测 |

### 5.3 可选平台依赖

```json
{
  "oh-my-opencode-darwin-arm64": "4.0.0",
  "oh-my-opencode-darwin-x64": "4.0.0",
  "oh-my-opencode-linux-arm64": "4.0.0",
  "oh-my-opencode-linux-x64": "4.0.0",
  "oh-my-opencode-windows-x64": "4.0.0"
  // ... 更多平台变体
}
```

---

## 6. 配置系统

### 6.1 配置文件位置

```
优先级 (高→低):
1. ./.opencode/oh-my-openagent.jsonc      (项目配置)
2. ./.opencode/oh-my-opencode.jsonc       (遗留项目配置)
3. ~/.config/opencode/oh-my-openagent.jsonc  (用户配置)
4. ~/.config/opencode/oh-my-opencode.jsonc   (遗留用户配置)
```

### 6.2 配置字段概览

#### 主配置字段 (32个)

```typescript
interface OhMyOpenCodeConfig {
  // 禁用配置
  disabled_agents?: string[]
  disabled_hooks?: HookName[]
  disabled_mcps?: string[]
  disabled_skills?: string[]
  disabled_commands?: string[]
  disabled_tools?: string[]
  
  // 代理配置
  agents?: Record<string, AgentOverrideConfig>
  
  // 类别配置
  categories?: CategoryConfig[]
  
  // Claude Code 兼容
  claude_code?: ClaudeCodeConfig
  
  // 功能配置
  experimental?: ExperimentalConfig
  ralph_loop?: RalphLoopConfig
  background_task?: BackgroundTaskConfig
  notification?: NotificationConfig
  git_master?: GitMasterConfig
  browser_automation_engine?: BrowserAutomationConfig
  websearch?: WebsearchConfig
  tmux?: TmuxConfig
  sisyphus?: SisyphusConfig
  start_work?: StartWorkConfig
  
  // MCP 配置
  mcp_env_allowlist?: string[]
}
```

### 6.3 配置迁移

```typescript
// src/shared/migrate-legacy-config-file.ts
export function migrateLegacyConfigFile(configPath: string): boolean
```

自动迁移遗留配置键:
- `plugins` → `agents`
- `oh_my_opencode` → `oh-my-openagent`

---

## 7. 生命周期与钩子

### 7.1 会话生命周期

```
session.created → session.active → session.idle → session.error/completed
                            ↓
                    session.compacted (上下文压缩)
```

### 7.2 钩子执行顺序

```
用户输入
    ↓
chat.message (Tier 5 Skill)
    ↓
chat.params (Tier 1 Session)
    ↓
chat.headers (Tier 1 Session)
    ↓
messages.transform (Tier 3 Transform)
    ↓
tool.execute.before (Tier 2 Tool Guard)
    ↓
工具执行
    ↓
tool.execute.after (Tier 2 Tool Guard)
    ↓
event (Tier 1 Session / Tier 4 Continuation)
    ↓
session.compacted (Tier 4 Continuation)
```

### 7.3 关键钩子配置

#### 模型回退

```typescript
// src/hooks/runtime-fallback/
interface RuntimeFallbackConfig {
  enabled: boolean
  max_retries: number
  retry_delay_ms: number
  fallback_models: string[]
}
```

#### 上下文压缩

```typescript
// src/hooks/preemptive-compaction.ts
interface CompactionConfig {
  enabled: boolean
  context_threshold_percent: number  // 默认 85%
  min_messages_before_compact: number
}
```

---

## 8. 多代理系统

### 8.1 代理通信协议

```
┌──────────────────────────────────────────────────────┐
│  Sisyphus (主编排器)                                 │
│  - 理解用户意图                                       │
│  - 分解任务                                           │
│  - 选择合适的代理类别                                  │
│  - 委托给 Specialist Agents                          │
└─────────────────────────┬────────────────────────────┘
                          │ delegate-task
                          ↓
┌──────────────────────────────────────────────────────┐
│  Category Router                                     │
│  visual-engineering → Hephaestus                     │
│  deep → Hephaestus                                   │
│  quick → Sisyphus-Junior                            │
│  ultrabrain → Hephaestus + Oracle                    │
└─────────────────────────┬────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ↓               ↓               ↓
    ┌──────────┐    ┌──────────┐    ┌──────────┐
    │Hephaestus│    │  Oracle  │    │Librarian │
    │ (执行)   │    │ (咨询)   │    │ (搜索)   │
    └──────────┘    └──────────┘    └──────────┘
```

### 8.2 代理类别

```typescript
// src/config/schema/categories.ts
const CategoriesSchema = z.array(z.object({
  name: z.string(),
  description: z.string(),
  default_model: z.string().optional(),
  agent: z.string().optional(),
  skills: z.array(z.string()).optional(),
  tools: z.record(z.boolean()).optional(),
}))

// 内置类别
const DEFAULT_CATEGORIES = [
  { name: "visual-engineering", description: "Frontend, UI/UX, design" },
  { name: "deep", description: "Autonomous research + execution" },
  { name: "quick", description: "Single-file changes, typos" },
  { name: "ultrabrain", description: "Hard logic, architecture decisions" },
  { name: "business-logic", description: "Backend, services" },
  { name: "data", description: "Database, queries, ETL" },
  { name: "devops", description: "Infrastructure, CI/CD" },
  { name: "research", description: "Investigation, analysis" },
]
```

### 8.3 任务委托流程

```typescript
// src/tools/delegate-task/
interface DelegateTaskInput {
  category: string
  task: string
  context?: string
}

// 1. 解析类别
const resolvedCategory = resolveCategory(input.category)

// 2. 获取类别配置
const categoryConfig = getCategoryConfig(resolvedCategory)

// 3. 选择模型
const model = resolveModel(categoryConfig, pluginConfig)

// 4. 创建代理会话
const agentSession = createAgentSession({
  model,
  instructions: buildCategoryInstructions(categoryConfig, input.task),
})
```

---

## 9. 工具系统

### 9.1 工具注册

```typescript
// src/plugin/tool-registry.ts
export function createToolRegistry(args) {
  const tools: ToolsRecord = {}
  
  // 注册内置工具
  for (const toolDef of BUILTIN_TOOLS) {
    if (!isToolDisabled(toolDef.name)) {
      tools[toolDef.name] = toolDef
    }
  }
  
  // 注册类别工具
  for (const categoryTool of categoryTools) {
    tools[categoryTool.name] = categoryTool
  }
  
  return { filteredTools: tools, taskSystemEnabled }
}
```

### 9.2 内置工具 (26个)

| 工具 | 描述 | 权限 |
|------|------|------|
| lsp_rename | LSP 重命名 | - |
| lsp_goto_definition | LSP 跳转定义 | - |
| lsp_find_references | LSP 查找引用 | - |
| lsp_diagnostics | LSP 诊断 | - |
| ast_grep | AST 模式搜索 | - |
| ast_rewrite | AST 重写 | - |
| bash | 交互式 Bash | - |
| tmux | Tmux 会话管理 | - |
| read | Hashline 读取 | - |
| edit | Hashline 编辑 | - |
| write | 写入文件 | - |
| delegate_task | 委托任务 | - |
| read_session | 读取会话历史 | - |
| list_sessions | 列出会话 | - |
| search_sessions | 搜索会话 | - |
| analyze_session | 分析会话 | - |
| todo_write | 写入待办 | - |
| todo_list | 列出待办 | - |
| todo_done | 标记完成 | - |
| ask_user | 询问用户 | - |
| think | 思考模式 | - |
| web_search | 网络搜索 (MCP) | - |
| context7 | 文档搜索 (MCP) | - |
| grep_app | GitHub 搜索 (MCP) | - |

### 9.3 Hashline 编辑器

**核心机制:** 每行带内容哈希标签

```
输入:
11#VK| function hello() {
22#XJ|   return "world";
33#MB| }

编辑请求: edit 22#XJ → return "hello world"

验证:
1. 计算第22行当前内容哈希
2. 比对 #XJ
3. 匹配则应用编辑，否则拒绝
```

---

## 10. MCP 集成

### 10.1 三层 MCP 系统

| 层级 | 来源 | 机制 |
|------|------|------|
| **内置** | `src/mcp/` | 3个远程 HTTP: websearch, context7, grep_app |
| **Claude Code** | `.mcp.json` | `${VAR}` 环境变量扩展 |
| **技能嵌入** | SKILL.md YAML | SkillMcpManager 管理 (stdio + HTTP) |

### 10.2 内置 MCP

```typescript
// src/mcp/websearch.ts
export function createWebsearchMcp(provider: "exa" | "tavily") {
  return {
    name: "websearch",
    transport: "http",
    endpoint: provider === "exa" ? EXA_ENDPOINT : TAVILY_ENDPOINT,
  }
}

// src/mcp/context7.ts
export function createContext7Mcp() {
  return {
    name: "context7",
    transport: "http",
    endpoint: "https://api.context7.io",
  }
}

// src/mcp/grep-app.ts
export function createGrepAppMcp() {
  return {
    name: "grep_app",
    transport: "http",
    endpoint: "https://grep.app/api",
  }
}
```

---

## 11. 项目运行方式

### 11.1 开发环境

```bash
# 安装依赖 (Bun)
bun install

# 类型检查
bun run typecheck

# 运行测试
bun test

# 构建
bun run build
```

### 11.2 构建产物

```bash
# 构建插件
bun run build
# 产物: dist/index.js, dist/index.d.ts, dist/cli/

# 构建所有 (含平台二进制)
bun run build:all
# 产物: dist/ + packages/*/bin/

# 构建 Schema
bun run build:schema
# 产物: dist/oh-my-opencode.schema.json
```

### 11.3 发布

```bash
# 发布 (通过 GitHub Actions)
# 1. 手动触发 publish.yml workflow
# 2. 自动执行:
#    - 版本号更新
#    - npm 发布 (oh-my-opencode + oh-my-openagent)
#    - 平台二进制构建
#    - GitHub Release
```

### 11.4 CLI 命令

```bash
# 安装插件
bunx oh-my-opencode install

# 健康检查
bunx oh-my-opencode doctor

# 非交互式运行
bunx oh-my-opencode run

# MCP OAuth
bunx oh-my-opencode mcp-oauth
```

---

## 12. 开发规范

### 12.1 代码规范

- **运行时:** 仅使用 Bun (CI 使用 1.3.11)
- **TypeScript:** strict 模式，ESNext 模块
- **文件命名:** kebab-case
- **模块结构:** barrel export (index.ts)，禁止 catch-all 文件
- **200 LOC 软限制**

### 12.2 禁止模式

```typescript
// ❌ 禁止
- as any, @ts-ignore, @ts-expect-error
- 空 catch 块 catch(e) {}
- catch-all 文件 (utils.ts, helpers.ts)
- 路径别名 (@/)
- AI 生成风格的注释
```

### 12.3 测试规范

```typescript
// ✅ 使用 Bun test
import { describe, test, expect } from "bun:test"

describe("FeatureName", () => {
  test("#given precondition #when action #then result", () => {
    // given
    const input = setup()
    
    // when
    const output = action(input)
    
    // then
    expect(output).toBe(expected)
  })
})
```

### 12.4 添加新功能

#### 添加新代理

```bash
# 1. 创建代理文件
src/agents/my-agent.ts

# 2. 实现 AgentFactory
const createMyAgent: AgentFactory = (model: string) => ({
  instructions: "...",
  model,
  temperature: 0.1,
})
createMyAgent.mode = "subagent"

# 3. 注册到 builtin-agents.ts
export function createBuiltinAgents() {
  return {
    "my-agent": createMyAgent,
    // ...
  }
}
```

#### 添加新钩子

```bash
# 1. 创建钩子目录
src/hooks/my-hook/

# 2. 实现 createMyHook 工厂
export function createMyHook(deps: HookDeps): HookFunction {
  return async (event, ctx) => {
    // 处理逻辑
  }
}

# 3. 注册到对应的 tier
# src/plugin/hooks/create-*-hooks.ts

# 4. 添加钩子名称到 schema
# src/config/schema/hooks.ts
```

#### 添加新工具

```bash
# 1. 创建工具定义
src/tools/my-tool/index.ts

# 2. 实现 ToolDefinition
export const myTool: ToolDefinition = {
  name: "my_tool",
  description: "Does something",
  inputSchema: z.object({ input: z.string() }),
  handler: async (input, ctx) => {
    return { result: "..." }
  },
}

# 3. 注册到 createToolRegistry
# src/plugin/tool-registry.ts
```

---

## 附录

### A. 文件统计

| 指标 | 数量 |
|------|------|
| TypeScript 源文件 | 1766 |
| 代码行数 | ~377k |
| barrel index.ts | 104 |
| 代理数量 | 11 |
| 钩子数量 | 52 |
| 工具数量 | 26 |
| MCP 集成 | 3+ |

### B. 关键路径

| 功能 | 路径 |
|------|------|
| 插件入口 | `src/index.ts` |
| 配置 schema | `src/config/schema/` |
| 代理定义 | `src/agents/` |
| 钩子系统 | `src/hooks/` |
| 工具注册 | `src/plugin/tool-registry.ts` |
| MCP | `src/mcp/` |
| CLI | `src/cli/` |

### C. 日志位置

运行时日志写入: `/tmp/oh-my-opencode.log`

### D. 参考链接

- [GitHub 仓库](https://github.com/code-yeongyu/oh-my-openagent)
- [安装指南](docs/guide/installation.md)
- [配置文档](docs/reference/configuration.md)
- [功能列表](docs/reference/features.md)
