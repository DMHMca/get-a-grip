# Get a grip

A minimalist personal to-do app: a static web app (PWA) on GitHub Pages, used mostly on an Android phone in Chrome. No server, no build step, no frameworks. The owner is its only user.

- Live: https://dmhmca.github.io/get-a-grip/ (branch `main`, root folder)
- The repository is public. Never commit secrets or personal details.

## The owner and how to work with him

- He has very little coding experience. Explain in plain English and give step-by-step instructions for anything he must do, saying exactly what he should see on screen.
- British English. Short, practical, direct prose rather than bullet lists.
- Give web addresses as clickable markdown links with a few words on what each opens. He often works on a phone, where copying is tedious.
- Never ask him to paste secrets into chat. Use the tool's own sign-in.
- He dictates, so messages can be garbled. If a request is ambiguous or he is thinking aloud, say in a sentence or two what you understand and wait for a yes. If it is clear, just do it.
- Never remove or rename something he has not clearly asked you to.
- After each piece of work, say what changed, how to see it, and honestly what was and was not tested.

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
