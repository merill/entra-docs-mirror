---
title: Configure Cloud Management Portal for Microsoft Azure for Single sign-on with Microsoft Entra ID - Microsoft Entra ID | Microsoft Learn
description: Learn how to configure single sign-on between Microsoft Entra ID and Cloud Management Portal for Microsoft Azure.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/saas-apps/newsignature-tutorial
platformId: 5e01c9f1-2819-2fe2-b27d-724ff703d443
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
document_id: 997771e5-14a4-18a4-a896-348ac0092a45
document_version_independent_id: 635df7f9-813e-25ba-b550-40afd11c238f
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/saas-apps/newsignature-tutorial.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/saas-apps/newsignature-tutorial
moniker_range_name: ''
source_path: docs/identity/saas-apps/newsignature-tutorial.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/saas-apps/newsignature-tutorial.md
---

# Configure Cloud Management Portal for Microsoft Azure for Single sign-on with Microsoft Entra ID - Microsoft Entra ID

In this article, you learn how to integrate Cloud Management Portal for Microsoft Azure with Microsoft Entra ID. When you integrate Cloud Management Portal for Microsoft Azure with Microsoft Entra ID, you can:

- Control in Microsoft Entra ID who has access to Cloud Management Portal for Microsoft Azure.
- Enable your users to be automatically signed-in to Cloud Management Portal for Microsoft Azure with their Microsoft Entra accounts.
- Manage your accounts in one central location.

## Prerequisites

The scenario outlined in this article assumes that you already have the following prerequisites:

- A Microsoft Entra user account with an active subscription. If you don't already have one, you can [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- One of the following roles:
    - [Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#application-administrator)
    - [Cloud Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator)
    - [Application Owner](/en-us/entra/fundamentals/users-default-permissions#owned-enterprise-applications).

- Cloud Management Portal for Microsoft Azure single sign-on (SSO) enabled subscription.

## Scenario description

In this article, you configure and test Microsoft Entra single sign-on in a test environment.

- Cloud Management Portal for Microsoft Azure supports **SP** initiated SSO.

## Add Cloud Management Portal for Microsoft Azure from the gallery

To configure the integration of Cloud Management Portal for Microsoft Azure into Microsoft Entra ID, you need to add Cloud Management Portal for Microsoft Azure from the gallery to your list of managed SaaS apps.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Entra ID** &gt; **Enterprise apps** &gt; **New application**.
3. In the **Add from the gallery** section, type **Cloud Management Portal for Microsoft Azure** in the search box.
4. Select **Cloud Management Portal for Microsoft Azure** from results panel and then add the app. Wait a few seconds while the app is added to your tenant.

Alternatively, you can also use the [Enterprise App Configuration Wizard](https://portal.office.com/AdminPortal/home?Q=Docs#/azureadappintegration). In this wizard, you can add an application to your tenant, add users/groups to the app, assign roles, and walk through the SSO configuration as well. [Learn more about Microsoft 365 wizards](/en-us/microsoft-365/admin/misc/azure-ad-setup-guides).

## Configure and test Microsoft Entra SSO for Cloud Management Portal for Microsoft Azure

Configure and test Microsoft Entra SSO with Cloud Management Portal for Microsoft Azure using a test user called **B.Simon**. For SSO to work, you need to establish a link relationship between a Microsoft Entra user and the related user in Cloud Management Portal for Microsoft Azure.

To configure and test Microsoft Entra SSO with Cloud Management Portal for Microsoft Azure, perform the following steps:

1. **Configure Microsoft Entra SSO**- to enable your users to use this feature.
    1. **Create a Microsoft Entra test user** - to test Microsoft Entra single sign-on with B.Simon.
    2. **Assign the Microsoft Entra test user** - to enable B.Simon to use Microsoft Entra single sign-on.
2. **Configure Cloud Management Portal for Microsoft Azure SSO**- to configure the single sign-on settings on application side.
    1. **Create Cloud Management Portal for Microsoft Azure test user** - to have a counterpart of B.Simon in Cloud Management Portal for Microsoft Azure that's linked to the Microsoft Entra representation of user.
3. **Test SSO** - to verify whether the configuration works.

## Configure Microsoft Entra SSO

Follow these steps to enable Microsoft Entra SSO.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Entra ID** &gt; **Enterprise apps** &gt; **Cloud Management Portal for Microsoft Azure** &gt; **Single sign-on**.
3. On the **Select a single sign-on method** page, select **SAML**.
4. On the **Set up single sign-on with SAML** page, select the pencil icon for **Basic SAML Configuration** to edit the settings.

    ![Edit Basic SAML Configuration](common/edit-urls.png)
5. On the **Basic SAML Configuration** section, perform the following steps:

    a. In the **Identifier** box, type a URL using one of the following patterns:

    | **Identifier** |
    | --- |
    | `https://<subdomain>.igcm.com` |
    | `https://<subdomain>.newsignature.com` |

    b. In the **Reply URL** text box, type a URL using one of the following patterns:

    | **Reply URL** |
    | --- |
    | `https://<subdomain>.igcm.com/<instancename>` |
    | `https://<subdomain>.newsignature.com` |
    | `https://<subdomain>.newsignature.com/<instancename>` |

    c. In the **Sign-on URL** text box, type a URL using one of the following patterns:

    | **Sign-on URL** |
    | --- |
    | `https://portal.newsignature.com/<instancename>` |
    | `https://portal.igcm.com/<instancename>` |

    Note

    These values aren't real. Update these values with the actual Identifier, Reply URL and Sign on URL. Contact [Cloud Management Portal for Microsoft Azure Client support team](mailto:jczernuszka@newsignature.com) to get these values. You can also refer to the patterns shown in the **Basic SAML Configuration** section.
6. On the **Set up Single Sign-On with SAML** page, in the **SAML Signing Certificate** section, select **Download** to download the **Certificate (Base64)** from the given options as per your requirement and save it on your computer.

    ![The Certificate download link](common/certificatebase64.png)
7. On the **Set up Cloud Management Portal for Microsoft Azure** section, copy the appropriate URL(s) as per your requirement.

    ![Copy configuration URLs](common/copy-configuration-urls.png)

### Create and assign Microsoft Entra test user

Follow the guidelines in the [create and assign a user account](../enterprise-apps/add-application-portal-assign-users) quickstart to create a test user account called B.Simon.

## Configure Cloud Management Portal for Microsoft Azure SSO

To configure single sign-on on **Cloud Management Portal for Microsoft Azure** side, you need to send the downloaded **Certificate (Base64)** and appropriate copied URLs from the application configuration to [Cloud Management Portal for Microsoft Azure support team](mailto:jczernuszka@newsignature.com). They set this setting to have the SAML SSO connection set properly on both sides.

### Create Cloud Management Portal for Microsoft Azure test user

In this section, you create a user called Britta Simon in Cloud Management Portal for Microsoft Azure. Work with [Cloud Management Portal for Microsoft Azure support team](mailto:jczernuszka@newsignature.com) to add the users in the Cloud Management Portal for Microsoft Azure platform. Users must be created and activated before you use single sign-on.

## Test SSO

In this section, you test your Microsoft Entra single sign-on configuration with following options.

- Select **Test this application**, this option redirects to Cloud Management Portal for Microsoft Azure Sign-on URL where you can initiate the login flow.
- Go to Cloud Management Portal for Microsoft Azure Sign-on URL directly and initiate the login flow from there.
- You can use Microsoft My Apps. When you select the Cloud Management Portal for Microsoft Azure tile in the My Apps, this option redirects to Cloud Management Portal for Microsoft Azure Sign-on URL. For more information, see [Microsoft Entra My Apps](/en-us/azure/active-directory/manage-apps/end-user-experiences#azure-ad-my-apps).