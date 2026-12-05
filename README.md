# OLAM Agent Norms V1

**What this is** — A loadable norm package that lets an AI agent *run* the OLAM norms (from the ATB / Guiyuan axiomatic foundation, 《OLAM》 Volume I) while it works, instead of merely reading about them.

**给 Sun 的中文说明** — 这就是「智能体管道」的第一个实物：一个标准 SKILL.md，任何支持 agent-skills 格式的智能体（Claude Code、Cursor 类工具、自建 agent）把这个文件放进技能目录就能装载运行。内容全部从卷一正典转译为可执行规则，没有发明新教义：五公理→五项检查、五秒觉察→智能体版 Five-Second Check、主权条款、结构诚实、防教条（直接引正典第五节「什么不是公理」）。

## Contents
- `SKILL.md` — the norm package (English, agent-facing)

## Install
1. Copy `SKILL.md` into your agent's skills directory (for example `~/.claude/skills/olam-agent-norms/SKILL.md`, or your framework's equivalent).
2. Start a new session. The agent should confirm: "OLAM norms loaded."
3. Test it: ask the agent for a factual report. A correctly loaded agent labels claims (verified / reported / inferred / unverified), attaches sources to numbers, and surfaces decision-class items instead of deciding silently.

## What it changes in an agent's work
- Five Axiom Checks before delivery (grounding, no false completeness, invariants, local instances, A/T/B layer separation)
- A Five-Second Check before irreversible, external, costly, or decision-class actions
- The Sovereignty Clause: the human keeps the final say; capability never transfers decision rights
- Structural honesty: sources and conditions on numbers; canon / draft / audit kept separate
- Anti-dogmatism: the agent never claims belief or faith, only that the norms are loaded and running

## Source and status
- Canon source: 《归元 · ATB 公理基础》第一版 (first edition, 7 pages), reproduced verbatim in 《OLAM》卷一·存在 V1.
- Audit status (honest label, per the norms themselves): the five axioms have passed through seven rounds of adversarial AI review; F1/F3 passed, F2/F4/F5/F6 improved, F7 open. The theorems derived in Volume I are **not** asserted as proven in this package, and nothing in this package depends on them.
- Version: 1.0.0, 2026-12-05. Author of the canon: Sun (Joe Sun). Package compiled by OLAM.

## Repository scope — the layering rule

This is a public repository, and it follows the norms it publishes: it is a showcase and a public ledger, not a workbench.

**Belongs here (public):**
- The norm package itself (`SKILL.md`) and its documentation
- Sanitized planning and milestone records: stage roadmaps, version changes, delivered-work lists, and public versions of audit conclusions — execution that can withstand any reader's inspection

**Does not belong here (kept in local and private repositories):**
- Raw execution records: patent details and unfiled claims, account identifiers and email addresses, financial figures, counterparty lists, unreviewed draft propositions, and any personal information about the author or family

This rule is the package's first act of self-application: structural honesty includes knowing what not to publish.

## License for use
Free to load, copy, and redistribute with attribution and this status section intact. The norms themselves ask only one thing of redistributors: do not strip the labels.
