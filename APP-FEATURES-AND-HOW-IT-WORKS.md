# Job Search Tracker 2026: features and how it works

Exported 2026-12-01. This covers the live app (Claude Artifact), the Google Sheet behind it, and the three scheduled tasks that feed it.

- **Live app:** https://claude.ai/artifact/LGof2ytsPZ9FsNjsw1VN61 (live version as of 2026-12-01, runtime contract 0.2.98)
- **Backend:** Google Sheet "Job Search Tracker 2026", ID `1XYuZ5gdYvRwyioqcwo_dAxvvuYVYkQYNVVsxWfP9Teo`
- **Companion pages:** Tracker Guide (https://claude.ai/artifact/ABGmE1wzzzkjZ7GiQA2mrd) and Job Search Workflow (https://claude.ai/artifact/KiES8kdm976jgviKtL4hBf)

---

## 1. The big picture

```
 Job boards (Greenhouse, Ashby, Lever,        Gmail (the inbox you apply from)        AIApply
 Workday, SmartRecruiters)                           |                                  |
        |                                            |                                  |
  Daily Job Watcher (7 AM)                 Email tagger (10 AM + 5 PM)     AIApply overlap refresh (9 PM)
  job_watcher.py + Sheets connector        Gmail + Sheets connectors        AIApply + Sheets connectors
        |                                            |                                  |
        v                                            v                                  v
  New Roles, Watch Log, Companies V:Y        Email Log (hidden), Jobs status   AIApply Applied (hidden)
        \____________________________________________|__________________________________/
                                                      |
                              Google Sheet "Job Search Tracker 2026"
                                                      |
                                  Google Sheets connector (get_values, update_values)
                                  Gmail connector (search_threads, get_thread)
                                  Claude (sample capability, images allowed)
                                                      |
                                       Job Search Tracker app (Claude Artifact)
```

The sheet is the single source of truth. The app is a front end over it: it reads every tab through the Google Sheets connector and writes only whitelisted columns back. The scheduled tasks fill the sheet while you're away.

---

## 2. Your three job-search methods (what the system is built around)

- **M1:** Apply on Indeed/Glassdoor, then send a LinkedIn message.
- **M2:** "Actively hiring" lists (for example Grace Gong's On My Radar), each reviewed after 30 days.
- **M3:** Network: your own contacts, your dad's executive contacts, and your former Gainsight customers.

AIApply runs on its own and is kept out of the working tabs on purpose. Companies with a warm path are marked "AIApply OK? = No" so referrals come first.

---

## 3. The Google Sheet (backend)

The company name is the shared key across tabs. Columns with shaded headers are formulas (header-row ARRAYFORMULA/MAP). Nothing ever writes data into them.

| Tab | sheetId | What it holds |
|---|---|---|
| Today | 100 | Daily action blocks (follow-ups, new roles, AIApply conflicts) |
| Companies | 200 | Target companies, health, best path, AIApply OK?, Watch?/ATS/Board ID (S:U), watcher counts (V:Y), AIApply apps (Z) |
| Jobs | 300 | Your applications: Title, Company, Link, Status, Method, Next step, Notes, "On AIApply?" (P) |
| People | 400 | Contacts (247 people incl. every LinkedIn connection), Relationship, Warmth, LinkedIn URL (H) |
| Touches | 500 | Every outreach. I = follow-up date (formula), K = follow-up override (manual) |
| Network | 600 | Your LinkedIn Connections.csv export (A:G) plus "In People?" (K) |
| Lists | 700 | M2 hiring lists and their 30-day reviews |
| Dashboard | 800 | Sheet-side charts |
| Lookups | 900 (hidden) | Dropdown values (statuses, relationships, etc.) |
| New Roles | 1000 | Roles found by the Job Watcher; J = "Already applied?" |
| Watch Log | 1100 | One row per board per run (open-role counts) |
| AIApply Applied | 1300 (hidden) | AIApply's 20 most recent applications, used only for overlap flags |
| Email Log | 1400 (hidden) | One row per Gmail thread looked at; R2 = last checked |
| Watcher Settings | (visible) | F2:K2 = companies to watch, keywords, max posting age (K2 = 7 days) |

**Follow-up rule (Touches I):** the override in K wins. Otherwise, if Reply is Pending or blank: WORKDAY(date, 1) for a Call or Meeting, WORKDAY(date, 5) for everything else.

The sheet export is **not** included in this public copy because it holds contacts' personal details. The tab table above describes its layout.

---

## 4. App features (by view)

Built as one HTML file with React 18 (UMD) and htm. No build step. Works on desktop and phone (left rail on desktop, bottom bar on phone). Light and dark themes.

### Home (`#home`)
- Hero with weekly goals (progress rings) and your activity streak
- KPI tiles with sparklines (click through to the matching view)
- **Today queue**: follow-ups due, next steps, new roles to triage, things waiting on you
- **7-day agenda** of next steps and follow-ups
- **"From your email"** card (newest tagged job emails)
- **Plan my day** with Claude

### Pipeline (`#pipeline`)
- Drag-and-drop board by job Status (mouse and touch)
- Move menu on each card, next step and date on the card
- Job detail drawer: edit fields, timeline of touches, job coach

### New roles (`#roles`)
- Roles found by the Job Watcher, grouped by company
- Single and **bulk triage** (add to Jobs, dismiss), with checkboxes and a bulk bar
- **Rank with Claude**: fit scores (1 to 5) with a one-line reason, kept in your browser
- "Already applied?" flags (In Jobs / Applied on AIApply / AIApply applied at company)

### Companies (`#companies`)
- Sortable table, health, best path, AIApply OK?, watcher counts
- Company drawer with its jobs, people, touches and roles

### People (`#people`)
- Contact cards with relationship, warmth, company, LinkedIn link
- Email and phone columns are never loaded or shown (the Add person form can write them)

### Outreach (`#outreach`)
- Every touch, with "Awaiting reply" and "Upcoming" (touches dated after today)
- Pencil button to edit a touch; it saves only the fields you changed
- Optional **Follow-up date** with a "Use automatic" button that clears the override
- Snooze follow-ups, +2d/+1w on next steps

### Inbox (`#inbox`, key `g m`)
- Job emails tagged by the email tagger (Applied, Interview, Rejection, Recruiter, etc.)
- **Check now** runs the same tagging rules in the page
- Automatic job-status changes are shown with **Undo**
- Done / Dismiss / bulk actions, **Match to a job**, **Add to Jobs**
- Claude: **Draft reply** (reads the whole thread), **Interview prep**, "What needs me?"
- AIApply mail is left out entirely; "Skipped" rows (not about a job) are hidden

### Analytics (`#analytics`; old `#insights` links still work)
- 7 / 30 / 90-day / all-time periods, KPI tiles with change vs the previous period
- Activity chart, streak heatmap, funnel, pipeline breakdown
- Reply rates by channel, type, relationship, warmth and path
- Waiting times, network, companies, Job Watcher and AIApply cards
- Every chart has a Table view. Computed in the page; nothing is written

### Everywhere
- **Ctrl+K** search palette across jobs, companies, people, roles and commands
- Add/edit forms for every tab, detail drawers that slide in from the right
- Keyboard shortcuts (press `?` for the list)
- **Tidy up** panel for stale or incomplete rows
- Toasts with Undo, live sync indicator

---

## 5. Claude features (the `sample` capability)

- **Ask Claude** chat panel. It gets a snapshot of your tracker and can call page tools: `search_tracker`, `get_details`, `list_roles`, `get_analytics`, `list_outreach`, `emails`.
- Answers end with suggested **actions** (move_job, set_reply, add_role, remember, referral_first, ...) shown as buttons. **Nothing is written until you click one.**
- Speed tiers Fast / Smart / Deep (default Deep), Try again, history kept 21 days in your browser.
- **Paste & add**: paste text, a screenshot or a file and it becomes rows.
- **Job coach**: fit check, interview prep, tailored pitch; "save summary to notes".
- **Reply helper** for recruiter messages.
- **Files**: PDF (pdf.js, scanned pages sent as images), Word .docx (mammoth), Excel/CSV (SheetJS), text and images, by button, paste or drag. Libraries load from cdnjs only when needed.
- **About you**: your resume text (Settings → Your resume) and your LinkedIn profile (built in, editable or turn off) are sent with every Claude prompt so advice is personal.

**Kept only in your browser** (not in the sheet): goals, snoozes, fit scores, chat history, chat tier, resume text, LinkedIn text, "What Claude remembers".

---

## 6. How writing to the sheet stays safe

- Only columns on each tab's `WRITABLE` whitelist are written. Formula columns are sent as null, which Sheets skips, so each row is one atomic `update_values` call.
- Before every edit the app re-reads the row's key cells (e.g. Title + Company) and aborts if they changed.
- New rows go after the last non-empty row in columns A:B. It **never** uses append_values (that inserts rows and breaks formulas).
- Adds to the same tab are queued so two adds can't take the same row; double clicks are ignored.
- Dates are written as serial numbers. Text that Sheets would turn into a formula, number, date or TRUE/FALSE gets a leading apostrophe (`guardText`).
- Optimistic edits are held 20 s and re-applied over stale reads. A write that may or may not have landed is re-read before retrying. Missing columns refuse the write instead of shifting it.
- **Example mode:** opened outside claude.ai, the page offers made-up example data and saves nothing.

Sheet ranges the app reads (`SOURCES`):

| Key | Tab | Range |
|---|---|---|
| jobs | Jobs | A1:R1000 |
| touches | Touches | A1:K1000 |
| companies | Companies | A1:Z500 |
| peopleA / peopleB | People | A1:E500 and H1:M500 (skips Email/Phone) |
| roles | New Roles | A1:J2100 |
| lists | Lists | A1:G100 |
| aiapply | AIApply Applied | A1:F3000 |
| lookups | Lookups | A1:M30 |
| emails / emailMeta | Email Log | A1:Q3000 and R1:R2 |

If you change a tab's layout, update `SOURCES` and `WRITABLE` in the HTML.

---

## 7. The scheduled tasks (Claude Code desktop, "Scheduled" tasks)

Their prompts are in the app zip under `04-scheduled-tasks/<name>/SKILL.md`.

| Task | When | Connectors | Writes to |
|---|---|---|---|
| **Daily Job Watcher** (`weekly-job-watcher`) | 7:00 AM daily; layoff/health check Mondays | Google Sheets + local Python | New Roles, Watch Log (update_values to next empty row; adds 2000 rows when the grid is full) |
| **Email tagger** (`email-tagger`) | 10:00 AM and 5:00 PM (`0 10,17 * * *`) | Gmail (`search_threads`, `get_thread`), Google Sheets | Email Log; clear-cut Jobs status changes (with Undo JSON) |
| **Daily AIApply overlap list refresh** (`daily-aiapply-jobs-sync`) | 9:00 PM daily | AIApply (`list_applications`), Google Sheets | AIApply Applied tab only |

### Job Watcher details
- `watcher/job_watcher.py`, Python standard library only. Reads public Greenhouse, Ashby, Lever, Workday and SmartRecruiters boards.
- Input: `'Watcher Settings'!F2:K2` (companies with Watch? = yes, their ATS and Board ID, include/exclude keywords, max age in days).
- **Location rule:** Florida (any location, on-site/hybrid OK) or remote anywhere in the US. Remote tied to another state or metro is dropped.
- `seen_links.txt` remembers links already added; each run's files go in `runs/<date>/`.
- Not watchable (no public API): Brassring, UKG, Taleo, Oracle, iCIMS, JazzHR, BambooHR, Workable.
- Run by hand: `python job_watcher.py` with the settings JSON (see SKILL.md for the exact steps).

### Email tagger details
- First run backfilled from 2026-11-17. One Email Log row per thread looked at; non-job threads are tagged "Skipped" so they aren't re-read.
- Skips AIApply senders (`aiapplynotif.com`, `aiapplymail.com`). Recruiter mail also arrives via LinkedIn and Indeed/Glassdoor.
- Gmail `after:`/`before:` dates are UTC, so the search end is the day after tomorrow.
- Never sends, replies, labels, archives or deletes mail, and never opens links.

---

## 8. Files in the app zip

```
01-live-artifact/          job-search-tracker-live (published).html  <- exact live version
02-app-source/             local source, v12 backup, inbox draft, guide + workflow pages
04-scheduled-tasks/        SKILL.md prompt for each of the 3 tasks
05-job-watcher/            job_watcher.py, seen_links.txt, run history
06-email-tagger/           tagger prompts + app build scripts and test harness (real email-log data removed)
07-design-docs/            tracker, watcher and email-tagging design docs
08-dev-config/             .claude/launch.json (local preview servers)
APP-FEATURES-AND-HOW-IT-WORKS.md
MCP-CONNECTORS-SETUP.md
```

## 9. Rebuilding from scratch

1. Create a Google Sheet with the tabs and columns in section 3 (the sheet export is left out of this public copy). Note its sheet ID.
2. Connect the connectors in `MCP-CONNECTORS-SETUP.md`.
3. In the app HTML, replace the spreadsheet ID `1XYuZ5gdYvRwyioqcwo_dAxvvuYVYkQYNVVsxWfP9Teo` with the new one, then publish it as a Claude Artifact with capabilities: Google Sheets (`get_values`, `update_values`), Gmail (`search_threads`, `get_thread`), and `sample` with images.
4. Recreate the three scheduled tasks in Claude Code from the SKILL.md files (update the sheet ID and the watcher folder path). Click **Run now** once on each so its tool permissions are approved.
5. Test writes on a copy of the sheet first, never on your real one.
