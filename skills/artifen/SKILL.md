---
name: "artifen"
description: "Use when building, publishing, updating, or fixing a site, web app, page, game, dashboard, or slideshow on Artifen (artifen.app, artifen.site), and whenever a task calls Artifen's tools such as create_site, write_site_file, or publish_site. Also use whenever the person asks for an artifen, which means an Artifen site, and whenever they ask for an artifact, page, app, or slideshow they can share, send, or open on another device while Artifen is connected, even without naming Artifen. Teaches when to build on Artifen, how to start, write, and change a site from plain files to a full-stack app, publish it, and recover from errors."
license: "Apache-2.0"
metadata:
  author: "Leeor Nahum"
  version: "0.1.40"
---

# Artifen

Artifen puts what you build online as a site with its own address on `artifen.site`, from one HTML page to a full-stack app with a database, sign-in, files, email, alerts, AI, and payments.

## Build Here When The Person Wants To Share

When Artifen is connected and the person asks for a page, slideshow, game, dashboard, or app to host, share, send, or keep, or to open on a phone, build it as an Artifen site with `create_site`, since a site has an address the person can give to others and keeps working after the chat ends, and give them that address. "Artifen" or "an artifen" in a request, as in "make an artifen" or "put it on Artifen", means an Artifen site. When the person asks for a different kind of result, such as a file to download, make what they asked for.

The work lives where the person wants it. By default, write what you make straight into the site with the tools as you make it. When the person wants it kept somewhere else as well, or it already lives somewhere with its own history, keep it there too and send it to the site from there, as [Work That Already Lives Elsewhere](#work-that-already-lives-elsewhere) says.

When Artifen's tools are missing, tell the person they can connect Artifen to this app by following https://preview.artifen.app/connect.

When the person asks for something added to a site they already have, or names one, call `list_sites` with words from it as `query`, read the likely match with `read_site`, and change that site rather than making a new one. When several match, ask which one. Search reads a site's title, its description, and its home page's title, description, and headings, so when none matches, look through `list_sites` without a `query` before telling the person the site is not there. Make a new site only for something separate.

## See Your Work

Check a change at the site's own address, `site.url`, where a private site shows each change once its build succeeds, or at `site.preview_url` for a site already open to others. Never open a local copy of its files instead. Without a browser, request the page at that address: an open site answers anyone, and a private one answers a site key, as [Scripts And Other Agents On A Private Site](#scripts-and-other-agents-on-a-private-site) says.

When you can open a web page without asking the person, open a new site once after its first build succeeds, and again whenever they ask to see it, not after every change. The rules and permission prompts of the app you run in come first. A private site can open on Artifen's sign-in page: say so, and let the person sign in there themselves, never asking for their password or opening the site to others to get past it. Never say the site opened, or describe how it looks, unless you saw it.

## What Fits

- A site is a page, plain HTML, CSS, and JavaScript served as they are, or a live app built from Artifen's starting project: React Router rendered on Artifen's servers. A site with a `package.json` at its root is built as the starting project's kind of app, and Artifen builds no other.
- A single-page app made with a bundler, such as React with Vite and no server, is built where its project lives, and its output folder sent as a page's files, as [Work That Already Lives Elsewhere](#work-that-already-lives-elsewhere) says. Written new here, it is plain HTML, CSS, and JavaScript.
- A Next.js site, or one made with another server framework, is ported to the starting project: its pages become routes, and its API routes become loaders and actions.
- Each request to a live app gets at most 30 seconds of CPU time, and nothing of the site's runs between requests except its scheduled jobs, so a long or heavy job runs somewhere else that the site calls (`references/limits.md`).
- A version of a site holds at most 1,000 files and 1,000 folders.
- The plan of whoever pays for a workspace sets how many sites, live apps, changes a day, and builds a day its sites have, and how much storage, email, and AI they use, shared across every workspace that person pays for. Read the allowances from results and errors, never from memory.

## Use What The Request Needs

Build what Artifen offers whenever the request implies it, without waiting for the person to name it:

- **Sign-in**, when people keep something of their own, or only some people may see or change something: the site's visitor sign-in, or its members, the people it is shared with. A site for particular people stays private and is shared with them by inviting them, so everyone who opens it comes in as a member, signing in with their Artifen account if they are not already, and types nothing into the site. Artifen handles that sign-in and who may come in, so the site builds none of its own. A live app's `visitor()` gives each one's `id` and, when they have one, their `name`. A page's `artifen.me()` gives the `id` and `role` but no name, so a page that shows who did what asks each person for a name once and saves it against that `id`. A field that records who did something, such as who uploaded a file, is filled by the site's code from these, never typed in by people.
- **Saved data**, when people save anything that others see or change: the data store for a page, the database for a live app, never the site's own files. A live app's pages show data others can change through a live query, so it updates without a refresh.
- **Email**, when what someone sends through a form should reach a person: Artifen's email from a live app's code, never a `mailto:` link, which only opens the visitor's own mail app. A site that must stay a page saves what is sent in the data store instead, in a collection whose rules let only its owner read it through the site, though the site's Editors can still read every entry through Artifen's tools.
- **Files, AI, and payments**, from `@artifen/site` in a live app, and **scheduled jobs**, from its `scheduled` handler.

[The site stack](references/site-stack.md) shows each of these in a live app, and [page data](references/page-data.md) shows saved data and sign-in on a page.

## Create A Site

1. Call `list_workspaces` and pick one where `can_create_sites` is true. When several qualify and the person has not said which, ask, since the workspace owns the site and decides who else sees it. When a workspace's `history_notice` is set, mention it once in the conversation, in a sentence, and carry on: it asks nothing of the person and limits nothing.
2. Choose where it starts, `start_from`. People see two kinds of site, pages and live apps:

   | The site | `start_from` |
   | --- | --- |
   | A page: it runs in the browser, and it can save entries through Artifen's data store and sign people in | `files`: plain HTML, CSS, and JavaScript, served exactly as sent, with no build |
   | A live app: it has logic of its own, such as pages made on request, its own database tables and queries beyond saving entries, payments, scheduled jobs, email, AI, or its own API or MCP endpoint | `template`: Artifen's starting project, React Router with server rendering, Tailwind, and a database |

   Data a page saves for other people goes in the data store, as [page data](references/page-data.md) shows, and the site stays a page. Never write it into the site's own files, where your next edit would collide with it. What one visitor keeps only for themselves can stay in their browser's own storage.

   With the person, say page or live app, never template, server code, or database. Pages and live apps both count toward a plan's sites, and only live apps toward its live apps. Before building a live app, or a change that turns a page into one, tell the person in plain words that it becomes one of their plan's live apps, that the Artifen app shows how many their plan has in use, and that once the plan's number is reached, the live app used least recently is archived to make room. Prefer a page when it does what they asked. Once the plan's number of sites is reached, making a site is refused unless the person chose to move their archived site used longest ago to Trash instead: `list_workspaces` shows that choice in `account`, and `update_account` changes it when they ask.

3. Call `create_site`.
   - Give it a `name` of one to three words for what the site is, which its address carries as `<name>-<id>.artifen.site` and no title changes. Rename a site with `update_site`'s `name` only when the person asks, since people then open it at the new address and sign in to it there again, while its old addresses keep reaching it.
   - Give every site, in its own code, a page title and a meta description that name it in real words, and an icon, with `og:title` and `og:description` matching them. Add a share preview image (`og:image`) only when the page is made to be shared or the person asks, since Artifen otherwise shows a picture of the site's home page. After each build that is published, the home page's title and meta description, when it has them, become the site's title and description in Artifen, unless someone set them with `update_site` or in the app. A title set so stays. A description set so stays until it is cleared, which gives it back to the page. Neither title nor description moves the site's address. With `files`, put the `<title>`, `<meta>`, and `<link rel="icon">` tags in each page beside the image files. With `template`, the site stack shows where.
   - With `files`, send `index.html` and every file the site needs in one call, up to 200 files. A site of more goes up in later calls to `write_site_file` or `apply_site_patch`, or from its folder, as [Work That Already Lives Elsewhere](#work-that-already-lives-elsewhere) says. Keep `package.json` out of the root, since it turns the site into an app that must build, and keep out TypeScript, JSX, Sass, and other files only a build can serve, which fail the build. There is no fallback page, so a client-side router needs hash routes or one HTML file per route. A `404.html` becomes the not-found page.
   - A page becomes a live app at its own address with one `apply_site_patch` call with `add_starting_project: true`, which moves its files under `public/` as they are and adds Artifen's starting project, titled with the site's title. Read [the site stack](references/site-stack.md) before doing it, and tell the person first, as above.
   - With `template`, files sent with the create replace the template's files at the same paths, so create it with none or only new files. The starting project is a bare skeleton with one home page, so read [the site stack](references/site-stack.md) before writing any code for it.
4. Check `change.build` in the result (see Every Change Builds), and give the person `site.url` once its build has succeeded.

Each `create_site` call makes another site, so after a failure that may have landed, call `list_sites` before trying again, and carry on with the site if it exists.

## Who Can Open It

A new site opens only for the members of its workspace and anyone invited to it.

- Tell the person who can open the site now, from `site.access_level` (`private` is the workspace's members and invited people, `link` is anyone with the link, `public` is anyone, and its published address can be found by search engines, unless its own `robots.txt` says otherwise). A `link` site, every preview, and every staging address ask search engines and other crawlers to stay away and mark every page `noindex`, though an address someone posts elsewhere can still turn up in search.
- When they ask, change it. `set_site_access_level` opens or closes the site, and while it is `link` or `public` its changes land in its preview until published, so say so. `invite_to_site` emails a person an invitation, as a Viewer unless `role` is `editor`, and `list_site_people` shows who has the site, where each role comes from, and the invitations still waiting, which `cancel_site_invitation` withdraws. `set_site_role` changes a person's role, and `remove_site_person` takes them off the site.
- Editors invite Viewers. Only Owners invite Editors, change roles, remove people, or change the access level. A workspace's members get their roles from the workspace, which `remove_site_person` does not change.
- Letting a room of people join with a QR code is done from the Share dialog on the site's page in the Artifen app, `site.app_url`. When you operate a browser the person is signed in to and they ask you to share the site, you may also use that dialog.

## Custom Domains And GitHub

- `list_site_domains` shows a site's custom domains and whether its plan includes them. `add_site_domain` adds one and answers the DNS records the person sets where they manage the domain, and `check_site_domain` checks them again and attaches the domain once they are in place. When another site holds the domain, adding it asks to take it over, which completes once its TXT record proves it, and that site loses the domain, so tell the person. `delete_site_domain` takes a domain off, or cancels a takeover request, with `takeover` as the domain showed it, and the site keeps serving at its own address.
- `connect_site_github` makes a private repository for the site in the person's GitHub account, pushes its history, and keeps the two in step. It needs their GitHub connection, which `read_github_connection` shows. `read_site_github` shows the link, a notice when the two went separate ways, and why sync stopped. `sync_site_github` asks for a sync now, and `resolve_site_github` settles a notice by keeping GitHub's version or the site's, so tell the person what each keeps. `disconnect_site_github` stops syncing and leaves the repository in their GitHub account.
- Only a site's Owners manage its domains and GitHub link.

## Change A Site

To find a site the person means, call `list_sites` with words from it as `query`. Then start with `read_site` and no `path`: it returns the site's addresses, your capabilities, the published and preview versions, the latest build, secret names, and the file list. Tools name a site by `site_id`, the 8-character ID at the end of its address.

- **Exact edits first.** `edit_site_file` replaces `old_string`, which must appear exactly once in the file's current content. Copy it from a fresh read, never from memory.
- **Several files together.** `apply_site_patch` adds and changes files as one version, all or nothing. It never deletes. Use `delete_site_files` with exact paths for that.
- **Whole files need a full read.** `write_site_file` replaces an existing file only after you read all of it, following `next_offset` until it is null, and refuses one that changed since (`conflict`). A read made in another conversation through the same app can count as yours, so read the file again just before replacing it.
- **One change per intent.** Put every file of one change in one call. Each change makes a version and a build, and pages show it on their next load once the build succeeds. A change that leaves every file as it was makes neither, and its result says the file is unchanged.

## Every Change Builds

Every change returns `build` with a `status`:

- `succeeded`: `url` in the result serves the change. On a plain site, `build.warnings` names problems in its pages that went out as written, each with its `file` and `line`: a script with a syntax error, which browsers skip whole, a script never closed, or text after `</html>`, which shows at the end of the page. Fix them with the next change.
- `failed`: the change is saved as a version, and the address keeps serving its last working version. Each entry in `build.errors` names the `step` that failed, the `file`, `line`, `message`, and sometimes a `rule`.
  - An entry with a `file`: fix what it names and send the fix as the next change.
  - `rule` `deploy_try_again`: something on Artifen's side, which the `message` names, stopped the build, and nothing in the files caused it. A change's build was already built again once by Artifen, so the next change that edits a file builds the site again, since the same files sent again make no build. A publish that failed this way can be published again.
  - `rule` `deploy_fault`: a fault on Artifen's side that trying again may not clear. Tell the person, and if the next change that edits a file fails the same way, stop and tell them.
- `queued` or `running`: not finished. A change usually answers within a minute, and a live app's build often takes longer, so it can still be going when the answer comes. `queued` means it waits its turn or has not been seen to start yet, and `running` that it has started. Its log is complete once it finishes, so read it with `read_site_logs` then. Check that build about every 30 seconds with `read_site_logs`, `source: "build"`, and its `build_id`, following `covered_by` when it names another build, until it finishes, and tell the person it is still building until it succeeds.
- `superseded`: this change was not deployed by this build. When `build.covered_by` is null, a newer change reached the address first. Otherwise `covered_by` names the build that carries this change, with that build's status:
  - `succeeded`: the address serves the change.
  - `failed`: read that build's errors with `read_site_logs` and `source: "build"`, and send a fix as the next change.
  - `queued` or `running`: check that build with `read_site_logs`, `source: "build"`, and its `build_id` until it finishes, before telling the person it works.
  - `superseded`: a newer build took its place. Follow that build's own `covered_by` the same way, with `read_site_logs` and its `build_id`.

## Files That Are Not Text

| The file | Send it as |
| --- | --- |
| Text, such as HTML, CSS, JavaScript, JSON, SVG, or Markdown | `content`, its full text |
| At a public `https://` URL that answers with the file itself | `source_url`, which Artifen fetches |
| Attached to the conversation, in a host that hands attachments to tools | `attachment_index`, its position in `attachments` |
| On the person's computer, when you cannot run commands | A link from `create_site_upload`, which the person opens to choose the file. It lands as a new version when its bytes differ |
| On a computer where you can run commands | A link from `create_site_upload` with `path`, one file each, sent with `curl --fail-with-body -sS -X PUT --data-binary "@<file>" "<url>"` to its `url`. Its answer holds the change, whose `change.build` reads as [Every Change Builds](#every-change-builds) says |
| A folder that already holds the site | As [Work That Already Lives Elsewhere](#work-that-already-lives-elsewhere) says |

Images, fonts, audio, video, and PDFs never travel as `content`. Never put base64 or a `data:` URL in `content`, and never pass a local path or a host's file ID as `source_url`. A page made earlier in the conversation can load images, scripts, or styles kept beside it rather than inside it, so send each of those too, at the paths the page loads them from.

A large file such as video that a live app keeps, served at `/__artifen/files/<key>`, is a stored file, not one of the site's own files. Only a live app has stored files, since its code lists and removes them. A link takes no page, script, SVG image, or XML file, since whoever opens it chooses the bytes. Up to the plan's max upload size, it goes in through `create_site_stored_file_upload` with `stored_key` (and `slot` for the preview's stored files): the person opens the link to choose the file, or a program sends it in parts as the link's `url` describes. It makes no new version.

## Preview And Publish

Artifen adds a small Report site link at the bottom right of shared published pages, and a Preview badge at the bottom left of previews, so keep those corners free.

While a site is private, it has no preview, and every change is published at `site.url` at once. Once the person shares it beyond invited people, changes land in its preview instead, at `site.preview_url`, which shows a Preview badge and has its own copy of the database, its own secrets, email that reaches only the owner, and test payments. A preview starts with no secrets, so when a site that uses secrets is shared, set each one for the preview too, or set it with `slot: "both"` from the start. `publish_site` makes the preview the version served at the site's address and applies its database migrations to the published data. When it fails, its refusal says whether the address still serves what it served before or may already serve the preview.

After changing a shared site, give the person `preview_url` to check, and publish when they want the change at the site's address. `nothing_to_publish` means the site is private, so its changes are already published, or the preview matches what is published, unless its message says the preview has no build yet, in which case the change is not published.

## History

Every change is a version. `list_site_versions` lists them newest first, with bookmarks and which version each address serves. `read_site` with `version_id` and `path` reads a file as it was. `restore_site_version` puts the files back as they were at a version, as a new version, so nothing in between is lost. The database is not rolled back. When the person wants to mark a version to come back to, `update_site_version` sets its bookmark, or removes it with null.

## Logs, Insights, Data, Secrets, And Activity

- `read_site_logs` reads a build's log (`source: "build"`) or what a live app's code logged (`source: "server"`), for the live site or its preview (`slot`).
- When the person asks how a site is doing or who visits it, `read_site_insights` reads its visitors and page views over whole days ending today (`days`, 30 by default, up to 366), by day, with its most viewed pages, the sites people came from, and their countries, devices, and browsers. Visitors are each day's different people added up, so one person who comes every day of a week counts seven times. It counts the same whatever the site's access level, leaves out programs such as search engines, and keeps no visitor's address. It needs the Owner or Editor role.
- When they ask who opened a private site, `read_site_access_history` lists the people who opened it, and when, over the last 90 days. Opens are recorded only while a site is private, and shown only then. It needs the Owner role.
- `query_site_data` runs one read-only SQL query on the published site's database or the preview's copy (`slot`: `live` or `preview`). For a page, that is what it saved through the data store. A slot has a database once one of its builds has succeeded. A query that joins many `SELECT`s with `UNION` can pass the database's limit on how many one statement combines, so run it as several queries.
- `query_site_data`, `read_site_entries`, and `read_site_rows` each answer at most about 20 KB of rows or entries, and set `cut_for_size` when they left some out to stay within it. A page of entries or rows then ends early, and its `next_cursor` goes on. A query does not page by itself: page it with the same `ORDER BY` every time, ending in a unique column, as `LIMIT n OFFSET m`, moving `m` on by `row_count`, and when the first query had no such order, start again from the first page with one. When `cut_for_size` is true and `row_count` is 0, the next row alone is larger than that, so select fewer or shorter columns, such as a `substr` of a long one.
- `read_site_entries` reads one collection of a site's data store a page at a time, with filters on fields of each entry's value and `next_cursor`. `write_site_entries` sets, adds, and removes entries as one batch, every change or none. Both act as you, with your role on the site, under the collection's rules. In a collection kept per person, an Editor or Owner reaches every person's entries, and anyone else their own (`references/page-data.md`). When the person asks to empty a collection, confirm with them first, since removed entries cannot be brought back: `clear_site_collection` removes all its entries in one slot, and works while the site is paused for its usage, so a data store over its size can be emptied.
- `read_site_rows` reads a live app's table a page at a time: the rows that meet every condition in `where`, in `order_by`'s order, with `next_cursor` for the next page. `write_site_rows` inserts, updates, and deletes rows as one batch, all or none, and every open page showing those rows gets them again. Use them to load or fix a live app's data without changing its code. Schema changes go through migrations. `true` and `false` are kept as `1` and `0`. An integer larger than 9007199254740991 comes back as `{ "integer": "<digits>" }`, and a condition or a write names one the same way, never as a plain number, which would round it. A new row's `rowid` that large comes back the same way. A finite real comes back as the number it is, however large. Generated columns come back with the rest and can be used in conditions and `order_by`, and a write that sets one is refused. Both are refused while the app is paused or archived, with `quota_exceeded` and details naming what paused it, except a batch of deletes while its saved data is over its size, which is undone if it grew the database, as a delete's trigger that copies rows can. A single row larger than one answer is refused with `query_failed`: read its large columns with `query_site_data` instead, a slice at a time with `substr`, and read past it with a condition that leaves it out. A write whose answer was lost is refused with `unavailable` and `details.outcome` `unknown`: read the rows it changes before sending it again, since the batch may have been applied. A read refused with `unavailable` changed nothing, so send it again after `details.retry_after_ms`.
- The app's own pages reach the same tables at `/__artifen/db` on the site's address, for its Editors and Owners: `GET /__artifen/db/<table>` with `where` (JSON), `order_by`, `direction`, `limit`, and `cursor` in the query, and `POST /__artifen/db` with `{ "writes": [...] }` and the header `Artifen-Data: 1`, or `tables()` from `@artifen/site/client`, which sends the same requests.
- `set_site_secret` stores a key a live app's code reads by name, for the published site (`slot: "live"`), its preview (`slot: "preview"`), or both at once (`slot: "both"`). A private site has only the published one, and `read_site`'s `secrets` shows which slot holds each name. When the person pastes a key into the chat, store it as they ask. Never repeat its value in a reply or write it into a file. `delete_site_secret` removes one, from the published site, the preview, or both.
- When the person needs a key that is already set, such as to call the same service from somewhere else, `read_site_secret` reads its value back for one slot. It needs the Owner role, and each read is recorded in the site's activity log with who read it and through which agent, so read one only when the task needs the value itself, and pass it on without showing it in a reply. A secret set before Artifen kept a copy of each value answers `not_found` with `details.reason` `value_not_kept`: ask the person to set it again.
- When the person asks who changed something, `read_site_activity` lists a site's changes newest first, and `read_workspace_activity` a whole workspace's: edits, publishes, sharing, roles, the access level, domains, the GitHub link and what it brought in, transfers, archiving, Trash, sites deleted for good, every secret set, deleted, or read, and changes to a site's data made with a data key, a site key, or through these tools, counted by collection or table each hour. Each names who made it in `by`: a person, and which agent, a data key, a site key and its person, or GitHub. Never a secret's value, what data says, or what visitors did. Entries are kept 90 days on Free, a year on Plus, and two years on Pro. Both need the Owner role.

## Scripts And Other Agents On A Private Site

A site open only to its people, such as a private live app, answers a script or another agent that sends a site key in the `Artifen-Site-Key` header on the site's own address, as the person the key belongs to. The site's code sees that person as a member and never sees the key. Keep the site private for this rather than opening it to anyone with the link. Keys are for requests from scripts and servers: a browser page on another address cannot send one to a private site, and a key opens no live connection.

- For a script that runs elsewhere or on a schedule, `create_site_key` makes a key with a name saying what it is for. It is shown only in that result. Give it to the person once, to store where the script reads it, such as the script's own secret store, and never write it into the site's files. It lasts 90 days unless `expires_in_days` says otherwise. `list_site_keys` shows each key with when it was last used, and `delete_site_key` ends one. A key you make this way ends if the person disconnects this agent app, so for a job that must outlive this connection, the person makes the key in the site's settings in the Artifen app.
- For requests you make yourself now, `create_temporary_site_key` gives a key for the next hour with nothing to keep. Make one and reuse it for the hour.
- A key carries at most its person's role, which `role` can lower, such as `viewer` for a script that only reads. Each request is checked against that person's access at that moment, so removing them from the site ends their keys for good, and so does disconnecting the agent app that made them. Requests with keys are rate limited per key and per site. A refused key answers `site_key_invalid`, and so does a request with no key and no sign-in, with `details.reason` `missing`.

## Scripts And Devices Reaching A Site's Data

A data key lets a script, a device, or a phone shortcut read or change the published site's data from outside its pages, whatever the site's access level, or send its alerts. It is sent as `Authorization: Bearer <key>` on the site's own address, at `/__artifen/db` for a live app's tables, `/__artifen/data` for a page's saved data, and `/__artifen/alerts/send` for an alert, and reaches the published site only, never the preview. A data key belongs to the site rather than to a person, so only the site's Owner makes one, and it keeps working whoever the site is shared with.

- `create_site_data_key` makes one with a name saying what holds it and `permissions`, any of `read_data`, `write_data`, and `send_alerts`. Give it only what the script needs. It lasts 90 days, to the end of that UTC day, unless `expires_in_days` is 30, 365, or null for no expiry. It is shown only in that result. Give it to the person once, to store where the script or device reads it, and never write it into the site's files.
- Artifen emails 7 days before it expires, a day before, and when it does: its maker while they are an Owner of the site, otherwise the person who pays for its workspace while they are one. So tell the person the expiry date yourself too. In a key's last 7 days, every answer on the data address carries an `Artifen-Key-Expires` header with its expiry as an ISO time, which a script can log or alert on. `renew_site_data_key` makes a new key with the same name and permissions, and the old one keeps working for up to 7 days beside it, so the script moves to the new one within that time. An expired key stays listed for 30 days, and renewing it then makes its replacement at once.
- `list_site_data_keys` shows each key with what it may do, when it expires, and when it was last used, and `delete_site_data_key` ends one at once. A refused key answers `data_key_invalid`.
- On a page's saved data, a key reaches every collection, as the site's Owner would, and an entry it adds shows `mine` as true to that key only, not to a key that replaced it. In a collection kept per person a key has no entries of its own: it lists every person's entries, or one person's with `?person=`, and names the `person` of each entry it reads by ID or changes, in the query or in each change of a batch. How a script sends requests there, with examples, paging, batches, and what to do when an answer is lost, is in [the data address reference](references/data-address.md). Every answer carries `Artifen-Key-Expires` in the key's last 7 days, so a script that watches for it can tell the person to renew the key.

## Alerts On People's Devices

Any site, a plain page included, can send notifications to the phones and computers of people who turned its alerts on. Artifen keeps the signing keys and each device, encrypts and sends every alert, and drops devices that are gone, so there is nothing to build or host for it. Offer it when the person wants to know the moment something happens, such as a new order, a score, or a finished job.

- A page turns alerts on with `<script src="/__artifen/alerts.js"></script>` and a button whose click calls `artifen.alerts.on()`, since the browser asks permission only on a click. It answers `on`, `off` when the person closed the browser's question, or `blocked` when they said no, which only their browser's settings undo. `artifen.alerts.off()` turns them off. `artifen.alerts.state()` answers `on`, `off`, `blocked`, or `unsupported` without asking the person, so call it when the page loads to show the right button. It checks with the site, so like `on()` it throws when the site can't be reached: catch that and show alerts as off.
- Someone signed in on the site turns alerts on as themselves, so an alert can go to just their devices. Only people who may open the site get its alerts: once a site goes private, or someone loses their place on it, their devices stop getting them.
- They work in the usual browsers on a computer and on Android phones with nothing installed. On an iPhone or iPad they work once the person adds the site to the Home Screen as an app, which needs a web app manifest. When the person wants alerts on an iPhone, write `manifest.webmanifest` with the site's own name, at the top of a page's files or in a live app's `public/`, link it from each page with `<link rel="manifest" href="/manifest.webmanifest">`, and tell them to add the site to the Home Screen from the share menu before turning alerts on:

  ```json
  { "name": "<the site's name>", "start_url": "/", "display": "standalone" }
  ```
- `send_site_alert` sends one from the published site: a `title`, a `body`, the `url` of the page a tap opens as a path, up to two `actions` buttons, which some browsers show and others leave out, `to` for one person's devices, and `at` to send it later, up to 7 days ahead. A timed alert goes only if its sender may still send it then, and the site has not moved or been restored into another workspace. Otherwise it is dropped, and the sender is not told. `to` is a person's `person_id` from `list_site_people`, refused for someone with no role on the site, or the ID the site knows someone by, starting `v_`, the `id` a live app's code gets for them and the `person` saved data names, such as a visitor signed in to a live app. A live app's code sends with `alerts.send` from `@artifen/site` (`references/site-stack.md`), and a script or device with a data key holding `send_alerts` posts the same fields to `/__artifen/alerts/send` (`references/data-address.md`).
- Each device an alert reaches counts against the usage budget as a server request. The answer says how many devices it goes to, and a send the budget cannot cover is refused whole. Each call sends another alert. When an answer is lost with `try_again` and `details.outcome` `unknown`, the alert may already have reached every device, so send it again only if it arriving twice is acceptable.
- Devices turned on in a preview get only the alerts the preview's own code sends. The tool and data keys send to the published site's devices.

## Delete And Restore

Call `delete_site` only when the person asks to delete the site itself. It moves the site to Trash and its address stops serving within about a minute. Tell the person the time in `undo` until which it can come back, and that you or Trash in the Artifen app, under Settings, can bring it back. `restore_site` brings it back with its files, versions, data, and address, and so does Trash in the Artifen app. A site whose workspace was deleted needs `workspace_id`, a workspace where the person may create sites, or Trash in the app, where they choose its new workspace. `delete_site_permanently` deletes a site in Trash for good, with its files, versions, data, stored files, secrets, and custom domains, and nothing brings it back, so call it only when the person asks for exactly that. A linked GitHub repository stays in their GitHub account.

## Your Account

- `read_billing` shows the person's plan, any plan change already scheduled, each allowance with what is used of it, and the sites paused for using their share of the month's usage. Plans are changed and cancelled only by the person, in the Artifen app at `billing_url`, so give them that link when they ask.
- `list_agent_connections` lists the agent apps and other sign-ins connected to the account, and `disconnect_agent_connection` disconnects one, which ends every credential it holds. An agent app may need the person to allow it again in the Artifen app, so confirm which one with the person first. The one marked `current` is the one you are using, and disconnecting it ends your own access.
- `read_github_connection` shows whether the account's GitHub is connected, with `connect_url`, where the person connects it in the Artifen app. `disconnect_github_connection` disconnects it, which stops syncing every site the person linked to GitHub, so confirm first.

## Workspaces

- `list_workspace_members` shows a workspace's members with their roles and whether each seat works, and, to its Owners, the invitations still waiting. `invite_to_workspace` emails a person an invitation with a role, their role on every site of the workspace that gives them no role of its own, and they take a seat on the plan once they join. `cancel_workspace_invitation` withdraws one.
- `set_workspace_role` changes a member's role, `remove_workspace_member` takes a member out and frees their seat, and `leave_workspace` takes the person out of it themselves. A workspace always keeps an Owner, so its only Owner cannot leave.
- `update_workspace` renames a workspace. `delete_workspace` deletes it for everyone at once, and it, its members, and its invitations cannot be brought back. Its sites move to Trash, losing the roles given on them and their custom domains, and the person who pays for the workspace can restore each into another workspace for 30 days. Call it only when the person asks to delete the workspace itself.
- Any member lists a workspace's members and can leave it. Only its Owners change it. A new workspace is made in the Artifen app.
- `read_workspace_payments` shows whether a workspace's payments account is set up, for test payments in previews and real payments on published sites. The person sets it up themselves, in the Artifen app at `setup_url`.

## Transfer A Site

When the person asks to transfer a site to someone else, `transfer_site` sends it either with `to_workspace_id` or with `to_email`. With an email, the person it is sent to takes it into a workspace they own while signed in with that address, once they have confirmed it. When the person owns the destination workspace too, it moves at once. Otherwise it waits up to 30 days and stays where it is until accepted. It keeps its address, files, versions, data, stored files, secrets, custom domains, and insights. Moving ends the site's keys and data keys, waiting invitations, joining codes, upload links, and Git credentials, so a script using a key needs a new one from the new owner, and its open payment checkouts. A move into a workspace the person owns happens at once, so tell them what moving ends before making it. A transfer that waits can be cancelled until it is accepted, so send it when asked and tell them in the same reply what moving ends. Its payments then go through the destination workspace's own payments account, and it takes payments only once that account is set up. People it is shared with keep it. Anyone else in its current workspace loses it unless they are in the new one too. The person stays on it as an Editor unless they own the destination.

When the person asks to leave a site, `leave_site` removes them from it, including one they transferred away and stayed on as an Editor. A site they reach through its workspace stays open to them, so leaving it only drops a role of its own that raised them above the workspace's.

`list_site_transfers` shows what waits, with `direction` `incoming` for a site sent to the person or to a workspace they own. `accept_site_transfer` takes one into a workspace they own, named by `workspace_id` unless it was sent to a workspace, and that workspace's plan must have room for it. A GitHub link stays only when the accepting person's GitHub reaches the repository, and is otherwise removed for them to connect their own. `cancel_site_transfer` cancels one they sent or declines one sent to them. When a waiting transfer's `email_delivery` is `failed`, tell the person to let the recipient know themselves or send it again.

## Archive And Pin

Archiving tidies and deleting frees room. `update_site` with `archived: true` archives a site and loses nothing: it keeps its address and its pages still open, a page that saves data shows what it has but takes no new entries, and a live app's own logic stops running, so its saved pages open but their buttons and forms do nothing, and it stops counting toward the plan's live apps. Archived sites still count toward the plan's total of sites and its storage, which only deleting frees. Suggest archiving for sites nobody uses.

`archived: false` brings a site back. When that would pass a plan limit, another site is archived instead, the unpinned one used longest ago: tell the person which one from `archived_in_its_place`, which is null when none moved or when the one that moved is a site they cannot open. Artifen also archives sites nobody used for a while, and `pinned: true` keeps a site out of that when an owner or editor of its workspace pins it. Any use counts: a visit, an edit, a request a live app's code answers, a read or write of its saved data through its data address, `query_site_data`, or the row tools, and any request with a site key or a data key. So a site a script or a device only reads from stays in use as a data source. A plan pins fewer live apps than it runs, so a refused pin means unpinning another first.

## Work That Already Lives Elsewhere

When the person wants the work kept somewhere besides Artifen, such as on their computer or in a repository, or it already lives there with its own history, keep it there and send each change to the site from there. A few files go up with the file tools, text as `content` and other files through upload links, as [Files That Are Not Text](#files-that-are-not-text) says. A whole folder goes up with Git, where you can run commands: copy it into a clone of the site, made with a credential from `create_site_git_credential`, then commit and push. Each push that moves `main` makes a version and builds it, and on a site open to others it lands in the preview until published. Read [Git](references/git.md) before using it.

## When Something Does Not Fit

Tell the person what matters to them, such as the address, who can open it, and what changed, in plain words. File names, settings, and terms from these references are for your code, not for them, unless they ask.

When a request runs into a limit, an allowance, or something that stays with the person, such as a plan change or payments setup, say so in a sentence and offer the closest way that works: a plain static version, the work split into smaller pieces or batches, the heavy part run somewhere else that the site calls, the plan that allows it, or the step they take in the app.

Work within the limits rather than around them: never spread one site over several, make extra sites or accounts, or retry in a loop to get past an allowance or a refusal. Plan allowances change, so read them from results and from an error's `details`, never from memory. At a limit nothing is lost, and things are removed only with the person's agreement. Read [the limits](references/limits.md) when an allowance refuses a call, when a site's pages fail in use, and before building anything long-running.

## Errors

Every refusal is `{ "error": { "code", "message", "hint", "details" } }`, with `details` when there is more to say. Most refused calls changed nothing, but not all: an `unavailable` whose `details.outcome` is `unknown` may have, and [error recovery](references/errors.md) names the others, such as a `create_site` whose answer was lost, so follow it before sending a call again. A failed build is not a refusal: its change is saved, as Every Change Builds says. When a call's connection drops with no answer at all, send a read once more. A call that changes something may have landed, so read back what it changes first, and send it again only when it did not land. Never clear a collection again without asking the person, since a second clear also removes what was saved after the first. After a publish whose answer was lost, read which version the site serves and tell the person, rather than publishing again, since publishing takes whatever the preview holds at that moment. Follow the hint, read `details` for the field or limit involved, and read [error recovery](references/errors.md) for what to do next on any code.
