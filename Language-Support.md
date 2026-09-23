# Language Support

PSWasm supports a useful browser-safe subset of PowerShell language syntax. The intent is to keep syntax and behavior close to PowerShell where browser constraints allow it.

## Operators

The browser-safe operator set currently includes:

* arithmetic/range: `+`, `-`, `*`, `/`, `%`, `..`
* grouped assignment, compound assignment, postfix variable statements, ternary, null-conditional member access, and null coalescing: `($var = value)`, `$sum += $_`, `$var++`, `$var--`, `$condition ? 'yes' : 'no'`, `$item?.Name`, `??`, `??=`
* logical and bitwise: `!`, `-not`, `-and`, `-or`, `-xor`, `-bnot`, `-band`, `-bor`, `-bxor`, `-shl`, `-shr`
* comparisons: `-eq`, `-ne`, `-gt`, `-ge`, `-lt`, `-le` and case-sensitive `-c*` variants
* wildcard/regex/string: `-like`, `-notlike`, `-match`, `-notmatch`, `-replace` and case-sensitive `-c*` variants
* collection/string helpers: `-contains`, `-notcontains`, `-in`, `-notin`, `-join`, `-split`, `-f`
* pipeline chain: `&&`, `||`

<details>
<summary>Operator examples: collections, conditionals, and null handling</summary>

When the left side is a collection, comparison, wildcard, and regex match operators return the matching collection elements instead of a Boolean, following PowerShell's normal filtering behavior:

```powershell
@(1,2,3) -eq 2
@(1,2,3,4) -gt 2
@('prod-a','dev','prod-b') -like 'prod*'
@('a1','b2','a3') -match '^a'
```

Collection left-hand values are also processed element-by-element for `-replace` and `-split`:

```powershell
@('abc','bcd') -replace 'b','x'
@('a b','c d') -split ' '
'a--b' -split '-'   # preserves the empty middle field
```

Ternary expressions evaluate only the selected branch, matching PowerShell's normal conditional behavior:

```powershell
$Status = $Succeeded ? 'Ready' : 'Failed'
$Value = $UseDefault ? 'fallback' : (Invoke-WebRequest $Uri).Content
$Cache ??= 'created-once'
```

Null-conditional member access returns `$null` when the target is `$null`, and otherwise follows the same browser-safe member access behavior as `.`:

```powershell
$Name = $MaybeObject?.Name ?? 'missing'
$Trimmed = $MaybeText?.Trim() ?? ''
($Rows?.Name) -join ','
```

</details>

<!-- pswasm-codepen:02-variables-strings-operators -->
<details>
<summary>View lesson 2 preview: Variables, Strings &amp; Operators</summary>

[![Variables, Strings & Operators lesson preview](images/codepen/02-variables-strings-operators.png)](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true)

</details>

[Open the playground and select lesson 2](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true).
<!-- /pswasm-codepen:02-variables-strings-operators -->

## Arrays

Comma arrays and `@(...)` array subexpressions are both supported. `@(...)` runs its contents as PowerShell statements and captures output into an array, so assignments do not become output:

<details>
<summary>Array, subexpression, and Boolean conversion examples</summary>

```powershell
$Values = @(Write-Output 'left'; Write-Output 'right')
$Values.Count

$Nothing = @($x = 1)
$Nothing.Count
$x

@(1,2).Count
@(, (1,2)).Count
```

Standalone `$()` subexpressions also run PowerShell statements, but shape output like a normal expression: no output becomes `$null`, one output item becomes that scalar, and multiple output items become an array-like value.

```powershell
$single = $(Write-Output 'x')
$multi = $(Write-Output 'a'; Write-Output 'b')
$empty = $($x = 1)
$(Write-Output ' padded ').Trim()
```

Boolean conversion follows PowerShell's collection rule: an empty array is `$false`, a single-item array uses the truthiness of that item, and a multi-item array is `$true`:

```powershell
if (@($false)) { 'true' } else { 'false' }
if (@($false,$false)) { 'true' } else { 'false' }
```

</details>

<!-- pswasm-codepen:03-collections-hashtables -->
<details>
<summary>View lesson 3 preview: Collections &amp; Hashtables</summary>

[![Collections & Hashtables lesson preview](images/codepen/03-collections-hashtables.png)](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true)

</details>

[Open the playground and select lesson 3](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true).
<!-- /pswasm-codepen:03-collections-hashtables -->

## Primitive Casts

The browser-safe cast subset accepts common primitive type literals and primitive arrays:

```powershell
[int]'42'
[string]123
[bool]0
[string[]]@(1,2) -join ':'
[Convert]::ToBase64String([byte[]]@(65,66))
'abc' -is [string]
'42' -as [int]
('bad' -as [int]) ?? 'not convertible'
```

Supported scalar cast names include `string`, `bool`, `switch`, `int`, `long`, `double`, `decimal`, `byte`, `object`, and `void`, plus matching `System.*` names and simple array forms such as `byte[]` and `string[]`. The same primitive allowlist is used for `-is`, `-isnot`, and `-as`.

The browser-safe .NET allowlist also supports date/time and collection casts such as:

```powershell
[DateTime]'2026-06-25T10:30:00Z'
[TimeSpan]'02:00:00'
[System.Collections.ArrayList]@('one','two')
[System.Collections.Generic.List[string]]@('alpha','beta')
```

Casts and type operators are intentionally allowlisted. Arbitrary .NET construction, reflection, and desktop `System.Management.Automation.Language.Parser` APIs are outside the browser-safe scope.

## Regular Expressions

The browser-safe regular expression subset uses the .NET regex engine and includes:

* `-match`, `-notmatch`, `-replace`, and `-split`
* case-sensitive variants: `-cmatch`, `-cnotmatch`, `-creplace`, and `-csplit`
* `$Matches` for numeric and named captures from `-match` and `switch -Regex`
* `switch -Regex` and `switch -Regex -CaseSensitive`
* `Select-String` / `sls` with `-Pattern`, `-InputObject`, `-CaseSensitive`, `-NotMatch`, and `-AllMatches`

PSWasm does not expose the static `[regex]` type, file-backed `Select-String`, full `MatchInfo` formatting, or every .NET regex option yet.

## Expandable Strings

Double-quoted strings and expandable here-strings support variable expansion, braced variable expansion, environment variable expansion, and `$()` subexpressions:

<details>
<summary>Variable expansion and here-string examples</summary>

```powershell
$Token = @{Token='abc123'}
"Bearer $($Token.Token)"
"Trimmed=$((Write-Output ' abc ').Trim())"

$Name = 'World'
$Message = @"
Hello $Name
Count=$((1,2,3).Count)
"@
```

Single-quoted here-strings are literal:

```powershell
$Query = @'
requests
| take 10
'@
```

</details>

Subexpression output is captured from the success stream and joined with `$OFS`, matching the browser-safe runtime's normal output behavior. The newline immediately before the here-string closing delimiter is not part of the string, matching PowerShell's normal here-string shaping.

<!-- pswasm-codepen:02-variables-strings-operators-strings -->
[Open the playground and select lesson 2](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true).
<!-- /pswasm-codepen:02-variables-strings-operators-strings -->

## Authoring Syntax

Line comments, region comments, block comments, backtick line continuation, and implicit line continuation after PowerShell continuation tokens are supported as authoring syntax:

<details>
<summary>Comments and line continuation examples</summary>

```powershell
#region setup
<# ignored block comment #>
$Name = 'PS' + `
    'Wasm'

1..3 |
    Where-Object { $_ -gt 1 } |
    ForEach-Object { $_ * 10 }

$Total = 1 +
    2
#endregion
```

</details>

These forms affect tokenization and statement-boundary parsing only. They do not add host features, files, providers, or desktop-specific behavior.

## Parenthesized Command and Script Expressions

Parenthesized command, pipeline, and semicolon- or newline-separated script expressions can be used where an expression is expected:

<details>
<summary>Command and script expression examples</summary>

```powershell
if ((Write-Output 'x') -eq 'x') {
    'ok'
}

$Value = (Write-Output ' abc ').Trim()
$Value

if (('pipe' | Write-Output) -eq 'pipe') {
    'pipeline ok'
}

$Grouped = (Write-Output 'a'; Write-Output 'b')
$Grouped.Count
$Grouped[0]

$Multiline = (
    Write-Output 'line-a'
    Write-Output 'line-b'
)
$Multiline[1]

(Write-Output ' padded '; Write-Output 'ignored')[0].Trim()
```

</details>

The command, pipeline, or script output is captured from the success stream and then used as the expression value. No output becomes `$null`, one output item becomes that scalar value, and multiple output items become an array-like value. This is intentionally browser-safe command execution; it does not add native process invocation.

## Hashtables

Hashtable literals support bareword, quoted, variable, and parenthesized expression keys:

<details>
<summary>Hashtable and object literal examples</summary>

```powershell
$ClientKey = '#client-id'
$Map = @{
    Name = 'PSWasm'
    '#tenant-id' = 'tenant'
    $ClientKey = 'client'
    ('#' + 'region') = 'NorthCentralUS'
}

$Object = [pscustomobject]@{ Name = 'PSWasm'; Value = 42 }
$Ordered = [ordered]@{ First = 'one'; Second = 'two' }
```

</details>

Hashtable values and browser-safe typed hashtable literals can be read through key indexing, property-style member access, `Count`, `Keys`, and `Values`.

Quoted and computed member names are supported for dictionary-like browser-safe values:

```powershell
$Map.'#tenant-id'
$Map."$Prefix-id"
$Map.$MemberName
$Map.('#' + 'client-id')
```

<!-- pswasm-codepen:03-collections-hashtables-hashtables -->
[Open the playground and select lesson 3](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true).
<!-- /pswasm-codepen:03-collections-hashtables-hashtables -->

## Member and Index Assignment

Mutable browser-safe values support normal PowerShell-style member and index assignment:

<details>
<summary>Member, index, and environment assignment examples</summary>

```powershell
$Map = @{Name='PSWasm'; Status='Preview'}
$Map.Status = 'Ready'
$Map['Selector'] = '#output'
$Map.'Display Name' = 'Production'
$Map.$Selector = 'target'
$Map.Status += '-Online'
$Map['Theme'] ??= 'dark'
$Map.CountValue = 1
$Map.CountValue++
($Map.CountValue++)
++$Map.CountValue

$Object = [pscustomobject]@{Name='PSWasm'; Value=1}
$Object.Value = 2

$Items = @('a','b','c')
$Items[1] = 'B'
$Items[-1] = 'C'
$Items[0] += '1'
$Numbers = @(1,2)
$Numbers[1]--

$env:PSWASM_MODE = 'browser'
$env:PSWASM_MODE += '-safe'
```

</details>

This covers variables, `$env:` values inside the runtime context, hashtable and `[pscustomobject]@{}` keys, arrays, `ArrayList`, and allowlisted generic lists. Compound assignment and increment/decrement use the same browser-safe operator semantics as variable assignment. Standalone increment/decrement statements do not emit output; parenthesized prefix/postfix expressions return values like PowerShell. PSWasm does not expose arbitrary .NET property setters or unrestricted reflection.

## Splatting

The browser-safe splatting subset includes:

* hashtable splatting for named parameters, such as `Write-Output @{InputObject='value'}`
* array splatting for positional arguments, such as `Invoke-Thing @Arguments`
* multiple splatted objects in one command
* explicit named parameters overriding splatted hashtable values
* forwarding script-function parameters with `@PSBoundParameters`
* forwarding unbound positional arguments with `@args`

PSWasm accepts common script/function metadata attributes such as `[CmdletBinding()]` and `[OutputType(...)]` before `param(...)` blocks, but treats them as browser-safe authoring metadata rather than enforcing advanced-function behavior. DSC resources and native command splatting behavior are outside the browser-safe scope.

## Control Flow and Functions

Conditionals, loops, switch matching, functions, and script blocks are supported in the browser-safe subset.

<details>
<summary>Control flow, function, and script-block examples</summary>

```powershell
$value = 3
if ($value -gt 5) {
    'large'
} elseif ($value -eq 3) {
    'matched'
} else {
    'small'
}

foreach ($item in 1..3) {
    $item * 2
}

$i = 0
while ($i -lt 3) {
    $i = $i + 1
    $i
}

do {
    $i = $i - 1
    $i
} until ($i -le 0)

for ($j = 0; $j -lt 3; $j = $j + 1) {
    $j
}

switch ('browser') {
    'server' { 'server path' }
    'brow*' { 'browser path' }
    default { 'fallback path' }
}

switch supports browser-safe `-Wildcard`, `-Exact`, `-Regex`, and `-CaseSensitive` matching modes. The current switch input is available as `$_` and `$PSItem` while patterns and action blocks run.

function Add-Prefix($Text) {
    "pre-$Text"
}
Add-Prefix -Text 'browser'

function Add-Suffix {
    param(
        [Parameter(Mandatory)][string]$Text = 'browser',
        [ValidateSet('Dev','Prod')]$Environment = 'Dev'
    )
    "$Text-$Environment"
}

$script = { param([string]$Name = 'default', [string]$Suffix = 'fallback') "$Name-$Suffix; extra=$($args.Count)" }
& $script 'a' 'b'
1..2 | % { param($item) 'item:' + $item }
```

</details>

Simple `param(...)` blocks support variable-name parameters, `[Alias(...)]` name binding, common metadata attributes such as `[Parameter(...)]` and `[ValidateSet(...)]`, simple type literals such as `[string]`, and default expressions in scripts, script blocks, and function bodies. Primitive parameter types use the browser-safe cast allowlist above, including `[switch]` parameters as boolean switch values. Simple literal `[ValidateSet(...)]` values are enforced case-insensitively. Other metadata attributes are accepted as authoring-compatible metadata; PSWasm does not enforce mandatory binding or advanced validation attributes in this browser-safe subset. Dynamic parameters are not included yet.

The browser-safe call operator invokes script blocks, supports simple `param(...)` binding and `$args`, and exposes piped values through `$input`. It does not launch native processes or unrestricted host commands.

<!-- pswasm-codepen:05-functions-control-flow -->
<details>
<summary>View lesson 5 preview: Functions &amp; Control Flow</summary>

[![Functions & Control Flow lesson preview](images/codepen/05-functions-control-flow.png)](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true)

</details>

[Open the playground and select lesson 5](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true).
<!-- /pswasm-codepen:05-functions-control-flow -->

## Error Handling

The `try` / `catch` / `finally` support follows the browser-safe subset of PowerShell terminating error handling. Untyped `catch` blocks catch PSWasm runtime errors, `finally` always runs, and caught errors are available as `$_` / `$PSItem` with fields such as `Message`, `Exception`, and `FullyQualifiedErrorId`.

```powershell
try {
    throw 'boom'
} catch {
    $_.Message
} finally {
    'cleanup'
}
```

<!-- pswasm-codepen:08-streams-error-handling-errors -->
[Open the playground and select lesson 8](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true).
<!-- /pswasm-codepen:08-streams-error-handling-errors -->

## Data and Pipeline Examples

These examples cover variables, pipeline transformations, JSON/CSV conversion, formatting, sorting, and grouping.

<details>
<summary>Data conversion and pipeline examples</summary>

```powershell
Set-Variable -Name BrowserName -Value 'PSWasm'
Get-Variable BrowserName -ValueOnly
Get-Variable BrowserName | Format-List Name Value
Get-Command Format-* | Select-Object -ExpandProperty Name

Write-Output 'First' && Write-Output 'Second'
Write-Error 'Bad' || Write-Output 'Recovered'

$array = 22,5,10,8,12
$array.Count
$array[0]
$array[-1]
$array[1..2]

$table = @{Name='PSWasm'; Value=42}
$table['Name']
$table.Count
$table.Keys | Sort-Object

1..4 | Where-Object { $_ -gt 2 } | ForEach-Object { $_ * 10 }
1..4 | ? { $_ -gt 2 } | % { $_ * 10 }
@(@{Name='one'; Value=1}, @{Name='two'; Value=2}) | Where-Object Value -ge 2 | Select-Object -ExpandProperty Name
@(@{Name='one'; Enabled=$false}, @{Name='two'; Enabled=$true}) | Where-Object Enabled | Select-Object -ExpandProperty Name
1..3 | ForEach-Object -Begin { 'begin' } -Process { $_ * 2 } -End { 'end' }
1..2 | ForEach-Object { 'begin' } { "item=$_" } { 'end' }
1..2 | ForEach-Object { 'begin' } { "left=$_" } { "right=$_" } { 'end' }
@(' alpha ',' beta ') | ForEach-Object Trim
@(@{Name='one'; Value=1}, @{Name='two'; Value=2}) | ForEach-Object Name
$rows = @([pscustomobject]@{Name='one'}, [pscustomobject]@{Name='two'})
$rows.Name
$rows.Name.ToUpperInvariant()
@('a','bb').ForEach({ $_.Length })
@('a','bb').Where({ $_.Length -gt 1 })
@(@{Name='one'; Value=1}, @{Name='two'; Value=2}) | Select-Object -ExpandProperty Name
@(@{Name='one'; Value=1}, @{Name='two'; Value=2}) | Select-Object @{Name='Label';Expression={$_.Name.ToUpperInvariant()}},@{Name='Next';Expression={$_.Value + 1}}
@(@{Name='one'; Value=1}, @{Name='two'; Value=2}) | Select-Object N*
@{Name='browser'; Value=42} | ConvertTo-Json -Compress
'{"Name":"json","Value":7}' | ConvertFrom-Json | Select-Object -ExpandProperty Name
'Name,Value
csv,8' | ConvertFrom-Csv | Select-Object -ExpandProperty Name
@(@{Name='table-one'; Value=1}, @{Name='table-two'; Value=2}) | Format-Table Name Value
@{Name='list-sample'; Value=9} | Format-List
@(@{Name='three'; Value=3}, @{Name='one'; Value=1}, @{Name='two'; Value=2}) | Sort-Object Value
@(@{Name='one'; Value=1}, @{Name='two'; Value=2}) | Measure-Object Value -Sum -Average
@('b','a','b') | Group-Object | Sort-Object Name
@{Name='one'; Value=1} | Out-String
```

</details>

<!-- pswasm-codepen:06-json-csv-data -->
<details>
<summary>View lesson 6 preview: JSON &amp; CSV Data</summary>

[![JSON & CSV Data lesson preview](images/codepen/06-json-csv-data.png)](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true)

</details>

[Open the playground and select lesson 6](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true).
<!-- /pswasm-codepen:06-json-csv-data -->
