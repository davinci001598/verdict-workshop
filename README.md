# Verdict Workshop · 裁判车间

**Cheap small models + hard code judges + a mistake-driven learning loop.**
An alternative to "let the big model think about everything" — built and validated through 10 pre-registered experiment phases.

> This repository is a **showcase only** (product story + measured results + live demo links). The implementation is not open source. 中文版见下方。

## Live demo (no install, runs in your browser)

- **One-page overview**: http://39.106.110.9:8766/intro
- **5 interactive demos**: http://39.106.110.9:8766/demo
- Experiment history (10 phases, what ran & what was concluded): http://39.106.110.9:8766/history

Each demo is rate-limited daily (anti-abuse). Everything runs on a small cloud server; judge calls use a cheap small model, code-writing uses a big model only when needed.

## The idea in one picture

```text
                 ┌────────────────────────────────────────┐
 incoming work → │ 1. deterministic steps → CODE + JUDGE  │ → done (zero model cost)
                 │ 2. judgment needed    → SMALL MODEL    │ → verified by code judge
                 │ 3. small model wrong  → BIG MODEL      │ → escalation only on failure
                 │ 4. mistakes           → LESSON BOOK    │ → supervisor writes a rule
                 │                         → 2 gates → promoted into rule library
                 └────────────────────────────────────────┘
```

Every step is either verified by code, or it stops for a human. Nothing runs on blind trust.

## What the 10 phases measured (pre-registered criteria, failures kept)

| Finding | Result |
|---|---|
| Narrow rule-bound tasks: 7B + structure | **0% → 100%**; upgrading to 14B added **zero** gain |
| Teaching 7B to write code | **failed 3 times** — code-writing stays with big models (honest negative) |
| Search-replace patch protocol vs full rewrite | **-88% output tokens**, delivery rate unchanged |
| 30-case business simulation | machine **30/30**, unsafe blocked **18/18**; simulated human 56.7%, leaked 1 unsafe case |
| Real external bug (sympy #20063) | patch pipeline + big model **PASS 8.4s**; same task 7B **FAIL** |
| Agent failure-feedback on real repo tasks | **0/3 → 3/3**, cost **-3.14x** |
| Mistake outer loop | **6/6 fixed, zero collateral damage**; rules 100% model-written |

Honest boundaries: narrow domains, small external samples, no human-time benchmark (never claim "99% faster"). Demo/pilot grade, not turnkey SaaS.

## The 5 demos you can click

1. **Process automation** — small model as worker, code as judge, big model as supervisor. Try posting a tampered invoice and watch the balance judge block it.
2. **Auto code-fix** — one-line requirement → big model submits a patch → verbatim apply → sealed test verdict.
3. **REA on a real ERP** — read open-source ERP code, auto-extract a judge-backed execution layer, run a real invoice.
4. **Real-data 3-way routing** — routine cases handled at zero model cost, uncertain cases judged by a small model (then code-verified), dirty cases stop for a human.
5. **Mistake loop** — wrong verdicts → supervisor-written rule → two gates → promoted. The model never changes; the structure gets smarter.

## 中文简介

**便宜小模型当工人、硬代码当裁判、大模型只当兜底主管，错题自动攒成规则——越用越准。**

十期预注册实验（跑前锁死判据、失败如实记录）验证出来的自动化车间。关键实测：窄活判定域 7B+结构 0%→100%（换14B零收益）；教7B写码三次失败（写码必须大模型，诚实认）；补丁协议省88% token；30单业务仿真机器30/30、带病拦截18/18；外部真题 sympy#20063 大模型8.4秒修复；agent失败回喂 0/3→3/3 省3.14倍；错题外循环 6/6 修对零误伤。

在线演示（浏览器直接点，无需安装）：
- 一页看懂：http://39.106.110.9:8766/intro
- 五个演示：http://39.106.110.9:8766/demo

诚实边界：规则明确的窄域+小样本外部验证；耗时对比人工无实测，不宣称省时99%；演示/试点形态，非开箱即用商用软件。

本仓库只做展示（产品说明+实测数据+演示链接），实现代码不开源。合作/定制请通过演示页联系。

## FAQ

**Why not open source?** The mechanisms were validated through extensive private experimentation; this repo shares the findings and a live demo. Serious collaboration inquiries are welcome.

**Can I trust the numbers?** Every phase has a pre-registered criteria file, raw results, and sha256-checksummed findings. Ask and we'll show the receipts.
