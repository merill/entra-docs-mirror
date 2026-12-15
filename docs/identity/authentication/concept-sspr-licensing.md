---
title: License self-service password reset - Microsoft Entra ID | Microsoft Learn
description: Learn about the difference Microsoft Entra self-service password reset licensing requirements
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-licensing
platformId: d61193bc-3fd2-a422-585e-ee15664e48fc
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
ms.date: 2025-03-04T00:00:00Z
ms.reviewer: tilarso
document_id: 650b028a-16b9-f560-a2aa-8613d85ffce6
document_version_independent_id: 0e2c2f6b-65bd-4dc8-1a45-956d20bf8a9b
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/authentication/concept-sspr-licensing.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/authentication/concept-sspr-licensing
moniker_range_name: ''
source_path: docs/identity/authentication/concept-sspr-licensing.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/authentication/concept-sspr-licensing.md
---

# License self-service password reset - Microsoft Entra ID

To reduce help desk calls and loss of productivity when a user can't sign in to their device or an application, user accounts in Microsoft Entra ID can be enabled for self-service password reset (SSPR). Features that make up SSPR include password change, reset, unlock, and writeback to an on-premises directory. Basic SSPR features are available in Microsoft 365 Business Standard or higher and all Microsoft Entra ID P1 or P2 SKUs at no cost.

This article details the different ways that self-service password reset can be licensed and used. For specific details about pricing and billing, see the [Microsoft Entra pricing page](https://www.microsoft.com/security/business/identity-access-management/azure-ad-pricing).

Although some unlicensed users may technically be able to access SSPR, a license is required for any user that you intend to benefit from the service.

Note

Some tenant services are not currently capable of limiting benefits to specific users. Efforts should be taken to limit the service benefits to licensed users. This helps avoid potential service disruption to your organization once targeting capabilities are available.

## Compare editions and features

The following table outlines the different SSPR scenarios for password change, reset, or on-premises writeback, and which SKUs provide the feature.

| Feature | Microsoft Entra ID Free | Microsoft 365 Business Standard | Microsoft 365 Business Premium | Microsoft Entra ID P1 or P2 |
| --- | --- | --- | --- | --- |
| **Cloud-only user password change**When a user in Microsoft Entra ID knows their password and wants to change it to something new. | ● | ● | ● | ● |
| **Cloud-only user password reset**When a user in Microsoft Entra ID forgets their password and needs to reset it. |  | ● | ● | ● |
| **Hybrid user password change or reset with on-prem writeback**When a user in Microsoft Entra synchronized from an on-premises directory using Microsoft Entra Connect wants to change or reset their password and also write the new password back to on-premises. |  |  | ● | ● |

Warning

Standalone Microsoft 365 Basic and Standard licensing plans don't support SSPR with on-premises writeback. The on-premises writeback feature requires Microsoft Entra ID P1, Premium P2, or Microsoft 365 Business Premium.

For additional licensing information, including costs, see the following pages:

- [Microsoft 365 licensing guidance for security & compliance](/en-us/office365/servicedescriptions/microsoft-365-service-descriptions/microsoft-365-tenantlevel-services-licensing-guidance/microsoft-365-security-compliance-licensing-guidance)
- [Microsoft Entra pricing](https://www.microsoft.com/security/business/identity-access-management/azure-ad-pricing)
- [Microsoft Entra features and capabilities](https://www.microsoft.com/cloud-platform/azure-active-directory-features)
- [Enterprise Mobility + Security](https://www.microsoft.com/cloud-platform/enterprise-mobility-security)
- [Microsoft 365 Enterprise](https://www.microsoft.com/microsoft-365/enterprise)
- [Microsoft 365 Business](/en-us/office365/servicedescriptions/office-365-service-descriptions-technet-library)