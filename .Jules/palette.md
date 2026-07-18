## 2024-11-20 - Windows Forms Accessibility Standards
**Learning:** WinForms does not use web-based ARIA attributes (like `aria-label`). Instead, screen readers and accessibility tools rely on the `AccessibleName` property, while sighted users benefit from the `ToolTip` component for icon-only interactive elements.
**Action:** Always set both `AccessibleName` and add a `ToolTip` (using `_toolTip.SetToolTip()`) for any icon-only `Button` or control in Windows Forms applications to ensure both full accessibility and a good UX.

## 2024-11-20 - Synchronization of Tooltip and AccessibleName
**Learning:** Tooltips and AccessibleNames often share the same text purpose for interactive elements lacking explicit `Text`. Rather than updating each button individually across a WinForms app, utility extensions like `ToolTipText` can be enhanced to synchronize both properties simultaneously to avoid missing accessibility.
**Action:** Enhance extension methods for setting attributes (like tooltips) to auto-fill accessibility descriptors if they are empty.
