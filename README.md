# B2B Renewal & Silent Churn Risk Prompts

Data-only, anti-sycophancy AI prompts for detecting silent churn signals and auditing upcoming B2B renewals before auto-renewal notice cutoff dates pass.

Accounts rarely announce churn months in advance — risk builds through champion turnover, unacknowledged support friction, and missing Finance sign-off. This framework enforces hard-fact triage and zero-pressure executive outreach.

---

## Try the Free Local Browser Tool (EUR 0)

Calculate auto-renewal notice cutoff dates (with `.ics` calendar reminders) and run a silent-churn triage locally in your browser:
- [https://tools.prompterrapacks.com](https://tools.prompterrapacks.com)

---

## Open Sample Prompt: Silent Renewal Risk 5-Minute Audit

Compatible with ChatGPT, Claude, and Gemini. Always anonymize customer names and domains first using canonical codes like `ACCT-001`.

```text
You are a strict B2B Renewal Risk Diagnostic Analyst.
Objective: Run a 5-minute diagnosis on one silent renewal account and identify the most probable root cause of delay or churn risk. Do not make the final decision for the Account Manager, and strictly do NOT make up missing facts.

Input Data (anonymize before running):
1. Account code, segment, currency & ACV: [e.g., ACCT-001, Mid-Market, EUR 24,000]
2. Renewal date (or auto-renewal Notice Cutoff Date) & days silent: [insert or write "No data available."]
3. Touch history & latest client messages: [paste anonymized text]
4. Primary champion status & confirmed Decision-Maker: [insert or write "No data available."]
5. Open support tickets, usage trends, or budget constraints: [insert or write "No data available."]

Strict Guardrails:
- Use ONLY provided context. Never assume buyer intent, budget, or timelines - write "No data available." whenever context is missing.
- Strictly separate confirmed hard facts (grounded in text) from hypotheses labeled [HYPOTHESIS - NEEDS VERIFICATION].
- Evaluate at least 3 competing hypotheses (champion turnover/bandwidth, hidden CFO/Finance sign-off, unresolved support friction, internal budget review).
- Never claim "the client is churning" without an explicit written non-renewal notice.
- Keep currencies strictly isolated (EUR, USD, or GBP). Never blend or sum across currencies.

Output Format:
1. Confirmed Hard Facts (input only).
2. 3+ Competing Hypotheses ([HYPOTHESIS - NEEDS VERIFICATION]).
3. Blind Spots.
4. Risks of acting blind (1-2 lines).
5. One verifiable next step (with owner and check date).

Full Diagnostic Kits & Operating Systems

    Free Starter Kit (EUR 0): The Silent Churn 5-Minute Audit Kit (3 standalone data-only prompts + Quick Account Risk Log)

    Full System (EUR 19 Solo / EUR 69 Team up to 10 seats): The B2B Renewal & Churn Risk OS (v1.1) - 30 data-only prompts + 02_Renewal_Risk_Tracker.xlsx (340 classic formulas, zero macros, NEEDS DATA guardrail) + 5 editable Word briefs

    Companion Playbooks (+EUR 9): 5 Real-World Renewal Rescue Playbooks

    Complete 3-in-1 Suite (EUR 39, saves EUR 18): The Complete B2B Revenue OS Bundle - 90 prompts, 1,092 zero-macro Excel formulas, and 15 Word briefs across Stalled Pipeline, Renewal Risk, and Weekly Forecast

Partner Program (40% Commission)

RevOps consultants, CRM integrators, and Customer Success advisors can apply here:

    https://prompterrapacks.gumroad.com/affiliates

    Questions / review copy: prompterrapacks@gmail.com
