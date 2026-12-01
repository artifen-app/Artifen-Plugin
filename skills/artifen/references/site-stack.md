# The Site Stack

A site created with `start_from: "template"`, or a page given the starting project with `add_starting_project`, is a React Router v8 app in framework mode, rendered on the server, styled with Tailwind, with `@artifen/site` for everything Artifen provides. It starts bare, and this reference is the guide for building on it.

## What The Starting Project Holds

| Path | What it holds |
| --- | --- |
| `app/routes.ts` | Every route. It starts with `index("routes/home.tsx")` alone, so add `route` to its import from `@react-router/dev/routes` before adding one such as `route("about", "routes/about.tsx")` |
| `app/routes/home.tsx` | The one page, a heading with the site's title in `TITLE` |
| `app/root.tsx`, `app/app.css` | The document around every page, and Tailwind |
| `workers/app.ts` | The server entry, with an empty `scheduled` handler |
| `wrangler.jsonc` | The server's settings, with the database already bound |
| `package.json`, `pnpm-lock.yaml`, and the config files | The pinned tools the build checks with |

Add what the site needs: pages and API routes in `app/routes/`, migrations in `migrations/`, files served as they are in `public/`, and the live query route below once a page shows live data. Replace the home page with the site's own.

## What Each Build Checks

Every change installs packages, reusing the starting project's when `package.json`, the lockfile, and `pnpm-workspace.yaml` still match it, generates route types, type-checks, lints, checks the routes, the imports, and the migrations, and builds. Each problem comes back in `build.errors` with its `step` (`install`, `typegen`, `typecheck`, `lint`, `build`, `routes`, `imports`, or `migrations`) and the file, with the line when there is one. The address keeps serving the last version that built.

- Import from `react-router`, and from `@react-router/dev` in config files. `react-router-dom` and `@remix-run/*` are older packages, and a build that imports them fails at `imports`.
- Every route module in `app/routes` must be listed in `app/routes.ts`, or the build fails at `routes`.
- Route modules import their types from `./+types/<module name>`, which the build generates from `app/routes.ts`, such as `import type { Route } from "./+types/home"`.
- Add an npm package by adding it to `dependencies` in `package.json`. The build installs it. `@artifen/site` comes with every build, so never add it there. Keep `pnpm-lock.yaml` in the site, and keep the tools the starting `package.json` lists, since the build refuses a project without them.
- `wrangler.jsonc` configures the site's server. Leave its database binding, `migrations` entry, and `ARTIFEN_SITE_HOSTS` as they are, and add no bindings to it, such as storage, queues, or AI: a build that declares them fails. Everything those would give comes from `@artifen/site`.
- Paths under `/__artifen/` belong to Artifen. Give the site's own routes other paths.

## Who Calls A Site's Code

A site's loaders, actions, and API routes answer whoever reaches its address, and `visitor()` (below) says who that is:

- **Visitors** on its pages: someone not identified, a guest who gave a name, or someone signed in through the site's visitor sign-in.
- **Members**, the people with a role on the site, signed in with their Artifen account.
- **Agents and scripts with a site key**, which arrive as the member the key belongs to, so a private site stays private while they use it.
- **Scheduled runs**, which have no caller.

A data key never reaches the site's code: it reaches only the site's saved data and tables, through the addresses Artifen serves (`SKILL.md`, Scripts And Devices Reaching A Site's Data).

What a site can serve to visitors, members, and programs, each a route listed in `app/routes.ts`:

- Pages, with forms that post to their route's `action`.
- API routes for other programs: a module with a `loader` for GET and HEAD or an `action` for POST, PUT, PATCH, and DELETE, and no component.
- An MCP server for other agents, as an API route, such as one made with `createMcpHandler` from the `agents` package added to `package.json`. A handler that checks the request's host takes the site's own hosts from `env.ARTIFEN_SITE_HOSTS`, a comma-separated list Artifen sets for each address.
- Endpoints that other services call, such as a webhook.

Check the caller in every loader or action that reveals or changes data meant for some people only, since anyone who can open the site can call any of its routes:

- An action that a browser page posts to refuses a request whose `Sec-Fetch-Site` is `cross-site` or whose `Origin` names another site, as Who Is Visiting says. A request with neither header comes from a program, not a page.
- A program with a site key is checked by who `visitor()` says it is.
- A webhook is checked by its sender's signature or a shared secret kept in `env`, never by those headers.

A private site, which every new site is, admits only its people and requests with a site key, so an outside service such as a webhook sender reaches its routes only once the site is open to anyone with the link or public, or when it can send a site key. A preview always asks for sign-in, so a webhook reaches only the published address.

## Database

Each site has its own SQLite database, and its preview has a separate copy seeded from the published one. Use it from server code: loaders, actions, API routes, and scheduled runs. Whatever people save for others to see goes here, never into the site's own files.

```ts
import { database } from "@artifen/site";

const rows = await database().query<{ id: number; name: string }>("SELECT id, name FROM items ORDER BY id");
const one = await database().first<{ id: number }>("SELECT id FROM items WHERE name = ?", name);
const { changes, rows: added } = await database().run("INSERT INTO items (name) VALUES (?) RETURNING id", name);
await database().batch([{ sql: "DELETE FROM item_tags WHERE item_id = ?", params: [id] }, { sql: "DELETE FROM items WHERE id = ?", params: [id] }]);
```

`batch` runs its statements in one transaction.

Create and change tables only with migrations: a SQL file in `migrations/` for each change, such as `migrations/0001_init.sql`, then `migrations/0002_tags.sql`. A new site has no migrations until you add one. They apply in name order, each once, to the preview's own database when a preview deploys and to the published database when a version is published, and a build fails when one does not apply after the ones before it. Never edit a migration the published data already applied: fix it with a new one. One that failed when publishing applied nothing to the published data, so change it itself, as the error reference says, knowing the preview keeps what the first version did. Leave transaction statements, `ATTACH`, `VACUUM`, and `PRAGMA` out of them, except `PRAGMA defer_foreign_keys = ON`.

## Live Updates

A page that shows data other people can change shows it through a live query, so every open page updates the moment anyone saves, with no refresh. Load once with a plain loader only data that never changes while the page is open.

Define each live query on the server by name, and pages open it by that name with arguments, so a page never sends SQL. Give live rows an `id` column unique to each row, so a page receives only the rows that changed.

```ts
// app/live.server.ts
import { liveQuery } from "@artifen/site";

export const liveQueries = {
  items: liveQuery(() => ({ sql: "SELECT id, name FROM items ORDER BY id" })),
  mine: liveQuery((_args: Record<string, never>, { visitor }) => ({
    sql: "SELECT id, name FROM items WHERE owner_id = ?",
    params: [visitor?.id ?? ""]
  }))
};
```

Serve them from one route, which pages reach at `/api/live`. In `app/routes.ts`, import `route` beside `index` and add `route("api/live", "routes/live.ts")`:

```ts
// app/routes.ts
import { type RouteConfig, index, route } from "@react-router/dev/routes";

export default [index("routes/home.tsx"), route("api/live", "routes/live.ts")] satisfies RouteConfig;
```

Then the route itself:

```ts
// app/routes/live.ts
import { serveLiveQueries } from "@artifen/site";
import { liveQueries } from "../live.server";
import type { Route } from "./+types/live";

export function loader({ request }: Route.LoaderArgs) {
  return serveLiveQueries(request, liveQueries);
}
```

In a component, start from the loader's rows:

```tsx
import { useLiveQuery } from "@artifen/site/react";

const { rows, status, error } = useLiveQuery<Item>("items", {}, { initialRows: loaderData.items });
```

Writes through `database()` reach every open page at once. `status` is `live` while changes arrive, the hook reconnects after a dropped connection, and `error` holds the server's message when a query fails once connected. A query that fails before it connects, such as a name the route does not define, arguments that are not JSON, or a resolver that throws, never reaches `live`, and `error` stays empty.

## Who Is Visiting

`visitor()` returns the person on the page, `{ id, name, kind, role }`, or null for someone not identified:

| `kind` | Who | `role` |
| --- | --- | --- |
| `member` | Someone with a role on the site, such as its owner, its workspace's members, or people it was shared with, signed in with their Artifen account, or a script with a site key acting as one | `owner`, `editor`, `commenter`, or `viewer` |
| `identity` | Someone signed in through the site's visitor sign-in, with Google, a passkey, or a password | `visitor` |
| `guest` | Someone who gave only a name at the site's visitor sign-in, without an account | `visitor` |

- The `id` is the same on every visit to this site, except for a guest, who gets a new one each time they give their name, and different on every other site. On a private site, everyone is a member, so keep each person's things under their member `id`. Store it to know whose rows are whose. A member who also uses visitor sign-in has a different `id` for each, and while both are signed in the site sees the member. `name` can be null.
- A page or action meant for some roles only checks the role it needs in its loader or action, such as `visitor()?.role === "owner"`. A live query answers as the person it opened with, which suits rows filtered to each visitor. Artifen closes it within about a minute of that person losing access or changing role, so data only some roles may see comes from a loader or an action instead.
- A browser opens a live query, like any WebSocket to the site, only from the site's own pages. A program can still open one without a browser, as whoever it is to the site, so a live query shows only what everyone it admits may see.
- When a page on another artifen.site address makes a visitor's browser call the site, in current browsers the call arrives without their sign-in and without the site's cookies, unless it is a link they follow. A call from any other website still carries the site's cookies where their own `SameSite` lets it, so an action that changes data checks the `Origin` or `Sec-Fetch-Site` header.
- A page on one artifen.site address cannot show another artifen.site address in a frame: Artifen refuses it, since the frame could act as the visitor once they sign in. Link to the other site instead. A page on any other website can frame a site open to anyone, though a visitor already signed in to that site sees the frame refused.
- On an artifen.site address, a cookie the server code sets stays on its own address whatever `Domain` it names, but one a page's script sets through `document.cookie` can still name all of artifen.site. Name a cookie that holds the site's own session with the `__Host-` prefix, which no other address can set or replace.
- On a site open to anyone, the owner arrives as an unidentified visitor until they sign in as a member. Put a small sign-in link for the owner and other members, such as in the footer, to `/__artifen/member?return=/path`, which signs members in with Artifen when they click it. On a private site and on a preview, everyone who gets in is a member and needs no member link, though `visitor()` can still be null there: treat null as someone not identified.
- On a site open to anyone, when it has anything a visitor keeps as their own, such as saved items or a profile, give it sign-in, and keep it under the `id` of a visitor signed in with Google, a passkey, or a password: a guest gets a new `id` each time they give their name, so nothing lasting stays with a guest. Link to `/__artifen/visitor/sign-in?return=/path` to sign a visitor in, and to `/__artifen/visitor/sign-out` to sign them out. A sign-out from the site's own pages works by link, form, or request, while one from another site happens only from a person's click, and prefetches are ignored.
- Link a member to `/__artifen/member/sign-out?return=/path` to sign them out of the site's address. On a site open to everyone they then see it as anyone does, or as the visitor they signed in as. On a private site or a preview, the next page signs them in again while they are signed in to Artifen. Use a plain link or form for any of these, not a router's `<Link>`. `@artifen/site/links` builds the four addresses (`memberSignInUrl`, `memberSignOutUrl`, `visitorSignInUrl`, `visitorSignOutUrl`) and can be imported from a page.
- `site()` returns `{ siteId, slot, host, appUrl }` for the address serving the request. `appUrl` is the site's page in the Artifen app, for a link that takes its owner there.

## Files, Email, AI, Payments, And Comments

```ts
import { ai, comments, email, files, payments } from "@artifen/site";
```

- `files.put(key, body, { contentType })`, `files.get(key)`, `files.delete(...keys)`, and `files.list({ prefix })` keep files the site stores, such as visitors' uploads or video. Each is served on the site's own address at `/__artifen/files/<key>`, with range requests for video. `files.put` takes up to 32 MB in one call. A larger file, up to the plan's max upload size, goes through `files.upload(key, body, { size })`, which sends it in parts. For a large file a browser sends, have the page send it a part at a time to routes that call `files.uploads.start` (which answers `uploadId`, `partBytes`, and `parts`), `part` (numbered from 1, each exactly `partBytes` but the last), `status`, and `complete`, so an interrupted upload carries on from the parts already received, and `abort(uploadId)` ends one the person gives up on. A page that lost its `uploadId` finds the upload with `files.uploads.forKey(key)`. Keep those routes behind sign-in, since a started upload holds its whole size. Never split a file into separate stored files yourself. A refused call throws an error with a `code`, such as `file_too_large` (its `details` hold the size `requested` and, when the plan's own limit refused it, that `limit`), `quota_exceeded`, or `conflict` (its `details` name the open upload's `uploadId`). A `try_again` whose `details.nothing_done` is `true` can be sent again as it is. Any other `try_again` may have been done, so check first.
- `email.send({ to, subject, html, text, replyTo })` sends from the site, and a refused send throws an error with a `code`, and `details` when there is more to say. A form that should reach someone, such as a contact or booking form, posts to an action that calls it, never a `mailto:` link, which only opens the visitor's own mail app. Save what the form holds before sending, so a refused send loses nothing, and put the visitor's address in `replyTo`. Site code cannot look up the owner's address, so ask the person which address to send to, and write it into the code. From the preview, every message goes to the site's owner instead. On the Free plan, in the account's first 7 days, the live site may send only to the account's own address, so ask for that one then. Another address fails with `limit_reached` and `details.lifts_at`, an ISO date: tell the person sending to others opens then, or once they upgrade. An email cannot hold a password field, so link to a page of the site instead. All sites share how much email may go out in a day and a month. One account's sites share a smaller amount a day. One email may go to at most `details.max` addresses: a larger send fails with `validation_failed`, so split it. A send can be held back with `rate_limited`, whose `details.retry_after_ms` is how many milliseconds until sending opens again, which can be hours, or weeks once the month's share is used. Nothing was sent, so show the person a plain message, and do not wait in the request: send it again later.
- `ai.generate({ system, messages: [{ role, content }], maxTokens })` returns `{ text, usage }` on the site's AI allowance. It can fail with `quota_exceeded` and `details.reason` `artifen_ai_used_up` when AI on Artifen is paused for everyone: nothing was made or counted, and no change to the site fixes it, so show the person a plain message, and let them try again later. A message's `content` is text, or a list of parts: `{ type: "text", text }` and, in a user message, `{ type: "image", mediaType, data }`, where `mediaType` is `image/jpeg`, `image/png`, `image/gif`, or `image/webp` and `data` is the image's bytes (a `Uint8Array`) or base64 text with no spaces or line breaks. One call takes at most 20 images of up to 5 MB each, 15 MB in all, and the model reads none past 8,000 pixels a side. Each image counts against the AI allowance by what the model reads it as, at most 4,784 tokens for a large one, and a call holds that most for each image until it ends, so scale images down when their detail is not needed. An image the call cannot take fails with `validation_failed`, whose message says what to change. A call that fails on the way after the model may have read it (its answer lost, timed out, or a server error) fails with `try_again` and counts as its hold, so sending it again may count again.
- `payments.createCheckout({ lineItems: [{ name, amountCents, currency, quantity }], successUrl, cancelUrl, customerEmail, metadata })` returns `{ id, url }`, a checkout page to send the visitor to. `payments.getCheckout(id)` returns `status`, `paymentStatus` (`paid` once the money has arrived), and `paymentIntentId`. To refund a paid checkout, pass that to `payments.refund({ paymentIntentId, amountCents })`: leave `amountCents` out to refund all that is left of the payment, or set it to refund that part only. A workspace Owner connects the workspace's payments account first, in the Artifen app under Settings, then Payments. When a checkout at the site's own address fails with a message that payments are not open yet, tell the person: a preview takes test payments, and a site has one once it is shared beyond the people invited to it, which is their choice.
- `comments.list({ page })` and `comments.create({ page, body })` read and add comments on the site's pages. Adding one needs someone signed in: a visitor comments under the name they signed in with, and a member under their own name, except a member whose role is `viewer`, who can comment only through visitor sign-in on a site open to everyone. It works only while answering a request that changes something, such as the person's form post to an action, never a loader or a page load, so post the comment from an action. A person who is not signed in gets "Sign in to comment.", a message to show them, and a call from a loader throws an error for you. Artifen marks such comments `source: "site_code"`, and shows them to the site's people as sent via the site, since its code sent them.

When the site's plan has used up one of these allowances, such as the month's email, that call answers with an error and the rest of the site keeps working. When the site's server work pauses as a whole, none of its code runs, as `limits.md` describes.


## Secrets

Secrets set with `set_site_secret` arrive in `env` by name, never in the site's files:

```ts
import { env } from "cloudflare:workers";

const key = env.API_KEY;
```

Type checks know only what `wrangler.jsonc` declares, so declare each secret's name in a file such as `app/secrets.d.ts`:

```ts
declare namespace Cloudflare {
  interface Env {
    API_KEY: string;
  }
}
```

## Scheduled Jobs

Add cron expressions to `triggers.crons` in `wrangler.jsonc`, such as `"crons": ["0 8 * * *"]`, and put the work in the `scheduled` handler in `workers/app.ts`. Times are UTC. Write each expression as five numeric fields: minute 0 to 59, hour 0 to 23, day 1 to 31, month 1 to 12, and weekday 0 to 7, with `*`, ranges, `/step`, and commas. Names such as `MON-FRI` and shorthands such as `@daily` fail the build as `INVALID_CRON`, at the expression's line when there is one, and so does a list of more than 5 different schedules: run several jobs from one schedule and tell them apart by the time in the `scheduled` handler. A preview runs its schedules too, against its own database.

## Turning A Page Into A Live App

One `apply_site_patch` call with `add_starting_project: true` adds the starting project, titled with the site's title, and applies the patch on top, as one version and one build.

1. Copy images, other binary files, and any text file over 2 MB to `public/` first, while the site is still a page, since a patch moves only text files up to 2 MB: `write_site_file` with `source_url` set to the download link `read_site` gives for each.
2. Move or delete the site's own `tsconfig.json`, `vite.config.ts`, or `wrangler.jsonc`, which would replace the starting project's and can break its build.
3. Apply the patch with `add_starting_project: true`, moving every text file under `public/` with `*** Move to:` hunks. Keep `artifen.data.json` at the root, where its rules are read. One patch touches at most 200 paths, counting each moved file twice and every file the starting project adds, so this fits a site of up to about 90 text files.
4. Delete the root copies of the files copied in step 1 with `delete_site_files`.

A site of more text files than one patch holds is copied first, so nothing it loads is missing when the app goes live:

1. While it is still a page, add a copy of each file under `public/` with `*** Add File:` hunks, in as many patches as it takes. A patch ends every line with a line break, so copy a file whose exact bytes matter, such as a script the page checks with `integrity`, with `write_site_file` and its download link, as step 1 above copies binary files. A version holds at most 1,000 files, so a page of more than about 490 cannot be copied beside itself: tell the person, and offer to build the app as a new site instead.
2. Right before step 3, delete with `delete_site_files` the page's own files at paths the starting project uses (`app/`, `workers/`, `package.json`, and the config files step 2 above names), which would otherwise replace the starting project's, and any old script that imports `react-router-dom` or a `@remix-run` package, which the build refuses anywhere outside `public/`. Their copies under `public/` stay.
3. Apply one patch with `add_starting_project: true` that moves nothing, and adds the page's old root paths, such as `"*.js"` and its script folders, to the `ignores` list in the starting project's `eslint.config.mjs` with an `*** Update File:` hunk, since the starting project's lint fails on a browser script anywhere outside `public/`.
4. Once it builds, delete the rest of the old root copies with `delete_site_files`, at most 200 paths a call, keeping `artifen.data.json`, then take those paths out of `ignores` again with a patch.

Data saved through the data store stays where it is, and the app's pages keep using it with the same script, so nothing moves and nothing is lost. Files left at the root are no longer served. `public/index.html` keeps answering `/` ahead of the starting project's home route, so the page looks the same right after the change. Once the site needs app features on that page, rebuild it as the home route in `app/routes/home.tsx`, then delete `public/index.html` with `delete_site_files`, since a patch cannot delete. Until then the old page keeps answering `/`. `404.html` is no longer the not-found page. A site that already has a `package.json` is refused.

## Page Titles And Link Previews

Each route's `meta` export sets its tab title, description, and link preview tags, such as `[{ title: TITLE }, { name: "description", content: "..." }]`, plus `{ property: "og:image", content: "..." }` when the site is made to be shared. The home route's `TITLE` starts as the site's title. Put the icon and the preview image in a `public/` folder at the site's root, where `public/icon.svg` is served at `/icon.svg`, and add a `links` export to `app/root.tsx`, such as `export const links = () => [{ rel: "icon", href: "/icon.svg" }];`, with your own file names. Link previews need an absolute `og:image` address, so build it in the loader from `site()?.host`, which is null in local development, so leave the tag out then.
