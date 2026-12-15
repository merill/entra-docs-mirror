---
title: View available backups in Microsoft Entra Backup and Recovery - Microsoft Entra | Microsoft Learn
description: Learn how to view available backups for your tenant in Microsoft Entra Backup and Recovery, including backup frequency, retention, and next steps
canonicalUrl: https://learn.microsoft.com/en-us/entra/backup/view-available-backups
platformId: af2a55c0-7941-75b7-c3f6-d027d0aeeb27
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: tafra00
ms.author: tazkiaafra
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
ms.service: entra-id
manager: tazkiaafra
ms.date: 2026-11-16T00:00:00Z
ms.topic: how-to
ai-usage: ai-assisted
document_id: efea1fa0-779a-040d-f032-ffd9e745fbe2
document_version_independent_id: efea1fa0-779a-040d-f032-ffd9e745fbe2
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/backup/view-available-backups.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: backup/view-available-backups
moniker_range_name: ''
source_path: docs/backup/view-available-backups.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/backup/view-available-backups.md
---

# View available backups in Microsoft Entra Backup and Recovery - Microsoft Entra

This article describes how to view available backups for your tenant in Microsoft Entra Backup and Recovery.

Microsoft Entra backups provide a point-in-time view of supported tenant objects and their attributes. Backups help administrators review changes and recover from accidental or unwanted modifications.

Key characteristics of Backup and Recovery:

- **One backup per day**: Microsoft Entra automatically creates one backup each day for your tenant.
- **Retention by plan**: Each backup is available for up to seven days with the Standard plan or 30 days with the Premium plan.
- **Non-editable**: Backups can't be modified or deleted.

## Prerequisites

To view available backups in your tenant, you must have the **Microsoft Entra Backup Reader** role or a higher-privileged role.

## View backups

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a **Microsoft Entra Backup Reader**.
2. Browse to **Backup and recovery**. The **Overview** page shows feature highlights, alerts, and recent activity.

    ![Screenshot of the Backup and recovery Overview page in the Microsoft Entra admin center, showing feature highlights and alerts.](media/view-available-backups/backup-recovery-overview.png#lightbox)
3. Select **Backups** to view the list of available backups for your tenant. Each backup shows its timestamp, backup ID, and plan. You can see up to seven backups with the Standard plan or 30 backups with the Premium plan.

    ![Screenshot of the Backups page showing available Premium backups with their timestamps, backup IDs, and plan.](media/view-available-backups/backups-list.png#lightbox)

From the **Backups** page, select a backup to [create a difference report](create-review-difference-reports) or [start a recovery](recover-objects).