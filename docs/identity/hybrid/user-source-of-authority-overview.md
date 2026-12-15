---
title: Transfer user SOA to Microsoft Entra ID - Microsoft Entra ID | Microsoft Learn
description: Learn how to transfer user Source of Authority (SOA) to Microsoft Entra ID, minimize your AD DS footprint, and govern the full user lifecycle from the cloud.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/hybrid/user-source-of-authority-overview
platformId: d6ba116e-6518-a3b8-7da4-94a6ef3fdc36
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
ms.topic: concept-article
ms.subservice: hybrid-cloud-sync
ms.date: 2026-12-11T00:00:00Z
ms.reviewer: dhanyahk
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1033
document_id: 628fdd4f-760c-c923-d75a-0e5d02ce74f0
document_version_independent_id: 628fdd4f-760c-c923-d75a-0e5d02ce74f0
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/hybrid/user-source-of-authority-overview.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/hybrid/user-source-of-authority-overview
moniker_range_name: ''
source_path: docs/identity/hybrid/user-source-of-authority-overview.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/hybrid/user-source-of-authority-overview.md
---

# Transfer user SOA to Microsoft Entra ID - Microsoft Entra ID

Organizations are increasingly adopting a cloud-first approach to modernize their Identity and Access Management (IAM) solutions. For the road to the cloud initiative, Microsoft has [modeled five states of transformation](/en-us/entra/architecture/road-to-the-cloud-posture#five-states-of-transformation) to align with customer business goals. Transitioning the Source of Authority (SOA) for users from on-premises Active Directory Domain Services (AD DS) to the cloud is a key step in this journey. This process, known as AD DS minimization, reduces the complexity of on-premises infrastructure by managing users directly in the cloud.

This article introduces the concept of user SOA, its benefits, and the scenarios it supports. It also outlines key considerations and prerequisites for IT administrators planning to shift user management to the cloud using Microsoft Entra ID. By using user SOA, organizations can manage the user lifecycle in the cloud with Microsoft Entra ID Governance. For users who still need access to on-premises resources, [provisioning from Microsoft Entra ID to Active Directory](cloud-sync/overview-provision-entra-id-to-active-directory) can maintain the required AD account while Microsoft Entra ID remains the source of authority. For guidance on using user SOA for IT architects, see [Microsoft Entra cloud-first identity guidance](guidance-it-architects-source-of-authority).

## Video: Microsoft Entra User Source of Authority

Check out this video for an introduction to SOA and how it can help you shift to the cloud:

## User SOA scenario

The next sections explain more details about the scenario that User SOA supports.

### Minimizing AD users and governing user lifecycle with Microsoft Entra ID Governance

**Scenario**: You modernized some or all your applications and removed the need to use AD DS users for access. For example, these applications now use user [claims with Security Assertion Markup Language (SAML)](../../identity-platform/saml-claims-customization) or [OpenID Connect](../../identity-platform/v2-protocols-oidc) from Microsoft Entra ID instead of federation systems such as AD FS. However, these apps still rely on the existing synched user to manage access. By implementing User SOA, you can edit the user in the cloud, remove the AD DS user completely, and govern the user through Microsoft Entra ID Governance capabilities.

[![Diagram that shows removing an AD DS user after transferring user SOA and governing the user through Microsoft Entra ID Governance.](media/user-source-of-authority-overview/user-source-of-authority-minimization.png)](media/user-source-of-authority-overview/user-source-of-authority-minimization.png#lightbox)

### Passwordless authentication of SOA transferred users

**Scenario**: You've transferred the SOA for users and want them to access both on-premises and cloud resources. Instead of removing the users from on-premises, use Cloud Kerberos Trust passwordless authentication to maintain their hybrid presence and access to on-premises resources.

Passwordless authentication methods, such as [Windows Hello for Business](/en-us/windows/security/identity-protection/hello-for-business/configure) or [FIDO2 security keys](../authentication/how-to-authentication-passkeys-fido2), let these users access on-premises and cloud resources. For example, users can access [Azure Files](/en-us/azure/storage/files/storage-files-introduction) through [Microsoft Entra Private Access](../../global-secure-access/concept-private-access). Verify multifactor authentication and Conditional Access requirements for the actual resource access path; passwordless sign-in alone doesn't establish enforcement for every on-premises request. **The user account must remain in Active Directory for this scenario to work**.

[![Diagram that shows passwordless authentication for a user whose SOA is managed in Microsoft Entra ID.](media/user-source-of-authority-overview/passwordless-authentication-source-of-authority.png)](media/user-source-of-authority-overview/passwordless-authentication-source-of-authority.png#lightbox)

### Provision users to Active Directory for Kerberos app access and lifecycle governance

**Scenario**: You transferred the SOA for users to Microsoft Entra ID, and those users still need to access on-premises applications that rely on Kerberos authentication while you govern their lifecycle from the cloud.

Configure [provisioning from Microsoft Entra ID to Active Directory](cloud-sync/overview-provision-entra-id-to-active-directory). Microsoft Entra Cloud Sync provisions the cloud-managed user back into AD, so the AD account exists for Kerberos-based single sign-on. That account supports passwordless authentication, such as Windows Hello for Business or Cloud Kerberos Trust. Microsoft Entra ID remains the source of authority, and attribute changes flow to AD automatically. You can govern the user lifecycle through Microsoft Entra ID Governance while Cloud Sync maintains the AD account.

[![Diagram that shows provisioning SOA-converted users to Active Directory for Kerberos application access and lifecycle governance.](media/user-source-of-authority-overview/provision-users-for-kerberos-access-and-governance.png)](media/user-source-of-authority-overview/provision-users-for-kerberos-access-and-governance.png#lightbox)

### Keep access to LDAP applications with password writeback

**Scenario**: You transferred user SOA to Microsoft Entra ID, but users still need to sign in to applications that authenticate against on-premises AD with a password, such as Lightweight Directory Access Protocol (LDAP) bind applications.

Use Microsoft Entra Cloud Sync to provision the users to AD and [configure password writeback with self-service password reset (SSPR)](cloud-sync/how-to-configure-password-writeback). Password changes in Microsoft Entra ID are written back to the provisioned AD account, while Microsoft Entra ID remains the source of authority. Keep the AD account for users who still need access to these applications.

## Prerequisites for transferring user SOA

Before you begin transferring the SOA for users in your organization, your environment must meet the following prerequisites:

- The Cloud HR system has been configured and successfully integrated with Microsoft Entra ID. Changes to users provisioned from the HR system should go directly Microsoft Entra ID. For more information, see: [Shift the configuration of users in provisioning from the HR system](prepare-user-source-of-authority-environment#shift-the-configuration-of-users-in-provisioning-from-the-hr-system).
- No on-premises Exchange workloads. If you're currently using on-premises Exchange server, shift the users and mailboxes to the cloud and then remove on-prem-exchange. For more information, see: [Prepare your Microsoft Exchange setup](prepare-user-source-of-authority-environment#prepare-your-microsoft-exchange-setup).
- Any authentication method works for cloud users. For Kerberos-based applications, use passwordless authentication, such as Windows Hello for Business with Cloud Kerberos Trust. The AD account provisioned by [provisioning to Active Directory](cloud-sync/overview-provision-entra-id-to-active-directory) enables Kerberos single sign-on.
- For Windows Hello for Business access to on-premises Kerberos resources, use [cloud Kerberos trust](/en-us/windows/security/identity-protection/hello-for-business/deploy/hybrid-cloud-kerberos-trust). This path isn't a prerequisite for password-based LDAP applications.
- If users need applications that authenticate against AD with a password, such as LDAP bind applications, [provision the users to AD and configure password writeback](cloud-sync/how-to-configure-password-writeback). Without password writeback, these users need another supported authentication path before you transfer their SOA.
- If users use federated authentication through [Active Directory Federation Services (AD FS)](/en-us/windows-server/identity/ad-fs/ad-fs-overview), transferring SOA isn't supported.
- If your organization uses a third-party federation identity provider, you must manage the Active Directory account manually and maintain the password by using the third-party sync tool.