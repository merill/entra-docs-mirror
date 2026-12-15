---
title: Call APIs as a user from a local agent (preview) - Microsoft Entra Agent ID | Microsoft Learn
description: Use a local agent to call a protected API for the signed-in user.
canonicalUrl: https://learn.microsoft.com/en-us/entra/agent-id/authenticate-local-agent-call-apis
platformId: f781896d-598e-5833-ec34-7becd01cb1cb
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: rogulati
ms.author: rogulati
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
ms.service: entra-id
ms.subservice: agent-id
manager: rogulati
ms.topic: how-to
ms.date: 2026-11-05T00:00:00Z
ms.reviewer: dastrock
ai-usage: ai-assisted
document_id: 9e32494f-35f0-2a96-eced-d74af76a4730
document_version_independent_id: 9e32494f-35f0-2a96-eced-d74af76a4730
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/agent-id/authenticate-local-agent-call-apis.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: agent-id/authenticate-local-agent-call-apis
moniker_range_name: ''
source_path: docs/agent-id/authenticate-local-agent-call-apis.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/agent-id/authenticate-local-agent-call-apis.md
---

# Call APIs as a user from a local agent (preview) - Microsoft Entra Agent ID

After the local agent [signs in a user](authenticate-local-agent), request the delegated scopes required by the protected API. MSAL acquires an access token for the signed-in user and caches it for later calls. The API authorizes the request based on the user, the client Agent ID, and the scopes in the token.

## Prerequisites

Important

Local agent authentication is in preview. This preview is provided without a service-level agreement and isn't recommended for production workloads. Some features might be unsupported or have constrained capabilities. For more information, see [Universal License Terms for Online Services](https://www.microsoft.com/licensing/terms/product/ForOnlineServices/all).

- Complete [Sign in users from a local agent](authenticate-local-agent). The MSAL.NET snippets here continue in the same application and reuse its public-client application variable, `app`.
- Obtain the target API's delegated scope and endpoint from its owner. Replace `<resource-client-id>`, `<delegated-scope>`, and `<resource-url>` with values for that API.
- Arrange consent with a tenant administrator if the requested permission or tenant policy requires it.

## Request the API scope

Request only the delegated scopes needed for the operation:

```csharp
var scopes = new[] { "api://<resource-client-id>/<delegated-scope>" };
```

For Microsoft Graph, use Microsoft Graph scopes such as `User.Read` or `Files.Read`.

The resource owner controls which delegated permissions are available. A user or administrator must consent before the agent can use them.

## Acquire a token

Try the MSAL cache before prompting the user again:

```csharp
AuthenticationResult result;
var account = (await app.GetAccountsAsync()).FirstOrDefault();

try
{
    result = await app.AcquireTokenSilent(scopes, account).ExecuteAsync();
}
catch (MsalUiRequiredException)
{
    result = await app.AcquireTokenInteractive(scopes).ExecuteAsync();
}
```

Don't inspect or modify the access token in the agent. Treat it as an opaque credential for the target API.

## Call the API

Send the token in the HTTP `Authorization` header:

The snippet assumes your application supplies an `HttpClient` named `httpClient`. Keep the token acquisition and API call in the same operation so the call uses the resulting `result.AccessToken`.

```csharp
using System.Net.Http.Headers;

using var request = new HttpRequestMessage(HttpMethod.Get, "<resource-url>");
request.Headers.Authorization =
    new AuthenticationHeaderValue("Bearer", result.AccessToken);

using var response = await httpClient.SendAsync(request);
response.EnsureSuccessStatusCode();
```

Request a token for each resource. A token issued for one API, such as Microsoft Graph, can't be used with another API.

Local public clients support delegated access only. They can't use client credentials to obtain app-only tokens.

Verify that the API returns its expected response for the signed-in user; successful sign-in alone doesn't prove API access. For `401 Unauthorized`, check that the token was requested for this API and that the API's validation settings match its registration. For `403 Forbidden`, check delegated consent and the user's access to the requested resource. If consent requires administrator approval, hand off the client ID, target resource, and requested scopes instead of repeatedly prompting the user.