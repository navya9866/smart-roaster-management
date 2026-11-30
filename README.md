# Smart Roster Manager

A browser-based tool that lets an operations manager plan, generate, validate and change monthly rosters for 30+ employees across multiple brands, processes and pods.

**Live app:** `https://<your-github-username>.github.io/smart-roster-manager/`  (see "Deploy" below)

## Features
- Central data: employees, pods, brand/process rules and assignments (many-to-many). Add employees, assignments, holidays and edit calendars/minimum staffing in the UI, with no code changes.
- Operating calendars per brand/process: **365 days**, **daily except public holidays**, **closed Sundays and public holidays**; minimum staffing plus optional weekday peaks.
- Monthly roster generation (weekly offs, public holidays, leaves, comp-offs, preferences).
- Validation: coverage gaps (errors), 7+ consecutive working days and missing weekly offs (warnings), off days away from preferred day (notes).
- Views: company, pod, brand, process, employee. Coverage cells show have/need per day.
- Manual edits (click a cell: Working → Off → Leave → Comp-off) with instant re-validation.
- Change handling: add leave for a date range, or use the **Demo change** button. Gaps are explained and ranked cover candidates can be assigned in one click.

## Run locally
No build step and no dependencies.
```
git clone https://github.com/<your-github-username>/smart-roster-manager.git
cd smart-roster-manager
open index.html          # or: python3 -m http.server 8000  → http://localhost:8000
```

## Deploy (GitHub Pages)
1. Push this folder to a new public GitHub repo named `smart-roster-manager`.
2. Repo → **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`, Save.
3. After about a minute the app is live at `https://<your-github-username>.github.io/smart-roster-manager/`.

## Demo walkthrough (for the video)
1. Open the app: December 2026 roster is generated with 0 coverage errors. Show Company, Brand (e.g. *Aarav Wear*), Pod and Employee views.
2. Show differing calendars: *Cedar Co* / *Aarav Wear* CS runs 365 days; ACC processes are closed Sun and public holidays (25 Dec).
3. Click **Demo change**: the primary (E1) and backup (E2) of a 365-day brand go on leave on 15 Dec. Two brands show gaps, each explained with who is unavailable.
4. Click an **Assign** cover button, or edit a cell manually; the issue list updates.
5. Add a holiday or change a brand's calendar in Setup and watch the roster regenerate while manual leaves are kept.

## Sample data
32 employees, 4 pods, 25 brands, 30 brand/process rules. 20 brands (80%) have a single dedicated employee, 5 have 2–3 employees. Single-resource 365-day brands have a named backup (a multi-brand employee). One shared process (*Cedar Co* CS) needs 2 staff on Mondays.

## Assumptions
- Weeks run Monday–Sunday; each full week gets one weekly off. Weeks with fewer than 4 days in the month are skipped.
- One shift per day; an employee is either working or not.
- Minimum staff is 1 unless configured. Days a brand/process is closed need no coverage.
- An employee whose assignments are all closed on a day is shown as "H" (closed/holiday) and that counts as their off for the week.
- Public holidays are a global list editable in Setup. Data lives in memory and resets on reload (the seed is the sample dataset).

## How I think
**1. Data model.** `employees {id, name, pod, preferred off day, assignments[]}`; `rules {brand, process, calendar, min, weekday peaks}`. An assignment is a `brand|process` key, so employees can hold several brands/processes and backups are just extra assignments. Pods group employees; brand, process and pod views are filters over the same data.

**2. Generation and constraint checking.** Leaves, comp-offs and manual edits are fixed inputs. A deterministic greedy pass picks each employee's weekly off by score = 10 × coverage gaps created + 1 if not the preferred day + small weekday-spread penalty. A separate validator then recomputes working headcount per rule per day against the requirement, so correctness does not depend on the generator.

**3. Single vs multi-employee brands.** One coverage function serves both: count working assigned employees (plus manual covers) per brand|process per day. Single-resource 365 brands get a backup assignment; single-resource brands with Sunday closure use it as the natural off day; multi-employee brands share load, and staggered offs fall out of the gap penalty.

**4. Owner of all processes unavailable.** The day shows a red coverage cell and an error naming the rule, date and who is unavailable and why. Ranked cover candidates (working that day, not already assigned, same pod first) are listed with one-click assign. If none exist the issue says to escalate.

**5. Conflicts and insufficient staffing.** Mandatory (coverage, unstaffed rules) outranks preferences (preferred off day). Nothing is silently dropped: unresolved shortfalls remain visible as errors, preference misses are listed as notes.

**6. Automation vs human control.** Automated: weekly-off placement, validation, gap explanation, cover ranking. Human: leave approvals, manual overrides, cover assignment, and deciding what to do with unresolved gaps. These involve context the system lacks, so it recommends but does not decide.

**7. If the team and brand count doubled.** Move state to a database with an API, replace the greedy pass with a CP-SAT/ILP solver (hard coverage constraints, soft preferences and fairness as objectives), compute coverage incrementally per changed employee, and add roles/skills and shifts.

**8. One more week.** Persistence with multi-user approval (pod lead → ops manager), CSV/Excel export, fair rotation of weekend offs across months, automatic re-plan suggestions (swaps) after leave changes, and automated tests for the scheduler.

## Tech
Vanilla HTML/CSS/JS, single file (`index.html`), no dependencies. Light/dark theme aware.

## Structure
```
index.html   # app (UI + scheduling + validation)
README.md
.env.example
.nojekyll
```
