# Architecture and Direction

PSWasm is a carve-out toward a browser-compatible PowerShell profile. The runtime now has the same broad layers as the PowerShell engine: tokenizer, parser, AST, session state, command dispatch, parameter binding, splatting, expression evaluation, and a basic pipeline.

## Design Principles

* Keep the repository generic.
* Keep syntax and behavior as close as practical to original PowerShell behavior where browser-safe.
* Prefer PowerShell-shaped browser commands over app-specific or Azure-specific behavior in this repository.
* Do not expose arbitrary .NET reflection or unrestricted browser APIs.
* Exclude desktop/server features that cannot be made browser-safe.

## Source References

The implementation keeps source-reference comments in the new language/runtime files so future work can compare against the original PowerShell repository:

* `src/System.Management.Automation/engine/parser/token.cs`
* `src/System.Management.Automation/engine/parser/tokenizer.cs`
* `src/System.Management.Automation/engine/parser/Parser.cs`
* `src/System.Management.Automation/engine/parser/ast.cs`
* `src/System.Management.Automation/engine/SessionState*.cs`
* `src/System.Management.Automation/engine/CommandProcessor*.cs`
* `src/System.Management.Automation/engine/ParameterBinder*.cs`

The operator vocabulary and precedence are adapted from `TokenTraits`; execution semantics live in the PSWasm browser executor.

## Custom Command Switches

Custom C# commands implementing `IPowerShellWasmCommand` can declare switch parameter names through `SwitchParameters`:

```csharp
public IReadOnlyCollection<string> SwitchParameters => ["Compact"];
```

The binder then treats `-Compact` as a switch without consuming the following positional argument, and accepts `-Compact:$false`. The interface supplies an empty default collection, so existing command implementations do not need to add the property unless they expose switches. Implementations receive the resulting values in `PowerShellWasmCommandContext.Parameters`.

## Custom Command Output

`IPowerShellWasmCommand.InvokeAsync` is called once with the collected `PowerShellWasmCommandContext.PipelineInput`. Existing synchronous `ExecutionContext.WriteOutput`, `WriteStream`, and `WriteHost` calls remain supported through a buffered adapter. Custom commands can also await `WriteOutputAsync`, `WriteStreamAsync`, or `WriteHostAsync`, passing the invocation's cancellation token.

Each `WriteOutput` / `WriteOutputAsync` call emits one record. Enumerate a collection explicitly when the command should emit its items. The public custom-command contract remains buffered even when these asynchronous methods are used; the built-in incremental pipeline lifecycle is internal. See [[Runtime Scope|Runtime-Scope#common-parameters]] for capture-variable timing and pipeline limits.

## Browser Safety Boundary

Full `System.Management.Automation` parity still requires explicitly excluding desktop/server features such as:

* providers
* native process execution
* remoting
* jobs
* module autoloading
* profiles
* host UI APIs
* unrestricted filesystem access
* arbitrary .NET reflection

## Browser Payload Direction

The browser package supports feature-gated publish flavors so static apps can avoid rooting browser assets they do not need. DOM commands and browser-safe .NET crypto/text helpers are still generic PSWasm features, but they are optional publish roots:

* `PSWasmEnableDom=false` removes DOM command implementations and browser DOM interop.
* `PSWasmEnableWeb=false` removes `Invoke-WebRequest` and its browser HTTP roots.
* `PSWasmEnableCrypto=false` removes the allowlisted `[Convert]`, `[Text.Encoding]`, `[System.Security.Cryptography.HMACSHA256]`, and `[Uri]` bridge.

See [[Runtime Flavors and Payload Optimization|Runtime-Flavors-and-Payload-Optimization]] for publish commands and measurement guidance.

## DOM Direction

`New-DomSession`, `Get-DomSession`, and `Remove-DomSession` create and manage in-memory DOM session handles.

The browser-safe DOM primitive layer is intentionally small: bind behavior to existing static HTML, handle events, read/write element state, render explicit markup, and persist non-secret browser state without becoming a full component framework.

The first browser-safe DOM interaction commands are also implemented:

* `Get-DomText`
* `Set-DomText`
* `Set-DomHtml`
* `Get-DomValue`
* `Set-DomValue`
* `Get-DomProperty`
* `Set-DomProperty`
* `Register-DomEvent`
* `Unregister-DomEvent`
* `Get-DomStorageItem`
* `Set-DomStorageItem`
* `Remove-DomStorageItem`
* `Clear-DomStorage`
* `Register-DomStorageBinding`
* `Unregister-DomStorageBinding`

These commands bind PowerShell script blocks to existing static HTML, read/write form values, write text, render explicit markup, set browser-safe DOM properties, unregister browser bindings, and persist non-secret browser state through the BrowserHost bridge. The ergonomics are informed by PowerShell Universal's script-block interaction model, but PSWasm runs browser-local in a static page without a PowerShell server process.

See [[DOM Cmdlets|DOM-Cmdlets]] for the command surface, event flow, `$EventData`, and safety boundary.

## Authoring Module Direction

External `.ps1` files get normal PowerShell syntax highlighting. PSWasm-specific browser commands may show as unknown commands in editors until an authoring/stub module exists.

A future `PSWasm.Authoring` module could define parameter-only stubs for PSWasm-specific browser cmdlets. That module would improve editor diagnostics and IntelliSense, but it would not implement browser behavior. The real command implementations still belong in the WebAssembly runtime.
