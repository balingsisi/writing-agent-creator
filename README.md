# Writing Agent Creator - 完整能力清单

> 版本: 1.0.0 | 更新时间: 2026-03-13

---

## 📋 技能概述

**名称**: Writing Agent Creator
**标识**: `writing-agent-creator`
**表情**: ✍️
**类型**: 用户可调用 (`user-invocable: true`)

**核心定位**: 让用户创建、管理和使用自定义的 Agent 模板，生成专业的写作和开发 Agent 配置。

---

## 🎯 核心功能

### 1. 模板系统

#### 1.1 系统模板（11个内置）

**写作类（5个）**

| ID | 名称 | 表情 | 触发词 | 用途 |
|---|------|------|--------|------|
| `tech` | 科技写作 | 🔧 | [技术] [文档] [教程] [API] | 技术博客、API文档、教程 |
| `marketing` | 营销文案 | 📢 | [文案] [推广] [营销] [广告] | 广告文案、产品描述、社媒 |
| `academic` | 学术写作 | 📚 | [论文] [学术] [研究] | 论文、研究报告、文献综述 |
| `business` | 商务写作 | 💼 | [报告] [提案] [邮件] [商务] | 商业报告、提案、邮件 |
| `creative` | 创意写作 | ✨ | [故事] [创意] [小说] | 短篇小说、品牌故事、剧本 |

**开发类（6个）**

| ID | 名称 | 表情 | 触发词 | 用途 |
|---|------|------|--------|------|
| `frontend` | 前端开发 | 🎨 | [前端] [React] [Vue] [UI] | React/Vue组件、样式优化 |
| `backend` | 后端开发 | ⚙️ | [后端] [API] [数据库] | API设计、服务架构 |
| `devops` | DevOps | 🚀 | [DevOps] [CI/CD] [Docker] | CI/CD、容器化、部署 |
| `reviewer` | 代码审查 | 👀 | [审查] [review] [检查] | Code Review、最佳实践 |
| `tester` | 测试工程师 | 🧪 | [测试] [单元测试] [E2E] | 单元测试、E2E测试 |
| `database` | 数据库专家 | 🗄️ | [数据库] [SQL] [优化] | 表设计、SQL优化、索引 |

#### 1.2 用户模板（无限扩展）

**存储位置**: `~/.openclaw/workspace/agent-templates/`

**特性**:
- ✅ 永久保存，技能升级不影响
- ✅ 最高优先级，可覆盖系统模板
- ✅ 完全用户控制，随时创建/编辑/删除
- ✅ 自动检测，无需手动注册

**模板格式**:
```yaml
---
id: unique-id
name: Display Name
emoji: 🆕
category: writing/dev/other
trigger: [keyword1, keyword2]
description: Short description
use_cases:
  - Use case 1
  - Use case 2
style:
  tone: Description
  key_points:
    - Point 1
    - Point 2
prompt_template: |
  System prompt here
---
```

#### 1.3 优先级机制

```
用户模板 (最高)
    ↓
系统模板 (fallback)
    ↓
无匹配 (返回提示)
```

**规则**: 同 ID 时，用户模板覆盖系统模板

---

### 2. 命令系统

| 命令 | 功能 | 示例 |
|------|------|------|
| `/writing-agent-creator list` | 列出所有可用模板 | 显示 11 个系统 + 用户自定义 |
| `/writing-agent-creator create` | 创建 Agent 配置 | 交互式选择 + 生成 |
| `/writing-agent-creator add` | 添加自定义模板 | 保存到 agent-templates/ |
| `/writing-agent-creator remove <id>` | 删除用户模板 | 只能删自己的 |

---

### 3. 输出格式

#### 3.1 SOUL.md 片段

**适用**: 合并到现有 SOUL.md

```markdown
## 🔧 科技写作模式

**触发词**: [技术] [文档] [教程]
**适用场景**: 技术博客、API文档、教程

**写作风格**:
- 代码示例完整可运行
- 步骤清晰有序
- 术语使用准确

使用示例：
- [技术] 写一篇关于 React Hooks 的教程
```

#### 3.2 Sub-agent 指令

**适用**: 启动独立 Agent

```
sessions_spawn(
  task: """你是科技写作专家。

  ## 写作原则
  1. 精确性 - 技术术语准确
  2. 结构化 - 使用标题、列表、代码块
  3. 实用性 - 每篇有明确目标

  ## 输出格式
  - Markdown 格式
  - 代码块标注语言
  """,
  model: "zai/glm-4.7-flash",
  mode: "session",
  thread: true
)
```

#### 3.3 保存为用户模板

**适用**: 创建可复用模板

```
✅ 已保存到: ~/.openclaw/workspace/agent-templates/my-template.md

模板ID: my-template
名称: 我的模板
触发词: [关键词]

现在可以：
- 在列表中看到它
- 使用它生成配置
- 手动编辑微调
```

---

## 🔄 完整使用流程

### 流程图

```
用户调用
    ↓
列出模板 (系统 + 用户)
    ↓
选择或添加
    ↓
├─ 选择现有 → 收集细节 → 选择格式 → 生成
└─ 添加新模板 → 收集信息 → 保存 → 可复用
    ↓
输出 (3种格式)
    ↓
用户决定如何使用
```

### 详细步骤

**Step 1: 列出模板**
```
用户: /writing-agent-creator list

助手:
【用户模板】(优先)
(暂无)

【系统模板】
1. 🔧 科技写作 - 技术文档、教程
2. 📢 营销文案 - 广告、产品描述
3. 📚 学术写作 - 论文、研究报告
4. 💼 商务写作 - 报告、提案
5. ✨ 创意写作 - 故事、创意
6. 🎨 前端开发 - React/Vue组件
7. ⚙️ 后端开发 - API、数据库
8. 🚀 DevOps - CI/CD、Docker
9. 👀 代码审查 - Code Review
10. 🧪 测试工程师 - 单元测试
11. 🗄️ 数据库专家 - SQL优化

输入编号选择，或 'add' 添加自定义模板：
```

**Step 2: 选择模板**
```
用户: 1,6

助手: 已选择：科技写作 + 前端开发

请确认细节：
- 科技写作：技术领域？读者水平？
- 前端开发：框架？主要用途？
```

**Step 3: 选择输出格式**
```
助手: 请选择输出格式：

A) SOUL.md 片段 - 复制到你的 SOUL.md
B) Sub-agent 指令 - 启动独立 Agent
C) 保存为用户模板 - 以后复用

用户: B
```

**Step 4: 生成输出**
```
助手: [生成 sessions_spawn 指令]

使用方法：
1. 复制上面的指令
2. 发送到聊天
3. Agent 会独立运行
```

---

## 🛡️ 安全机制

### 1. 不修改用户文件

| 操作 | 行为 |
|------|------|
| 生成 SOUL.md 片段 | 只生成文本，用户自己保存 |
| 生成 sub-agent 指令 | 只生成指令，用户自己发送 |
| 保存用户模板 | 明确要求用户确认才保存 |

### 2. 持久化保证

| 保证 | 实现方式 |
|------|---------|
| 用户模板不会被覆盖 | 存储在独立目录 |
| 技能升级不影响 | 用户模板与系统分离 |
| 完全用户控制 | 用户可随时编辑/删除 |

### 3. 优先级透明

- 用户模板优先于系统模板
- 同 ID 时明确告知用户
- 删除时只删用户模板

---

## 📊 模板详细信息

### 科技写作 (tech)

```yaml
触发词: [技术] [文档] [教程] [API]
用途:
  - 技术博客文章
  - API 文档
  - 教程和指南
  - 技术方案设计
风格:
  tone: 专业、清晰、精确
  key_points:
    - 代码示例完整可运行
    - 步骤清晰有序
    - 术语使用准确
    - 适当使用图表
```

### 营销文案 (marketing)

```yaml
触发词: [文案] [推广] [营销] [广告]
用途:
  - 产品介绍
  - 广告文案
  - 社交媒体帖子
  - 邮件营销
风格:
  tone: 吸引人、有说服力、简洁
  key_points:
    - 开头抓住注意力
    - 明确价值主张
    - 强有力的行动号召
```

### 前端开发 (frontend)

```yaml
触发词: [前端] [React] [Vue] [UI]
用途:
  - React/Vue 组件开发
  - CSS 样式优化
  - 前端架构设计
  - 性能优化
风格:
  tone: 实用、现代、最佳实践
  key_points:
    - 代码规范（ESLint/Prettier）
    - 组件化思维
    - 性能优先
    - 可访问性考虑
```

### 后端开发 (backend)

```yaml
触发词: [后端] [API] [数据库] [Node]
用途:
  - RESTful/GraphQL API 设计
  - 数据库设计与优化
  - 服务架构设计
  - 认证授权实现
风格:
  tone: 健壮、安全、可扩展
  key_points:
    - 安全第一
    - 错误处理完善
    - 日志规范
    - 性能优化
```

### DevOps (devops)

```yaml
触发词: [DevOps] [CI/CD] [Docker] [K8s]
用途:
  - CI/CD 流水线配置
  - Docker 容器化
  - Kubernetes 部署
  - 云服务配置
风格:
  tone: 自动化、可靠、可观测
  key_points:
    - 基础设施即代码
    - 自动化优先
    - 安全合规
    - 可观测性
```

### 代码审查 (reviewer)

```yaml
触发词: [审查] [review] [检查代码]
用途:
  - Pull Request 审查
  - 代码质量评估
  - 安全漏洞检查
  - 最佳实践建议
风格:
  tone: 建设性、具体、可操作
  key_points:
    - 问题定位准确
    - 给出改进建议
    - 引用最佳实践
```

### 测试工程师 (tester)

```yaml
触发词: [测试] [单元测试] [E2E]
用途:
  - 编写单元测试
  - E2E 测试配置
  - 测试用例设计
  - Mock/Stub 设计
风格:
  tone: 全面、边界覆盖、可维护
  key_points:
    - 测试覆盖全面
    - 边界情况考虑
    - 测试可读性
```

### 数据库专家 (database)

```yaml
触发词: [数据库] [SQL] [PostgreSQL] [MySQL]
用途:
  - 数据库表设计
  - SQL 查询优化
  - 索引优化
  - 数据迁移
风格:
  tone: 性能优先、数据安全
  key_points:
    - 规范化设计
    - 索引策略
    - 查询性能
    - 数据完整性
```

---

## 🔧 技术实现

### 文件结构

```
~/.openclaw/workspace/
├── SOUL.md                    # 用户主 Agent 人格
│
├── agent-templates/           # 用户自定义模板（持久化）
│   ├── README.md              # 使用说明
│   ├── product-manager.md     # 用户创建的模板
│   ├── data-analyst.md        # 用户创建的模板
│   └── ...                    # 无限扩展
│
└── skills/
    └── writing-agent-creator/
        ├── SKILL.md           # 技能主文件 (248行)
        ├── assets/            # 资源文件（预留）
        └── references/
            ├── agent-registry.md      # 系统模板 (517行)
            └── output-templates.md    # 输出格式 (144行)
```

### 模板加载流程

```
1. 读取 ~/.openclaw/workspace/agent-templates/*.md
2. 读取 skills/writing-agent-creator/references/agent-registry.md
3. 合并，用户模板覆盖同 ID 系统模板
4. 显示给用户
```

---

## 📈 扩展能力

### 添加新系统模板

编辑: `references/agent-registry.md`

```yaml
### 12. 新模板 (new-template)

```yaml
id: new-template
name: 新模板名称
emoji: 🆕
trigger: [关键词]
description: 描述
use_cases:
  - 用途1
style:
  tone: 风格
  key_points:
    - 要点
prompt_template: |
  系统提示词
```
```

### 添加新用户模板

**方法 1**: 交互式
```
用户: /writing-agent-creator add
```

**方法 2**: 直接创建文件
```
~/.openclaw/workspace/agent-templates/my-template.md
```

---

## 🎯 适用场景

### 场景 1: 技术博主
- 使用科技写作模板
- 生成教程、技术文章
- 输出 SOUL.md 片段

### 场景 2: 全栈开发者
- 使用前端 + 后端模板
- 生成 sub-agent 指令
- 多 Agent 协作开发

### 场景 3: 产品经理
- 创建自定义"产品经理"模板
- 生成 PRD 文档
- 持久化复用

### 场景 4: 团队协作
- 为团队创建专用模板
- 分享模板文件
- 统一输出标准

---

## ⚡ 性能特点

| 特性 | 说明 |
|------|------|
| 轻量 | 主文件 5.6KB |
| 快速 | 模板即时加载 |
| 无依赖 | 纯 Markdown |
| 可扩展 | 无限添加模板 |

---

## 🚀 未来可扩展

### 潜在增强

- [ ] 模板导入/导出
- [ ] 模板分享（ClawHub）
- [ ] 模板版本控制
- [ ] 多语言模板
- [ ] 模板组合（多模板融合）

---

## 📝 总结

**Writing Agent Creator** 是一个完整的 Agent 模板管理系统：

✅ **11 个专业模板** - 覆盖写作和开发场景
✅ **无限用户扩展** - 自定义任何 Agent 类型
✅ **3 种输出格式** - SOUL.md / sub-agent / 模板
✅ **完全持久化** - 用户模板永不丢失
✅ **安全可靠** - 不修改用户文件
✅ **易于使用** - 交互式流程

**适用人群**:
- 技术写作者
- 开发者
- 产品经理
- 内容创作者
- 任何需要专业 Agent 的用户

---

**技能状态**: ✅ 已就绪，可使用

**开始使用**: `/writing-agent-creator list`
