---
title: Troubleshoot writeback issues with HR provisioning - Microsoft Entra ID | Microsoft Learn
description: This article provides potential issues and resolutions so you can troubleshoot writeback issues with HR provisioning.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/app-provisioning/hr-writeback-issues
platformId: 87edd375-0556-4ab2-df8c-6b8f763470a2
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: ArvindHarinder1
ms.author: arvinh
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/22920db1-ad25-ec11-b6e6-000d3a4f0789
ms.service: entra-id
ms.subservice: app-provisioning
manager: arvinh
ms.topic: troubleshooting
ms.workload: identity
ms.date: 2025-03-04T00:00:00Z
ms.reviewer: chmutali
document_id: 68b5136c-54ac-e14d-f974-fb1b6ff26f55
document_version_independent_id: fbac30c5-42f9-d111-759a-81fbc6be6963
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/app-provisioning/hr-writeback-issues.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/app-provisioning/hr-writeback-issues
moniker_range_name: ''
source_path: docs/identity/app-provisioning/hr-writeback-issues.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/app-provisioning/hr-writeback-issues.md
---

# Troubleshoot writeback issues with HR provisioning - Microsoft Entra ID

## Null and empty values not processed as expected

**Applies to:**

- Workday Writeback
- SAP SuccessFactors Writeback

| Troubleshooting | Details |
| --- | --- |
| **Issue** | You successfully configured the Writeback app. You're getting null or empty value from Microsoft Entra ID. You expect the provisioning service to clear the corresponding email or phone number value in the HR app. But the operation fails. |
| **Cause** | The provisioning service doesn't have a default logic for null value processing. When the provisioning service gets an empty string from the source app, it tries to flow the value "as-is" to the target app. If Workday or SuccessFactors can't process empty values, then an error is returned. |
| **Resolution** | Update the attribute mapping to use expression mappings as recommended. |

**Recommended resolutions**

Let's say the attribute `telephoneNumber` mapped to SAP SuccessFactors attribute `businessPhoneNumber` may be null or empty in Microsoft Entra ID.

- Option 1: Define an expression to check for empty or null values using functions like [IIF,](functions-for-customizing-application-data#iif)[IsNullOrEmpty,](functions-for-customizing-application-data#isnullorempty)[Coalesce,](functions-for-customizing-application-data#coalesce) or [IsPresent](functions-for-customizing-application-data#ispresent) and pass a nonblank literal value (example: 000-000-0000 in this case).

    `IIF(IsNullOrEmpty([telephoneNumber]),"000-000-0000",[telephoneNumber])`
- Option 2: Use the function [IgnoreFlowIfNullOrEmpty](functions-for-customizing-application-data#ignoreflowifnullorempty) to drop empty or null attributes in the payload sent to SuccessFactors.

    `IgnoreFlowIfNullOrEmpty([telephoneNumber])`