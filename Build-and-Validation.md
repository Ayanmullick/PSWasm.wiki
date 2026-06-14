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
```

## GitHub Pages

This repo deploys the browser host with GitHub Actions. After the workflow succeeds, the static loader is available at:

```html
<script type="module" src="https://ayanmullick.github.io/PSWasm/app.js"></script>
```

