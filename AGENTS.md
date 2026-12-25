# platform-graph-demo

The page at graph.mattjarrett.dev and the backend behind it. The subgraphs it describes live in their own repos, `storefront-records` and `storefront-reviews`. See [Platform Graph](https://github.com/cujarrett/homelab/blob/main/platform/docs/graph.md) in the `homelab` repo for the full design.

## Rules

- **Never run `git add`, `git commit`, `git push`, or any git command that writes to or modifies the index, repository history, or remotes.** Output the commands for the user to run - staging is part of their review, and running it for them removes the checkpoint.
- **Never add a `Co-Authored-By` trailer or a "Generated with Claude Code" line** to commit messages or PR descriptions, including in suggested commit messages. Commits are authored by the user alone.
- **Whenever a task requires a commit, always give a suggested commit message** - never leave the user to write it themselves.
- **Give `git add` and the commit as two separate steps, listing every file explicitly.** Never `git add .` or `git add -A`.
- **Never output a `git push` command.** The user pushes as a deliberate human step.
- **Backend: Go, stdlib only.** `net/http` and `slog`, with graceful shutdown and `/healthz`. Prometheus metrics are the one library.
- **Spa: no semicolons in JS/TS.** Enforced by Prettier (`semi: false`, root `.prettierrc.json`) and ESLint (`semi: ["error", "never"]`, root `eslint.config.js`).

### Screen sizes

- **14 inch MacBook Pro: pages fit without scrolling wherever possible.** That is 1512 x 861 inside the browser, footer included.
- **iPhone 14 Pro: every page is painless.** That is 393 x 660 inside Safari, with no sideways scrolling and the main action on the first screen.
- **Apple Studio Display: the page scales up to fill it.** That is 2560 x 1300 inside the browser. Sizes are in rem and the root font size grows with the window.
- Check all three sizes before calling a layout change done.

### Pre-commit safety check

Before telling the user to commit, always run `/security-review`. Once it confirms the changes are safe, offer a suggested commit message - do not run `git commit` yourself.

## Philosophy: Grug-Brained Development

> "Complexity very, very bad." - [grugbrain.dev](https://grugbrain.dev/)

- **Say no.** No new feature, no new abstraction, until it earns its place.
- **Scrutinize every new piece of complexity.** Each new dependency, file, setting, hook or abstraction has to earn its place. Before adding one, ask whether you can skip it or reuse what's already here. If something feels too complex, say so.
- **80/20 solutions.** Ugly but working beats elegant but over-engineered.
- **No FOLD** (Fear Of Looking Dumb). If something is too complex, say so.

## Layout

```
backend/    a Go Api: fixed queries against the prod router, GitHub reads for the live rows
spa/        the walkthrough page, an Angular app in Launchpad's shape
```

## Build tool: `just`, not `make`

`just --list` shows every recipe. `just ci` before pushing. `just dev` runs the page and backend from source against the prod router.

## Required secrets (GitHub → repo settings → Secrets)

| Secret | Used by | Scope needed |
|---|---|---|
| `HOMELAB_WORKSPACES_APP_KEY` | `backend.yml` and `spa.yml` deploy jobs | the `homelab-workspaces-deployer` App key. Rotate with [GitHub Tokens → Rotating an App key](https://github.com/cujarrett/homelab/blob/main/docs/github-tokens.md#rotating-an-app-key) |

`GITHUB_TOKEN` (built in) covers the `ghcr.io` image push.
