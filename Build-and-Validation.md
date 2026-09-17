# Build and Validation

## Prerequisites

Install a .NET 10 SDK and, for the browser sample, the WebAssembly workload:

```powershell
dotnet workload install wasm-tools
```

Run the following commands from the PSWasm repository root. On Windows, start PowerShell with `pwsh.exe -NoProfile`.

The examples use `--no-restore` or `-NoRestore` and assume the required projects have already been restored. A fresh checkout or a changed intermediate-output path needs restore assets at the new location. Each feature combination has a separate intermediate directory, so restore `core`, `web`, and `full`/`AzAuth` with their matching feature flags before running no-restore flavor checks. For agent-run work, dependency restores, downloads, and tool installations require explicit user approval.

## Workspace Output

Generated output and local working state live under the ignored `.WorkDir/` directory:

<details>
<summary>Output directory layout</summary>

```text
.WorkDir/
  build/
    bin/         Compiled output, separated by project and feature combination.
    obj/         Intermediate output and restore assets for each combination.
    publish/     BrowserHost, BrowserFlavors, and BrowserFlavorHosted outputs.
    package/     NuGet packages when packing projects.
  TestResults/   Browser smoke sites, packages, and structured test reports.
  temp/          Temporary storage for workspace tool commands.
  logs/          Local tool and server logs.
  browser-profiles/  Preserved older profiles; current DOM checks use the VS Code-owned profile.
  checkouts/     Independent Git checkouts, including PSWasm.wiki and repository audits.
  legacy/        Preserved generated output from before the directory migration.
```

</details>

Use `tools/Invoke-WorkspaceCommand.ps1` for direct tool commands. It sets the child process's `TEMP`, `TMP`, and `TMPDIR` to `.WorkDir/temp/` and restores the caller's environment afterward. The publish and browser smoke scripts scope their own tool invocations through this wrapper.

Preserve `.WorkDir/checkouts/` and its Git metadata. Never delete `.WorkDir/` as a whole; clean only the specific generated output that needs rebuilding. The local `PSWasm-with-wiki.code-workspace` opens `.WorkDir/checkouts/PSWasm.wiki` as a separate workspace folder.

### Workspace Path Safety

The wrapper, flavor publisher, and browser DOM smoke coordinator share `tools/WorkspacePathSafety.ps1`. It preflights protected paths from the workspace root to the target and inspects selected source/output trees before recursive copying or deletion. Existing workspace-containment, dedicated-output-root, and source/destination-overlap restrictions still apply. Unrelated checkouts and private notes are not part of these scans.

<details>
<summary>Windows reparse tags and metadata inspection</summary>

On Windows, ordinary files and directories are allowed. Reparse points are allowed only for the documented `IO_REPARSE_TAG_CLOUD` through `IO_REPARSE_TAG_CLOUD_F` family, including `IO_REPARSE_TAG_CLOUD_E` (`0x9000E01A`). These are Cloud Files tags used by cloud sync engines; a reparse point is not necessarily a symbolic link. Symbolic links, junctions, all other tags, and metadata-query errors are rejected. See Microsoft's [reparse tag table](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-fscc/c8e77b37-3909-4fe6-a4ea-2b9d423b1ee4).

Windows metadata inspection uses an exact-path [`FindFirstFileW`](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-findfirstfilew) query, which reports a symbolic link's metadata rather than its target. It does not open file contents. Other platforms retain the no-symbolic-links policy without loading Windows APIs.

</details>

Local file availability is a user-managed prerequisite. Before working with Codex in Visual Studio Code, make all workspace files locally available and keep them available while working. The helper does not check offline or recall flags; an allowed cloud tag does not establish that file content is present. Path containment, symbolic-link and junction rejection, and the cloud-tag allowlist remain enforced.

The helper does not change reparse tags, hydrate or pin content, install dependencies, or modify cloud sync, Git, or sandbox settings. It is a scoped preflight, not a sandbox: concurrent path replacement or cloud dehydration can race later operations. It also does not audit every dependency accessed by an arbitrary native command run through the wrapper or guarantee zero network activity.

Run the focused path-safety regression check from a `pwsh.exe -NoProfile` shell:

```powershell
.\tools\Invoke-WorkspaceCommand.ps1 pwsh -NoProfile -File .\tests\WorkspacePathSafety\Test-WorkspacePathSafety.ps1
```

Its evidence stays under `.WorkDir/TestResults/PathSafety/`. Local regression tests, including simulated cloud metadata, do not establish universal cloud sync compatibility. After moving, run the build, publishing, package, and integrated-browser checks from the authorized destination workspace with required files locally available. This end-to-end check in the destination workspace remains separate from pre-move validation.

## Build the Runtime

```powershell
.\tools\Invoke-WorkspaceCommand.ps1 dotnet build .\src\PowerShell.Wasm\PowerShell.Wasm.csproj --no-restore
```

## Publish the Browser Host

```powershell
.\tools\Invoke-WorkspaceCommand.ps1 dotnet publish .\samples\BrowserHost\PSWasm.BrowserHost.csproj `
  -c Release -r browser-wasm -o .\.WorkDir\build\publish\BrowserHost /p:UseAppHost=false --no-restore
```

The static files are emitted under:

```text
.WorkDir/build/publish/BrowserHost/wwwroot
```

## Publish Browser Flavors

Browser payload optimization uses feature-gated publish flavors. The default browser host is still the full runtime. For clean flavor outputs and size measurements:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor core,web,AzAuth,full -NoRestore
```

The helper produces package-shaped flavor outputs by default and removes the BrowserHost demo `index.html` / sample `.ps1` files. Pass `-IncludeSampleHost` when a runnable demo page is intentionally needed.

<details>
<summary>Individual flavors, versioned hosting, and direct publish options</summary>

For a static page that needs DOM binding and `Invoke-WebRequest`:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor web -NoRestore
```

For a static page that needs DOM binding, `Invoke-WebRequest`, browser-safe crypto helpers, and user-delegated Entra access tokens:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor AzAuth -NoRestore
```

To produce host-ready flavor folders such as `/web/app.js` and `/v0.1.0/web/app.js`:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor core,web,AzAuth,full `
  -HostedRoot .\.WorkDir\build\publish\BrowserFlavorHosted -HostedVersion v0.1.0 -NoRestore
```

The direct publish form is:

```powershell
.\tools\Invoke-WorkspaceCommand.ps1 dotnet publish .\samples\BrowserHost\PSWasm.BrowserHost.csproj `
  -c Release -r browser-wasm -o .\.WorkDir\build\publish\BrowserFlavors\web /p:UseAppHost=false `
  /p:PSWasmEnableDom=true /p:PSWasmEnableWeb=true /p:PSWasmEnableCrypto=false /p:PSWasmEnableAzureAuth=false --no-restore
```

</details>

Measure any published browser payload:

```powershell
.\tools\Measure-BrowserPayload.ps1 -Path .\.WorkDir\build\publish\BrowserFlavors\web\wwwroot -SummaryOnly
```

See [[Runtime Flavors and Payload Optimization|Runtime-Flavors-and-Payload-Optimization]] for flavor intent and static-app consumption shape.

## Maintainer Checks

These checks are for maintainers and agents changing PSWasm internals. They are not required to use the browser sample.

Run the console smoke harness:

```powershell
.\tools\Invoke-WorkspaceCommand.ps1 dotnet run --project .\samples\ConsoleSmoke\ConsoleSmoke.csproj --no-restore
```

Run assertion-based runtime verification:

```powershell
.\tools\Invoke-WorkspaceCommand.ps1 dotnet run --project .\tests\PowerShell.Wasm.Verify\PowerShell.Wasm.Verify.csproj `
  --configuration Release --no-restore
```

Publish-check the browser host:

```powershell
.\tools\Invoke-WorkspaceCommand.ps1 dotnet publish .\samples\BrowserHost\PSWasm.BrowserHost.csproj `
  -c Release -r browser-wasm -o .\.WorkDir\build\publish\BrowserHost /p:UseAppHost=false --no-restore
```

When browser package size or feature gating changes, publish and measure clean flavors:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor core,web,AzAuth,full `
  -HostedRoot .\.WorkDir\build\publish\BrowserFlavorHosted -HostedVersion v-local -NoRestore
```

Run package-shape, hosted URL shape, and feature-gating smoke checks:

```powershell
.\tests\BrowserFlavorSmoke\Invoke-BrowserFlavorSmoke.ps1 -NoRestore
```

The flavor smoke test writes its generated packages and reports to `.WorkDir/TestResults/BrowserFlavorSmoke/`.

### Browser DOM Smoke Through the Integrated Browser

Run this check after DOM command or browser DOM bridge changes. It requires a connected VS Code `integrated_browser` MCP, an already installed `dotnet serve`, and restored BrowserHost dependencies. Preflight with the MCP's `browser_status` before starting. If the MCP is unavailable, the check is blocked; do not launch a standalone browser as a fallback.

Start the CLI from the PSWasm repository root and leave it running:

```powershell
.\tests\BrowserDomSmoke\Invoke-BrowserDomSmoke.ps1
```

<details>
<summary>Smoke startup options and run ID allocation</summary>

By default, it publishes BrowserHost with `--no-restore`, copies the published assets and smoke fixture into `.WorkDir/TestResults/BrowserDomSmoke/<runId>/site/`, starts its own `dotnet serve`, and prints a run ID and URL. Use `-SkipPublish` only when the existing BrowserHost publish is current. `-Port` selects an unused port (default `5010`), and `-TimeoutSeconds` controls the report wait after server startup (default `180`).

New run IDs use the readable UTC format `yyyyMMdd-HHmmssZ`, such as `20260917-143025Z`. Existing names are skipped using suffixes `-02` through `-999`, with allocation serialized by an exclusive lock so script processes do not reuse one another's run folders. The empty `.WorkDir/TestResults/BrowserDomSmoke/.run-id.lock` file remains in place; do not delete it while allocators may be running. Existing GUID-named runs and their evidence are preserved, and legacy GUID report IDs remain supported with the same exact-match, waiting-state, and deadline checks.

</details>

Use MCP to open the printed URL in a dedicated tab, then evaluate:

```javascript
await globalThis.runPSWasmBrowserSmoke()
```

Capture the returned report object as JSON in that run directory's `submission.json`. Save the object itself, without an MCP response envelope, Markdown, or a prose summary. Submit that file from another shell while the original CLI is waiting:

```powershell
.\tests\BrowserDomSmoke\Invoke-BrowserDomSmoke.ps1 `
  -ResultPath .\.WorkDir\TestResults\BrowserDomSmoke\<runId>\submission.json
```

Replace `<runId>` with the printed ID. `-ResultPath` also accepts an absolute path under the browser smoke results directory; relative paths resolve from the current directory. For a correctly quoted report, `-ResultJson '<JSON>'` is also supported.

The submit command validates the report schema, run ID, timestamps, and expected assertions before creating `result.json`. A passing report must contain every expected assertion in order with no failures or errors. A rejected submission does not complete the waiting run. The original CLI exits `0` for a validated pass or `1` for a failed report, timeout, or server cleanup failure, and stops only the server it started. Read that original exit status before reporting success. Close only the MCP tab created for the test after capturing the report.

<details>
<summary>Per-run evidence files</summary>

Each run keeps its local evidence:

```text
.WorkDir/TestResults/BrowserDomSmoke/<runId>/
  run.json          Run identity, URL, expected checks, deadline, and final state.
  site/             Isolated published assets and browser assertion module.
  submission.json   Raw browser report captured by the MCP orchestrator.
  result.json       Validated report, or the CLI's failure/timeout report.
  server.out.log
  server.err.log
```

</details>

The assertions cover DOM events and storage bindings, JavaScript runtime/session APIs, external script ordering, browser errors, and cleanup that restores the affected storage values. The browser profile belongs to VS Code; the test creates no standalone profile. SDKs and tool caches remain shared. This workflow needs MCP orchestration to run the browser assertions and return their report; the PowerShell script does not connect to MCP itself or complete unattended from one command. It does not exercise a live Azure sign-in.

## Repository Layout

<details>
<summary>Runtime, samples, and test project directories</summary>

```text
src/PowerShell.Wasm
  Browser-safe PowerShell parser, AST profile, executor, and command registry.

samples/BrowserHost
  User-facing static browser-wasm host that reads <script type="pwsh"> blocks at runtime.
  This is the sample published by GitHub Pages and the main reference for static web apps.

samples/ConsoleSmoke
  Maintainer/agent smoke harness for the runtime without the WebAssembly workload.
  This is not an end-user sample. It exists for quick parser, operator, command, and host-command checks while changing PSWasm.

tests/PowerShell.Wasm.Verify
  Assertion-based runtime checks for operators, streams, built-ins, splatting, and object pipelines.

tests/BrowserDomSmoke
  Integrated-browser DOM and runtime API assertions with an isolated site and validated per-run JSON reports.

tests/BrowserFlavorSmoke
  Browser package flavor smoke test for publish shape, payload measurement, and feature-gated command behavior.
```

</details>

## GitHub Pages

This repo deploys the browser host with GitHub Actions. After the workflow succeeds, the static loader is available at:

```html
<script type="module" src="https://ayanmullick.github.io/PSWasm/app.js"></script>
```

<details>
<summary>Hosted flavor and versioned loader alternatives</summary>

The Pages artifact also includes hosted flavor loaders:

```html
<script type="module" src="https://ayanmullick.github.io/PSWasm/web/app.js"></script>
```

For browser-safe user-delegated Entra auth:

```html
<script type="module" src="https://ayanmullick.github.io/PSWasm/AzAuth/app.js"></script>
```

Manual Pages workflow runs can set `hosted_version`, for example `v0.1.0`, to publish a stable versioned loader:

```html
<script type="module" src="https://ayanmullick.github.io/PSWasm/v0.1.0/web/app.js"></script>
```

</details>
