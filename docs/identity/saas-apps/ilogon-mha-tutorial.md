---
title: Configure iLOGON_MHA for Single sign-on with Microsoft Entra ID - Microsoft Entra ID | Microsoft Learn
description: Learn how to configure single sign-on between Microsoft Entra and iLOGON_MHA.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/saas-apps/ilogon-mha-tutorial
platformId: 877026a5-f866-6b9b-3356-07b553de3b24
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
services: active-directory
ms.workload: identity
ms.topic: how-to
ms.date: 2024-08-22T00:00:00Z
ms.custom: sfi-image-nochange
document_id: 26022b4c-c604-2acd-22f2-c08778615bb0
document_version_independent_id: 26022b4c-c604-2acd-22f2-c08778615bb0
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/saas-apps/ilogon-mha-tutorial.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/saas-apps/ilogon-mha-tutorial
moniker_range_name: ''
source_path: docs/identity/saas-apps/ilogon-mha-tutorial.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/saas-apps/ilogon-mha-tutorial.md
---

# Configure iLOGON_MHA for Single sign-on with Microsoft Entra ID - Microsoft Entra ID

In this article, you learn how to integrate iLOGON\_MHA with Microsoft Entra ID. When you integrate iLOGON\_MHA with Microsoft Entra ID, you can:

Use Microsoft Entra ID to control who can access iLOGON\_MHA. Enable your users to be automatically signed in to iLOGON\_MHA with their Microsoft Entra accounts. Manage your accounts in one central location: the Azure portal.

## Prerequisites

To get started, you need the following items:

- A Microsoft Entra subscription. If you don't have a subscription, you can get a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- iLOGON\_MHA single sign-on (SSO) enabled subscription.

## Add iLOGON\_MHA from the gallery

To configure the integration of iLOGON\_MHA into Microsoft Entra ID, you need to add iLOGON\_MHA from the gallery to your list of managed SaaS apps.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Entra ID** &gt; **Enterprise apps** &gt; **New application**.
3. In the **Add from the gallery** section, enter **iLOGON\_MHA** in the search box.
4. Select **iLOGON\_MHA** in the results panel and then add the app. Wait a few seconds while the app is added to your tenant.

## Configure Microsoft Entra SSO

Follow these steps to enable Microsoft Entra SSO in the Microsoft Entra admin center.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Entra ID** &gt; **Enterprise apps** &gt; **iLOGON\_MHA** &gt; **Single sign-on**.
3. Perform the following steps in the below section:

    a. Select **Go to application**.

    [![Screenshot showing the identity configuration.](common/go-to-application.png)](common/go-to-application.png#lightbox)

    b. Copy **Application (client) ID** and **Directory (tenant) ID**, use it later in the iLOGON\_MHA side configuration.

    [![Screenshot of application client values.](media/ilogon-mha-tutorial/application-id.png)](media/ilogon-mha-tutorial/application-id.png#lightbox)
4. Navigate to **Certificates & secrets** on the left menu and perform the following steps:

    1. Go to **Client secrets** tab and select **+New client secret**.
    2. Enter a valid **Description** in the textbox and select **Expires** days from the drop-down as per your requirement and select **Add**.

        [![Screenshot showing the client secrets value.](common/client-secret.png)](common/client-secret.png#lightbox)
    3. Once you add a client secret, **Value** is generated. Copy the value and use it later in the iLOGON\_MHA side configuration.

        [![Screenshot showing how to add a client secret.](common/client.png)](common/client.png#lightbox)

Note

In the Authentication section, the **Redirect URIs** value will auto populate, you don't need to perform any manual configuration here.

### Create a Microsoft Entra test user

In this section, you create a test user called B.Simon.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [User Administrator](../role-based-access-control/permissions-reference#user-administrator).
2. Browse to **Entra ID** &gt; **Users**.
3. Select **New user** &gt; **Create new user**, at the top of the screen.
4. In the **User**properties, follow these steps:
    1. In the **Display name** field, enter `B.Simon`.
    2. In the **User principal name** field, enter the username@companydomain.extension. For example, `B.Simon@contoso.com`.
    3. Select the **Show password** check box, and then write down the value that's displayed in the **Password** box.
    4. Select **Review + create**.
5. Select **Create**.

### Assign the Microsoft Entra test user

In this section, you enable B.Simon to use single sign-on by granting access to iLOGON\_MHA.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](../role-based-access-control/permissions-reference#cloud-application-administrator).
2. Browse to **Entra ID** &gt; **Enterprise apps** &gt; **iLOGON\_MHA**.
3. In the app's overview page, select **Users and groups**.
4. Select **Add user/group**, then select **Users and groups** in the **Add Assignment**dialog.
    1. In the **Users and groups** dialog, select **B.Simon** from the Users list, then select the **Select** button at the bottom of the screen.
    2. If you're expecting a role to be assigned to the users, you can select it from the **Select a role** dropdown. If no role has been set up for this app, you see "Default Access" role selected.
    3. In the **Add Assignment** dialog, select the **Assign** button.

## Configure iLOGON\_MHA SSO

To complete the OAuth/OIDC federation setup on **iLOGON\_MHA** side, you need to send the copied values like Tenant ID, Application ID, and Client Secret from Entra to [iLOGON_MHA support team](mailto:support@keyfields.com). They set this setting to have the OIDC connection set properly on both sides.