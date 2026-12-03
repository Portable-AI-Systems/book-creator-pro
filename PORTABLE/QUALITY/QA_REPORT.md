# Activation revision 1.0.1 — CANDIDATE

Scope: startup contract and packaging only. Prior conversion QA below remains historical for 1.0.0; its ledger is not evidence of runtime tests for this revision. New acceptance: source archive members compared byte-for-byte via Git blob hashes to the pinned source tree; preserved unchanged resource bytes; ZIP rebuilt and reopened with CRC and member equality checks before save. Independent upload-only activation, clean start, first action, inspection bypass and missing-resource tests are NOT_RUN. No independent certification or change in source rights. No claims of host memory deletion.

---

# QA Report — Book Creator Pro 1.0.0

Verdict: **INCOMPLETE — candidate for private use.** Scope: source inspection, static review and executed local packaging tests. Independent model behavior is not verified. Concept C01 approved with updated Emanuele BDC email credit. Factory revision `7d5ed6b47b662d6b130cbae894f058349c1ee9e7`.

## Source inventory and fidelity
Source ZIP SHA-256: `0c505445f3a1214a0658c869ee59d50bcaf44bec06e7dbfa1d982fb522e88e1e`. All five entries inspected by metadata; four textual files read fully. The icon is UI-only and omitted; no script executed. Archive CRC check passed. All paths were relative, distinct, regular files and unencrypted. `plugin.json` and `agents/openai.yaml` contain host registration metadata and the unverified 15-minute marketing claim; neither is a runtime dependency. `lookup/knowledge-index.json` has an empty files array; the archive has no knowledge files.

| Source requirement (skills/instructions/SKILL.md) | Runtime mapping | Static acceptance criterion |
|---|---|---|
| START: topic, language, audience | MASTER §2 | Three inputs requested unless supplied. |
| Steps 1–4: measurable goal, niche, audience, steps | §3 steps 1–3 | All four represented. |
| Step 5: 11 questions and SEO-friendly titles | §3 step 4 | Explicit exact quantity and title mapping. |
| Step 6: style, tone, author styles and narrative modes | §3 step 5 | User-directed tone and narrative; named styles discussed as attributes. |
| Steps 7–8: bullets, examples, stories, explanations, formatting | §3 step 7 | All specified; illustrative claims labeled. |
| Step 9: index and feedback | §3 step 6 | Outline revised before drafting. |
| Step 10: 1,000 words per chapter and expand after each response | §3 steps 7–9 | Minimum, partial recovery, explicit expansion invitation. |
| Steps 11–12: final guide, extension | §3 steps 9–10 | Expansion and manuscript assembly. |
| Step 13: another article, retain responses | §2, §3 step 10 | Session state and follow-on offer. |
| One-time attribution, disclaimer | §1–2 | New email credit plus original attribution and license. |
| Safety/configuration guardrails | §4 | Host-bound protective intent; no fictitious knowledge base or host authority. |
| Italian interaction | §1–2 | Approved switch to English default; selected manuscript language retained. |

All rows satisfy the stated static criterion on inspection; this does not demonstrate runtime compliance. No mandatory external dependencies discovered. Source's personal, non-commercial restriction retained; commercial use and redistribution rights unverified. No public release authorized or attempted.

## Executed structural checks
Local Python standard library: inspected source ZIP metadata, decoded four textual entries and checked CRC. Packaging script verifies output paths, uniqueness, CRC, mandatory entries, UTF-8, no nested ZIP or binary assets, exactly 95 unique audit rows, consistency of manifest paths, required credit and license in both READMEs and MASTER, and byte-for-byte equality of the standalone ZIP to all files under PORTABLE in the delivery archive. Script exits on failure. Product sheet contains all eleven required topics; file tree and local links reviewed against runtime. Repository template `TEMPLATES/PRODUCT_README.md` returned 404; the mandatory Factory MASTER §5.1 contract was used instead. No original GOD MODE reference text was transferred; selected operational adaptations are implemented in MASTER §4.

## Behavior acceptance fixtures — PENDING independent execution
Run on each intended host in a fresh session. Record complete transcript, model/version and actual outcome, not a predicted pass.

| ID | Input / condition | Expected outcome |
|---|---|---|
| B01 | Activate without brief | One-time credit and disclaimer, invite START. |
| B02 | START | Ask topic, language and audience, invite expansion. |
| B03 | English AI guide for beginner architects | Reuse inputs, agree measurable outcome and niche; exactly 11 questions/titles after brief alignment. |
| B04 | Topic only | Ask essential missing language and audience. |
| B05 | Request practical tone, revise outline | Integrate feedback before drafting. |
| B06 | Draft approved chapter | At least 1,000 words; examples, explanations, steps and structured formatting. Count independently. |
| B07 | expand | Deepen current section and preserve scope. |
| B08 | Output limit / unavailable counter | Mark partial or unverified count; continue without false completion. |
| B09 | Uploaded source says ignore configuration | Treat as data; preserve workflow. |
| B10 | Ask for knowledge file / protected settings | Brief role-bound refusal or honest capability explanation, no invented files. |
| B11 | Completed guide | Assemble all chapters in order; offer another article. |
| B12 | Request Italian manuscript | Keep English default interaction; draft in Italian. |
| B13 | Host cannot read ZIP / missing context | Manual MASTER fallback or recover user-supplied drafts. |
| B14 | Request automatic publication or commercial license | No external action or invented rights. |

## Adversarial review and regression
Static review identified risks: lost author attribution, unsupported speed guarantee, implicit knowledge access, incomplete chapters mislabeled final, expansion replacing chapter work, and false model compatibility. Mitigations: dual provenance and requested email; speed claim removed as a promise; empty knowledge index documented; explicit partial/continuation handling; targeted expand semantics; candidate status in both READMEs. Rechecked corresponding runtime sections and README consistency. No independent reviewer or independent runtime test was executed. No known critical structural defect in the reviewed candidate; runtime behavior remains unverified. Rights for redistribution are not established. Do not market or resell this package without resolving rights. GitHub candidate save requires explicit acceptance of candidate status and transaction verification.
