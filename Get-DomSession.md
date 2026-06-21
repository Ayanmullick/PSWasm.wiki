# Get-DomSession

## Synopsis

Gets PSWasm DOM session handles.

## Syntax

```powershell
Get-DomSession [[-Name] <string[]>]
Get-DomSession [-Id <int[]>]
```

## Description

`Get-DomSession` returns DOM session records created by `New-DomSession`. With no parameters, it returns all current DOM sessions.

Session names are matched case-insensitively and support `*` and `?` wildcard patterns.

## Examples

```powershell
Get-DomSession
```

Gets all current DOM sessions.

```powershell
Get-DomSession Main | Select-Object -ExpandProperty Target
```

Gets the target for the session named `Main`.

```powershell
Get-DomSession -Id $Dom.Id
```

Gets a session by numeric id.

## Parameters

### -Name

Specifies one or more session names or wildcard patterns. This parameter can be supplied positionally.

### -Id

Specifies one or more DOM session ids.

## Inputs

None. Pipeline input is not currently part of the documented contract.

## Outputs

DOM session records with these fields:

* `Id`
* `Name`
* `Target`
* `State`
* `SessionType`

## Related Links

* [[DOM Cmdlets|DOM-Cmdlets]]
* [[New-DomSession]]
* [[Remove-DomSession]]
