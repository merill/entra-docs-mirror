---
title: Configure ID Protection-based approvals for access package requests in Entitlement Management (Preview) - Microsoft Entra ID Governance | Microsoft Learn
description: This article describes how to configure ID Protection-based approvals for access package requests.
canonicalUrl: https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-configure-id-protection-approvals
platformId: df69d791-da41-a09d-69ee-df46563103e7
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: AlexFilipin
ms.author: alfilipi
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
ms.service: entra-id-governance
manager: alfilipi
ms.subservice: entitlement-management
ms.topic: how-to
ms.date: 2026-12-01T00:00:00Z
ms.custom: msecd-doc-authoring-1026
ai-usage: ai-assisted
document_id: fab8d4da-fff9-3794-e348-09b3508c6a07
document_version_independent_id: fab8d4da-fff9-3794-e348-09b3508c6a07
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/id-governance/entitlement-management-configure-id-protection-approvals.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: id-governance/entitlement-management-configure-id-protection-approvals
moniker_range_name: ''
source_path: docs/id-governance/entitlement-management-configure-id-protection-approvals.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/id-governance/entitlement-management-configure-id-protection-approvals.md
---

# Configure ID Protection-based approvals for access package requests in Entitlement Management (Preview) - Microsoft Entra ID Governance

Making sure risky users don’t gain access to sensitive resources is an important part of securing your environment. You can further secure the entitlement management request process by integrating [Microsoft Entra ID Protection (IDP)](../id-protection/overview-identity-protection) signals into the access package approval workflow in Microsoft Entra ID Governance entitlement management. With ID protection, entitlement management automatically adds a new first approval stage when a user flagged as risky requests access to an access package. This feature ensures that users identified as potentially compromised or at risk are reviewed by authorized security or compliance approvers before access requests are routed for standard approval routing. This article describes how to further secure your entitlement request process with ID Protection.

## License requirements

This feature requires one of the following license combinations:

- Microsoft Entra Suite or Microsoft 365 E7, with the prerequisites for the selected offering.
- Both Microsoft Entra ID P2 (required for Microsoft Entra ID Protection user risk signals) and Microsoft Entra ID Governance.

Note

If a tenant enables this setting and later no longer has Microsoft Entra ID P2, user risk can't be evaluated and the risk-based approval stage won't be added to requests. Requests then follow the standard access package approval policy.

## Prerequisites

- [Microsoft Entra ID Protection deployed](../id-protection/how-to-deploy-identity-protection) and user risk detection active.
- At least one user assigned the [Security Administrator](../identity/role-based-access-control/permissions-reference#security-administrator) role to review requests from risky users.

## How risk-based approvals work

Note

If the customer has enabled both the IDP and IRM options, the access package request will first route to the IDP approver, then to the IRM approver, and finally to the access package policy approvers.

When a user requests access to an access package through the **My Access** portal:

1. **Risk evaluation**: Entitlement Management queries Microsoft Entra ID Protection for the user’s current userRiskLevel
2. **Configuration check**: If the user’s risk level matches one of the administrator-selected thresholds (for example, Medium or High), Entitlement Management automatically adds an additional risk-based approval stage before the standard approval process.
3. **Automatic approver assignment**:

    - The request is routed to users assigned the Security Administrator role in Microsoft Entra ID.
4. **Security review**: The assigned approvers review the user’s risk details and decide whether to approve or deny this stage of the request approval routing.

    - If approved, the request continues through the rest of the regular access package approval steps.
    - If denied, the request is closed, recorded in the audit logs, and no further approval routing takes place.
5. **Audit logging**: All actions (approval and denial) and outcomes are captured in [Entitlement Management logs](entitlement-management-logs-and-reporting) for reporting and compliance visibility.

## Configure ID protection-based approvals for an access package using the Microsoft Entra admin center

To configure ID protection-based approvals for an access package in the Microsoft Entra admin center, you'd do the following steps:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least an [Identity Governance Administrator](../identity/role-based-access-control/permissions-reference#identity-governance-administrator).
2. Browse to **ID Governance** &gt; **Entitlement management** &gt; **Control configurations**.
3. On the control configurations screen, you're able to see the options[![Screenshot of the control configuration cards in Entitlement Management.](media/entitlement-management-configure-risk-approvals/control-configurations-cards.png)](media/entitlement-management-configure-risk-approvals/control-configurations-cards.png#lightbox)
4. On the card **Risk-based approval (Preview)**, select **View settings**.
5. On the risk-based approval page, next to **Require approval for users with ID protection risk (Preview)**, select **Customize**. (See the separate article if you also want to configure [insider risk management-based approvals](entitlement-management-configure-insider-risk-management-approvals).) ![Screenshot of the risk-based approval overview screen.](media/entitlement-management-configure-risk-approvals/risk-based-approval-overview.png)
6. You can set the ID protection user risk level and then select **Save**.![Screenshot of the ID protection risk settings in entitlement management.](media/entitlement-management-configure-risk-approvals/id-protection-risk-settings.png)

## Reviewing a risky user's request

To review the pending request from a risky user, the approver must have the [Security Administrator](../identity/role-based-access-control/permissions-reference#security-administrator) role.

When a risky user submits a request for an access package, administrators are able to see their pending status via the requests page within the access package:

![Screenshot of a pending request for an access package by a risky user.](media/entitlement-management-configure-risk-approvals/risky-user-pending-request.png)

A user set as an approver, or fallback approver, for risky users can view the request and approve or deny via the my access portal: [![Screenshot of the approvals page in my access showing the risky user.](media/entitlement-management-configure-risk-approvals/risky-user-approvals.png)](media/entitlement-management-configure-risk-approvals/risky-user-approvals.png#lightbox)

Note

Approvers have a maximum of 14 days to take action. If they don't take action within that time frame, requests are automatically denied.