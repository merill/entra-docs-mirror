---
title: Troubleshoot user creation issues with HR provisioning - Microsoft Entra ID | Microsoft Learn
description: Learn how to troubleshoot user creation issues with HR provisioning
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/app-provisioning/hr-user-creation-issues
platformId: cf601d5e-e785-8d8e-5db1-35dc4a7394eb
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
ms.date: 2026-08-20T00:00:00Z
ms.reviewer: chmutali
ai-usage: ai-assisted
document_id: 105208c8-512c-37a7-55b8-9fef3e1b8eb4
document_version_independent_id: e2061c62-7321-59d7-be5e-35b1297069d9
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/app-provisioning/hr-user-creation-issues.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/app-provisioning/hr-user-creation-issues
moniker_range_name: ''
source_path: docs/identity/app-provisioning/hr-user-creation-issues.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/app-provisioning/hr-user-creation-issues.md
---

# Troubleshoot user creation issues with HR provisioning - Microsoft Entra ID

## Null and empty values during user creation

**Applies to:**

- Workday to on-premises Active Directory user provisioning
- Workday to Microsoft Entra user provisioning
- SAP SuccessFactors to on-premises Active Directory user provisioning
- SAP SuccessFactors to Microsoft Entra user provisioning

| Troubleshooting | Details |
| --- | --- |
| **Issue** | The HR app returns a null or empty value during user creation, and the resulting target value doesn't match the intended behavior. For provisioning to on-premises Active Directory, the create operation might fail with the error message: `InvalidAttributeSyntax-LdapErr: The syntax is invalid. The parameter is incorrect. Error in attribute conversion operation, data 0, v3839`. |
| **Cause** | Attribute value clearing is disabled by default. If null value flow isn't enabled for both the source attribute and target mapping, the provisioning service might ignore the source value or pass an empty string to the target. The on-premises Active Directory connector can't set an empty string and returns the LDAP error. |
| **Resolution** | Check the provisioning logs and identify the source and target attributes associated with the null or empty value. Then configure the mapping based on whether the target attribute should remain empty, receive a fallback value, or ignore the source value. |

**Recommended resolutions**

Let's say the Workday attribute `BusinessTitle`, which maps to the Active Directory attribute `jobTitle`, can be null or empty.

- To leave the optional target attribute empty during creation and clear it during future updates, [enable attribute value clearing](clear-attribute-values) for both the source attribute and target mapping. If you configure **Default value if null**, the provisioning service uses that value during creation only.
- To populate a required target attribute with a nonblank fallback value, use the [Switch](functions-for-customizing-application-data#switch) function. For example, `Switch([BusinessTitle],[BusinessTitle],"","N/A")`.
- To ignore the null or empty source value instead of clearing the target attribute, use the [IgnoreFlowIfNullOrEmpty](functions-for-customizing-application-data#ignoreflowifnullorempty) function. For example, `IgnoreFlowIfNullOrEmpty([BusinessTitle])`.