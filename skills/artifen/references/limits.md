# Limits

What a live app's code can do in one request, what to build somewhere else, and what happens when a plan's allowance runs out.

## One Request

Each request to a site, and each scheduled run, gets at most 30 seconds of CPU time. Time spent waiting on a fetch or the database does not count, but work done in code does: parsing a large file, resizing images, or looping over thousands of rows. Each request can also make only a limited number of outbound fetches.

A request past either limit stops, and the visitor sees "This page took too long". A scheduled run past it stops too. Other requests to the site are not affected.

A site's code and saved data have two approximate rate limits, counted separately in each region that handles the requests: 600 a minute from one visitor's address, and 6,000 a minute from everyone together. Traffic well above either can still pass, and past them only some requests may be refused. A request with a site key also meets its key's own limits, and saving or removing saved data meets tighter limits per visitor and per site. Code that calls a site in a loop, such as a script with a site key, waits as long as the refusal's `Retry-After` header or `details.retry_after_ms` says, then tries again, and slows down if refusals continue. A live app's static files, such as its scripts, styles, and images, do not count. A refused request runs none of the site's code and reaches none of its saved data: a visitor sees "This site is busy", and saved data, or a request with a site key, answers `rate_limited`. These limits are the same on every plan. Reading saved data and asking who is signed in do not count toward the plan's server requests, and saving or removing data does.

- Keep work per request small: page through data, and let SQL filter and sort rather than code.
- Split a long job across scheduled runs, each doing one batch and saving where it stopped.
- When a build passes but a page fails in use, read the server log with `read_site_logs` and `source: "server"`.

## Heavy Or Long Work

A site serves pages, APIs, scheduled jobs, and its own data. Waiting on AI, a fetch, or the database costs no CPU time, so a request or scheduled run can make several AI calls. Work that needs more CPU than one request or run gets, or that keeps going long after a visitor would stop waiting, runs another way:

- An AI agent that keeps working on its own for a long time.
- Video or audio processing, large file conversion, or anything else that needs minutes of CPU.

Build that part outside Artifen and have the site call it, keeping its keys with `set_site_secret`, or split it into batches across scheduled runs. Tell the person which part does not fit and why, and offer the closest way that does.

## Plan Allowances

Each workspace's plan sets allowances for what its sites keep and use. Never state a number from memory. The workspace's payer sees their usage, across the workspaces they pay for, in the Artifen app under Settings, then Usage, and changes the plan under Settings, then Billing.

- **A tool call past an allowance** answers `quota_exceeded` and changes nothing. `details.allowance` names the allowance, and `details` may add numbers such as `limit`, `used`, and `renews_at`. Tell the person what the message says. Remove things only with their agreement.
- **Sites past the plan's site allowance**, the newest first, refuse changes, publishing, and upload links that way, and their server features pause, as the next point describes. They still serve their files, sites that are pages still open, and reading and deleting them still work. Restoring a site from Trash needs room under the allowance.
- **A site whose server use or database size is past its plan** keeps serving its files, still opens if it is a page, and its server features pause. Server requests are counted across every site the payer's plan covers, so once they run out, those sites pause together. A site also pauses this way, alone, once it has used its share of the month: at most half of the usage budget, and half of the server requests and CPU time inside it, so the payer's other sites keep running. It runs again when the month renews or the plan grows. While sites are paused, no visitor's request runs any of a live app's code: a signed-out visitor opening its home page gets a still copy of that page as it was at its last publish, with its buttons and forms not working, and any other page its code renders and anyone else signed in get "This app is paused", except that the site's owner gets a page leading to the site in Artifen, and a request with a site key gets `quota_exceeded` in JSON. Its static files, such as scripts, styles, images, and pages it ships as files, still load, though what their scripts ask of its code gets the paused answer. A page with saved data keeps showing it and takes no new entries. No copy is kept of a home page that sets a cookie, says `Cache-Control: private` or `no-store`, or sends `Vary: *`, so its signed-out visitors get "This app is paused" too. The copy keeps what the page showed at that publish, and the next publish replaces it. Separately, an AI or email call in a live app's code fails with a message that the allowance is used up once that allowance or the site's share of the budget runs out, so site code should catch that and show a plain message instead of breaking the page. The pause ends when the allowance renews or the plan grows, or, when the site's database is too large, within a few hours of a published migration deleting enough data that the live and preview databases together fit the allowance again, since the size is measured hourly.
- **What paused a live app**, for a request with a site key, is in `details.paused_by` of its `quota_exceeded` answer, with a message and a hint saying what ends it: `plan` (the plan no longer covers the site), `usage` (the month's usage is used up), `database` (this site's saved data is over the plan's limit), `account_database` (the saved data of all the sites the plan covers is), or `archived` (the app is archived until its owner unarchives it, with no `Retry-After`). `details.allowance` stays `serverFeatures` for every cause.
- **Changes to a page** (a site with no `package.json`) count no build, and no plan limits them. Only a script that makes hundreds of changes in a day is stopped, with `quota_exceeded` and the day it renews. Publishing counts no build either.
- **Live app builds a day** are an allowance. Each build of a live app that runs counts one, a failed one included, and may take 5 minutes, whose time draws on the usage budget. Batch related edits into one change, and read the build's errors before sending the next.
- **Once the day's live app builds, the budget, or the site's half of the budget are used**, a change to a live app, or one that adds `package.json` to a page, is refused before it is saved. A push, a restore, or a change from GitHub is saved, and its build fails with the plan's words, so the address keeps what it served until a build runs after the allowance renews or the plan grows.
- **A few of one account's live app builds run at once.** The rest wait their turn, and one that waits too long is built again a minute later.
- **A new account** has limits, during its first days, on how many sites it creates in a day and how many it opens beyond the people invited to them. Past either it answers `rate_limited` with `retry_after_ms`, or `limit_reached` with the date the limit lifts.
