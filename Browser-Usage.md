# Browser Usage

The browser host is intended to be PowerShell-first. Static pages write PowerShell in `<script type="pwsh">` blocks and import `app.js` once at the end of the page.

## Inline Scripts

```html
<script type="pwsh">
$Dom = New-DomSession -Name Main -Target '#app'
function Write-BrowserSummary {
    Get-Date -Format 'yyyy-MM-dd HH:mm:ss'
    'Target=' + $Dom.Target
    Get-Command *-DomSession | Select-Object -ExpandProperty Name
}
</script>

<hr>

<script type="pwsh">
Write-BrowserSummary
Get-DomSession Main | Select-Object Id Name Target State
Remove-DomSession Main
</script>

<script type="module" src="https://ayanmullick.github.io/PSWasm/app.js"></script>
```

The import runs the PowerShell blocks at runtime and inserts a `<pre class="pswasm-output">` output block after each script. Normal HTML between scripts, such as `<hr>`, is still rendered by the browser.
For DOM-only script blocks that update existing page elements directly, use `data-pswasm-output="none"` to suppress the generated success output block while still showing runtime failures.

Inline PowerShell blocks share one PSWasm runtime session by default. Variables, functions, preferences, `$Error`, and DOM session handles created in an earlier block are available to later blocks.

<!-- pswasm-codepen:01-hello-pswasm -->
<details>
<summary>View lesson 1 preview: Hello, PSWasm</summary>

[![Hello, PSWasm lesson preview](images/codepen/01-hello-pswasm.png)](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-1)

</details>

[Open lesson 1 · Hello, PSWasm in CodePen](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-1).
<!-- /pswasm-codepen:01-hello-pswasm -->

## External `.ps1` Scripts

PowerShell can also live in a same-origin `.ps1` file referenced from the page. External and inline `type="pwsh"` scripts run in document order and share the same default session:

```html
<script type="pwsh" src="./sample.ps1"></script>
<script type="module" src="https://ayanmullick.github.io/PSWasm/app.js"></script>
```

The browser fetches external scripts relative to the page URL. Normal browser fetch rules apply, including CORS for cross-origin `.ps1` files.

External `.ps1` files get normal PowerShell syntax highlighting in editors, but PSWasm-specific browser commands may still need an authoring/stub module for clean IntelliSense and diagnostics.

## Hosted Runtime Flavors

Static pages can import a hosted trimmed runtime flavor when they do not want to serve PSWasm binaries from the consuming app:

```html
<script type="pwsh" src="./sample.ps1"></script>
<script type="module" src="https://ayanmullick.github.io/PSWasm/web/app.js"></script>
```

For a production page that needs a fixed version, copy the published flavor into a versioned directory on your own site. For example, if you serve version `v0.1.0` under `/pswasm/`, use this loader.

```html
<script type="module" src="/pswasm/v0.1.0/web/app.js"></script>
```

Use `AzAuth` when the page needs DOM interaction, `Invoke-WebRequest`, browser-safe crypto helpers, and user-delegated Entra access tokens:

```html
<script type="pwsh" src="./app.ps1"></script>
<script type="module" src="https://ayanmullick.github.io/PSWasm/AzAuth/app.js"></script>
```

The hosted loader and its `_framework/**` assets are flavor-specific and version-specific. Do not mix `app.js` from one flavor or version with framework assets from another.

## Browser Environment Values

For browser proofs of concept, environment values can be passed with one browser global before importing `app.js` and read from PowerShell with `$env:Name`:

```html
<script>
window.pswasmEnvironment = {
  DemoValue: "..."
};
</script>
```

Do not treat this as a production secret boundary. Any value sent to a static browser app is visible to the browser user.

## JavaScript API

The published browser module includes `app.d.ts` beside `app.js` for editors and static-app tooling. The JavaScript API is available for custom hosts, but the default static-page path does not require creating JavaScript sessions manually.

Useful exports include:

* `executePowerShell(script, options)`
* `executePowerShellResult(script, options)`
* `createPowerShellSession(options)`
* `executePowerShellSession(session, script)`
* `executePowerShellSessionResult(session, script)`
* `disposePowerShellSession(session)`
* `runPowerShellScripts(options)`
* `renderPowerShellResult(result, target)`
* `renderPowerShellOutput(text, target)`

The browser DevTools console is still JavaScript. To call PSWasm from DevTools, import the module and call a JavaScript helper:

```javascript
const pswasm = await import("https://ayanmullick.github.io/PSWasm/app.js?v=latest")
console.log(await pswasm.executePowerShell("Write-Output 'hello'"))
```

<!-- pswasm-codepen:07-persistent-session -->
<details>
<summary>View lesson 7 preview: Persistent Session</summary>

[![Persistent Session lesson preview](images/codepen/07-persistent-session.png)](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-7)

</details>

[Open lesson 7 · Persistent Session in CodePen](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-7).
<!-- /pswasm-codepen:07-persistent-session -->

## Cache Busting

If a static host or CodePen keeps an old browser bundle in cache after a new deployment, add a version query string:

```html
<script type="module" src="https://ayanmullick.github.io/PSWasm/app.js?v=latest"></script>
```

## Static App Package Shape

The static browser package must include `app.js` and the matching `_framework/**` assets together. Include `app.d.ts` when JavaScript editor help is useful. Azure Static Web Apps only cares about the final static output folder; it does not care whether those files arrived through GitHub Pages, a local copy step, npm, or another static packaging flow.

Use [[Runtime Flavors and Payload Optimization|Runtime-Flavors-and-Payload-Optimization]] when a static app should publish a smaller browser flavor such as `web` or `AzAuth` instead of the full hosted loader.
