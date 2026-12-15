---
title: What's new in Microsoft Entra Agent ID | Microsoft Learn
description: Learn about new features and updates in Microsoft Entra Agent ID at general availability, including non-Microsoft integrations, migration guides, and enterprise governance.
canonicalUrl: https://learn.microsoft.com/en-us/entra/agent-id/whats-new-agent-id
platformId: 8b6af3ef-35a6-0bbb-5a57-176059ca2f58
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: rogulati
ms.author: rogulati
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
ms.service: entra-id
ms.subservice: agent-id
manager: rogulati
ms.topic: whats-new
ms.date: 2026-12-06T00:00:00Z
ai-usage: ai-assisted
document_id: d98524e2-fd85-c6d8-25e0-46d1fd7599e7
document_version_independent_id: d98524e2-fd85-c6d8-25e0-46d1fd7599e7
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/agent-id/whats-new-agent-id.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: agent-id/whats-new-agent-id
moniker_range_name: ''
source_path: docs/agent-id/whats-new-agent-id.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/agent-id/whats-new-agent-id.md
---

# What's new in Microsoft Entra Agent ID

Microsoft Entra Agent ID is now generally available. This release brings first-class identity and access management to AI agents, enabling organizations to authenticate, authorize, govern, and protect agent identities at enterprise scale. Microsoft Entra Agent ID extends Zero Trust principles to AI workloads with purpose-built identity constructs, specialized OAuth flows, and comprehensive security controls.

This article summarizes the key capabilities and documentation currently available.

## Dynamic agent risk (preview)

Dynamic agent risk combines correlated signals from Microsoft Entra ID Protection, Microsoft Defender, and Microsoft Purview with an agent's exposure and blast radius to assess overall risk. The updated [Risky agents](../id-protection/concept-risky-agents) article explains assessment coverage by agent type, licensing and roles, investigation and remediation, risk-based Conditional Access, and Microsoft Graph and export options.

## Local agent authentication (preview)

Microsoft Entra Agent ID now supports local agents as OAuth public clients. An agent running on an endpoint device can sign in a Microsoft Entra user and request delegated access to protected services by using the authorization code flow with PKCE, without storing or presenting a client credential.

- [Authenticate a local agent with Microsoft Entra ID](authenticate-local-agent) - Register a public-client Agent ID, configure MSAL, or use a CIMD URL as the client ID.

## Agent identity blueprint instance modes (preview)

Agent identity blueprints can be configured for one Agent ID or multiple Agent IDs per tenant. A single-instance blueprint uses the same OAuth client ID for the blueprint and its one Agent ID in every tenant. A multi-instance blueprint can create a fleet of Agent IDs with distinct client IDs.

- [Agent identity blueprint instance modes](agent-blueprint#instance-modes-preview) - Compare the two topologies and configure the immutable `isSingleInstance` setting.

## Client ID Metadata Document support (preview)

Microsoft Entra ID now supports Client ID Metadata Documents (CIMD). CIMD lets an OAuth client use a public HTTPS metadata URL as its client ID. This model enables MCP clients to connect to Entra-protected MCP servers without requiring every client to be registered with Microsoft Entra ID in advance.

- [Client ID Metadata Documents in Microsoft Entra ID](client-id-metadata-documents) - Learn how CIMD works, when to use it, and which limitations apply.
- [Configure a client to use a Client ID Metadata Document](configure-client-id-metadata-document) - Publish client metadata and request delegated access tokens.
- [Manage CIMD clients in Microsoft Entra ID](manage-client-id-metadata-document-clients) - Add, approve, monitor, disable, and remove CIMD-backed agent identities.

## Manage AI agents at scale

Microsoft Entra Agent ID introduces new identity constructs and authentication protocols designed specifically for AI agents. Notable updates include:

- [Key concepts](key-concepts) - New concepts added to further define core agent identity concepts and their relationships.
- [Administrative relationships](agent-owners-sponsors-managers) - Deeper definitions and clarified differences between owners, sponsors, and managers of agent identities, blueprints, and agents' user accounts.
- [Design patterns](concept-agent-id-design-patterns) (New) - Common architectural patterns for agent identity deployments.
- [Best practices](best-practices-agent-id) (New) - Recommended approaches for agent identity management.
- [Plan your agent identity architecture](how-to-plan-agent-identity-architecture) (New) - Guidance for planning agent identity deployment at scale.
- [Create an agent identity blueprint](create-blueprint) and [Create an agent identity](create-delete-agent-identities) (Preview) - Use the new "wizard" to create agent identity blueprints and agent identities in the Microsoft Entra admin center.
- [AI-guided setup](agent-id-ai-guided-setup) (New) - Automate onboarding with an AI coding agent that walks you through blueprint creation, credential configuration, and agent identity provisioning.
- [Agent identity deletion](concept-agent-identity-deletion) (New) - Learn about the automated cascade cleanup process and soft-delete functionality for agent identities.
- [Authentication with the Auth SDK (sidecar)](authentication-with-auth-sdk-sidecar) (New) - Overview of the sidecar pattern for agent authentication.
- [Configure Microsoft Entra ID Auth SDK (sidecar) for agent identities](microsoft-entra-sdk-for-agent-identities) - SDK configuration for token acquisition.
- [Run the sidecar for local development](sidecar-local-development) (New) - Local development setup for the Auth SDK.
- [Validate agent tokens in a downstream API](how-to-validate-agent-tokens-downstream-api) (New) - Token validation guidance for APIs that receive agent tokens.
- [Secure an Amazon Bedrock agent](integrate-aws-bedrock-agent) (New) - Step-by-step guide for securing Bedrock agents with Agent ID.
- [Secure an n8n agent](integrate-n8n-agent) (New) - Deploy n8n on Azure with Agent ID integration.
- [Migrate custom app registrations](migrate-custom-app-registrations-to-agent-id) (New) - Move agents using standard app registrations to Agent ID.
- [Migrate Copilot Studio agents](migrate-copilot-studio-agents-to-agent-id) (New) - Move Microsoft Copilot Studio agents to Agent ID.

To simplify agent management across the enterprise, agent registry experiences are converging under [Microsoft Agent 365](/en-us/microsoft-365/admin/manage/agent-registry). This change gives customers one place to discover and manage all agents, while Microsoft Entra continues to provide the identity foundation through Agent ID. For more information, see [Agent Registry convergence with Microsoft Agent 365](agent-registry-convergence).

## Govern agent identities and lifecycle

Microsoft Entra ID Governance extends lifecycle and access management capabilities to agent identities:

- [Governing agent identities overview](../id-governance/agent-id-governance-overview) - Overview of how Microsoft Entra governs agent identity lifecycle and access.
- [Access packages for agent identities](agent-access-packages) - Govern agent access through policy-based access packages and permission assignment for both on-behalf-of (OBO) and autonomous (non-OBO) scenarios.
- [Sponsor lifecycle workflows](../id-governance/agent-sponsor-tasks) (New) - Automate sponsor maintenance and reassignment for agent blueprints and agent identities.
- [Manage your agent identities](manage-agent-identities-end-user) (New) - View and control agent identities you own or sponsor.
- [Agent identity sponsor templates](../id-governance/lifecycle-workflow-templates) (New) - Two new lifecycle workflow templates for notifying managers and cosponsors, and automatically transfer sponsorship when an agent identity sponsor changes roles or leaves the organization, to prevent orphaned agents.

## Protect agent access to resources

Conditional Access and ID Protection features extend Microsoft Entra Agent ID to help secure agent identities and their access to resources:

- [Conditional Access for agents](/en-us/entra/identity/conditional-access/agent-id) (Updated)- Improved guidance and detailed scenarios for Conditional Access policies, plus new templates for agent-specific policies.
- [Block access for high-risk agent identities](/en-us/entra/identity/conditional-access/policy-agent-block-high-risk) (New) - Conditional Access template to block sign-ins from risky agent identities.
- [Autonomous agent access policy](../identity/conditional-access/policy-autonomous-agents) (New) - Conditional Access template for autonomous agents without user context.
- [On behalf of agent access policy](/en-us/entra/identity/conditional-access/policy-on-behalf-of-agents) (New) - Conditional Access template for agents acting on behalf of users.