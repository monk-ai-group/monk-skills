---
name: weekly-compound-review
description: Turns a week of agent mistakes, stuck points, repeated prompts, and wins into concise rule updates for AGENTS.md, CLAUDE.md, ChatGPT Custom Instructions, or Gemini Gems. Use during a weekly review or after fixing a frustrating recurring error so the mistake never repeats.
---

# Weekly compound review

Prompts get forgotten across long chats. When an AI drops your formatting rule, invents a number, or hits the same deploy bug twice, fixing it only in chat wastes the lesson. A 15-minute weekly review compounds every mistake into 1 clean line inside your persistent rulebook.

Works across `AGENTS.md` (Codex, Cursor, Antigravity), `CLAUDE.md` (Claude Code, Desktop, Cowork), ChatGPT Projects / Custom Instructions, and Gemini Gems.

## Step 1. Gather the week's friction and current rules

Ask for anything missing in 1 message, then wait:

1. Notes from this week's sessions: what broke twice, what the AI forgot mid-thread, what output you kept editing by hand, and what worked smoothly.
2. Where your rules live (`AGENTS.md`, `CLAUDE.md`, ChatGPT Project / Custom Instructions, or Gemini Gem) plus its current text (if you have one).

Wait for input before proposing edits.

## Step 2. Sort each item into 1 of 4 buckets

Review every mistake, manual fix, and win from the week:

1. **Rule update (`<= 1` line).** Mistakes likely to happen again across tasks (example: "Always run fresh-context check on Stripe webhooks before deploy" or "Never use em dashes or invented numbers").
2. **Skill candidate.** Any workflow you ran `3+` times manually (worth packaging into its own `SKILL.md` or saved Gem/Project template).
3. **Rule to delete or shorten.** Old or overlapping lines causing bloat and context rot (keeping instructions short makes agents follow them far more reliably).
4. **One-off noise (ignore).** Rare glitches not worth spending context tokens on every session.

Write new rules positively whenever clear (`"Check raw request text on webhooks"` rather than stacking 5 negative `"don't"` warnings).

## Step 3. Format cleanly for the user's tool

Tailor the proposed diff to the user's actual workspace:

- **Repo files (`AGENTS.md` / `CLAUDE.md`).** Show exact `ADD`, `EDIT`, and `DELETE` lines under a clear section heading (`Gotchas`, `Writing Rules`, or `Checks`), keeping total file size lean.
- **ChatGPT Custom Instructions / Claude Projects / Gemini Gems.** Output clean plain-text blocks ready to paste inside browser settings without exceeding character limits.

## Step 4. Mandatory human approval gate

Present the exact proposed diff and ask for explicit approval before modifying any rulebook file. Never rewrite `AGENTS.md`, `CLAUDE.md`, or workspace instructions silently.

Ask 2 closing questions:
- Did any rule duplicate something already enforced by a script or checklist? (If a tool catches it automatically, cut it from prose.)
- Which 1 rule from this week would save the most time if automated next week?

## Output format

```text
WEEKLY COMPOUND REVIEW · [Week / Date]

1. ADD TO [AGENTS.md / CLAUDE.md / Custom Instructions]
+ [1-line concrete rule] -> Fixes: [mistake from this week]

2. DELETE OR MERGE (cut bloat)
- [Stale/duplicate line] -> Reason: ...

3. NEW SKILL CANDIDATES (repeated 3+ times)
- [Workflow name]: [trigger + 1-line job]

4. ONE-OFFS SKIPPED
- ...

Ready to apply these edits? Reply "apply" or edit any line above first.
```

## Copy-paste prompt for browser AI

For ChatGPT, Claude, or Gemini in a browser (no skill upload needed):

```text
Review my week's AI wins, mistakes, and repeated manual edits below, and turn them into a tiny rulebook update so I stop repeating myself next week.

Rules:
- Propose at most 3 to 5 new 1-line rules (keep each positive and concrete, tied directly to a mistake or repeated edit below).
- Flag any old rules in my current instructions that look stale, duplicated, or vague so I can delete them.
- Point out any prompt I typed 3+ times that should become a reusable skill or saved template.
- Ignore weird 1-time glitches that do not deserve permanent prompt space.
- Format the update cleanly for [AGENTS.md / CLAUDE.md / ChatGPT Custom Instructions / Gemini Gem] and wait for my approval before applying changes.

My current instructions (if any):
[drop current rules or write "none yet"]

This week's mistakes, annoying edits, and wins:
[drop 5 to 10 quick bullets from your week]
```
