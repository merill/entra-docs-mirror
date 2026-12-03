---
layout: Conceptual
title: 'Tutorial: Enable Internet Access Traffic Forwarding - Global Secure Access | Microsoft Learn'
canonicalUrl: https://learn.microsoft.com/en-us/entra/global-secure-access/tutorial-internet-access-enable-traffic-forwarding
uhfHeaderId: MSDocsHeader-Entra
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
author: HULKsmashGithub
ms.author: jayrusso
ms.service: global-secure-access
manager: dougeby
description: Learn how to enable the Internet Access traffic forwarding profile in Microsoft Entra and verify the configuration.
ms.topic: tutorial
ms.date: 2026-03-07T00:00:00.0000000Z
ms.subservice: entra-internet-access
ms.reviewer: jebley
ai-usage: ai-assisted
ms.custom: sfi-image-nochange
locale: en-us
document_id: 8562e099-13a2-ed18-a0fe-876db78ca4ae
document_version_independent_id: 8562e099-13a2-ed18-a0fe-876db78ca4ae
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/global-secure-access/tutorial-internet-access-enable-traffic-forwarding.md
site_name: Docs
depot_name: MSDN.entra-docs
page_type: conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: global-secure-access/tutorial-internet-access-enable-traffic-forwarding
moniker_range_name: 
monikers: []
item_type: Content
source_path: docs/global-secure-access/tutorial-internet-access-enable-traffic-forwarding.md
cmProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/05a837ba-792f-460a-9e68-3842c0ffd1c0
- https://authoring-docs-microsoft.poolparty.biz/devrel/fcc3cd4a-59ea-47a2-9cc1-784142a5a25d
spProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/6640a16a-1cc5-458f-8945-86702f70af60
- https://authoring-docs-microsoft.poolparty.biz/devrel/d7a55faf-a992-4e27-aa3a-eadc9830e778
platformId: 0c5ddb80-bc45-11aa-c311-411bb75aa88d
---

# Tutorial: Enable Internet Access Traffic Forwarding - Global Secure Access | Microsoft Learn

The Microsoft Entra Internet Access traffic forwarding profile routes internet traffic through the Global Secure Access (GSA) client. Enabling this traffic forwarding profile allows workers to connect to the internet in a controlled and secure way. Internet Access allows organizations to discover and monitor all internet sites accessed by your users. As an administrator, you can control access to these internet sites through various policies like web content filtering policies, file scan policies, and more.

In this tutorial, you learn how to:

- Enable the Internet Access traffic forwarding profile.
- Assign users and groups to the profile.
- Install the GSA client on a Windows machine.
- Verify that the traffic forwarding profile is configured.

## Key concepts

Traffic forwarding profiles are the mechanism that tells the GSA client which traffic to capture and route through Microsoft security service edge (SSE). There are three profiles:

| Profile | Traffic type | Purpose |
| --- | --- | --- |
| Microsoft traffic | Microsoft 365 services | Optimized routing for Microsoft 365 and tenant restrictions |
| Private Access | Internal corporate resources | Zero Trust replacement for virtual private network |
| Internet Access | All other internet traffic | Web filtering, threat protection, and Transport Layer Security (TLS) inspection |

When you enable the Internet Access profile, the GSA client intercepts outbound internet requests and tunnels them to the Microsoft SSE proxy before they reach their destination.

## Step 1: Enable the Internet Access traffic forwarding profile

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com/) as a Global Secure Access administrator.
2. Browse to **Global Secure Access** &gt; **Connect** &gt; **Traffic forwarding**.
3. If the banner **Traffic Forwarding Profiles v2 is here** is visible, select **Switch to v2** then click **Okay** to confirm.

    [![Screenshot of the Traffic Forwarding Profiles v2 banner with Switch to v2 highlighted.](media/tutorial-internet-access-enable-traffic-forwarding/traffic-forwarding-profile-v2.png)](media/tutorial-internet-access-enable-traffic-forwarding/traffic-forwarding-profile-v2.png#lightbox)
4. Select **Internet access traffic forwarding profile**.
5. Set **Status** to **Enable** and click **Save**.

    [![Screenshot of the Traffic forwarding page with the enabled Internet access traffic forwarding profile highlighted.](media/tutorial-internet-access-enable-traffic-forwarding/internet-access-forwarding-profile-v2.png)](media/tutorial-internet-access-enable-traffic-forwarding/internet-access-forwarding-profile-v2.png#lightbox)

Note

When you enable the Internet Access forwarding profile, you should also enable **Microsoft traffic forwarding profile** for optimal routing of Microsoft traffic. You can tunnel Microsoft traffic by selecting the **Microsoft traffic profile** toggle on the same page. Microsoft traffic is never routed through the Internet Access tunnel, so you can also leave the **Microsoft traffic** box cleared if you want.

## Step 2: Assign users and groups

The Internet Access profile must be assigned to users before it takes effect. You can assign it to all users or scope it to specific users and groups for a phased rollout or proof-of-concept testing.

1. Continuing on the **Edit Internet access traffic forwarding profile** page, select **Assignments**.
2. Next to **User and device assignments**, select **View**.
3. Select **Selected users and devices** then click **Okay**.
4. Select **0 users, 0 groups, 0 devices assigned**.
5. Search for and select the users or groups you want to include, then click **Select**.
6. Click **Save**.

Internet traffic is now forwarded from client devices to the Microsoft SSE proxy for users who have the GSA client installed and are assigned to the traffic forwarding profile.

With the Internet Access traffic profile enabled and assigned to users, the GSA client begins intercepting web traffic bound for the internet. Instead of sending traffic directly to its destination, the GSA client forwards the traffic to the GSA service where security profiles are enforced. Only if the traffic is allowed does the GSA service then forward the traffic to its intended destination.

## Step 3: Install the GSA client

1. Download the GSA client for Windows 11 from one of the following links. You can also use the [sample PowerShell script](scripts/powershell-windows-client-install-proof-of-concept).

    - For standard Windows 11 machines, use `https://aka.ms/GlobalSecureAccess-Windows`.
    - For Arm-based Windows 11 machines, use `https://aka.ms/GlobalSecureAccess-WindowsOnArm`.
2. Select the downloaded file and complete the wizard to install the GSA client.
3. After installation is complete, verify that the GSA client icon appears in the Windows system tray.

    ![Screenshot that shows the GSA client icon in the Windows system tray.](media/tutorial-internet-access-enable-traffic-forwarding/global-secure-access-tray-icon.png)

## Step 4: Verify results

1. Right-click the GSA icon in the Windows system tray and select **Advanced Diagnostics**.
2. Select **Forwarding profile**.
3. Verify that the internet access rules are present.

    ![Screenshot that shows the traffic profile verification in the GSA client.](media/tutorial-internet-access-enable-traffic-forwarding/internet-access-client-verify.png)
4. Optionally, review the **Health check** tab results.

The GSA client automatically checks for updates to traffic-forwarding profile changes every five minutes. You can see the date and time of the last check next to the **Forwarding profile last checked** field on the **Forwarding profile** tab. If you don't see the results that you want, wait five minutes and then select **Refresh**.

Note

If you expand the rule set for Internet Access, you can see a long list of rules, most of which are `bypass` rules. These bypass rules are primarily Microsoft traffic destinations. They ensure that Microsoft traffic isn't tunneled via the Internet Access tunnel. Instead, this traffic must be tunneled via the Microsoft traffic profile, which is specially optimized for Microsoft traffic. At the end of the internet rules, you see `0.0.0.0-255.255.255.255` targeting TCP 80 and 443. This catchall rule tunnels the rest of the internet-bound traffic that isn't explicitly bypassed.

## What you learned

In this exercise, you accomplished the following tasks:

- **Enabled the Internet Access traffic forwarding profile:** You learned that this profile activates the GSA client's ability to tunnel internet-bound traffic to the Microsoft SSE.
- **Understood traffic flow:** You learned that internet traffic now flows from the user device, to the GSA client, to the Microsoft SSE proxy, and finally to the internet destination.
- **Scoped the deployment:** You learned that by assigning specific users and groups, you can implement a phased rollout strategy.

With the traffic forwarding profile enabled, you now have a foundation to apply security policies (web filtering, TLS inspection, and threat intelligence) to internet traffic. Without this step, traffic bypasses the GSA service and no policies can be enforced.