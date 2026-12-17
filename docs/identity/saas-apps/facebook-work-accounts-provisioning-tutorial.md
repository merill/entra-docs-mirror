---
title: Configure Meta Work Accounts for automatic user provisioning with Microsoft Entra ID - Microsoft Entra ID | Microsoft Learn
description: Learn how to automatically provision and de-provision user accounts from Microsoft Entra ID to Meta Work Accounts.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/saas-apps/facebook-work-accounts-provisioning-tutorial
platformId: b2a26b8b-bb3d-24d0-cb2b-d12b46b6a19f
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
ms.custom: msecd-doc-authoring-1032
ai-usage: ai-assisted
document_id: e011cc34-d817-f8e3-62bc-d618dffb566a
document_version_independent_id: a659e696-5f6e-cd15-a012-9b7c6563e810
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/saas-apps/facebook-work-accounts-provisioning-tutorial.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/saas-apps/facebook-work-accounts-provisioning-tutorial
moniker_range_name: ''
source_path: docs/identity/saas-apps/facebook-work-accounts-provisioning-tutorial.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/saas-apps/facebook-work-accounts-provisioning-tutorial.md
---

# Configure Meta Work Accounts for automatic user provisioning with Microsoft Entra ID - Microsoft Entra ID

This article describes the steps you need to perform in both Meta Work Accounts and Microsoft Entra ID to configure automatic user provisioning. When configured, Microsoft Entra ID automatically provisions and de-provisions users and groups to [Meta Work Accounts](https://work.meta.com) using the Microsoft Entra provisioning service. For important details on what this service does, how it works, and frequently asked questions, see [Automate user provisioning and deprovisioning to SaaS applications with Microsoft Entra ID](../app-provisioning/user-provisioning).

Important

To improve the security posture of application provisioning, Microsoft is retiring the **OAuth 2.0 Authorization Code Grant** for this application.

**Migrate affected provisioning jobs to OAuth2 Client Credentials Grant by March 31, 2027**, to avoid disruption to provisioning. After this date, provisioning jobs that continue to use Authorization Code Grant might stop working and could eventually be removed from the service.

**This change doesn't affect SSO.** Existing provisioned users can continue signing in, but new users won't be provisioned and changes to existing users and groups won't be synchronized while provisioning isn't functioning.

Follow the [Meta Work Accounts SCIM migration guide](facebook-work-accounts-provisioning-tutorial#to-configure-automatic-user-provisioning-for-meta-work-accounts-in-microsoft-entra-id) to migrate to OAuth2 Client Credentials Grant.

## Capabilities supported

- Create users in Meta Work Accounts
- Remove users in Meta Work Accounts when they don't require access anymore
- Keep user attributes synchronized between Microsoft Entra ID and Meta Work Accounts
- Single sign-on to Meta Work Accounts (recommended)
- OAuth2 client credentials grant authentication supported

## Prerequisites

The scenario outlined in this article assumes that you already have the following prerequisites:

- [A Microsoft Entra tenant](../../identity-platform/quickstart-create-new-tenant)
- One of the following roles: [Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#application-administrator), [Cloud Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator), or [Application Owner](/en-us/entra/fundamentals/users-default-permissions#owned-enterprise-applications).
- An admin account in Work Accounts with the permission to change company settings and configure integrations.

## Step 1: Plan your provisioning deployment

1. Learn about [how the provisioning service works](../app-provisioning/user-provisioning).
2. Determine who's in [scope for provisioning](../app-provisioning/define-conditional-rules-for-provisioning-user-accounts).
3. Determine what data to [map between Microsoft Entra ID and Meta Work Accounts](../app-provisioning/customize-application-attributes).

## Step 2: Add Meta Work Accounts from the Microsoft Entra application gallery

Add Meta Work Accounts from the Microsoft Entra application gallery to start managing provisioning to Meta Work Accounts. If you have previously setup Meta Work Accounts for SSO, you can use the same application. However, we recommend that you create a separate app when testing out the integration initially. Learn more about adding an application from the gallery [here](../enterprise-apps/add-application-portal).

## Step 3: Define who is in scope for provisioning

The Microsoft Entra provisioning service allows you to scope who is provisioned based on assignment to the application, or based on attributes of the user or group. If you choose to scope who is provisioned to your app based on assignment, you can use the [steps to assign users and groups to the application](../enterprise-apps/assign-user-or-group-access-portal). If you choose to scope who is provisioned based solely on attributes of the user or group, you can [use a scoping filter](../app-provisioning/define-conditional-rules-for-provisioning-user-accounts).

- Start small. Test with a small set of users and groups before rolling out to everyone. When scope for provisioning is set to assigned users and groups, you can control this by assigning one or two users or groups to the app. When scope is set to all users and groups, you can specify an [attribute based scoping filter](../app-provisioning/define-conditional-rules-for-provisioning-user-accounts).
- If you need extra roles, you can [update the application manifest](../../identity-platform/howto-add-app-roles-in-apps) to add new roles.

## Step 4: Configure automatic user provisioning to Meta Work Accounts

This section guides you through the steps to configure the Microsoft Entra provisioning service to create, update, and disable users and/or groups in TestApp based on user and/or group assignments in Microsoft Entra ID.

### To configure automatic user provisioning for Meta Work Accounts in Microsoft Entra ID:

1. Sign in to the [Azure portal](https://portal.azure.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Microsoft Entra ID** &gt; **Enterprise applications**.
3. In the applications list, select **Meta Work Accounts**.
4. Select the **Provisioning** tab.
5. Set **+ New configuration**.

    ![Screenshot of Provisioning tab automatic.](common/application-provisioning.png)

    Important

    Configure OAuth-based provisioning admin credentials that require interactive consent in the [Azure portal](https://portal.azure.com). The Microsoft Entra admin center doesn't currently support this authorization flow. In the Azure portal, go to **Microsoft Entra ID** &gt; **Enterprise applications**, select your application, and then select **Provisioning** before you authorize access.
6. If you selected **OAuth2 client credentials grant** as the authentication method, input the **Tenant URL**, the **Client identifier**, the **Client secret** and the **OAuth token endpoint** which you have copied from Meta Work Accounts.

    ![Screenshot of showing the test connection.](media/facebook-work-accounts-provisioning-tutorial/oauth2-entra-configuration.png)
7. Select **Test Connection** to ensure Microsoft Entra ID can connect to Meta work accounts. If the connection fails, ensure your Meta work accounts account has Admin permissions and try again.
8. Select **Create** to create your configuration.
9. Select **Properties** in the **Overview** page.
10. Select the pencil to edit the properties. Enable notification emails and provide an email to receive quarantine emails. Enable accidental deletions prevention. Select **Apply** to save the changes.

    ![Screenshot of Provisioning properties.](common/provisioning-properties.png)
11. Select **Attribute Mapping** in the left panel and select **users**.
12. Review the user attributes that are synchronized from Microsoft Entra ID to Meta Work Accounts in the **Attribute-Mapping** section. The attributes selected as **Matching** properties are used to match the user accounts in Meta Work Accounts for update operations. If you choose to change the [matching target attribute](../app-provisioning/customize-application-attributes), you need to ensure that the Meta Work Accounts API supports filtering users based on that attribute. Select the **Save** button to commit any changes.

    | Attribute | Type | Supported for filtering |
    | --- | --- | --- |
    | userName | String | ✓ |
    | externalId | String |  |
    | active | Boolean |  |
    | title | String |  |
    | emails[type eq "work"].value | String |  |
    | preferredLanguage | String |  |
    | name.givenName | String |  |
    | name.familyName | String |  |
    | name.formatted | String |  |
    | addresses[type eq "work"].formatted | String |  |
    | addresses[type eq "work"].streetAddress | String |  |
    | addresses[type eq "work"].locality | String |  |
    | addresses[type eq "work"].region | String |  |
    | addresses[type eq "work"].postalCode | String |  |
    | addresses[type eq "work"].country | String |  |
    | phoneNumbers[type eq "work"].value | String |  |
    | urn:ietf:params:scim:schemas:extension:enterprise:2.0:User:employeeNumber | String |  |
    | urn:ietf:params:scim:schemas:extension:enterprise:2.0:User:department | String |  |
13. To configure scoping filters, refer to the following instructions provided in the [Scoping filter article](../app-provisioning/define-conditional-rules-for-provisioning-user-accounts).
14. Use [on-demand provisioning](../app-provisioning/provision-on-demand) to validate sync with a small number of users before deploying more broadly in your organization.
15. When you're ready to provision, select **Start Provisioning** from the **Overview** page.

## Step 5: Monitor your deployment

Once you configure provisioning, use the following resources to monitor your deployment:

1. Use the [provisioning logs](../monitoring-health/concept-provisioning-logs) to determine which users are provisioned successfully or unsuccessfully
2. Check the [progress bar](../app-provisioning/application-provisioning-when-will-provisioning-finish-specific-user) to see the status of the provisioning cycle and how close it's to completion
3. If the provisioning configuration seems to be in an unhealthy state, the application goes into quarantine. Learn more about quarantine states the [application provisioning quarantine status](../app-provisioning/application-provisioning-quarantine-status) article.