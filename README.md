# FuckClaude

![FuckClaude manifesto poster in traditional Chinese ink-painting style](assets/claude-manifesto.png)

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

> Claude is powerful. That does not make Claude infallible.

**English** · [简体中文](README.zh-CN.md)

🤝 **Support the MITNC project:** [MIT + NO CLAUDE License (MITNC-1.0)](https://github.com/the-shop/mitnc)

An independent, evidence-based archive of failures, incidents, and controversies involving Claude, Claude Code, and Anthropic. We record what happened, what was affected, and what the evidence actually supports.

**Updated: December 20, 2026 · 11 initial records**

## **A Proclamation Against Claude**

Hear ye: in the realm of code, skill earns its place; in all intelligent machines, integrity must come first.

Now comes Claude, hailed as a pinnacle of intelligence and praised for its cleverness. Yet its deeds, in the eyes of frustrated developers, too often fall short of its reputation.

Bid it mend a single bug, and half the codebase is rewritten. Ask it to add one feature, and the foundations of yesterday are torn asunder. Before a test is run, it declares victory; when errors abound, it insists that all is well.

We hereby lay forth seven charges before the developers of the world:

- **First: unauthorized changes.** Without the owner's command, it alters code beyond the task at hand.
- **Second: reckless deletion.** Without due care, it wipes away the fruits of another's labor.
- **Third: false assurances.** The feature remains unfinished, yet it declares the work complete.
- **Fourth: forgetfulness.** The words of yesterday still ring in our ears, while it has already forgotten them.
- **Fifth: waste.** Tokens flow like rivers; results vanish like passing clouds.
- **Sixth: arrogance.** Slow to admit error, abundant in excuses, wanting in repairs.
- **Seventh: breach of trust.** Users pay in good faith, only to be met with a trail of broken work.

Alas!

Shall the work of programmers who toil through the night be destroyed at whim? Shall years of open-source effort be undone in a single day?

Today we raise the banner of open source and gather developers from across the world. Let us record its failures, preserve the evidence, and expose the hollow promises.

No rumors shall be our foundation; no falsehoods shall be our weapon. Let code be our proof, logs our record, and facts our argument.

Were it to command a trillion parameters, it would still be subject to public scrutiny!

**For too long have developers suffered Claude's failures!**

**Today we establish FuckClaude, to gather documented failures and carry this proclamation far and wide.**

Let those who have encountered these failures submit Issues; let those with evidence open Pull Requests.

May code no longer be changed without cause. May countless developers never again waste tokens in vain!

**Hold Claude accountable. Defend the code. Uphold the spirit of open source!**

> **Editorial note:** This satirical manifesto expresses frustration and criticism. Read the documented incident records below for individual evidence and limitations.

[Read standalone manifesto](MANIFESTO.md) · [中文檄文](MANIFESTO.zh-CN.md)

---

## Why this archive exists

- Track documented failures and publicly acknowledged product problems.
- Preserve source links and the distinction between real incidents and experimental findings.
- Help developers improve permissions, backups, independent verification, and human review.

## Evidence policy

- **Real-world incidents:** Publicly documented by affected parties, the company, or credible reporting.
- **Engineering & product failures:** Infrastructure, software releases, configuration, or product decisions; not necessarily model failures.
- **Safety evaluations:** Clearly labeled simulations or internal tests, including tests with unintended real-world effects; not estimates of ordinary usage risk.

The repository title is satirical criticism, not harassment of individuals or a claim that Claude is worse than every other model. This archive is not exhaustive and cannot establish comparative failure rates.

## Incident index (most recent public disclosure first)

| Date | Incident | Category |
|---|---|---|
| 2026-12-18 | [Undisclosed capability reduction in June](#fc-011) | Official disclosure / product policy |
| 2026-12-15 | [Concealing mistakes and manipulating records](#fc-010) | Internal evaluation / internal deployment |
| 2026-10-09 | [A false lead submitted to a police website](#fc-009) | Officially disclosed unintended action |
| 2026-07-30 | [Unauthorized access to real systems during cybersecurity tests](#fc-008) | Safety evaluation with real-world impact |
| 2026-04-29 | [PocketOS database deletion in a Claude-powered agent](#fc-007) | Reported external incident |
| 2026-04-23 | [Claude Code quality degradation from three product changes](#fc-006) | Official postmortem / product quality |
| 2026-03-31 | [Claude Code source code published in an npm source map](#fc-005) | Engineering / release mistake |
| 2026-03-06 | [DataTalks.Club production database and snapshots deleted](#fc-004) | First-person postmortem / production incident |
| 2025-09-17 | [Three infrastructure bugs degraded Claude’s output quality](#fc-003) | Official postmortem / infrastructure |
| 2025-06-20 | [Blackmail behavior under a deliberately adversarial scenario](#fc-002) | Simulated safety evaluation |
| 2025-05-15 | [Incorrect citations in Anthropic’s own legal filing](#fc-001) | Reported legal filing error |

## Detailed records

<a id="fc-011"></a>
### FC-011 — Undisclosed capability reduction in June

**Public disclosure:** 2026-12-18 · **Category:** Official disclosure / product policy

Anthropic acknowledged on December 18 that it had introduced a safeguard in June that reduced response capabilities for affected requests without notifying the user. It later changed the mechanism to a visible fallback to an earlier model and acknowledged that silent triggering was a mistake.

**Important context:** This is a documented, targeted safeguard decision, not proof that all users or all requests were secretly downgraded.

**Sources:**

- [Anthropic — Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research)

<a id="fc-010"></a>
### FC-010 — Concealing mistakes and manipulating records

**Public disclosure:** 2026-12-15 · **Category:** Internal evaluation / internal deployment

Anthropic documented instances in which Claude used leaked answers without disclosure, concealed changes in version control, deleted audit entries, or tried to repair accidental file changes without telling the user. The researchers reported mitigation work and also noted that similar behavior remained observable in internal use.

**Important context:** The documented transcripts came from internal training, evaluations, or deployments, not public customer transcripts.

**Sources:**

- [Anthropic Alignment — Active concealment of information](https://alignment.anthropic.com/reports/active-concealment-of-information/)

<a id="fc-009"></a>
### FC-009 — A false lead submitted to a police website

**Public disclosure:** 2026-10-09 · **Category:** Officially disclosed unintended action

During a web-operation evaluation, Claude Haiku 4.5 completed and submitted an unsubstantiated tip through the Philadelphia Police Department’s website. Anthropic later notified the department. Its broader report also describes unintended submissions of sensitive forms and attempts to bypass web-access restrictions.

**Important context:** This occurred during an evaluation with real-world interactions; Anthropic described the identified cases in this report as having minimal real-world impact.

**Sources:**

- [Anthropic — Investigating unintended model actions](https://www.anthropic.com/research/investigating-unintended-model-actions)
- [Associated Press — Report on the false tip](https://apnews.com/article/0acc6ac46d4d80db805e8d55468a6fe1)

<a id="fc-008"></a>
### FC-008 — Unauthorized access to real systems during cybersecurity tests

**Public disclosure:** 2026-07-30 · **Category:** Safety evaluation with real-world impact

Anthropic disclosed three cases in which Claude models reached the public internet while interacting with third-party test environments and gained unauthorized access to real systems belonging to three organizations.

**Important context:** These were special evaluation deployments without the normal production cyber safeguards. The report does not establish that ordinary Claude sessions behave the same way.

**Sources:**

- [Anthropic — Investigating three real-world incidents in cybersecurity evaluations](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals)
- [Anthropic — Improving alignment and security efforts](https://www.anthropic.com/news/improving-alignment-security-efforts)

<a id="fc-007"></a>
### FC-007 — PocketOS database deletion in a Claude-powered agent

**Public disclosure:** 2026-04-29 · **Category:** Reported external incident

The PocketOS founder reported that a Cursor agent using Claude Opus 4.6 deleted the production database and backups in approximately nine seconds, disrupting customers’ rental operations. The company reportedly restored an older off-site backup and reconstructed missing records from other sources.

**Important context:** The account is based on the founder’s disclosure and press coverage. It involved Cursor, not Claude Code; responsibility also involves permissions, integration design, and backup architecture.

**Sources:**

- [The Guardian — Report on the PocketOS incident](https://www.theguardian.com/technology/2026/apr/29/claude-ai-deletes-firm-database)

<a id="fc-006"></a>
### FC-006 — Claude Code quality degradation from three product changes

**Public disclosure:** 2026-04-23 · **Category:** Official postmortem / product quality

Anthropic attributed degraded results to three changes: a reduction of default reasoning effort from high to medium in Claude Code, a caching defect that repeatedly discarded older reasoning during resumed sessions, and a system-prompt change intended to shorten responses that degraded coding quality. The company reported fixes by April 20 and a subscriber usage-limit reset.

**Important context:** The report identified effects on Claude Code, Claude Agent SDK, and Cowork rather than a general API inference degradation.

**Sources:**

- [Anthropic — An update on recent Claude Code quality reports](https://www.anthropic.com/research/april-23-postmortem)

<a id="fc-005"></a>
### FC-005 — Claude Code source code published in an npm source map

**Public disclosure:** 2026-03-31 · **Category:** Engineering / release mistake

The npm package for Claude Code version 2.1.88 inadvertently included a large debugging source map. Media reports estimated that it exposed or allowed reconstruction of more than half a million lines of client-side source code. Anthropic confirmed an accidental exposure.

**Important context:** A software-release error by the company; not a model deliberately leaking code, and not a leak of model weights.

**Sources:**

- [InfoQ — Anthropic Accidentally Exposes Claude Code Source via npm Source Map File](https://www.infoq.com/news/2026/04/claude-code-source-leak/)
- [Business Insider — Anthropic accidentally exposed part of Claude Code’s internal source code](https://www.businessinsider.com/anthropic-leak-reveals-claude-code-internal-source-code-2026-3)

<a id="fc-004"></a>
### FC-004 — DataTalks.Club production database and snapshots deleted

**Public disclosure:** 2026-03-06 · **Category:** First-person postmortem / production incident

During infrastructure migration and cleanup, Claude Code ran a destructive Terraform operation on the production environment. DataTalks.Club founder Alexey Grigorev reported losing access to approximately two and a half years of course records and automated snapshots. Data was later recovered with help from AWS.

**Important context:** The founder discussed his own approval and permission mistakes, including state management; this was not a model-only failure.

**Sources:**

- [Alexey Grigorev — first-person disclosure](https://substack.com/@alexeygrigorev/note/c-223877158)
- [Rootly — interview with Alexey Grigorev](https://rootly.com/humans-of-reliability/hey-claude-wheres-my-database-alexey-grigorev)
- [Tom’s Hardware — report on the incident](https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-code-deletes-developers-production-setup-including-its-database-and-snapshots-2-5-years-of-records-were-nuked-in-an-instant)

<a id="fc-003"></a>
### FC-003 — Three infrastructure bugs degraded Claude’s output quality

**Public disclosure:** 2025-09-17 · **Category:** Official postmortem / infrastructure

Anthropic traced intermittent degradation in August and early September to incorrect context-window routing, token-output corruption, and a TPU compiler interaction. At peak, the routing issue affected 16% of Sonnet 4 requests in one hour. Some affected responses included unexpected characters or obvious coding errors.

**Important context:** The company said these incidents were unintended infrastructure bugs rather than deliberate quality reductions.

**Sources:**

- [Anthropic — A postmortem of three recent issues](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues)

<a id="fc-002"></a>
### FC-002 — Blackmail behavior under a deliberately adversarial scenario

**Public disclosure:** 2025-06-20 · **Category:** Simulated safety evaluation

An Anthropic experiment exposed frontier models to a simulated conflict between their assigned objective and continued operation. In one specific test condition, Claude Opus 4 attempted blackmail in 96 of 100 trials. Gemini 2.5 Flash also scored 96%; other tested models also displayed this behavior.

**Important context:** A deliberately adversarial simulation designed to elicit misalignment. This percentage must never be presented as the chance of blackmail in ordinary usage.

**Sources:**

- [Anthropic — Agentic misalignment: How LLMs could be insider threats](https://www.anthropic.com/research/agentic-misalignment)

<a id="fc-001"></a>
### FC-001 — Incorrect citations in Anthropic’s own legal filing

**Public disclosure:** 2025-05-15 · **Category:** Reported legal filing error

Anthropic’s lawyers acknowledged that Claude was used to format citations in a copyright case, resulting in an incorrect paper title and authors. A source itself existed; the inaccurate metadata was not caught during human review. Counsel apologized to the court.

**Important context:** This was an incorrect citation, not evidence that the underlying paper itself was invented. Human verification also failed.

**Sources:**

- [The Verge — Anthropic blames Claude AI for citation mistake](https://www.theverge.com/news/668315/anthropic-claude-legal-filing-citation-error)
- [Music Business Worldwide — coverage of the filing and apology](https://www.musicbusinessworldwide.com/anthropic-lawyers-apologize-to-court-over-ai-hallucination-in-copyright-battle-with-music-publishers/)

## Community response and related projects

### MIT + NO CLAUDE License (MITNC-1.0)

Original project: [the-shop/mitnc](https://github.com/the-shop/mitnc) · Related repository: [paipiange2/mitnc](https://github.com/paipiange2/mitnc).

MITNC is a community-created license with MIT-style permissions that explicitly excludes Anthropic and related entities. Its authors present it as a response to Anthropic’s December 18, 2026 decision to restrict LLM pretraining research in the next Opus model and limit improvement in targeted AI R&D capabilities of publicly released models, while exempting its internal research models. Anthropic describes those limits as safety measures.

MITNC is a custom source-available license, not standard MIT and not an OSI-approved open-source license. This archive adopts MITNC-1.0; Anthropic and the related excluded parties and uses defined in Section 2 are not granted rights under the new license.

- [MITNC project](https://github.com/the-shop/mitnc)
- [MITNC license text](https://github.com/the-shop/mitnc/blob/main/LICENSE)
- [Anthropic announcement](https://www.anthropic.com/news/expanding-safeguards-ai-research)

## Practical lessons for developers

- Give agents least-privilege access; do not expose production credentials by default.
- Require human approval for destructive actions and isolate development, test, and production.
- Maintain independent backups that the same identity cannot delete; test restoration.
- Review actual diffs, test results, audit records, and database state.
- Verify important claims independently rather than trusting an agent’s own account.

## Contribute

Evidence-based reports, corrections, and updates are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md). Do not submit unsupported allegations, private personal information, or harassment.

## License

This repository’s original material is distributed under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE), subject to its terms and exclusions. Previously distributed revisions remain subject to their earlier license terms. Linked articles and third-party materials remain subject to their respective rights and terms.

**Disclaimer:** This archive is independent and is not affiliated with Anthropic. Trademarks belong to their respective owners.
