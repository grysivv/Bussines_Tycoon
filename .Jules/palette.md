## 2026-07-04 - Accessible Names for WinForms Custom Controls
**Learning:** In Windows Forms applications, setting the `ToolTip` property does not automatically provide accessibility text for screen readers (unlike web ARIA labels). Custom-painted buttons and icon-only buttons need their `AccessibleName` property explicitly set to be readable by screen readers.
**Action:** When adding tooltips to icon-only controls, always set `AccessibleName` simultaneously. Standardize this via a shared extension method.
