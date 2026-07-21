# Repositioning the Portfolio for AI Engineer / Agentic AI Roles

## The headline finding

While updating Court Time's section, I pulled its full commit history and found something worth building the whole strategy around: **138 of its 167 commits (83%) are co-authored with an AI coding agent** (`Co-Authored-By: Claude Sonnet 4.6`), spanning 22+ named phases, each with its own QA checklist (`QA_phase14f.md` through `QA_phase22_closeout.md`), reversible migrations with paired rollback scripts for every schema change, and a written bootstrap/rollback runbook for onboarding a new club. The other three repos are almost entirely hand-written — this pattern is specific to Court Time, where you evidently ran a deliberate, sustained, AI-agent-assisted engineering process on a real product, including a recent pivot to a public sales/marketing site.

That's not a chatbot demo. That's a real, verifiable case study in **directing an AI agent through a multi-month software project with production-grade engineering discipline** — phased delivery, human QA gates, reversible infrastructure changes, and (per the Ladder League repo) catching and closing a real access-control gap along the way. This is exactly what's rare and valuable for AI Engineer / Agentic AI roles right now: most candidates can show a RAG chatbot; almost none can show a paper trail of *managing an agent responsibly on a system that has to keep working*.

The rest of this document is built around surfacing that honestly, plus recommendations for net-new work.

## How to reframe what you already have

### 1. A dedicated "How I Work With AI Agents" section
Separate from the four project cards — this is about process, not a specific product. Suggested content, all backed by what's actually in the court-time repo:

- **The phase-gate workflow**: plan → agent implements → written QA checklist → your review → merge → every schema change ships with a rollback script before it's allowed to land. State it as a real methodology, not a one-off.
- **Where you kept the agent on a short leash**: security-sensitive surfaces (RLS policies, auth, payment/pricing logic) got extra scrutiny — cite the Ladder League example (below) as evidence you catch what an agent-assisted process can miss.
- **Concrete numbers**: 68 reversible migrations, 22 phases, 167 commits, zero irreversible schema changes. Numbers like these read very differently to an AI-eng hiring manager than "I used Copilot."

### 2. Reframe the Ladder League security fix as an agentic-AI trust story
You already have this content in the portfolio (I added it this session) — the broken-access-control remediation where you found that browser clients had direct INSERT/UPDATE access to organizer-controlled tables, added real auth, moved mutations behind ownership-validated RPCs, and staged the lockdown across three gated migrations with an explicit "known remaining gap" instead of a false all-clear. Whether or not that gap originated from AI-assisted code, the *catch and remediation* is a textbook "trust but verify" story for anyone hiring for agent-adjacent roles, where the number one concern is: can this person tell when an agent's output is subtly wrong, and does their process catch it before production?

### 3. One architecture diagram, done — more recommended
I built one as a proof of concept: `diagrams/court-time-rls-architecture.svg` (also rendered to PNG), showing the request path from browser → Next.js Server Actions → Supabase → the `current_user_club_id()` security-definer helper → the RLS policy → per-club row filtering happening inside Postgres itself. This is the single visual most likely to make a technical reviewer stop scrolling. I'd recommend the same treatment for:
- The **phase-gate agentic workflow** itself (plan → agent → QA doc → human review → merge → rollback-ready) — a process diagram, not a system diagram.
- The **Ladder League access-control remediation** — before/after of what browser clients could touch directly vs. what's now behind validated RPCs.

I didn't embed the diagram into the live site yet — adding a visual section is a layout decision I'd rather you sign off on than surprise you with.

## Net-new projects worth building

Your current four projects are all web CRUD apps (booking systems, rosters, enrollment funnels) — strong engineering, but none of them touch models, tools, or agents directly. For AI Engineer / Agentic AI roles specifically, recruiters are scanning for hands-on work with: tool-calling, retrieval, evals, and orchestration. Suggestions below are scoped to be realistic 1-2 week additions, not new multi-month products, and each one reuses infrastructure you've already built:

1. **A scoped "Club Ops Agent" for Court Time.** Give an agent tool access to the RPCs you already wrote (`get_event_roster_rpc`, `get_members_rpc`, `get_audit_log_rpc`, etc.) so it can answer questions like "who's on the waitlist for Tuesday's clinic" or draft the weekly announcement — with the RLS-scoped RPCs themselves acting as the agent's tool boundary, so a club's data isolation holds even when an agent is the one calling the tools. This is a strong story precisely *because* it reuses real production infrastructure instead of a toy API.
2. **A tool-call eval/observability harness.** Even a lightweight one — log every tool call the agent above makes, track failure/retry rates, flag when it calls a tool with malformed arguments. This is the difference between "I made a demo agent" and "I think about agent reliability," which is what production AI-eng roles actually screen for.
3. **A narrowly-scoped retrieval feature** — e.g., answering questions against Court Time's own operating-hours/policy data. Keep it tight and grounded in real data you already have rather than a generic document-chatbot; the narrowness is a feature, not a limitation, for a portfolio piece.
4. **Meta project (optional, high signal if you have the time): an agent that follows your own phase-gate process.** Feed it your existing QA-doc template and rollback conventions and have it draft the skeleton for a new phase (plan + migration stub + QA checklist) in your established format. This directly demonstrates "I can operationalize my own engineering standards through an agent," which is a more advanced and rarer skill than using an agent to write code.

## Storytelling format for case studies

For at least the flagship case study (Court Time), consider expanding beyond the current punchy bullet-point highlights into a fuller narrative structure for a dedicated case-study page or PDF:

**Problem → Approach → Architecture (diagram) → Key decisions and trade-offs → Metrics → What I'd do differently.**

The "key decisions and trade-offs" and "what I'd do differently" sections are what's missing from a bullet-point portfolio and what senior interviewers actually probe for — e.g., why RLS instead of app-layer authorization, why the phase-gate process instead of moving faster, what the "known remaining gap" in Ladder League still needs before it's fully closed. Being upfront about an unresolved gap is more credible than pretending everything is finished.

## What I'd hold off on

- **Don't rewrite the whole site around AI positioning yet.** The four existing projects are real, verified, working software — that foundation is what makes the AI-agent story credible instead of performative. Add to it, don't replace it.
- **Decide deliberately how prominently to disclose the AI-co-authorship stat.** It's a genuine differentiator for agent-adjacent roles, but it's also a framing choice only you can make — I'd suggest leading with the *process and judgment* (phase gates, QA discipline, the security catch) and using the raw "83% AI co-authored" number as supporting evidence rather than the headline, but that's a call worth making deliberately rather than by default.

## Suggested next step

Tell me which of the following you want me to actually build, and I'll implement it directly:
1. The "How I Work With AI Agents" section on the live site (I'd draft copy for your review before publishing).
2. The two additional diagrams (phase-gate workflow, Ladder League access-control before/after).
3. Scaffolding for one of the four net-new project ideas above.

I'd rather implement these against your steer than guess at how far you want to lean into the AI-engineering framing.
