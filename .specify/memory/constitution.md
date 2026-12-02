# CrowdSense Web Flasher Constitution

This is the CrowdSense first-party fork of the Meshtastic Web Flasher (Nuxt 3 / Vue 3, GPL-3.0-only). It is a thin constitution: the repo has no repo-specific agent rules (`AGENTS.md` holds only the shared standard block). These rules come from `.github/copilot-instructions.md`, `MODIFICATIONS.md`, the PR template and the protected-files workflows.

## Core Principles

### I. Rebrand only; keep Meshtastic product references
Local changes are limited to the visual rebrand: palette, wordmark, logo, favicon and page metadata. Do not change flashing logic, device protocols or firmware handling beyond what an upstream sync brings. Product references to Meshtastic stay intact: firmware names and versions, `meshtastic.org` links, the Meshtastic mobile app, the "Meshtastic UI" bundled-firmware feature and default node names. The licence is GPL-3.0-only, and `MODIFICATIONS.md` MUST stay accurate.

_Source: MODIFICATIONS.md; .github/copilot-instructions.md "Design Standards"_

### II. CrowdSense P3 brand and accessibility
UI follows the CrowdSense P3 brand. The accent is Pulse Blue (`#58A6FF`). The Tailwind key stays `meshtastic-*` but the values are authoritative. Use theme tokens and CSS variables, not raw hex. All text and background pairings MUST meet WCAG AA contrast (4.5:1 for normal text, 3:1 for large text and UI), and on light backgrounds accent text uses `meshtastic-600` or darker. Touch targets are at least 44x44px, and interactive elements keep keyboard focus and visible focus rings.

_Source: .github/copilot-instructions.md "Design Standards", "Accessibility (WCAG AA)"_

### III. Vue, i18n and store conventions
Use Nuxt 3 with `<script setup lang="ts">`, Pinia stores and Tailwind utilities. Reuse the existing stores and do not duplicate fetch logic in components. All user-visible text goes through `useI18n` (`$t('key')`), with new keys added at least to `en.json`. Keep diffs minimal and avoid reformat-only changes. Files stay ASCII-only unless a locale file already uses Unicode.

_Source: .github/copilot-instructions.md "General", "Vue patterns", "Internationalization", "Commits"_

### IV. Protected files are not edited by PR
`public/data/hardware-list.json`, `types/resources.ts` and `i18n/locales/**` are protected. Changes to them by outside contributors are rejected by CI, locale files are managed through Crowdin, and CODEOWNERS routes them to the upstream admins. New hardware models follow the Hardware Model Acceptance Policy in the PR template.

_Source: .github/workflows/check-protected-files.yml; .github/workflows/protect-files.yml; .github/CODEOWNERS; .github/pull_request_template.md_

### V. Test and handle failure paths
Keep code lint-clean (`pnpm lint`) and cover changes with Vitest (`pnpm test:run`). Handle failure paths such as API fetch errors and a missing device selection with the existing toast patterns.

_Source: .github/copilot-instructions.md "Testing & quality"; package.json scripts_

<!-- artefact-standard:start -->
### Brand (standard for every repo)
User-facing work (copy, UI, email, decks, documents) follows [`BRAND.md`](../../BRAND.md). Where `BRAND.md` lists an open conflict that the work touches, the plan names the conflict and asks; it does not pick a side.

_Source: BRAND.md, a copy of the central brand guide_
<!-- artefact-standard:end -->

## Governance

This constitution is amended by a pull request that edits this file. The PR bumps the version: MAJOR for removing or redefining a principle, MINOR for adding a principle or materially expanding one, PATCH for wording fixes. Reviewers check each plan and PR against these principles. Runtime guidance: `.github/copilot-instructions.md` and `MODIFICATIONS.md`. The fork policy itself sits in the AGENTS.md of the parent meta-repo, `pulse-crowdsense-events`.

**Version**: 1.1.0 | **Ratified**: 2026-12-01 | **Last Amended**: 2026-12-01
