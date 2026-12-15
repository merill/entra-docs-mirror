---
title: Microsoft Entra federation compatibility list - Microsoft Entra ID | Microsoft Learn
description: This page has non-Microsoft identity providers that can be used to implement single sign-on.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-fed-compatibility
platformId: 81ea3fac-2a33-8644-32de-64dcf83e6c36
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: ArvindHarinder1
ms.author: arvinh
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/22920db1-ad25-ec11-b6e6-000d3a4f0789
ms.service: entra-id
manager: arvinh
ms.assetid: 22c8693e-8915-446d-b383-27e9587988ec
ms.tgt_pltfrm: na
ms.topic: how-to
ms.date: 2025-04-09T00:00:00Z
ms.subservice: hybrid-connect
document_id: a93962f7-3776-f288-bb15-9347fd04d837
document_version_independent_id: 4295411d-66f1-6931-f6db-760a7fca1523
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/hybrid/connect/how-to-connect-fed-compatibility.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/hybrid/connect/how-to-connect-fed-compatibility
moniker_range_name: ''
source_path: docs/identity/hybrid/connect/how-to-connect-fed-compatibility.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/hybrid/connect/how-to-connect-fed-compatibility.md
---

# Microsoft Entra federation compatibility list - Microsoft Entra ID

Microsoft Entra ID provides single-sign on and enhanced application access security for Microsoft 365 and other Microsoft Online services for hybrid and cloud-only implementations without requiring any third-party solution. Microsoft 365, like most of Microsoft’s Online services, is integrated with Microsoft Entra ID for directory services, authentication, and authorization. Microsoft Entra ID also provides single sign-on to thousands of SaaS applications and on-premises web applications. See the Microsoft Entra ID [application gallery](https://azuremarketplace.microsoft.com/marketplace/apps/category/azure-active-directory-apps) for supported SaaS applications.

## IDP Validation

If your organization uses a third-party federation solution, you can configure single sign-on for your on-premises Active Directory users with Microsoft Online services, such as Microsoft 365, provided the third-party federation solution is compatible with Microsoft Entra ID. For questions regarding compatibility, contact your identity provider. If you want to see a list of identity providers who have previously been tested for compatibility with Microsoft Entra ID, by Microsoft, see [Microsoft Entra identity provider compatibility docs](https://www.microsoft.com/download/details.aspx?id=56843).

Note

Microsoft no longer provides validation testing to independent identity providers for compatibility with Microsoft Entra ID. If you want to test your product for interoperability please refer to these [guidelines](https://www.microsoft.com/download/details.aspx?id=56843).