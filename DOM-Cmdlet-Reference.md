# DOM Cmdlet Reference

This page contains the reference details for PSWasm-specific DOM cmdlets. These cmdlets are documented together so GitHub Wiki does not list each command as a separate top-level page.

See [[DOM Cmdlets|DOM-Cmdlets]] for the conceptual model, browser event flow, storage binding flow, and safety boundary.

<!-- pswasm-codepen:09-browser-dom-interaction-reference -->
[Open lesson 9 · Browser DOM Interaction in CodePen](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-9).
<!-- /pswasm-codepen:09-browser-dom-interaction-reference -->

## Command Index

Session commands:

* [New-DomSession](#new-domsession)
* [Get-DomSession](#get-domsession)
* [Remove-DomSession](#remove-domsession)

Interaction commands:

* [Get-DomText](#get-domtext)
* [Set-DomText](#set-domtext)
* [Set-DomHtml](#set-domhtml)
* [Get-DomValue](#get-domvalue)
* [Set-DomValue](#set-domvalue)
* [Get-DomProperty](#get-domproperty)
* [Set-DomProperty](#set-domproperty)
* [Register-DomEvent](#register-domevent)
* [Unregister-DomEvent](#unregister-domevent)

Storage commands:

* [Get-DomStorageItem](#get-domstorageitem)
* [Set-DomStorageItem](#set-domstorageitem)
* [Remove-DomStorageItem](#remove-domstorageitem)
* [Clear-DomStorage](#clear-domstorage)
* [Register-DomStorageBinding](#register-domstoragebinding)
* [Unregister-DomStorageBinding](#unregister-domstoragebinding)

## New-DomSession

### Synopsis

Creates an in-memory browser DOM session handle.

### Syntax

```powershell
New-DomSession [[-Name] <string>] [[-Target] <string>]
```

### Description

`New-DomSession` creates a lightweight PSWasm DOM context record. Other DOM commands can use that record with `-Session` when registering browser event handlers or browser storage bindings.

The command does not create or load HTML. It identifies the existing browser document or element target that later commands should treat as the logical DOM context.

<details>
<summary>Examples and parameter details for New-DomSession</summary>

### Examples

```powershell
$Dom = New-DomSession -Name Main -Target document
$Dom | Select-Object Id,Name,Target,State,SessionType
```

```powershell
$Dom = New-DomSession Main '#app'
Register-DomEvent -Session $Dom -Selector '#demo-form' -Event Submit -PreventDefault -ScriptBlock {
    Set-DomText '#status' 'Submitted.'
}
```

### Parameters

`-Name` specifies a friendly session name. If omitted, PSWasm creates a name like `DomSession1`.

`-Target` specifies the logical DOM root. If omitted, the target is `document`. Use `document` for the whole page or a CSS selector such as `#app` for an existing element.

### Inputs

None. Pipeline input is not currently part of the documented contract.

### Outputs

A DOM session record with `Id`, `Name`, `Target`, `State`, and `SessionType`. `SessionType` is `Dom`.

</details>

### Notes

The session record is a browser-safe PSWasm record, not a live JavaScript DOM object. Use DOM cmdlets to read, write, and bind elements.

---

## Get-DomSession

### Synopsis

Gets PSWasm DOM session handles.

### Syntax

```powershell
Get-DomSession [[-Name] <string[]>]
Get-DomSession [-Id <int[]>]
```

### Description

`Get-DomSession` returns DOM session records created by `New-DomSession`. With no parameters, it returns all current DOM sessions.

Session names are matched case-insensitively and support `*` and `?` wildcard patterns.

<details>
<summary>Examples and parameter details for Get-DomSession</summary>

### Examples

```powershell
Get-DomSession
Get-DomSession Main | Select-Object -ExpandProperty Target
Get-DomSession -Id $Dom.Id
```

### Parameters

`-Name` specifies one or more session names or wildcard patterns. This parameter can be supplied positionally.

`-Id` specifies one or more DOM session ids.

### Inputs

None. Pipeline input is not currently part of the documented contract.

### Outputs

DOM session records with `Id`, `Name`, `Target`, `State`, and `SessionType`.

</details>

---

## Remove-DomSession

### Synopsis

Removes PSWasm DOM session handles.

### Syntax

```powershell
Remove-DomSession [[-Name] <string[]>]
Remove-DomSession [-Id <int[]>]
Remove-DomSession <DomSessionRecord>
```

### Description

`Remove-DomSession` removes existing DOM session records from the current PSWasm runtime session. A session can be selected by name, id, or by passing the session record returned by `New-DomSession` or `Get-DomSession`.

The command is for session record cleanup. It does not remove HTML elements from the page.

<details>
<summary>Examples and parameter details for Remove-DomSession</summary>

### Examples

```powershell
$Dom = New-DomSession -Name Main -Target document
Remove-DomSession $Dom

Remove-DomSession -Id 1
Remove-DomSession Main
```

### Parameters

`-Name` specifies one or more session names or wildcard patterns. This parameter can be supplied positionally.

`-Id` specifies one or more DOM session ids.

`DomSessionRecord` specifies a session record returned by `New-DomSession` or `Get-DomSession`.

### Inputs

None. Pipeline input is not currently part of the documented contract.

### Outputs

None.

</details>

### Notes

Current DOM event and storage binding registrations are browser host registrations. `Remove-DomSession` removes the PSWasm session record; it is not an unregister command for event listeners.

---

## Get-DomText

### Synopsis

Gets text content from existing DOM elements.

### Syntax

```powershell
Get-DomText [-Selector] <string[]>
```

### Description

`Get-DomText` resolves each CSS selector and returns the matching element's `textContent`. The selector `document` refers to the document element.

<details>
<summary>Examples and parameter details for Get-DomText</summary>

### Examples

```powershell
Get-DomText '#status'
$Status,$Output = Get-DomText '#status','#output'
```

### Parameters

`-Selector` specifies one or more CSS selectors. This parameter can be supplied positionally.

### Inputs

None. Pipeline input is not currently part of the documented contract.

### Outputs

String values containing each matching element's text content.

</details>

### Notes

This command requires a browser DOM host. It fails in runtimes that were created without DOM host support.

---

## Set-DomText

### Synopsis

Sets text content on an existing DOM element.

### Syntax

```powershell
Set-DomText [-Selector] <string> [-Text] <object>
```

### Description

`Set-DomText` resolves a CSS selector and assigns the value to the matching element's `textContent`. The value is formatted as text and is not interpreted as HTML.

<details>
<summary>Examples and parameter details for Set-DomText</summary>

### Examples

```powershell
Set-DomText '#status' 'Ready.'

try {
    Set-DomText '#output' $Result
} catch {
    Set-DomText '#output' $_
}
```

### Parameters

`-Selector` specifies the CSS selector for the target element. This parameter can be supplied positionally.

`-Text` specifies the value to write to `textContent`. This parameter can be supplied positionally.

### Inputs

None. Pipeline input is not currently part of the documented contract.

### Outputs

None.

</details>

### Notes

Use `Set-DomText` for safe text output. It does not inject HTML or run script.

---

## Set-DomHtml

### Synopsis

Sets HTML markup on an existing DOM element.

### Syntax

```powershell
Set-DomHtml [-Selector] <string> [-Html] <object>
<object> | Set-DomHtml [-Selector] <string>
```

### Description

`Set-DomHtml` resolves a CSS selector and assigns the value to the matching element's `innerHTML`. It is the explicit markup-rendering command for PSWasm DOM interaction.

Use `Set-DomText` for safe literal text display. Use `Set-DomHtml` only when the value is trusted markup or generated by browser-safe formatting such as `ConvertTo-Html`.

<details>
<summary>Examples and parameter details for Set-DomHtml</summary>

### Examples

```powershell
$Rows | ConvertTo-Html -Fragment -Property Id,Name,Status | Set-DomHtml '#output'
```

```powershell
$Html = '<strong>Ready</strong>'
Set-DomHtml '#status' $Html
```

### Parameters

`-Selector` specifies the CSS selector for the target element. This parameter can be supplied positionally.

`-Html` specifies the markup to assign to `innerHTML`. This parameter can be supplied positionally. When omitted, pipeline input is joined with line breaks and used as the markup.

### Inputs

Objects or strings. Pipeline input is formatted as text and joined with line breaks before assigning `innerHTML`.

### Outputs

None.

</details>

### Notes

`Set-DomHtml` does not sanitize arbitrary markup. Prefer `ConvertTo-Html` for object data because it HTML-encodes table cell values.

---

## Get-DomValue

### Synopsis

Gets values from existing DOM form elements.

### Syntax

```powershell
Get-DomValue [-Selector] <string[]>
```

### Description

`Get-DomValue` resolves each CSS selector and returns the matching element's `value` property when it exists. For elements without a `value` property, it returns `textContent`.

<details>
<summary>Examples and parameter details for Get-DomValue</summary>

### Examples

```powershell
$Name = Get-DomValue '#name'
$Tenant,$ClientId = Get-DomValue '#tenant-id','#client-id'

Register-DomEvent -Selector '#demo-form' -Event Submit -PreventDefault -ScriptBlock {
    $Name = Get-DomValue '#name'
    Set-DomText '#status' "Hello $Name"
}
```

### Parameters

`-Selector` specifies one or more CSS selectors. This parameter can be supplied positionally.

### Inputs

None. Pipeline input is not currently part of the documented contract.

### Outputs

String values from matching DOM elements.

</details>

---

## Set-DomValue

### Synopsis

Sets the value property on an existing DOM form element.

### Syntax

```powershell
Set-DomValue [-Selector] <string> [-Value] <object>
<object> | Set-DomValue [-Selector] <string>
```

### Description

`Set-DomValue` resolves a CSS selector and assigns the value to the matching element's `value` property. It is the PowerShell-shaped convenience command for updating existing inputs, textareas, and other value-bearing elements.

For non-form properties or browser-specific property names, use `Set-DomProperty`.

<details>
<summary>Examples and parameter details for Set-DomValue</summary>

### Examples

```powershell
Set-DomValue '#name' 'PSWasm'
```

```powershell
'NorthCentralUS' | Set-DomValue '#location'
```

### Parameters

`-Selector` specifies the CSS selector for the target element. This parameter can be supplied positionally.

`-Value` specifies the value to write to the element's `value` property. This parameter can be supplied positionally. When omitted, pipeline input is joined with line breaks and used as the value.

### Inputs

Objects or strings. Pipeline input is formatted as text and joined with line breaks before assigning the value.

### Outputs

None.

</details>

### Notes

`Set-DomValue` maps to the same browser property that `Get-DomValue` reads first. It does not set text content or HTML markup.

---

## Get-DomProperty

### Synopsis

Gets a browser DOM property from an existing element.

### Syntax

```powershell
Get-DomProperty [-Selector] <string> [-Property] <string>
Get-DomProperty [-Selector] <string> [-Name] <string>
```

### Description

`Get-DomProperty` resolves a CSS selector and returns a browser DOM property from the matching element. Property names are normalized for browser property casing, so `Value` maps to `value` and `Disabled` maps to `disabled`.

Use `Get-DomValue` or `Get-DomText` for the common form-value and text-content cases. Use `Get-DomProperty` as the low-level browser-aware read escape hatch.

<details>
<summary>Examples and parameter details for Get-DomProperty</summary>

### Examples

```powershell
$Value = Get-DomProperty '#name' Value
$Disabled = Get-DomProperty '#query-button' Disabled
```

### Parameters

`-Selector` specifies the CSS selector for the target element. This parameter can be supplied positionally.

`-Property` specifies the DOM property name. This parameter can be supplied positionally.

`-Name` specifies the DOM property name. `-Name` is accepted as an alternative to `-Property`.

### Inputs

None. Pipeline input is not currently part of the documented contract.

### Outputs

The browser-safe value of the requested DOM property.

</details>

### Notes

This command reads DOM properties, not attributes. It requires a browser DOM host.

---

## Set-DomProperty

### Synopsis

Sets a browser DOM property on an existing element.

### Syntax

```powershell
Set-DomProperty [-Selector] <string> [-Property] <string> [-Value] <object>
Set-DomProperty [-Selector] <string> [-Name] <string> [-Value] <object>
```

### Description

`Set-DomProperty` resolves a CSS selector and assigns a browser DOM property on the matching element. Property names are normalized for browser property casing, so `Disabled` maps to `disabled`.

<details>
<summary>Examples and parameter details for Set-DomProperty</summary>

### Examples

```powershell
Set-DomProperty '#query-button' Disabled $true
Set-DomProperty -Selector '#name' -Property Value -Value 'PSWasm'
```

### Parameters

`-Selector` specifies the CSS selector for the target element. This parameter can be supplied positionally.

`-Property` specifies the DOM property name. This parameter can be supplied positionally.

`-Name` specifies the DOM property name. `-Name` is accepted as an alternative to `-Property`.

`-Value` specifies the value to assign to the DOM property. This parameter can be supplied positionally.

### Inputs

None. Pipeline input is not currently part of the documented contract.

### Outputs

None.

</details>

### Notes

This command writes DOM properties, not attributes. Use browser property names such as `Value`, `Disabled`, or `Checked`.

---

## Register-DomEvent

### Synopsis

Registers a PowerShell script block as a browser DOM event handler.

### Syntax

```powershell
Register-DomEvent [-Session <object>] [-Selector] <string> [-Event] <string> [-PreventDefault] [-ScriptBlock] <scriptblock>
Register-DomEvent [-Session <object>] [-Selector] <string> [-Event] <string> [-PreventDefault] [-Action] <scriptblock>
```

### Description

`Register-DomEvent` attaches a browser event listener to an existing DOM element and runs a PowerShell script block when the event fires.

The command is the primary UI binding command for PSWasm static web pages. The HTML remains ordinary static HTML, while the behavior is attached from PowerShell.

<details>
<summary>Examples and parameter details for Register-DomEvent</summary>

### Examples

```powershell
$Dom = New-DomSession -Name Main -Target document

$Registration = Register-DomEvent -Session $Dom -Selector '#demo-form' -Event Submit -PreventDefault -ScriptBlock {
    $Name = Get-DomValue '#name'
    Set-DomText '#status' "Hello $Name"
}
```

```powershell
Register-DomEvent -Selector '#refresh' -Event Click -ScriptBlock {
    Set-DomText '#status' 'Refreshing.'
}
```

```powershell
Register-DomEvent -Selector '#demo-form' -Event Submit -PreventDefault -ScriptBlock {
    param($Event)
    Set-DomText '#status' $Event.Type
}
```

### Parameters

`-Session` specifies a DOM session record, session id, or session name. If omitted, PSWasm uses the first current DOM session when one exists.

`-Selector` specifies the CSS selector for the element that receives the event listener. This parameter can be supplied positionally.

`-Event` specifies the DOM event name, such as `Submit`, `Click`, `Input`, or `Change`. The browser host normalizes the event name to lower case.

`-PreventDefault` calls the browser event's `preventDefault()` before invoking the script block. This is commonly used for form `Submit` handlers.

`-ScriptBlock` specifies the PowerShell script block to run when the event fires.

`-Action` specifies the PowerShell script block to run when the event fires. `-Action` is accepted as an alternative to `-ScriptBlock`.

### Inputs

None. Pipeline input is not currently part of the documented contract.

### Outputs

A DOM event registration record with `Id`, `SessionId`, `SessionName`, `Selector`, `Event`, `PreventDefault`, and `RegistrationType`. `RegistrationType` is `DomEvent`.

</details>

### Notes

Inside the script block, `$EventData` contains a browser-safe event snapshot. The same event data is also available as `$_` and as the first positional script block parameter when declared with `param($Event)`.

The event snapshot includes `Type`, `Target`, `CurrentTarget`, `Value`, and `Values`. For forms, `Values` contains input, select, and textarea values keyed by `name` or `id`.

---

## Unregister-DomEvent

### Synopsis

Unregisters browser DOM event handlers that were registered from PowerShell.

### Syntax

```powershell
Unregister-DomEvent [-Id] <int[]>
Unregister-DomEvent <DomEventRegistrationRecord>
```

### Description

`Unregister-DomEvent` removes event listeners created by `Register-DomEvent`. Select a registration by id or pass the registration record returned by `Register-DomEvent`.

This command is useful when a page rebinds behavior in a long-lived runtime session and should remove an earlier handler before adding another one.

<details>
<summary>Examples and parameter details for Unregister-DomEvent</summary>

### Examples

```powershell
$Registration = Register-DomEvent -Selector '#refresh' -Event Click -ScriptBlock {
    Set-DomText '#status' 'Refreshing.'
}

Unregister-DomEvent $Registration
```

```powershell
Unregister-DomEvent -Id 3
```

### Parameters

`-Id` specifies one or more DOM event registration ids.

`DomEventRegistrationRecord` specifies a registration record returned by `Register-DomEvent`.

### Inputs

None. Pipeline input is not currently part of the documented contract.

### Outputs

None.

</details>

### Notes

Unregistering an event registration removes the browser listener from the current page/runtime. It does not remove the DOM element itself.

---

## Get-DomStorageItem

### Synopsis

Gets values from browser storage.

### Syntax

```powershell
Get-DomStorageItem [-Storage <Local|Session>] [-Key] <string[]>
```

### Description

`Get-DomStorageItem` reads string values from browser `localStorage` or `sessionStorage`. By default, it reads from local storage.

Missing keys produce no output.

<details>
<summary>Examples and parameter details for Get-DomStorageItem</summary>

### Examples

```powershell
$Tenant = Get-DomStorageItem -Storage Local -Key 'tenantId'
$First,$Second = Get-DomStorageItem -Storage Session -Key 'first','second'
```

### Parameters

`-Storage` specifies the browser storage area. Valid values are `Local` and `Session`. The default is `Local`.

`-Key` specifies one or more storage keys. This parameter can be supplied positionally.

### Inputs

None. Pipeline input is not currently part of the documented contract.

### Outputs

String values for keys that exist.

</details>

### Notes

Browser storage values are strings. Do not store secrets, tokens, account keys, or password values in browser storage.

---

## Set-DomStorageItem

### Synopsis

Sets a value in browser storage.

### Syntax

```powershell
Set-DomStorageItem [-Storage <Local|Session>] [-Key] <string> [-Value] <object>
```

### Description

`Set-DomStorageItem` writes a string value to browser `localStorage` or `sessionStorage`. By default, it writes to local storage.

<details>
<summary>Examples and parameter details for Set-DomStorageItem</summary>

### Examples

```powershell
Set-DomStorageItem -Storage Local -Key 'sampleName' -Value 'PSWasm'
Set-DomStorageItem -Storage Session 'currentTabOnly' 'true'
```

### Parameters

`-Storage` specifies the browser storage area. Valid values are `Local` and `Session`. The default is `Local`.

`-Key` specifies the storage key. This parameter can be supplied positionally.

`-Value` specifies the value to store. The value is formatted as a string. This parameter can be supplied positionally.

### Inputs

None. Pipeline input is not currently part of the documented contract.

### Outputs

None.

</details>

### Notes

Browser storage values are origin-scoped strings. Do not store secrets, tokens, account keys, or password values in browser storage.

---

## Remove-DomStorageItem

### Synopsis

Removes values from browser storage.

### Syntax

```powershell
Remove-DomStorageItem [-Storage <Local|Session>] [-Key] <string[]>
```

### Description

`Remove-DomStorageItem` removes one or more keys from browser `localStorage` or `sessionStorage`. By default, it removes from local storage.

<details>
<summary>Examples and parameter details for Remove-DomStorageItem</summary>

### Examples

```powershell
Remove-DomStorageItem -Storage Local -Key 'tenantId'
Remove-DomStorageItem -Storage Session -Key 'first','second'
```

### Parameters

`-Storage` specifies the browser storage area. Valid values are `Local` and `Session`. The default is `Local`.

`-Key` specifies one or more storage keys. This parameter can be supplied positionally.

### Inputs

None. Pipeline input is not currently part of the documented contract.

### Outputs

None.

</details>

---

## Clear-DomStorage

### Synopsis

Clears a browser storage area.

### Syntax

```powershell
Clear-DomStorage [-Storage <Local|Session>]
```

### Description

`Clear-DomStorage` clears browser `localStorage` or `sessionStorage` for the current page origin. By default, it clears local storage.

<details>
<summary>Examples and parameter details for Clear-DomStorage</summary>

### Examples

```powershell
Clear-DomStorage -Storage Session
Clear-DomStorage
```

### Parameters

`-Storage` specifies the browser storage area. Valid values are `Local` and `Session`. The default is `Local`.

### Inputs

None. Pipeline input is not currently part of the documented contract.

### Outputs

None.

</details>

### Notes

This command clears the selected browser storage area for the current origin, not only keys created by PSWasm. Prefer `Remove-DomStorageItem` when removing a known key.

---

## Register-DomStorageBinding

### Synopsis

Binds DOM element values to browser storage.

### Syntax

```powershell
Register-DomStorageBinding [-Session <object>] [-Storage <Local|Session>] -Map <hashtable> [-Event <string>] [-Property <string>]
Register-DomStorageBinding [-Session <object>] [-Storage <Local|Session>] -Selector <string[]> -Key <string[]> [-Event <string>] [-Property <string>]
```

### Description

`Register-DomStorageBinding` restores existing DOM element values from browser storage and keeps future edits synchronized to storage.

Use `-Map` when binding multiple elements. The hashtable keys are CSS selectors and the values are browser storage keys.

Use `-Selector` and `-Key` for one or more selector/key pairs. Selector and key counts must match.

<details>
<summary>Examples and parameter details for Register-DomStorageBinding</summary>

### Examples

```powershell
$Dom = New-DomSession -Name Main -Target document

$Binding = Register-DomStorageBinding -Session $Dom -Storage Local -Map @{
    '#tenant-id' = 'tenantId'
    '#client-id' = 'clientId'
}
```

```powershell
Register-DomStorageBinding -Session $Dom -Storage Session -Selector '#name' -Key 'sampleName'
Register-DomStorageBinding -Selector '#name','#location' -Key 'sampleName','sampleLocation' -Event Change
```

### Parameters

`-Session` specifies a DOM session record, session id, or session name. If omitted, PSWasm uses the first current DOM session when one exists.

`-Storage` specifies the browser storage area. Valid values are `Local` and `Session`. The default is `Local`.

`-Map` specifies a non-empty hashtable where each key is a CSS selector and each value is a browser storage key.

`-Selector` specifies one or more CSS selectors. Use with `-Key`. The number of selectors must match the number of keys.

`-Key` specifies one or more browser storage keys. Use with `-Selector`. The number of keys must match the number of selectors.

`-Event` specifies the DOM event that updates browser storage. The default is `Input`.

`-Property` specifies the DOM property to restore from and save to storage. The default is `Value`.

### Inputs

None. Pipeline input is not currently part of the documented contract.

### Outputs

A DOM storage binding registration record with `Id`, `SessionId`, `SessionName`, `Storage`, `Map`, `Event`, `Property`, and `RegistrationType`. `RegistrationType` is `DomStorageBinding`.

</details>

### Notes

Registration first restores stored values into matching elements when values exist. It then attaches event listeners so future edits update browser storage.

Do not bind secrets, tokens, account keys, or password fields to browser storage.

---

## Unregister-DomStorageBinding

### Synopsis

Unregisters DOM-to-browser-storage bindings.

### Syntax

```powershell
Unregister-DomStorageBinding [-Id] <int[]>
Unregister-DomStorageBinding <DomStorageBindingRegistrationRecord>
```

### Description

`Unregister-DomStorageBinding` removes browser event listeners created by `Register-DomStorageBinding`. Select a binding by id or pass the registration record returned by `Register-DomStorageBinding`.

The command stops future DOM edits from being written to browser storage for that binding. It does not remove existing browser storage keys.

<details>
<summary>Examples and parameter details for Unregister-DomStorageBinding</summary>

### Examples

```powershell
$Binding = Register-DomStorageBinding -Storage Local -Selector '#name' -Key 'sampleName'
Unregister-DomStorageBinding $Binding
```

```powershell
Unregister-DomStorageBinding -Id 4
Remove-DomStorageItem -Storage Local -Key 'sampleName'
```

### Parameters

`-Id` specifies one or more DOM storage binding registration ids.

`DomStorageBindingRegistrationRecord` specifies a registration record returned by `Register-DomStorageBinding`.

### Inputs

None. Pipeline input is not currently part of the documented contract.

### Outputs

None.

</details>

### Notes

Use `Remove-DomStorageItem` to remove stored values. Use `Unregister-DomStorageBinding` to remove the ongoing listener that keeps DOM values synchronized to storage.

---
