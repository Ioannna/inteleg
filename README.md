# înțeleg

[![Deploy](https://github.com/Ioannna/inteleg/actions/workflows/deploy.yml/badge.svg)](https://github.com/Ioannna/inteleg/actions/workflows/deploy.yml)

**Live demo:** https://ioannna.github.io/inteleg/ (work in progress: the Home page is being built)

E-learning app for math exam prep, built with Angular and ASP.NET Core using an AI-assisted workflow. Currently in development.

## Design preview

Home page header and hero, designed in Figma for a 360 px wide phone screen.

<img src="docs/images/home-mobile.png" alt="Home page design: header and hero" width="320">

## About

A mobile-first app that helps Romanian 8th-grade students prepare for the Evaluarea Națională math exam.

## Tech stack

- **Frontend:** Angular 22, TypeScript, Node 26
- **Testing and linting:** Vitest, angular-eslint
- **CI and hosting:** GitHub Actions, GitHub Pages
- **Planned:** ASP.NET Core (.NET 10), EF Core, SQLite

## Run it locally

You need Node 26 (see `frontend/.nvmrc`). In PowerShell, from the repository root:

```powershell
cd frontend
npm ci
npx ng serve
```

Then open http://localhost:4200/.

Other commands, from `frontend/`:

```powershell
npx ng test --watch=false
npx ng lint
npx ng build
```

## Project structure

- `frontend/`: the Angular app
- `docs/`: the design specification and the unit plans
- `backend/`: the .NET API (planned)

## How it is built

- **Design first.** The UI is designed in Figma and specified in [`docs/design.md`](docs/design.md).
- **Planned in units.** Each unit is planned and approved before any code is written. The plans are in [`docs/units/`](docs/units/README.md).
- **AI-assisted.** The code is AI-generated and reviewed by me.
- **One commit per unit.**

## Accessibility

The goal is WCAG 2.2 AA. Automated accessibility checks come in unit U10.

## Roadmap

**Iteration 1: Home page** (current status in [`docs/units/`](docs/units/README.md))

1. Angular setup
2. Deploy
3. Design tokens
4. Typography and font
5. Logo and icon
6. Button
7. Badge
8. Header
9. Hero
10. Home verification

**Later:** the other screens and the .NET backend.

## Author

Ioana Andreea Biriș, [GitHub](https://github.com/Ioannna)

## Copyright

Copyright © 2026 Ioana Andreea Biriș.
All rights reserved.

This repository is public for portfolio
and review purposes only. No license is
granted: the source code, design and
content may not be copied, modified,
distributed or reused, in whole or in
part, without written permission from
the author.
