# Set-DomProperty

## Synopsis

Sets a browser DOM property on an existing element.

## Syntax

```powershell
Set-DomProperty [-Selector] <string> [-Property] <string> [-Value] <object>
Set-DomProperty [-Selector] <string> [-Name] <string> [-Value] <object>
```

## Description

`Set-DomProperty` resolves a CSS selector and assigns a browser DOM property on the matching element. Property names are normalized for browser property casing, so `Disabled` maps to `disabled`.

## Examples

```powershell
Set-DomProperty '#query-button' Disabled $true
```

Disables a button by setting its `disabled` property.

```powershell
Set-DomProperty -Selector '#name' -Property Value -Value 'PSWasm'
```

Sets the `value` property of an input element.

## Parameters

### -Selector

Specifies the CSS selector for the target element. This parameter can be supplied positionally.

### -Property

Specifies the DOM property name. This parameter can be supplied positionally.

### -Name

Specifies the DOM property name. `-Name` is accepted as an alternative to `-Property`.

### -Value

Specifies the value to assign to the DOM property. This parameter can be supplied positionally.

## Inputs

None. Pipeline input is not currently part of the documented contract.

## Outputs

None.

## Notes

This command writes DOM properties, not attributes. Use browser property names such as `Value`, `Disabled`, or `Checked`.

## Related Links

* [[DOM Cmdlets|DOM-Cmdlets]]
* [[Set-DomText]]
* [[Register-DomEvent]]
