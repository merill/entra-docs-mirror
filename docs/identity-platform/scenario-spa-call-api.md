---
title: Build single-page app calling a web API - Microsoft identity platform | Microsoft Learn
description: Learn how to build a single-page application that calls a web API
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity-platform/scenario-spa-call-api
platformId: 5f71e10d-b092-2062-0e0e-6b155688a27c
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: adamstoffel
ms.author: adamstoffel
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: /entra/identity-platform/developer-support-help-options
ms.service: identity-platform
manager: adamstoffel
ms.date: 2025-05-12T00:00:00Z
ms.subservice: workforce
ms.topic: how-to
document_id: 686d6ca6-916e-3039-a840-b9d02f7dbba8
document_version_independent_id: dd40f329-27f7-9a46-43c5-b239a6fd7534
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity-platform/scenario-spa-call-api.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity-platform/scenario-spa-call-api
moniker_range_name: ''
source_path: docs/identity-platform/scenario-spa-call-api.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity-platform/scenario-spa-call-api.md
---

# Build single-page app calling a web API - Microsoft identity platform

**Applies to**: ![Green circle with a white check mark symbol that indicates the following content applies to workforce tenants.](../external-id/media/common/applies-to-yes.png) Workforce tenants ([learn more](/en-us/entra/external-id/tenant-configurations))

We recommend that you call the `acquireTokenSilent` method to acquire or renew an access token before calling a web API. After you have a token, you can call a protected web API.

## Call a web API

# [JavaScript](#tab/javascript)
Use the acquired access token as a bearer in an HTTP request to call any web API, such as Microsoft Graph API. For example:

```javascript
    var headers = new Headers();
    var bearer = "Bearer " + access_token;
    headers.append("Authorization", bearer);
    var options = {
         method: "GET",
         headers: headers
    };
    var graphEndpoint = "https://graph.microsoft.com/v1.0/me";

    fetch(graphEndpoint, options)
        .then(function (response) {
             //do something with response
        })
```

# [Angular](#tab/angular)
The MSAL Angular wrapper takes advantage of the HTTP interceptor to automatically acquire access tokens silently and attach them to the HTTP requests to APIs. For more information, see [Acquire a token to call an API](scenario-spa-acquire-token).

---