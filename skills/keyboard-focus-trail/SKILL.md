---
name: keyboard-focus-trail
description: Trace and repair the full keyboard path through an interface — tab order, visible focus, traps, dialogs, menus and skip links — recording the trail element by element. Use when keyboard navigation, focus order, a focus trap, modal behaviour or "can't tab to it" is reported. Not for visual design or pointer-only layout work.
---

# Keyboard Focus Trail

Keyboard access fails in the seams: the dialog that opens but never receives focus, the menu that closes and drops focus to the top of the page, the invisible tab stop nobody can see. You find these by walking the trail, not by reading markup.

## Inputs to pin down first
- Entry points and the tasks a keyboard user must finish: navigation, forms, dialogs, checkout.
- Which widgets are custom-built (menus, tabs, comboboxes, date pickers) versus native controls.
- Browser and viewport; sticky headers and mobile layouts change where focus lands and whether it is visible.

## Procedure
1. Put the pointer away. Tab from the top and log every stop in order: element, accessible name, visible focus yes/no, and whether the order matches the visual reading order.
2. Activate each control with Enter and Space as appropriate; check arrow-key behaviour inside composite widgets (tabs, menus, radio groups, grids) against the expected pattern for that widget.
3. Open every dialog, drawer and menu: focus must move in, stay trapped while modal, close with Escape, and return to the element that opened it.
4. Hunt the classic breaks: positive tabindex reordering the page, focus outline removed with no replacement, off-screen or hidden elements still tabbable, focus hidden under a sticky header, skip link missing or pointing nowhere.
5. Fix at the source: native element first, then correct role plus complete keyboard pattern, then focus management code. One fix per break, smallest change that restores the trail.
6. Re-walk the whole trail after fixes, not just the repaired stop; focus fixes routinely break the next seam.

## Rules
- Every interactive element reachable, operable and visibly focused by keyboard alone; hover-only actions need a keyboard equivalent.
- Never remove a focus indicator without replacing it with one at least as visible in every colour mode.
- A modal that lets Tab escape into the page behind it is broken even if it looks right.
- Do not add tabindex to static text to "help"; it lengthens the trail and helps no one.
- Focus order follows meaning, not DOM convenience; if they disagree, fix the DOM.

## Limits
- A clean keyboard trail does not prove screen-reader support; names, roles and live regions need their own check.
- Do not invent a custom keyboard pattern when a standard widget pattern exists; users bring expectations from every other site.

## Output and verification
Deliver: the recorded trail with breaks marked, each break's fix, and the re-walk result. Verify by completing each named task keyboard-only from a fresh page load, including opening and closing every dialog, with focus visible at every stop and returning to its trigger on close.
