## 2024-11-20 - Windows Forms Accessibility Standards
**Learning:** WinForms does not use web-based ARIA attributes (like `aria-label`). Instead, screen readers and accessibility tools rely on the `AccessibleName` property, while sighted users benefit from the `ToolTip` component for icon-only interactive elements.
**Action:** Always set both `AccessibleName` and add a `ToolTip` (using `_toolTip.SetToolTip()`) for any icon-only `Button` or control in Windows Forms applications to ensure both full accessibility and a good UX.

## 2024-11-20 - Custom Drawn Controls Accessibility
**Learning:** For custom-painted WinForms buttons (like those generated via `e.Graphics.DrawString`), screen readers cannot infer the label from the visual text drawing. Furthermore, buttons using Unicode character symbols as labels need explicit semantic text to be readable by screen readers.
**Action:** Always assign `AccessibleName` alongside the `ToolTip` or explicitly in the `CreateHudNavButton` factory to expose an accurate semantic description for accessibility tools.
