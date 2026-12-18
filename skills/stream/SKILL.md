---
name: stream
description: Stream work a person can't normally see — a test suite, a build, a battery of checks, a review, an agent's edits and commands — as a live page they can watch locally or on a live-jobs site. Two modes - a progress board (bars per step, read from logs) and livestream (a point-of-view board of what any agent or teammate is doing right now). Use when someone asks to watch, stream, livestream or see progress of running work, or before starting a long run they'll want to follow.
---

# stream

A person waiting on work should be able to see it, not ask for it. This skill turns any running work into a
live page: open locally in a browser, and (optionally) rendered into frames for a live-jobs viewer such as
axe.onl/jobs/live/, so it can be watched from anywhere.

Two tools, both in `scripts/`. Node 20+. Playwright with its bundled Chromium is optional: with it, the page is
also rendered as frames and published; without it, you still get the local page.

| need | tool |
|---|---|
| "How far along is it?" (tests, builds, batteries, a list of steps) | `progress-live <plan.json>` |
| "What is it doing right now?" (an agent, a teammate, a command) | `livestream watch …` |

## 1. Progress board: `progress-live`

Every step reads its own log, so the board never claims more than the logs show.

```json
{ "id": "suite", "title": "Unit tests, build, browser specs", "subtitle": "what this run is", "every_s": 5,
  "frames": ["~/runs/x/shots/*.png"],
  "steps": [
    { "name": "Unit tests", "log": "~/runs/x/unit.log", "count": "^PASS ", "fail": "^FAIL ", "total": 400,
      "done": "^Tests:.*passed", "note": "{n}/{total} suites, {failed} failing" },
    { "name": "Build", "log": "~/runs/x/chain.log", "after": "START build", "done": "build id (\\S+)", "note": "{match}" },
    { "name": "Browser specs", "log": "~/runs/x/e2e.log", "count": "^\\s+✓", "fail": "^\\s+✘", "total": 36,
      "done": "^\\s+\\d+ (passed|failed) \\(", "weight": 2 },
    { "name": "Hand check", "log": "~/runs/x/check.txt", "done": "^PASS", "failed": "^FAIL" } ] }
```

- `count`/`fail` are regexes counted in the log; with `total` they make the bar. `done`/`failed` end the step.
- `after` slices the log from the last occurrence of a marker (a shared chain log with several runs in it).
- `note` templates `{n} {total} {failed} {match}`; with no total the note is the log's last line, so a step that
  is a person or an agent can be driven by writing one line to a text file ("running…", then "PASS").
- `frames`: image globs; the newest image is shown under the bars as the live view.
- `page_dir`, `livejob_dir` (or `LIVEJOB_DIR`), `open: false` to not open the browser.

Run: `PLAYWRIGHT_MODULE=<node_modules>/playwright scripts/progress-live plan.json` (in the background). It opens
the page, refreshes every `every_s`, and when every step is done or failed it marks the job finished and archives it.
Example plan: `scripts/progress-example.json`.

## 2. Livestream: `livestream`

A point of view on an agent: what it said it would do, the command it is running and its output, the diff it is
writing, the file it is reading, the image it is looking at, and a feed of recent actions. Terminal look, dark,
one screen. Works for any model or person, because the input is a plain event stream.

**Events** (one JSON object per line; anything can write them):
`{"t": ISO time, "kind": "cmd|out|edit|read|tool|say|test|page|status", "title": "...", "body": "...", "path": "...", "ok": true}`

**Attach** (pick the source that agent has):

| agent | how |
|---|---|
| Claude Code | `livestream watch --name agent --transcript <session .jsonl>` (no hooks needed: it follows the transcript) |
| any other model or agent | have it write events: `livestream emit --events ev.jsonl --kind cmd --title "run tests" --body "yarn test"` |
| a command or script | `livestream run --events ev.jsonl -- yarn build` (streams the command and its output) |
| a teammate | same events file, written by their tool or by hand; watch it with `--events` |
| a browser drive | add `--frames '<shots>/*.png'`; the newest screenshot becomes the live view |

```sh
livestream watch --name agent --title "what I'm working on" --transcript ~/.claude/projects/<proj>/<session>.jsonl \
  [--frames '<dir>/*.png'] [--publish] [--every 3] [--idle-exit 600] [--from-start] [--no-open]
```

- Local page: `~/.axe/livestream/<name>/index.html` (or `LIVESTREAM_DIR`), opened in the browser.
- `--publish`: also renders frames into the live-jobs folder (`LIVEJOB_DIR`, default `~/.axe/livejob`) for the
  site's live viewer, but only when no other job there is running, so it never clobbers a board someone is watching.
- An image the agent reads (a screenshot it is checking) becomes the live view: you see what it sees.

## Recording and replay (small on purpose)

Every run is kept and listed (on axe.onl: /jobs/ → All runs), and each opens as a replay. Space stays small:

- **Frames only on change.** A frame is captured only when the picture changes (bars, notes, the live view, a new
  action). A board that sits still for an hour costs nothing.
- **Keyframes in the archive.** `scripts/livejob-archive` keeps the full record (`status.json`: every log line,
  step and time, a few KB) and at most 120 frames (`LIVEJOB_KEEP_FRAMES`): first, last, every step change, then
  evenly spread. Kept frames are re-encoded as JPEG q62, ≤1280 px wide (Pillow; copied as-is without it). The
  replay plays them at their real times. A long run lands at roughly 5-12 MB instead of 150.
- **Every livestream records**, published or not, and archives itself when it stops (`--idle-exit` or a kill).
- **Older runs:** `scripts/livejob-archive --compact` shows what thinning the existing archive would save;
  `--compact --apply` does it (runs that list no frames are left alone).

## Rules

- **Secrets never reach a frame.** Every value in `~/.axe/secrets/*.env` (8+ characters) and common token shapes
  (API keys, GitHub/Slack tokens, JWTs, `password=…`) are masked as `••••` before anything is drawn. Still: don't
  stream a session that handles credentials on screen, and keep client work behind the signed-in viewer.
- **Watch, don't act.** These tools only read logs and transcripts; they never type, click or send anything.
- **The board states only what the logs show.** A step is done when its `done` pattern appears, not when you say so.
- **Look at it.** Open the page once after starting; check alignment and truncation at 2x before sending a link.
- One live job at a time in the shared feed; a second stream stays local until the first finishes.
