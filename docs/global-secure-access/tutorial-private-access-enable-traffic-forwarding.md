---
layout: Conceptual
title: 'Tutorial: Enable Private Access traffic forwarding - Microsoft Entra Private Access | Microsoft Learn'
canonicalUrl: https://learn.microsoft.com/en-us/entra/global-secure-access/tutorial-private-access-enable-traffic-forwarding
uhfHeaderId: MSDocsHeader-Entra
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
author: HULKsmashGithub
ms.author: jayrusso
ms.service: global-secure-access
manager: dougeby
description: Learn how to enable the Private Access traffic forwarding profile in Microsoft Entra, assign users, and verify the configuration.
ms.topic: tutorial
ms.date: 2026-03-11T00:00:00.0000000Z
ms.subservice: entra-private-access
ms.reviewer: jebley
ai-usage: ai-assisted
ms.custom: sfi-image-nochange
locale: en-us
document_id: 47771698-7e9e-dfc7-012f-24ef7cf5bac6
document_version_independent_id: 47771698-7e9e-dfc7-012f-24ef7cf5bac6
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/global-secure-access/tutorial-private-access-enable-traffic-forwarding.md
site_name: Docs
depot_name: MSDN.entra-docs
page_type: conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: global-secure-access/tutorial-private-access-enable-traffic-forwarding
moniker_range_name: 
monikers: []
item_type: Content
source_path: docs/global-secure-access/tutorial-private-access-enable-traffic-forwarding.md
cmProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/d5321f31-a36c-484d-a808-69f9088f4f84
- https://authoring-docs-microsoft.poolparty.biz/devrel/fcc3cd4a-59ea-47a2-9cc1-784142a5a25d
spProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/6032d191-3b2e-4df1-9108-c955546973aa
- https://authoring-docs-microsoft.poolparty.biz/devrel/d7a55faf-a992-4e27-aa3a-eadc9830e778
platformId: 7c750291-6093-892e-60f8-0c5371e25bc7
---

# Tutorial: Enable Private Access traffic forwarding - Microsoft Entra Private Access | Microsoft Learn

The Private Access traffic forwarding profile enables the Global Secure Access client to tunnel traffic to Microsoft's globally distributed cloud services which then broker a connection via Private Network Connectors. Enabling this traffic forwarding profile allows workers to securely access on-premises and private resources without a traditional VPN and can enforce Microsoft Entra ID-native access controls for both remote users and users who are in the office. With the features of Microsoft Entra Private Access, you can control which private resources can be accessed and provide Zero Trust Network Access (ZTNA) to your internal applications.

In this tutorial, you:

- Enable the Private Access traffic forwarding profile
- Assign users and groups to the profile
- Install the GSA client on a Windows machine
- Verify the Private Access profile is successfully configured

## Key concepts

Tip

**Traffic forwarding profiles** tell the Global Secure Access client which traffic should be captured and sent to the service edge.

For Private Access, this means:

- Traffic destined for configured private applications can be tunneled through Microsoft's service.
- Access decisions are based on user/app assignments in Microsoft Entra ID rather than broad network-level trust.
- You can phase rollout by assigning specific users or groups.

Enabling the forwarding profile alone doesn't grant access to every private resource. The resource's network destination still needs to be configured (Quick Access or enterprise application) and users must be assigned.

### Step 1: Enable the Private Access traffic forwarding profile

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com/) as a **Global Secure Access Administrator**.
2. Browse to **Global Secure Access &gt; Connect &gt; Traffic forwarding**.
3. If the banner **Traffic Forwarding Profiles v2 is here** is visible, select **Switch to v2** then click **Okay** to confirm.

    ![Screenshot of the Traffic Forwarding Profiles v2 banner with Switch to v2 highlighted.](media/tutorial-private-access-enable-traffic-forwarding/traffic-forwarding-profile-v2.png)
4. Select **Private access traffic forwarding profile**.
5. Set **Status** to **Enable** and click **Save**.

    ![Screenshot of the Traffic forwarding page with the enabled Private access traffic forwarding profile highlighted.](media/tutorial-private-access-enable-traffic-forwarding/private-access-forwarding-profile-v2.png)

### Step 2: Assign users and groups

1. Continuing on the **Edit Private access traffic forwarding profile** page, select **Assignments**.
2. Next to **User and device assignments**, select **View**.
3. Select **Selected users and devices** then click **Okay**.
4. Select **0 users, 0 groups, 0 devices assigned**.
5. Search for and select the users or groups you want to include, then click **Select**.
6. Click **Save**.

Note

For POC testing, consider creating a dedicated security group containing only your test users.

Note

With the Private Access profile enabled and assigned to users, the GSA client can capture traffic for configured private destinations. Traffic is evaluated by Global Secure Access policies and then brokered through the Private Network Connector to the target internal resource. However, at this point there are no apps configured with network segments so nothing happens. Configure your first app in the next tutorial.

### Step 3: Install the GSA client

1. Download the GSA client for Windows 11 from one of these links OR using this [sample PowerShell script](scripts/powershell-windows-client-install-proof-of-concept).
    - For standard Windows 11 machines use `https://aka.ms/GlobalSecureAccess-Windows`
    - For ARM-based Windows 11 machines use `https://aka.ms/GlobalSecureAccess-WindowsOnArm`
2. Run the downloaded installer and complete the setup wizard.
3. Verify the GSA client icon appears in the Windows system tray.

![Screenshot showing the GSA client icon in the Windows system tray.](media/tutorial-private-access-enable-traffic-forwarding/global-secure-access-tray-icon.png)

Note

If you installed the client without using the [sample PowerShell script](scripts/powershell-windows-client-install-proof-of-concept) and you plan to test MFA on an RDP connection, be sure to increase the `TimeoutTcpDirectConnection` value in your device's registry to at least 60 seconds to avoid timeout errors. If you wish to do so manually you can run the following:

```
function Test-IsAdmin {
  $id = [Security.Principal.WindowsIdentity]::GetCurrent()
  $pr = New-Object Security.Principal.WindowsPrincipal($id)
  return $pr.IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
}
if (-not (Test-IsAdmin)) {
  Write-Host "This script must be run as Administrator." -ForegroundColor Red
  exit 1
}

$key   = "HKLM:\Software\Microsoft\Terminal Server Client"
$name  = "TimeoutTcpDirectConnection"
$value = 60

if (-not (Test-Path $key)) {
   New-Item -Path $key -Force | Out-Null
}

Set-ItemProperty -Path $key -Name $name -Value $value -Type DWord
Write-Host "Set $key\$name = $value" -ForegroundColor Green
```

### Step 4: Verify results (Private Access checks)

1. Right-click the GSA tray icon and select **Advanced Diagnostics**.
2. Open **Forwarding profile**.
3. Confirm the **Private access** profile is present for the signed-in user.

    ![Screenshot showing the Private Access forwarding profile in the GSA client.](media/tutorial-private-access-enable-traffic-forwarding/private-access-forwarding-profile.png)

    Tip

    Since no applications with network segments are configured yet, the rules in the Private Access profile are empty. This is expected until private resources are configured in later tutorials.
4. Optionally review the **Health check** tab and confirm there are no critical client connectivity issues.

Tip

The GSA client automatically checks for traffic forwarding profile updates every 5 minutes. You can see the latest check time in the **Forwarding profile** tab. If recent changes aren't shown yet, wait a few minutes and refresh.

## What you learned

In this exercise, you accomplished the following:

- **Enabled the Private Access forwarding profile** - This activated the client path for private-resource traffic.
- **Scoped who receives the profile** - You learned how to assign users/groups for controlled rollout.
- **Installed and validated the GSA client** - You confirmed the client can receive Private Access forwarding configuration.

With the Private Access forwarding profile enabled, client traffic to private apps will be tunneled securely to its destination.