# Getting Started

## Choose one library

| Your app | Project to reference | XAML namespace |
| --- | --- | --- |
| WPF | [FluentX.TitleBar.Wpf](https://github.com/RuchirChawdhry/FluentX.TitleBar/tree/main/src/FluentX.TitleBar.Wpf) | `clr-namespace:FluentX.TitleBar.Wpf;assembly=FluentX.TitleBar.Wpf` |
| WinUI 3 | [FluentX.TitleBar.WinUI](https://github.com/RuchirChawdhry/FluentX.TitleBar/tree/main/src/FluentX.TitleBar.WinUI) | `using:FluentX.TitleBar.WinUI` |

Both projects target `net10.0-windows10.0.19041.0`. WinUI 3 also uses the Windows App SDK; see [the dependency versions in the repo](https://github.com/RuchirChawdhry/FluentX.TitleBar/blob/main/Directory.Packages.props). This is the target framework, not a compatibility claim for every Windows or SDK version.

Clone the repository and add a project reference to the matching library from your app. These instructions use source references and do not require a published NuGet package.

## Add the control

Declare the namespace on your existing window or page. Use the WPF or WinUI declaration, not both:

```xml
<!-- WPF -->
xmlns:fx="clr-namespace:FluentX.TitleBar.Wpf;assembly=FluentX.TitleBar.Wpf"

<!-- WinUI 3 -->
xmlns:fx="using:FluentX.TitleBar.WinUI"
```

Then place the control above your app content. This markup works with either declaration:

```xml
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="*" />
    </Grid.RowDefinitions>
    <fx:FluentTitleBar Grid.Row="0" Title="Workspace" />
    <TextBlock Grid.Row="1" Text="Your app content goes here." />
</Grid>
```

For your first run, keep the normal system title bar. This places FluentX.TitleBar in the client area, where you can confirm it renders without changing dragging or caption buttons. Once it works, add the [Command/Search Bar](https://github.com/RuchirChawdhry/FluentX.TitleBar/wiki/Command-and-Search), or read [how to integrate with native chrome](https://github.com/RuchirChawdhry/FluentX.TitleBar/wiki/Styling-and-Window-Integration).
