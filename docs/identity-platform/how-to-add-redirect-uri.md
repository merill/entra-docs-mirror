---
title: How to add a redirect URI to your application - Microsoft identity platform | Microsoft Learn
description: Learn how to add a redirect URI to your application in Microsoft Entra to securely handle authentication tokens and enhance app security.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-redirect-uri
platformId: 19303122-df98-884e-5fb4-556ac75a101d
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
ms.date: 2026-05-14T00:00:00Z
ms.topic: how-to
ai-usage: ai-assisted
document_id: e5af403f-437a-9db6-fd4c-bb53900fa376
document_version_independent_id: e5af403f-437a-9db6-fd4c-bb53900fa376
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity-platform/how-to-add-redirect-uri.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity-platform/how-to-add-redirect-uri
moniker_range_name: ''
source_path: docs/identity-platform/how-to-add-redirect-uri.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity-platform/how-to-add-redirect-uri.md
---

# How to add a redirect URI to your application - Microsoft identity platform

To sign in a user, your application must send a login request to the Microsoft Entra authorization endpoint, with a redirect URI specified as a parameter. The redirect URI is a critical security feature that ensures the Microsoft Entra authentication server only sends authorization codes and access tokens to the intended recipient.

## Prerequisites

- [Quickstart: Register an app in Microsoft Entra ID](quickstart-register-app).

## Add a redirect URI

A *redirect URI* is where the Microsoft identity platform sends security tokens after authentication. Redirect URIs are configured on the **Authentication** page in the Microsoft Entra admin center. For **Web** and **Single-page applications**, you specify a redirect URI manually. For **Mobile and desktop** platforms, you select from generated redirect URIs.

Follow these steps to configure settings based on your target platform or device:

1. In the Microsoft Entra admin center, in **App registrations**, select your application.
2. Under **Manage**, select **Authentication**.
3. On the **Redirect URI configuration** tab, select **Add Redirect URI**.
4. On the **Select a platform to add redirect URI** pane, select the tile for your application type (platform) to configure its settings.

    | Platform | Configuration settings | Example |
    | --- | --- | --- |
    | **Web** | Enter the **Redirect URI** for a web app that runs on a server. You can also enter a **Front-channel logout URL**. | `https://contoso.com/auth-response` or `http://localhost:3000/auth-response` if you run your app locally. |
    | **Single-page application** | Enter a **Redirect URI** for client-side apps using JavaScript, Angular, React.js, or Blazor WebAssembly. You can also enter a **Front-channel logout URL**. | `https://contoso.com/auth-response` or `http://localhost:3000/auth-response` if you run your app locally. |
    | **iOS / macOS** | Enter the app **Bundle ID**, which generates a redirect URI for you. Find it in **Build Settings** or in Xcode in *Info.plist*. | `com.microsoft.identityapp.ciam.MSALiOS`. |
    | **Android** | Enter the app **Package name**, which generates a redirect URI for you. Find it in the *AndroidManifest.xml* file. Also generate and enter the **Signature hash**. | Package name: • `com.azuresamples.msalandroidapp` Signature has: • `aB1cD2eF-3gH4iJ5kL6-mN7oP8qR=`. |
    | **Mobile and desktop applications** | Select this platform for desktop apps or mobile apps not using MSAL or a broker. Select a suggested **Redirect URI**, or specify one or more **Custom redirect URIs** | `https://login.microsoftonline.com/common/oauth2/nativeclient` |
5. Select **Configure** to complete the platform configuration.

### Redirect URI restrictions

There are some restrictions on the format of the redirect URIs you add to an app registration. For details about these restrictions, see [Redirect URI (reply URL) restrictions and limitations](reply-url).