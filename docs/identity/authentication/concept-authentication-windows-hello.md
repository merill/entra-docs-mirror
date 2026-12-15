---
title: Windows Hello for Business authentication method in Microsoft Entra ID - Microsoft Entra ID | Microsoft Learn
description: Learn about using Windows Hello for Business authentication in Microsoft Entra ID to help improve and secure sign-in events
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-windows-hello
platformId: 2eae4c9a-0f80-6a63-f3fd-6a268fbfacaa
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: tilarso
ms.author: tilarso
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/22920db1-ad25-ec11-b6e6-000d3a4f0789
ms.service: entra-id
ms.subservice: authentication
manager: tilarso
ms.topic: concept-article
ms.date: 2025-11-01T00:00:00Z
ms.custom: sfi-image-nochange
document_id: a17fdd05-4960-f773-25e2-50a017c20987
document_version_independent_id: a17fdd05-4960-f773-25e2-50a017c20987
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/authentication/concept-authentication-windows-hello.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/authentication/concept-authentication-windows-hello
moniker_range_name: ''
source_path: docs/identity/authentication/concept-authentication-windows-hello.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/authentication/concept-authentication-windows-hello.md
---

# Windows Hello for Business authentication method in Microsoft Entra ID - Microsoft Entra ID

Windows Hello for Business is ideal for information workers that have their own designated Windows PC. The biometric and PIN credentials are directly tied to the user's PC, which prevents access from anyone other than the owner. With public key infrastructure (PKI) integration and built-in support for single sign-on (SSO), Windows Hello for Business provides a convenient method for seamlessly accessing corporate resources on-premises and in the cloud.

![Example of a user sign-in with Windows Hello for Business.](media/concept-authentication-passwordless/windows-hello-sign-in.jpg)

## How sign-in works for Windows Hello for Business in Microsoft Entra ID

The following steps show how the sign-in process works with Microsoft Entra ID:

![Diagram that outlines the steps involved for user sign-in with Windows Hello for Business](media/concept-authentication-passwordless/windows-hello-flow.png)

1. A user signs into Windows using biometric or PIN gesture. The gesture unlocks the Windows Hello for Business private key and is sent to the Cloud Authentication security support provider, called the *Cloud Authentication Provider (CloudAP)*. For more information about CloudAP, see [What is a Primary Refresh Token?](../devices/concept-primary-refresh-token).
2. The CloudAP requests a nonce (a random arbitrary number that can be used once) from Microsoft Entra ID.
3. Microsoft Entra ID returns a nonce that's valid for 5 minutes.
4. The CloudAP signs the nonce using the user's private key and returns the signed nonce to the Microsoft Entra ID.
5. Microsoft Entra ID validates the signed nonce using the user's securely registered public key against the nonce signature. Microsoft Entra ID validates the signature, and then validates the returned signed nonce. When the nonce is validated, Microsoft Entra ID creates a primary refresh token (PRT) with session key that is encrypted to the device's transport key, and returns it to the CloudAP.
6. The CloudAP receives the encrypted PRT with session key. The CloudAP uses the device's private transport key to decrypt the session key, and protects the session key by using the device's Trusted Platform Module (TPM).
7. The CloudAP returns a successful authentication response to Windows. The user is then able to access Windows and cloud and on-premises applications by using seamless sign-on (SSO).

The Windows Hello for Business [planning guide](/en-us/windows/security/identity-protection/hello-for-business/hello-planning-guide) can be used to help you make decisions on the type of Windows Hello for Business deployment and the options you need to consider.