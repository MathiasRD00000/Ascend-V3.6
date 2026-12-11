# ASCEND 3.6 — Focused personal workspace

ASCEND 3.6 keeps the preferred V3.4 visual identity and the existing local-first application, but makes everyday use simpler. The home screen is focused on a user's Main Focus, one useful guide and a small daily check-in. Less-frequently used tools sit under **More tools** instead of competing for attention in the main navigation.

## Run it

This is a static browser app with no build step and no backend.

1. Extract the ZIP file.
2. Open `index.html` in a modern browser, or publish the folder to a static host such as GitHub Pages.
3. Existing ASCEND data remains in the browser under the `ascend-progress-v1` local-storage key.
4. Use **Settings** to change the existing appearance palette, edit personalization or export a backup.

## What changed in 3.6

- **Original V3.4 visual identity retained:** the existing layout foundation, typography direction, color palettes, cards and familiar workspace shell remain in place. V3.5's editorial redesign is not used.
- **Simpler home screen:** a focused Main Focus panel, one continue/start guide, a small daily check-in and three clear shortcuts replace the old carousel, multiple statistics, inspiration rail and duplicated dashboard content.
- **Simpler navigation:** primary destinations are grouped into Home, Explore, Daily Life and My Space. Less-frequently used tools are grouped under **More tools**. Mobile navigation uses Home, Guides, Routines and More.
- **Simpler guide library controls:** one search field, category and status dropdowns, and a sort control replace multiple rows of filter chips.
- **Focused guide reader:** a guide displays one chapter at a time. The complete 12-part guide remains available through the chapter menu and previous/next controls. The selected chapter is saved locally.
- **Existing guides retained:** all 13 topic-specific guides and the V3.4 chapter content remain available. This release focuses on clarity and navigation rather than replacing the educational material with generic filler.
- **Existing functionality preserved:** personalization, one Main Focus, routines, wellness notes, grooming, style, wardrobe, goals, product collection, progress, saved guides, step completion, appearance settings and backup import/export remain available.
- **No active photo feature:** future photo-assisted skincare guidance remains unimplemented. There is no image upload, scanner, AI endpoint or photo storage in this release.

## Project files

- `index.html` — app shell and script/style loading.
- `styles.css` — original ASCEND styling foundation.
- `app.js` — original local-first application behavior and storage model.
- `guide-catalog.js` — 13 guide records.
- `v3.js`, `v3.css` — personalization, onboarding and guide progress foundation.
- `v34.js`, `v34.css` — original V3.4 palettes, guide content and chapter reader.
- `v36.js`, `v36.css` — simplified navigation, focused dashboard, compact guide filters and single-chapter reading mode.
- `docs/PHOTO-ANALYSIS-ARCHITECTURE.md` — future feature notes and privacy considerations.
- `docs/TEST-CHECKLIST.md` — manual acceptance checklist.
- `docs/V3.6-CHANGELOG.md` — release summary.

## Data and privacy

- The application continues to use `localStorage` under `ascend-progress-v1`.
- V3.6 does not replace the V3.4 data model or storage key.
- Preferences, selected interests, Main Focus, guide step progress, bookmarks, recent guides, last-opened chapter and routines remain local to this browser.
- Existing JSON backups remain compatible because the underlying data structure is preserved.
- No account, analytics, server, AI model or photo upload is included.
- Existing remote editorial images and web fonts elsewhere in the application may require an internet connection; the core navigation and local data do not depend on them.

## Health and wellbeing content

Guides provide general educational information, not diagnoses or personalized medical advice. Content should remain age-appropriate and non-judgmental. For persistent, painful or worrying symptoms, ask a trusted adult and a qualified healthcare professional.

## Compatibility

ASCEND remains a static vanilla-JavaScript application. No package manager, build pipeline or backend is required. This ZIP workflow does not modify any GitHub repository or branch.
