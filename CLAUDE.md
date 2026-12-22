# Get a grip

A minimalist personal to-do app: a static web app (PWA) on GitHub Pages, used mostly on an Android phone in Chrome. No server, no build step, no frameworks. The owner is its only user.

- Live: https://dmhmca.github.io/get-a-grip/ (branch `main`, root folder)
- The repository is public. Never commit secrets or personal details.

## The owner and how to work with him

- Not a programmer, but technically and strategically expert. Explain code and tool terms; do not simplify the reasoning.
- British English. Be terse. When something is finished, say so in a line. Beyond that, say only what he needs to know, decide or do, including anything that failed, was not checked or carries a risk.
- Do the work yourself wherever your tools allow, including in the browser. Hand him only what you cannot or must not do.
- When he must act, give one simple step, then stop. He usually replies with a screenshot; check it, then give the next. Put anything to copy in its own block, and give web addresses as clickable links.
- Major work, or anything hard to undo: agree the goals, structure, pitfalls and plan with him first. Quick jobs: state the approach and main pitfall in a line or two, then get on with it.
- If an attempt fails, find out why before trying again.
- Use a tested script, not a model, for anything that must be repeatable.
- He dictates, so messages can be garbled. If a request is ambiguous, say what you understand and wait for a yes.
- Never remove or rename something he has not clearly asked you to.
- Never ask him to paste secrets into chat.

## Where to look

- `index.html`: the whole app. `sw.js`: the offline cache.
- `TASK-MODEL.md`: what a task is and the rules for subtasks, moving and finishing. Read it before changing task behaviour, and update it first if a rule changes.
- `OVERVIEW.md` (plain-English overview), `README.md` (public documentation), `privacy.html`: keep these true whenever a feature is added, changed or dropped.
- `inbox/`: the Cloudflare Worker behind the Inbox, with its own tests (`inbox/test.mjs`). The key is a Worker secret and must never be committed.
- `docs/HISTORY.md`: the full decision log. Search it when you need to know why something is as it is; do not read it all.
- `next/` is the old preview and `household/` only redirects. Do not develop either.
- `cleanup/`, `dictate/` and `chatrite-project/` are old ChatRite copies. Work on ChatRite in its own repository, https://github.com/DMHMca/ChatRite. Do not delete these copies without asking: installed programs may still check them for updates.
- Get a Grip Household is a separate fork in its own repository. Never change it from here.

## Product rules (do not change without asking)

- No due dates, priorities, streaks, scores or "overdue". The order of the list is the only priority.
- The day is a menu, not a timetable. It is built from the Big and Small lists, in the owner's own order. Master is a reference list.
- Subtasks go one level deep only.
- "Wait" is a snooze, never a deadline.
- Items sent to the Inbox reach a list only when the owner files them.
- Say "big tasks" and "small tasks". Neutral wording throughout.

## Design

- Plum accent, no red or green; big is blue, small is amber, warnings are dark amber. Light and dark themes must both work.
- Atkinson Hyperlegible type, touch targets of 44px or more, visible focus, labels on controls.
- A Material 3 restyle for Pixel phones is planned but not started. Read `docs/material3-pixel-guidelines.md` and its entry in `docs/HISTORY.md`, then agree the plan with the owner before building.

## Pitfalls

- The main app's Drive file is `get-a-grip-next-data.json` (`DFILE`), despite the name. Changing it, or the built-in sign-in (`DEFAULT_CID`), cuts devices off from their data.
- Data lives in `localStorage` under `tasks.v1` and `gag.*`. Never change its shape, or the backup format, without a migration.
- The old preview and the household app share this web address, and so its browser storage. Keep storage keys and cache names distinct.
- `mergeDocs` must give the same answer on every device, or devices rewrite the Drive file in turn for ever.
- Do not retry Google sign-in in the background: it caused endless flashing on Android. Wait for a tap.
- Never redraw a text box while the owner is typing in it (`softRender`, `patchAround`).
- Local variables can shadow top-level functions in `index.html`; check a name is free before using it.

## Releasing

1. Test in a scripted browser at phone size. The older test suites named in the history are lost.
2. Raise both `APP_VERSION` in `index.html` and `CACHE` in `sw.js`.
3. Commit with a plain-English message and push to `main`.
4. Tell the owner to wait for the green tick on the Actions page, then close and reopen the app once or twice.

Record decisions and version notes in `docs/HISTORY.md`, not here. Add to this file only what every session needs.
