# Get-DomValue

## Synopsis

Gets values from existing DOM form elements.

## Syntax

```powershell
Get-DomValue [-Selector] <string[]>
```

## Description

`Get-DomValue` resolves each CSS selector and returns the matching element's `value` property when it exists. For elements without a `value` property, it returns `textContent`.

## Examples

```powershell
$Name = Get-DomValue '#name'
```

Gets the value of a text box.

```powershell
$Tenant,$ClientId = Get-DomValue '#tenant-id','#client-id'
```

Gets multiple input values in selector order.

```powershell
Register-DomEvent -Selector '#demo-form' -Event Submit -PreventDefault -ScriptBlock {
    $Name = Get-DomValue '#name'
    Set-DomText '#status' "Hello $Name"
}
```

Reads a value from a form inside a DOM event handler.

## Parameters

### -Selector

Specifies one or more CSS selectors. This parameter can be supplied positionally.

## Inputs

None. Pipeline input is not currently part of the documented contract.

## Outputs

String values from matching DOM elements.

## Related Links

* [[DOM Cmdlets|DOM-Cmdlets]]
* [[Get-DomText]]
* [[Register-DomEvent]]
* [[Register-DomStorageBinding]]
