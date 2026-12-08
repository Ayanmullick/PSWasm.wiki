# Browser Commands

PSWasm includes browser-safe built-in commands that run against the current in-memory browser runtime session.

The default/full browser host includes all commands listed here. Trimmed browser flavors can remove optional DOM, web, or crypto-related command groups; see [[Runtime Flavors and Payload Optimization|Runtime-Flavors-and-Payload-Optimization]].

## Command Discovery

`Get-Command` lists the commands available in the current browser runtime. Its records contain the command name and a `CommandType` of `BrowserCommand`. The `gcm` alias is also registered.

Exact names retain the order you request. With a wildcard such as `Get-Command 'Convert*-Json'`, the results are sorted by name. Overlapping requests can return the same command more than once. An unmatched wildcard returns no records. A missing exact name reports `CommandNotFoundException`.

## Variable Commands

The browser-safe variable command set includes:

* `Clear-Variable`
* `Get-Variable`
* `Remove-Variable`
* `Set-Variable`

The aliases `clv`, `gv`, `rv`, and `sv` are also registered. These commands operate only on the current PSWasm runtime's in-memory session variables.

Names accept wildcard sets, ranges, and backtick escapes. For example, `Get-Variable 'Row[1-3]'` matches `Row1`, `Row2`, and `Row3`. To match a literal bracket in a variable name, use a single-quoted pattern such as ``'Row`[1`]'``. With multiple names, `Remove-Variable` resolves each pattern against the variables still present.

All four commands support `-Scope Local`, `Script`, `Global`, `Private`, or a numeric depth (`0` for current, `1` for parent). For example, `Set-Variable -Name Count -Value 2 -Scope 1` updates the caller's variable. Use separate `-Name` and `-Scope` arguments; see [[Variable Scope|Language-Support#variable-scope]] for private visibility, inherited values, and literal names containing colons.

## DOM Session Commands

The browser-safe DOM command set includes:

* `New-DomSession`
* `Get-DomSession`
* `Remove-DomSession`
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

`New-DomSession`, `Get-DomSession`, and `Remove-DomSession` create and manage in-memory browser DOM session handles with `Id`, `Name`, `Target`, `State`, and `SessionType` fields. The interaction commands bind PowerShell script blocks to existing page elements, read/write browser-safe DOM state, and optionally bind input values to browser storage.

```powershell
$Dom = New-DomSession -Name Main -Target '#app'
$Dom | Select-Object Id Name Target State
Get-DomSession Main | Select-Object -ExpandProperty SessionType
Remove-DomSession Main
```

See [[DOM Cmdlets|DOM-Cmdlets]] for the dedicated interaction model, the PowerShell Universal ergonomics note, `$EventData`, and the browser event flow.

## Web Commands

The browser-safe web command set includes:

* `Invoke-WebRequest`
* `Invoke-RestMethod`

The `iwr` and `irm` aliases are also registered. These commands use .NET `HttpClient`, which maps to the browser HTTP stack in browser-wasm. The browser-safe subset supports `-Uri`, `-Method`, `-CustomMethod`, `-Headers`, `-Body`, `-ContentType`, and `-SkipHttpErrorCheck`.

Both commands intentionally share the same browser transport and browser security limits. `Invoke-RestMethod` exists for PowerShell parity and API ergonomics: use it when the response body is the thing you want to work with as an object. Use `Invoke-WebRequest` when you need response metadata such as status code, headers, raw content, or content length.

`Invoke-WebRequest` returns a hashtable-like response object with:

* `StatusCode`
* `StatusDescription`
* `Headers`
* `Content`
* `RawContent`
* `RawContentLength`

`Invoke-RestMethod` returns parsed JSON for JSON responses and plain response text for non-JSON responses.

`Invoke-WebRequest` reports the number of response bytes read on the progress stream. A positive content length also gives a percentage. A HEAD request can advertise a content length while returning zero bytes in `RawContentLength`. Use `-ProgressAction SilentlyContinue` to suppress progress for a request. The browser transport determines when bytes become available.

Browser security still applies. Cross-origin calls require the target service to allow the page's origin with CORS headers. PSWasm does not include desktop/server features such as `-OutFile`, `-InFile`, proxy configuration, certificate options, web sessions, local cookie containers, or CORS bypasses.

```powershell
$response = Invoke-WebRequest -Uri 'https://api.github.com/zen' -Headers @{Accept='text/plain'} -SkipHttpErrorCheck
$response.StatusCode
$response.RawContentLength

$repo = Invoke-RestMethod -Uri 'https://api.github.com/repos/PowerShell/PowerShell' -Headers @{Accept='application/vnd.github+json'} -SkipHttpErrorCheck
$repo.full_name
```

## Write Commands and Streams

The browser-safe `Write-*` command set includes:

* `Write-Debug`
* `Write-Error`
* `Write-Host`
* `Write-Information`
* `Write-Output`
* `Write-Progress`
* `Write-Verbose`
* `Write-Warning`

`Write-Output` emits success-stream output and enumerates collections one level. Use `-NoEnumerate` to emit a collection as one record. By default, `Write-Host` displays a message on the information stream. Other visible diagnostics render with a stream label, such as `[Warning] message`.

Use `Write-Host -Separator '|' 3,4` to display one message containing `3|4`. Piping `1,2 | Write-Host` displays one message per pipeline record. `Write-Information $null` retains null message data when captured with `6>&1` or `-InformationVariable`.

To process a diagnostic in the pipeline, merge its stream into the success stream. For example, the following command reads the message from a warning record:

```powershell
Write-Warning 'Check this value' 3>&1 | ForEach-Object { $_.Message }
```

Use `2>&1` for errors, `3>&1` for warnings, `4>&1` for verbose messages, `5>&1` for debug messages, `6>&1` for information, or `*>&1` for all five. A merge applies to the pipeline stage where it appears.

With `-WarningAction Stop`, the first warning is delivered and execution transfers to a surrounding `catch`. The exception identifies the command that wrote the warning. With `-InformationAction Stop`, `Write-Information` makes its record available through `-InformationVariable` or `6>&1` and suppresses its ordinary display. `Write-Host` displays its message before stopping.

Use `Write-Error -ErrorAction Stop` to pass a structured failure to a caller. The catch block can read the original `$_.FullyQualifiedErrorId`, `$_.CategoryInfo.Category`, and `$_.TargetObject`. Inside a named function, the error identifier includes the function name.

To discard success output, use `>$null` or pipe the values to `Out-Null`. For example, `'item-42' -match '\d+' | Out-Null` discards the Boolean result and leaves `42` in `$Matches[0]`. A stream number selects just that stream. In this example the caller sees the error message once, when the script reads it from the error history.

```powershell
Write-Error 'Optional lookup failed' 2>$null
$Error[0].Exception.Message
```

Use `*>$null` to discard all six redirectable streams. Progress remains visible. Both `>` and `>>` accept the literal, unquoted `$null` destination. The browser runtime rejects filenames and computed destinations during parsing.

The browser loader colors stream output by default:

* `Write-Error` renders red.
* `Write-Warning` renders orange.
* `Write-Information` renders green.

The generated DOM uses classes such as `pswasm-stream-error`, `pswasm-stream-warning`, and `pswasm-stream-information` so host pages can override the colors.

<!-- pswasm-codepen:08-streams-error-handling -->
<details>
<summary>View lesson 8 preview: Streams</summary>

[![Streams lesson preview](images/codepen/08-streams-error-handling.png)](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-8)

</details>

[Open lesson 8 · Streams in CodePen](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-8).
<!-- /pswasm-codepen:08-streams-error-handling -->

## Importing JSON

`ConvertFrom-Json` returns a `PSCustomObject` for a JSON object. Use `-AsHashtable` for an ordered, case-sensitive map, including nested objects. This allows empty keys and keys that differ only by case. The default object mode reports these keys as errors. For repeated keys with exactly the same spelling, the last occurrence supplies the value and its position.

```powershell
$data = '{"id":1,"ID":2,"":3}' | ConvertFrom-Json -AsHashtable
$data['id']        # 1
$data['ID']        # 2
$data['']          # 3
```

Pipe separate lines of one JSON document or a sequence of complete documents into the command. It collects the input before emitting results. A top-level array normally emits its elements individually. Use `-NoEnumerate` to pass the whole array as one record. Supply the JSON through the pipeline or with `-InputObject`. Supplying both reports a binding error for each incoming record.

On import, `-Depth` sets the maximum nesting depth and defaults to 1024. It accepts positive 32-bit integers. Malformed JSON raises an `ArgumentException` identified by `ConvertFrom-Json`. Details such as the reported byte position come from the browser runtime's JSON reader.

`-DateKind` controls how recognized timestamps are imported. Date-only strings such as `"2024-03-04"` remain strings in every mode.

| Mode | Value returned for a timestamp |
| --- | --- |
| `Default` | A `DateTime`. A trailing `Z` gives UTC, an explicit offset gives local time, and a timestamp without a zone has `Kind` equal to `Unspecified`. |
| `Utc` | A UTC `DateTime`. A timestamp without a zone is interpreted as UTC. |
| `Local` | A local `DateTime` in the runtime's time zone. |
| `Offset` | A `DateTimeOffset` retains the timestamp’s explicit offset or uses the local offset when the zone is omitted. If applying the offset puts the UTC instant outside years 1 through 9999, the ISO timestamp remains a string. |
| `String` | The original text, including its offset and fractional seconds. |

## Object Pipeline Commands

The browser-safe object pipeline command set includes:

* `ConvertFrom-Json`
* `ConvertFrom-Csv`
* `ConvertTo-Html`
* `ConvertTo-Json`
* `Format-List`
* `Format-Table`
* `ForEach-Object`
* `Get-Command`
* `Group-Object`
* `Measure-Object`
* `Out-Null`
* `Out-String`
* `Select-Object`
* `Select-String`
* `Sort-Object`
* `Where-Object`

The aliases `ForEach`, `Group`, `Measure`, `Select`, `sls`, `Sort`, and `Where` are also registered.

`ConvertTo-Json -Depth` accepts integers from `0` through `100` and defaults to `2`. The root is at depth `0`. A nested array or object beyond the limit becomes a string and produces one warning per command. For example, `ConvertTo-Json -InputObject @{ Values = @(1,2) } -Depth 0 -Compress` emits a warning followed by `{"Values":"1 2"}`. Use `-WarningAction SilentlyContinue` to keep the JSON output while suppressing the warning, or `-WarningAction Stop` to catch truncation before the command emits JSON.

`Where-Object` supports script-block filters and the common property comparison shape, such as `Where-Object Status -eq Running`, `Where-Object Name -like 'web*'`, and truthy property filters such as `Where-Object Enabled`.

In `Where-Object Name -like 'web[1-3]'`, the wildcard matches the **value** of `Name`. Use `-CLike` or `-CNotLike` for case-sensitive comparisons. The **property name** can also be a pattern. For example, `Where-Object 'Firs?' -eq 'Ada'` reads `First` when it is the only match. Multiple matching properties report `AmbiguousPropertyName`. A dictionary key that exactly matches the supplied text takes precedence, even if it contains a literal `*`.

Wildcard property lookup covers custom-object fields, attached note properties, and the .NET properties exposed by the browser runtime, such as a string's `Length`. Property discovery on .NET objects is limited to this allowlist. See [[Wildcard matching|Language-Support#wildcard-matching]] for bracket ranges and escaping.

`ForEach-Object` supports script-block transformations, `-Begin` / `-Process` / `-End`, and the common member-name shape for browser-safe property reads or allowlisted method calls, such as `ForEach-Object Name`, `ForEach-Object Trim`, and `ForEach-Object Substring 1 3`.

In `ForEach-Object` process blocks and `Where-Object` filters, `$_` / `$PSItem` supplies the current item and `$input` is a reusable one-item array. A declared callback parameter does not implicitly receive pipeline input. See [[Pipeline Callback Scope|Language-Support#pipeline-callback-scope]] for defaults, calculated expressions, and intrinsic collection methods.

`Select-Object` supports simple property selection, wildcard property selection such as `Select-Object N*`, `-ExpandProperty`, `-First`, `-Last`, `-Skip`, `-Wait`, and browser-safe calculated properties with `Name` / `Label` / `N` plus `Expression` / `E` values. Calculated expressions can be property-name strings or script blocks.

`-ExpandProperty` accepts a property name or wildcard pattern. Each input needs exactly one matching property. A missing or ambiguous match emits an error. A property whose value is `$null` or an empty collection emits no items. Add `-ErrorAction Stop` to catch the first expansion error.

Combine `-Property` with `-ExpandProperty` to carry fields from a parent object onto each expanded child. Calculated fields run once per parent. A `[pscustomobject]` child retains these fields when accessed through the original parent. A scalar such as a string or number carries the added fields on the emitted value. If a selected field already exists on a child, `Select-Object` reports the collision and preserves the child's value.

```powershell
$order = [pscustomobject]@{ OrderId=42; Items=@([pscustomobject]@{ Name='Notebook' }) }
$item = $order | Select-Object -Property OrderId -ExpandProperty Items
"$($item.Name) belongs to order $($item.OrderId)"  # Notebook belongs to order 42
```

When an expanded number carries a selected property, `ConvertTo-Json` writes the number under `value`. For example, a score of `7` with `Team = 'Design'` becomes `{"value":7,"Team":"Design"}`. Expanded strings and `DateTime` values serialize as JSON strings.

Use `-Unique` to keep the first occurrence of each selected value in input order. It compares strings case-sensitively by default. Add `-CaseInsensitive` to ignore case. With `-Property`, the selected fields determine uniqueness. When `-ExpandProperty` and `-Property` are combined, both the expanded value and the selected fields participate in the comparison. Selection limits apply before duplicates are removed, and unique results are emitted when selection finishes.

```powershell
'Dev', 'dev', 'Test', 'Dev' | Select-Object -Unique -CaseInsensitive  # Dev, Test
1, 1, 2 | Select-Object -First 2 -Unique                             # 1
```

* Positive `-First` stops upstream execution after the requested number of non-null input objects. `-ExpandProperty` counts each input object once, even when its property produces zero or several output records.
* `-Wait` consumes the entire input while preserving the selection limit. `-First 0` also consumes the input without selecting a head.
* Positive `-Last` waits for the remaining input. Combining it with `-First` returns the streamed head and remaining tail without duplicating overlapping records.
* `-Skip` skips from the beginning with positive `-First` or without `-Last`. With `-Last` alone or `-First 0`, it skips from the end.

```powershell
1..5 | Select-Object -First 2           # 1, 2; stops upstream after the second item
1..5 | Select-Object -First 2 -Wait     # 1, 2; consumes all five items
1..5 | Select-Object -First 2 -Last 2   # 1, 2, 4, 5
1..5 | Select-Object -Last 2 -Skip 1    # 3, 4
```

Early selection is successful completion, not an error. It skips upstream `End` blocks and completes downstream commands; source `finally` cleanup still runs. See [[Runtime Scope|Runtime-Scope#common-parameters]] for pipeline lifecycle and custom-command limits.

`Measure-Object` supports numeric `-Sum`, `-Average`, `-Minimum`, and `-Maximum`, with one property name or one script-block `-Property` expression. A script property is evaluated once per non-null input object in a child scope, using `$_` for that object. This remains a numeric subset: multiple-property measurement, text statistics, and full native nonnumeric conversion/error behavior are not implemented.

```powershell
1,2 | Measure-Object -Property { $_ * 2 } -Sum -Average |
    ForEach-Object { "count=$($_.Count);sum=$($_.Sum);average=$($_.Average)" }
# count=2;sum=6;average=3
```

`ConvertTo-Html` follows the PowerShell command shape for object-to-HTML string generation. The browser-safe subset supports pipeline or `-InputObject`, `-Property`, `-Fragment`, `-Title`, `-Head`, `-Body`, `-PreContent`, and `-PostContent`; it generates table output and HTML-encodes object values. See the Microsoft command reference for the full desktop/server command surface: https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/convertto-html

When a static page should render generated markup, keep rendering explicit:

```powershell
$Rows | ConvertTo-Html -Fragment -Property Id,Name,Status | Set-DomHtml '#output'
```

<!-- pswasm-codepen:04-objects-pipelines -->
<details>
<summary>View lesson 4 preview: Objects &amp; Pipelines</summary>

[![Objects & Pipelines lesson preview](images/codepen/04-objects-pipelines.png)](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-4)

</details>

[Open lesson 4 · Objects & Pipelines in CodePen](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-4).
<!-- /pswasm-codepen:04-objects-pipelines -->
