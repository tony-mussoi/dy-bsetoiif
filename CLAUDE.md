# CLAUDE.md

Guidance for Claude Code (and other AI assistants) working in this repository.

## Current state of this repository: EMPTY

**Read this section before anything else.** As of the latest commit, this
repository contains no source code. The full file listing is:

```
.gitkeep      # empty placeholder, keeps the repo non-empty
CLAUDE.md     # this file
```

History is a single commit, `Initialize repository` (99a36e6), which added only
`.gitkeep`. GitHub reports the repository size as 0 KB and detects no language.
There are no issues, no pull requests, no description, and no topics.

Concretely, this means there is:

- **no** technology stack, framework, or language chosen yet
- **no** package manifest (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, …)
- **no** build, test, lint, or typecheck command
- **no** source, test, or config directories
- **no** CI workflows, dependency lockfiles, or `.gitignore`
- **no** architecture, module layout, or naming conventions

### What to do with that

Do not infer a stack from this file, from the repository name, or from the
sections below. If a task requires knowing the language, framework, package
manager, or test runner, that decision has not been made — ask the user rather
than picking one silently. `dy-bsetoiif` is an opaque name and carries no
information about the project's purpose.

If you are the first to add code here, prefer the smallest scaffold that makes
the requested change work, and update the placeholder sections below in the same
commit so the next assistant is not starting from zero.

## Repository facts

| Item | Value |
| --- | --- |
| Remote | `github.com/tony-mussoi/dy-bsetoiif` |
| Visibility | Public |
| Default branch | `main` |
| Issues / PRs | Enabled, none filed |

## Git workflow

The default branch is `main`. Do not commit directly to it — branch first, even
for small changes.

When a session assigns a specific working branch, use exactly that branch name
and push only there. Never push to a different branch without explicit
permission from the user.

```sh
# create or switch to the working branch
git checkout -b <branch-name>          # or: git checkout <branch-name>

# push, setting upstream
git push -u origin <branch-name>
```

Conventions that apply to git operations here:

- **Push:** always `git push -u origin <branch-name>`. On *network* failures
  only, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s). Do not
  retry a push rejected for non-network reasons — investigate instead.
- **Fetch/pull:** name the branch explicitly — `git fetch origin <branch>`,
  `git pull origin <branch>` — rather than fetching everything.
- **Commits:** commit or push only when the user asks for it. Write descriptive
  messages that say what changed and why.
- **Pull requests:** do not open one unless the user explicitly asks. This
  repository has no PR template; if one is added later
  (`.github/pull_request_template.md` or similar), populate its headings.
- **Merged branches:** if the PR for a working branch has already merged, do not
  stack new commits on it. Restart from the default branch, keeping the same
  branch name:
  `git fetch origin main && git checkout -B <branch-name> origin/main`.
  If the branch carries unmerged commits, rebase them onto the new base rather
  than discarding them.

## Environment notes

Sessions may run in an ephemeral remote container: the repository is cloned
fresh at start and the container is reclaimed after inactivity. **Anything worth
keeping must be committed and pushed** — uncommitted work does not survive.

Writable disk is a fixed per-session allowance, so `df` is misleading: `Avail`
at 0 alongside low `Used` means the allowance is spent, not that the disk is
full. On "no space left on device", delete large files you no longer need
(build output, caches, stale clones); deletes still succeed while writes fail.

Two more environment details worth knowing before you debug a failure:

- Outbound HTTPS goes through an agent proxy. On a TLS verification error or a
  403/405/407, consult `/root/.ccr/README.md` and
  `curl -sS "$HTTPS_PROXY/__agentproxy/status"`. Never disable TLS verification
  and never unset `HTTPS_PROXY`.
- GitHub work goes through the GitHub MCP tools (`mcp__github__*`). The `gh` and
  `hub` CLIs are not available. Chromium is preinstalled at
  `/opt/pw-browsers/chromium` for Playwright — do not run `playwright install`.

## Placeholders — fill these in as the codebase grows

These sections are intentionally empty. Replace a heading's placeholder text
with real content as soon as the corresponding thing exists; leaving a stale or
invented answer here is worse than leaving it blank.

### Commands

_Not yet established._ Once a package manifest exists, record the exact commands
for install, build, test (full suite **and** a single test), lint, and
typecheck — verified by running them, not copied from a template.

### Architecture

_Not yet established._ Record the directory layout, the entry points, and how
the major pieces fit together. Favor the non-obvious: what a newcomer could not
work out by reading a file listing.

### Conventions

_Not yet established._ Record naming, formatting, error handling, and test
layout once patterns exist in the code. Until then, match the style of whatever
surrounding code you find.

## Working style in this repository

- Prefer the dedicated file and search tools over shell equivalents (`cat`,
  `grep`, `find`).
- Match the surrounding code's comment density, naming, and idiom. With no code
  to match yet, keep new code plain and unadorned.
- Report outcomes faithfully: if tests fail, say so and include the output; if a
  step was skipped, say which and why.
- Keep this file current. When you add a stack, a build command, or a structural
  convention, update the relevant section above in the same commit.
