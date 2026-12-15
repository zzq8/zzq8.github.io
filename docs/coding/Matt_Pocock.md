本篇: 针对 agent 的实际使用指南

1 obsidian


## 文档思路

- [ ] 给一下日常 Daily 列表



自己的 ai agent 开发工作流 (待画图)

1. 先用 sublime 梳理清楚需求 (用 md 来分层级标题, 有序无序列表整理清楚 --> llm 这种偏结构化的预料更好符合它)
   /grill-me-html 处理



现在我用的 agents.md 提示词贴出来 (+skill, +mcp)

- openai 那个牛的
  - OpenAI创始成员Karpathy
- matt pocock 开发重度依赖, 和 superpowers 比更轻量
- 最后才是自己 vibe coding 中涉及到的牛皮藓难解决的点 + 项目的特定说明







---



TODO img 搞成一个简单的 shell



/context

![image-20261117101843462](https://image.233377.xyz/2026/image-20261117101843462.png)



检查 prompt

https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md

```
[$claude-api](/Users/dev/.codex/skills/claude-api/SKILL.md) 的 prompt-audit 对当前项目做一次只读审计。目标是当前 Codex 模型。检查对本项目生效的 AGENTS.md、相关 skills 及其引用文件，以及当前可见的 MCP 工具描述、参数说明和提示词模板。重点核对跨文件指令冲突、失效引用、技能调用与实际工具定义不一致。每项给出文件行号或工具名、证据和最小修改建议，并列出未能核实的范围。保留有业务依据的约束，先不改文件。
```







- https://x.com/yeemio/status/2129143657664266661
以前我可能用的是 matt & openai那位的组合, 现在.. 土豆姐好像思路还不错 (刚好取代我之前想抽出来的 cc 的 docter)

openai+自己的规则



## Inbox

1. 自己越来越不会写代码了
2. AI 写的代码有些啰嗦，有很多不太优雅
3. **对项目的把控很低，害怕代码有问题**

1 和 2 不算问题，3 确实是个问题-。-
我让 AI 写的代码我都会看一遍，然后如果其中有些看起来不符合我的习惯，或者有问题，就让 AI 再调整下，这样提交进去的时候至少我也大致有数，不然时间久了根本不知道仓库现状了，就失控了





q: 请问大佬们使用大模型开发应用程序最佳实践是怎么？

a: 许愿开发，人肉检测，不行再来一把！



把图片那个话带过来



bestPractice

1. 要告诉AICoding你要做什么，而不是教他怎么做，要相信AI。
2. 问题要能说清楚:讲清楚最后的目标，讲清楚明确的约束
- 从0到1的项目: 最好先生成设计文档，进行沟通确认后再去生成代码，前端界面相关的可以直接给最终的图片
- 从1到N的项目:比如采用xx技术方案，重点考虑什么，参考哪个类来实现
3. 同时打开多个Client，并行开发，进一步放大研发效率



# Matt Pocock

> [Claude Code 强模型去掉 80%系统提示词？新增/doctor 检测优化命令](https://www.bilibili.com/video/BV1JJ3k6SEWF?t=555.1)



<img src="https://image.233377.xyz/2026/image-20261015145504100.png" alt="image-20261015145504100" style="zoom: 33%;" />

## skill & plugin

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter (name, description required)
│   └── Markdown instructions
└── Bundled Resources (optional)
    ├── scripts/    - Executable code for deterministic/repetitive tasks
    ├── references/ - Docs loaded into context as needed
    └── assets/     - Files used in output (templates, icons, fonts)
```

#### 渐进式披露

技能使用一种三层次的加载系统：

1. 元数据（名称+描述）——始终要与上下文一起考虑（约 100 个字）
2. SKILL.md 文档结构 – 在相关上下文中触发技能时（理想情况下不超过 500 行）
3. 按需使用的捆绑资源（无限量，脚本可以在不加载的情况下执行）

这些词汇计数都是近似数值，如果需要的话，您可以随意调整长度。



[matt pocock常用 skill 结合](https://yudesk.dev/docs/notes/matt-pocock-skills/overview#%E7%9C%9F%E6%AD%A3%E6%AF%8F%E5%A4%A9%E7%94%A8%E7%9A%84-5-%E4%B8%AA-skill)

> https://github.com/mattpocock/skills
>
> * claude plugin install mattpocock-skills@claude-plugins-official
> * codex plugin marketplace add mattpocock/skills
>   codex plugin add mattpocock-skills@mattpocock

必须人手动调用。它不会像 Superpowers 那样自动跑完

`/setup-matt-pocock-skills`。初始化仓库，票落在 `.scratch/<功能>/`。



之前的流程

```mermaid
flowchart LR
	/grill-me-html --> /to-spec --> /to-tickets --> /implement
```

* implement-spec 直接把整组 tickets 实现, 不需要 implement xxTicket n 次



现在的流程

```mermaid
flowchart LR
	/grill-me-html --> /to-spec --> /to-tickets --> /implement-spec\n并行执行每个ticket/spec --> /retro\n复盘
	/grill-me-html -->|不需要跨 session 执行| /implement-spec --> /retro\n复盘
```

如果不是做需求, 而是排查 bug, 就用下面的这个技能: diagnosing-bugs



1. `/grill-with-docs`。对齐需求，留下术语和零散共识【解决需求对其】
   * 我一般用那个 blog 自己搞的 [grill-me-html](https://yudesk.dev/blog/grill-me-html) 比较多
   * 最大的实际差异是「**急不急**」。Plan mode 急着开干，grill-me 不急——它把「想清楚」当作主任务而不是序章。

<img src="https://image.233377.xyz/2026/image-20261215100321014.png" alt="image-20261215100321014" style="zoom:33%;" />


1. 直接当前 session 实现

   1. `/implement`

2. 想跨 session / 单独实现

   1. `/to-spec`。把共识收成一份设计文档。他特意说这两步不是一回事：前者散，后者才是 spec。

   2. `/to-tickets`。拆成能单独做完、带阻塞关系的垂直切片。

   3. 新开一个会话，`/implement 01-pay-gift-overview-query`。票在文件里，不用把上一窗口的对话喂过去。

   * `/implement` 一次做完五件事：读票、在约定好的 seam 上驱动 `/tdd`、中途类型检查和单测、结束时跑全量测试、再 `/code-review` 并提交到当前分支。它不重新讨论方案。
     * `/tdd`【用红绿重构强迫 AI 走小步】
       - 为什么需要 TDD (防作弊机制, 失败模式：「AI 做对了东西，但跑不起来」)
         - 写程序需要 垂直开发 (vertical), 而不是纵向一股脑写. vertical 的好处是写一个小点就可以立马验证一个小点
         - AI 是个作弊仔 (先写好程序再写测试的话【讨好你，基于自己写的错误的程序写错误测试】)
     * `/code-review`。规范一条、是否按设计做一条，并行看。`/implement` 会自己叫它。【所以我一般用它的时候会额外说明: 注意不要 commit】





* /pr
* /retro



* **diagnosing-bugs**
  * 发现 bug 后用这个 (这个调研 bug 好使)
* research
  * 调研接口/功能的时候



`/improve-codebase-architecture`

* 提升架构, 选中一项就变成一个想法，从 grill 进入





* https://github.com/alibaba/open-code-review
  * npx skills add alibaba/open-code-review --skill open-code-review-delegate -a codex -g



* in-your-own-words
  * 土豆姐说的, 一行提示词, 她爱用
  * Restate in your own words what you think the user's goals are and what problem they're trying to solve.



✨ **doctor**: 检查 system_prompt, skill 这些提示词有没有冲突

handoff

to-questionnaire

ego-browser





### ✨playwright 浏览器自动化方案 - ego lite

[跟大家分享一下我构建Agent端到端测试的一套方案：](https://x.com/huangtongxueh/status/2109687887264681986) 

**pi + DeepSeek Flash + ego lite** 主要用来完成日常开发的自动化测试

ego lite：负责实际操作浏览器，包括页面交互、状态读取和结果验证，开源，可以丝滑导入你的chrome配置 



亮点

* 号称比 playwright 快 2.5 倍, 专门针对 agent 做的
* 直接无感同步 chrome 一切东西
* workspace 概念, 理论上内存足够的话可并行处理一堆任务

## 提效

```
git worktree list
git worktree add -b zzq/feat/20261030_334 ../zanmall-b2c-j-backup master
```



## MCP

- ~~【datagrip】: 这个设置里就自带配置~~

- **[mcp-toolbox](https://github.com/googleapis/mcp-toolbox)**: MCP Toolbox for Databases
  - 连接 mysql

  - redis

- 【postman】claude mcp add --transport http --scope user postman https://mcp.postman.com/mcp
- 【codegraph】https://github.com/colbymchenry/codegraph
  - npx @colbymchenry/codegraph
  - cd your-project
    codegraph init



Long-term memory

q: 比对一下这个 skill, 能共生吗

a: Codex 原生记忆让你少重复交代个人习惯，ai-memory 让下一个聊天或另一个 Agent 能接着干，`write-notes-like-deepseek` 则把重要技术决定留在项目里。

- 【ai-memory】https://github.com/akitaonrails/ai-memory
- https://github.com/czm15053/write-notes-like-deepseek

## plugin

https://github.com/jarrodwatts/claude-hud

```
/plugin marketplace add jarrodwatts/claude-hud
/plugin install claude-hud
/reload-plugins
/claude-hud:setup
```

claude-hud 用紧凑布局，
display 中开启 showTools、showMcp、showSkills、showEffortLevel
将完整配置写入 ~/.claude/plugins/claude-hud/config.json

## Technical

`/goal` 模式, 循环拆 turn 执行, 可能一个任务执行 1 天多, 执行完一个 turn 后验证再执行 ...

* 适合可验证的长任务
* 听下来那不就是一个react模式吗



## Agent 对比

CC

- 用的最顺手的一个 CLI

codex

- matt 的技能它比其他的 agent 调用的更勤快 (它主动调用技能更多)

cursor
