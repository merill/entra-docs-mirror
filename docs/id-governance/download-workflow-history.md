---
title: Download workflow history reports - Microsoft Entra ID Governance | Microsoft Learn
description: This article guides a user on downloading the history of a Lifecycle workflow.
canonicalUrl: https://learn.microsoft.com/en-us/entra/id-governance/download-workflow-history
platformId: 2ce42e21-be94-fe36-15ca-b0a23a482ea5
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
document_id: 6f64ab26-e63e-3223-613e-79feaba0abe3
document_version_independent_id: 6f64ab26-e63e-3223-613e-79feaba0abe3
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/id-governance/download-workflow-history.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: id-governance/download-workflow-history
moniker_range_name: ''
source_path: docs/id-governance/download-workflow-history.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/id-governance/download-workflow-history.md
---

# Download workflow history reports - Microsoft Entra ID Governance

The Lifecycle Workflows history feature allows you to view details about the actions of a workflow such as when it runs, processes a task, or processes a user. From the Microsoft Entra admin center, you're able to filter this information up to 30 days from when the action was taken. To store this information for a longer period of time, you can save the history as a CSV report. This article walks you through how you can download these reports.

## Download the history report of a workflow by using the Microsoft Entra admin center

To download the history report of a workflow by using the Microsoft Entra admin center, follow these steps:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Lifecycle Workflows Administrator](../identity/role-based-access-control/permissions-reference#lifecycle-workflows-administrator).
2. Browse to **ID Governance** &gt; **Lifecycle workflows** &gt; **Workflows**.
3. Select the workflow you want to download the history of.
4. On the workflow overview screen, select **Workflow history** under the **Activity** bar on the left.
5. The Workflow history screen shows the history of a workflow from the view of Users, runs, and Tasks. For more information on workflow history, see [Lifecycle Workflows history](lifecycle-workflow-history). ![Screenshot of the workflow history screen.](media/download-workflow-history/workflow-history-screen.png)
6. On the workflow history page that you want to download a report of, the applied filters are included in your report. When these selected filters match what you want in your report, select **Download**. ![Screenshot of download location on workflow history screen.](media/download-workflow-history/workflow-history-screen-download.png)
7. On the download pane, you see the type of report you're downloading at the top, and it's also present in the default name of the CSV report.

    ![Screenshot of the workflow history download pane.](media/download-workflow-history/history-download-pane.png)
8. Select **Download**.

Note

You can download up to 100,000 records in a report. If you want to download more, use the [Lifecycle Workflow reporting API](/en-us/graph/api/resources/identitygovernance-lifecycleworkflows-reporting-overview).