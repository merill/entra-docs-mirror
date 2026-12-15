---
title: View app role audit history in PIM (preview) - Microsoft Entra ID Governance | Microsoft Learn
description: Learn how to view application-level and personal app role audit history in Microsoft Entra Privileged Identity Management during preview.
canonicalUrl: https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/app-roles-audit
platformId: 6ce68787-8214-463e-45a7-b09bc82912e6
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: tamimsangrar
ms.author: tamimsangrar
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
ms.service: entra-id-governance
ms.subservice: privileged-identity-management
manager: tamimsangrar
ms.topic: how-to
ms.date: 2026-10-29T00:00:00Z
ms.custom: pim, msecd-doc-authoring-1031
ai-usage: ai-generated
document_id: 546fae84-a77c-5112-c346-5f924a124ed9
document_version_independent_id: 546fae84-a77c-5112-c346-5f924a124ed9
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/id-governance/privileged-identity-management/app-roles-audit.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: id-governance/privileged-identity-management/app-roles-audit
moniker_range_name: ''
source_path: docs/id-governance/privileged-identity-management/app-roles-audit.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/id-governance/privileged-identity-management/app-roles-audit.md
---

# View app role audit history in PIM (preview) - Microsoft Entra ID Governance

Microsoft Entra Privileged Identity Management (PIM) for app roles is in preview. Use resource and personal audit history to investigate app role assignment changes, activation activity, and role-setting changes.

## Prerequisites

PIM for app roles (preview) requires Microsoft Entra ID Governance licenses.

To view **Resource audit**, you must own the target service principal or have one of the administrative roles listed in [Role assignment conditions](app-roles-assign#permissions).

## View resource audit history

Use **Resource audit** to investigate the app role activity recorded for the selected application.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com).
2. Browse to **ID Governance** &gt; **Privileged Identity Management** &gt; **App Roles (Preview)**.
3. Select the application you want to view audit history for.
4. Expand **Activity**, and then select **Resource audit**.
5. Use **Time span**, **Audit type**, **Original requestor**, and **Subject type** to narrow the results.
6. Use **Search by requestor, resource, primary target or subject** to find relevant entries.
7. Review the **Time**, **Requestor**, **Action**, **Resource name**, **Primary target**, **Subject**, and **Status** columns.
8. Select an entry to open **Audit details**. Review its **Action**, **Status**, and **Status Reason**, together with the other available details.
9. Select **Close** to return to the list. Use **Refresh** to reload the audit view.

**Audit details** includes **Date**, **Requestor**, **Action**, **Resource**, **Scope**, **Primary target**, **Subject**, **Type**, **Reason**, **Ticket system**, **Ticket number**, **Status**, **Status Reason**, and **Correlation ID**. Some fields can be empty or show a dash for a particular event.

## View my audit

Use **My audit** to review app role activity associated with your account for the selected application.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com).
2. Browse to **ID Governance** &gt; **Privileged Identity Management** &gt; **App Roles (Preview)**.
3. Select the application you want to view audit history for.
4. Expand **Activity**, and then select **My audit**.
5. Set **Time span** to **Last day**, **Last week**, **Last month**, or **Custom**.
6. Use **Audit type** to choose **All**, **Eligible**, **Assigned**, **Activated**, or **Active (Assigned + Activated)**.
7. Use **Subject type** and **Search by requestor, resource, primary target or subject** to narrow the results.
8. Select an entry to inspect **Audit details**. Review the recorded action, status, and other available fields, and select **Close** when you finish.

## Export audit history

The audit toolbar provides **Export**. The following steps describe the **Export Audits** dialog shown from **My audit**.

1. Open **My audit**, and select **Export**.
2. Under **Select the format of file**, choose **CSV** or **JSON**.
3. Enter **Name of the file**.
4. Select **Start** to begin the export.