---
title: Protect against telephony fraud with your own telephony provider - Microsoft Entra ID | Microsoft Learn
description: Configure provider fraud protections, destination and spending controls, secure your CYOT or BYOT integration, monitor unusual activity, and respond to suspected fraud.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/authentication/choose-your-own-telephony-fraud-protection
platformId: 0e0e312f-34ec-5ec6-8352-086bba9d4cd9
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: tilarso
ms.author: tilarso
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/22920db1-ad25-ec11-b6e6-000d3a4f0789
ms.service: entra-id
ms.subservice: authentication
manager: tilarso
ms.topic: how-to
ms.date: 2026-11-23T00:00:00Z
ai-usage: ai-assisted
document_id: 72350b1a-8c4d-15d7-1e2b-943f50732ebf
document_version_independent_id: 72350b1a-8c4d-15d7-1e2b-943f50732ebf
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/authentication/choose-your-own-telephony-fraud-protection.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/authentication/choose-your-own-telephony-fraud-protection
moniker_range_name: ''
source_path: docs/identity/authentication/choose-your-own-telephony-fraud-protection.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/authentication/choose-your-own-telephony-fraud-protection.md
---

# Protect against telephony fraud with your own telephony provider - Microsoft Entra ID

With Choose Your Own Telephony Provider (CYOT) or Bring Your Own Telephony (BYOT), SMS and voice traffic runs through your own telephony provider account. You control the fraud protections, allowed destinations, and spending limits that match your organization's traffic and risk profile. The guidance in this article applies to both options; available controls depend on your provider.

Important

Set up your provider's fraud and spending controls before you move production traffic to CYOT or BYOT.

## Shared responsibility

| Owner | Responsibility |
| --- | --- |
| Microsoft | Protects code generation and validation in Microsoft Entra ID, and the handoff to your endpoint. |
| Your organization | Manages the provider account, secures the integration, and configures fraud controls. |
| Telephony provider | Delivers SMS and voice, and offers fraud, destination, and spending controls. |

## Configure fraud protections with your provider

Work with your provider to turn on the controls available for your account:

- **Fraud protection:** Turn on the provider's detection for suspicious SMS and voice traffic.
- **Destination restrictions:** Allow only the countries and regions where your users are.
- **Channel restrictions:** Turn on only the channels you use.
- **Spending controls:** Set usage limits and budget alerts.
- **Notifications:** Turn on alerts for unusual activity.

Note

Controls and defaults vary by provider. Ask your provider which protections are on by default and which you need to configure.

## Keep your integration secure

The setup script configures authentication and request validation for your Azure Function. Keep these settings in place, including when you customize the Function.

Your organization is responsible for renewing and rotating the integration's application credentials and certificates.

## Monitor for unusual activity

Review SMS and voice volume in your provider's usage reports. A sudden increase in volume, or traffic to destinations you don't expect, can signal fraud.

## Respond to suspected fraud

1. Contact your telephony provider to review the affected traffic.
2. Restrict the affected destinations, channels, or usage with your provider's controls.
3. Investigate the requests using the Microsoft Entra audit logs, the Function App logs, and your provider's records.
4. Update your protections before you restore traffic.

## Get support

| Issue | Contact |
| --- | --- |
| Fraud, provider account restrictions, delivery, or charges | Your telephony provider. For CYOT, find contact details in the provider's [Microsoft Security Store](https://securitystore.microsoft.com/) listing. For BYOT, use the support details supplied directly by your provider. |
| Microsoft Entra authentication, code validation, or the handoff to your endpoint | Microsoft Support. See [Find help and get support for Microsoft Entra](/en-us/entra/fundamentals/how-to-get-support). |