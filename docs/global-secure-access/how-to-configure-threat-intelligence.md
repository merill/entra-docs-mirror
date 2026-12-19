---
title: How to configure Global Secure Access threat intelligence - Global Secure Access | Microsoft Learn
description: Learn how to configure threat intelligence in Microsoft Entra Internet Access.
canonicalUrl: https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-threat-intelligence
platformId: 31cafae5-d00e-1ded-9058-b1c6b66c265e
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
ms.date: 2026-12-18T00:00:00Z
ms.subservice: entra-internet-access
ai-usage: ai-assisted
document_id: 20186138-87c3-b3f7-524a-97e64fed14ab
document_version_independent_id: 20186138-87c3-b3f7-524a-97e64fed14ab
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/global-secure-access/how-to-configure-threat-intelligence.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: global-secure-access/how-to-configure-threat-intelligence
moniker_range_name: ''
source_path: docs/global-secure-access/how-to-configure-threat-intelligence.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/global-secure-access/how-to-configure-threat-intelligence.md
---

# How to configure Global Secure Access threat intelligence - Global Secure Access

## Overview

Threat intelligence empowers you to protect your users from accessing malicious destinations on the internet, based on real-time data on current threats.

You can configure a threat intelligence policy to block users from high-severity known malicious internet destinations. In this policy, Microsoft Entra Internet Access blocks traffic based on domain and URL indicators from both Microsoft and third-party threat intelligence providers. With the threat intelligence rule engine, you can also configure allow lists for handling false positives. All of these policies can become context-aware with the Security Profile framework, linking Global Secure Access (GSA) security policies to Conditional Access.

## Prerequisites

- Administrators who interact with **Global Secure Access** features must have one or more of the following role assignments depending on the tasks they're performing.

    - The [Global Secure Access Administrator role](/en-us/azure/active-directory/roles/permissions-reference) role to manage the Global Secure Access features.
    - The [Conditional Access Administrator](/en-us/azure/active-directory/roles/permissions-reference#conditional-access-administrator) to create and interact with Conditional Access policies.
- Complete the [Get started with Global Secure Access](quickstart-access-admin-center) guide.
- [Install the Global Secure Access client](how-to-install-windows-client) on end user devices.
- You must disable Domain Name System (DNS) over HTTPS (Secure DNS) to tunnel network traffic. Use the rules of the fully qualified domain names (FQDNs) in the traffic forwarding profile. For more information, see [Configure the DNS client to support DoH](/en-us/windows-server/networking/dns/doh-client-support#configure-the-dns-client-to-support-doh).
- Disable built-in DNS client on Chrome and Microsoft Edge.
- IPv6 traffic isn't acquired by the client and is therefore transferred directly to the network. To enable all relevant traffic to be tunneled, set the network adapter properties to [IPv4 preferred](troubleshoot-global-secure-access-client-diagnostics-health-check#ipv4-preferred).
- To prevent QUIC traffic from bypassing HTTP inspection, acquire and block it with cloud firewall. HTTP applications that support fallback can use HTTP/2 or HTTP/1.1 over TCP; applications without fallback might lose connectivity. Known client issues can also cause QUIC failures on some platforms even when traffic is allowed, but don't rely on these failures to enforce inspection. For configuration and verification steps, see [Control QUIC traffic on UDP port 443](how-to-configure-cloud-firewall-clients#control-quic-traffic-on-udp-port-443).
- (Optional) [Configure Transport Layer Security (TLS) inspection](how-to-transport-layer-security) in order for URL indicators to be evaluated against HTTPS traffic.

## High level steps

There are several steps to configuring threat intelligence. Take note of where you need to configure a Conditional Access policy.

1. Enable internet traffic forwarding.
2. Create a threat intelligence policy.
3. Configure your allow list (optional).
4. Create a security profile.
5. Link the security profile to a Conditional Access policy.

## Enable internet traffic forwarding

The first step is to enable the Internet Access traffic forwarding profile. To learn more about the profile and how to enable it, see [How to manage the Internet Access traffic forwarding profile](how-to-manage-internet-access-profile).

You can scope the Internet Access profile to specific users and groups. To learn more about user and group assignment, see [How to assign and manage users and groups with traffic forwarding profiles](how-to-manage-users-groups-assignment).

## Create a threat intelligence policy

1. Browse to **Global Secure Access** &gt; **Secure** &gt; **Threat Intelligence Policies**.
2. Select **Create policy**.
3. Enter a name and description for the policy and select **Next**.
4. The default action for threat intelligence is "Allow". This means that if traffic doesn't match a rule in the threat intelligence policy, the policy engine will allow the traffic to go to the next security control.
5. Select **Next** and **Review** your new threat intelligence policy.
6. Select **Create**

Important

This policy is created with a rule blocking access to destinations where high severity threats are detected. Microsoft defines high severity threats as domains or URLs associated with active malware distribution, phishing campaigns, command-and-control (C2) infrastructure, and other threads, identified by Microsoft and third-party threat intelligence feeds with high confidence.

## Configure your allow list (optional)

If you're aware of sites that may be business-critical or are labeled as false positives, you can configure rules that allow these sites. Note the security risks involved with this action, as the internet threat landscape is ever-changing.

1. Under **Global Secure Access** &gt; **Secure** &gt; **Threat Intelligence Policies**, select your chosen threat intelligence policy.
2. Select **Rules**.
3. Select **Add rule**.
4. Enter a name, description, priority, and status for the rule.
5. Edit **Destination FQDNs** and select the list of domains for your allow list. You can enter these FQDNs as comma-separated domains.
6. Select **Add**.

## Create a security profile or configure the baseline profile

Security profiles are a grouping of security controls like web content filtering and threat intelligence policies. You can assign, or link, security profiles with Microsoft Entra Conditional Access policies. One security profile can contain a policy of each type.

In this step, you create a security profile to group filtering policies like web content filtering and/or threat intelligence. Then you assign, or link, the security profiles with a Conditional Access policy to make them user or context aware.

Since threat intelligence is critical for users' basic security posture, you can alternatively link your threat intelligence policy to the baseline security profile, which applies policy to all users' traffic in your tenant.

Note

You can only configure threat intelligence policy per security profile. Rule priorities within each security control handle exceptions, and security controls follow the ordering, (1) TLS inspection &gt; (2) Web content filtering &gt; (3) Threat intelligence &gt; (4) File type &gt; (5) Data loss prevention &gt; (6) Third-party

1. Browse to **Global Secure Access** &gt; **Secure** &gt; **Security profiles**.
2. Select **Create profile**.
3. Enter a name and description for the profile and select **Next**.
4. Select **Link a policy** and then select **Existing threat intelligence policy**.
5. Select the threat intelligence policy you already created and select **Add**.
6. Select **Next** to review the security profile and associated policy.
7. Select **Create profile**.
8. Select **Refresh** to view the new profile.

## Create and link Conditional Access policy

Create a Conditional Access policy for end users or groups and deliver your security profile through Conditional Access Session controls. Conditional Access is the delivery mechanism for user and context awareness for Internet Access policies.

1. Browse to **Identity** &gt; **Protection** &gt; **Conditional Access**.
2. Select **Create new policy**.
3. Enter a name and assign a user or group.
4. Select **Target resources** and **All internet resources with Global Secure Access**.
5. Select **Session** &gt; **Use Global Secure Access security profile** and choose a security profile.
6. Select **Select**.
7. In the **Enable policy** section, ensure **On** is selected.
8. Select **Create**.

Note

Applying a new security profile can take up to 60-90 minutes because security profiles are enforced via access tokens.

Note

To expedite Conditional Access configuration changes *for testing*, revoke user sessions in the Entra Admin Center (select **Revoke sessions** on the user's overview page). This forces users to obtain new tokens with updated policies. Learn more about [Continuous Access Evaluation](concept-universal-continuous-access-evaluation).

## Verify end user policy enforcement

Use a Windows device with the Global Secure Access client installed. Sign in as a user that is assigned the Internet traffic acquisition profile. Test that navigating to malicious websites is blocked as expected.

Note

After configuring a threat intelligence policy, you may need to [clear your browser's cache](https://www.microsoft.com/edge/learning-center/how-to-manage-and-clear-your-cache-and-cookies) to validate policy enforcement.

1. Right-click on the Global Secure Access client icon in the task manager tray and open **Advanced Diagnostics** &gt; **Forwarding profile**. Ensure that the Internet access acquisition rules are present.
2. Navigate to a known malicious site (for example, `entratestthreat.com` or `smartscreentestratings2.net`). Ensure that you're blocked and that the Threat Type field is nonempty in the traffic logs. Traffic logs may take up to 5 minutes to appear in the portal.
3. If blocked by Microsoft Defender or Smart screen, override and access the site to test the Global Secure Access block message. You can do this by choosing "Continue to the unsafe site (not recommended)" under "More information."
4. To test allow-listing, create a rule in the Threat Intelligence policy to allow access to the site. Within 2 minutes, you should be able to access it. (You may need to clear your browser cache.)
5. Evaluate the rest of the threat feed against your known threat indicators.

![Screenshot showing a plaintext browser error for unencrypted or TLS inspected HTTP traffic.](media/how-to-configure-threat-intelligence/http-block-threat-intelligence.png)

Caution

Testing with real malicious sites should be performed in a sandbox or test environment to protect your device and enterprise.