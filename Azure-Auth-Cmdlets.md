# Azure Auth Cmdlets

PSWasm includes a browser-safe subset of Az-style authentication commands for static web apps that need Microsoft Entra user-delegated access tokens.

This is not managed identity support. Browser static apps cannot use a managed identity directly because there is no trusted server-side identity boundary in the user's browser. The implemented shape is public-client, user-interactive authentication through the browser.

The command shape is modeled after the Az.Accounts command files in the Azure PowerShell repository:

* [`ConnectAzureRmAccount.cs`](https://github.com/Azure/azure-powershell/blob/main/src/Accounts/Accounts/Account/ConnectAzureRmAccount.cs)
* [`GetAzureRmAccessToken.cs`](https://github.com/Azure/azure-powershell/blob/main/src/Accounts/Accounts/Token/GetAzureRmAccessToken.cs)
* [`GetAzureRMContext.cs`](https://github.com/Azure/azure-powershell/blob/main/src/Accounts/Accounts/Context/GetAzureRMContext.cs)
* [`DisconnectAzureRmAccount.cs`](https://github.com/Azure/azure-powershell/blob/main/src/Accounts/Accounts/Account/DisconnectAzureRmAccount.cs)

## Command Surface

| Command | Purpose |
| --- | --- |
| `Connect-AzAccount` | Configures a browser public-client sign-in flow and signs in the user. |
| `Get-AzAccessToken` | Gets a user-delegated access token for a resource URL or explicit scope. |
| `Get-AzContext` | Returns the current browser auth context. |
| `Disconnect-AzAccount` | Signs the browser user out. |

The current implementation is intentionally narrow:

* supported: `Connect-AzAccount -Tenant <tenant> -ClientId <spa-client-id>`
* supported: `Get-AzAccessToken -ResourceUrl <resource-url>`
* supported: `Get-AzAccessToken -Scope <scope>`
* not supported: managed identity
* not supported: service principal secret/certificate credentials
* not supported: device code or native broker flows
* not supported: server-side token cache or profile loading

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

## Browser Runtime Flavor

Use the hosted Azure-auth flavor when a static page needs DOM interaction, `Invoke-WebRequest`, and user-delegated tokens:

```html
<script type="pwsh" src="./app.ps1"></script>
<script type="module" src="https://ayanmullick.github.io/PSWasm/dom-web-azure-auth/app.js"></script>
```

For stable production consumption, use a versioned path when one is published:

```html
<script type="module" src="https://ayanmullick.github.io/PSWasm/v0.1.0/dom-web-azure-auth/app.js"></script>
```

The loader and `_framework/**` assets are flavor-specific. Do not mix `app.js` from one flavor or version with framework assets from another.

## How It Works

The PowerShell commands are implemented as normal PSWasm commands in C#. The browser host supplies an internal auth bridge that lazily loads MSAL.js only when the PowerShell script calls the Az auth commands.

The page author should not need to write the MSAL JavaScript. The intended PowerShell authoring model is:

```powershell
Connect-AzAccount -Tenant $TenantId -ClientId $ClientId
$Token = Get-AzAccessToken -ResourceUrl $ResourceUrl

$Headers = @{
    Authorization = "Bearer $($Token.Token)"
}

Invoke-WebRequest -Uri $Uri -Headers $Headers
```

Some data-plane services require a service-specific authorization header shape rather than a plain `Bearer` header. In those cases, use the returned `$Token.Token` with that service's documented browser-safe REST header requirements.

## Security Boundary

The browser package is for user-delegated access. A public SPA client id is not a secret. Do not put client secrets, certificates, storage keys, or other confidential credentials in static HTML, JavaScript, or `.ps1` files.

For app-only access, managed identity, or client-secret flows, use a server-side API and call that API from the browser.
