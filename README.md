# 一人公司 · AI Office

**一个老板 + 一个 AI 总管 + 六个 AI 员工 = 一支做方案的团队。老板只拍板两次。**

**One boss + one AI manager + six AI staff = a proposal team. The boss only makes two decisions.**

## 这是什么 / What is this

做方案最耗人的不是写，是查资料、改来改去、最后发现方向错了。一人公司把方案拆给六个 AI 员工并行干，总管拆任务、排并行、合稿，用盲审、红队、检查单三道关拦住错误，老板只在定方向和定稿时拍板。

Writing a proposal is not the hard part. Research, rework, and discovering the direction was wrong at the end — that is. AI Office splits proposal work across six AI staff working in parallel, coordinated by an AI manager, with three quality gates: blind review, red team, and a checklist. The boss only decides twice: direction and final sign-off.

## 团队构成 / The team

一共八个位置：老板是真人，总管和六个员工都是 AI。

Eight seats in total: the boss is human; the manager and six staff are AI.

| 位置 Seat | 谁 Who | 干什么 Role |
|---|---|---|
| 老板 Boss | 真人 Human | 只拍板两次：定方向、定稿 / Two decisions only: direction, sign-off |
| 总管 Manager | AI 主智能体 Main agent | 拆任务、排并行、合稿，不替老板拍板 / Breaks down work, schedules, merges drafts |
| 行政文员 Admin | AI 子智能体 Subagent | 按资料清单挖资料 / Research |
| 企划经理 Planner | AI 子智能体 Subagent | 大纲＋全文 / Outline and full draft |
| 市场专员 Marketer | AI 子智能体 Subagent | 两道盲审 / Blind review, twice |
| 执行专员 Executor | AI 子智能体 Subagent | 执行表＋红队 / Execution plan and red team |
| 设计专员 Designer | AI 子智能体 Subagent | 视觉 / Visuals |
| 媒体专员 Media | AI 子智能体 Subagent | 新媒体与内容日历 / Social content calendar |

## 六个员工是怎么来的 / Where the six staff come from

不是拍脑袋编的，是照真实公司的分工拆的。一个人做市场方案，实际干的是六个人的活：查资料、写方案、审方案、盯执行、做视觉、管内容。以前这六件事全压在一个人脑子里，来回切换、自己审自己，方向错了都不知道。

They mirror real company roles. One person doing marketing proposals actually does six jobs: research, writing, reviewing, execution, visuals, and content. Cramming all six into one head means reviewing your own work — and missing your own mistakes.

拆开之后：审方案的不看写方案的思路，盲审才审得出真问题；盯执行的专门唱反调，红队才找得到砸点；总管不干具体活，避免既当运动员又当裁判。角色名只用四字职位，不取花名，按需启用，不一起开工。

Split apart, the reviewer never sees the writer's reasoning, so blind review catches real problems. The executor plays red team and finds the failure points first. The manager does no production work, so nobody is both player and referee.

## 三道关 / Three quality gates

- **盲审 Blind review**：审的人不看写的人的思路，只看稿子本身，改法必须带坐标 / Reviewer sees only the draft; fixes must cite exact locations
- **红队 Red team**：合稿前先想怎么搞砸（下雨、缺人、预算砍半），预案先补好 / Try to break the plan first, then patch it
- **检查单 Checklist**：按行业自定的硬检查，每条通过必须贴终稿原文证据，只写「通过」不收 / Every check must quote evidence from the final draft

## 怎么用 / How to use

这是一个 AI 智能体技能（Skill），把 `SKILL.md` 放进你的智能体技能目录，对它说：

This is an AI agent skill. Put `SKILL.md` in your agent's skills directory and say:

> 用一人公司流程，帮我做一份新店开业活动方案
>
> Use the AI Office workflow to draft a store-opening campaign proposal.

它会先问你 3 个选择题定方向，然后六个员工并行开工。

It asks three multiple-choice questions to set direction, then the six staff start in parallel.

## 六个员工怎么创建 / How the six staff are created

不用写代码，也不是六个账号。总管是你的主智能体，六个员工是总管按需派出的子智能体，派活时给角色说明、交接包和交付格式。盲审靠隔离：审的人只拿到稿子、拿不到写稿思路。平台不支持子智能体就用分开的对话代替。

No code, no extra accounts. The manager is your main agent; the six staff are subagents it spawns on demand, each given a role brief, a handoff packet, and a delivery format. Blind review works by isolation: the reviewer gets the draft, never the reasoning. If your platform has no subagents, use separate conversations instead.

## 适合谁 / Who it is for

- 一个人干市场、策划、运营活的人 / Solo marketers, planners, and operators
- 用 AI 写方案但总被「方向错、数据编、执行落不了地」坑的人 / Anyone burned by AI proposals with wrong direction, invented numbers, or unexecutable plans
- 想把 AI 从聊天工具变成团队的人 / Anyone who wants AI to be a team, not a chatbot

## 作者 / Author

Edward Zedd · 择德（[@88zed](https://github.com/88zed)），市场经理，正在把 AI 工作流用到真实工作里。

Edward Zedd, a marketing manager putting AI workflows into real work.

MIT License
