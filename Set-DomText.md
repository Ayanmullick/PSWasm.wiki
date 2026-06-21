# Set-DomText

## Synopsis

Sets text content on an existing DOM element.

## Syntax

```powershell
Set-DomText [-Selector] <string> [-Text] <object>
```

## Description

`Set-DomText` resolves a CSS selector and assigns the value to the matching element's `textContent`. The value is formatted as text and is not interpreted as HTML.

## Examples

```powershell
Set-DomText '#status' 'Ready.'
```

Sets a status element's visible text.

```powershell
try {
    Set-DomText '#output' $Result
} catch {
    Set-DomText '#output' $_
}
```

Writes command output or an error record to an output element as text.

## Parameters

### -Selector

Specifies the CSS selector for the target element. This parameter can be supplied positionally.

### -Text

Specifies the value to write to `textContent`. This parameter can be supplied positionally.

## Inputs

None. Pipeline input is not currently part of the documented contract.

## Outputs

None.

## Notes

Use `Set-DomText` for safe text output. It does not inject HTML or run script.

## Related Links

* [[DOM Cmdlets|DOM-Cmdlets]]
* [[Get-DomText]]
* [[Set-DomProperty]]
