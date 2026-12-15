---
title: SAML authentication with Microsoft Entra ID - Microsoft Entra | Microsoft Learn
description: Architectural guidance on achieving SAML authentication with Microsoft Entra ID
canonicalUrl: https://learn.microsoft.com/en-us/entra/architecture/auth-saml
platformId: e086f90f-2eb6-b0a0-d0bb-0e8edd44430c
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
ms.date: 2024-02-26T00:00:00Z
ms.subservice: architecture
document_id: ad11b236-1f86-c5e1-36ab-ede236b3d44a
document_version_independent_id: 832cabb7-8585-5d6f-e358-dda7b09cd6d2
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/architecture/auth-saml.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: architecture/auth-saml
moniker_range_name: ''
source_path: docs/architecture/auth-saml.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/architecture/auth-saml.md
---

# SAML authentication with Microsoft Entra ID - Microsoft Entra

Security Assertion Markup Language (SAML) is an open standard for exchanging authentication and authorization data between an identity provider (IdP) and a service provider. SAML is an XML-based markup language for security assertions, which are statements that service providers use to make access-control decisions.

The SAML specification defines three roles:

- The principal, generally a user
- The identity provider (IdP)
- The service provider (SP)

## Use when

There's a need to provide a single sign-on (SSO) experience for an enterprise SAML application.

While one of most important use cases that SAML addresses is SSO, especially by extending SSO across security domains, there are other use cases (called profiles) as well.

![architectural diagram for SAML](media/authentication-patterns/saml-auth.png)

## Components of system

- **User:** Requests a service from the application.
- **Web browser:** The component that the user interacts with.
- **Web app:** Enterprise application that supports SAML and uses Microsoft Entra ID as IdP.
- **Token:** A SAML assertion (also known as SAML tokens) that carries sets of claims made by the IdP about the principal (user). It contains authentication information, attributes, and authorization decision statements.
- **Microsoft Entra ID:** Enterprise cloud IdP that provides SSO and multifactor authentication for SAML apps. It synchronizes, maintains, and manages identity information for users while providing authentication services to relying applications.

## Implement SAML authentication with Microsoft Entra ID

- [Tutorials for integrating software as a service (SaaS) applications using Microsoft Entra ID](../identity/saas-apps/tutorial-list)
- [Configuring SAML-based single sign-on for non-gallery applications](../identity/enterprise-apps/add-application-portal)
- [How Microsoft Entra ID uses the SAML protocol](../identity-platform/saml-protocol-reference)