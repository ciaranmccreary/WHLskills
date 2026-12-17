---
name: whl-001-personnel-hours
description: "Report live WHL+ hours for a named person or username over a specified period, including status and calendar breakdowns."
---

# WHL-001 — Personnel Hours
Version: 1.1 | Requires WHL-000 V1.8

Read `../WHL-000-Global-Reporting/SKILL.md` first and apply all its rules. If the canonical rules are not accessible, disclose that and obtain them before claiming compliance.

## Inputs
Personnel name or WHL username; requested period (default: last completed Friday–Thursday week if omitted; disclose default). Optional project or activity filter.

## Workflow
- Discover schema; resolve the exact WHL username, using minimal lookup scope. Do not assume two similar names are one person. If supplied name has no match, do not interpret as zero hours until identity is resolved. Avoid exposing unrelated users.
- Apply date range, personnel and optional scope, then global exclusions. Aggregate BookedMinutes by StatusCode and separately by WorkDate. Reconcile sums. For requested project detail, group by ProjectName and StatusCode. Identify annual leave only using confirmed codes.
- Flag weekend and public holiday bookings, missed clock-in/out if fields available, and manual-entry/correction details if requested. No clock data means unavailable.

## Staff holiday reporting
Apply the confirmed staff holiday rule in WHL-000 V1.8. Report holiday hours and distinct positive holiday booking dates separately, including the statutory-public-holiday overlap and other booked hours. Retain all valid holiday hours in the original totals. Do not assume entitlement or actual attendance.

## Output
Person/displayed username, date range and data source; total logged hours; status table (0/1/2 and any unknown); standard day, weekend and holiday hours; leave if classifiable; exception note and exclusions. For a weekly report, show daily or project breakdown when requested. A verified absence of matching bookings is not proof the person did not work.

Example: “Run WHL-001 for Ciaran McCreary for last week.”
