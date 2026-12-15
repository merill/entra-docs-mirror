---
title: Use an agent's user account with Microsoft 365 - Microsoft Entra Agent ID | Microsoft Learn
description: Learn when an autonomous agent needs an agent's user account for Teams, Exchange, SharePoint, and user-based Microsoft 365 services.
canonicalUrl: https://learn.microsoft.com/en-us/entra/agent-id/agent-user-oauth-flow
platformId: 8f4e6e50-bee6-5481-fe5f-25f6ff598753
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
ai-usage: ai-assisted
ms.reviewer: jmprieur
document_id: 15a5b681-46b6-1ebe-bd8b-d955f24df821
document_version_independent_id: 15a5b681-46b6-1ebe-bd8b-d955f24df821
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/agent-id/agent-user-oauth-flow.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: agent-id/agent-user-oauth-flow
moniker_range_name: ''
source_path: docs/agent-id/agent-user-oauth-flow.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/agent-id/agent-user-oauth-flow.md
---

# Use an agent's user account with Microsoft 365 - Microsoft Entra Agent ID

Most autonomous agents should call APIs with their agent identity and application permissions. Create an [agent's user account](agent-users) only when a Microsoft 365 workload requires a user object.

An agent's user account is a dedicated user identity for the agent. It isn't the signed-in user of an interactive agent. Each account has a one-to-one relationship with an agent identity.

## Determine whether the agent needs a user object

| Scenario | Is an agent's user account required? | Guidance |
| --- | --- | --- |
| Call an API that supports application permissions | No | Use the agent identity and app-only access. |
| Add the agent as a member of a Microsoft Teams team | Yes | Team membership is assigned to directory users. See [add members to a team](/en-us/graph/api/team-post-members). |
| Give the agent its own Exchange Online mailbox | Yes | A mailbox is provisioned for a user object. See [create user mailboxes in Exchange Online](/en-us/exchange/recipients-in-exchange-online/create-user-mailboxes). |
| Share a SharePoint or OneDrive item directly with the agent as a person | Yes | Use the agent's user account as the sharing recipient. See [sharing files and folders](/en-us/sharepoint/modern-experience-sharing-permissions). |
| Use a Microsoft 365 service that is licensed per user | Yes | Assign only the licenses required by the service. See [assign licenses to users](/en-us/microsoft-365/admin/manage/assign-licenses-to-users). |

Don't create an agent's user account only because the agent runs without a person present. If the target service supports application permissions or workload-specific application access controls, use the agent identity instead.

## Provision access

1. [Create an agent's user account](create-delete-agent-user-account) and associate it with the agent identity.
2. Assign the account only the Microsoft 365 licenses it needs.
3. Add the account to the required team, provision its mailbox, or share the required SharePoint resources by following the service documentation in the preceding table.
4. [Grant the agent identity delegated permissions](grant-agent-access-microsoft-365) for the Microsoft 365 scopes the workload requires, such as `Mail.ReadWrite` or `Files.ReadWrite`. The agent identity uses these delegated permissions when it authenticates as the agent's user account.

Creating the user object doesn't grant access to a team, mailbox, site, file, or API. Complete the workload-specific assignment separately.

## Authenticate as the agent's user account

The agent's user account flow doesn't involve a signed-in user. Use `WithAgentUserIdentity` to identify the dedicated user account. *Microsoft.Identity.Web.AgentIdentities* performs the Agent ID token exchange.

This example uses blueprint-to-child token exchange. Reuse the [package installation and runtime configuration](aspnet-core-fleet-call-apis-as-agent#install-the-packages), including `Microsoft.Identity.Web.AgentIdentities`, `AddAgentIdentities()`, token acquisition, an HTTP client, and a token cache. Configure the blueprint's client ID and credential in the runtime; pass the child agent identity's client ID and its associated user account to `WithAgentUserIdentity`. Don't substitute the single-instance app-only setup, which omits this Agent ID exchange registration.

The following code is an endpoint fragment, not a complete host. Merge its `using` directives at the top of `Program.cs` and place its mapping before `app.Run()`. Configure the [inbound `AgentUser` authorization policy](control-user-access-agents#enforce-app-roles-in-the-agent-api) before exposing the mailbox endpoint. Resolve the agent and account from trusted application configuration, not caller-supplied values.

Identify the agent's user account by UPN:

```csharp
using System.Net.Http.Headers;
using System.Security.Claims;
using Microsoft.Identity.Abstractions;
using Microsoft.Identity.Web;

app.MapGet("/mailbox", async (
    IAuthorizationHeaderProvider authorizationHeaderProvider,
    IHttpClientFactory httpClientFactory) =>
{
    var options = new AuthorizationHeaderProviderOptions()
        .WithAgentUserIdentity("<agent-identity-client-id>", "<agent-user-upn>");

    string authorizationHeader = await authorizationHeaderProvider
        .CreateAuthorizationHeaderForUserAsync(
            ["https://graph.microsoft.com/.default"],
            options,
            new ClaimsPrincipal());

    HttpClient client = httpClientFactory.CreateClient();
    client.DefaultRequestHeaders.Authorization =
        AuthenticationHeaderValue.Parse(authorizationHeader);

    using HttpResponseMessage response =
        await client.GetAsync("https://graph.microsoft.com/v1.0/me/messages");
    response.EnsureSuccessStatusCode();

    return Results.Content(
        await response.Content.ReadAsStringAsync(),
        "application/json");
})
.RequireAuthorization("AgentUser");
```

Or identify the account by object ID:

```csharp
var options = new AuthorizationHeaderProviderOptions()
    .WithAgentUserIdentity("<agent-identity-client-id>", Guid.Parse("<agent-user-object-id>"));
```

Pass `new ClaimsPrincipal()` because no user is signed in. The user identity comes from `WithAgentUserIdentity`, not from the request context. Grant the agent's user account only the delegated permissions the workload requires. Don't implement the token exchange directly.

For the protocol model and security constraints, see [OAuth protocols in Microsoft Entra Agent ID](agent-oauth-protocols#autonomous-agent-that-acts-as-a-dedicated-user). For the full API reference, see [Microsoft.Identity.Web on GitHub](https://github.com/AzureAD/microsoft-identity-web).

For an authorized inbound caller, a successful `/mailbox` call returns the configured **agent user's** messages, not the caller's mailbox. An empty message collection can be valid. If the call fails, check the identity-to-account association, delegated grant, and Exchange mailbox provisioning separately. The sample throws on a downstream non-success status rather than forwarding that status to the inbound caller.

For test-only resources, follow [Delete an agent's user account](create-delete-agent-user-account) after removing any workload-specific access you created. Don't delete a shared mailbox or account.