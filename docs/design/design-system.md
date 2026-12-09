# The Library: design system for the build

Tokens: `repo/design/tokens.css` and `tokens.json`. Use the custom properties, never a hex value.

## Palette and theme

A person chooses a palette (Iris, Jade, Ember) and a theme (Light, Dark, The same as this device) in Your settings, under Appearance. Iris and Light are the default. The choice is per person and applies at once.

Put it on the root element: `<html data-palette="iris" data-theme="light">`. With `data-theme="device"` the dark values apply when the device asks for a dark scheme. Each palette choice has a swatch and its name in text.

| Token | Iris light | Iris dark | Jade light | Jade dark | Ember light | Ember dark |
|---|---|---|---|---|---|---|
| `--ground` | #F6F7F9 | #0C0F14 | #F7F7F8 | #0E0F10 | #FFFFFF | #0D0E10 |
| `--surface` | #FFFFFF | #151A22 | #FFFFFF | #17181B | #FFFFFF | #16181B |
| `--band` | #F2F4F7 | #1D232D | #F3F3F5 | #202226 | #F5F6F7 | #1F2226 |
| `--ink` | #101828 | #F2F4F7 | #18181B | #F4F4F5 | #111417 | #F3F4F6 |
| `--text-2` | #475467 | #B6BDC9 | #4B4B55 | #B9B9C2 | #454B54 | #B7BCC4 |
| `--text-3` | #5D6B7E | #98A2B3 | #63636E | #9C9CA8 | #5E6670 | #9AA1AB |
| `--rule` | #EAECF0 | #232A35 | #ECECEE | #25272B | #EBEDF0 | #24272C |
| `--outline` | #E4E7EC | #2A323E | #E4E4E7 | #2D2F34 | #DFE2E6 | #2C3036 |
| `--field-border` | #808A9B | #6F7A8C | #85858F | #767682 | #828A95 | #727A85 |
| `--button-border` | #D0D5DD | #3A4352 | #D4D4D8 | #3D3F46 | #CED3D9 | #3B4048 |
| `--accent` | #4F46E5 | #A5ABFF | #0B7A5B | #5FD4A8 | #C2410C | #FF9E6B |
| `--accent-pressed` | #3730A3 | #C7CBFF | #075E46 | #8FE5C4 | #9A3412 | #FFC2A0 |
| `--accent-tint` | #EEF0FF | #23274D | #E6F6F0 | #12352A | #FFF1E8 | #3D1F10 |
| `--on-accent` | #FFFFFF | #0C0F14 | #FFFFFF | #0E0F10 | #FFFFFF | #0D0E10 |
| `--format-ebook` | #026AA2 | #6CC7F6 | #026AA2 | #6CC7F6 | #026AA2 | #6CC7F6 |
| `--format-audiobook` | #9C1FA8 | #E58DF0 | #9C1FA8 | #E58DF0 | #9C1FA8 | #E58DF0 |
| `--binding-leather` | #C44B22 | #C44B22 | #C44B22 | #C44B22 | #A440B8 | #A440B8 |
| `--binding-cloth` | #11807A | #11807A | #2A6DB5 | #2A6DB5 | #11807A | #11807A |
| `--shelf` | #161B26 | #080A0E | #1C1C1F | #070708 | #16191D | #070809 |
| `--cover` | #1D2939 | #2A3444 | #27272A | #2E3036 | #22272E | #2D3138 |
| `--value` | #93370D | #F2B45A | #93370D | #F2B45A | #7A4A00 | #F2B45A |

The same in all six: `--format-printed` is the ink; boards #E5A823; paper is a pale grey; spine text is white on leather and cloth and dark on boards and paper. Status colours are one light and one dark set: success, warning, error (each `-ground`, `-border`, `-text`) and waiting (`--badge`). A format or binding is named in text wherever its colour is used.

## Type

`--font-sans`: Inter, then Segoe UI Variable Text, Segoe UI, system-ui, -apple-system, Roboto, Helvetica Neue, Arial. Ship the Inter files (400 to 700) with the application.

| Use | Size | Weight | Notes |
|---|---|---|---|
| Page title | 32 | 700 | line height 1.15, tracking -0.02em |
| Section heading | 21 | 600 | tracking -0.01em |
| Card heading, lead line | 17 | 600, 400 | |
| Body, controls, cells | 15 | 400 | line height 1.5 |
| Secondary, table head, chips | 13 | 400 or 600 | |
| Eyebrow | 13 | 600 | capitals, tracking 0.06em |
| Spine and source labels | 11 | 500 | |


## Spacing, radii, elevation

Spacing: 4, 8, 12, 16, 24, 32, 48. Page padding 32 (16 below 720 px), card padding 24, table cells 8 by 16.

Radii: 12 cards, tables, shelf; 8 buttons, fields, covers; 4 key caps; 3 spines; pills for chips.

Elevation: `--shadow-card` on cards, `--shadow-float` on things that float, `--shadow-cover` on covers.

## Components

- **Top bar.** `--header` ground, hairline below, 64 px high, sticky at the top (`--topbar-height`). Mark and name at the left over the side bar, then the search field (radius 12, Search button inside), Administration and the account.
- **Side bar.** A `nav` labelled "Main", 240 px wide (`--sidebar-width`), sticky under the top bar, scrolling on its own when the window is low. The eight main items, each 40 px high with an icon. Current item: accent tint, a 3 px accent bar at the left, weight 600 and `aria-current`. The Review count is at the right edge. Sub-menus stay under the page title; the side bar marks their parent.
- **Below 900 px.** The side bar is a drawer (`--drawer-width`) opened by a Menu button at the left of the top bar (`aria-expanded`, `aria-controls`). The top bar is 56 px. Below 640 px the name is hidden and Search is an icon.
- **Focus.** Order: skip link, top bar, side bar, content.
- **Cards and tables.** Surface, radius 12, card shadow. Table head on the band, 13 px 600. One row header per row. Below 720 px a table scrolls in its own box, with an edge shadow.
- **Chips.** Pill, 13 px, button border, never wrapped. Selected: `--selected` ground, `--on-selected` text.
- **Buttons.** Primary: accent ground, on-accent text at 600, radius 8, padding 8 by 16. Secondary: surface, button border, ink. Quiet: an underlined link. Destructive: error border and text.
- **Fields.** Surface, field border, radius 8, padding 8 by 12. Tick boxes are native, 18 px in a label and 24 px alone.
- **Text links.** A link or quiet button that stands alone has `padding: 4px 0; margin: -4px 0`, for a 24 px target at the same line height.
- **Status messages.** Saved: success colours with Undo. Note: band. Warning and error: their own ground and border.
- **Covers.** Large placeholder: `--cover` ground, `--on-cover` title at 700, radius 8. A word is never broken: hyphenation first, then an ellipsis.
- **Spines.** On the `--shelf` ground, 20 px wide or more, 3 px corners, 11 px label that ends in an ellipsis inside the spine. The full text and the binding are in the accessible name and the `title`.
- **Links that leave The Library.** A small secondary button with an arrow-out-of-box icon, a `title` and an accessible name that says where it opens.

## Components added on 9 December

- **Cover slip with image** (Home): the slip filled with the cover, title over a short rule, author at the foot. Without an image the slip is white with the binding colour at its left edge.
- **Stand-in cover**: a binding token, corners 3 and 6 px, a hinge at the left, the title between two hairlines, the author at the foot. At 56 px wide three lines replace the words, which stay in the accessible name. No cover: `--sunken` with a dashed outline.
- **Lookup list**: a card for each entry found: name at 600, the reason it matched at 13 px, "Use this entry" as a small secondary button.
- **History list**: ruled rows with no card: date at 13 px, the event, then who and where at 13 px.
- **State stepper**: numbered pills in an ordered list; the current step is a selected pill with `aria-current`.
- **Picked-items bar**: a status region on the accent tint with a 3 px accent bar: count at 600, then small secondary buttons.
- **Drag handle and drop target**: a 24 by 32 px grip. A row under a dragged item has the accent tint and a 2 px accent line at its top. Buttons and a Move to list do the same without dragging.
- **Problem-kind row** (Insight): count at 21 px in a column of 64 px or more, the kind as a link at 600, a line at 13 px, the action at the right.
- **Administration menu**: two rows, each a 200 px label and its links.

## Direction B

Not chosen (decision D21). The boards are kept as a record.
