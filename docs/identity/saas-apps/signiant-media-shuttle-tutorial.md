---
title: Configure Signiant Media Shuttle for Single sign-on with Microsoft Entra ID - Microsoft Entra ID | Microsoft Learn
description: Learn how to configure single sign-on between Microsoft Entra ID and Signiant Media Shuttle.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/saas-apps/signiant-media-shuttle-tutorial
platformId: 3ca45f31-d107-ac13-a77e-6f8973455124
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
document_id: 0dc0b8a4-fe95-e27f-3fe6-e7161147426a
document_version_independent_id: 76cc020e-8480-25d8-ee8f-29b115e52972
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/saas-apps/signiant-media-shuttle-tutorial.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/saas-apps/signiant-media-shuttle-tutorial
moniker_range_name: ''
source_path: docs/identity/saas-apps/signiant-media-shuttle-tutorial.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/saas-apps/signiant-media-shuttle-tutorial.md
---

# Configure Signiant Media Shuttle for Single sign-on with Microsoft Entra ID - Microsoft Entra ID

In this article, you learn how to integrate Signiant Media Shuttle with Microsoft Entra ID. Media Shuttle is a solution for securely moving large files and data sets to, and from, cloud-based or on-premises storage. Transfers are accelerated and can be up to hundreds of times faster than FTP.

When you integrate Signiant Media Shuttle with Microsoft Entra ID, you can:

- Control in Microsoft Entra ID who has access to Signiant Media Shuttle.
- Enable your users to be automatically signed-in to Signiant Media Shuttle with their Microsoft Entra accounts.
- Manage your accounts in one central location.

You must configure and test Microsoft Entra single sign-on for Signiant Media Shuttle in a test environment. Signiant Media Shuttle supports **SP** initiated single sign-on and **Just In Time** user provisioning.

## Prerequisites

To integrate Microsoft Entra ID with Signiant Media Shuttle, you need:

- A Microsoft Entra user account. If you don't already have one, you can [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- One of the following roles: [Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#application-administrator), [Cloud Application Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator), or [Application Owner](/en-us/entra/fundamentals/users-default-permissions#owned-enterprise-applications).
- A Microsoft Entra subscription. If you don't have a subscription, you can get a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- A Signiant Media Shuttle subscription with a SAML Web SSO license, and access to the IT and Operations Administration Consoles.

## Add application and assign a test user

Before you begin the process of configuring single sign-on, you need to add the Signiant Media Shuttle application from the Microsoft Entra gallery. You need a test user account to assign to the application and test the single sign-on configuration.

### Add Signiant Media Shuttle from the Microsoft Entra gallery

Add Signiant Media Shuttle from the Microsoft Entra application gallery to configure single sign-on for Signiant Media Shuttle. For more information on how to add application from the gallery, see the [Quickstart: Add application from the gallery](../enterprise-apps/add-application-portal).

### Create and assign Microsoft Entra test user

Follow the guidelines in the [create and assign a user account](../enterprise-apps/add-application-portal-assign-users) article to create a test user account called B.Simon.

You can also use the [Enterprise App Configuration Wizard](https://portal.office.com/AdminPortal/home?Q=Docs#/azureadappintegration). In this wizard, you can add an application to your tenant, add users/groups to the app, and assign roles. The wizard also provides a link to the single sign-on configuration pane. [Learn more about Microsoft 365 wizards.](/en-us/microsoft-365/admin/misc/azure-ad-setup-guides).

## Configure Microsoft Entra SSO

Complete the following steps to enable Microsoft Entra single sign-on.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Entra ID** &gt; **Enterprise apps** &gt; **Signiant Media Shuttle** &gt; **Single sign-on**.
3. On the **Select a single sign-on method** page, select **SAML**.
4. On the **Set up single sign-on with SAML** page, select the pencil icon for **Basic SAML Configuration** to edit the settings.

    ![Screenshot shows how to edit Basic SAML Configuration.](common/edit-urls.png)
5. On the **Basic SAML Configuration** section, perform the following steps:

    a. In the **Identifier** textbox, type a value or URL using one of the following patterns:

    | **Configuration Type** | **Identifier** |
    | --- | --- |
    | Account Level | `mediashuttle` |
    | Portal Level | `https://<PORTALNAME>.mediashuttle.com` |

    b. In the **Reply URL** textbox, type a URL using one of the following patterns:

    | **Configuration Type** | **Reply URL** |
    | --- | --- |
    | Account Level | `https://portals.mediashuttle.com.auth` |
    | Portal Level | `https://<PORTALNAME>.mediashuttle.com/auth` |

    c. In the **Sign on URL** textbox, type a URL using one of the following patterns:

    | **Configuration Type** | **Sign on URL** |
    | --- | --- |
    | Account Level | `https://portals.mediashuttle.com/auth` |
    | Portal Level | `https://<PORTALNAME>.mediashuttle.com/auth` |

    Note

    These values aren't real. Update these values with the actual Identifier, Reply URL and Sign on URL. Contact [Signiant Media Shuttle support team](mailto:support@signiant.com) to get these values. You can also refer to the patterns shown in the Basic SAML Configuration section.
6. Your Signiant Media Shuttle application expects the SAML assertions in a specific format, which requires you to add custom attribute mappings to your SAML token attributes configuration. The following screenshot shows an example. The default value of **Unique User Identifier** is **user.userprincipalname** but Signiant Media Shuttle expects to be mapped with the user's email address. For that you can use **user.mail** attribute from the list or use the appropriate attribute value based on your organization configuration.

    ![Screenshot shows the image of attributes configuration.](common/default-attributes.png)
7. On the **Set up single sign-on with SAML** page, in the **SAML Signing Certificate** section, select copy button to copy **App Federation Metadata Url** and save it on your computer.

    ![Screenshot shows the Certificate download link.](common/copy-metadataurl.png)

## Configure Signiant Media Shuttle SSO

Once you have the **App Federation Metadata Url**, sign in to the Media Shuttle IT Administration Console.

To add Microsoft Entra Metadata in Media Shuttle:

1. Log into your IT Administration Console.
2. On the Security page, in the Identity Provider Metadata field, paste the **App Federation Metadata Url** which you've copied.
3. Select **Save**.

Once you have set up Microsoft Entra ID for Media Shuttle, assigned users and groups can sign in to Media Shuttle portals through single sign-on using Microsoft Entra authentication.

### Create Signiant Media Shuttle test user

In this section, a user called Britta Simon is created in Signiant Media Shuttle. Signiant Media Shuttle supports just-in-time user provisioning, which is enabled by default. There's no action item for you in this section. If a user doesn't already exist in Signiant Media Shuttle, a new one is created after authentication.

If **Auto-add SAML authenticated members to this portal** isn't enabled as part of the SAML configuration, you must add users through the **Portal Administration** console at `https://<PORTALNAME>.mediashuttle.com/admin`.

## Test SSO

In this section, you test your Microsoft Entra single sign-on configuration with following options.

- Select **Test this application**, this option redirects to Signiant Media Shuttle Sign-on URL where you can initiate the login flow.
- Go to Signiant Media Shuttle Sign-on URL directly and initiate the login flow from there.
- You can use Microsoft My Apps. When you select the Signiant Media Shuttle tile in the My Apps, this option redirects to Signiant Media Shuttle Sign-on URL. For more information, see [Microsoft Entra My Apps](/en-us/azure/active-directory/manage-apps/end-user-experiences#azure-ad-my-apps).