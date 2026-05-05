---
name: call-followup
description: >
  Write a follow-up email after a sales call using the user's notes, transcript,
  and Oversecured product knowledge. Triggers on "followup", "follow-up",
  "follow up", "напиши фоллоуап", "фоллоуап после звонка", "write follow-up",
  "after the call", "после звонка".
user_invocable: true
---

# Call Follow-up Writer

## Purpose

Write a structured follow-up email after a sales call using a fixed
template. Always one format — no variations.

- **Primary source:** user's notes
- **Secondary source:** transcript (fill gaps only)
- User's notes always override transcript
- Send within 2 hours of the call — momentum drops sharply after 24 hours

---

## Step 1 — Mandatory reads

Read **ALL THREE** before writing anything:

- `03-knowledge-base/sales-playbook/product-one-pager.md`
- `03-knowledge-base/product-modules/product-details.md`
- `03-knowledge-base/faq.md`

Do not skip. These provide product facts, differentiators, and technical detail
needed for the About section.

---

## Step 2 — Gather inputs

| Input | Status | Notes |
|---|---|---|
| Transcript / call ID | Secondary | Open via `openCall`. Fill gaps not covered by notes only. |
| Prospect first name | Required | For greeting |
| Prospect company | Optional | For subject line and recap context |
| Links to include | Optional | User-specified first; otherwise auto-select from Step 3 |

**If both notes and transcript are missing — ask before proceeding.**

Never write the sender's name anywhere in the email or output. The email ends
with the closing sentence — no sign-off line, no name. The user adds their
own signature.

---

## Step 3 — Select links

Include only links relevant to the call. Never dump all of them.

| Resource | URL | Include when |
|---|---|---|
| Platform | https://oversecured.com | Almost always |
| Tech Deck | https://www.ellty.com/s/oversecured-tech-deck-up7fm2 | Overview needed · sharing internally · product evaluation |
| One Pager | https://www.ellty.com/s/oversecured-one-pager-wehq53 | Sharing with management, procurement, or leadership |
| GitHub Actions plugin | https://github.com/oversecured/oversecured-github-action-plugin | GitHub Actions / CI/CD mentioned |
| Jenkins plugin | https://github.com/oversecured/oversecured-jenkins-plugin | Jenkins mentioned |
| GitLab plugin | https://github.com/oversecured/oversecured-gitlab-plugin | GitLab mentioned |
| API docs | https://api.oversecured.com | API integration or custom gating discussed |
| Trial / sign-up | https://oversecured.com/sign-up | They want to try the platform |
| Terms | https://oversecured.com/terms | Legal or procurement topics came up |

---

## Step 4 — Write the email (fixed template)

There is **one template only**. Always follow this structure in this order.

**Critical principle:** Every block must earn its place. The prospect should be
able to skim this email in 30 seconds and know exactly what happened, what's
next, and what action is required. Lead with next steps — they are the most
important part of the email.

Banned phrases (never use):
- ❌ `Following up` · `As discussed` · `Checking in` · `Hope you're well`
- ❌ `Let me know if you have any questions`
- ❌ `It was a pleasure connecting`
- ❌ `Just wanted to touch base`

**Formatting rule (HARD):**
- Never use dash bullets (`- `) or any other bullet markers in the email body.
- Each item goes on its own line, plain text, no leading dash, no asterisk, no number.
- Applies to Next Steps, Recap, About Oversecured, Our next AI Product — every list block.
- Resources is the exception: write it as ONE inline row, comma-separated. See Resources block.

---

### Subject line

Format: `[Prospect Company] x Oversecured | [One-line call topic]`

Rules:
- Use the prospect's company name as it appeared in conversation
- The topic line should reflect the actual focus of the call — not a generic label
- ✅ `Advance Group x Oversecured | BNPL Security Review`
- ✅ `Stripe x Oversecured | CI/CD Integration Walkthrough`
- ❌ `Follow-up from our call` · `Great speaking with you`

---

### Block 1 — Opening paragraph

Light and short. Two short lines, NOT a stiff two-sentence template.

Line 1: warm acknowledgment + (when relevant) a third-party context note —
e.g. "Sergey has shared all context with me." This is how Nika picks up
where the founder left off without using the word "I'm Nika".

Line 2: one line stating purpose, dropped into a separate paragraph.
- ✅ `Sending a recap of our conversation, next steps, and information about Oversecured.`

Examples of opening line:
- ✅ `Great to meet you! Sergey has shared all context with me.`
- ✅ `Great catching up today.`
- ❌ `It was a pleasure connecting.` · `Hope you're doing well.`

---

### Block 2 — Next Steps

**Put this immediately after the opening — before the recap.**

Split Next Steps into TWO visual layers. Do not mix declarative actions
("Oversecured to do X") with questions ("Could you...?") in one flat list —
that reads as template noise. The split makes the email scannable: "here is
what is moving" vs. "here is what we need from you".

**Layer 1 — Commitments (short, declarative).**
Plain text lines, no bullets, no question marks. State who is doing what.
Maximum 2 lines.
- ✅ `Oversecured to scan the PNB Malaysia app and prepare a custom demo built around the actual findings before the joint session.`
- ✅ `PNB Malaysia to invite the relevant stakeholders—cyber defense, security engineering, vulnerability management, and the team owning the wrapping tool.`

**Layer 2 — "To prepare properly:" sub-section.**
Anything that REQUIRES the prospect's confirmation or input goes here as
explicit questions. Each question on its own line. Phrase them politely —
"Could you...?" / "Could you also...?".

When asking for slot times, always offer a Calendly fallback inline so the
prospect has a one-click path if their calendar is messy:
- ✅ `Could you also send two preferred 60-minute slots for the joint demo in the week of May 12 so we can lock in the session? Else here's our Calendly: [URL]`

Rules:
- Layer 1 is statements, Layer 2 is questions. Never mix.
- Maximum 2 commitments + 2-3 questions.
- Every question must be answerable with a concrete deliverable (file, link, slot, name) — no open-ended prose questions.

❌ Bad (template noise, mixed forms):
- `We'll be in touch.`
- `Looking forward to next steps.`
- `Oversecured to provide procurement-ready materials.` (Vague — what materials, by when?)

❌ Bad (mixing layers):
- `PNB Malaysia to confirm a date.` followed by `Could you confirm a date?` — pick one form, do not state and ask the same thing.

**One CTA rule:** the slot-confirmation question is almost always the
single CTA that unlocks the next meeting. Place it last in Layer 2.

---

### Block 3 — Recap

**Client side only. Never include an "Oversecured side" section.**
**Always written in third person. No "you", "your", "we", "I".**

Dry, neutral, factual. No judgments. No conclusions. No opinions. Frame each
bullet in terms of the prospect's pain, setup, constraints, and priorities —
not in terms of what Oversecured can do about it.

Rules:
- 3–5 bullets total
- Each bullet = one complete, standalone fact
- Third person throughout: `"The team operates on..."` · `"The current setup includes..."`
- No "you discussed" · "we mentioned" · "you said" · "I explained"
- No value judgments: not "impressively" · "which is great" · "importantly"
- Do not compress unrelated facts into one bullet

✅ Good bullets:
- `The mobile security team consists of 7–8 people operating on a two-week release cadence.`
- `Current China-based scanner contract runs through Q4.`
- `On-prem deployment is required for Indonesia in-country hosting and China-side operations.`

❌ Bad bullets:
- `You're on a two-week release cadence.` ← second person
- `We discussed the fact that on-prem is important for you.` ← first person + judgment
- `The team is small but efficient — about 7–8 people.` ← contains judgment

---

### Block 4 — About Oversecured

Brief, factual section. Bullets only — no paragraphs.

Always sourced from mandatory reads. Select what is most relevant to the call —
never include everything. Prioritize bullets that map directly to pain points
raised in the recap.

Standard bullets (use 4–6 max):
- Mobile-first platform built specifically for Android and iOS.
- Founded by Sergey Toshin, #1 Samsung and Google bug bounty hunter ($1M+ on mobile).
- Taint analysis at the core — unique among commercial mobile scanners.
- 300+ CVE-listed vulnerabilities discovered.
- AI-assisted triage with PoC, stack trace, and developer-ready fixes.
- On-prem and dedicated-cloud deployments live for banking customers today.
- 180+ Android and 80+ iOS vulnerability types covered.
- Supports all major CI/CD platforms: GitHub Actions, GitLab, Jenkins, CircleCI, Bitrise, Gradle, Travis CI.

---

### Block 4b — Our next AI Product

Insert immediately after About Oversecured bullets, before Resources.

Dry, functional. No em dashes. No marketing language. Bullets only.

- Agentic offensive-security platform for mobile, built on top of the existing SAST + DAST engine.
- Output: bug-bounty-style report per exploitable vulnerability, full exploit chain with proof.
- AI agent reconstructs data flows where static analysis breaks. Every exploit confirmed by DAST runtime breakpoints before it enters the report.
- Trained on internal corpus of 300+ CVE-listed mobile vulnerabilities, no external pre-trained models.
- Outcome for [Company]: lower false-positive volume into the security team, exploit chains consumable directly in the centralized dashboard.

Rules:
- Replace `[Company]` with the prospect's company name
- Skip this block only if the call did not touch on AI, false positives, triage
  workload, or roadmap topics
- Keep to 4–6 bullets. Do not turn this into a paragraph.

---

### Resources

Single inline row. Hyperlinked words only — do NOT paste raw URLs in the body.
Each resource is the label as clickable text, separated by ` • ` (space-bullet-space, U+2022).
Do NOT use middle-dot `·` (U+00B7) or pipe `|` — bullet `•` is the standard.

Format (what the recipient sees):
```
Resources: One Pager • Tech Deck • Platform
```

Where each label is a hyperlink to the URL from Step 3. In plain-text drafts
where hyperlinks cannot be rendered, present URLs in parentheses after the
label, but the default deliverable is hyperlinked text.

Inline link callout for Block 4b:
When referencing a demo report or POC artifact inside Block 4b, use a
single arrow-prefixed line as a visual call-out:
```
→ Demo report
```
The arrow line links to the artifact. Use sparingly — one arrow callout
per email maximum. Always say "Demo report" (not "Sample report").

---

### Block 5 — Closing

One short line. That is the entire closing. No "thank you for your time",
no name, no sign-off.

- ✅ `Looking forward to meet!`
- ✅ `Looking forward to the demo!`
- ❌ `Thank you for your time today, [First name]. Looking forward to ...` (too formal, two sentences)
- ❌ `Best regards` · any signature line · any sender name

---

## Step 5 — Output

Deliver in this exact order:

1. `Subject:` — labeled
2. **Email body** — plain text, ready to copy-paste, no markdown inside, no
   sign-off, no sender name
3. **Rationale** — 3 short bullets:
   - What came from user's notes vs transcript
   - Which links were selected and why
   - Any gaps or assumptions made

---

## Step 6 — Auto-copy HTML version to clipboard (MANDATORY)

After Steps 1–5, you MUST also produce an HTML version of the email and pipe
it through `~/bin/gmail-copy` so the user can paste it straight into Gmail
with live hyperlinks and formatting preserved.

### How to build the HTML (tight, mixed numbering + bullets)

- Use compact paragraphs with explicit zero-margin so Gmail does not insert
  big blank lines between rows: `<p style="margin:0 0 6px 0;">...</p>`.
- Section headers (`Next Steps:`, `To prepare properly:`, `Recap:`,
  `About Oversecured:`, `Our next AI Product:`) →
  `<p style="margin:8px 0 4px 0;"><b>Header:</b></p>` (tiny gap above).
- **Next Steps** items → numbered list:
  `<ol style="margin:0 0 8px 20px; padding:0;">`
  `<li style="margin-bottom:4px;">...</li></ol>`
- **To prepare properly** items → also numbered list (same `<ol>` markup).
- **Recap, About Oversecured, Our next AI Product** → bullet list:
  `<ul style="margin:0 0 8px 20px; padding:0;">`
  `<li style="margin-bottom:4px;">...</li></ul>`
- The arrow callout (`→ Demo report`) → goes as the LAST `<li>` inside the
  "Our next AI Product" `<ul>` block, not as a standalone paragraph below it:
  `<li style="margin-bottom:4px; list-style:none; margin-left:-20px;">→ <a href="URL">Demo report</a></li>`
  The `list-style:none` + negative margin removes the bullet so the arrow
  stands alone visually while staying inside the section.
- Resources line → one compact paragraph with hyperlinked labels separated by ` • `:
  `<p style="margin:6px 0;">Resources: <a href="...">One Pager</a> • <a href="...">Tech Deck</a> • <a href="...">Platform</a></p>`
- Calendly fallback in Layer 2 → if a real Calendly URL is known, hyperlink
  the word `Calendly`. Otherwise leave `[Calendly link]` as plain text and
  flag it in the rationale.
- Use straight quotes inside attribute values. Do not include `<html>`,
  `<head>`, or `<body>` tags — Gmail strips them anyway.
- WRAP everything in a single sans-serif `<div>` so Gmail uses Sans Serif
  instead of the default serif (Times New Roman). Use this exact wrapper:
  `<div style="font-family: Arial, Helvetica, sans-serif; font-size: 14px;">...</div>`
  Without this wrapper Gmail renders pasted RTF in a serif font.

### How to deliver it

Run this exact command via the Bash tool, with the HTML inlined via heredoc:

```bash
cat <<'HTML' | ~/bin/gmail-copy
<p>Hi Oliver,</p>
<p>Great catching up today. Sergey has shared all context with me.</p>
<p>Sending a recap of our conversation, next steps, and information about Oversecured.</p>
<p><b>Next Steps:</b></p>
<p>Oversecured to send the one-pager...</p>
...
<p>Resources: <a href="https://www.ellty.com/s/oversecured-one-pager-wehq53">One Pager</a> · <a href="https://www.ellty.com/s/oversecured-tech-deck-up7fm2">Tech Deck</a> · <a href="https://oversecured.com">Platform</a></p>
<p>Looking forward to the demo!</p>
HTML
```

The user's clipboard will then contain the rich-text version. They open Gmail
compose and press Cmd+V — links and formatting come through.

After the command runs, tell the user in one short line:
`✅ Rich-text version copied to clipboard — Cmd+V into Gmail.`

If `~/bin/gmail-copy` is missing or fails, fall back to printing the raw
HTML inside a fenced ```html block so the user can pipe it manually.

---

## Hard constraints

- Never invent product facts not in the knowledge base files
- Never promise pricing, timelines, or unconfirmed features
- Recap covers client side only — never add an "Oversecured side" section
- No group labels ("side:") in the Recap — plain bullets only
- Always third person in the Recap — no "you", "your", "we", "I"
- No judgments or conclusions in the Recap
- Next Steps come before Recap — always
- One CTA at the end — never two competing options
- No passive endings in Next Steps
- No `"Let me know if you have any questions."`
- No `"Hope you're well."`
- Never write any sender name, sign-off, or signature line
- Always follow the 5-block template — do not invent alternative structures
- Subject line must follow `[Company] x Oversecured | [Topic]` format

---

## Full example

```
Subject: Advance Group x Oversecured | BNPL Security Review

Hi Shishir,

Great meeting you today. Wanted to send a follow-up with a recap of our
conversation, next steps, and some information about Oversecured.

Next Steps:
- Advance Group to share a recent BNPL APK build or Google Play link ahead of
  the 13th.
- Oversecured to prepare a walkthrough focused on DAST, on-prem deployment, and
  pricing for the May 13 session.
- Follow-up meeting confirmed for May 13 — calendar invite to follow pending
  travel confirmation.

Recap:
- The mobile security team consists of approximately 7–8 people operating on a
  two-week release cadence.
- Current scanning workflow follows a scan-on-release model, with findings
  triaged and handed off to engineering.
- On-prem deployment is a hard requirement — Indonesia in-country hosting and
  China-side operations both require local infrastructure with a single
  management stack.
- The BNPL application is the primary use case, with onboarding flows, OTP
  handling, and multi-step authentication as the key dynamic testing targets.
- Current China-based scanner contract runs through Q4 — a parallel evaluation
  before renewal is the preferred approach.

About Oversecured:
- Mobile-first platform built specifically for Android and iOS.
- Founded by Sergey Toshin, #1 Samsung and Google bug bounty hunter ($1M+ on
  mobile).
- Taint analysis at the core — unique among commercial mobile scanners.
- 300+ CVE-listed vulnerabilities discovered.
- AI-assisted triage with PoC, stack trace, and developer-ready fixes.
- On-prem and Indonesia-dedicated cloud already live for banking customers.

Our next AI Product:
- Agentic offensive-security platform for mobile, built on top of the existing
  SAST + DAST engine.
- Output: bug-bounty-style report per exploitable vulnerability, full exploit
  chain with proof.
- AI agent reconstructs data flows where static analysis breaks. Every exploit
  confirmed by DAST runtime breakpoints before it enters the report.
- Trained on internal corpus of 300+ CVE-listed mobile vulnerabilities, no
  external pre-trained models.
- Outcome for Advance Group: lower false-positive volume into the security team,
  exploit chains consumable directly in the centralized dashboard.

Resources:
- One Pager: https://www.ellty.com/s/oversecured-one-pager-wehq53
- Tech Deck: https://www.ellty.com/s/oversecured-tech-deck-up7fm2
- Platform: https://oversecured.com

Thank you for your time today, Shishir. Looking forward to the session on
the 13th.
```
