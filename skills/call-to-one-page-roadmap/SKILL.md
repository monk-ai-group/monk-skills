---
name: call-to-one-page-roadmap
description: Converts raw Call 1 notes or transcripts into a client-worded, under-300-word one-page roadmap with [ASK CLIENT] placeholders for missing numbers and an optional single-price post-call proposal block. Use after a discovery call when sending a recap or between-calls roadmap.
---

# Call to 1-page roadmap

After Call 1 with a buyer, you do not send a 10-page slide deck or a long summary naming software tools they never asked for. You send 1 plain page built strictly from what they told you, sent within `24` hours of the call. Write it for the co-founder, partner, or finance lead who was NOT on the call so every line stands on its own.

Works in Claude (Web, Desktop, Cowork, Code), ChatGPT, Gemini, Codex, and Cursor.

## Step 1. Collect call notes and scope

Ask for anything missing in 1 message, then wait:

1. Raw discovery call notes or transcript.
2. Whether to output only the `<300`-word roadmap, or also append the 5-block audit one-pager (`What you told me`, `The audit`, `The fee`, `If you say yes`, `Next call`).
3. If including the fee block: ONE price only (plus standard price anchor only if it is a beta arrangement), who schedules interviews, and the booked Call 2 date/time.

Wait for the notes before writing.

## Step 2. Extract problems strictly from notes

Scan the notes for the `1 to 3` problems the buyer spent the most time on:
- Quote or lightly tighten the buyer's exact words. Keep every number they gave (`10 to 15` working days, `50` invoices a week, `2 to 3` hours).
- Cut any problem the buyer did not actually raise.
- Cut any invented percentages, hourly rates, or projected savings not spoken on the call.

## Step 3. Write the `<300`-word roadmap

For each of the `1 to 3` problems, write 3 short parts:

1. **Problem (their words).** Direct quote or close plain wording from the notes.
2. **Fix (1 plain sentence).** Describe what changes in everyday operations so a non-technical owner pictures it immediately. Use zero software or AI tool names unless the client explicitly named them.
3. **Worth (their numbers or `[ASK CLIENT]`).** State only numbers from the notes. Wherever a count, time, or cost is missing, write `[ASK CLIENT: <the 1 specific question to get it on Call 2>]`.

Check total length: the entire roadmap must stay **under `300` words** with zero intro fluff and zero sales hype.

## Step 4. Optional 5-block one-pager & recap message

If the user asked for the full post-call one-pager, format it in 5 plain blocks (one phone screen, ONE price only, never 2 prices side by side):

```text
[Company] · AI audit roadmap
[First name] · [Date]

1. WHAT YOU TOLD ME
- [Problem 1, client words + number or ASK CLIENT]
- [Problem 2]
- [Problem 3]

2. THE AUDIT
Scope: [departments/workflows] · [N] short team interviews · [N] system exports · [1 or 2] weeks.
Deliverable: plain report + live walkthrough showing what each bottleneck costs, what to fix first, and what not to build.

3. THE FEE
The fee is [ONE price], paid before we start.
[If beta: "My standard fee is [standard price]. For this beta slot, the fee is [beta price] in return for detailed feedback and a short testimonial if happy."]

4. IF YOU SAY YES
Confirm by reply or signature. Short intake form goes out today. [Name] schedules interviews for [days].

5. NEXT CALL
We walk through this page together on [day, time].
```

Include a plain `<80`-word recap text to paste into email or DM when attaching the page.

## Step 5. Human verification gate

Before sending, ask the user to check 4 items:
1. Can someone who missed Call 1 understand every line?
2. Did any tool name or unverified number slip in? Delete it.
3. Is every missing number clearly marked `[ASK CLIENT]` for Call 2?
4. Is there strictly ONE fee listed?

## Copy-paste prompt for browser AI

For ChatGPT, Claude, or Gemini in a browser (no skill upload needed):

```text
Below are my raw notes from Call 1 with a prospective client. Turn them into a plain-English 1-page roadmap I can send within 24 hours.

Rules:
- Pick only the 1 to 3 problems the client spent the most time on.
- Write each problem in the client's own words from my notes. Do not add any problem they did not raise.
- Under each problem, write "Fix:" in 1 plain sentence a non-technical owner understands. Zero tool or software names.
- Under each fix, write "Worth:" using only numbers present in my notes. Where any number is missing, write "[ASK CLIENT: ...]" with the 1 question I should ask on Call 2 to get it.
- Keep the entire page under 300 words. No intro paragraph, no sales pitch, no made-up ROI math.
- Write it so a partner or accountant who missed the call understands every line.

My Call 1 notes:
[drop raw call notes here]
```
