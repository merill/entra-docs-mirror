---
title: 'Microsoft Entra Connect: msExchUserHoldPolicies and cloudMsExchUserHoldPolicies - Microsoft Entra ID | Microsoft Learn'
description: This topic describes attribute behavior of the msExchUserHoldPolicies and cloudMsExchUserHoldPolicies attributes
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/reference-connect-msexchuserholdpolicies
platformId: faa04996-4509-b3a5-e998-58b9e0da8f9e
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
ms.tgt_pltfrm: na
ms.topic: reference
ms.date: 2025-04-09T00:00:00Z
ms.subservice: hybrid-connect
document_id: 9d37dea8-9611-d1a6-a505-596c55464f8f
document_version_independent_id: 01a47298-0196-a1b4-cea8-52740c549b24
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/hybrid/connect/reference-connect-msexchuserholdpolicies.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/hybrid/connect/reference-connect-msexchuserholdpolicies
moniker_range_name: ''
source_path: docs/identity/hybrid/connect/reference-connect-msexchuserholdpolicies.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/hybrid/connect/reference-connect-msexchuserholdpolicies.md
---

# Microsoft Entra Connect: msExchUserHoldPolicies and cloudMsExchUserHoldPolicies - Microsoft Entra ID

The following reference document describes these attributes used by Exchange and the proper way to edit the default sync rules.

## What are msExchUserHoldPolicies and cloudMsExchUserHoldPolicies?

There are two types of [holds](/en-us/exchange/policy-and-compliance/holds/holds) available for an Exchange Server: Litigation Hold and In-Place Hold. When Litigation Hold is enabled, all mailbox all items are placed on hold. An In-Place Hold is used to preserve only those items that meet the criteria of a search query that you defined by using the In-Place eDiscovery tool.

The MsExchUserHoldPolicies and cloudMsExchUserHoldPolicies attributes allow on-premises AD and Microsoft Entra ID to determine which users are under a hold depending on whether they're using on-premises Exchange or Exchange on-line.

## msExchUserHoldPolicies synchronization flow

By default MsExchUserHoldPolicies are synchronized by Microsoft Entra Connect directly to the msExchUserHoldPolicies attribute in the metaverse and then to the msExchUserHoldPolicies attribute in Microsoft Entra ID

The following tables describe the flow:

Inbound from on-premises Active Directory:

| Active Directory attribute | Attribute name | Flow type | Metaverse attribute | Sync Rule |
| --- | --- | --- | --- | --- |
| On-premises Active Directory | msExchUserHoldPolicies | Direct | msExchUserHoldPolicies | In from AD - User Exchange |

Outbound to Microsoft Entra ID:

| Metaverse attribute | Attribute name | Flow type | Microsoft Entra attribute | Sync Rule |
| --- | --- | --- | --- | --- |
| Microsoft Entra ID | msExchUserHoldPolicies | Direct | msExchUserHoldPolicies | Out to Microsoft Entra ID – UserExchangeOnline |

## cloudMsExchUserHoldPolicies synchronization flow

By default cloudMsExchUserHoldPolicies are synchronized by Microsoft Entra Connect directly to the cloudMsExchUserHoldPolicies attribute in the metaverse. Then, if msExchUserHoldPolicies isn't null in the metaverse, the attribute in flowed out to Active Directory.

The following tables describe the flow:

Inbound from Microsoft Entra ID:

| Active Directory attribute | Attribute name | Flow type | Metaverse attribute | Sync Rule |
| --- | --- | --- | --- | --- |
| On-premises Active Directory | cloudMsExchUserHoldPolicies | Direct | cloudMsExchUserHoldPolicies | In from Microsoft Entra ID - User Exchange |

Outbound to on-premises Active Directory:

| Metaverse attribute | Attribute name | Flow type | Microsoft Entra attribute | Sync Rule |
| --- | --- | --- | --- | --- |
| Microsoft Entra ID | cloudMsExchUserHoldPolicies | IF(NOT NULL) | msExchUserHoldPolicies | Out to AD – UserExchangeOnline |

## Information on the attribute behavior

The msExchangeUserHoldPolicies are a single authority attribute. A single authority attribute can be set on an object (in this case, user object) in the on-premises directory or in the cloud directory. The Start of Authority rules dictate, that if the attribute is synchronized from on-premises, then Microsoft Entra ID won't be allowed to update this attribute.

To allow users to set a hold policy on a user object in the cloud, the cloudMSExchangeUserHoldPolicies attribute is used. This attribute is used because Microsoft Entra ID can't set msExchangeUserHoldPolicies directly based on the rules explained above. This attribute will then synchronize back to the on-premises directory if, the msExchangeUserHoldPolicies isn't null and replace the current value of msExchangeUserHoldPolicies.

Under certain circumstances, for instance, if both were changed on-premises and in Azure at the same time, this could cause some issues.