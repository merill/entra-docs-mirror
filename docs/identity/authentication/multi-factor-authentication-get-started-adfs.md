---
title: Two-step verification Microsoft Entra multifactor authentication and ADFS - Microsoft Entra ID | Microsoft Learn
description: This is the Microsoft Entra multifactor authentication page that describes how to get started with Microsoft Entra multifactor authentication and AD FS.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/authentication/multi-factor-authentication-get-started-adfs
platformId: ae8c2b06-e2c7-1c97-4549-8ec44e1a5813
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
ms.topic: get-started
ms.date: 2025-03-04T00:00:00Z
ms.reviewer: michmcla
document_id: 886b8436-7403-cdf5-db0c-306a6adb2b45
document_version_independent_id: e6a00801-5a33-69d8-d9f7-a635ea2d6b5a
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/authentication/multi-factor-authentication-get-started-adfs.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/authentication/multi-factor-authentication-get-started-adfs
moniker_range_name: ''
source_path: docs/identity/authentication/multi-factor-authentication-get-started-adfs.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/authentication/multi-factor-authentication-get-started-adfs.md
---

# Two-step verification Microsoft Entra multifactor authentication and ADFS - Microsoft Entra ID

![Microsoft Entra multifactor authentication and ADFS getting started](media/multi-factor-authentication-get-started-adfs/adfs.png)

If your organization has federated your on-premises Active Directory with Microsoft Entra ID using AD FS, there are two options for using Microsoft Entra multifactor authentication.

- Secure cloud resources using Microsoft Entra multifactor authentication or Active Directory Federation Services
- Secure cloud and on-premises resources using Azure Multifactor Authentication Server

The following table summarizes the verification experience between securing resources with Microsoft Entra multifactor authentication and AD FS

| Verification Experience - Browser-based Apps | Verification Experience - Non-Browser-based Apps |
| --- | --- |
| Securing Microsoft Entra resources using Microsoft Entra multifactor authentication | - The first verification step is performed on-premises using AD FS.<br>- The second step is a phone-based method carried out using cloud authentication. |
| Securing Microsoft Entra resources using Active Directory Federation Services | - The first verification step is performed on-premises using AD FS.<br>- The second step is performed on-premises by honoring the claim. |

Caveats with app passwords for federated users:

- App passwords are verified using cloud authentication, so they bypass federation. Federation is only actively used when setting up an app password.
- On-premises Client Access Control settings aren't honored by app passwords.
- You lose on-premises authentication-logging capability for app passwords.
- Account disable/deletion may take up to three hours for directory sync, delaying disable/deletion of app passwords in the cloud identity.

For information on setting up either Microsoft Entra multifactor authentication or the Azure Multifactor Authentication Server with AD FS, see the following articles:

- [Secure cloud resources using Microsoft Entra multifactor authentication and AD FS](howto-mfa-adfs)
- [Secure cloud and on-premises resources using Azure Multifactor Authentication Server with Windows Server](howto-mfaserver-adfs-windows-server)
- [Secure cloud and on-premises resources using Azure Multifactor Authentication Server with AD FS 2.0](howto-mfaserver-adfs-2)