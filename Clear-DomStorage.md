# Clear-DomStorage

## Synopsis

Clears a browser storage area.

## Syntax

```powershell
Clear-DomStorage [-Storage <Local|Session>]
```

## Description

`Clear-DomStorage` clears browser `localStorage` or `sessionStorage` for the current page origin. By default, it clears local storage.

## Examples

```powershell
Clear-DomStorage -Storage Session
```

Clears session storage for the current page origin.

```powershell
Clear-DomStorage
```

Clears local storage for the current page origin.

## Parameters

### -Storage

Specifies the browser storage area. Valid values are `Local` and `Session`. The default is `Local`.

## Inputs

None. Pipeline input is not currently part of the documented contract.

## Outputs

None.

## Notes

This command clears the selected browser storage area for the current origin, not only keys created by PSWasm. Prefer `Remove-DomStorageItem` when removing a known key.

## Related Links

* [[DOM Cmdlets|DOM-Cmdlets]]
* [[Get-DomStorageItem]]
* [[Set-DomStorageItem]]
* [[Remove-DomStorageItem]]
