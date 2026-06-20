# Build and Validation

## Prerequisites

Install a .NET 10 SDK and, for the browser sample, the WebAssembly workload:

```powershell
dotnet workload install wasm-tools
```

## Build the Runtime

```powershell
dotnet build .\src\PowerShell.Wasm\PowerShell.Wasm.csproj
```

## Publish the Browser Host

```powershell
dotnet publish .\samples\BrowserHost\PSWasm.BrowserHost.csproj -c Release -r browser-wasm -o publish /p:UseAppHost=false
```

The static files are emitted under:

```text
publish/wwwroot
```

## Publish Browser Flavors

Browser payload optimization uses feature-gated publish flavors. The default browser host is still the full runtime. For clean flavor outputs and size measurements:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor core,dom,crypto,web,dom-web-crypto,dom-web-azure-auth
```

The helper produces package-shaped flavor outputs by default and removes the BrowserHost demo `index.html` / sample `.ps1` files. Pass `-IncludeSampleHost` when a runnable demo page is intentionally needed.

For a static page that needs DOM binding, `Invoke-WebRequest`, and browser-safe HMAC/Base64/URI helper coverage:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor dom-web-crypto
```

For a static page that needs DOM binding, `Invoke-WebRequest`, and user-delegated Entra access tokens:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor dom-web-azure-auth
```

To produce host-ready flavor folders such as `/dom-web-crypto/app.js` and `/v0.1.0/dom-web-crypto/app.js`:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor core,dom-web-crypto,dom-web-azure-auth -HostedRoot .\artifacts\HostedBrowserFlavors -HostedVersion v0.1.0
```

The direct publish form is:

```powershell
dotnet publish .\samples\BrowserHost\PSWasm.BrowserHost.csproj -c Release -r browser-wasm -o .\artifacts\BrowserFlavors\dom-web-crypto /p:UseAppHost=false /p:PSWasmEnableDom=true /p:PSWasmEnableWeb=true /p:PSWasmEnableCrypto=true
```

Measure any published browser payload:

```powershell
.\tools\Measure-BrowserPayload.ps1 -Path .\artifacts\BrowserFlavors\dom-web-crypto\wwwroot -SummaryOnly
```

See [[Runtime Flavors and Payload Optimization|Runtime-Flavors-and-Payload-Optimization]] for flavor intent and static-app consumption shape.

## Maintainer Checks

These checks are for maintainers and agents changing PSWasm internals. They are not required to use the browser sample.

Run the console smoke harness:

```powershell
dotnet run --project .\samples\ConsoleSmoke\ConsoleSmoke.csproj
```

Run assertion-based runtime verification:

```powershell
dotnet run --project .\tests\PowerShell.Wasm.Verify\PowerShell.Wasm.Verify.csproj --configuration Release
```

Publish-check the browser host:

```powershell
dotnet publish .\samples\BrowserHost\PSWasm.BrowserHost.csproj -c Release -r browser-wasm -o .\artifacts\BrowserHost /p:UseAppHost=false --no-restore
```

When browser package size or feature gating changes, publish and measure clean flavors:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor core,dom,crypto,web,dom-web-crypto,dom-web-azure-auth -HostedRoot .\artifacts\BrowserFlavorHosted -HostedVersion v-local -NoRestore
```

Run package-shape, hosted URL shape, and feature-gating smoke checks:

```powershell
.\tests\BrowserFlavorSmoke\Invoke-BrowserFlavorSmoke.ps1 -NoRestore
```

Run the real browser DOM smoke test after DOM command or browser DOM bridge changes:

```powershell
.\tests\BrowserDomSmoke\Invoke-BrowserDomSmoke.ps1
```

If headless Edge or Chrome cannot be launched in the current environment, run the manual smoke server and open the printed URL in Microsoft Edge Tools for VS Code or the VS Code integrated browser:

```powershell
.\tests\BrowserDomSmoke\Invoke-BrowserDomSmoke.ps1 -Manual
```

The manual check is successful when the page starts with `DOM event handler ready.`, changing the name field and clicking the button updates the status text, and the browser console has no PSWasm errors.

## Repository Layout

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
  Real browser DOM smoke test for app.js, JSExport/JSImport wiring, DOM event registration, preventDefault, and PowerShell event callbacks.

tests/BrowserFlavorSmoke
  Browser package flavor smoke test for publish shape, payload measurement, and feature-gated command behavior.
```

## GitHub Pages

This repo deploys the browser host with GitHub Actions. After the workflow succeeds, the static loader is available at:

```html
<script type="module" src="https://ayanmullick.github.io/PSWasm/app.js"></script>
```

The Pages artifact also includes hosted flavor loaders:

```html
<script type="module" src="https://ayanmullick.github.io/PSWasm/dom-web-crypto/app.js"></script>
```

For browser-safe user-delegated Entra auth:

```html
<script type="module" src="https://ayanmullick.github.io/PSWasm/dom-web-azure-auth/app.js"></script>
```

Manual Pages workflow runs can set `hosted_version`, for example `v0.1.0`, to publish a stable versioned loader:

```html
<script type="module" src="https://ayanmullick.github.io/PSWasm/v0.1.0/dom-web-crypto/app.js"></script>
```
