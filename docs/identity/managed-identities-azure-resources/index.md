---
title: Microsoft Entra managed identities for Azure resources documentation - Managed identities for Azure resources | Microsoft Learn
description: Learn how to use managed identities for Azure resources in Microsoft Entra ID.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/
platformId: bc8e71a6-11fe-e086-ec80-56a5f553bc6d
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: landing
summary: Learn how to use managed identities in Microsoft Entra ID.
schema: Landing
author: linkhp
ms.author: lipar
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
ms.service: entra-id
ms.subservice: managed-identities
manager: lipar
ms.topic: landing-page
ms.date: 2025-01-15T00:00:00Z
document_id: 58281697-10d2-8497-7fbd-2ff0dbbcbde9
document_version_independent_id: 1359ac31-a75a-42e4-44fb-e08cdd39fe93
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/managed-identities-azure-resources/index.yml
site_name: Docs
depot_name: MSDN.entra-docs
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/managed-identities-azure-resources/index
moniker_range_name: ''
source_path: docs/identity/managed-identities-azure-resources/index.yml
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/managed-identities-azure-resources/index.yml
---

# Managed identities for Azure resources documentation

Learn how to use managed identities in Microsoft Entra ID.

## About managed identities

### Overview

- [What is managed identities for Azure resources?](overview)

## Configure managed identities on Azure virtual machines

### How-To Guide

- [Portal](qs-configure-portal-windows-vmss)
- [CLI](qs-configure-cli-windows-vmss)
- [PowerShell](qs-configure-powershell-windows-vmss)
- [Azure Resource Manager Template](qs-configure-template-windows-vmss)
- [REST](qs-configure-rest-vmss)

## Use managed identities on VMs

### How-To Guide

- [Acquire an access token](qs-configure-rest-vmss)
- [Sign in to PowerShell and CLI](how-to-use-vm-sign-in)
- [Use with Azure SDK](how-to-use-vm-sdk)

## Configuring applications

### How-To Guide

- [Configure an application to trust a managed identity (preview)](/en-us/entra/workload-id/workload-identity-federation-config-app-trust-managed-identity?toc=/entra/identity/managed-identities-azure-resources/toc.json)

## Assign a managed identity access to another Azure resource

### How-To Guide

- [Portal](how-to-configure-managed-identities-scale-sets?pivots=identity-mi-methods-azp)
- [CLI](how-to-assign-access-azure-resource?pivots=identity-mi-access-cli)
- [PowerShell](how-to-assign-access-azure-resource?pivots=identity-mi-access-powershell)