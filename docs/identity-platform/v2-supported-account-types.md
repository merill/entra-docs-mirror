---
title: Supported account types - Microsoft identity platform | Microsoft Learn
description: Conceptual documentation about audiences and supported account types in in the Microsoft identity platform
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity-platform/v2-supported-account-types
platformId: 46bd5f13-7150-a158-82a0-6e1553ad8ba7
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
ms.date: 2024-04-24T00:00:00Z
ms.topic: concept-article
ms.custom: sfi-ropc-nochange
document_id: dd4f98b7-3d87-6a84-8247-20a8893f7e98
document_version_independent_id: 01482485-7e2b-5621-897b-850618ef3f1e
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity-platform/v2-supported-account-types.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity-platform/v2-supported-account-types
moniker_range_name: ''
source_path: docs/identity-platform/v2-supported-account-types.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity-platform/v2-supported-account-types.md
---

# Supported account types - Microsoft identity platform

This article explains what account types (sometimes called *audiences*) are supported in the Microsoft identity platform applications.

## Account types in the public cloud

In the Microsoft Azure public cloud, most types of apps can sign in users with any audience:

- If you're writing a line-of-business (LOB) application, you can sign in users in your own organization. Such an application is sometimes called *single-tenant*.
- If you're an independent software vendor (ISV), you can write an application that signs in users:

    - In any organization. Such an application is called a *multitenant* web application. You'll sometimes read that it signs in users with their work or school accounts.
    - With their work or school or personal Microsoft accounts.
    - With only personal Microsoft accounts.
- If you're writing a business-to-consumer application, you can also sign in users with their social identities, by using Azure Active Directory B2C (Azure AD B2C). Effective May 1, 2025, Azure AD B2C will no longer be available to purchase for new customers. To learn more, please see [Is Azure AD B2C still available to purchase?](/en-us/azure/active-directory-b2c/faq?tabs=app-reg-ga#azure-ad-b2c-end-of-sale) in our FAQ.

## Account type support in authentication flows

Some account types can't be used with certain authentication flows. For instance, in desktop, Universal Windows Platform (UWP), or daemon applications:

- Daemon applications can be used only with Microsoft Entra organizations. It doesn't make sense to try to use daemon applications to manipulate Microsoft personal accounts. The admin consent will never be granted.
- You can use the integrated Windows authentication flow only with work or school accounts (in your organization or any organization). Integrated Windows authentication works with domain accounts, and it requires the machines to be domain-joined or Microsoft Entra joined. This flow doesn't make sense for personal Microsoft accounts.
- The [Resource Owner Password Credentials grant](v2-oauth-ropc) (username/password) can't be used with personal Microsoft accounts. Personal Microsoft accounts require that the user consents to accessing personal resources at each sign-in session. That's why this behavior isn't compatible with non-interactive flows.

## Account types in national clouds

Apps can also sign in users in [national clouds](authentication-national-cloud). However, Microsoft personal accounts aren't supported in these clouds. That's why the supported account types are reduced, for these clouds, to your organization (single tenant) or any organizations (multitenant applications).