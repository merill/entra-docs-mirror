---
title: Enable Microsoft Entra Connect cloud sync password writeback - Microsoft Entra ID | Microsoft Learn
description: Learn how to enable Microsoft Entra Cloud Sync password writeback for AD-managed users and cloud-managed users provisioned to on-premises Active Directory.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-cloud-sync-sspr-writeback
platformId: 9a4e85a5-5f68-5a9e-2f0f-ca3e0ff5b042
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
ms.topic: tutorial
ms.date: 2026-12-11T00:00:00Z
ms.reviewer: tilarso
ms.custom: msecd-doc-authoring-1033
ai-usage: ai-assisted
document_id: 2ca26ebb-5558-75b9-7394-862bbd22b120
document_version_independent_id: e84b2a95-67ad-7e54-d4c7-977e01a0d3ea
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/authentication/tutorial-enable-cloud-sync-sspr-writeback.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/authentication/tutorial-enable-cloud-sync-sspr-writeback
moniker_range_name: ''
source_path: docs/identity/authentication/tutorial-enable-cloud-sync-sspr-writeback.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/authentication/tutorial-enable-cloud-sync-sspr-writeback.md
---

# Enable Microsoft Entra Connect cloud sync password writeback - Microsoft Entra ID

Note

Self-service password reset writeback with Cloud Sync isn't supported in Microsoft Azure operated by 21Vianet. Instead, admins can deploy SSPR writeback with [Microsoft Entra Connect sync](tutorial-enable-sspr-writeback).

Use this tutorial to enable password writeback with self-service password reset (SSPR) for users managed in on-premises Active Directory Domain Services (AD DS) and synchronized to Microsoft Entra ID. If you manage your users in Microsoft Entra ID and provision them to AD, start with the configuration guide in Choose your user provisioning flow.

Cloud Sync uses the Microsoft Entra provisioning agent and can run side-by-side with [Microsoft Entra Connect Sync](tutorial-enable-sspr-writeback) in different domains. For example, you can configure password writeback for disconnected domains after a company split or merge.

## Choose your user provisioning flow

The direction of user provisioning tells you where users are managed. In both flows, password writeback goes from Microsoft Entra ID to AD.

### AD-managed users synchronized to Microsoft Entra ID

For users managed in AD and synchronized to Microsoft Entra ID, writeback supports both password resets and password changes, as listed in the password operation support matrix. To set up writeback for these users, follow the deployment steps in this tutorial.

### Password writeback for cloud-managed users provisioned to AD

In user provisioning to Active Directory (UPAD), Microsoft Entra ID manages users, and Cloud Sync provisions their accounts to AD. Self-service password reset (SSPR) handles password writeback for supported resets and changes, separately from user provisioning. Forced password changes are supported after a reset, as specified in the matrix. Start with [Configure password writeback for Microsoft Entra ID users provisioned to AD](../hybrid/cloud-sync/how-to-configure-password-writeback) for the requirements, setup, and validation for this flow.

## Prerequisites

Before you enable password writeback, check the requirements for your user provisioning flow:

- A Microsoft Entra tenant with at least a Microsoft Entra ID P1 or trial license enabled. If needed, [create one for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- A [Hybrid Identity Administrator](../role-based-access-control/permissions-reference#hybrid-identity-administrator) account.
- **AD to Microsoft Entra ID:** SSPR enabled in Microsoft Entra ID. If needed, [enable SSPR](tutorial-enable-sspr#enable-self-service-password-reset).
- **AD to Microsoft Entra ID:** An on-premises AD DS environment configured with [Microsoft Entra Cloud Sync version 1.1.977.0 or later](../app-provisioning/provisioning-agent-release-version-history). Learn how to [identify the agent's current version](../hybrid/cloud-sync/how-to-automatic-upgrade).
- **Microsoft Entra ID to AD:** Provisioning agent build version [1.1.2334.0](../hybrid/cloud-sync/reference-version-history#1123340) or later and the [UPAD infrastructure and licensing prerequisites](../hybrid/cloud-sync/how-to-prerequisites-provision-entra-to-active-directory).

For UPAD, enabling SSPR and registering users for SSPR aren't prerequisites for password writeback. The requirements for the selected password operation still apply.

## Deployment steps

To deploy password writeback, complete these tasks:

1. Configure Microsoft Entra Cloud Sync service account permissions.
2. Enable Cloud Sync password writeback and SSPR integration.

### Configure Microsoft Entra Cloud Sync service account permissions

Permissions for cloud sync are configured by default. If permissions need to be reset, see Troubleshooting for more details about the specific permissions required for password writeback and how to set them by using PowerShell.

### Enable password writeback in SSPR

For AD-managed users synchronized to Microsoft Entra ID, enable SSPR before configuring Cloud Sync password writeback. You can configure Cloud Sync writeback in the Microsoft Entra admin center or through PowerShell. For cloud-managed users provisioned to AD, SSPR enablement isn't required, but you must select **Write back passwords with Microsoft Entra Connect cloud sync** in **On-premises integration**, even if you configured the agent through PowerShell.

#### Enable password writeback in the Microsoft Entra admin center

Configure SSPR integration so supported password operations can write back to AD DS. The password operation support matrix shows which resets and changes write back for each flow. Successful user provisioning alone doesn't verify password writeback.

To verify and enable password writeback in SSPR, complete the following steps:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Hybrid Identity Administrator](../role-based-access-control/permissions-reference#hybrid-identity-administrator).
2. Browse to **Entra ID** &gt; **Password reset**, then choose **On-premises integration**.
3. Check the option for **Enable password write back for synced users**.
4. Check the option for **Write back passwords with Microsoft Entra Connect cloud sync**. This checkbox is required for UPAD. If the option isn't available, verify that the provisioning agent is installed and detected before you continue.
5. Check the option for **Allow users to unlock accounts without resetting their password** to *Yes*.
6. When ready, select **Save**.

#### PowerShell

With PowerShell you can enable Microsoft Entra Connect cloud sync by using the Set-AADCloudSyncPasswordWritebackConfiguration cmdlet on the servers with the provisioning agents.

```powershell
Import-Module 'C:\\Program Files\\Microsoft Azure AD Connect Provisioning Agent\\Microsoft.CloudSync.Powershell.dll' 
Set-AADCloudSyncPasswordWritebackConfiguration -Enable $true -Credential $(Get-Credential)
```

## Password operation support matrix

Supported password resets and changes write back to AD for both provisioning flows, with the differences shown in the matrix. For UPAD, an end user's forced password change is supported after an administrator reset. An administrator's forced change of their own password is supported after a reset. This doesn't establish support for a forced change solely because it is the first sign-in or the password has expired.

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

For UPAD, use the [password writeback and application sign-in validation](../hybrid/cloud-sync/how-to-configure-password-writeback#validate-password-writeback) to verify the provisioned account's password.

## Troubleshooting

- The Microsoft Entra Connect cloud sync group Managed Service Account should have the following permissions set to writeback the passwords by default:

    - Reset password
    - Write permissions on lockoutTime
    - Write permissions on pwdLastSet
    - Extended rights for "Unexpire Password" on the root object of each domain in that forest, if not already set.

    If these permissions aren't set, you can set the PasswordWriteBack permission on the service account by using the Set-AADCloudSyncPermissions cmdlet and on-premises enterprise administrator credentials. Use elevated credentials only for this permission-repair task, following your organization's temporary-access process. Don't use an Enterprise Administrator account as the ongoing provisioning service account.

    ```powershell
    Import-Module ‘C:\\Program Files\\Microsoft Azure AD Connect Provisioning Agent\\Microsoft.CloudSync.Powershell.dll’ 
    Set-AADCloudSyncPermissions -PermissionType PasswordWriteBack -EACredential $(Get-Credential)
    ```

    After you updated the permissions, it can take up to an hour or more for these permissions to replicate to all the objects in your directory.
- If passwords for some user accounts aren't written back to the on-premises directory, make sure that inheritance isn't disabled for the account in the on-premises AD DS environment. Write permissions for passwords must be applied to descendant objects for the feature to work correctly.
- Password policies in the on-premises AD DS environment can prevent password resets from being correctly processed. If you're testing this feature and want to reset password for users more than once per day, the group policy for Minimum password age must be set to 0. This setting can be found under Computer Configuration &gt; Policies &gt; Windows Settings &gt; Security Settings &gt; Account Policies &gt; Password Policy within gpmc.msc.
- If you update the group policy, wait for the updated policy to replicate, or use the gpupdate /force command.
- When a password operation fails, check whether the applicable on-premises password policy permits the operation. Don't assume that all password changes and administrator resets have the same policy behavior.

Warning

Test minimum password age changes in an isolated environment. Don't set the production minimum password age to zero solely to repeat a test. Keep production password policies aligned with your organization's security requirements.

For more information about how to validate or set up the appropriate permissions, see [Configure account permissions for Microsoft Entra Connect](tutorial-enable-sspr-writeback#configure-account-permissions-for-azure-ad-connect).

## Clean up resources

If you no longer want to use the SSPR writeback functionality you configured as part of this tutorial, complete the following steps:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Hybrid Identity Administrator](../role-based-access-control/permissions-reference#hybrid-identity-administrator).
2. Browse to **Entra ID** &gt; **Password reset**, then choose **On-premises integration**.
3. Uncheck the option for **Enable password write back for synced users**.
4. Uncheck the option for **Write back passwords with Microsoft Entra Connect cloud sync**.
5. Uncheck the option for **Allow users to unlock accounts without resetting their password**.
6. When ready, select **Save**.

If you no longer want to use the Microsoft Entra Connect cloud sync for SSPR writeback functionality but want to continue using Microsoft Entra Connect Sync agent for writebacks complete the following steps:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Hybrid Identity Administrator](../role-based-access-control/permissions-reference#hybrid-identity-administrator).
2. Browse to **Entra ID** &gt; **Password reset**, then choose **On-premises integration**.
3. Uncheck the option for **Write back passwords with Microsoft Entra Connect cloud sync**.
4. When ready, select **Save**.

You can also use PowerShell to disable Microsoft Entra Connect cloud sync for SSPR writeback functionality. On your Microsoft Entra Connect cloud sync server, run `Set-AADCloudSyncPasswordWritebackConfiguration` using Hybrid Identity Administrator credentials.

```powershell
Import-Module ‘C:\\Program Files\\Microsoft Azure AD Connect Provisioning Agent\\Microsoft.CloudSync.Powershell.dll’ 
Set-AADCloudSyncPasswordWritebackConfiguration -Enable $false -Credential $(Get-Credential)
```