# Get-DomStorageItem

## Synopsis

Gets values from browser storage.

## Syntax

```powershell
Get-DomStorageItem [-Storage <Local|Session>] [-Key] <string[]>
```

## Description

`Get-DomStorageItem` reads string values from browser `localStorage` or `sessionStorage`. By default, it reads from local storage.

Missing keys produce no output.

## Examples

```powershell
$Tenant = Get-DomStorageItem -Storage Local -Key 'tenantId'
```

Gets a value from local storage.

```powershell
$First,$Second = Get-DomStorageItem -Storage Session -Key 'first','second'
```

Gets multiple values from session storage in key order when they exist.

## Parameters

### -Storage

Specifies the browser storage area. Valid values are `Local` and `Session`. The default is `Local`.

### -Key

Specifies one or more storage keys. This parameter can be supplied positionally.

## Inputs

None. Pipeline input is not currently part of the documented contract.

## Outputs

String values for keys that exist.

## Notes

Browser storage values are strings. Do not store secrets, tokens, account keys, or password values in browser storage.

## Related Links

* [[DOM Cmdlets|DOM-Cmdlets]]
* [[Set-DomStorageItem]]
* [[Remove-DomStorageItem]]
* [[Clear-DomStorage]]
* [[Register-DomStorageBinding]]
