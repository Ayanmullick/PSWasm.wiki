# Language Support

PSWasm supports a useful browser-safe subset of PowerShell language syntax. The intent is to keep syntax and behavior close to PowerShell where browser constraints allow it.

## Numeric literals

Use decimal, hexadecimal (`0x10`), binary (`0b1010`), exponent (`1e3`), or fractional (`.5`) notation. Numeric types and suffixes follow PowerShell behavior.

<details>
<summary>Suffixes, signed values, precision, and numeric types</summary>

```powershell
0x10                 # 16
0b1010               # 10
.5                   # Double: 0.5
1e3                  # Double: 1000
2kb                  # Int32: 2048
1.20d                # Decimal, retaining scale
4294967295u          # UInt32
18446744073709551615ul # UInt64
123456789012345678901234567890n # BigInteger
```

Type suffixes are `y` (SByte), `uy` (Byte), `s` (Int16), `us` (UInt16), `l` (Int64), `u` (UInt32 or UInt64), `ul` (UInt64), `d` (Decimal), and `n` (BigInteger). Suffixes are case-insensitive. Multipliers `kb`, `mb`, `gb`, `tb`, and `pb` multiply by powers of 1024 and follow a type suffix: `2lgb` is valid. Unsuffixed decimal integers select Int32, Int64, Decimal, then Double as needed; real literals default to Double.

Hexadecimal and binary sign bits depend on digit width and suffix. For example, `0xFFFFFFFF` is Int32 `-1`, while `0xFFFFFFFFu` is UInt32 `4294967295`. An adjacent sign is part of the literal: `-1y` remains SByte, while `- 1y` applies an operator and produces Int32. In command argument mode, signed arguments remain text unless enclosed in an expression; an out-of-range numeric-looking argument can also remain text. Expressions reject out-of-range typed literals.

Numeric values support casts, comparisons, bitwise operations, typed arrays, and the existing collection helpers. Fixed-width numeric types expose `MinValue` and `MaxValue`. Numeric `.ToString()` and `.ToString('X')`/`.ToString('R')` use the corresponding .NET format; ordinary language string conversion uses PowerShell's Double/Single precision. `ConvertTo-Json` preserves UInt64, Decimal, and BigInteger values as JSON numbers.

PowerShell distinguishes a numeric array's actual type from CLR-compatible casts. A UInt32 array does not satisfy `-is [int[]]`, but casting it to `[int[]]` preserves the compatible array reference and its UInt32 element type. Repetition preserves the actual element type.

</details>

## Operators

The browser-safe operator set currently includes:

* arithmetic/range: `+`, `-`, `*`, `/`, `%`, `..`
* grouped assignment, compound assignment, prefix/postfix mutation, ternary, null-conditional member/index access, and null coalescing: `($var = value)`, `$sum += $_`, `++$var`, `$var--`, `$condition ? 'yes' : 'no'`, `${item}?.Name`, `${items}?[0]`, `??`, `??=`
* logical and bitwise: `!`, `-not`, `-and`, `-or`, `-xor`, `-bnot`, `-band`, `-bor`, `-bxor`, `-shl`, `-shr`
* comparisons: `-eq`, `-ne`, `-gt`, `-ge`, `-lt`, `-le` and case-sensitive `-c*` variants
* wildcard/regex/string: `-like`, `-notlike`, `-match`, `-notmatch`, `-replace` and case-sensitive `-c*` variants
* collection/string helpers: `-contains`, `-notcontains`, `-in`, `-notin`, `-join`, `-split`, `-f`
* pipeline chain: `&&`, `||`

<details>
<summary>Operator examples: operand order, collections, conditionals, and null handling</summary>

The left operand determines how `+` and `*` treat their values: a number uses numeric arithmetic, a string concatenates or repeats, and an array concatenates or repeats its elements. Compound assignments such as `+=` and `*=` use the same rules.

```powershell
2 + '3'                    # 5
'2' + 3                    # '23'
3 * '2'                    # 6
'2' * 3                    # '222'
$Values = @(1,2) + $null
$Values.Count              # 3; the appended null remains an element
$Repeated = ([int[]]@(1,2)) * 2
$Repeated -join ','        # '1,2,1,2'
$Repeated -is [int[]]      # True; repetition preserves the array element type
```

Range and format operators bind more tightly than addition. For example, `1..3 + 1` appends an element and produces `1, 2, 3, 1`. Write `1..(3 + 1)` to extend the range to 4. Commas can supply format arguments directly, as in `'{0}{1}' -f 'a','b'`, which returns `ab`.

The `..` operator includes both endpoints. Two `[char]` values or single-character nondigit strings produce characters in UTF-16 order. Numeric endpoints and digit strings produce `Int32` values. A direct range feeding a pipeline, `foreach`, or `switch` can stop early. Assigning or parenthesizing the range creates the whole array.

```powershell
('c'..'a') -join ','            # c,b,a
('1'..'3')[0] -is [int]         # True
([char]'1'..[char]'3')[0] -is [char]  # True
1..2147483647 | Select-Object -First 2  # 1, 2
```

Numeric arithmetic supports signed and unsigned integers, `double`, `decimal`, and `bigint`. Small integer operands promote to `int`; signed/unsigned combinations select a compatible numeric type. Fixed-width integer overflow promotes the result to `double`; decimal overflow raises an error. Exact fixed-width integer division keeps the integer type, while fractional integer division produces `double`. BigInteger division remains integral, and mixed BigInteger operations can truncate fractional operands; operand order matters when Decimal is involved:

```powershell
([long]8 / 2) -is [long]   # True
5 / 2                     # 2.5
(5 / 2) -is [double]      # True
[decimal]'1.5' - [decimal]'0.2' # 1.3
```

Integer and decimal `/` or `%` by zero raise errors. Double arithmetic follows floating-point rules, producing Infinity or NaN. Unary `+` and `-` convert supported numeric strings, booleans, and null to numbers:

```powershell
try { 1 / 0 } catch { 'division error' }
[double]1 / 0             # Positive infinity
[double]1 % 0             # NaN
+'0x10'                   # 16
-$true                    # -1
+$null                    # 0
```

`++` and `--` accept fixed-width numeric values or null and reject BigInteger, strings, and booleans, including environment-variable values stored as strings. BigInteger values also cannot be range endpoints. Prefix mutation returns the new value; postfix mutation returns the original value. Standalone mutation statements emit no output. Parentheses or a pipeline emit the value; assignment captures it:

```powershell
$Count = 1
$Count++                  # No output; Count is 2
$Before = $Count++        # Before is 2; Count is 3
(++$Count)                # 4
$Count++ | Write-Output   # 4; Count is now 5
```

Array addition creates an `object[]`, appending a scalar or each top-level element of another array. String concatenation with an array joins its elements using `$OFS`. Dictionary addition creates a new merged dictionary without modifying the inputs: an ordered left operand produces an ordered dictionary; a hashtable left operand produces a hashtable. Duplicate keys under the dictionary's comparer raise an error, including case-only differences for dictionary literals:

```powershell
$Combined = @{Name='PSWasm'} + @{Mode='browser'}
$Combined.Count            # 2
try { @{Name='first'} + @{name='second'} } catch { 'duplicate key' }
```

Scalar comparisons also respect operand order: strings compare as text, while numeric operands compare numerically. Null is distinct from both an empty string and zero:

```powershell
'01' -eq 1                 # False
1 -eq '01'                 # True
'10' -lt '2'               # True (text comparison)
$null -eq ''               # False
$null -eq 0                # False
```

With a character on the left, equality ignores case for a single character or one-character string unless you use `-ceq`. Ordering compares UTF-16 code units, including for `-lt`. An integer on the right represents a code unit. For example, `[char]'A' -eq 'a'`, `[char]'A' -lt 'a'`, and `[char]'A' -eq 65` all return true. Filtering a range preserves the character type of matching elements.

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

Unary `-split` trims each input string and splits it on runs of whitespace.

The optional count after the delimiter limits the number of fields **per input string**. A positive limit counts from the left, a negative limit counts from the right, and zero splits at every match. The delimiter can be a regular expression, a literal with `SimpleMatch`, or a script block that tests the current character in `$_`.

```powershell
'key=a=b' -split '=',2                    # 'key', 'a=b'
'archive.2026.zip' -split '.',-2,'SimpleMatch'  # 'archive.2026', 'zip'
'a:b/c' -split { $_ -in ':','/' }         # 'a', 'b', 'c'
```

Ternary expressions evaluate only the selected branch, matching PowerShell's normal conditional behavior:

```powershell
$Status = $Succeeded ? 'Ready' : 'Failed'
$Value = $UseDefault ? 'fallback' : (Invoke-WebRequest $Uri).Content
$Cache ??= 'created-once'
```

Null-conditional member access (`?.`) and indexing (`?[...]`) return `$null` when the receiver is null. Otherwise, member lookup and index selection follow the ordinary browser-safe rules. See [receiver evaluation](#collection-member-access) for side effects:

```powershell
$Name = ${MaybeObject}?.Name ?? 'missing'
$Trimmed = ${MaybeText}?.Trim() ?? ''
$First = ${MaybeItems}?[0] ?? 'missing'
(${Rows}?.Name) -join ','
```

Use braces around a variable before `?.` or `?[`: PowerShell permits `?` inside an ordinary variable name, so `$item?.Name` reads the `Name` member of a variable named `item?`.

Parenthesize a null-conditional expression passed to a command. An initial variable followed by `?.` or `?[` is otherwise part of an expanded text argument:

```powershell
${Text} = 'hello'
Write-Output (${Text}?.Length) # 5
Write-Output ${Text}?.Length   # hello?.Length
Write-Output (${Text}?[1])     # e
```

Null-conditional access cannot itself be an assignment or increment target. An outer ordinary member/index access can still be a target, such as `${Rows}?[0].Name = 'updated'`.

Block comments containing spaces or newlines can follow an unquoted member name, including before a following member or index access. See [[Authoring Syntax|Language-Support#authoring-syntax]] for comment placement.

</details>

<!-- pswasm-codepen:02-variables-strings-operators -->
<details>
<summary>View lesson 2 preview: Variables, Strings &amp; Operators</summary>

[![Variables, Strings & Operators lesson preview](images/codepen/02-variables-strings-operators.png)](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-2)

</details>

[Open lesson 2 · Variables, Strings & Operators in CodePen](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-2).
<!-- /pswasm-codepen:02-variables-strings-operators -->

### Wildcard Matching

With a scalar left operand, `-like` and `-notlike` return a Boolean. With a collection, they return matching **strings**. For example, `(@(1,2,3) -like '2')[0] + 1` yields `21` by concatenation. The same expression with `-match` yields `3` because it retains the original integer.

`-like`, `-notlike`, and `switch -Wildcard` use PowerShell string patterns: `*` matches any number of characters, `?` matches one, and brackets define sets or ranges such as `[ae]` or `[a-z]`. Matching covers the entire string, including newlines. Use a backtick to escape a pattern metacharacter. Malformed brackets and reversed ranges raise errors.

<details>
<summary>Wildcard sets, escaping, and case-sensitive comparisons</summary>

```powershell
'cat' -like 'c[ae]t'       # True
'B' -like '[a-c]'          # True
'B' -clike '[a-c]'         # False
'file*' -like 'file`*'     # True; the star is literal
'!' -like '[!a]'           # True; ! and ^ are literal set characters, not negation
('cat','cot','bat' -like 'c[ao]t') -join ',' # cat,cot
```

Single-quoted strings preserve pattern backticks. Double-quoted strings apply PowerShell string escaping before pattern matching. Wildcards do not update `$Matches`; use `-match` for regular expressions and capture groups. This is string matching, without filesystem or provider expansion.

</details>

## Arrays

Comma array literals bind before binary operators. `(1,2 + 3)` appends `3` to the array, and `(1,2,3 -eq 2)` filters the whole array. Parenthesize an individual calculation when it should form just one element, as in `1,(2 + 3)`.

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

When `@(...)` contains only a mutation expression, it captures that expression's value. A trailing semicolon does not change that. With multiple statements, standalone mutations emit no output; `$()` also uses statement-output rules:

```powershell
$x = 0
@(++$x)                   # Array containing 1
@($x++;)                  # Array containing 1; x is now 2
@(++$x; 'tail')           # Array containing only 'tail'
$(++$x)                   # No output
```

Standalone `$()` subexpressions also run PowerShell statements and capture success output: one item becomes that scalar, and multiple items become an array-like value. No output behaves like `$null` in scalar expressions but contributes no items when enumerated; an explicit `$null` contributes one item.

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

[![Collections & Hashtables lesson preview](images/codepen/03-collections-hashtables.png)](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-3)

</details>

[Open lesson 3 · Collections & Hashtables in CodePen](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-3).
<!-- /pswasm-codepen:03-collections-hashtables -->

## Collection Member Access

Member access first uses the collection's own member, such as an array's `Count` or `Length`. Otherwise, it looks through the collection's items, including nested collections, for the requested property or allowlisted method.

To build a table from a custom object, JSON record, or CSV row, read the stored fields through `PSObject.Properties`.

```powershell
$Row = '{"title":"Example","rank":1}' | ConvertFrom-Json
$Fields = $Row.PSObject.Properties
$Fields.Name -join ','         # title,rank
$Fields['Rank'].Value          # 1
$null -eq $Fields['missing']   # True
```

Lookup by name ignores case. The collection reads the current fields when you enumerate it or look up a name. Each result contains a snapshot of `Name` and `Value`. To update the row, assign to the row itself. This view exposes only stored data fields and provides no access to CLR metadata, arbitrary getters, or reflection.

<details>
<summary>Nested lookup, result shape, and method calls</summary>

```powershell
$Rows = @([pscustomobject]@{Name='one'}, [pscustomobject]@{Name='two'})
$Rows.Name -join ','                  # one,two
$Rows.Name.ToUpperInvariant() -join ',' # ONE,TWO
$Rows.Count                          # 2: the array's own member
$Method = 'ToUpperInvariant'
('one','two').$Method() -join ','      # ONE,TWO: computed method name
```

Nested lookup continues only when an item lacks the requested member. A successful property or method result is enumerated one level; arrays nested inside that result remain arrays. One collected result becomes a scalar, while multiple results form an array. Strings, dictionaries, and custom objects remain single result values.

Property enumeration omits null input items and ordinary scalar items without the property. Actual null property values remain in the results. A missing property on a custom object contributes a null value. If no property values are collected, the expression returns actual `$null`, so `@($Items.Missing).Count` is `1` when the overall result is null.

Ordinary method calls evaluate the receiver, computed name, and arguments once before enumerating the target items. Each item must provide the method or permit further collection lookup; a null item, missing method, or failed invocation raises an error. An empty collection cannot supply a missing method. Calls that all return `void` or empty collections produce no output. If an item fails, earlier collected return values are discarded, but mutations and other side effects already performed remain. Cyclic member lookup raises an error.

Null-conditional access (`?.` or `?[...]`) first checks the receiver for null. A null receiver skips the computed member name, method arguments, or index expression. In native PowerShell, a non-null receiver expression is evaluated again for the actual access; PSWasm preserves that behavior. Store a receiver with side effects in a variable before using null-conditional access when it must run only once.

String `ToUpper()` and `ToLower()` use the runtime's current culture; `ToUpperInvariant()` and `ToLowerInvariant()` use invariant casing. Method enumeration uses the same browser-safe .NET allowlist as direct calls and does not enable arbitrary reflection or the full PowerShell extended type system.

</details>

## Collection Iteration and Filtering

The intrinsic `.ForEach()` and `.Where()` methods operate on collection items without a pipeline. Callbacks use `$_` and the caller's scope; see [[Pipeline Callback Scope|Language-Support#pipeline-callback-scope]] for parameter and automatic-variable behavior.

<details>
<summary>ForEach overloads and collection results</summary>

```powershell
$Rows = @([pscustomobject]@{Name='one'}, [pscustomobject]@{Name='two'})
$Rows.ForEach('Name')                    # read each member
$Rows.ForEach('Name', 'updated')         # set each writable member
('one','two').ForEach('Substring', 1)    # call an allowlisted method: ne, wo
('1','2').ForEach([int])                 # convert each item: 1, 2
(1,2).ForEach({ param($Scale) $_ * $Scale }, 10) # explicit callback argument: 10, 20
```

Script-block and member-name intrinsic overloads return collections, including empty and single-item results, rather than automatically unwrapped scalars. Use `.Count`, indexing, or pipeline enumeration to consume them. Member getter and method overloads preserve array-valued results as individual collection items; they do not flatten them as direct collection member enumeration does. Missing getters contribute null entries, setters return an empty collection, and void member-method results contribute null entries. Script-block overloads collect ordinary callback output instead.

A scalar type argument such as `[int]` produces a typed collection. Supported array or generic-list type arguments produce that target type instead; for example, `('1','2').ForEach([int[]])` returns an `Int32[]`.

Member lookup, assignment, methods, and type conversion remain limited to the browser-safe allowlist. A failed item stops the operation without returning the partially collected result; earlier mutations remain applied.

Use `Select-Object -ExpandProperty` with `-Property` to keep an ID attached to each expanded name. The member-name form of `.ForEach()` can read and update those fields.

```powershell
$rows = [pscustomobject]@{Name='Ada';Id=3},[pscustomobject]@{Name='Cy';Id=5}
$names = @($rows | Select-Object -ExpandProperty Name -Property Id)
$ids = $names.ForEach('Id')
$names.ForEach('Id', 8)
($ids -join ',') + ' -> ' + ($names.Id -join ',')  # 3,5 -> 8,8
$rows.Id -join ','  # 3,5
```

Reading a missing member contributes a null entry. Reading an existing null-valued property on a custom object through the member-name overload raises `ArgumentNull`. Use `.ForEach({ $_.Id })` to return the value directly when a field may be null. Assigning a missing member raises `ForEachNonexistentMemberReference`. The error's `TargetObject` identifies the item that stopped the update.

A failed conversion in `.ForEach([int])` reports `MethodArgumentConversionInvalidCastArgument` while adding the item to the result. Converting the collection to `[int[]]` instead reports `InvalidCastExceptionEnumerableToArray` for invalid element text.

For a `Hashtable`, the member-name overload reads or writes a key even when `Select-Object` attaches a field with the same name. The original row shares the hashtable. Use dot access to read the attached field and index access to read the key.

```powershell
$card = [pscustomobject]@{ Id = 4; Data = @{ Id = 8; Color = 'red' } }
$fields = @($card | Select-Object -ExpandProperty Data -Property Id)
$fields.ForEach('Color', 'blue')
$fields.ForEach('Id', 12)
"Card $($fields[0].Id), data $($fields[0]['Id']), color $($card.Data.Color)"
# Card 4, data 12, color blue
```

For an ordered dictionary, the member-name overload looks up attached fields and actual .NET members. To read an entry by key, use a script block such as `.ForEach({ $_['Name'] })`.

An actual instance method takes precedence over the intrinsic. Allowlisted generic `List<T>` values have a real `ForEach(Action<T>)` method accepting one script-block argument. It passes each item positionally to `param($Item)` or unbound `$args`. The callback inherits `$_` from its caller. Each invocation has a fresh child scope, discards success output, and returns void. Explicit writes to outer or script scope and mutations of shared objects remain visible to the caller.

Passing a member name to a generic list's `ForEach` raises `MethodArgumentConversionInvalidCastArgument`. Use a script block for an action, or a pipeline to collect values. A callback that throws stops processing. A typed handler can catch `[System.Management.Automation.MethodInvocationException]` and read `$_.Exception.InnerException.Message`. A failure from a method called inside the callback retains its own method error.

```powershell
$ids = [Collections.Generic.List[int]]@(1, 2)
try { $ids.ForEach({ param($id) if ($id -eq 2) { throw 'Invalid ID' } }) }
catch [System.Management.Automation.MethodInvocationException] { $_.Exception.InnerException.Message }
# Invalid ID
```

A list cast from an array starts with capacity equal to its item count. Changing `Capacity` on an allowlisted list reserves space without adding items. A value below `Count` raises an error and leaves the list intact.

</details>

<details>
<summary>Where modes, limits, and predicate evaluation</summary>

Use `$Items.Where({ predicate }, 'Mode', count)`. The mode and count are optional; the default mode is `Default`.

| Mode | Selection |
| --- | --- |
| `Default` | Matching items, stopping when a positive count is reached. |
| `First` | The first matching item, or the requested number of matches. |
| `Last` | The last matching item, or the requested number of matches, after checking all input. |
| `SkipUntil` | The first matching item and following items; the predicate stops running after the first match. |
| `Until` | Items before the first match; excludes that match and stops. |
| `Split` | Two collections: selected matches and everything else. Once a positive match limit is reached, remaining items go to the second collection without further predicate calls. |

Omitted or zero count means one item for `First` and `Last`, and no limit for the other modes. Negative counts and invalid modes raise errors before any predicate runs. Limits stop unnecessary callbacks and preserve unread items in a retained enumerator when the mode permits early completion.

A negative count can be caught with `catch [ArgumentOutOfRangeException]`. An unknown or ambiguous mode such as `'S'` produces the `InvalidArgument` category. Use `'Sk'` for `SkipUntil` or `'Sp'` for `Split`.

With a script-block predicate, results are collections even when empty or single-item. Nested input items remain intact. `Split` returns a two-element array containing the two collections.

A null predicate is supported for positional selection in the non-default modes: `First` and `Until` take a prefix, `Last` takes a suffix, `SkipUntil` skips a prefix, and `Split` divides at that position. These forms return arrays; prefix selection can retain null padding beyond the input length. For example, `(1,2).Where($null,'First',4)` returns `1,2,$null,$null`. `Default` requires a script-block predicate.

</details>

<!-- pswasm-codepen:12-collection-methods -->
<details>
<summary>View lesson 12 preview: Collection Methods</summary>

[![Collection Methods lesson preview](images/codepen/12-collection-methods.png)](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-12)

</details>

[Open lesson 12 · Collection Methods in CodePen](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-12).
<!-- /pswasm-codepen:12-collection-methods -->

## Indexing and Slices

Arrays, strings, and supported lists accept scalar positions and collection slices. Negative positions count from the end; a slice remains an `object[]` even when it selects zero or one item.

<details>
<summary>Slice shape, missing positions, and character values</summary>

```powershell
$Values = 10,20,30
$Values[-1]                    # 30
$Values[2,0] -join ','          # 30,10
$Values[@(1)].GetType().Name    # Object[]: one-item slice
$Values[@()].Count             # 0: empty slice
$Values[99,0].Count             # 1: missing array position omitted
$Initial = 'PSWasm'[0]
$Initial.GetType().Name         # Char
[int]$Initial                  # 80: character code
```

An out-of-range scalar position returns null. Array slices omit missing positions while retaining actual null elements. For strings, lists, and ordered-dictionary positions, a direct comma slice can retain no-output slots in its array shape; those slots emit nothing to the pipeline. Passing an array of indexes, such as `$Text[@(0,99)]`, filters those slots. Missing dictionary keys instead yield actual null entries, which remain in either slice form.

A null receiver or a single null index raises an error. Null inside a positional slice converts to index zero. Numeric conversion follows PowerShell rules; impossible index types still raise errors. Strings return `char` values, and string slices return arrays of characters rather than concatenated text.

Values without a positional indexer accept only a scalar `0` or `-1`, returning the original value; other indexes produce no output. This includes custom objects, dictionary key collections, and retained enumerators. Use `@($Map.Keys)[0]` to index enumerated keys, and use `$Object.Name` or `$Object.$Property` for custom-object properties. `$Object['Name']` does not read a named property.

</details>

## Primitive Casts

Casting an array to `[string]` joins its elements using the current `$OFS` field separator. `-as [string]` uses the same rule. An unset or null separator means one space. An empty string removes the separator. Casting to `[string[]]` converts each element separately. The default space does not set `$OFS`, so `$OFS ??= ' / '` can supply the first explicit separator.

```powershell
$Ids = '02','10','2'
[string]$Ids                  # 02 10 2
$OFS = '|'
$Ids -as [string]             # 02|10|2
([string[]]$Ids).Count        # 3
```

The browser-safe cast subset accepts common primitive type literals and primitive arrays:

```powershell
[int]'42'
[string]123
[bool]0
[char]65                       # A
[string[]]@(1,2) -join ':'
[Convert]::ToBase64String([byte[]]@(65,66))
'abc' -is [string]
'42' -as [int]
('bad' -as [int]) ?? 'not convertible'
```

Supported scalar cast names include `string`, `char`, `bool`, `switch`, `sbyte`, `byte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `float`, `double`, `decimal`, `bigint`, `object`, and `void`. Numeric aliases such as `int16`, `uint32`, and `single`, their full .NET names (including `System.Numerics.BigInteger`), and supported array forms are accepted. The same primitive allowlist is used for `-is`, `-isnot`, and `-as`.

The browser-safe .NET allowlist also supports date/time and collection casts such as:

```powershell
[DateTime]'2026-06-25T10:30:00Z'
[TimeSpan]'02:00:00'
[System.Collections.ArrayList]@('one','two')
[System.Collections.Generic.List[string]]@('alpha','beta')
```

When importing a table from JSON, keep the outer array even if it contains just one row. Casting that array to a list preserves the nested row.

```powershell
$grid = '[[1,2]]' | ConvertFrom-Json -NoEnumerate
$rows = [Collections.Generic.List[object]]$grid
$rows.Count           # 1
$rows[0] -join ','    # 1,2
```

Casts and type operators are intentionally allowlisted. Arbitrary .NET construction, reflection, and desktop `System.Management.Automation.Language.Parser` APIs are outside the browser-safe scope.

## Variable Scope

Unqualified reads search the current scope and then its parents. Ordinary assignments write to the current scope. Functions and `&` create child scopes, while dot invocation uses the caller's scope.

A first compound assignment such as `$Count += 1` or `$Count ??= 1` can read a fresh local variable even when an ordinary read would find a parent value. This happens when PowerShell can determine the local assignment at parse time. A local `[int]` starts at zero. An untyped local starts at null.

```powershell
$Count = 10
& { $Count += 1; $Count }    # 1
& { $script:Count += 1 }
$Count                       # 11
```

In a child scope, write `$Count = $Count + 1` to read the inherited value and store the result locally. Use `$script:Count += 1` to update the session counter. Increment expressions, dotted blocks, and commands such as `Set-Variable` and `Remove-Variable` can change how the initial value is found. Explicit scope qualifiers make the intended counter clear.

<details>
<summary>Explicit scopes, private visibility, and variable commands</summary>

| Qualifier | Meaning |
| --- | --- |
| `$local:Name` | Read or write only the current scope. |
| `$script:Name` | Read or write the runtime session's script root. |
| `$global:Name` | Read or write the runtime session's global root. |
| `$private:Name` | Read the current scope; a newly declared variable is hidden from ordinary child-scope lookup. |

The browser loader creates no separate script-file or module scopes: `script:` and `global:` select the same root within a runtime session. These variables persist across executions in that session, without being shared with other sessions.

```powershell
$Count = 1
& {
    $local:Count = 10
    Set-Variable Count 2 -Scope 1
    "$local:Count/$global:Count" # 10/2
}
$Count                           # 2
```

`Get-Variable`, `Set-Variable`, `Clear-Variable`, and `Remove-Variable` accept `-Scope Local`, `Script`, `Global`, or `Private`, or a nonnegative numeric depth: `0` is current, `1` is the parent, and so on. Explicit scope selection does not search further ancestors. Temporary pipeline, catch, and parameter-binding contexts do not add numeric scope levels. Without `-Scope`, lookup and clearing can find inherited variables, while ordinary setting and removal target the current scope; clearing an inherited value creates a local null without clearing the ancestor.

Prefer separate arguments such as `Get-Variable -Name Count -Scope Global -ValueOnly`. A cmdlet's `-Name 'global:Count'` is not interchangeable with `$global:Count`: names containing colons are literal when `-Scope` is explicit, and the commands differ in how they handle an unscoped qualified name.

Private visibility is a lookup rule, not a security boundary: a command with an explicit ancestor scope can still access a private variable. Ordinary `$private:` assignment to an existing public variable does not make that slot private. A child's ordinary variable can also shadow an ancestor without changing it. Qualified assignment to a visible typed variable retains its conversion constraint; a fresh local shadow has its own value and constraint.

Parameter declarations accept these qualifiers, for example `param([int]$global:Count = 1)`. Root-scoped bindings happen before later defaults and remain applied if a later parameter fails to bind. Binding replaces existing variable attributes and visibility options; only a `private:` parameter makes the target private. In ordinary function or script-block invocation, a newly created root variable retains parameter constraints, while rebinding an existing root variable clears them. Caller-scope callbacks have separate [[parameter restoration rules|Language-Support#pipeline-callback-scope]].

Braces delimit names such as `${local:Display Name}` and `${Count}`. They also disambiguate null-conditional access such as `${Count}?.Length` and `${Items}?[0]`; backtick-escaped dollar signs remain literal in expandable strings.

</details>

<!-- pswasm-codepen:11-variable-scopes -->
<details>
<summary>View lesson 11 preview: Variable Scopes</summary>

[![Variable Scopes lesson preview](images/codepen/11-variable-scopes.png)](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-11)

</details>

[Open lesson 11 · Variable Scopes in CodePen](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-11).
<!-- /pswasm-codepen:11-variable-scopes -->

### Variable options

Use `ReadOnly` for a page setting that a script should change only deliberately. The first assignment below fails with `VariableNotWritable`. The forced update succeeds and keeps the protection.

```powershell
Set-Variable -Name PageLimit -Value 10 -Option ReadOnly -Force
try { $PageLimit++ } catch { $_.FullyQualifiedErrorId }
Set-Variable PageLimit 20 -Force
"Page limit $PageLimit ($((Get-Variable PageLimit).Options))"
```

| Option | Effect |
| --- | --- |
| `ReadOnly` | A normal write, clear or removal fails. Use `-Force` for a deliberate change. To unlock the variable, run `Set-Variable PageLimit -Option None -Force`. |
| `Constant` | Set this when creating a variable. Even `-Force` cannot replace, clear or remove it. |
| `Private` | Ordinary lookups in child scopes skip the variable. Explicit scope selection still works. |
| `AllScope` | New child scopes share the variable. Updates to that slot are visible to the parent. |

Combine options with a comma, as in `-Option ReadOnly,Private`. A child can create a local variable that shadows an ordinary read-only parent variable. Use `-Scope 1` to target the parent explicitly. Read-only protection applies to the variable itself. For example, a script can still update `$rows[0].Name` in an array stored in a read-only variable.

`Get-Variable` and `Set-Variable -PassThru` return a record with `Name`, `Value`, `Description` and `Options`. A saved record follows updates to the original variable and detaches on removal. The same protection and conversion rules apply to writes through its `Value` property. These options help prevent coding mistakes. They do not isolate scripts sharing the same session. A description can change independently of a read-only value.

## Typed Variables

An assignment such as `[int]$Count = 1` retains a type constraint for later writes. A bare `[int]$Count` expression only casts the current value; `$Count = [int]'1'` only casts the assigned value. Neither expression installs a persistent constraint.

<details>
<summary>Conversion, arrays, variable lifetime, and assignment results</summary>

```powershell
[int]$Count = '1'
$Count = '2'                        # stored as Int32
[int[]]$Ids = 1,2
$Ids += '3'                         # Int32[] containing 1, 2, 3
[int]$First,[string]$Label = '4',5   # typed parallel assignment
try { $Count = 'invalid' } catch { 'conversion rejected' }
$Count                              # still 2
```

Ordinary reassignment, compound assignment, and `Set-Variable` apply the existing constraint. A successful typed redeclaration replaces it. Failed conversion or overflow preserves the previous value and constraint, including when replacing a typed array. Right-hand-side effects still occur, and earlier successful targets in a parallel assignment remain changed if a later target fails.

`Clear-Variable` retains the constraint and converts null to the type's default where permitted: `int` becomes zero, `string` becomes empty, and an array becomes null. `Remove-Variable` removes the variable and its constraint. Subsequent untyped assignment can then hold another type.

Functions and `&` use child scopes. An ordinary child-scope assignment can shadow a caller's typed variable without inheriting its constraint. Dot invocation and pipeline callbacks use their existing scope. Binding converts a supplied parameter value and applies its validation attributes before the function body runs. Whether later writes retain those constraints depends on the target variable and how the function or script block was invoked. See [[Variable Scope|Language-Support#variable-scope]] and [[Pipeline Callback Scope|Language-Support#pipeline-callback-scope]] for qualified parameters and restoration. A cast on a member or index assignment converts that write without installing a persistent property constraint.

Assignment-expression output follows PowerShell's distinction between dynamic variables and statically typed function/scriptblock locals:

```powershell
[int]$Count = 1
($Count = '2') -is [string]            # True: expression returns the original RHS; stored value is Int32
& { [int]$Count = 1; ($Count = '2') -is [int] } # True: a statically typed local returns the converted value
```

The initial typed assignment returns its converted value. Grouped parallel assignment returns the original values distributed to its targets. Static local typing depends on the function's declarations and control flow; conflicting types or dynamic variable operations can require dynamic handling.

Scalar Boolean constraints on dynamic variables and parameter binding reject strings, null, and arrays; numeric values can bind to `bool`. Explicit `[bool]` casts and statically typed local assignments use PowerShell truthiness instead. Use explicit conversion when that distinction matters.

The parser checks a type constraint applied directly to a fixed local automatic variable, including inside an unused function. For example, `[object[]]$args = 'a','b'` is valid, and `[int]$_ = 2` is a parse error. With stacked constraints, the type nearest the variable must match its fixed type. Variable declarations use the browser-safe type allowlist and exclude `[void]`.

When a cast surrounds a parenthesized variable, the assignment result and the stored value can have different types. For example, inside a function with an initialized `[string]$text = '3'`, `$result = ([int]($text) += 2)` returns the integer `5` and stores the string `'5'`. If the local slot is reserved but still uninitialized, the statement reports `VariableNotWritableRare`. A surrounding `try` can catch it. Without a handler, ordinary execution resumes at the next statement under the default error preference.

</details>

<!-- pswasm-codepen:10-typed-variables -->
<details>
<summary>View lesson 10 preview: Typed Variables</summary>

[![Typed Variables lesson preview](images/codepen/10-typed-variables.png)](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-10)

</details>

[Open lesson 10 · Typed Variables in CodePen](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-10).
<!-- /pswasm-codepen:10-typed-variables -->

## Regular Expressions

The browser-safe regular expression subset uses the .NET regex engine and includes:

* `-match`, `-notmatch`, `-replace`, and `-split`
* case-sensitive variants: `-cmatch`, `-cnotmatch`, `-creplace`, and `-csplit`
* `$Matches` for numeric and named captures from `-match` and `switch -Regex`. A successful scalar match sets `$Matches`. A failed match or a collection comparison leaves it unchanged. It stays unset until a match or assignment supplies a value.
* `switch -Regex` and `switch -Regex -CaseSensitive`
* `Select-String` / `sls` with `-Pattern`, `-InputObject`, `-CaseSensitive`, `-NotMatch`, and `-AllMatches`

`-replace` accepts a replacement string or a script block. The block runs once per match with the current `Match` in `$_`. You can read its text, position, and capture groups. The block's output becomes literal replacement text.

```powershell
'Order #17, item #4' -replace '#(?<id>\d+)', { "ID-$($_.Groups['id'].Value)" }
# Order ID-17, item ID-4
```

The block runs in the enclosing scope. Changes to a counter or lookup table persist across matches. A prebuilt pattern such as `[regex]::new('item', 'IgnoreCase')` retains its own matching options when used with `-replace` or `-match`. For `-split`, a predicate block can read local variables and functions from its enclosing scope.

The regex interop surface includes pattern construction, match and capture properties, and `Match.Result()`. File-backed `Select-String` and full desktop `MatchInfo` formatting remain outside the browser subset.

## Expandable Strings

Double-quoted strings and expandable here-strings support variable expansion, braced variable expansion, environment variable expansion, and `$()` subexpressions:

<details>
<summary>Quoting, escapes, subexpressions, and command arguments</summary>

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

Doubled delimiters include a quote inside an ordinary quoted string: `'It''s literal'` produces `It's literal`, and `"Say ""hello"""` produces `Say "hello"`. Smart single and double quotes are also recognized as quoting delimiters.

Expandable strings recognize backtick escapes, including `` `n `` (newline), `` `t `` (tab), `` `v `` (vertical tab), and `` `u{41} `` (Unicode `A`). Backticks and variable markers remain literal in single-quoted strings. Nested `$()` expressions, including their own strings and parentheses, are parsed with the containing script before execution; malformed nested syntax cannot be deferred until interpolation runs.

Command arguments use PowerShell argument mode. A word that begins with bare text can combine adjacent quoted text and variable references into one argument. A leading quoted string or expression instead has its own boundary; following bare text becomes another argument. Arithmetic-looking text stays literal unless expression syntax requests evaluation:

```powershell
$Name = 'PSWasm'
Write-Output pre"-$Name"-post  # one argument: pre-PSWasm-post
Write-Output label=$Name      # one argument: label=PSWasm
Write-Output "pre"post        # two arguments: pre, post
Write-Output 1+2              # literal text: 1+2
Write-Output (1+2)            # evaluated number: 3
```

A bare `--` ends named-parameter parsing for the current command. For example, `Write-Output -- -NoEnumerate` outputs the text `-NoEnumerate`. Expressions still evaluate, and splatted variables still expand. After the marker, `-Count:42` supplies two positional arguments, the string `-Count:` and the number `42`. Quote `'--'` to pass the marker itself as data.

</details>

Subexpression output is captured from the success stream and joined with `$OFS`, matching the browser-safe runtime's normal output behavior. The newline immediately before the here-string closing delimiter is not part of the string, matching PowerShell's normal here-string shaping.

Expansion proceeds left to right, including `$?` and `${?}`. A backtick before `$` keeps the following variable or `$()` marker literal in double-quoted strings and expandable here-strings; single-quoted strings and here-strings stay literal. For example, ``"literal=`$Name; actual=$Name"`` expands only the second reference.

<!-- pswasm-codepen:02-variables-strings-operators-strings -->
[Open lesson 2 · Variables, Strings & Operators in CodePen](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-2).
<!-- /pswasm-codepen:02-variables-strings-operators-strings -->

## Authoring Syntax

A line beginning with `|` or `||` can continue the preceding pipeline or chain. Comment-only lines may intervene. A blank line ends the statement, so a leading `|` or `||` after it is a parse error. Place `&&` at the end of the preceding line when continuing a success condition.

```powershell
'red','blue'
    | ForEach-Object { $_.ToUpperInvariant() }

Write-Error 'missing' 2>$null
    || Write-Output 'fallback'

Write-Output 'first' &&
    Write-Output 'second'
```

Line comments, region comments, block comments, backtick line continuation, and implicit line continuation after PowerShell continuation tokens are supported as authoring syntax. Block comments can follow simple member names and unquoted hashtable keys. They may separate a member from a following index or member operator, but a method's opening `(` must immediately follow its name. They can also follow type and attribute names, including before array or generic type brackets; a comment cannot join two parts of a type name. Block comments end at the first `#>`; they do not nest:

<details>
<summary>Comments and line continuation examples</summary>

```powershell
#region setup
<# ignored block comment #>
$Rows = @{ Values<# values to select #> = @(10, 20) }
$Rows.Values<# select the second value #>[1]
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

Plain parentheses group a single expression, assignment, command, or pipeline (including a pipeline chain). They do not enclose a list of separate statements. Use `$()` for semicolon- or newline-separated statements, or `@()` to always capture their output as an array:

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

$Grouped = (Write-Output 'a','b')
$Grouped.Count
$Grouped[0]

$Multiline = $(
    Write-Output 'line-a'
    Write-Output 'line-b'
)
$Multiline[1]

$(Write-Output ' padded '; Write-Output 'ignored')[0].Trim()
```

</details>

Parenthesized commands and `$()` capture success-stream output as an expression value using the same zero/one/many rules above. Warning, error, information, verbose, and debug records stay on their own streams by default. To capture one, merge it into the success stream. For example, `$warning = Write-Warning 'Check this value' 3>&1` stores a warning record whose message is available as `$warning.Message`. Use `6>&1` to capture information from `Write-Host`. See [[Write commands and streams|Browser-Commands#write-commands-and-streams]].

Ordinary expression output and `Write-Output` enumerate collections one level at a time. Strings, hashtables, and custom objects remain single values. `Write-Output -NoEnumerate` preserves a collection as one pipeline record:

```powershell
@($null).Count                         # 1: an explicit null item
@(& {}).Count                          # 0: no output
@(Write-Output 1,2).Count               # 2
@(Write-Output -NoEnumerate 1,2).Count  # 1
$result = & { Write-Host 'visible'; 42 }
$result                               # 42; host text was not captured
```

When a preserved collection reaches the page as one output record, the runtime joins its items using the current `$OFS` separator. For example, after `$OFS = '/'`, `Write-Output -NoEnumerate @('Ada','Cy')` displays `Ada/Cy`. A following pipeline stage still receives the collection as one object.

Line continuation within a single parenthesized pipeline is supported; `(Write-Output 'a'; Write-Output 'b')` is a parse error. This is browser-safe command execution and does not add native process invocation.

## Hashtables

When a key has a property name, dot access reads the key. Use `.psbase` for the dictionary's own `Count`, `Keys`, `Values`, and other allowlisted properties and methods. The view also works on ordered dictionaries and reflects later mutations. The name `psbase` itself is reserved on reads. Use `$Map['psbase']` for a key with that spelling.

```powershell
$Map = [ordered]@{ Count = 70; Keys = 'shadow' }
$Map.Count                  # 70
$Map.psbase.Count           # 2
$Map.psbase.Keys -join ','  # Count,Keys
```

Simple key names such as `Name` can be written without quotes in a hashtable literal. Quote names containing punctuation, for example `'Content-Type'`, and group binary expressions used as keys, such as `(1 + 2)`. Inside `[...]`, use a quoted string or another expression, such as `$Map['Name']` or `$Map[$Key]`.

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

An entry's value can be a command, pipeline, or supported statement such as `if`, `foreach`, `switch`, or `try`. Its success output becomes the value: one result is scalar, multiple results form an array, and no output stays distinct from an explicit null. A bare `{ ... }` remains a script-block value; use `& { ... }` to invoke it.

```powershell
$Summary = @{
    Status = if ($true) { 'ready' } else { 'waiting' }
    Values = foreach ($Number in 1..3) { $Number * 10 }
}
"$($Summary.Status): $($Summary.Values -join ',')" # ready: 10,20,30
```

</details>

Ordinary `@{...}` literals create `System.Collections.Hashtable` values with unspecified enumeration order. `[ordered]@{...}` creates a `System.Collections.Specialized.OrderedDictionary` that preserves insertion order. The `[ordered]` literal prefix cannot cast an existing variable: `[ordered]$Map` is a parse error. The same name remains valid as a type literal or with `-is` and `-as`.

Both dictionary literals compare string keys without regard to case and preserve other key types. An integer key and a string key are distinct; property-style access looks up a string key. Bare constant keys with the same spelling are rejected during parsing, so use a variable or parenthesized expression when deliberately mixing numeric and string keys. Null keys and duplicate keys are rejected; dynamically evaluated keys and values run before runtime duplicate validation.

<details>
<summary>Ordered positions, typed keys, and enumeration</summary>

When a variable supplies a list of keys, a null key is skipped. A missing string key and a key with a stored null value each retain a null slot. For example, with `$keys = 'a', $null, 'missing', 'b'`, `@{a=1; b=$null}[$keys]` returns three slots.

```powershell
$NumberKey = 4
$Ordered = [ordered]@{Label='first'; $NumberKey='number'; '4'='text'}
$Ordered[0]                  # first: Int32 indexing selects a position
$Ordered[-1]                 # text: negative reads count from the end
$Ordered[[object]4]          # number: an object-cast index selects the numeric key
$Ordered['4']                # text: a string key
$Ordered.Insert(1, 'Added', 'middle')
$Ordered.GetEnumerator() | ForEach-Object { "$($_.Key)=$($_.Value)" }
```

</details>

Ordered integer writes replace an existing position; negative or out-of-range writes fail. String or explicitly object-typed key writes update an existing key or append a new one. Replacing an ordered string key with different casing keeps its position and updates its stored spelling. Dictionary key slices retain missing keys as null slots and keep their array shape, including empty and single-item slices. Missing ordered positions follow the positional [[slice rules|Language-Support#indexing-and-slices]].

Dictionary values remain scalar in pipelines. Use `GetEnumerator()` to emit key/value entries in dictionary order. A retained enumerator supports `MoveNext()`, `Reset()`, and `Key`, `Value`, `Entry`, and `Current`. The safe ordered-dictionary methods are `Contains`, `Add`, `Insert`, `Remove`, `RemoveAt`, and `Clear`; hashtables also support `ContainsKey`, `ContainsValue`, and `Clone`, but do not have positional insertion/removal methods.

`Count`, `Keys`, and `Values` expose dictionary contents unless a string key shadows the member name. `[hashtable]$Ordered` creates an independent shallow copy with the constructor's case-sensitive comparer; casting an existing hashtable to `[hashtable]` preserves its reference. `[pscustomobject]$Ordered` preserves the ordered property sequence. `ConvertTo-Json` preserves ordered string-key entries and rejects dictionaries with non-string keys.

Quoted and computed member names are supported for dictionary-like browser-safe values:

```powershell
$Map.'#tenant-id'
$Map."$Prefix-id"
$Map.$MemberName
$Map.('#' + 'client-id')
```

<!-- pswasm-codepen:03-collections-hashtables-hashtables -->
[Open lesson 3 · Collections & Hashtables in CodePen](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-3).
<!-- /pswasm-codepen:03-collections-hashtables-hashtables -->

## Member and Index Assignment

Reading `$rows.Name` can collect names from several records. To update a record, select it first. Assigning `$rows.Name = 'red'` to an array does not update the individual names. Assigning to an array's `Count` is also invalid. Under the default error preference both writes report `PropertyAssignmentException` and the next statement runs.

```powershell
$rows = '[{"Name":"a"},{"Name":"b"}]' | ConvertFrom-Json
try { $rows.Count = 9 } catch { $_.CategoryInfo.Category }  # InvalidOperation
$rows[0].Name = 'red'
$rows.Name -join ','                                      # red,b
```

When a page stores several form selections in a single `[string[]]` element, PowerShell joins them using the current `$OFS`. A `List[string]` also applies the separator during indexed assignment. The assignment expression returns the original right-hand value.

```powershell
$OFS = ' / '
[string[]]$Labels = @('none')
$Labels[0] = 'red','blue'
$Labels[0]                   # red / blue
```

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

$i = 0
$a = @(10,20)
$old = $a[$i++]++
"$old|$i|$($a -join ',')"   # 10|1|11,20: the index is evaluated once

$Mixed = @(1,'text')
$Mixed[0] = 'replacement'   # object[] accepts a different value type
$Mixed[-1] = $null
$Typed = [int[]]@(1,2)
$Typed[0] = '3'            # converted to int 3
$Typed[1] = $null          # converted to int 0
try { $Typed[0] = 'bad' } catch { 'conversion error' }
$Typed[0]                  # still 3 after the failed assignment

$env:PSWASM_MODE = 'browser'
$env:PSWASM_MODE += '-safe'
```

</details>

This covers variables, `$env:` values inside the runtime context, hashtable keys, custom-object properties, arrays, `ArrayList`, and allowlisted generic lists. Use member syntax such as `$Object.Name = 'updated'` for a `[pscustomobject]`; named index assignment is not supported. Array/list writes require one scalar index rather than an index array. Indexed assignment uses the collection's element type, not the previous value's type: `object[]` accepts mixed values, while typed arrays and lists convert replacements to their element type. Invalid conversions, numeric overflow, and out-of-range array indexes raise errors without replacing the existing element.

Compound assignment and increment/decrement use the same browser-safe operator semantics as variable assignment. Standalone increment/decrement statements do not emit output; parenthesized prefix/postfix expressions return values like PowerShell. PSWasm does not expose arbitrary .NET property setters or unrestricted reflection.

Compound assignment and increment/decrement capture the target once, so receiver, computed member-name, and index expressions are not repeated during the write. For ordinary index assignment (`$Items[$Index] = ...`), the right-hand side runs before the collection and index expressions; ordinary member assignment captures the receiver and member name before the right-hand side. With `??=`, a non-null target skips the right-hand side but still runs the setter, so assignment restrictions still apply.

A compound assignment can use a command, pipeline, or control statement as its right operand. Assignments in a chain pass the assigned value from right to left. In this example, `$bonus` receives the output of the `if` statement before `+=` adds it to the total.

```powershell
$numbers = @(10, 20)
$total = 10
$total += $bonus = if ($numbers.Count -gt 1) { 2 } else { 0 }
"Bonus $bonus, total $total"  # Bonus 2, total 12
```

## Splatting

The browser-safe splatting subset includes:

* hashtable splatting for named parameters, such as `$Parameters = @{InputObject='value'}; Write-Output @Parameters`
* array splatting for positional arguments, such as `Invoke-Thing @Arguments`
* multiple splatted objects in one command
* explicit named parameters overriding splatted hashtable values
* forwarding script-function parameters with `@PSBoundParameters`
* forwarding unbound named and positional arguments with `@args`

To keep an option local to a wrapper function, remove its canonical parameter name from `$PSBoundParameters` before forwarding. Its local parameter value remains available. `Remove` returns a Boolean, which you can discard with `$null =`.

```powershell
function Show-Title { param([string]$Title) $Title }
function Send-Title {
    param([string]$Title,[switch]$Preview)
    $null = $PSBoundParameters.Remove('Preview')
    Show-Title @PSBoundParameters
    $Preview.IsPresent
}
Send-Title -Title 'Offers' -Preview    # Offers, then True
```

The forwarding dictionary uses case-insensitive string keys. The browser allowlist includes `ContainsKey`, `ContainsValue`, `Add`, `TryAdd`, `Remove`, `Clear` and `GetEnumerator`. Changes affect subsequent splats of that dictionary. A later pipeline record can bind a removed parameter again.

For script functions, explicit named parameters override matching splatted values regardless of argument order. Duplicate bindings of a declared parameter from separate hashtable splats raise an error unless an explicit named argument overrides that parameter. An ordinary string such as `'-Name'` inside an array is a positional value. A function can forward an unbound named parameter through `@args`, including through a shallow copy of that array.

```powershell
function Show-Setting($Name, $Value) { "$Name=$Value" }
function Relay { Show-Setting @args }

Relay -Value 6 -Name 'forwarded'  # forwarded=6
Relay '-Value' 6                  # -Value=6
```

A splatted string supplies one character per positional argument. Put the string in a one-element array, such as `$items = ,$text`, to pass the whole string. A scalar number, a custom object, or an explicit null supplies one positional argument. An empty array supplies none.

`[CmdletBinding()]` enables the supported advanced-function binding rules. `[OutputType(...)]` describes the intended output type. DSC resources and native command splatting are outside the browser-safe scope. See [[Pipeline Functions|Language-Support#pipeline-functions]] for per-record binding.

## Control Flow and Functions

Conditionals, loops, switch matching, functions, and script blocks are supported in the browser-safe subset.

Use `:name` before `foreach`, `for`, `while`, `do`, or `switch` to mark a target. `continue name` advances that target and `break name` exits it. Names match case-insensitively. A variable or parenthesized expression can supply the target name. Without a name, control goes to the nearest enclosing loop or switch. A named transfer runs intervening `finally` blocks. An unmatched transfer ends the current script invocation.

```powershell
:rows foreach ($Row in 1..3) {
    foreach ($Column in 'a'..'c') {
        if ($Column -eq [char]'b') { continue rows }
        "$Row$Column"
    }
} # 1a, 2a, 3a
```

Inside `foreach`, `$foreach` is the active enumerator. Inside `switch`, `$switch` is the active input enumerator and `$_` is the item being matched. `.Current` reads the cursor and `.MoveNext()` advances it, consuming an item the loop would otherwise visit. Nested loops restore the enclosing cursor on exit.

Another statement can start on the same line after a completed control statement or function declaration. For example, `if ($true) { 1 } 2` emits both values. With `$v = if ($true) { 1 } 2`, the assignment captures only `1`, and the following statement emits `2`.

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

switch -Wildcard ('browser') {
    'server' { 'server path' }
    'brow*' { 'browser path' }
    default { 'fallback path' }
}

function Add-Prefix($Text) {
    "pre-$Text"
}
Add-Prefix -Text 'browser'

function Add-Suffix {
    param(
        [Parameter(Mandatory)][string]$Text,
        [ValidateSet('Dev','Prod')]$Environment = 'Dev'
    )
    "$Text-$Environment"
}
Add-Suffix -Text 'browser'

$script = { param([string]$Name = 'default', [string]$Suffix = 'fallback') "$Name-$Suffix; extra=$($args.Count)" }
& $script 'a' 'b'
1..2 | % { param($item) 'item:' + $item }
```

</details>

Plain `switch` uses exact, case-insensitive matching. Use `-Wildcard` for patterns, `-Regex` for regular expressions, or `-CaseSensitive` to distinguish letter case. If several matching modes are supplied, the last `-Exact`, `-Wildcard`, or `-Regex` wins. The current input is available as `$_` and `$PSItem` while patterns and action blocks run. A script block used as a switch condition runs in a child scope of the active script or function. For example, `switch (1, 2, 3) { { $_ -gt 1 } { $_ } }` outputs `2` and `3`. Assignments to local variables inside the condition stay in that child scope.

### Function Scope

Function declarations and calls recognize `local:`, `script:`, `global:`, and `private:` prefixes, case-insensitively. Ordinary declarations create or replace a function in the current scope. A qualified call searches only its selected scope; an unqualified call searches outward and skips private functions belonging to ancestor scopes.

<details>
<summary>Function visibility, shadowing, and session lifetime</summary>

```powershell
function Get-Greeting { 'outer' }
& {
    function private:Get-Greeting { 'inner' }
    Get-Greeting           # inner
    & { Get-Greeting }     # outer; the private function is hidden from this child
    function global:Get-SharedGreeting { 'shared' }
}
Get-Greeting               # outer
global:Get-SharedGreeting  # shared
& 'global:Get-SharedGreeting' # shared; call and dot invocation also accept scoped names
```

`local:` declarations stay in the current scope; ordinary function calls and `&` create child scopes, while dot invocation shares its caller's scope. `private:` additionally hides a declaration from child-scope invocation. Redeclaring it without `private:` removes that restriction.

In PSWasm, `script:` and `global:` both select the runtime session root. Functions there survive later executions in the same session; temporary child definitions do not. This does not add module scopes or a Function provider. Scope selection does not capture the defining caller's variables: a function still uses its invocation scope and dynamic parent lookup.

As in native PowerShell, `Get-Command` discovery can list an ancestor's private function even though invocation from a child cannot call it. Scope prefixes apply to script functions, not built-in command names.

</details>

### Parameter Declarations

`param(...)` blocks support typed parameters, default expressions, aliases, and validation attributes. Use `[Parameter(ValueFromPipeline)]` or `[Parameter(ValueFromPipelineByPropertyName)]` to bind incoming records. Primitive types follow the browser-safe cast allowlist.

```powershell
function Read-Score {
    [CmdletBinding()]
    param([ValidateRange(0,100)][int]$Score)
    "Accepted $Score"
}
$inputValues = @{Score='75'}
Read-Score @inputValues                 # Accepted 75
try { Read-Score -Score 101 } catch { $_.FullyQualifiedErrorId }
# ParameterArgumentValidationError,Read-Score
```

Range limits are inclusive. A numeric range validates each element of a typed array. Use `[ValidateCount(1,5)]` to check the number of items in the collection, `[ValidateLength(2,20)]` to check individual string lengths, or `[ValidatePattern('^[A-Z]+$')]` to check their text. Patterns ignore case by default. `[ValidateSet('Dev','Prod',IgnoreCase=$false)]` requests case-sensitive membership.

`[ValidateNotNull()]` accepts an empty string. `[ValidateNotNullOrEmpty()]` rejects empty strings and collections, and `[ValidateNotNullOrWhiteSpace()]` also rejects strings made entirely of whitespace. A caller can catch validation errors and inspect their error ID. An invalid pipeline record can emit an error while later valid records continue into the function's `process` block.

Use `[ValidateScript({ $_ -ge 0 -and $_ % 2 -eq 0 })]` for a rule expressed in PowerShell. Each element is available as `$_` in a child scope. The success output of the predicate determines whether the argument passes. A thrown error is available through the binding exception. Values assigned to a constrained local variable are also validated. For example, assigning `101` to `[ValidateRange(0,100)][int]$Score` leaves its previous value in place.

Validation scripts run under the same browser command and .NET allowlists as the rest of the page. Provider-backed drive checks and trusted-data validation are unavailable in this host. Unknown validation attributes raise an error when binding the function.

Use `[Parameter(Mandatory)]` to require an argument. A missing required argument raises `MissingMandatoryParameter` before defaults or the function body run. A browser session cannot prompt for the value. A mandatory `[string]` rejects an empty string unless it declares `[AllowEmptyString()]`. Typed collections can opt in to an empty collection with `[AllowEmptyCollection()]`. Validation uses the value after parameter type conversion.

Use static parameter sets to offer alternate inputs such as a page number or a page title. An argument name, alias, splat, or positional value can select a set. Mutually exclusive named arguments raise `AmbiguousParameterSet`. Specify `[CmdletBinding(DefaultParameterSetName='ByNumber')]` to choose a default. Inside the function, `$PSCmdlet.ParameterSetName` reports the selected set. Pipeline binding can select a different set for each record. The browser exposes this property through a read-only view. Dynamic parameters and the desktop cmdlet host APIs remain outside the supported surface.

`[CmdletBinding(PositionalBinding=$false)]` disables implicit positions. Parameters with an explicit `Position` still bind in position order. A parameter marked `ValueFromRemainingArguments` collects arguments left over after named and positional binding. Supplying the collector by name binds it explicitly. Any further arguments must bind to another parameter.

Named arguments bind before positional arguments. If two unbound parameters in the same parameter set claim the same position, a positional argument at that position raises `AmbiguousPositionalParameterNoName` before the function body runs. Naming either parameter allows the other to take that position. Invalid input passed to an advanced function by name, by position, or in a splat raises the same parameter conversion error.

```powershell
function Read-Fields {
    [CmdletBinding(PositionalBinding=$false)]
    param($Name, [Parameter(ValueFromRemainingArguments)][string[]]$Fields)
    "$Name/$($Fields -join ',')"
}
Read-Fields a b                 # /a,b
Read-Fields -Name header a b    # header/a,b
```

Parameter declarations must be separated by commas. Newlines and comments can separate types, attributes, names, and default expressions, but do not replace the comma between parameters. Duplicate parameter names are rejected case-insensitively, and malformed declarations are rejected before any script statements run.

A function can declare parameters after its name or in a leading body `param(...)` block. A nonempty signature cannot be combined with a body `param()` block, even when that block is empty. An empty signature can precede a body parameter block.

<details>
<summary>Multiline parameter declarations and ordered type constraints</summary>

```powershell
function Show-Count {
    param(
        [int]
        [Alias('n')]
        $Count = '7'
    )
    "$($Count.GetType().Name):$Count"
}
Show-Count -n '12' # Int32:12

function Show-Converted([string][int]$Value) { $Value }
Show-Converted 1.5          # '2'
Show-Converted -Value '007' # '7'
Show-Converted '007'        # '007'
```

Supported attributes can appear before or after type constraints without removing the parameter type. Multiple type constraints convert from right to left, with the first type defining the final parameter type. Named arguments and explicit defaults apply the conversion chain. Positional binding first accepts an already compatible value, including collection elements that need no conversion; the last example therefore retains its leading zeros. Multiple constraints also remain active on later assignments. All conversions use the browser-safe type allowlist.

</details>

Named script-function calls accept declared aliases and unambiguous parameter-name prefixes. Passing `-Flag Ada` turns the switch on and leaves `Ada` for positional binding. Use `-Flag:$false` to pass an explicit false value. A switch declared with an explicit `Position` can also accept a positional Boolean. Repeated explicit bindings of the same parameter and ambiguous prefixes raise errors.

A `[switch]` parameter retains its `SwitchParameter` type when forwarded through `@PSBoundParameters`. Read `$Flag.IsPresent` or call `$Flag.ToBool()` for its Boolean value. Both an omitted switch with no default and `-Flag:$false` have a false value. `$PSBoundParameters.ContainsKey('Flag')` distinguishes the explicitly supplied argument. `[switch]::Present` gives an enabled switch. `[switch[]]` preserves the element type, and `ConvertTo-Json -Compress` emits `{"IsPresent":false}` for a false switch.

<details>
<summary>Function switches, aliases, splats, and bound parameters</summary>

```powershell
function Show-Binding {
    param([switch]$Flag, [Alias('n')]$Name='default')
    "$Flag|$Name|bound=$($PSBoundParameters.Count)"
}

Show-Binding -Flag Ada             # True|Ada|bound=2
Show-Binding -Flag:$false Ada      # False|Ada|bound=2
Show-Binding -n Ada                # False|Ada|bound=1
Show-Binding -Na Ada               # False|Ada|bound=1
Show-Binding                       # False|default|bound=0
$Options = @{Flag=$false; Name='splat'}
Show-Binding -Name explicit @Options # False|explicit|bound=2
```

`$PSBoundParameters` contains supplied function parameters under their canonical names, including supplied false or null values. Omitted parameters and default values are excluded. In an advanced function, a default expression can already read supplied arguments from this dictionary. For example, `-Verbose:$false` adds a `Verbose` entry whose switch value is false. In a simple function with no matching parameter, `-Verbose` remains in `$args`.

Defaults run in the same scope as the body. Unqualified variable reads can inherit caller values until a local binding exists. Use `$local:Name` to select the invocation's local scope. Defaults in a simple function can still observe an inherited `$PSBoundParameters` before the local dictionary is set. Local assignments made by a default remain visible to the body. Dot invocation evaluates defaults in the caller's scope. Use `@PSBoundParameters` to forward supplied values.

</details>

Built-in switches also preserve positional arguments and honor explicit false values, for example `Get-Variable -ValueOnly Name` and `Sort-Object -Descending:$false Length`.

For built-in variable and object pipeline commands, direct arguments and hashtable splats use the same parameter names and aliases. A named argument overrides the same entry in a splat. A unique prefix works, but `Select-Object -Sk` is ambiguous. Use `-Skip`, `-SkipIndex` or `-SkipLast` explicitly.

A binding error can be caught before a write takes effect.

```powershell
$limit = 7
try {
    Set-Variable -Name limit -Value 9 -Optoin ReadOnly  # Intentional typo
} catch {
    $_.FullyQualifiedErrorId
}
$limit  # 7
```

Commands that collect remaining arguments have different rules. For example, `Write-Output -unknown` can emit the literal text `-unknown`. See [[Browser Commands|Browser-Commands]] for supported options.

The browser-safe call operator `&` invokes a script block or the name of a registered browser command or script function. Script blocks and functions share named, alias, unambiguous prefix, switch, and splat binding. They expose supplied parameters through `$PSBoundParameters` and piped values through `$input`. Basic functions expose extra arguments through `$args`. Advanced functions reject unbound arguments unless a remaining-arguments parameter collects them.

Ordinary function calls and `&` use a child scope: local variable assignments and function definitions are restored on return or error. Output and other streams flow back to the caller. The dot invocation operator `.` runs a script block or script function in the current scope instead. Both operators are language syntax, so they are not listed by `Get-Command`.

#### Capturing a value

Call `.GetNewClosure()` when a callback needs a local value after its defining function returns.

```powershell
function New-CardLabel($title) {
    { param($name) "$title $name" }.GetNewClosure()
}
$label = New-CardLabel 'Selected'
& $label 'Ada'  # Selected Ada
```

Each closure gets its own script scope. Captured variables keep their values when the caller reassigns them. A captured list or dictionary still refers to the same object, so mutations remain visible. Use `$script:` inside the closure for state that persists across calls, or `$global:` to read an explicit global. PSWasm keeps this state in the runtime session without creating a PowerShell module.

You can call a script block with `&$label 'Ada'` or `$label.Invoke('Ada')`. The latter returns a collection. Use `$label.InvokeReturnAsIs('Ada')` for the single value in this example. The dot operator also accepts an adjacent variable such as `.$block`.

<details>
<summary>Call a script block or command by name</summary>

```powershell
$block = { param([switch]$Flag, [Alias('n')]$Name) "$Flag|$Name" }
& $block -Flag -n Ada              # True|Ada
& $block -Flag:$false -Na Grace    # False|Grace
$Options = @{Flag=$false; Name='Lin'}
& $block @Options                 # False|Lin

& 'Write-Output' 'named command'
$CommandName = 'Show-Binding'     # The function defined above
& $CommandName -Name Ada
1..2 | & { param($Scale) foreach ($item in $input) { $item * $Scale } } -Scale 10
```

</details>

A string target is a command name; `& 'Write-Output text'` does not parse or evaluate that string as script text. Neither operator runs files, native executables, or unregistered host commands.

<details>
<summary>Dot invocation and reusable pipeline input</summary>

Dot invocation retains ordinary assignments, bound parameter variables, and functions defined in the caller's scope. Invocation variables (`$args`, `$input`, `$PSBoundParameters`, `$_`, and `$PSItem`) are restored when the call exits, including through `return` or an error.

```powershell
. { param($Name) function Get-Name { $Name }; return } -Name 'browser'
Get-Name # browser: the parameter and function remain available
```

In a basic function or basic script block invoked with `&` or `.`, `$input` is a consumable enumerator. Iteration, string expansion, a `[string]` cast, or `-join` consumes its remaining items. Capture it once as an array when it needs to be reused:

```powershell
function Show-Input {
    $Items = @($input)
    $Items -join ','
    $Items.Count
}
1,2 | Show-Input # 1,2 followed by 2
```

The enumerator also supports `MoveNext()`, `Current`, and `Reset()`. Joining an enumerator uses `$OFS` (a space by default); joining the captured array uses the requested separator.

</details>

<details>
<summary>Return output, captures, and cleanup</summary>

`return` emits its operand's success output and exits the current script, function body, or invoked script block. Earlier output remains. A direct command or pipeline streams its output, while parentheses capture the operand before returning it. Inside a named `begin`, `process`, or `end` block, or a pipeline callback, a return exits that block invocation.

```powershell
function Get-Values {
    'before'
    return Write-Output 1,2 | ForEach-Object { $_ * 10 }
    'unreachable'
}
Get-Values # before, 10, 20
```

`$()` and `@()` do not create a function boundary. When `return` interrupts a scalar `$()` capture, its pending output is forwarded; an interrupted `@()` array capture discards its pending output. For example:

```powershell
function Scalar-Capture { $Ignored = $(1; return 2); 'unreachable' }
function Array-Capture { $Ignored = @(1; return 2); 'unreachable' }
Scalar-Capture # 1, 2
Array-Capture  # No output
```

`finally` runs during a return, but a `return` that would leave the `finally` block is rejected during parsing. A separately defined function or script block has its own return boundary. Parameter-default evaluation also has a local return boundary: output from its `$()` capture supplies the default, and the function body still runs.

```powershell
function Get-Default { param($Value = $(1; return 2)); $Value; 'body' }
Get-Default # 1, 2, body
```

</details>

<!-- pswasm-codepen:05-functions-control-flow -->
<details>
<summary>View lesson 5 preview: Functions &amp; Control Flow</summary>

[![Functions & Control Flow lesson preview](images/codepen/05-functions-control-flow.png)](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-5)

</details>

[Open lesson 5 · Functions & Control Flow in CodePen](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-5).
<!-- /pswasm-codepen:05-functions-control-flow -->

### Pipeline Functions

Use `begin` to initialize state, `process` to handle each incoming record, and `end` to emit a result once the input is exhausted. Each block shares the function's invocation scope. In this example, the binder takes the `Value` property from each object and supplies it as an integer.

```powershell
function Measure-Reading {
    param([Parameter(ValueFromPipelineByPropertyName)][int]$Value)

    begin { $total = 0 }
    process {
        $total += $Value
        "Reading $Value"
    }
    end { "Total $total" }
}

[pscustomobject]@{ Value = 3 }, [pscustomobject]@{ Value = 5 } | Measure-Reading
```

The output is `Reading 3`, `Reading 5`, then `Total 8`. The same lifecycle applies to script blocks invoked with `&` or `.`.

To compute a typed parameter from each input, pass a script block to a named parameter that accepts pipeline input by value or by property name. PowerShell calls this *delay binding*. In this example the function receives the integers `40` and `80`.

```powershell
function Format-ScoreRow {
    param([Parameter(ValueFromPipeline)][int]$Score)
    process { [pscustomobject]@{ Score = $Score; Passed = $Score -ge 60 } }
}

4, 8 | Format-ScoreRow -Score { $_ * 10 } | ConvertTo-Csv -NoTypeInformation
```

```csv
"Score","Passed"
"40","False"
"80","True"
```

The block can also come from a named splat. It sees the current record in `$_` and `$PSItem`. Conversion and validation happen before `process` for that record. An empty pipeline skips the block. Untyped parameters and parameters declared as `[object]`, `[object[]]`, `[scriptblock]` or `[scriptblock[]]` receive the supplied block as a value.

Return a single number for a scalar `[int]` parameter. If the block returns several values, the binding error identifies the parameter and input. Check `$_.FullyQualifiedErrorId` for `ParameterArgumentTransformationError` in a catch block. PSWasm reports its own `System.Object[]` representation in the message. Native PowerShell describes a collection of `PSObject` values and includes assembly details.

<details>
<summary>Pipeline binding, empty input, and early exit</summary>

* `[Parameter(ValueFromPipeline)]` binds the entire record. `[Parameter(ValueFromPipelineByPropertyName)]` matches a property against the parameter name or a declared alias. An explicit argument keeps its value unless it uses delay binding. Binding tries whole-record and property matches with compatible types before trying the same matches with conversion.
* Inside `process`, `$_` and `$PSItem` refer to the current record. A direct call runs `process` once with no input. An empty upstream pipeline skips `process`. Piping an explicit `$null` supplies one record, subject to parameter binding.
* `$input` in a basic function is a consumable enumerator. Advanced functions, enabled by `[CmdletBinding()]` or a parameter's `[Parameter(...)]` attribute, expose reusable input in each phase. A function with a `process` block receives the current record there. With an `end` block alone, or an ordinary body, the function can read all accepted records together.
* An input record that cannot bind to any eligible parameter of an advanced function produces a binding error. By default later records can still bind. Use `-ErrorAction Stop` to terminate on the error.
* If conversion or validation rejects the last record, the function restores the affected pipeline parameters before `end`. A property that bound before another failed can still appear in `$PSBoundParameters`. For a summary of accepted input, collect values in `process`.
* A `return` exits the current block invocation. A downstream command such as `Select-Object -First 1` can stop the producer before its `end` block runs.

The supported lifecycle covers `begin`, `process`, and `end`. The `clean` and `dynamicparam` blocks are outside this subset.

</details>

## Error Handling

Use the error ID and category to decide how a page responds. For example, `try { [int]'bad' } catch { $_.CategoryInfo.Category }` returns `InvalidArgument`. Incrementing a string such as `'03'` raises `OperatorRequiresNumber` in category `InvalidOperation`. Convert input with `[int]` before incrementing. The error record is also available through `$Error[0]` or a merged error stream.

Inside `catch`, `"$_"` and `$_.ToString()` return the error text. If a command supplies a more specific explanation in `$_.ErrorDetails.Message`, that text takes precedence over `$_.Exception.Message`. A typed handler can see the inner exception while `$Error[0]` keeps the original method error.

```powershell
try { [int]::Parse('1.5') }
catch [FormatException] { "Enter a whole number. $_" }
catch [OverflowException] { 'Enter a value in the Int32 range.' }
```

Diagnostic text can vary by host. Multiline messages use the host's line endings. Browser diagnostics for method assignments omit desktop assembly signatures. PSWasm uses an explicit list of accessible members and does not discover .NET property setters through reflection.

Errors such as integer division by zero, a failed primitive cast, a method call on null, or an out-of-range array write end the current statement. Under the default error preference, the error appears on the error stream and execution resumes at the next statement. A failed assignment preserves the prior value. Read `$?` immediately to observe failure. The arithmetic error remains in `$Error` with `SilentlyContinue` or `Ignore`. A surrounding `try` can catch it, and `Stop` can terminate the invocation.

For example, `'{1}' -f 'row'` produces `FormatError` because the format references an argument that was never supplied. An invalid wildcard such as `'row' -like '['` produces a catchable `WildcardPatternException`. An invalid pattern in `switch -Regex` records `InvalidRegularExpression` and ends the switch before its default clause runs.

Errors binding the command line of an advanced function obey the caller's preference. Once the function has bound its command line, a bad pipeline record obeys the function's `-ErrorAction`. With `SilentlyContinue`, later valid records still reach `process`. For an unknown command, PSWasm records `CommandNotFoundException` and identifies the missing name in the browser command registry. The runtime resolves only registered commands and script functions.

The `try` / `catch` / `finally` support follows the browser-safe subset of PowerShell terminating error handling. Typed `catch` clauses select handlers by exception type; an untyped `catch` provides a fallback. Unmatched errors propagate after `finally` runs. Caught errors are available as `$_` / `$PSItem` with fields such as `Message`, `Exception`, and `FullyQualifiedErrorId`.

<details>
<summary>Typed filters, handler order, and supported exception types</summary>

```powershell
try {
    1 / 0
} catch [System.DivideByZeroException], [System.FormatException] {
    "Handled: $($_.Exception.GetType().Name)" # Handled: DivideByZeroException
} catch [System.Exception] {
    'General error handler'
} finally {
    'cleanup'
}
```

A clause can list several comma-separated type filters. Put derived exception types before their base types and an untyped catch last. A later clause already covered by an earlier known type, or any clause after an untyped catch, is rejected during parsing. Repeated or overlapping filters within the same clause are permitted. Newlines may separate `try`, `catch`, filters, and their bodies; semicolons end the statement.

Supported filters include the `System.Exception` hierarchy for arithmetic, argument, conversion, and other allowlisted errors, plus PowerShell types such as `System.Management.Automation.RuntimeException`, `PSInvalidCastException`, `MethodInvocationException`, `CommandNotFoundException`, and `ActionPreferenceStopException` in that namespace. Use qualified names for PowerShell exception types. Common System names also accept their short form, such as `[Exception]` and `[DivideByZeroException]`.

The type set is an explicit browser allowlist. Catch filters do not enable arbitrary assembly loading, exception constructors, or desktop capabilities. Filters such as `[string]` and `[int]` are legal but cannot match an exception; `[object]` matches the common base class. Interface filters do not match through interface implementation.

Unknown filter names are resolved only when the try block raises a terminating error. At that point all filters are resolved before handler selection, including those after an otherwise matching clause. An unavailable type therefore raises a resolution error, and `finally` still runs. A try block that completes successfully does not resolve its unused filters.

Handler selection considers both PowerShell error wrappers and their underlying exception types. For example, division by zero can be handled as `System.DivideByZeroException` or through the applicable PowerShell wrapper/base hierarchy. Selection follows PowerShell's type specificity rules; the wrapper and inner type can lead to different matching clauses.

</details>

`Exception` is a browser-safe data descriptor containing `Message` and `TypeName`. Its allowlisted `.GetType().Name` / `.FullName` and `-is` checks expose the supported exception identity without reflection. Earlier PSWasm versions exposed `Exception` as a type-name string; scripts using that value should now use `$_.Exception.TypeName`. The existing `$_.Message` remains available, and `$_.Exception.Message` follows the familiar PowerShell access pattern. Changing descriptor fields does not change the runtime's trusted exception type or identity.

Caught `Write-Error` failures with `-ErrorAction Stop` or `$ErrorActionPreference = 'Stop'` retain one original record in `$Error`, without first emitting an error-stream record. `$_.Exception.Message` contains the original message. A stopped warning is delivered before control enters `catch`. A stopped `Write-Information` record is available through redirection or `-InformationVariable`. See [[Write commands and streams|Browser-Commands#write-commands-and-streams]] for capture and display behavior.

Bare `throw` rethrows the currently handled error when written inside a `catch`, including functions and script blocks defined there. A function defined outside `catch` does not become a rethrow merely because it is called from one. Nested catches restore the previous error when they exit; a bare throw outside catch, or without an active error, raises `ScriptHalted`.

`throw $_` throws the current error record, while `throw $_.Exception` throws its exception descriptor and chooses the corresponding error ID. A typed catch can expose an inner exception while `$Error[0]` retains the original wrapper. Bare `throw` preserves the original propagation path; explicitly throwing the selected inner record or descriptor can therefore select a different outer handler and add an error-history entry. Catch records are separate wrappers, and records representing the same exception share its identity. `$Error` avoids duplicating the most recent exception, but rethrowing an older error after another error adds it back at the front. Ordinary lookalike hashtables remain values, not error records.

The operand of `throw` can be an expression or pipeline, such as `throw (1 + 2)` or `throw Write-Output 'failed'`. Strings supply the message, arrays join their elements using `$OFS`, and null or no output produces `ScriptHalted`; an empty string or empty array produces an empty message. An error while evaluating the operand takes precedence and discards its partial success output.

```powershell
try {
    try { throw 'boom' } catch { throw }
} catch {
    $_.Exception.Message # boom: the original error survives the rethrow
} finally {
    'cleanup'
}
```

<!-- pswasm-codepen:13-error-handling -->
<details>
<summary>View lesson 13 preview: Catch, Cleanup &amp; Rethrow</summary>

[![Catch, Cleanup & Rethrow lesson preview](images/codepen/13-error-handling.png)](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-13)

</details>

[Open lesson 13 · Catch, Cleanup & Rethrow in CodePen](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-13).
<!-- /pswasm-codepen:13-error-handling -->

### Execution Status

`$?` is read-only status shared across script and pipeline callbacks. It reflects execution success, independently of retained `$Error` history. A standalone `$?` expression observes the preceding value before completing successfully; assigning that value to another variable also succeeds. Command captures preserve their command status. `$()` and `@()` containing statements follow the last executed inner statement; the empty forms `$()` and `@()` succeed.

`&&` and `||` test execution status rather than output truthiness. A successful recovery branch makes the chain successful. A direct error in a pipeline fails that pipeline; nonterminating errors inside an ordinary function or `ForEach-Object` callback do not by themselves fail the outer invocation. Terminating errors still propagate to an enclosing `catch`.

```powershell
Write-Error 'failed' -ErrorAction SilentlyContinue
"before=$?; inside=$($?); after=$?" # before=False; inside=False; after=True
Write-Error 'retry' -ErrorAction SilentlyContinue || 'recovered'
"chain=$?"                        # chain=True; earlier errors remain in $Error
```

## Pipeline Callback Scope

Use `$_` or its alias `$PSItem` for the current callback item. `param($Item)` does not bind that item implicitly; a default such as `param($Item = $_)` can bind it explicitly.

<details>
<summary>Callback parameters, input, and variable scope</summary>

The callback's invocation context determines its input and scope:

| Callback | `$input` | Ordinary variable assignments |
| --- | --- | --- |
| `ForEach-Object` process block or `Where-Object` filter | Reusable array containing the one current item, including a null or array-valued item. | Use the caller's current scope; assignments remain after the callback. |
| `ForEach-Object` begin/end block | Empty array. | Share the caller's scope with the process block. |
| Calculated script expressions in `Select-Object`, `Sort-Object`, `Group-Object`, or `Measure-Object` | Inherit the caller's `$input`; the current item is available through `$_`. | Use a child scope for each evaluation; ordinary assignments do not replace caller variables. |
| Intrinsic `.ForEach({ ... })` or `.Where({ ... })` | Inherit the caller's `$input`. | Use the caller's current scope. |

An inherited `$input` enumerator can still be consumed, so use `$_` to read the current item. Invocation automatic variables are restored after a callback, including on `return` or error; restoring an enumerator reference does not rewind it. `return` ends only the current callback invocation.

```powershell
1,2 | ForEach-Object {
    param($Item = 'default')
    "$Item/$_/$PSItem/$($input -join ',')/$($input -join ',')"
}
# default/1/1/1/1, then default/2/2/2/2

1,2 | Where-Object { param($Minimum = 2) $_ -ge $Minimum } # 2
```

Defaults are evaluated in declaration order on each callback invocation. They can read the current `$_`, earlier bound parameters, and caller values that have not yet been rebound. Omitted typed parameters receive their type's default value, subject to validation.

```powershell
1,2 | ForEach-Object { param($a = $_, $b = $a + 1) "$a/$b" } # 1/2, 2/3
(1,2).ForEach({ param($Scale) $_ * $Scale }, 10)                # 10, 20
```

Additional `.ForEach()` arguments bind callback parameters positionally; remaining arguments are available in `$args`. Without explicit arguments, pipeline callbacks do not receive the item in `$args`. Parameter defaults are excluded from `$PSBoundParameters`.

For callbacks running in the caller's scope, parameters without a `global:` or `script:` qualifier bind in that scope: an existing local retains its final value, a new local is temporary, and an inherited variable is not overwritten merely by binding. Ordinary assignments outside the parameter list remain in the current scope.

A `global:` or `script:` parameter in those caller-scope callbacks targets the session root, but cleanup checks for a same-named variable in the caller's local scope. If none existed, cleanup removes the root target, even if that root variable existed before the callback. Otherwise the updated target remains, and parameter constraints are removed from the caller-local variable.

```powershell
$Total = 0
1,2 | ForEach-Object { $Total += $_ }
$Total # 3

$Total = 0
1,2 | Select-Object @{Name='Value';Expression={ $Total += $_; $Total }} |
    ForEach-Object { $_.Value } # 1, 2: each expression has its own child scope
$Total # 0
```

</details>

## Data and Pipeline Examples

These examples cover variables, pipeline transformations, JSON/CSV conversion, formatting, sorting, and grouping.

Pass several formatting properties as a single comma-separated array, such as `Format-Table Name,Value`. A space between the names supplies an extra positional argument and raises `PositionalParameterNotFound`. The browser renders formatted output as text.

<details>
<summary>Data conversion and pipeline examples</summary>

```powershell
Set-Variable -Name BrowserName -Value 'PSWasm'
Get-Variable BrowserName -ValueOnly
Get-Variable BrowserName | Format-List Name,Value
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
@(@{Name='table-one'; Value=1}, @{Name='table-two'; Value=2}) | Format-Table Name,Value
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

[![JSON & CSV Data lesson preview](images/codepen/06-json-csv-data.png)](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-6)

</details>

[Open lesson 6 · JSON & CSV Data in CodePen](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-6).
<!-- /pswasm-codepen:06-json-csv-data -->
