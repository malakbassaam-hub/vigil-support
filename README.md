# VIGIL — Who Watches the Watchers?

**VIGIL is a read-only decision-assurance layer for asset-intensive operations.** It is delivered as an Atlassian Forge app for Jira, Jira Service Management and Confluence, with a grounded investigator agent on Atlassian Rovo.

An approval, closure or completed checklist can remain recorded long after the evidence beneath it has changed. VIGIL evaluates the records behind that decision at a chosen as-of time and reports whether it is still supported, what changed its basis, which dependent decisions are affected, and what a person should verify next.

- **Project page:** <https://devpost.com/software/vigil-who-watches-the-watchers>
- **Public demo video:** <https://youtu.be/ZMHy6UmlFnk>
- **Official installation link:** [Install VIGIL from Atlassian](#install-and-review)
- **Judge walkthrough:** [`docs/JUDGE_GUIDE.md`](docs/JUDGE_GUIDE.md) · [Support site](https://malakbassaam-hub.github.io/vigil-support/support/)
- **Technical report:** [VIGIL — Technical Documentation v3.7.0](https://github.com/malakbassaam-hub/vigil-support/releases/download/v3.7.0-docs/VIGIL_Technical_Report.pdf)
- **Public evaluation package:** [v3.7.0 release assets](https://github.com/malakbassaam-hub/vigil-support/releases/tag/v3.7.0-docs)
- **Privacy notice:** <https://malakbassaam-hub.github.io/vigil-support/privacy/>
- **Support:** [GitHub Issues](https://github.com/malakbassaam-hub/vigil-support/issues)

> **Current status.** Forge release 2.0.0 was deployed on 16 December 2026 and distribution was enabled for Jira and Confluence. The owner published the public demo video and submitted VIGIL to Codegeist 2026 on Devpost (status `SUBMITTED`, verified 19 December 2026). This documentation release is dated 19 December 2026 and is documentation only; it is not an application binary or a source-code release.

![VIGIL Command Center showing the fictional Meridian facility sample](assets/01-command-center.png)

## What VIGIL does

VIGIL reads the evidence behind operational claims across Jira, Jira Service Management and Confluence. Its deterministic TypeScript engine evaluates rules over an append-only ledger and a dependency graph, then returns one of four verdicts:

| Verdict | Meaning | It never means |
|---|---|---|
| **Supported** | Every applicable rule passed on current, independent, fully covered evidence at the selected as-of time and rule-pack version. | That equipment is safe or that VIGIL approved the work. |
| **Unsupported** | At least one rule found required evidence absent, expired, superseded or unmet on healthy sources. | That a hazard exists. |
| **Contradicted** | A positive record conflicts with the claim, such as a later open fault, failed verification or open prerequisite. | Which of two conflicting records is right. |
| **Undetermined** | VIGIL cannot evaluate because a source is unavailable, denied, stale or degraded, or criteria, an asset or a dependency is unresolved. | Safe, unsafe or "no issues found". |

Findings are grouped into **VOID** (the basis is missing, expired, superseded or unverifiable), **GHOST** (closure lacks independent corrective or closure evidence, or the fault recurs) and **FRACTURE** (a later or cross-record contradiction). Precedence is `Contradicted > Unsupported > Undetermined > Supported`; an outcome-level self-integrity gate prevents a degraded source from silently producing a positive conclusion.

### Eight connected views

| View | What it answers |
|---|---|
| **Command Center** | What needs attention first, and which findings cut across assets? |
| **Living Facility** | Which asset is affected, and how do its evidence and decisions relate? |
| **Assurance Network** | Which evidence, claims and decisions depend on one another? |
| **Validity Timeline** | When did a verdict change, and what caused the change? |
| **Investigations** | Why was this outcome produced, and what should a reviewer check? |
| **Self-Integrity** | Can VIGIL vouch for its own source coverage, permissions and freshness? |
| **Rovo Intelligence** | What will the Rovo Integrity Analyst explain from structured findings? |
| **Audit & History** | What happened, in what order, and can the history be verified? |

The deterministic preview in Rovo Intelligence is not an AI conversation. Native AI explanation happens in Atlassian Rovo through the **VIGIL Integrity Analyst** agent, which uses Live findings only.

![The fictional P-101 Living Facility view](assets/02-living-facility.png)

## Install and review

**Official signed Atlassian installation link — Jira and Confluence:**

<https://developer.atlassian.com/console/install/a01e40c0-1984-4a72-b4aa-d0ed3a1fee59?signature=AYABeKsxyxR%2BU6fso6s0vHDczKYAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucB6GE9VyL1NnUKMUTmGEdFMwAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDE82%2FZRrb9mE2a1PuAIBEIA7p5vx7J5Fknf6TpXkyKIOq%2FGMie91DP4zaLwy3s%2FnXVzCYBI2R85Q9Dj7q3PG5vw1Gm1SGh%2BD8AZ4hzQAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgFhm3GvV1NaMK1l9rBAeYfnAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMd%2BBo7lLbQ1h2jSmvAgEQgDtgQvOA94Ayx%2B4OTx8ihGVadJ19MtrL500v5BY%2FjPc4iUkYuUo7vZ1r%2BGZVMxjkv8kK0S5a9nDB81%2BGXgAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAail73ujBx36HJG%2F0jJnJ%2FoAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAyR8rVv8tufROeEr1cCARCAO0hFWuI4Czqd48NPF8oAJvbYVRIbb8xl7dRP6kTUiwCG0HeX2O%2BRnFI851yEOF5qdPOgC%2Bon8pp40gubAgAAAAAMAAAQAAAAAAAAAAAAAAAAALZ3JFXKrmSDSjUVjSORB0T%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADLesB%2FnGKRAJA5mFZbSnvuay6mbWisAsQunQMzAPETSIf20xVGAlQUPdFKM5kfqy3oYxHrAUd1RQxEUYOcTGZxwFYY%3D&product=jira&product=confluence>

Open the link as a **Jira administrator** on the site where you want to install VIGIL. Confirm the app is **VIGIL by Malak Abdulghani (company VIGIL)** and review the four scopes before approving:

- `read:jira-work`
- `read:space:confluence`
- `read:page:confluence`
- `storage:app`

Jira is required and Confluence is optional. VIGIL has no Jira or Confluence content-write scope, no external egress, no separate analytics or advertising service, and no external AI service in the app. The native Rovo agent is read-only.

1. Open **Apps > VIGIL** in Jira.
2. Choose **Synthetic demo**, then click **Load demo data**. This loads the fictional Meridian sample into separate app storage and does not create or change Jira or Confluence records.
3. Inspect **Command Center** and **Living Facility**. Pump **P-101** has approval **APR-1001**, which becomes **Contradicted** by later maintenance record **MNT-322**; dependent approval **APR-1005** becomes **Unsupported**. A repair alone produces `REINSPECTION_REQUIRED`; a fresh inspection dated after the repair is required to restore support.
4. Open **Investigations** to see the rule, evidence, coverage gaps and verification questions. Save a reviewer disposition, then inspect **Self-Integrity** and **Audit & History**.
5. Optional live setup and native Rovo: follow [`docs/JUDGE_GUIDE.md`](docs/JUDGE_GUIDE.md). The advanced setup utilities are in the public evaluation package. They create clearly labelled fictional records in dedicated containers on your own site and embed no tenant URL, credentials, tokens or account IDs.

The signed installation link landing page was verified on 17 December 2026. Installation on an independent clean site was **not tested** because only one authorised site was available; this remains a disclosed limitation. Terms of service were not provided at distribution time.

## How it works

![VIGIL architecture](assets/architecture.png)

- **Deterministic engine.** A pure TypeScript function of the evidence ledger, rule pack and as-of time. It uses no wall clock, network, language model or host runtime inside `src/engine`. Nine declarative rule kinds cover claim expiry, evidence currency, procedure validity, later conflicting records, prerequisites, closure evidence, post-closure recurrence, dependency support and state conflicts. Tarjan strongly connected components handle dependency cycles and propagation.
- **Two time axes.** Valid time records when evidence is operationally effective; knowledge time records when VIGIL learned it. Replaying earlier knowledge reproduces what was believed at that point and drives the Validity Timeline and audit.
- **Append-only ledger and audit.** Evidence events are validated, sanitised, deduplicated and held in Forge KVS; audit entries are hash-chained. Findings are derived from citations and dependencies, not hand-authored graph edges.
- **Forge runtime.** Forge Custom UI, KVS storage, issue/comment triggers, hourly scheduled synchronization and an administrator-triggered sync. Jira and JSM changes can trigger incremental synchronisation; Confluence changes are read by the hourly sync or **Sync now**. The UI polls stored revisions every 15 seconds by default.
- **Grounded Rovo agent.** **VIGIL Integrity Analyst** declares `rovo:agent` with five read-only actions: get findings, explain a finding, trace evidence, list coverage gaps and suggest questions. It reads Live findings only, cites returned record keys, versions and reason codes, and never chooses a verdict or holds write authority.
- **Human accountability.** Reviews are server-stamped, stored separately from verdicts and protected by atomic conditional writes. They record responsibility without changing the deterministic result.

## Verification summary

Verification is reported from the 17 December 2026 technical report; details and caveats are in the [PDF](https://github.com/malakbassaam-hub/vigil-support/releases/download/v3.7.0-docs/VIGIL_Technical_Report.pdf).

| Area | Reported result | Scope |
|---|---|---|
| Unit and integration tests | 142 / 142 pass | Ledger, engine rules, graph, timeline, review semantics, exports, security adapters |
| Forge harness tests | 29 / 29 pass | Resolver and runtime behaviour with fake platform identities |
| Standalone browser checks | 65 / 65 pass | All eight views, shared context, reviews, exports, responsive layout |
| Focused browser regressions | 17 / 17 pass | Resize, why-outcome wording, review drafts, access revocation, namespace isolation |
| Strict types, builds, package and lint | Pass | Standalone and Forge builds, package startup and content checks, environment-specific Forge lint |
| Author-written benchmark | 261 cases; 22 rule mutants; 120 / 120 overlap states | Demonstrates rule sensitivity; not independent industrial validation |
| Genuine Atlassian platform checks | Observed passes with disclosed gaps | Jira, JSM and Confluence ingestion, automatic verdict transitions, expiry, revocation, coverage omission, hostile-content handling, concurrent reviews and native Rovo on fictional test records |
| Production and distribution | Deployed 16 December 2026; distribution verified 17 December 2026 | Forge release 2.0.0 installed on the authorised site; signed distribution link and landing page checked |

### Limits and responsible-use notes

- **Not tested:** installation on a second independent clean site; a real second non-administrator user; multi-site tenant isolation; quota/load/long-running soak; very large ledgers; real midnight expiry; backup/restore; and the brand-new project branch of the optional judge setup utility.
- **Production Rovo** was exercised on the authorised production site with fictional QA records. The in-app Rovo Intelligence preview is deterministic and does not call Rovo.
- **Benchmark and verification** were authored by the project owner. VIGIL is not independently certified or audited.
- **Not a safety system:** VIGIL does not control equipment, authorise work, certify safety or replace a qualified human review. Supported means visible records satisfied the declared rules at a point in time. Undetermined and Unsupported do not prove a hazard.
- **Hosting dependency:** Atlassian Forge hosting is used. Billing and entitlement details are managed by the owner and are not published here.
- **No Terms of Service** was provided at distribution time. Do not enter sensitive personal information into free-text review fields.

## Data, privacy and security

- **Data read:** Jira and JSM issue keys, summaries, types, statuses, dates, labels, typed attributes, links, assignee display names and Atlassian account IDs, plus Confluence page identifiers, titles, versions, timestamps, labels and restriction metadata. Review text and dispositions are stored separately.
- **Where:** Forge-hosted Key-Value Store and runtime logs within the Atlassian platform. There is no VIGIL-operated backend server and no external egress configured in the Forge app.
- **Permissions:** VIGIL reads what the signed-in user can already see. Interactive reads recheck source permissions and filter retained data. On source revocation, affected outcomes abstain and no-longer-visible titles and identifiers are removed from views, exports and Rovo answers while the append-only ledger remains intact.
- **Rovo:** Native Rovo processing is governed by the customer's Atlassian terms and AI settings; Atlassian may use additional model providers. AI answers can be wrong and require human verification.
- **Retention:** The ledger, reviews and configuration have no automatic age-based expiry inside VIGIL. Uninstalling is subject to Atlassian's Forge storage lifecycle; exports and Rovo chat history follow separate rules.
- **Full notice:** <https://malakbassaam-hub.github.io/vigil-support/privacy/>

## Repository scope and support

This is the public support and documentation repository for VIGIL. It contains no application source code, no build output and no private operational data. The application source remains in a private repository.

For support, open a [GitHub Issue](https://github.com/malakbassaam-hub/vigil-support/issues). Include only a concise problem description, product/environment names and redacted steps. Do not post credentials, tokens, personal information, private site contents or raw evidence exports. For a security or privacy matter, ask for private follow-up and wait for an approved private channel before sharing sensitive details.

## Documentation

- [`docs/JUDGE_GUIDE.md`](docs/JUDGE_GUIDE.md) — installation, no-setup synthetic walkthrough, optional live-data steps, Rovo and troubleshooting
- [VIGIL — Technical Documentation v3.7.0](https://github.com/malakbassaam-hub/vigil-support/releases/download/v3.7.0-docs/VIGIL_Technical_Report.pdf) — the approved 15-page technical report dated 17 December 2026
- [v3.7.0 release assets](https://github.com/malakbassaam-hub/vigil-support/releases/tag/v3.7.0-docs) — PDF, public evaluation package and checksums
- [Support site](https://malakbassaam-hub.github.io/vigil-support/support/) — install link and quick-start guide
- [Privacy notice](https://malakbassaam-hub.github.io/vigil-support/privacy/)

### Note on the dated technical report

The technical report is the approved snapshot of 17 December 2026. Statements in it that the public video and Devpost submission were still pending describe that snapshot: the owner subsequently published the video and submitted the Devpost entry. The report remains the authoritative account of the build and verification evidence as of 17 December 2026.

## Credits

Designed, built and verified by **Malak Abdulghani** for Codegeist 2026, Apps for Specialized Industries. All scenario records, sites, assets and people in the synthetic demo are fictional. Source code, interface graphics, the isometric scene, icons and visual identity are original work authored for VIGIL.

Demo video music: **"Catalyst" by Scott Buckley** — <https://www.scottbuckley.com.au/library/catalyst/> — licensed under CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>). Edits: later source entry at 76 s; one equal-power overlapping thematic edit from 80 s; EQ, manual automated scene-level levels and fades. No pitch, time-stretch or speed change.
