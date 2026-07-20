# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Nightfolio: a Next.js 16 (App Router) single-page personal portfolio/CV template. All content lives on one route (`src/app/page.tsx`), composed of stacked `<section>` components (Home, About, Portfolio, Services, Contact, Footer). It's a themeforest template product, so it's built around swappable "variants" for each section rather than a single fixed layout.

## Commands

```bash
npm run dev      # start dev server (turbopack) at http://localhost:3000
npm run build    # production build
npm run start    # run the production build
npm run lint     # next lint (eslint-config-next, flat config in eslint.config.mjs)
```

There is no test suite/framework configured in this repo.

## Architecture

### Config-driven section variants

Each major section has multiple pre-built visual variants, and the active one is chosen centrally rather than per-usage:

- `src/data/config.ts` exports plain constants (`home_option`, `client_option`, `projects_option`, `services_option`, `contact_option`, `footer_option`) plus theme toggles (`dark_theme`, `custom_cursor`, `smooth_scrolling`, `smooth_scrolling_duration`).
- `src/shared/types.ts` defines the allowed string-union values for each option (e.g. `ProjectOption = "cards" | "3-cards" | "list" | "cinematic" | ...`).
- Section components in `src/components/sections/*` (e.g. `Portfolio.tsx`, `Home.tsx`) read the relevant `*_option` constant and conditionally render one of several variant components from `src/components/common/<section>/variants/*`.

When asked to "change the home layout" or similar, the fix is almost always a one-line edit to `src/data/config.ts`, not a structural change. When adding a new variant, follow the existing pattern: add the option string to the union type in `shared/types.ts` and the options array, create the variant component under `.../variants/`, and add a branch in the section component's conditional render.

### Content/data separation

All copy and structured content (bio, skills, projects, services, contact info) lives in `src/data/*.ts` (`about.ts`, `home.ts`, `projects.ts`, `services.ts`, `contact.ts`), separate from the components that render it. Editing site content means editing these files, not JSX.

### Global providers (`src/app/layout.tsx`)

Root layout wraps the tree in several context providers, in this nesting order: `CursorContextProvider` → `ProjectContextProvider` → `ServiceContextProvider` → (`Nav`, then) `GlobalGsapProvider` → `SmoothScrollingProvider` → children, plus a persistent `ProjectLightbox` overlay.

- `CursorContext` — custom cursor state (toggled by `custom_cursor` in config).
- `ProjectContext` / `ServiceContext` — control which project/service is open in a modal/lightbox (`ProjectLightbox.tsx`) and drive the contact form's prefilled message (see `useContactForm`).
- `GlobalGsapProvider` — registers GSAP `ScrollTrigger` once globally and wires scroll-linked animations by CSS class hook (`.fill-text`, `.arrow`, `.separator`, `.zoom-out-image`) rather than per-component refs. Adding a scroll-reveal animation to a new element is usually done by giving it one of these existing class names.
- `SmoothScrollingProvider` — initializes a singleton Lenis smooth-scroll instance (module-level `lenisInstance`, accessed via `getLenis()`), gated by `smooth_scrolling` in config.

### Contact form flow

`src/hooks/useContactForm.ts` (react-hook-form + zod) calls the server action `sendEmail` in `src/_actions/index.ts` (`"use server"`), which sends mail via `nodemailer` using SMTP env vars: `HOST`, `PORT`, `SECURE`, `SERVICE`, `APP_EMAIL`, `APP_PASSWORD`. The form's message field is auto-populated from the currently selected service via `ServiceContext`.

### Styling

Tailwind CSS v4 (`@import "tailwindcss"` in `src/app/globals.css`, no separate `tailwind.config`), with theme values as CSS custom properties (`--bg-primary`, `--text-primary`, etc.) under `:root` and `.dark`, toggled by adding the `dark` class to `<html>` based on `dark_theme`. Two font variables (`--font-primary` = Saira Condensed, `--font-secondary` = Poppins) are set on `<body>` via `next/font`. Reusable animation/utility classes (`.fill-text`, `.animate-scroll-x`, `.rad`, etc.) are defined once in `globals.css` and reused across components — prefer using an existing utility/animation class over writing new component-scoped CSS.

Path alias: `@/*` → `./src/*` (see `tsconfig.json`).
