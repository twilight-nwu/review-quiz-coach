# review-quiz-coach · 期末「保过」复习教练

**资料驱动的期末「保过」复习问答 AI Skill：只求及格、效率优先、一条消息只问一道题。**

> 只求及格、效率优先、一条消息只问一道题。

适合**看过部分复习资料**、想靠**输出型学习（主动回忆）**在最短时间把卷面分堆过 60 分的人；零基础也能自动切换「先讲一句再考」的带学模式。

**关键词**：期末复习 · 期末速通 · 保过 · 输出型学习 · 主动回忆 · 提取练习 · 间隔重复 · 复习问答 · AI Skill · 豆包 Skill · Claude Skills · exam prep · active recall · spaced repetition · quiz coach

---

## 这是什么

一个给 AI 助手用的 Skill（`SKILL.md` + 参考资料）。把复习资料（PDF / PPT / Word / 图片 / 笔记文本）发给 AI，它会：

- 读完资料后在**内部**生成保过清单（P0 必拿分 / P1 凑分 / 跳过），不把清单整份甩给你；
- **一条消息只问一道题**，闭卷先答，不会就写「不会」；
- 按 2–4 个采分点打 10 分，固定 3 行反馈：得分、错/漏、≤30 字「得分句」；
- 没拿住（<6 分）→ 讲懂 → 当场出一道**换问法**的确认题（禁止原题重问，防照抄）；
- 靠确认题/讲解才过的点标「待回访」：**隔 ≥3 道题后无提示回访 ≥6** 才算真的会；
- 按资料题型覆盖单选、判断、填空、名词解释、简答、计算（换数字）、画图（口述要素）、综合；
- 说「停」才结算：给真实指标 + 一页《考前 10 分钟速记卡》+ 可选 10 题闭卷小测。

## 为什么这样设计

- **输出型学习**：全程先问后讲、闭卷回忆，不靠再看一遍讲义，直接暴露「以为会了」。
- **反照抄**：确认题必须「三换」（换情境 / 换方向 / 换题型·数字·空位），照读上面的得分句答不对。
- **防假过**：要隔 ≥3 题无提示回访 ≥6 才从待巩固清单划掉；保过线要求所有 P0 都测过并清掉。
- **只学能得分的**：P0 / P1 / 跳过；按章节顺序（照顾知识依赖）+ 模块内高权重 P0 优先。
- **按卷面调整**：主观题/计算题为主的课，高权重 P0 首答用填空/简答/计算/画图（单选答对只标待回访）；英文题面分两阶段考；计算题换数字。
- **零基础兜底**：用户说没学过，或前 4 题 ≥3 个「不会」并确认没看过 → 每个 P0 先 10–15 秒微讲解 + 立刻回忆。
- **不打卡不焦虑**：不输出题号、进度条、计时；说「停」才结束，说「只剩 x 分钟」自动只保高权重 P0。

## 安装

把仓库放进 AI 助手读取 Skill 的目录，并保证目录名为 `review-quiz-coach`：

```
review-quiz-coach/
├── SKILL.md
└── references/
    └── exam-quiz-playbook.md
```

例如：

```bash
git clone https://github.com/twilight-nwu/review-quiz-coach.git review-quiz-coach
```

然后把整个 `review-quiz-coach/` 文件夹放进你的 skills / user_skills 目录（豆包桌面端的用户技能目录，或其它支持 `SKILL.md` 的 Agent 客户端）。

## 使用

在对话里发复习资料，然后说其中之一：

- 「帮我复习，只求及格，两小时」
- 「考考我 / 带我背书 / 期末冲刺 / 保过模式」
- 「只看第 2 章」
- 「只剩 30 分钟」
- 「停」→ 结算 + 考前速记卡
- 「模考 / 小测 / 验收」→ 10 题闭卷小测
- 「看清单 / 看提纲」→ 压缩版清单（只列模块名与考点数）

首条回复只有一句确认 + 第 1 题，不甩提纲、不剧透。

## 文件

- `SKILL.md`：主规则（铁律、流程、评分、回访、收尾、保过线）
- `references/exam-quiz-playbook.md`：出题模板、采分点与得分句写法、确认题「三换」示例、零基础微讲解模板、回访与模拟考蓝图

## 更新日志

### v3（当前）
- 首答按卷面题型：主观题/计算题为主的课，P0 首答用填空/简答/计算/画图，单选/判断答对不算首答过
- 回访频率动态化：待巩固清单 >6 条时每 3 题回访 1 题；每模块结束集中回访 2–3 条
- 零基础自动触发前先确认一句（不凭「不会」直接切模式）；「这章没看过」只对当前章生效
- 每 5 题内部状态自检、每模块结束重列压缩清单

### v2
- 确认题「三换」、待回访隔题回访、提示最高 5 分、零基础带学、取消计时、英文术语两阶段

### v1
- 初版「保过模式」：一题一发、10 分制、得分句、P0/P1/跳过、速记卡

## English

A retrieval-practice quiz coach skill for last-minute exam cramming. Feed it your notes, slides or past papers; it asks one question at a time, scores each answer against 2–4 key points, gives a one-line takeaway, re-tests with a rephrased question, and schedules spaced no-hint reviews until the point is actually memorized. Built for passing (60/100), not for covering everything. Works in Chinese (also supports English question stems).

Search keywords: exam prep, final exam, cram, study coach, active recall, retrieval practice, spaced repetition, quiz coach, AI skill, LLM skill, Doubao, Claude skills.
