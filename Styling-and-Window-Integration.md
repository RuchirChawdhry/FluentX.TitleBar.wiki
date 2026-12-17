# Styling and Window Integration

## Start with the control surface

The default control uses a transparent background, a 48-unit height, and Segoe UI Variable at size 14. Set `Height`, `Background`, `FontFamily`, or `FontSize` on the control or in an app style. Give slotted buttons and inputs styles from your app so they look and behave like the rest of it.

The framework-specific resource dictionaries in [WPF](https://github.com/RuchirChawdhry/FluentX.TitleBar/blob/main/src/FluentX.TitleBar.Wpf/Themes/FluentXTitleBar.xaml) and [WinUI](https://github.com/RuchirChawdhry/FluentX.TitleBar/blob/main/src/FluentX.TitleBar.WinUI/Themes/FluentXTitleBar.xaml) are the source of the default style values. Their color keys do not automatically follow window activation or guarantee theme switching. For a custom theme, check the actual template bindings before overriding resources.

Treat the center width as a budget. Lower `CenterMinWidth` if the title or tabs compete with search, give the bar concise labels, and move secondary controls into a menu if they crowd the window. Match foreground and background contrast in active, inactive, light, dark, and high-contrast states where your app supports them.

## Keep window chrome separate

- **Client area:** Place FluentX.TitleBar inside the window and keep the stock title bar. Use this first to isolate layout and input.
- **WPF custom chrome:** The host owns `WindowChrome`, hit testing, window commands, and resize borders. See [WPF WindowChrome](https://learn.microsoft.com/dotnet/api/system.windows.shell.windowchrome).
- **WinUI 3 custom chrome:** The host owns whether content extends into the title bar, which area can be dragged, and how interactive regions work. See [Windows App SDK title bar customization](https://learn.microsoft.com/en-us/windows/apps/develop/title-bar).

Test dragging in blank space separately from clicking buttons and typing in the Command/Search Bar. Also check minimize, maximize, restore, resize, display-scale changes, and the system menu. A successful build doesn't verify these interactions.
