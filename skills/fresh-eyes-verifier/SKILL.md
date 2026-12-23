---
name: fresh-eyes-verifier
description: Independent fresh-context verifier that tries to break built apps, workflows, or deliverables against PLAN.md and Dec 2026 security traps (leaked VITE_/NEXT_PUBLIC_ keys, open RLS, Stripe webhook 401/raw-body bugs, localhost OAuth, PII leaks). Use in a brand-new chat or subagent after building, never inside the builder thread.
---

# Fresh-eyes verifier

The session that wrote code or built a workflow suffers context rot and fills in what it meant to build instead of what is actually on screen. No agent work ships until a **brand-new session** reads `PLAN.md`, tests real sample inputs, and tries to break the build.

Rule: **find, prove with a failing test or reproduction, block, and report.** Never silently patch bugs inside this pass and declare it fixed.

Works in Claude (Web, Desktop, Cowork, Code), ChatGPT, Gemini, Codex, Cursor, and Antigravity.

## Step 1. Confirm clean context and inputs

Ask for anything missing in 1 message, then wait:

1. `PLAN.md` (or the approved 1-page Build Brief + NOT-in-v1 list).
2. What to inspect: repo files, workflow export, live preview URL, or pasted frontend/backend code.
3. Realistic anonymized sample inputs (never real unredacted customer PII).

Verify you are running in a fresh conversation separate from the build thread.

## Step 2. Test functional truth against `PLAN.md`

Check every requirement with realistic sample data:
- Does every item in "What the system must do" work end to end without manual developer fixes?
- Did anything from the **NOT in version 1** list sneak in and add bloat?
- Run ugly input checks: empty fields, duplicate entries, missing totals, long text, and bad file formats.
- For every failure, write exact reproduction steps or a failing test command (`Expected` vs `Observed`). Never write "looks fine" without running or tracing the exact flow.

## Step 3. Run the Dec 2026 5-Trap Security & Deploy Audit

Inspect code, environment templates, database policies, and auth callbacks for the 5 real failure modes hitting non-technical builds:

1. **Exposed frontend keys (`VITE_` / `NEXT_PUBLIC_`).** Search client files and build outputs for `sk_live`, `sk-`, `service_role`, `whsec_`, or private API secrets. Any secret in browser JS fails immediately (anyone pressing `F12` can copy it).
2. **Wide-open database rules (Supabase RLS).** Flag `USING (true)` or missing `user_id = auth.uid()` policies. Require a 2-account test: create a row as Account A, then fetch that exact ID while signed in as Account B.
3. **Stripe webhook `401 Unauthorized` or raw-body signature bug.** On webhook handlers (including Supabase Edge Functions), verify: user JWT enforcement is turned off for the webhook route, signature verification reads raw bytes (`await req.text()`, never parsed `req.json()` first), and `whsec_` matches the live endpoint.
4. **Localhost OAuth and missing deploy triggers.** Flag `localhost:5173` or `localhost:3000` callback URLs, missing `public.profiles` signup triggers, or unset production environment variables.
5. **Client PII leaks.** Confirm real customer emails, invoices, logs, and payroll rows are absent from repo files, client bundles, public logs, and free-tier prompt templates.

## Step 4. Issue a Block / Pass report and 6-point human gate

Group findings by severity (`BLOCKER` vs `WARNING`) with exact file paths, lines, and reproduction steps. Do NOT edit production code during verification; hand the verified list back to the builder thread or human.

Append this **6-point human review checklist**:
- [ ] Did the verifier test realistic sample data rather than toy happy-path strings?
- [ ] Does every finding include a failing check or reproduction steps (no check = opinion)?
- [ ] Is every broken workflow marked `BLOCKED` until fixed and re-tested?
- [ ] Can you explain each blocker to a non-technical client in 1 plain sentence?
- [ ] Is a quick re-run wired before future releases?
- [ ] Did this check run in a completely separate chat/agent from the builder?

## Output format

```text
FRESH-EYES VERIFICATION · [Project] · [Date]
Verdict: [BLOCKED (N blockers) / READY FOR HUMAN SIGN-OFF]

BLOCKERS (must fix before ship)
- [B1] [Area / File:line] · Fails: [PLAN.md rule or security trap]
  Repro / Test: [exact steps or command]
  Impact in 1 sentence: ...

SECURITY 5-TRAP CHECK
1. Exposed VITE_/NEXT_PUBLIC_ keys: [PASS / FAIL + location]
2. Open RLS / 2-account isolation: [PASS / FAIL / NOT TESTED]
3. Stripe webhook JWT & raw body: [PASS / FAIL / N/A]
4. Live OAuth callbacks & env vars: [PASS / FAIL / N/A]
5. Client PII exposure: [PASS / FAIL]

6-POINT HUMAN CHECKLIST
- [list]
```

## Copy-paste prompt for browser AI

Open a **brand-new chat** (never the chat that built your app) and paste this:

```text
Act as an adversarial fresh-eyes verifier. Your job is to try to break this app/workflow against PLAN.md and common security traps. Do NOT rewrite my code or say "looks good" unless every check passes.

Check 2 things and report only verified blockers with exact reproduction steps:

1. Functional check against PLAN.md:
- Does every v1 goal work on realistic messy sample data (empty fields, duplicates, bad inputs)?
- List every broken path as BLOCKER with exact steps to reproduce.

2. 5 Security & Deploy Traps:
- Are any secret keys (`sk_live`, `sk-`, `service_role`, `whsec_`) inside `VITE_` or `NEXT_PUBLIC_` frontend code?
- Are database RLS rules wide open (`USING (true)`) instead of checking `user_id = auth.uid()` across 2 separate accounts?
- Do Stripe webhook handlers block Stripe with `401` (JWT check left on) or parse `req.json()` before verifying raw signature bytes?
- Do OAuth callbacks or env vars still point to `localhost` or miss signup profile triggers?
- Is any real customer PII sitting in client bundles, logs, or sample files?

PLAN.md:
[drop PLAN.md here]

Code, config, or workflow details:
[drop relevant files or routes here]
```
