## 2024-11-20 - Windows Forms Accessibility Standards
**Learning:** WinForms does not use web-based ARIA attributes (like `aria-label`). Instead, screen readers and accessibility tools rely on the `AccessibleName` property, while sighted users benefit from the `ToolTip` component for icon-only interactive elements.
**Action:** Always set both `AccessibleName` and add a `ToolTip` (using `_toolTip.SetToolTip()`) for any icon-only `Button` or control in Windows Forms applications to ensure both full accessibility and a good UX.

## 2024-11-21 - Custom-painted WinForms Buttons Accessibility
**Learning:** In WinForms, buttons that use custom 'Paint' events instead of the standard 'Text' property are invisible to screen readers unless specifically configured.
**Action:** Always set the `AccessibleName` property when creating custom-painted buttons (e.g., in ThemeManager) to ensure they are readable by screen readers.
