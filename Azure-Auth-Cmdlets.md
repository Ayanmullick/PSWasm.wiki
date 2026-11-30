# Azure Auth Cmdlets

PSWasm includes a browser-safe subset of Az-style authentication commands for static web apps that need Microsoft Entra user-delegated access tokens.

This is not managed identity support. Browser static apps cannot use a managed identity directly because there is no trusted server-side identity boundary in the user's browser. The implemented shape is public-client, user-interactive authentication through the browser.

The command shape is modeled after the Az.Accounts command files in the Azure PowerShell repository:

* [`ConnectAzureRmAccount.cs`](https://github.com/Azure/azure-powershell/blob/main/src/Accounts/Accounts/Account/ConnectAzureRmAccount.cs)
* [`GetAzureRmAccessToken.cs`](https://github.com/Azure/azure-powershell/blob/main/src/Accounts/Accounts/Token/GetAzureRmAccessToken.cs)
* [`GetAzureRMContext.cs`](https://github.com/Azure/azure-powershell/blob/main/src/Accounts/Accounts/Context/GetAzureRMContext.cs)
* [`DisconnectAzureRmAccount.cs`](https://github.com/Azure/azure-powershell/blob/main/src/Accounts/Accounts/Account/DisconnectAzureRmAccount.cs)
* [`InvokeAzRestMethodCommand.cs`](https://github.com/Azure/azure-powershell/blob/main/src/Accounts/Accounts/Rest/InvokeAzRestMethodCommand.cs)
* [`Invoke-AzRestMethod.md`](https://github.com/Azure/azure-powershell/blob/main/src/Accounts/Accounts/help/Invoke-AzRestMethod.md)

## Command Surface

| Command | Purpose |
| --- | --- |
| `Connect-AzAccount` | Configures a browser public-client sign-in flow and signs in the user. |
| `Get-AzAccessToken` | Gets a user-delegated access token for a resource URL or explicit scope. |
| `Get-AzContext` | Returns the current browser auth context. |
| `Disconnect-AzAccount` | Signs the browser user out. |
| `Invoke-AzRestMethod` | Calls an Azure REST endpoint with a browser-acquired user-delegated token. |
| `Invoke-AzRest` | Alias for `Invoke-AzRestMethod`. |

The current implementation is intentionally narrow:

* supported: `Connect-AzAccount -Tenant <tenant> -ClientId <spa-client-id>`
* supported: `Get-AzAccessToken -ResourceUrl <resource-url>`
* supported: `Get-AzAccessToken -Scope <scope>`
* supported: `Invoke-AzRestMethod -Path <arm-path> -Method <verb> [-Payload <json>]`
* supported: `Invoke-AzRestMethod -Uri <absolute-uri> -Method <verb> [-ResourceId <audience>] [-Payload <json>]`
* not supported: managed identity
* not supported: service principal secret/certificate credentials
* not supported: device code or native broker flows
* not supported: server-side token cache or profile loading
* not supported: jobs, `DefaultProfile`, `WhatIf` / `Confirm`, long-running operation polling, or automatic pagination

## Basic Shape

```powershell
$TenantId,$ClientId = '<tenant-id>','<spa-client-id>'

Connect-AzAccount -Tenant $TenantId -ClientId $ClientId
$Token = Get-AzAccessToken -ResourceUrl 'https://management.azure.com/'

$Token.Token
$Token.ExpiresOn
$Token.TenantId
$Token.Account
```

`Connect-AzAccount` may redirect the browser to Microsoft Entra sign-in. After the redirect returns to the page, running the script again can use the cached browser account.

After `Connect-AzAccount` runs once, PSWasm persists the public client configuration in browser storage. `Get-AzContext` and `Get-AzAccessToken` can rebuild the browser MSAL client from that configuration and recover the active account from the browser token cache. This is the browser-safe equivalent of Az.Accounts loading the saved profile/token cache when a new terminal session starts.

Only public-client configuration is stored by PSWasm. The token cache is owned by MSAL.js and browser storage. Use `Disconnect-AzAccount` to clear PSWasm's stored public-client configuration and start the browser sign-out flow.

`Get-AzAccessToken -ResourceUrl` maps the resource URL to a browser delegated scope by appending `/user_impersonation`. For example:

```powershell
Get-AzAccessToken -ResourceUrl 'https://management.azure.com/'
```

requests this scope from the browser auth bridge:

```text
https://management.azure.com/user_impersonation
```

Use `-Scope` when a service requires an explicit delegated scope name.

## Authenticated Azure REST

`Invoke-AzRestMethod` is the PowerShell-shaped authenticated REST helper for the `AzAuth` flavor. It is modeled after the Az.Accounts command, but implemented with browser-safe primitives: the internal browser auth host gets the token and `HttpClient` sends the request through the browser network stack.

Use `-Path` for Azure Resource Manager relative paths. PSWasm prepends `https://management.azure.com` and requests a management token:

```powershell
$Response = Invoke-AzRestMethod -Path '/subscriptions/<sub-id>/resources?api-version=2021-04-01' -Method GET
$Json = $Response.Content | ConvertFrom-Json
```

Use `-Uri` for absolute Azure endpoints. PSWasm infers the token audience from the URI host unless `-ResourceId` is supplied:

```powershell
$Payload = @{ query = 'AzureActivity | take 5'; timespan = 'PT1H' } | ConvertTo-Json -Compress
$Response = Invoke-AzRestMethod -Uri "https://api.loganalytics.azure.com/v1/workspaces/$WorkspaceId/query" -Method POST -Payload $Payload
$Rows = ($Response.Content | ConvertFrom-Json).tables[0].rows
```

For Cosmos DB data-plane REST calls to `*.documents.azure.com`, PSWasm requests a `https://cosmos.azure.com/` token and emits the Cosmos AAD REST authorization header shape. The script still supplies Cosmos operation headers such as `x-ms-version`, partition key, and content type.

See [[Invoke-AzRestMethod|Invoke-AzRestMethod]] for the command reference, supported parameters, unsupported desktop parameters, and browser-specific notes.

## Browser Runtime Flavor

Use the hosted Azure-auth flavor when a static page needs DOM interaction, `Invoke-WebRequest`, and user-delegated tokens:

```html
<script type="pwsh" src="./app.ps1"></script>
<script type="module" src="https://ayanmullick.github.io/PSWasm/AzAuth/app.js"></script>
```

To pin the Azure-auth runtime, serve the published `AzAuth` flavor from a versioned directory on your site. This example assumes you placed it under `/pswasm/v0.1.0/`.

```html
<script type="module" src="/pswasm/v0.1.0/AzAuth/app.js"></script>
```

The loader and `_framework/**` assets are flavor-specific. Do not mix `app.js` from one flavor or version with framework assets from another.

## How It Works

The PowerShell commands are implemented as normal PSWasm commands in C#. The browser host supplies an internal auth bridge that lazily loads MSAL.js only when the PowerShell script calls the Az auth commands.

The page author should not need to write the MSAL JavaScript. The intended PowerShell authoring model is:

```powershell
Connect-AzAccount -Tenant $TenantId -ClientId $ClientId
Invoke-AzRestMethod -Path '/subscriptions/<sub-id>/resources?api-version=2021-04-01'
```

Use `Get-AzAccessToken` directly only when a script needs the token value for a service-specific flow that `Invoke-AzRestMethod` does not cover.

## MSAL.js Dependency

MSAL.js is not a dependency of the whole PSWasm runtime. It is a dependency of the browser-safe Azure auth command surface:

* `Connect-AzAccount`
* `Get-AzContext`
* `Get-AzAccessToken`
* `Disconnect-AzAccount`
* `Invoke-AzRestMethod`

The dependency is intentionally hidden behind PowerShell-shaped cmdlets. A page author imports the `AzAuth` or `full` PSWasm flavor and writes PowerShell, not hand-written MSAL JavaScript.

The reason this bridge exists is that browser interactive Entra authentication is a browser-native public-client flow. Redirect handling, popup/redirect sign-in, account discovery, silent token acquisition, and browser token cache ownership must happen in browser storage and browser JavaScript. PSWasm keeps the user-facing command layer in C#, then delegates those browser-native operations to the internal MSAL.js bridge.

This is different from desktop Az.Accounts, where the module can use desktop .NET identity libraries, encrypted local profile/token persistence, and terminal-oriented authentication flows. A static browser page has no trusted server process, no managed identity boundary, and no confidential client secret.

## Security Boundary

The browser package is for user-delegated access. A public SPA client id is not a secret. Do not put client secrets, certificates, storage keys, or other confidential credentials in static HTML, JavaScript, or `.ps1` files.

For app-only access, managed identity, or client-secret flows, use a server-side API and call that API from the browser.
