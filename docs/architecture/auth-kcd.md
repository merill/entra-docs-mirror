---
title: Kerberos constrained delegation with Microsoft Entra ID - Microsoft Entra | Microsoft Learn
description: Architectural guidance on achieving Kerberos constrained delegation with Microsoft Entra ID.
canonicalUrl: https://learn.microsoft.com/en-us/entra/architecture/auth-kcd
platformId: 9d954724-5105-0976-d1bd-71e2dc3327fe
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
ms.date: 2023-03-01T00:00:00Z
ms.subservice: architecture
document_id: 0ec4819b-b916-7589-3593-fc6e42984c1c
document_version_independent_id: 33f8235a-9178-9f7f-0eb4-9912577cf008
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/architecture/auth-kcd.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: architecture/auth-kcd
moniker_range_name: ''
source_path: docs/architecture/auth-kcd.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/architecture/auth-kcd.md
---

# Kerberos constrained delegation with Microsoft Entra ID - Microsoft Entra

Based on service principal Names, Kerberos Constrained Delegation (KCD) provides constrained delegation between resources. It requires domain administrators to create the delegations and is limited to a single domain. You can use resource-based KCD to provide Kerberos authentication for a web application that has users in multiple domains within an Active Directory forest.

Microsoft Entra application proxy can provide single sign-on (SSO) and remote access to KCD-based applications that require a Kerberos ticket for access and Kerberos Constrained Delegation (KCD).

To enable SSO to your on-premises KCD applications that use integrated Windows authentication (IWA), give private network connectors permission to impersonate users in Active Directory. The private network connector uses this permission to send and receive tokens on the users' behalf.

## When to use KCD

Use KCD when there's a need to provide remote access, protect with pre-authentication, and provide SSO to on-premises IWA applications.

![Diagram of architecture](media/authentication-patterns/kcd-auth.png)

## Components of system

- **User:** Accesses legacy application that Application Proxy serves.
- **Web browser:** The component that the user interacts with to access the external URL of the application.
- **Microsoft Entra ID:** Authenticates the user.
- **Application Proxy service:** Acts as reverse proxy to send requests from the user to the on-premises application. It sits in Microsoft Entra ID. Application Proxy can enforce Conditional Access policies.
- **Private network connector:** Installed on Windows on-premises servers to provide connectivity to the application. Returns the response to Microsoft Entra ID. Performs KCD negotiation with Active Directory, impersonating the user to get a Kerberos token to the application.
- **Active Directory:** Sends the Kerberos token for the application to the private network connector.
- **Legacy applications:** Applications that receive user requests from Application Proxy. The legacy applications return the response to the private network connector.

## Implement Windows authentication (KCD) with Microsoft Entra ID

Explore the following resources to learn more about implementing Windows authentication (KCD) with Microsoft Entra ID.

- [Kerberos-based single sign-on (SSO) in Microsoft Entra ID with Application Proxy](../identity/app-proxy/how-to-configure-sso-with-kcd) describes prerequisites and configuration steps.
- The [Tutorial - Add an on-premises app - Application Proxy in Microsoft Entra ID](../identity/app-proxy/application-proxy-add-on-premises-application) helps you to prepare your environment for use with Application Proxy.