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

With no value or pipeline input, `Set-Variable -Name Score` preserves an existing value and initializes a new variable to null. Use `-Value $null` for an explicit assignment. With an explicit name, one pipeline record supplies the value and several records supply an array. Without an explicit name, a record's `Name` property can select the variable. The entire record becomes its value unless you supply `-Value`.

The aliases `clv`, `gv`, `rv`, and `sv` are also registered. These commands operate only on the current PSWasm runtime's in-memory session variables.

Names accept wildcard sets, ranges, and backtick escapes. For example, `Get-Variable 'Row[1-3]'` matches `Row1`, `Row2`, and `Row3`. To match a literal bracket in a variable name, use a single-quoted pattern such as ``'Row`[1`]'``. With multiple names, `Remove-Variable` resolves each pattern against the variables still present.

Use `-Include` and `-Exclude` to filter names before reading or changing variables. For example, `Get-Variable -Name 'Page*' -Exclude 'PageDraft*' -ValueOnly` skips draft values. To preview a change, use `Remove-Variable -Name 'Page*' -Exclude PageSize -WhatIf`. The preview leaves the variables in place.

`Get-Variable` can read names from pipeline values. `Clear-Variable` and `Remove-Variable` accept records with a `Name` property. A misspelled parameter such as `Set-Variable Score 9 -Optoin ReadOnly` raises `NamedParameterNotFound` before changing the value.

Use `Set-Variable -Append` with a single name to add values to a collection. An explicit array passed to `-Value` becomes one item. To append its elements individually, send them through the pipeline. Add a label with `-Description` and read it through `(Get-Variable names).Description`.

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
$Dom | Select-Object Id,Name,Target,State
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

`Invoke-WebRequest` reports the number of response bytes read on the progress stream. A positive content length also gives a percentage. A HEAD request can advertise a content length while returning zero bytes in `RawContentLength`. Use `-ProgressAction SilentlyContinue` to suppress progress for a request. The browser transport determines when bytes become available. Intermediate byte counts and percentages can differ from native PowerShell for the same file. Use the completed response and final byte count to confirm a download.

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

`Write-Progress -Activity 'Loading' -PercentComplete 50` reports progress with a default status of `Processing`. Finish with `Write-Progress -Activity 'Loading' -Completed`. A completion record can omit the activity. Use `-1` for an unknown percentage or `0` through `100` for a measured value. The browser exposes progress records without a desktop progress window.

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
* `ConvertTo-Csv`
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

`ConvertFrom-Csv` reads CSV text from the pipeline or `-InputObject`. The first row supplies column names unless you pass `-Header`. A blank middle heading gets a name such as `H1` and triggers one warning when data arrives. Duplicate headings, including `Name,name`, raise an error. Use `-Delimiter` for a different separator. Keep a quoted field with embedded line breaks in a single input string.

CSV values arrive as text. A failed cast in a calculated `Select-Object` field leaves that field null and processing continues with the next row. An invalid property definition, such as a label without an expression, fails before any rows are projected.

```powershell
$ratings = 'Name,Score','Ada,5','Bo,x','Cy,8' | ConvertFrom-Csv
$ratings | Select-Object Name,@{Name='Score';Expression={[int]$_.Score}} | ConvertTo-Json -Compress
# [{"Name":"Ada","Score":5},{"Name":"Bo","Score":null},{"Name":"Cy","Score":8}]
```

`ConvertTo-Csv` returns text records for the page. Pipe objects to the command to get one row per object, or pass one object with `-InputObject`. The first object determines the columns. Select the fields first when the property order matters.

```powershell
[pscustomobject]@{ Id = 7; Label = 'red, blue' } | ConvertTo-Csv -UseQuotes AsNeeded
# Id,Label
# 7,"red, blue"
```

The default delimiter is a comma. Choose another character with `-Delimiter`. Use `-UseQuotes Always` (the default), `AsNeeded`, or `Never`, or use `-QuoteFields` to quote only named columns. The two quoting options are mutually exclusive. Use `-NoHeader` to omit column names. Type information is off by default, as with `-NoTypeInformation`. Use `-IncludeTypeInformation` to add it. The page handles any file download.

`ConvertTo-Json` preserves printable Unicode and escapes embedded double quotes. A JSON string can contain literal `<`, `>` and `&`. When displaying JSON on a page, use a text property such as `textContent`.

Use `ConvertTo-Json -AsArray` when a page expects an array even for a single record. For example, `[pscustomobject]@{id=7} | ConvertTo-Json -AsArray -Compress` emits `[{"id":7}]`. `-EscapeHandling` accepts `Default`, `EscapeHtml` and `EscapeNonAscii`. Use `-EnumsAsStrings` for names of supported enum values. A dictionary with a non-string key produces `NonStringKeyInDictionary`.

`ConvertTo-Json -Depth` accepts integers from `0` through `100` and defaults to `2`. The root is at depth `0`. A nested array or object beyond the limit becomes a string and produces one warning per command. For example, `ConvertTo-Json -InputObject @{ Values = @(1,2) } -Depth 0 -Compress` emits a warning followed by `{"Values":"1 2"}`. Use `-WarningAction SilentlyContinue` to keep the JSON output while suppressing the warning, or `-WarningAction Stop` to catch truncation before the command emits JSON.

`Where-Object` supports script-block filters and the common property comparison shape, such as `Where-Object Status -eq Running`, `Where-Object Name -like 'web*'`, and truthy property filters such as `Where-Object Enabled`.

Use `$Rows | Where-Object -Not Enabled` to select rows where `Enabled` is false, zero, empty, null, or missing. The string `'False'` is nonempty and therefore truthy. As in PowerShell, the presence of `-Not` selects negation even with `-Not:$false`. Omit the switch to test for a truthy value.

In `Where-Object Name -like 'web[1-3]'`, the wildcard matches the **value** of `Name`. Use `-CLike` or `-CNotLike` for case-sensitive comparisons. The **property name** can also be a pattern. For example, `Where-Object 'Firs?' -eq 'Ada'` reads `First` when it is the only match. Multiple matching properties report `AmbiguousPropertyName`. A dictionary key that exactly matches the supplied text takes precedence, even if it contains a literal `*`.

Wildcard property lookup covers custom-object fields, attached note properties, and the .NET properties exposed by the browser runtime, such as a string's `Length`. Property discovery on .NET objects is limited to this allowlist. See [[Wildcard matching|Language-Support#wildcard-matching]] for bracket ranges and escaping.

`ForEach-Object` runs a script block for each input, reads a property such as `Name`, or calls an allowlisted method such as `Trim` or `Substring`. A failed method call normally reports an error and continues to the next item. Use `-ErrorAction Stop` to catch the failure, or capture errors while continuing.

```powershell
$codes = 'A123','B','C456'
$ids = $codes | ForEach-Object Substring 1 3 -ErrorAction SilentlyContinue -ErrorVariable skipped
"IDs $($ids -join ', '), skipped $($skipped.Count)"
# IDs 123, 456, skipped 1
```

For multiple actions per item, specify `-Begin` and `-End` explicitly and pass the actions as an array to `-Process`. This also works with a named splat.

```powershell
$work = @({ "name=$_" }, { "chars=$($_.Length)" })
'Ada','Bo' | ForEach-Object -Begin {} -Process $work -End { 'done' }
# name=Ada, chars=3, name=Bo, chars=2, done
```

With only positional blocks, the first of two or more runs once at the start. With three or more, the last runs once at the end. The other blocks run in order for each item. `-RemainingScripts` supplies additional blocks. A null block reserves its position, while an empty array adds no blocks. Use `-Process $null` to run only the begin and end actions.

Member names accept wildcard patterns, such as `ForEach-Object '*Title'`. A literal dictionary key takes precedence. Ambiguous matches report an error. Use the exact method name when multiple names share a prefix. See [[Runtime Scope|Runtime-Scope]] for the available .NET members.

In `ForEach-Object` process blocks and `Where-Object` filters, `$_` / `$PSItem` supplies the current item and `$input` is a reusable one-item array. A declared callback parameter does not implicitly receive pipeline input. See [[Pipeline Callback Scope|Language-Support#pipeline-callback-scope]] for defaults, calculated expressions, and intrinsic collection methods.

`Select-Object` accepts a comma-separated list of properties, wildcard names such as `N*`, and calculated properties. A calculated property can use `Name` or `Label` and an `Expression` containing a property name or a script block. For example, `@{L='Points'; E='Score'}` renames a column.

Use `Select-Object * -ExcludeProperty Email,'Internal*'` to remove matching columns from the result. The original record still contains those fields. When exporting a fixed set of fields, list them explicitly.

```powershell
$columns = @{ Property = '*'; ExcludeProperty = 'Email' }
$leaders = $rows | Sort-Object Score -Descending -Top 3 | Select-Object @columns
$leaders | ConvertTo-Json -Compress
```

`-Index` and `-SkipIndex` use zero-based positions. For example, `'a','b','c' | Select-Object -Index 0,2` returns `a` and `c`. Use `-SkipIndex 0,2` to keep only `b`, or `-SkipLast 1` to drop the final record. Use each index option on its own.

`-First`, `-Last`, `-Skip` and `-SkipLast` accept integers from 0 through 2,147,483,647. Invalid limits fail during binding, before the command consumes input. `-F` and `-L` work as abbreviations. Spell out `-Skip` because `-Sk` is ambiguous.

Projection keeps the spelling of a matched property. A missing literal field gives a null column, while a wildcard with no matches adds no columns. Selecting the same field twice reports a duplicate. For rows built from ordered keys, use `[pscustomobject]@{ Id = 7; Name = 'Ada' }` to expose the keys as properties. Selecting from an `[ordered]` dictionary works with its collection properties.

When `-ExpandProperty` returns a hashtable with extra fields, a wildcard in a later `Select-Object` first matches the hashtable keys. It checks attached fields and built-in properties only if no keys match. To keep a parent ID alongside the keys, select it explicitly. `ConvertTo-Csv` exports attached fields after the keys. A name collision can produce two columns with the same key value.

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

For a collection property, `Where-Object Tags -eq 'blue'` tests the matching elements for truth and passes the original row. One matching zero is false, while two matches are true. Use `-contains` to test membership when a matching value may itself be false.

Use `-Top N` or `-Bottom N` to keep the first or last N rows in sorted order. Both preserve input order for equal keys. Use `-Stable` on its own to preserve ties when returning all rows. For multiple keys, `Sort-Object @{Expression='Score'; Descending=$true},Name` sorts by score descending and then name ascending.

`Sort-Object -Unique` keeps distinct strings such as `'2'` and `'02'`. Missing properties sort last in both directions. `Group-Object A,B` compares the two values separately, so two groups can have the same comma-separated display name. Use `Group-Object -NoElement` when only group names and counts are needed.

`Group-Object` also accepts a calculated key as a hashtable. Use `Expression` or an abbreviation such as `e`, with a property name or script block. Grouping rejects wildcard property names and sort directions.

```powershell
'blue','red','rose' | Group-Object @{Expression='Length'} -NoElement |
    ForEach-Object { "$($_.Name) letters, $($_.Count) labels" }
```

If a calculated key fails in `Sort-Object` or `Group-Object`, the command reports an `ExpressionEvaluation` error and uses a null key for that row. Use `-ErrorVariable` to collect the errors or `-ErrorAction Stop` to stop at the first one.

To look up records by a key, use `Group-Object -AsHashTable` (alias `-AHT`). A numeric ID stays numeric. Add `-AsString` for text keys or when grouping by multiple properties. Text lookup ignores case unless you use `-CaseSensitive`.

```powershell
$events = '[{"Team":"red","Name":"Ada"},{"Team":"Blue","Name":"Bo"},{"Team":"red","Name":"Cy"}]' | ConvertFrom-Json
$byTeam = $events | Group-Object Team -AsHashTable -AsString
Set-Variable -Name names -Value 'Selected' -Description 'Current team'
$byTeam['RED'].Name | Set-Variable -Name names -Append
$names -join ' / '  # Selected / Ada / Cy
```

Text keys ignore case by default. Use `-CaseSensitive` to distinguish labels that differ only in case. When `Select-Object` expands a field and attaches another property, sorting and grouping still compare the expanded value. A numeric price keeps its numeric order and the original row ID stays available.

```powershell
$Rows = [pscustomobject]@{Id=1; Name='a'}, [pscustomobject]@{Id=2; Name='A'}
$Labels = $Rows | Select-Object -ExpandProperty Name -Property Id
@($Labels | Group-Object -CaseSensitive).Count   # 2
$Labels | Sort-Object -CaseSensitive -Unique | ForEach-Object { "$($_.Id)=$_" }
# 1=a
# 2=A
```

The managed runtime uses invariant text comparison. WebAssembly uses the browser's `Intl.Collator` with a fixed `en-US` locale, independent of the page language. Locale-specific ordering can differ across hosts. Character keys use ordinal ordering. The `-Culture` parameter is outside this subset.

For mixed numeric and text keys, the order of the input can affect grouping. For instance, `1024,'1kb' | Group-Object` puts both inputs in the same group because the first key is numeric. For predictable grouping, return a single key of a consistent type. Sorting can compare an array key by its space-separated text, while grouping can combine different arrays of the same type.

When displaying multiple custom objects, including CSV rows and `Select-Object` projections, choose the column to join. PowerShell uses the empty base string for a custom object nested inside a collection during text conversion. A single record can display its fields. The browser host retains its compact output for CSV and projected rows.

```powershell
$Rows = 'Name','red','blue' | ConvertFrom-Csv
$Rows.Name -join ', '        # red, blue
$Rows -join ', '             # only the separator
```

`Measure-Object` accepts property names, wildcard patterns and script blocks. Use `Measure-Object Score,Bonus -AllStats` to get separate statistics for each field. Overlapping patterns count a field once per record. `-AllStats` reports the count, average, sum, maximum, minimum and sample standard deviation. Use `-StandardDeviation` for the deviation alone.

A missing property contributes nothing to the count. A present null counts and contributes zero to the average. `-Minimum` and `-Maximum` also work with text. Nonnumeric data for `-Sum` or `-Average` produces a `NonNumericInputObject` error and leaves the requested sum or average null. A script block runs once per non-null input in a child scope with `$_` bound to the record.

If the script block fails while converting a value, `Measure-Object` counts the resulting null. For example, `'4','bad','8' | Measure-Object -Property { [int]$_ } -Sum -Average` gives a count of 3, a sum of 12 and an average of 4. Filter invalid rows first if they should be excluded from the average.

Use `-Word`, `-Line` and `-Character` for text. For example, `'Selected Ada' | Measure-Object -Word -Character -IgnoreWhiteSpace` reports two words and eleven non-whitespace characters. Run a separate command for numeric statistics such as `-Sum`.

Sums and averages retain double precision, including values close to zero. Round the result when formatting it for the page.

```powershell
1,2 | Measure-Object -Property { $_ * 2 } -Sum -Average |
    ForEach-Object { "count=$($_.Count);sum=$($_.Sum);average=$($_.Average)" }
# count=2;sum=6;average=3
```

`ConvertTo-Html` accepts pipeline input or `-InputObject`. Use `-Property` to select columns. The first record with matching fields sets the columns for the table. With no input, `ConvertTo-Html -Fragment` emits just `<table>` and `</table>` on separate lines.

PSWasm HTML-encodes both cell values and column names so that markup in a JSON or CSV field name appears as text. Native PowerShell can emit markup in column names. The command also supports `-Title`. Supply only trusted markup to `-Head`, `-Body`, `-PreContent` and `-PostContent`. See the [PowerShell command reference](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/convertto-html).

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
