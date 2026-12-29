# Risk management framework

A reusable method for startups and larger companies. Security, privacy, AI, vendor and business risks all go through the same steps and share one register.

## Process

1. **Set the context.** List what the business depends on: revenue, customer data, key systems, vendors, AI tools and legal duties.
2. **Identify.** Write each risk as cause, event and effect: "Because [weakness], [event] could happen, leading to [business harm]."
3. **Score inherent risk.** Rate likelihood and impact from 1 to 5 as if no controls were in place.
4. **Record controls.** Note what is working today, with evidence.
5. **Score residual risk.** Rate it again with those working controls counted.
6. **Treat.** Mitigate, transfer, avoid or accept. Set a due date.
7. **Approve.** The right level of leader signs off on what remains.
8. **Monitor and report.** Review on schedule, and again after an incident or major change.

## Source frameworks

| Framework | What this method takes from it |
| --- | --- |
| [ISO 31000:2018](https://www.iso.org/standard/31000) | The overall risk process |
| COSO ERM | Tying risk to business strategy and results |
| [NIST CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) | Govern, Identify, Protect, Detect, Respond, Recover |
| ISO 27001:2022 | Security controls and risk treatment |
| SOC 2 | Evidence customers ask for |
| [NIST AI RMF 1.0](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/) | Four AI functions: Govern, Map, Measure, Manage |
| [ISO/IEC 42001:2023](https://www.iso.org/standard/42001) | A management system for AI |

## Scoring

Risk score is likelihood times impact.

| Score | Level | Who approves what remains | Review |
| --- | --- | --- | --- |
| 15 to 25 | High | CEO or board | Monthly |
| 5 to 14 | Medium | Department head | Quarterly |
| 1 to 4 | Low | Risk owner | Yearly |

### Likelihood in the next 12 months

| Score | Meaning | Guide |
| --- | --- | --- |
| 5 | Almost certain | Over 80% |
| 4 | Likely | 50% to 80% |
| 3 | Possible | 20% to 50% |
| 2 | Unlikely | 5% to 20% |
| 1 | Rare | Under 5% |

### Impact

Use the worst column that applies.

| Score | Money (share of yearly revenue) | Customers and operations | Legal and reputation |
| --- | --- | --- | --- |
| 5 Severe | Over 10%, or threatens survival | Down over 3 days, or major sensitive data breach | Regulator action or national news |
| 4 Major | 5% to 10% | Down 1 to 3 days, or many customers affected | Breach notices or a major customer lost |
| 3 Moderate | 1% to 5% | Down 4 to 24 hours, or some customers affected | Formal complaint or contract dispute |
| 2 Minor | 0.1% to 1% | Down under 4 hours, or few customers affected | Handled in normal support |
| 1 Minimal | Under 0.1% | No customer effect | None |

## Roles

| Role | Startup | Enterprise |
| --- | --- | --- |
| Sets risk appetite | CEO and founders | Board or risk committee |
| Runs the program | Security or operations lead, part time | Chief Risk Officer or GRC team |
| Owns risks | Department leads | Business unit leaders |
| Owns AI risk | Product or engineering lead | AI governance committee |
| Checks the program | Outside auditor | Internal audit and outside auditor |

## Treatment

| Treatment | Use it when |
| --- | --- |
| Mitigate | A control can lower the risk at a fair cost |
| Transfer | Someone else can carry part of the loss |
| Avoid | The activity isn't worth the risk |
| Accept | The remaining risk is within appetite, or more work costs too much |

Every accepted risk needs a written reason, an approver and an end date of 12 months or less.

## AI risk

| Function | What to do | Evidence to keep |
| --- | --- | --- |
| Govern | Name an AI owner, publish an AI use policy, approve tools | Policy, approvals, training records |
| Map | List every AI use, its data, its vendor and who it affects | AI inventory |
| Measure | Test accuracy, bias, security and prompt injection before release | Test results and sign-off |
| Manage | Treat risks, watch performance, plan for shutdown | Register entries, monitoring, incident records |

| Tier | Examples | Required before use |
| --- | --- | --- |
| High | Hiring, lending, health, or agents that can spend, delete or send | Full assessment, bias and security tests, human approval of outcomes, executive sign-off |
| Medium | Customer chatbots, AI product features, AI-written code | Risk assessment, accuracy and security tests, human review of samples |
| Low | Drafting, summarizing or research with approved tools | Approved tool list and training |

These tiers are for internal decisions and don't match any law's categories.
