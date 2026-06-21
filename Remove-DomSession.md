# Remove-DomSession

## Synopsis

Removes PSWasm DOM session handles.

## Syntax

```powershell
Remove-DomSession [[-Name] <string[]>]
Remove-DomSession [-Id <int[]>]
Remove-DomSession <DomSessionRecord>
```

## Description

`Remove-DomSession` removes existing DOM session records from the current PSWasm runtime session. A session can be selected by name, id, or by passing the session record returned by `New-DomSession` or `Get-DomSession`.

The command is for session record cleanup. It does not remove HTML elements from the page.

## Examples

```powershell
$Dom = New-DomSession -Name Main -Target document
Remove-DomSession $Dom
```

Removes the session represented by `$Dom`.

```powershell
Remove-DomSession -Id 1
```

Removes the DOM session with id `1`.

```powershell
Remove-DomSession Main
```

Removes the DOM session named `Main`.

## Parameters

### -Name

Specifies one or more session names or wildcard patterns. This parameter can be supplied positionally.

### -Id

Specifies one or more DOM session ids.

### DomSessionRecord

Specifies a session record returned by `New-DomSession` or `Get-DomSession`.

## Inputs

None. Pipeline input is not currently part of the documented contract.

## Outputs

None.

## Notes

Current DOM event and storage binding registrations are browser host registrations. `Remove-DomSession` removes the PSWasm session record; it is not an unregister command for event listeners.

## Related Links

* [[DOM Cmdlets|DOM-Cmdlets]]
* [[New-DomSession]]
* [[Get-DomSession]]
* [[Register-DomEvent]]
