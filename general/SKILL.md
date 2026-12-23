---
name: general-design
description: Design and review layouts and interfaces on any platform — web, Android, desktop, cross-platform apps, dashboards, documents, and slides. Use when designing, critiquing, or refactoring a layout for hierarchy, grid and spacing, typography, color and contrast, grouping, responsive behavior, accessibility, interaction states, and consistency, without assuming Apple platforms or Apple Human Interface Guidelines.
---

# General Design Skill

A platform-agnostic layout and interface design skill. It keeps the universal
principles behind good layout — hierarchy, grouping, alignment, progressive
disclosure, adaptivity — and drops platform-specific rules (size classes,
Dynamic Type, Liquid Glass, safe-area insets) in favor of their general
equivalents (breakpoints, text scaling, viewport insets, design tokens).

Use the Apple-specific sibling skill instead when the target is explicitly
iOS, iPadOS, macOS, tvOS, visionOS, or watchOS.

## When to use this skill

- Designing a web page, Android app, desktop app, dashboard, or admin panel
- Laying out documents, slides, reports, posters, or data-heavy screens
- Reviewing an existing layout for clarity, hierarchy, and consistency
- Making a layout responsive across viewport widths and input methods
- Building or extending a design system: tokens, spacing, type scale, states

## Core principles

### 1. Hierarchy first

- Decide the one thing the screen is for; make it the most prominent element.
- Order content by importance in reading order (top to bottom, leading to
  trailing). People scan in F- and Z-patterns; put key actions where the scan
  ends, not where it starts.
- Create hierarchy with size, weight, color, and spacing — in that order.
  If everything is bold, nothing is.
- One primary action per view. Secondary actions are visually quieter;
  destructive actions are separated and clearly labeled.

### 2. Grouping and alignment (Gestalt)

- Related items sit close together; unrelated items get more space or a
  divider. Proximity is the strongest grouping signal — use it before boxes
  and borders.
- Align elements to a shared grid or edge. Aligned items read as related;
  indentation reads as subordination.
- Prefer whitespace over containers. Add a card, border, or background only
  when grouping by space alone is ambiguous.

### 3. Grid and spacing system

- Use a consistent spacing scale, e.g. 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64.
  No one-off values like 13px or 27px.
- Use a column grid for page layout (12 columns on desktop, 4–8 on smaller
  widths) with consistent gutters and margins.
- Keep line length readable: roughly 45–75 characters for body text.
- Consistent spacing is what makes a layout look designed rather than
  assembled. Audit for near-miss values (15 vs 16, 23 vs 24).

### 4. Typography

- Use a type scale (e.g. 12 / 14 / 16 / 20 / 24 / 32 / 40) instead of
  arbitrary sizes. Limit a screen to 3–4 sizes and 2 weights.
- Body text at least 16px on web; line height around 1.4–1.6 for paragraphs,
  tighter (1.1–1.25) for headings.
- Left-align body text in LTR languages; avoid justified text on screen.
- Hierarchy comes from the scale, not from all-caps, underlines, or color
  alone.

### 5. Color and contrast

- Define semantic tokens (background, surface, text-primary, text-secondary,
  accent, success, warning, danger, border) instead of raw hex values
  scattered through the design.
- Meet WCAG contrast: at least 4.5:1 for body text, 3:1 for large text and
  essential UI graphics.
- Never encode meaning by color alone; pair it with an icon, label, or shape
  (color-blind users, grayscale printing).
- Reserve the accent color for interactive and important elements; if
  everything is accent-colored, nothing stands out.
- Design dark mode as its own palette (softer blacks, adjusted contrast),
  not an inverted afterthought.

### 6. Progressive disclosure and density

- Show the common case first; defer advanced options behind menus, tabs,
  accordions, "show more", or a details view.
- Match density to the task: dashboards and data tools can be dense;
  consumer and onboarding flows should be sparse. Be consistent within a
  product.
- Empty states, loading states, and error states are part of the design,
  not edge cases to improvise later.

### 7. Responsive and adaptive layout

- Design for ranges of width, not specific devices. Choose breakpoints where
  the layout actually breaks, not at fashionable device widths.
- Prefer fluid layouts (flexbox/grid, relative units, container queries) over
  fixed pixel positioning.
- As width shrinks: stack columns, move navigation into a menu or bottom
  bar, keep the primary action reachable, and never hide core functionality —
  regroup it instead.
- Respect viewport insets: notches, rounded corners, browser chrome, and
  on-screen keyboards must not cover content or controls.
- Test the smallest and largest sizes first, plus one awkward middle size.

### 8. Accessibility and input

- Touch targets at least 44×44 px (48×48 dp on Android), with spacing
  between adjacent targets.
- Support text scaling up to 200% without clipping, overlap, or horizontal
  scrolling of body text.
- Every interactive element needs a visible focus state and full keyboard
  operability; tab order follows visual order.
- Label form fields persistently (placeholders are not labels); errors say
  what is wrong and how to fix it, next to the field.
- Support RTL layouts and longer translated strings; avoid baking text into
  images.

### 9. Interaction states and feedback

- Design all states: default, hover, focus, active/pressed, disabled,
  loading, selected, error, success.
- Every action gets feedback within ~100 ms (pressed state, spinner,
  skeleton, toast, or navigation). Silence reads as failure.
- Motion explains change (where things came from, where they went); keep it
  short (150–300 ms), ease naturally, and honor reduced-motion settings.
- Disabled controls should explain themselves when the reason is not obvious;
  prefer hiding unavailable actions over disabling them without context.

### 10. Consistency and design tokens

- Reuse components before inventing variants. Same action, same appearance,
  same words, everywhere.
- Name tokens by role, not appearance (`text-secondary`, not `gray-600`),
  so themes can change without renaming.
- Icons: one family, one stroke weight, consistent sizes; pair unfamiliar
  icons with text labels.
- When a platform has its own conventions (Material on Android, Fluent on
  Windows, web conventions in browsers), follow them unless there is a
  deliberate, documented reason not to. Familiar beats clever.

## Review checklist

When reviewing a layout, check in this order and report issues by severity:

1. **Purpose** — Is the main task obvious within 3 seconds? One primary
   action?
2. **Hierarchy** — Does visual prominence match importance? Can you squint
   and still see the structure?
3. **Grouping** — Do proximity and alignment match the information structure?
4. **Spacing** — All values on the scale? No near-miss inconsistencies?
5. **Typography** — On-scale sizes, readable line length and line height?
6. **Color** — Semantic tokens, WCAG contrast, meaning not by color alone?
7. **Responsive** — Works at small, awkward-middle, and large widths with
   the same functionality?
8. **Accessibility** — Target sizes, focus states, keyboard path, 200% text,
   labels and errors?
9. **States** — Hover/focus/active/disabled/loading/empty/error all
   designed, with feedback for every action?
10. **Consistency** — Reused components and tokens, platform conventions
    respected, same words for the same things?

## Anti-patterns

- Designing for one device width and stretching or shrinking to fit others
- Removing features on small screens instead of regrouping them
- Fixed heights that clip enlarged or translated text
- Placeholder-as-label forms; error messages far from their fields
- Accent color everywhere; meaning carried by color alone
- One-off spacing and font sizes that break the scale
- Modal dialogs for routine tasks; confirmations for reversible actions
- Hover-only functionality that touch and keyboard users cannot reach
- Inventing a novel control where a standard one exists

## Relationship to platform guidelines

This skill is deliberately platform-neutral. When a target platform is known,
layer its guidelines on top: Apple Human Interface Guidelines for Apple
platforms, Material Design for Android, Fluent for Windows, and WCAG for
accessibility everywhere. Where they conflict with this skill, the platform
guideline wins for that platform.
