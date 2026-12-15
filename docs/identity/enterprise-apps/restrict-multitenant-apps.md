---
title: Restrict multitenant Microsoft Entra apps - Microsoft Entra ID | Microsoft Learn
description: Require multitenant apps to explicitly list the tenants they'll operate in for increased security
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/restrict-multitenant-apps
platformId: 044a25aa-187f-054b-33ff-08654b459188
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: aricrowe57
ms.author: arcrowe
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/22920db1-ad25-ec11-b6e6-000d3a4f0789
ms.service: entra-id
ms.subservice: enterprise-apps
manager: arcrowe
ms.reviewer: arcrowe
ms.date: 2026-11-24T00:00:00Z
ms.topic: how-to
ms.localizationpriority: medium
ms.collection: RestrictedMode
audience: admin
ai-usage: ai-assisted
document_id: 775335ca-e98b-5527-8e69-a8775d6aca70
document_version_independent_id: 775335ca-e98b-5527-8e69-a8775d6aca70
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/enterprise-apps/restrict-multitenant-apps.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/enterprise-apps/restrict-multitenant-apps
moniker_range_name: ''
source_path: docs/identity/enterprise-apps/restrict-multitenant-apps.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/enterprise-apps/restrict-multitenant-apps.md
---

# Restrict multitenant Microsoft Entra apps - Microsoft Entra ID

Applications that accept tokens from any Microsoft Entra tenant significantly expand their attack surface. When an app doesn't explicitly restrict which tenants it can authenticate, any external tenant - including one controlled by a bad actor - can attempt to obtain tokens and interact with the app. Microsoft recommends that applications explicitly constrain the tenants they trust, limiting authentication to a defined set of known tenants. This reduces lateral movement risk and helps ensure apps are only accessed from environments they're designed to operate in.

Tenant administrators can require applications in their tenant to declare the tenants they're allowed to authenticate from. When this control is enabled, going forward, applications in the tenant must specify an allow list of tenant IDs they'll operate in. Over time, this drives a more secure-by-default posture as apps are created or updated, ensuring tenant boundaries are explicitly enforced. Existing applications aren't automatically restricted when the policy is applied; administrators can accelerate risk reduction by identifying unrestricted apps and updating them to declare their allowed tenants.

## Restrict app audience

Multitenant apps can be restricted in the Microsoft 365 admin center.

For required roles and access instructions, see [Baseline security mode settings](/en-us/microsoft-365/baseline-security-mode/baseline-security-mode-settings#before-you-begin).

1. Sign in to the [Microsoft 365 admin center](https://admin.microsoft.com) and go to **Settings** &gt; **Org settings** &gt; **Security and Privacy**.
2. Select **Baseline Security Mode**, find the **New apps require assignment of the tenants allowed to access them** setting, and switch the toggle to **On**.

Apps can also be restricted using the [Microsoft Entra admin center](https://aka.ms/app-mgmt-policy-ux). For more information, see [Configure app management policies](configure-app-management-policies).

Enabling this setting blocks both new and existing apps from becoming multitenant without restrictions. You can gauge the impact of enabling this setting by identifying recent creations of multitenant apps. From the Microsoft 365 admin center:

1. In the Microsoft 365 admin center, go to **Settings** &gt; **Org settings** &gt; **Security and Privacy**.
2. Select **Baseline Security Mode** and find the **New apps require assignment of the tenants allowed to access them** setting.
3. Select **download report** to view recent multitenant app creations in your organization.

## Restrict existing app audiences

Blocking creation of new unrestricted apps doesn't affect existing apps. Existing apps that already allow any tenant can be identified using the Microsoft 365 admin center.

1. In the Microsoft 365 admin center, go to **Settings** &gt; **Org settings** &gt; **Security and Privacy**.
2. Select **Baseline Security Mode** and find the **New apps require assignment of the tenants allowed to access them** setting.
3. Select **download report** to view existing unrestricted multitenant apps.

Identify the tenants where an existing multitenant app operates before adding them to its audience restrictions. Existing application audiences can be restricted using the [Microsoft Entra admin center](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade/quickStartType%7E/null/sourceType/Microsoft_AAD_IAM), [Microsoft Graph PowerShell](/en-us/powershell/module/microsoft.graph.beta.applications/update-mgbetaapplication?view=graph-powershell-beta&amp;preserve-view=true), or the [Microsoft Graph API](/en-us/graph/api/resources/signinaudiencerestrictionsbase?view=graph-rest-beta&amp;preserve-view=true).