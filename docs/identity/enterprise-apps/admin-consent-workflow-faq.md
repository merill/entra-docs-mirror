---
title: Frequently asked questions about the admin consent workflow - Microsoft Entra ID | Microsoft Learn
description: Find answers to frequently asked questions (FAQs) about the admin consent workflow.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/admin-consent-workflow-faq
platformId: 4d8cb3f5-d9f5-0c18-89f6-28876cbccfe2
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
ms.topic: faq
ms.date: 2022-05-27T00:00:00Z
ms.reviewer: ergreenl
ms.collection: M365-identity-device-management
ms.custom: enterprise-apps
document_id: b05e9501-9970-560d-a45c-5a705ab120bd
document_version_independent_id: a507819e-a4c0-7772-5e21-fd351bdb6028
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/enterprise-apps/admin-consent-workflow-faq.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/enterprise-apps/admin-consent-workflow-faq
moniker_range_name: ''
source_path: docs/identity/enterprise-apps/admin-consent-workflow-faq.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/enterprise-apps/admin-consent-workflow-faq.md
---

# Frequently asked questions about the admin consent workflow - Microsoft Entra ID

## I enabled a workflow, but when testing the functionality, why can’t I see the new “Approval required” prompt that allows me to request access?

After enabling the feature, it may take up to 60 minutes for users to see the update, though it's usually available to all users within a few minutes.

## As a reviewer, why can’t I see all pending requests?

Reviewers can only see admin requests that are created after they're designated as a reviewer. If you've recently been added as a reviewer, you won't see requests that were created before your assignment.

## As a reviewer, why do I see multiple requests for the same application?

If an application is configured to use static and dynamic consent to request access to their user’s data, you'll see two admin consent requests. One request represents the static consent permissions, and the other represents the dynamic consent permissions.

## As a requestor, can I check the status of my request?

No, requestors are only able to receive updates using email notifications.

## As a reviewer, is it possible to approve the application, but not for everyone?

If you're concerned about granting admin consent and allowing all users in the tenant to use the application, you should deny the request. You can then manually grant admin consent by restricting access to the application. Configure the application to require user assignment, and assign users or groups to the application to restrict access. For more information, see [Methods for assigning users and groups](assign-user-or-group-access-portal).

## I have an application that requires user assignment. A user that I assigned to an application is being asked to request admin consent instead of being able to consent themselves. Why is that?

When access to an application is restricted using the "user assignment required" setting, an administrator needs to consent to all the permissions requested by the application.