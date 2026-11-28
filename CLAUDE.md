# review-md: notes for Claude

## Driving Obsidian by hand when the test harness can't

Some steps have no scripted path — a first-run "trust this vault" dialog, an app's vault
switcher, a native file picker. When the CLI/eval harness can't reach one, drive the GUI by
hand, but disciplined:

- **Front the app, then act.** `osascript -e 'tell application "Obsidian" to activate'`.
  Keystrokes via `osascript -e 'tell application "System Events" to key code 53'` (Escape) /
  `key code 36` (Return); coordinate clicks via `/opt/homebrew/bin/cliclick c:X,Y`. Electron
  web-content buttons are **not** native AX — `click (button whose name contains …)` fails on
  them, so use cliclick coordinates, not AXPress.
- **Screenshot before AND after every click — never blind-press.** `screencapture -o -x
  <png>`, read the PNG, locate the target, click, screenshot again to confirm. This is the
  "look at the actual render" rule applied to your own hands: a button may have moved, or a
  prompt may be overlaying your target.
- **Convert display coords to screen points.** `screencapture` writes a Retina PNG (e.g.
  3024×1964) but cliclick wants screen points (1512×982, a 2× display). When you read a shot
  rendered at 2000px wide, `screen_point = displayed_coord × 0.756` (= coord × screenPtsWide /
  2000). Get this factor right once per display or every click lands off-target.
- **macOS TCC prompts hijack focus.** An `osascript` that controls *another* app (Finder
  bounds, System Events on a new target) can pop a one-time "X wants to control Y" dialog that
  overlays your target and eats the click. The before/after screenshots catch it; dismiss it
  ("Don't Allow" is fine), then retry the real click.
- **Isolated app instances have their own config.** A harness app launched with a custom
  `--user-data-dir` reads its *own* registry there (Obsidian: `<user-data-dir>/obsidian.json`),
  not your normal one. To open or switch to a vault it doesn't know, add it there (path + ts +
  `open:true`) — and the registry is cached in memory, so **quit and relaunch** for the edit to
  take.

Why: proving the version stepper against the real git-tracked docs vault meant registering the vault in the harness Obsidian's own `obsidian.json`, relaunching, and clicking through the first-run trust dialog. That real-vault run caught a git working-folder bug the made-up `.dev-vault` had hidden (`docs/issues/git-pathspec-cwd.md`).
(Moved here from the global CLAUDE.md on 2026-11-28: it only applies to this repo.)

