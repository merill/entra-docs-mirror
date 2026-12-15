---
title: Change the Microsoft Entra Connector account password - Microsoft Entra ID | Microsoft Learn
description: This topic documents how to restore the Microsoft Entra Connector account.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-azureadaccount
platformId: ed196a4d-0bba-98b9-ed8a-9b877c290804
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: ArvindHarinder1
ms.author: arvinh
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/22920db1-ad25-ec11-b6e6-000d3a4f0789
ms.service: entra-id
manager: arvinh
ms.assetid: 6077043a-27f1-4304-a44b-81dc46620f24
ms.tgt_pltfrm: na
ms.topic: how-to
ms.date: 2025-04-09T00:00:00Z
ms.subservice: hybrid-connect
ms.custom: has-adal-ref, sfi-ga-nochange
document_id: 101c9adb-b728-e73d-369d-fc69bf9c2672
document_version_independent_id: d3380cfe-d76e-5147-9c49-0ea0c3c6bfc5
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/hybrid/connect/how-to-connect-azureadaccount.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/hybrid/connect/how-to-connect-azureadaccount
moniker_range_name: ''
source_path: docs/identity/hybrid/connect/how-to-connect-azureadaccount.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/hybrid/connect/how-to-connect-azureadaccount.md
---

# Change the Microsoft Entra Connector account password - Microsoft Entra ID

The Microsoft Entra Connector account is supposed to be service free. If you need to reset its credentials, then this topic is for you.

## Reset the credentials

If the Microsoft Entra Connector account cannot contact Microsoft Entra ID due to authentication problems, the password can be reset.

1. Sign in to the Microsoft Entra Connect Sync server and open PowerShell.
2. To provide the Microsoft Entra Global Administrator credentials, run `$credential = Get-Credential`.
3. Run the cmdlet `Add-ADSyncAADServiceAccount -AADCredential $credential`.

    If the cmdlet is successful, the PowerShell command prompt appears.

The cmdlet resets the password for the service account and updates it both in Microsoft Entra ID and the sync engine.

## Known issues these steps can solve

This section is a list of errors reported by customers that were fixed by a credentials reset on the Microsoft Entra Connector account.

Event 6900 The server encountered an unexpected error while processing a password change notification: AADSTS70002: Error validating credentials. AADSTS50054: Old password is used for authentication.

Event 659 Error while retrieving password policy sync configuration. Microsoft.IdentityModel.Clients.ActiveDirectory.AdalServiceException: AADSTS70002: Error validating credentials. AADSTS50054: Old password is used for authentication.