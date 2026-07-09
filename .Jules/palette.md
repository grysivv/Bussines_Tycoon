## 2024-11-20 - Windows Forms Accessibility Standards
**Learning:** WinForms does not use web-based ARIA attributes (like `aria-label`). Instead, screen readers and accessibility tools rely on the `AccessibleName` property, while sighted users benefit from the `ToolTip` component for icon-only interactive elements.
**Action:** Always set both `AccessibleName` and add a `ToolTip` (using `_toolTip.SetToolTip()`) for any icon-only `Button` or control in Windows Forms applications to ensure both full accessibility and a good UX.
## 2024-07-09 - Accessibility for Icon-only Buttons in WinForms
**Learning:** In Windows Forms applications, explicitly setting the `AccessibleName` property is required for screen readers to correctly announce icon-only or custom-painted buttons that do not have a standard text property. Standard tooltips alone aren't sufficient.
**Action:** Always assign both `AccessibleName` and `ToolTip` properties for interactive UI elements that are visually represented by icons.
