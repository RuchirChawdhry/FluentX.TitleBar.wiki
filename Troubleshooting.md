# Troubleshooting

| Symptom | Check |
| --- | --- |
| XAML can't resolve `FluentTitleBar` | Verify the app references the matching framework project and uses the namespace in [Getting Started](https://github.com/RuchirChawdhry/FluentX.TitleBar/wiki/Getting-Started). |
| The bar appears below the native title bar | This is expected in the client-area setup. Configure custom chrome in the host only if you need to replace the normal presentation. |
| The Command/Search Bar looks right but doesn't search | `CenterContent` hosts your UI. Bind its text, suggestions, and commands to app logic. |
| Ctrl+K does nothing or fires another action | Add the host shortcut and check for a duplicate binding on the focused control or a parent. See [Command and Search](https://github.com/RuchirChawdhry/FluentX.TitleBar/wiki/Command-and-Search). |
| Buttons or input stop getting clicks with custom chrome | Make sure the host doesn't treat the interactive area as a drag surface. Verify with stock chrome to isolate the cause. |
| Search or tabs crowd out other controls | Check `CenterMinWidth` and `CenterMaxWidth`, especially at narrow widths. `CenterWidthRatio` is not applied by the default templates. |
| WinUI sidebar toggle stays hidden | The current default template leaves it collapsed. Provide your own navigation button or customize the template. |
| Settings and quick actions don't respond | Put a control with an explicit command in the relevant content slot. The default template does not wire those commands automatically. |
| Build can't find a compatible .NET SDK | Run `dotnet --version` from the repo root and compare it to [global.json](https://github.com/RuchirChawdhry/FluentX.TitleBar/blob/main/global.json). |
| Tests report no matches | Check the TRX counts and whether the project actually contains tests and has the right adapter. Zero tests do not demonstrate behavior. |

When filing an [issue](https://github.com/RuchirChawdhry/FluentX.TitleBar/issues), include the framework, Windows and .NET versions, the smallest XAML example that reproduces the issue, and whether native chrome is enabled. For layout or focus problems, include the window width, display scaling, and the exact steps to reproduce.
