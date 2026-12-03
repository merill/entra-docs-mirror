---
layout: Conceptual
title: 'Tutorial: Enable the Microsoft 365 traffic profile - Global Secure Access | Microsoft Learn'
canonicalUrl: https://learn.microsoft.com/en-us/entra/global-secure-access/tutorial-microsoft-traffic-enable-profile
uhfHeaderId: MSDocsHeader-Entra
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
author: HULKsmashGithub
ms.author: jayrusso
ms.service: global-secure-access
manager: dougeby
description: Learn how to enable the Microsoft traffic profile in Global Secure Access, assign users, install the client, and verify traffic forwarding.
ms.topic: tutorial
ms.date: 2026-06-22T00:00:00.0000000Z
ms.subservice: entra-internet-access
ms.reviewer: jebley
ai-usage: ai-assisted
ms.custom: sfi-image-nochange
locale: en-us
document_id: 2e2d41fa-4468-7583-c63b-95182d63606a
document_version_independent_id: 2e2d41fa-4468-7583-c63b-95182d63606a
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/global-secure-access/tutorial-microsoft-traffic-enable-profile.md
site_name: Docs
depot_name: MSDN.entra-docs
page_type: conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: global-secure-access/tutorial-microsoft-traffic-enable-profile
moniker_range_name: 
monikers: []
item_type: Content
source_path: docs/global-secure-access/tutorial-microsoft-traffic-enable-profile.md
cmProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/fcc3cd4a-59ea-47a2-9cc1-784142a5a25d
- https://authoring-docs-microsoft.poolparty.biz/devrel/1dd701e0-441f-4b0a-9806-aa47decc4e35
spProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/d7a55faf-a992-4e27-aa3a-eadc9830e778
- https://authoring-docs-microsoft.poolparty.biz/devrel/0a2fc935-5977-4aa6-9f55-0be03bd2acb8
platformId: ba1d5c4b-2a34-705b-e461-84b80daab5d8
---

# Tutorial: Enable the Microsoft 365 traffic profile - Global Secure Access | Microsoft Learn

The Microsoft 365 traffic forwarding profile routes supported Microsoft 365 and Microsoft Entra ID traffic through Global Secure Access. Enabling this profile helps you apply controls such as source IP restoration, compliant network checks, and universal tenant restrictions to Microsoft traffic.

In this tutorial, you learn how to:

- Enable the Microsoft 365 traffic forwarding profile.
- Assign users and groups to the profile.
- Install the Global Secure Access client on a Windows device.
- Verify that the traffic forwarding profile is configured.

## Key concepts

Traffic forwarding profiles tell the Global Secure Access client which traffic to capture and route through Microsoft's security service edge (SSE).

| Profile | Traffic type | Purpose |
| --- | --- | --- |
| Microsoft 365 traffic | Microsoft 365 and Microsoft Entra ID services | Optimized routing for supported Microsoft services, universal tenant restrictions, and compliant network checks. |
| Private Access | Internal corporate resources | Zero Trust access to private resources without requiring a legacy VPN. |
| Internet Access | All other internet traffic | Web filtering, threat protection, and Transport Layer Security (TLS) inspection. |

When you enable the Microsoft 365 traffic forwarding profile, the Global Secure Access client acquires supported Microsoft traffic and forwards it to Microsoft's SSE proxy. Microsoft traffic is never routed through the Internet Access profile.

## Step 1: Enable the Microsoft 365 traffic profile

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com/) as a Global Secure Access Administrator and Application Administrator.
2. Browse to **Global Secure Access** &gt; **Connect** &gt; **Traffic forwarding**.
3. If the banner **Traffic Forwarding Profiles v2 is here** is visible, select **Switch to v2** then click **Okay** to confirm.

    [![Screenshot of the Traffic Forwarding Profiles v2 banner with Switch to v2 highlighted.](media/tutorial-microsoft-traffic/traffic-forwarding-profile-v2.png)](media/tutorial-microsoft-traffic/traffic-forwarding-profile-v2.png#lightbox)
4. Select **Microsoft 365 traffic forwarding profile**.
5. Set **Status** to **Enable** and click **Save**.

    [![Screenshot of the Traffic forwarding page with the enabled Microsoft 365 traffic forwarding profile highlighted.](media/tutorial-microsoft-traffic/microsoft-365-forwarding-profile-v2.png)](media/tutorial-microsoft-traffic/microsoft-365-forwarding-profile-v2.png#lightbox)

## Step 2: Assign users and groups

The Microsoft 365 traffic forwarding profile must be assigned to users before it takes effect. You need the Application Administrator role to assign the traffic profile to selected users and groups. You can assign the profile to all users or scope it to specific users and groups for a phased rollout or proof-of-concept testing.

1. Continuing on the **Edit Microsoft 365 traffic forwarding profile** page, select **Assignments**.
2. Next to **User and device assignments**, select **View**.
3. Select **Selected users and devices** then click **Okay**.
4. Select **0 users, 0 groups, 0 devices assigned**.
5. Search for and select the users or groups you want to include, then click **Select**.
6. Click **Save**.

Microsoft 365 traffic is now forwarded from client devices to Microsoft's SSE proxy for users who have the Global Secure Access client installed and are assigned to the Microsoft 365 traffic forwarding profile.

## Step 3: Install the Global Secure Access client

1. Download the Global Secure Access client for Windows 11.

    - For standard Windows 11 devices, use the [Global Secure Access Windows client](https://aka.ms/GlobalSecureAccess-Windows).
    - For Arm-based Windows 11 devices, use the [Global Secure Access Windows client for Arm](https://aka.ms/GlobalSecureAccess-WindowsOnArm).
2. Select the downloaded file and complete the wizard to install the Global Secure Access client.
3. After installation is complete, verify that the Global Secure Access client icon appears in the Windows system tray.

    [![Screenshot that shows the Global Secure Access client icon in the Windows system tray.](media/tutorial-microsoft-traffic/global-secure-access-tray-icon.png)](media/tutorial-microsoft-traffic/global-secure-access-tray-icon.png#lightbox)

## Step 4: Verify results

1. Right-click the Global Secure Access icon in the Windows system tray and select **Advanced Diagnostics**.
2. Select **Forwarding profile**.
3. Verify that the Microsoft Entra rules and Microsoft 365 rules are present.
4. Optionally, review the **Health check** tab results.

[![Screenshot that shows Microsoft 365 rules and Entra rules in the Global Secure Access client forwarding profile.](media/tutorial-microsoft-traffic/global-secure-access-client-forwarding-profile-rules.png)](media/tutorial-microsoft-traffic/global-secure-access-client-forwarding-profile-rules.png#lightbox)

The Global Secure Access client automatically checks for traffic forwarding profile updates every five minutes. You can see the date and time of the last check next to the **Forwarding profile last checked** field on the **Forwarding profile** tab. If you don't see the results you expect, wait five minutes and then select **Refresh**.

## Review Microsoft 365 traffic policies

The Microsoft traffic profile includes the following policy groups:

- Exchange Online
- Skype for Business Online and Microsoft Teams
- SharePoint Online and OneDrive for Business
- Microsoft 365 Common and Office Online

To view the traffic acquisition rules:

1. Navigate to **Global Secure Access** &gt; **Connect** &gt; **Traffic forwarding** &gt; select **Microsoft 365 traffic forwarding profile**.
2. Select **Acquisition rules**.

The policy groups are listed with a checkbox that indicates whether the policy group is enabled. Expand a policy group to view the IP addresses and FQDNs included in the group.

[![Screenshot that shows the Microsoft traffic profile policy groups.](media/tutorial-microsoft-traffic/microsoft-traffic-policies.png)](media/tutorial-microsoft-traffic/microsoft-traffic-policies.png#lightbox)

The following example shows the Exchange Online policy group expanded with its rules.

[![Screenshot that shows Exchange Online rules in the Microsoft traffic profile.](media/tutorial-microsoft-traffic/exchange-online-rules.png)](media/tutorial-microsoft-traffic/exchange-online-rules.png#lightbox)

## What you learned

In this exercise, you accomplished the following tasks:

- **Enabled the Microsoft 365 traffic forwarding profile:** You activated the Global Secure Access client's ability to acquire supported Microsoft 365 traffic.
- **Scoped the deployment:** You assigned the profile to pilot users or groups.
- **Installed the client:** You prepared a Windows device to acquire Microsoft traffic.
- **Verified the profile:** You confirmed that Microsoft 365 traffic forwarding rules are present on the client.