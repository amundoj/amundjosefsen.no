# Agent instructions — amundjosefsen.no

## Purpose and scope

This is Amund Josefsen's personal portfolio and learning project. It should establish a credible digital presence now and grow with his journey into IT operations, infrastructure and cybersecurity. Amund intends to apply for vocational higher education in IT operations and cybersecurity in Fredrikstad; do not represent that intention as admission or completed education.

Read [DESIGN.md](DESIGN.md), [ROADMAP.md](ROADMAP.md) and [README.md](README.md) before changing the application. Follow the owner's explicit instructions over proposed roadmap choices. These instructions apply to all coding agents, regardless of tool.

## Work safely and teach as you go

- Inspect the existing files, dependencies, git status and applicable instructions before editing. Base each task on the actual repository, not an assumed scaffold.
- Work on a focused branch. Preserve unrelated changes; do not rewrite history, force-push, merge into main, change production settings or deploy without the owner's explicit request.
- Prefer small, reviewable commits. Explain what changed, why, how it works, and how the owner can reproduce or modify it. State what was and was not tested.
- Keep documentation in sync when the implementation or a design decision changes. Do not mark roadmap items complete without evidence.
- Do not introduce packages, major upgrades, a backend, analytics, authentication or extra services just because they are fashionable. Explain their cost and purpose first.

## Architecture and code quality

- Keep Next.js App Router under `src/app`, TypeScript in strict mode, Tailwind CSS and npm. Reuse the existing project; do not replace it with another framework.
- Prefer server components by default; use client components only for actual browser state or interaction. Keep reusable components focused and avoid premature abstraction.
- Build the new design with semantic HTML, shared semantic color tokens and responsive Tailwind utilities. Check the installed Tailwind major version before changing CSS/configuration; the current repository includes Tailwind 4 and legacy-style configuration.
- Target Geist Sans and Geist Mono through Next.js font loading. The current layout uses Inter; the switch is future work.
- Proposed: `next-intl` for locale routing/messages and `next-themes` for theme persistence. Neither is currently declared; verify compatibility, justify installation and update the committed lockfile in the same implementation PR if accepted.
- Keep secrets and credentials out of source, logs and browser bundles. Never expose lab credentials, sensitive logs, network addresses or personal contact information without approval.
- Prefer curated local project data over fragile client-side API requests. If GitHub fetching is retained, handle loading, empty, failed and rate-limited responses safely; validate the response before rendering.
- Keep interactions accessible, respect reduced motion, and use native controls before custom ones. See DESIGN.md.

## Content and languages

- Norwegian Bokmål is the proposed default, with complete English equivalents. Target locale-prefixed routes; language switching should keep visitors on the equivalent page.
- Centralize copy/translations; label the document with its actual language (`nb` or `en`). Keep navigation, buttons, metadata, error/empty states and accessibility labels translated.
- Never fabricate qualifications, employers, admissions, certificates, completed projects, proficiency ratings or endorsements. Do not promote existing biographical copy to confirmed fact without the owner's review.
- Describe interests as interests, planned work as planned and completed work only when supported by actual evidence. The website repository itself is a valid first project; distinguish code that exists from planned improvements.
- Publish only real contact links confirmed by the owner. Hide nonfunctional links and empty sections rather than using placeholder content. Do not assume an email address from the domain.

## Validation and delivery

For application changes, use the existing npm scripts and the appropriate Node version:
1. Install from the tracked lockfile with `npm ci` when available; check for lockfile drift rather than silently regenerating it.
2. Run `npm run lint`, `npx tsc --noEmit` and `npm run build`.
3. Run `npm run dev` for manual testing. Check mobile and desktop, keyboard navigation, Norwegian/English, light/dark/system themes, working links, metadata and reduced motion as relevant.
4. Report failures and any checks not run. Do not claim that a build, preview or deployment succeeded unless verified.

For documentation-only changes, review Markdown, relative links, factual accuracy and the changed-file list; an application build is not required.

Use a pull request for review. Include scope, test results, screenshots for visual changes where possible, and any unresolved decisions. Never merge automatically.
