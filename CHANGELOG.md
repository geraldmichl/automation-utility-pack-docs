# Changelog - Automation Utility Pack

## v1.0.0 - 2026-12-28
Initial Marketplace release built on Atlassian Forge (`nodejs24.x`, `arm64`, UI Kit) with no external network permissions declared.

- **Action #1 - Calculate Business Date:** Algorithmic public holiday presets (`AT`, `DE`, `DE-BY`, `CH`, `US-FED`, `UK-EW`, `WEEKENDS-ONLY`), multi-year support, optional shared Admin calendar lookup, and rule-level blackout dates.
- **Action #2 - Extract Structured Fields:** Deterministic `kv`, `regex`, and `jsonpath` extraction (up to 5 fields), Markdown pipe tables, fenced JSON blocks, and Jira `mailto:` markup unwrapping.
- **Action #3 - JQL Multi-Metric Rollup:** Paginated `POST /rest/api/3/search/jql` aggregation (count, sum, avg, min, max, group-by summary, threshold check, up to 2,000 issues).
- **Action #4 - Capacity-Aware Round-Robin Assigner:** Group and account ID rotation, `round-robin` and `least-loaded` strategies, open-issue caps, fallback handling, and automatic merge with central Admin Out-of-Office schedules.
- **Action #5 - Bulk Hierarchy Field Sync:** Direct children and 2-level tree field updates (`onlyIfEmpty`, `notifyUsers: false` default, up to 50 updates per run).
- **Jira Admin Settings Page:** Shared Holiday Calendars (max 25), central Out-of-Office Schedule (max 100, UTC), and Rotation Pool monitor/reset.
- **Structured Audit Log Diagnostics:** Validation and REST failures return readable messages directly to the Jira Automation Audit Log.