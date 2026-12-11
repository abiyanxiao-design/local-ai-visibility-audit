---
name: local-ai-visibility-audit
description: Audit a local business's search/AI visibility with 20 customer questions, produce a 3-page evidence report as a free lead magnet, and prepare the in-person pitch for selling the fix (bilingual pages, booking entry, FAQ/price pages). Use when prospecting local businesses (clinics, dental, legal, restaurants) for AI-visibility / local-search services.
---

# Local AI Visibility Audit

## When to use

- Prospecting a local business for visibility/website/booking services
- User names a business and asks "what could we sell them / how visible are they"
- Preparing a free audit report to hand to an owner in person
- Retesting a client after delivery with the same question set

## Hard rules (never break)

1. **No competitor names in the report.** Say "third-party directory ranks first" / "a peer clinic appears", never name who. Naming competitors is disclosing their commercial position and turns your report into their ad.
2. **Label the methodology honestly.** Web-search snapshot on a stated date, *not* a ChatGPT/AI-answer test. AI answers typically cite the same structured pages; the audit measures whether citable pages exist and where they rank.
3. **No ranking promises.** Promise deliverables and before/after retest data only.
4. **No price in the report.** Price is negotiated in person, after seeing the owner's reaction.
5. **No sensitive data collection.** Booking forms collect name/phone/service only — never symptoms, health details, or case facts. Those belong in the visit, not in email/SMS.
6. **Don't contact the business** until the user explicitly approves outreach. The audit is desk research on public information.
7. **Accounts stay in the client's name** (domain, profiles, billing). Collaborator invites only, never ask for passwords.

## Workflow

### 1. Pick the business, learn the basics
From public sources: name, address, website, services, practitioners/staff, languages claimed, booking method, prices published?, insurance/payment info?, review count/rating, years in business. Note inconsistencies between website / booking system / profiles — they become findings.

### 2. Design 20 questions
See `references/question-bank.md`. Mix:
- **Discovery** (~8): "best X near me", service + city, condition/need + city
- **Transactional** (~9): price, insurance/direct billing, booking, specific paid services — the questions that decide where money goes
- **Brand** (~3): "[name] reviews / 怎么样", name + service

Bilingual market: 10 + 10, same intents in both languages. The per-language split is often the headline finding.

### 3. Search each question, record
For each: appears? rank? is the top result their own site, a third-party directory, a map profile, or a peer? Record only what's observed; "not found" is a result, never invent a rank.

### 4. Score
- Appeared X/20 (and per language)
- Own website ranked first: N times (frequently 0 — the strongest single number)
- Which transactional questions are absent

### 5. Distill three findings + one-sentence conclusion
Patterns that recur:
- "Represented by third parties" — directories/profiles rank, own site doesn't; owner controls none of it
- "Absent where it pays" — missing exactly on price/insurance/booking questions
- "Strong offline, invisible online" — years/reviews vs. appearance rate
- "One language missing" — serves a community it can't be found by
- "Brand hijack" — searching their name surfaces a same-name stranger first

Frame it as *"the problem isn't your business, it's the layer that isn't connected"* — never "you're doing badly."

### 6. Generate the report
Use `templates/report-template-en.html` or `templates/report-template-zh.html` (same layout; pick the language the owner reads): page 1 scores + three findings + conclusion, page 2 the 20-question table, page 3 why + next steps + your contact card + methodology footnote. Render with WeasyPrint. Verify pagination (no card split across pages, no orphan last page) and that any QR code actually scans.

Next-steps package examples: bilingual pages with independent URLs (`/zh`, `/en` — a same-URL language toggle is invisible to crawlers), service/price/FAQ pages answering the absent transactional questions, booking deep links or a lightweight booking-request form (notify owner by SMS/email, confirm into calendar), map-profile completion. Delivery in days; retest in 2–4 weeks with the identical 20 questions.

### 7. Prepare the pitch
See `references/pitch-playbook.md`: 30-second opener per business, 2–3 live-demo questions pre-verified to reproduce, price anchoring against published local rates, founding-client framing.

### 8. Retest after delivery
Same questions, same methodology, before/after table. This is the renewal and referral asset.
