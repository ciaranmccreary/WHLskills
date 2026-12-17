# WHL Reporting Skill Library — V1.1

Prepared 17 December 2026. Canonical reporting rules: WHL-000 V1.8.

## Install local storage
Extract the V1.1 ZIP into the existing WHL folder (not into a second Skills folder). The archive contains only `Skills/`; it does not contain passwords, API keys, executables, or replacement configuration files. Existing DAB/tunnel files and launcher remain unchanged.

Expected location:
`C:\Users\cbmccreary\Documents\Codex\2026-12-17\new-chat-3\work\WHL\Skills`

| ID | Folder | Purpose |
|---|---|---|
| WHL-000 | WHL-000-Global-Reporting | Canonical reporting rules |
| WHL-001 | WHL-001-Personnel-Hours | Individual booked hours |
| WHL-002 | WHL-002-Project-Hours | Project analysis |
| WHL-003 | WHL-003-Weekly-Manpower | Weekly active username trends |
| WHL-004 | WHL-004-Personnel-Allocation | Actual booked allocation |

## How to use
These are Markdown skill source files with name/description frontmatter. Local storage is not installation into ChatGPT: the WHL MCP connection exposes data, not arbitrary local files. In the current conversation, the rules are already established. For a new chat, provide the relevant SKILL.md and WHL-000 (or make them available through an approved skill/plugin deployment). The existing WHL MCP connector must be available and the local launcher running. Example: “Using WHL-000 and WHL-002, run an annual project report for Intel TI-FXX.”

For permanent discovery, package the skills with a supported plugin/skill deployment mechanism, ensuring the shared WHL-000 is accessible to every reporting skill. This archive is not a deployable plugin manifest; it does not modify the existing connector. If a target validator requires the folder to match the lowercase skill name, copy/rename folders for deployment and adjust shared-file references. Keep this local structure as the canonical source. See https://developers.openai.com/plugins/build/skills .

## V1.1 change (17 December 2026)
Staff holidays are identified by exact `workpack_tool_ID` = `01_HOL - STAFF` (mapped to `ToolID` in the current MCP view). Retain these valid bookings in total logged hours and the original project/status allocation. Separately report staff holiday minutes/hours, distinct booking dates with positive staff holiday minutes, and other booked hours = total valid minutes minus staff holiday minutes. Break down holidays by month and project where relevant. Identify staff holiday hours/dates falling on statutory Irish public holidays and on other dates; public-holiday hours and staff holiday hours overlap and must never be added together. Do not equate distinct dates to full-day entitlement or assume non-public-holiday staff holiday bookings are a particular leave subtype without confirmation. Do not call other booked hours productive work or verified attendance. The existing `00_HOL - CONTRACTOR` exclusion remains unchanged.

## Acceptance checks
- 4–10 Dec 2026 is the previous completed week as of 17 Dec 2026; 11–17 Dec is current.
- Include all statuses; exactly exclude `00_DOUBLE ERROR` and `00_HOL - CONTRACTOR`. Preserve null IDs and flag them. Test source mapping of ToolID before production sign-off.
- Weekend/public holiday overlap: 26 Dec 2026 is Saturday and a statutory holiday. Count its hours once in the additive day breakdown and disclose overlap. Do not infer actual working vs holiday entitlement.
- Sentinels: clock-in `1970-01-01T00:00:01.000Z`; clock-out `1970-01-01T23:59:59.000Z`. When both occur count one affected booking, flag both. If fields absent show unavailable.
- Historical live benchmark (not a fresh result): Intel TI-FXX, 12 Dec 2025–10 Dec 2026: 4,933,027 valid booked minutes = 82,217.1167 h; status minutes 0: 265,547; 1: 5,280; 2: 4,662,200. Live values may change with corrections. Reconcile in minutes.
- For a person booked across two projects, count once in cross-project weekly manpower. Positive-net booked-hours definition is proposed, not yet user-confirmed. Do not treat usernames as employee IDs.
- If schema or connectivity fails, report exact safe error; no invented totals.

## Outstanding dependencies / decisions
1. Confirm ToolID maps to workpack_tool_ID in source view. It was used in the live test.
2. Expose clock-in/out fields through read-only MCP; actual aliases to be confirmed after discovery.
3. `01_HOL - STAFF` is confirmed as staff holiday days. Other leave codes, contractual hours and overtime thresholds remain unconfirmed.
4. Confirm WorkDate storage semantics before applying DST conversion; current known example uses midnight UTC date literals.
5. Confirm active-manpower definition and optional activity normalization. WHL-001/003/004 are authored workflows, not independently end-to-end tested against live data; WHL-002 was previously exercised, not re-tested from these files.
6. Integrate with supported ChatGPT skill/plugin deployment and test in a new conversation. No deployment has been performed.

Maintain WHL-000 as the single authoritative global rule file. Increment its version when rules change; review dependent skills and acceptance tests. Keep credentials outside this library.
