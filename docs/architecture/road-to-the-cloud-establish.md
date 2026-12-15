---
title: Road to the cloud - Establish a footprint for moving identity and access management from Active Directory to Microsoft Entra ID - Microsoft Entra | Microsoft Learn
description: Establish a Microsoft Entra footprint as part of planning your migration of IAM from Active Directory to Microsoft Entra ID.
canonicalUrl: https://learn.microsoft.com/en-us/entra/architecture/road-to-the-cloud-establish
platformId: edd5f7a0-f205-8a70-66a1-f11d65b04db2
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: adamstoffel
ms.author: adamstoffel
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
ms.service: entra
manager: adamstoffel
ms.topic: how-to
ms.date: 2023-07-27T00:00:00Z
ms.custom: references_regions
ms.subservice: architecture
document_id: bb73f61f-9e6f-39f9-44ae-5f11302d2a4c
document_version_independent_id: 59b1806b-6e32-0dab-becf-3134f4152a66
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/architecture/road-to-the-cloud-establish.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: architecture/road-to-the-cloud-establish
moniker_range_name: ''
source_path: docs/architecture/road-to-the-cloud-establish.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/architecture/road-to-the-cloud-establish.md
---

# Road to the cloud - Establish a footprint for moving identity and access management from Active Directory to Microsoft Entra ID - Microsoft Entra

Before you migrate identity and access management (IAM) from Active Directory to Microsoft Entra ID, you need to set up Microsoft Entra ID.

## Required tasks

If you're using Microsoft Office 365, Exchange Online, or Teams, then you're already using Microsoft Entra ID. Your next step is to establish more Microsoft Entra capabilities:

- Establish hybrid identity synchronization between Active Directory and Microsoft Entra ID by using [Microsoft Entra Connect](../identity/hybrid/connect/whatis-azure-ad-connect) or [Microsoft Entra Connect cloud sync](../identity/hybrid/cloud-sync/what-is-cloud-sync).
- [Select authentication methods](../identity/hybrid/connect/choose-ad-authn). We strongly recommend password hash synchronization.
- Secure your hybrid identity infrastructure by following [Five steps to securing your identity infrastructure](/en-us/azure/security/fundamentals/steps-secure-identity).

## Optional tasks

The following functions aren't specific or mandatory to move from Active Directory to Microsoft Entra ID, but we recommend incorporating them into your environment. These items are also recommended in the [Zero Trust](/en-us/security/zero-trust/) guidance.

### Deploy passwordless authentication

In addition to the security benefits of [passwordless credentials](../identity/authentication/concept-authentication-passkeys-fido2), passwordless authentication simplifies your environment because the management and registration experience is already native to the cloud. Microsoft Entra ID provides passwordless credentials that align with various use cases. Use the information in this article to plan your deployment: [Plan a passwordless authentication deployment in Microsoft Entra ID](../identity/authentication/howto-authentication-passwordless-deployment).

After you roll out passwordless credentials to your users, consider reducing the use of password credentials. You can use the [reporting and insights dashboard](../identity/authentication/howto-authentication-methods-activity) to continue to drive the use of passwordless credentials and reduce the use of passwords in Microsoft Entra ID.

Important

During your application discovery, you might find applications that have a dependency or assumptions around passwords. Users of these applications need to have access to their passwords until those applications are updated or migrated.

### Configure Microsoft Entra hybrid join for existing Windows clients

You can configure Microsoft Entra hybrid join for existing Active Directory-joined Windows clients to benefit from cloud-based security features such as [co-management](/en-us/mem/configmgr/comanage/overview), Conditional Access, and Windows Hello for Business. New devices should be Microsoft Entra joined and not Microsoft Entra hybrid joined.

To learn more, check [Plan your Microsoft Entra hybrid join implementation](../identity/devices/hybrid-join-plan).