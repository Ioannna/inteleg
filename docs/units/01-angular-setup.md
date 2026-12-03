# U01: Angular setup

**Status:** Done
**Iteration:** 1, Home page ([index](README.md))
**Depends on:** nothing

## Goal

An empty, strict Angular 22 app in `frontend/`. It builds, lints and tests cleanly and shows an empty Home page. Every later unit builds on it.

## Stories

None directly. This unit is the foundation for US-1 to US-6.

## Scope

**In:**

1. Generate the app with the Angular CLI in `frontend/`:
   - standalone components, strict TypeScript
   - plain CSS, routing, no server-side rendering
   - npm as the package manager.
2. Keep the CLI defaults for everything the plan doesn't name: file names without type suffixes (`home.ts`, class `Home`), the unit-test runner and the change-detection setup. Record which defaults Angular 22 uses in "Changes from the approved plan".
3. Remove the CLI placeholder content:
   - the welcome template in `app.html`
   - the Angular favicon and its `<link>`
   - the generated `frontend/README.md`. The root README comes in U02.
   - `frontend/.vscode/`. VS Code reads only the `.vscode/` folder at the workspace root, so this one would be unused.
4. Page metadata in `src/index.html` ([`design.md` 6.6](../design.md#66-page-metadata)):
   - `<html lang="ro">`
   - `<title>înțeleg</title>`
   - `<meta name="description" content="Pregătește-te pentru Evaluarea Națională la Matematică, pas cu pas.">`

   The favicon comes in U05, together with the Logo/Mark asset.
5. An empty Home page:
   - `src/app/home/home.ts`, `home.html`, `home.css`, `home.spec.ts`, generated with `ng generate component home`
   - shown on the empty path `''` in `app.routes.ts`
   - the root template (`app.html`) contains only `<router-outlet />`.
6. Linting with angular-eslint (`ng add angular-eslint`):
   - the recommended TypeScript and template rule sets
   - the template accessibility rule set
   - `@typescript-eslint/no-explicit-any` set to error.
7. Node version pinned to 26: `frontend/.nvmrc`, and `engines.node` in `frontend/package.json`. CI in U02 reads `.nvmrc`.
8. `.gitattributes` at the repository root, containing `* text=auto eol=lf`. Then `git add --renormalize .` brings the files already committed into line with it.

**Out:**

- Tokens, fonts, assets and components (U03 to U09).
- CI and deployment (U02).
- Any visible content on Home.

## Approach and decisions

**Folder structure.** Code is grouped by feature, as the Angular style guide recommends, not by type: there are no `components/` or `services/` folders. Home lives in `src/app/home/`. Components shared across screens will live in `src/app/shared/` when U05 creates the first one.

**Routing.** Home is registered directly on the `''` route, not lazy-loaded. With a single page, lazy loading adds nothing. Later screens can be lazy-loaded when they exist.

**Linting.** `ng lint` checks the "no `any`" and "no unused imports" rules from `CLAUDE.md` automatically, instead of relying on review alone.

**Line endings.** `.gitattributes` makes Git store and check out text files with LF on every machine, so Windows and the Linux CI runner see identical files.

**Comparison with MERN:**

| Angular | MERN equivalent |
|---|---|
| `ng new` | `npm create vite@latest` |
| `angular.json` | `vite.config.js` |
| `app.routes.ts` | React Router's route list |
| A standalone component | A React function component that imports what it uses |
| `ng lint` (angular-eslint) | ESLint with `eslint-plugin-react` and `jsx-a11y` |

## Commands (PowerShell, from the repository root)

```powershell
npx @angular/cli@22 new inteleg --directory frontend --style css --routing --ssr false --skip-git --package-manager npm --interactive false
cd frontend
npx ng generate component home
npx ng add angular-eslint
```

If an Angular 22 CLI flag differs from these, the exact command used is recorded in "Changes from the approved plan".

## Files

**Created:**

- `.gitattributes`
- `frontend/`: the CLI scaffold (`angular.json`, `package.json`, `package-lock.json`, the `tsconfig` files, `.editorconfig`, `.gitignore`, `src/`, `public/`)
- `frontend/.nvmrc`
- `frontend/eslint.config.js`, added by `ng add angular-eslint`
- `frontend/src/app/home/home.ts`, `home.html`, `home.css`, `home.spec.ts`

**Changed after generation:**

- `frontend/src/index.html`: metadata
- `frontend/src/app/app.html`: only `<router-outlet />`
- `frontend/src/app/app.routes.ts`: the Home route
- `frontend/src/app/app.spec.ts`: tests adapted to the new root template
- `frontend/package.json`: `engines`
- `frontend/eslint.config.js`: the accessibility rule set and `no-explicit-any`

**Deleted after generation:**

- `frontend/README.md`
- `frontend/.vscode/`
- `frontend/public/favicon.ico`

**Docs:**

- this file, updated at the end
- [`README.md`](README.md): unit status.

## Acceptance criteria

- `npx ng version` shows Angular 22 and Node 26.
- `npx ng build` finishes with no errors and no warnings.
- `npx ng test --watch=false` passes.
- `npx ng lint` reports no problems.
- `npx ng serve`, opened at `http://localhost:4200/`:
  - shows an empty page with no Angular placeholder content
  - the tab title is "înțeleg"
  - `<html lang="ro">` and the meta description are present.
- `git ls-files --eol` shows `i/lf` for every text file.
- No file under `frontend/` contains `any` as a type.

Known and accepted until U05: the browser's automatic request for `/favicon.ico` returns 404.

## Tests

| Spec | What it checks |
|---|---|
| `app.spec.ts` | The root component renders a `<router-outlet>`. |
| `home.spec.ts` | Home is created. |
| `app.spec.ts` (routing) | Navigating to `''` with `RouterTestingHarness` renders Home. |

There is no business logic in this unit, so these specs only check the wiring.

## How to review (PowerShell)

```powershell
cd frontend
npm ci
npx ng build
npx ng test --watch=false
npx ng lint
npx ng serve
```

## Definition of done

- [x] Build, lint and tests pass with no errors or warnings.
- [x] All acceptance criteria are met.
- [x] UI checks at 320, 360 and 414: not applicable, because there is no UI yet.
- [x] This file records what changed from the approved plan.
- [x] The code has been reviewed by the owner.

## Changes from the approved plan

**Versions.** Node 26.13.1 and npm 11.20.0. `npx @angular/cli@22` resolved to CLI 22.3.0, and the app runs Angular 22.3.2, TypeScript 6.0.3 and angular-eslint 22.8.0, with `typescript-eslint` 8.74.0 (see the audit below). Risk 1 is closed: the CLI's `engines.node` is `^22.22.3 || ^24.15.0 || >=26.0.0`, and the default unit-test runner is Vitest.

**Commands.** `ng new` and `ng generate component home` ran exactly as planned. `ng add angular-eslint` needs a yes/no confirmation, and it fails with "No terminal detected" in a non-interactive shell, so the command used was:

```powershell
npx ng add angular-eslint --skip-confirmation
```

The result is the same as answering "yes".

**Angular 22 CLI defaults (scope item 2).**

- File names: the 2025 style guide (`--file-name-style-guide 2025`), with `home.ts` and class `Home`.
- Unit-test runner: Vitest 5, with jsdom (`@angular/build:unit-test`).
- Change detection: zoneless. There is no `zone.js` dependency and no `provideZoneChangeDetection`. `OnPush` is the default strategy in Angular 22, so generated components don't set `changeDetection`.
- Strictness: `tsconfig.json` sets neither `"strict": true` nor `strictTemplates`, because both default to `true` in TypeScript 6 and Angular 22. This was checked in the TypeScript API and in the Angular compiler options.
- Standalone components are the default (`--standalone` defaults to `true`).

**Files not in the plan.**

- `frontend/.prettierrc` and the `prettier` devDependency: the CLI generates them by default. They are kept as a CLI default (owner's decision). No format script was added.
- `frontend/src/app/app.ts`: the unused `title` signal and the `signal` import were removed. Only the deleted welcome template used them.
- `frontend/src/app/home/home.html`: the generated `<p>home works!</p>` was removed, so Home has no visible content. The file is now empty.
- `frontend/package.json`: `ng add` also added a `"lint": "ng lint"` script and the dependencies `eslint`, `@eslint/js`, `typescript-eslint` and `angular-eslint`.
- `frontend/angular.json`:
  - `ng add` added the `lint` target and `"schematicCollections": ["angular-eslint"]` under `cli`. The second makes `ng generate` use angular-eslint's schematics, which wrap Angular's own.
  - `"analytics": false` under `cli`, written by the CLI when the owner answered "No" to its usage-analytics prompt during a local `ng build`. It is kept, so anyone who clones the repository isn't asked, and the CLI sends no usage data from this workspace.

**Dependency audit and typescript-eslint upgrade.** After `npm ci`, `npm audit` reported 7 moderate vulnerabilities, and `npm audit --omit=dev` reported none.

- **Cause:** one package, `minimatch` 10.2.6. It has two advisories: GHSA-g3hv-75wg-m249 (denial of service through crafted glob patterns) and GHSA-c859-jr93-m5j4 (`minimatch.escape()` output doesn't match the literal input).
- **Where it came from:** `typescript-eslint` 8.72.2, which `ng add` pinned exactly, pulled it in through `@typescript-eslint/typescript-estree`. The other 6 reports were the `typescript-eslint` packages that depend on it.
- **Reach:** devDependencies only, used only by `ng lint`. Nothing reaches the production bundle.
- **Fix:** `typescript-eslint` raised to exactly 8.74.0 with a normal install, not `npm audit fix`:

  ```powershell
  npm install --save-dev --save-exact typescript-eslint@8.74.0
  ```

  This is a minor version inside the same major. angular-eslint 22.8.0 accepts `typescript-eslint` `^8.0.0` and already used 8.74.0 internally, so the duplicate copy is gone. Every package now resolves to `minimatch` 11.0.10.
- **Result:** `npm audit` and `npm audit --omit=dev` both report 0 vulnerabilities. Build, tests and lint pass again, and the production bundle is byte-identical (`main-MXF3NSRR.js`, before and after).

**Linting.** The generated `eslint.config.js` already includes `angular.configs.templateAccessibility`, so only `@typescript-eslint/no-explicit-any` was added. `tseslint.configs.recommended` already sets that rule to `error`. It is still listed explicitly, so the `CLAUDE.md` rule is visible in the config.

**Other findings.**

- `frontend/public/` is empty after the favicon is deleted, so Git doesn't track it. The build was checked with the folder removed and passes with no warnings. U05 adds files to it again.
- `git add --renormalize .` changed nothing, because every committed file was already stored as LF.
- Empty files (`app.css`, `home.css`, `home.html`) show `i/none` in `git ls-files --eol`, because they have no line endings to report.
- Working copies created on Windows (for example `tsconfig.json`) still have CRLF locally. Git stores them as LF, as `.gitattributes` requires.
- `npm ci` warns that 4 packages (`@parcel/watcher`, `esbuild`, `lmdb`, `msgpackr-extract`) have install scripts not covered by `allowScripts`. Build, test and lint pass with the current install. The decision is deferred to U02, where CI runs `npm ci`.
- The IDE flags `angular.processInlineTemplates` in the generated `eslint.config.js` as deprecated. This is a hint, not a lint or build warning. It is left as generated.

**Acceptance results (2026-12-03).**

| Check | Result |
|---|---|
| `npx ng version` | Angular CLI 22.3.0, Angular 22.3.2, Node.js 26.13.1 |
| `npx ng build` | Succeeded, no warnings (initial bundle 191.68 kB) |
| `npx ng test --watch=false` | 2 files, 3 tests passed |
| `npx ng lint` | All files pass linting |
| `npm audit` / `npm audit --omit=dev` | 0 vulnerabilities / 0 vulnerabilities (after the `typescript-eslint` upgrade) |
| `npx ng serve`, page source | `<html lang="ro">`, title "înțeleg", meta description present, no favicon `<link>` |
| `npx ng serve`, rendered DOM (headless Edge) | `<router-outlet>` followed by an empty `<app-home>`, with no placeholder content |
| `/favicon.ico` | 404 (accepted until U05) |
| `git ls-files --eol` | `i/lf` for every text file. The PNG is `-text`, and empty files are `none`. New files were checked in a temporary index, so nothing was staged. |
| `any` as a type under `frontend/` | None found (searched excluding `node_modules`, `dist` and `.angular`) |
