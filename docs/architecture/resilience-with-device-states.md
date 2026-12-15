---
title: Build resilience by using device states in Microsoft Entra ID - Microsoft Entra | Microsoft Learn
description: A guide for architects and IT administrators to building resilience by using device states
canonicalUrl: https://learn.microsoft.com/en-us/entra/architecture/resilience-with-device-states
platformId: e07fce79-5a22-48c4-3e24-e047b3214663
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: adamstoffel
ms.author: adamstoffel
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
ms.service: entra
manager: adamstoffel
ms.topic: concept-article
ms.date: 2022-11-16T00:00:00Z
ms.subservice: architecture
document_id: 1d78992e-bafa-1cfb-d3c2-b16c5428cae9
document_version_independent_id: dc40edcb-d61c-5150-83d3-88862aaab174
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/architecture/resilience-with-device-states.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: architecture/resilience-with-device-states
moniker_range_name: ''
source_path: docs/architecture/resilience-with-device-states.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/architecture/resilience-with-device-states.md
---

# Build resilience by using device states in Microsoft Entra ID - Microsoft Entra

By enabling [device states](../identity/devices/overview) with Microsoft Entra ID, administrators can author [Conditional Access policies](../identity/conditional-access/overview) that control access to applications based on device state. Enabling device states satisfies strong authentication requirements for resource access, reduces multifactor authentication requests, and improves resiliency.

The following flow chart presents ways to onboard devices in Microsoft Entra ID that enable device states. You can use more than one in your organization.

![flow chart for choosing device states](media/resilience-with-device-states/admin-resilience-devices.png)

When you use [device states](../identity/devices/overview), in most cases users will experience single sign-on to resources through a [Primary Refresh Token (PRT)](../identity/devices/concept-primary-refresh-token). The PRT contains claims about the user and the device. You can use these claims to get authentication tokens to access applications from the device. The PRT is valid for 14 days and is continuously renewed as long as the user actively uses the device, providing users a resilient experience. For more information about how a PRT can get multifactor authentication claims, see [When does a PRT get an MFA claim](../identity/devices/concept-primary-refresh-token).

## How do device states help?

When a PRT requests access to an application, its device, session, and MFA claims are trusted by Microsoft Entra ID. When administrators create policies that require either a device-based control or a multifactor authentication control, then the policy requirement can be met through its device state without attempting MFA. Users won't see more MFA prompts on the same device. This increases resilience to a disruption of the Microsoft Entra multifactor authentication service or dependencies such as local telecom providers.

## How do I implement device states?

- Enable [Microsoft Entra hybrid joined](../identity/devices/hybrid-join-plan) and [Microsoft Entra join](../identity/devices/device-join-plan) for company-owned Windows devices and require that they be joined, if possible. If not possible, require that they be registered. If there are older versions of Windows in your organization, upgrade those devices to use Windows 10.
- Standardize user browser access to use either [Microsoft Edge](/en-us/deployedge/microsoft-edge-security-identity) or Google Chrome with the [Microsoft Single Sign On extension](https://chrome.google.com/webstore/detail/windows-10-accounts/ppnbnpeolgkicgegkbkbjmhlideopiji) that enable seamless SSO to web applications using the PRT.
- For personal or company-owned iOS and Android devices, deploy the [Microsoft Authenticator App](https://support.microsoft.com/account-billing/how-to-use-the-microsoft-authenticator-app-9783c865-0308-42fb-a519-8cf666fe0acc). In addition to MFA and password-less sign-in capabilities, the Microsoft Authenticator app enables single sign-on across native applications through [brokered authentication](../identity-platform/msal-android-single-sign-on) with fewer authentication prompts for end users.
- For personal or company-owned iOS and Android devices, use [mobile application management](/en-us/mem/intune/apps/app-management) to securely access company resources with fewer authentication requests.
- For macOS devices, use the [Microsoft Enterprise SSO plug-in for Apple devices (preview)](../identity-platform/apple-sso-plugin) to register the device and provide SSO across browser and native Microsoft Entra applications. Then, based on your environment, follow the steps specific to Microsoft Intune or Jamf Pro.