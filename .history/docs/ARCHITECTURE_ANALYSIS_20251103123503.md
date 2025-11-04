# ZCF 项目架构与技术实现分析文档

**版本**: v3.3.1  
**生成日期**: 2025-01-27  
**分析范围**: 完整项目结构、技术栈、实现原理

---

## 目录

1. [项目概述](#项目概述)
2. [技术栈分析](#技术栈分析)
3. [核心架构设计](#核心架构设计)
4. [模块实现原理](#模块实现原理)
5. [关键特性实现](#关键特性实现)
6. [构建与部署流程](#构建与部署流程)
7. [测试策略](#测试策略)

---

## 项目概述

### 1.1 项目定位

ZCF (Zero-Config Code Flow) 是一个**零配置 CLI 工具**，专为 Claude Code 和 Codex 环境提供一键式自动化配置解决方案。项目采用 TypeScript 开发，使用 ESM 模块系统，支持多语言国际化（中文/英文）。

### 1.2 核心价值

- **零配置**: 自动化配置 Claude Code/Codex 环境，无需手动编写配置文件
- **双工具支持**: 同时支持 Claude Code 和 Codex 两种代码工具
- **国际化**: 完整的 i18next 多语言支持
- **模板化**: 丰富的模板系统，支持工作流、输出样式、MCP 服务等
- **跨平台**: 支持 Windows、macOS、Linux 和 Termux 环境

### 1.3 项目规模

- **总文件数**: ~517 个文件
- **源代码文件**: 74 个 TypeScript 文件
- **测试文件**: 122 个测试文件
- **翻译文件**: 34 个 JSON 文件（17 个/语言）
- **模板文件**: 54 个模板文件

---

## 技术栈分析

### 2.1 核心依赖

#### 运行时依赖

```json
{
  "cac": "CLI 框架 - 命令行参数解析和命令注册",
  "inquirer": "交互式命令行提示",
  "i18next": "国际化框架",
  "i18next-fs-backend": "文件系统后端加载翻译文件",
  "pathe": "跨平台路径处理",
  "tinyexec": "跨平台命令执行",
  "fs-extra": "增强的文件系统操作",
  "dayjs": "日期时间处理",
  "semver": "版本号比较",
  "smol-toml": "TOML 文件解析",
  "trash": "跨平台文件删除（回收站）",
  "ansis": "ANSI 颜色代码",
  "ora": "终端加载动画"
}
```

#### 开发依赖

```json
{
  "typescript": "类型系统",
  "unbuild": "构建工具 - 基于 Rollup",
  "vitest": "测试框架",
  "@antfu/eslint-config": "代码规范",
  "@changesets/cli": "版本管理",
  "tsx": "TypeScript 执行器（开发模式）"
}
```

### 2.2 构建系统

#### TypeScript 配置

```typescript
// tsconfig.json
{
  "target": "ES2022",
  "module": "ESNext",
  "moduleResolution": "bundler",
  "strict": true,
  "noUnusedLocals": true,
  "noUnusedParameters": true
}
```

**关键特性**:
- **ESM 纯模块**: 完全使用 ESM，无 CommonJS 回退
- **严格模式**: 启用所有严格类型检查
- **Bundler 解析**: 使用 bundler 模式支持现代导入语法

#### Unbuild 构建配置

```typescript
// build.config.ts
export default defineBuildConfig({
  entries: ['src/index', 'src/cli'],
  declaration: true,
  clean: true,
  rollup: {
    emitCJS: false,  // 不输出 CommonJS
    inlineDependencies: true,  // 内联依赖
  },
  hooks: {
    'build:done': async () => {
      // 复制 i18n JSON 文件到 dist
    }
  }
})
```

**构建流程**:
1. 编译 TypeScript → JavaScript (ESM)
2. 生成类型声明文件 (.d.mts)
3. 打包入口文件 (cli.mjs, index.mjs)
4. 复制 i18n 翻译文件到 dist
5. 清理临时文件

---

## 核心架构设计

### 3.1 整体架构图

```
┌─────────────────────────────────────────────────────────┐
│                    CLI Entry Point                       │
│                   (bin/zcf.mjs)                          │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│              CLI Setup (cli-setup.ts)                   │
│  - 命令注册 (CAC)                                       │
│  - ZCF CLI 界面语言解析与切换（仅影响工具本身的提示信息）│
│  - 帮助系统定制                                          │
└────────────────────┬────────────────────────────────────┘
                     │
         ┌───────────┼───────────┐
         │           │           │
         ▼           ▼           ▼
┌─────────────┐ ┌──────────┐ ┌──────────────┐
│  Commands   │ │  Utils    │ │   Config     │
│             │ │           │ │              │
│ - init      │ │ - config  │ │ - workflows  │
│ - update    │ │ - i18n    │ │ - mcp-services│
│ - menu      │ │ - installer│ │ - api-providers│
│ - ccr       │ │ - platform │ │              │
│ - uninstall │ │ - codex   │ │              │
└─────────────┘ └──────────┘ └──────────────┘
```

### 3.2 模块分层架构

#### 第一层：CLI 接口层

**职责**: 用户交互、命令解析、参数处理

- `src/cli.ts`: CLI 入口
- `src/cli-setup.ts`: 命令注册与配置
- `src/commands/*`: 各命令实现

#### 第二层：业务逻辑层

**职责**: 核心业务逻辑、配置管理、工具集成

- `src/utils/config.ts`: 配置管理
- `src/utils/installer.ts`: Claude Code 安装
- `src/utils/workflow-installer.ts`: 工作流安装
- `src/utils/code-tools/`: Codex 工具集成
- `src/utils/ccr/`: CCR 代理管理
- `src/utils/cometix/`: Cometix 状态行工具

#### 第三层：基础设施层

**职责**: 平台抽象、文件操作、工具函数

- `src/utils/platform.ts`: 平台检测
- `src/utils/fs-operations.ts`: 文件系统操作
- `src/utils/trash.ts`: 跨平台删除
- `src/i18n/`: 国际化系统
- `src/types/`: 类型定义

#### 第四层：配置与模板层

**职责**: 配置定义、模板管理

- `src/config/`: 配置定义
- `templates/`: 模板文件

### 3.3 数据流向

```
用户输入
  │
  ├─→ CLI 解析 (CAC)
  │     │
  │     ├─→ ZCF CLI 界面语言解析 (resolveAndSwitchLanguage)
  │     │     └─→ i18n 初始化/切换（仅影响 ZCF 工具界面显示）
  │     │
  │     └─→ 命令执行
  │           │
  │           ├─→ 读取配置 (readZcfConfig)
  │           │     └─→ ~/.ufomiao/zcf/config.toml
  │           │
  │           ├─→ 备份现有配置 (backupExistingConfig)
  │           │     └─→ ~/.claude/backup/backup_TIMESTAMP/
  │           │
  │           ├─→ 安装/配置工具
  │           │     ├─→ Claude Code (installClaudeCode)
  │           │     ├─→ Codex (runCodexFullInit)
  │           │     └─→ CCR/Cometix
  │           │
  │           ├─→ 写入配置 (configureApi, writeMcpConfig)
  │           │     └─→ ~/.claude/settings.json, ~/.claude.json
  │           │
  │           └─→ 安装模板 (selectAndInstallWorkflows)
  │                 └─→ ~/.claude/commands/zcf/, ~/.claude/agents/
```

---

## 模块实现原理

### 4.1 CLI 命令系统

#### 4.1.1 命令注册机制

```typescript
// src/cli-setup.ts
export async function setupCommands(cli: CAC): Promise<void> {
  // 初始化 i18n
  await initI18n(defaultLang)
  
  // 默认命令（交互式菜单）
  cli.command('', 'Show interactive menu')
    .action(await withLanguageResolution(async (options) => {
      await showMainMenu({ codeType: options.codeType })
    }))
  
  // Init 命令
  cli.command('init', 'Initialize Claude Code configuration')
    .alias('i')
    .option('--lang, -l <lang>', 'Display language')
    .action(await withLanguageResolution(async (options) => {
      await init(options)
    }))
  
  // ... 其他命令
}
```

**关键特性**:
- **语言解析包装**: `withLanguageResolution` 统一处理语言切换
- **别名支持**: 支持短命令（如 `i`、`u`）
- **选项解析**: CAC 自动解析命令行参数

#### 4.1.2 ZCF CLI 界面语言解析流程

**重要说明**: 此功能仅控制 **ZCF CLI 工具本身的界面语言**（提示信息、错误消息、菜单选项等），不影响发送给 Claude Code 的内容或 AI 输出语言。

```typescript
async function resolveAndSwitchLanguage(
  lang?: string,
  options?: { lang?: string, allLang?: string },
  skipPrompt: boolean = false,
): Promise<SupportedLang> {
  const zcfConfig = await readZcfConfigAsync()
  
  // 优先级: allLang > lang > config > prompt
  const targetLang = 
    options?.allLang || 
    lang || 
    options?.lang || 
    zcfConfig?.preferredLang || 
    (skipPrompt ? 'en' : await selectScriptLanguage())
  
  // 仅在语言不同时切换 i18next 的语言
  // 这只会影响 ZCF 工具本身的界面显示，不影响 Claude Code 配置
  if (i18n.isInitialized && i18n.language !== targetLang) {
    await changeLanguage(targetLang)
  }
  
  return targetLang
}
```

**语言类型区分**:

| 语言类型 | 功能 | 作用范围 | 存储位置 | 影响对象 |
|---------|------|---------|---------|---------|
| **ZCF CLI 界面语言** (`lang`, `preferredLang`) | 控制 ZCF 工具的提示信息语言 | ZCF CLI 工具界面 | `~/.ufomiao/zcf/config.toml` | ZCF 工具本身（提示、错误、菜单） |
| **AI 输出语言** (`aiOutputLang`) | 控制 Claude Code 生成内容时使用的语言 | Claude Code AI 输出 | `~/.claude/CLAUDE.md` | Claude Code 生成的内容 |

**示例**:
- 当 `lang=zh-CN` 时：ZCF 的所有提示信息显示为中文，但不会影响 Claude Code 的行为
- 当 `aiOutputLang=zh-CN` 时：Claude Code 会在 `CLAUDE.md` 文件开头写入 `Always respond in Chinese-simplified`，控制 AI 生成内容使用中文

**注意**: 这两个语言设置是完全独立的，可以分别配置。例如，ZCF 界面使用中文，但 Claude Code 生成英文内容。

### 4.2 国际化系统 (i18next)

#### 4.2.1 初始化流程

```typescript
// src/i18n/index.ts
export async function initI18n(language: SupportedLang = 'zh-CN'): Promise<void> {
  await i18n
    .use(Backend)
    .init({
      lng: language,
      fallbackLng: 'en',
      ns: NAMESPACES,  // 17 个命名空间
      defaultNS: 'common',
      backend: {
        // 动态查找翻译文件路径
        loadPath: (() => {
          // 尝试多个可能的路径
          const possibleBasePaths = [
            join(currentDir, 'locales'),  // 开发环境
            join(packageRoot, 'dist/i18n/locales'),  // NPM 包
            join(process.cwd(), 'dist/i18n/locales'),  // 生产构建
          ]
          // 返回第一个存在的路径
        })(),
      },
      keySeparator: false,
      nsSeparator: ':',
    })
  
  // 加载所有命名空间
  for (const ns of NAMESPACES) {
    await i18n.loadNamespaces(ns)
  }
}
```

#### 4.2.2 命名空间组织

```typescript
const NAMESPACES = [
  'common',        // 通用翻译
  'cli',           // CLI 相关
  'menu',          // 菜单相关
  'workflow',      // 工作流相关
  'mcp',           // MCP 服务相关
  'codex',         // Codex 相关
  'uninstall',     // 卸载相关
  // ... 共 17 个
] as const
```

**使用方式**:
```typescript
i18n.t('cli:help.commands')  // 使用命名空间前缀
i18n.t('common:cancelled')   // 通用命名空间
```

### 4.3 配置管理系统

#### 4.3.1 配置合并策略

```typescript
// src/utils/config.ts
export function mergeSettingsFile(templatePath: string, targetPath: string): void {
  const templateSettings = readJsonConfig<ClaudeSettings>(templatePath)
  const existingSettings = readJsonConfig<ClaudeSettings>(targetPath) || {}
  
  // 特殊处理环境变量 - 保留用户的所有 env vars
  const mergedEnv = {
    ...(templateSettings.env || {}),  // 模板 env 先
    ...(existingSettings.env || {}),   // 用户 env 覆盖（保留 API keys）
  }
  
  // 深度合并设置
  const mergedSettings = deepMerge(templateSettings, existingSettings, {
    mergeArrays: true,
    arrayMergeStrategy: 'unique',
  })
  
  // 确保用户的 env vars 被保留
  mergedSettings.env = mergedEnv
  
  // 处理 permissions.allow 数组去重
  if (mergedSettings.permissions?.allow) {
    mergedSettings.permissions.allow = mergeAndCleanPermissions(
      templateSettings.permissions?.allow,
      existingSettings.permissions?.allow,
    )
  }
  
  writeJsonConfig(targetPath, mergedSettings)
}
```

**合并优先级**:
1. **环境变量**: 用户配置 > 模板配置
2. **数组字段**: 去重合并
3. **其他字段**: 深度合并

#### 4.3.2 备份机制

```typescript
export function backupExistingConfig(): string | null {
  if (!exists(CLAUDE_DIR)) {
    return null
  }
  
  const timestamp = dayjs().format('YYYY-MM-DD_HH-mm-ss')
  const backupDir = join(CLAUDE_DIR, 'backup', `backup_${timestamp}`)
  
  ensureDir(backupDir)
  
  // 复制所有文件（排除 backup 目录本身）
  copyDir(CLAUDE_DIR, backupDir, { 
    filter: (path) => !path.includes('/backup') 
  })
  
  return backupDir
}
```

**备份策略**:
- **时间戳命名**: `backup_YYYY-MM-DD_HH-mm-ss`
- **完整备份**: 备份整个 `~/.claude/` 目录
- **递归排除**: 排除 backup 目录本身

#### 4.3.3 AI 输出语言配置

**重要说明**: AI 输出语言（`aiOutputLang`）是一个独立于 ZCF CLI 界面语言的功能，用于控制 Claude Code 生成内容时使用的语言。

```typescript
// src/utils/config.ts
export function applyAiLanguageDirective(aiOutputLang: AiOutputLanguage | string): void {
  const claudeFile = join(CLAUDE_DIR, 'CLAUDE.md')
  
  // 生成语言指令
  let directive = ''
  if (aiOutputLang === 'custom') {
    // 自定义语言由调用者处理
    return
  }
  else if (AI_OUTPUT_LANGUAGES[aiOutputLang as AiOutputLanguage]) {
    directive = AI_OUTPUT_LANGUAGES[aiOutputLang as AiOutputLanguage].directive
    // 'zh-CN' -> 'Always respond in Chinese-simplified'
    // 'en' -> 'Always respond in English'
  }
  else {
    // 自定义语言字符串
    directive = `Always respond in ${aiOutputLang}`
  }
  
  // 直接写入到 CLAUDE.md 文件开头（不添加标记）
  writeFile(claudeFile, directive)
}
```

**配置流程**:

1. **用户选择 AI 输出语言**: 通过 `resolveAiOutputLanguage()` 函数解析用户选择
2. **生成语言指令**: 根据选择生成对应的语言指令字符串
3. **写入配置文件**: 将指令写入到 `~/.claude/CLAUDE.md` 文件开头

**语言指令格式**:
- `zh-CN`: `Always respond in Chinese-simplified`
- `en`: `Always respond in English`
- 自定义: `Always respond in <语言名>`

**工作原理**:
- Claude Code 在读取 `CLAUDE.md` 文件时，会识别文件开头的语言指令
- 该指令会作为系统提示的一部分，指导 AI 使用指定语言生成内容
- 这与 ZCF CLI 的界面语言完全独立，互不影响

### 4.4 模板系统

#### 4.4.1 模板结构

```
templates/
├── claude-code/              # Claude Code 模板
│   ├── common/
│   │   └── settings.json     # 基础配置模板
│   ├── zh-CN/
│   │   ├── output-styles/    # AI 人格样式
│   │   └── workflow/         # 工作流模板
│   │       ├── common/       # 通用工具
│   │       ├── plan/         # 规划工作流
│   │       ├── sixStep/      # 六步工作流
│   │       ├── bmad/          # BMAD 工作流
│   │       └── git/          # Git 工作流
│   └── en/                   # 英文模板（同结构）
└── codex/                    # Codex 模板
    ├── common/
    │   └── config.toml       # Codex 配置模板
    ├── zh-CN/
    │   ├── system-prompt/    # 系统提示词
    │   └── workflow/         # 工作流模板
    └── en/                   # 英文模板
```

#### 4.4.2 工作流安装流程

```typescript
// src/utils/workflow-installer.ts
export async function selectAndInstallWorkflows(
  configLang: SupportedLang,
  preselectedWorkflows?: string[],
): Promise<void> {
  const workflows = getOrderedWorkflows()
  
  // 构建选择项
  const choices = workflows.map((workflow) => ({
    name: workflow.name,
    value: workflow.id,
    checked: workflow.defaultSelected,
  }))
  
  // 多选工作流
  const { selectedWorkflows } = await inquirer.prompt({
    type: 'checkbox',
    name: 'selectedWorkflows',
    message: i18n.t('workflow:selectWorkflowType'),
    choices,
  })
  
  // 安装选中的工作流及其依赖
  for (const workflowId of selectedWorkflows) {
    const config = getWorkflowConfig(workflowId)
    await installWorkflowWithDependencies(config, configLang)
  }
}

async function installWorkflowWithDependencies(
  config: WorkflowConfig,
  configLang: SupportedLang,
): Promise<WorkflowInstallResult> {
  // 1. 安装命令文件
  for (const commandFile of config.commands) {
    const source = join(templatesDir, configLang, 'workflow', config.category, 'commands', commandFile)
    const dest = join(CLAUDE_DIR, 'commands', 'zcf', commandFile)
    await copyFile(source, dest)
  }
  
  // 2. 安装 Agent（如果 autoInstallAgents 为 true）
  if (config.autoInstallAgents) {
    for (const agent of config.agents) {
      const source = join(templatesDir, configLang, 'workflow', config.category, 'agents', agent.filename)
      const dest = join(CLAUDE_DIR, 'agents', 'zcf', config.category, agent.filename)
      await copyFile(source, dest)
    }
  }
}
```

### 4.5 双代码工具架构

#### 4.5.1 工具类型解析

```typescript
// src/utils/code-type-resolver.ts
export function resolveCodeToolType(value: unknown): CodeToolType {
  // 1. 检查是否已经是有效的工具类型
  if (isCodeToolType(value)) {
    return value
  }
  
  // 2. 检查是否是短别名
  if (typeof value === 'string' && value in CODE_TOOL_ALIASES) {
    return CODE_TOOL_ALIASES[value]  // 'cc' -> 'claude-code', 'cx' -> 'codex'
  }
  
  // 3. 返回默认值
  return DEFAULT_CODE_TOOL_TYPE  // 'claude-code'
}
```

#### 4.5.2 Claude Code 配置流程

```typescript
// src/commands/init.ts (简化)
async function initClaudeCode(options: InitOptions): Promise<void> {
  // 1. 备份现有配置
  backupExistingConfig()
  
  // 2. 安装 Claude Code CLI
  await installClaudeCode()
  
  // 3. 配置 API
  if (options.apiType !== 'skip') {
    const apiConfig = await configureApiCompletely(options)
    configureApi(apiConfig)
  }
  
  // 4. 配置 MCP 服务
  const selectedMcpServices = await selectMcpServices()
  buildMcpServerConfig(selectedMcpServices)
  
  // 5. 安装工作流
  await selectAndInstallWorkflows(configLang, options.workflows)
  
  // 6. 配置输出样式
  await configureOutputStyle(options.outputStyles, options.defaultOutputStyle)
}
```

#### 4.5.3 Codex 配置流程

```typescript
// src/utils/code-tools/codex.ts
export async function runCodexFullInit(options?: CodexFullInitOptions): Promise<void> {
  // 1. 安装 Codex CLI
  await executeCodexInstallation(false)
  
  // 2. 备份现有配置
  backupCodexFiles()
  
  // 3. 检测配置管理模式
  const managementMode = detectConfigManagementMode()
  
  // 4. 配置 API Provider
  const provider = await selectCodexProvider(options?.provider)
  await configureCodexProvider(provider, options?.apiKey)
  
  // 5. 配置 MCP 服务
  await configureCodexMcp(options?.mcpServices)
  
  // 6. 选择系统提示词
  await runCodexSystemPromptSelection(options?.skipPrompt)
  
  // 7. 导入工作流
  const aiOutputLang = await runCodexWorkflowImportWithLanguageSelection(options)
  
  // 8. 写入配置
  writeCodexConfig(configData)
}
```

**关键差异**:
- **配置格式**: Claude Code 使用 JSON，Codex 使用 TOML
- **配置位置**: Claude Code (`~/.claude/`)，Codex (`~/.codex/`)
- **API 配置**: Claude Code 使用环境变量，Codex 使用 Provider 系统

### 4.6 MCP 服务集成

#### 4.6.1 MCP 服务配置

```typescript
// src/config/mcp-services.ts
export const MCP_SERVICE_CONFIGS: McpServiceConfig[] = [
  {
    id: 'context7',
    requiresApiKey: false,
    config: {
      type: 'stdio',
      command: 'npx',
      args: ['-y', '@upstash/context7-mcp@latest'],
      env: {},
    },
  },
  {
    id: 'exa',
    requiresApiKey: true,
    apiKeyEnvVar: 'EXA_API_KEY',
    config: {
      type: 'stdio',
      command: 'npx',
      args: ['-y', 'exa-mcp-server@latest'],
      env: {
        EXA_API_KEY: 'YOUR_EXA_API_KEY',
      },
    },
  },
  // ...
]
```

#### 4.6.2 MCP 配置构建

```typescript
// src/utils/claude-config.ts
export function buildMcpServerConfig(selectedServices: string[]): McpServerConfigMap {
  const config: McpServerConfigMap = {}
  
  for (const serviceId of selectedServices) {
    const serviceConfig = MCP_SERVICE_CONFIGS.find(s => s.id === serviceId)
    if (!serviceConfig) continue
    
    // 构建 MCP 服务器配置
    config[serviceId] = {
      type: serviceConfig.config.type,
      command: serviceConfig.config.command,
      args: serviceConfig.config.args,
      env: {
        ...serviceConfig.config.env,
        // 如果服务需要 API Key，从环境变量读取
        ...(serviceConfig.requiresApiKey && serviceConfig.apiKeyEnvVar
          ? { [serviceConfig.apiKeyEnvVar]: process.env[serviceConfig.apiKeyEnvVar] }
          : {}),
      },
    }
  }
  
  return config
}
```

### 4.7 跨平台支持

#### 4.7.1 平台检测

```typescript
// src/utils/platform.ts
export function getPlatform(): 'win32' | 'darwin' | 'linux' {
  return process.platform as 'win32' | 'darwin' | 'linux'
}

export function isWindows(): boolean {
  return process.platform === 'win32'
}

export function isTermux(): boolean {
  return process.env.TERMUX_VERSION !== undefined
}

export function isWSL(): boolean {
  return process.platform === 'linux' && 
         process.env.WSL_DISTRO_NAME !== undefined
}
```

#### 4.7.2 路径处理

```typescript
// 使用 pathe 进行跨平台路径处理
import { join, dirname } from 'pathe'

// 自动处理 Windows 反斜杠和 Unix 正斜杠
const configPath = join(homedir(), '.claude', 'settings.json')
// Windows: C:\Users\user\.claude\settings.json
// Unix: /home/user/.claude/settings.json
```

#### 4.7.3 Windows 特殊处理

```typescript
// src/utils/claude-config.ts
export function fixWindowsMcpConfig(config: ClaudeConfig): ClaudeConfig {
  if (!isWindows()) {
    return config
  }
  
  // Windows 需要特殊处理 MCP 配置路径
  // 转义反斜杠，处理驱动器路径等
  for (const server of Object.values(config.mcpServers || {})) {
    if (server.args) {
      server.args = server.args.map(arg => 
        arg.replace(/\\/g, '/')  // 统一使用正斜杠
      )
    }
  }
  
  return config
}
```

---

## 关键特性实现

### 5.1 API Provider 预设系统

#### 5.1.1 Provider 定义

```typescript
// src/config/api-providers.ts
export interface ApiProviderPreset {
  id: string
  name: string
  claudeCode: {
    authType: 'api_key' | 'auth_token'
    baseUrl: string
    envKey?: string
  }
  codex?: {
    providerId: string
    baseUrl: string
    wireApi: string
    envKey: string
  }
}

export const API_PROVIDER_PRESETS: Record<string, ApiProviderPreset> = {
  '302ai': {
    id: '302ai',
    name: '302.AI',
    claudeCode: {
      authType: 'api_key',
      baseUrl: 'https://api.302.ai/v1',
      envKey: 'ANTHROPIC_API_KEY',
    },
    codex: {
      providerId: '302ai',
      baseUrl: 'https://api.302.ai/v1',
      wireApi: 'https://wireapi.302.ai/v1',
      envKey: '302AI_API_KEY',
    },
  },
  // ...
}
```

**优势**: 
- 简化配置：从 5+ 个提示减少到 2 个（Provider + API Key）
- 预设管理：集中管理常用 Provider 配置
- 双工具支持：同时支持 Claude Code 和 Codex

### 5.2 配置切换系统

#### 5.2.1 配置切换流程

```typescript
// src/commands/config-switch.ts
export async function configSwitchCommand(options: ConfigSwitchOptions): Promise<void> {
  const codeType = resolveCodeType(options.codeType)
  
  if (codeType === 'claude-code') {
    // Claude Code 配置切换
    await switchClaudeCodeConfig(options.target)
  } else if (codeType === 'codex') {
    // Codex Provider 切换
    await switchCodexProvider(options.target)
  }
}

async function switchCodexProvider(providerId: string): Promise<void> {
  // 1. 读取现有配置
  const config = readCodexConfig()
  
  // 2. 查找 Provider
  const provider = getProviderPreset(providerId)
  
  // 3. 更新配置
  config.modelProvider = provider.id
  config.providers = [provider.codex]
  
  // 4. 写入配置
  writeCodexConfig(config)
  
  console.log(`✅ Switched to ${provider.name}`)
}
```

### 5.3 卸载系统

#### 5.3.1 卸载模式

```typescript
// src/commands/uninstall.ts
export interface UninstallOptions {
  mode?: 'complete' | 'custom' | 'interactive'
  items?: string  // 逗号分隔的卸载项
}

async function uninstall(options: UninstallOptions): Promise<void> {
  switch (options.mode) {
    case 'complete':
      // 完全卸载：删除所有配置和工具
      await completeUninstall()
      break
    case 'custom':
      // 自定义卸载：只删除指定项
      const items = parseUninstallItems(options.items)
      await customUninstall(items)
      break
    case 'interactive':
    default:
      // 交互式卸载：让用户选择
      const selectedItems = await promptUninstallItems()
      await customUninstall(selectedItems)
      break
  }
}
```

#### 5.3.2 安全删除（回收站）

```typescript
// src/utils/trash.ts
import { trash as trashPackage } from 'trash'

export async function safeDelete(path: string): Promise<void> {
  try {
    // 使用 trash 包进行跨平台安全删除
    await trashPackage(path)
    // Windows: 移动到回收站
    // macOS: 移动到废纸篓
    // Linux: 使用 gvfs-trash 或类似工具
  } catch (error) {
    // 如果回收站不可用，使用普通删除
    await remove(path)
  }
}
```

### 5.4 自动更新系统

#### 5.4.1 版本检查

```typescript
// src/utils/version-checker.ts
export async function checkClaudeCodeVersionAndPrompt(): Promise<void> {
  const currentVersion = await getClaudeCodeVersion()
  const latestVersion = await getLatestVersion('@anthropic-ai/claude-code')
  
  if (currentVersion && semver.lt(currentVersion, latestVersion)) {
    const shouldUpdate = await promptUpdate(currentVersion, latestVersion)
    if (shouldUpdate) {
      await updateClaudeCode()
    }
  }
}
```

---

## 构建与部署流程

### 6.1 开发流程

```bash
# 1. 安装依赖
pnpm install

# 2. 开发模式（使用 tsx 直接运行 TypeScript）
pnpm dev

# 3. 类型检查
pnpm typecheck

# 4. 代码检查
pnpm lint
pnpm lint:fix
```

### 6.2 构建流程

```bash
# 1. 构建（使用 unbuild）
pnpm build

# 输出结构:
# dist/
#   ├── cli.mjs          # CLI 入口
#   ├── index.mjs        # 库入口
#   ├── cli.d.mts        # 类型声明
#   ├── index.d.mts
#   └── i18n/            # 翻译文件
#       └── locales/
#           ├── zh-CN/
#           └── en/
```

### 6.3 测试流程

```bash
# 1. 运行所有测试
pnpm test

# 2. 测试 UI（交互式）
pnpm test:ui

# 3. 生成覆盖率报告
pnpm test:coverage

# 4. 运行特定测试
pnpm vitest utils/config.test.ts
```

### 6.4 发布流程

```bash
# 1. 创建变更集
pnpm changeset

# 2. 更新版本（基于变更集）
pnpm version

# 3. 构建并发布
pnpm release
```

---

## 测试策略

### 7.1 测试架构

```
tests/
├── unit/                 # 单元测试
│   ├── commands/         # 命令测试
│   ├── utils/            # 工具函数测试
│   └── config/           # 配置测试
├── integration/          # 集成测试
│   ├── npm-package.test.ts
│   └── statusline-config.test.ts
├── edge/                 # 边界测试
│   ├── commands/
│   └── utils/
└── helpers/              # 测试辅助函数
```

### 7.2 测试覆盖率目标

```typescript
// vitest.config.ts
coverage: {
  thresholds: {
    branches: 80,
    functions: 80,
    lines: 80,
    statements: 80,
  },
}
```

### 7.3 Mock 策略

```typescript
// 文件系统 Mock
vi.mock('fs-extra', () => ({
  existsSync: vi.fn(),
  readFileSync: vi.fn(),
  writeFileSync: vi.fn(),
}))

// 平台检测 Mock
vi.mock('../utils/platform', () => ({
  isWindows: vi.fn(() => false),
  isTermux: vi.fn(() => false),
}))
```

---

## 总结

### 核心设计原则

1. **模块化**: 清晰的分层架构，职责分离
2. **可扩展**: 插件化的 MCP 服务、工作流系统
3. **跨平台**: 统一的平台抽象层
4. **国际化**: 完整的 i18next 支持
5. **类型安全**: 严格的 TypeScript 类型系统
6. **测试驱动**: 80% 覆盖率目标

### 技术亮点

1. **ESM 纯模块**: 完全使用 ESM，无 CommonJS
2. **智能配置合并**: 深度合并，保留用户自定义
3. **双工具支持**: 统一接口支持 Claude Code 和 Codex
4. **模板系统**: 多语言模板，灵活的工作流定义
5. **安全删除**: 跨平台回收站集成
6. **Provider 预设**: 简化第三方 API 配置

### 性能优化

1. **按需加载**: 命名空间按需加载翻译
2. **依赖内联**: 构建时内联依赖减少体积
3. **懒加载**: 模板文件按需复制
4. **缓存机制**: 配置读取缓存

---

**文档结束**

