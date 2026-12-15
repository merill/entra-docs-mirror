---
title: Call APIs as an agent's user account in a fleet with ASP.NET Core - Microsoft Entra Agent ID | Microsoft Learn
description: Select the agent identity and agent's user account for each token request in a shared ASP.NET Core runtime that hosts many agents.
canonicalUrl: https://learn.microsoft.com/en-us/entra/agent-id/aspnet-core-fleet-call-apis-as-agent-user
platformId: 9930ea01-504c-298a-2ad1-5949bbcb70d8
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
document_id: 6abe9b2c-dfee-6a04-9cfb-4f284fc89656
document_version_independent_id: 6abe9b2c-dfee-6a04-9cfb-4f284fc89656
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/agent-id/aspnet-core-fleet-call-apis-as-agent-user.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: agent-id/aspnet-core-fleet-call-apis-as-agent-user
moniker_range_name: ''
source_path: docs/agent-id/aspnet-core-fleet-call-apis-as-agent-user.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/agent-id/aspnet-core-fleet-call-apis-as-agent-user.md
---

# Call APIs as an agent's user account in a fleet with ASP.NET Core - Microsoft Entra Agent ID

Some agents in a fleet need a user object for Microsoft 365 workloads, such as a mailbox or Teams membership. For those agents, look up both the agent identity and its agent's user account in the agent directory, and pass them to `WithAgentUserIdentity`.

To decide whether an agent needs an agent's user account, see [Use an agent's user account with Microsoft 365](agent-user-oauth-flow#determine-whether-the-agent-needs-a-user-object).

## Prerequisites

- Complete [Call APIs as an agent in a fleet with ASP.NET Core](aspnet-core-fleet-call-apis-as-agent).
- An agent's user account [provisioned for the agent](aspnet-core-fleet-provision-agent-identities#provision-an-agent).
- Delegated permissions for the target API, such as `Mail.ReadWrite`, [granted to the agent identity](grant-agent-access-microsoft-365) or [inherited from the blueprint](set-up-blueprint-agent-fleet#optionally-configure-inheritable-permissions).
- The Microsoft 365 licenses and resource access that the agent's user account needs. For details, see [Provision access](agent-user-oauth-flow#provision-access).

## Get a token for an agent's user account

Add a method to `FleetTokenService`:

```csharp
using System.Security.Claims;

public async Task<string> CreateAuthorizationHeaderForAgentUserAsync(
    string agentId, string scope)
{
    AgentRegistration registration = await GetRegistrationAsync(agentId);

    if (registration.AgentUserId is null)
    {
        throw new InvalidOperationException(
            $"Agent '{agentId}' doesn't have an agent's user account.");
    }

    var options = new AuthorizationHeaderProviderOptions()
        .WithAgentUserIdentity(
            registration.AgentIdentityId,
            Guid.Parse(registration.AgentUserId));

    return await authorizationHeaderProvider
        .CreateAuthorizationHeaderForUserAsync([scope], options, new ClaimsPrincipal());
}
```

Pass `new ClaimsPrincipal()` because no person is signed in. The user comes from the agent directory, not from the request context.

Call the method from the agent's work, and send the header to Microsoft Graph:

```csharp
using System.Net.Http.Headers;

string authorizationHeader = await fleetTokenService
    .CreateAuthorizationHeaderForAgentUserAsync(agentId, "https://graph.microsoft.com/.default");

HttpClient client = httpClientFactory.CreateClient();
client.DefaultRequestHeaders.Authorization =
    AuthenticationHeaderValue.Parse(authorizationHeader);

using HttpResponseMessage response =
    await client.GetAsync("https://graph.microsoft.com/v1.0/me/messages");
response.EnsureSuccessStatusCode();
```

The token represents the agent's user account, so `/me` returns that account's data. Each agent can reach only the mailbox, files, and teams that its own account was given.

For this example, verify that Microsoft Graph returns a successful messages response for the selected agent's mailbox. An empty messages collection isn't an authentication failure. If the call fails, check delegated permission grants separately from the account's license, mailbox provisioning, and resource access; acquiring a token doesn't provision a mailbox.