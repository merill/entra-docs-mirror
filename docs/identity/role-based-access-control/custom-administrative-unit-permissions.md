---
title: Administrative unit permissions for Microsoft Entra custom roles - Microsoft Entra ID | Microsoft Learn
description: Learn which permissions you can use in Microsoft Entra custom roles to create administrative units, read and update their properties, and manage membership.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/custom-administrative-unit-permissions
platformId: 7b0b6a64-089d-f652-e530-ce17a80e3dea
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: dkershaw10
ms.author: dkershaw
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/22920db1-ad25-ec11-b6e6-000d3a4f0789
ms.service: entra-id
ms.subservice: role-based-access-control
manager: dkershaw
ms.topic: reference
ms.date: 2026-12-07T00:00:00Z
ai-usage: ai-generated
document_id: 1a28179f-e087-5467-3345-fcc506a522cf
document_version_independent_id: 1a28179f-e087-5467-3345-fcc506a522cf
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/role-based-access-control/custom-administrative-unit-permissions.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/role-based-access-control/custom-administrative-unit-permissions
moniker_range_name: ''
source_path: docs/identity/role-based-access-control/custom-administrative-unit-permissions.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/role-based-access-control/custom-administrative-unit-permissions.md
---

# Administrative unit permissions for Microsoft Entra custom roles - Microsoft Entra ID

You can use custom roles in Microsoft Entra ID to delegate administrative unit creation, property management, and membership management. This article describes the available permissions and how the membership update permission applies to restricted management administrative units.

For information about how to create custom roles, see [Create a custom role in Microsoft Entra ID](custom-create).

## License requirements

Using this feature requires Microsoft Entra ID P1 licenses. To find the right license for your requirements, see [Compare generally available features of Microsoft Entra ID](https://www.microsoft.com/security/business/identity-access-management/azure-ad-pricing).

## Create administrative units

The following permission is available to create administrative units.

| Permission | Description |
| --- | --- |
| `microsoft.directory/administrativeUnits/create` | Create administrative units. |

## Read administrative unit information

The following permissions are available to read basic properties and members of administrative units.

| Permission | Description |
| --- | --- |
| `microsoft.directory/administrativeUnits/standard/read` | Read basic properties of administrative units. |
| `microsoft.directory/administrativeUnits/members/read` | Read members of administrative units. |

## Update administrative unit properties

The following permission is available to update basic properties of administrative units.

| Permission | Description |
| --- | --- |
| `microsoft.directory/administrativeUnits/basic/update` | Update basic properties of administrative units. |

## Update administrative unit membership

The following permission is available for custom role definitions.

| Permission | Description |
| --- | --- |
| `microsoft.directory/administrativeUnits/members/update` | Add members to or remove members from administrative units, including restricted management administrative units. |

When you assign a custom role containing this permission to a user at tenant scope, the user can add members to or remove members from administrative units in the tenant, including restricted management administrative units.

## Restricted management administrative units

Restricted management administrative units protect the Microsoft Entra properties of their member objects from changes by administrators who don't have the required role assignment at the restricted management administrative unit scope. Managing the membership of the administrative unit itself is a separate operation.

For example, a Global Administrator can create a custom role containing `microsoft.directory/administrativeUnits/members/update` and assign it to a user at tenant scope. That user can then add members to or remove members from restricted management administrative units.

Important

The membership update permission doesn't, by itself, grant permission to modify the protected properties of member objects or assign roles at the restricted management administrative unit scope. It grants permission to change which objects are members of the administrative unit.

For more information, see [Who can manage restricted management administrative units?](admin-units-restricted-management#who-can-manage-restricted-management-administrative-units).