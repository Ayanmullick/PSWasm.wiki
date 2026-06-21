# Set-DomStorageItem

## Synopsis

Sets a value in browser storage.

## Syntax

```powershell
Set-DomStorageItem [-Storage <Local|Session>] [-Key] <string> [-Value] <object>
```

## Description

`Set-DomStorageItem` writes a string value to browser `localStorage` or `sessionStorage`. By default, it writes to local storage.

## Examples

```powershell
Set-DomStorageItem -Storage Local -Key 'sampleName' -Value 'PSWasm'
```

Writes a value to local storage.

```powershell
Set-DomStorageItem -Storage Session 'currentTabOnly' 'true'
```

Writes a value to session storage.

## Parameters

### -Storage

Specifies the browser storage area. Valid values are `Local` and `Session`. The default is `Local`.

### -Key

Specifies the storage key. This parameter can be supplied positionally.

### -Value

Specifies the value to store. The value is formatted as a string. This parameter can be supplied positionally.

## Inputs

None. Pipeline input is not currently part of the documented contract.

## Outputs

None.

## Notes

Browser storage values are origin-scoped strings. Do not store secrets, tokens, account keys, or password values in browser storage.

## Related Links

* [[DOM Cmdlets|DOM-Cmdlets]]
* [[Get-DomStorageItem]]
* [[Remove-DomStorageItem]]
* [[Register-DomStorageBinding]]
