---
title: Configure your integration with Active Directory - Microsoft Entra ID | Microsoft Learn
description: Learn how to configure Microsoft Entra Cloud Sync and Connect Sync to synchronize users, groups, and contacts from Active Directory, and how to enable device sync for hybrid join.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/hybrid/configure
platformId: 80460bb7-1a6b-1c5d-05d2-a3956efc1d4e
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: darshanmaiya
ms.author: damaiya
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/22920db1-ad25-ec11-b6e6-000d3a4f0789
ms.service: entra-id
manager: damaiya
ms.topic: concept-article
ms.tgt_pltfrm: na
ms.date: 2026-10-06T00:00:00Z
ms.custom: msecd-doc-authoring-1023
ai-usage: ai-assisted
document_id: d8f402d4-dfb7-f4c7-e431-a578964f6a0a
document_version_independent_id: 0f8f19f0-3ba3-4b00-b709-ee0e25034e17
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/hybrid/configure.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/hybrid/configure
moniker_range_name: ''
source_path: docs/identity/hybrid/configure.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/hybrid/configure.md
---

# Configure your integration with Active Directory - Microsoft Entra ID

Choose Microsoft Entra Cloud Sync or Microsoft Entra Connect Sync based on your synchronization goals. The tables below link to configuration tasks for each tool.

## Cloud Sync

After you install the Microsoft Entra provisioning agent, configure Cloud Sync in the Microsoft Entra admin center. The following table lists configuration tasks.

| Task | Description |
| --- | --- |
| [Configure a new Cloud Sync installation](cloud-sync/how-to-configure) | Configure synchronization for your organization. |
| [Configure device sync](cloud-sync/device-sync) | Synchronize Active Directory computer objects to Microsoft Entra ID for Microsoft Entra hybrid join. |
| [Scope provisioning to specific users and groups](cloud-sync/how-to-configure#scope-provisioning-to-specific-users-and-groups) | Scope Cloud Sync to selected users and groups. |
| [Mapping user and group attributes](cloud-sync/how-to-configure#attribute-mapping) | Map attributes for users and groups. |
| [Working with directory extensions and custom attributes](cloud-sync/how-to-configure#directory-extensions-and-custom-attribute-mapping) | Use directory extensions and custom attributes |
| [Configure single sign-on](cloud-sync/how-to-sso) | Set up Cloud Sync single sign-on. |

## Microsoft Entra Connect

Several of the configuration tasks used with Microsoft Entra Connect are set up when you install the tool. You should review the custom installation section to make sure you have the information you'll need when setting up. Also, the post installation tasks should be reviewed to further validate and customize your specific configuration.

| Task | Description |
| --- | --- |
| [Configure sync features](connect/how-to-connect-install-roadmap#configure-sync-features) | Review the configurable sync features for Microsoft Entra Connect. |
| [Customize Microsoft Entra Connect Sync](connect/how-to-connect-install-roadmap#customize-azure-ad-connect-sync) | How to customize the default configuration. |
| [Configure federation](connect/how-to-connect-install-roadmap#configure-federation-features) | How to federate with Microsoft Entra Connect. |
| [Post installation tasks](connect/how-to-connect-post-installation) | More tasks for managing Microsoft Entra Connect |
| [Mapping user and group attributes](cloud-sync/how-to-configure#attribute-mapping) | Map attributes for users and groups. |
| [Device writeback](connect/how-to-connect-device-writeback) | Configure device writeback. |
| [Configure single sign-on](connect/how-to-connect-sso-quick-start) | Set up Microsoft Entra Connect to use single sign-on. |