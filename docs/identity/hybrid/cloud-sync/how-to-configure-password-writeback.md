---
title: Microsoft Entra UPAD password writeback (Preview) - Microsoft Entra ID | Microsoft Learn
description: Configure and validate password writeback for cloud-managed Microsoft Entra ID users provisioned to AD so they can access password-based applications.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/how-to-configure-password-writeback
platformId: 1a4ae5d1-bf6d-5b70-c935-f8dcae4dc81c
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: dhanyahk
ms.author: dhanyahk
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/22920db1-ad25-ec11-b6e6-000d3a4f0789
ms.service: entra-id
manager: damaiya
ms.subservice: hybrid-cloud-sync
ms.topic: how-to
ms.date: 2026-12-15T00:00:00Z
ms.custom: msecd-doc-authoring-1033
ai-usage: ai-generated
document_id: 80a49841-67ad-9ba7-95a9-4cf318916c7a
document_version_independent_id: 80a49841-67ad-9ba7-95a9-4cf318916c7a
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/hybrid/cloud-sync/how-to-configure-password-writeback.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/hybrid/cloud-sync/how-to-configure-password-writeback
moniker_range_name: ''
source_path: docs/identity/hybrid/cloud-sync/how-to-configure-password-writeback.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/hybrid/cloud-sync/how-to-configure-password-writeback.md
---

# Microsoft Entra UPAD password writeback (Preview) - Microsoft Entra ID

Configure password writeback for cloud-managed users provisioned from Microsoft Entra ID to on-premises Active Directory Domain Services (AD DS) through Microsoft Entra Cloud Sync. These users can then access applications that require an AD password, such as Lightweight Directory Access Protocol (LDAP) bind applications.

This article covers the user provisioning to Active Directory (UPAD) flow. Microsoft Entra ID manages the users, and Cloud Sync provisions their accounts to AD. This differs from the flow where AD manages users and synchronizes them to Microsoft Entra ID. In both flows, self-service password reset (SSPR) handles password writeback for supported resets and changes in Microsoft Entra ID, separately from user provisioning.

Use protected LDAP connections, such as LDAP over TLS (LDAPS), for password-based binds. Password writeback and user provisioning don't themselves enforce Microsoft Entra multifactor authentication (MFA) or Conditional Access on direct LDAP binds. Continue to use passwordless authentication where the application supports it.

Important

In the current UPAD experience, users who are provisioned to AD and can't access on-premises resources that require their AD password need to complete a supported password reset or change. With password writeback enabled, the operation writes the new password from Microsoft Entra ID to the provisioned AD account. Users then retry access with the new password. Provisioning the AD account alone doesn't synchronize its password. If access still fails, investigate the application's authentication and authorization requirements.

## Prerequisites

Before you configure password writeback:

- Complete the [prerequisites for provisioning to AD](how-to-prerequisites-provision-entra-to-active-directory), including licensing and service account permissions.
- Use provisioning agent build version [1.1.2334.0](reference-version-history#1123340) or later.
- Complete the [common Cloud Sync password writeback prerequisites](../../authentication/tutorial-enable-cloud-sync-sspr-writeback#prerequisites) for the Microsoft Entra ID to AD flow. Enabling SSPR and registering users for SSPR aren't prerequisites for UPAD password writeback.
- [Configure provisioning to AD](how-to-configure-entra-to-active-directory), then [test and enable provisioning](how-to-test-and-enable-provisioning-entra-to-active-directory). Confirm that the AD accounts exist before you validate password writeback.

Note

In UPAD, password writeback is configured at the tenant level, not per user. When enabled, it applies to users provisioned to AD; provisioning scoping filters don't provide a per-user password writeback setting.

If you use staged rollout for cloud authentication, check [password writeback support during staged rollout](how-provisioning-to-active-directory-works#password-writeback).

## Enable password writeback

UPAD uses the common Cloud Sync password writeback enablement procedure. The same procedure also applies to AD-managed users synchronized to Microsoft Entra ID.

To enable password writeback for your provisioned users:

1. Verify the [Cloud Sync service account permissions for password writeback](../../authentication/tutorial-enable-cloud-sync-sspr-writeback#configure-microsoft-entra-cloud-sync-service-account-permissions). Permissions to create and update user objects don't replace password writeback permissions.
2. Follow the common procedure to [enable password writeback in SSPR](../../authentication/tutorial-enable-cloud-sync-sspr-writeback#enable-password-writeback-in-sspr). The **Write back passwords with Microsoft Entra Connect cloud sync** checkbox is required for UPAD; it isn't optional.

## Supported password operations

Supported password resets and changes write back to AD for both provisioning flows, with the differences shown in the matrix. For UPAD, an end user's forced password change is supported after an administrator reset, and an administrator's forced change of their own password is supported after a reset. Forced password changes solely at first sign-in or due to password expiration aren't supported for UPAD.

| **Password operation and where it happens** | **AD-managed users synced to Microsoft Entra ID** | **Cloud-managed users provisioned to AD (UPAD, preview)** |
| --- | --- | --- |
| End user resets their own password in the **self-service password reset (SSPR) portal**. | Supported | Supported |
| End user voluntarily changes their password in **My Account / My Sign-ins**. | Supported | Supported |
| End user completes a **forced password change** at **Microsoft Entra sign-in**: at first sign-in, after an administrator reset, or when the password expires. | Supported | **Supported (after an administrator reset)** |
| Administrator resets their own password in the **SSPR portal**. | Supported | Supported |
| Administrator voluntarily changes their own password in **My Account / My Sign-ins**. | Supported | Supported |
| Administrator completes a **forced change of their own password** at **Microsoft Entra sign-in**: at first sign-in, after a reset, or when the password expires. | Supported | **Supported (after a reset)** |
| Administrator resets an end user's password in the **Microsoft Entra admin center**. | Supported | Supported |
| Administrator resets an end user's password through **Microsoft Graph**. | Supported | Supported |
| End user resets their own password through **PowerShell or Microsoft Graph**. | Not supported | Supported |
| Administrator resets an end user's password through **PowerShell**. | Not supported | Supported |
| Administrator resets an end user's password in the **Microsoft 365 admin center**. | Not supported | N/A |
| Administrator resets their own or another administrator's password with the **administrator password-reset tool**. | Not supported | N/A |

Operation support doesn't grant permission to reset an account's password. The caller must meet the selected interface's authorization requirements, and the password operation must succeed before writeback can occur. Password writeback must be enabled, and the UPAD user's AD account must exist. An SSPR reset also requires the user to meet SSPR requirements; those requirements don't apply to other supported UPAD password operations.

The **Reset password** flow in SSPR is one validation and recovery option when SSPR is configured for the user. You can also use another supported password operation, such as an administrator reset in the Microsoft Entra admin center.

## Validate password writeback

Successful user provisioning alone doesn't verify password writeback. Validate the password flow after provisioning:

1. Choose a test user whose AD account was successfully provisioned from Microsoft Entra ID.
2. Complete a supported password operation, such as an administrator reset in the Microsoft Entra admin center. If the reset requires a password change at next sign-in, have the test user complete that change.
3. Have the test user sign in to the password-based application with their AD account and new password. Verify authentication as well as group-based authorization.

If validation fails, confirm that the AD account was provisioned successfully, password writeback is enabled, and the selected password operation succeeded. If you use an SSPR reset, also check the user's SSPR configuration. Then review [Cloud Sync password writeback troubleshooting](../../authentication/tutorial-enable-cloud-sync-sspr-writeback#troubleshooting).

For Kerberos applications that support passwordless authentication, users can continue to use [cloud Kerberos trust](tutorial-users-groups-provisioning-walkthrough#how-cloud-managed-users-sign-in-to-the-application).

## Disable password writeback

- To disable password writeback, follow the [common password writeback cleanup procedure](../../authentication/tutorial-enable-cloud-sync-sspr-writeback#clean-up-resources).