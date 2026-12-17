---
name: whl-004-personnel-allocation
description: "Show how booked WHL+ hours for specified personnel are distributed across projects, activities or workpacks over a defined period."
---

# WHL-004 — Personnel Allocation
Version: 1.1 | Requires WHL-000 V1.8

Read `../WHL-000-Global-Reporting/SKILL.md` first and apply all its rules. If unavailable, obtain it before claiming compliance.

## Inputs
Named personnel or specified project/team scope; period (default last completed WHL week); optional activity or workpack breakdown. State defaults. Resolve exact usernames or project names without guessing.

## Workflow
- Discover schema; filter the requested population and period plus global exclusions. Aggregate BookedMinutes by Personnel, ProjectName and StatusCode. Use WorkDate grouping separately for calendar analysis; use Activity, DetailActivity or ToolID if requested. Fully paginate and reconcile totals.
- For each person compute project allocation percentage = project valid minutes / person's valid minutes across the stated reporting scope × 100. If filtered to one project, label denominator as filtered scope and do not call this overall allocation. If denominator is zero or negative, percentage is not meaningful; mark unavailable. Preserve unassigned/null project categories.
- Include totals by status, weekend/public holiday logged hours, leave and clock exceptions if available. If an individual is split across projects, count only once in overall distinct username totals. Avoid presenting unrelated personal details.
- Actual booked allocation is retrospective, not planned assignment, future availability, utilisation against capacity or verified attendance. Do not infer any of those without a separate approved data source.

## Staff holiday reporting
Apply the confirmed staff holiday rule in WHL-000 V1.8. Report holiday hours and distinct positive holiday booking dates separately, including the statutory-public-holiday overlap and other booked hours. Retain all valid holiday hours in the original totals. Do not assume entitlement or actual attendance.

## Output
Personnel and period; table of projects, hours by status, total hours and percentage of scope; total row; optional activity/workpack detail, calendar and exception notes. For a group, show one summary row per username and drill-down only as needed.

Example: “Run WHL-004 for David Murphy for the last four completed weeks.”
