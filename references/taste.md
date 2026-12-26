# UI taste

Hard constraints, pet peeves, and learned rules override style anchors.

## Hard constraints

### Spatial and grid

- Use `4px` multiples for spacing and sizing (`4, 8, 12, 16, 24, 32, 48, 64`).
- Keep spacing inside a group strictly smaller than spacing between groups.
- Nest cards at most 2 layers deep. Separate regions with whitespace, subtle surface tint, or `1px` dividers instead of borders and shadows.
- Align left edges of text, icons, and inputs in the same vertical flow.

### Typography

- Limit each view to 4 font-size levels: page title, section title, body, and helper text.
- Build hierarchy with font weight and muted color before increasing font size.
- Set body line-height to `1.5` to `1.6`, heading line-height to `1.15` to `1.25`, and long-form max-width to `60ch` to `75ch`.
- Apply `font-variant-numeric: tabular-nums` to table numbers, prices, counters, and timestamps.

### Color and contrast

- Keep 85% to 90% of the viewport neutral and reserve 1 primary accent color for core actions.
- Use `success`, `warning`, `danger`, and `info` colors strictly for status feedback.
- Meet WCAG AA contrast: at least `4.5:1` for normal text and `3:1` for large text and core icons.
- Pair critical status colors with an icon, text label, or distinct shape.
- In dark mode, use `#09090B` to `#18181B` instead of `#000000`, and show elevation with subtle borders such as `rgba(255,255,255,0.08)` instead of shadows.

### Cognitive load and IA

- Move low-frequency actions (delete, export, archive, advanced settings) into overflow menus, context menus, or hover reveals.
- Use recognizable icons with tooltips for standard actions (close, search, back, collapse). Add a 1 to 2 word verb label for ambiguous domain actions.
- Keep identical actions in the same position with the same label and icon across views.

### Anti-patterns

- No more than 3 colored badge types on one screen unless they represent distinct domain enums.
- No decorative gradients, heavy shadows, or non-functional motion.
- Do not replace `<label>` with `placeholder` on form inputs.
- Do not truncate text without a `title` attribute or tooltip for the full content.

## Style anchors

- **Linear.** Keyboard-first flows.
- **Apple.** Predictable controls with restrained motion.
- **Notion.** Quiet chrome, clean content canvas, and inline editing.

## Density

Default `适中`. Choices: `紧凑` (dense data), `适中` (daily workflows), `留白` (reading and focused forms).

## Pet peeves

- **确认按钮放右下角.** Place primary confirm buttons on the bottom right of dialogs, drawers, and form footers, with cancel to their left.
- **操作反馈要明确.** Trigger an immediate visible state change on every click, submit, save, or delete.

## Learned rules

Append durable rules during `/reflect` as `- [<area>] <concrete, testable rule>.`
Areas: `layout`, `interaction`, `keyboard`, `states`, `visual`, `copy`.
