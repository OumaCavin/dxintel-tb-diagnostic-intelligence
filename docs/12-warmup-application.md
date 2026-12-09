# Stage 4 warm-up application

Team: DxBridge AI. Programme: ATF AI Challenge, stage 4 team warm-up. Stage deadline: 2026-12-15 14:29 UTC.

## What was built

The warm-up exercise is a to-do list web application with user accounts, called **Tasklist**. It is a server-backed application: accounts, lists and items live on the server, so signing in from another browser shows the same data, and one account can never read or change another's.

| Item | Value |
| --- | --- |
| Public deployment | https://dxbridge-warmup.onrender.com/ |
| Public repository | https://github.com/OumaCavin/dxbridge-warmup |
| Test account | judge@dxbridge.ai / Tasklist!2026 |
| Licence | MIT, Cavin Otieno Ouma and the DxBridge AI team |
| Stack | Node 22, node:http, node:sqlite, plain HTML, CSS and JavaScript modules |
| Dependencies | None. There is no node_modules, no bundler and no build step |
| Hosting | A container service on Render, described below |
| Tests | 40 tests on the Node built-in test runner, all passing, plus a browser walkthrough |

## The brief, and how each requirement is met

ATF published the exercise brief on 2026-12-08, and the requirement that decided the architecture was the one about data: lists and items must be stored on the server, a user must see the same lists from another device, and one user must never be able to reach another user's data, including by editing a URL. A browser-only list cannot meet that, so the application was built as a server-backed service.

| Requirement in the brief | How it is met |
| --- | --- |
| Sign up with an email or username and a password | The create-account tab takes an email, an optional username and a password, and signs the new account straight in |
| Sign in and sign out | The sign-in tab takes an email or a username and a password; sign out is in the header |
| The session persists across refreshes | The session is a server-side record referenced by an HttpOnly cookie, so it survives a reload and a closed tab until it expires or the user signs out |
| Signed-out visitors reach no list data | Every data request without a session is refused with 401, and the application page sends a visitor who is not signed in to the login page |
| Clear errors for wrong credentials, duplicate accounts and empty fields | Each case has its own message. A wrong password and an unknown account return the same message, so accounts cannot be guessed by the wording |
| Create a list with a name | The sidebar creates lists by name |
| Rename a list | The rename button asks for the new name |
| Delete a list, with a confirmation step | The delete button asks for confirmation before the list and its items are removed |
| See all of their own lists, and only their own | Every query is filtered by the signed-in user, and a request for another user's list is answered with 404 rather than with the data |
| Add an item to a list | The item field and the add button, with an optional due date |
| Edit an item's text | The edit control on each item changes the text in place |
| Mark an item as done, and not done again | The checkbox on each item |
| Done items look different from open ones | Completed items are struck through, dimmed and moved below the open ones |
| Delete an item | The delete control on each item |
| Each list shows how many items are open | The sidebar shows "n open" per list and the list header repeats the count |
| All lists and items are stored on the server | They are rows in a SQLite database on the server, not in the browser |
| The same lists from another browser or device | The account is what carries the data, so signing in anywhere shows the same lists |
| One user can never read or change another user's data | Ownership is checked on every read and every write. Editing an identifier in a URL returns 404, and the tests cover read, write and delete for a second account |
| Live on a public HTTPS URL that judges can open | The service is deployed on Render behind HTTPS |
| Any hosting platform | Render, with the configuration in the repository |
| Any language, framework and database | Node 22 with the built-in HTTP server and the built-in SQLite module |
| Passwords never stored in plain text | Passwords are hashed with scrypt, a per-user random salt and a work factor of 16384, and verified with a timing-safe comparison |
| Secrets and API keys out of the repository | The application needs no secret at all. There is no API key, no signing secret and no external service |
| All traffic over HTTPS | The session cookie is marked Secure and the platform terminates TLS |
| Usable on a phone and a desktop | The layout is one column on a phone and two on a desktop, with touch targets of at least 44 pixels |
| Usable without instructions | The screens name their own controls: "New list", "New item", "Add task" |
| Reproducible from the README | There is nothing to install. The README gives the two commands |
| README covering what was built, the stack, how to run it locally and known issues | The repository README covers all four |
| A test account with a list and a mix of done and open items | The judge account is created when the server starts with an empty database. It holds two lists and five items, one of them done and the rest open |

## The test account

| Field | Value |
| --- | --- |
| Email | judge@dxbridge.ai |
| Password | Tasklist!2026 |

The account is seeded on every start when the database is empty, so it is always there for a reviewer, even on a platform that gives the service an ephemeral disk. The sign-in page also shows these details, so a judge can start without hunting for them.

## Stack and hosting

| Part | Choice | Why |
| --- | --- | --- |
| Language | JavaScript, ECMAScript modules, Node 22 | The same language on the server and in the browser |
| HTTP | node:http | No framework to keep up to date |
| Database | SQLite through node:sqlite | A real server-side database with no service to sign up for |
| Passwords | node:crypto scrypt | A memory-hard function built into Node |
| Sessions | Server-side records, HttpOnly cookie | Sessions can be revoked, and they expire |
| Front end | Plain HTML, CSS and JavaScript modules | No build step, so the running site is the committed code |
| Hosting | Render, container service, free plan | A public HTTPS URL with no card-free alternatives that need no account |

The repository carries the Dockerfile and a configuration file for Render, Fly.io and Railway, so the application can be moved to another platform without code changes.

## Security

- Passwords are hashed with scrypt and never stored as text. The test suite checks that the password does not appear in the database file.
- A wrong password and an unknown account produce the same message, so the sign-in page cannot be used to discover which accounts exist.
- Ten wrong passwords for one account in fifteen minutes lock that account for the rest of the window. A successful sign-in clears the counter.
- Every query is scoped to the signed-in account, and a request for another account's list or item returns 404 rather than the data.
- The session cookie is HttpOnly, SameSite=Lax and Secure, and is cleared on sign-out.
- State-changing requests are refused if the Origin header does not match the site.
- The response carries a content security policy that allows only same-origin scripts, styles and connections, plus nosniff, deny-frames and no-referrer.
- The application makes no third-party request and loads no third-party script, so there is no analytics, no tracker and no supply-chain exposure from a script tag.
- The repository holds no secret, because the application needs none.

## Tests

The suite covers the account rules, the session rules, the list and item rules, the isolation between accounts, the throttling, the seeded judge account and the fact that a password never reaches the database as text. The interface was also driven in a headless Chromium browser against the running service: signing up, creating a list, adding and completing items, the filters, renaming a list, signing out, signing back in with the judge account, and confirming that the second account sees only its own lists. No page errors and no console errors were raised.

## Known issues

- The database file is the only store, so on a platform that gives the service an ephemeral disk, anything a user creates is lost if the service is replaced. The judge account is re-seeded on every start, so it survives that.
- There is no password reset, because that needs an email service the deployment does not have. The brief lists it as a stretch goal.
- There is no sharing between accounts and no drag-and-drop reordering, both of which the brief lists as stretch goals.
- The judge account has a known password, because it is a demonstration account for reviewers.
