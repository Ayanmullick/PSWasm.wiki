# Invoke-AzRestMethod

## Synopsis

Calls an Azure REST endpoint from the browser with a user-delegated Microsoft Entra access token.

Alias: `Invoke-AzRest`

## Syntax

```powershell
Invoke-AzRestMethod -Path <String> [-Method <String>] [-Payload <String>] [-Headers <Hashtable>] [-ContentType <String>]
```

```powershell
Invoke-AzRestMethod [-Uri] <String> [-ResourceId <String>] [-Method <String>] [-Payload <String>] [-Headers <Hashtable>] [-ContentType <String>]
```

## Description

`Invoke-AzRestMethod` is the browser-safe PSWasm subset of the Az.Accounts command. It is modeled after the Azure PowerShell implementation:

* [`InvokeAzRestMethodCommand.cs`](https://github.com/Azure/azure-powershell/blob/main/src/Accounts/Accounts/Rest/InvokeAzRestMethodCommand.cs)
* [`Invoke-AzRestMethod.md`](https://github.com/Azure/azure-powershell/blob/main/src/Accounts/Accounts/help/Invoke-AzRestMethod.md)

The desktop Az.Accounts command builds authenticated Azure REST clients from the current Az context. PSWasm does the browser-safe equivalent: it asks the browser Azure auth host for a user-delegated token, injects the request authorization header, and sends the request through browser `HttpClient`.

Use `-Path` for Azure Resource Manager relative paths. PSWasm prepends `https://management.azure.com` and requests a `https://management.azure.com/` token.

Use `-Uri` for absolute Azure REST endpoints. PSWasm infers the token audience from the URI host unless `-ResourceId` is supplied.

For Cosmos DB data-plane REST calls to `*.documents.azure.com`, PSWasm requests a `https://cosmos.azure.com/` token and injects the Cosmos AAD REST authorization string. You still supply service-specific headers such as `x-ms-version`, `x-ms-documentdb-isquery`, partition key, and content type.

Browser security still applies. CORS, RBAC, app registration scopes/API permissions, and tenant policy are enforced by the browser and Azure service.

## Examples

### Call Azure Resource Manager by path

```powershell
$Response = Invoke-AzRestMethod -Path '/subscriptions/<sub-id>/resources?api-version=2021-04-01' -Method GET
$Resources = $Response.Content | ConvertFrom-Json
$Resources.value | Select-Object name,type,location
```

### Query Log Analytics using an absolute URI

```powershell
$Payload = @{ query = 'AzureActivity | take 5'; timespan = 'PT1H' } | ConvertTo-Json -Compress
$Response = Invoke-AzRestMethod -Uri "https://api.loganalytics.azure.com/v1/workspaces/$WorkspaceId/query" -Method POST -Payload $Payload
$Result = $Response.Content | ConvertFrom-Json
$Result.tables[0].rows
```

### Query Cosmos DB data-plane REST with browser AAD auth

```powershell
$ResourceLink = 'dbs/' + $DatabaseName + '/colls/' + $ContainerName
$Uri = 'https://' + $AccountName + '.documents.azure.com/' + $ResourceLink + '/docs'
$PartitionKey = '["' + $DocumentId + '"]'

$Payload = @{
    query = 'SELECT TOP 1 * FROM c WHERE c.id = @id'
    parameters = @(@{ name = '@id'; value = $DocumentId })
} | ConvertTo-Json -Depth 5 -Compress

$Headers = @{
    Accept = 'application/json'
    'x-ms-date' = Get-Date -Format 'R'
    'x-ms-version' = '2018-12-31'
    'x-ms-documentdb-isquery' = 'true'
    'x-ms-documentdb-partitionkey' = $PartitionKey
}

$Response = Invoke-AzRestMethod -Uri $Uri -Method POST -Headers $Headers -ContentType 'application/query+json' -Payload $Payload
($Response.Content | ConvertFrom-Json).Documents
```

## Parameters

### `-Path`

Azure Resource Manager path without the host name. PSWasm prepends `https://management.azure.com`.

Supported.

### `-Uri`

Absolute Azure REST endpoint URI.

Supported.

### `-ResourceId`

Audience/resource URI used to request the access token for `-Uri` calls when host inference is not enough.

Supported.

### `-Method`

HTTP method. Accepted values: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`.

Supported. Default: `GET`.

### `-Payload`

JSON request body text.

Supported. If no content type is supplied, PSWasm uses `application/json`.

### `-Headers`

Additional request headers.

Supported as a PSWasm browser extension. The desktop Az.Accounts command does not expose this parameter because its Azure REST client owns more of the request construction. PSWasm supports it so browser scripts can call Azure data-plane APIs that require service-specific headers.

`Authorization` is not accepted in `-Headers`; `Invoke-AzRestMethod` manages that header.

### `-ContentType`

Request content type for `-Payload`.

Supported as a PSWasm browser extension. Use this for Azure APIs such as Cosmos DB query REST calls that require a content type other than `application/json`.

## Unsupported Desktop Parameters

These Azure PowerShell parameters are intentionally not implemented in the browser-safe subset:

| Parameter | Reason |
| --- | --- |
| `-SubscriptionId`, `-ResourceGroupName`, `-ResourceProviderName`, `-ResourceType`, `-Name`, `-ApiVersion` | The current browser subset does not construct ARM paths from Az context/subscription profile state. Use `-Path` explicitly. |
| `-DefaultProfile` | Desktop Az profile containers do not exist in a static browser runtime. |
| `-AsJob` | Background jobs are desktop/server PowerShell host behavior. |
| `-WaitForCompletion`, `-PollFrom`, `-FinalResultFrom` | Long-running operation polling is not included in the initial browser-safe subset. |
| `-Paginate`, `-NextLinkName`, `-PageableItemName`, `-MaxPageSize` | Automatic server-driven pagination is not included in the initial browser-safe subset. Follow `nextLink` manually if needed. |
| `-WhatIf`, `-Confirm` | ShouldProcess prompting is a desktop PowerShell host interaction pattern. |

## Inputs

None.

## Outputs

Hashtable-like response object with:

* `Headers`
* `Version`
* `StatusCode`
* `StatusDescription`
* `Method`
* `RequestUri`
* `Content`
* `RawContentLength`

`Content` is response text. Use `ConvertFrom-Json` when the service returns JSON.

## Notes

`Invoke-AzRestMethod` is available in the `AzAuth` and `full` browser flavors. It is not included in `core` or `web`.

`Invoke-AzRestMethod` is an authenticated Azure REST helper. Use `Invoke-WebRequest` or `Invoke-RestMethod` for unauthenticated or manually-authenticated browser HTTP calls.

## Related Links

* [[Azure Auth Cmdlets|Azure-Auth-Cmdlets]]
* [[Runtime Flavors and Payload Optimization|Runtime-Flavors-and-Payload-Optimization]]
* [Azure PowerShell Invoke-AzRestMethod documentation](https://learn.microsoft.com/powershell/module/az.accounts/invoke-azrestmethod)
