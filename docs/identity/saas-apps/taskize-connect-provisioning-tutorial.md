---
title: Configure Taskize Connect for automatic user provisioning with Microsoft Entra ID - Microsoft Entra ID | Microsoft Learn
description: Learn how to automatically provision and de-provision user accounts from Microsoft Entra ID to Taskize Connect.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/saas-apps/taskize-connect-provisioning-tutorial
platformId: d402bed4-3690-7314-519d-bc8b59a06c1c
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: ArvindHarinder1
ms.author: arvinh
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/22920db1-ad25-ec11-b6e6-000d3a4f0789
ms.reviewer: jomondi
ms.service: entra-id
ms.subservice: saas-apps
manager: arvinh
ms.topic: how-to
ms.date: 2026-12-15T00:00:00Z
document_id: b4246d97-7990-4c4b-1e14-924c09738fa4
document_version_independent_id: fd675778-90d5-dfaa-24df-eb3dc873c65c
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/saas-apps/taskize-connect-provisioning-tutorial.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/saas-apps/taskize-connect-provisioning-tutorial
moniker_range_name: ''
source_path: docs/identity/saas-apps/taskize-connect-provisioning-tutorial.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/saas-apps/taskize-connect-provisioning-tutorial.md
---

# Configure Taskize Connect for automatic user provisioning with Microsoft Entra ID - Microsoft Entra ID

This article describes the steps you need to perform in both Taskize Connect and Microsoft Entra ID to configure automatic user provisioning. When configured, Microsoft Entra ID automatically provisions and de-provisions users and groups to [Taskize Connect](https://www.taskize.com/) using the Microsoft Entra provisioning service. For important details on what this service does, how it works, and frequently asked questions, see [Automate user provisioning and deprovisioning to SaaS applications with Microsoft Entra ID](../app-provisioning/user-provisioning).

Important

To improve the security posture of application provisioning, Microsoft is retiring the **OAuth 2.0 Authorization Code Grant** for this application. **Migrate affected provisioning jobs to Workload Identity based or Client Credential Grant authentication by March 31, 2027**, to avoid disruption to provisioning. After this date, provisioning jobs that continue to use Authorization Code Grant might stop working and could eventually be removed from the service. **This change doesn't affect SSO.** Existing provisioned users can continue signing in, but new users won't be provisioned and changes to existing users and groups won't be synchronized while provisioning isn't functioning.

## Capabilities Supported

- Create users in Taskize Connect.
- Remove users in Taskize Connect when they don't require access anymore.
- Keep user attributes synchronized between Microsoft Entra ID and Taskize Connect.
- Provision groups and group memberships in Taskize Connect
- [Single sign-on](taskize-connect-tutorial) to Taskize Connect (recommended).
- OAuth2 Client Credentials Grant authentication supported.

## Prerequisites

The scenario outlined in this article assumes that you already have the following prerequisites:

- [A Microsoft Entra tenant](../../identity-platform/quickstart-create-new-tenant).
- One of the following roles: [Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#application-administrator), [Cloud Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator), or [Application Owner](/en-us/entra/fundamentals/users-default-permissions#owned-enterprise-applications).
- A [Taskize Connect](https://www.taskize.com/) tenant.
- A user account in Taskize Connect with Admin permission.

## Step 1: Plan your provisioning deployment

1. Learn about [how the provisioning service works](../app-provisioning/user-provisioning).
2. Determine who's in [scope for provisioning](../app-provisioning/define-conditional-rules-for-provisioning-user-accounts).
3. Determine what data to [map between Microsoft Entra ID and Taskize Connect](../app-provisioning/customize-application-attributes).

## Step 2: Configure Taskize Connect to support provisioning with Microsoft Entra ID

To configure Taskize Connect to support provisioning with Microsoft Entra ID, contact [Taskize Connect support team](mailto:support@taskize.com).

## Step 3: Add Taskize Connect from the Microsoft Entra application gallery

Add Taskize Connect from the Microsoft Entra application gallery to start managing provisioning to Taskize Connect. If you have previously setup Taskize Connect for SSO, you can use the same application. However, we recommend that you create a separate app when testing out the integration initially. Learn more about adding an application from the gallery [here](../enterprise-apps/add-application-portal).

## Step 4: Define who is in scope for provisioning

The Microsoft Entra provisioning service allows you to scope who is provisioned based on assignment to the application, or based on attributes of the user or group. If you choose to scope who is provisioned to your app based on assignment, you can use the [steps to assign users and groups to the application](../enterprise-apps/assign-user-or-group-access-portal). If you choose to scope who is provisioned based solely on attributes of the user or group, you can [use a scoping filter](../app-provisioning/define-conditional-rules-for-provisioning-user-accounts).

- Start small. Test with a small set of users and groups before rolling out to everyone. When scope for provisioning is set to assigned users and groups, you can control this by assigning one or two users or groups to the app. When scope is set to all users and groups, you can specify an [attribute based scoping filter](../app-provisioning/define-conditional-rules-for-provisioning-user-accounts).
- If you need extra roles, you can [update the application manifest](../../identity-platform/howto-add-app-roles-in-apps) to add new roles.

## Step 5: Configure automatic user provisioning to Taskize Connect

This section guides you through the steps to configure the Microsoft Entra provisioning service to create, update, and disable users and/or groups in Taskize Connect based on user and/or group assignments in Microsoft Entra ID.

### To configure automatic user provisioning for Taskize Connect in Microsoft Entra ID:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Entra ID** &gt; **Enterprise apps**

    ![Enterprise applications blade](common/enterprise-applications.png)
3. In the applications list, select **Taskize Connect**.

    ![The Taskize Connect link in the Applications list](common/all-applications.png)
4. Select the **Provisioning** tab.

    ![Provisioning tab](common/provisioning.png)
5. Select **+ New configuration**.

    ![Screenshot of Provisioning tab automatic.](common/application-provisioning.png)
6. If you selected **OAuth2 client credentials grant** as the authentication method, input the **Tenant URL**, the **Client identifier**, the **Client secret** and the **OAuth token endpoint** which you have copied from Taskize Connect.

    ![Screenshot of showing the test connection.](media/taskize-connect-provisioning-tutorial/oauth2-entra-configuration.png)
7. Select **Test Connection** to ensure Microsoft Entra ID can connect toTaskize Connect. If the connection fails, ensure yourTaskize Connect account has Admin permissions and try again.
8. Select **Create** to create your configuration.
9. Select **Properties** on the **Overview** page.
10. Select the **Edit** icon to edit the properties. Enable notification emails and provide an email to receive quarantine emails. Enable accidental deletions prevention. Select **Apply** to save the changes.

    ![Screenshot of Provisioning properties.](common/provisioning-properties.png)
11. Select **Attribute Mapping** in the left panel and select **users**.
12. Review the user attributes that are synchronized from Microsoft Entra ID to Taskize Connect in the **Attribute-Mapping** section. The attributes selected as **Matching** properties are used to match the user accounts in Taskize Connect for update operations. If you choose to change the [matching target attribute](../app-provisioning/customize-application-attributes), you need to ensure that the Taskize Connect API supports filtering users based on that attribute. Select the **Save** button to commit any changes.

    | Attribute | Type | Supported for filtering |
    | --- | --- | --- |
    | userName | String | ✓ |
    | active | Boolean |  |
    | displayName | String |  |
    | name.formatted | String |  |
    | externalId | String |  |
13. Select **Groups**.
14. Review the group attributes that are synchronized from Microsoft Entra ID to Taskize Connect in the **Attribute-Mapping** section. The attributes selected as **Matching** properties are used to match the groups in Taskize Connect for update operations. Select the **Save** button to commit any changes.

    | Attribute | Type | Supported for filtering |
    | --- | --- | --- |
    | displayName | String | ✓ |
    | externalId | String |  |
    | members | Reference |  |
15. To configure scoping filters, refer to the following instructions provided in the [Scoping filter article](../app-provisioning/define-conditional-rules-for-provisioning-user-accounts).
16. Use [on-demand provisioning](../app-provisioning/provision-on-demand) to validate sync with a small number of users before deploying more broadly in your organization.
17. When you're ready to provision, select **Start Provisioning** from the **Overview** page.

## Step 6: Monitor your deployment

Once you configure provisioning, use the following resources to monitor your deployment:

1. Use the [provisioning logs](../monitoring-health/concept-provisioning-logs) to determine which users are provisioned successfully or unsuccessfully
2. Check the [progress bar](../app-provisioning/application-provisioning-when-will-provisioning-finish-specific-user) to see the status of the provisioning cycle and how close it's to completion
3. If the provisioning configuration seems to be in an unhealthy state, the application goes into quarantine. Learn more about quarantine states the [application provisioning quarantine status](../app-provisioning/application-provisioning-quarantine-status) article.