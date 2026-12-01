# MCP connectors used by the Job Search Tracker

Exported 2026-12-01.

**Important:** none of these are local MCP server configs. Your machine has no `claude_desktop_config.json` and no `mcpServers` in `~/.claude.json`. Every connector the tracker uses is a **claude.ai connector** that you sign in to with OAuth. There's no config file or token to copy. On a new account or machine you reconnect them in claude.ai under **Settings → Connectors** (they then show up in Claude Code desktop too). Sign-in tokens are deliberately not included in this export.

## Required: the app itself

The published artifact declares exactly these (its stored capability declaration):

```json
{
  "mcp": {
    "servers": [
      { "server": "Google Sheets", "tools": ["get_values", "update_values"] },
      { "server": "Gmail",         "tools": ["search_threads", "get_thread"] }
    ]
  },
  "sample": { "images": true }
}
```

| Connector | Tools | Used for |
|---|---|---|
| **Google Sheets** | `get_values`, `update_values` | Reading every tab and writing whitelisted columns |
| **Gmail** | `search_threads`, `get_thread` | Inbox view: Check now, Draft reply (read-only, never sends) |
| **Claude (`sample`, images on)** | n/a (artifact runtime) | Ask Claude chat, Plan my day, Rank with Claude, job coach, reply helper, Paste & add, screenshots |

Runtime contract: **0.2.98**. Viewers are asked to allow each connector and image access the first time.

## Required: the scheduled tasks

| Task | Connectors / tools |
|---|---|
| Daily Job Watcher | **Google Sheets** (`get_values`, `update_values`, `update_spreadsheet` for appendDimension only), local **Python 3** (standard library) through the shell, internet access to public job boards |
| Email tagger | **Gmail** (`search_threads`, `get_thread`), **Google Sheets** (`get_values`, `update_values`, `update_spreadsheet` to add rows), PowerShell only to read the clock |
| AIApply overlap refresh | **AIApply** (`list_applications`, read-only, returns the 20 most recent), **Google Sheets** (`get_values`, `update_values`) |

Never used anywhere: `append_values` (it inserts rows and breaks the sheet's formulas).

## Used while building and testing (not needed to run)

| Connector / tool | Used for |
|---|---|
| **Google Drive** (`copy_file`, `download_file_content`, `trash_file`) | Throwaway test copies of the sheet |
| **Claude Artifacts** (Artifact tool) | Publishing the app, Tracker Guide and Workflow pages |
| **Claude in Chrome** | Reading LinkedIn profiles to confirm URLs (read only) |
| **Claude Browser pane** + `.claude/launch.json` | Local previews: `tracker-app` (port 8768), `portfolio-preview` (8766), `archive-preview` (8765) |
| **Google Docs** | Your resume ("Matthew Watson Resume November 2026 - Final", ID `1tKSDC5z7WuJ1XZABISd6_Z95_S2sQBc4cQ_hfFoV76s`) |

## Setup checklist on a fresh account

1. claude.ai → Settings → Connectors: connect **Google Sheets**, **Gmail** (the inbox you apply from), **Google Drive**, and **AIApply**.
2. Install **Python 3** (for the Job Watcher) and Claude Code desktop (for scheduled tasks).
3. Open the artifact and allow Google Sheets, Gmail, and Claude (with images) when asked.
4. Recreate the scheduled tasks from `04-scheduled-tasks/*/SKILL.md` and click **Run now** once on each to approve its tools.

## External libraries the app loads (no install needed)

- React 18.3.1 and ReactDOM (cdnjs), htm 3.1.1 (jsDelivr)
- On demand: pdf.js 3.11.174, mammoth 1.6.0, SheetJS xlsx 0.18.5 (cdnjs)
- Fonts: Bricolage Grotesque, Inter, JetBrains Mono (Google Fonts)
