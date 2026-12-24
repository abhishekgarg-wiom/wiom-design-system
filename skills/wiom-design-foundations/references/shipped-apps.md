# The shipped apps and the design system

How a new part sits next to the screens the two apps already ship. Read this before you design or build a new part
for an existing screen, or a new screen in an existing flow.

Rulings by the design-system owner, 24 Dec 2026. Sources (read only): the CSP app (`wiom-csp-app`, `core/designsystem`
and `core/common/composables`) and the customer app (`customer-app-kotlin`, `core/common/components` and `feature/*`).

**Contents:** 1 Which look wins · 2 CSP app parts · 3 Customer app parts · 4 The customer app's pink buttons · 5 Known gaps · 6 Still open

## 1. Which look wins

1. **The app code wins.** Where a skill and the shipped code disagree, the skill is wrong and is updated to match the
   code. The exceptions are the owner's screen layout rules in `spacing.md` § 7 (the 48 dp clear space above
   buttons is one); those override the app.
2. **A new part follows the same app's shipped look.** Find the app's own part for the job (tables below) and match
   it: its sizes, colours, radius, handle and icon style.
3. **The design system applies only where the app has no part for the job.** Then build it from the `wiom-*`
   component skill.
4. **Never mix two looks for the same job on one screen.** A screen that already has the app's buttons gets the app's
   buttons, not `WiomButton` beside them.

The `core/designsystem` components exist in the CSP app only. One CSP flow already uses them: the owner-number flow
(`feature/settings/.../ownernumber/ui/OncFrame.kt`, `OncSteps.kt`) uses `WiomButton`, `WiomTopBar` and `WiomIconBadge`
(with `WiomInput`, `WiomOtp`, `WiomSpinner` and `WiomSkeleton`). Other feature screens on both apps do not yet, so
rule 2 applies almost everywhere else; a change to the owner-number flow uses the design-system parts it already has.

## 2. CSP app: today's part → design-system part

Paths are under `core/common/src/main/java/com/wiom/csp/core/common/composables/` unless shown.

| Job | Today's part (shipped look) | Design-system part | New part uses |
|---|---|---|---|
| Main button | `WiomButton.kt` Standard: 52 dp tall, radius 16, 16 SemiBold (pinned height) | `wiom-cta` Primary, 48 dp | Today's: 52 dp |
| Small inline button | `WiomButton.kt` SpecialSmall: 44 dp, radius 12, 14 SemiBold | `wiom-cta` (no small size) | Today's, inside a 48 dp tap area |
| Button bar at the foot | `WiomCtaBar` (in `WiomButton.kt`): 12 top, 16 sides, 40 bottom, soft shadow | `wiom-cta` sticky bar | Today's, with 48 clear above (layout rules) |
| Screen header | `ModuleHeader.kt`: purple `#4A1535` bar, white 16 Bold title | `wiom-top-bar` | Today's |
| Bottom sheet | `WiomConfirmBottomSheet.kt`: Material sheet, 32 × 4 handle, 120 dp icon circle, title 24/32 Bold, fill `#F7F5FA` | `wiom-bottomsheet` | Today's; 48 clear above its buttons (the shipped 24 is overridden) |
| Banner | `WiomBanner.kt`: square, 3 px side stripe, Outlined icons; warning fill `#FFF2BF` | `wiom-inline-banner` | Today's |
| Card | feature cards, radius 12 (about 180 uses) | `wiom-card` (not finished) | Today's: radius 12 |
| Empty and error | `EmptyStates.kt` | `wiom-page-states` (not finished) | Today's |
| Toast | `WiomToast.kt` (core/common) | `wiom-toast` | Today's |
| Side drawer | `WiomDrawer.kt` | none | Today's |
| Section header | `SectionHeader.kt` | none | Today's |
| Icons | Material **Outlined** (about 500 uses) | Material Symbols **Rounded** | Outlined, to match the screen |
| Font | none set: the system font | Noto Sans | The system font |

## 3. Customer app: today's part → design-system part

Paths are under `core/common/src/main/java/com/wiom/core/common/components/` unless shown.

| Job | Today's part (shipped look) | Design-system part | New part uses |
|---|---|---|---|
| Main button | `WiomButton.kt` `Primary`: `#D9008D`, white Bold, radius 16, 12 + 16 padding | `wiom-cta` Primary | Today's |
| Pre-booking button | `WiomButton.kt` `Secondary`: `BookingCtaBg` `#FF66C9`, dark label | `wiom-cta` **Pre-booking** (`bg.brand.accent` `#FF66C9`, `text.onBrandAccent`) | The same thing: say Pre-booking |
| Light pink button | `WiomButton.kt` `SecondaryLight`: `SecCtaBg` `#FFE5F6`, `#D9008D` Bold label, no border | `wiom-cta` **Secondary**, drawn in this app's filled look | Today's filled look |
| Top bar | `WiomTopAppBar.kt`: 48 dp action row; for "Back" type the title sits below as the first content line, 24/32 Bold | `wiom-top-bar` | Today's |
| Bottom sheet | built per feature (e.g. `feature/renewal/.../NightRechargeBottomSheet.kt`): **120 × 4 handle**, radius 16 to 28 by feature, title 24/32 Bold | `wiom-bottomsheet` | Today's, with 48 clear above its buttons |
| Pop-up | `SuccessDialog.kt`: 32/24 padding, centred, 96 dp badge, title 24/32 Bold | `wiom-dialog` | Today's |
| Text field | `WiomOutlinedTextField.kt`: focus border `#352D42` | `wiom-input-fields` | Today's |
| Toast | `WiomSnackbar.kt` | `wiom-toast` | Today's |
| Loader | `WiomLoader.kt`, `AppLoader.kt` | `wiom-loader` | Today's |
| Button bar at the foot | e.g. `feature/booking/.../PayAtInstallCheckoutScreen.kt`: 16 sides and top, soft top shadow | `wiom-cta` sticky bar | Today's |
| Error screen | `SomethingWentWrongScreen.kt`, `NoInternetScreen.kt` | `wiom-page-states` (not finished) | Today's |
| Chat bubble, in-bubble buttons, reply chips, pinned status card | `feature/chat/.../ChatComponents.kt`, `ChatScreen.kt` | none | Today's (see § 5) |
| Font | Noto Sans, bundled (`res/font/notosans_*.ttf`) | Noto Sans | Noto Sans |

About 26 buttons in the customer app are hand-built rather than `WiomButton`; a new one uses `WiomButton`.

## 4. Mapping the customer app's pink buttons

The customer app's names do not match the design system's:

| Customer app style | Colours | Design-system type |
|---|---|---|
| `Primary` | `PriCtaBg` `#D9008D`, white | Primary |
| `Secondary` | `BookingCtaBg` `#FF66C9` (30 uses), dark `#161021` | **Pre-booking** |
| `SecondaryLight` | `SecCtaBg` `#FFE5F6`, `#D9008D` | **Secondary** (this app's filled look, no border) |

So "Secondary" in a customer-app ticket usually means the darker pink Pre-booking button, not the design system's
outlined Secondary. Name the design-system type in specs to avoid the mix-up.

## 5. Known gaps (to fix in the apps later)

- **In-chat buttons are 44 dp tall** (`CtaButton` in `ChatComponents.kt`: 12 + 20 + 12), under the 48 dp minimum.
  Reply chips and the pinned status card's button are smaller still. A new chat button keeps the shipped 44 dp for
  now; the fix to 48 dp is for the app owner, for all chat buttons at once.
- **Warning glyphs are gold** in the coded toast, icon badge and input field, about 1.6:1 on `bg.warning.subtle`. New
  parts use dark `text.onWarning` (11.8:1); the app team fixes the coded parts. See
  `iconography.md` § Warning icons.
- **The CSP top bar has fixed heights**, so a 2-line title does not grow it (`wiom-top-bar`).
- **The CSP app sets no font**, so its Hindi renders in the system font, not Noto Sans.

## 6. Still open

Not settled by the 24 Dec 2026 rulings; do not treat any answer here as a rule yet.

- **Offline (C3).** The skills give four answers (`wiom-toast` Warning, `wiom-page-states`, an inline banner, the
  CSP's own pattern). The apps do not agree either: the customer app has a full `NoInternetScreen.kt`; the CSP app
  uses its own banners and empty states. Until the owner picks one, follow the app's existing screen for the flow.
- **Filled or outlined icons by category (C4).** `iconography.md` says status icons are filled; the CSP app uses
  Outlined almost everywhere. No per-category list yet.
- **Parts the apps ship with no skill (D1):** status card, updates timeline, task card, header-strip card, plan or
  option card, offer and timer chips, section header, result screen, error screen, chat bubble and reply chips, side
  drawer. Use the app's part (tables above).
- **Unfinished skills (D2):** `wiom-card`, `wiom-page-states` and `wiom-inline-banner` say "not in Figma yet" and have
  no code.
