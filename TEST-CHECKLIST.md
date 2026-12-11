# ASCEND 3.6 manual test checklist

## Home
- [ ] Main Focus appears when configured.
- [ ] Users without a Main Focus can open personalization.
- [ ] Continue learning opens the most recently opened guide, or a useful recommended guide.
- [ ] Daily check-in displays one unfinished task and its checkbox updates saved task state.
- [ ] Explore shortcuts open Guides, Routines and Progress.
- [ ] Home no longer shows the old carousel, stat grid or inspiration rail.

## Navigation
- [ ] Overview, Guide library, Face & skin care, Routines, Wellness, My focus, Progress and Goals open correctly.
- [ ] More tools expands on desktop and routes to Skincare, Grooming, Wardrobe & style, Collection and Quick guide.
- [ ] Settings remains accessible from the sidebar profile and mobile More menu.
- [ ] Mobile navigation routes to Home, Guides and Routines; More exposes the remaining pages.

## Guide library
- [ ] Search filters by title, summary, category, level and guide text.
- [ ] Category filter works.
- [ ] Status filter works for not started, in progress, completed and saved.
- [ ] Sorting works.
- [ ] Empty results show a clear message and reset control.
- [ ] Save/bookmark controls still work.

## Guide reader
- [ ] Opening a guide starts at its saved chapter or Overview.
- [ ] Only the selected chapter is visible.
- [ ] Chapter menu switches chapters and saves the current chapter.
- [ ] Previous and Next controls work and disable at the ends.
- [ ] Step checkboxes still save progress.
- [ ] Guide progress, save action and related-guide navigation work.

## Existing app and data
- [ ] Existing `ascend-progress-v1` data loads without reset.
- [ ] Main Focus and selected interests remain intact.
- [ ] Routines, wellness notes, grooming, style, goals and product collection remain functional.
- [ ] Export a JSON backup and re-import it successfully.
- [ ] Settings and color palettes still work.

## Responsive and accessibility
- [ ] Test desktop widths around 1280px and 1440px.
- [ ] Test mobile widths around 390px and 430px.
- [ ] No horizontal overflow.
- [ ] Text and buttons remain readable and usable.
- [ ] Keyboard users can reach navigation and filter controls.
- [ ] Reduced-motion preference is respected.
