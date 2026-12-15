---
title: Automatic formation of governance relationships - Microsoft Entra ID Governance | Microsoft Learn
description: Learn how Microsoft Entra Tenant Governance automatically establishes governance relationships when you create add-on tenants using secure tenant creation.
canonicalUrl: https://learn.microsoft.com/en-us/entra/id-governance/tenant-governance/automatic-governance-relationships
platformId: d8375569-cbbb-c5cd-36cc-995740081f40
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: AlexFilipin
ms.author: alfilipi
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
ms.service: entra-id-governance
manager: alfilipi
ms.topic: concept-article
ms.date: 2026-03-26T00:00:00Z
ai-usage: ai-assisted
document_id: 226145df-d76e-93da-1614-8f57c0036549
document_version_independent_id: 226145df-d76e-93da-1614-8f57c0036549
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/id-governance/tenant-governance/automatic-governance-relationships.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: id-governance/tenant-governance/automatic-governance-relationships
moniker_range_name: ''
source_path: docs/id-governance/tenant-governance/automatic-governance-relationships.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/id-governance/tenant-governance/automatic-governance-relationships.md
---

# Automatic formation of governance relationships - Microsoft Entra ID Governance

When a permissioned user in your organization creates a new tenant using the secure add-on tenant creation feature, Microsoft Entra can automatically establish a governance relationship to the newly created tenant on your behalf.

If you defined a default [governance policy template](governance-policy-templates), a new governance relationship forms between the home (governing) tenant and the newly created add-on (governed) tenant, using the default policy template.

If roles and permissions haven't been defined in the default governance policy template, a governance relationship won't be established when a new add-on tenant is created. Changes to the template don't affect governance relationships that have already been established.

## Microsoft Entra ID Free billing asset

When you create a new Microsoft Entra tenant using the secure add-on tenant creation feature, you're prompted to select an existing subscription and resource group from your billing account. When you create your new tenant, Microsoft generates a new billing asset called **Entra ID Free** under that subscription and resource group, which links to the newly created tenant.

The subscription tracks new tenants created with the same billing account, allowing you to maintain an inventory of all new tenants. The subscription also helps prove tenant ownership and helps regain administrative access if you ever lose it. To learn more, see [Microsoft Entra ID Free](/en-us/azure/cost-management-billing/manage/microsoft-entra-id-free).