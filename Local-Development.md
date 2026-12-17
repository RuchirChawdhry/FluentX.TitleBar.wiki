# Local Development

Use Windows, the .NET SDK selected by [global.json](https://github.com/RuchirChawdhry/FluentX.TitleBar/blob/main/global.json), PowerShell 7, and [Go Task](https://taskfile.dev/) for the local commands. The solution contains two libraries, two gallery apps, and two test projects. Build the whole solution if you touch shared behavior or templates.

| Command | What it does |
| --- | --- |
| `task` | Lists available tasks. |
| `task build` | Builds the solution in Release mode. |
| `task build CONFIG=Debug` | Builds in Debug mode. |
| `task test` | Runs both test projects and writes TRX reports under `artifacts/test-results/`. |
| `task run:wpf` / `task run:winui` | Launches the corresponding gallery project. These are starting hosts; they do not exercise every integration. |
| `task check` | Builds, runs test discovery and execution, and creates preview packages and checksums. |
| `task pack PACKAGE_VERSION=0.0.0-local` | Writes both local packages to `artifacts/packages/`. Does not publish. |
| `task clean CONFIG=Debug` | Cleans build outputs for the selected configuration. |

Inspect the TRX counts before reporting that tests passed. A suite with no tests can still exit successfully during local validation. The release gate requires passing tests in both suites. Local `task pack` bypasses that gate by design for packaging experiments.

For a UI change, build both variants and test a real host with narrow and wide windows, keyboard-only navigation, focus in the center input, and an unset slot on each side. If you change native chrome, run the window checks in [Styling and Window Integration](https://github.com/RuchirChawdhry/FluentX.TitleBar/wiki/Styling-and-Window-Integration). The [Taskfile](https://github.com/RuchirChawdhry/FluentX.TitleBar/blob/main/Taskfile.yml) is the source of truth for flags and output locations.
