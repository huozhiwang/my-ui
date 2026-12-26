---
name: my-ui
description: Personal UI design and prototyping workflow. Use when designing a new screen, flow, or component, comparing options, or building a throwaway UI prototype before implementation.
disable-model-invocation: true
---

# My UI workflow

1. Read [references/taste.md](./references/taste.md) before writing markup.
2. Follow [prototype.md](../poteto-mode/playbooks/prototype.md) to build 2 to 3 clickable vanilla HTML, CSS, and JS variants in an isolated scratch directory. Put all variants behind one labeled switcher bar with number keys `1`, `2`, and `3`. Do not edit production files.
3. Open the prototype in a browser and check every variant against four gates before presenting options:
   - **Action hierarchy and safety.** Allow at most 1 primary button per viewport, card, or dialog, placed per [references/taste.md](./references/taste.md). Separate destructive actions from primary actions. Execute reversible deletions immediately with an undo bar. Gate irreversible deletions behind a confirmation dialog whose confirm button names the verb and noun instead of "确定" or "OK".
   - **Keyboard and interactive states.** Make core flows work by keyboard. Match `Tab` order to visual order, submit on `Enter`, and cancel or close on `Esc`. Define `default`, `hover`, `active`, `focus-visible`, and `disabled` styles on every clickable element.
   - **Async data states.** Add a switcher toggle covering 5 states for every async list, table, or panel: `default`, `loading` skeleton (no full-screen spinner), `empty` with a short explanation and next-step CTA, `error` with the specific cause and a retry button, and `success` with a non-blocking toast.
   - **Constraint audit.** Check every variant against `Hard constraints` and `Anti-patterns` in [references/taste.md](./references/taste.md) before taking screenshots.
4. Report the variants, usability check results, tradeoffs, scratch path, and one recommendation. Label the prototype throwaway. After the user picks a direction, hand it to [feature.md](../poteto-mode/playbooks/feature.md) for implementation.

## Updating taste

After UI corrections, run [reflect](../reflect/SKILL.md) to append durable rules to [references/taste.md](./references/taste.md).
