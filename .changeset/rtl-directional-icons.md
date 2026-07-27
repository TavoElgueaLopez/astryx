---
'@astryxdesign/core': patch
---

[feat] RTL: flip directional navigation icons under RTL across Calendar, Lightbox, Carousel, and the Table expand/disclosure plugins. Phase 3 follow-up to the RTL direction API and the logical-property migration — semantic aria-labels stay unchanged.

- Calendar month navigation: the previous/next-month chevrons now point outward from the reader's flow — right in RTL, left in LTR for "previous"; the reverse for "next".
- Lightbox gallery prev/next and Carousel scroll prev/next chevrons flip the same way. Lightbox positioning was already migrated to `insetInlineStart`/`insetInlineEnd` in Phase 2, so the flipped icons land in the correctly mirrored slots.
- Table tree expander, expand-all toggle, grouped-rows group chevron, row-expansion inline/expand-all chevrons, and the row-expansion context-menu action all flip the base `chevronRight` to `chevronLeft` under RTL. The vertical `chevronDown` used for the expanded/open state (and the CSS-rotation-based expand animation) is direction-agnostic and left untouched.

Vertical chevrons (`chevronDown`/`chevronUp`) and Kbd arrow glyphs are intentionally not flipped.

@nynexman4464
