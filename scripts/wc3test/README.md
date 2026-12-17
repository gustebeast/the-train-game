# Automated in-game testing

Runs the built map in a real Warcraft III 3.0 on a hidden display and prints
what the tests measured. Nothing appears on the user's screen.

```bash
npm run build
scripts/wc3test/wc3-test damage burn
```

```
[  0.2s] agent1: reusing the parked game
[ 12.6s] map is live
PASS damage (9s)
    empty=7.50
    ...
[ 36.7s] all passed
```

Use it whenever a question is only really answerable in-game: damage dealt,
whether an ability applied, a unit's state after some interaction.

## Running tests

| Command | What it does |
|---|---|
| `wc3-test damage burn` | These tests, in order, in one match |
| `wc3-test --all` | Every registered test except `bf*` (about 8.5 minutes) |
| `wc3-test --timeout 400 bfarena` | More than the default 180 s per test |
| `wc3-test --chat=-lobby --shot out.png` | Type chat commands, then save a screenshot |
| `wc3-test --fresh ...` | Restart the game instead of reusing a parked one |
| `wc3-test --keep ...` | Stay in the match afterwards, to poke at it |
| `wc3-test --close` | Shut down the parked copies |

- It tests the map built in **the worktree you are standing in**; `--map FILE`
  overrides that. It exits 0 only if every test passed.
- **Name several tests in one call.** Starting costs about 40 s, or 13 s with a
  parked game. They share one world, so a test must set up its own state. If a
  batched result disagrees with a single run, believe the single run and fix
  the test's setup.
- Run only the tests your change affects. `bf*` are boss-balance measurements
  with no pass condition; run them by name.
- A run can wait its turn: there are two copies, `agent1` and `agent2`, shared
  by every agent. It takes whichever is free. Don't pass `--copy` without a reason.

It refuses to run a map older than `src/` or `maps/` (a pass against the
previous build is worse than a failure) and a test the map does not have.
A test also fails if it reports nothing or never calls `t.done()`. Nothing is
retried: a retry hides the bug that made it necessary.

## Writing a test

```ts
// src/tests/myTest.ts, then add `import './myTest';` to src/tests/index.ts
import { registerTest } from './testKit';

registerTest('mystuff', t => {
  const peasant = Unit.create(Players[0], PEASANT_ID, 0, 0, 0)!;
  t.report('startingHp', GetUnitState(peasant.handle, UNIT_STATE_LIFE));
  t.after(1, () => {
    t.report('hpAfter1s', GetUnitState(peasant.handle, UNIT_STATE_LIFE));
    peasant.destroy();
    t.done();
  });
});
```

| Call | Purpose |
|---|---|
| `t.report(key, value)` | Record a measurement |
| `t.expect(key, got, want)` | Record it, as a FAIL if it differs |
| `t.fail(key, reason)` | Record a failure and keep going |
| `t.after(seconds, fn)` | Delayed callback whose errors are reported |
| `t.guard(fn)` | The same for any other callback, such as a trigger action |
| `t.done()` | Finish. Always call it, on failure paths too |

How tests break themselves:

- **A bare `Timer` or trigger action.** WC3 swallows anything thrown inside
  one, so a crash looks like a hang. Use `t.after` and `t.guard`.
- **A stored callback type without `this: void`.** typescript-to-lua then
  shifts every argument by one.
- **Creating triggers at module scope.** That runs during map init and can kill
  the load, which shows up as "never wrote its ready marker".
- **Measuring through a trigger registered after the code under test.** You see
  the world after that code has run.
- **Two agreeing zeros are not a control.** Make the control something you have
  confirmed works.
- **A native is not the player's click.** Shop purchases and anything that
  depends on selection behave differently; use `--keep` and real clicks.
- **Random inputs.** Pin them.

`initTestKit('mystuff')` in `src/main.ts` starts that test as soon as play
begins. It is handy while iterating; leave it out of what you submit.

## When something fails

The last line names a screenshot. Look at it first.

| Message | Meaning |
|---|---|
| `STALE BUILD` | Run `npm run build` |
| `the map never wrote its ready marker` | The map threw while loading, or `main.ts` does not call `initTestKit()` |
| `never called t.done()` | A path in the test never finishes, or an error was swallowed |
| `The USER must sign this copy in once` | The saved Battle.net session died. Ask the user to run the command it prints; never enter a password yourself |
| `disconnected: this Battle.net account signed in somewhere else` | The account was used elsewhere while the game was in its menus. Run it again |
| `never saw the "..." screen` | A menu changed, perhaps after a WC3 update. Tell the lead |
| `could not park the game` | Harmless: the results stand, and the next run starts fresh |

## How it works

- **The game** is WC3 3.0 under GE-Proton in a headless gamescope, 1280x720 at
  30 fps. Copies live in `~/WC3/copies/<name>` and share their disk space.
  **`ge` is the user's own client: never drive, change or stop it.**
- **Starting it.** 3.0 is always online. The Battle.net app signs in from its
  saved session and is then told to launch WC3. `-loadfile` only reaches the
  login screen, so the runner clicks through the menus and recognises each
  one from the pictures in `screens/`.
- **Parking.** After a match the game goes back to the map list and stays open
  for 15 idle minutes (about a third of a core). Freezing the process instead
  drops its connection.
- **One account.** All copies share a Battle.net account, and a sign-in
  disconnects every other copy. A running match carries on unharmed, but that
  copy cannot be parked afterwards. `~/WC3/signin.lock` lets one copy at a time
  go from sign-in to a live map, so a sign-in never hits another in its menus.
- **Map names.** WC3 refuses a map whose bytes changed under a name it already
  knows, so each run uses a new `ZZ<number>.w3x`.
- **The ready marker** is written from a game timer, which only ticks once play
  has begun. Init itself runs behind the "press any key" screen.
- **Input** is sampled once per frame, so keys and clicks are held for a
  moment. Typing faster drops characters.

`wc3-run` starts a program on a copy's hidden display; `wc3-bnet <copy>` opens
its Battle.net app on the normal screen for the user to sign in.
