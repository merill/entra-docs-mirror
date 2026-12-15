---
title: Configure SURFsecureID - Azure MFA for Single sign-on with Microsoft Entra ID - Microsoft Entra ID | Microsoft Learn
description: Learn how to configure single sign-on between Microsoft Entra ID and SURFsecureID - Azure MFA.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/saas-apps/surfsecureid-azure-mfa-tutorial
platformId: d41996a8-68ea-524e-0499-0479074f694d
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
ms.date: 2025-05-20T00:00:00Z
document_id: d22759e4-8deb-c685-d8b4-96b254875de3
document_version_independent_id: 7b67a96b-70cc-a136-623e-3aa58df3f4a0
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/saas-apps/surfsecureid-azure-mfa-tutorial.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/saas-apps/surfsecureid-azure-mfa-tutorial
moniker_range_name: ''
source_path: docs/identity/saas-apps/surfsecureid-azure-mfa-tutorial.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/saas-apps/surfsecureid-azure-mfa-tutorial.md
---

# Configure SURFsecureID - Azure MFA for Single sign-on with Microsoft Entra ID - Microsoft Entra ID

In this article, you learn how to integrate SURFsecureID - Azure MFA with Microsoft Entra ID. When you integrate SURFsecureID - Azure MFA with Microsoft Entra ID, you can:

- Control in Microsoft Entra ID who has access to SURFsecureID - Azure MFA.
- Enable your users to be automatically signed-in to SURFsecureID - Azure MFA with their Microsoft Entra accounts.
- Manage your accounts in one central location.

## Prerequisites

The scenario outlined in this article assumes that you already have the following prerequisites:

- A Microsoft Entra user account with an active subscription. If you don't already have one, you can [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- One of the following roles:
    - [Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#application-administrator)
    - [Cloud Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator)
    - [Application Owner](/en-us/entra/fundamentals/users-default-permissions#owned-enterprise-applications).

- SURFsecureID - Azure MFA single sign-on (SSO) enabled subscription.

## Scenario description

In this article, you configure and test Microsoft Entra SSO in a test environment.

- SURFsecureID - Azure MFA supports **SP** initiated SSO.

Note

Identifier of this application is a fixed string value so only one instance can be configured in one tenant.

## Add SURFsecureID - Azure MFA from the gallery

To configure the integration of SURFsecureID - Azure MFA into Microsoft Entra ID, you need to add SURFsecureID - Azure MFA from the gallery to your list of managed SaaS apps.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Entra ID** &gt; **Enterprise apps** &gt; **New application**.
3. In the **Add from the gallery** section, type **SURFsecureID - Azure MFA** in the search box.
4. Select **SURFsecureID - Azure MFA** from results panel and then add the app. Wait a few seconds while the app is added to your tenant.

Alternatively, you can also use the [Enterprise App Configuration Wizard](https://portal.office.com/AdminPortal/home?Q=Docs#/azureadappintegration). In this wizard, you can add an application to your tenant, add users/groups to the app, assign roles, and walk through the SSO configuration as well. [Learn more about Microsoft 365 wizards.](/en-us/microsoft-365/admin/misc/azure-ad-setup-guides)

## Configure and test Microsoft Entra SSO for SURFsecureID - Azure MFA

Configure and test Microsoft Entra SSO with SURFsecureID - Azure MFA using a test user called **B.Simon**. For SSO to work, you need to establish a link relationship between a Microsoft Entra user and the related user in SURFsecureID - Azure MFA.

To configure and test Microsoft Entra SSO with SURFsecureID - Azure MFA, perform the following steps:

1. **Configure Microsoft Entra SSO**- to enable your users to use this feature.
    1. **Create a Microsoft Entra test user** - to test Microsoft Entra single sign-on with B.Simon.
    2. **Assign the Microsoft Entra test user** - to enable B.Simon to use Microsoft Entra single sign-on.
2. **Configure SURFsecureID - Azure MFA SSO**- to configure the single sign-on settings on application side.
    1. **Create SURFsecureID - Azure MFA test user** - to have a counterpart of B.Simon in SURFsecureID - Azure MFA that's linked to the Microsoft Entra representation of user.
3. **Test SSO** - to verify whether the configuration works.

## Configure Microsoft Entra SSO

Follow these steps to enable Microsoft Entra SSO.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Entra ID** &gt; **Enterprise apps** &gt; **SURFsecureID - Azure MFA** &gt; **Single sign-on**.
3. On the **Select a single sign-on method** page, select **SAML**.
4. On the **Set up single sign-on with SAML** page, select the pencil icon for **Basic SAML Configuration** to edit the settings.

    ![Edit Basic SAML Configuration](common/edit-urls.png)
5. On the **Basic SAML Configuration** section, perform the following steps:

    a. In the **Identifier (Entity ID)** text box, type one of the following URLs:

    | **Environment** | **URL** |
    | --- | --- |
    | Staging | `https://azuremfa.test.surfconext.nl/saml/metadata` |
    | Production | `https://azuremfa.surfconext.nl/saml/metadata` |

    b. In the **Reply URL** textbox, type one of the following URLs:

    | **Environment** | **URL** |
    | --- | --- |
    | Staging | `https://azuremfa.test.surfconext.nl/saml/acs` |
    | Production | `https://azuremfa.surfconext.nl/saml/acs` |

    b. In the **Sign on URL** text box, type one of the following URLs:

    | **Environment** | **URL** |
    | --- | --- |
    | Staging | `https://sa.test.surfconext.nl` |
    | Production | `https://sa.surfconext.nl` |
6. SURFsecureID - Azure MFA application expects the SAML assertions in a specific format, which requires you to add custom attribute mappings to your SAML token attributes configuration. The following screenshot shows the list of default attributes.

    ![image](common/default-attributes.png)
7. In addition to above, SURFsecureID - Azure MFA application expects few more attributes to be passed back in SAML response which are shown below. These attributes are also pre populated but you can review them as per your requirements.

    | Name | Source Attribute |
    | --- | --- |
    | urn:mace:dir:attribute-def:mail | user.mail |
8. On the **Set up single sign-on with SAML** page, In the **SAML Signing Certificate** section, select copy button to copy **App Federation Metadata Url** and save it on your computer.

    ![The Certificate download link](common/copy-metadataurl.png)

### Create and assign Microsoft Entra test user

Follow the guidelines in the [create and assign a user account](../enterprise-apps/add-application-portal-assign-users) quickstart to create a test user account called B.Simon.

## Configure SURFsecureID - Azure MFA SSO

To configure single sign-on on **SURFsecureID - Azure MFA** side, you need to send the **App Federation Metadata Url** to [SURFsecureID - Azure MFA support team](mailto:support@surfconext.nl). They set this setting to have the SAML SSO connection set properly on both sides.

### Create SURFsecureID - Azure MFA test user

In this section, you create a user called Britta Simon in SURFsecureID - Azure MFA. Work with [SURFsecureID - Azure MFA support team](mailto:support@surfconext.nl) to add the users in the SURFsecureID - Azure MFA platform. Users must be created and activated before you use single sign-on.

## Test SSO

In this section, you test your Microsoft Entra single sign-on configuration with following options.

- Select **Test this application**, this option redirects to SURFsecureID - Azure MFA Sign-on URL where you can initiate the login flow.
- Go to SURFsecureID - Azure MFA Sign-on URL directly and initiate the login flow from there.
- You can use Microsoft My Apps. When you select the SURFsecureID - Azure MFA tile in the My Apps, this option redirects to SURFsecureID - Azure MFA Sign-on URL. For more information, see [Microsoft Entra My Apps](/en-us/azure/active-directory/manage-apps/end-user-experiences#azure-ad-my-apps).