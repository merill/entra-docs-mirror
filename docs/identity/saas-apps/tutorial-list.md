---
title: SaaS App configuration guides for Microsoft Entra ID - Microsoft Entra ID | Microsoft Learn
description: Configure Microsoft Entra single sign-on integration with a variety of third-party software as a service application.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity/saas-apps/tutorial-list
platformId: e505756e-4e3a-6795-9d99-dca4c561de0a
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: ArvindHarinder1
ms.author: arvinh
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/22920db1-ad25-ec11-b6e6-000d3a4f0789
ms.reviewer: celested
ms.service: entra-id
ms.subservice: saas-apps
manager: arvinh
ms.topic: landing-page
ms.date: 2025-05-20T00:00:00Z
document_id: 20d4589b-e1a8-b9d0-76e6-4d3619100353
document_version_independent_id: b929de0a-4f82-8799-aadc-f7075e443310
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity/saas-apps/tutorial-list.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/saas-apps/tutorial-list
moniker_range_name: ''
source_path: docs/identity/saas-apps/tutorial-list.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity/saas-apps/tutorial-list.md
---

# SaaS App configuration guides for Microsoft Entra ID - Microsoft Entra ID

To help integrate your cloud-enabled [software as a service (SaaS)](https://azure.microsoft.com/overview/what-is-saas/) and on-premises applications with Microsoft Entra ID, we have developed a collection of articles that walk you through configuration.

For a list of all SaaS apps that have been preintegrated into Microsoft Entra ID, see the [Microsoft Entra Marketplace](https://marketplace.microsoft.com/marketplace/apps?product=entra-id-apps). For a list of applications that can be integrated with Microsoft Entra ID Governance, see [Microsoft Entra ID Governance integrations](../../id-governance/apps).

Microsoft Entra can be integrated with many other applications, using standards such as OpenID Connect, SAML, SCIM, SQL, and LDAP. If you're using an application that isn't listed, and it's a SaaS, then use the [application network portal](../enterprise-apps/v2-howto-app-gallery-listing) to request a [SCIM](../app-provisioning/use-scim-to-provision-users-and-groups) enabled application to be added to the gallery for automatic provisioning or a SAML / OIDC enabled application to be added to the gallery for SSO. For integration with other applications, see [integrating applications with Microsoft Entra ID](../../id-governance/identity-governance-applications-integrate).

## Quick links

Some of the popular integrations include the applications in the following table.

| Logo | Application article for single sign-on | Application article for user provisioning |
| --- | --- | --- |
| ![logo-Atlassian Cloud](media/tutorial-list/entra-saas-atlassian-cloud-tutorial.png) | [Atlassian Cloud](atlassian-cloud-tutorial) | [Atlassian Cloud - User Provisioning](atlassian-cloud-provisioning-tutorial) |
| ![logo-ServiceNow](media/tutorial-list/entra-saas-servicenow-tutorial.png) | [ServiceNow](servicenow-tutorial) | [ServiceNow - User Provisioning](servicenow-provisioning-tutorial) |
| ![logo-Slack](media/tutorial-list/entra-saas-slack-tutorial.png) | [Slack](slack-tutorial) | [Slack - User Provisioning](slack-provisioning-tutorial) |
| ![logo-SuccessFactors](media/tutorial-list/entra-saas-successfactors-tutorial.png) | [SuccessFactors](successfactors-tutorial) | [SuccessFactors - User Provisioning](sap-successfactors-inbound-provisioning-tutorial) |
| ![logo-Workday](media/tutorial-list/entra-saas-workday-tutorial.png) | [Workday](workday-tutorial) | [Workday - inbound provisioning](workday-inbound-tutorial) |

To find more articles for SaaS apps, use the table of contents on the left. The list is divided into single sign on and provisioning articles.

## Cloud provider integrations

Some of the popular integrations with infrastructure providers include those in the following table.

| Logo | Application article for single sign-on | Application article for user provisioning |
| --- | --- | --- |
| ![logo-Amazon Web Services (AWS) Console](media/tutorial-list/entra-saas-amazon-web-service-tutorial.png) | [Amazon Web Services (AWS) Console](amazon-web-service-tutorial) | [Amazon Web Services (AWS) Console - Role Provisioning](amazon-web-service-tutorial#configure-azure-ad-sso) |
| ![logo-Alibaba Cloud Service (Role based SSO)](media/tutorial-list/entra-saas-alibaba-tutorial.png) | [Alibaba Cloud Service (Role based SSO)](alibaba-cloud-service-role-based-sso-tutorial) |  |
| ![logo-Google Cloud Platform](media/tutorial-list/entra-saas-google-apps-tutorial.png) | [Google Cloud Platform](google-apps-tutorial) | [Google Cloud Platform - User Provisioning](g-suite-provisioning-tutorial) |
| ![logo-Salesforce](media/tutorial-list/entra-saas-salesforce-tutorial.png) | [Salesforce](salesforce-tutorial) | [Salesforce - User Provisioning](salesforce-provisioning-tutorial) |
| ![logo-SAP Cloud Identity Services](media/tutorial-list/entra-saas-sapboc-tutorial.png) | [SAP Cloud Identity Services](sap-hana-cloud-platform-identity-authentication-tutorial) | [SAP Cloud Identity Services - Provisioning](sap-cloud-platform-identity-authentication-provisioning-tutorial) |