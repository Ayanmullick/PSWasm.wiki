# Register-DomEvent

## Synopsis

Registers a PowerShell script block as a browser DOM event handler.

## Syntax

```powershell
Register-DomEvent [-Session <object>] [-Selector] <string> [-Event] <string> [-PreventDefault] [-ScriptBlock] <scriptblock>
Register-DomEvent [-Session <object>] [-Selector] <string> [-Event] <string> [-PreventDefault] [-Action] <scriptblock>
```

## Description

`Register-DomEvent` attaches a browser event listener to an existing DOM element and runs a PowerShell script block when the event fires.

The command is the primary UI binding command for PSWasm static web pages. The HTML remains ordinary static HTML, while the behavior is attached from PowerShell.

## Examples

```powershell
$Dom = New-DomSession -Name Main -Target document

$Registration = Register-DomEvent -Session $Dom -Selector '#demo-form' -Event Submit -PreventDefault -ScriptBlock {
    $Name = Get-DomValue '#name'
    Set-DomText '#status' "Hello $Name"
}
```

Registers a submit handler and prevents the browser's default form navigation.

```powershell
Register-DomEvent -Selector '#refresh' -Event Click -ScriptBlock {
    Set-DomText '#status' 'Refreshing.'
}
```

Registers a click handler.

```powershell
Register-DomEvent -Selector '#demo-form' -Event Submit -PreventDefault -ScriptBlock {
    param($Event)
    Set-DomText '#status' $Event.Type
}
```

Receives the browser-safe event snapshot as the first script block parameter.

## Parameters

### -Session

Specifies a DOM session record, session id, or session name. If omitted, PSWasm uses the first current DOM session when one exists.

### -Selector

Specifies the CSS selector for the element that receives the event listener. This parameter can be supplied positionally.

### -Event

Specifies the DOM event name, such as `Submit`, `Click`, `Input`, or `Change`. The browser host normalizes the event name to lower case.

### -PreventDefault

Calls the browser event's `preventDefault()` before invoking the script block. This is commonly used for form `Submit` handlers.

### -ScriptBlock

Specifies the PowerShell script block to run when the event fires.

### -Action

Specifies the PowerShell script block to run when the event fires. `-Action` is accepted as an alternative to `-ScriptBlock`.

## Inputs

None. Pipeline input is not currently part of the documented contract.

## Outputs

A DOM event registration record with these fields:

* `Id`
* `SessionId`
* `SessionName`
* `Selector`
* `Event`
* `PreventDefault`
* `RegistrationType`

`RegistrationType` is `DomEvent`.

## Notes

Inside the script block, `$EventData` contains a browser-safe event snapshot. The same event data is also available as `$_` and as the first positional script block parameter when declared with `param($Event)`.

The event snapshot includes `Type`, `Target`, `CurrentTarget`, `Value`, and `Values`. For forms, `Values` contains input, select, and textarea values keyed by `name` or `id`.

There is no unregister cmdlet yet. Event registrations live for the current page/runtime lifetime.

## Related Links

* [[DOM Cmdlets|DOM-Cmdlets]]
* [[New-DomSession]]
* [[Get-DomValue]]
* [[Set-DomText]]
* [[Set-DomProperty]]
