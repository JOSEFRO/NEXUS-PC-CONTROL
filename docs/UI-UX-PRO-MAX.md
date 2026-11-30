# NEXUS PC CONTROL — UI/UX Pro Max Standard

## Product identity
A Windows desktop utility for storage, file organization, PC maintenance, and system control. Premium, trustworthy, fast, and functional—not a gaming dashboard.

## Visual direction
- Dark graphite and navy surfaces; restrained cyan/blue technical accent.
- Dense but readable information; clear file/storage hierarchy.
- Use clear icons and labels; never rely on color alone.
- Avoid gratuitous glow, glass panels, neon decoration, and oversized cards.
- Use compact tables/lists when managing files or storage; reserve cards for summary metrics.

## UX rules
- Make destructive actions explicit, confirm irreversible operations, and show recoverable errors.
- Explain what a storage category or scan result means.
- Never imply cleanup, deletion, or optimization occurred unless the action succeeded.
- Provide loading, empty, error, and success feedback.
- Keyboard access, readable contrast, clear focus states, and responsive layouts.
- Respect system preferences and avoid distracting motion.

## Workflow
Inspect current implementation before editing. Reuse components and tokens, make focused changes, preserve existing functionality, and avoid adding dependencies without justification. Verify with the project's build/type checks and review mobile/responsive behavior where applicable.

## Safety boundaries
Do not delete user files, alter system settings, or execute maintenance actions as part of a visual redesign. UI changes must not silently change file-operation behavior.
