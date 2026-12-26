# HTTP Modifier & HTTP Talker — User Guide

A beginner-friendly GitHub `README.md` focused on **how to use** both scripts in Roblox:

- **HTTP Modifier**: Load scripts, watch HTTP traffic, edit responses/requests, manage rules, and export calls to Talker.
- **HTTP Talker **: Build, customize, replay, filter, and share HTTP requests in batches (also accessible inside HTTP Modifier via **+ -> Talker**).

> **Disclaimer:** Use this tool only on scripts, endpoints, and environments you are authorized to test and debug.

## Table of Contents

1. [Before You Start](#before-you-start)
2. [How to Open the Tools](#how-to-open-the-tools)
3. [HTTP Modifier — Step-by-Step Usage](#http-modifier-162lua--step-by-step-usage)
4. [HTTP Talker — Step-by-Step Usage](#http-talker-22lua--step-by-step-usage)
5. [Common Workflows (Recipes)](#common-workflows-recipes)
6. [Quick Troubleshooting](#quick-troubleshooting)

## Before You Start

You need:

- A Roblox executor that supports `loadstring`, `getgenv` (optional, for hooking), and clipboard functions (`setclipboard` / `toclipboard`).
- The script file(s) you want to use:
  - `16.2.lua` for the full **HTTP Modifier** UI (includes **HTTP Talker** inside it).
  - `2.2.lua` if you only want **HTTP Talker** by itself.

## How to Open the Tools

### Option A: Open HTTP Modifier

1. Paste or load `16.2.lua` into your executor and execute it.
2. Wait for the **HTTP Modifier 10.9** window to appear and confirm the log says `Ready (v10.9)...`.

### Option B: Open HTTP Talker from HTTP Modifier

1. In **HTTP Modifier 10.9**, click the **`+`** button next to **Monitor HTTP**.
2. Click **Talker** inside the small drawer that opens.

### Option C: Open HTTP Talker Standalone 

1. Paste or load `2.2.lua` into your executor and execute it.
2. The **HTTP Talker v1.8** window opens directly.

## HTTP Modifier — Step-by-Step Usage

### 1. Loading & Running a Script

1. Click the top text box (`loadstring(game:HttpGet('...'))()`).
2. Paste your loader line **or** a direct `https://...` URL.
3. Click **Load & Watch** to fetch and run the script with HTTP monitoring enabled.
   - To clear the bottom console log later, click **Clear** in the top-right corner of the log box.

### 2. Reading & Copying Script Source

- **View Source**: Click **View Source** to open a scrollable code viewer. If you already loaded a script, it shows the cached copy; otherwise it fetches it first.
- **Load Source** (under **`+`**): Fetches the source, **automatically copies it to your clipboard**, logs the fetch route, and opens the viewer.
- In any viewer window, click **Copy** in the header to copy the displayed text again.

### 3. Switching Fetch Modes (Settings)

1. Click **`+`** -> click the **gear icon** to open **Settings**.
2. Pick one of the four modes:
   - **Auto Fallback** *(default)*: Tries wrapped requests first; if that fails, falls back to `HttpGet`.
   - **Wrapped Req**: Forces requests through the tool's wrapper so monitoring and rewrites apply.
   - **Direct HttpGet**: Fetches raw text directly via `game:HttpGet` (skips wrapper rewrites/logging).
   - **Original Req**: Attempts the pre-hook backup request function for comparison.

### 4. Watching HTTP Requests (Monitor HTTP)

1. Click **Monitor HTTP** on the main bar.
2. Watch rows appear as the target script makes network calls:
   - **Status badge** (e.g., `200`): Shows the HTTP status code.
   - **State badge**: `RAW` (untouched), `x2` / `x3+` (repeated URL, highlighted amber/red), or `EDITED` (modified by a rule).
3. Header actions:
   - **Modifies**: Opens the rules manager.
   - **Copy All**: Copies a summary list of all logged requests.
   - **Clear**: Wipes the current HTTP log.

### 5. Editing a Single Request / Response (Modify)

1. In **Monitor HTTP**, click **Modify** on the request you want to change.
2. Inspect:
   - **URL bar** (with **Copy**).
   - **Response** box (editable; has its own **Copy** button).
   - **Data (Request)** box (read-only; has its own **Copy** button).
3. To create a live rewrite rule:
   - Type what to search for in **Find:** (e.g., `"free"`).
   - Type the replacement in **Replace:** (e.g., `"full"`).
   - Choose where it applies under **In:** **Response only**, **Request only**, or **Both**.
   - Click **Save Rule**.
4. Other buttons in **Modify HTTP**:
   - **Clear**: Clears the Response viewer and Find/Replace inputs.
   - **Copy All**: Copies URL, Response, and Data together.
   - **Export Talker**: Copies and previews the request as a Talker-ready call.

### 6. Managing Automatic Rules (Modifies)

1. Click **Modifies** (from **Monitor HTTP** or **Modify HTTP**).
2. Use the controls on each row:
   - **ON/OFF toggle**: Click to enable or disable a built-in (`[BUILTIN]`) or custom rule (confirm in the popup).
   - **Edit**: Modifies a custom rule in place. For a built-in rule, confirming turns the original **OFF** and lets you save your version as a new custom rule.
   - **Delete**: Removes a custom rule, or turns a built-in rule **OFF**.
   - **Refresh**: Reloads the rule list and hit counts.

### 7. Exporting a Request to Talker

1. Open **Modify HTTP** for a captured request.
2. Click **Export Talker**.
3. The formatted `HttpGetAsync` / `HttpPostAsync` snippet is copied to your clipboard and shown in a popup so you can double-check it before pasting into **HTTP Talker**.

## HTTP Talker  — Step-by-Step Usage

### 1. Managing Request Tabs

- **Switch tabs**: Click any `#1 GET` / `#2 POST` tab in the top strip.
- **Add tabs**: Click **+GET** or **+POST**.
- **Reorder tabs**: Select a tab, then click **`<`** or **`>`** to move it left or right.
- **Add a memo**: Click **`*`** on a tab, type a note (e.g., `login`), and click **Save**.
- **Remove a tab**: Click **`x`** on a tab.

### 2. Writing GET & POST Calls

1. Edit the call directly in the main code box.
2. Use the **Type** checkboxes (**GET** / **POST**) to switch templates or swap `GetAsync` <-> `PostAsync` for the active tab.

### 3. Using Variables (`Value`, `Random`, `Customized`)

1. Click **Set Var** in the top-right header.
2. Enter a **Variable name** (e.g., `TraceId`).
3. Choose a mode:
   - **Value**: Static text or number.
   - **Random**: Set length (e.g., `8` or `4-10`) and check **Number**, **String**, and/or **Symbols**.
   - **Customized**: Click inside the code box to write Lua that returns a value (e.g., `local value = tostring(os.time())\nreturn value`).
4. Click **Save Var**.
5. Reference it in your URL, body, or headers using your identifier (default: `{{TraceId}}`).
6. Use **Edit** or **Delete** in the variable list below to update or remove variables.

### 4. Changing Variable Brackets (Identifiers)

1. Open **Set Var**.
2. In the **Identifier** box, change **Starts with** and **Ends with** (default `{{` and `}}`), then click out of the box (or click **Save Var**).

### 5. Previewing & Formatting Calls

- **Format**: Click **Format** in the header to clean up indentation in the editor.
- **Url preview**: Check the final previewed URL bar above the bottom controls, and click **Copy** next to it if needed.

### 6. Filtering Execution Results

1. Click **Advanced Filters v** to expand the filter bar.
2. Fill in only the filters you care about:
   - Text/URL filters: **URL Contains**, **Exclude URL**, **Must Include (all)**, **Response Contains**.
   - Response checks: **Status Code**, **Max ms**, **Min Bytes**, **Max Bytes**.
   - Toggles: **Method: ALL/GET/POST**, **Errors Only**, **JSON Encoded Only**, **Dedupe URL**.

### 7. Running Batches (FIRE SET, Pause, Stop, Inspect)

1. Set **Count** (how many iterations to run) and **Delay (s)** (wait time between iterations).
2. Click **FIRE SET** to open **Execution Log** and start running all tabs in order.
3. During or after a run:
   - **Filter**: Cycle through `ALL`, `OK`, `ERR`, `ENCODED`, and `FILTERED`.
   - **Pause / Resume**: Temporarily hold or continue the batch.
   - **Stop**: End the run early.
   - **Clear**: Clear the log list.
   - **Click any log row**: Opens **Log # Detail** with the expanded request, encoded payload, response, and a **Copy** button.

### 8. Exporting, Importing & Resetting Workspaces (File)

1. Click **File** at the bottom-left.
2. **Export (Copy Bundle)**: Generates an `HT1:...` string, copies it to your clipboard, and places it in the import box.
3. **Import**: Paste an `HT1:...` string into the box and click **Import** to restore tabs, variables, count, delay, and filters.
4. **Close (Reset to Start)**: Stops any active run and resets the workspace to blank defaults.

## Common Workflows (Recipes)

### Recipe A: Patch a Feature/Tier Check on Load

1. Run `16.2.lua` (`Auto Fallback` is already selected).
2. Paste the target loader into `LoadBox` and click **Load & Watch**.
3. Open **Monitor HTTP**, find the check request, and click **Modify**.
4. Add a **Response only** rule (or verify a built-in rule is **ON** in **Modifies**).
5. Trigger the check again in-game and confirm the row shows `EDITED`.

### Recipe B: Replay an Endpoint 10 Times with Unique IDs

1. Capture the request in **Monitor HTTP** -> **Modify** -> **Export Talker**.
2. Open **HTTP Talker** (**+ -> Talker** or `2.2.lua`) and paste the call.
3. Replace the ID in the URL/body with `{{ReqId}}`, then create `ReqId` (**Random**, `4-10`, **Number** + **String**) in **Set Var**.
4. Set **Count** = `10`, **Delay (s)** = `0.25`, and click **FIRE SET**.

### Recipe C: Share a Repro Setup with a Teammate

1. Build your tabs, variables, and filters in **HTTP Talker**.
2. Click **File** -> **Export (Copy Bundle)** and send the `HT1:...` text.
3. Have your teammate open **HTTP Talker** -> **File**, paste the text, and click **Import**.

## Quick Troubleshooting

- **Nothing shows up in Monitor HTTP**: Make sure the script actually uses Lua `request` / `http_request` (not native engine calls) and that **Settings** is not set to **Direct HttpGet** or **Original Req**.
- **An edit didn't apply**: Open **Monitor HTTP** and confirm the row is marked `EDITED`, then check **Modifies** to verify the rule is **ON** and matches the target (**Response only**, **Request only**, or **Both**).
- **Large response is slow or won't save**: Wait for the loading popup in **Modify HTTP** to finish before clicking **Save Rule**.