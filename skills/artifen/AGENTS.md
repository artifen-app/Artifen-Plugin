# Editing The artifen Skill

`SKILL.md` and its references are what agents read while they work. `README.md` is the short version for people.

## File Roles

| File | Role |
| --- | --- |
| `SKILL.md` | Always-needed guidance: when to build on Artifen, creating a site, sharing, changing files, builds, transfer, preview and publish, history, logs, data, secrets, activity, alerts, Trash, errors |
| `references/site-stack.md` | Writing code for a site that starts from the template: what it holds, what each build checks, who calls a site's code, and everything `@artifen/site` provides |
| `references/errors.md` | The next move for every error code and every build step |
| `references/git.md` | Git on a site's source, for work kept on a computer or in a repository as well as on Artifen |
| `references/page-data.md` | Saving data from a plain page through the data store |
| `references/limits.md` | One request's CPU time, what to build outside a site, and how plan allowances show up |

## Editing

- Teach Artifen's public contract as built: the tools' own schemas, their results, and their error codes. Tool descriptions say what each tool does, and the skill says when, why, and how to use it.
- Teach only what an agent would get wrong without it. Show code only for Artifen's own APIs, each example the smallest generic code with neutral names, never a made-up app.
- Never copy a plan allowance into the skill, since plans change. Point at where results and errors report it. Fixed limits of the platform an agent builds against, such as a value's largest size, belong in the reference that uses them.
- Name no provider Artifen runs on. Import paths and file names a site's own code must use are the exception.
- Name no other product, agent app, browser, or model (root `AGENTS.md`, Rules). Say what to do in words that fit any app the agent runs in.
- Teach the tools, upload links included, and Git with the tool's credential. The skill never mentions Artifen's command line, which `apps/cli/README.md` and its own help document.
- Quote every frontmatter string value, and bump `metadata.version` with each change people receive.
- After any change, run `node packages/config/release/agent-plugin.mjs`, which writes the MCP server's copy of the skill (`apps/mcp/src/skill-files.ts`). The MCP server serves `SKILL.md` and `references/`, not this file or `README.md`.
- No em dashes or en dashes, and no semicolons joining sentences.
- The skill passes the skill-forge validator.
