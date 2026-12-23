---
name: price-reply-trimmer
description: Cuts over-explained DM or email price replies down to a 3-line call-booking reply, strips exposed prices and method dumps, and builds a Day 1/2/3/5 or Day 2/5/10 follow-up schedule. Use when a lead asks your price or fees, when drafting a reply to an inbound inquiry, or when a prospect went quiet after receiving a long message.
---

# Price reply trimmer

When a lead asks your price in a DM or email, writing 4 paragraphs explaining your method, deliverables, and fee lets them compare you in a spreadsheet and vanish. In text, a price is just a cost. On a call, value sits beside the price.

Rule: when a lead asks your price, reply with a call link, not a number.

Works in Claude (Web, Desktop, Cowork, Code), ChatGPT, Gemini, Codex, and Cursor.

## Step 1. Get the draft and lead context

Ask for what is missing in 1 short message, then wait:

1. The long reply you drafted (or the lead's exact message asking your price).
2. Who the lead is and whether they came to you (inbound/hot) or you reached out first (colder).
3. Your 1 real proof line for someone like them (real outcome, project count, or industry precedent). Never invent fake client proof.
4. Your calendar booking link (or `[ADD BOOKING LINK]`).

## Step 2. Trim the reply to 3 lines

Rewrite the draft into 3 direct lines that sound like a busy human texting or messaging, not a formal brochure:

1. **Line 1 (Confirm fit).** `"Hi [name], sure, that's what I help [their role or business type] with."`
2. **Line 2 (1 real proof).** `"I recently [1 concrete verified result for someone like them]."` (If user gave no proof, insert `[ADD 1 REAL RESULT HERE]` and remind them not to send unverified claims.)
3. **Line 3 (Single next step).** `"Book a 15-minute slot here so we can walk through the price and details: [booking link]"`

Check what was removed:
- Zero fee numbers or multi-tier price ranges in the message.
- Zero multi-step audit or build explanations.
- Zero passive endings like `"let me know"`, `"happy to chat whenever"`, or `"get back to me anytime"`.

## Step 3. Build the value-giving follow-up schedule

Quiet leads rarely mean "no" right away; they usually mean a busy week. Give the user the fixed follow-up dates to add to their calendar the same hour they hit send:

- **If inbound / asked price directly:** follow up after **Day 1**, **Day 2**, **Day 3**, and **Day 5**.
- **If colder outreach:** follow up after **Day 2**, **Day 5**, and **Day 10**.

Draft a `1 to 2` line message for each slot. Every follow-up gives something new (a specific question about their bottleneck, 1 relevant observation, or 2 open time slots). Never write `"just checking in"` or `"bumping this"`.

## Step 4. Add the last unlock-the-door note

End the sequence with 1 calm final message after the last follow-up day, then stop:

`"I'll stop messaging so I don't fill your inbox. If this becomes a priority later, reply here and we'll pick it up from there."`

## Step 5. Human gate before sending

Tell the user to:
1. Read the 3-line reply out loud and swap any stiff phrasing for words they actually use.
2. Replace `[ADD 1 REAL RESULT HERE]` and `[booking link]` with real values.
3. Put all follow-up dates in their calendar before closing the tab.

## Copy-paste prompt for browser AI

For ChatGPT, Claude, or Gemini in a browser (no skill upload needed):

```text
Cut my draft reply below to a lead who asked my price down to 3 short sentences.

Rules:
- Keep only 3 things: (1) confirm I help with this, (2) 1 real proof result I provided below (never invent proof; write [ADD 1 REAL RESULT HERE] if missing), and (3) my booking link.
- Remove every price figure, explanation of how my process works, and passive endings like "let me know".
- Write like a short text to a busy person, not a formal email.
- Below the 3-line reply, write 1-to-2-line follow-ups for Day 1, Day 2, Day 3, and Day 5 (or Day 2, Day 5, Day 10 if colder). Each follow-up must give a short observation or specific question, never "just checking in".
- End with 1 final message saying I will stop messaging and leaving the door open.

Lead's message or my long draft:
[drop draft or inquiry here]

My real proof (if any): [fill in]
Lead type (inbound / colder): [fill in]
Booking link: [fill in]
```
