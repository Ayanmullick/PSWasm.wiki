# New-DomSession

## Synopsis

Creates an in-memory browser DOM session handle.

## Syntax

```powershell
New-DomSession [[-Name] <string>] [[-Target] <string>]
```

## Description

`New-DomSession` creates a lightweight PSWasm DOM context record. Other DOM commands can use that record with `-Session` when registering browser event handlers or browser storage bindings.

The command does not create or load HTML. It identifies the existing browser document or element target that later commands should treat as the logical DOM context.

## Examples

```powershell
$Dom = New-DomSession -Name Main -Target document
$Dom | Select-Object Id,Name,Target,State,SessionType
```

Creates a session named `Main` rooted at the browser `document`.

```powershell
$Dom = New-DomSession Main '#app'
Register-DomEvent -Session $Dom -Selector '#demo-form' -Event Submit -PreventDefault -ScriptBlock {
    Set-DomText '#status' 'Submitted.'
}
```

Creates a session and uses it when registering a form submit handler.

## Parameters

### -Name

Specifies a friendly session name. If omitted, PSWasm creates a name like `DomSession1`.

### -Target

Specifies the logical DOM root. If omitted, the target is `document`. Use `document` for the whole page or a CSS selector such as `#app` for an existing element.

## Inputs

None. Pipeline input is not currently part of the documented contract.

## Outputs

A DOM session record with these fields:

* `Id`
* `Name`
* `Target`
* `State`
* `SessionType`

`SessionType` is `Dom`.

## Notes

The session record is a browser-safe PSWasm record, not a live JavaScript DOM object. Use DOM cmdlets to read, write, and bind elements.

## Related Links

* [[DOM Cmdlets|DOM-Cmdlets]]
* [[Get-DomSession]]
* [[Remove-DomSession]]
* [[Register-DomEvent]]
* [[Register-DomStorageBinding]]
