---
name: build-ui
description: Rules for any work on the look and feel of a product UI - design tokens, themes, animation, adaptive layout for desktop and phone. Use whenever a task touches the design system, a screen or a visual component, in any stack.
---

# Build UI

The target feel comes from the project's `DESIGN.md` or design notes (for example a `direction-notes.md` kept by `design-iteration`). Read them first; if neither exists, ask for the target feel in a few words before building.

## Where things go

Find the project's existing structure and follow it. Whatever the stack, keep three layers apart:

- **Design system** - tokens, themes, motion values and primitives live in one place, and only there.
- **Screens and feature components** - use primitives and tokens from the design system; they never define their own.
- **Texts** - in the project's message or translation files when it has them, not scattered inline.

If the project has no design system yet, create one small home for tokens (CSS custom properties work in any stack) before the first screen.

## Rules

1. **No raw values in features.** Colour, spacing, radius, type size, shadow, duration and easing come from tokens. A missing token is added to the design system first.
2. **Both themes.** Every screen works in light and dark. Check both before handing over.
3. **Motion with purpose.** Animate enter/exit, layout changes, list reordering and panel/route transitions - not everything. Durations and easings come from motion tokens. Respect `prefers-reduced-motion`.
4. **Adaptive from the first screen.** Desktop: columns. Phone: stack or drawer with bottom navigation. Check every changed screen at desktop and phone width.
5. **Compact, not cramped.** Dense information, generous touch targets on phone (at least 44px), clear hierarchy.
6. **Accessible.** Keyboard reachable, visible focus, labels on icon buttons, contrast that passes in both themes.
7. **Data stays out of visual components.** Components receive data; fetching and state live in the project's data layer.

## Details that make it feel right

From Jakub Krehel, "Details that make interfaces feel better" (jakub.kr). Apply by default:

- `text-wrap: balance` on headings, `text-wrap: pretty` on paragraphs.
- Nested corners: outer radius = inner radius + padding.
- Antialiased text on the body (`-webkit-font-smoothing: antialiased`); tabular figures (`font-variant-numeric: tabular-nums`) on any number that changes (counters, timers, usage).
- Layered, semi-transparent `box-shadow` instead of solid borders where a surface needs separation; images get a 1px outline at ~10% opacity.
- Align optically, not just geometrically (icons in buttons, play glyphs, avatars in rows).
- Interactions use interruptible transitions; one-off sequences use keyframes.
- Entering content: split into pieces and stagger (opacity + small translateY + blur). Exits are shorter and subtler than enters.
- Icons appearing in context animate opacity, scale and blur together.

## Motion skills

For anything that moves, use these skills (Emil Kowalski, MIT):

- `animate` - building one animation: whether to animate, tool, properties, curve, duration, interruption, exit.
- `choreograph` - several elements moving together: order, overlap, what stays still.
- `emil-design-eng` - polish of a component's interactions (press/hover states, popover origin, tooltip timing).
- `review-animations` - critique of motion code before the change is reviewed; invoke it explicitly.
- `learn-taste` - after the owner corrects a design, turn the correction into a rule in `DESIGN.md`; invoke it explicitly.

`DESIGN.md` (once it exists) wins over any generic rule here or in those skills.

## Not allowed (generic "AI slop")

- Purple/indigo-to-pink gradients, glassmorphism by default, emoji as icons.
- Generic card grids with an icon, a title and two lines of grey text.
- Every element animating; motion without a purpose.
- Colours, radii or shadows that are not tokens.

## Before handing over

- Screenshots of changed screens: desktop light, desktop dark, phone. Look at them yourself before showing them.
- Note any new tokens or primitives added to the design system.
