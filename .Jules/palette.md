## 2024-11-20 - Windows Forms Accessibility Standards
**Learning:** WinForms does not use web-based ARIA attributes (like `aria-label`). Instead, screen readers and accessibility tools rely on the `AccessibleName` property, while sighted users benefit from the `ToolTip` component for icon-only interactive elements.
**Action:** Always set both `AccessibleName` and add a `ToolTip` (using `_toolTip.SetToolTip()`) for any icon-only `Button` or control in Windows Forms applications to ensure both full accessibility and a good UX.
## 2024-07-10 - Screen Reader Accessibility in Windows Forms
**Learning:** This application heavily relies on custom painted buttons (e.g., `ThemeManager.CreateHudNavButton`) and icon-only buttons with tooltips where the standard `Text` property isn't set or used visually. This makes them invisible/unclear to screen readers by default.
**Action:** When adding tooltips or labels to custom UI elements, ensure the `AccessibleName` property is also mapped to the descriptive text (as done in `ButtonExtensions.ToolTipText` and `ThemeManager`).
