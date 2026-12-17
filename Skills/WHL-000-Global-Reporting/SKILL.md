---
name: whl-000-global-reporting
description: "Apply the mandatory WHL+ reporting rules before any personnel, project, manpower, allocation or data-quality report."
---

# WHL-000 — Global Reporting Rules

Version: 1.8 | Baseline: 17 December 2026 | Read-only

## Scope and precedence
Apply these rules to every WHL+ report. This file is the canonical shared standard. User-confirmed rules override proposed defaults. Do not silently override an exclusion or calendar definition. For an explicitly requested data-quality audit, excluded bookings may be quantified separately, never added to operational totals.

## Live source and field mapping
Use the WHL Reporting MCP connector. Call `describe_entities` first in the current session; only use discovered entity/field names. Current known entity: `PersonnelHours` (READ). Use `aggregate_records` for database-side totals and counts; use `read_records` only when necessary, select minimal fields, and page until complete. Never modify source records or request or store credentials.

| Business field | MCP field last observed | Notes |
|---|---|---|
| project_name | ProjectName | Exact stored project name |
| workpack_tool_ID | ToolID | Working mapping used in live test; confirm against source view |
| personnel | Personnel | WHL username, not unique employee ID |
| work date | WorkDate | Booking date, not clock timestamp |
| booking identifier | BookingID | Booking-level identifier |
| logged minutes | BookedMinutes | Authoritative numeric measure |
| booked hours | BookedHours | Rounded per booking; do not aggregate for totals |
| status | StatusCode | Use definitions below |
| activity | Activity | Preserve original values unless documented grouping |
| detail activity | DetailActivity | Preserve source values |
| manual entry/correction | ManualEntry / ManualCorrection | Validate flag encoding before filtering |
| first_clock_in_time | Not exposed in last live schema | Discover actual exposed name; do not guess |
| last_clock_out_time | Not exposed in last live schema | Discover actual exposed name; do not guess |

## Status code dictionary (confirmed)
- `0` = Unapproved Logged Hours.
- `1` = Approved Hours.
- `2` = Reported Hours.
- Total Logged Hours includes all three statuses after exclusions. Show each separately; do not imply that status 2 is status 1 or that reported hours are necessarily paid hours. Do not assign semantics to any other codes: show them separately as an exception, include their recorded minutes in the all-status total and flag the discrepancy.

## Calendar and periods (confirmed)
- WHL reporting week starts Friday and ends Thursday, inclusive; do not use ISO Monday–Sunday week numbers.
- Time zone and holiday calendar: Europe/Dublin, Republic of Ireland. Use the actual booking date and relevant year's statutory Irish public holidays; do not shift weekend public holidays to Monday unless a separately authorised company calendar explicitly requires it.
- Resolve relative dates using local date. This week = Friday–Thursday containing today; last week = prior completed Friday–Thursday. A week is completed once the following Friday begins. Default annual project review = last 52 completed WHL weeks (reporting convention, not a calendar year). If user asks calendar year or rolling 12 months, honour that instead and identify partial weeks/months.
- Display explicit inclusive start and end dates; for database predicates use start inclusive, next-day end exclusive. The observed WorkDate field accepted OData DateTimeOffset literals, e.g. `WorkDate ge 2026-12-04T00:00:00Z and WorkDate lt 2026-12-11T00:00:00Z` for 4–10 Dec 2026. Verify whether stored WorkDate is a date encoded at midnight UTC or an actual timestamp before applying DST conversion; never shift date-only labels. If it is a true instant, use correct Europe/Dublin local-midnight offsets.
- Include valid bookings on every calendar day. Separate mutually exclusive day buckets: public holiday (priority), other Saturday/Sunday, other Monday–Friday. Additionally disclose any weekend/public-holiday overlap and total weekend hours including that overlap if present. Never add overlapping subsets twice.
- Public holiday reference: Irish Workplace Relations Commission, https://www.workplacerelations.ie/en/what_you_should_know/public-holidays/ . Verify dates for every year covered. Good Friday is not a statutory Irish public holiday.
- Staff holiday classification (confirmed 17 December 2026): Staff holidays are identified by exact `workpack_tool_ID` = `01_HOL - STAFF` (mapped to `ToolID` in the current MCP view). Retain these valid bookings in total logged hours and the original project/status allocation. Separately report staff holiday minutes/hours, distinct booking dates with positive staff holiday minutes, and other booked hours = total valid minutes minus staff holiday minutes. Break down holidays by month and project where relevant. Identify staff holiday hours/dates falling on statutory Irish public holidays and on other dates; public-holiday hours and staff holiday hours overlap and must never be added together. Do not equate distinct dates to full-day entitlement or assume non-public-holiday staff holiday bookings are a particular leave subtype without confirmation. Do not call other booked hours productive work or verified attendance. The existing `00_HOL - CONTRACTOR` exclusion remains unchanged. Other leave codes, contractual hours and entitlements remain unconfirmed.

## Mandatory exclusions (confirmed)
Exclude bookings whose workpack_tool_ID is exactly `00_DOUBLE ERROR` or `00_HOL - CONTRACTOR`, irrespective of date, person, project or status. Use mapped `ToolID` if confirmed/available. Preserve null/blank IDs unless user defines additional exclusions; flag missing IDs separately. Example filter: `(ToolID eq null or (ToolID ne '00_DOUBLE ERROR' and ToolID ne '00_HOL - CONTRACTOR'))`. Apply identical filters to totals, counts, breakdowns, charts and distinct-username metrics. If exclusion cannot be applied, do not label any unfiltered figure compliant. Quantify excluded minutes separately where useful; do not delete data.

## Clocking exceptions (confirmed)
| Source field | Exact UTC sentinel | Classification |
|---|---|---|
| first_clock_in_time | 1970-01-01T00:00:01.000Z | Missed Clock-In |
| last_clock_out_time | 1970-01-01T23:59:59.000Z | Missed Clock-Out |
Flag either sentinel (equivalent UTC representations allowed). Flag both on the same booking as Missed Clock-In and Clock-Out. Do not infer actual clock time or derive duration from sentinels. Retain valid booked minutes subject to exclusions. Report distinct affected bookings by BookingID (in, out, both, unique affected); if counting person-days, label separately. Include username, WorkDate and booked hours when exception detail is requested. Missing fields mean unavailable, never zero. Null timestamps are not automatically these sentinels. Manual entry/correction flags may overlap; avoid adding overlapping counts.

## Calculation, retrieval and QA
1. Resolve exact scope and dates; use exact stored project and username. If name ambiguous, query only enough identity metadata to resolve it or request clarification. Never fabricate an email/username. Escape apostrophes in OData literals by doubling them.
2. Apply date, scope and mandatory exclusions consistently. Use OData `eq`, `ne`, `ge`, `lt`, `and`, `or`, `not` as supported. Do not assume unsupported pattern operators. Follow pagination cursors with identical filters and grouping.
3. Aggregate integer `BookedMinutes`; calculate hours = SUM(BookedMinutes)/60; round only final display to two decimals. Percentages use unrounded minutes and a stated denominator. Distinguish no matching rows, genuine zero, null/missing measure and unavailable data. Count rows when needed to distinguish these cases. No estimates substituted for live results.
4. Use group by StatusCode, WorkDate and other requested dimensions; where grouped date rows are needed, roll up locally to Friday–Thursday or calendar months without rounding intermediate values. Distinct Personnel counts are usernames, not verified unique employees; do not sum distinct counts across weeks or projects to get unique overall count. Count positive-hours usernames separately if describing active manpower; disclose zero-only or negative-net cases. Tool counts are unique recorded identifiers, not necessarily completed tools.
5. Reconcile all mutually exclusive breakdowns against the raw total minutes; disclose any rounding differences. Keep unknown/null category rows visible. If grouping or pagination fails, mark that metric incomplete; do not present partial results as complete. Avoid publishing other personnel's details when only a single person's report was requested.
6. State source, retrieval date, explicit reporting period, filters/exclusions, statuses, calendar hours and limitations. Note weekend/public-holiday working or logged hours even when zero (if verified). Clearly distinguish raw booking totals from verified attendance, productivity, overtime and payroll.
7. On MCP errors, report the exact non-secret error and what could not be retrieved. No fabricated numbers. Do not change database, connector, credentials or runtime configuration as part of reporting.

## Standard report note
All valid recorded hours in the stated period are included across statuses 0/1/2 and all calendar days. WHL reporting weeks run Friday–Thursday; Republic of Ireland public holidays and weekend hours are identified separately. `00_DOUBLE ERROR` and `00_HOL - CONTRACTOR` are excluded. Staff holiday hours (`01_HOL - STAFF`) are included in totals and separately disclosed; calendar public holiday hours may overlap. Clocking exceptions and other leave are reported where source fields and classifications permit. Hours are derived from booked minutes.
