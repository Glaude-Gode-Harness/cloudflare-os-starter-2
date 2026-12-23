# Deployment topology and conventions

How the GlaudeGode Cloudflare OS deployment is organized: which repository does what, which Worker
belongs to which repository, and which names and domains must not move. Written down so the next
person — or agent — does not have to rediscover it.

Keep this file next to `deployment.jsonc`. If the two disagree, `deployment.jsonc` is right and this
file needs fixing.

## 1. Three kinds of repository, never mixed

| Kind | Repo | Visibility | Holds | Deploys |
| --- | --- | --- | --- | --- |
| Platform source | `Glaude-Gode-Harness/cloudflare-os` | public | A fork of [cloudflare/cloudflare-os](https://github.com/cloudflare/cloudflare-os), tracking upstream | **Nothing.** Source only. |
| Deployment project | `Glaude-Gode-Harness/cloudflare-os-starter-2` (this repo) | private | `deployment.jsonc`, the pinned `cloudflare-os/` submodule, `packages/cf-os` CLI, custom Gatekeeper, Error Reporter | The instance's seven Workers |
| Product Workers | one repo per Worker, e.g. `glaudegode-web` | private | A single site/app Worker and its own `wrangler.jsonc` | That Worker only |

Rules that follow from the table:

- **No product code in the platform source.** The public fork stays a clean mirror of upstream, so
  syncing it is a fast-forward and never a merge. A marketing site, a billing worker or a custom
  Gatekeeper committed there is a fork you can no longer update cleanly.
- **One Worker, one repo, one deploy.** A Worker's code, its config and its deploy command live in
  exactly one place.
- **This repo is the only source of truth for the instance.** Anything true about the deployment
  (account, Worker names, hostname, sign-in, AI Gateway, storage IDs) belongs in `deployment.jsonc`.
  If it is set in the dashboard and not in the file, it is drift, and the next deploy reverts it.

## 2. Workers, and which repo owns them

The deployment project owns these, and only these:

| `deployment.jsonc` key | Role | Public route |
| --- | --- | --- |
| `workers.router` | Serves the frontend, proxies `/api` and `/gatekeeper/<name>` | **The only public route** |
| `workers.workshop` | The backend: all user data, in Durable Objects | none (service binding) |
| `workers.context` | Context Gatekeeper | none |
| `workers.scheduler` | Scheduler Gatekeeper | none |
| `workers.websearch` | Web Search Gatekeeper | none |
| `workers.customGatekeeper` | This repo's example integration | none |
| `workers.errorReporter` | Private explicit-issue destination | none |
| `gatekeepers.<slug>` | Optional upstream Gatekeepers (GitHub, Slack, Google, …) | none |

Anything else in the account belongs to a product repo, or to a previous life of the deployment.

## 3. Naming: one instance name, everything derived

The hosted flow names an instance `N` and everything after it:

- router `N`, backend `N-backend`, AI Gateway `N-ai`, PDF renderer `N-pdf-renderer`,
  optional Gatekeepers `N-gk-<slug>`.

**Never rename a running Worker.** User data lives in Durable Object storage scoped to the
*script identity*; deploying the same code under a new name is a fresh, empty install, and the old
data becomes unreachable (not deleted, but nothing reads it). Renames are the one mistake in this
setup that looks like success and loses the workspace.

Product Workers follow `<brand>-<role>`: `glaudegode-web`, `glaudegode-billing`.

## 4. Domains

| Hostname | Points at | Owner |
| --- | --- | --- |
| `os.glaudegode.com` | The router Worker, as a Custom Domain | This repo (`workers.router.route`) |
| `www.glaudegode.com` | The marketing site Worker, as a Custom Domain | `glaudegode-web` |
| `glaudegode.com` (apex) | Redirect to `www` — or the site Worker itself | `glaudegode-web` |

- `custom_domain: true` in a `wrangler.jsonc` makes Cloudflare create the DNS record and the
  certificate, so nothing is added by hand in the DNS tab.
- The zone must be on Cloudflare's nameservers in **this** account. A hostname in another account's
  zone cannot be attached, which is the usual reason a Worker "deploys fine but serves nothing".
- One public route into the instance (the router). `www` is a site, never a proxy to the platform:
  pointing it at the instance turns the marketing domain into a sign-in wall.

## 5. Before any deploy

1. `pnpm cf-os check` — confirms the account has what `deployment.jsonc` names and dry-runs every
   deploy.
2. The pin must be **at or ahead of** what the running instance runs. Durable Object migrations run
   forward on first deploy and are not undone by deploying older code.
3. On a deployment taken over from the hosted flow, `resources.*` must be explicit IDs, not `null`,
   or Wrangler provisions new empty storage and the app looks freshly installed.

## 6. Current state — fill this in and keep it current

| Fact | Value |
| --- | --- |
| Instance name `N` | _unknown — read it off the Workers list in the dashboard_ |
| Cloudflare account id | _unset in `deployment.jsonc`_ |
| Live origin | _unknown_ |
| Where the live instance came from | _believed hosted deploy (`os.cloudflare.app/deploy`); confirm before taking over_ |
| Release / commit the instance runs | _unknown — `pnpm cf-os import <N>` reports it_ |
| This repo's `cloudflare-os` pin | **missing** — the submodule is absent from the tree |
| Marketing site Worker | does not exist yet; a draft site Worker is staged on the public fork and should move to `glaudegode-web` |

### What that state means

This repository is an **unfinished copy**, not a working install:

- `deployment.jsonc` is still entirely placeholders (`<CLOUDFLARE_ACCOUNT_ID>`,
  `<ROUTER_WORKER_NAME>`, `os.example.com`, `<ACCESS_AUDIENCE>`), so no deploy from here has ever
  been configured against the real instance.
- `.gitmodules` declares the `cloudflare-os` submodule, but the tree has no `cloudflare-os/`
  directory, so the pinned platform source is missing and `pnpm install` / `cf-os install` has
  nothing to check out.

Do not patch that by hand. Re-create the project with the takeover flow, which restores the
submodule at the right pin *and* fills `deployment.jsonc` from the live instance in one pass:

```sh
npx cf-os@latest init glaudegode-os --take-over <N> --account <account-id>
git diff deployment.jsonc      # read what it found before deploying
pnpm cf-os check
pnpm cf-os deploy              # in-place version update: same script names, same data
```

Then push that project over this repository's tree, so the pin, the submodule and the config all
land together.

## 7. Open decisions

- [ ] Confirm `N` and whether the live instance is a hosted deploy.
- [ ] Take the instance over into this repo (section 6) and fill in section 6's table.
- [ ] Decide the billing home: extend the existing `pidea-web` Stripe worker with a
      `LICENSE_TENANT = "glaudegode"` profile, or a new `glaudegode-billing` Worker. Either way it
      is a product repo, not this one, and it does not live behind `www`.
- [ ] Create `glaudegode-web` for the marketing site and move the staged site Worker there.
- [ ] Close the draft pull request on the public fork.
