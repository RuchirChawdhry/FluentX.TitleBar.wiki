# Control Reference

Both libraries expose a `FluentTitleBar` control with matching public property names. The default templates are not identical; check the platform notes below before relying on a property.

| Property | Default template behavior |
| --- | --- |
| `Title` | Displays plain text; defaults to an empty string. |
| `AppContent` | Hosts an app icon or other identifying content on the left. |
| `NavigationContent` | Hosts navigation controls on the left. |
| `TabsContent` | Hosts caller-supplied tabs on the left. The control does not manage tab selection. |
| `CenterContent` | Hosts the Command/Search Bar or another center control. |
| `ActionsContent` | Hosts primary actions on the right. |
| `QuickActionsContent`, `SettingsContent` | Host secondary actions and settings UI on the right. The app supplies the controls and commands. |
| `CenterMinWidth`, `CenterMaxWidth` | Bound to the center presenter; defaults are 240 and 600 device-independent units. Empty content slots collapse. |
| `CenterWidthRatio` | Exposed with default `0.4`, but not used by the current default templates. |
| `ShowSidebarToggle`, `SidebarToggleCommand` | WPF reveals and binds the button when enabled. WinUI binds the command but leaves the button collapsed in the default template. Use a caller-supplied button if you need matching behavior now. |
| `IsSidebarOpen` | Exposed as state; it does not open or close a navigation pane by itself. |
| `ShowQuickActions`, `ShowSettings` | Exposed, but not bound to visibility in the current default templates. Leave the associated content unset to hide the slot. |
| `WindowMenuCommand`, `QuickActionsCommand`, `SettingsCommand` | Exposed, but not connected to buttons by the default templates. Bind the commands on your own controls. |

The `PART_CaptionButtons` presenter is a template placeholder, not an implementation of minimize, maximize, or close. Start with system caption buttons and integrate custom chrome separately.

See the [WPF](https://github.com/RuchirChawdhry/FluentX.TitleBar/blob/main/src/FluentX.TitleBar.Wpf/Themes/Generic.xaml) and [WinUI](https://github.com/RuchirChawdhry/FluentX.TitleBar/blob/main/src/FluentX.TitleBar.WinUI/Themes/Generic.xaml) templates for the exact bindings.
