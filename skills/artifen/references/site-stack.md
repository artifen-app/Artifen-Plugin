# The Site Stack

A site created with `start_from: "template"` is a React Router v8 app in framework mode, rendered on the server, styled with Tailwind, with `@artifen/site` for everything Artifen provides. The site's own `AGENTS.md` covers the same ground in brief.

## What Each Build Checks

Every change installs packages, generates route types, type-checks, lints, checks the routes, the imports, and the migrations, and builds. Each problem comes back in `build.errors` with its `step` (`install`, `typegen`, `typecheck`, `lint`, `build`, `routes`, `imports`, or `migrations`) and the file and line. The address keeps serving the last version that built.

- Import from `react-router`, and from `@react-router/dev` in config files. `react-router-dom` and `@remix-run/*` are older packages, and a build that imports them fails at `imports`.
- Every route module in `app/routes` must be listed in `app/routes.ts`, or the build fails at `routes`.
- Route modules import their types from `./+types/<module name>`, which the build generates from `app/routes.ts`, such as `import type { Route } from "./+types/home"`.
- Add an npm package by adding it to `dependencies` in `package.json`. The build installs it. Keep `pnpm-lock.yaml` in the site, and keep the tools the starting `package.json` lists, since the build refuses a project without them.
- `wrangler.jsonc` configures the site's server. Leave its database binding, `migrations` entry, and `ARTIFEN_SITE_HOSTS` as they are, and add no bindings to it, such as storage, queues, or AI: a build that declares them fails. Everything those would give comes from `@artifen/site`.
- Paths under `/__artifen/` belong to Artifen.

## Project Layout

| Path | What it holds |
| --- | --- |
| `app/routes.ts` | Every route: `index("routes/home.tsx")`, `route("about", "routes/about.tsx")` |
| `app/routes/*.tsx` | Pages, each with an optional `loader`, `action`, and `meta`. A module with a `loader` or `action` and no component is an API route |
| `app/root.tsx` | The document around every page |
| `app/site.ts` | `SITE_TITLE`, written from the site's title |
| `app/live.server.ts` | The site's live queries |
| `app/mcp.server.ts`, `app/routes/mcp.ts` | The site's own MCP server at `/mcp` |
| `migrations/*.sql` | Database migrations |
| `workers/app.ts` | The server entry, with the `scheduled` handler |

The starting notes page is a sample to replace.

## Database

Each site has its own SQLite database, and its preview has a separate copy seeded from the published one. Use it from server code: loaders, actions, API routes, and scheduled runs. Whatever visitors save for others to see goes here, never into the site's own files.

```ts
import { database } from "@artifen/site";

const rows = await database().query<{ id: number; name: string }>("SELECT id, name FROM guests ORDER BY id");
const one = await database().first<{ id: number }>("SELECT id FROM guests WHERE name = ?", name);
const { changes, rows: inserted } = await database().run("INSERT INTO guests (name) VALUES (?) RETURNING id", name);
await database().batch([{ sql: "DELETE FROM rsvps WHERE guest_id = ?", params: [id] }, { sql: "DELETE FROM guests WHERE id = ?", params: [id] }]);
```

`batch` runs its statements in one transaction.

Change tables only with migrations: a new SQL file in `migrations/` for each change, such as `migrations/0002_rsvps.sql`. They apply in name order, each once, when a version is published, and a build fails when one does not apply after the ones before it. Never edit a migration that already ran, and leave transaction statements, `ATTACH`, `VACUUM`, and `PRAGMA` out of them.

## Live Updates

Define each live query on the server by name, and pages open it by that name with arguments, so a page never sends SQL. Give live rows an `id` column, so a page receives only the rows that changed.

```ts
// app/live.server.ts
import { liveQuery } from "@artifen/site";

export const liveQueries = {
  guests: liveQuery(() => ({ sql: "SELECT id, name FROM guests ORDER BY id" })),
  myRsvps: liveQuery((_args: Record<string, never>, { visitor }) => ({
    sql: "SELECT id, answer FROM rsvps WHERE visitor_id = ?",
    params: [visitor?.id ?? ""]
  }))
};
```

The starting app already serves them from `app/routes/live.ts`, listed in `app/routes.ts` as `route("api/live", "routes/live.ts")`. In a component:

```tsx
import { useLiveQuery } from "@artifen/site/react";

const { rows, status, error } = useLiveQuery<Guest>("guests", {}, { initialRows: loaderData.guests });
```

Writes through `database()` reach every open page at once. `status` is `live` while changes arrive, the hook reconnects after a dropped connection, and `error` holds a message to show when the query failed.

## Who Is Visiting

`visitor()` returns the person on the page, `{ id, name, kind, role }`, or null for someone not identified:

| `kind` | Who | `role` |
| --- | --- | --- |
| `member` | Someone with a role on the site, such as its owner, its workspace's members, or people it was shared with, signed in with their Artifen account | `owner`, `editor`, `commenter`, or `viewer` |
| `identity` | Someone signed in through the site's visitor sign-in, with Google, a passkey, or a password | `visitor` |
| `guest` | A name given without an account | `visitor` |

- The `id` is the same on every visit to this site and different on every other site. Store it to know whose rows are whose. A member who also uses visitor sign-in has a different `id` for each, and while both are signed in the site sees the member. `name` can be null.
- A page or action meant for the owner checks the role it needs in its loader or action, such as `visitor()?.role === "owner"`. A live query answers as the person it opened with, which suits rows filtered to each visitor. Artifen closes it within about a minute of that person losing access or changing role, so data only some roles may see comes from a loader or an action instead.
- A live query, like any WebSocket to the site, opens only from the site's own pages.
- When a page on another artifen.site address makes a visitor's browser call the site, in current browsers the call arrives without their sign-in and without the site's cookies, unless it is a link they follow. A call from any other website still carries the site's cookies where their own `SameSite` lets it, so an action that changes data checks the `Origin` or `Sec-Fetch-Site` header.
- A page on one artifen.site address cannot show another artifen.site address in a frame: Artifen refuses it, since the frame could act as the visitor once they sign in. Link to the other site instead. A page on any other website can frame a site open to anyone, though a visitor already signed in to that site sees the frame refused.
- On an artifen.site address, a cookie the server code sets stays on its own address whatever `Domain` it names, but one a page's script sets through `document.cookie` can still name all of artifen.site. Name a cookie that holds the site's own session with the `__Host-` prefix, which no other address can set or replace.
- On a site open to anyone, the owner arrives as an unidentified visitor until they sign in as a member. Put a small sign-in link for the owner and other members, such as in the footer, to `/__artifen/member?return=/path`, which signs members in with Artifen when they click it. On a private site and on a preview, everyone who gets in is a member and needs no member link, though `visitor()` can still be null there: treat null as someone not identified.
- Link to `/__artifen/visitor/sign-in?return=/path` to sign a visitor in, and to `/__artifen/visitor/sign-out` to sign them out. A sign-out from the site's own pages works by link, form, or request, while one from another site happens only from a person's click, and prefetches are ignored.
- Link a member to `/__artifen/member/sign-out?return=/path` to sign them out of the site's address. On a site open to everyone they then see it as anyone does, or as the visitor they signed in as. On a private site or a preview, the next page signs them in again while they are signed in to Artifen. Use a plain link or form for any of these, not a router's `<Link>`. `@artifen/site/links` builds the four addresses (`memberSignInUrl`, `memberSignOutUrl`, `visitorSignInUrl`, `visitorSignOutUrl`) and can be imported from a page.
- `site()` returns `{ siteId, slot, host, appUrl }` for the address serving the request. `appUrl` is the site's page in the Artifen app, for a link that takes its owner there.

## Files, Email, AI, Payments, And Comments

```ts
import { ai, comments, email, files, payments } from "@artifen/site";
```

- `files.put(key, body, { contentType })`, `files.get(key)`, `files.delete(...keys)`, and `files.list({ prefix })` keep files the site stores, such as visitors' uploads or video. Each is served on the site's own address at `/__artifen/files/<key>`, with range requests for video. `files.put` takes up to 32 MB in one call. A larger file, up to the plan's max upload size, goes through `files.upload(key, body, { size })`, which sends it in parts. For a large file a browser sends, have the page send it a part at a time to routes that call `files.uploads.start` (which answers `uploadId`, `partBytes`, and `parts`), `part` (numbered from 1, each exactly `partBytes` but the last), `status`, and `complete`, so an interrupted upload carries on from the parts already received. A page that lost its `uploadId` finds the upload with `files.uploads.forKey(key)`. Keep those routes behind sign-in, since a started upload holds its whole size. Never split a file into separate stored files yourself. A refused call throws an error with a `code`, such as `file_too_large` (its `details` hold the size `requested` and, when the plan's own limit refused it, that `limit`), `quota_exceeded`, or `conflict` (its `details` name the open upload's `uploadId`). A `try_again` whose `details.nothing_done` is `true` can be sent again as it is. Any other `try_again` may have been done, so check first.
- `email.send({ to, subject, html, text, replyTo })` sends from the site. Site code cannot look up the owner's address, so ask the person which address to send to. From the preview, every message goes to the site's owner instead. On the Free plan, in the account's first 7 days, the live site may send only to the account's own address, so ask for that one then. Another address fails with `limit_reached` and `details.lifts_at`, an ISO date: tell the person sending to others opens then, or once they upgrade. An email cannot hold a password field, so link to a page of the site instead. All sites share how much email may go out in a day and a month. One account's sites share a smaller amount a day. One email may go to at most `details.max` addresses: a larger send fails with `validation_failed`, so split it. A send can be held back with `rate_limited`, whose `details.retry_after_ms` is how many milliseconds until sending opens again, which can be hours, or weeks once the month's share is used. Nothing was sent, so show the person a plain message, and do not wait in the request: send it again later.
- `ai.generate({ system, messages: [{ role, content }], maxTokens })` returns `{ text, usage }` on the site's AI allowance. It can fail with `quota_exceeded` and `details.reason` `artifen_ai_used_up` when AI on Artifen is paused for everyone: nothing was made or counted, and no change to the site fixes it, so show the person a plain message, and let them try again later. A message's `content` is text, or a list of parts: `{ type: "text", text }` and, in a user message, `{ type: "image", mediaType, data }`, where `mediaType` is `image/jpeg`, `image/png`, `image/gif`, or `image/webp` and `data` is the image's bytes (a `Uint8Array`) or base64 text with no spaces or line breaks. One call takes at most 20 images of up to 5 MB each, 15 MB in all, and the model reads none past 8,000 pixels a side. Each image counts against the AI allowance by what the model reads it as, at most 4,784 tokens for a large one, and a call holds that most for each image until it ends, so scale images down when their detail is not needed. An image the call cannot take fails with `validation_failed`, whose message says what to change. A call that fails on the way after the model may have read it (its answer lost, timed out, or a server error) fails with `try_again` and counts as its hold, so sending it again may count again.
- `payments.createCheckout({ lineItems: [{ name, amountCents, currency, quantity }], successUrl, cancelUrl, customerEmail, metadata })` returns `{ id, url }`, a checkout page to send the visitor to. `payments.getCheckout(id)` returns `status`, `paymentStatus` (`paid` once the money has arrived), and `paymentIntentId`. To refund a paid checkout, pass that to `payments.refund({ paymentIntentId, amountCents })`, where `amountCents` is optional for a part refund. A workspace Owner connects the workspace's payments account first, in the Artifen app under Settings, then Payments. When a checkout at the site's own address fails with a message that payments are not open yet, tell the person: a preview takes test payments, and a site has one once it is shared beyond the people invited to it, which is their choice.
- `comments.list({ page })` and `comments.create({ page, body })` read and add comments on the site's pages. Adding one needs someone signed in: a visitor comments under the name they signed in with, and a member under their own name, except a member whose role is `viewer`, who can comment only through visitor sign-in on a site open to everyone. It works only while answering a request that changes something, such as the person's form post to an action, never a loader or a page load, so post the comment from an action. A person who is not signed in gets "Sign in to comment.", a message to show them, and a call from a loader throws an error for you. Artifen marks such comments `source: "site_code"`, and shows them to the site's people as sent via the site, since its code sent them.

When the site's plan has used up one of these allowances, such as the month's email, that call answers with an error and the rest of the site keeps working. When the site's server work pauses as a whole, none of its code runs, as `limits.md` describes.

Each request and scheduled run gets at most 30 seconds of CPU time. Waiting on AI, a fetch, or the database does not count, but heavy processing does.

## Secrets

Secrets set with `set_site_secret` arrive in `env` by name:

```ts
import { env } from "cloudflare:workers";

const key = env.MAPS_API_KEY;
```

Type checks know only what `wrangler.jsonc` declares, so declare each secret's name in a file such as `app/secrets.d.ts`:

```ts
declare namespace Cloudflare {
  interface Env {
    MAPS_API_KEY: string;
  }
}
```

## Scheduled Jobs

Add cron expressions to `triggers.crons` in `wrangler.jsonc`, such as `"crons": ["0 8 * * *"]`, and put the work in the `scheduled` handler in `workers/app.ts`. Times are UTC. Write each expression as five numeric fields: minute 0 to 59, hour 0 to 23, day 1 to 31, month 1 to 12, and weekday 0 to 7, with `*`, ranges, `/step`, and commas. Names such as `MON-FRI` and shorthands such as `@daily` fail the build as `INVALID_CRON`, at the expression's line, and so does a list of more than 5 schedules: run several jobs from one schedule and tell them apart by the time in the `scheduled` handler. A preview runs its schedules too, against its own database.

## Turning A Page Into A Live App

One `apply_site_patch` call with `add_starting_project: true` adds the starting app, titled with the site's title, and applies the patch on top, as one version and one build.

1. Copy images and other binary files to `public/` first, while the site is still a page, since a patch moves text files only: `write_site_file` with `source_url` set to the download link `read_site` gives for each.
2. Move or delete the site's own `tsconfig.json`, `vite.config.ts`, or `wrangler.jsonc`, which would replace the starting app's and can break its build.
3. Apply the patch with `add_starting_project: true`, moving every text file under `public/` with `*** Move to:` hunks. Keep `artifen.data.json` at the root, where its rules are read.
4. Delete the root copies of the binary files with `delete_site_files`.

Data saved through the data store stays where it is, and the app's pages keep using it with the same script, so nothing moves and nothing is lost. Files left at the root are no longer served. `public/index.html` keeps answering `/` ahead of the starting app's own home route, so the page looks the same right after the change, and the starting app's sample notes page is not shown at `/`. To move the home page into the app later, delete `public/index.html` in that change. `404.html` is no longer the not-found page. A site that already has a `package.json` is refused.

## APIs And An MCP Endpoint

An API is a resource route: a module with a `loader` for GET or an `action` for other methods, no component, listed in `app/routes.ts`.

The starting app serves its own MCP server at `/mcp`. Add tools in `app/mcp.server.ts` with `server.registerTool(name, { description, inputSchema }, handler)`, using a zod object for `inputSchema`, and keep the `createMcpHandler` call and its allowed hosts as they are. Other agents reach it at `<site url>/mcp`. On a private site, an agent reaches it with a site key in the `Artifen-Site-Key` header, as the key's person, and the site stays private. A key carries its person's role, and any key reaches every tool, so a tool that changes data still checks who is calling. A request made with a key cannot post comments in the person's name. On a site open to anyone with the link or public, anyone who can open the site can call every tool, so a tool that changes data or reveals private data checks its caller, as the starting app's `add_note` checks for the `MCP_WRITE_KEY` secret sent as `Authorization: Bearer <key>`. The owner chooses the key, puts it in their MCP client's settings, and you set it with `set_site_secret` for the published site and, when there is one, the preview.

## Page Titles And Link Previews

Each route's `meta` export sets its tab title, description, and link preview tags, such as `[{ title: SITE_TITLE }, { name: "description", content: "..." }]`, plus `{ property: "og:image", content: "..." }` when the site is made to be shared. `SITE_TITLE` in `app/site.ts` starts as the site's title. Put the icon and the preview image in a `public/` folder at the site's root, which the starting app does not have yet, where `public/icon.svg` is served at `/icon.svg`, and add a `links` export to `app/root.tsx`, such as `export const links = () => [{ rel: "icon", href: "/icon.svg" }];`, with your own file names. Link previews need an absolute `og:image` address, so build it in the loader from `site().host`.
