# Remove-DomStorageItem

## Synopsis

Removes values from browser storage.

## Syntax

```powershell
Remove-DomStorageItem [-Storage <Local|Session>] [-Key] <string[]>
```

## Description

`Remove-DomStorageItem` removes one or more keys from browser `localStorage` or `sessionStorage`. By default, it removes from local storage.

## Examples

```powershell
Remove-DomStorageItem -Storage Local -Key 'tenantId'
```

Removes a single key from local storage.

```powershell
Remove-DomStorageItem -Storage Session -Key 'first','second'
```

Removes multiple keys from session storage.

## Parameters

### -Storage

Specifies the browser storage area. Valid values are `Local` and `Session`. The default is `Local`.

### -Key

Specifies one or more storage keys. This parameter can be supplied positionally.

## Inputs

None. Pipeline input is not currently part of the documented contract.

## Outputs

None.

## Related Links

* [[DOM Cmdlets|DOM-Cmdlets]]
* [[Get-DomStorageItem]]
* [[Set-DomStorageItem]]
* [[Clear-DomStorage]]
