# Runtime Scope

PSWasm starts with the browser-safe pieces needed for an importable static-web-app package. It is not the full desktop/server PowerShell host.

## Supported Core Runtime

The first runtime supports:

* browser-safe built-in commands
* tokenization into a browser-safe PowerShell token stream
* parsing into a small AST profile
* AST-based expression and command execution
* variable assignment with persistent allowlisted type constraints, plus browser-safe automatic and preference variable subsets; see [[Typed Variables|Language-Support#typed-variables]]
* explicit `local:`, `script:`, `global:`, and `private:` variable qualifiers, with named and numeric variable-command scopes; see [[Variable Scope|Language-Support#variable-scope]]
* `ReadOnly`, `Constant`, `Private` and `AllScope` options on session variables, including forced updates and `-PassThru` records. See [[Variable options|Language-Support#variable-options]].
* parallel variable assignment such as `$Name,$Env,$Location = 'AzReport','Dev','NorthCentralUS'`
* arrays with comma literals, `@(...)`, ranges, negative indexes, shape-preserving slices, and `Count` / `Length`; string indexing returns characters, as described under [[Indexing and Slices|Language-Support#indexing-and-slices]]
* hashtable and ordered-dictionary literals with typed literal/computed keys, command/pipeline/statement values, key and ordered-position indexing, and `Count` / `Keys` / `Values`
* splatting with hashtables, arrays, `$PSBoundParameters`, and `$args`
* expandable strings such as `"Hello $Name"`, `"Hello ${Name}"`, and `"Bearer $($Token.Token)"`, plus common PowerShell backtick escapes such as `` `n``
* parenthesized command and pipeline expressions such as `(Write-Output 'x')` and `('x' | Write-Output)`, including member access on their results
* PowerShell region comments such as `#region` and `#endregion`
* script blocks with `$_` and `$PSItem` for browser-safe pipeline commands
* `if` / `elseif` / `else`
* `foreach`, `while`, and `for` loops with browser-safe iteration guards
* `switch` with exact, wildcard, regex, default, `break`, and `continue` behavior
* script functions with named arguments, explicit or implicit positions, and remaining-argument collection as described under [[Parameter Declarations|Language-Support#parameter-declarations]]. Basic functions expose extra arguments through `$args`. Declarations and calls support the qualifiers listed under [[Function Scope|Language-Support#function-scope]].
* [[Pipeline Functions|Language-Support#pipeline-functions]] with `begin`, `process`, and `end` blocks and parameter binding by value or property name
* `&` invocation of script blocks and registered command/function names, plus `.` invocation of script blocks/functions in the current scope
* `return` with expressions, commands, and pipelines, plus `break` and `continue`
* `try` / `catch` / `finally` and `throw`, including original-error rethrows
* named and computed member access such as `$_.Name` or `$Object.$Property` against dictionaries and custom objects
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
* browser-safe operators adapted from PowerShell `TokenTraits`, including null-conditional member access (`?.`) and indexing (`?[...]`)
* a basic object pipeline for registered browser commands
* a pluggable command registry

## Automatic Variables

The browser-safe automatic variable subset includes:

* constants and status: `$true`, `$false`, `$null`, `$?`
* error and matching state: `$Error`, `$StackTrace`, `$Matches`
* current pipeline and function state: `$_`, `$PSItem`, `$args`, `$input`, `$PSBoundParameters`
* loop enumerators `$foreach` and `$switch`, described under [[Control Flow and Functions|Language-Support#control-flow-and-functions]]
* culture and runtime identity: `$PSCulture`, `$PSUICulture`, `$PSEdition`, `$PSVersionTable`, `$Host`, `$ShellId`
* virtual browser locations: `$PWD`, `$HOME`, `$PSHOME`, `$PSCommandPath`, `$PSScriptRoot`
* browser-safe platform/runtime flags: `$IsCoreCLR`, `$IsLinux`, `$IsMacOS`, `$IsWindows`, `$EnabledExperimentalFeatures`, `$NestedPromptLevel`, `$PSDebugContext`

Automatic variables reflect the browser session. For example, `$Host` and `$PSVersionTable` are constant bindings, and `$HOME` is read-only. The browser supplies synthetic host and path values. For the package version use `$PSVersionTable.PSWasmVersion`. The legacy `PSVersion` field is a compatibility value and does not identify the native PowerShell LTS used for comparisons.

`$?` is read-only execution status, separate from `$Error` history. Pipeline chains use it for `&&` / `||`; successful recovery can restore `True` while errors remain retained. String expansion supports `$?` / `${?}` and preserves escaped dollar markers. See [[Execution Status|Language-Support#execution-status]] for captures and callback boundaries.

In basic functions and command-invoked script blocks, `$input` is a consumable enumerator. Capture `$Items = @($input)` once to reuse the items. Advanced functions expose reusable input for each phase. `ForEach-Object` process callbacks and `Where-Object` filters receive a reusable one-item array, with the current item available as `$_` or `$PSItem`. See [[Pipeline Callback Scope|Language-Support#pipeline-callback-scope]].

Dot invocation retains ordinary variables, bound parameters, and function definitions while restoring invocation automatic variables on exit. Return handling preserves the distinction between interrupted scalar and array captures, rejects returns leaving `finally`, and keeps parameter-default returns local to default evaluation. See [[Control Flow and Functions|Language-Support#control-flow-and-functions]] for examples and invocation limits.

PSWasm intentionally does not add automatic variables that imply desktop host state, profiles, native process execution, remoting, eventing, jobs, or real providers, such as `$PID`, `$PROFILE`, `$LASTEXITCODE`, `$PSEventArgs`, `$Sender`, and `$PSSenderInfo`.

## Preference Variables

The browser-safe preference variable subset includes:

* stream behavior: `$DebugPreference`, `$ErrorActionPreference`, `$InformationPreference`, `$ProgressPreference`, `$VerbosePreference`, `$WarningPreference`
* string expansion: `$OFS`
* initialized session preferences: `$ConfirmPreference`, `$ErrorView`, `$FormatEnumerationLimit`, `$OutputEncoding`, `$PSDefaultParameterValues`, `$WhatIfPreference`

The stream preferences support `Continue`, `SilentlyContinue`, `Ignore`, and `Stop` for PSWasm `Write-*` commands. Interactive/debugger/workflow values such as `Inquire`, `Break`, and `Suspend` stop with a browser runtime error instead of prompting.

Caught error-stream `Stop` actions retain one original error without emitting it first. `SilentlyContinue` retains errors without displaying them; `Ignore` omits them from `$Error`. Both still fail the command's status. See [[Error Handling|Language-Support#error-handling]] for terminating errors, rethrows, and browser-safe error descriptors.

Preferences tied to host history, logging, email, modules, native commands, remoting, styles, or transcripts are intentionally not included yet, such as `$MaximumHistoryCount`, `$PSModuleAutoLoadingPreference`, `$PSNativeCommandArgumentPassing`, `$PSSessionOption`, `$PSStyle`, and `$Transcript`.

## Common Parameters

The browser-safe common parameter subset includes:

* command-local stream overrides: `-Debug`, `-Verbose`, `-ErrorAction`, `-InformationAction`, `-ProgressAction`, `-WarningAction`
* variable capture: `-OutVariable`, `-ErrorVariable`, `-InformationVariable`, `-WarningVariable`, `-PipelineVariable`
* aliases: `-db`, `-vb`, `-ea`, `-infa`, `-proga`, `-wa`, `-ov`, `-ev`, `-iv`, `-wv`, `-pv`, `-ob`, `-wi`, `-cf`
* append capture syntax such as `-OutVariable +captured`
* `-OutBuffer` is accepted without changing browser buffering.

`Set-Variable`, `Clear-Variable` and `Remove-Variable` support `-WhatIf` to preview changes. They accept `-Confirm:$false`. An interactive confirmation request fails before a write because a static page has no PowerShell confirmation host. These options depend on the command. For example, `Write-Output 'row' -WhatIf` emits both arguments.

Object pipelines support the options described in [[Browser Commands|Browser-Commands#object-pipeline-commands]]. The runtime has no provider-backed variable paths, desktop formatting database or arbitrary .NET member discovery.

PSWasm does not implement the host's session-state visibility boundary. It rejects `Set-Variable -Visibility` before writing. A prefix can still be ambiguous when it matches this option. Use `Set-Variable -Value` or `-Va` because `-V` also matches `-Visibility` and `-Verbose`. Use separate runtime sessions for independent page state.

`-OutVariable` / `-ov` collects success records as they are emitted, so downstream commands can observe the growing capture. A new capture uses an `ArrayList`. With `-OutVariable +captured`, an existing mutable list is reused. If the variable has a validation attribute, capture setup checks its initial contents. A failed check preserves the original value.

`-PipelineVariable` / `-pv` holds the command's most recently emitted success record while the pipeline is running and is cleared when the pipeline finishes. It follows the current command output, not an association attached permanently to each object. A collecting command such as `Sort-Object` therefore sees the last upstream value when it later emits sorted output:

```powershell
3,1,2 | Write-Output -pv current | ForEach-Object { "$_/$current" } # 3/3, 1/1, 2/2
3,1,2 | Write-Output -pv current | Sort-Object | ForEach-Object { "$_/$current" } # 1/2, 2/2, 3/2
$null -eq $current # True after completion
```

Built-in item-processing commands such as `ForEach-Object`, `Where-Object`, and ordinary `Select-Object` forward records as they arrive. `ForEach-Object` runs its `Begin` block once and its `End` block on normal completion. Sorting, grouping, measurement, and tail selection collect the input they need before emitting results.

`Select-Object -First N` with positive `N` stops upstream execution once it has selected that many non-null input objects, unless `-Wait` or a positive `-Last` requires the remaining input. `-First 0` consumes the source without selecting a head. Early selection completes successfully: it skips upstream `End` blocks, enters source `finally` cleanup, and lets downstream commands finish. Emitting another success record from that cleanup retriggers the stop and skips its remaining statements. User `catch` blocks do not intercept this internal stop. A nested pipeline consumes only its own stop, so the surrounding script can continue.

Combining `-First` and `-Last` returns the head and remaining tail without duplicating their overlap. `-Skip` skips from the beginning when `-First` is positive; with `-Last` alone or `-First 0`, it skips from the end. See [[Browser Commands|Browser-Commands#object-pipeline-commands]] for examples.

Script functions can stream output per record. Custom C# commands registered through the host receive their collected input in one invocation. See [[Architecture and Direction|Architecture-and-Direction#custom-command-output]]. The supported function lifecycle covers `begin`, `process`, and `end`. Dynamic parameters and `clean` blocks are outside its scope.

## Browser-Safe .NET Allowlist

The core allowlist is available in all browser flavors. The `[Uri]` escaping helpers and cryptographic helpers require `PSWasmEnableCrypto=true`, which is enabled in `AzAuth` and `full`. The `core` and `web` flavors reject the `[Uri]` type literal.

The browser-safe .NET type/member subset includes:

* `[Math]::Abs(...)`, `[Math]::Ceiling(...)`, `[Math]::Floor(...)`, `[Math]::Round(...)`, `[Math]::Truncate(...)`, `[Math]::Sqrt(...)`, `[Math]::Pow(...)`, `[Math]::Max(...)`, `[Math]::Min(...)`, `[Math]::PI`, and `[Math]::E`
* `[string]::Join(', ', $names)` to format a list of page labels. The four-argument form selects a range in a string array.
* `[int]::Parse($text)` checks whole-number form fields. It accepts signed decimal integers and surrounding whitespace. Only the single-argument form is available. Overloads for number styles and format providers are outside this subset.
* `[regex]::IsMatch($text, $pattern)` for input validation and `[regex]::Replace($text, $pattern, $replacement)` for text cleanup. A `[regex]` instance also supports `IsMatch` and `Replace`. Replacements use strings. These helpers do not enable arbitrary delegates or reflection.
* `[DateTime]`, `[DateTimeOffset]`, and `[TimeSpan]` parse/static property helpers plus common instance properties and formatting/addition methods
* `[TimeZoneInfo]::Utc`, `[TimeZoneInfo]::Local`, `FindSystemTimeZoneById(...)`, and browser-safe conversion helpers
* `[System.Collections.ArrayList]` and `[System.Collections.Generic.List[T]]` for `T` values of `string`, `object`, `int`, `long`, `double`, `decimal`, `bool`, `byte`, and `datetime`. Use `[System.Collections.ArrayList]::new()` for an empty list, `::new(10)` to reserve capacity, or `::new(@('one','two'))` to copy a collection. Read the reserved space through `.Capacity` and the number of items through `.Count`.
  * Use `[Collections.Generic.List[object]]@(@{Id=7})` for a list containing one hashtable. PSWasm does not initialize arbitrary .NET properties from a hashtable. A literal such as `[Collections.Generic.List[object]]@{Id=7}` is outside the allowlist.
* `[System.Collections.Hashtable]` and `[System.Collections.Specialized.OrderedDictionary]` with zero-argument/capacity constructors, allowlisted dictionary mutations, and explicit key/value enumeration; see [[Hashtables|Language-Support#hashtables]] for literal comparers and indexing
* `New-Object` construction for the same allowlisted collection/date/time types
  * `[Collections.Generic.List[int]]::new(2)` reserves two slots and leaves the list empty. Use `[Collections.Generic.List[int]]::new([int[]](1,2))` to copy two values.
  * With `New-Object 'System.Collections.Generic.List[int]' -ArgumentList (,[int[]](1,2))`, the leading comma passes the typed array as one constructor argument. Passing two separate integers produces a constructor error.
* `[Convert]::FromBase64String(...)` and `[Convert]::ToBase64String(...)`
* `[Text.Encoding]::UTF8.GetBytes(...)` and `[System.Text.Encoding]::UTF8.GetBytes(...)`
* `[System.Security.Cryptography.HMACSHA256]::HashData(...)`
* `[Uri]::EscapeDataString(...)`, `[Uri]::UnescapeDataString(...)`, and the `[System.Uri]` equivalents
* string instance methods `.ToLower()`, `.ToUpper()`, `.ToLowerInvariant()`, `.ToUpperInvariant()`, `.ToString()`, `.Trim()`, `.Substring(...)` and two-argument `.Replace(old, new)` for literal text changes such as turning `first_page` into `first page`
  * `ForEach-Object` can call allowlisted methods and read exposed fields. Wildcards cannot enable additional methods. Some unavailable names participate in ambiguity checks, such as `ReplaceLineEndings` for `Repla*`. The browser does not expose CLR method metadata for overload discovery.
* `.Split()` for whitespace, `.Split($Separator)` for one literal string or character, and `.StartsWith($Prefix)` for one case-sensitive string or character prefix. The overloads with additional arguments are outside this subset.

For example, filter comma-separated form values by prefix and extract the matching IDs. Literal delimiters preserve empty fields.

```powershell
'sku:12,other:23,sku:34'.Split(',') |
    Where-Object { $_.StartsWith('sku:') } |
    ForEach-Object { $_.Split(':')[1] }
# 12
# 34
```

Dictionary and primitive `GetType()` results expose a limited `Name` / `FullName` description. `New-Object` constructs only types supported by the browser runtime, such as the collection in the example below. Unrestricted .NET type lookup, constructor binding, reflection, parser APIs such as `[System.Management.Automation.Language.Parser]::ParseInput(...)`, and desktop/server APIs are outside the supported scope.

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

The browser runtime excludes providers, native processes, remoting, WMI/CIM, the Windows registry, unrestricted reflection, and OS-specific APIs. It also omits desktop host features such as jobs, module autoloading, profiles, formatting data, and help. The parser targets the documented browser-safe language features. It does not expose the full `System.Management.Automation` parser.
