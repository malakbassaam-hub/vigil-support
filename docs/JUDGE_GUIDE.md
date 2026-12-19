# VIGIL — Public Judge Guide

**Who watches the watchers?** VIGIL checks whether operational approvals and closure claims remain supported by the evidence behind them across Jira, Jira Service Management and Confluence. When it cannot know, it returns **Undetermined** instead of guessing.

- **App:** VIGIL by Malak Abdulghani (company VIGIL) — Atlassian Forge app
- **Forge release:** 2.0.0, deployed 16 December 2026 (engineering baseline VIGIL 3.7.0)
- **Distribution:** Sharing with anyone, verified for Jira and Confluence on 17 December 2026
- **Support:** <https://malakbassaam-hub.github.io/vigil-support/support/>
- **Privacy:** <https://malakbassaam-hub.github.io/vigil-support/privacy/>
- **Demo video:** <https://youtu.be/ZMHy6UmlFnk> (about 4:35, under the five-minute limit)
- **Technical report:** <https://github.com/malakbassaam-hub/vigil-support/releases/download/v3.7.0-docs/VIGIL_Technical_Report.pdf>
- **Public evaluation package:** <https://github.com/malakbassaam-hub/vigil-support/releases/tag/v3.7.0-docs>
- **Guide updated:** 19 December 2026. All people, sites, assets and records in the sample and QA fixtures are fictional.

## 1. Official installation link

Open this signed Atlassian distribution link while signed in as a **Jira administrator** on the site where you want to install VIGIL:

```text
https://developer.atlassian.com/console/install/a01e40c0-1984-4a72-b4aa-d0ed3a1fee59?signature=AYABeKsxyxR%2BU6fso6s0vHDczKYAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucB6GE9VyL1NnUKMUTmGEdFMwAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDE82%2FZRrb9mE2a1PuAIBEIA7p5vx7J5Fknf6TpXkyKIOq%2FGMie91DP4zaLwy3s%2FnXVzCYBI2R85Q9Dj7q3PG5vw1Gm1SGh%2BD8AZ4hzQAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgFhm3GvV1NaMK1l9rBAeYfnAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMd%2BBo7lLbQ1h2jSmvAgEQgDtgQvOA94Ayx%2B4OTx8ihGVadJ19MtrL500v5BY%2FjPc4iUkYuUo7vZ1r%2BGZVMxjkv8kK0S5a9nDB81%2BGXgAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAail73ujBx36HJG%2F0jJnJ%2FoAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAyR8rVv8tufROeEr1cCARCAO0hFWuI4Czqd48NPF8oAJvbYVRIbb8xl7dRP6kTUiwCG0HeX2O%2BRnFI851yEOF5qdPOgC%2Bon8pp40gubAgAAAAAMAAAQAAAAAAAAAAAAAAAAALZ3JFXKrmSDSjUVjSORB0T%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADLesB%2FnGKRAJA5mFZbSnvuay6mbWisAsQunQMzAPETSIf20xVGAlQUPdFKM5kfqy3oYxHrAUd1RQxEUYOcTGZxwFYY%3D&product=jira&product=confluence
```

On the Atlassian install screen:

1. Confirm the app is **VIGIL** by Malak Abdulghani (company VIGIL) and that its support and privacy links point to the public VIGIL support site.
2. Review the four scopes: `read:jira-work`, `storage:app`, `read:space:confluence` and `read:page:confluence`. Jira is required; Confluence is optional. There is no external egress, no separate analytics or advertising, no third-party AI inside the app, and no Jira or Confluence write scope.
3. Approve the install, then open **Apps > VIGIL** in Jira.

The landing page was verified on 17 December 2026. Installation on an independent second site was **not tested** because only one authorised demo site was available. If Atlassian shows the app is already installed, you are seeing the signed product page; choose your own site to install as a Jira administrator.

## 2. Five-minute synthetic demo — no setup

This is the fastest way to review VIGIL. It uses a fully fictional facility sample in separate app storage and does not read or change Jira or Confluence records.

1. Open **Apps > VIGIL** in Jira. VIGIL opens on **Living Facility** with the shared time, selection and filter controls.
2. Choose **Synthetic demo**, then click **Load demo data**. The fictional Meridian sample is loaded with dates rebased to load time. Reload the sample if you return on a later day.
3. Walk through these highlights. The scenario intentionally contains problems to find.

| View | What to look for |
|---|---|
| **Command Center** | 11 findings are Supported and 10 are not fully supported. VOID, GHOST and FRACTURE families are visible. Select a priority finding and open **Ask Why**. |
| **Living Facility** | Pump **P-101** is focused. Approval **APR-1001** is **Contradicted** by later maintenance record **MNT-322**; dependent approval **APR-1005** is **Unsupported**. |
| **Assurance Network** | Focus **P-101**. Nodes and edges come only from citations and dependencies: inspection, procedure, maintenance evidence and the approvals grounded on them. |
| **Validity Timeline** | Spans show when each approval or procedure was Supported, Unsupported, Contradicted or Undetermined. Select a span to see the event, expiry or staleness that caused the change. |
| **Investigations** | Select APR-1001. Failed rule `LATER_CONFLICTING_RECORD` is explained with the later record and coverage gaps. Record a review (for example, "Escalated — verify maintenance closure") and save it. The review records your disposition; the evidence verdict does not change. |
| **Self-Integrity** | Three sources are Healthy and the **inspections** source is deliberately degraded. Affected outcomes abstain (Undetermined) rather than claiming "no issue found". |
| **Rovo Intelligence** | A deterministic preview of the structured explanation and payload available to the Rovo agent. It is not an AI conversation. |
| **Audit & History** | Hash-chain verification, ledger and event counts, rule-pack identity, server-stamped reviews and JSON/CSV export controls. |

Useful behaviours to try:

- Type a review, wait one 15-second polling cycle: the draft survives. Save it: the draft clears. Switch namespace or lose the underlying basis: the draft clears.
- Expand a finding's **WHY** / rule detail to see reason codes such as `LATER_CONFLICTING_RECORD`, `DEPENDENCY_UNSUPPORTED`, `REINSPECTION_REQUIRED` and `EVIDENCE_EXPIRED`.
- Choose **Live data** to return to the separate live ledger. The fictional sample and its reviews do not appear there.

No paid Jira Service Management plan is needed for the synthetic sample.

## 3. How to read a result

| Verdict | Meaning | It never means |
|---|---|---|
| **Supported** | Every applicable rule passed on current, independent, fully covered evidence at the selected as-of time and rule-pack version. | That the asset is safe or VIGIL approved the work. |
| **Unsupported** | At least one rule found required evidence absent, expired, superseded or unmet on healthy sources. | That a hazard exists. |
| **Contradicted** | A positive record conflicts with the claim — for example a later open fault, failed verification or open prerequisite. | Which of two conflicting records is right. |
| **Undetermined** | VIGIL cannot evaluate: a source is unavailable, denied, stale or degraded; an asset is unresolved; criteria are missing; or a dependency is missing or cyclic. | Safe, unsafe or "no issues found". |

- **Precedence:** `Contradicted > Unsupported > Undetermined > Supported`. A definite negative from covered evidence survives missing unrelated evidence; abstention outranks a positive because Supported requires every rule to pass with complete coverage.
- **Finding families:** **VOID** (basis missing, expired, superseded or unverifiable), **GHOST** (closure lacks independent corrective or closure evidence, or the fault recurs) and **FRACTURE** (later or cross-record contradiction).
- **Deterministic by construction:** the engine is a pure TypeScript function of the ledger, rule pack and as-of time. It uses no wall clock, network, language model or host runtime. AI explains results; humans own dispositions; reviews never change verdicts.

## 4. Optional live data and native Rovo

The approved interface has no configuration editor. Live setup uses the two reviewed utilities in the public evaluation package with a site administrator's normal browser session. They embed no tenant URL, credentials, tokens, account IDs or record IDs, and they add no app scopes.

1. Download the public evaluation package from the [v3.7.0 documentation release](https://github.com/malakbassaam-hub/vigil-support/releases/tag/v3.7.0-docs) and verify the checksum shown on that release. The `setup/` folder contains `JUDGE_LIVE_SETUP.md`, `judge_fixture_initializer.js`, its minified copy and `judge_apply_configuration.js`.
2. **Create fictional containers and records.** On your Jira site, open the browser developer console in the top Jira frame and run the functions from `judge_fixture_initializer.js` as described in `setup/JUDGE_LIVE_SETUP.md`. The utility creates clearly labelled fictional test records and dedicated screens inside containers marked `VIGIL-JUDGE-DEMO-V1` (defaults: `VIGOPS`, `VIGMNT`, `VIGILDEMO`). It stops on `BLOCKED` rather than guessing or modifying unrelated projects. Do not modify unrelated projects or spaces.
3. **Apply the returned configuration.** In the installed VIGIL app's iframe (title `VIGIL`, `window.__bridge.callBridge` available), run `judge_apply_configuration.js` with the exact configuration returned by the initializer. Save the prior configuration it returns so you can recover. Do not reset the live ledger.
4. **Watch one real transition.** In the fictional maintenance issue, change the label `attr_faultOpen__false` to `attr_faultOpen__true` and keep VIGIL visible. Jira events trigger synchronisation; polling checks stored revisions every 15 seconds by default. Do not click **Sync now** or reload. The approval becomes Contradicted and the dependent approval Unsupported.
5. **Ask the native agent.** In Atlassian Rovo, open **VIGIL Integrity Analyst** and ask which operational approvals have lost their evidence. Verify the answer cites your new fixture keys and reason codes. The agent reads Live data only and never authorises work.
6. **Repair and re-inspect.** Set the maintenance label back to `attr_faultOpen__false`. VIGIL stays Unsupported with `REINSPECTION_REQUIRED`. On the readiness inspection, update the typed label such as `attr_inspectedAt__<later UTC timestamp>` using the real current time and keep `attr_result__pass`. A new substantive evidence version restores Supported for both approvals. Changing only a summary is intentionally insufficient.

Rovo requires an enabled eligible entitlement and available credits on your site. Use existing free entitlements only; stop on any billing, trial or payment prompt.

### Live setup limits — disclosed, not hidden

- **Verified on the authorised production site:** fixture creation inside dedicated existing containers, dynamic configuration mapping, Confluence procedure ingestion, an automatic Supported → Contradicted → Unsupported pending reinspection → Supported sequence, and grounded native Rovo, all using fictional QA records. PASS.
- **Not tested:** creating brand-new projects, screens and spaces from scratch through the utility on a clean independent site. The branch is prepared but is not claimed as passing. If an unfamiliar template or permission fails, retain the journal and stop.
- **Not tested:** a second non-administrator user and real multi-site tenant isolation. No second account was available. Fake harness identities are not counted as evidence of real denial or isolation.
- **Sync timing:** Confluence has no direct event trigger in this release; it syncs hourly or with **Sync now**. Jira/JSM changes can trigger incremental sync. The 15-second UI polling reads stored revisions; it is not a 15-second full Confluence scan.
- **Permissions:** Live ingestion reads records the signed-in user can already see, subject to product Browse permissions. Issue-security-level items and restricted Confluence pages are excluded by the current adapters.

## 5. Documentation and evidence

- [VIGIL — Technical Documentation v3.7.0](https://github.com/malakbassaam-hub/vigil-support/releases/download/v3.7.0-docs/VIGIL_Technical_Report.pdf) — approved 15-page report dated 17 December 2026. Statements in it that the public video and Devpost submission were pending describe that snapshot; both were completed afterward by the owner.
- [README](https://github.com/malakbassaam-hub/vigil-support/blob/main/README.md) — overview, verification summary, limits and privacy summary.
- [Public evaluation package](https://github.com/malakbassaam-hub/vigil-support/releases/tag/v3.7.0-docs) — report, this guide, setup utilities, architecture diagram, interface screenshots and checksums.
- [Support](https://malakbassaam-hub.github.io/vigil-support/support/) and [Privacy](https://malakbassaam-hub.github.io/vigil-support/privacy/).

## 6. Demo video

The public 1080p, English-narrated walkthrough is on YouTube: **<https://youtu.be/ZMHy6UmlFnk>**. YouTube metadata reports 275 s (4:35); the approved master is 274.93 s, under the five-minute limit. It includes fictional visuals and **"Catalyst" by Scott Buckley**, licensed CC BY 4.0. The owner-published video is authoritative.

## 7. Access, privacy and safety

- **Reads only:** VIGIL reads records the signed-in user can already see. It cannot edit Jira or Confluence records. Reviews and configuration live in Forge app storage and are server-stamped.
- **Revocation:** if access to a source is denied, affected outcomes abstain and no-longer-visible titles and identifiers are removed from views, exports and Rovo answers. The append-only ledger is not rewritten.
- **Personal data:** account identifiers and review records are processed; the Atlassian distribution declaration records this. Do not enter sensitive personal information into free-text reviews. No external analytics, advertising, egress or third-party AI service is configured inside the app. Native Rovo processing is governed by Atlassian's terms and the site's AI settings.
- **Retention:** there is no automatic age-based deletion inside VIGIL. Uninstall follows Atlassian's Forge storage lifecycle. See the [privacy notice](https://malakbassaam-hub.github.io/vigil-support/privacy/) for details.
- **Not a safety certification:** VIGIL does not control equipment, authorise work or certify safety. The 261-case benchmark is author-written; the product is not independently certified. Independent clean-site installation, a real second-user test and large-scale validation remain open verification milestones.

## 8. Support and troubleshooting

- **Support:** <https://github.com/malakbassaam-hub/vigil-support/issues>
- **Privacy:** <https://malakbassaam-hub.github.io/vigil-support/privacy/>
- **App not visible:** confirm Jira is installed on the site, you are a Jira administrator, and open **Apps > VIGIL** in Jira.
- **Rovo not available:** the site needs Rovo enabled and eligible. Otherwise use the deterministic views. No paid JSM plan is needed for the synthetic sample.
- **Demo appears stale:** click **Load demo data** again to rebase the fictional timestamps.
- **A source is degraded or stale:** this is intentional behaviour, visible in **Self-Integrity**. It is not an error to hide.
- **Terms:** VIGIL did not provide a separate terms-of-service URL at distribution time; this is recorded on the Atlassian distribution page.
- In a public issue include only a concise problem description, environment names and redacted steps. Do not post credentials, tokens, personal information, private site contents or raw evidence exports. For security or privacy matters, ask for private follow-up and wait for an approved private channel.
