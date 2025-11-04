# `/zcf:init-project` 命令执行流程与功能逻辑分析

**文档版本**: v1.0  
**最后更新**: 2025-01-27  
**命令类型**: Claude Code 工作流命令（由 ZCF 安装）

---

## 目录

1. [命令概述](#命令概述)
2. [命令安装流程](#命令安装流程)
3. [命令执行流程](#命令执行流程)
4. [功能逻辑详解](#功能逻辑详解)
5. [技术实现细节](#技术实现细节)
6. [使用示例](#使用示例)

---

## 命令概述

### 1.1 命令定义

`/zcf:init-project` 是一个 Claude Code 工作流命令，用于初始化项目的 AI 上下文，生成/更新根级与模块级的 `CLAUDE.md` 索引文档。

**命令格式**:
```
/zcf:init-project <项目摘要或名称>
```

**示例**:
```
/zcf:init-project 一个基于 TypeScript 的 CLI 工具，用于自动化配置 Claude Code 环境
```

### 1.2 命令归属

- **工作流分类**: `commonTools`（通用工具工作流）
- **安装位置**: `~/.claude/commands/zcf/init-project.md`
- **模板位置**: `templates/claude-code/{lang}/workflow/common/commands/init-project.md`
- **依赖 Agent**: 
  - `init-architect` (必需)
  - `get-current-datetime` (必需)

### 1.3 核心功能

1. **生成根级 `CLAUDE.md`**: 包含项目愿景、架构总览、模块索引、全局规范
2. **生成模块级 `CLAUDE.md`**: 为每个识别的模块生成详细的文档
3. **生成 Mermaid 结构图**: 在根 `CLAUDE.md` 中自动生成模块结构可视化图表
4. **添加导航面包屑**: 为每个模块 `CLAUDE.md` 添加导航链接
5. **增量更新支持**: 支持重复运行时的增量更新和断点续扫

---

## 命令安装流程

### 2.1 安装时机

当用户运行 `zcf init` 或 `zcf update` 命令时，如果选择了 `commonTools` 工作流（默认选中），ZCF 会安装此命令。

### 2.2 安装过程

```typescript
// src/utils/workflow-installer.ts
async function installWorkflowWithDependencies(
  config: WorkflowConfig,
  configLang: SupportedLang,
): Promise<WorkflowInstallResult> {
  // 1. 创建命令目录
  const commandsDir = join(CLAUDE_DIR, 'commands', 'zcf')
  await mkdir(commandsDir, { recursive: true })
  
  // 2. 复制命令文件
  const commandSource = join(
    rootDir,
    'templates',
    'claude-code',
    configLang,  // zh-CN 或 en
    'workflow',
    'common',
    'commands',
    'init-project.md'
  )
  const commandDest = join(commandsDir, 'init-project.md')
  await copyFile(commandSource, commandDest)
  
  // 3. 如果 autoInstallAgents 为 true，安装相关 Agent
  if (config.autoInstallAgents) {
    const agentsCategoryDir = join(CLAUDE_DIR, 'agents', 'zcf', 'common')
    await mkdir(agentsCategoryDir, { recursive: true })
    
    // 安装 init-architect.md
    // 安装 get-current-datetime.md
  }
}
```

### 2.3 文件结构

安装后的文件结构：

```
~/.claude/
├── commands/
│   └── zcf/
│       └── init-project.md          # 命令定义文件
└── agents/
    └── zcf/
        └── common/
            ├── init-architect.md     # 初始化架构师 Agent
            └── get-current-datetime.md  # 获取当前时间 Agent
```

---

## 命令执行流程

### 3.1 整体流程图

```
用户输入: /zcf:init-project <项目摘要>
    │
    ├─→ Claude Code 解析命令
    │     │
    │     ├─→ 读取命令定义 (init-project.md)
    │     │     └─→ 解析编排说明
    │     │
    │     └─→ 执行编排步骤
    │           │
    │           ├─→ 步骤 1: 调用 get-current-datetime Agent
    │           │     └─→ 执行: date +'%Y-%m-%d %H:%M:%S'
    │           │     └─→ 返回: 2025-01-27 14:30:45
    │           │
    │           └─→ 步骤 2: 调用 init-architect Agent
    │                 │
    │                 ├─→ 输入参数:
    │                 │     - project_summary: <项目摘要>
    │                 │     - current_timestamp: 2025-01-27 14:30:45
    │                 │
    │                 └─→ 执行三阶段扫描:
    │                       │
    │                       ├─→ 阶段 A: 全仓清点（轻量）
    │                       │     └─→ 识别模块、统计文件
    │                       │
    │                       ├─→ 阶段 B: 模块优先扫描（中等）
    │                       │     └─→ 读取入口、接口、依赖、测试
    │                       │
    │                       └─→ 阶段 C: 深度补捞（按需）
    │                             └─→ 补充缺失信息
    │
    └─→ 生成文档和索引
          │
          ├─→ 写入根级 CLAUDE.md
          │     ├─→ 项目愿景
          │     ├─→ 架构总览
          │     ├─→ Mermaid 结构图
          │     ├─→ 模块索引表
          │     └─→ 全局规范
          │
          ├─→ 写入模块级 CLAUDE.md（每个模块）
          │     ├─→ 导航面包屑
          │     ├─→ 模块职责
          │     ├─→ 入口与启动
          │     ├─→ 对外接口
          │     └─→ 关键依赖
          │
          └─→ 写入 .claude/index.json
                ├─→ 时间戳
                ├─→ 模块列表
                ├─→ 扫描覆盖率
                └─→ 缺口清单
```

### 3.2 详细执行步骤

#### 步骤 1: 获取当前时间戳

```typescript
// Agent: get-current-datetime
// 工具: Bash
// 执行命令:
date +'%Y-%m-%d %H:%M:%S'

// 输出示例:
"2025-01-27 14:30:45"
```

**作用**: 为后续文档生成提供准确的时间戳，确保时间信息的一致性。

#### 步骤 2: 调用初始化架构师

```typescript
// Agent: init-architect
// 工具: Read, Write, Glob, Grep
// 输入参数:
{
  project_summary: "<用户输入的项目摘要>",
  current_timestamp: "2025-01-27 14:30:45"
}
```

**执行流程**:

1. **阶段 A: 全仓清点（轻量级）**
   - 使用 `Glob` 批量获取文件清单
   - 统计文件数量、语言占比
   - 识别模块根目录（通过 `package.json`、`pyproject.toml`、`go.mod` 等）
   - 分析目录拓扑结构
   - 生成模块候选列表

2. **阶段 B: 模块优先扫描（中等深度）**
   - 对每个模块按优先级读取：
     - 入口文件（`main.ts`、`index.ts`、`app.py` 等）
     - 对外接口（路由、控制器、API 定义）
     - 依赖配置（`package.json`、`pyproject.toml`、`go.mod`）
     - 数据层（Schema、ORM 模型）
     - 测试文件（`tests/**`、`__tests__/**`）
     - 质量工具配置（ESLint、Ruff 等）
   - 生成模块快照（只提取关键信息，不粘贴大段代码）

3. **阶段 C: 深度补捞（按需触发）**
   - 触发条件：
     - 仓库文件数较少
     - 阶段 B 后仍无法确定关键信息
     - 根或模块 `CLAUDE.md` 缺少关键信息项
   - 动作：对目标目录追加分页读取

---

## 功能逻辑详解

### 4.1 文档生成策略

#### 4.1.1 根级 `CLAUDE.md` 结构

```markdown
# 项目名称

## 项目愿景
[基于 project_summary 生成的高层描述]

## 架构总览
[整体架构描述]

## 模块结构图

```mermaid
graph TD
    A["(根) 项目名称"] --> B["packages"];
    B --> C["auth"];
    B --> D["ui-library"];
    A --> E["services"];
    E --> F["audit-log"];

    click C "./packages/auth/CLAUDE.md" "查看 auth 模块文档"
    click D "./packages/ui-library/CLAUDE.md" "查看 ui-library 模块文档"
    click F "./services/audit-log/CLAUDE.md" "查看 audit-log 模块文档"
```

## 模块索引

| 模块路径 | 职责 | 语言 | 入口文件 |
|---------|------|------|---------|
| packages/auth | 认证模块 | TypeScript | src/index.ts |
| packages/ui-library | UI 组件库 | TypeScript | src/index.ts |
| services/audit-log | 审计日志服务 | Go | cmd/main.go |

## 运行与开发
[开发环境设置、启动命令等]

## 测试策略
[测试框架、测试命令等]

## 编码规范
[代码风格、规范要求等]

## AI 使用指引
[如何在项目中使用 Claude Code]

## 变更记录 (Changelog)

### 2025-01-27 14:30:45
- 初始项目初始化
- 识别了 3 个模块
- 生成根级和模块级文档
```

**关键特性**:
- **Mermaid 结构图**: 自动生成可点击的模块结构图
- **变更记录**: 每次运行都会在顶部添加变更记录
- **模块索引表**: 清晰的模块概览表格

#### 4.1.2 模块级 `CLAUDE.md` 结构

```markdown
[根目录](../../CLAUDE.md) > [packages](../) > **auth**

# auth 模块

## 模块职责
[模块的核心职责和功能]

## 入口与启动
[入口文件路径和启动方式]

## 对外接口
[API 接口、导出函数等]

## 关键依赖与配置
[依赖项、配置文件等]

## 数据模型
[数据模型定义]

## 测试与质量
[测试文件位置、覆盖率等]

## 常见问题 (FAQ)
[常见问题和解答]

## 相关文件清单
[关键文件列表]

## 变更记录 (Changelog)

### 2025-01-27 14:30:45
- 初始模块文档生成
```

**关键特性**:
- **导航面包屑**: 顶部相对路径导航，方便跳转
- **详细内容**: 模块级别的详细信息
- **变更记录**: 独立的模块变更历史

### 4.2 忽略规则策略

```typescript
// 忽略规则获取优先级:
1. 读取项目根目录的 .gitignore
2. 如果不存在，使用默认规则:
   - node_modules/**
   - .git/**
   - .github/**
   - dist/**
   - build/**
   - .next/**
   - __pycache__/**
   - *.lock
   - *.log
   - *.bin
   - *.pdf, *.png, *.jpg, *.jpeg, *.gif
   - *.mp4, *.zip, *.tar, *.gz
3. 合并 .gitignore 和默认规则
```

### 4.3 模块识别规则

```typescript
// 模块识别标志:
- package.json (Node.js/TypeScript)
- pyproject.toml (Python)
- go.mod (Go)
- Cargo.toml (Rust)
- apps/_ (Monorepo 应用目录)
- packages/_ (Monorepo 包目录)
- services/_ (微服务目录)
- cmd/_ (Go 项目命令行目录)
```

### 4.4 增量更新机制

#### 4.4.1 `.claude/index.json` 结构

```json
{
  "timestamp": "2025-01-27T14:30:45+08:00",
  "root": {
    "claudeMdPath": "./CLAUDE.md",
    "lastUpdated": "2025-01-27T14:30:45+08:00"
  },
  "modules": [
    {
      "path": "packages/auth",
      "claudeMdPath": "./packages/auth/CLAUDE.md",
      "language": "TypeScript",
      "entryFiles": ["src/index.ts"],
      "testDirs": ["tests/"],
      "lastUpdated": "2025-01-27T14:30:45+08:00",
      "coverage": {
        "scannedFiles": 45,
        "estimatedTotalFiles": 120,
        "coveragePercent": 37.5
      },
      "gaps": [
        "缺少数据模型定义",
        "测试覆盖率不足"
      ]
    }
  ],
  "coverage": {
    "scannedFiles": 150,
    "estimatedTotalFiles": 500,
    "coveragePercent": 30
  },
  "ignored": {
    "node_modules": 5000,
    "dist": 200,
    ".git": 100
  },
  "truncated": false
}
```

#### 4.4.2 断点续扫逻辑

```typescript
// 重复运行时的处理流程:
1. 读取 .claude/index.json
2. 检查每个模块的 gaps 清单
3. 优先扫描缺失信息的模块
4. 更新已变更的模块（基于文件修改时间）
5. 跳过未变更的模块
6. 输出增量更新报告
```

### 4.5 覆盖率计算

```typescript
// 覆盖率计算公式:
coveragePercent = (scannedFiles / estimatedTotalFiles) * 100

// 估算总文件数:
estimatedTotalFiles = totalFiles - ignoredFiles

// 模块覆盖率:
moduleCoverage = (moduleScannedFiles / moduleEstimatedFiles) * 100
```

---

## 技术实现细节

### 5.1 工具权限

```yaml
# 命令定义中的权限配置:
allowed-tools: Read(**), Write(CLAUDE.md, **/CLAUDE.md)
```

**权限说明**:
- **Read(**)**: 可以读取所有文件（用于扫描）
- **Write(CLAUDE.md, **/CLAUDE.md)**: 只能写入 CLAUDE.md 文件（根级和模块级）

### 5.2 Agent 工具配置

#### init-architect Agent

```yaml
tools: Read, Write, Glob, Grep
color: orange
```

**工具用途**:
- **Read**: 读取文件内容
- **Write**: 写入文档文件
- **Glob**: 批量查找文件（用于阶段 A）
- **Grep**: 搜索代码模式（用于快速定位）

#### get-current-datetime Agent

```yaml
tools: Bash, Read, Write
color: cyan
```

**工具用途**:
- **Bash**: 执行 `date` 命令获取时间戳

### 5.3 文件读取策略

#### 批量读取（避免超限）

```typescript
// 阶段 A: 使用 Glob 分批获取文件清单
const batchSize = 100  // 每批最多 100 个文件

// 分批处理:
for (const pattern of filePatterns) {
  const files = await glob(pattern, { limit: batchSize })
  // 处理文件列表
}
```

#### 分页读取（大文件处理）

```typescript
// 阶段 B/C: 对大文件分页读取
const pageSize = 1000  // 每页最多 1000 行

// 读取文件片段:
const content = await readFile(filePath, {
  start: pageIndex * pageSize,
  end: (pageIndex + 1) * pageSize
})
```

### 5.4 Mermaid 图生成算法

```typescript
// 伪代码:
function generateMermaidDiagram(modules: Module[]): string {
  const diagram = new MermaidDiagram()
  
  // 添加根节点
  diagram.addNode('root', '项目名称')
  
  // 按路径层级分组模块
  const groupedModules = groupByPath(modules)
  
  // 递归构建树形结构
  for (const [path, module] of groupedModules) {
    const parentPath = getParentPath(path)
    diagram.addNode(path, module.name)
    diagram.addEdge(parentPath, path)
    diagram.addClickHandler(path, `./${path}/CLAUDE.md`)
  }
  
  return diagram.toMermaidCode()
}
```

### 5.5 面包屑生成算法

```typescript
// 伪代码:
function generateBreadcrumb(modulePath: string, rootPath: string): string {
  const segments = modulePath.split('/')
  const breadcrumbs = []
  
  // 添加根目录链接
  breadcrumbs.push(`[根目录](${getRelativePath(modulePath, rootPath)}/CLAUDE.md)`)
  
  // 添加中间路径
  for (let i = 0; i < segments.length - 1; i++) {
    const segmentPath = segments.slice(0, i + 1).join('/')
    const relativePath = getRelativePath(modulePath, segmentPath)
    breadcrumbs.push(`[${segments[i]}](${relativePath})`)
  }
  
  // 添加当前模块（加粗）
  breadcrumbs.push(`**${segments[segments.length - 1]}**`)
  
  return breadcrumbs.join(' > ')
}
```

---

## 使用示例

### 6.1 基础使用

```
/zcf:init-project ZCF - 一个零配置的 Claude Code 环境配置工具
```

**执行结果**:
- 生成根级 `CLAUDE.md`
- 识别并生成模块文档（如果有）
- 创建 `.claude/index.json`

### 6.2 增量更新

```
# 第一次运行
/zcf:init-project 项目初始化

# 项目新增了模块后，再次运行
/zcf:init-project 更新项目文档，新增了 auth 模块
```

**执行结果**:
- 读取已有的 `.claude/index.json`
- 只更新新增和变更的模块
- 跳过未变更的模块
- 在变更记录中记录更新内容

### 6.3 覆盖率报告示例

```
初始化结果摘要
================

✅ 根级 CLAUDE.md: 已创建
   - 项目愿景: ✓
   - 架构总览: ✓
   - Mermaid 结构图: ✓ (已生成)
   - 模块索引: ✓ (3 个模块)

✅ 模块级 CLAUDE.md: 已创建 3 个
   - packages/auth: ✓ (已添加导航面包屑)
   - packages/ui-library: ✓ (已添加导航面包屑)
   - services/audit-log: ✓ (已添加导航面包屑)

📊 覆盖率统计:
   - 已扫描文件: 150 / 估算总文件: 500
   - 覆盖率: 30%
   - 模块覆盖率: 75%

⚠️ 主要缺口:
   - packages/auth: 缺少数据模型定义
   - services/audit-log: 测试覆盖率不足

💡 建议下一步:
   - 优先补扫: packages/auth/src/models
   - 补充测试: services/audit-log/tests
```

---

## 总结

### 核心特性

1. **自适应扫描**: 三阶段扫描策略，根据项目规模自动调整深度
2. **增量更新**: 支持断点续扫，避免重复工作
3. **可视化**: Mermaid 结构图和导航面包屑提升可读性
4. **覆盖率跟踪**: 详细的覆盖率报告和缺口分析
5. **安全边界**: 只读写文档，不改源代码

### 适用场景

- ✅ 新项目初始化
- ✅ 已有项目文档化
- ✅ 大型 Monorepo 项目
- ✅ 多语言混合项目
- ✅ 项目结构变更后的文档更新

### 注意事项

- ⚠️ 只生成文档，不修改源代码
- ⚠️ 忽略规则基于 `.gitignore` 和默认规则
- ⚠️ 大文件只记录路径，不读取内容
- ⚠️ 达到工具或时间上限时会提前结束并输出部分结果

---

**文档结束**

