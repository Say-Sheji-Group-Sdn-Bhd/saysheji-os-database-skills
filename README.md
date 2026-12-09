# Lark Base 设计和 Dashboard · Lark Base Design and Dashboard
**还没有资料，帮你设计一个合身的 Lark Base；已经有资料，帮你看懂它，做成一页回答钱的问题的 dashboard。**
**No data yet: it designs a Lark Base that fits your business. Data already there: it reads it and turns it into one page that answers your money question.**

> Saysheji Saysheji OS · saysheji-os-database-skills

## 中文
### 它帮你做什么
一次安装，两个 skill：
- **设计 Base**（`saysheji-os-base-schema-design`）：一问一答访谈你，找出你生意每天重复的那个工作单位，定好每一类记录在哪里诞生、往哪个方向流，最后交给你一份 Base 蓝图、验收测试，和一张新 session 照着就能搭的 Plan Sheet。
- **资料变 dashboard**（`saysheji-os-database-to-dashboard`）：读你现有的 Airtable、Notion、Google Sheets、Lark Base、Excel 或 CSV，交给你三样东西：白话说明你的资料到底记了什么、一份资料问题清单、一页按「风险金额」排序的 dashboard。
- 会计软件、CRM、HR 和你自己的表格拼在一起时，每一类记录只有一个家，谁管哪一份写得清清楚楚。

### 适合谁 / 不适合谁
- 适合：有资料却没有系统帮你回答问题的老板；想把公司资料搬进 Lark Base 的人；手上有多年没人信得过的试算表的人。
- 不适合：要一个会自动更新的即时 dashboard 的人（这里每一页都是某一次导出的快照）。

### 装之前要有
- Claude Code 就够了，vault 不是必需。
- 用设计出来的 Plan Sheet 真正搭 Base 时，要另外装好 Lark 的 skill（lark-cli），在新的 session 里搭。
- 做 dashboard 时，要能让它读到你的资料：给链接，或按它教的方法导出档案。

### 怎么装
最简单：打开 Boss PA 训练网站 bosspa.saysheji.my 的「安装」页，复制那段 prompt 贴进 Claude Code。

想自己打指令的话（一个指令装两个）：

```bash
npx skills add -g Say-Sheji-Group-Sdn-Bhd/saysheji-os-database-skills
```

### 装好之后怎么开始
开一个新的 Claude Code session：
- 要设计：「帮我设计多维表格」或「design my Lark Base」
- 要 dashboard：「帮我做仪表板」或「build me a dashboard」，然后给它资料。

### 它不会做的事
- 不会编数字。找不到的写「没有记录」，不会写成 0；每页 dashboard 最后都列出这份资料答不了的问题。
- 设计 session 不会直接帮你建表，也不会保证你的软件一定接得上；每一条连接只写到它实际验证过的程度。
- 资料里的问题只列出来，不会偷偷帮你「修好」。
- IC、护照、银行户口、地址、薪水、生日这类个人资料，默认不放进 dashboard，也不出现在对话里，除非你明确要求。
- 不会接管你的 session：做完这件事就结束，你的 vault 和其他 skill 规则照旧。

### 更新
跟其他 Boss PA skill 一起，用 boss-pa-update 更新。

技术细节看 `saysheji-os-base-schema-design/references/` 和 `saysheji-os-database-to-dashboard/references/` · Technical detail: the same two `references/` folders.

## English
### What it does for you
One install, two skills:
- **Design a Base** (`saysheji-os-base-schema-design`): interviews you one question at a time, finds the unit of work your business repeats, settles where each kind of record is born and which way it flows, and hands you a Base blueprint, an acceptance test, and a Plan Sheet a fresh session can build from.
- **Data to dashboard** (`saysheji-os-database-to-dashboard`): reads what you already have in Airtable, Notion, Google Sheets, Lark Base, Excel or CSV and gives you three things: a plain account of what your data really records, a list of data problems, and one dashboard page with alerts ranked by money at risk.
- When accounting, CRM, HR and your own sheets come together, every kind of record gets exactly one home, with a clear owner for each copy.

### Who it is for
- For: owners who have data but no system that answers questions with it, anyone moving company data into Lark Base, and anyone with years of spreadsheets nobody trusts.
- Not for: anyone who needs a live, self updating dashboard (every page here is a snapshot of one export).

### Before you install
- Claude Code is enough; a vault is optional.
- To actually build the Base from the Plan Sheet, you need the Lark skills (lark-cli) installed, and you build in a fresh session.
- For a dashboard, it needs real access to your data: a link, or an export it walks you through.

### Install
Simplest: open the Install page on the Boss PA training site bosspa.saysheji.my, copy the prompt, and paste it into Claude Code.

If you prefer the command (one command installs both):

```bash
npx skills add -g Say-Sheji-Group-Sdn-Bhd/saysheji-os-database-skills
```

### Start using it
Open a new Claude Code session:
- To design: "design my Lark Base" or 「帮我设计多维表格」
- For a dashboard: "build me a dashboard" or 「帮我做仪表板」, then hand it your data.

### What it never does
- It never invents figures. What cannot be found is written as "not tracked", never as zero, and every dashboard lists what the data cannot answer.
- The design session never builds the tables itself and never promises your software can be connected; each connection is written at the state it has actually been proven to.
- It reports data problems and never silently "fixes" them.
- Personal identifiers (IC or passport numbers, bank accounts, addresses, salaries, birth dates) stay out of the dashboard and the chat unless you explicitly ask.
- It never takes over your session: when the job ends, your vault and other skills carry on as before.

### Updates
Update with boss-pa-update together with your other Boss PA skills.

---
MIT License. Derived from an MIT-licensed original; see LICENSE. © 2026 Say Sheji Group Sdn Bhd for the changes.
Saysheji · 说清楚，做到底。
