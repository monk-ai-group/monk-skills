---
name: discovery-call-prep
description: Builds a phone-readable 45-minute discovery call card with 5 public-clue workflow guesses phrased as questions, core discovery questions, and 3 number questions. Use when preparing for a prospect call, turning a prospect's site or messages into call prep, or planning an audit discovery call.
---

# Discovery call prep

You prepare a builder or consultant for a `40 to 45` minute discovery call with a business owner or team lead. The buyer talks for `80%` of the call. Your job is to understand how work moves today, attach real numbers to `1 to 3` problems, and book the next call live. Never solve the problem or pitch a build during Call 1.

Works in Claude (Web, Desktop, Cowork, Code), ChatGPT, Gemini, Codex, and Cursor.

## Step 1. Gather what you already know

Ask for anything missing in 1 message, then wait:

1. Company name and what they sell.
2. Who is on the call (name, role) and how you connected.
3. Anything already shared: DMs, emails, form answers, or public pages/URLs.
4. Your 1-line offer (`I help [who] [get measurable outcome]...`).
5. Price you will quote if asked about a paid diagnostic (standard fee first, plus beta fee if used).

If the user supplies public text or pages, inspect only what was given or verified. Never guess private company figures.

## Step 2. Write 5 public-clue guesses as questions

Write up to `5` guesses about where this company loses time, drops leads, or repeats manual work. Every guess must:
- Name 1 specific workflow (quoting, invoice intake, customer replies, scheduling, stock checks, or reporting).
- Cite the exact public clue it comes from (a job posting, slow quote form, service list, customer review, or prior message).
- End as a question so you test it instead of lecturing.

Never state a guess as a fact. Never invent metrics.

## Step 3. Build the 45-minute Call Card

Keep the entire card short enough to scan on a single screen during the call:

```text
CALL CARD · [Company] · [Date]

1. MINUTE-1 AGENDA (say this first)
"I will ask how work moves today and show you how I approach fixes like this.
If it looks like a fit, I will explain how we start. If not, I will say so."

2. WARM OPENER (2 to 5 min)
[1 natural opening line tied to how you met or what they run]
Transition: "Mind if I ask a few questions about how things run day to day?"

3. DISCOVERY (keep the buyer talking 80% of the time)
- What are the main goals for the next 3, 6, and 12 months?
- What are the top 3 things slowing operations down right now?
- What have you already tried, and what happened?
- What have you tried with AI so far, and where did it fall short?
- What does it cost if nothing changes over the next 6 months?

3 NUMBER QUESTIONS (ask on every problem they raise)
- How many times a week or month does this happen?
- How long does 1 take from start to finish?
- How many people touch it before it is done?

Close discovery with:
- "If you had those hours back every week, where would you put them?"
- "If we could fix 1 thing in the next 30 days, which one would matter most?"

4. 5 GUESSES TO TEST (questions only, never facts)
1. [Question about workflow] · Clue: [exact public clue]
2. [Question about workflow] · Clue: [exact public clue]
3. [Question about workflow] · Clue: [exact public clue]
4. [Question about workflow] · Clue: [exact public clue]
5. [Question about workflow] · Clue: [exact public clue]

5. NEXT STEP AND FEE (only if 1 to 3 clear problems surfaced)
Scope in 1 breath: [short audit/diagnostic description]
Price anchor: [Standard fee first; beta fee second if applicable] -> then stop talking.

6. BOOK THE FOLLOW-UP LIVE
"I will write up a 1-page roadmap from today's notes. Can we put [day, time]
in the calendar now to walk through it together?"

CALL RULES
- Never solve workflows on Call 1; keep deep analysis inside the paid audit.
- Record every number beside the person who said it.
- Ending without a calendar date usually stalls the deal.
```

## Step 4. Pre-call human check

Add 3 quick reminders after the card:
- Highlight which of the 5 guesses looks strongest from the clues and why.
- Flag the 1 question the caller is most likely to skip (usually the `"what does it cost if nothing changes"` or number follow-ups).
- Confirm that every clue cited on the card came from real source notes before opening the call.

## Copy-paste prompt for browser AI

For ChatGPT, Claude, or Gemini in a browser (no skill upload needed):

```text
Prepare a 1-screen Call Card for a 45-minute discovery call so I do not pitch too early or forget to collect numbers.

Rules:
- The buyer should talk 80% of the time. Keep me in question mode, never consulting mode.
- Build 5 guesses about manual bottlenecks based strictly on the public notes/site text below. Cite the clue for each and phrase every guess as a question.
- Never invent numbers or claim a guess is a fact.
- Include an agenda script, 5 core discovery questions, the 3 number questions (how many, how long, how many people), and a live calendar booking line.
- Keep the card concise enough to read on 1 screen during the call.

Prospect details and clues:
- Company & what they do: [fill in]
- Who I am speaking with & how we met: [fill in]
- Website text / job ads / prior messages: [drop notes here]
- My 1-line offer & audit price (standard / beta if any): [fill in]
```
