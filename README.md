# Local AI Visibility Audit

本地商家 AI 可见度审计：20 个客户问题，测出一家店在搜索和 AI 答案里到底存不存在。

**Your best local business is invisible to the customers asking AI.** A clinic with 17 years of word-of-mouth can appear in 8 of 20 customer questions — and its own website ranks first in zero of them. Third-party directories answer on its behalf, with information it doesn't control. This skill turns that gap into a free, evidence-based audit report you can hand to the owner — and a paid engagement to fix it.

## What this is

A field-tested playbook + agent skill for forward-deployed consultants, freelancers, and local marketers:

1. Pick a local business (clinic, dental office, law firm, restaurant…)
2. Design **20 customer questions** the way real customers ask — discovery, transactional, and brand queries, in every language the business should serve
3. Search each question, record whether the business appears, at what rank, and whether the top result is its own site or a third party
4. Distill **three findings** and generate a polished **3-page PDF report** — free, no obligation, your contact card on the last page
5. Walk in, hand over the report, demo 2–3 questions live on your phone
6. Sell the fix: bilingual pages with independent URLs, booking entry points, price/insurance FAQ pages, profile cleanup — delivered in days, retested with the same 20 questions

## Why it works

- **Evidence beats pitching.** Owners ignore "you need SEO." They don't ignore a printed table showing they're absent from the exact questions that decide where money goes (insurance, price, booking).
- **The report is the lead magnet.** It costs you an hour of searching, stays on their counter with your contact info, and works even if they don't decide on the spot.
- **Honest by design.** No competitor names in the report, methodology labeled as a search snapshot (not an AI-answer test), no ranking promises — only deliverables and before/after data. Trust is the product.

## Method at a glance

```
20 questions (10 per language, or 20 in one)
  ├─ Discovery    "best acupuncture near me", "中医诊所 能开中药"
  ├─ Transactional "direct billing", "初诊多少钱", "ICBC"
  └─ Brand        "is [business] any good", "[店名] 怎么样"
        │
        ▼  search each, record appearance / rank / who represents them
Scores: appeared X/20 · per-language split · own-site-ranked-first: N
        │
        ▼  three findings + one-sentence conclusion
3-page PDF report → in-person handoff + live demo → paid fix → retest
```

## What's in this repo

| Path | What |
|---|---|
| `SKILL.md` | The agent skill: triggers, step-by-step workflow, hard rules |
| `templates/report-template-en.html` / `report-template-zh.html` | Print-ready 3-page report template in English and Chinese (HTML → PDF via WeasyPrint) — bilingual delivery is the point: hand the owner the report in the language they read |
| `references/question-bank.md` | How to design the 20 questions; TCM clinic example set; adapting to dental / legal / restaurants |
| `references/pitch-playbook.md` | 30-second opener, live demo, price anchoring, boundaries |
| `examples/sample-report.md` | Fully fictional worked example with sample data |
| `examples/sample-report.html` / `.pdf` | The same fictional example, rendered — open it to see the exact 3-page output |

## Quick start

1. Read `SKILL.md` and `references/question-bank.md`.
2. Pick one business, write its 20 questions, run the searches, fill the table.
3. Copy `templates/report-template-en.html` (or `-zh.html` for a Chinese-reading owner), replace the `{{PLACEHOLDERS}}`, render:
   ```bash
   pip install weasyprint
   python3 -m weasyprint report.html report.pdf
   ```
4. Print it. Walk in. Hand it over. Demo two questions on your phone.

Sample output — fictional plumbing & HVAC company "Maple Home Services", English report (Chinese template renders identically):

![Sample report page 1](docs/sample-report-1.png)

![Sample report page 2](docs/sample-report-2.png)

![Sample report page 3](docs/sample-report-3.png)

## Field notes

Built and tested on real local clinics in Metro Vancouver, Canada, including bilingual (Chinese/English) audits where the business served one language well and was invisible in the other — the single most common and most fixable gap this audit finds.

## License

MIT © Yan Xiao
