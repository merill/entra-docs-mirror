---
title: Configure Global Secure Access Policy in Microsoft Edge (Preview) - Global Secure Access | Microsoft Learn
description: Configure and assign the Global Secure Access policy in Microsoft Edge to employee work profiles on Windows, macOS, and Android.
canonicalUrl: https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-global-secure-access-edge-policy
platformId: faded6d1-7d35-aa81-a239-7677390551d1
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: idMdev
ms.author: alexpav
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
ms.service: global-secure-access
manager: alexpav
ms.topic: how-to
ms.date: 2026-12-16T00:00:00Z
ms.custom: msecd-doc-authoring-1026
ai-usage: ai-generated
document_id: 465449ec-bbbe-8728-d7cb-ba925c554474
document_version_independent_id: 465449ec-bbbe-8728-d7cb-ba925c554474
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/global-secure-access/how-to-configure-global-secure-access-edge-policy.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: global-secure-access/how-to-configure-global-secure-access-edge-policy
moniker_range_name: ''
source_path: docs/global-secure-access/how-to-configure-global-secure-access-edge-policy.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/global-secure-access/how-to-configure-global-secure-access-edge-policy.md
---

# Configure Global Secure Access Policy in Microsoft Edge (Preview) - Global Secure Access

Configure a Microsoft Edge policy in Edge Management Experience (EMX) to enable secure enterprise browser for your employees. Create and assign a cloud policy to enable secure network access for Edge on Windows, macOS, and Android. Before you begin, configure Global Secure Access for browser access and confirm your Edge Administrator role assignment. For the full requirements, see Prerequisites.

The Edge policy enables the browser integration. Global Secure Access traffic forwarding profiles determine the traffic forwarding rules that apply to each user.

## Prerequisites

- Global Secure Access traffic forwarding and browser enablement configured for your deployment. Complete the [Global Secure Access configuration steps](how-to-configure-global-secure-access-browser-settings#configure-traffic-forwarding-in-global-secure-access) before configuring Edge.
- An account with an active [Edge Administrator](../identity/role-based-access-control/permissions-reference#edge-administrator) role, the least-privileged role for this task.
- Microsoft Edge on a supported platform:
    - **Windows or macOS:** Version **157.0.4341.46** or newer.
    - **Android:** Version **159.0.4402.56** or newer.
- Employee work accounts in your Global Secure Access tenant. Business-to-business (B2B) guest accounts aren't supported.

Important

On Windows, the Global Secure Access client can run while Edge is configured for Global Secure Access. On macOS, this coexistence isn't supported and results in certificate prompts. Keep the client disabled while using the Edge integration on macOS.

## Create and assign the Edge policy

Create a cloud policy and choose the employees who receive it. You configure the secure network access setting after creating the policy.

For an existing Windows or macOS deployment, you can create an Android cloud policy and assign it to the same users or groups. Use the same Global Secure Access traffic forwarding profiles and browser enablement settings.

1. In the Microsoft 365 admin center, open the [Microsoft Edge policy creation page](https://admin.cloud.microsoft/#/Edge/PolicyConfiguration/id/CreateConfiguration). Sign in with your Edge Administrator account.
2. On **Basics**, enter a **Name** for the policy, such as *Global Secure Access Settings*, and a **Description**.
3. Under **Platforms**, select **Windows 10+**, **macOS 11+**, **Android**, or the combination required for your deployment. Set **Policy type** to **Cloud**.

    [![Screenshot of the Basics page with Windows, macOS, and Android selected and Cloud as the policy type.](media/how-to-configure-edge-policy-global-secure-access/create-policy.png)](media/how-to-configure-edge-policy-global-secure-access/create-policy.png#lightbox)
4. Skip to **Assignments**. Select **Add all users** to apply the policy to all users in your tenant. Alternatively, use **Select group** to target a specific security group.

    [![Screenshot of the Assignments page showing the All users assignment and the controls for selecting a group or adding all users.](media/how-to-configure-edge-policy-global-secure-access/assign-policy.png)](media/how-to-configure-edge-policy-global-secure-access/assign-policy.png#lightbox)
5. On **Finish**, review the policy name, platforms, and assignments. Select **Review and create**.

    [![Screenshot of the Finish page showing the cloud policy configuration, user assignment, and Review and create button.](media/how-to-configure-edge-policy-global-secure-access/review-policy.png)](media/how-to-configure-edge-policy-global-secure-access/review-policy.png#lightbox)

## Enable secure network access

Open the policy you created to configure its security settings.

1. On **Configuration policies**, select your new policy.

    [![Screenshot of the Configuration policies list with the newly created Global Secure Access Settings cloud policy.](media/how-to-configure-edge-policy-global-secure-access/select-policy.png)](media/how-to-configure-edge-policy-global-secure-access/select-policy.png#lightbox)
2. Select **Customization Settings** &gt; **Security settings**.
3. Under **Secure Network Access**, set **Enable secure network access (preview)** to **Enabled**.
4. Under **Policy applies to**, select **Windows**, **macOS**, **Android**, or the combination required for your deployment.

    [![Screenshot of secure network access enabled with Windows, macOS, and Android selected under Policy applies to.](media/how-to-configure-edge-policy-global-secure-access/enable-secure-network-access.png)](media/how-to-configure-edge-policy-global-secure-access/enable-secure-network-access.png#lightbox)
5. If your organization relies on universal tenant restrictions, you can also configure **Enable browser-based tenant restrictions**. Microsoft Entra traffic doesn't pass through the Global Secure Access network channel in Edge. Global Secure Access universal tenant restrictions aren't enforced for that traffic. The browser-based setting is separate from the Global Secure Access integration.
6. Select **Save changes**.

The configuration policy applies when assigned employees sign in to Edge with a work account from your organization. The policy that enables the integration is `GlobalSecureAccessForwardingProxyEnabled`.

## Validate the policy

Test with an employee account included in both the Edge policy assignment and the applicable Global Secure Access traffic forwarding profiles.

1. Open Edge on a supported Windows, macOS, or Android device and sign in to a work profile with the employee's account.
2. Open `edge://policy` and check the effective value of `GlobalSecureAccessForwardingProxyEnabled` and any reported errors.
3. Complete [Validate browser access](how-to-configure-global-secure-access-browser-settings#validate-browser-access) to test destinations and confirm the corresponding Global Secure Access transactions.