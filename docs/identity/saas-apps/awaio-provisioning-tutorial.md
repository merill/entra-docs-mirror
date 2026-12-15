---
title: Configure Awaio for automatic user provisioning with Microsoft Entra ID - Microsoft Entra ID | Microsoft Learn
description: Learn how to automatically provision and de-provision user accounts from Microsoft Entra ID to Awaio.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/saas-apps/awaio-provisioning-tutorial
platformId: 88220069-2aa3-f40f-9eeb-1bbea116289e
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
ms.date: 2026-12-10T00:00:00Z
document_id: 1b3e882f-af6a-6118-9a69-dd0b6c4a7cae
document_version_independent_id: 1b3e882f-af6a-6118-9a69-dd0b6c4a7cae
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/saas-apps/awaio-provisioning-tutorial.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/saas-apps/awaio-provisioning-tutorial
moniker_range_name: ''
source_path: docs/identity/saas-apps/awaio-provisioning-tutorial.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/saas-apps/awaio-provisioning-tutorial.md
---

# Configure Awaio for automatic user provisioning with Microsoft Entra ID - Microsoft Entra ID

This article describes the steps you need to perform in both Awaio and Microsoft Entra ID to configure automatic user provisioning. When configured, Microsoft Entra ID automatically provisions and de-provisions users to [Awaio](https://www.awaio.com/) using the Microsoft Entra provisioning service. For important details on what this service does, how it works, and frequently asked questions, see [Automate user provisioning and deprovisioning to SaaS applications with Microsoft Entra ID](../app-provisioning/user-provisioning).

## Capabilities supported

- Create users in Awaio.
- Remove users in Awaio when they don't require access anymore.
- Keep user attributes synchronized between Microsoft Entra ID and Awaio.
- Code Auth Grant flow authentication supported.

## Prerequisites

The scenario outlined in this article assumes that you already have the following prerequisites:

- [A Microsoft Entra tenant](../../identity-platform/quickstart-create-new-tenant).
- One of the following roles: [Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#application-administrator), [Cloud Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator), or [Application Owner](/en-us/entra/fundamentals/users-default-permissions#owned-enterprise-applications).
- A user account in Awaio with Admin permissions.
- An Awaio subscription. SSO and provisioning with Microsoft are included in every Awaio plan, and both are optional. Awaio also supports sign-in with Google and with email and password.
- **Optional:** Microsoft Entra ID P1 or P2, to assign *groups* to Awaio App. Without P1, you can assign individual users only. Group-based provisioning needs group assignment.

## Step 1: Plan your provisioning deployment

1. Learn about [how the provisioning service works](../app-provisioning/user-provisioning).
2. Determine who's in [scope for provisioning](../app-provisioning/define-conditional-rules-for-provisioning-user-accounts).
3. Determine what data to [map between Microsoft Entra ID and Awaio](../app-provisioning/customize-application-attributes).

## Step 2: Configure Awaio to support provisioning with Microsoft Entra ID

1. In Awaio App, browse to **Members** &gt; **Provisioning (SCIM)**, and set up a **Microsoft Entra ID** integration.
2. Choose how long the client secret lasts: one, two or three years.
3. Copy the **Tenant URL**, the **OAuth token endpoint**, the **Client identifier** and the **Client secret**. The client secret is shown only once. If you lose it, select **Add secret** to create a new one.

    ![Screenshot of the Provisioning (SCIM) page in the Awaio admin portal, with the group mappings and the connection details highlighted.](media/awaio-provisioning-tutorial/scim-provisioning.png)

## Step 3: Add Awaio from the Microsoft Entra application gallery

Add Awaio from the Microsoft Entra application gallery to start managing provisioning to Awaio. If you have previously setup Awaio for SSO, you can use the same application. However, we recommend that you create a separate app when testing out the integration initially. Learn more about adding an application from the gallery [here](../enterprise-apps/add-application-portal).

## Step 4: Define who is in scope for provisioning

The Microsoft Entra provisioning service allows you to scope who is provisioned based on assignment to the application, or based on attributes of the user or group. If you choose to scope who is provisioned to your app based on assignment, you can use the [steps to assign users and groups to the application](../enterprise-apps/assign-user-or-group-access-portal). If you choose to scope who is provisioned based solely on attributes of the user or group, you can [use a scoping filter](../app-provisioning/define-conditional-rules-for-provisioning-user-accounts).

- Start small. Test with a small set of users and groups before rolling out to everyone. When scope for provisioning is set to assigned users and groups, you can control this by assigning one or two users or groups to the app. When scope is set to all users and groups, you can specify an [attribute based scoping filter](../app-provisioning/define-conditional-rules-for-provisioning-user-accounts).
- If you need extra roles, you can [update the application manifest](../../identity-platform/howto-add-app-roles-in-apps) to add new roles.

## Step 5: Configure automatic user provisioning to Awaio in Microsoft Entra ID

### To configure automatic user provisioning for Awaio in Microsoft Entra ID:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Entra ID** &gt; **Enterprise apps**

    ![Screenshot of Enterprise applications blade.](common/enterprise-applications.png)
3. In the applications list, select **Awaio**.

    ![Screenshot of the Awaio link in the Applications list.](common/all-applications.png)
4. Select the **Provisioning** tab.

    ![Screenshot of Provisioning tab,](common/provisioning.png)
5. Select **+ New configuration**.

    ![Screenshot of Provisioning tab automatic.](common/application-provisioning.png)
6. select **OAuth2 Client Credentials Grant** as the authentication method, input the **Tenant URL**, the **OAuth token endpoint**, the **Client identifier** and the **Client secret** which you have copied from Awaio. Select **Test Connection** to ensure Microsoft Entra ID can connect to Awaio. If the connection fails, ensure your Awaio account has the required admin permissions and try again.
7. Select **Create** to create your configuration.
8. Select **Properties** on the **Overview** page.
9. Select the **Edit** icon to edit the properties. Enable notification emails and provide an email to receive quarantine notifications. Enable **Accidental deletions prevention**. Select **Apply** to save the changes.

    ![Screenshot of Provisioning properties.](common/provisioning-properties.png)
10. Select **Attribute Mapping** in the left panel and select **users**.
11. Review the user attributes that are synchronized from Microsoft Entra ID to Awaio in the **Attribute-Mapping** section. The attributes selected as **Matching** properties are used to match the user accounts in Awaio for update operations. If you choose to change the [matching target attribute](../app-provisioning/customize-application-attributes), you need to ensure that the Awaio API supports filtering users based on that attribute. Select the **Save** button to commit any changes.

    | Attribute | Type | Supported for filtering | Required by Awaio |
    | --- | --- | --- | --- |
    | userName | String | ✓ | ✓ |
    | emails[type eq "work"].value | String | ✓ |  |
    | name.givenName | String |  | ✓ |
    | name.familyName | String |  | ✓ |
    | externalId | String |  | ✓ |
    | members | String |  | ✓ |
    | displayname | String |  | ✓ |
12. To configure scoping filters, refer to the instructions provided in the [Scoping filter article](../app-provisioning/define-conditional-rules-for-provisioning-user-accounts).
13. Use [on-demand provisioning](../app-provisioning/provision-on-demand) to validate sync with a small number of users before deploying more broadly in your organization.
14. When you're ready to provision, select **Start Provisioning** from the **Overview** page.

## Step 6: Monitor your deployment

Once you configure provisioning, use the following resources to monitor your deployment:

1. Use the [provisioning logs](../monitoring-health/concept-provisioning-logs) to determine which users are provisioned successfully or unsuccessfully
2. Check the [progress bar](../app-provisioning/application-provisioning-when-will-provisioning-finish-specific-user) to see the status of the provisioning cycle and how close it's to completion
3. If the provisioning configuration seems to be in an unhealthy state, the application goes into quarantine. Learn more about quarantine states the [application provisioning quarantine status](../app-provisioning/application-provisioning-quarantine-status) article.