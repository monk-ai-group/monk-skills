---
name: build-plan-contract
description: Turns an idea or audit recommendation into a plain-English 1-page Build Brief (zero tool names) and a contract-editable PLAN.md with an explicit NOT-in-v1 cut list before any code is written. Use before starting an app or workflow in Lovable, Replit, Bolt, v0, Claude Code, Codex, or Cursor.
---

# Build plan contract

Most non-technical builds fail in prompt 1: people ask an AI app builder for login, billing, dark mode, admin dashboards, and 5 edge cases before proving 1 core workflow. Writing a plain Build Brief and editing `PLAN.md` like a legal contract stops wasted tokens and silent bugs before code exists.

Works in Claude (Web, Desktop, Cowork, Code), ChatGPT, Gemini, Codex, Cursor, Lovable, Replit, Bolt, and v0.

## Step 1. Gather the raw build idea

Ask for anything missing in 1 message, then wait:

1. Who the system is for (internal team, paying SMB user, or client).
2. What manual work or bottleneck it fixes, plus any real sample inputs (redact personal PII first).
3. What the user should see or hold when the system runs right.
4. Any hard constraints (budget, data boundary, human approval steps).

Wait for input before drafting.

## Step 2. Draft the 1-page Build Brief (zero tool names)

Write a 1-page Build Brief in plain English. Do NOT name frameworks, databases, or AI models on this page so a business owner can read and sign off on every line:

```text
BUILD BRIEF · [Project / Client]

1. WHAT THE BUSINESS DOES
[2 to 4 lines: who buys, what they deliver, and the 1 operational fact this system exists for.]

2. WHAT BREAKS TODAY
- [What is done by hand, by whom, how often]
- [Where delays, missed handoffs, or errors happen]
- [1 real recent incident or number from notes]

3. WHAT THE SYSTEM MUST DO (5 observable items max)
1. [Observable action you could watch on screen]
2. ...
(If you cannot watch it happen, cut it.)

4. A NORMAL WORKDAY AFTER LAUNCH
[3 to 4 lines: who opens what at start of day, what no one copies by hand anymore, and what human approval stays before anything sends or bills.]
```

## Step 3. Convert the Build Brief into a contract-editable `PLAN.md`

Once the brief reads cleanly, generate `PLAN.md` with these 5 sections (and write zero code yet):

1. **Screens or outputs.** List every screen, route, or output document with 1 sentence each.
2. **Data needed.** Exact fields and sample files required (`[ASK CLIENT]` if a real sample export is still missing).
3. **Intake.** How files, emails, webhooks, or form inputs enter the system and where human approval sits.
4. **NOT in version 1.** Explicit cut list blocking premature scope (example: no custom admin panel, no dark mode toggle, no multi-tier org permissions, no background auto-send without human click).
5. **Work order + verification stream.** Small sequential slices (`Slice 1 -> Slice 2`) plus 1 separate fresh-context verification check against this `PLAN.md`.

## Step 4. Mandatory human contract gate

Stop and tell the user directly:

> **Read `PLAN.md` like a contract and edit at least 1 wrong assumption before writing any code.** Every plan hides at least 1 wrong guess about how the business works. Fixing it on paper takes 1 line; fixing it after building takes days. If you found nothing to change, you read it too fast.

Wait for the user's edits and explicit `"approved"` before moving to implementation.

## Copy-paste prompt for browser AI

For ChatGPT, Claude, Gemini, Lovable, Replit, or Bolt in a browser (no skill upload needed):

```text
Do not write any code yet. Help me lock scope before I build.

Step 1: Read my raw idea below and draft a 1-page Build Brief in plain English with ZERO software or AI tool names:
- What the business/user does (2 to 4 lines)
- What breaks today (real manual work and incidents)
- What the system must do (5 observable actions max)
- What a normal workday looks like after launch (including where a human still clicks approve)

Step 2: From that brief, write a contract-style PLAN.md with:
1. Screens or outputs (names + 1 line each)
2. Data needed (based on real sample inputs; mark missing data [NEED SAMPLE])
3. How information enters (intake)
4. What this system will NOT do in version 1 (cut bloat before user #1)
5. Build order (small slices) + 1 fresh-context check step

End by pointing out 2 assumptions in the plan that I should confirm or edit before any build starts.

My rough idea:
[drop your idea or audit findings here]
```
