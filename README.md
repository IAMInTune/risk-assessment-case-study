# Risk assessment case study

A practice project for a fictional company. The company, people, figures and findings are all made up.

## What's here

| File | What it is |
| --- | --- |
| README.md | The report for company leaders (this page) |
| [RISK_FRAMEWORK.md](RISK_FRAMEWORK.md) | The method: process, roles, scoring, treatment and AI risk |
| [risk_register.csv](risk_register.csv) | All 20 risks with scores, controls, plans and owners |

## Summary

Grovelark Analytics has 20 tracked risks. Working controls cut the number rated high from 10 to 3, and those 3 need CEO or board decisions now:

- **AI ordering agent (15 of 25):** it can place grocery orders without a person approving them.
- **Cloud admin access (15 of 25):** 14 engineers hold standing admin rights in AWS.
- **Customer concentration (15 of 25):** one customer brings in 24% of revenue and renews in June.

The first two can drop to medium within 90 days with work already scoped. The third depends on a renewal and new sales, so the board should watch it all year.

## The company

Grovelark Analytics is a fictional software company that helps regional grocery stores predict demand and order stock.

| Fact | Detail |
| --- | --- |
| Size | 140 employees, $18 million yearly revenue, 13 months of cash |
| Customers | 85 grocery groups; the largest is 24% of revenue |
| Product | Demand forecasts, an AI assistant and an AI ordering agent |
| Main systems | AWS, Snowflake, Okta, one outside AI model provider |
| Data | Store sales, supplier prices, employee records |
| Certifications | SOC 2 Type II; working toward ISO 27001 |
| 2027 goals | Win larger grocery chains, earn ISO 27001, launch the ordering agent to all customers |

## Method

Each risk is scored as likelihood times impact, 1 to 5 each, before and after the controls working today. Planned controls don't lower a score until they are in place.

Impact is tied to Grovelark's revenue so that scores mean the same thing to every team:

| Impact | Loss |
| --- | --- |
| 5 Severe | Over $1.8 million |
| 4 Major | $900,000 to $1.8 million |
| 3 Moderate | $180,000 to $900,000 |
| 2 Minor | $18,000 to $180,000 |
| 1 Minimal | Under $18,000 |

The process follows ISO 31000. Security risks map to NIST CSF 2.0, ISO 27001 and SOC 2, AI risks to NIST AI RMF and ISO 42001, and business risks to COSO ERM.

## Heat map after controls

Each number is how many risks sit in that spot. Scores of 15 or more are high.

| Likelihood | Impact 1 | Impact 2 | Impact 3 | Impact 4 | Impact 5 |
| --- | --- | --- | --- | --- | --- |
| 5 Almost certain | | | | | |
| 4 Likely | | | | | |
| 3 Possible | | | 4 | 4 | **3 (high)** |
| 2 Unlikely | | 1 | 3 | 2 | 2 |
| 1 Rare | | | 1 | | |

## Top risks after controls

Seven risks score 12 or more. Three are AI risks, which reflects how quickly the product has moved from giving advice to taking action.

| ID | Risk | Before | After | Owner | Due |
| --- | --- | --- | --- | --- | --- |
| AI-01 | AI agent sends wrong orders to many stores at once | 20 | 15 High | Chief Product Officer | Jan 22, 2027 |
| SEC-03 | A stolen admin account exposes or deletes customer data | 20 | 15 High | VP Engineering | Feb 12, 2027 |
| BUS-01 | Largest customer leaves, costing about $4.3 million a year | 15 | 15 High | Chief Revenue Officer | May 28, 2027 |
| SEC-01 | Phishing steals a staff login | 16 | 12 Medium | Head of Security | Jan 29, 2027 |
| AI-02 | Hidden instructions make the assistant leak another store's data | 16 | 12 Medium | VP Engineering | Feb 19, 2027 |
| SEC-04 | A night or weekend intrusion goes unnoticed | 12 | 12 Medium | Head of Security | Mar 26, 2027 |
| AI-05 | Customers dispute the use of their data to train AI | 12 | 12 Medium | General Counsel | Mar 12, 2027 |

BUS-01, SEC-04 and AI-05 score the same before and after, which means today's controls aren't reducing them.

## Decisions for leadership

1. **Hold the ordering agent's full launch** until store approval, daily limits and an off switch are live. Recommended: yes. The delay is weeks; one bad batch of orders could cost several customers.
2. **Cut standing AWS admins from 14 to 3.** Recommended: yes. Engineers keep access through short, approved sessions.
3. **Fund 24/7 security monitoring.** Recommended: yes, through an outside provider, because hiring a night team doesn't fit a 140-person company.
4. **Set a customer concentration limit.** Recommended: no customer above 20% of revenue by the end of 2027.

## 90-day plan

| When | Work | Proof it worked |
| --- | --- | --- |
| January | Order approval and off switch (AI-01); passkeys (SEC-01); block unapproved AI tools (AI-04) | Off switch test; no text-message codes left; training at 100% |
| February | Cut AWS admins (SEC-03); connect 9 apps to Okta (SEC-02); prompt injection tests (AI-02); review 6 vendors (VEN-02) | Access review shows 3 admins; test results; signed reviews |
| March | Recovery test (RES-01); AI data terms (AI-05); 24/7 monitoring (SEC-04) | Recovery under 8 hours; updated contracts; practice incident report |

If the work lands and tests pass, AI-01 and SEC-03 should be rescored to 2 x 5 = 10, medium. BUS-01 stays high until the June renewal is signed.

## Limits

- Scores are judgment calls on a 1 to 5 scale, not measured probabilities. A next step would be to estimate the top three risks in dollars.
- A real assessment would add interviews, evidence checks and system testing.
- Framework references are for illustration and should be checked against the current standards.

Product and company names belong to their owners. This project isn't affiliated with or endorsed by them.
