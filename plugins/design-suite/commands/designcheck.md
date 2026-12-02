---
description: Guided UI/UX design review — pick which dimensions to check (color, UI, typography, layout, motion, accessibility, writing), then run the matching skills and get one ranked report.
argument-hint: "[file or folder to review, e.g. src/App.tsx — optional]"
---

You are running the **`/designcheck`** guided design review. Follow these steps in order. Do not skip the question step.

## Step 1 — Establish the target

The review target is: `$ARGUMENTS`

- If that is empty, look at what the user is currently working on (the file open / most recently edited, or ask them in one short line which file, folder, URL, or component to review).
- If it names a path, that is the target. Confirm it exists before continuing.

## Step 2 — Ask what to review (REQUIRED — use the AskUserQuestion tool)

Ask the user, as a **multi-select** question, which dimensions to check. Present exactly these options, each as its own choice:

- **Everything** — full interface review across all dimensions (uses the `better-interface` skill)
- **Color** — palette, semantic tokens, contrast (`better-colors`)
- **UI polish** — radius, optical alignment, shadows, icon states (`better-ui`)
- **Typography** — type scale, spacing, wrapping, punctuation (`better-typography`)
- **Layout** — grouping, alignment, reading order, responsive, i18n room (`better-layout`)
- **Motion** — what animates, durations, easing, enters/exits (`better-motion`)
- **Accessibility** — keyboard, focus, ARIA, screen readers, WCAG 2.2 (`better-accessibility`)
- **Writing** — labels, errors, empty states, confirmations (`better-writing`)

If the user picks **Everything**, treat it as the full set and use the `better-interface` skill (which orchestrates all dimensions). Otherwise run only the dimensions they selected.

## Step 3 — Run the matching skills

For each selected dimension, invoke the corresponding skill via the Skill tool and apply it to the target:

| Dimension | Skill |
|-----------|-------|
| Everything | `better-interface` |
| Color | `better-colors` |
| UI polish | `better-ui` |
| Typography | `better-typography` |
| Layout | `better-layout` |
| Motion | `better-motion` |
| Accessibility | `better-accessibility` |
| Writing | `better-writing` |

(These skills are bundled in this plugin; if they appear namespaced, e.g. `design-suite:better-colors`, use that form.)

Run them one dimension at a time so each gets a focused pass. Read the actual target code/content — do not review from assumption.

## Step 4 — Compile ONE ranked report

After all selected passes finish, merge the findings into a single report:

1. Group by dimension, but rank the **top issues across all dimensions first** (most severe → nit).
2. For each finding: what's wrong, where (`file:line` when it applies), and the concrete fix.
3. End with a short **"Fix first"** shortlist (the 3–5 highest-impact items).

Then ask the user if they want you to **apply the fixes** (all of them, or just the "Fix first" shortlist). Only edit files after they say yes.
