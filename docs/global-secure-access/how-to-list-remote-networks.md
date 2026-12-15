---
title: How to list remote networks for Global Secure Access - Global Secure Access | Microsoft Learn
description: View and review all remote networks in your Global Secure Access deployment using the Microsoft Entra admin center or Microsoft Graph API.
canonicalUrl: https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-list-remote-networks
platformId: 1d11bf63-be58-40f1-6199-c1249c4f47fc
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: idMdev
ms.author: alexpav
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
ms.service: global-secure-access
manager: alexpav
ms.topic: how-to
ms.date: 2026-03-25T00:00:00Z
ai-usage: ai-assisted
document_id: 28007f9b-02cf-e26c-7134-1eefcf752cf0
document_version_independent_id: aae60779-3243-5fce-ba67-46e37894de6f
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/global-secure-access/how-to-list-remote-networks.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: global-secure-access/how-to-list-remote-networks
moniker_range_name: ''
source_path: docs/global-secure-access/how-to-list-remote-networks.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/global-secure-access/how-to-list-remote-networks.md
---

# How to list remote networks for Global Secure Access - Global Secure Access

## Overview

Reviewing your remote networks is an important part of managing your Global Secure Access deployment. As your organization grows, you add more remote networks. You use the Microsoft Entra admin center or the Microsoft Graph API.

## Prerequisites

- A **Global Secure Access Administrator** role in Microsoft Entra ID.
- The product requires licensing. For details, see the licensing section of [What is Global Secure Access](overview-what-is-global-secure-access). If needed, you can [purchase licenses or get trial licenses](https://aka.ms/azureadlicense).

## List all remote networks using the Microsoft Entra admin center

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com).
2. Browse to **Global Secure Access** &gt; **Connect** &gt; **Remote networks**. All remote networks are listed.
3. To view the details, select a remote network.

## List all remote networks using the Microsoft Graph API

1. Sign in to [Graph Explorer](https://aka.ms/ge).
2. Select `GET` as the HTTP method from the dropdown.
3. Set the API version to beta.
4. Enter the following query. 

    ```
       GET https://graph.microsoft.com/beta/networkaccess/connectivity/branches
    ```
5. Select the **Run query** button to list the remote networks.