# Runtime Scope

PSWasm starts with the browser-safe pieces needed for an importable static-web-app package. It is not the full desktop/server PowerShell host.

## Supported Core Runtime

The first runtime supports:

* browser-safe built-in commands
* tokenization into a browser-safe PowerShell token stream
* parsing into a small AST profile
* AST-based expression and command execution
* variable assignment plus browser-safe automatic and preference variable subsets
* parallel variable assignment such as `$Name,$Env,$Location = 'AzReport','Dev','NorthCentralUS'`
* arrays with comma literals, `@(...)`, ranges, indexing, negative indexes, and `Count` / `Length`
* hashtable literals with literal and computed keys, key indexing, and `Count` / `Keys` / `Values`
* splatting with hashtables, arrays, `$PSBoundParameters`, and `$args`
* expandable strings such as `"Hello $Name"`, `"Hello ${Name}"`, and `"Bearer $($Token.Token)"`, plus common PowerShell backtick escapes such as `` `n``
* parenthesized command and pipeline expressions such as `(Write-Output 'x')` and `('x' | Write-Output)`, including member access on their results
* PowerShell region comments such as `#region` and `#endregion`
* script blocks with `$_` and `$PSItem` for browser-safe pipeline commands
* `if` / `elseif` / `else`
* `foreach`, `while`, and `for` loops with browser-safe iteration guards
* `switch` with exact, wildcard, regex, default, `break`, and `continue` behavior
* browser-safe script functions with positional arguments, simple named parameters, `$args`, and `$input`
* `return`, `break`, and `continue`
* `try` / `catch` / `finally` and `throw`
* simple member access such as `$_.Name` against hashtable-like objects
* allowlisted type literals, static member access, and method invocation for browser-safe .NET cryptography/text helpers
* `byte[]` values preserved across assignment, method calls, indexing, and `Count` / `Length`
* `$env:Name` lookup through a browser-provided environment map
* browser-safe common parameter handling for stream preferences and variable capture
* browser-safe `ConvertTo-Html` table generation for object output
* arithmetic expressions with PowerShell-style precedence and parentheses
* compound assignments such as `$sum += $_`, `$text += 'suffix'`, and `$array += 4`
* grouped assignment expressions such as `($var = 1 + 2)`
* postfix variable statements such as `$i++` and `$i--`
* pipeline chain operators `&&` and `||`
* browser-safe operators adapted from PowerShell `TokenTraits`
* a basic object pipeline for registered browser commands
* a pluggable command registry

## Automatic Variables

The browser-safe automatic variable subset includes:

* constants and status: `$true`, `$false`, `$null`, `$?`
* error and matching state: `$Error`, `$StackTrace`, `$Matches`
* current pipeline and function state: `$_`, `$PSItem`, `$args`, `$input`, `$PSBoundParameters`
* culture and runtime identity: `$PSCulture`, `$PSUICulture`, `$PSEdition`, `$PSVersionTable`, `$Host`, `$ShellId`
* virtual browser locations: `$PWD`, `$HOME`, `$PSHOME`, `$PSCommandPath`, `$PSScriptRoot`
* browser-safe platform/runtime flags: `$IsCoreCLR`, `$IsLinux`, `$IsMacOS`, `$IsWindows`, `$EnabledExperimentalFeatures`, `$NestedPromptLevel`, `$PSDebugContext`

PSWasm intentionally does not add automatic variables that imply desktop host state, profiles, native process execution, remoting, eventing, jobs, or real providers, such as `$PID`, `$PROFILE`, `$LASTEXITCODE`, `$PSEventArgs`, `$Sender`, and `$PSSenderInfo`.

## Preference Variables

The browser-safe preference variable subset includes:

* stream behavior: `$DebugPreference`, `$ErrorActionPreference`, `$InformationPreference`, `$ProgressPreference`, `$VerbosePreference`, `$WarningPreference`
* string expansion: `$OFS`
* initialized session preferences: `$ConfirmPreference`, `$ErrorView`, `$FormatEnumerationLimit`, `$OutputEncoding`, `$PSDefaultParameterValues`, `$WhatIfPreference`

The stream preferences support `Continue`, `SilentlyContinue`, `Ignore`, and `Stop` for PSWasm `Write-*` commands. Interactive/debugger/workflow values such as `Inquire`, `Break`, and `Suspend` stop with a browser runtime error instead of prompting.

Preferences tied to host history, logging, email, modules, native commands, remoting, styles, or transcripts are intentionally not included yet, such as `$MaximumHistoryCount`, `$PSModuleAutoLoadingPreference`, `$PSNativeCommandArgumentPassing`, `$PSSessionOption`, `$PSStyle`, and `$Transcript`.

## Common Parameters

The browser-safe common parameter subset includes:

* command-local stream overrides: `-Debug`, `-Verbose`, `-ErrorAction`, `-InformationAction`, `-ProgressAction`, `-WarningAction`
* variable capture: `-OutVariable`, `-ErrorVariable`, `-InformationVariable`, `-WarningVariable`, `-PipelineVariable`
* aliases: `-db`, `-vb`, `-ea`, `-infa`, `-proga`, `-wa`, `-ov`, `-ev`, `-iv`, `-wv`, `-pv`, `-ob`, `-wi`, `-cf`
* append capture syntax such as `-OutVariable +captured`
* accepted no-op parameters for browser commands that do not use them yet: `-OutBuffer`, `-WhatIf`, `-Confirm`

`-OutVariable` / `-ov` collects success records as they are emitted, so downstream commands can observe the growing capture. Append syntax reuses an existing mutable capture collection.

`-PipelineVariable` / `-pv` holds the command's most recently emitted success record while the pipeline is running and is cleared when the pipeline finishes. It follows the current command output, not an association attached permanently to each object. A collecting command such as `Sort-Object` therefore sees the last upstream value when it later emits sorted output:

```powershell
3,1,2 | Write-Output -pv current | ForEach-Object { "$_/$current" } # 3/3, 1/1, 2/2
3,1,2 | Write-Output -pv current | Sort-Object | ForEach-Object { "$_/$current" } # 1/2, 2/2, 3/2
$null -eq $current # True after completion
```

Built-in item-processing commands such as `ForEach-Object`, `Where-Object`, and ordinary `Select-Object` forward records as they arrive. `ForEach-Object` runs its `Begin` and `End` blocks once per invocation. Sorting, grouping, measurement, and tail selection collect the input they need before emitting results. `Select-Object -First` limits its output but currently does not stop upstream execution early.

This is a browser-safe pipeline subset. Custom C# commands retain their collected-input invocation contract; see [[Architecture and Direction|Architecture-and-Direction#custom-command-output]]. It does not provide the complete desktop PowerShell command processor or advanced-function lifecycle.

## Browser-Safe .NET Allowlist

The core allowlist is available in all browser flavors. Cryptographic helpers are enabled when `PSWasmEnableCrypto=true`, which is true for `AzAuth` and `full`.

The browser-safe .NET type/member subset includes:

* `[Math]::Abs(...)`, `[Math]::Ceiling(...)`, `[Math]::Floor(...)`, `[Math]::Round(...)`, `[Math]::Truncate(...)`, `[Math]::Sqrt(...)`, `[Math]::Pow(...)`, `[Math]::Max(...)`, `[Math]::Min(...)`, `[Math]::PI`, and `[Math]::E`
* `[DateTime]`, `[DateTimeOffset]`, and `[TimeSpan]` parse/static property helpers plus common instance properties and formatting/addition methods
* `[TimeZoneInfo]::Utc`, `[TimeZoneInfo]::Local`, `FindSystemTimeZoneById(...)`, and browser-safe conversion helpers
* `[System.Collections.ArrayList]` and `[System.Collections.Generic.List[T]]` for `T` values of `string`, `object`, `int`, `long`, `double`, `decimal`, `bool`, `byte`, and `datetime`
* `New-Object` construction for the same allowlisted collection/date/time types
* `[Convert]::FromBase64String(...)` and `[Convert]::ToBase64String(...)`
* `[Text.Encoding]::UTF8.GetBytes(...)` and `[System.Text.Encoding]::UTF8.GetBytes(...)`
* `[System.Security.Cryptography.HMACSHA256]::HashData(...)`
* `[Uri]::EscapeDataString(...)`, `[Uri]::UnescapeDataString(...)`, and the `[System.Uri]` equivalents
* string instance methods `.ToLowerInvariant()`, `.ToUpperInvariant()`, `.ToString()`, `.Trim()`, and `.Substring(...)`

This is an allowlist, not arbitrary reflection. PSWasm does not expose unrestricted .NET type lookup, constructor binding, instance creation with `New-Object`, parser APIs such as `[System.Management.Automation.Language.Parser]::ParseInput(...)`, or desktop/server APIs.

Parser APIs remain intentionally outside this allowlist. They return the full PowerShell engine AST/token/error model and require `[ref]` output parameters in common usage. PSWasm has its own browser-safe parser/runtime profile, so exposing the desktop `System.Management.Automation.Language.Parser` surface would be misleading until there is a deliberate compatibility layer.

```powershell
[Math]::Round(3.14159,2)
$When = [DateTime]::Parse('2026-06-25T10:30:00Z')
$When.ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ss')

$List = [System.Collections.Generic.List[string]]@('alpha','beta')
[void]$List.Add('gamma')
$List[2]

$ArrayList = New-Object System.Collections.ArrayList
[void]$ArrayList.Add('one')
$ArrayList.Count
```

```powershell
$Key = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes('secret'))
$StringToSign = "verb`npath`ndate`n"
$KeyType,$TokenVer = 'master','1.0'
$KeyBytes,$DataBytes = [Convert]::FromBase64String($Key),[Text.Encoding]::UTF8.GetBytes($StringToSign)
$SignatureBytes = [System.Security.Cryptography.HMACSHA256]::HashData($KeyBytes,$DataBytes)
$Signature = [Convert]::ToBase64String($SignatureBytes)
$Authorization = [Uri]::EscapeDataString("type=${KeyType}&ver=${TokenVer}&sig=$Signature")
```

## Out of Scope

The runtime intentionally does not include the full PowerShell host, providers, native command execution, remoting, jobs, module autoloading, profiles, formatting data, help, or OS-specific APIs. It also does not reproduce the full `System.Management.Automation` parse-mode split between command mode and expression mode; the browser profile flattens those modes and maps each useful operator to browser-safe AST and executor behavior.
