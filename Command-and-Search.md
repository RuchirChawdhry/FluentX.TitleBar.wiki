# Command and Search

## Place the bar in the center slot

Use `CenterContent` to host your own Command/Search Bar. A plain input works to prove placement and keyboard focus:

```xml
<fx:FluentTitleBar Title="Workspace"
                   CenterMinWidth="180"
                   CenterMaxWidth="440">
    <fx:FluentTitleBar.CenterContent>
        <TextBox x:Name="CommandSearch"
                 AutomationProperties.Name="Command or search" />
    </fx:FluentTitleBar.CenterContent>
</fx:FluentTitleBar>
```

Replace the input with your own search component or palette trigger. Search queries, results, command execution, and focus restoration belong to the host app. Neither package implements a palette or registers Ctrl+K.

## Wire Ctrl+K in the host

**WPF:** In the host window, add this inside `Window.InputBindings`. Expose `FocusCommandSearchCommand` through the window's data context. Its execution should focus `CommandSearch` or open your palette and focus its input.

```xml
<KeyBinding Key="K" Modifiers="Control"
            Command="{Binding FocusCommandSearchCommand}" />
```

**WinUI 3:** Add a keyboard accelerator to a suitable element in your window's visual tree, for example the root `Grid`:

```xml
<Grid.KeyboardAccelerators>
    <KeyboardAccelerator Key="K" Modifiers="Control"
                         Invoked="OnCommandSearchInvoked" />
</Grid.KeyboardAccelerators>
```

In the window's code-behind:

```csharp
private void OnCommandSearchInvoked(
    Microsoft.UI.Xaml.Input.KeyboardAccelerator sender,
    Microsoft.UI.Xaml.Input.KeyboardAcceleratorInvokedEventArgs args)
{
    args.Handled = CommandSearch.Focus(Microsoft.UI.Xaml.FocusState.Programmatic);
}
```

If the callback opens a palette instead, wait until the palette input is available before moving focus. Make the shortcut discoverable alongside the visible control.

## Check the keyboard flow

- Ctrl+K works with focus in the main content and from a second interactive control.
- The input has an accessible name and visible focus. Tab and Shift+Tab reach the rest of the UI in a sensible order.
- Escape closes an open palette and restores focus to its previous location.
- In a narrow window, the bar stays usable without covering navigation or caption buttons.
- With custom chrome enabled, the center input still receives pointer clicks.

References: [WPF input bindings](https://learn.microsoft.com/dotnet/api/System.Windows.Input.InputBindingCollection.Add) and [WinUI keyboard accelerators](https://learn.microsoft.com/en-us/windows/apps/develop/input/keyboard-accelerators).
