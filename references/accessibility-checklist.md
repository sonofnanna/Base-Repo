# Accessibility Checklist

> Scope: generic web and application accessibility considerations. Aligned to WCAG 2.2 Level AA. Stack-specific accessibility guidance (e.g. ARIA patterns in React, screen reader behaviour on mobile) belongs in stack-specific reference files.

Accessibility is a quality dimension, not a feature. Build it in from design. Bolting it on later rarely works.

## The four principles (WCAG)

Accessible interfaces must be:

1. **Perceivable** — content must be perceivable by the user, including users with sensory impairments.
2. **Operable** — controls must be operable, including by users who cannot use a mouse.
3. **Understandable** — content and behaviour must be understandable.
4. **Robust** — the interface must work with current and future assistive technologies.

## Keyboard navigation

- [ ] Every interactive element is reachable by `Tab`.
- [ ] Tab order follows visual order. No surprise jumps.
- [ ] Focus indicators are clearly visible on every focusable element. Do not remove default focus styles without replacing them with something more visible.
- [ ] Modal dialogs trap focus inside the modal until dismissed.
- [ ] No keyboard traps elsewhere — users can always tab out of any region.
- [ ] Keyboard shortcuts (if any) do not conflict with assistive technology shortcuts.

## Screen reader support

- [ ] Every page has a meaningful `<title>`.
- [ ] Page structure uses semantic HTML: `<header>`, `<nav>`, `<main>`, `<footer>`, `<article>`, `<section>`.
- [ ] Headings (`<h1>` through `<h6>`) are used in hierarchical order. No `<h4>` directly under `<h2>` without `<h3>` between.
- [ ] Form controls have associated `<label>` elements (not just `placeholder` text).
- [ ] Images have meaningful `alt` text. Decorative images have `alt=""`.
- [ ] Buttons say what they do (`<button>Save changes</button>`, not `<button>Click</button>` or icon-only without an accessible name).
- [ ] ARIA roles are used only where native HTML semantics are insufficient. Default to HTML; reach for ARIA second.
- [ ] Dynamic content updates (errors, success states, loading indicators) are announced via `aria-live` regions where appropriate.

## Colour and contrast

- [ ] Text contrast meets WCAG AA: 4.5:1 for normal text, 3:1 for large text (≥18pt regular or ≥14pt bold).
- [ ] Interactive UI components and graphical objects meet 3:1 contrast against adjacent colours.
- [ ] Information is **never conveyed by colour alone**. Use icons, text, or patterns in addition.
- [ ] Focus indicators meet 3:1 contrast against the unfocused state and adjacent colours.

## Forms

- [ ] Every input has an associated label.
- [ ] Required fields are indicated in text, not just visual styling.
- [ ] Error messages are associated with their input via `aria-describedby` or equivalent.
- [ ] Errors are announced when they appear.
- [ ] Error messages explain *what is wrong* and *what to do*, not just "Invalid input."
- [ ] Form submission preserves user input if it fails — never wipe a long form on a single validation error.

## Media

- [ ] Videos have captions (open or closed).
- [ ] Audio content has transcripts.
- [ ] Auto-playing media has a clear pause/stop control.
- [ ] Animations respect `prefers-reduced-motion`. Provide a non-animated alternative or disable non-essential motion.

## Touch targets

- [ ] Interactive targets are at least 24×24 CSS pixels (WCAG 2.2 minimum). 44×44 is recommended.
- [ ] Adjacent interactive elements have enough spacing to prevent accidental activation.

## Time limits

- [ ] If the interface has session timeouts or time-limited actions, users are warned in advance.
- [ ] Users can extend, postpone, or disable time limits where the spec allows it.

## Language

- [ ] The page declares its primary language via `<html lang="...">`.
- [ ] Content in another language uses inline `lang` attributes to mark the change.

## Testing

- [ ] Automated accessibility tools (e.g. axe-core, Lighthouse) run in CI. Findings are addressed, not ignored.
- [ ] Manual keyboard-only navigation tests are part of UAT.
- [ ] Manual screen reader tests cover primary user flows (use platform-native readers — NVDA on Windows, VoiceOver on macOS/iOS, TalkBack on Android).
- [ ] Accessibility findings are tracked at the same priority as functional findings.

## What automated tools cannot catch

Automated tools detect roughly 30–40% of accessibility issues. They cannot catch:

- Whether `alt` text is *meaningful* (only whether it exists).
- Whether the keyboard tab order makes sense (only whether elements are reachable).
- Whether ARIA roles are used correctly (only whether they're syntactically valid).
- Whether error messages are *helpful* (only whether they exist).
- Whether the content is understandable to users with cognitive disabilities.

Manual review and user testing with assistive technology cover the rest.

## References

- WCAG 2.2 Quick Reference: https://www.w3.org/WAI/WCAG22/quickref/
- WAI-ARIA Authoring Practices: https://www.w3.org/WAI/ARIA/apg/
- WebAIM articles and resources: https://webaim.org/articles/
- The A11y Project Checklist: https://www.a11yproject.com/checklist/
- Inclusive Components (Heydon Pickering): https://inclusive-components.design/
