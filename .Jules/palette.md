## 2024-11-20 - Windows Forms Accessibility Standards
**Learning:** WinForms does not use web-based ARIA attributes (like `aria-label`). Instead, screen readers and accessibility tools rely on the `AccessibleName` property, while sighted users benefit from the `ToolTip` component for icon-only interactive elements.
**Action:** Always set both `AccessibleName` and add a `ToolTip` (using `_toolTip.SetToolTip()`) for any icon-only `Button` or control in Windows Forms applications to ensure both full accessibility and a good UX.
## 2024-11-20 - Adding AccessibleName to custom controls
**Learning:** Custom-drawn WinForms controls (like navigation buttons in ThemeManager) don't automatically provide text to screen readers if they lack a standard `Text` property. We must explicitly set `AccessibleName`.
**Action:** Always set `AccessibleName` for custom-painted UI components so screen readers can correctly identify them.
