## 2024-11-20 - Windows Forms Accessibility Standards
**Learning:** WinForms does not use web-based ARIA attributes (like `aria-label`). Instead, screen readers and accessibility tools rely on the `AccessibleName` property, while sighted users benefit from the `ToolTip` component for icon-only interactive elements.
**Action:** Always set both `AccessibleName` and add a `ToolTip` (using `_toolTip.SetToolTip()`) for any icon-only `Button` or control in Windows Forms applications to ensure both full accessibility and a good UX.

## 2024-07-05 - Windows Forms Custom Buttons Accessibility
**Learning:** For custom-painted buttons (buttons without explicit `Text` property that render icon and text via `Paint` event) and small icon-only time control buttons, screen readers cannot extract text automatically. `AccessibleName` needs to be set explicitly.
**Action:** Always assign `AccessibleName` when creating custom-painted buttons (e.g. HUD navigation) or when adding tooltips to icon-only controls.
