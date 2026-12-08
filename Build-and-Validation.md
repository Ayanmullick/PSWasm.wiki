# Build and Validation

## Prerequisites

Use the .NET 10 SDK selected by the repository's `global.json`. PowerShell 7 is required for the `.ps1` tools, the `wasm-tools` workload for browser publishing, and `dotnet-serve` for the local sample and browser smoke server. Install the workload and server tool if they are not already available:

```powershell
dotnet workload install wasm-tools
dotnet tool install --global dotnet-serve
```

Run the examples from the repository root in PowerShell 7 (`pwsh -NoProfile`). `dotnet build` and `dotnet publish` restore dependencies by default, which can download missing packages. The flavor publisher also restores by default. Add `--no-restore` or `-NoRestore` only when matching restore assets already exist. Each feature combination has a separate intermediate directory, so a previous full-runtime restore does not prepare every trimmed flavor.

## Generated Output

Build outputs and test reports live under the ignored `.WorkDir/` directory:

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
```

</details>

Clean only the specific generated output directory that needs rebuilding. Do not delete `.WorkDir/` as a whole; it may also contain reports or other local files that should be retained.

## Build the Runtime

```powershell
dotnet build .\src\PowerShell.Wasm\PowerShell.Wasm.csproj
```

## Publish the Browser Host

```powershell
dotnet publish .\samples\BrowserHost\PSWasm.BrowserHost.csproj `
  -c Release -r browser-wasm -o .\.WorkDir\build\publish\BrowserHost /p:UseAppHost=false
```

The static files are emitted under `.WorkDir/build/publish/BrowserHost/wwwroot`. Serve them over HTTP:

```powershell
dotnet serve --directory ./.WorkDir/build/publish/BrowserHost/wwwroot --port 5010 --address 127.0.0.1
```

Open `http://127.0.0.1:5010/`, then stop the server with Ctrl+C. Choose another unused loopback port if needed.

## Publish Browser Flavors

Browser payload optimization uses feature-gated publish flavors. The default browser host is still the full runtime. For clean flavor outputs and size measurements:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor core,web,AzAuth,full
```

The helper produces package-shaped flavor outputs by default and removes the BrowserHost demo `index.html` / sample `.ps1` files. Pass `-IncludeSampleHost` when a runnable demo page is intentionally needed.

<details>
<summary>Individual flavors, versioned hosting, and direct publish options</summary>

For a static page that needs DOM binding and `Invoke-WebRequest`:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor web
```

For a static page that needs DOM binding, `Invoke-WebRequest`, browser-safe crypto helpers, and user-delegated Entra access tokens:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor AzAuth
```

To produce host-ready flavor folders such as `/web/app.js` and `/v0.1.0/web/app.js`:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor core,web,AzAuth,full `
  -HostedRoot .\.WorkDir\build\publish\BrowserFlavorHosted -HostedVersion v0.1.0
```

The direct publish form is:

```powershell
dotnet publish .\samples\BrowserHost\PSWasm.BrowserHost.csproj `
  -c Release -r browser-wasm -o .\.WorkDir\build\publish\BrowserFlavors\web /p:UseAppHost=false `
  /p:PSWasmEnableDom=true /p:PSWasmEnableWeb=true /p:PSWasmEnableCrypto=false /p:PSWasmEnableAzureAuth=false
```

</details>

Measure any published browser payload:

```powershell
.\tools\Measure-BrowserPayload.ps1 -Path .\.WorkDir\build\publish\BrowserFlavors\web\wwwroot -SummaryOnly
```

See [[Runtime Flavors and Payload Optimization|Runtime-Flavors-and-Payload-Optimization]] for flavor intent and static-app consumption shape.

## Maintainer Checks

These checks are for contributors changing PSWasm internals. They are not required to use the browser sample. Run the runtime verifier for runtime changes; also publish BrowserHost for browser-host or interop changes, check all four flavors for packaging changes, and run browser DOM smoke for DOM or browser bridge changes.

Run the console smoke harness:

```powershell
dotnet run --project .\samples\ConsoleSmoke\ConsoleSmoke.csproj
```

Run assertion-based runtime verification:

```powershell
dotnet run --project .\tests\PowerShell.Wasm.Verify\PowerShell.Wasm.Verify.csproj `
  --configuration Release
```

Publish-check the browser host:

```powershell
dotnet publish .\samples\BrowserHost\PSWasm.BrowserHost.csproj `
  -c Release -r browser-wasm -o .\.WorkDir\build\publish\BrowserHost /p:UseAppHost=false
```

When browser package size or feature gating changes, publish and measure clean flavors:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor core,web,AzAuth,full `
  -HostedRoot .\.WorkDir\build\publish\BrowserFlavorHosted -HostedVersion v-local
```

Run package-shape, hosted URL shape, and feature-gating smoke checks:

```powershell
.\tests\BrowserFlavorSmoke\Invoke-BrowserFlavorSmoke.ps1
```

The flavor smoke test writes its generated packages and reports to `.WorkDir/TestResults/BrowserFlavorSmoke/`.

After changing publisher output handling, also run its dependency-free regression checks:

```powershell
pwsh -NoProfile -File ./tests/BrowserFlavorSmoke/Test-Publishing.ps1
```

These verify output containment, source/destination overlap, and link handling around package replacement. Evidence stays under `.WorkDir/TestResults/Publishing/`.

### Native PowerShell LTS parity

Use the latest PowerShell LTS servicing release as the reference. Identify the LTS series in the lifecycle table and its exact patch in the PowerShell releases. Start that version with `pwsh -NoProfile`. Build the managed Release verifier and publish BrowserHost from the same checkout. [PowerShell lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/powershell) · [PowerShell releases](https://github.com/PowerShell/PowerShell/releases)

The local comparison harness lives in the Git-ignored `.WorkDir/tests/LanguageParity/` directory. On a checkout with the harness, run the following commands from the repository root. Set `$ltsVersion` to the selected version. The script checks the running `pwsh` version and records the native results, the managed assembly hash, and any managed mismatches.

```powershell
$assembly = './.WorkDir/build/bin/PowerShell.Wasm-d1w1c1a1/release/PowerShell.Wasm.dll'
$report = ./.WorkDir/tests/LanguageParity/Measure-LanguageParity.ps1 -ReferenceVersion $ltsVersion -RuntimeAssembly $assembly
$run = New-Item -ItemType Directory -Force -Path (Join-Path './.WorkDir/TestResults/Language' ([guid]::NewGuid().ToString('N')))
$report | ConvertTo-Json -Depth 10 | Set-Content -LiteralPath (Join-Path $run.FullName 'native.json') -Encoding utf8
if ($report.managed.failures.Count) { throw ($report.managed.failures | ConvertTo-Json -Depth 8) }
```

Stage `native.json` and `.WorkDir/tests/LanguageParity/compare-browser.mjs` alongside the freshly published loader and `_framework/` assets in an isolated test site. Serve it on loopback, open a page in that directory, and run this in the browser console.

```javascript
const { executePowerShellResult, createPowerShellSession } = await import('./app.js')
const { compareBrowserParity } = await import('./compare-browser.mjs')
const native = await (await fetch('./native.json')).json()
const result = await compareBrowserParity(native, executePowerShellResult, createPowerShellSession)
if (result.failures.length) throw new Error(JSON.stringify(result.failures))
console.log(result)
```

Keep the browser result with the native report and the identity of the published package. Each native script runs at the root of a fresh runspace. The comparison checks visible records in order. A marker distinguishes malformed scripts that never start from runtime errors that abort after execution begins. Add new edge cases to the local harness so all three engines run the same source.

Preserve raw records when an observation depends on the host. Windows and WebAssembly can use different line endings in generated diagnostics. For download progress, verify the initial count, increasing byte counts and their percentages, the final count, and the returned content. The browser and native HTTP transports can report different intermediate chunk sizes for the same response.

<a name="browser-dom-smoke-through-the-integrated-browser"></a>

### Browser DOM Smoke

Run this check after DOM command or browser DOM bridge changes. Use a browser with WebAssembly support and DevTools, or equivalent browser automation. The coordinator uses `dotnet-serve` and publishes with `--no-restore`, so restore BrowserHost for the chosen configuration before the first run:

```powershell
dotnet restore ./samples/BrowserHost/PSWasm.BrowserHost.csproj -r browser-wasm -p:Configuration=Release
```

Start the CLI from the PSWasm repository root and leave it running:

```powershell
.\tests\BrowserDomSmoke\Invoke-BrowserDomSmoke.ps1
```

<details>
<summary>Smoke startup options and run ID allocation</summary>

By default, it publishes BrowserHost with `--no-restore`, copies the published assets and smoke fixture into `.WorkDir/TestResults/BrowserDomSmoke/<runId>/site/`, starts its own `dotnet serve`, and prints a run ID and URL. Use `-SkipPublish` only when the existing BrowserHost publish is current. `-Port` selects an unused port (default `5010`), and `-TimeoutSeconds` controls the report wait after server startup (default `180`).

New run IDs use the readable UTC format `yyyyMMdd-HHmmssZ`, such as `20260917-143025Z`. Existing names are skipped using suffixes `-02` through `-999`, with allocation serialized by an exclusive lock so script processes do not reuse one another's run folders. The empty `.WorkDir/TestResults/BrowserDomSmoke/.run-id.lock` file remains in place; do not delete it while allocators may be running. Existing GUID-named runs and their evidence are preserved, and legacy GUID report IDs remain supported with the same exact-match, waiting-state, and deadline checks.

</details>

Open the printed URL in a new browser tab and run this in its DevTools console:

```javascript
const report = await globalThis.runPSWasmBrowserSmoke();
JSON.stringify(report, null, 2);
```

Save the resulting JSON text as that run directory's `submission.json`, without surrounding string quotes, console labels, Markdown, or an automation-tool response envelope. Browser automation can save the returned object directly. Use `-TimeoutSeconds 600` when more time is needed for manual report capture. Submit the file from another shell while the original CLI is waiting:

```powershell
.\tests\BrowserDomSmoke\Invoke-BrowserDomSmoke.ps1 `
  -ResultPath .\.WorkDir\TestResults\BrowserDomSmoke\<runId>\submission.json
```

Replace `<runId>` with the printed ID. `-ResultPath` also accepts an absolute path under the browser smoke results directory; relative paths resolve from the current directory. For a correctly quoted report, `-ResultJson '<JSON>'` is also supported.

The submit command validates the report schema, run ID, timestamps, and expected assertions before creating `result.json`. A passing report must contain every expected assertion in order with no failures or errors. A rejected submission does not complete the waiting run. The original CLI exits `0` for a validated pass or `1` for a failed report, timeout, or server cleanup failure, and stops only the server it started. Read that original exit status before reporting success. Close the test tab after capturing the report.

<details>
<summary>Per-run evidence files</summary>

Each run keeps its local evidence:

```text
.WorkDir/TestResults/BrowserDomSmoke/<runId>/
  run.json          Run identity, URL, expected checks, deadline, and final state.
  site/             Isolated published assets and browser assertion module.
  submission.json   Raw report captured from the browser.
  result.json       Validated report, or the CLI's failure/timeout report.
  server.out.log
  server.err.log
```

</details>

The assertions cover DOM events and storage bindings, JavaScript runtime/session APIs, external script ordering, browser errors, and cleanup that restores the affected storage values. The PowerShell CLI manages the site, report validation, and its server; a person or browser automation runs the assertions and returns their report. Starting the CLI alone does not complete an unattended browser check. Live Azure sign-in is outside this test. See the [Browser DOM Smoke README](https://github.com/Ayanmullick/PSWasm/blob/main/tests/BrowserDomSmoke/README.md) for the complete workflow.

After changes to run naming, allocation, or report routing, run the focused regression check:

```powershell
pwsh -NoProfile -File ./tests/BrowserDomSmoke/Test-RunIdentity.ps1
```

It verifies timestamp and legacy GUID formats, collision preservation, concurrent allocation, path containment, and exact report matching. Evidence stays under `.WorkDir/TestResults/RunIdentity/`. Changes to smoke orchestration also require failed-report, rejected-report, missing-report timeout, and server-cleanup checks. Record the original CLI exit status and preserve the generated reports; an interrupted or incomplete run is not a pass.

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
  Contributor smoke harness for the runtime without the WebAssembly workload.
  This is not an end-user sample. It exists for quick parser, operator, command, and host-command checks while changing PSWasm.

tests/PowerShell.Wasm.Verify
  Assertion-based runtime checks for operators, streams, built-ins, splatting, and object pipelines.

tests/BrowserDomSmoke
  Browser DOM and runtime API assertions with an isolated site and validated per-run JSON reports.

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

Setting `hosted_version` to `v0.1.0` on a manual Pages run includes the following URL in that deployment. An ordinary push replaces the site and omits that folder. To keep a pinned build available, retain the matching flavor assets on your own host.

```html
<script type="module" src="https://ayanmullick.github.io/PSWasm/v0.1.0/web/app.js"></script>
```

</details>
