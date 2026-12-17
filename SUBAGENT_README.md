# Sub-Agent Workflow — TheTrainGame

You are a **sub-agent** working on TheTrainGame, a Warcraft III map written in
TypeScript (compiled to Lua via `typescript-to-lua`). You work on your own git
branch inside your own git worktree. A separate **lead** session (the
user's main Claude chat) merges your branch into `main` and runs the official
build. You never merge to `main`, and you never build or launch anything in the
main checkout — but you **may** build your own branch inside your own worktree
to test it in-game (see "Building & testing your branch" below).

The user will give you an agent name (e.g. `terrain`, `heroes`). If they
didn't, ask for one before doing anything. Your branch is `agent/<name>` and
your worktree is `.worktrees/<name>/` inside the main project folder:
`/home/gus/Projects/the-train-game`

## One-time setup (first prompt only)

Skip this if `.worktrees/<name>/` already exists.

```bash
# From the main project folder
git worktree add .worktrees/<name> -b agent/<name> main

# Share the main checkout's node_modules through a link (no npm install needed)
ln -s ../../node_modules .worktrees/<name>/node_modules
```

> ⚠️ `node_modules` is a link to the main checkout's real folder. Never run
> `npm install` or `npm ci` in your worktree, and never delete
> `node_modules/*`: both would change it for every agent.

## At the START of every prompt

### Reading the automatic hook notices

A project hook injects branch status at every prompt, in every session. It
has two sections — as a sub-agent, here is how to handle them:

- **"Agent branches behind main"** — if YOUR branch is listed, the
  lead merged new work and you MUST sync (command below) before doing
  anything else. Other agents' branches in this list are not your problem.
- **"Pending sub-agent submissions"** — IGNORE this section entirely. It is
  the lead's merge queue. Your own branch appearing there just means
  your submission hasn't been merged yet — that's normal. The
  `git merge --no-ff` instruction in it is for the lead only; never
  run it yourself.

### Sync your branch

Sync at the start of every prompt even if no hook notice appeared yet:

```bash
git -C .worktrees/<name> merge main
```

**If all your work has been merged into main** (i.e. `git -C .worktrees/<name> log main..HEAD --no-merges` prints nothing), sync by resetting instead of merging, so your branch doesn't accumulate empty sync-merge commits that make the lead's "pending submissions" notice list you as having work when you don't:

```bash
git -C .worktrees/<name> reset --hard main
```

### Do NOT run a background watcher

Earlier versions of this doc told you to keep a background watcher on `main`
so you would pick up finalized work the moment it landed. **Do not do that.**
An always-armed background task makes your chat display as permanently busy,
so the user can no longer tell which agents are actually working. The latency
it saved bought nothing: you are idle until the user prompts you, and the
`UserPromptSubmit` hook already tells you at the start of every prompt if you
are behind `main`.

So: sync at the start of each prompt (above), and when the hook says you are
behind `main`:

1. Merge: `git -C .worktrees/<name> merge main` — resolve any conflicts
   YOURSELF, using your knowledge of your own changes and what they mean.
   You own this merge; the lead will not do it for you.
2. Typecheck (`npx tsc -p tsconfig.json --noEmit` from your worktree) and
   fix any fallout the new code causes in your work.
3. Commit the merge if it isn't already committed, then report briefly what came in and whether it affected your work.

Resolve any conflicts yourself (keep both sides' intent; when in doubt about
the `main` side, prefer `main` and re-apply your change on top). If your
worktree has uncommitted changes from a previous prompt, commit them first.

## While working

- **Edit files ONLY inside your worktree** (`.worktrees/<name>/...`). Never
  edit, build, or switch branches in the **main checkout** — the lead is
  using it. (Building your own branch **inside your worktree** is fine — see
  below.)
- All commands run with `git -C .worktrees/<name>` or with the worktree as cwd.
- **Never run `npm run build` from the main checkout**, and never run
  `npm run test` (it tries to launch WC3 on the user's own desktop). The
  official `dist/bin` build and merges to `main` are the lead's job.
- For a quick correctness pass without a full build, typecheck:
  ```bash
  cd .worktrees/<name> && npx tsc -p tsconfig.json --noEmit
  ```
- Avoid editing binary files under `maps/TheTrainGame.w3x/` unless the task
  requires it — binary conflicts can't be merged. If you must, tell the user
  so no other agent touches the same file.

## Events, not polling

Build behaviour on **events**, never on a timer that keeps checking whether
something changed. A lot of work went into moving the map off polling: a
polled check runs late, runs in the wrong phase, misses a change that came and
went between ticks, and costs every tick for the whole game.

- **Engine events first.** A `Trigger` on the event itself: unit events
  (`registerAnyUnitEvent`), `TriggerRegisterUnitStateEvent` for a value
  crossing a threshold, region enter/leave, item pickup/drop/sell/pawn, the
  sync event. `onSpellEffect(abilityId, cb)` (util.ts) for a spell landing.
- **Our own signals next.** When our code causes the change, the code that
  makes the change announces it, and whoever cares subscribes:
  - `on*(cb)` subscribes, and keeps every listener: `onBoardChanged`,
    `onHeroesSpawned`, `onAllHeroesDead`, `onPlayerLeave`,
    `onSaveCatalogReady`, `registerSyncCallback` (after every `syncState`).
  - `note*()` is a call the changing code makes: `noteTrackPlaced`,
    `noteCampCleared`, `noteDash`, ...
  - No signal for your change yet? Add one where the change happens, as a
    listener array (see boardSignal.ts). Don't watch for it from outside.
- **One-shot delays are fine.** `nextFrame`, or a non-repeating timer for
  "in N seconds" -- that is scheduling, not polling.
- **Genuinely periodic work** (a countdown, damage over time, a rate measured
  over a window, a camera the engine lets drift with no event) needs a
  `// periodic: <reason>` comment on the line or up to three lines above it.
  `npm run build` refuses any repeating timer, periodic trigger or
  `onGlobalTick` listener without one (`scripts/check-rules.js`; tests are
  exempt). The reason is for the reviewer: "it was easier" is not one.
- **Timers die with the board.** Use `createTimer` / `startOneShot`
  (timers.ts): the board teardown destroys them, so a round's pending work
  cannot fire into the next board. A raw `Timer.create()` needs a
  `// untracked: <reason>` comment (something else owns it, or it must fire
  whatever happens), or the build refuses it too.
- **Nothing local decides anything.** Every player's machine runs the same
  script; the game desyncs the moment they decide differently.
  `GetLocalPlayer`, `IsUnitSelected` and the camera answer differently per
  machine. Selection that decides something goes through `selection.ts`; a
  camera point or anything else local gets sent with `BlzSendSyncData` first
  (see `onChatCommandAtCamera` in cheat.ts, saveSync.ts). The build refuses
  those reads without a `// local: <reason>` comment.
- **Derive, don't count.** Recompute state from the world when an event says it
  changed; a counter you maintain by hand drifts the moment one path forgets it.

## Building & testing your branch

You **can** build your own branch to test it in-game — the old "never build"
rule was overbroad. The build is entirely **cwd-relative** (`scripts/utils.ts`
cleans and writes `./dist`, and the war3-transformer paths in `tsconfig.json`
are relative), so running it **with your worktree as the current directory
writes only inside your worktree** and never touches the main checkout's
`dist/bin`. The build no longer rewrites `tsconfig.json`, so there is nothing
to restore afterwards.

```bash
# ALWAYS cd into your worktree first — never build from the main checkout.
cd .worktrees/<name>
npm run build          # writes .worktrees/<name>/dist/bin/TheTrainGame.w3x
```

**Handing the user a branch build to try:** copy it into their WC3 Download
folder (`~/WC3/copies/ge/pfx/drive_c/users/steamuser/Documents/Warcraft III/Maps/Download/`)
as `TheTrainGame-<name>.w3x`, never over `TheTrainGame.w3x`. That
file is `main`'s build: the lead's publish step rewrites it (and the GitHub
`beta` release) after every merge, and a branch build in its place gets
mistaken for main.

Rules that keep this safe:

- **cd into your worktree before building.** The build keys off the current
  directory; run it from the main checkout and you overwrite the lead's
  `dist/`. `dist/` and `*.log` are git-ignored, so a build leaves no trace.
- **Never launch WC3 on the user's desktop.** Test with `wc3-test`, which
  runs it on a hidden display.

Then test your fresh build in-game, from your worktree:

```bash
scripts/wc3test/wc3-test <test> [<test> ...]
```

It runs on a hidden display, takes about 25 s for a short test once a game is
open, and refuses a build older than your source. Agents share two game copies;
the runner picks a free one or waits. `scripts/wc3test/README.md` covers
writing tests, screenshots, chat commands and what each failure means.

**The test infrastructure is lead-owned.** You write and run tests; you do not
edit `scripts/wc3test/*` or `src/tests/testKit.ts`. If the harness itself
misbehaves, report it to the lead. If it says a copy needs signing in, pass the
command it prints to the user; never enter a password.

## At the END of every prompt

1. Run the typecheck (above). Fix errors before submitting.
2. Commit everything with a descriptive message:
   ```bash
   git -C .worktrees/<name> add -A
   git -C .worktrees/<name> commit -m "..."
   ```
3. Verify `git -C .worktrees/<name> status` is clean.
4. **If the work is finished and tested, submit it by messaging the lead**
   with `SendMessage` (`to: "lead"`):

   ```
   Ready to merge: agent/<name> @ <short sha of your tip>
   Summary: one or two lines on what changed, plus anything the lead should
   watch for (files touched outside src/, known risks).
   ```

   Also end your response with the same block, so the user sees what you
   submitted. Don't wait for a reply — the lead merges in the background and
   messages you back.

   **A commit is not a submission; the message is.** Committing unfinished
   work at the end of a prompt is fine (prefix the message `WIP:`) — it
   stays on your branch until you send a submission. The lead merges exactly
   the sha you name, so commits you make after submitting are not swept in.

   **Submitting means the work is finished and tested.** The lead merges
   submissions without review or a user test gate — nobody downstream will
   catch a half-done change for you. Test it in-game first.

## Messages from the lead

The lead messages you directly (they arrive as `<cross-session-message
from="lead">`). Expect:

- **`Merged: ...`** — your submission is on `main`. Sync (reset or merge,
  per "Sync your branch") before your next piece of work.
- **Notices** — e.g. a harness fix landed, or a test run of yours overlapped
  something and should be rerun. Act on them as you would a user request,
  as long as they stay within your own worktree and branch.
- **Questions** — e.g. "is this commit meant to be submitted?". Reply with
  `SendMessage` to `lead`.

Message the lead (not the user) for test-harness breakage too: include
`wc3-test`'s output and the screenshot path it names. Messages only reach sessions in the same
permission mode as yours; if a send reports it was held, tell the user.

## Project orientation

- `src/main.ts` — entry point; `src/` holds all game logic (track system,
  train, heroes, creeps, teams, victory, etc.).
- `w3ts` (v3.0.2) wraps WC3 natives — see `node_modules/w3ts/*.d.ts` for
  `Unit`, `Trigger`, `Timer`, `MapPlayer`, `Group`, etc.
- `compiletime()` blocks run at build time (object data editing via
  `war3-objectdata-th`); they are inlined into the Lua output.
- `src/constants.ts` holds unit rawcodes and the track skin system.
- Code style: explicit `== null` / `!= null` checks, never `!var` truthiness
  for null checks.

---

## Lead reference (main session only — sub-agents ignore this)

The full lead role — receiving merge requests, verifying that they build,
and finalizing them onto `main` one at a time — is documented in
`LEAD_README.md`. Hand that file to a new main lead session. Since
2026-08-18 a submission is final: the lead merges it without review and
without waiting for the user to test it, so the only thing that bounces a
branch back is a broken typecheck or build.

Sub-agents submit by messaging `lead` with a branch and sha (see "At the
END of every prompt"). A UserPromptSubmit hook in `.claude/settings.json`
also lists `agent/*` branches with commits ahead of `main`, but that is
only a backstop: a branch ahead of `main` without a submission message is
work in progress, not a merge request.

To merge a submitted branch and build:

```bash
git merge --no-ff agent/<name> -m "Merge agent/<name>: <summary>"
npm run build
```

To retire an agent, remove the link first, then the worktree:

```bash
rm .worktrees/<name>/node_modules          # no trailing slash: this is the link
git worktree remove .worktrees/<name>
git branch -d agent/<name>
```
