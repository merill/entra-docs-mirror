---
layout: Conceptual
title: Switch between governed tenants (Preview) - Microsoft Entra ID Governance | Microsoft Learn
canonicalUrl: https://learn.microsoft.com/en-us/entra/id-governance/tenant-governance/how-to-switch-governed-tenants
uhfHeaderId: MSDocsHeader-Entra
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
author: OWinfreyATL
ms.author: owinfrey
ms.service: entra-id-governance
manager: dougeby
description: Learn how to find and switch to governed tenants in the Microsoft Entra admin center using existing delegated access.
ms.topic: how-to
ms.date: 2026-11-11T00:00:00.0000000Z
ai-usage: ai-generated
locale: en-us
document_id: 9d6e2ee5-37dd-2917-ed8b-3ccfeee9fc7d
document_version_independent_id: 9d6e2ee5-37dd-2917-ed8b-3ccfeee9fc7d
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/id-governance/tenant-governance/how-to-switch-governed-tenants.md
site_name: Docs
depot_name: MSDN.entra-docs
page_type: conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: id-governance/tenant-governance/how-to-switch-governed-tenants
moniker_range_name: 
monikers: []
item_type: Content
source_path: docs/id-governance/tenant-governance/how-to-switch-governed-tenants.md
cmProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/fcc3cd4a-59ea-47a2-9cc1-784142a5a25d
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/1433a524-c01f-4b87-beab-670c040dea4f
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/68e4b2d8-b70c-4019-b49a-d1f8881e2aea
spProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/d7a55faf-a992-4e27-aa3a-eadc9830e778
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/312f1f05-a431-4193-8a4d-e6245d5966de
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/67b2ba1a-6f74-4044-a48a-f0f8ad076b8f
platformId: bf2a4e08-df67-0cd4-f20f-f3747fdb68a9
---

# Switch between governed tenants (Preview) - Microsoft Entra ID Governance | Microsoft Learn

The **Governed tenants** view in **Manage tenants** helps you find tenants you can administer through Microsoft Entra Tenant Governance. It uses active governance relationships and your active membership in their delegated-role groups.

You can select a target without opening each governance relationship individually. Switching uses your existing access: it doesn't create a relationship, invite a guest, or grant additional permissions.

## Prerequisites

- Start with your member account in the governing tenant. Your home tenant is where this account originates, not whichever tenant the admin center currently displays.
- Have an active direct governance relationship with the target tenant and active membership in a group referenced by its delegated role assignments.
- Have the delegated role required for the task you want to perform in the target tenant.

If your group membership is eligible through Privileged Identity Management (PIM), activate it before using the governed-tenant discovery view. Eligible membership alone doesn't qualify. See [Use cross-tenant delegated administration](how-to-delegated-administration).

## Find your governed tenants

Use the discovery view to identify the tenant you intend to administer.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) using your governing-tenant member account.
2. Browse to **Entra ID** &gt; **Overview** &gt; **Manage tenants**.
3. Select **Governed tenants**.
4. Find the target tenant and verify its **Organization ID**.

The list reflects qualifying active relationships and group membership. A terminated relationship doesn't contribute access. A tenant can remain listed if another active relationship still qualifies your account.

Use the existing directory list for ordinary tenant membership and B2B guest access. A B2B invitation alone doesn't place a tenant in **Governed tenants**.

## Switch to a governed tenant

Check the target identity before switching or making administrative changes.

1. In **Governed tenants**, compare the target's **Organization ID** with the tenant you intend to administer.
2. Select **Switch** for that tenant.
3. Complete any sign-in prompts.
4. Verify the tenant identity in the admin center before performing administrative tasks.

Important

A discovery result isn't a guarantee that every sign-in or operation will succeed. Target permissions and sign-in requirements still apply. Your actions remain limited to the access already granted.

Don't rely on a display name or a domain-name column as the only identity check.

## Return to your home tenant

You can return to your home tenant to choose another governed tenant.

1. In the governed tenant, open **Entra ID** &gt; **Overview** &gt; **Manage tenants**.
2. Select **View home tenant**.
3. Verify that the admin center is in your home tenant, open **Governed tenants**, and select the next target.

## Understand the access boundary

Multi-tier relationships don't add indirect targets. If A governs B and B governs C, a user in A doesn't gain access to C through that chain. A needs a separately approved direct relationship with C and the user needs qualifying group membership.

The **Governed tenants** view isn't a combined inventory of every B2B, CSP, or Partner Center relationship. It reflects access through Tenant Governance.

## Troubleshooting

| Issue | What to check |
| --- | --- |
| **Governed tenants** isn't available | Verify the account and tenant context and the availability of the preview in your environment. Don't assign Global Administrator solely to reveal the view. |
| The list is empty or a target is missing | Check the active direct relationship, active group membership, and current tenant context. Clear filters, refresh, or sign in again after access changes. |
| The tenant is listed but switching fails | Ask the target administrator to review delegated grants and sign-in requirements. |
| Access was recently removed | Refresh or sign in again after changes propagate. Check whether another active relationship still grants access. |
| Tenant names are similar or details appear unexpected | Verify the **Organization ID** and actual assigned permissions before making changes. |

For support, record the current tenant, target tenant ID, account context, failing step, UTC time, and error or correlation ID. Don't share access tokens, cookies, or credentials.