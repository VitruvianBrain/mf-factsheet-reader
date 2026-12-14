# MF Factsheet Reader — an AI skill for Indian market filings

[![license](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![standard](https://img.shields.io/badge/standard-source%20first-111111)](./documentation/the-standard.md)
[![docs](https://img.shields.io/badge/docs-documentation%2F-0EA5E9)](./documentation/quickstart.md)

> **Turn an Indian mutual fund factsheet into plain facts on cost, risk, holdings and overlap — no invest/switch/redeem calls.**

Generic chat invents numbers, buries red flags, and drifts into soft advice. This skill locks the agent to: **official document only → cite every figure → weak points first → no verdict.**

**Author:** Abhilash Rathod — trade surveillance and compliance, NISM PGDM (Securities Markets) · [abhilashrathod.com](https://abhilashrathod.com)

---

## About

**MF Factsheet Reader** is an [Agent Skill](https://github.com/vercel-labs/skills) that turns an Indian **mutual fund factsheet** (or SID / portfolio disclosure) into plain facts on **cost, risk, holdings and overlap** — without ranking funds or saying invest / switch / redeem.

### Problem it solves
Models invent TER caps, mix BER and TER, or pick a “best fund.” This skill uses the document’s own fee terms, states the factsheet month, compares like-with-like (benchmark and SEBI category), and keeps past returns from sounding like a forecast.

### What this repo is
- One runnable skill: [`skills/mf-factsheet-reader/SKILL.md`](./skills/mf-factsheet-reader/SKILL.md)
- Plain-language explanations of cost and holdings; overlap math when comparing funds you attach
- Worked example under [`examples/`](./examples/)
- Shared Market Skills rules in [`shared/`](./shared/)

### Who it is for
Learners reading Indian MF documents with an agent. Educational only. Mutual fund investments are subject to market risks; read all scheme-related documents carefully. Author is not a SEBI-registered IA or RA. Personal project — not related to any employer.

### What you should attach
The AMC / AMFI factsheet (or SID/KIM / portfolio disclosure). If you only name a fund, the skill should fetch the latest official sheet or ask for it.

### Install
```bash
npx skills add VitruvianBrain/mf-factsheet-reader
```
Then restart the agent, attach the factsheet, and run `/mf-factsheet-reader`.

Part of the **Market Skills** set (six separate repos, same standard). See sibling links below.

## What you give / what you get

| Give it | You get |
|---|---|
| A mutual fund factsheet / SID / portfolio disclosure | Cost, risk, holdings, overlap in plain words |

Runnable skill: [`skills/mf-factsheet-reader/SKILL.md`](./skills/mf-factsheet-reader/SKILL.md) · Worked example: [`examples/mf-factsheet-reader.md`](./examples/mf-factsheet-reader.md)

---

## Install

```bash
npx skills add VitruvianBrain/mf-factsheet-reader
```

From a clone: `bash tools/install-skill.sh`

Then restart the agent, attach the official PDF, and run `/mf-factsheet-reader` (or ask it to use **mf-factsheet-reader**).

Claude.ai: zip `skills/mf-factsheet-reader` → Settings → Capabilities → Skills → upload.

Full paths: **[documentation/install.md](./documentation/install.md)**.

---

## Quickstart

```text
1. npx skills add VitruvianBrain/mf-factsheet-reader
2. Attach the official filing
3. /mf-factsheet-reader
4. Spot-check one cited page
```

More: **[documentation/quickstart.md](./documentation/quickstart.md)**.

---

## How it works

1. **Gate** — refuse news blogs and wrong document types.
2. **Read** — only the attached / official source.
3. **Cite** — page or paragraph; label calculations.
4. **Surface risk first.**
5. **No verdict** — educational disclaimer last.

Deep dive: [how-it-works.md](./documentation/how-it-works.md) · [when-to-use.md](./documentation/when-to-use.md) · [the-standard.md](./documentation/the-standard.md)

---

## The standard

1. **Source first** — official document only. No figures from memory.
2. **Cited** — page or paragraph on every number.
3. **Weak points first** — flags and status before the story.
4. **No verdict** — no buy / sell / subscribe / tender / switch; no price targets.
5. **Plain words** — each term explained once, in time order.
6. **Check, not error** — mismatches wait for a human page read.

---

## Sibling skills

Same standard, separate repos (install only what you need):

| Skill | Repo |
|---|---|
| [IPO Breakdown](https://github.com/VitruvianBrain/ipo-breakdown) | `ipo-breakdown` |
| [SEBI Order Decoder](https://github.com/VitruvianBrain/sebi-order-decoder) | `sebi-order-decoder` |
| [Earnings Promise Tracker](https://github.com/VitruvianBrain/earnings-promise-tracker) | `earnings-promise-tracker` |
| [Annual Report Red Flags](https://github.com/VitruvianBrain/annual-report-red-flags) | `annual-report-red-flags` |
| [Corporate Action Explainer](https://github.com/VitruvianBrain/corporate-action-explainer) | `corporate-action-explainer` |

---

## Disclaimer

See [DISCLAIMER.md](./DISCLAIMER.md). Education only. Not investment, tax or legal advice. Not research recommendations or investment advice under the SEBI (Research Analysts) or (Investment Advisers) Regulations. Author is not a SEBI-registered RA or IA. Personal project — not related to any employer.

## License

MIT — see [LICENSE](./LICENSE).
