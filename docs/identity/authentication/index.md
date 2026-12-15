---
title: Microsoft Entra authentication documentation - Microsoft Entra ID | Microsoft Learn
description: Learn how to manage and deploy Microsoft Entra self-service password reset, multifactor authentication, custom banned password list, and smart lockout.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/authentication/
platformId: d97679db-b011-434d-9cf6-592f7ee8be50
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: landing
summary: Learn how to manage and deploy Microsoft Entra self-service password reset, multifactor authentication, custom banned password list, and smart lockout.
schema: Landing
author: tilarso
ms.author: tilarso
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
ms.service: entra-id
ms.subservice: authentication
manager: tilarso
ms.topic: landing-page
ms.date: 2026-11-03T00:00:00Z
ms.custom: msecd-doc-authoring-108
document_id: 6f3ac9db-196f-7e5b-2c48-279414ded84f
document_version_independent_id: 102739f6-732c-e0a8-0cc8-fdd010815c1b
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/authentication/index.yml
site_name: Docs
depot_name: MSDN.entra-docs
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/authentication/index
moniker_range_name: ''
source_path: docs/identity/authentication/index.yml
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/authentication/index.yml
---

# Microsoft Entra authentication documentation

Learn how to manage and deploy Microsoft Entra self-service password reset, multifactor authentication, custom banned password list, and smart lockout.

## Deploy phishing-resistant authentication

### Concept

- [Passkeys (FIDO2)](concept-authentication-passkeys-fido2)
- [Passkeys in Microsoft Authenticator](concept-authentication-authenticator-app)
- [Windows Hello for Business](concept-authentication-windows-hello)
- [Certificate-based authentication](concept-certificate-based-authentication)
- [Platform SSO](/en-us/intune/intune-service/configuration/platform-sso-macos)

### Deploy

- [Get started with phishing-resistant MFA](how-to-plan-prerequisites-phishing-resistant-passwordless-authentication)

### How-To Guide

- [Enable passkeys (FIDO2) for your organization](how-to-authentication-passkeys-fido2)
- [Enable certificate-based authentication](how-to-certificate-based-authentication)

## About authentication

### Overview

- [What is authentication?](overview-authentication)
- [Authentication methods in Microsoft Entra ID](overview-authentication)

## High assurance (preview)

### Overview

- [Microsoft Entra High Assurance overview](../../verified-id/high-assurance)

### Concept

- [What is Microsoft Entra account recovery?](concept-account-recovery-overview)
- [FAQs about Microsoft Entra account recovery](self-service-account-recovery)
- [Passkeys (FIDO2)](concept-authentication-passkeys-fido2)

### How-To Guide

- [Configure Microsoft Entra account recovery](how-to-account-recovery-enable)
- [How users can recover their accounts](how-to-account-recovery-for-users)
- [Configure identity verification profiles](concept-authentication-verified-id#create-and-manage-identity-verification-profiles)
- [Plan identity-verified onboarding](../../verified-id/high-assurance#deployment-sequence)
- [Require identity verification with Conditional Access](../conditional-access/policy-require-identity-verification)
- [Configure risk policies](../../id-protection/howto-identity-protection-configure-risk-policies)

## Enable Microsoft Entra multifactor authentication

### Concept

- [How Microsoft Entra multifactor authentication works](concept-mfa-howitworks)

### Tutorial

- [Enable Microsoft Entra multifactor authentication](tutorial-enable-azure-mfa)
- [Enable risk-based Microsoft Entra multifactor authentication](tutorial-risk-based-sspr-mfa)

### Deploy

- [Deployment guide for Microsoft Entra multifactor authentication](howto-mfa-getstarted)