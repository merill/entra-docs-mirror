---
title: Authentication methods in Microsoft Entra ID - SMS - Microsoft Entra ID | Microsoft Learn
description: Learn how to configure SMS for multifactor authentication and self-service password reset, and separately enable SMS as a first-factor sign-in method.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-sms-signin
platformId: 0cd46e47-e0dc-beb8-f75b-a494d3b5ee91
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
ms.date: 2026-12-09T00:00:00Z
ms.reviewer: anjusingh
ms.custom: sfi-ga-nochange, sfi-image-nochange
ai-usage: ai-assisted
document_id: b7e90747-a144-01b7-8066-31b31e4eb6aa
document_version_independent_id: 4855c2d8-d647-1ca0-fe5f-670495df5042
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/authentication/howto-authentication-sms-signin.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/authentication/howto-authentication-sms-signin
moniker_range_name: ''
source_path: docs/identity/authentication/howto-authentication-sms-signin.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/authentication/howto-authentication-sms-signin.md
---

# Authentication methods in Microsoft Entra ID - SMS - Microsoft Entra ID

Warning

**Microsoft-provided SMS and voice authentication is retiring February 1, 2027.** This retirement includes SMS first-factor sign-in. Move users to passkeys or configure a customer-managed telecom provider to avoid sign-in disruption. For details, see [SMS and voice authentication retirement](concept-sms-voice-retirement).

The SMS authentication method in Microsoft Entra ID supports two separate features. Users can receive an SMS code for multifactor authentication (MFA) or self-service password reset (SSPR). You can also separately enable **SMS first-factor sign-in**. Only SMS first-factor sign-in lets users enter a registered phone number and one-time passcode (OTP) instead of a username and password.

These uses of SMS are configured differently:

| Use | What the user does | Configuration |
| --- | --- | --- |
| SMS for MFA or SSPR | Uses an SMS code after another sign-in factor or to reset a password. | Enable the **SMS** authentication method, target users, and register each user's phone number. Don't select **Enable first factor sign-in**. |
| SMS first-factor sign-in | Uses a phone number and SMS code as the first factor instead of a username and password. | Enable the **SMS** authentication method, target users, register each user's phone number, and select **Enable first factor sign-in**. |

## Move to modern, phishing-resistant authentication

Important

SMS isn't a recommended authentication method because it's susceptible to known attacks. Microsoft recommends phishing-resistant authentication methods for improved security. Migrate users to one of the following methods:

- [Passkeys (FIDO2)](concept-authentication-passkeys-fido2)
- [Windows Hello for Business](/en-us/windows/security/identity-protection/hello-for-business/hello-overview)
- [Certificate-based authentication](concept-certificate-based-authentication)

SMS first-factor sign-in was designed to simplify the sign-in experience for frontline workers. It isn't recommended for information workers. For frontline shared-device scenarios, consider [QR code authentication](concept-authentication-qr-code).

This article explains how to configure the SMS authentication method policy and the additional steps required for SMS first-factor sign-in. For a list of apps that support SMS first-factor sign-in, see [App support for SMS-based authentication](how-to-authentication-sms-supported-apps).

## Before you begin

Here are some important points before you start:

- Don't enable SMS authentication for new deployments. Migrate existing users to a more secure authentication method before February 1, 2027.
- If you must maintain SMS first-factor sign-in during the retirement transition, enable it only for frontline workers.
- If you enable SMS authentication, make sure you follow best practices for using security controls for work or home access for frontline workers. For more information, see [Best practices to protect frontline workers](/en-us/entra/identity-platform/security-best-practices-for-frontline-workers).
- For frontline workers, migrate to QR code authentication. For more information, see [Authentication methods in Microsoft Entra ID - QR code authentication method](/en-us/entra/identity/authentication/concept-authentication-qr-code).

## Prerequisites

To complete this article, you need the following resources and privileges:

- An active Azure subscription.
    - If you don't have an Azure subscription, [create an account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- A Microsoft Entra tenant associated with your subscription.
    - If needed, [create a Microsoft Entra tenant](../../fundamentals/sign-up-organization) or [associate an Azure subscription with your account](../../fundamentals/how-subscriptions-associated-directory).
- You need at least the [Authentication Policy Administrator](../role-based-access-control/permissions-reference#authentication-policy-administrator) role in your Microsoft Entra tenant to enable SMS-based authentication.
- Each user that's enabled in the SMS authentication method policy must be licensed, even if they don't use it. Each enabled user must have one of the following licenses for Microsoft Entra ID, EMS, or Microsoft 365:
    - [Microsoft 365 F1 or F3](https://www.microsoft.com/licensing/news/m365-firstline-workers)
    - [Microsoft Entra ID P1 or P2](https://www.microsoft.com/security/business/identity-access-management/azure-ad-pricing)
    - [Enterprise Mobility + Security (EMS) E3 or E5](https://www.microsoft.com/microsoft-365/enterprise-mobility-security/compare-plans-and-pricing) or [Microsoft 365 E3 or E5](https://www.microsoft.com/microsoft-365/compare-microsoft-365-enterprise-plans)
    - [Office 365 F3](https://www.microsoft.com/microsoft-365/business/office-365-f3?activetab=pivot%3aoverviewtab)

## Known issues

Here are some known issues:

- SMS first-factor sign-in can't be combined with Microsoft Entra multifactor authentication in the same sign-in.
- Except for Teams, SMS first-factor sign-in isn't compatible with native Office applications.
- SMS first-factor sign-in isn't supported for B2B accounts.
- Federated users can't use SMS first-factor sign-in in the home tenant. They can use it only for cloud authentication.
- For MFA, Microsoft Entra ID automatically uses the user's default authentication method. If the default is SMS or voice call, some apps prompt the user to select **Text** or **Call** before sending the verification.
- [Cross-tenant synchronization](/en-us/entra/identity/app-provisioning/known-issues?pivots=cross-tenant-synchronization) doesn't support users with SMS first-factor sign-in enabled.

## Configure the SMS authentication method policy

First, enable the SMS authentication method and choose which users can use it. These steps make SMS available for MFA and SSPR. They don't enable SMS first-factor sign-in unless you also select **Enable first factor sign-in**.

Note

To reduce phishing and fraud risks, Microsoft will disable SMS first-factor sign-in for tenants with no SMS first-factor sign-in traffic in the last 30 days. Tenant administrators can re-enable SMS first-factor sign-in at any time by selecting the **Enable first factor sign-in** checkbox.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least an [Authentication Policy Administrator](../role-based-access-control/permissions-reference#authentication-policy-administrator).
2. Browse to **Entra ID** &gt; **Authentication methods** &gt; **Policies**.
3. From the list of available authentication methods, select **SMS**.

    ![Screenshot that shows how to select the SMS authentication method.](media/howto-authentication-sms-signin/authentication-methods-policy.png)
4. Select **Enable**.
5. Under **Target**, select **All users** or **Select users**. If you choose **Select users**, add the groups that should be able to use SMS.

    ![Screenshot of SMS settings with the Enable first factor sign-in checkbox selected.](media/howto-authentication-sms-signin/enable-sms-authentication-method.png)
6. Select **Save**.

If users need SMS only for MFA and SSPR, don't select **Enable first factor sign-in**. Users still need to register a phone number before they can use SMS.

## Enable SMS first-factor sign-in

Complete this section only if targeted users need to sign in with a phone number and SMS code instead of a username and password.

1. In the **SMS** authentication method policy, select **Enable first factor sign-in**.
2. Select **Save**.

Selecting **Enable first factor sign-in** doesn't register users' phone numbers. All users need a registered phone number to use SMS for MFA, SSPR, or first-factor sign-in.

## Configure a user's phone number for SMS authentication

Every user who uses SMS for MFA, SSPR, or first-factor sign-in needs a phone number associated with their account. Users can register their own phone number through [Security info](https://mysignins.microsoft.com/security-info), or an administrator can add it in the Microsoft Entra admin center.

A phone number registered for MFA or SSPR isn't automatically enabled for SMS first-factor sign-in. If the user already has a phone number, they can [set up SMS first-factor sign-in](https://support.microsoft.com/account-billing/set-up-sms-sign-in-as-a-phone-verification-method-0aa5b3b3-a716-4ff2-b0d6-31d2bcfbac42) in My Account.

To add a phone number for a user as an administrator, you need at least the [Authentication Administrator](../role-based-access-control/permissions-reference#authentication-administrator) role:

1. In the Microsoft Entra admin center, browse to **Entra ID** &gt; **Users**.
2. Select a user targeted by the SMS authentication method policy, and then select **Authentication methods**.
3. Select **+ Add authentication method**, and then select **Phone number** from the **Choose method** list.
4. Enter the user's phone number, including the country code, such as *+1 4251234567*. The Microsoft Entra admin center validates the phone number format.
5. From the **Phone type** list, select **Mobile**, **Alternate mobile**, or **Other**, as appropriate.

    ![Screenshot showing how to set a phone number for a user in the Microsoft Entra admin center to use with SMS authentication.](media/howto-authentication-sms-signin/set-user-phone-number.png)

    The phone number must be unique in your tenant. If you try to use the same phone number for multiple users, an error message is shown.
6. Select **Add**.

If SMS first-factor sign-in is enabled for the user, a check mark appears next to **SMS sign-in enabled**.

## Test SMS first-factor sign-in

These steps test only SMS first-factor sign-in. They don't test SMS as an MFA or SSPR verification method.

1. Open a new InPrivate or Incognito browser window, and go to https://www.office.com.
2. Select **Sign in**.
3. Enter the phone number configured for the user, and then select **Next**.

    ![Screenshot where to enter a phone number at the sign-in prompt for the test user.](media/howto-authentication-sms-signin/sign-in-with-phone-number.png)
4. Enter the six-digit code sent to the user's phone number.

    ![Screenshot showing where to enter the SMS confirmation code sent to the user's phone number.](media/howto-authentication-sms-signin/sign-in-with-phone-number-confirmation-code.png)

The user is signed in without entering a username or password.

## Troubleshoot SMS first-factor sign-in

Use the following guidance if you have problems enabling or using SMS first-factor sign-in. For a list of supported apps, see [App support for SMS-based authentication](how-to-authentication-sms-supported-apps).

### Phone number already set for a user account

If a user already registered a phone number for Microsoft Entra multifactor authentication or SSPR, that phone number isn't automatically enabled for SMS first-factor sign-in. The user or an administrator must separately configure it for SMS first-factor sign-in.

For more information on the end-user experience, see [SMS first-factor sign-in user experience for phone number](https://support.microsoft.com/account-billing/set-up-sms-sign-in-as-a-phone-verification-method-0aa5b3b3-a716-4ff2-b0d6-31d2bcfbac42).

### Error when trying to set a phone number on a user's account

If you receive an error when you try to set a phone number for a user account in the Microsoft Entra admin center, review the following troubleshooting steps:

1. Confirm that the **SMS** authentication method is enabled.
2. Confirm that the user is targeted by the **SMS** authentication method policy.
3. Confirm that **Enable first factor sign-in** is selected in the policy.
4. Make sure you set the phone number with the proper formatting, as validated in the Microsoft Entra admin center (such as *+1 4251234567*).
5. Make sure that the phone number isn't used elsewhere in your tenant.
6. Check that no voice number is set on the account. If a voice number is set, delete it, and then add the phone number again.