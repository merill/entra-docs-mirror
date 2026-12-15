---
title: Use Microsoft Accounts - Microsoft Entra External ID | Microsoft Learn
description: Enable your external business partners and guest users to use their Microsoft Account (MSA) to sign in to your apps for B2B collaboration.
canonicalUrl: https://learn.microsoft.com/en-us/entra/external-id/microsoft-account
platformId: bc774385-e42e-a4bc-47de-c228ef104fa2
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: adamstoffel
ms.author: adamstoffel
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://aka.ms/microsoftentraexternalid
ms.service: entra-external-id
ms.subservice: external
manager: adamstoffel
ms.topic: how-to
ms.date: 2026-03-27T00:00:00Z
ai-usage: ai-assisted
ms.collection: M365-identity-device-management
ms.custom: seo-july-2024
document_id: a8c91376-cbbb-ec1b-4318-bc870622e9e1
document_version_independent_id: 2354aa2d-0271-f7c8-6639-06d65250effe
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/external-id/microsoft-account.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: external-id/microsoft-account
moniker_range_name: ''
source_path: docs/external-id/microsoft-account.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/external-id/microsoft-account.md
---

# Use Microsoft Accounts - Microsoft Entra External ID

**Applies to**: ![Green circle with a white check mark symbol that indicates the following content applies to workforce tenants.](media/common/applies-to-yes.png) Workforce tenants ([learn more](/en-us/entra/external-id/tenant-configurations))

Your B2B guest users can use their own personal Microsoft accounts for B2B collaboration without further configuration. Guest users can redeem your B2B collaboration invitations or complete your sign-up user flows using their personal Microsoft account.

Microsoft accounts are set up by a user to get access to consumer-oriented Microsoft products and cloud services, such as Outlook, OneDrive, Xbox LIVE, or Microsoft 365. The account is created and stored in the Microsoft consumer identity account system, run by Microsoft.

## Guest sign-in using Microsoft accounts

Microsoft account is available by default in the list of **External Identities** &gt; **All identity providers**. No further configuration is needed to allow guest users to sign in with their Microsoft account, using either the invitation flow, or a self-service sign-up user flow.

### Microsoft account in the invitation flow

When you [invite a guest user](add-users-administrator) to B2B collaboration, you can specify their Microsoft account as the email address they'll use to sign in.

![Screenshot of invite using a Microsoft account.](media/microsoft-account/microsoft-account-invite.png)

### Microsoft account in self-service sign-up user flows

Microsoft account is an identity provider option for your self-service sign-up user flows. Users can sign up for your applications using their own Microsoft accounts. First, you'll need to [enable self-service sign-up](self-service-sign-up-user-flow) for your tenant. Then you can set up a user flow for the application, and select Microsoft account as one of the sign-in options.

![Screenshot of the Microsoft account in a self-service sign-up user flow.](media/microsoft-account/microsoft-account-user-flow.png)

## Verifying the application's publisher domain

As of November 2020, new application registrations show up as unverified in the user consent prompt, unless [the application's publisher domain is verified](../identity-platform/howto-configure-publisher-domain), ***and*** the company’s identity has been verified with the Microsoft Partner Network and associated with the application. For Microsoft Entra External ID user flows, the publisher’s domain appears only when using a Microsoft account or another Microsoft Entra tenant as the identity provider. To meet these new requirements, follow the steps below:

1. [Verify your company identity using your Microsoft Partner Network (MPN) account](/en-us/partner-center/verification-responses). This process verifies information about your company and your company’s primary contact.
2. Complete the publisher verification process to associate your MPN account with your app registration using one of the following options:
    - If the app registration for the Microsoft account identity provider is in a Microsoft Entra tenant, [verify your app in the App Registration portal](../identity-platform/mark-app-as-publisher-verified).
    - If your app registration for the Microsoft account identity provider is in an Azure AD B2C tenant, [mark your app as publisher verified using Microsoft Graph APIs](../identity-platform/troubleshoot-publisher-verification#making-microsoft-graph-api-calls) (for example, using Graph Explorer).