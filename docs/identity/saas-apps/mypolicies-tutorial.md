---
title: Configure myPolicies for Single sign-on with Microsoft Entra ID - Microsoft Entra ID | Microsoft Learn
description: Learn how to configure single sign-on between Microsoft Entra ID and myPolicies.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/saas-apps/mypolicies-tutorial
platformId: 7601a39a-2f41-f08b-a1b7-49f7fd369f8a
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
ms.date: 2025-03-25T00:00:00Z
document_id: 0fd800ed-bf36-05aa-c992-9fba42b42530
document_version_independent_id: 3c23f151-e53f-5c64-7888-c37db085823c
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/saas-apps/mypolicies-tutorial.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/saas-apps/mypolicies-tutorial
moniker_range_name: ''
source_path: docs/identity/saas-apps/mypolicies-tutorial.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/saas-apps/mypolicies-tutorial.md
---

# Configure myPolicies for Single sign-on with Microsoft Entra ID - Microsoft Entra ID

In this article, you learn how to integrate myPolicies with Microsoft Entra ID. When you integrate myPolicies with Microsoft Entra ID, you can:

- Control in Microsoft Entra ID who has access to myPolicies.
- Enable your users to be automatically signed-in to myPolicies with their Microsoft Entra accounts.
- Manage your accounts in one central location.

## Prerequisites

The scenario outlined in this article assumes that you already have the following prerequisites:

- A Microsoft Entra user account with an active subscription. If you don't already have one, you can [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- One of the following roles:
    - [Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#application-administrator)
    - [Cloud Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator)
    - [Application Owner](/en-us/entra/fundamentals/users-default-permissions#owned-enterprise-applications).

- myPolicies single sign-on (SSO) enabled subscription.

## Scenario description

In this article, you configure and test Microsoft Entra single sign-on in a test environment.

- myPolicies supports **IDP** initiated SSO.
- myPolicies supports [Automated user provisioning](mypolicies-provisioning-tutorial).

## Add myPolicies from the gallery

To configure the integration of myPolicies into Microsoft Entra ID, you need to add myPolicies from the gallery to your list of managed SaaS apps.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Entra ID** &gt; **Enterprise apps** &gt; **New application**.
3. In the **Add from the gallery** section, type **myPolicies** in the search box.
4. Select **myPolicies** from results panel and then add the app. Wait a few seconds while the app is added to your tenant.

Alternatively, you can also use the [Enterprise App Configuration Wizard](https://portal.office.com/AdminPortal/home?Q=Docs#/azureadappintegration). In this wizard, you can add an application to your tenant, add users/groups to the app, assign roles, and walk through the SSO configuration as well. [Learn more about Microsoft 365 wizards.](/en-us/microsoft-365/admin/misc/azure-ad-setup-guides)

## Configure and test Microsoft Entra SSO for myPolicies

Configure and test Microsoft Entra SSO with myPolicies using a test user called **B.Simon**. For SSO to work, you need to establish a link relationship between a Microsoft Entra user and the related user in myPolicies.

To configure and test Microsoft Entra SSO with myPolicies, perform the following steps:

1. **Configure Microsoft Entra SSO**- to enable your users to use this feature.
    1. **Create a Microsoft Entra test user** - to test Microsoft Entra single sign-on with B.Simon.
    2. **Assign the Microsoft Entra test user** - to enable B.Simon to use Microsoft Entra single sign-on.
2. **Configure myPolicies SSO**- to configure the single sign-on settings on application side.
    1. **Create myPolicies test user** - to have a counterpart of B.Simon in myPolicies that's linked to the Microsoft Entra representation of user.
3. **Test SSO** - to verify whether the configuration works.

## Configure Microsoft Entra SSO

Follow these steps to enable Microsoft Entra SSO.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Entra ID** &gt; **Enterprise apps** &gt; **myPolicies** &gt; **Single sign-on**.
3. On the **Select a single sign-on method** page, select **SAML**.
4. On the **Set up single sign-on with SAML** page, select the pencil icon for **Basic SAML Configuration** to edit the settings.

    ![Edit Basic SAML Configuration](common/edit-urls.png)
5. On the **Set up Single Sign-On with SAML** page, perform the following steps:

    a. In the **Identifier** text box, type a URL using the following pattern: `https://<tenantname>.mypolicies.com/`

    b. In the **Reply URL** text box, type a URL using the following pattern: `https://<tenantname>.mypolicies.com/users/auth/saml/callback`

    Note

    These values aren't real. Update these values with the actual Identifier and Reply URL. Contact [myPolicies Client support team](mailto:support@mypolicies.com) to get these values. You can also refer to the patterns shown in the **Basic SAML Configuration** section.
6. On the **Set up Single Sign-On with SAML** page, in the **SAML Signing Certificate** section, select **Download** to download the **Certificate (Base64)** from the given options as per your requirement and save it on your computer.

    ![The Certificate download link](common/certificatebase64.png)
7. On the **Set up myPolicies** section, copy the appropriate URL(s) as per your requirement.

    ![Copy configuration URLs](common/copy-configuration-urls.png)

### Create and assign Microsoft Entra test user

Follow the guidelines in the [create and assign a user account](../enterprise-apps/add-application-portal-assign-users) quickstart to create a test user account called B.Simon.

## Configure myPolicies SSO

To configure single sign-on on **myPolicies** side, you need to send the downloaded **Certificate (Base64)** and appropriate copied URLs from the application configuration to [myPolicies support team](mailto:support@mypolicies.com). They set this setting to have the SAML SSO connection set properly on both sides.

### Create myPolicies test user

In this section, you create a user called Britta Simon in myPolicies. Work with [myPolicies support team](mailto:support@mypolicies.com) to add the users in the myPolicies platform. Users must be created and activated before you use single sign-on.

myPolicies also supports automatic user provisioning, you can find more details [here](mypolicies-provisioning-tutorial) on how to configure automatic user provisioning.

## Test SSO

In this section, you test your Microsoft Entra single sign-on configuration with following options.

- Select **Test this application**, and you should be automatically signed in to the myPolicies for which you set up the SSO.
- You can use Microsoft My Apps. When you select the myPolicies tile in the My Apps, you should be automatically signed in to the myPolicies for which you set up the SSO. For more information, see [Microsoft Entra My Apps](/en-us/azure/active-directory/manage-apps/end-user-experiences#azure-ad-my-apps).