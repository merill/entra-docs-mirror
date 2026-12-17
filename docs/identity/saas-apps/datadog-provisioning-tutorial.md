---
title: Configure Datadog for automatic user provisioning with Microsoft Entra ID - Microsoft Entra ID | Microsoft Learn
description: Learn how to automatically provision and de-provision user accounts from Microsoft Entra ID to Datadog.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/saas-apps/datadog-provisioning-tutorial
platformId: be1e2e36-f594-579d-6759-540920c726d2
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
ms.date: 2026-12-02T00:00:00Z
document_id: c3cab121-9f05-e6a8-6d9a-ca538a870d54
document_version_independent_id: 9879305b-e6bb-d76f-00bf-34bda427ffb5
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/saas-apps/datadog-provisioning-tutorial.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/saas-apps/datadog-provisioning-tutorial
moniker_range_name: ''
source_path: docs/identity/saas-apps/datadog-provisioning-tutorial.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/saas-apps/datadog-provisioning-tutorial.md
---

# Configure Datadog for automatic user provisioning with Microsoft Entra ID - Microsoft Entra ID

This article describes the steps you need to perform in both Datadog and Microsoft Entra ID to configure automatic user provisioning. When configured, Microsoft Entra ID automatically provisions and de-provisions users to [Datadog](https://www.datadog.com/) using the Microsoft Entra provisioning service. For important details on what this service does, how it works, and frequently asked questions, see [Automate user provisioning and deprovisioning to SaaS applications with Microsoft Entra ID](../app-provisioning/user-provisioning).

## Supported capabilities

Datadog supports the following provisioning and access capabilities:

- Create users in Datadog.
- Remove users in Datadog when they don't require access anymore.
- Keep user attributes synchronized between Microsoft Entra ID and Datadog.
- [Single sign-on](datadog-tutorial) to Datadog (recommended).
- long lived bearer token and workload identity federation (WIF) authentication supported.

Note

Group provisioning is turned off by default. To provision groups and group memberships to Datadog, enable group provisioning under **Mappings** in your Datadog provisioning configuration. For steps, see Configure automatic user provisioning to Datadog.

## Prerequisites

The scenario outlined in this article assumes that you already have the following prerequisites:

- [A Microsoft Entra tenant](../../identity-platform/quickstart-create-new-tenant)
- One of the following roles: [Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#application-administrator), [Cloud Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator), or [Application Owner](/en-us/entra/fundamentals/users-default-permissions#owned-enterprise-applications).
- A user account in Datadog with Admin permissions.

## Step 1: Plan your provisioning deployment

Before you configure provisioning, complete the following planning tasks:

- Learn about [how the provisioning service works](../app-provisioning/user-provisioning).
- Determine who's in [scope for provisioning](../app-provisioning/define-conditional-rules-for-provisioning-user-accounts).
- Determine what data to [map between Microsoft Entra ID and Datadog](../app-provisioning/customize-application-attributes).

## Step 2: Configure Datadog to support provisioning with Microsoft Entra ID

Contact Datadog support to configure Datadog to support provisioning with Microsoft Entra ID.

## Step 3: Add Datadog from the Microsoft Entra application gallery

Add Datadog from the Microsoft Entra application gallery to start managing provisioning to Datadog. If you have previously setup Datadog for SSO you can use the same application. However it's recommended that you create a separate app when testing out the integration initially. Learn more about how to [add an application from the gallery](../enterprise-apps/add-application-portal).

## Step 4: Define who is in scope for provisioning

Use the following steps to define which users and groups are included in provisioning:

The Microsoft Entra provisioning service allows you to scope who is provisioned based on assignment to the application, or based on attributes of the user or group. If you choose to scope who is provisioned to your app based on assignment, you can use the [steps to assign users and groups to the application](../enterprise-apps/assign-user-or-group-access-portal). If you choose to scope who is provisioned based solely on attributes of the user or group, you can [use a scoping filter](../app-provisioning/define-conditional-rules-for-provisioning-user-accounts).

- Start small. Test with a small set of users and groups before rolling out to everyone. When scope for provisioning is set to assigned users and groups, you can control this by assigning one or two users or groups to the app. When scope is set to all users and groups, you can specify an [attribute based scoping filter](../app-provisioning/define-conditional-rules-for-provisioning-user-accounts).
- If you need extra roles, you can [update the application manifest](../../identity-platform/howto-add-app-roles-in-apps) to add new roles.

## Step 5: Configure automatic user provisioning to Datadog

The following procedure explains how to configure the Microsoft Entra provisioning service to create, update, and disable users in Datadog based on user assignments in Microsoft Entra ID.

### To configure automatic user provisioning for Datadog in Microsoft Entra ID:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Entra ID** &gt; **Enterprise apps**

    ![Screenshot of Enterprise applications blade.](common/enterprise-applications.png)
3. In the applications list, select **Datadog**.

    ![Screenshot of the Datadog link in the Applications list.](common/all-applications.png)
4. Select the **Provisioning** tab.

    ![Screenshot of Provisioning tab.](common/provisioning.png)
5. Set **+ New configuration**.

    ![Screenshot of Provisioning tab automatic.](common/application-provisioning.png)
6. Under **Authentication** method, choose the **workload identity based authentication** option.

    ![Screenshot of showing the workload identity based authentication.](media/datadog-provisioning-tutorial/authentication.png)
7. In the **Application API URL**, paste the application API URL value.
8. Register a new workload identity or select one already configured for this integration.
9. Keep the Entra configuration open. Copy the **Token Issuer**, **JWKS URL**, **Subject** **Audience**, and **Authorized Party** values from it into Datadog.
10. In the **OAuth token endpoint** and **Client identifier** fields, please input their respective values, please refer to the [Microsoft’s workload identity setup guide](https://github.com/AzureAD/SCIMReferenceCode/blob/master/Workload-Identity-Federation-for-SCIM-Provisioning.md#wif-configuration-flow-3-step-admin-setup).
11. Select **Test Connection** to ensure Microsoft Entra ID can connect to Datadog. If the connection fails, ensure your Datadog account has Admin permissions and try again.
12. For **Long lived bearer token** authentication method, in the **Tenant URL** field, input your Datadog Tenant URL and Secret Token. Select **Test Connection** to ensure Microsoft Entra ID can connect to Datadog. If the connection fails, ensure your Datadog account has the required admin permissions and try again.

    ![Screenshot of Provisioning test connection.](common/provisioning-test-connection.png)
13. Select **Create** to create your configuration.
14. Select **Properties** in the **Overview** page.
15. Select the pencil to edit the properties. Enable notification emails and provide an email to receive quarantine emails. Enable accidental deletions prevention. Select **Apply** to save the changes.

    ![Screenshot of Provisioning properties.](common/provisioning-properties.png)
16. Select **Attribute Mapping** in the left panel and select **users**.
17. Review the user attributes that are synchronized from Microsoft Entra ID to Datadog in the **Attribute-Mapping** section. The attributes selected as **Matching** properties are used to match the user accounts in Datadog for update operations. If you choose to change the [matching target attribute](../app-provisioning/customize-application-attributes), you need to ensure that the Datadog API supports filtering users based on that attribute. Select the **Save** button to commit any changes.

    | Attribute | Type | Supported for filtering | Required by Datadog |
    | --- | --- | --- | --- |
    | userName | String | ✓ | ✓ |
    | active | Boolean |  |  |
    | title | string |  |  |
    | emails[type eq "work"].value | String |  |  |
    | name.formatted | String |  |  |
18. **Optional**: To provision groups to Datadog, enable group provisioning. Group provisioning is turned off by default.

    1. Under the **Mappings** section, select **Provision Microsoft Entra ID Groups**.
    2. Set **Enabled** to **Yes**.
    3. Select **Save**.

    Note

    If you don't enable group provisioning, only users are provisioned to Datadog. Existing user provisioning isn't affected by this setting.
19. Review the group attributes that are synchronized from Microsoft Entra ID to Datadog in the **Attribute-Mapping** section. The attributes selected as **Matching** properties are used to match the groups in Datadog for update operations. Select the **Save** button to commit any changes.

    | Attribute | Type | Supported for filtering | Required by Datadog |
    | --- | --- | --- | --- |
    | displayName | String | ✓ | ✓ |
    | externalId | String |  |  |
    | members | Reference |  |  |
20. To configure scoping filters, see the [Define scoping filters for provisioning user accounts](../app-provisioning/define-conditional-rules-for-provisioning-user-accounts).
21. Use [on-demand provisioning](../app-provisioning/provision-on-demand) to validate sync with a small number of users before deploying more broadly in your organization.
22. When you're ready to provision, select **Start Provisioning** from the **Overview** page.

## Step 6: Monitor your deployment

After you enable provisioning, use the following guidance to monitor sync activity and troubleshoot issues:

Once you configure provisioning, use the following resources to monitor your deployment:

1. Use the [provisioning logs](../monitoring-health/concept-provisioning-logs) to determine which users are provisioned successfully or unsuccessfully
2. Check the [progress bar](../app-provisioning/application-provisioning-when-will-provisioning-finish-specific-user) to see the status of the provisioning cycle and how close it's to completion
3. If the provisioning configuration seems to be in an unhealthy state, the application goes into quarantine. Learn more about quarantine states the [application provisioning quarantine status](../app-provisioning/application-provisioning-quarantine-status) article.