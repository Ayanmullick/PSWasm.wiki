# Runtime Flavors and Payload Optimization

PSWasm browser pages must load `app.js` and the matching `_framework/**` assets. Publishing through GitHub Pages, GitHub Packages, npm, or a local copy step changes distribution, but it does not by itself reduce the browser runtime payload. Payload reduction comes from publishing a browser flavor that does not root features the page does not need.

## Browser Flavors

The browser host supports these MSBuild properties:

```powershell
/p:PSWasmEnableDom=true|false
/p:PSWasmEnableCrypto=true|false
/p:PSWasmEnableWeb=true|false
```

The default remains the full browser host:

* DOM commands enabled
* browser-safe .NET crypto/text helpers enabled
* `Invoke-WebRequest` enabled
* existing samples and verifier behavior preserved

Named flavor intent:

| Flavor | DOM | Web Request | Crypto/Text Helpers | Use When |
| --- | --- | --- | --- | --- |
| `core` | off | off | off | The page only needs parser/runtime/basic commands. |
| `dom` | on | off | off | The page needs `New-DomSession`, DOM event binding, and DOM read/write commands. |
| `crypto` | off | off | on | The page needs `[Convert]`, `[Text.Encoding]`, `[System.Security.Cryptography.HMACSHA256]`, or `[Uri]`, but not DOM commands or HTTP. |
| `web` | off | on | off | The page needs `Invoke-WebRequest`, but not DOM commands or PSWasm's crypto/text bridge. |
| `dom-crypto` | on | off | on | The page needs DOM interaction and signing helpers, but not browser HTTP from PSWasm. |
| `dom-web-crypto` | on | on | on | The page needs DOM interaction, `Invoke-WebRequest`, and browser-safe signing helpers. |
| `full` | on | on | on | Same current full browser host behavior. |

For a static page that binds form events and sends signed browser-safe web requests, use `dom-web-crypto`.

## Publish Clean Flavors

Use the helper to publish clean output folders and measure each payload:

```powershell
.\tools\Publish-BrowserFlavors.ps1 -Flavor core,dom,crypto,web,dom-web-crypto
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
.\tools\Publish-BrowserFlavors.ps1 -Flavor core,dom-web-crypto -HostedRoot .\artifacts\HostedBrowserFlavors -HostedVersion v0.1.0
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
  v0.1.0/
    core/
      app.js
      app.d.ts
      _framework/
    dom-web-crypto/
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
| `core` | 3.60 MB | 1.15 MB |
| `dom-web-crypto` | 4.01 MB | 1.29 MB |

Treat these numbers as a release-build reference point, not a fixed contract. Exact sizes can move when the .NET browser runtime, SDK, trimming behavior, or rooted framework assets change.

## Validate Flavor Packaging

Run the browser flavor smoke test after changing feature flags, publish shape, or package-size behavior:

```powershell
.\tests\BrowserFlavorSmoke\Invoke-BrowserFlavorSmoke.ps1 -NoRestore
```

The smoke test verifies core flavor command exclusions, package-only output shape, and expected framework assets for `core` and `dom-web-crypto`.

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
