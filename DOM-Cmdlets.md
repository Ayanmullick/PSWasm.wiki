# DOM Cmdlets

PSWasm DOM cmdlets are browser-host commands for live interaction with an existing static HTML page. They are not copied from the `PowerShell/PowerShell` repository because desktop PowerShell does not include a browser DOM runtime.

The ergonomics are informed by PowerShell Universal's app interaction model, especially script-block event handlers and element read/write commands. The important difference is that PSWasm runs in a static browser page without a PowerShell server process. See the PowerShell Universal interaction documentation: https://docs.powershelluniversal.com/apps/interaction

## Design Goals

* Keep the HTML page usable as ordinary static HTML.
* Let PowerShell bind behavior to existing DOM elements.
* Keep command names PowerShell-shaped and browser-safe.
* Avoid JavaScript for routine PowerShell users beyond importing `app.js`.
* Keep app-specific command sets, such as Azure-specific abstractions, outside the generic runtime.

## Command Surface

The primitive DOM layer is intentionally small. It should bind behavior to existing static HTML, handle events, read and write element state, and persist non-secret browser state. It is not intended to become a full UI framework that creates every control from PowerShell.

The design principle is:

```powershell
Set-DomText      # safe literal display through textContent
Set-DomHtml      # explicit markup rendering through innerHTML
Set-DomProperty  # low-level browser-aware escape hatch
```

The primitive layer is deliberately boring: it handles static HTML that already exists on the page. It does not try to become a component framework, generate every possible control, or hide the browser's safety boundaries. The intended shape is:

```powershell
# Session/context
New-DomSession
Get-DomSession
Remove-DomSession

# Read/write existing HTML
Get-DomValue
Set-DomValue
Get-DomText
Set-DomText
Set-DomHtml

# Escape hatch for browser-aware users
Get-DomProperty
Set-DomProperty

# Events
Register-DomEvent
Unregister-DomEvent

# Browser storage
Get-DomStorageItem
Set-DomStorageItem
Remove-DomStorageItem
Clear-DomStorage
Register-DomStorageBinding
Unregister-DomStorageBinding
```

Current session/context commands:

* [New-DomSession](DOM-Cmdlet-Reference#new-domsession)
* [Get-DomSession](DOM-Cmdlet-Reference#get-domsession)
* [Remove-DomSession](DOM-Cmdlet-Reference#remove-domsession)

Current read/write commands for existing HTML:

* [Get-DomText](DOM-Cmdlet-Reference#get-domtext)
* [Set-DomText](DOM-Cmdlet-Reference#set-domtext)
* [Set-DomHtml](DOM-Cmdlet-Reference#set-domhtml)
* [Get-DomValue](DOM-Cmdlet-Reference#get-domvalue)
* [Set-DomValue](DOM-Cmdlet-Reference#set-domvalue)
* [Get-DomProperty](DOM-Cmdlet-Reference#get-domproperty)
* [Set-DomProperty](DOM-Cmdlet-Reference#set-domproperty)

Current event commands:

* [Register-DomEvent](DOM-Cmdlet-Reference#register-domevent)
* [Unregister-DomEvent](DOM-Cmdlet-Reference#unregister-domevent)

Current browser storage commands:

* [Get-DomStorageItem](DOM-Cmdlet-Reference#get-domstorageitem)
* [Set-DomStorageItem](DOM-Cmdlet-Reference#set-domstorageitem)
* [Remove-DomStorageItem](DOM-Cmdlet-Reference#remove-domstorageitem)
* [Clear-DomStorage](DOM-Cmdlet-Reference#clear-domstorage)
* [Register-DomStorageBinding](DOM-Cmdlet-Reference#register-domstoragebinding)
* [Unregister-DomStorageBinding](DOM-Cmdlet-Reference#unregister-domstoragebinding)

`New-DomSession` creates a browser DOM context handle with `Id`, `Name`, `Target`, `State`, and `SessionType` fields. The interaction and storage commands use the browser host bridge to query, update, and bind matching DOM elements.

The [[DOM Cmdlet Reference|DOM-Cmdlet-Reference]] page uses a PowerShell-style reference shape with syntax, parameters, inputs, outputs, and notes. It is hand-authored for now because these cmdlets are PSWasm-specific and do not have source cmdlet help in Microsoft PowerShell.

## Binding Existing HTML

If the static page already has the form, inputs, status text, and output area, PowerShell only needs to bind behavior:

```powershell
$Dom = New-DomSession -Name Main -Target document

$Registration = Register-DomEvent -Session $Dom -Selector '#query-form' -Event Submit -PreventDefault -ScriptBlock {
    Set-DomProperty '#query-button' Disabled $true
    Set-DomText '#status' 'Running query.'
    Set-DomText '#output' ''

    try {
        $AccountName,$DatabaseName,$ContainerName,$DocumentId,$Key =
            Get-DomValue '#account-name','#database-name','#container-name','#document-id','#cosmos-key'

        # Existing browser-safe PowerShell query logic stays here.

        Set-DomText '#output' $Result
        Set-DomText '#status' 'Query complete.'
    } catch {
        Set-DomText '#output' $_
        Set-DomText '#status' 'Query failed.'
    } finally {
        Set-DomProperty '#query-button' Disabled $false
    }
}
```

The page still imports PSWasm with a normal module script:

```html
<script type="module" src="https://ayanmullick.github.io/PSWasm/app.js?v=latest"></script>
```

<!-- pswasm-codepen:09-browser-dom-interaction -->
<details>
<summary>View lesson 9 preview: Browser DOM Interaction</summary>

[![Browser DOM Interaction lesson preview](images/codepen/09-browser-dom-interaction.png)](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-9)

</details>

[Open lesson 9 · Browser DOM Interaction in CodePen](https://codepen.io/editor/ayanmullick/pen/019f76e7-bd33-7268-8024-cfbd0b365237?show=preview&presentation=true&preview=%2F%23lesson-9).
<!-- /pswasm-codepen:09-browser-dom-interaction -->

## Browser Storage

DOM storage commands expose browser `localStorage` and `sessionStorage` through PowerShell-shaped commands. Storage values are strings, matching browser storage behavior.

Use one-off storage commands when a script wants to read or write a single setting:

```powershell
Set-DomStorageItem -Storage Local -Key 'sampleName' -Value 'PSWasm'
$Name = Get-DomStorageItem -Storage Local -Key 'sampleName'
Remove-DomStorageItem -Storage Local -Key 'sampleName'
Clear-DomStorage -Storage Session
```

Use `Register-DomStorageBinding` when an existing input should restore from browser storage and keep future edits synchronized:

```powershell
$Dom = New-DomSession -Name Main -Target document

$Binding = Register-DomStorageBinding -Session $Dom -Storage Local -Map @{
    '#name'     = 'sampleName'
    '#location' = 'sampleLocation'
}
```

The map uses DOM selectors as keys and storage keys as values. Registration does two things:

1. Reads each storage key and restores the matching element value when a stored value exists.
2. Registers an element event listener, `Input` by default, to keep browser storage updated as the user edits the element.

For a single element, use `-Selector` and `-Key`:

```powershell
Register-DomStorageBinding -Session $Dom -Storage Local -Selector '#name' -Key 'sampleName'
```

Use `-Storage Session` for values that should only live for the current browser tab/session. Use `-Storage Local` for values that should survive browser restarts.

Do not persist secrets, tokens, account keys, or password fields in browser storage.

## Event Flow

Assume the page has a submit button inside a form:

```html
<form id="query-form">
  <button id="query-button" type="submit">Query document</button>
</form>
```

The binding command is:

```powershell
$Registration = Register-DomEvent -Session $Dom -Selector '#query-form' -Event Submit -PreventDefault -ScriptBlock {
    # PowerShell handler
}
```

The runtime flow is:

1. The browser loads the HTML page.
2. `app.js` loads the PSWasm browser host.
3. PSWasm runs inline and external `<script type="pwsh">` scripts.
4. `New-DomSession` creates a PowerShell DOM context handle.
5. `Register-DomEvent` finds `#query-form`, attaches a browser `submit` listener, and stores the PowerShell script block.
6. The user clicks the submit button.
7. The browser raises the form's `submit` event.
8. `-PreventDefault` calls the browser equivalent of `event.preventDefault()` so the form does not reload the page.
9. PSWasm invokes the registered PowerShell script block.
10. `Get-DomValue` reads `.value` from matching form elements.
11. `Set-DomText` writes `textContent` on the target element.
12. `Set-DomProperty` writes a DOM property, such as `disabled`.

## Event Data

Inside a DOM event script block, `$EventData` contains a browser-safe event snapshot. It includes:

* `Type`
* `Target`
* `CurrentTarget`
* `Value`
* `Values`

For forms, `$EventData.Values` contains input, select, and textarea values keyed by `name` or `id`.

```powershell
Register-DomEvent -Session $Dom -Selector '#demo-form' -Event Submit -PreventDefault -ScriptBlock {
    $Name = $EventData.Values.Name
    Set-DomText '#status' "Hello $Name"
}
```

## HTML Generation Is Separate

DOM cmdlets are for runtime interaction. They do not replace HTML report generation.

PowerShell-style report generation is handled separately by browser-safe support for commands such as `ConvertTo-Html`. `ConvertTo-Html` produces strings. `Set-DomHtml` is the separate DOM command that renders those strings into an existing element:

```powershell
$Rows | ConvertTo-Html -Fragment -Property Name,Status | Set-DomHtml '#output'
```

This separation keeps output behavior PowerShell-like while making browser markup rendering explicit. `$Html` by itself writes a string to the PowerShell output stream. `Set-DomHtml` is required when the author wants that string interpreted as markup in the page.

## Safety Boundary

The DOM command bridge uses selectors and a small allowlisted operation set. It does not expose arbitrary browser object reflection, `eval`, native process access, remoting, providers, or desktop host APIs.

`Set-DomHtml` is intentionally separate from `Set-DomText` because interpreted markup is a different safety boundary than literal text. Prefer `Set-DomText` for user-provided text and `Set-DomHtml` for trusted markup or HTML generated by browser-safe commands such as `ConvertTo-Html`, which encodes object values.
