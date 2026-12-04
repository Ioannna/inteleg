# U02: Deploy

**Status:** Done (post-deploy checks pending, see below)
**Iteration:** 1, Home page ([index](README.md))
**Depends on:** [U01](01-angular-setup.md)

## Goal

Every push to `main` installs, lints, tests and builds the frontend in GitHub Actions. If all of them pass, it publishes the app to GitHub Pages at `https://ioannna.github.io/inteleg/`. Pull requests to `main` run the same checks without deploying. The root README describes the project and how to run it.

## Stories

- **US-5: Open it from a link, without an account.**
  - "**Given** the public URL, **when** I open it on a phone over a mobile connection, **then** Home loads and works." This unit makes the URL exist. Home has no visible content until U08 and U09.
  - "**Given** a new commit on `main`, **when** it is pushed, **then** the site updates automatically." This unit covers it completely.
- **NFR-Q1** (clean build, lint and tests "locally and in CI"): the CI half starts here.

## Scope

**In:**

1. **The workflow** `.github/workflows/deploy.yml`, with two jobs:
   - **`build`**:
     - check out the repository
     - set up Node from `frontend/.nvmrc`, with the npm cache keyed on `frontend/package-lock.json`
     - in `frontend/`: `npm ci`, `npx ng lint`, `npx ng test --watch=false`, then `npx ng build`
     - upload `frontend/dist/inteleg/browser/` as the Pages artifact.
   - **`deploy`**: runs only if `build` succeeded and the run is not for a pull request. It publishes the artifact with GitHub's official Pages action to the `github-pages` environment.
   - **Triggers:**
     - push to `main`: checks and deploy
     - pull request to `main`: checks only, no deploy
     - `workflow_dispatch`, so it can be re-run by hand.
   - On a pull request, `build` doesn't upload the Pages artifact, because nothing uses it.
   - **Permissions:** the least the job needs. `contents: read` for the workflow, and `pages: write` and `id-token: write` only on `deploy`.
   - **Concurrency:** one deployment at a time. A deployment that has started is not cancelled.
2. **Base href `/inteleg/`.** Set as `baseHref` in the `production` build configuration in `angular.json`. `ng build` (production by default) produces `/inteleg/` locally and in CI, and `ng serve` (development) stays at `/`.
3. **The `allowScripts` warning deferred from U01**, decided with data from CI:
   - Record from the CI log: the runner's npm version, whether `npm ci` prints the warning, and which packages it lists.
   - Run the checks once with install scripts off (`npm ci --ignore-scripts`), then lint, test and build.
   - Decide on the evidence:
     - If everything passes and the bundle is identical, the four scripts aren't needed. They are denied, so the warning disappears and nothing runs that doesn't have to.
     - If something fails, only the packages that are needed are approved, each with the reason.
   - The setting is written with `npm install-scripts approve`/`deny`. Where npm stores it is checked at implementation and recorded.
   - The experiment runs on the pull request branch and doesn't reach `main` (see "Approach").
4. **Root `README.md`.** The current title, description and "Design preview" stay as they are. The owner's outline adds, in this order:
   - the build-status badge and the live demo link, at the top
   - **About:** a mobile-first exam-prep app in Romanian, with no accounts and no tracking
   - **Tech stack:** Angular 22, TypeScript, Node 26, Vitest, angular-eslint, GitHub Actions and GitHub Pages. Planned: ASP.NET Core (.NET 10), EF Core and SQLite.
   - **Run it locally:** PowerShell commands
   - **Project structure:** `frontend/`, `docs/`, and `backend/` (planned)
   - **How it is built:**
     - design first in Figma (`docs/design.md`)
     - each unit planned and approved before code (`docs/units/`)
     - AI-generated code, reviewed by the owner
     - one commit per unit
   - **Accessibility:** WCAG 2.2 AA is the goal. The automated checks come in U10.
   - **Roadmap:** the iteration 1 units, then later screens and the .NET backend
   - **Author:** Ioana Andreea Biriș, with a link to https://github.com/Ioannna
   - **Copyright:** the owner's text, exactly as given.

   The README claims nothing that isn't built yet. It doesn't link to `CLAUDE.md` or `docs/intent.md`, which are not in the repository.
5. **Units index** ([`README.md`](README.md)): U01's Commit column set to `85909a5`, U02's row linked to this plan, and U02's status kept current.

**Out:**

- A `404.html` fallback for deep links. There is only one route, `''`. It comes with the first second route.
- Playwright, axe-core and Lighthouse checks (U10).
- A custom domain, and anything for the backend.
- Branch protection rules. The owner sets them up on GitHub after the merge.

## Approach and decisions

**Two jobs, not one.** `build` only needs to read the code, and `deploy` needs the write permission for Pages. Splitting them keeps the write permission out of the job that runs npm packages. It also matches GitHub's own Pages template, so the logs read the way GitHub's documentation describes.

**Order: lint, test, build.** The cheapest check runs first and fails fastest. Each step is a separate entry in the log, so a red run shows which check failed. Any failing step stops the run, and nothing is deployed.

**Node from `.nvmrc`.** `actions/setup-node` reads `node-version-file`, so CI and a local `nvm use` follow the same single source. Changing Node is a one-line change in one file.

**Base href in `angular.json`, not on the command line.** `--base-href` in the workflow would make the CI build differ from a local `ng build`. In `angular.json`, both produce the same `index.html`. Later units must reference assets with relative paths, which work under any base href.

**Actions pinned to a major version** (for example `actions/checkout@v5`). These are only GitHub's own actions, at the latest major checked on GitHub at implementation time. That gives fixes without surprises. The exact versions are recorded in "Changes from the approved plan".

**Working on a branch, landing as one commit.** Testing a workflow means pushing it. The plan is:
1. Work on the branch `u02-deploy`, and push it.
2. The owner opens the pull request to `main`. The `pull_request` trigger runs the checks on it, without deploying.
3. The `--ignore-scripts` experiment and a deliberately failing test are pushed to that branch. Each push re-runs the checks on the pull request.
4. The experiment commits are reverted before the merge.
5. The owner squash-merges the pull request on GitHub as one commit, `ci: deploy frontend to GitHub Pages (U02)`. That push to `main` runs the first deploy.

This keeps "one commit per unit" on `main`.

**Comparison with MERN:**

| Here | MERN equivalent |
|---|---|
| GitHub Actions workflow | The same, used for a Vite app |
| `npm ci` | The same: a clean install from `package-lock.json` |
| `baseHref` in `angular.json` | `base` in `vite.config.js` |
| `actions/deploy-pages` | Netlify or Vercel auto-deploy from `main` |
| `node-version-file: .nvmrc` | The same |

## Commands (PowerShell, from the repository root)

```powershell
git switch -c u02-deploy
cd frontend
npx ng build
```

After the build, `dist/inteleg/browser/index.html` contains `<base href="/inteleg/">`.

The allowScripts experiment, locally and in CI:

```powershell
npm ci --ignore-scripts
npx ng lint
npx ng test --watch=false
npx ng build
npm install-scripts ls
```

After that, either `npm install-scripts deny <pkg>` or `npm install-scripts approve <pkg>`, whichever the data supports. Every git step is run on its own.

## Files

**Created:**

- `.github/workflows/deploy.yml`
- `docs/units/02-deploy.md`: this file

**Changed:**

- `frontend/angular.json`: `baseHref` in the `production` configuration
- `frontend/package.json`: the `allowScripts` decision, if npm stores it there
- `README.md`: completed
- `docs/units/README.md`: U01's commit, U02's link and status

## Acceptance criteria

- On the pull request, `build` is green and `deploy` is skipped.
- After the squash-merge, the push to `main` runs the workflow, and both jobs are green.
- The `build` log shows:
  - Node 26.x, read from `.nvmrc`
  - `npm ci`, lint, test and build in that order
  - no warnings from lint, test or build
  - no unexplained `npm ci` warning (the allowScripts decision is applied and recorded).
- On the pull request, a deliberately failing test makes `build` fail. This is shown with a run link, and the commit is reverted before the merge.
- `https://ioannna.github.io/inteleg/`:
  - returns 200
  - its page source has `<base href="/inteleg/">`, `<html lang="ro">`, the title "înțeleg" and the meta description
  - the JS and CSS files load with 200, with no 404 except the accepted `/favicon.ico`
  - every request goes to `ioannna.github.io` only.
- Locally, `npx ng build` has no warnings and produces `<base href="/inteleg/">`. `npx ng serve` still works at `http://localhost:4200/`.
- `npx ng test --watch=false` and `npx ng lint` pass locally.
- The README renders on GitHub, the badge shows the latest run's status, and every link works.
- The units index shows U01 with `85909a5`.

## Tests

There is no new application code, so there are no new specs. The workflow is tested by running it:

| Run | What it shows |
|---|---|
| Pull request | `build` green, `deploy` skipped |
| Failing test (pull request only) | `build` fails |
| `--ignore-scripts` (pull request only) | Whether the four install scripts are needed |
| Squash-merge to `main` | All steps green, and the site updates |

## What you set up on GitHub

You need to do these yourself. I don't have access to the repository settings.

1. **Settings → Pages → Build and deployment → Source: "GitHub Actions".** Without this, `deploy` fails.
2. **Settings → Actions → General:**
   - "Allow all actions", or at least "Allow actions created by GitHub"
   - Workflow permissions can stay "Read repository contents", because the workflow asks for what it needs.
3. **Settings → Environments → `github-pages`.** GitHub creates it on the first deploy. Check that its deployment branch rule allows only `main`. Pull request runs don't deploy anyway.
4. **Repository visibility.** On a free account, GitHub Pages needs a **public** repository. The owner confirmed that it is public.
5. **The pull request.** The owner opens it from `u02-deploy` to `main`, and squash-merges it.
6. **After the merge, out of scope for this unit:** a branch protection rule on `main` that requires the `build` check.

## How to review (PowerShell)

```powershell
git switch u02-deploy
cd frontend
npm ci
npx ng build
Select-String -Path dist\inteleg\browser\index.html -Pattern 'base href'
npx ng test --watch=false
npx ng lint
```

Then open the Actions tab on GitHub for the run results, and open the Pages URL.

## Definition of done

- [x] Build, lint and tests pass with no errors or warnings, locally and in CI.
- [ ] All acceptance criteria are met. Everything that can be checked before the merge is met. The post-deploy checks below are pending.
- [x] UI checks at 320, 360 and 414: not applicable, because there is no UI yet.
- [x] This file records what changed from the approved plan.
- [ ] The code has been reviewed by the owner.

## Pending, verified after the merge

These checks can only run after the squash-merge to `main`. Their results are recorded in the U03 commit, together with U02's Commit column in the units index.

1. **First deploy:** the push to `main` runs the workflow, and both `build` and `deploy` are green.
2. **Live URL:** `https://ioannna.github.io/inteleg/`:
   - returns 200
   - its page source has `<base href="/inteleg/">`, `<html lang="ro">`, the title "înțeleg" and the meta description
   - the JS and CSS files load with 200, with no 404 except the accepted `/favicon.ico`
   - every request goes to `ioannna.github.io` only.
3. **`github-pages` environment rule:** in Settings → Environments, the deployment branch rule allows only `main`.

## Changes from the approved plan

Recorded before the merge:

**Action versions.** These are the latest major tags in each repository, read with `git ls-remote --tags` on 2026-12-03. Each `action.yml` was checked to confirm that the inputs used still exist.

| Action | Version | Inputs used |
|---|---|---|
| `actions/checkout` | `v7` | none |
| `actions/setup-node` | `v7` | `node-version-file`, `cache`, `cache-dependency-path` |
| `actions/upload-pages-artifact` | `v5` | `path` |
| `actions/deploy-pages` | `v5` | none (`page_url` output used for the environment URL) |

**Workflow details not spelled out in the plan.**

- **`deploy` condition:** `github.event_name != 'pull_request' && github.ref == 'refs/heads/main'`. The `ref` check stops a manual `workflow_dispatch` on another branch from deploying.
- **Concurrency group:** `pages-${{ github.ref }}`, so a pull request run never waits behind a deployment on `main`. Within one ref, a started run is not cancelled, as planned.

**README changes at the owner's request.**

- **Title:** "înțeleg", with diacritics. "inteleg" stays only where it is a technical name: the repository, URLs, the package and Angular project name, `dist/inteleg` and the base href.
- **About:** reworded by the owner to "A mobile-first app that helps Romanian 8th-grade students prepare for the Evaluarea Națională math exam." "No accounts, no tracking" from the approved outline is removed for now (deferred).
- **Design preview:**
  - a new Figma export of the header and hero only, at 720 × 1208 (2×). It replaces the old 720 × 1600 full-page export at the same path, `docs/images/home-mobile.png`.
  - shown with `<img … width="320">` instead of a Markdown image
  - new caption: "Home page header and hero, designed in Figma for a 360 px wide phone screen."

**allowScripts: local data (Windows, npm 11.20.0).**

- `npm ci --ignore-scripts`, then `ng lint`, `ng test --watch=false` and `ng build`: all pass. The bundle is byte-identical (`main-MXF3NSRR.js`).
- `ng serve` also works with scripts skipped: it serves at `/` and rebuilds when a file changes. `@parcel/watcher` handles file watching, so this matters for local development.
- With a normal `npm ci`, npm names the actual scripts:
  - `@parcel/watcher`: `node scripts/build-from-source.js`
  - `esbuild`: `node install.js`
  - `lmdb` and `msgpackr-extract`: `node-gyp-build-optional-packages`

  The earlier `npm install` showed the generic `node-gyp rebuild` for three of them.

**Reading CI data.**

- GitHub's job-log API returns 403 without signing in, even for a public repository, and the GitHub CLI isn't installed.
- The step results and the annotations are public. With the owner's approval, the temporary experiment printed its data as `::notice::` annotations.
- It printed only:
  - the Node and npm versions
  - the `npm ci` warning lines
  - `npm install-scripts ls`
  - the bundle file names
  - the PASS/FAIL lines.

  It printed no environment variables or tokens.

**Pull request runs (PR #1).**

| Run | Commit | Result |
|---|---|---|
| [47151425717](https://github.com/Ioannna/inteleg/actions/runs/47151425717) | `49fadb6` U02 | `build` green: install, lint, test, build. Upload and `deploy` skipped. |
| [47154506343](https://github.com/Ioannna/inteleg/actions/runs/47154506343) | `f189017` failing test (temporary) | Test failed ("expected true to be false"). Build, upload and `deploy` skipped. |
| [47154753535](https://github.com/Ioannna/inteleg/actions/runs/47154753535) | `df19f2f` revert of the failing test | Green |
| [47155632276](https://github.com/Ioannna/inteleg/actions/runs/47155632276) | `8c9a99c` install-scripts experiment (temporary) | Green, with the data below |
| [47156116570](https://github.com/Ioannna/inteleg/actions/runs/47156116570) | `b823f8f` revert of the experiment | Green. The branch content equals `49fadb6` again. |
| [47161454776](https://github.com/Ioannna/inteleg/actions/runs/47161454776) | `9b108bd` deny unneeded install scripts | `build` green: install, lint, test, build. Upload and `deploy` skipped. |
| [47163715043](https://github.com/Ioannna/inteleg/actions/runs/47163715043) | `4b23f5b` mark U02 done, post-deploy checks pending | `build` green. Upload and `deploy` skipped. |
| [47315111697](https://github.com/Ioannna/inteleg/actions/runs/47315111697) | `37ec9f4` reword README About section | `build` green. Upload and `deploy` skipped. |
| [47315779606](https://github.com/Ioannna/inteleg/actions/runs/47315779606) | `44976b8` README design preview at 320 px | `build` green. Upload and `deploy` skipped. |
| [47317821612](https://github.com/Ioannna/inteleg/actions/runs/47317821612) | `f53c73b` README design preview: header and hero | `build` green. Upload and `deploy` skipped. |

**allowScripts: CI data (ubuntu-latest).**

- **Versions:** Node v26.13.1 and npm 11.20.0, the same as local.
- **Normal `npm ci`:** the same warning as local, for the same four packages and the same scripts.
- **`npm ci --ignore-scripts`:**
  - no warnings
  - `ng lint`, `ng test --watch=false` and `ng build`: PASS
  - bundle `main-MXF3NSRR.js` and `styles-5INURTSO.css`, the same file names as the normal install. With output hashing, that means identical content.

**allowScripts decision: deny all four.**

```powershell
npm install-scripts deny @parcel/watcher esbuild lmdb msgpackr-extract
```

- **What it writes:** `frontend/package.json` gets `"allowScripts"`, with `false` for each package.
- **Why:**
  - Nothing in lint, test, build or `ng serve` needs these scripts, on Windows or on Linux.
  - npm 11.20.0 still runs unreviewed scripts with a warning. Its docs say a future release will block them by default. Denying now makes the project behave the same either way, and it removes the warning.
  - npm's docs disagree on whether `false` entries are already skipped in 11.20.0. The `npm ci` docs say they are, and the `deny-scripts` docs say only the reporting changes. Both cases are covered: either nothing changes, or the result is the `--ignore-scripts` case proven above.
- **Local check after the change:**
  - `npm ci` prints no `install-scripts` warning.
  - `npm install-scripts ls` reports "No packages with unreviewed install scripts".
  - Lint, tests and build pass, and the bundle is identical.
- **In CI:** npm is the same 11.20.0 there, so the warning is expected to be gone too. This can't be read without signing in. The owner can check the Install step of the final run.
- **npm quirk:** `npm install-scripts deny … --dry-run` wrote to `package.json` anyway, so the real `deny` that followed reported "Nothing to deny". The result is the intended one.
