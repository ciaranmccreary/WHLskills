---
name: whl-002-project-hours
description: "Summarise live project hours, weekly and monthly trends, status, activities, workpacks and calendar exceptions for a named WHL+ project."
---

# WHL-002 — Project Hours Analysis
Version: 1.1 | Requires WHL-000 V1.8

Read `../WHL-000-Global-Reporting/SKILL.md` first and apply all its rules. If unavailable, obtain it before claiming compliance.

## Inputs
Exact project name (resolve ambiguity); reporting period (default: last 52 completed WHL weeks for an annual review; otherwise state selected period); optional personnel, activity or workpack filters.

## Workflow
1. Discover schema. Filter exact `ProjectName`, inclusive/exclusive dates and global exclusions. Aggregate BookedMinutes by StatusCode and WorkDate; reconcile the totals.
2. Roll daily minutes into calendar months and Friday–Thursday weeks. Mark incomplete first/last months and any incomplete weeks; calculate weekly averages using all weeks in scope, including verified zero-booking weeks. For a partial-week span, label average convention. Identify peak periods by unrounded minutes.
3. Count distinct Personnel and ToolID using same scope; label usernames and tool identifiers, not headcount of verified employees or completed deliverables. Exclude null identifiers from distinct counts and report missing IDs separately if material. Use positive-hours active usernames per week to derive weekly manpower (WHL-003). Do not compute productivity without completed quantities.
4. Group by Activity, DetailActivity or ToolID as needed. Preserve original names; a proposed VA/NVA/NNVA normalization may merge spelling variants only when documented, with raw categories available. Show unmapped categories. Compute activity shares using valid total minutes; no inference that classification equals measured productivity.
5. Split calendar hours; show leave/clock exceptions where available. Retrieve manual flag counts/hours only with verified flag semantics. Count exclusions separately if requested. Use pagination for any grouped results and reconcile breakdowns.

## Staff holiday reporting
Apply the confirmed staff holiday rule in WHL-000 V1.8. Report holiday hours and distinct positive holiday booking dates separately, including the statutory-public-holiday overlap and other booked hours. Retain all valid holiday hours in the original totals. Do not assume entitlement or actual attendance.

## Output
Executive KPI table (total, statuses and percentages, distinct usernames, distinct tools, weekly average and peak, weekend/public holiday hours); monthly breakdown; peak weeks; activity and optionally workpack breakdown; data quality/compliance notes. Include a chart only if requested/useful; plot exact computed values and label partial months. No employee rankings unless asked. Identify missing metrics, not invented zeros.

Example: “Run WHL-002 for Intel TI-FXX for the last year.”
