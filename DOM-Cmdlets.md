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

Session commands:

* [New-DomSession](DOM-Cmdlet-Reference#new-domsession)
* [Get-DomSession](DOM-Cmdlet-Reference#get-domsession)
* [Remove-DomSession](DOM-Cmdlet-Reference#remove-domsession)

Interaction commands:

* [Get-DomText](DOM-Cmdlet-Reference#get-domtext)
* [Set-DomText](DOM-Cmdlet-Reference#set-domtext)
* [Get-DomValue](DOM-Cmdlet-Reference#get-domvalue)
* [Set-DomProperty](DOM-Cmdlet-Reference#set-domproperty)
* [Register-DomEvent](DOM-Cmdlet-Reference#register-domevent)

Storage commands:

* [Get-DomStorageItem](DOM-Cmdlet-Reference#get-domstorageitem)
* [Set-DomStorageItem](DOM-Cmdlet-Reference#set-domstorageitem)
* [Remove-DomStorageItem](DOM-Cmdlet-Reference#remove-domstorageitem)
* [Clear-DomStorage](DOM-Cmdlet-Reference#clear-domstorage)
* [Register-DomStorageBinding](DOM-Cmdlet-Reference#register-domstoragebinding)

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

PowerShell-style report generation should be handled separately by browser-safe support for commands such as `ConvertTo-Html`. A good future shape is:

```powershell
$Html = $Rows | ConvertTo-Html -Fragment -Property Name,Status
Set-DomHtml '#output' $Html
```

For HTML injection scenarios, PSWasm should add a distinct browser-safe command such as `Set-DomHtml` rather than overloading `Set-DomText`.

## Safety Boundary

The DOM command bridge uses selectors and a small allowlisted operation set. It does not expose arbitrary browser object reflection, `eval`, unrestricted script injection, native process access, remoting, providers, or desktop host APIs.
