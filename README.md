# App Factory

A semi-autonomous pipeline that builds my personal apps overnight. I write the product brief and the tickets in the evening; a team of Claude Code agents builds, tests and opens pull requests while I sleep; I review on my phone in the morning and merge by hand.

![How the App Factory works](docs/media/app-factory-pipeline.png)

This repo holds the design, the workplan, the reusable agent definitions and everything I learned running it. No app code lives here. The first app it built is [FPL Advisor](https://github.com/KeshavPeri/fpl-advisor), which I use every day.

## Why I built it

I had a backlog of apps I wanted for myself and limited evenings. I'm not a professional developer, so the goal was a system where my job is deciding *what* to build and checking the result, and agents do the requirements questions, coding, testing and review in between. My target was 10 to 15 minutes of my time per run night.

The hard constraint shaped everything: it had to run on a standard Claude Pro subscription, with no pay-per-use API bill. Usage, not tooling, is the limit, so every design choice is measured against how much of the allowance it costs.

## How it works

- **Evening:** I write tickets against a product brief. An analyst agent reviews them with me in a short session and flags anything vague while I can still answer. Ready tickets get a `status:ready` label.
- **Overnight:** a scheduled Claude Code routine wakes up in the cloud. The orchestrator picks up to three ready tickets, a builder agent implements each on its own branch, an analyst agent answers its questions from the brief, and a QA agent tests the work against the definition of done (up to two rounds of fixes).
- **Morning:** each ticket ends as a draft pull request whose description is a review packet: the preview link first, what changed in plain English, the important decisions and why, and what QA did and did not test. I try the preview on my phone and merge what's good.

## The safety rules

Agents decide most things on their own, but every decision is sorted into three tiers:

1. **Stop and ask:** anything involving real money, personal data, new accounts or keys, or destructive changes to live data. The ticket is blocked with a one-line question; the rest of the run carries on.
2. **Decide but flag:** choices that would be expensive to undo later, such as data structure or a major library. Logged as high-impact with the reason.
3. **Decide and log:** everything else.

Agents never merge, and every run is stateless: if a run dies halfway, the next one finds the half-finished ticket and asks me what to do instead of building on top of it.

## What I learned

The repo keeps the evidence, not just the plan. A few examples: GitHub Projects boards turned out to be unreachable from a cloud routine, so the board became issue labels (`deltas.md`); the reviewer agent was cut because QA plus my own merge already did its job; and after a stretch where the FPL model went in circles across many pull requests, I wrote standing rules for tickets: research first, test the idea offline before ticketing it, and one scoreboard (`MODEL-DIAGNOSIS-2026-09-24.md`, `LEARNINGS-*.md`).

I later rebuilt the same idea for OpenAI's Codex as [Codex App Factory](https://github.com/KeshavPeri/codex-app-factory), which built [The Jerry Predictions](https://github.com/KeshavPeri/the-jerry-predictions).

## Tech

Claude Code routines and subagents · GitHub issues, labels and Actions · Vercel preview deployments · Supabase.

---

## For developers

- **`app-factory-system-design-v2.md`**: the single working reference. Read §7 ("Decisions deliberately made") before suggesting changes.
- **`app-factory-workplan-v2.xlsx`**: the phased workplan.
- **`assets/`**: reusable pipeline assets: product-brief template, ticket template, design reference, `escalation.md`, and `agents/` (analyst, builder, QA and the orchestrator prompt). These mirror what is committed in `fpl-advisor`; change them in lockstep.
- **`HANDOFF-*.md`**: session-to-session handoff notes.
- **`routines-verification.md`, `deltas.md`, `environment-baseline.md`**: platform facts as verified on a given date.
- **`docs/`**: plain-language PDFs explaining the system and how to run it.
- `CLAUDE.md` holds the rules every agent session follows.
