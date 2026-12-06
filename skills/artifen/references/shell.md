# With A Shell

When you can run commands, the `artifen` command line sends files from disk, whole folders included, and Git works on a site's source. Both act as the person, under the same rules and errors as the tools.

## Sign In

`npx artifen` needs Node.js 22.13 or later. Run it as `npx --yes artifen`, so npx never stops to ask before installing it. Its sign-in is separate from the tools' connection. When a command answers exit code 4 or tells you to sign in, `npx artifen login` opens a browser on the same computer for the person to sign in, so run it only where they can finish it there, or ask them to run it, and wait. Never ask for a password or token.

## Commands

Add `--json` to get exactly one JSON document on standard output, the result or `{ "error": { "code", "message", "hint", "details" } }`. `npx --yes artifen <command> --help` gives each command's options.

| Task | Command |
| --- | --- |
| Create a site from a folder | `npx --yes artifen sites create ./my-site --workspace <workspace id> --title "My site"` |
| Create a site from the template | `npx --yes artifen sites create --template --workspace <workspace id> --title "My app"` |
| Write files or a folder into a site | `npx --yes artifen files write <site> ./dist` |
| Put one local file at a path | `npx --yes artifen files upload <site> <path> <file>` |
| Save a file exactly, binary included | `npx --yes artifen files read <site> <path> --out <file>` |
| Publish the preview | `npx --yes artifen sites publish <site>` |
| Read a live app's table, a page at a time | `npx --yes artifen rows read <site> <table> --where '{"column":"id","op":"gt","value":100}'` |
| Write a batch of rows, all or none | `npx --yes artifen rows write <site> writes.json` |
| Make a Git credential | `npx --yes artifen git credential <site>` |
| Call a private site from here | `curl -H "Artifen-Site-Key: $(npx --yes artifen keys temporary <site>)" https://<site address>/api/...` |
| Make a key for a script elsewhere or a scheduled job | `npx --yes artifen keys create <site> "<what it is for>"`, shown once |

A `<site>` is a site's 8-character ID or any of its addresses. `sites create` starts from exactly the files sent, and `sites create --template` from the template, where files given on top replace the template's files at the same paths. To build on the template locally, create it with no files, then clone it. A clone cannot install or type-check on its own, since `@artifen/site` comes with each build: push, and read the build's errors. Never add `@artifen/site` to `package.json`.

Exit codes: 0 done, 1 failed (the error says why), 2 the command was not valid, 3 the change was saved and its build failed, 4 sign in first.

Errors carry the same codes as the tools, plus five the command line adds: `usage` (fix the command from `--help`), `unreachable` (check the network, then retry), `unexpected_response` (retry once, then report it), `local_file` (a local path is missing or unreadable), and `cancelled`.

## Sending Folders

A folder sends every file under it at its path inside that folder. `.git` and `node_modules` folders, `.env` files other than `.env.example`, and what the folder's `.gitignore` files leave out stay behind, and the summary lists them. A file whose bytes already match the site's copy is skipped. Replacing a file follows the same rule as the tools: read it first with `files read`, or pass `--overwrite` to replace files as they were when the command listed the site. When a send stops part way, its error names what landed and the command that sends the rest.

## Git

Every site is a Git repository with one branch, `main`. Call `create_site_git_credential`: it returns the site's `clone_url` and a `password` that works for an hour. Without the tools, `npx --yes artifen git credential <site> --json`, `<site>` being the site's `id`, prints the same. Making one needs an Editor's or an Owner's access. Make one and use it for its hour, rather than one for each command. Nothing can answer a password prompt or a sign-in window in your shell. So every Git command turns off prompts and the computer's own credential helpers, which a refused credential would otherwise open, and sends the `password` in a header kept to the site's Git host, never following a redirect elsewhere. `<origin>` is `clone_url` without its path, such as `https://git.artifen.app`, and the key is written `http.<origin>/.extraHeader`, with the slash after the host:

```sh
GIT_TERMINAL_PROMPT=0 GIT_ASKPASS= git -c credential.helper= -c core.askPass= -c http.followRedirects=false -c "http.<origin>/.extraHeader=Authorization: Bearer <password>" clone <clone_url> site
cd site
GIT_TERMINAL_PROMPT=0 GIT_ASKPASS= git -c credential.helper= -c core.askPass= -c http.followRedirects=false -c "http.<origin>/.extraHeader=Authorization: Bearer <password>" pull --no-rebase --no-edit origin main
GIT_TERMINAL_PROMPT=0 GIT_ASKPASS= git -c credential.helper= -c core.askPass= -c http.followRedirects=false -c "http.<origin>/.extraHeader=Authorization: Bearer <password>" push origin main
```

In PowerShell, run `$env:GIT_TERMINAL_PROMPT = "0"; Remove-Item Env:GIT_ASKPASS -ErrorAction SilentlyContinue` first, then the same commands from `git` on, with the `-c` value in single quotes. The header needs no `username`. Never put the credential in the clone's address or in `git config`, since Git would save it in the folder's `.git/config`. It does show in the command itself, as it does in the tool's result, and it stops working after an hour.

When a command fails with an authentication error, or with `could not read Username` or `terminal prompts disabled`, the credential has stopped: call `create_site_git_credential` again and repeat the command with the new `password`. If a fresh one fails the same way, check the header's key against `clone_url`. Never ask the person for one.

When `npx artifen` is signed in on this computer, use it as Git's credential helper instead. It makes a short-lived credential whenever Git needs one. Keep `GIT_TERMINAL_PROMPT=0`, `GIT_ASKPASS=`, and `-c core.askPass=` on every later pull and push too, and in PowerShell run its first line again before each one:

```sh
GIT_TERMINAL_PROMPT=0 GIT_ASKPASS= git -c credential.helper= -c core.askPass= -c "credential.helper=!npx --yes artifen git credential <site>" clone <clone_url> site
cd site
git config credential.helper ""
git config --add credential.helper "!npx --yes artifen git credential <site>"
```

The last two lines make the clone use only this helper on later pulls and pushes, ignoring any helper or password saved on the computer.

Each push that moves `main` makes a new version and builds it, the same as a tool change, and Git prints a `remote:` line saying whether the build started. When it says the build could not start, the next push that moves `main` records it and builds the newest version, and its result appears in `list_site_versions` and `read_site`'s `latest_build`. Pull before you push, since changes made through the tools or the app land as commits too. If the pull stops on a conflict, fix the files, commit, and push. Never force-push: a forced push replaces the site's history and whatever others changed. One push carries at most 64 MB and 50,000 objects. To send a larger history, push an older commit first, for example `git push origin HEAD~50:main` with the same variables and flags as above, then the rest.

A live app's stored file, a large file such as video it serves, goes in with `npx artifen files upload <site> <key> <file> --stored`, up to the plan's max upload size: it is sent in parts, running the command again carries an interrupted upload on, and it is served on the site's own address at `/__artifen/files/<key>`. Add `--preview` for the preview's stored files.
