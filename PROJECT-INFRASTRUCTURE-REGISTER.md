# Universal Project Infrastructure Register

**Purpose:** Track the independent research repositories governed by the Universal Research Governance Protocol and verify their shared automation baseline.

**Last verified:** 2026-12-03 (project-local date)  
**Standard source-monitor cadence:** Every 15 minutes at :00, :15, :30 and :45 UTC  
**Repository visibility checked:** All three repositories listed below were returned as public by the connected GitHub integration.

## Active research projects

| Project | Canonical GitHub repository | Dropbox evidence root | Source monitoring | Status |
|---|---|---|---|---|
| Aniimo Research | https://github.com/Pheonnes/aniimo-research | Not verified in this register | 15-minute schedule active; workflow and data-validation runs verified successful after 15-minute rotation update | ACTIVE |
| My Hero Academia Research | https://github.com/Pheonnes/My-Hero-Academia-Research | `/My Hero Academia Research` (exact Dropbox folder recursively inspected; only the existing Paper foundation document, revision 4, present) | Cron `*/15 * * * *` and manual dispatch configured; project aligned to the universal 15-minute standard. Runs #2, #3, #4, #6, #8, #12, #13, and #14 (push-triggered) succeeded; latest run #14 logs verify 2/2 source checks and successful job completion. Runs #5/#7 failed stale-state rebases; runs #9/#11 failed on an undefined rotation-slot variable; #10 was cancelled. The workflow uses a concurrency group, latest-main checkout, and corrected 15-minute quarter-hour rotation. The user's project instruction requested a 30-minute cadence, which conflicts with the Universal Protocol and Bootstrap default; the current deployment remains at 15 minutes pending clarification. Six UNREVIEWED change events are preserved in change-log.jsonl. No scheduled-triggered run observed yet. | ACTIVE — 15-MINUTE CADENCE; SCHEDULED EXECUTION VERIFICATION PENDING |

## Governance repository

| Function | Repository | Monitoring |
|---|---|---|
| Universal governance and infrastructure standard | https://github.com/Pheonnes/universal-research-governance | No recurring source poll. This repository is the control plane; changes are versioned through GitHub commits. |

## My Hero Academia verification detail

- Dropbox root was recursively listed through all descendants with no further pages. It contains exactly one item: the existing project foundation Paper document, `My Hero Academia Research — Project Foundation & Research Architecture.paper`, read successfully at revision 4. No separate evidence exports, screenshots, source snapshots, or nested folders were present under this root at the time of inspection.
- The project's GitHub workflow is ACTIVE and declares cron `*/15 * * * *` plus manual dispatch.
- Runs #2, #3, #4, #6, #8, #12, #13 and #14 succeeded; all were push-triggered. Run #14 is the latest inspected success; its logs confirm 2/2 source checks succeeded, one content change was detected, and the monitor job completed.
- Runs #1, #5, #7, #9 and #11 failed; #10 was cancelled. The failures include the initial non-fast-forward push, stale-state rebase conflicts, and a rotation-slot variable mismatch corrected before runs #12–#14. The workflow now checks out latest main and uses a union merge driver for append-only change-log entries.
- The current state file contains baselines for the official anime site, CBR and Screen Rant. The source configuration contains additional rotating sources that are not yet baseline-complete. All 14 inspected workflow runs were push-triggered; no scheduled-triggered run has been observed.
- A Fandom episode-index source returned HTTP 403 and was excluded. No access restriction was bypassed.
- Monitor changes remain UNREVIEWED leads; the script does not edit canonical facts.

## Shared operating rules

- One independent authoritative GitHub repository per research project.
- One dedicated Dropbox root per research project; exact root locations must be verified before recording them.
- GitHub contains finalized structured knowledge and project documentation.
- Dropbox preserves originals, source files, screenshots, and supporting evidence.
- Every project owns its source register, monitor configuration, monitor state, change log, and verification rules.
- Detected changes are UNREVIEWED leads. They are never automatically promoted to facts.
- Do not mix project records or evidence.
- Do not introduce paid APIs or services as mandatory dependencies.
- Public repositories must not contain credentials, private information, or confidential evidence.

## Verification and maintenance

Update this register when a project is added, retired, renamed, moved, or its infrastructure changes. Distinguish configured schedules from observed successful runs. Record the latest verified run only after inspecting its actual status and logs.

Dropbox roots remain marked **Not verified** until the exact project folders are inspected through the connected Dropbox integration. Do not infer folder paths from project names.
