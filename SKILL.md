---
name: apple-design
description: Design and review app layouts using principles distilled from Apple Human Interface Guidelines (Layout). Use when designing, critiquing, or refactoring a UI layout — hierarchy, grouping, alignment, progressive disclosure, adaptive layout across size classes and window sizes, safe areas, Dynamic Type, and platform-specific layout rules for iOS, iPadOS, macOS, tvOS, visionOS, and watchOS.
---

# Apple Design — Layout Skill

A layout gives people the structure to understand content the moment they open
an app. Familiar relationships between controls and content let people use and
discover features right away, and make a design feel at home on every platform.

This skill distills Apple's Human Interface Guidelines on layout into a
working checklist. It paraphrases the guidance for practical use; the source
of truth is the reference at the end.

## When to use this skill

- Designing a new screen, window, or component layout
- Reviewing or critiquing an existing layout for clarity and hierarchy
- Making a layout adapt across devices, orientations, window sizes, and
  multitasking states
- Deciding spacing, grouping, alignment, and disclosure patterns
- Checking a layout against safe areas, Dynamic Type, and localization

## Core principles

### 1. Order content by relative importance

- People scan in reading order: top to bottom, leading to trailing.
- Put the most important items near the top and the leading side.
- Prefer standard system components so layout adapts automatically to
  right-to-left languages and each language's natural reading order.

### 2. Align to make scanning easy; indent to show hierarchy

- Alignment makes an interface look organized and helps people track content
  while scrolling or moving their eyes.
- People assume aligned items are related, and indented items are subordinate
  to the item they follow. Use both deliberately to express hierarchy.

### 3. Group related items

- Show what belongs together with negative space, container shapes, or
  separator lines.
- Make unrelated elements visibly separate; do not rely on proximity alone
  when the relationship is ambiguous.

### 4. Use progressive disclosure

- Too much content and too many choices make things harder to find and
  understand.
- Reveal detail on demand: disclosure controls, menus, nested views, or
  scrollable sections (especially useful for media-focused apps).

### 5. Differentiate controls from content

- Controls should read as a distinct layer above content. On platforms that
  support Liquid Glass, use that material and scroll edge effects instead of
  solid or semi-opaque backgrounds under controls.
- For full-screen background content, extend it beneath sidebars, toolbars,
  and tab bars so it fills the whole screen or window.
- If a background image would be covered by sidebars or inspectors, use a
  background extension effect to flip and blur it beneath adjacent components
  rather than cropping away important parts.

## Adaptive layout

Apps must adapt to display sizes, orientation changes, window sizes, and
multitasking states. Use SwiftUI or Auto Layout so the interface responds to
the environment instead of assuming one fixed canvas.

Characteristics to handle:

- Regular and compact horizontal and vertical size classes
- Different device screen sizes
- Different orientations and aspect ratios
- System features such as the Dynamic Island
- External displays, Display Zoom, and resizable windows (iPad, Mac)
- Text-size changes
- Locale: layout direction (LTR/RTL), date/time/number formatting, font
  variation, and text length

Rules:

- **Adapt gracefully and consistently.** The experience should stay familiar
  when the device rotates, the window resizes, a display is added, or the
  person switches devices. Respect system safe areas, margins, and guides;
  fine-tune with layout modifiers.
- **Even orientation-locked apps must resize well** across devices and window
  sizes.
- **Prepare for text-size changes.** Support Dynamic Type: stack horizontally
  adjacent views vertically when text grows, let rows grow in height, and
  allow single-line text to wrap instead of clipping or overlapping.
- **Preview on multiple devices**, size classes, localizations, and text
  sizes. Test the largest and smallest layouts first to catch clipping.
- **Scale background artwork** to fill the window without changing its aspect
  ratio, even when windows become very wide and short or tall and narrow.

## Size classes (iOS and iPadOS)

A size class describes how much space is available, not which device it is.
Each dimension is `compact` or `regular`:

| Width   | Height  | Typical situation                          |
| ------- | ------- | ------------------------------------------ |
| compact | compact | Small window, landscape phone              |
| compact | regular | Portrait phone, narrow split view          |
| regular | compact | Wide, short window                         |
| regular | regular | Full-screen iPad, large window             |

Rules:

- **Decide layout from size classes, not device type or orientation.** The
  available space is what matters.
- **Consider every combination**, in both orientations. A layout designed only
  for one combination will waste space or break in another.
- **Keep functionality the same as size classes change.** The amount visible
  on screen may change — for example, a tab bar in compact width can become a
  sidebar in regular width, and overflow items can be exposed when space
  allows — but the feature set must not.
- **Keep layout changes recognizable** and familiar to the platform, even
  while resizing.

## Layout guides and safe areas

- A **layout guide** defines a rectangular region for positioning, aligning,
  and spacing content. Use the system's predefined guides for standard
  margins and readable text width before defining custom ones.
- A **safe area** is the region not covered by hardware features or system UI
  such as toolbars, tab bars, and the status bar. Respect it so system UI and
  features like the Dynamic Island never obstruct content or controls.

## Platform notes

### macOS

- Avoid placing controls or critical information at the bottom of a window;
  people often move windows so the bottom edge sits below the screen.
- Avoid displaying content behind the camera housing at the top edge.

### tvOS

- Inset primary content 60 pt from the top and bottom and 80 pt from the
  sides, so content stays visible despite overscan.
- Leave padding between focusable elements; focused items grow and must not
  overlap neighbors.
- Grid guidance: 860 pt unfocused content width (two-column), 40 pt
  horizontal spacing, 100 pt minimum vertical spacing; add vertical space for
  titled rows.
- Keep spacing consistent so content reads as a grid, and make partially
  hidden content symmetrical on each side.

### visionOS

- Support resizing windows and volumes; keep content horizontally centered at
  very large sizes. Minimum/maximum sizes may prevent overlap or unwieldy
  layouts, but must not be used to block resizing.
- Use 3D content sparingly in windows; reserve it for meaningful moments next
  to 2D content, inset so it does not collide with controls. Prefer a volume
  or immersive space for large 3D content.
- Put supplemental content in an adjacent window, not an ornament; ornaments
  are for app-specific controls such as toolbars and playback controls.
- Give controls room: button centers at least 60 pt apart, so the hover
  effect does not obscure other content.

### watchOS

- Avoid more than two or three controls side by side: at most three glyph
  buttons, or two short text buttons, in a row. Text buttons usually span
  the full width.
- Support autorotation in views people might show to others, such as a photo
  or QR code.

## Review checklist

When reviewing a layout, check in this order and report issues by severity:

1. **Hierarchy** — Is the most important content first in reading order? Does
   alignment/indent match the intended hierarchy?
2. **Grouping** — Are related items grouped and unrelated items separated?
3. **Density** — Is anything shown upfront that progressive disclosure could
   defer?
4. **Controls vs. content** — Do controls read as a separate layer? Does
   background content extend correctly under bars and sidebars?
5. **Adaptivity** — Does it work in all size-class combinations, both
   orientations, resized windows, and multitasking states, with the same
   functionality?
6. **Text scaling** — Does Dynamic Type at large sizes stack, grow, and wrap
   instead of clipping or overlapping?
7. **Safe areas and guides** — Is content clear of system UI and hardware
   features, using standard margins?
8. **Localization** — Does it survive RTL layout, longer strings, and locale
   formatting?
9. **Platform rules** — macOS window edges, tvOS safe zone and focus padding,
   visionOS resizing and control spacing, watchOS control counts.

## Anti-patterns

- Designing for a device model or orientation instead of available space
- Removing functionality in compact layouts instead of regrouping it
- Fixed heights that clip enlarged text
- Content hidden under toolbars, tab bars, or the Dynamic Island
- Solid backgrounds under controls where a material/scroll edge effect
  belongs
- Showing every option at once when disclosure would keep the layout clean
- Inconsistent spacing that breaks the grid and slows scanning

## Reference

- Apple Human Interface Guidelines — Layout:
  https://developer.apple.com/design/human-interface-guidelines/layout
- Apple Design Resources, Right to left, Typography, Scroll views, and
  Spatial layout are linked from that page.

This document is an independent summary for design practice. It is not
affiliated with or endorsed by Apple Inc. Apple, iOS, iPadOS, macOS, tvOS,
visionOS, and watchOS are trademarks of Apple Inc.
