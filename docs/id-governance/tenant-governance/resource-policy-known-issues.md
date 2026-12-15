---
title: Microsoft Entra resource policy known issues (preview) - Microsoft Entra ID Governance | Microsoft Learn
description: Understand resource policy assignment propagation and collect diagnostics for unexpected policy behavior.
canonicalUrl: https://learn.microsoft.com/en-us/entra/id-governance/tenant-governance/resource-policy-known-issues
platformId: ac0825c9-b3f3-8bff-eaa0-7e251424348a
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
ms.topic: reference
ms.date: 2026-11-11T00:00:00Z
ai-usage: ai-generated
document_id: 06545a5f-9d9d-d603-d6c4-4fa3b2a03fa3
document_version_independent_id: 06545a5f-9d9d-d603-d6c4-4fa3b2a03fa3
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/id-governance/tenant-governance/resource-policy-known-issues.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: id-governance/tenant-governance/resource-policy-known-issues
moniker_range_name: ''
source_path: docs/id-governance/tenant-governance/resource-policy-known-issues.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/id-governance/tenant-governance/resource-policy-known-issues.md
---

# Microsoft Entra resource policy known issues (preview) - Microsoft Entra ID Governance

Use this article with [Test and troubleshoot a resource policy](resource-policy-test-troubleshoot) when policy management or request-time behavior differs from your expectations.

## Assignment changes aren't immediately reflected in requests

Assignment changes can take up to 10 minutes to affect incoming requests. Use `evaluateAssignedPolicies` to test saved settings without that delay, then wait for [assignment propagation](resource-policy-evaluation#assignment-propagation) before testing real requests again.

## Report an unexpected result

Collect the operation, approximate time, request correlation information, assignment reference, policy version, enforcement mode, and available evaluation error details. Remove secrets and unnecessary personal data before sharing diagnostic information.