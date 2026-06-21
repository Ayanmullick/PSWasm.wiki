# Get-DomText

## Synopsis

Gets text content from existing DOM elements.

## Syntax

```powershell
Get-DomText [-Selector] <string[]>
```

## Description

`Get-DomText` resolves each CSS selector and returns the matching element's `textContent`. The selector `document` refers to the document element.

## Examples

```powershell
Get-DomText '#status'
```

Gets the text content of the element with id `status`.

```powershell
$Status,$Output = Get-DomText '#status','#output'
```

Gets text from two elements in selector order.

## Parameters

### -Selector

Specifies one or more CSS selectors. This parameter can be supplied positionally.

## Inputs

None. Pipeline input is not currently part of the documented contract.

## Outputs

String values containing each matching element's text content.

## Notes

This command requires a browser DOM host. It fails in runtimes that were created without DOM host support.

## Related Links

* [[DOM Cmdlets|DOM-Cmdlets]]
* [[Set-DomText]]
* [[Get-DomValue]]
