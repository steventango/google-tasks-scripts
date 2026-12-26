# google-tasks-scripts
Google App Scripts for Google Tasks

## count.gs
Google App Script for counting tasks in a tasklist.

### Usage
1. Run `list_tasklist_indentifiers()` to get the tasklist `id` for the `TASKLIST_ID` constant.
2. Add a Trigger that runs function `icebox()` with Time-driven event source and configure it as desired.


## icebox.gs
Google App Script for managing stale tasks.

### Usage
1. Run `list_tasklist_indentifiers()` to get the tasklist `id` for the `SOURCE_TASKLIST` and `TARGET_TASKLIST` constants.
2. Edit `ICEBOX_UNDATED_DELAY` constant which specifies the minimum amount of time in milliseconds before tasks without due dates are moved from `SOURCE_TASKLIST` to `TARGET_TASKLIST`.
3. Edit `ICEBOX_OVERDUE_DELAY`constant which specifies the minimum amount of time in milliseconds before overdue tasks are moved from `SOURCE_TASKLIST` to `TARGET_TASKLIST`.
4. Edit `THAW_DELAY` constant which which specifies the minimum amount of time in milliseconds before task due dates are moved from `TARGET_TASKLIST` to `SOURCE_TASKLIST`.
5. Add a Trigger that runs function `icebox()` with Time-driven event source and configure it as desired.

## morning_stars.gs
Google App Script that stars the three open tasks that matter today. Candidates come from the task list titled `麵包` (or `面包` when that title is absent). It reads Google Calendar for today and the following three days, then scores each open task with `POST https://generativelanguage.googleapis.com/v1beta/decisions` and model `gemini-decision-2`: one yes/no question for whether the task is actionable, and one score question for how much it matters today. The script stars the top three at or above `MORNING_ACTIONABLE_MIN`. Stars are written only with Tasks MCP `update_task` (`starred` true or false) at `https://tasksmcp.googleapis.com/mcp/v1self`. A successful run sends no mail. A failed run emails the script owner. When fewer than three tasks are actionable, the morning run sends that mail and leaves stars unchanged. Completed starred tasks stay starred. Open stars on other lists are cleared only by `morning_stars`. The script does not move clutter.

`preview_morning_stars` reads and scores only. It does not star, unstar, move, complete, edit, or delete anything.

### Usage
1. Copy `morning_stars.gs` into the Apps Script project that already has `icebox.gs`. In Project Settings, set the time zone to `America/Edmonton`.
2. Add the OAuth2 for Apps Script library. Script ID: `1B7FSrk5Zi6L1rSxxTDgDEUsPzlukDsi4KGuTMorsTQHhGBzBkMun4iDF`. Identifier: `OAuth2`. Use the latest version.
3. In Script Properties, set `GEMINI_API_KEY`, `OAUTH_CLIENT_ID`, and `OAUTH_CLIENT_SECRET`. Keep all three in Script Properties. The OAuth2 library stores the refresh token in User Properties. Leave keys, client secrets, and tokens out of this repository.
4. Use the existing OAuth client that has **Use this client for an AI-powered agent** selected. Its scope is `https://www.googleapis.com/auth/tasks`. The Cloud project needs the Tasks MCP API, `tasksmcp.googleapis.com`.
5. Deploy the script as a web app once so the OAuth consent callback can load: execute as you, access Anyone. Run `morning_log_auth_url` and add the printed redirect URI to that OAuth client. Open the printed authorization URL and approve access. `morning_auth_callback` finishes consent. Run `morning_reset_auth` before authorizing again after a scope change. If a later run needs interactive MCP approval, the script emails the failure instead of approving the call itself.
6. Run `preview_morning_stars` from the editor and approve the external-request, mail, and calendar prompts. The execution log lists the picks, the scores, and the open stars that a real run would clear. Calendar events are read for today and the following three days. `MORNING_ACTIONABLE_MIN` is the yes-probability cutoff for an actionable task.
7. Add an installable time-driven trigger for `morning_stars`, day timer, 6am to 7am. With the project time zone set to `America/Edmonton`, that runs at about 6:00 AM.

