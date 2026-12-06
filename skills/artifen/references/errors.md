# Error Recovery

Every refusal carries `code`, `message`, `hint`, and sometimes `details`. Most refused calls changed nothing, but a lost answer or a failed publish can follow a change that was made, as `try_again` and `build_failed` below say. This table adds what to do next.

| Code | What to do |
| --- | --- |
| `unauthorized` | The connection's sign-in is missing, expired, or was revoked. Follow the message and its hint, and ask the person to sign in again through this app's connection settings, or, for the command line, to run `npx artifen login`. When `details.reason` is set, the list below the table says more. Never ask for a password or token in chat |
| `site_key_invalid` | A request to a site's address did not get in with a site key. `details.reason` says why. `not_valid`: the key was deleted (disconnecting the agent app that made it deletes it), expired, or is not this site's. Ask the person before making a new one when the app may have been disconnected. `access_ended`: the person it belongs to no longer has a role on the site, or the site is not serving right now (in Trash or suspended). A key from a lost role never works again, so someone with a role on the site makes a new one. On a site open to anyone, a request that sends a key that no longer works is refused instead of being served as an anonymous visitor, so drop the header there or replace the key. `app_disconnected`: the person disconnected the agent app that made it, which ends its keys, so ask before making a new one. `missing`: the request reached a private site, or a preview, with no site key and no sign-in, as an MCP client or a script does, so send one in `Artifen-Site-Key`, from `create_temporary_site_key` for your own requests or `create_site_key` for a script |
| `data_key_invalid` | A request's data key did not open the site's data. `details.reason` says why. `not_valid`: the key was deleted or is not this site's. `expired`: it passed its expiry. `replaced`: it was renewed more than 7 days ago, so use the key that replaced it. `site_not_serving`: the site is in Trash or suspended. `published_only`: the request went to the preview's address, and data keys reach only the published site. `missing`: the request to the data address carried no session and no data key sent as `Authorization: Bearer <key>` alone, so send one to the published site's address. `data_address_only`: a data key went to a path other than `/__artifen/db` and `/__artifen/data`. For `not_valid`, the site's Owner makes a new key. For `expired`, the Owner renews it within 30 days of its expiry, or makes a new one. Either is done in the site's settings or through an agent acting for them |
| `forbidden` | The person's role on the site or workspace does not allow this, such as a Viewer changing files. Say which role it needs and that an Owner can grant it in the Artifen app |
| `app_only` | This happens only in the Artifen app. Tell the person what the message says and where it points them. For a site's sharing, roles, domains, or GitHub, that is the site's page, `site.app_url` from `read_site` |
| `not_found` | The ID does not exist or is not available to this person. List workspaces or sites, or read the site, for current IDs and paths. Never guess an ID |
| `address_not_found` | The HTTP API has no operation at that method and path. Check them against `/openapi.json` |
| `validation_failed` | An argument is malformed. `details` names the field and the rule. Fix that field and send again |
| `invalid_path` | Use a relative path with `/` separators and no `.` or `..` segments, such as `images/logo.png` |
| `reserved_path` | `__artifen/` and `.git` folders belong to Artifen. Store the file elsewhere |
| `read_required` | Read the file in full, every page of it, then replace it, or make an exact edit instead. `details.paths` lists every file of the call that needs a read |
| `conflict` | The file changed after your read. Read it again and reapply your change to what is there now. Never resend the version built from the old read |
| `edit_match_not_found` | `old_string` is not in the file, often because it changed. Read the file again and copy the text exactly from it |
| `edit_match_ambiguous` | `old_string` appears more than once. Include more of the surrounding text so it matches once |
| `edit_unsupported` | Exact edits apply to text files only. Replace the file whole after reading it |
| `patch_invalid` | A hunk does not match the file's current content, or the patch is malformed. Read the file the details name and rebuild that hunk from it |
| `patch_deletes_files` | Patches cannot delete. Delete those paths with `delete_site_files`, then send the patch without its `*** Delete File:` hunks |
| `file_too_large` | The file is over the per-file limit in `details`. Make it smaller, for example by compressing an image, and send it again |
| `payload_too_large` | The call carries too much. Send fewer files per call, or send large files as `source_url` or through an upload link |
| `quota_exceeded` | A plan allowance is used up, named in `details.allowance`. Tell the person what the message says. When it is the plan's total of sites, offer to delete sites they no longer use, since archived sites still count toward it. When it is the plan's live apps, archiving one they no longer use frees a place. Remove things only with their agreement. The workspace's payer changes the plan in the Artifen app, unless the message says no plan allows more. A write refused while the site's server work is paused, whether a page's save, a live app's own request, a row write, or a stored file, names what paused it in `details.paused_by`: `plan`, `usage`, `site_share`, `server_requests`, `server_cpu`, `database`, or `account_database`. For the month's usage, `details.resets_at` says when it renews. Only the site's members, requests with a key, and the site's own server code are told these. A visitor, a script with no key, and whoever holds an upload link get the refusal without them. Nothing of a refused write was saved, so never treat it as done: tell the person what stopped it, and have a script stop and retry after `details.resets_at`, rather than drop the data or retry at once. For `database` or `account_database`, removing data ends the pause, and removing what a page saved still works while paused. For the rest, the month's renewal or a larger plan ends it |
| `limit_reached` | A limit named in `details.limit`. For `site_keys`, the person holds as many working keys for the site as one person can, so delete one they no longer need, with their agreement. For `data_keys`, the site holds as many data keys as one site can, so delete one it no longer needs, with the Owner's agreement. For `data_store_bytes` or `public_data_bytes`, a page's saved data is full, at the size in `details.max`, so remove entries it no longer needs, with the person's agreement. For `pinned_live_apps`, unpin another live app with `update_site` first, if the person agrees. A new account's limits lift on the date in `details`, and its limit on open sites also when that account upgrades. Otherwise make room within the same site or account, such as by deleting what the person no longer needs, with their agreement. Never make another site or account to get past it |
| `rate_limited` | Wait `details.retry_after_ms`, then try once more, and combine changes into fewer calls. When the wait is long, tell the person when it can be done and carry on with what does not need it |
| `try_again` | Something was still finishing. Try again in a moment. When `details.change_landed` or `details.outcome` is `unknown`, read what the call changes first, such as the site's files or the entries or rows a batch wrote, since the change may already be there, and send it again only for what is missing. When neither is set after `publish_site`, read the site with `read_site` first to see what its address serves and which preview it would publish, since a newer change may have built in between. After a failed `create_site`, `details.site_created` says whether a site exists, and when it is absent, list the workspace's sites before creating again |
| `site_trashed` | The site is in Trash. Restore it with `restore_site` if the person wants to work on it again |
| `site_suspended` | The site was suspended. Nothing an agent can fix. Its owner sees why in the site's settings in the Artifen app |
| `site_archived` | The site is archived, so its files cannot change. When the person wants to work on it again, unarchive it with `update_site` and `archived: false`, tell them about any site `archived_in_its_place` names, then try again |
| `nothing_to_publish` | A private site's changes are already published, or a shared site's preview already matches what is published, and then nothing is left to do. When the message says the preview has no build yet, the change is not published: let the preview build, as Every Change Builds in `SKILL.md` says, then publish again |
| `build_failed` | Publishing stopped, because the preview's version did not build or a migration failed on the published data. Fix what `details` names, such as a migration that assumes data live does not have, let the change build, then publish again. A publish applies its new migrations to the published data together, all or none, so when one fails, none of them applied there: change the one that failed itself. Never change one an earlier publish applied: fix it with a new one. The preview ran the version that failed and skips the changed one by name, so its tables keep the first version's effects: check what the fix does on the published data with `query_site_data` once it is published, not on the preview. The message says whether the site's address still serves what it served before or may already serve the preview, since a publish can apply its migrations to the published data before it stops. Read the site with `read_site` before publishing again |
| `query_not_read_only` | Send one `SELECT`, `WITH`, or `EXPLAIN` statement. Data changes belong in the site's code and migrations |
| `query_failed` | The SQL did not run. Fix what the message names, such as a table or column, and run it again. Read `migrations/` for the schema |
| `secret_name_invalid` | Use capital letters, digits, and underscores, starting with a letter, such as `API_KEY`. Names starting with `ARTIFEN_` are Artifen's |
| `upload_invalid` | The upload link or staged file was used, expired, or belongs to another site or person. Make a new one and use it once |
| `transfer_unsupported` | Nothing in the call carries this file's bytes. Send text as `content`, a public file as `source_url`, or make an upload link |
| `source_unreachable` | Artifen could not fetch `source_url`. Check that the URL is public and answers with the file itself, not a page about it |
| `joining_closed` | Joining a site by code has closed. The person who showed the code opens it again in the Artifen app |
| `account_closed` | This account was closed. The person signs in with another account |
| `account_suspended` | This account is suspended. The person writes to the address in the hint |
| `seat_suspended` | The workspace has more members than its plan admits, so this person's seat is paused. The workspace's Owner frees a seat or changes the plan |
| `not_available_yet` | This part of Artifen is not available yet, and nothing changed. Say so, and offer the closest thing that works now |
| `internal` | Something failed on Artifen's side. Try once more. After a failed `create_site`, list the workspace's sites first, since the site may exist |

### What each `unauthorized` reason means

- **`connection_revoked`:** they disconnected this app under Connected agents in the Artifen app's settings, or signed this command-line sign-in out.
  - For the command line, ask them to run `npx artifen login`, which starts a new sign-in, so nothing needs allowing in the app.
  - For any other app, ask them to connect it again from this app's connection settings. An app that signs in as a new app each time comes back as a new connection with nothing to allow. If connecting again is refused, it stays refused until they allow it again under Connected agents. That also lets back in any old copy of its sign-in, including a lost or stolen one, so first ask whether they meant to reconnect it.
- **`credential_predates_revocation`:** they allowed this app again after it last signed in, so nothing needs changing in the Artifen app, only a new sign-in from this app's connection settings.

## Build Errors

A failed build is not a refusal. The change is saved as a new version, the address keeps serving its last working version, and `build.errors` lists each problem with its `step`:

| Step | Usual cause |
| --- | --- |
| `install` | A package name or version in `package.json` that does not exist |
| `typegen` | `app/routes.ts` names a file that is missing, or cannot be read |
| `typecheck` | A type error, often a `./+types/<module>` import that does not match the route's file name, or a secret read from `env` without its name declared on `Cloudflare.Env` |
| `lint` | A lint rule, named in `rule` |
| `routes` | A module in `app/routes` that `app/routes.ts` does not list |
| `imports` | An import from `react-router-dom` or `@remix-run/*`. Import from `react-router` |
| `migrations` | A migration that does not apply after the ones before it, or that uses a statement migrations cannot run |
| `build` | Anything else the build stopped on, including bindings in `wrangler.jsonc` a site does not get, an invalid schedule, an invalid `artifen.data.json`, and, for a site with no `package.json`, a file only a build can serve |

`read_site_logs` with `source: "build"` and the `build_id` gives the whole log.
