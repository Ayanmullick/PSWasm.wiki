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
* `Invoke-WebRequest` enabled
* browser-safe Azure auth commands enabled
* existing samples and verifier behavior preserved

Named flavor intent:

| Flavor | DOM | Web Request | Crypto/Text Helpers | Azure Auth | Use When |
| --- | --- | --- | --- | --- | --- |
| `core` | off | off | off | off | The page only needs parser/runtime/basic commands. |
| `dom` | on | off | off | off | The page needs `New-DomSession`, DOM event binding, DOM read/write commands, or browser storage binding. |
| `crypto` | off | off | on | off | The page needs `[Convert]`, `[Text.Encoding]`, `[System.Security.Cryptography.HMACSHA256]`, or `[Uri]`, but not DOM commands or HTTP. |
| `web` | off | on | off | off | The page needs `Invoke-WebRequest`, but not DOM commands or PSWasm's crypto/text bridge. |
| `azure-auth` | off | off | off | on | The page only needs user-delegated browser Entra auth commands. |
| `dom-crypto` | on | off | on | off | The page needs DOM interaction and signing helpers, but not browser HTTP from PSWasm. |
| `dom-web` | on | on | off | off | The page needs DOM interaction and `Invoke-WebRequest`, but not crypto helpers. |
| `web-crypto` | off | on | on | off | The page needs `Invoke-WebRequest` and crypto/text helpers, but not DOM commands. |
| `web-azure-auth` | off | on | off | on | The page needs `Invoke-WebRequest` and user-delegated Entra tokens, but not DOM commands. |
| `dom-web-crypto` | on | on | on | off | The page needs DOM interaction, `Invoke-WebRequest`, and browser-safe signing helpers. |
| `dom-web-azure-auth` | on | on | off | on | The page needs DOM interaction, `Invoke-WebRequest`, and user-delegated Entra tokens. |
| `dom-web-crypto-azure-auth` | on | on | on | on | The page needs all current optional browser-safe features. |
| `full` | on | on | on | on | Same current full browser host behavior. |

For a static page that binds form events and sends signed browser-safe web requests, use `dom-web-crypto`.
For a static page that binds form events and sends user-delegated Entra requests, use `dom-web-azure-auth`.

## Publish Clean Flavors

Use the helper to publish clean output folders and measure each payload:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor core,dom,crypto,web,dom-web-crypto,dom-web-azure-auth
```

The output is written under:

```text
artifacts/BrowserFlavors/<flavor>/wwwroot
```

By default, the helper removes the BrowserHost demo `index.html` and sample `.ps1` files after publish. The flavor output is meant to be an importable package containing:

* `app.js`
* `app.d.ts`
* `_framework/**`

Pass `-IncludeSampleHost` only when you intentionally want to keep the sample host page in the flavor folder.

For a single flavor:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor dom-web-crypto
```

To create folders that can be served directly from a static host:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor core,dom-web-crypto,dom-web-azure-auth -HostedRoot .\artifacts\HostedBrowserFlavors -HostedVersion v0.1.0
```

That produces this host-ready shape:

```text
artifacts/HostedBrowserFlavors/
  core/
    app.js
    app.d.ts
    _framework/
  dom-web-crypto/
    app.js
    app.d.ts
    _framework/
  dom-web-azure-auth/
    app.js
    app.d.ts
    _framework/
  v0.1.0/
    core/
      app.js
      app.d.ts
      _framework/
    dom-web-crypto/
      app.js
      app.d.ts
      _framework/
    dom-web-azure-auth/
      app.js
      app.d.ts
      _framework/
```

The unversioned flavor folders are convenient aliases. Versioned folders are better for production pages that should not silently move to a newer runtime.

For raw `dotnet publish` use:

```powershell
dotnet publish .\samples\BrowserHost\PSWasm.BrowserHost.csproj -c Release -r browser-wasm -o .\artifacts\BrowserFlavors\dom-web-crypto /p:UseAppHost=false /p:PSWasmEnableDom=true /p:PSWasmEnableWeb=true /p:PSWasmEnableCrypto=true
```

Raw `dotnet publish` keeps the BrowserHost demo files. For static app consumption, copy only `app.js`, `app.d.ts`, and `_framework/**` from the selected flavor output.

## Measure Payload

Measure a published `wwwroot`:

```powershell
.\tools\Measure-BrowserPayload.ps1 -Path .\artifacts\BrowserFlavors\dom-web-crypto\wwwroot
```

The measurement reports both:

* raw resource size
* expected static transfer size when `.br` or `.gz` sidecar files exist

Use a clean publish folder for size comparisons. Reusing an old publish folder can leave stale hashed `.wasm` and `.dat` files behind, which makes the folder look larger than the files a clean page actually references.

## Current Smoke Baseline

The current browser flavor smoke test gives this baseline for the degree of optimization to expect:

| Flavor | Raw Size | Expected Transfer Size |
| --- | ---: | ---: |
| `core` | 3.64 MB | 1.16 MB |
| `dom-web-crypto` | 4.06 MB | 1.31 MB |
| `dom-web-azure-auth` | 4.06 MB | 1.30 MB |

Treat these numbers as a release-build reference point, not a fixed contract. Exact sizes can move when the .NET browser runtime, SDK, trimming behavior, or rooted framework assets change.

## Validate Flavor Packaging

Run the browser flavor smoke test after changing feature flags, publish shape, or package-size behavior:

```powershell
.\tests\BrowserFlavorSmoke\Invoke-BrowserFlavorSmoke.ps1 -NoRestore
```

The smoke test verifies core flavor command exclusions, package-only output shape, and expected framework assets for `core` and `dom-web-crypto`.
It also verifies the package shape for `dom-web-azure-auth`.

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

`PSWasmEnableCrypto=false` removes the browser-safe .NET helper bridge for:

* `[Convert]::FromBase64String(...)`
* `[Convert]::ToBase64String(...)`
* `[Text.Encoding]::UTF8.GetBytes(...)`
* `[System.Security.Cryptography.HMACSHA256]::HashData(...)`
* `[Uri]::EscapeDataString(...)`
* `[Uri]::UnescapeDataString(...)`

String instance helpers such as `.ToLowerInvariant()` and `.Trim()` remain in the core bridge because they do not root the cryptographic browser assets.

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
<script type="module" src="https://ayanmullick.github.io/PSWasm/dom-web-crypto/app.js"></script>
```

For stable production consumption, use a versioned path when one is published:

```html
<script type="module" src="https://ayanmullick.github.io/PSWasm/v0.1.0/dom-web-crypto/app.js"></script>
```

Each hosted `app.js` must be served beside its own matching `_framework/**` folder. Do not mix `app.js` from one flavor or version with `_framework/**` assets from another flavor or version.
