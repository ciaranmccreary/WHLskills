---
name: whl-003-weekly-manpower
description: "Analyse weekly active WHL+ usernames, booked hours and resource trends by project using Friday–Thursday reporting weeks."
---

# WHL-003 — Weekly Manpower Report
Version: 1.1 | Requires WHL-000 V1.8

Read `../WHL-000-Global-Reporting/SKILL.md` first and apply all its rules. If unavailable, obtain it before claiming compliance.

## Inputs
Date range (default last completed reporting week); optional project(s), personnel or activity scope. State any defaults. For a trend, include all weeks and clearly mark partial weeks.

## Workflow
- Discover schema and apply global filters. Group `BookedMinutes` by WorkDate, Personnel, ProjectName and StatusCode (or narrower separate queries if required). Page fully; use aggregate data rather than raw bookings. Roll up to Friday-start weeks. For large periods split into nonoverlapping weeks, retaining consistent filters.
- Active manpower = distinct nonblank WHL usernames with net positive valid booked minutes in each week and scope. This is a proposed reporting definition; identify it as such. Show usernames with valid records but zero/negative net hours separately when material. Leave-only bookings may count under this definition; distinguish work-only manpower only when leave classifications are confirmed.
- Count each username once per project/week and once across all projects/week for organisation-level totals. Never sum project counts to obtain total unique personnel. Use actual distinct counts rather than assuming WHL usernames are unique employees. No FTE calculation without agreed working hours/rosters.
- Aggregate total and status hours, weekend/public holiday hours and distinct positive-hours usernames on those dates. A person may appear in multiple day-type counts; do not add them as unique headcount. Keep calendar-hour buckets mutually exclusive per global rule. Report leave and clock exceptions where supported.
- For a multiweek view calculate average active usernames and weekly hours over included weeks (including verified empty weeks), plus peak values and week dates. Separate missing/incomplete data from zero.

## Staff holiday reporting
Apply the confirmed staff holiday rule in WHL-000 V1.8. Report holiday hours and distinct positive holiday booking dates separately, including the statutory-public-holiday overlap and other booked hours. Retain all valid holiday hours in the original totals. Do not assume entitlement or actual attendance.

## Output
One row per project/week with start and end dates, active usernames, status 0/1/2 hours, total hours, weekend and holiday hours; optional calendar personnel counts; overall deduplicated totals; trend/peak and notes. No capacity, staffing requirement or overtime claim without additional input.

Example: “Run WHL-003 for Intel TI-FXX over the last 12 completed weeks.”
