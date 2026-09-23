# PSWasm Wiki

PSWasm is a proof-of-concept browser WebAssembly runtime for a browser-safe PowerShell-compatible command surface.

The project goal is to let static web apps run PowerShell text directly in the browser without a build-time PowerShell-to-C# generation step. The runtime focuses on useful PowerShell syntax, operators, variables, hashtables, splatting, pipelines, stream output, browser-safe built-in commands, and a static browser package that can be imported into plain HTML pages.

<!-- pswasm-codepen:playground -->
Explore nine runnable lessons in the [PSWasm CodePen playground](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true).
<!-- /pswasm-codepen:playground -->

## Pages

* [[Runtime Scope|Runtime-Scope]] - supported browser-safe runtime surface and current limitations.
* [[Language Support|Language-Support]] - syntax, operators, control flow, functions, and examples.
* [[Browser Commands|Browser-Commands]] - available commands, streams, object pipeline commands, web requests, and DOM session handles.
* [[DOM Cmdlets|DOM-Cmdlets]] - PSWasm-specific browser DOM sessions, event binding, element read/write commands, and UI interaction flow.
* [[Browser Usage|Browser-Usage]] - using inline and external PowerShell scripts in static pages.
* [[Runtime Flavors and Payload Optimization|Runtime-Flavors-and-Payload-Optimization]] - publish smaller browser flavors and measure raw versus compressed transfer size.
* [[Build and Validation|Build-and-Validation]] - local build, publish, and verification commands.
* [[Architecture and Direction|Architecture-and-Direction]] - runtime shape, source references, browser safety boundaries, and future direction.

## Quick Start

```html
<script type="pwsh">
$Name = 'PSWasm'
Write-Output "Hello $Name"
</script>

<script type="module" src="https://ayanmullick.github.io/PSWasm/app.js"></script>
```

External same-origin `.ps1` files are also supported:

```html
<script type="pwsh" src="./sample.ps1"></script>
<script type="module" src="https://ayanmullick.github.io/PSWasm/app.js?v=latest"></script>
```

External and inline `type="pwsh"` scripts run in document order and share the same default runtime session.
