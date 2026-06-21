# Register-DomStorageBinding

## Synopsis

Binds DOM element values to browser storage.

## Syntax

```powershell
Register-DomStorageBinding [-Session <object>] [-Storage <Local|Session>] -Map <hashtable> [-Event <string>] [-Property <string>]
Register-DomStorageBinding [-Session <object>] [-Storage <Local|Session>] -Selector <string[]> -Key <string[]> [-Event <string>] [-Property <string>]
```

## Description

`Register-DomStorageBinding` restores existing DOM element values from browser storage and keeps future edits synchronized to storage.

Use `-Map` when binding multiple elements. The hashtable keys are CSS selectors and the values are browser storage keys.

Use `-Selector` and `-Key` for one or more selector/key pairs. Selector and key counts must match.

## Examples

```powershell
$Dom = New-DomSession -Name Main -Target document

$Binding = Register-DomStorageBinding -Session $Dom -Storage Local -Map @{
    '#tenant-id' = 'tenantId'
    '#client-id' = 'clientId'
}
```

Restores the two inputs from local storage when values exist and keeps later input changes synchronized.

```powershell
Register-DomStorageBinding -Session $Dom -Storage Session -Selector '#name' -Key 'sampleName'
```

Binds one input to session storage.

```powershell
Register-DomStorageBinding -Selector '#name','#location' -Key 'sampleName','sampleLocation' -Event Change
```

Binds two inputs and updates storage on `change` events instead of the default `input` event.

## Parameters

### -Session

Specifies a DOM session record, session id, or session name. If omitted, PSWasm uses the first current DOM session when one exists.

### -Storage

Specifies the browser storage area. Valid values are `Local` and `Session`. The default is `Local`.

### -Map

Specifies a non-empty hashtable where each key is a CSS selector and each value is a browser storage key.

### -Selector

Specifies one or more CSS selectors. Use with `-Key`. The number of selectors must match the number of keys.

### -Key

Specifies one or more browser storage keys. Use with `-Selector`. The number of keys must match the number of selectors.

### -Event

Specifies the DOM event that updates browser storage. The default is `Input`.

### -Property

Specifies the DOM property to restore from and save to storage. The default is `Value`.

## Inputs

None. Pipeline input is not currently part of the documented contract.

## Outputs

A DOM storage binding registration record with these fields:

* `Id`
* `SessionId`
* `SessionName`
* `Storage`
* `Map`
* `Event`
* `Property`
* `RegistrationType`

`RegistrationType` is `DomStorageBinding`.

## Notes

Registration first restores stored values into matching elements when values exist. It then attaches event listeners so future edits update browser storage.

Do not bind secrets, tokens, account keys, or password fields to browser storage.

## Related Links

* [[DOM Cmdlets|DOM-Cmdlets]]
* [[New-DomSession]]
* [[Get-DomStorageItem]]
* [[Set-DomStorageItem]]
* [[Remove-DomStorageItem]]
