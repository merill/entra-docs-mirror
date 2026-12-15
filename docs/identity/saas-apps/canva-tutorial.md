---
title: Configure Canva for Single sign-on with Microsoft Entra ID - Microsoft Entra ID | Microsoft Learn
description: Learn how to configure single sign-on between Microsoft Entra ID and Canva.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/saas-apps/canva-tutorial
platformId: 6808bde8-2776-8a1a-5c62-d66c44ba0edd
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
document_id: b44fd5ee-6e84-5ade-18ef-04d8c5e52d0f
document_version_independent_id: 8dc8a8ee-b63c-b2c4-a878-1e9c1cbf996d
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/saas-apps/canva-tutorial.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/saas-apps/canva-tutorial
moniker_range_name: ''
source_path: docs/identity/saas-apps/canva-tutorial.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/saas-apps/canva-tutorial.md
---

# Configure Canva for Single sign-on with Microsoft Entra ID - Microsoft Entra ID

In this article, you learn how to integrate Canva with Microsoft Entra ID. Canva is your photo editor, video editor, and graphic design tool all in one app. Create stunning social media posts, videos, cards, flyers, photo collages & more. When you integrate Canva with Microsoft Entra ID, you can:

- Control in Microsoft Entra ID who has access to Canva.
- Enable your users to be automatically signed-in to Canva with their Microsoft Entra accounts.
- Manage your accounts in one central location.

You'll configure and test Microsoft Entra single sign-on for Canva in a test environment. Canva supports **IDP** initiated single sign-on and **Just In Time** user provisioning. Canva also supports [Automated user provisioning](canva-provisioning-tutorial).

## Prerequisites

To integrate Microsoft Entra ID with Canva, you need:

- A Microsoft Entra user account. If you don't already have one, you can [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- One of the following roles: [Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#application-administrator), [Cloud Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator), or [Application Owner](/en-us/entra/fundamentals/users-default-permissions#owned-enterprise-applications).
- A Microsoft Entra subscription. If you don't have a subscription, you can get a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- Canva single sign-on (SSO) enabled subscription.

## Add application and assign a test user

Before you begin the process of configuring single sign-on, you need to add the Canva application from the Microsoft Entra gallery. You need a test user account to assign to the application and test the single sign-on configuration.

### Add Canva from the Microsoft Entra gallery

Add Canva from the Microsoft Entra application gallery to configure single sign-on with Canva. For more information on how to add application from the gallery, see the [Quickstart: Add application from the gallery](../enterprise-apps/add-application-portal).

### Create and assign Microsoft Entra test user

Follow the guidelines in the [create and assign a user account](../enterprise-apps/add-application-portal-assign-users) article to create a test user account called B.Simon.

Alternatively, you can also use the [Enterprise App Configuration Wizard](https://portal.office.com/AdminPortal/home?Q=Docs#/azureadappintegration). In this wizard, you can add an application to your tenant, add users/groups to the app, and assign roles. The wizard also provides a link to the single sign-on configuration pane. [Learn more about Microsoft 365 wizards.](/en-us/microsoft-365/admin/misc/azure-ad-setup-guides).

## Configure Microsoft Entra SSO

Complete the following steps to enable Microsoft Entra single sign-on.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Entra ID** &gt; **Enterprise apps** &gt; **Canva** &gt; **Single sign-on**.
3. On the **Select a single sign-on method** page, select **SAML**.
4. On the **Set up single sign-on with SAML** page, select the pencil icon for **Basic SAML Configuration** to edit the settings.

    ![Screenshot shows how to edit Basic SAML Configuration.](common/edit-urls.png)
5. On the **Basic SAML Configuration** section, the user doesn't have to perform any step as the app is already pre-integrated with Azure.
6. Your Canva application expects the SAML assertions in a specific format, which requires you to add custom attribute mappings to your SAML token attributes configuration. The following screenshot shows an example for this. The default value of **Unique User Identifier** is **user.userprincipalname** but Canva expects this to be mapped with the user's object id. For that you can use **user.objectid** attribute from the list or use the appropriate attribute value based on your organization configuration and select Name identifier format as **Persistent** from the dropdown.

    ![Screenshot shows the image of custom attribute mappings.](common/default-attributes.png)
7. On the **Set-up single sign-on with SAML** page, in the **SAML Signing Certificate** section, find **Certificate (Base64)** and select **Download** to download the certificate and save it on your computer.

    ![Screenshot shows the Certificate download link.](common/certificatebase64.png)
8. On the **Set up Canva** section, copy the appropriate URL(s) based on your requirement.

    ![Screenshot shows to copy configuration appropriate URL.](common/copy-configuration-urls.png)

## Configure Canva SSO

To configure single sign-on on **Canva** side, you need to send the downloaded **Certificate (Base64)** and appropriate copied URLs from the application configuration to [Canva support team](mailto:support@canva.com). They set this setting to have the SAML SSO connection set properly on both sides.

### Create Canva test user

In this section, a user called B.Simon is created in Canva. Canva supports just-in-time user provisioning, which is enabled by default. There's no action item for you in this section. If a user doesn't already exist in Canva, a new one is commonly created after authentication.

## Test SSO

In this section, you test your Microsoft Entra single sign-on configuration with following options.

- Select **Test this application**, and you should be automatically signed in to the Canva for which you set up the SSO.
- You can use Microsoft My Apps. When you select the Canva tile in the My Apps, you should be automatically signed in to the Canva for which you set up the SSO. For more information, see [Microsoft Entra My Apps](/en-us/azure/active-directory/manage-apps/end-user-experiences#azure-ad-my-apps).