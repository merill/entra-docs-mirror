---
title: Multi-Geo for Microsoft Entra Private Access - Global Secure Access | Microsoft Learn
description: Learn how to enable Multi-Geo Capability for Microsoft Entra Private Access to optimize traffic flow from Microsoft Entra Clients to Microsoft Entra Apps.
canonicalUrl: https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-enable-multi-geo
platformId: d8517683-f08c-0798-8e79-c12cf13efde2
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
ms.date: 2025-08-18T00:00:00Z
ms.reviewer: katabish
document_id: 8723573a-5011-146e-b503-e02b07dd0af9
document_version_independent_id: 8723573a-5011-146e-b503-e02b07dd0af9
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/global-secure-access/how-to-enable-multi-geo.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: global-secure-access/how-to-enable-multi-geo
moniker_range_name: ''
source_path: docs/global-secure-access/how-to-enable-multi-geo.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/global-secure-access/how-to-enable-multi-geo.md
---

# Multi-Geo for Microsoft Entra Private Access - Global Secure Access

Multi-Geo capability can help optimize the traffic flow from Microsoft Entra clients to Microsoft Entra apps through private access. This article explains how to enable the multi-Geo capability for Microsoft Entra Private Access.

## Prerequisites

- You must have a Microsoft Entra Private Access license.
- You must have a Microsoft Entra Private Access connector group. For more information, see [How to configure private network connectors for Microsoft Entra Private Access and Microsoft Entra application proxy](how-to-configure-connectors).
- You must have the **Global Secure Access Administrator** role or the **Privileged Role Administrator** role. For more information, see [Microsoft Entra Built-in Roles](../identity/role-based-access-control/permissions-reference).

## Overview

Multi-Geo capability helps optimize traffic flow from Microsoft Entra clients to Microsoft Entra apps through private access. Currently, the tenant's default geo location determines the Microsoft Entra routing for private access. For instance, if a tenant's default region is North America, all connector groups must connect to the Microsoft Entra backend in North America, even if some applications and connector groups are in different regions. Multi-Geo support lets customers optimize traffic flow by assigning connector groups according to their preferred geo locations instead of relying solely on the tenant's geo location. Each connector group connects to the SSE backend in the selected area, enhancing overall efficiency. This arrangement provides customers with the flexibility to direct connections to the SSE backend of their choice.

![Diagram that illustrates how Multi-Geo support routes traffic with Microsoft Entra private network connectors.](media/how-to-enable-multi-geo/multi-geo-support-diagram.svg)

## Enable multi-Geo capability

To enable the multi-Geo capability for Microsoft Entra Private Access, complete the following steps. This procedure involves creating connector group in different geographic region, installing connectors, and adding application segments to the connector group.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as a [Global Secure Access Administrator](../identity/role-based-access-control/permissions-reference#global-secure-access-administrator).
2. Browse to **Applications** &gt; **Enterprise applications** &gt; **Private Network connectors**.
3. Create a connector group, associate it with a geographic region of your choice.
    1. Select **+ New Connector Group**.
    2. In the **New Connector Group** pane, enter a name for the connector group.
    3. Under Advanced settings, select the optimized **country/region** for the connector group. The region you select determines the backend that the connector group connects to.
4. Install a connector. The connector installation require working with an admin in the associated region. For more information, see [How to configure private network connectors for Microsoft Entra Private Access and Microsoft Entra application proxy](how-to-configure-connectors).
5. Add an application segment to the connector group.
    1. Browse to **Global Secure Access** &gt; **Applications** &gt; **Enterprise applications** &gt; **Network access properties**.
    2. Select **+ Add application segment**.
    3. Select the application segment you want to add to the connector group.
    4. Select **Save**.
6. After about 30 minutes, the multi-Geo configuration takes effect and traffic begins flowing.

Note

- Multi-Geo connectors aren't available through Quick Access. Multi-Geo supports only private enterprise apps.
- Multi-Geo doesn't support the Domain Name System (DNS) experience.
- Multi-Geo doesn't support Japan region selection through Microsoft Entra admin center.