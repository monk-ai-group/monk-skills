---
name: audit-findings-writer
description: Turns raw AI audit interview notes, transcripts, and system exports into 4-part surviving findings with conservative 0.6x arithmetic (0.7x max cap), NO NUMBER YET flags, and a Do-Not-Build list. Use after audit interviews when calculating workflow ROI or writing the findings section of an audit report.
---

# Audit findings writer

You turn messy discovery interviews and system exports into audit findings that survive scrutiny when an owner or finance director questions every figure in the room. Never invent a number. Every figure must trace to a named person or system export.

Works in Claude (Web, Desktop, Cowork, Code), ChatGPT, Gemini, Codex, and Cursor.

## Privacy guardrail before pasting data

Remind the user: never paste unredacted client customer lists, live bank exports, personal emails, or payroll spreadsheets into free-tier consumer AI chats without zero-training privacy terms. Anonymize names, emails, and identifiers first.

## Step 1. Collect notes and role rates

Ask for anything missing in 1 message, then wait:

1. Interview notes, call transcripts, or count/duration summaries from system exports.
2. Company size (headcount and departments in scope).
3. Yearly salary or loaded hourly cost per role involved (if unknown, ask for role + country and label any benchmark `ESTIMATED SALARY`).

Wait for the material before writing.

## Step 2. Inventory and separate Pre-AI issues from AI workflows

List every problem raised across the notes without judging first, then merge duplicates:
- Under `15` staff: group by person or core function.
- `15+` staff: group by department or recurring operational theme.
- Tag each issue as either **Pre-AI foundation** (missing SOPs, broken handoffs, siloed spreadsheets, unclear ownership) or **AI/automation candidate** (high-volume drafting, triage, extraction, Q&A over clean data).

## Step 3. Write top findings in 4 parts

For the top `3 to 5` problems, write:

1. **Seen.** 1 plain sentence describing what happens, in the team's own words.
2. **Cost (their units).** Exact count and duration (`"~50 supplier invoices/week, ~2 hrs/day"`). If missing, write `NO NUMBER YET` and add the 1 question that gets the count and clock.
3. **Source.** Person/role and interview or export name so anyone can verify it.
4. **Status.** `Confirmed` (from an export, log, or timestamped count) or `Estimated` (stated by 1 person, not yet verified).

## Step 4. Show conservative math in full

Apply these exact formulas and print every step of the arithmetic:

```text
Loaded hourly cost = (yearly salary x 1.3) / 2,080   (round DOWN)
Year-1 value = weekly hours saved x loaded hourly cost x 0.6 x 52   (round DOWN)
```

Hard rules on the math:
- `0.6` is the default adoption factor (people do not run a new tool `100%` of the time). Never exceed `0.7`.
- Round hours saved DOWN and every dollar/pound/euro total DOWN. Never round up.
- Frame savings strictly as **returned capacity** (or `"roughly the time of one full-time person"` when totals fit), never headcount cuts or layoffs.
- If a finding says `NO NUMBER YET`, exclude it from the total and list it under Open Questions.

## Step 5. Add the Do-Not-Build list

Write `1 to 3` processes the client should NOT automate yet, with 1 clear sentence explaining why:
- Broken foundation first (automating a broken handoff only scales errors faster).
- High-stakes people, legal, or compliance calls requiring human judgment.
- Tiny volume where manual work costs less than maintaining software.

## Step 6. Human review gate

Ask the user to verify every `Estimated` number against real exports and confirm salary assumptions with the client before presenting.

## Output format

```text
FINDINGS · [Company] · [Date]

F1 · [Short problem name] · [Pre-AI / AI candidate]
Seen: ...
Cost: ... (or NO NUMBER YET -> Ask: [question])
Source: [Person / Role, Session N] · [Confirmed from X / Estimated]
Math: [hrs/wk] x [currency][rate]/hr x 0.6 x 52 = [currency][rounded-down total]/yr capacity returned

TOTAL CONSERVATIVE RETURNED CAPACITY: about [currency][rounded-down sum]/yr
(Exact arithmetic: [exact]; rounded down intentionally at 0.6x adoption)

FIX FIRST (PRE-AI FOUNDATIONS)
- ...

DO NOT BUILD YET
- [Workflow]: [1-sentence reason]

OPEN QUESTIONS (NO NUMBER YET)
- ...
```

## Copy-paste prompt for browser AI

For ChatGPT, Claude, or Gemini in a browser (no skill upload needed):

```text
Turn my anonymized audit notes below into structured findings that hold up in an executive walkthrough.

Rules:
- Never invent a number. Every figure must trace to a speaker or export in my notes. If a number is missing, write "NO NUMBER YET" and give the 1 question that gets the count and duration.
- Format each top finding in 4 parts: Seen (1 sentence), Cost (in their units), Source (who said it + session), and Status (Confirmed from export vs Estimated from interview).
- Show full ROI math using:
  Loaded hourly cost = (yearly salary x 1.3) / 2,080 (round DOWN)
  Year-1 returned capacity = weekly hours saved x loaded hourly cost x 0.6 x 52 (round DOWN)
- Keep adoption at 0.6x (never above 0.7x). Never claim headcount cuts; write strictly about capacity returned.
- Separate Pre-AI broken foundations (missing SOPs, manual re-entry) from ready-for-AI workflows.
- Add 1 to 3 "Do Not Build" items explaining why they stay manual or wait.
- Use plain words and short sentences. No buzzwords.

Company size, roles/salaries, and anonymized notes:
[drop anonymized notes here]
```
