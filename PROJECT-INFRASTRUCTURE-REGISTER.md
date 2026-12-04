# Universal Project Infrastructure Register

**Purpose:** Track the independent research repositories governed by the Universal Research Governance Protocol and verify their shared automation baseline.

**Last verified:** 2026-12-03  
**Standard source-monitor cadence:** Every 30 minutes at :17 and :47 UTC  
**Repository visibility checked:** All three repositories listed below were returned as public by the connected GitHub integration.

## Active research projects

| Project | Canonical GitHub repository | Dropbox evidence root | Source monitoring | Status |
|---|---|---|---|---|
| Aniimo Research | https://github.com/Pheonnes/aniimo-research | Not verified in this register | 30-minute schedule active; workflow and data-validation runs verified successful after half-hour rotation update | ACTIVE |
| My Hero Academia Research | https://github.com/Pheonnes/My-Hero-Academia-Research | `/My Hero Academia Research` (exact Dropbox folder inspected; existing Paper foundation document present) | Cron `:17 and :47 UTC` and manual dispatch configured. Runs #2 and #3 (push-triggered) succeeded; run #3 logs verify 2/2 checks and successful monitor-state commit. Run #1 failed during initial setup. No scheduled-triggered run observed yet. | ACTIVE — SCHEDULED EXECUTION VERIFICATION PENDING |

## Governance repository

| Function | Repository | Monitoring |
|---|---|---|
| Universal governance and infrastructure standard | https://github.com/Pheonnes/universal-research-governance | No recurring source poll. This repository is the control plane; changes are versioned through GitHub commits. |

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
