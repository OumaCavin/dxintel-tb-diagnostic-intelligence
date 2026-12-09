# ATF Stage 4 warm-up form answers

Team: DxBridge AI. Stage: 4, team warm-up. Team deadline: 2026-12-15 14:29 UTC.

## Public deployment URL

https://dxbridge-warmup.onrender.com/

## Warmup GitHub repository

https://github.com/OumaCavin/dxbridge-warmup

The programme allows the warm-up repository to differ from the final MVP repository, so the warm-up has its own public repository with the application at the root. The deployed service builds that repository on every push, so the running application and the committed code are the same files.

## Test account

| Field | Value |
| --- | --- |
| Email | judge@dxbridge.ai |
| Password | Tasklist!2026 |

The account is created when the service starts with an empty database. It holds two lists, "Site preparation" and "Follow-ups", with five items between them, one of them completed and the rest open, so a reviewer can start straight away. The sign-in page shows these details as well.

## What was built

A to-do list web application with user accounts. A visitor signs up with an email or a username and a password, signs in, and is taken to their lists. Each list holds items that can be added, edited, completed, reopened and deleted, and the list shows how many items are still open. Completed items are struck through, dimmed and moved below the open ones. A list can be created, renamed and deleted, and deleting one asks for confirmation first.

The lists and items are stored on the server in a SQLite database, not in the browser, so signing in from another device shows the same data. Every query is scoped to the signed-in account, and a request for another account's list or item is answered with 404 rather than with the data.

The stack is Node 22 with the built-in HTTP server and the built-in SQLite module, and the interface is plain HTML, CSS and JavaScript modules. There are no npm dependencies, no bundler and no build step, and the application needs no API key or other secret. Passwords are hashed with scrypt, sessions are server-side records behind an HttpOnly cookie, and the deployment serves only same-origin scripts, styles and connections.

The full record, including how each requirement in the brief is met, is in [../docs/12-warmup-application.md](../docs/12-warmup-application.md).

## Checks made before submitting

1. The forty tests in the warm-up repository pass on the Node built-in test runner, covering accounts, sessions, lists, items, the isolation between accounts, the sign-in throttle, and the fact that a password never reaches the database as text.
2. Seventeen checks were run against the live address: the health check, the redirect of a signed-out visitor, the refusal of an unauthenticated data request, signing up, a duplicate account, a wrong password, creating a list, adding and completing an item, the open count, a second account being unable to read or change the first account's list and item, and the judge account signing in with its seeded lists. All seventeen passed.
3. The live application was driven in a headless Chromium browser: signing up, creating a list, adding and completing items, the filters, renaming a list, signing out, signing back in with the judge account, and confirming that the second account sees only its own lists. No page errors and no console errors were raised.
4. The deployment makes no third-party request, carries no third-party script and contains no tracking.

## Note on the exercise specification

ATF published the exercise brief on 2026-12-08, and the application was built to it. The requirement that decided the architecture was the one about data: lists and items must be held on the server, a user must see the same lists from another device, and one user must never be able to reach another user's data, including by editing a URL. A browser-only list cannot meet that, which is why the warm-up is a server-backed service rather than a static page.

If ATF publishes anything further, the application will be adjusted to it and this repository will be updated. The deployment rebuilds from the repository on every push, so a change goes live without any further step.
