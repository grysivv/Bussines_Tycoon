## 2024-11-20 - Windows Forms Accessibility Standards
**Learning:** WinForms does not use web-based ARIA attributes (like `aria-label`). Instead, screen readers and accessibility tools rely on the `AccessibleName` property, while sighted users benefit from the `ToolTip` component for icon-only interactive elements.
**Action:** Always set both `AccessibleName` and add a `ToolTip` (using `_toolTip.SetToolTip()`) for any icon-only `Button` or control in Windows Forms applications to ensure both full accessibility and a good UX.
## 2026-07-19 - WinForms Custom Painted Buttons Accessibility
**Learning:** In WinForms applications, buttons that use custom `Paint` events instead of the standard `Text` property (such as navigation buttons in `ThemeManager`) are invisible to screen readers by default. They require the `AccessibleName` property to be explicitly set. Additionally, they require custom focus indicators inside their `Paint` event.
**Action:** When implementing custom-painted buttons or icon-only buttons in WinForms, always ensure `AccessibleName` is set and add custom visual focus indicators inside the `Paint` event when `Focused` is true.
