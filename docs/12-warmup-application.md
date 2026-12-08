# Stage 4 warm-up application

Team: DxBridge AI. Programme: ATF AI Challenge, stage 4 team warm-up. Stage deadline: 2026-12-15 14:29 UTC.

## What was built

The warm-up exercise is a to-do list web application called **Tasklist**, built as plain HTML, CSS and JavaScript modules with no dependencies, no build step and no backend.

| Item | Value |
| --- | --- |
| Public deployment | https://oumacavin.github.io/dxbridge-warmup/ |
| Public repository | https://github.com/OumaCavin/dxbridge-warmup |
| Licence | MIT, Cavin Otieno Ouma and the DxBridge AI team |
| Runtime | Any static file server; the browser loads the files as they are committed |
| Tests | 12 tests on the Node built-in test runner, all passing |

The programme allows the warm-up repository to differ from the final MVP repository, and it is submitted separately, so the warm-up lives in its own public repository with the application at the root. The deployed site and the repository cannot drift apart: the site is served by GitHub Pages from the `gh-pages` branch of that repository, and `scripts/publish.sh` copies the static files from `main` onto that branch whenever they change.

## How the application meets the exercise

ATF had not published the exercise specification when the application was built, so it was built to the standard to-do list exercise: a list of tasks that a user can add, change, complete and remove, with the state kept between visits.

| Requirement | How it is met |
| --- | --- |
| Add a task | A title, an optional priority of low, normal or high, and an optional due date |
| Change a task | The title is edited in place, with the edit control on the task itself |
| Complete and reopen | A checkbox on each task, with the state shown by strike-through and a status line for screen readers |
| Remove a task | A delete control on each task |
| See what is left | Three filters, All, Active and Completed, each showing a live count of the tasks in it |
| Clean up | Clear completed removes every completed task in one action and reports how many were removed |
| Keep the list | Tasks are stored in the browser under localStorage key `dxbridge-warmup.tasks.v1` and survive a reload and a closed tab |
| Move the list | Export writes the list as a JSON file, and import reads one back into the application |
| Know what is late | A task past its due date is flagged in the task metadata, and the flag is a word as well as a colour |
| Work on a phone | The layout is mobile first and the layout reflows to a single column on a narrow screen |
| Work without an account | No sign-in, no server, no network call, no analytics, no third-party request |

## Engineering decisions

- **No dependencies and no build step.** The application is the files in the repository. There is nothing to install, nothing to compile and nothing that can break between the reviewer's clone and the running site.
- **Logic separated from the interface.** `src/store.js` holds the task model, persistence, filtering and import and export, and never touches the DOM. `src/app.js` renders and wires the events. That split is what lets the test suite run in Node with no browser.
- **User text is written with `textContent`, never `innerHTML`**, so a task title can never become markup.
- **Storage failure does not break the application.** If localStorage is unavailable or full, the application keeps working in memory rather than throwing. Corrupt stored data is treated as an empty list, not as an error the user has to clear.
- **Accessibility is part of the build.** Every control has a label, the status line is a live region, focus is always visible, touch targets are at least 44 pixels, and colour is never the only signal.

## Tests

```
npm test
```

The twelve tests cover creating a task and rejecting an empty title, completing and reopening, editing, deleting, filtering by state, clearing completed tasks, persistence across a reload, recovery from corrupt stored data, the export and import round trip, rejection of a file that is not a task list, and notification of subscribers.

## What was checked before submission

- All twelve tests pass on the Node built-in test runner.
- The application was driven in a headless Chromium browser against the deployed site: adding tasks, completing a task, the filter counts, the overdue flag, persistence across a reload, the filter switching, the keyboard shortcut and the export. No page errors and no console errors were raised.
- The deployed HTML was compared byte for byte with the committed `index.html`, so the reviewer sees exactly the code in the repository.

## What is deliberately out of scope

There is no account, no server and no network call, no sync between devices and no collaboration. The warm-up is about shipping a working, reviewable web application rather than building a service. Multi-user features wait for the DxIntel build, where they would need real identity, real authorisation and a real data agreement behind them.
