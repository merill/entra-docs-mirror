---
title: Configure Cimpl for Single sign-on with Microsoft Entra ID - Microsoft Entra ID | Microsoft Learn
description: Learn how to configure single sign-on between Microsoft Entra ID and Cimpl.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/saas-apps/cimpl-tutorial
platformId: e77d0274-09e1-bec0-2d2b-e0094c8808f7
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
document_id: 76279799-2a34-31f6-63e4-5ca42c06295e
document_version_independent_id: f3f24898-c715-7f2d-5277-460428eeef0e
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/saas-apps/cimpl-tutorial.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/saas-apps/cimpl-tutorial
moniker_range_name: ''
source_path: docs/identity/saas-apps/cimpl-tutorial.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/saas-apps/cimpl-tutorial.md
---

# Configure Cimpl for Single sign-on with Microsoft Entra ID - Microsoft Entra ID

In this article, you learn how to integrate Cimpl with Microsoft Entra ID. When you integrate Cimpl with Microsoft Entra ID, you can:

- Control in Microsoft Entra ID who has access to Cimpl.
- Enable your users to be automatically signed-in to Cimpl with their Microsoft Entra accounts.
- Manage your accounts in one central location.

## Prerequisites

The scenario outlined in this article assumes that you already have the following prerequisites:

- A Microsoft Entra user account with an active subscription. If you don't already have one, you can [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- One of the following roles:
    - [Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#application-administrator)
    - [Cloud Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator)
    - [Application Owner](/en-us/entra/fundamentals/users-default-permissions#owned-enterprise-applications).

- Cimpl single sign-on (SSO) enabled subscription.

## Scenario description

In this article, you configure and test Microsoft Entra single sign-on in a test environment.

- Cimpl supports **SP** initiated SSO.

## Add Cimpl from the gallery

To configure the integration of Cimpl into Microsoft Entra ID, you need to add Cimpl from the gallery to your list of managed SaaS apps.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Entra ID** &gt; **Enterprise apps** &gt; **New application**.
3. In the **Add from the gallery** section, type **Cimpl** in the search box.
4. Select **Cimpl** from results panel and then add the app. Wait a few seconds while the app is added to your tenant.

Alternatively, you can also use the [Enterprise App Configuration Wizard](https://portal.office.com/AdminPortal/home?Q=Docs#/azureadappintegration). In this wizard, you can add an application to your tenant, add users/groups to the app, assign roles, and walk through the SSO configuration as well. [Learn more about Microsoft 365 wizards](/en-us/microsoft-365/admin/misc/azure-ad-setup-guides).

## Configure and test Microsoft Entra SSO for Cimpl

Configure and test Microsoft Entra SSO with Cimpl using a test user called **B.Simon**. For SSO to work, you need to establish a link relationship between a Microsoft Entra user and the related user in Cimpl.

To configure and test Microsoft Entra SSO with Cimpl, perform the following steps:

1. **Configure Microsoft Entra SSO**- to enable your users to use this feature.
    1. **Create a Microsoft Entra test user** - to test Microsoft Entra single sign-on with B.Simon.
    2. **Assign the Microsoft Entra test user** - to enable B.Simon to use Microsoft Entra single sign-on.
2. **Configure Cimpl SSO**- to configure the single sign-on settings on application side.
    1. **Create Cimpl test user** - to have a counterpart of B.Simon in Cimpl that's linked to the Microsoft Entra representation of user.
3. **Test SSO** - to verify whether the configuration works.

## Configure Microsoft Entra SSO

Follow these steps to enable Microsoft Entra SSO.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Entra ID** &gt; **Enterprise apps** &gt; **Cimpl** &gt; **Single sign-on**.
3. On the **Select a single sign-on method** page, select **SAML**.
4. On the **Set up single sign-on with SAML** page, select the pencil icon for **Basic SAML Configuration** to edit the settings.

    ![Edit Basic SAML Configuration](common/edit-urls.png)
5. On the **Basic SAML Configuration** section, perform the following steps:

    a. In the **Identifier (Entity ID)** text box, type a URL using the following pattern: `https://sso.etelesolv.com/<TENANTNAME>`

    b. In the **Sign on URL** text box, type a URL using the following pattern: `https://sso.etelesolv.com/<TENANTNAME>`

    Note

    These values aren't real. Update these values with the actual Identifier and Sign on URL. Contact Cimpl team at **+1 866-982-8250** to get these values.
6. On the **Set up Single Sign-On with SAML** page, in the **SAML Signing Certificate** section, select **Download** to download the **Certificate (Base64)** from the given options as per your requirement and save it on your computer.

    ![The Certificate download link](common/certificatebase64.png)
7. On the **Set up Cimpl** section, copy the appropriate URL(s) as per your requirement.

    ![Copy configuration URLs](common/copy-configuration-urls.png)

### Create and assign Microsoft Entra test user

Follow the guidelines in the [create and assign a user account](../enterprise-apps/add-application-portal-assign-users) quickstart to create a test user account called B.Simon.

## Configure Cimpl SSO

To configure single sign-on on **Cimpl** side, you need to send the downloaded **Certificate (Base64)** and appropriate copied URLs from the application configuration to Cimpl support at **+1 866-982-8250**. They set this setting to have the SAML SSO connection set properly on both sides.

### Create Cimpl test user

The objective of this section is to create a user called Britta Simon in Cimpl. Work with Cimpl support at **+1 866-982-8250** to add the users in the Cimpl account.

## Test SSO

In this section, you test your Microsoft Entra single sign-on configuration with following options.

- Select **Test this application**, this option redirects to Cimpl Sign-on URL where you can initiate the login flow.
- Go to Cimpl Sign-on URL directly and initiate the login flow from there.
- You can use Microsoft My Apps. When you select the Cimpl tile in the My Apps, this option redirects to Cimpl Sign-on URL. For more information, see [Microsoft Entra My Apps](/en-us/azure/active-directory/manage-apps/end-user-experiences#azure-ad-my-apps).