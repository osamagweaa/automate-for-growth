# Changelog

## 2026-12-02 — Repo analysis for content automation

### Verdict
- The repo has 11 Markdown modules and **no runnable code**. It is a course that funnels readers to a paid SaaS (ViralWave Studio) through affiliate links and a coupon.
- The API examples in Module 9 and `resources/` target vendor endpoints that couldn't be verified. Treat them as illustrative, not as a working integration.
- **Decision:** don't adopt the paid tool. Reuse the frameworks in an existing Make.com setup (generate → approve in Telegram → publish).

### Frameworks worth reusing
| Framework | Source |
|---|---|
| Content pillars (3–5 core topics) | `02-content-automation-fundamentals/README.md` |
| Topic expansion: 1 idea → 8 angles (how-to, mistake, myth, story, checklist, comparison, behind-the-scenes, question) | `02-content-automation-fundamentals/README.md`, `06-bulk-content-generation/README.md` |
| Content mix and monthly batching | `06-bulk-content-generation/README.md` |
| Weekly routine: Monday plan → generate → schedule → engage → review | `resources/README.md` |
| Blog → social repurposing | `07-blog-content-automation/README.md` |
| Analytics feedback loop | `08-analytics-and-optimization/README.md` |

### Not done
- The automation build is blocked on an external account (automation platform subscription paused). Details are kept in a private log, not in this public repo.
