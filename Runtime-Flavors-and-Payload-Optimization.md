# Runtime Flavors and Payload Optimization

PSWasm browser pages must load `app.js` and the matching `_framework/**` assets. Publishing through GitHub Pages, GitHub Packages, npm, or a local copy step changes distribution, but it does not by itself reduce the browser runtime payload. Payload reduction comes from publishing a browser flavor that does not root features the page does not need.

## Browser Flavors

The browser host supports these MSBuild properties:

```powershell
/p:PSWasmEnableDom=true|false
/p:PSWasmEnableCrypto=true|false
/p:PSWasmEnableWeb=true|false
/p:PSWasmEnableAzureAuth=true|false
```

The default remains the full browser host:

* DOM commands enabled
* browser-safe .NET crypto/text helpers enabled
* browser HTTP commands enabled
* browser-safe Azure auth commands enabled
* existing samples and verifier behavior preserved

Named flavor intent:

| Flavor | DOM | Web HTTP | Crypto/Text Helpers | Azure Auth | Raw Size | Expected Transfer Size | Use When |
| --- | --- | --- | --- | --- | ---: | ---: | --- |
| `core` | off | off | off | off | 3.88 MB | 1.22 MB | The page only needs parser/runtime/basic commands and object-to-HTML formatting. |
| `web` | on | on | off | off | 4.28 MB | 1.36 MB | The page needs DOM interaction, browser storage binding, and browser HTTP commands. |
| `AzAuth` | on | on | on | on | 4.32 MB | 1.38 MB | The page needs DOM interaction, browser HTTP commands, browser-safe signing helpers, user-delegated Entra tokens, and authenticated Azure REST calls. |
| `full` | on | on | on | on | 4.32 MB | 1.38 MB | Same current full browser host behavior. |

Sizes are release-build smoke baselines measured with `tests/BrowserFlavorSmoke`. Treat them as guidance, not a fixed contract. Exact sizes can move when the .NET browser runtime, SDK, trimming behavior, or rooted framework assets change.

Use `web` for ordinary static web app UI and HTTP calls.
Use `AzAuth` for Azure user-authenticated browser apps. `AzAuth` includes the browser-safe crypto/text helper bridge and `Invoke-AzRestMethod` / `Invoke-AzRest`.

## Publish Clean Flavors

Run these commands from the PSWasm repository root with dependencies already restored. Each feature combination has a separate intermediate directory under `.WorkDir/build/obj/`; restore `core`, `web`, and `full`/`AzAuth` with their matching flags before using `-NoRestore` or `--no-restore`. Agent-run restores and dependency downloads require explicit user approval.

The publish helper scopes its child tools' temporary storage to `.WorkDir/temp/`. For direct tool commands, use `tools/Invoke-WorkspaceCommand.ps1` as shown below. See [[Build and Validation|Build-and-Validation]] for the workspace layout. Preserve `.WorkDir/checkouts/`, including its independent Git repositories; never clean `.WorkDir/` as a whole.

Use the helper to publish clean output folders and measure each payload:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor core,web,AzAuth,full -NoRestore
```

The output is written under:

```text
.WorkDir/build/publish/BrowserFlavors/<flavor>/wwwroot
```

By default, the helper removes the BrowserHost demo `index.html` and sample `.ps1` files after publish. The flavor output is meant to be an importable package containing:

* `app.js`
* `app.d.ts`
* `_framework/**`

Pass `-IncludeSampleHost` only when you intentionally want to keep the sample host page in the flavor folder.

For a single flavor:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor web -NoRestore
```

To create folders that can be served directly from a static host:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor core,web,AzAuth,full `
  -HostedRoot .\.WorkDir\build\publish\BrowserFlavorHosted -HostedVersion v0.1.0 -NoRestore
```

That produces this host-ready shape:

```text
.WorkDir/build/publish/BrowserFlavorHosted/
  core/
    app.js
    app.d.ts
    _framework/
  web/
    app.js
    app.d.ts
    _framework/
  AzAuth/
    app.js
    app.d.ts
    _framework/
  full/
    app.js
    app.d.ts
    _framework/
  v0.1.0/
    core/
      app.js
      app.d.ts
      _framework/
    web/
      app.js
      app.d.ts
      _framework/
    AzAuth/
      app.js
      app.d.ts
      _framework/
    full/
      app.js
      app.d.ts
      _framework/
```

The unversioned flavor folders are convenient aliases. Versioned folders are better for production pages that should not silently move to a newer runtime.

For raw `dotnet publish` use:

```powershell
.\tools\Invoke-WorkspaceCommand.ps1 dotnet publish .\samples\BrowserHost\PSWasm.BrowserHost.csproj `
  -c Release -r browser-wasm -o .\.WorkDir\build\publish\BrowserFlavors\web /p:UseAppHost=false `
  /p:PSWasmEnableDom=true /p:PSWasmEnableWeb=true /p:PSWasmEnableCrypto=false /p:PSWasmEnableAzureAuth=false --no-restore
```

Raw `dotnet publish` keeps the BrowserHost demo files. For static app consumption, copy only `app.js`, `app.d.ts`, and `_framework/**` from the selected flavor output.

## Measure Payload

Measure a published `wwwroot`:

```powershell
.\tools\Measure-BrowserPayload.ps1 -Path .\.WorkDir\build\publish\BrowserFlavors\web\wwwroot
```

The measurement reports both:

* raw resource size
* expected static transfer size when `.br` or `.gz` sidecar files exist

Use a clean publish folder for size comparisons. Reusing an old publish folder can leave stale hashed `.wasm` and `.dat` files behind, which makes the folder look larger than the files a clean page actually references.

## Validate Flavor Packaging

Run the browser flavor smoke test after changing feature flags, publish shape, or package-size behavior:

```powershell
.\tests\BrowserFlavorSmoke\Invoke-BrowserFlavorSmoke.ps1 -NoRestore
```

The smoke test verifies command exclusions, package-only output shape, expected framework assets, hosted folder shape, and auth bridge presence for `core`, `web`, `AzAuth`, and `full`.

Generated smoke packages and reports are written under `.WorkDir/TestResults/BrowserFlavorSmoke/`.

## What Each Flag Removes

`PSWasmEnableDom=false` removes the DOM command implementations and browser DOM host interop class from the publish:

* `New-DomSession`
* `Get-DomSession`
* `Remove-DomSession`
* `Get-DomText`
* `Set-DomText`
* `Get-DomValue`
* `Set-DomProperty`
* `Register-DomEvent`
* `Get-DomStorageItem`
* `Set-DomStorageItem`
* `Remove-DomStorageItem`
* `Clear-DomStorage`
* `Register-DomStorageBinding`

`PSWasmEnableWeb=false` removes browser HTTP command coverage:

* `Invoke-WebRequest`
* `iwr`
* `Invoke-RestMethod`
* `irm`

`PSWasmEnableCrypto=false` removes the browser-safe .NET helper bridge for:

* `[Convert]::FromBase64String(...)`
* `[Convert]::ToBase64String(...)`
* `[Text.Encoding]::UTF8.GetBytes(...)`
* `[System.Security.Cryptography.HMACSHA256]::HashData(...)`
* `[Uri]::EscapeDataString(...)`
* `[Uri]::UnescapeDataString(...)`

Core allowlisted helpers such as string methods, `[Math]`, `[DateTime]`, `[DateTimeOffset]`, `[TimeSpan]`, `[TimeZoneInfo]`, `ArrayList`, and generic `List<T>` remain available when crypto is disabled because they do not root the cryptographic browser assets.

This flag removes PSWasm's cryptographic helper bridge. The .NET browser runtime can still publish a small `System.Security.Cryptography` asset if another framework component roots it.

`PSWasmEnableAzureAuth=false` removes browser-safe Az-style user auth commands:

* `Connect-AzAccount`
* `Get-AzAccessToken`
* `Get-AzContext`
* `Disconnect-AzAccount`

This flag removes the C# command surface. The JavaScript loader still contains the small lazy auth bridge, but MSAL.js is not loaded unless those commands are present and invoked.

## Consumption Shape

Copy or publish the selected flavor's package assets into the final static app output. A page should import the selected local loader:

```html
<script type="pwsh" src="./sample.ps1"></script>
<script type="module" src="./pswasm/app.js"></script>
```

The `./pswasm` folder must include `app.js` and the matching `_framework/**` folder from the same publish output. Include `app.d.ts` when you want editor help for JavaScript imports.

When PSWasm is hosted separately, import the selected flavor directly:

```html
<script type="pwsh" src="./sample.ps1"></script>
<script type="module" src="https://ayanmullick.github.io/PSWasm/web/app.js"></script>
```

For stable production consumption, use a versioned path when one is published:

```html
<script type="module" src="https://ayanmullick.github.io/PSWasm/v0.1.0/web/app.js"></script>
```

Each hosted `app.js` must be served beside its own matching `_framework/**` folder. Do not mix `app.js` from one flavor or version with `_framework/**` assets from another flavor or version.
