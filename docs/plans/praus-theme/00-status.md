# Praus — plan status

**Difficulty: 5 / 10** (predicted 2026-10-15, before work). A colours-only Omarchy theme
follows a well-worn template; the art direction and an ascetic palette that must stay readable
could be wrong for a long time before anyone noticed. That bought one combined plan page and one
approval.

## Gate state

| Gate | Document | State |
|---|---|---|
| Combined plan | `reports/2026-10-15-praus-theme-plan.html` (local, not published) | **approved** 2026-10-16 — "Very pleasing theme... yes … let's finalize this theme for submission" |

How the nine decisions on the plan page landed:

| # | Decision | Outcome |
|---|---|---|
| 1 | Shape of the art | Replaced by Parker's own set: knight (primary), cell, lamp, and the word |
| 2 | Palette | The seven named colours, extended — as recommended |
| 3 | Error red | Lifted to `#B05F55` — as recommended |
| 4 | Focused border | Solid worn sage — as recommended |
| 5 | Warrior's eyes | Moot: the new knight has none (checked for saturated red) |
| 6 | The passage | Dropped with the rest of the generated set |
| 7 | Inscription | The word only, ΠΡΑΫΣ |
| 8 | Name and home | `parker-brown-family/omarchy-praus-theme`, public for the registry at Parker's word ("SEND") |
| 9 | Upscaling | Faithful Lanczos to 3840×2160, so the approved paintings do not drift |

## Inputs

- Parker's ChatGPT design session (2026-10-15). The seven named colours come from the turn he
  screenshotted: Vantablack `#000000`, Iron `#292F2B`, Monastic olive `#536049`, Worn sage
  `#86917B`, Aged linen `#D4D0BF`, Ancient bronze `#A18C60`, Dried blood `#813B35`.
- Parker's art, current set 2026-10-19 ("update images used..."), ChatGPT, 1672×941 each:
  `art/the-meek-warrior.png`, `art/the-cell.png`, `art/the-lamp.png`, `art/praus.png` (the word,
  now painted; it replaced the typeset SVG). Earlier sets (2026-10-16, including the cell's 8K
  master) are in git history. The knight's round window let in light shaped like a skull; the
  shipped wallpaper paints it out as a plain lit disc (`art/README.md`, seeded and reproducible),
  the source is untouched. The cell's icon (Mother of God with the Child) carries AI pseudo-
  lettering a few pixels high; kept at Parker's call, as with the earlier icon.
- Parker's words: "PRAUS (meekness)", "VERY SERIOUS. like immortal soul seriousness.. Eastern
  warrior monk roots", and the README epigraph.

## Measured

- Contrast on black: linen 13.57, bronze 6.44, sage 6.35, olive 3.14, blood 2.61 (lifted red
  4.61), iron 1.54. Derived terminal colours 4.91–6.82.
- Mean luma source → graded (2026-10-19 set): knight 9.3 → 6.6, cell 6.6 → 5.1, lamp 2.9 → 2.3,
  word 4.0 → 3.2. Backgrounds total 1.45 MB as WebP. Lamp smoke checked for banding at 3×
  stretch (2026-10-16 set): none.
- Target: Omarchy 4.0.4. The wallpaper plugin is still-image only, `PreserveAspectCrop`.
- Registry rules read live 2026-10-16 (`omacom/omarchy-theme-registry`, `validate.ts`): the
  published tree avoids every warning — no scripts, no images outside `backgrounds/`, a 16:9
  `preview.png` ≥ 1000 px, README, LICENSE, `mode` declared, `icons.theme` a Yaru variant.

## Local runs

- Installed for Parker as a symlink, `~/.config/omarchy/themes/praus → ~/Work/omarchy-praus-theme`,
  the same pattern as Bright Future; applied with `omarchy-theme-set praus`.
- Glass is not theme-owned: `~/.config/hypr/looknfeel.lua` carries the rounding and blur under
  every theme, and the bar's opacity widget sets 0.73 / 0.59.
- Terminal Delight reads palettes only at window start; its session state was pushed to `praus`
  (outer and all panes) across one window restart. Backup:
  `~/.config/terminal-delight/sessions/1.toml.bak-2026-10-15-praus-pushdown`.
- `preview.png` is, since 2026-12-10, a plain desktop shot of the art under the bar, because
  theme listings (the Omarchy roundup email among them) show it as the card and the terminal shot
  read as mud there. The terminal shot is `screenshots/desktop-terminals.png`, from
  `bin/shoot-terminals` (local, untracked): the scene composed in a 16:9
  band of the laptop panel, btop on preset 2 so no process list or username is photographed. Its
  first run spawned the panes onto the portrait monitor's workspace (follow-mouse focus); the
  shot was correct, and the rig now warps the pointer onto the shot monitor before spawning.

## Submission (2026-10-16)

- Public repository `parker-brown-family/omarchy-praus-theme` (GitHub id 1422164207), MIT,
  topics `omarchy-theme` plus descriptive tags.
- Registry issue `omacom/omarchy-theme-registry#122` — "Submit: Praus", filed through the web
  form as parker-brown-family so the `submission` label applied. First report passed with one
  warning (`PALETTE_UNKNOWN_KEYS`: selection_foreground/selection_background); fixed by moving the
  value into `selection`, then `/recheck` passed with no warnings.
- Pull request `omacom/omarchy-theme-registry#123` — "Add theme: Praus (praus)", labelled
  `auto-approve` (owner submission). Live listing **not yet observed**: it needs a maintainer merge
  and the next six-hourly catalog build; check https://themes.omarchy.org before calling it listed.
- Local: `omarchy-theme-list` shows Praus; it is the current theme.

## Two Byzantine wallpapers (2026-12-03)

- Added `5-anastasis.webp` (Chora Church fresco) and `6-pantocrator.webp` (Sinai icon), both
  public domain from Wikimedia Commons; sources, hashes and the reproducible grade in
  `art/README.md`. Anastasis lands at 25.8% mean luma, far above the set's 2–7%: Parker's call
  to make if it is too bright behind terminals.
- The registry entry names the repository, not a commit, so a push is the update. `/recheck` on
  the submission issue (#122) passed with no warnings: 6 backgrounds, 2.5 MB, 20 files.
- The registry pull request (#123) is still open, unmerged since 2026-10-16. The registry's last
  merge was 2026-09-24 with about 90 pull requests waiting, so the listing waits on the
  maintainers, not on us.
- Not eligible for `aorumbayev/awesome-omarchy` yet: its checks require 5+ stars and Praus has
  none. Topics `byzantine` and `icons` added to the repository for discovery.

## Unpublished on purpose (`.gitignore`)

`_local/` (retired art, scratch tools), `bin/` (the rig: scripts draw a registry warning),
`reports/` (the plan page, which shows the retired drafts), `screenshots/`, and the raw chat
extract.

## Post-hoc difficulty

**5 held.** The risk the score priced was the art, and it resolved by Parker making the art
himself after seeing drafts; the palette shipped as first measured. The time went to the
environment rather than the theme: Terminal Delight's startup-only palette scan, the shell
allowlist, and the rig's focus race.
