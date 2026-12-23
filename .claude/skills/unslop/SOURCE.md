# Source of this skill

unslop by Damir Sokolovsky (https://x.com/heydamir, https://heydamir.design/unslop), licensed CC BY 4.0 (LICENSE in
this folder). Copied from https://github.com/heydamir/unslop, folder `skills/unslop` at commit
97daa3eb365670ea3f87ed85356cbfcee18105a5 (2026-11-08). This SOURCE.md and the LICENSE copy were added.

Changes made here (2026-12-24):
- removed `scripts/snapshot.mjs` (saved a live page as one HTML file) and `scripts/story.mjs` (rendered a video of the
  redesign). Both started a browser with a new profile each time, and on Windows enough of these starts can lock the
  account;
- in `SKILL.md`, a live page without code is now opened with the Playwright connector, and the step "Record" and the
  section "Story video" are gone.

How this project uses it (team, 2026-11-14): audit and polish mode only, once on the finished screens; the project's
UI-UX-SPEC wins over the skill. Skipped: changing fonts or colours, generated images, new icon packages and every
motion or transition (UI-UX-SPEC rule H1).
