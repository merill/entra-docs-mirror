---
title: Configure O'Reilly learning platform for Single sign-on with Microsoft Entra ID - Microsoft Entra ID | Microsoft Learn
description: Learn how to configure single sign-on between Microsoft Entra ID and O'Reilly learning platform.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/saas-apps/oreilly-learning-platform-tutorial
platformId: 6552d8da-6fa8-3c58-10f2-6999308f9ffb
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
document_id: 183dd8f8-3d57-0979-93b5-4ff9531e6ac0
document_version_independent_id: cf13e59d-f06e-476a-7d53-f91cb5e4ced5
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/saas-apps/oreilly-learning-platform-tutorial.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/saas-apps/oreilly-learning-platform-tutorial
moniker_range_name: ''
source_path: docs/identity/saas-apps/oreilly-learning-platform-tutorial.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/saas-apps/oreilly-learning-platform-tutorial.md
---

# Configure O'Reilly learning platform for Single sign-on with Microsoft Entra ID - Microsoft Entra ID

In this article, you learn how to integrate O'Reilly learning platform with Microsoft Entra ID. Microsoft Entra ID's integration with the O’Reilly learning platform allows you to enable single sign-on (SSO) with SAML. This creates a seamless login experience for end users. When you integrate O'Reilly learning platform with Microsoft Entra ID, you can:

- Control in Microsoft Entra ID who has access to O'Reilly learning platform.
- Enable your users to be automatically signed-in to O'Reilly learning platform with their Microsoft Entra accounts.
- Manage your accounts in one central location.

You need to configure and test Microsoft Entra single sign-on for O'Reilly learning platform in a test environment. O'Reilly learning platform supports both **SP** and **IDP** initiated single sign-on and **Just In Time** user provisioning. O'Reilly learning platform also supports [Automated user provisioning](oreilly-learning-platform-provisioning-tutorial).

## Prerequisites

To integrate Microsoft Entra ID with O'Reilly learning platform, you need:

- A Microsoft Entra user account. If you don't already have one, you can [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- One of the following roles: [Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#application-administrator), [Cloud Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator), or [Application Owner](/en-us/entra/fundamentals/users-default-permissions#owned-enterprise-applications).
- A Microsoft Entra subscription. If you don't have a subscription, you can get a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- O'Reilly learning platform single sign-on (SSO) enabled subscription.

## Add application and assign a test user

Before you begin the process of configuring single sign-on, you need to add the O'Reilly learning platform application from the Microsoft Entra gallery. You need a test user account to assign to the application and test the single sign-on configuration.

### Add O'Reilly learning platform from the Microsoft Entra gallery

Add O'Reilly learning platform from the Microsoft Entra application gallery to configure single sign-on with O'Reilly learning platform. For more information on how to add application from the gallery, see the [Quickstart: Add application from the gallery](../enterprise-apps/add-application-portal).

### Create and assign Microsoft Entra test user

Follow the guidelines in the [create and assign a user account](../enterprise-apps/add-application-portal-assign-users) article to create a test user account called B.Simon.

Alternatively, you can also use the [Enterprise App Configuration Wizard](https://portal.office.com/AdminPortal/home?Q=Docs#/azureadappintegration). In this wizard, you can add an application to your tenant, add users/groups to the app, and assign roles. The wizard also provides a link to the single sign-on configuration pane. [Learn more about Microsoft 365 wizards.](/en-us/microsoft-365/admin/misc/azure-ad-setup-guides).

## Configure Microsoft Entra SSO

Complete the following steps to enable Microsoft Entra single sign-on.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Entra ID** &gt; **Enterprise apps** &gt; **O'Reilly learning platform** &gt; **Single sign-on**.
3. On the **Select a single sign-on method** page, select **SAML**.
4. On the **Set up single sign-on with SAML** page, select the pencil icon for **Basic SAML Configuration** to edit the settings.

    ![Screenshot shows how to edit Basic SAML Configuration.](common/edit-urls.png)
5. On the **Basic SAML Configuration** section, perform the following steps:

    a. In the **Identifier** textbox, type a value using the following pattern: `urn:auth0:learning:<CONNECTION-NAME>`

    b. In the **Reply URL** textbox, type a URL using the following pattern: `https://sso.oreilly.com/login/callback?connection=<CONNECTION-NAME>`
6. If you wish to configure the application in **SP** initiated mode, then perform the following step:

    In the **Sign on URL** textbox, type a URL using the following pattern: `https://go.oreilly.com/<CONNECTION-NAME>`

    Note

    These values aren't real. Update these values with the actual Identifier, Reply URL and Sign on URL. Contact [O'Reilly learning platform Client support team](mailto:platform-integration@oreilly.com) to get these values. You can also refer to the patterns shown in the **Basic SAML Configuration** section.
7. On the **Set up single sign-on with SAML** page, in the **SAML Signing Certificate** section, select copy button to copy **App Federation Metadata Url** and save it on your computer.

    ![Screenshot shows the Certificate download link.](common/copy-metadataurl.png)

## Configure O'Reilly learning platform SSO

To configure single sign-on on **O'Reilly learning platform** side, you need to send the **App Federation Metadata Url** to [O'Reilly learning platform support team](mailto:platform-integration@oreilly.com). They set this setting to have the SAML SSO connection set properly on both sides.

### Create O'Reilly learning platform test user

In this section, a user called B.Simon is created in O'Reilly learning platform. O'Reilly learning platform supports just-in-time user provisioning, which is enabled by default. There's no action item for you in this section. If a user doesn't already exist in O'Reilly learning platform, a new one is commonly created after authentication.

## Test SSO

In this section, you test your Microsoft Entra single sign-on configuration with following options.

#### SP initiated:

- Select **Test this application**, this option redirects to O'Reilly learning platform Sign-on URL where you can initiate the login flow.
- Go to O'Reilly learning platform Sign-on URL directly and initiate the login flow from there.

#### IDP initiated:

- Select **Test this application**, and you should be automatically signed in to the O'Reilly learning platform for which you set up the SSO.

You can also use Microsoft My Apps to test the application in any mode. When you select the O'Reilly learning platform tile in the My Apps, if configured in SP mode you would be redirected to the application sign-on page for initiating the login flow and if configured in IDP mode, you should be automatically signed in to the O'Reilly learning platform for which you set up the SSO. For more information, see [Microsoft Entra My Apps](/en-us/azure/active-directory/manage-apps/end-user-experiences#azure-ad-my-apps).