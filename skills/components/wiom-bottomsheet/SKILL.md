---
name: wiom-bottomsheet
description: >
  Wiom Bottom Sheet — the unified bottom-anchored surface for
  contextual content, picker UX (single / multi-select / action
  menus), success / error / confirm feedback, share targets, and
  short forms. 1 component (set `3022:424`) · 8 sizes (Compact ·
  Half · Expanded · Full · Illustration · Illustration Left ·
  Share · Form) · 6 booleans (Is Modal, Show Handle, Show Title,
  Show Button Group, Show Top Safe Space, Show Bottom Safe Space) ·
  2 Illustration text props (Heading, Subtext). Hosts
  `wiom-list-item` rows for list / picker layouts, `wiom-cta`
  Button Group for the action bar, `wiom-icon-badge` Lg for the
  Illustration tones, and `wiom-input-fields` for the Form variant.
  Replaces the deprecated `wiom-dropdown` menu UX — picker lists
  always open bottom-anchored. Reference for generating Jetpack
  Compose code with `WiomBottomSheet` + `WiomBottomSheetHeader`
  and for instancing the Figma component sets via MCP. Use this
  skill EVERY TIME you place a bottom sheet, modal sheet, picker,
  payment confirmation, success / error feedback sheet, share
  sheet, filter sheet, action menu, or any Figma frame containing
  a drag-handle + content + CTA layout. Trigger on: bottom sheet,
  modal sheet, drawer, option menu, confirm sheet, success sheet,
  error sheet, payment confirm, share sheet, sort sheet, filter
  sheet, picker, instance of 3022:424. Pairs with
  wiom-design-foundations (tokens), wiom-list-item (rows in list
  variants), wiom-cta (Button Group in Action Bar), wiom-icon-badge
  (Illustration Lg badge), wiom-input-fields (Form variant + the
  Dropdown trigger that opens this sheet), wiom-dialog (the
  alternate centered surface for ≤ 4-option pickers), and
  wiom-compose-layout-rules (Modifier discipline).
---

# Wiom Bottom Sheet

Built from Figma file `ZPErh7YU7omdbyy2o268Qo` (Wiom DS V2), component set `3022:424` (Bottom Sheet), component `2993:8` (Bottom Sheet Header), and the `wiom-design-foundations` token set. Hosts `wiom-list-item`, `wiom-cta` Button Group, `wiom-icon-badge`, and `wiom-input-fields` as nested instances.

**1 component set · 8 sizes · 6 booleans · 360 dp width · top corners `radius-xlarge` · `shadow.md` only.**

| Size | Body content | Default Action Bar | Use for |
|---|---|---|---|
| `Compact` | 2 list rows | Visible | Quick contextual menu (≤ 2 actions) · short confirms |
| `Half` | 4 list rows | Visible | Option menu · short picker · filter sheet |
| `Expanded` | 7 list rows | Visible | Standard picker · multi-select |
| `Full` | 7+ rows (scrollable) | Visible | Long lists · T&C · scrollable content |
| `Illustration` | 96 dp icon-badge + heading + subtext (centered) | Visible (Stacked) | Payment confirm · success · error · destructive confirm · celebration |
| `Illustration Left` | 96 dp icon-badge + heading + subtext (left-aligned) | Visible (Stacked) | Compact feedback with image left of text |
| `Share` | Header + sheet action rows (one per target) | Optional | System share · Wiom share affordance |
| `Form` | 1–3 inline `wiom-input-fields` | Visible | Enter PIN · short label · single-step input |

The bottom sheet **owns the surface**: width fill, top radius, shadow, scrim, drag-handle, divider, action bar gutter, safe-space mechanics. It hosts but never re-implements its children — list rows live in `wiom-list-item`, CTAs in `wiom-cta` (via Button Group), the illustration in `wiom-icon-badge` Lg.

---

## 1. Figma — instancing the component

Instance the component set `3022:424` and set `Size`. Strings are **case-sensitive**. Booleans toggle independently.

### Variants — 8 ship sizes

| `Size` | Node | Body anatomy |
|---|---|---|
| `Compact` | `3019:73` | Handle · Header · Divider · 2 list rows · Action Bar |
| `Half` | `3020:124` | Handle · Header · Divider · 4 list rows · Action Bar |
| `Expanded` | `3020:227` | Handle · Header · Divider · 7 list rows · Action Bar |
| `Full` | `3020:371` | Handle · Header · Divider · 7+ rows (scroll) · Action Bar |
| `Illustration` | `3021:403` | Handle · Illustration Block (centered) · Action Bar |
| `Share` | `3090:1365` | Handle · Header · share-target rows (sheet action rows) · optional Action Bar |
| `Illustration Left` | `3091:1379` | Handle · Illustration Block (left-aligned) · Action Bar |
| `Form` | `3092:1391` | Handle · Header · 1–3 input fields · Action Bar |

### Properties (apply per instance)

| Property | Type | Default | Applies to | Purpose |
|---|---|---|---|---|
| `Is Modal` | Boolean | `false` | All | Reveals the `overlay.scrim` (rgba #161021 @ 50%) above the sheet — required for commit moments |
| `Show Handle` | Boolean | `true` | All | Reveals the 32 × 4 dp drag indicator in its 8 dp-padded container |
| `Show Title` | Boolean | `true` | All except Illustration · Illustration Left | Reveals the Header instance + 1 dp divider below it |
| `Show Button Group` | Boolean | `true` | All | Reveals the Action Bar (Button Group + 16 dp gutters) |
| `Show Top Safe Space` | Boolean | `true` | All | Reveals 16 dp spacer between Handle and Header / content. **V2 ships this `true` by default** (V1 was `false`) |
| `Show Bottom Safe Space` | Boolean | `false` | All | Reveals 16 dp spacer below Action Bar / content (use when `Show Button Group = false`) |
| `Heading` | Text | `"Heading"` | Illustration · Illustration Left | Centered (or left-aligned) headline — `type.heading.md` |
| `Subtext` | Text | `"Description…"` | Illustration · Illustration Left | Supporting copy below heading — `type.body.md` |

### Bottom Sheet Header — `2993:8` (sub-component)

The Header is a **single** component (no variants); slots are toggled via booleans. Defaults match the most common case (title-only, no icon, no trailing action).

| Property | Type | Default | Purpose |
|---|---|---|---|
| `Show Leading Icon` | Boolean | `false` | Reveals a 24 dp leading icon (instance-swappable) — used for back-arrow nav, branded icon, or contextual cue |
| `Show Title` | Boolean | `true` | Reveals the Title text — `type.heading.md`, `text.default` |
| `Show Subtitle` | Boolean | `false` | Reveals the Subtitle below Title — `type.body.sm`, `text.subtle` |
| `Show Trailing Action` | Boolean | `false` | Reveals a trailing label-only action (e.g. "Clear all") — `type.label.md`, `text.brand` |
| `Title` | Text | `"Title"` | The headline string |
| `Subtitle` | Text | `"Subtitle description"` | The supporting line |
| `Trailing Action Label` | Text | `"Action"` | The trailing action's text |
| `Leading Icon` | Instance swap | `arrow_back` (24 dp) | Swap to any 24 dp icon from the Foundation/icons library |

### Bubbled-up nested-instance properties

For list / picker / form variants, the nested children expose their own variants on the bottom-sheet instance properties panel:

| Slot | Bubbled props |
|---|---|
| Header (always present except Illustration variants) | All header booleans + text + leading-icon swap (above) |
| Action Bar → Button Group | `Count` (1 / 2 / 3) · `Layout` (Side by side / Stacked) · per-CTA Type swap (Primary / Secondary / Tertiary / Destructive / Pre-booking / Acknowledge) — see `wiom-cta` |
| List rows (Compact / Half / Expanded / Full) | Pickers: per-row `wiom-list-item` Type + booleans. Action menus / Share: sheet action rows (rule 7) |
| Illustration Block badge (Illustration · Illustration Left) | Glyph (instance swap). **Tone is not bubbled in Figma** — Figma ships Neutral (`bg.brand.subtle` + `icon.brand`); in code the `WiomBottomSheet` `illustrationTone` parameter resolves to a `WiomIconBadgeTone` |
| Form fields (Form variant) | Per-field `wiom-input-fields` Type / State / Has Helper / Has Trailing Icon |

### Code enum ↔ Figma variant string

| Kotlin | Figma `Size` value |
|---|---|
| `WiomBottomSheetSize.Compact` | `Compact` |
| `WiomBottomSheetSize.Half` | `Half` |
| `WiomBottomSheetSize.Expanded` | `Expanded` |
| `WiomBottomSheetSize.Full` | `Full` |
| `WiomBottomSheetSize.Illustration` | `Illustration` |
| `WiomBottomSheetSize.IllustrationLeft` | `Illustration Left` *(case-sensitive — capitalised, with space)* |
| `WiomBottomSheetSize.Share` | `Share` |
| `WiomBottomSheetSize.Form` | `Form` |

---

## 2. Anatomy

### List layout (Compact / Half / Expanded / Full · Form · Share)

```
┌──────────────────────── 360 dp wide · hugs height ─────────────────────────┐
│  [Scrim — overlay.scrim 50% · only when Is Modal = true]                         │
└──────────────────────────────────────────────────────────────────────────────┘
┌──────── Sheet Surface · bg.default · radius-xlarge top · shadow.md ─────────┐
│                                                                              │
│        ▬▬▬▬   ←  Handle (32 × 4 dp · stroke.strong fill · radius-full)       │
│                  ↑ wrapped in 8 dp top + 8 dp bottom padding                 │
│                                                                              │
│  [16 dp Top Safe Space — when Show Top Safe Space = true]                   │
│                                                                              │
│  Title (type.heading.md)                                                     │   ← Header
│  Subtitle (type.body.sm) — when Show Subtitle = true                         │     padding 8T 16R 16B 16L
│                                                                              │
│  ───────────────────────────── 1 dp · stroke.subtle ─────────────────────── │   ← Divider (when Title shown)
│                                                                              │
│  ●Lead    Primary text                                       ●chev          │   ← list rows · 48 dp min-height each
│           Secondary text                                                     │
│  ●Lead    Primary text                                       ●chev          │
│           Secondary text                                                     │
│                                                                              │
│  [48 dp space — Content's pb-48 · loose gap before action bar]              │
│                                                                              │
│  [px-16 px-16] ┌───── Cancel ─────┐ ┌────── Apply ──────┐  [16 dp Bottom]   │   ← Action Bar
│                └──────────────────┘ └───────────────────┘                    │     pb-16 px-16 · no top pad
│                                                                              │
│  [16 dp Bottom Safe Space — when Show Bottom Safe Space = true]             │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Illustration layout (Illustration · Illustration Left)

```
┌──────── Sheet Surface · bg.default · radius-xlarge top · shadow.md ─────────┐
│        ▬▬▬▬   ← Handle                                                       │
│                                                                              │
│  [16 dp Top Safe Space]                                                      │
│                                                                              │
│  ┌──── Illustration Block · pt-16 · pb-48 · px-16 · gap-24 ────────────┐    │
│  │                                                                      │    │
│  │                          ╭──────╮                                    │    │
│  │                          │  ●   │  ← WiomIconBadge Lg (96 dp)        │    │
│  │                          ╰──────╯     tone-swappable (per §5)        │    │
│  │                                                                      │    │
│  │                  Heading (type.heading.md, centered)                 │    │
│  │                  ↑ gap-12 ↓                                          │    │
│  │                  Subtext (type.body.md, text.subtle, centered)       │    │
│  │                                                                      │    │
│  └──────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  [px-16 px-16] ┌────────── Pay now ──────────┐         [pb-16]              │
│                └─────────────────────────────┘                               │   ← Action Bar (Stacked default)
│                ┌────────── Cancel ───────────┐                               │     for Illustration variants
│                └─────────────────────────────┘                               │
└──────────────────────────────────────────────────────────────────────────────┘
```

`Illustration Left` swaps the Illustration Block to `Row` layout (badge left, text right, `Alignment.Start` instead of centered).

### Bottom Sheet Header anatomy

```
┌──────── Header · padding 8T · 16R · 16B · 16L · gap-12 ─────────────────────┐
│                                                                              │
│  ●Lead   Title (type.heading.md, text.default)                  Action      │
│  24 dp   ↓ space-4 ↓                                            (label.md   │
│  (when   Subtitle (type.body.sm, text.subtle)                    text.brand)│
│   shown) (when shown)                                           (when shown)│
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Slot | Value |
|---|---|
| Sheet width | 360 dp (in Figma) — `fillMaxWidth()` in code |
| Sheet shape | top corners `radius-xlarge` (24 dp) · bottom corners 0 |
| Sheet shadow | `shadow.md` (drop-shadow · y=2 · blur=6 · #00000026) — **no border** |
| Handle indicator | 32 × 4 dp · `stroke.strong` fill · `radius-full` · 8 dp top + 8 dp bottom padding |
| Top Safe Space | 16 dp (when shown) — V2 default `true` |
| Header outer padding | `8T · 16R · 16B · 16L` · slot gap `space-12` |
| Header text gap (title→subtitle) | `space-4` |
| Divider | 1 dp · `stroke.subtle` · full-width (only when Header shown) |
| List row content padding | inherits from `wiom-list-item` (16 dp all sides per row) |
| Content → Action Bar gap | `space-48` (Content's `pb-48`). **Not 24 dp** — V2 ships 48 dp |
| Action Bar | `pb-16 · px-16 · pt-0` (no top padding — Content's pb-48 is the gap) |
| Action Bar inner | `wiom-cta` Button Group (`Count` / `Layout` per recipe) — 328 dp wide, 12 dp inter-CTA gap |
| Bottom Safe Space | 16 dp (when shown) |
| Illustration Block | `pt-16 · pb-48 · px-16` · gap-24 between badge and text · gap-12 between heading and subtext |
| Illustration badge | 96 × 96 dp `WiomIconBadge.Lg` — tone via `WiomIconBadgeTone` (per `wiom-icon-badge`) |

---

## 3. Surface contract — sheet owns the surface

The bottom sheet **owns the surface** as a self-contained bottom-anchored panel: top-radius, drop shadow, scrim, drag handle, optional header + divider, content area, action bar gutters, safe spaces. Children render their own atoms; the sheet supplies the rest.

### What this means in code

- `Modifier.fillMaxWidth()` on the sheet root (`360 dp` in Figma; in code the device viewport drives it).
- **Top corners only:** `RoundedCornerShape(topStart = 24.dp, topEnd = 24.dp)`. Bottom corners are 0 — the sheet anchors flush to the screen edge.
- **`shadow.md` only — no border.** Foundations rule: shadow XOR border. The sheet has shadow; the surface contains the surface.
- **List rows are end-to-end inside the sheet.** Don't add horizontal padding around the list — `wiom-list-item` already owns its 16 dp inner gutter.
- **The Action Bar's Button Group is centered and 328 dp wide** (per `wiom-cta` Button Group). The 16 dp horizontal padding on Action Bar provides the gutter; the Button Group fills inside.
- **Drag handle is the dismiss affordance.** Don't add a close (X) button. The handle + scrim tap (Modal) + back press cover all dismiss paths.
- **No top border on Action Bar.** The 48 dp Content `pb-48` is the loose-gap separator. A border would be redundant clutter.

### Safe Space pairing (Figma `visible` has no NOT operator)

Figma's `visible` binding is direct-state only — `Show Top Safe Space` and `Show Bottom Safe Space` cannot auto-mirror `Show Title` / `Show Button Group`. They are **paired booleans** designers toggle together.

| Intent | Booleans |
|---|---|
| Default (with title + Button Group) | All defaults — `Show Top Safe Space = true`, the rest as listed |
| Hide title with breathing room | `Show Title = false` + keep `Show Top Safe Space = true` |
| Hide Button Group with safe area | `Show Button Group = false` + `Show Bottom Safe Space = true` |
| Bare list (no header, no CTAs) | `Show Title = false` + `Show Button Group = false` + both safe spaces `true` |

> Document the Top / Bottom Safe Space pairing on Figma Dev Mode handoff. In Compose, system insets cover this for free — see §7.

### Scrim ownership

In Figma, `Is Modal = true` reveals the scrim. In code the component has no scrim: the host owns it (§7).
- The scrim fills the viewport above the sheet (`overlay.scrim` = #161021 @ 50%): the host's `scrimColor`.
- Tap-to-dismiss is the user contract: the host's `onDismissRequest` handles scrim taps, drag down and back press.
- It gets no shadow or radius; it is a flat colour pane.

`Is Modal = false` (Standard): no scrim (`scrimColor = Color.Transparent`); the background stays interactive. Use only for non-commit content (e.g. inline help, action sheet over a feed).

---

## 4. Sizes — when to use what

| Size | Sheet height | Picks |
|---|---|---|
| `Compact` | min 240 dp (~30 % of screen) | ≤ 2 quick actions · single-row confirm |
| `Half` | min 400 dp (~50 %) | 3–4 options · short picker · filter sheet |
| `Expanded` | min 600 dp (~75 %) | 5+ options with CTAs · multi-select |
| `Full` | fills to the 92 % cap (scrollable) | Long lists · T&C · search-header pickers |
| `Illustration` | ~300 dp (hug) | Centered visual feedback (success / error / pay confirm / celebration) |
| `Illustration Left` | ~300 dp (hug) | Compact feedback with image left of text |
| `Share` | hug | System share · Wiom share affordance (header + action rows) |
| `Form` | ~400 dp (hug) | 1–3 inline inputs (PIN / short label / single-step input) |

> Heights are **minimums** (the sheet grows with content up to the cap), as shipped (`WiomBottomSheet.kt:128-141`). Aligned with the shipped library and iOS skills, 26 Nov 2026.

### Pick the right surface — Bottom Sheet is one of five

Bottom Sheet is heavyweight (scrim + drag handle + tall surface). For Wiom users on budget Android, it's the right call for thumb-reach picker UX and trust-heavy commit moments — not the default for everything. Industry standard (Material 3) plus the Wiom context (mobile-first, bilingual, low cognitive load, trust-heavy payment moments) tilts each case to a specific surface:

| Moment | Surface | Why this surface |
|---|---|---|
| Non-essential acknowledgment — "Saved", "Copied", "Sent", "Settings updated" · 1–3 s auto-dismiss · optional Undo | **Toast** (`wiom-toast`) | Non-blocking; thumb stays put. Reserve for moments where missing the message causes no harm. **Don't use Toast for money / payment outcomes** — Wiom users (trust-heavy, low/mid-income) need a confirmable receipt, not a 3-second flash |
| Payment / recharge / refund outcome — "Recharge successful", "Payment failed" | **Bottom Sheet** · Illustration · Modal *(Positive / Critical tone)* — or **Full Screen** receipt for end-of-flow | Money moments need a confirmable surface with amount, plan, date, and an explicit "Done" / "Retry" CTA — not a transient toast |
| Inline error on a single input field | **Field error state** (`wiom-input-fields`) | Lives next to the cause — no surface change needed |
| Instant-apply binary setting / single-row toggle | **Inline list row** (`wiom-list-item` Switch) | Settings that take effect immediately don't warrant a modal interruption |
| Tooltip · contextual hint | **Tooltip** | Lightweight; dismissed on next tap |
| Short critical confirm — ≤ 1 line text · ≤ 2 short CTAs · no visual | **Dialog** (`wiom-dialog`) | Centered halt reads as "stop and decide" — fits "Discard changes?" |
| ≤ 4-option select with simple commit | **Dialog Selection** (`wiom-dialog`) | Forbids scroll; keeps the moment short. Bottom Sheet is overkill |
| Critical alert blocking all interaction | **Dialog** | Centered halt; no escape until dismissed |
| Picker triggered from a Dropdown field (always) | **Bottom Sheet** · Half / Expanded / Full | Bottom-anchored; thumb-reach friendly; canonical Material picker pattern |
| Action menu of 3+ contextual actions | **Bottom Sheet** · Compact / Half | Easier to tap than a centered popover; mobile-first |
| Multi-select with Apply / Cancel | **Bottom Sheet** · Expanded + Apply CTA | Apply-or-revert commit pattern; rows scroll |
| Confirm an action where the illustration is load-bearing or the subtext is multi-line | **Bottom Sheet** · Illustration · Modal | Wiom payment / delete moments — trust-heavy; illustration + body.md subtext carry weight a Dialog can't |
| Feedback that needs acknowledgment or an action — "Payment failed — Retry" | **Bottom Sheet** · Illustration · Modal | More than a Toast can carry; visual + multi-line subtext + CTA |
| Single-step input — PIN / short label tied to a field or button | **Bottom Sheet** · Form | Bottom-anchored; keeps the calling context behind the scrim |
| Long form · multi-step flow — signup · KYC · plan upgrade | **Full screen** | Bottom Sheet feels cramped on budget Android — full screen gives steps room, supports back-nav, and survives keyboard push-up |
| Detail · read page — T&C · plan details · FAQ | **Full screen** | Long scrollable content belongs on its own screen, not a sheet |
| Search experience with > 20 results | **Full screen** with search header | Sheet `Full` works up to ~20 rows; beyond that, full screen with system back |

### Decision logic — `Is Modal`

| Context | `Is Modal` |
|---|---|
| User may keep interacting with background content | `false` (Standard) |
| Requires user attention before continuing | `true` (Modal) |
| Payment / delete / consent (commit moment) | `true` (Modal — always) |
| Picker triggered from a field (commit moment) | `true` (Modal — always) |

---

## 5. Tokens

All tokens are **element-first**. Don't reference raw hex.

### Sheet surface

| Slot | Token |
|---|---|
| Sheet fill | `bg.default` (#FAF9FC) |
| Top corner radius | `radius-xlarge` (24 dp) |
| Bottom corner radius | 0 (anchors flush) |
| Shadow | `shadow.md` (drop-shadow · y=2 · blur=6 · #00000026) — no border |
| Scrim fill (`Is Modal = true`) | `overlay.scrim` (#161021 @ 50%) |
| Sheet width | `fillMaxWidth()` (360 dp in Figma) |

### Handle

| Slot | Token |
|---|---|
| Indicator | 32 × 4 dp · `stroke.strong` (#473F55) · `radius-full` |
| Handle outer padding | 8 dp top + 8 dp bottom |

### Header

| Slot | Token |
|---|---|
| Outer padding | `8T · 16R · 16B · 16L` |
| Slot gap (icon ↔ text ↔ trailing action) | `space-12` |
| Title style / colour | `type.heading.md` (20/28 Bold) · `text.default` (#161021) |
| Subtitle style / colour | `type.body.sm` (12/16) · `text.subtle` (#5C5570) |
| Title → Subtitle gap | `space-4` |
| Trailing action style / colour | `type.label.md` (14/20 SemiBold) · `text.brand` (#D9008D) — acts as a link |
| Leading icon | 24 dp `ImageVector` · `icon.action` (#352D42), as coded |

### Divider (only when Header shown)

| Slot | Token |
|---|---|
| Thickness | 1 dp |
| Fill | `stroke.subtle` (#D7D3E0) |
| Width | full-bleed (no horizontal margin) |

### Content / Action Bar gap

| Slot | Token |
|---|---|
| Content `pb` (Content → Action Bar) | `space-48` (48 dp) — V2 ship value |
| Action Bar padding | `pb-16 · px-16 · pt-0` |
| Action Bar Button Group width | 328 dp (per `wiom-cta` Button Group) |
| Action Bar Button Group gap | `space-12` (12 dp inter-CTA, inherited) |
| Action Bar background | transparent · **no top border** |

### Top / Bottom Safe Space

| Slot | Token |
|---|---|
| Top Safe Space height | 16 dp (when `Show Top Safe Space = true`) |
| Bottom Safe Space height | 16 dp (when `Show Bottom Safe Space = true`) |

### Illustration Block (Illustration · Illustration Left)

| Slot | Token |
|---|---|
| Block padding | `pt-16 · pb-48 · px-16` |
| Badge → Text gap | `space-24` |
| Heading style / colour | `type.heading.md` (20/28 Bold) · `text.default` |
| Subtext style / colour | `type.body.md` (14/20 Regular) · `text.subtle` |
| Heading → Subtext gap | `space-12` |
| Badge | `WiomIconBadge.Lg` (96 dp) — tone resolves to `bg.{tone}.subtle` + `icon.{tone}` (per `wiom-icon-badge` §5) |

### Illustration tones (semantic)

| Tone | Map (per `wiom-icon-badge`) | Use for |
|---|---|---|
| `Brand` (Figma default) | `bg.brand.subtle` + `icon.brand` | Tips · announcements · first-run celebrations · neutral-positive |
| `Positive` | `bg.positive.subtle` + `icon.positive` | Payment success · activation success · verification done |
| `Critical` | `bg.critical.subtle` + `icon.critical` | Payment failure · network error · permission denied · destructive confirmation |
| `Warning` | `bg.warning.subtle` + `text.onWarning` (#372902, dark) | Low balance · expiring plan · permission required |
| `Info` | `bg.info.subtle` + `icon.info` | Explanatory feedback · neutral status changes |

> Old skill called the brand tone "Neutral" and used a `bg.selected` (#FFCCED) fill. V2 ship uses `bg.selected` literally on the Figma node — but the canonical tone in code is `Brand` (`bg.brand.subtle` + `icon.brand`), which renders the same pink family. Always go through `WiomIconBadge` instead of replicating the badge inline.

---

## 6. Universal rules

1. **Width is `fillMaxWidth()` · top corners only `radius-xlarge`.** No horizontal margin; bottom corners are always 0 — the sheet anchors flush to the screen edge.
2. **`shadow.md` only — never a border.** Foundations rule: shadow XOR border. Don't add `Modifier.border` to the sheet.
3. **Drag handle is the dismiss affordance.** Don't add a close (X) or back button. Handle + scrim tap (Modal) + back press cover all paths; the host wires them (§7).
   **The handle follows the app:** the CSP app and this component draw 32 × 4; the customer app's sheets draw 120 × 4 (`NightRechargeBottomSheet.kt`). A new sheet uses its own app's handle (design-system owner, 24 Dec 2026).
4. **No top border on Action Bar.** Content's 48 dp `pb` provides the loose gap; a border is redundant clutter.
5. **Action Bar always uses Button Group from `wiom-cta`.** Never hand-roll buttons inside the action bar — use the Button Group instance and configure `Count` / `Layout` per recipe.
6. **Header is composable.** Always instance `WiomBottomSheetHeader` — don't recreate the header markup inline. The sheet supplies title / subtitle / leading icon / trailing action through the Header's booleans.
7. **Two row kinds.** Radio / checkbox pickers and multi-select use `wiom-list-item` (16 dp gutter, selection-control nesting). **Action menus and Share** use `WiomListItemNavigation` rows (`wiom-list-item`) with a leading icon. The code has no sheet-specific action row; an earlier draft named one (`WiomBottomSheetListItem`) that was never shipped (removed 24 Dec 2026).
8. **Illustration badge is `wiom-icon-badge` Lg.** Tone-swappable via `WiomIconBadgeTone`. Don't replicate a circle + glyph inline.
9. **Pair Safe Space with the absent neighbour.** When `Show Title = false` keep `Show Top Safe Space = true`. When `Show Button Group = false` flip `Show Bottom Safe Space = true`. Figma's `visible` binding can't auto-mirror.
10. **`Is Modal = true` for commit moments.** Pickers, payment confirms, deletes, consent — always Modal. Standard sheets are for non-commit, ambient content only.
11. **Illustration tones are semantic.** Match the message: Positive for wins, Critical for failures, Warning for permission required, Info for explanations, Brand for neutral / celebratory.
12. **Never nest a bottom sheet inside a bottom sheet.** If a flow needs a follow-up sheet, dismiss the first then present the second. Hand off through the host's `onDismissRequest` and state.
13. **Don't put more than 7 rows in Expanded / Full without scroll.** Scrollable content lives in `Full`; `Expanded` is the upper bound for non-scrolling lists.
14. **Tokens only — element-first.** No raw hex. No legacy `colors.surface.*` / `colors.bg.brand.subtle` namespaces; use `Wiom.bg.default` / `Wiom.text.subtle` / `Wiom.stroke.subtle`.
15. **Use the lightest surface that fits the moment — but not lighter.** Bottom Sheet is heavyweight; Toast is the opposite extreme — and both can be misused. For Wiom users on budget Android, the rough hierarchy: **Toast** for non-essential acknowledgments only ("Saved", "Copied", "Sent"); **inline UI** for instant-apply settings; **Dialog** for short halts; **Bottom Sheet** for picker UX, action menus, multi-select commits, illustration-load-bearing confirms, single-step picker inputs; **Full Screen** for long forms, multi-step flows, detail pages, and end-of-flow money receipts. **Money moments never go to Toast** — recharges, refunds, payment failures, security alerts need a confirmable surface (Bottom Sheet Illustration or Full Screen receipt). The §4 table maps every common moment.

---

## 7. Compose API + code

As shipped in the CSP app's `core/designsystem` (`component/WiomBottomSheet.kt`). Where this section and the code
disagree, the code wins (design-system owner, 24 Dec 2026).

### What the component owns, and what the host owns

`WiomBottomSheet` is **the surface only**: full width, `radius-xlarge` top corners, `shadow.md`, `bg.default`, the
32 × 4 handle, the 16 dp safe spaces, the header divider, the 48 dp gap above the buttons and the navigation-bar
inset. It has **no scrim, no dismiss and no animation**. The screen that shows it is the host and owns those: put the
surface inside Material 3 `ModalBottomSheet` (the scrim, drag, back press and `onDismissRequest`), with the host's own
container and handle turned off so they are not drawn twice.

`size` names the Figma variant; it does not set a height. The content decides the height.

### Public API

```kotlin
enum class WiomBottomSheetSize {
    Compact, Half, Expanded, Full,
    Illustration, IllustrationLeft, Share, Form,
}

@Composable
fun WiomBottomSheet(
    modifier: Modifier = Modifier,
    size: WiomBottomSheetSize = WiomBottomSheetSize.Half,
    showHandle: Boolean = true,
    showTopSafeSpace: Boolean = true,        // V2 default
    showBottomSafeSpace: Boolean = true,
    header: (@Composable () -> Unit)? = null,   // typically WiomBottomSheetHeader(…); a 1 dp divider follows it
    buttons: (@Composable () -> Unit)? = null,  // typically WiomButtonGroup { … }; 48 dp above, 16 dp sides and bottom
    content: @Composable () -> Unit,
)

@Composable
fun WiomBottomSheetHeader(
    title: String,
    modifier: Modifier = Modifier,
    subtitle: String? = null,
    leadingIcon: ImageVector? = null,          // 24 dp, tinted icon.action
    onLeadingClick: (() -> Unit)? = null,
    trailingActionLabel: String? = null,       // type.label.md · text.brand ("Clear all")
    onTrailingActionClick: (() -> Unit)? = null,
    trailing: (@Composable () -> Unit)? = null,
)

// The Illustration block (96 dp WiomIconBadge Lg over heading + subtext), placed as the sheet's content.
@Composable
fun WiomBottomSheetIllustration(
    icon: ImageVector,
    heading: String,
    modifier: Modifier = Modifier,
    subtext: String? = null,
    tone: WiomIconBadgeTone = WiomIconBadgeTone.Positive,
    leftAligned: Boolean = false,              // true = Illustration Left
)
```

### The surface, as shipped

```kotlin
Column(
    modifier = modifier
        .fillMaxWidth()
        .shadow(elevation = WiomShadow.md, shape = RoundedCornerShape(topStart = WiomRadius.xlarge, topEnd = WiomRadius.xlarge))
        .background(color = WiomColors.bgDefault, shape = RoundedCornerShape(topStart = WiomRadius.xlarge, topEnd = WiomRadius.xlarge))
        .navigationBarsPadding(),                                    // owns the inset; do not re-apply outside
) {
    if (showHandle) {
        Box(Modifier.fillMaxWidth().padding(vertical = WiomSpacing.s8), contentAlignment = Alignment.Center) {
            Box(Modifier.width(32.dp).height(4.dp).background(WiomColors.strokeStrong, CircleShape))
        }
    }
    if (showTopSafeSpace) Box(Modifier.height(16.dp))
    header?.let {
        it()
        Box(Modifier.fillMaxWidth().height(WiomStroke.small).background(WiomColors.strokeSubtle))   // divider
    }
    Box(Modifier.fillMaxWidth()) { content() }
    buttons?.let {
        Box(Modifier.height(WiomSpacing.s48))                         // 48 dp clear above the buttons
        Box(Modifier.fillMaxWidth().padding(start = WiomSpacing.s16, end = WiomSpacing.s16, bottom = WiomSpacing.s16)) { it() }
    }
    if (showBottomSafeSpace) Box(Modifier.height(16.dp))
}
```

### Hosting it (scrim and dismiss)

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun LanguageSheet(visible: Boolean, onDismiss: () -> Unit, content: @Composable () -> Unit) {
    if (!visible) return
    ModalBottomSheet(
        onDismissRequest = onDismiss,                 // scrim tap, drag down, back press
        sheetState = rememberModalBottomSheetState(skipPartiallyExpanded = true),
        scrimColor = WiomColors.overlayScrim,         // #161021 at 50%; Color.Transparent for a Standard sheet
        containerColor = Color.Transparent,           // WiomBottomSheet draws the surface
        dragHandle = null,                            // WiomBottomSheet draws the handle
    ) {
        content()                                     // a WiomBottomSheet(…) call
    }
}
```

The customer app does not use this component today: its sheets are built per feature (see
`wiom-design-foundations/references/shipped-apps.md`). A new customer sheet follows that app's look, including its
120 × 4 handle.

### Common mistake → fix

```kotlin
// ❌ WRONG: raw Material sheet with its own surface, raw colours, a hand-rolled header, an X button, a raw Button.
ModalBottomSheet(onDismissRequest = onClose, containerColor = Color(0xFFFAF9FC), shape = RoundedCornerShape(24.dp)) {
    Row {
        Text("Choose plan", fontSize = 20.sp, fontWeight = FontWeight.Bold)
        IconButton(onClick = onClose) { Icon(Icons.Default.Close, null) }   // banned: the handle is the dismiss
    }
    Button(onClick = onApply) { Text("Apply") }                             // banned: use WiomButtonGroup
}

// ✅ RIGHT: the host gives scrim and dismiss; WiomBottomSheet gives the surface; Wiom* parts fill it.
ModalBottomSheet(
    onDismissRequest = onClose,
    scrimColor = WiomColors.overlayScrim,
    containerColor = Color.Transparent,
    dragHandle = null,
) {
    WiomBottomSheet(
        size = WiomBottomSheetSize.Expanded,
        header = { WiomBottomSheetHeader(title = "प्लान चुनें", subtitle = "3 तक चुनें") },
        buttons = {
            WiomButtonGroup(layout = WiomButtonGroupLayout.SideBySide) {
                WiomButton("रद्द करें", onClose, Modifier.weight(1f), type = WiomButtonType.Secondary)
                WiomButton("लागू करें", onApply, Modifier.weight(1f))
            }
        },
    ) {
        Column {
            plans.forEach { plan ->
                WiomListItemCheckbox(
                    primary = plan.name,
                    secondary = "₹${plan.price} / महीना",
                    checked = picked[plan.id] == true,
                    onCheckedChange = { picked[plan.id] = it },
                )
            }
        }
    }
}
```

---

## 8. Recipes

Each recipe is the content of a host (`ModalBottomSheet` with `scrimColor = WiomColors.overlayScrim`,
`containerColor = Color.Transparent`, `dragHandle = null`, as in §7). Only the `WiomBottomSheet` call is shown.

### Single-select picker (Radio · Half / Expanded)

The canonical replacement for the deprecated `wiom-dropdown` menu UX. Picker lists always open bottom-anchored.
Tapping a row commits and closes the sheet, so there are no buttons.

```kotlin
WiomBottomSheet(
    size = WiomBottomSheetSize.Half,
    header = { WiomBottomSheetHeader(title = "भाषा चुनें") },
) {
    Column {
        languages.forEachIndexed { i, lang ->
            WiomListItemRadio(lang, selected = i == pickedIndex, onSelect = { pickedIndex = i; onDismiss() })
        }
    }
}
```

### Multi-select picker (Checkbox · Expanded + one button)

Keep a draft copy; the host's `onDismissRequest` throws the draft away, the button keeps it.

```kotlin
WiomBottomSheet(
    size = WiomBottomSheetSize.Expanded,
    header = { WiomBottomSheetHeader(title = "सूचना कैसे मिले", subtitle = "3 तक चुनें") },
    buttons = {
        WiomButtonGroup { WiomButton("लागू करें", { confirmed.putAll(draft); onDismiss() }, Modifier.buttonSlot) }
    },
) {
    Column {
        channels.forEach { channel ->
            WiomListItemCheckbox(channel, checked = draft[channel] == true, onCheckedChange = { draft[channel] = it })
        }
    }
}
```

### Action menu (no selection state · Compact / Half)

Action rows are `WiomListItemNavigation` rows (`wiom-list-item`); there is no sheet-specific row in the code.

```kotlin
WiomBottomSheet(size = WiomBottomSheetSize.Compact, header = { WiomBottomSheetHeader(title = "क्या करना है?") }) {
    Column {
        WiomListItemNavigation("बदलें", onClick = { onEdit(); onDismiss() }, leadingIcon = Icons.Rounded.Edit)
        WiomListItemNavigation("शेयर करें", onClick = { onShare(); onDismiss() }, leadingIcon = Icons.Rounded.Share)
        WiomListItemNavigation("डिलीट करें", onClick = { onDelete(); onDismiss() }, leadingIcon = Icons.Rounded.Delete)
    }
}
```

### Payment confirmation (Illustration · Modal)

```kotlin
WiomBottomSheet(
    size = WiomBottomSheetSize.Illustration,
    buttons = {
        WiomButtonGroup {
            WiomButton("₹299 भरें", onPay, Modifier.buttonSlot)
            WiomButton("रद्द करें", onDismiss, Modifier.buttonSlot, type = WiomButtonType.Secondary)
        }
    },
) {
    WiomBottomSheetIllustration(
        icon = Icons.Rounded.Payments,
        heading = "₹299 भरें?",
        subtext = "प्लान A का महीने का रिचार्ज। पैसे आपके UPI से कटेंगे।",
        tone = WiomIconBadgeTone.Brand,
    )
}
```

### Other Illustration tones at a glance

The Illustration block is one API; tone, glyph, heading and buttons together signal the moment. Match the tone to the
message (§6 rule 11):

| Moment | `tone` | Glyph | Heading + buttons |
|---|---|---|---|
| Payment success | `Positive` | `Icons.Rounded.CheckCircle` | "Payment successful" · 1 Primary "Done" |
| Payment failure | `Critical` | `Icons.Rounded.Error` | "Payment failed" · side by side · Secondary "Cancel" + Primary "Retry" |
| Destructive confirm | `Critical` | `Icons.Rounded.Delete` | "Delete account?" · stacked · **Destructive** "Delete" + Secondary "Cancel" |
| Permission required | `Warning` | `Icons.Rounded.Warning` | "Allow location?" · stacked · Primary "Allow" + Secondary "Not now" |
| Explanatory feedback | `Info` | `Icons.Rounded.Info` | "How auto-pay works" · 1 Primary "Got it" |

### Filter sheet (Half · Modal · Header + Trailing "Clear all")

```kotlin
WiomBottomSheet(
    size = WiomBottomSheetSize.Half,
    header = {
        WiomBottomSheetHeader(
            title = "प्लान छाँटें",
            subtitle = "$activeCount फ़िल्टर लगे हैं",
            trailingActionLabel = "सब हटाएं",
            onTrailingActionClick = onClearAll,
        )
    },
    buttons = {
        WiomButtonGroup(layout = WiomButtonGroupLayout.SideBySide) {
            WiomButton("रद्द करें", onCancel, Modifier.weight(1f), type = WiomButtonType.Secondary)
            WiomButton("लागू करें", onApply, Modifier.weight(1f))
        }
    },
) {
    Column {
        filters.forEach { f -> WiomListItemCheckbox(f.label, checked = f.active, onCheckedChange = { f.active = it }) }
    }
}
```

### Search-header picker (Full · long lists)

For lists of more than 10 items, use `Full` and put a search field under the header. Rows filter live as the user
types. Make the content scroll (`LazyColumn`).

```kotlin
WiomBottomSheet(
    size = WiomBottomSheetSize.Full,
    header = {
        Column {
            WiomBottomSheetHeader(title = "शहर चुनें")
            // A wiom-input-fields Search field, 16 dp sides.
        }
    },
) {
    LazyColumn {
        items(cities.filter { it.contains(query, ignoreCase = true) }) { city ->
            WiomListItemRadio(city, selected = city == picked, onSelect = { picked = city; onDismiss() })
        }
    }
}
```

---

## 9. Anti-patterns

(Universal rules in §6 cover the bans. Listed here are extras.)

- ❌ Adding a close (X) button on the sheet — drag handle + scrim + back press is the dismiss contract.
- ❌ Adding `Modifier.border` / `Modifier.shadow.xl` to the sheet surface — `shadow.md` only.
- ❌ Bottom corners with radius > 0 — sheet anchors flush to the screen edge.
- ❌ `Modifier.padding(bottom = …)` instead of `navigationBarsPadding()` for bottom safe area in Compose — system insets are the source of truth.
- ❌ Hand-rolled buttons inside the Action Bar — always `WiomButtonGroup`.
- ❌ Hand-rolled rows inside the body — always `WiomListItem` (or its type helpers).
- ❌ Hand-rolled circle + glyph for the Illustration badge — always `WiomIconBadge.Lg`.
- ❌ Hand-rolled header markup — always `WiomBottomSheetHeader`.
- ❌ `Is Modal = false` for picker / commit moments — pickers, payment, delete, consent must be Modal.
- ❌ Nesting a bottom sheet inside another bottom sheet — dismiss the first, then present the second.
- ❌ More than 7 rows in `Expanded` without scroll — use `Full` for scrollable lists.
- ❌ 3-side-by-side Button Group with a Primary CTA inside the Action Bar — the 101 dp slot collapses hierarchy. Use `Stacked` for `Count = 3` (per `wiom-cta`).
- ❌ Tone mismatch on Illustration — Positive tone with "Payment Failed" heading, Critical tone with "Welcome", etc.
- ❌ Pre-checking consent inside a sheet picker — checkboxes start unchecked (per `wiom-selection-controls`).

---

## 10. Figma traceability

File: `ZPErh7YU7omdbyy2o268Qo`. Bottom Sheet canvas: `3118:7650` (Section 1). Component set: `3022:424`. Header sub-component: `2993:8`.
Re-pull `get_variable_defs` on `3022:424` if foundations token names change.

| Node | Variant / component |
|---|---|
| `3022:424` | Bottom Sheet component set — 8 ship sizes |
| `3019:73` | Size = Compact |
| `3020:124` | Size = Half |
| `3020:227` | Size = Expanded |
| `3020:371` | Size = Full |
| `3021:403` | Size = Illustration (centered) |
| `3091:1379` | Size = Illustration Left |
| `3090:1365` | Size = Share |
| `3092:1391` | Size = Form |
| `2993:8` | Bottom Sheet Header (single component, slot booleans) |

**Description-vs-ship discrepancies** — if a stale doc says otherwise, trust ship values:

- The ship has **8 Size variants**, not 5. V2 added `Share`, `Illustration Left`, and `Form` to the original 5. Older skill drafts described 5 sizes; the Compose API surfaces all 8.
- **Content → Action Bar gap is `space-48` (48 dp), not 24 dp.** V2 ship measures `pb-48` on the Content frame and `pt-0` on the Action Bar — the Content's bottom padding is the loose gap. Older notes said `pt-24` on Action Bar.
- **`Show Top Safe Space` defaults to `true` in V2** (V1 was `false`). The 16 dp top spacer is now part of the default rhythm.
- **The Illustration badge is 96 dp (`WiomIconBadge.Lg`), not 120 dp.** Subtext is `type.body.md` (14/20), not `body.sm` — the Illustration variant pulls more visual weight. Block gaps are `space-24` (badge↔text) and `space-12` (heading↔subtext); older drafts said 16 / 8.
- **The Illustration Block's circle ships `bg.selected` (#FFCCED) on the Figma node** — but the canonical tone in code is `WiomIconBadgeTone.Brand` (`bg.brand.subtle` + `icon.brand`), which renders the same pink family. Always go through `WiomIconBadge`; don't replicate the badge inline.

---

## See also

- `wiom-design-foundations` — token source. Especially: `bg.default` / `overlay.scrim` / `bg.selected`, `text.default` / `text.subtle` / `text.brand`, `stroke.strong` / `stroke.subtle`, `icon.action` / `icon.brand`, `space-4` / `space-8` / `space-12` / `space-16` / `space-24` / `space-48`, `radius-xlarge` (24 dp), `radius-full`, `shadow.md`, `type.heading.md` / `type.body.md` / `type.body.sm` / `type.label.md`.
- `wiom-list-item`: picker and multi-select rows (radio / checkbox), and action-menu and Share rows (`WiomListItemNavigation`, rule 7).
- `wiom-selection-controls` — `WiomCheckbox` / `WiomRadio` embedded in the picker / multi-select rows (via `wiom-list-item` helpers).
- `wiom-icon-badge` — the 96 dp Lg badge inside the Illustration / Illustration Left variants. Tone selection lives there (Brand / Positive / Critical / Warning / Info / Neutral).
- `wiom-cta` — Button Group inside the Action Bar (`Count` / `Layout` rules; 3-side-by-side primary ban).
- `wiom-input-fields` — the Form variant body (1–3 inline inputs); also the Dropdown trigger that opens this sheet.
- `wiom-dialog` — the alternate centered surface for ≤ 4-option pickers and very short selection flows. Dialogs forbid scrollable content; pickers with > 4 rows belong here.
- `wiom-compose-layout-rules` — Modifier discipline; `navigationBarsPadding()` not manual bottom padding; `Icons.Rounded.*` enforcement via `painterResource`.
