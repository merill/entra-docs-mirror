---
title: 'Quickstart: Sign in with Embedded native authentication - Microsoft identity platform | Microsoft Learn'
description: Configure the React Next.js sample for Embedded native authentication with the JavaScript SDK and CORS at a tenant-verified custom-domain edge.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-native-authentication
platformId: bdbb6f3a-a64c-3270-435a-e5bc080fe0b2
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
ms.topic: quickstart
ms.custom: msecd-doc-authoring-1026
ms.date: 2026-12-15T00:00:00Z
ai-usage: ai-generated
document_id: feab9dde-5587-6187-86da-e91c6960b29e
document_version_independent_id: feab9dde-5587-6187-86da-e91c6960b29e
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity-platform/quickstart-native-authentication.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity-platform/quickstart-native-authentication
moniker_range_name: ''
source_path: docs/identity-platform/quickstart-native-authentication.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity-platform/quickstart-native-authentication.md
---

# Quickstart: Sign in with Embedded native authentication - Microsoft identity platform

**Applies to**: ![Green circle with a white check mark symbol that indicates the following content applies to external tenants.](../external-id/media/common/applies-to-yes.png) External tenants ([learn more](/en-us/entra/external-id/tenant-configurations))

**Authentication approach:** Embedded native authentication.

In this quickstart, you configure a React Next.js sample for Embedded native authentication with Microsoft Authentication Library (MSAL) for JavaScript 5.31.0 or later. The email-and-password journey uses a tenant-verified custom domain with Cross-Origin Resource Sharing (CORS) at the edge.

Important

The Native Authentication API V2 is in preview. The [Native Authentication API V1](reference-native-authentication-api-v1) remains generally available. See the [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) for legal terms that apply to preview features.

## Prerequisites

- An external tenant and a public client application configured for Embedded native authentication. Complete [Configure an application](how-to-native-authentication-configure-app).
- A tenant-verified custom domain, the application ID, and the directory tenant GUID.
- CORS at the custom-domain edge configured for the sample's browser origin, `http://localhost:3000`. Apply the [shared proxy contract](concept-native-authentication-cors#proxy-contract) for origins, preflight, SDK headers, and success and error responses.
- A customer account with email and password. If tenant policy requires multifactor authentication (MFA), prepare an enabled email or SMS factor for this sample journey.
- Node.js 20.9.0 or later, npm, Git, and a code editor.
- Port 3000 available for the application.
- For an existing V1 integration, review [SDK compatibility and migration from V1](how-to-migrate-native-authentication-v1-v2#sdk-compatibility).

## Get the sample

The sample has a unified launcher for V1 and V2. The steps below install MSAL Browser 5.31.0 with the sample dependencies:

1. Clone the repository and open its React Next.js application:

    ```bash
    git clone https://github.com/Azure-Samples/ms-identity-ciam-native-javascript-samples
    cd ms-identity-ciam-native-javascript-samples
    cd typescript/native-auth/react-nextjs-sample
    ```
2. Install the SDK with the sample dependencies:

    ```bash
    npm install @azure/msal-browser@5.31.0
    ```

## Configure the application

For this quickstart, use a tenant-verified custom domain with CORS configured to allow `http://localhost:3000`. Set both `auth.authority` and `customAuth.authApiProxyUrl` to `https://<tenant-verified-custom-domain>/<tenant-GUID>`. The SDK sends authentication requests through this domain, including requests that follow links returned by the service. Don't add a client secret to browser configuration.

1. Open `src/config/auth-config.ts`.
2. Replace `Enter_the_Application_Id_Here` with the application ID.
3. Replace the complete `auth.authority` value with `https://<tenant-verified-custom-domain>/<tenant-GUID>`, substituting your verified hostname and tenant GUID.
4. Add `auth.knownAuthorities` as an array containing the verified hostname, without a scheme or path.
5. Set the required `customAuth.authApiProxyUrl` string to the same full `https://<tenant-verified-custom-domain>/<tenant-GUID>` authority. Include the tenant GUID in both SDK URL settings.
6. Save the configuration file. The V2 sample uses the SDK's default scopes without custom claims. MFA requirements come from your tenant policy, not from selecting V2.

## Run the sample

Run the application from the sample directory. This custom-domain edge configuration doesn't use the sample's local CORS proxy:

1. Start the application:

    ```bash
    npm run dev
    ```
2. Open `http://localhost:3000` in a browser and select **V2**. Keep the application process running while you test.

## Sign in the test customer

Use the sample's unified launcher to test only methods enabled for the current transaction.

1. Enter the test customer's email address and select **Sign In**.
2. If the service offers multiple first-factor methods, select the password method. Enter the password when requested and select **Sign In**.
3. If the service requests MFA, select a returned email or SMS method and enter its verification code.
4. Confirm that the sample reports completed sign-in. Don't expose tokens in screenshots, logs, or support output.

Email one-time passcode sign-in uses a customer account and user flow configured for that method. This quickstart follows the email-and-password journey.

## Clean up the session

End the local test without deleting shared tenant configuration.

Signing out of the sample doesn't terminate other application or browser sessions.

1. Sign out of the sample and clear the account-related application UI.
2. Stop the application process in its terminal.