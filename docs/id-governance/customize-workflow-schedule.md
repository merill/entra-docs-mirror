---
title: Customize a workflow schedule - Microsoft Entra ID Governance | Microsoft Learn
description: Learn how to customize the schedule of a lifecycle workflow.
canonicalUrl: https://learn.microsoft.com/en-us/entra/id-governance/customize-workflow-schedule
platformId: 4c411d92-5fb4-35c6-cbfb-f712858cde51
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
ms.subservice: lifecycle-workflows
ms.topic: how-to
ms.date: 2026-03-12T00:00:00Z
ms.reviewer: krbain
document_id: 630a7e46-8320-09e1-ea99-d44f82400331
document_version_independent_id: 55c068fb-7afb-7a25-584c-7f226abc61c1
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/id-governance/customize-workflow-schedule.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: id-governance/customize-workflow-schedule
moniker_range_name: ''
source_path: docs/id-governance/customize-workflow-schedule.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/id-governance/customize-workflow-schedule.md
---

# Customize a workflow schedule - Microsoft Entra ID Governance

When you create workflows by using lifecycle workflows, you can fully customize them to match the schedule that fits your organization's needs. By default, workflows are scheduled to run every 3 hours. But you can set the interval to be as frequent as 1 hour or as infrequent as 24 hours.

## Customize the schedule of workflows by using the Microsoft Entra admin center

Workflows that you create within lifecycle workflows follow the same schedule that you define on the **Workflow settings** pane. To adjust the schedule, follow these steps:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Lifecycle Workflows Administrator](../identity/role-based-access-control/permissions-reference#lifecycle-workflows-administrator).
2. Browse to **ID Governance** &gt; **Lifecycle workflows**.
3. On the **Lifecycle workflows** overview page, select **Workflow settings**.
4. On the **Workflow settings** pane, set the schedule of workflows as an interval of 1 to 24.

    ![Screenshot of the settings for a workflow schedule.](media/customize-workflow-schedule/workflow-schedule-settings.png)
5. Select **Save**.

## Customize the schedule of workflows by using Microsoft Graph

To schedule workflow settings by using the Microsoft Graph API, see [`lifecycleManagementSettings` resource type](/en-us/graph/api/resources/identitygovernance-lifecyclemanagementsettings).