---
layout: FAQ
title: FAQ for Microsoft-provided SMS and voice retirement - Microsoft Entra ID | Microsoft Learn
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sms-voice-retirement-faq
summary: >
  <p>This article answers frequently asked questions about the retirement of Microsoft-provided SMS and voice authentication in Microsoft Entra ID. For the full timeline and migration guidance, see <a href="concept-sms-voice-retirement">Passkeys by default and retirement of Microsoft-provided SMS and voice authentication</a>.</p>
uhfHeaderId: MSDocsHeader-Entra
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
author: marinasanchezz1
ms.author: marisanchez
ms.service: entra-id
ms.subservice: authentication
manager: dougeby
description: Frequently asked questions about the retirement of Microsoft-provided SMS and voice authentication in Microsoft Entra ID and the move to passkeys.
ms.topic: faq
ms.date: 2026-12-03T00:00:00.0000000Z
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1026
locale: en-us
document_id: 7d241049-d1d4-6991-e114-d191c7e423a7
document_version_independent_id: 7d241049-d1d4-6991-e114-d191c7e423a7
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/authentication/concept-sms-voice-retirement-faq.yml
site_name: Docs
depot_name: MSDN.entra-docs
page_type: faq
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/authentication/concept-sms-voice-retirement-faq
moniker_range_name: 
monikers: []
item_type: Content
source_path: docs/identity/authentication/concept-sms-voice-retirement-faq.yml
cmProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/1433a524-c01f-4b87-beab-670c040dea4f
- https://authoring-docs-microsoft.poolparty.biz/devrel/b1cfdec6-b0c3-4209-818c-736879856e0e
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/57eae307-c3a1-4cac-b645-1a899934bac8
spProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/312f1f05-a431-4193-8a4d-e6245d5966de
- https://authoring-docs-microsoft.poolparty.biz/devrel/2d0723c1-cf38-4c30-ab3d-5df787b33270
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/ee561821-1ac7-45a8-9409-6ba5eb7a5b97
platformId: 26fcaa0c-2ce8-767b-3f99-979393978ab7
---

# FAQ for Microsoft-provided SMS and voice retirement - Microsoft Entra ID | Microsoft Learn

This article answers frequently asked questions about the retirement of Microsoft-provided SMS and voice authentication in Microsoft Entra ID. For the full timeline and migration guidance, see [Passkeys by default and retirement of Microsoft-provided SMS and voice authentication](concept-sms-voice-retirement).

## Why is Microsoft provided telecom delivery for SMS and Voice ending?

The primary driver is security. As the industry moves toward phishing-resistant authentication, Microsoft Entra ID is making passkeys the default authentication experience. SMS and voice are among the most vulnerable authentication methods available today and provide significantly weaker protection against phishing and account compromise than passkeys.

Organizations that still require SMS or voice will continue to have that option through telephony providers when there is a legitimate business, regulatory, or technical need. This change is intended to modernize authentication while preserving flexibility for those scenarios.

Beginning September 1, 2026, passkeys will be automatically enabled for users currently enabled for SMS or voice. Beginning February 1, 2027, the retirement applies to all users except Global Administrators and external users. If you haven't configured a telephony provider through Microsoft Security Store, users in scope of the February 1 retirement can no longer use SMS or voice for MFA. Users in scope of that retirement whose only MFA method is SMS or voice will be required to register a passkey during sign-in before they can continue accessing their account. Global Administrators and external users follow a later retirement date of July 1, 2027. Internal guest users aren't included in that July 1 group and still follow the February 1, 2027 retirement date. Tenants that have configured a telephony provider can continue using SMS or voice according to their organization's policies.

## Do Global Administrators and external users have a different retirement date?

Yes. Microsoft-provided SMS and voice authentication will be retired on July 1, 2027 for Global Administrators and external users.

Internal guest users aren't included in that July 1 group and still follow the February 1, 2027 retirement date.

## Which retirement date applies if I'm eligible for Global Administrator through a role-assignable group but haven't activated the role?

If you're eligible for the Global Administrator role through a role-assignable group in Microsoft Entra Privileged Identity Management (PIM) but haven't activated the role, you're treated as a regular user. The February 1, 2027 retirement date applies to you.

The July 1, 2027 retirement date for Global Administrators applies only while your Global Administrator role is active. Being eligible for the role doesn't qualify you for the later date.

## Will there be costs associated with using a telephony provider through Microsoft Security Store?

Yes. Pricing varies by telephony provider and region. Costs depend on your usage, geographic distribution, selected provider, and offer. Review the Soprano and Telesign offers in the [telephony provider FAQ](telephony-providers-faq#costs-and-billing) for specific pricing and commercial details.

However, migrating Microsoft provided SMS and voice users to Passkeys incur no additional cost.

## Will my users be auto-migrated, or do I have to do it?

Starting September 1, 2026, users enabled for SMS or voice in the Microsoft Entra Authentication Methods Policy (AMP), or in legacy MFA settings, are automatically enabled for passkeys in AMP. These users are scoped to a passkey profile that allows all types of passkeys. As a one-time change, your registration campaign settings are updated to **Microsoft managed** to target passkeys and bring these users into scope.

When these users next sign in and complete MFA, the registration campaign nudges them to register a passkey. By default, users have unlimited snoozes of the nudge prompt. To stop automatic passkey enablement, use the [temporary opt-out](concept-sms-voice-retirement#temporarily-opt-out-of-the-automatic-passkey-enablement). If the registration campaign already changed to **Microsoft managed**, disable it separately to stop campaign nudges.

## Why can't I turn off passkeys, and why do I see an SMS/voice target in my passkey profiles?

The **SMS/voice** target scoped to the **SMS/voice user Passkeys** profile is part of automatic passkey enablement for SMS and voice users. This dynamic enablement automatically enables users for passkeys in the Microsoft Entra Authentication Methods Policy (AMP) if they're enabled for SMS or voice in AMP or in legacy MFA settings. These users are scoped to a passkey profile that allows all types of passkeys.

While automatic enablement applies, you can't turn off passkeys for these users through the passkey settings. If you don't want this configuration, use the [temporary opt-out](concept-sms-voice-retirement#temporarily-opt-out-of-the-automatic-passkey-enablement). After you opt out, automatic passkey enablement no longer applies, and you can edit the passkey settings.

## I opted out. Why are some users still nudged to register a passkey?

Changing the registration campaign to **Microsoft managed** was a one-time change. Opting out of automatic passkey enablement doesn't undo a registration campaign change that already occurred, so users can still receive passkey registration nudges.

To stop registration campaign nudges, go to **Entra ID** &gt; **Authentication methods** &gt; **Registration campaign** in the Microsoft Entra admin center, select **Edit**, set **State** to **Disabled**, and select **Save**. For more information, see [Configure the registration campaign policy](how-to-mfa-registration-campaign#enable-the-registration-campaign-policy-by-using-the-microsoft-entra-admin-center).

Disabling the registration campaign doesn't opt users out of the blocking passkey registration requirement on their applicable SMS and voice retirement date.

## What about SSPR (self-service password reset)?

The retirement of native SMS and voice applies across Microsoft Entra, including SSPR. However, users can still use SMS and voice through a telephony provider available in Microsoft Security Store.

Microsoft is also planning to introduce support to change password for users who authenticate with passwordless sign in. More details to come.

## What's Microsoft Security Store?

Instead of Microsoft-provided SMS or voice, you can contract directly with a supported telephony provider through Microsoft Security Store. You get regional control and can select a provider that meets your local security and compliance requirements. This option is for customers who have a regulated or operational requirement for a telephony channel.

Soprano and Telesign are the initial telephony providers available during the private preview. More providers will become available by general availability. The configuration experience becomes available beginning October 30, 2026. For provider and offer information, see [Choose a telephony provider for SMS and voice authentication](concept-telephony-providers).

## Where can I see if my tenant is in scope?

To find users still using SMS or Voice, run the [PowerShell script](https://github.com/microsoft/entra-sms-voice-usage-analyzer) described in the main retirement article. Any non-zero result means you're in scope.

## Which cloud environments are included in this timeline?

This timeline applies to public cloud environments, including GCC. Other cloud environments will follow on a later schedule, and we will provide advance communications to help customers prepare for the transition.

## What authentication options can my organization use in China as Microsoft-provided SMS and voice are retired?

Passkeys remain the recommended option where supported. However, availability can vary by device, browser, and app, including on Android devices in China. If users can't use mobile passkeys, your organization can consider these options:

- **FIDO2 security keys:** Use a supported hardware security key as a phishing-resistant alternative to mobile passkeys.
- **Authenticator verification codes:** Use time-based one-time password (TOTP) codes generated by Microsoft Authenticator or another OATH TOTP-compatible app. TOTP doesn't depend on SMS delivery or push notifications, but isn't phishing-resistant and doesn't satisfy a Conditional Access policy that requires phishing-resistant authentication. For more information, see [OATH tokens](concept-authentication-oath-tokens).
- **A telephony provider:** If users still need SMS or voice for business, regulatory, or technical reasons, configure a supported provider through Microsoft Security Store and migrate those users before their applicable retirement date. See [Choose a telephony provider for SMS and voice authentication](concept-telephony-providers).

After you enable software OATH tokens for users, they can use Microsoft Authenticator or another OATH TOTP-compatible app to generate verification codes. Third-party software OATH tokens are enabled for sign-in by default unless disabled by an administrator, providing an alternative where Microsoft Authenticator is unavailable. For more information, see [Manage third-party software OATH tokens](how-to-mfa-manage-oath-tokens#manage-third-party-software-oath-tokens).

TOTP remains supported for existing and new registrations after February 1, 2027, subject to your organization's policies. Users who have registered and use TOTP for MFA won't receive the blocking passkey registration prompt. The blocking nudge applies to users whose only available MFA method is Microsoft-provided SMS or voice and who haven't been migrated to a telephony provider.

Users who remain enabled for SMS or voice can still receive a snoozable passkey registration campaign prompt. After users successfully register and test their replacement method, remove them from the **SMS** and **Voice calls** policy scope if they no longer need those methods to prevent further nudges.

## Will Azure AD B2C or Microsoft Entra External ID tenants be impacted by this announcement?

Azure AD B2C is out of scope and isn't affected. For Microsoft Entra External ID, this change comes next year, and a separate announcement will follow. So there's no change for either Azure AD B2C or Microsoft Entra External ID tenants with this announcement.

## When will passkey support be available for B2B users?

Passkey (FIDO2) registration and authentication are generally available for internal guest users. Passkey support for B2B external users (guests and members) is planned to be available in Q1 of calendar year 2027.

These users are included in the scope of the retirement of Microsoft-provided SMS and voice authentication.

External users follow the July 1, 2027 retirement date. Internal guest users still follow the February 1, 2027 retirement date.

## Are external MFA methods impacted by SMS and voice retirement?

No, only SMS and voice authentication method policies and legacy MFA policies are retired.

On September 1, 2026, users that are enabled for SMS or voice in the authentication method policies or legacy MFA policies are auto-enabled for passkeys and nudged to register. External MFA users aren't in scope unless they're also enabled for SMS or voice.

## What if I have different plans for my tenant than enabling passkeys for SMS/voice users, such as configuring a telephony provider or migrating users to another authentication method?

A temporary opt-out is available for the September 1, 2026 through February 1, 2027 changes. This lets you stop automatic passkey enablement while you complete transition activities, such as configuring a telephony provider or migrating to other authentication methods.

To opt out, update your authentication methods policy using Microsoft Graph and set the `passkeyDynamicMigration` property to `true`.

**Request**

```http
PATCH https://graph.microsoft.com/beta/policies/authenticationmethodspolicy
Content-Type: application/json

{
   "optOutSettings": {
     "passkeyDynamicMigration": true
   }
}
```

After this setting is applied, your tenant is excluded from automatic passkey enablement during the opt-out period, and you can edit the passkey settings. The opt-out doesn't undo the one-time registration campaign change to **Microsoft managed**. To stop campaign nudges, set the registration campaign **State** to **Disabled**.

Beginning February 1, 2027, standard passkey migration and enforcement timelines apply regardless of this setting for users in scope of the February 1 retirement. Global Administrators and external users instead follow the July 1, 2027 retirement date. Internal guest users remain on the February 1, 2027 retirement date.

However, if your tenant still has users enabled for Microsoft-managed SMS or voice on their applicable retirement date, and you haven't configured a telephony provider through Microsoft Security Store, those users will no longer be able to use SMS or voice to satisfy MFA requirements and continue signing in.

After the applicable retirement date, users whose only available MFA method is SMS or voice will be required to register a passkey during sign-in to continue accessing their account.

There is no opt out for enforcement. This requirement applies to all tenants on the applicable retirement date for each user population.

## Will users receive a blocking passkey registration prompt if we configure a telephony provider?

No. If you configure a telephony provider through Microsoft Security Store and migrate all users who need SMS or voice before their applicable retirement date, those users won't receive the blocking passkey registration prompt as part of the SMS and voice retirement enforcement.

Telephony providers are intended for organizations that have a business, regulatory, or technical need to continue using SMS or voice. Make sure that the provider is configured and that all affected users are migrated before their applicable retirement date. Global Administrators and external users follow the July 1, 2027 retirement date. Internal guest users aren't included in that July 1 group and still follow the February 1, 2027 retirement date. Users who remain enabled for Microsoft-provided SMS or voice are still subject to the passkey registration requirement.

## Are customers going to get locked out of their accounts on the retirement date?

No. If customers do not configure a telephony provider by the applicable retirement date, users who still use SMS and voice will receive a blocking registration prompt to register a passkey. They will no longer be able to skip this prompt and will need to complete passkey registration before they can continue to sign in. Global Administrators and external users follow the July 1, 2027 retirement date. Internal guest users aren't included in that July 1 group and still follow the February 1, 2027 retirement date. Organizations that need SMS or voice after retirement can choose a telephony provider through Microsoft Security Store.