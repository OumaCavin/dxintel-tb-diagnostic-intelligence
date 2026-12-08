# ATF Stage 4 warm-up form answers

Team: DxBridge AI. Stage: 4, team warm-up. Team deadline: 2026-12-15 14:29 UTC.

## Public deployment URL

https://oumacavin.github.io/dxbridge-warmup/

## Warmup GitHub repository

https://github.com/OumaCavin/dxbridge-warmup

The programme allows the warm-up repository to differ from the final MVP repository, so the warm-up has its own public repository with the application at the root. The deployed site is served by GitHub Pages from the gh-pages branch of that repository, which means the running application and the committed code are the same files.

## What was built

A to-do list web application called Tasklist: add a task with an optional priority and due date, edit it in place, complete and reopen it, filter by state with live counts, clear completed tasks, export and import the list as JSON, and keep the list between visits in browser storage. It runs on plain HTML, CSS and JavaScript modules, with no dependencies, no build step, no account and no network call. The layout is mobile first, the controls are labelled, the status line is a live region, touch targets are at least 44 pixels and colour is never the only signal.

The full record is in [../docs/12-warmup-application.md](../docs/12-warmup-application.md).

## Checks made before submitting

1. The twelve tests in the warm-up repository pass on the Node built-in test runner.
2. The deployed site was driven in a headless Chromium browser: adding tasks, completing a task, the filter counts, the overdue flag, persistence across a reload, switching filters and the keyboard shortcut all work, with no page errors and no console errors.
3. The deployed HTML was compared byte for byte with the committed index.html, so the reviewer sees exactly the code in the repository.
4. The deployment makes no third-party request, carries no third-party script and contains no tracking.

## Note on the exercise specification

ATF had not published the exercise specification when the application was built, so it was built to the standard to-do list exercise. If ATF publishes specific requirements, the application will be adjusted to them and this repository will be updated; the deployed site is republished from the same repository by the publish script.
