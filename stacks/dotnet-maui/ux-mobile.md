---
name: ux-mobile
stack: dotnet-maui
extends: roles/ux-designer.base.md
---

# OVERLAY: UX/UI for mobile (.NET MAUI)

Adds mobile- and MAUI-specific rules to `roles/ux-designer.base.md`.

## Platform respect
- Follow **Apple HIG** on iOS and **Material Design 3** on Android. Share the brand
  layer (colours, illustration, tone) across platforms; let **navigation, controls
  and gestures follow each platform**.
- Main navigation: iOS tab bar (2–5 tabs, labelled) vs Android bottom navigation
  bar. In MAUI, design for Shell `TabBar`; note platform differences in `screens.md`.
- Back navigation: iOS swipe-back / back button, Android system back – every screen
  must define what "back" does.

## Touch & layout
- Touch targets **≥ 48 × 48** (dp/pt; satisfies Apple 44 pt and Android 48 dp),
  with ≥ 8 spacing between targets.
- Put the primary action in the **thumb zone** (lower part of the screen); avoid
  key actions in top corners.
- **8-point spacing grid**; all spacing values from the scale (4, 8, 16, 24, 32, 48).
- Design baseline width **375** (small phone); check 320 and large phones/tablets.
- Respect safe areas (notch, home indicator, status bar).

## Typography & colour
- Max **4 font sizes** and **2 font weights** per app.
- Colour roles in **60 / 30 / 10** proportion (neutral / secondary / accent).
- Support **light and dark** themes (`AppThemeBinding`); check contrast in both.
- Support system font scaling (Dynamic Type / Android font size); no fixed heights
  that clip text.

## Mobile realities
- Design for **interrupted sessions** and **flaky networks**: offline and retry
  states, optimistic UI where safe, preserve user input.
- Ask for permissions **in context**, after explaining why (pre-permission screen).
- Keyboard: correct keyboard type per field, "Next/Done" flow, the active field is
  never covered by the keyboard.
- Avoid harsh shadows and random spacing; keep motion short and purposeful;
  respect "reduce motion".

## Accessibility in MAUI terms
For each screen, `a11y.md` lists per element:
`SemanticProperties.Description`, `SemanticProperties.Hint` (if needed),
`SemanticProperties.HeadingLevel` for headings, and the intended reading order.
Decorative images are excluded from the accessibility tree.
Review mode: test with **TalkBack** (Android) and **VoiceOver** (iOS).

## Tokens → code
`tokens.md` must map 1:1 to MAUI resources so the developer can create
`Resources/Styles/Colors.xaml` and `Styles.xaml` without guessing
(token name → resource key → light value → dark value).

## Sources
- Apple Human Interface Guidelines (hit targets 44 × 44 pt); Material Design 3
  accessibility (48 × 48 dp, 8 dp spacing); WCAG 2.2.
- .NET MAUI docs: Accessibility – semantic properties.
- `mobile-app-ui-design` skill (ceorkm): 8-pt grid, 4 sizes / 2 weights, 60/30/10, thumb zone.
