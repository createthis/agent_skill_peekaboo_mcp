# System dialogs & file panels via Peekaboo MCP

`NSOpenPanel` / `NSSavePanel` and app-level alerts are where most automation sessions go
off the rails. They behave differently from ordinary app windows.

## Core facts

- **Open/save panels are owned by a separate process** (e.g. `com.apple.appkit.xpc.openAndSavePanelService`,
  surfaced as `Open and Save Panel Service (<App>)`), not the app that opened them.
  `dialog`/`inspect_ui`/`click` with `app: <the app>` can miss the panel or fail to resolve
  it. Find the real owner with `ps aux | grep -i openandsavepanel` on the target machine,
  then target that PID.
- **Capture is scoped to the target's own windows.** `see`/`image` with
  `app_target: <the app>` will render the *app* and look completely empty — it does not
  include the panel, so you will conclude "there is no dialog" and start clicking blind.
  To actually see a panel, capture the **whole screen**: `image` with no `app_target`, or
  `capture mode=screen`. Do this early; it is the single fastest way out of a "stuck" panel.
- **The panel can be occluded** by the app's main window at the same screen coordinates.
  An element click at that point then hits the *other* window. Focus the panel window
  first (`window focus` on the panel's `window_id`) before interacting.
- **The panel window can be minimized.** `see` then fails with a candidate list ending in
  `reason=window minimized`. That is a distinct failure from a timeout — re-`window list`
  and confirm the panel is on-screen with real bounds before concluding capture is broken.

## An app that is busy will time out every AX read

While the host app is compiling scripts, importing, or showing a "Hold on..." progress
sheet, **every** capture and AX traversal against it times out ("Operation timed out",
`accessibilityIncomplete`, `dialog hierarchy discovery timed out`). Retrying the same
panel call in that window just burns budget.

- A transient progress window can **persist in the window inventory under one stable
  window id** while its title changes ("Hold on..." → "Compiling Scripts"). Do not read
  that as a fresh, actionable dialog.
- Verify readiness from the app's **own log file** over ssh (tail the editor log, watch
  its mtime) rather than by polling the GUI. Act only once it stops moving.

## `inspect_ui` reads elements; only `see` authorizes a click

`inspect_ui` on the panel owner returns a full, useful element table — but a snapshot from
it is **not** mutation authority. Clicking with one fails with:

> Exact-window snapshot has no capture-time process-generation receipt. Run see again.

That is a deadlock in practice, because `see` is exactly the call that times out on a busy
or minimized panel. Prefer the escape hatches below over trying to win this fight.

## Escape hatches that actually work

Ranked by reliability in practice:

1. **Menu clicks.** `menu action=click path="File > Open Scene"` succeeds first try, even
   when panel interaction is completely broken. Same for `Edit > Play Mode > Play`.
   Always reach for the menu before the panel.
2. **Full-screen capture + a coordinate click.** Capture the whole screen, derive the
   target's centre from the **AX element bounds** (which are in global display points, e.g.
   a button at `983,539 size 74x22` → click `1020,550`), then `click` with
   `foreground=true` and `coordinate_space=global_display_points`. Do **not** eyeball
   pixel offsets off the screenshot; image pixels and display points differ on Retina.
3. **Keystrokes.** With the right target focused, Return/Escape land reliably.

## "Did not return a confirmed outcome" is not failure

This is the trap that costs the most time. Foreground `click`, `press`, and `type` against
a panel very often return an error-shaped outcome while the mutation **lands anyway**:

> Click did not return a confirmed outcome. Follow the canonical escalation metadata…

Verified concretely: a reported-failed Return press loaded the scene, and a
reported-failed Escape closed the panel. So:

- After any such outcome, **observe before deciding**. One full-screen `image` settles it.
- Never blind-retry a panel mutation — you will double-fire (open two panels, type a path
  twice) and make the state harder to reason about.

## The "Go to Folder" sheet is the failure point

`dialog` action `file` given a `path` navigates *internally* via the "Go to Folder"
(Cmd-Shift-G) child sheet, and re-triggers it on every call. That transient sheet is where
focus/AX revalidation timeouts concentrate — `press`, `set_value`, and `type` are frequently
refused against it, and `dialog` input is unavailable for it.

Consequences:

- **Don't drive a file panel by `path`.** Navigate by **row clicks** in the column view:
  re-`inspect_ui` before every click (snapshots go stale fast in a panel), pick the folder
  row, confirm.
- **Prefer to bypass the panel entirely** when the app offers an alternative — e.g. a
  "Recently Used" list, a default location, or a programmatic entry point. That removes the
  flakiest surface from the loop.
- If the panel is already open, skip straight to selecting the row + confirming; don't
  re-issue a `path`-based open.

## Remember the app's default location

An open panel usually **reopens at the last-used folder with the previous file still
selected** (Unity's Load Scene panel reopens in `Assets/` with the last scene highlighted).
That means one good click on the confirm button is often all that is needed — resist the
temptation to re-navigate from the sidebar.

## Fallbacks & cleanup

- If a **modal** panel blocks scripted quit (`osascript -e 'tell application X to quit'`
  hangs because the modal eats it), `killall X` from a terminal works — safe only when the
  only unsaved state is a cancellable panel.
- `dismiss` (or a forced Escape) closes a stuck dialog; `dialog list` first to see what's
  actually there and target the right window.
- Treat the same focus/AX timeout recurring across an *entire* panel (not just the sheet)
  as a **degraded bridge** signal — stop and surface it rather than retrying. First check
  the two benign causes above (app busy, window minimized) before concluding the bridge is
  at fault.

## General dialog workflow

```
window list                     # find the dialog/panel window_id (may be a different process)
image (no app_target)           # SEE the panel — app-scoped capture shows nothing
inspect_ui (panel PID)          # element table + bounds for coordinate derivation
menu / click (coords)           # menu first; else coordinate click from AX bounds
image (no app_target)           # verify the effect — trust this over the error text
```

Keep it tight and re-observe each step; panels change their element table on every
navigation, so a consumed snapshot is useless for the next action.