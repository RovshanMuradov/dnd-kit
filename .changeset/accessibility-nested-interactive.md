---
'@dnd-kit/dom': patch
---

The `Accessibility` plugin now uses `role="group"` instead of `role="button"` for draggable activators that contain nested interactive elements, avoiding invalid nested controls and omitting `aria-pressed` for those activators.
