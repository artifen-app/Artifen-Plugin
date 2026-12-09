# Git

Every site is a Git repository with one branch, `main`, which already holds the site's history. So work kept on a computer or in a repository of its own goes to the site through a clone of the site, never by pushing that repository to the site:

1. Clone the site into a folder of its own, as below.
2. Copy in the files the site serves, and delete the clone's files that are gone from them. When the project has a build of its own, such as a bundler's, run the build where the project lives, fix its errors there, and copy what its output folder holds to the top of the clone, keeping the paths inside it, so its `index.html` is the clone's own. Copy a root `package.json` only from Artifen's starting project, since one at the site's root makes the site a live app built as the starting project.
3. Commit, and push from the clone. Then check the result at the site's address, or, once the site is open to others, publish the draft with `publish_site` and check there, or open a review link to check it first.

To build on the template in a clone, create the site from the template with no files, then clone it. A clone cannot install or type-check on its own, since `@artifen/site` comes with each build: push, and read the build's errors. Never add `@artifen/site` to `package.json`.

Call `create_site_git_credential`: it returns the site's `clone_url` and a `password` that works for an hour. Making one needs an Editor's or an Owner's access. Make one and use it for its hour, rather than one for each command. Nothing can answer a password prompt or a sign-in window in your shell. So every Git command turns off prompts and the computer's own credential helpers, which a refused credential would otherwise open, and sends the `password` in a header kept to the site's Git host, never following a redirect elsewhere. `<origin>` is `clone_url` without its path, such as `https://git.artifen.app`, and the key is written `http.<origin>/.extraHeader`, with the slash after the host:

```sh
GIT_TERMINAL_PROMPT=0 GIT_ASKPASS= git -c credential.helper= -c core.askPass= -c http.followRedirects=false -c "http.<origin>/.extraHeader=Authorization: Bearer <password>" clone <clone_url> site
cd site
GIT_TERMINAL_PROMPT=0 GIT_ASKPASS= git -c credential.helper= -c core.askPass= -c http.followRedirects=false -c "http.<origin>/.extraHeader=Authorization: Bearer <password>" pull --no-rebase --no-edit origin main
GIT_TERMINAL_PROMPT=0 GIT_ASKPASS= git -c credential.helper= -c core.askPass= -c http.followRedirects=false -c "http.<origin>/.extraHeader=Authorization: Bearer <password>" push origin main
```

In PowerShell, run `$env:GIT_TERMINAL_PROMPT = "0"; Remove-Item Env:GIT_ASKPASS -ErrorAction SilentlyContinue` first, then the same commands from `git` on, with the `-c` value in single quotes. The header needs no `username`. Never put the credential in the clone's address or in `git config`, since Git would save it in the folder's `.git/config`. It does show in the command itself, as it does in the tool's result, and it stops working after an hour.

When a command fails with an authentication error, or with `could not read Username` or `terminal prompts disabled`, the credential has stopped: call `create_site_git_credential` again and repeat the command with the new `password`. If a fresh one fails the same way, check the header's key against `clone_url`. Never ask the person for one.

Each push that moves `main` makes a new version and builds it, the same as a tool change, and on a site open to others it is a draft until `publish_site` publishes it. To publish with the push itself, push to `production` instead, for example `git push origin HEAD:production` with the same variables and flags: it moves the site forward only from its newest version, so pull first, and it needs a role that may publish. On a private site both publish, as every change there does. Git prints a `remote:` line saying whether the build started. When it says the build could not start, the next push that moves `main` records it and builds the newest version, and its result appears in `list_site_versions` and `read_site`'s `latest_build`. Pull before you push, since changes made through the tools or the app land as commits too. If the pull stops on a conflict, fix the files, commit, and push. Never force-push: a forced push replaces the site's history and whatever others changed. One push carries at most 64 MB and 50,000 objects. To send a larger history, push an older commit first, for example `git push origin HEAD~50:main` with the same variables and flags as above, then the rest. A folder copied in that is larger than one push goes in a few commits, each pushed before the next, and each one a change and a build.
