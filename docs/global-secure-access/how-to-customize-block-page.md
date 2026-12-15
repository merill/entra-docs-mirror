---
title: How to Customize Global Secure Access Block Page - Global Secure Access | Microsoft Learn
description: Use custom block pages to display organization-specific messaging internet access policies block users from accessing websites.
canonicalUrl: https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-customize-block-page
platformId: 9bb24781-76f9-877d-6de8-8e848512610d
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
ms.date: 2025-09-24T00:00:00Z
ai-usage: ai-assisted
document_id: bb5643b4-134f-32a1-30fe-4865db073e76
document_version_independent_id: bb5643b4-134f-32a1-30fe-4865db073e76
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/global-secure-access/how-to-customize-block-page.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: global-secure-access/how-to-customize-block-page
moniker_range_name: ''
source_path: docs/global-secure-access/how-to-customize-block-page.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/global-secure-access/how-to-customize-block-page.md
---

# How to Customize Global Secure Access Block Page - Global Secure Access

## Overview

The custom block page empowers you to customize the default body of the page from, "It's been restricted by your organization." you configure and preview tailored messaging to coincide with your organization's style guide when internet access policies block a user's request to access an internet resource. Use custom block pages to display organization-specific messaging internet access policies block users from accessing websites.

## Prerequisites

- Configure [Transport Layer Security (TLS) inspection](how-to-transport-layer-security).
- Configure [web content filtering](how-to-configure-web-content-filtering) and/or [threat intelligence filtering](how-to-configure-threat-intelligence).
- Ensure you have the [Global Secure Access Administrator role](/en-us/azure/active-directory/roles/permissions-reference) or equivalent role in Microsoft Entra ID assigned.

## Configure a custom block page

1. Navigate to **Global Secure Access** &gt; **Settings** &gt; **Session management** &gt; **Custom Block Page**
2. Switch **Custom body message** to **On**.
3. Configure the Customized body message you would prefer. For example, `Your admin at Contoso has blocked your access.`
4. (Optional) Paste one or multiple clickable links via limited markdown language (for example, `[click here](https://bing.com)`).
5. Preview the customized message with the **Preview** button.
6. Select **Save** to save the custom block page.

![Screenshot showing the preview experience in the admin portal](media/how-to-customize-block-page/custom-block-preview.png)

Note

A known transient issue could result in the configuration failing. The current mitigation is to reconfigure the custom block page and try again.

## Verify the block page

1. From a device with the Global Secure Access client installed and the Internet Access traffic forwarding profile enabled, attempt to navigate to a site that your policy blocks.
2. Observe the block experience and confirm the custom messaging displays.

![Screenshot showing end user experience of the custom block page](media/how-to-customize-block-page/custom-block.png)

## Notes and limitations

- The Custom body message is limited to 1024 Unicode (utf-8) characters.
- Changes to a custom block page might take a few minutes to propagate to active sessions.
- Custom block pages appear for TLS inspected traffic only.
- A known transient issue could result in the configuration failing. The current mitigation is to reconfigure the custom block page and try again.
- Ensure any contact information you publish complies with your organization's privacy policies.