# The Data Address

A script, a device, or a phone shortcut holding a data key reaches the published site's data over HTTP, on the site's own address. You reach the same data yourself through the tools in the last section, with no key.

- `/__artifen/db` holds a live app's database tables.
- `/__artifen/data` holds a page's saved data: the collections its `artifen.data.json` lists.

Every request carries `Authorization: Bearer <key>`, and every change also carries `Artifen-Data: 1`. A key with `read_data` reads and one with `write_data` changes, and a request its key may not make answers `forbidden` naming the permission in `details.permission`. Send every request to the site's current published address, the `url` that `read_site` gives. A key never reaches the preview, and a redirect from an older name drops the key. Answers are JSON. A refusal is `{ "error": { "code", "message", "hint", "details" } }` with that code's HTTP status (`errors.md`). In the key's last 7 days every answer carries `Artifen-Key-Expires`, so a script that sees it can tell the person to renew the key. Too many requests answer `rate_limited` with `Retry-After`. A change must arrive within 10 seconds, or it is refused with `try_again` and not made.

## Tables

- **Read:** `GET /__artifen/db/<table>`. Its query takes:
  - `where`: a JSON list of conditions, `[{"column":"id","op":"gt","value":100}]`, with the same ops as `read_site_rows`.
  - `order_by` and `direction`.
  - `limit`: 100 by default, at most 1,000.
  - `cursor`.

  It answers `{ "ok": true, "columns", "rows", "next_cursor" }`, each row an object by column. Send `next_cursor` back as `cursor` with the same query until it is null.
- **Write:** `POST /__artifen/db` with `{ "writes": [...] }`, at most 500 writes, all applied or none. Each write is one of:
  - `{ "op": "insert", "table", "values" }`
  - `{ "op": "update", "table", "where", "set" }`
  - `{ "op": "delete", "table", "where" }`

  It answers `{ "ok": true, "results": [{ "changes", "rowid" }], "rows_written" }`. Each write's `changes` is the rows it inserted, updated, or deleted, and `rows_written` adds them up. The site's usage can count more rows for the same batch, since it also counts the index entries, the rows triggers write, and the sequence a table with `AUTOINCREMENT` keeps.
- **Large integers:** an integer past 9007199254740991 either way, larger or below -9007199254740991, comes and goes as `{ "integer": "<digits>" }`.

## Saved Data

- **List:** `GET /__artifen/data/<collection>`. Its query takes:
  - `where`: a JSON list of filters on top-level fields, `[{"field":"name","op":"eq","value":"a"}]`, each field named with letters, digits, and `_`, not starting with a digit, so save the fields to filter on under such names. `eq` with `null` keeps entries where the field is missing or null, and `ne` with `null` keeps those where it is set. Any other comparison holds only between values of one JSON type.
  - `direction`.
  - `limit`: 50 by default, at most 100.
  - `cursor`.

  It answers `{ "entries": [{ "id", "value", "updatedAt", "mine", "person" }], "cursor" }`, a page ending early when its entries are large. Send `cursor` back with the same query until it is null.
- **One entry:**
  - `GET /__artifen/data/<collection>/<id>` reads one.
  - `PUT` saves a whole value under the ID, the body being the value itself as JSON, never wrapped.
  - `DELETE` removes it.
  - `POST /__artifen/data/<collection>` adds a value under a new ID, its body the value itself, and answers `{ "id", "updatedAt" }`.
- **Batch:** `POST /__artifen/data` with `{ "writes": [...] }`, at most 25 changes, all made or none. Each change is one of:
  - `{ "op": "set", "collection", "id", "value" }`
  - `{ "op": "add", "collection", "value" }`
  - `{ "op": "remove", "collection", "id" }`

  It answers `{ "results" }`.
- **A collection kept per person:** a key has no entries of its own there.
  - A list gives every person's entries, ordered by person and then ID, or one person's with `person` in the query.
  - Reading one entry, and every change, names the `person` it reaches: `?person=<id>` on a single entry, or `"person"` in each change of a batch.

## When An Answer Is Lost

When the site's data cannot be reached, a request is refused with `unavailable` (status 503) and `details.retry_after_ms`, also sent as `Retry-After`: send it again after that wait, and pause a run that depends on the data while it keeps failing. A read, or a change refused without `details.outcome`, made no change and can be sent again as it is. A change refused with `unavailable` and `details.outcome: "unknown"` may have been made, and so may one whose connection broke before any answer: read what it changes before sending it again, since an insert or an add sent twice is made twice.

## Examples

Use the site's published address and a key the person keeps in their script's own secret store:

```sh
SITE=https://<name>-<id>.artifen.site
curl -s "$SITE/__artifen/data/items?direction=desc&limit=10" -H "Authorization: Bearer $DATA_KEY"
curl -s -X POST "$SITE/__artifen/data" -H "Authorization: Bearer $DATA_KEY" -H "Artifen-Data: 1" \
  -H "Content-Type: application/json" -d '{"writes":[{"op":"add","collection":"items","value":{"name":"a","count":1}}]}'
```

Every row of a table, a page at a time:

```js
const rows = [];
let cursor = null;
do {
  const query = new URLSearchParams({ limit: "500", ...(cursor === null ? {} : { cursor }) });
  const response = await fetch(`${process.env.SITE}/__artifen/db/items?${query}`, { headers: { authorization: `Bearer ${process.env.DATA_KEY}` } });
  const page = await response.json();
  if (!response.ok) throw new Error(`${page.error.code}: ${page.error.message}`);
  rows.push(...page.rows);
  cursor = page.next_cursor;
} while (cursor !== null);
```

The data address with a key is for scripts and devices outside the site, which send these requests themselves, as above. A live app's own server code cannot reach any artifen.site address, its own included: it reaches its tables with `database()` from `@artifen/site`, and `@artifen/site/client` refuses a call from there.

On a site that needs sign-in, a request to the data address with no key answers `data_key_invalid` with `details.reason` `missing`, and a data key sent to any path but the data address and the alerts address below answers `data_address_only`, both in JSON, never a sign-in page.

## Alerts

A key with `send_alerts` sends a notification to the devices that turned on the published site's alerts: `POST /__artifen/alerts/send` with the alert as JSON, and no `Artifen-Data` header needed. `title` is required, and `body`, `url` (a path on the site), `actions`, `to` (the ID the site knows one person by, starting `v_`, as its code and saved data name them), and `at` (an ISO time up to 7 days ahead) are optional. A timed alert goes only if its sender may still send it then, and the site has not moved or been restored into another workspace. Otherwise it is dropped, and the sender is not told. A key may send while it still opens the site with `send_alerts`, so deleting the key stops its timed alerts. It answers `{ "alert_id", "devices", "at" }`, with `devices` the number it goes to. Each request sends another alert, so when the answer is lost, the alert may already have gone: send it again only if it arriving twice is acceptable.

```sh
curl -s -X POST "$SITE/__artifen/alerts/send" -H "Authorization: Bearer $DATA_KEY" \
  -H "Content-Type: application/json" -d '{"title":"Job finished","body":"3 items ready","url":"/items"}'
```

## The Same Data Without A Key

You reach this data yourself, as you, with your role on the site:
- **Tables:** `read_site_rows` and `write_site_rows`, or `npx artifen rows read` and `rows write`.
- **Saved data:** `read_site_entries` and `write_site_entries`, or `npx artifen entries read` and `entries write`.
- **Any read-only query:** `query_site_data`.

Use these to look or fix things now. Make a data key only for something that runs without you.
