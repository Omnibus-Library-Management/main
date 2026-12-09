# Visual design, second pass: the new default direction

Date: 8 December 2026. Scope: the 48 screens the UX pass left, plus four new boards on the page "look" (52 files, 52 boards). No text, link target, flow or sample data was changed, apart from the links inside the dark set (section 6).

All 52 screens were rendered in the real viewer before and after. Screenshots: `shots/p2-before` and `shots/p2-final`.

## 1. Superseded

The first pass (warm paper ground #F6F2EA, slate header #1B2733, serif titles, teal accent #0F7A72, oxblood, green, tan and beige bindings on a brown shelf) is withdrawn, as the product owner asked. Its scripts (`tools/s0*.py`) are kept for the record and are no longer part of the build. What stays from it: the type sizes, the spacing scale, rows for lists, one treatment per component, row headers in tables, the 18 and 24 px tick boxes.

## 2. How the pass is built

`python3 tools/v2/build.py` restores the UX designer's files from `backup-pass2/` and writes every screen again.

| File | What it does |
|---|---|
| `tools/v2/palettes.py` | The five palettes by role, and the list of pairs that must pass contrast |
| `tools/v2/theme.py` | `modernise(screen, palette)`: helmet, header, every inline style, the colours in the logic block. Dark screens and palette boards are made by the same function from the same source |
| `tools/v2/direction_b.py` | Direction B: side column, ruled rows |
| `tools/v2/build.py` | Order of the steps, and the changes that are easier before the palette is applied (status lines, phone headers, Sign in, the two edition pages) |
| `tools/v2/canvas.py` | New boards, heights, rows, `$preview`, the note on the page "look" |
| `tools/v2/doc_tables.py` | The two tables in section 4 |
| `tools/shoot_body.txt` | The screenshot run with the contrast audit of the rendered page |

## 3. The new default direction

A neutral, light interface with one saturated accent, in the manner of current reading and productivity applications.

- **Ground and surfaces.** Cool light grey #F6F7F9, white cards with a hairline #E4E7EC and a 1 px soft shadow. No cream, beige or brown.
- **Ink.** #101828, with #475467 and #5D6B7E for secondary and tertiary text.
- **Accent.** Iris #4F46E5, pressed and hover #3730A3, tint #EEF0FF. It is used for links, the primary button, focus rings, ticks, the current tab and the count badge.
- **Type.** Sans-serif throughout: Inter, then Segoe UI Variable, Segoe UI, system-ui. The serif is gone, also from work titles and spines. Page titles are 32 px at 700 with -0.02em tracking, section headings 21 px at 600 with -0.01em, the rest as before. The scale is unchanged: 11, 13, 15, 17, 21, 26, 32.
- **Header.** White, over a hairline. Row 1: a rounded mark in the accent, the name, the search field (radius 12, the Search button inside it), Administration, the account. Row 2: the navigation as tabs, the current one in ink at 600 with a 2 px accent line. 103 px high at 1440 (105 before).
- **Radii.** 12 on cards and tables, 8 on buttons, fields, notes and covers, 4 on key caps, 3 on spines, pills for chips.
- **Spacing.** The same scale (4, 8, 12, 16, 24, 32, 48). Card padding went from 16 to 24.
- **Elevation.** Hairline plus `0 1px 2px` on cards. A larger shadow only on things that float (the lend dialog, menus, the sign-in card) and on covers.

### Components

| Component | Treatment |
|---|---|
| Card, table | White, radius 12, hairline and soft shadow. Table head: band #F2F4F7, 13 px 600 secondary text. Rows: #EAECF0 rules, `8px 16px` cells |
| Button, primary | Accent ground, white 600, radius 8 |
| Button, secondary | White ground, #D0D5DD border, ink text, radius 8 |
| Button, quiet | Link in the accent, underlined, at least 24 px high |
| Button, destructive | #FDA29B border, #B42318 text |
| Field | White, #808A9B border (3.5:1), radius 8 |
| Chip | Pill, #D0D5DD border. A format chip has the format's name at 600 in the format colour |
| Selected chip, pill or section menu item | Ink ground, white text |
| View tabs | 2 px accent line under the chosen tab |
| Status, saved | Success colours (was a dark bar): #ECFDF3, #ABEFC6 border, ink text, Undo as a secondary button |
| Status: note, warning, error, waiting | Band; warning; error; accent tint (the Review count) |
| Format left stripe on edition rows | Removed. The format is named in its colour above each row |
| Tick boxes, radios | Native, accent colour, 18 px in a label and 24 px alone |

### Covers, spines and shelves

- **Shelf.** A dark stage (#161B26, radius 12) with a slate shelf board, on Shelves, Home and the copy page. The bindings stand out on it and it is the same in the light and the dark theme. The bookcase on Shelves is one dark panel (#101828) with the shelf names in white.
- **Bindings.** Leather #C44B22 (terracotta), cloth #11807A (teal), boards #E5A823 (ochre), paper #D5DBE5 (pale grey). They differ in lightness as well as hue, each is 3:1 or more against the shelf, and spine text is 4.5:1 or more. Spines have 3 px corners and sans text at 500. The legend on Shelves and the phone shelf check name each binding in text.
- **Cover placeholder.** Charcoal #1D2939, white title at 700, radius 8, a light edge at the spine and a soft shadow.
- **Empty cover.** Light panel #EEF1F5, radius 8, a drawn book above the [cover] mark.
- **Formats.** Printed #101828, ebook #026AA2, audiobook #9C1FA8, each with its name.

## 4. Palettes and contrast

Hex values by role. Palettes 2 and 3 are the default direction with another accent and other neutrals.

| Role | Default (Iris) | Dark | Palette 2 (Jade) | Palette 3 (Ember) | Direction B |
|---|---|---|---|---|---|
| Page ground | #F6F7F9 | #0C0F14 | #F7F7F8 | #FFFFFF | #FFFFFF |
| Surface (cards, tables, fields, header) | #FFFFFF | #151A22 | #FFFFFF | #FFFFFF | #FFFFFF |
| Band (table head, notes) | #F2F4F7 | #1D232D | #F3F3F5 | #F5F6F7 | #F7F8FA |
| Empty cover | #EEF1F5 | #1D232D | #EFEFF1 | #F0F1F3 | #F2F4F7 |
| Text | #101828 | #F2F4F7 | #18181B | #111417 | #101828 |
| Text, secondary | #475467 | #B6BDC9 | #4B4B55 | #454B54 | #475467 |
| Text, tertiary | #5D6B7E | #98A2B3 | #63636E | #5E6670 | #5D6B7E |
| Rule between rows | #EAECF0 | #232A35 | #ECECEE | #EBEDF0 | #EAECF0 |
| Card outline | #E4E7EC | #2A323E | #E4E4E7 | #DFE2E6 | #E4E7EC |
| Field border | #808A9B | #6F7A8C | #85858F | #828A95 | #808A9B |
| Button and chip border | #D0D5DD | #3A4352 | #D4D4D8 | #CED3D9 | #D0D5DD |
| Accent | #4F46E5 | #A5ABFF | #0B7A5B | #C2410C | #4F46E5 |
| Accent, pressed and hover | #3730A3 | #C7CBFF | #075E46 | #9A3412 | #3730A3 |
| Accent tint | #EEF0FF | #23274D | #E6F6F0 | #FFF1E8 | #EEF0FF |
| Text on the accent | #FFFFFF | #0C0F14 | #FFFFFF | #FFFFFF | #FFFFFF |
| Selected control: ground / text | #101828 / #FFFFFF | #F2F4F7 / #0C0F14 | #18181B / #FFFFFF | #111417 / #FFFFFF | #101828 / #FFFFFF |
| Format: printed / ebook / audiobook | #101828 / #026AA2 / #9C1FA8 | #F2F4F7 / #6CC7F6 / #E58DF0 | #18181B / #026AA2 / #9C1FA8 | #111417 / #026AA2 / #9C1FA8 | #101828 / #026AA2 / #9C1FA8 |
| Binding: leather | #C44B22 with #FFFFFF text | #C44B22 with #FFFFFF text | #C44B22 with #FFFFFF text | #A440B8 with #FFFFFF text | #C44B22 with #FFFFFF text |
| Binding: cloth | #11807A with #FFFFFF text | #11807A with #FFFFFF text | #2A6DB5 with #FFFFFF text | #11807A with #FFFFFF text | #11807A with #FFFFFF text |
| Binding: boards | #E5A823 with #101828 text | #E5A823 with #101828 text | #E5A823 with #18181B text | #E5A823 with #111417 text | #E5A823 with #101828 text |
| Binding: paper | #D5DBE5 with #101828 text | #D5DBE5 with #101828 text | #D9D9DE with #18181B text | #D8DCE2 with #111417 text | #D5DBE5 with #101828 text |
| Shelf ground / shelf board | #161B26 / #344054 | #080A0E / #2A323E | #1C1C1F / #3F3F46 | #16191D / #3A4149 | #161B26 / #344054 |
| Cover placeholder: ground / text | #1D2939 / #FFFFFF | #2A3444 / #FFFFFF | #27272A / #FFFFFF | #22272E / #FFFFFF | #1D2939 / #FFFFFF |
| Value | #93370D | #F2B45A | #93370D | #7A4A00 | #93370D |
| Success: ground / border / text | #ECFDF3 / #ABEFC6 / #067647 | #0F2A1E / #1F6B47 / #6CE0A4 | #ECFDF3 / #ABEFC6 / #067647 | #ECFDF3 / #ABEFC6 / #067647 | #ECFDF3 / #ABEFC6 / #067647 |
| Warning: ground / border / highlight | #FFFAEB / #FEDF89 / #FEF0C7 | #2B2108 / #7A5A12 / #4A380C | #FFFAEB / #FEDF89 / #FEF0C7 | #FFFAEB / #FEDF89 / #FEF0C7 | #FFFAEB / #FEDF89 / #FEF0C7 |
| Error: ground / border / text | #FEF3F2 / #FDA29B / #B42318 | #2E1513 / #8C3229 / #FF9C8F | #FEF3F2 / #FDA29B / #B42318 | #FEF3F2 / #FDA29B / #B42318 | #FEF3F2 / #FDA29B / #B42318 |
| Waiting (count badge): ground / text | #EEF0FF / #3730A3 | #23274D / #C7CBFF | #E6F6F0 / #075E46 | #FFF1E8 / #9A3412 | #EEF0FF / #3730A3 |

Contrast ratios, computed by `palettes.py` (225 pairs, 0 failures).

| Pair | Needs | Default (Iris) | Dark | Palette 2 (Jade) | Palette 3 (Ember) | Direction B |
|---|---|---|---|---|---|---|
| Text on ground | 4.5:1 | 16.56 | 17.42 | 16.55 | 18.48 | 17.75 |
| Text on surface | 4.5:1 | 17.75 | 15.85 | 17.72 | 18.48 | 17.75 |
| Secondary text on ground | 4.5:1 | 7.17 | 10.16 | 8.05 | 8.80 | 7.69 |
| Secondary text on band | 4.5:1 | 6.98 | 8.35 | 7.78 | 8.13 | 7.23 |
| Tertiary text on ground | 4.5:1 | 5.06 | 7.45 | 5.54 | 5.82 | 5.43 |
| Tertiary text on surface | 4.5:1 | 5.43 | 6.78 | 5.93 | 5.82 | 5.43 |
| Tertiary text on band | 4.5:1 | 4.93 | 6.13 | 5.35 | 5.38 | 5.11 |
| Tertiary text on sunken | 4.5:1 | 4.79 | 6.13 | 5.17 | 5.15 | 4.93 |
| Link on ground | 4.5:1 | 5.87 | 9.02 | 4.97 | 5.18 | 6.29 |
| Link on surface | 4.5:1 | 6.29 | 8.21 | 5.32 | 5.18 | 6.29 |
| Link on band | 4.5:1 | 5.71 | 7.42 | 4.80 | 4.79 | 5.92 |
| Link, hover, on surface | 4.5:1 | 9.93 | 11.15 | 7.78 | 7.31 | 9.93 |
| Text on the accent (primary button) | 4.5:1 | 6.29 | 9.02 | 5.32 | 5.18 | 6.29 |
| Badge text on tint | 4.5:1 | 8.77 | 9.13 | 6.97 | 6.61 | 8.77 |
| Link on the tint | 4.5:1 | 8.77 | 9.13 | 6.97 | 6.61 | 8.77 |
| Text on a selected control | 4.5:1 | 17.75 | 17.42 | 17.72 | 18.48 | 17.75 |
| Field border on surface | 3:1 | 3.48 | 4.02 | 3.65 | 3.49 | 3.48 |
| Field border on ground | 3:1 | 3.25 | 4.42 | 3.41 | 3.49 | 3.48 |
| Focus ring on surface | 3:1 | 6.29 | 8.21 | 5.32 | 5.18 | 6.29 |
| Focus ring on ground | 3:1 | 5.87 | 9.02 | 4.97 | 5.18 | 6.29 |
| Format: ebook on surface | 4.5:1 | 5.86 | 9.26 | 5.86 | 5.86 | 5.86 |
| Format: ebook on ground | 4.5:1 | 5.46 | 10.18 | 5.47 | 5.86 | 5.86 |
| Format: audiobook on surface | 4.5:1 | 6.61 | 7.82 | 6.61 | 6.61 | 6.61 |
| Format: audiobook on ground | 4.5:1 | 6.17 | 8.59 | 6.18 | 6.61 | 6.61 |
| Format: ebook on chip | 4.5:1 | 5.86 | 8.37 | 5.86 | 5.86 | 5.86 |
| Format: audiobook on chip | 4.5:1 | 6.61 | 7.06 | 6.61 | 6.61 | 6.61 |
| Value on surface | 4.5:1 | 7.52 | 9.52 | 7.52 | 7.48 | 7.52 |
| Success text on its ground | 4.5:1 | 5.40 | 9.37 | 5.40 | 5.40 | 5.40 |
| Success text on surface | 4.5:1 | 5.69 | 10.67 | 5.69 | 5.69 | 5.69 |
| Text on warning ground | 4.5:1 | 17.01 | 14.40 | 16.98 | 17.71 | 17.01 |
| Text on warning highlight | 4.5:1 | 15.64 | 10.23 | 15.61 | 16.28 | 15.64 |
| Link on warning ground | 4.5:1 | 6.03 | 7.46 | 5.10 | 4.96 | 6.03 |
| Error text on its ground | 4.5:1 | 6.05 | 8.44 | 6.05 | 6.05 | 6.05 |
| Error text on surface | 4.5:1 | 6.57 | 8.65 | 6.57 | 6.57 | 6.57 |
| Link, hover, on error ground | 4.5:1 | 9.14 | 10.88 | 7.16 | 6.72 | 9.14 |
| Cover text | 4.5:1 | 14.70 | 12.55 | 14.89 | 15.02 | 14.70 |
| Shelf label on the case | 4.5:1 | 17.75 | 15.85 | 17.72 | 18.48 | 17.75 |
| Spine text on leather | 4.5:1 | 4.80 | 4.80 | 4.80 | 5.24 | 4.80 |
| Spine (leather) against the shelf | 3:1 | 3.59 | 4.13 | 3.54 | 3.36 | 3.59 |
| Spine text on cloth | 4.5:1 | 4.78 | 4.78 | 5.31 | 4.78 | 4.78 |
| Spine (cloth) against the shelf | 3:1 | 3.60 | 4.14 | 3.20 | 3.69 | 3.60 |
| Spine text on board | 4.5:1 | 8.41 | 8.41 | 8.40 | 8.76 | 8.41 |
| Spine (board) against the shelf | 3:1 | 8.17 | 9.39 | 8.06 | 8.36 | 8.17 |
| Spine text on paper | 4.5:1 | 12.75 | 12.75 | 12.60 | 13.43 | 12.75 |
| Spine (paper) against the shelf | 3:1 | 12.38 | 14.24 | 12.09 | 12.81 | 12.38 |

## 5. Directions and alternatives

| | Default | Direction B (5 screens) | Palette 2 | Palette 3 |
|---|---|---|---|---|
| Navigation | Two rows across the top | A side column, 232 px: name, search, navigation, then Administration and the account | as default | as default |
| Ground | #F6F7F9 with white cards | White, no cards | Neutral grey #F7F7F8 with white cards | White, cards drawn by hairline alone |
| Lists | Rows in cards, 15 px, `16px` padding | Ruled rows, facts in columns, `8px` padding | as default | as default |
| Section headings | 21 px, 600 | 13 px capitals over a hairline | as default | as default |
| Primary button | Iris #4F46E5 | Ink #101828 (iris for links and focus) | Jade #0B7A5B | Ember #C2410C |
| Corners | 12 and 8 | 6 | as default | as default |
| Neutrals | Cool, ink #101828 | as default | Neutral, ink #18181B | Neutral, ink #111417 |
| Binding that changes | | | Cloth is blue #2A6DB5, to keep it apart from the jade accent | Leather is plum #A440B8, to keep it apart from the ember accent |

## 6. Dark theme

The dark palette is the "Dark" column in section 4. SearchDark was rebuilt, and Home and Work were added (`MainDark`, `WorkDark`). The three link to each other for Home, Search results and Work, as the direction B screens do. For the build: `color-scheme: dark` on the root, and an explicit text colour on native controls. A selected control is light with dark text.

## 7. What changed

- **All 43 default screens**: the direction in section 3, by `modernise()`.
- **Header at 390 px**: 147 px high (99 px on Search results), from 268. The navigation is one row that scrolls sideways, the words "Administration" and "Nik" are hidden from sight below 640 px (they stay in the accessible name), and the search field has its own row. Direction B: 160 px.
- **Ebook and audiobook edition pages**: the facts table and the copy row stand beside the cover, so no area is empty. The boards are 160 and 40 px shorter.
- **Phone screens**: light header with a hairline, and a bordered search field.
- **Sign in**: light ground in place of the dark page.
- **Status lines** on Work, Review, the merged state, Add and To Obtain: success colours.
- **canvas.json**: `MainDark`, `WorkDark`, `MainP2` ("Home · Palette 2 · accent jade #0B7A5B") and `MainP3` ("Home · Palette 3 · accent ember #C2410C") on the page "look", in three rows: dark, palettes, direction B. Board heights follow the content, with the allowance for a status line that the UX pass gave. `$preview` equals the board in all 52 files.

## 8. Checks

- `verify.py`: 52 files, 52 boards, 0 failures. MainP2 and MainP3 have no inbound link, because they are comparison boards.
- Viewer: 52 screens, no console errors, no board shorter than its content.
- Contrast of every text node on the rendered pages: 0 failures on 52 screens.
- `palettes.py`: 225 pairs, 0 failures.
- The header was looked at with the artboard narrowed to 390 px.

## 9. Third pass

Made by `tools/v2/refine.py`, the narrow-window rules in `theme.py`, and `build.py`. The build-team summary is `DESIGN-SYSTEM.md`.

- **Pile covers on Home** (all palettes and dark): the piles run across the page, each slip is 112 by 148 px, and a word is never broken (hyphenation, then an ellipsis). Direction B wraps the pile titles between words.
- **Spines** on Home, Shelves and the copy page: taller shelves, spines 20 px wide or more, labels that end in an ellipsis inside the spine, the full text and binding in `title` and in the accessible name.
- **Narrow windows**: all 52 screens have no horizontal scrolling at 390 and at 1024 px. Tables scroll in their own box with a shadow at the edge. The five-column comparison on the merge screen scrolls sideways in its own box and has no shadow cue. Direction B stacks its columns.
- **Typeface**: Inter is loaded from Google Fonts, which the artifact type allows. The fallback could not be seen in the render: on the render machine every sans-serif name resolves to Inter.
- **Text links**: stand-alone links and quiet buttons have a 24 px target and the same line height. The audit finds no small target other than native tick boxes inside their labels.
- **Links that leave The Library**: one control with an icon, a `title` and an accessible name, on the audiobook and ebook edition pages.
- **Checks**: 52 screens rendered, no console errors; contrast 0 failures on 52 screens; `palettes.py` 225 pairs, 0 failures; `verify.py` 52 files, 52 boards, 0 failures.

## 10. Fourth pass: palette and theme as a setting

- **What the type allows.** The Design type has no state shared between artboards: each artboard keeps its own state, and a link opens another artboard in its default state. A choice made on Your settings therefore cannot change another artboard.
- **The mechanism.** The 47 default screens (42 screens and the five examples) have no hard-coded colour. Each style refers to a custom property named by role (`var(--surface)`, `var(--accent)`, and so on). The values for the six combinations are in one block of rules in each screen's helmet, generated from `tools/v2/palettes.py` by `tools/v2/tokens.py`. The root element has `data-palette` and `data-theme`, filled from two tweaks of the sketch, `palette` and `theme` (section "Sketch: palette and theme" of the Tweaks panel). Any screen can be shown in any of the six combinations, and with theme "device" it follows the device.
- **Your settings.** Under Appearance there are two labelled radio groups: Palette (Iris, Jade, Ember, each with a swatch and its name) and Theme (Light, Dark, The same as this device). They work, and the screen changes at once. New interface text: "Palette", "Theme", "Iris", "Jade", "Ember".
- **Dark palettes** for Jade and Ember were derived from the Iris dark palette, with their own neutrals and accents.
- **Fixed examples** on the page "look": "Example: Home in Jade", "Example: Home in Ember", and Home, Work and Search results "in Iris, dark". They are the same screens with another default.
- **Direction B** is unchanged, in Iris, with fixed colours.
- **The links drawing** (Links around a work) still had the first pass's colours. It follows the palette now.
- **Tokens for the build**: `repo/design/tokens.css` and `repo/design/tokens.json`, written by `tools/v2/write_tokens.py`.
- **Checks.** `palettes.py`: 45 pairs for each of the six combinations and direction B, 0 failures. Rendered text: 47 screens in six combinations (282 audits) and the five B screens, 0 failures. 52 screens render with no console errors and fit at 390 px. `verify.py`: 52 files, 52 boards, 0 failures.

## 11. Fifth pass: side bar menu (decision D21)

Made by `tools/v2/sidebar.py` and `theme.py`. The UX designer's third pass (`/home/claude/tools/p3.py`) runs at the end of the build, so its texts are kept.

- **Top bar**: 64 px, sticky. Mark and name, search, Administration, account.
- **Side bar**: 240 px, sticky under the top bar, on the 45 default screens with the main menu (all palettes and themes, MainR1 and the examples). The eight items have icons. The current item has a tinted ground, a 3 px accent bar, weight 600 and `aria-current`. The mark and name are in the top bar, and the side bar has the menu alone.
- **Sub-menus** (Insight, Add, Administration sections) stay under the page title. The side bar marks the parent item.
- **Below 900 px**: a drawer opened by a Menu button in the top bar. A bar of icons at the bottom was not chosen, because eight items with readable labels do not fit in 390 px. The two phone screens have the same Menu button and drawer. New text: the accessible name "Menu".
- **Content width** at 1440 px is 1,136 px (1,216 before). The piles on Home are three in a row with slips up to 112 px wide.
- **Accessibility**: the skip link goes to `main`; focus order is top bar, side bar, content; `scroll-padding-top` is 80 px (72 px narrow). Checked by script: after scrolling, the bars stay at 0 and 64 px, and a focused link is not under the top bar.
- **Direction B** boards are retitled "Not chosen: direction B, ..." and are not restyled.
- **Tokens**: `--topbar-height`, `--topbar-height-narrow`, `--sidebar-width`, `--drawer-width`, `--layout-narrow-below`, `--z-topbar`, `--z-drawer`.
- **Checks**: 52 screens render with no console errors; contrast 0 failures on 47 screens in six combinations (282 audits) and on the B screens; 52 fit at 390 and 1024 px; `verify.py` 52 files, 52 boards, 0 failures.

## 12. Visual pass over the UX designer's fourth pass (68 screens)

Made by `tools/v2/polish.py`, which `build.py` runs after `p6/run.py`. It changes styles and layout, and no wording. Each step asserts what it expects to find, so a change in p6 is noticed at the next build.

- **Stand-in covers** (Covers view on Search and Browse, My Lists, work on a phone): the ring motif is gone. A cover is a bound book: hinge at the left, title between two hairlines, author at the foot. At 56 px three lines replace the words, which were cut mid-word. The no-cover stand-in has the same shape and a dashed outline.
- **Arrange shelves**: drag handles are 24 by 32 px grips. A drop target is shown while something is dragged over a row (an attribute on the row, not state). Shelf rows are rounded rows with a gap.
- **Administration menu** (13 screens): two rows with a shared 200 px label column. Below 720 px the label has its own line.
- **Insight**: a count in square brackets no longer runs over the text beside it.
- **Picked-works bar**: accent tint with an accent bar, so that it is not read as a note.
- **First subject list**: the table has the full width, and the explanation is under it in two columns.
- **Board heights**: each desktop board has the height of its first state (Handover 900 from 1,260, Bulk 660 from 860). Longer states scroll in Play.
- **Narrow windows**: a label and its control wrap; the choices of a sketch switch wrap; a breadcrumb link is 24 px wide or more.
- **Looked at and left as they are**: the editions table on Work, the inline History on Work and Copy, the cover slips on Home, the Links steps control, the lookup list, the stepper, the side bar with My Lists.
- **Checks**: 68 screens render with no console errors; contrast 0 failures on 63 screens in six combinations (378 audits) and on the B screens; 68 fit at 390 and 1024 px; `verify.py` 68 files, 68 boards, 0 failures.

## 13. Left open

1. **Hyphenation** depends on the browser's dictionary.
2. **The choice of colours does not pass between artboards** in the sketch.
3. **Tick boxes are native.**
4. **The merge comparison on a phone** scrolls sideways.
5. **The build should ship the Inter files.**
6. **The drawer** has no scrim, and Escape does not close it in the sketch.
7. **At 390 px the search field has about 110 px for typing.**
8. **Wide tables at 390 px** (Mappings, Audit trail, Labels, First subject list) scroll in their box. A stacked row layout for the widest ones would read better.
9. **The drop target** was tested with a synthetic event, not with a real drag.
10. **Stand-in covers have two tones** (cloth and leather binding tokens). Real covers replace them.
