## 2024-11-20 - Windows Forms Accessibility Standards
**Learning:** WinForms does not use web-based ARIA attributes (like `aria-label`). Instead, screen readers and accessibility tools rely on the `AccessibleName` property, while sighted users benefit from the `ToolTip` component for icon-only interactive elements.
**Action:** Always set both `AccessibleName` and add a `ToolTip` (using `_toolTip.SetToolTip()`) for any icon-only `Button` or control in Windows Forms applications to ensure both full accessibility and a good UX.

## 2026-07-12 - Custom Painted Buttons in WinForms
**Learning:** Buttons that rely on a custom `Paint` event instead of the standard `Text` property to display their label/icon are completely invisible to screen readers unless the `AccessibleName` property is explicitly set.
**Action:** Whenever implementing a custom painted button, immediately assign the descriptive label to `AccessibleName` so assistive technologies can read it.
