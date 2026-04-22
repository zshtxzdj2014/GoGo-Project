# 走你，项目！ / GoGo Project

一个面向非技术用户的 **可移植 Agent Skill / 规则包**，兼容 CC Switch，也提供 Codex、Claude Code、Gemini CLI、Kiro、Windsurf、Cursor、OpenCode、Trae 的适配文件。  
用户只需要用一句大白话描述想做什么项目，它就会把模糊想法整理成 **可开发的项目方案**。

例如：

> 我要做一个宠物医院管理系统，给前台和医生用，可以管理预约、病历、收费和宠物档案。

它会继续补全需求，并输出适合开发的项目结构建议，包括：

- 项目定位
- 核心模块
- 页面 / 路由建议
- 后端服务建议
- 数据模型建议
- 角色权限建议
- 开发顺序建议

---

## 特点

- **面向小白**：不会写需求、不会技术术语也能用
- **一句话启动**：用户先说想法，Skill 再自动补问
- **通俗引导**：不会上来就让用户选框架、数据库、接口风格
- **分阶段输出**：先给基础方案，再按需要继续细化
- **结构化结果**：既适合普通人确认，也适合开发者接手
- **支持输出方式选择**：同样一个需求，可以按不同用途输出不同风格的结果
- **支持语言本土化**：可自动跟随用户语言，也可指定中文、英文、双语或本地词保留输出

---

## 输出方式

用户可以直接告诉 Skill 想要哪种结果：

### 1. 直接可用版
适合：
- 直接复制使用
- 直接提交
- 直接上传 GitHub
- 直接发给别人

特点：
- 只给最终内容
- 不夹带建议性内容
- 不附带作者说明
- 不附带命名建议、License 建议、如何自定义这类过程性内容

### 2. 讨论整理版
适合：
- 还在思考怎么做
- 想先看建议
- 想边讨论边修改

特点：
- 在结果基础上保留适量建议
- 可以指出还需要补充什么
- 可以提示下一步还能怎么细化

### 3. 详细规划版
适合：
- 想做更完整的产品规划
- 想继续拆页面、数据、接口、开发顺序
- 想给团队或开发继续接手

特点：
- 输出更完整
- 结构更细
- 适合继续进入开发阶段

如果用户没有特别说明，默认输出 **直接可用版**。

---

## 语言与本土化输出

用户也可以直接告诉 Skill 希望用什么语言输出：

- 用中文输出
- 用英文输出
- 给我中英双语版
- 给我适合海外团队看的版本
- 保留中文业务词，其他用英文

默认规则：

- 用户用什么语言说，默认就跟随什么语言输出
- 如果用户明确指定输出语言，优先按用户要求输出
- 如果用户要求双语版，则输出中英双语
- 如果用户要求面向海外团队，Skill 会优先采用更自然的国际化表达，而不是机械直译
- 如果某些本地业务词不适合硬翻，Skill 可以保留原词并加解释

更完整的语言跟随和本土化规则见：
- `LANGUAGE.md`

---

## 使用方式

### 1. 导入到 CC Switch
将本仓库作为 Skill 导入到 CC Switch Skills 管理器中。

核心文件包括：

- `SKILL.md`
- `LANGUAGE.md`
- `examples.md`
- `reference.md`
- `agents/openai.yaml`
- `templates/*.md`

---

### 2. 直接开始对话
导入后，用户只需要像聊天一样输入项目想法，例如：

```text
我要做一个宠物医院管理系统，给前台和医生用，可以管理预约、病历、收费和宠物档案。
```

如果信息还不够完整，Skill 会自动追问，例如：

- 这个项目主要给谁用？
- 你最想要的 3 个功能是什么？
- 这是只做后台，还是也要给用户自己使用？
- 要不要登录、支付、上传文件、消息提醒、统计报表？

---

### 3. 选择输出方式和语言
用户也可以补一句输出偏好，例如：

```text
给我直接可用版
```

```text
先给我讨论整理版
```

```text
给我详细规划版
```

```text
用英文输出
```

```text
给我中英双语版
```

```text
保留中文业务词，其他用英文
```

如果不说，默认按：
- 输出方式：**直接可用版**
- 输出语言：**跟随用户当前语言**

---

### 4. 输出基础项目方案
用户确认后，Skill 会先输出：

- 项目理解
- 推荐范围
- 项目骨架
- 核心模块
- 页面概览
- 数据概览
- 开发顺序
- 下一步推荐（仅在非“直接可用版”或用户允许时明显展开）

---

### 5. 按需继续细化
然后用户可以继续说：

- 继续做需求文档版
- 继续做页面版
- 继续做数据版
- 继续做开发版
- 继续做接口版
- 继续做测试版
- 继续做上线版

Skill 再按对应方向继续展开。

---

## 示例

### 示例 1：基础使用
**输入：**

```text
我要做一个宠物医院管理系统，给前台和医生用，可以管理预约、病历、收费和宠物档案。
```

**输出方向：**
- 判断为后台管理系统
- 自动补齐登录、权限、仪表盘、CRUD、报表
- 生成预约管理、病历管理、收费管理、宠物档案等模块建议

### 示例 2：指定成品输出
**输入：**

```text
给我一个可直接上传 GitHub 的 README，用直接可用版。
```

**输出方向：**
- 只给最终 README 内容
- 不夹带建议性内容
- 不附带命名说明、License 建议、如何自定义等过程性文字

### 示例 3：先讨论再决定
**输入：**

```text
我想做一个课程网站，先给我讨论整理版。
```

**输出方向：**
- 输出项目方案
- 可以附带建议
- 可以指出还能继续细化哪些部分

### 示例 4：英文输出
**输入：**

```text
我要做一个报销审批系统，用英文输出给海外开发团队看。
```

**输出方向：**
- 用英文输出
- 采用更自然的国际化表达
- 避免机械直译

### 示例 5：双语输出
**输入：**

```text
给我中英双语版，方便我和海外开发一起看。
```

**输出方向：**
- 输出中英双语
- 保持术语一致
- 便于跨语言协作

---

## 仓库结构

```text
gogo-project/
│  README.md
│  README_en.md
│  LANGUAGE.md
│  examples.md
│  reference.md
│  SKILL.md
│
├─agents
│      openai.yaml
│
└─templates
        approval-flow.md
        api-outline.md
        backend-service.md
        data-design.md
        data-pipeline.md
        data-quality-checklist.md
        data-task.md
        evidence-gap.md
        feature-flag-checklist.md
        frontend-project.md
        implementation-plan.md
        incident-analysis.md
        incident-timeline.md
        internal-tool-blueprint.md
        internal-tool.md
        launch-plan.md
        metric-dictionary.md
        ownership-routing.md
        page-list.md
        permission-matrix.md
        priority-rules.md
        product-requirements.md
        project-bootstrap.md
        regression-test.md
        release-plan.md
        report-schema.md
        review-findings.md
        risk-categories.md
        rollback-observability.md
        rollout-plan.md
        route-plan.md
        smoke-test.md
        test-matrix.md
        test-plan.md
        triage-board.md
```

---

## 多工具兼容

这个仓库现在同时包含几种落地方式：

- **标准 Agent Skill**：根目录 `SKILL.md`
- **Codex**：`.agents/skills/gogo-project/`
- **Claude Code**：`.claude/skills/gogo-project/`，并提供根目录 `CLAUDE.md`
- **Gemini CLI**：`.gemini/skills/gogo-project/`，并提供根目录 `GEMINI.md`
- **Kiro**：`.kiro/skills/gogo-project/`，并额外提供 `.kiro/steering/gogo-project.md`
- **Windsurf**：`.windsurf/skills/gogo-project/`
- **Cursor**：`.cursor/rules/gogo-project.mdc`，并提供根目录 `AGENTS.md`
- **OpenCode**：`.opencode/skills/gogo-project/`
- **Trae**：`.trae/project_rules.md` 与 `.trae/rules/project_rules.md`

如果你要把它放进某个现有项目，直接把对应目录复制进去即可；如果你要把它作为独立 skill 仓库分发，优先使用根目录的 `SKILL.md`。

下方的仓库结构示意主要展示核心 Skill 文件；兼容目录会一并生成在仓库里。

## 按工具安装

这份仓库现在可以按两种思路安装：

- **全局版**：装一次，多个项目都能复用，更适合你自己长期用
- **项目版**：放进某一个项目里，方便跟仓库一起提交、一起分享给团队

大多数工具都同时支持这两种方式，但具体路径不完全一样。
有些工具走 `~/.xxx/skills/` 这种目录，有些工具走软件自己的全局设置。
下面按工具分别写最稳妥的放法。

### 1. CC Switch
适合想直接把整个 Skill 导入到 CC Switch 的情况。

这类用法更接近“整包导入”，不是典型的“全局版 / 项目版”二选一。

做法：
- 把整个仓库或解压后的 `gogo-project/` 文件夹导入到 CC Switch Skills 管理器。
- 让 CC Switch 读取根目录里的 `SKILL.md`、`LANGUAGE.md`、`examples.md`、`reference.md`、`agents/openai.yaml` 和 `templates/`。

### 2. Codex
适合想在 Codex 里用 Skills 的情况。

全局版：
- 把这份仓库作为一个完整 skill 放到 `~/.codex/skills/gogo-project/`。
- 放好后，`gogo-project/` 这个目录里面应该直接能看到 `SKILL.md`、`LANGUAGE.md`、`examples.md`、`reference.md`、`agents/` 和 `templates/`。
- 这种装法适合你想让 Codex 在多个项目里都能直接发现这套 skill。

项目版：
- 把这个仓库里的 `.agents/skills/gogo-project/` 复制到你项目的 `.agents/skills/` 下面。
- 如果你也想带上共享项目说明，再把根目录的 `AGENTS.md` 一起复制过去。

全局版示例：

```text
~/.codex/
└─skills/
   └─gogo-project/
      ├─SKILL.md
      ├─LANGUAGE.md
      ├─examples.md
      ├─reference.md
      ├─agents/
      └─templates/
```

项目版示例：

```text
your-project/
├─.agents/
│  └─skills/
│      └─gogo-project/
└─AGENTS.md
```

### 3. Claude Code
适合想在 Claude Code 里用 Skills 和记忆文件的情况。

全局版：
- 把 `.claude/skills/gogo-project/` 复制到 `~/.claude/skills/`。
- 如果你还想加全局常驻说明，可以自己维护 `~/.claude/CLAUDE.md`。
- 仓库根目录这份 `CLAUDE.md` 更适合放在具体项目里，不建议原样直接当全局文件用。

项目版：
- 把 `.claude/skills/gogo-project/` 复制到你项目的 `.claude/skills/`。
- 再把根目录的 `CLAUDE.md` 复制到项目根目录，这样 Claude Code 更容易读到共享说明。

全局版示例：

```text
~/.claude/
└─skills/
   └─gogo-project/
```

项目版示例：

```text
your-project/
├─.claude/
│  └─skills/
│      └─gogo-project/
└─CLAUDE.md
```

### 4. Gemini CLI
适合想在 Gemini CLI 里同时用按需 Skill 和上下文文件的情况。

全局版：
- 把 `.gemini/skills/gogo-project/` 复制到 `~/.gemini/skills/`。
- Gemini CLI 也兼容 `~/.agents/skills/gogo-project/` 这条别名路径，所以你想走通用 Agent Skills 目录也可以。
- 如果你还想加全局常驻上下文，可以自己维护 `~/.gemini/GEMINI.md`。

项目版：
- 把 `.gemini/skills/gogo-project/` 复制到你项目的 `.gemini/skills/`。
- 如果你想让 Gemini CLI 在这个项目里默认就知道这套规则，再把根目录的 `GEMINI.md` 一起复制到项目根目录。
- 简单理解：
  - `SKILL.md` 适合按需触发
  - `GEMINI.md` 适合默认常驻上下文

全局版示例：

```text
~/.gemini/
├─skills/
│  └─gogo-project/
└─GEMINI.md
```

项目版示例：

```text
your-project/
├─.gemini/
│  └─skills/
│      └─gogo-project/
└─GEMINI.md
```

### 5. Cursor
适合想用 Cursor Rules 的情况。

全局版：
- Cursor 的全局规则不是放在某个 `skills/` 文件夹里，而是在软件里通过 `Cursor Settings > Rules` 配置 **User Rules**。
- 如果你想全局复用这套思路，更适合把核心说明整理后贴进 User Rules。
- 需要注意：Cursor 的 User Rules 是纯文本，不是 `.mdc` 文件。

项目版：
- 把 `.cursor/rules/gogo-project.mdc` 复制到你项目的 `.cursor/rules/`。
- 如果你也希望项目里保留一份通用说明，可以再把 `AGENTS.md` 一起复制过去。

全局版入口：
- `Cursor Settings > Rules` 里的 `User Rules`

项目版示例：

```text
your-project/
├─.cursor/
│  └─rules/
│      └─gogo-project.mdc
└─AGENTS.md
```

### 6. Kiro
适合想同时用 Kiro Skills 和 Steering 的情况。

全局版：
- 把 `.kiro/skills/gogo-project/` 复制到 `~/.kiro/skills/`。
- 再把 `.kiro/steering/gogo-project.md` 复制到 `~/.kiro/steering/`。

项目版：
- 把 `.kiro/skills/gogo-project/` 复制到你项目的 `.kiro/skills/`。
- 建议再把 `.kiro/steering/gogo-project.md` 一起复制到你项目的 `.kiro/steering/`。

全局版示例：

```text
~/.kiro/
├─skills/
│  └─gogo-project/
└─steering/
   └─gogo-project.md
```

项目版示例：

```text
your-project/
└─.kiro/
   ├─skills/
   │  └─gogo-project/
   └─steering/
      └─gogo-project.md
```

### 7. Windsurf
适合想把它作为 Windsurf Skill 使用的情况。

全局版：
- 把 `.windsurf/skills/gogo-project/` 复制到 `~/.codeium/windsurf/skills/`。
- 这种装法适合你自己在多个 workspace 里复用。

项目版：
- 把 `.windsurf/skills/gogo-project/` 复制到你项目的 `.windsurf/skills/`。
- 如果你项目里也想保留一份共享说明，可以再复制 `AGENTS.md`。

全局版示例：

```text
~/.codeium/
└─windsurf/
   └─skills/
      └─gogo-project/
```

项目版示例：

```text
your-project/
├─.windsurf/
│  └─skills/
│      └─gogo-project/
└─AGENTS.md
```

### 8. OpenCode
适合想把它作为 OpenCode 原生 Skill 使用的情况。

全局版：
- 把 `.opencode/skills/gogo-project/` 复制到 `~/.config/opencode/skills/`。
- OpenCode 也兼容读取 `~/.agents/skills/` 和 `~/.claude/skills/`，所以如果你已经装过通用 Agent Skills 目录，也可以继续复用。

项目版：
- 把 `.opencode/skills/gogo-project/` 复制到你项目的 `.opencode/skills/`。
- OpenCode 官方文档也说明它兼容读取 `.agents/skills/` 和 `.claude/skills/`，所以如果你已经装过 Codex 或 Claude Code 版本，很多情况下也能继续复用。
- 但如果你就是专门给 OpenCode 装，最直接的做法还是用 `.opencode/skills/` 这条路径。

全局版示例：

```text
~/.config/
└─opencode/
   └─skills/
      └─gogo-project/
```

项目版示例：

```text
your-project/
└─.opencode/
   └─skills/
      └─gogo-project/
```

### 9. Trae
适合想给 Trae 配项目规则的情况。

目前更稳妥的写法，是按**项目版**来装。
这次整理时没有找到一个足够明确、足够稳定的官方全局 skills / rules 目录，所以下面先按项目级路径说明，避免误导。

项目版：
- 优先把 `.trae/project_rules.md` 复制到你项目的 `.trae/` 目录。
- 如果你当前用的 Trae 版本更偏向 `.trae/rules/project_rules.md` 这条路径，就复制仓库里已经提供好的 `.trae/rules/project_rules.md`。
- 如果你不确定自己的版本用哪种路径，最省事的办法是两个都放。

项目版示例：

```text
your-project/
└─.trae/
   ├─project_rules.md
   └─rules/
      └─project_rules.md
```

### 不想折腾时怎么选
可以直接按下面这个思路记：

- 想自己装一次，多个项目都能用：优先看 `Codex`、`Claude Code`、`Gemini CLI`、`Kiro`、`Windsurf`、`OpenCode` 的**全局版**
- 想跟着某个项目一起交给别人：优先看各工具的**项目版**
- `Cursor`：全局版走软件里的 `User Rules`，项目版走 `.cursor/rules/`
- `Trae`：目前优先用项目版

## 默认技术建议

当用户没有明确指定技术栈时，Skill 默认按中小型 Web 项目建议：

- **前端**：Next.js + TypeScript + Tailwind + shadcn/ui
- **后端**：Node.js / Next.js API
- **数据库**：PostgreSQL
- **数据访问**：Prisma
- **鉴权**：登录 + 角色权限
- **部署**：支持 Docker
