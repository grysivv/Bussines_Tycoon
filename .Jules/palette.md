## 2024-11-20 - Windows Forms Accessibility Standards
**Learning:** WinForms does not use web-based ARIA attributes (like `aria-label`). Instead, screen readers and accessibility tools rely on the `AccessibleName` property, while sighted users benefit from the `ToolTip` component for icon-only interactive elements.
**Action:** Always set both `AccessibleName` and add a `ToolTip` (using `_toolTip.SetToolTip()`) for any icon-only `Button` or control in Windows Forms applications to ensure both full accessibility and a good UX.
## 2024-05-24 - Accessibility in WinForms
**Learning:** In Windows Forms applications, interactive UI elements like icon-only buttons or custom-painted buttons without a visible `Text` property require explicit `AccessibleName` and `ToolTip` properties for accessibility, as they do not use web-based ARIA labels.
**Action:** When creating custom controls or icon-only buttons in WinForms, always ensure both a ToolTip and an AccessibleName are set. For helper methods, consider setting both simultaneously to prevent omissions.
