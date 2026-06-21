# Language Support

PSWasm supports a useful browser-safe subset of PowerShell language syntax. The intent is to keep syntax and behavior close to PowerShell where browser constraints allow it.

## Operators

The browser-safe operator set currently includes:

* arithmetic/range: `+`, `-`, `*`, `/`, `%`, `..`
* grouped assignment, compound assignment, postfix variable statements, and null coalescing: `($var = value)`, `$sum += $_`, `$var++`, `$var--`, `??`
* logical and bitwise: `-not`, `-and`, `-or`, `-xor`, `-bnot`, `-band`, `-bor`, `-bxor`, `-shl`, `-shr`
* comparisons: `-eq`, `-ne`, `-gt`, `-ge`, `-lt`, `-le` and case-sensitive `-c*` variants
* wildcard/regex/string: `-like`, `-notlike`, `-match`, `-notmatch`, `-replace` and case-sensitive `-c*` variants
* collection/string helpers: `-contains`, `-notcontains`, `-in`, `-notin`, `-join`, `-split`, `-f`
* pipeline chain: `&&`, `||`

## Regular Expressions

The browser-safe regular expression subset uses the .NET regex engine and includes:

* `-match`, `-notmatch`, `-replace`, and `-split`
* case-sensitive variants: `-cmatch`, `-cnotmatch`, `-creplace`, and `-csplit`
* `$Matches` for numeric and named captures from `-match` and `switch -Regex`
* `switch -Regex` and `switch -Regex -CaseSensitive`
* `Select-String` / `sls` with `-Pattern`, `-InputObject`, `-CaseSensitive`, `-NotMatch`, and `-AllMatches`

PSWasm does not expose the static `[regex]` type, file-backed `Select-String`, full `MatchInfo` formatting, or every .NET regex option yet.

## Expandable Strings

Double-quoted strings support variable expansion, braced variable expansion, environment variable expansion, and `$()` subexpressions:

```powershell
$Token = @{Token='abc123'}
"Bearer $($Token.Token)"
"Trimmed=$((Write-Output ' abc ').Trim())"
```

Subexpression output is captured from the success stream and joined with `$OFS`, matching the browser-safe runtime's normal output behavior.

## Hashtables

Hashtable literals support bareword, quoted, variable, and parenthesized expression keys:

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

Hashtable values and browser-safe typed hashtable literals can be read through key indexing, property-style member access, `Count`, `Keys`, and `Values`.

## Splatting

The browser-safe splatting subset includes:

* hashtable splatting for named parameters, such as `Write-Output @{InputObject='value'}`
* array splatting for positional arguments, such as `Invoke-Thing @Arguments`
* multiple splatted objects in one command
* explicit named parameters overriding splatted hashtable values
* forwarding script-function parameters with `@PSBoundParameters`
* forwarding unbound positional arguments with `@args`

PSWasm does not include advanced-function metadata such as `CmdletBinding`, DSC resources, or native command splatting behavior.

## Control Flow and Functions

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

for ($j = 0; $j -lt 3; $j = $j + 1) {
    $j
}

switch ('browser') {
    'server' { 'server path' }
    'brow*' { 'browser path' }
    default { 'fallback path' }
}

function Add-Prefix($Text) {
    "pre-$Text"
}
Add-Prefix -Text 'browser'

$script = { 'called:' + ($args -join ',') }
& $script 'a' 'b'
1..2 | & { $input | % { 'item:' + $_ } }
```

The browser-safe call operator invokes script blocks, supports `$args`, and exposes piped values through `$input`. It does not launch native processes or unrestricted host commands.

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

## Data and Pipeline Examples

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
1..3 | ForEach-Object -Begin { 'begin' } -Process { $_ * 2 } -End { 'end' }
@(@{Name='one'; Value=1}, @{Name='two'; Value=2}) | Select-Object -ExpandProperty Name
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
