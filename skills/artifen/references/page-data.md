# Saving Data From A Page

A plain page can save and read data, such as votes, check-offs, notes, or sign-ups, through Artifen's data store, with no code of its own on the server. It stays a page, not a live app. Keep entries in the store, never in the page's own files, where your next edit would overwrite them. When the site needs more than saving and reading entries under these rules, such as totals worked out on the server, it is a live app instead.

## Rules File

`artifen.data.json` at the site's root names each collection and who may read and write it. The build checks it and fails with the problem named when it is invalid, and it is never served.

```json
{
  "collections": {
    "votes": { "read": "everyone", "write": "everyone", "edit": "own" },
    "board": { "read": "signed_in", "write": "signed_in", "edit": "any" },
    "notes": { "read": "signed_in", "write": "signed_in", "scope": "person" }
  }
}
```

- `read` and `write` are each `everyone`, `signed_in` (anyone signed in, through the site's visitor sign-in or as a member), or a member role, `viewer`, `commenter`, `editor`, or `owner`, which admits that role and the ones above it.
- `edit` says who may change or remove an entry in a `site` collection that people other than Editors and Owners can write, that is, whose `write` is `everyone`, `signed_in`, `viewer`, or `commenter`. Such a collection must set it, and the build fails without it, naming both choices:
  - `own`: each person changes or removes only the entries they added while signed in. Use it wherever entries belong to whoever added them, such as votes, sign-ups, guestbook notes, or anything a stranger must not overwrite or wipe. An entry added while signed out names no one, so only an Editor or Owner changes it, and a signed-out visitor cannot change or remove even what they added. A guest who signs in again counts as someone new. Use `add`, never a fixed ID, since whoever saves an ID first holds it.
  - `any`: anyone allowed to write changes or removes any entry. Use it only where the people who can write are meant to work on the same entries together, such as a shared checklist or a board a team keeps, since anyone allowed can then overwrite or remove what others saved.
- Editors and Owners change and remove every entry of a collection they can write, whatever `edit` says. A `site` collection that only Editors or Owners can write takes no `edit`, and neither does a `person` collection. The build fails on either one that sets it.
- To count something anyone can add to, such as votes, add one entry each and count the entries. That does not hold anyone to one vote, and the data store cannot, since a guest who signs in again counts as someone new. A live app can.
- For a list people check off, use a `signed_in` collection with `edit: "own"`, add one entry per check, and remove it to uncheck. `signed_in` includes guests who only gave a name. For "anyone can send, only I can read", use `write: "everyone"`, `read: "owner"`, and `edit: "own"`.
- `scope` is `site` (the default), one set every allowed person shares, or `person`, a set of its own for each signed-in person, which never takes `everyone`.
- Collection names start with a lowercase letter and use lowercase letters, digits, `-`, and `_`, up to 40 characters, and a site has at most 20.

## In The Page

```html
<script src="/__artifen/data.js"></script>
<script type="module">
  const votes = artifen.data("votes");
  const { entries, cursor } = await votes.list({ limit: 50 });
  await votes.add({ choice: "tea" });
  const tea = await votes.list({ where: [{ field: "choice", op: "eq", value: "tea" }], direction: "desc" });
  await artifen.batch([{ op: "add", collection: "votes", value: { choice: "coffee" } }, { op: "remove", collection: "votes", id: entries[0].id }]);
</script>
```

- `artifen.data("<collection>")` gives `list({ where, direction, cursor, limit })`, which answers `{ entries: [{ id, value, updatedAt, mine, person }], cursor }` (up to 100 at a time, pass `cursor` on for more), where `mine` is true for an entry the person asking added while signed in. Show edit and remove only to someone the collection's `write` admits: under `own`, where `mine` is true, and on every entry when `artifen.me()` answers the role `editor` or `owner`, and under `any`, on every entry. It also gives `get(id)` (the entry or null), `set(id, value)` (answers `{ id, updatedAt }`), `add(value)` (answers `{ id, updatedAt }`), and `remove(id)` (answers `{ deleted }`).
- `where` keeps the entries whose value passes every filter, each on a top-level field: `{ field, op, value }` with `op` `eq`, `ne`, `lt`, `lte`, `gt`, or `gte`, `{ field, op: "in", values }`, or `{ field, op: "is_null" }` or `"not_null"`. A field the value lacks is null. A comparison holds only between values of one JSON type, so the text `"8"` never passes `gte` 7: save numbers as numbers. `direction: "desc"` lists the newest first. Pass `cursor` on with the same `where` and `direction`.
- `artifen.batch(changes)` makes up to 25 changes as one, every one or none: `{ op: "set", collection, id, value }`, `{ op: "add", collection, value }`, or `{ op: "remove", collection, id }`. It answers `{ results }`, what each did in order, and a refusal names the change it refused in `details.index`. Each change counts toward the limit on saves a minute as it would alone.
- A live app's own pages reach the same store with `data("<collection>")` and `batch(changes)` from `@artifen/site/client`.
- A value is any JSON up to 16 KB. Saved data counts toward the plan's database allowance. An ID is letters, digits, `-`, and `_`, up to 64 characters.
- Entries come in order of their IDs, which is the order they were added when `add` made them. There are no live updates, and saves and removals count toward the plan's server requests while reads do not, but every call counts toward the per-minute request limit in the limits reference, so read again when the page opens or comes back into view, or at a slow interval, never every few seconds.
- `artifen.me()` answers `{ id, role }` for the person signed in, or null. `role` is a member's role on the site, or `visitor` for someone signed in through the site's visitor sign-in. `artifen.signIn()` starts the site's visitor sign-in. For a collection limited to a member role, such as `owner`, members sign in through a link to `/__artifen/member?return=/path` on a site open to anyone, and on a private site they already are.
- Saves are limited per visitor and per site in a short time, and every call meets the per-minute request limit, answering `rate_limited`: wait a minute and try again.
- A failed call throws an error with `code`, `status`, and `message`. Show its message to the person in the page. Changing or removing an entry the person did not add while signed in, where that is not allowed, answers `forbidden`.

A shared site's published version and its preview each have their own data, and a preview starts with a copy of the published data. A private site has only the published data.

## Reading, Clearing, And Limits

- `query_site_data` reads a page's saved data: for a site with no database of its own, the database is one table, `entries` (`collection`, `owner`, `id`, `value` as JSON text, `updated_at`, `created_by`), where `owner` is the person's ID on the site in a collection kept per person and empty otherwise, and `created_by` is the ID of whoever added the entry while signed in, or null.
- `read_site_entries` reads one collection a page at a time with the same `where` and `direction`, and `write_site_entries` makes a batch of `set`, `add`, and `remove` changes, every one or none. Both act as you, with your role on the site, under the collection's rules. In a collection kept per person, an Editor or Owner reaches every person's entries: a read gives every person's, ordered by person and then ID and each naming its `person`, or one person's with `person`, and a change names the `person` whose entries it changes, or leaves it out to change your own. Anyone else reaches only their own entries there. A page only ever reaches the signed-in person's own set, and a page's request that names a person is refused.
- A script outside the site's pages reaches the published site's saved data and tables with a data key (`SKILL.md`, Scripts And Devices Reaching A Site's Data). It sends HTTP requests, as [the data address reference](data-address.md) shows, and a live app's own code can use `@artifen/site/client` given the site's address and the key. Keep the key in the script's own secret store, never in the site's files. Clearing a whole collection is done in the Artifen app, on the site's Data tab, under "Saved by its pages".
- Collections anyone can write to, `everyone` or `signed_in`, hold 10 MB together on the published site and on its preview, and a save past that answers `limit_reached` until entries are removed. All of a site's saved data stops at 100 MB.
- While the plan's usage budget, or the site's share of it, is used up, or the site's server work is paused for another reason, reads and removals still work and saves are refused with `quota_exceeded`. A batch of only removals still runs. The site's members, a data key, and your tools get `details.paused_by` (`plan`, `usage`, `site_share`, `server_requests`, `server_cpu`, `database`, or `account_database`) and, for the month's causes, `details.resets_at`, when it saves again. A visitor gets the refusal without them. While a site is archived, every change is refused. The refusal's message says why.
