---
title: Reset a user's password - Microsoft Entra | Microsoft Learn
description: Instructions about how to reset a user's password using Microsoft Entra ID.
canonicalUrl: https://learn.microsoft.com/en-us/entra/fundamentals/users-reset-password-azure-portal
platformId: 93412fb2-ad59-83f9-f4cb-b5b75a4f7327
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: Priyankatyagi1705
ms.author: ptyagi
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
ms.service: entra
ms.subservice: fundamentals
manager: ptyagi
ms.topic: how-to
ms.date: 2026-12-08T00:00:00Z
ms.reviewer: jeffsta
ms.custom: ge-structured-content-pilot, sfi-image-nochange
ai-usage: ai-assisted
document_id: d85a9cdc-b09a-979c-8711-c04222f57d08
document_version_independent_id: fe414258-573c-ac73-8f58-8d9429329337
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/fundamentals/users-reset-password-azure-portal.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: fundamentals/users-reset-password-azure-portal
moniker_range_name: ''
source_path: docs/fundamentals/users-reset-password-azure-portal.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/fundamentals/users-reset-password-azure-portal.md
---

# Reset a user's password - Microsoft Entra

## Overview

Administrators can reset a user's password if the user forgets the password, if the user gets locked out, or if the user never received a password.

Note

If you're not an administrator and you need instructions on how to reset your own work or school password, see [Reset your work or school password](https://support.microsoft.com/account-billing/reset-your-work-or-school-password-using-security-info-23dde81f-08bb-4776-ba72-e6b72b9dda9e).

Unless your tenant is the home directory for a user, you can't reset their password. This means that if your user is signing in to your organization using an account from another organization, a Microsoft account, or a Google account, you also can't reset their password.

If your user has a source of authority as Windows Server Active Directory, you can only reset the password if you turned on password writeback and the user domain is managed. Changing the user password for federated domains isn't supported. In this case, change the user password in the on-premises Active Directory.

If your user has a source of authority as External Microsoft Entra ID, you can't reset the password. Only the user, or an administrator in that tenant, can reset the password.

## Prerequisites

You must have at least the [Password Administrator](../identity/role-based-access-control/permissions-reference#password-administrator) role to reset a user's password. Other roles can reset passwords for a limited set of users. For more information, see [Who can reset passwords](../identity/role-based-access-control/privileged-roles-permissions#who-can-reset-passwords).

## To reset a password

Follow these steps:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Password Administrator](../identity/role-based-access-control/permissions-reference#password-administrator).
2. Browse to **Entra ID** &gt; **Users**.
3. Select the user that needs the reset, then select **Reset password**.

    The **Alain Charon - Profile** page appears with the **Reset password** option.

    [![Screenshot of the User's profile page, with Reset password option highlighted.](media/users-reset-password-azure-portal/user-profile-reset-password-link.png)](media/users-reset-password-azure-portal/user-profile-reset-password-link.png#lightbox)
4. In the **Reset password** page, select **Reset password**.

    Note

    When you're using Microsoft Entra ID, Microsoft Entra ID autogenerates a temporary password for the user. When using Active Directory on-premises, you create the password for the user.
5. Copy the password and give it to the user. The user must change the password during the next sign-in process.
6. If you also need to revoke the user's existing sessions, go to the user's **Overview** page and select **Revoke sessions**. A password reset alone doesn't revoke all refresh tokens, including those issued to confidential clients.

    Revoking sessions affects all of the user's refresh tokens, including tokens issued through non-password authentication. For more information and other steps to protect a compromised account, see [Revoke user access](../identity/users/users-revoke-access).

Note

The temporary password never expires. The next time the user signs in, the password still works, regardless of how much time has passed since the temporary password was generated.

Important

If an administrator can't reset the user's password, and the Application Event Logs on the Microsoft Entra Connect server has error code hr=80231367, review the user's attributes in Active Directory. If the attribute **AdminCount** is set to 1, this prevents an administrator from resetting the user's password. The attribute **AdminCount** must be set to 0, for administrators to reset the user's password.