---
title: Risky agents (preview) - Microsoft Entra ID Protection | Microsoft Learn
description: Learn how Dynamic agent risk combines security signals to help you prioritize, investigate, and respond to risky agents in Microsoft Entra ID Protection.
canonicalUrl: https://learn.microsoft.com/en-us/entra/id-protection/concept-risky-agents
platformId: e6a48e57-c926-471c-ca6e-f4b3ad4edd99
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: ebasseri
ms.author: etbasser
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
ms.service: entra-id-protection
manager: tilarso
ms.topic: concept-article
ms.date: 2026-12-10T00:00:00Z
ms.reviewer: celestedg
ai-usage: ai-assisted
document_id: 7475c386-a4ff-f645-bf9a-555dc62f5085
document_version_independent_id: 7475c386-a4ff-f645-bf9a-555dc62f5085
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/id-protection/concept-risky-agents.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: id-protection/concept-risky-agents
moniker_range_name: ''
source_path: docs/id-protection/concept-risky-agents.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/id-protection/concept-risky-agents.md
---

# Risky agents (preview) - Microsoft Entra ID Protection

Microsoft Security provides a comprehensive agent risk assessment with Dynamic agent risk (preview), combining correlated signals from Microsoft Entra ID Protection, Microsoft Defender, and Microsoft Purview. Instead of evaluating alerts in isolation, it evaluates related runtime alerts alongside an agent's exposure and blast radius to identify attack patterns that individual alerts might miss. This helps you prioritize investigation, remediation, and triggers any enabled risk-based Conditional Access policies configured for agentic flows.

**In this article**

- Prerequisites.
- How Dynamic agent risk works.
- ID Protection agent risk detections.
- View the report.
- Investigate risk.
- Risk-based Conditional Access for agents.
- Microsoft Graph and export.
- Related content.

## Prerequisites

### Local agents

For supported agents that run locally on Windows devices, enable [AI agent runtime protection with Microsoft Defender for Endpoint (preview)](/en-us/defender-endpoint/ai-agent-runtime-protection-overview). It detects malicious prompts and risky actions and raises alerts for investigation.

### Licensing

- Dynamic agent risk requires **Microsoft 365 E7**.
- ID Protection for Agents requires one of the following license plans:
    - **Microsoft 365 E7**, which includes Microsoft Agent 365 and Microsoft Entra Suite.
    - **Microsoft Agent 365** license paired with at least Microsoft Entra ID P2 or Microsoft 365 E5.

For more information, see [Microsoft Agent 365 plans and pricing](https://www.microsoft.com/microsoft-agent-365#plans-and-pricing).

### Roles

The following roles apply to tasks in the Microsoft Entra admin center:

| Task | Required role |
| --- | --- |
| View the Risky agents report. | [Security Reader](../identity/role-based-access-control/permissions-reference#security-reader), [Security Operator](../identity/role-based-access-control/permissions-reference#security-operator), [Security Administrator](../identity/role-based-access-control/permissions-reference#security-administrator), [Compliance Administrator](../identity/role-based-access-control/permissions-reference#compliance-administrator), [AI Administrator](../identity/role-based-access-control/permissions-reference#ai-administrator), [AI Reader](../identity/role-based-access-control/permissions-reference#ai-reader), [Global Reader](../identity/role-based-access-control/permissions-reference#global-reader), or [Global Administrator](../identity/role-based-access-control/permissions-reference#global-administrator) |
| Confirm compromise, confirm safe, or dismiss risk. | [Security Administrator](../identity/role-based-access-control/permissions-reference#security-administrator) |
| Configure risk-based Conditional Access policies. | [Conditional Access Administrator](../identity/role-based-access-control/permissions-reference#conditional-access-administrator) |

## How Dynamic agent risk works

Dynamic agent risk continuously assesses an agent's exposure, blast radius, and runtime activity using signals from Microsoft Defender, Microsoft Purview, and Microsoft Entra ID, and combines them into one overall risk level. You can view this report in the Microsoft Entra admin center, Microsoft Defender, Microsoft Purview, and Microsoft Agent 365. Each dimension answers a different question about the agent's risk:

| Dimension | What it assesses |
| --- | --- |
| Exposure risk | How susceptible the agent is to attack, based on its configuration, authentication requirements, instructions, and guardrails. Findings appear as exposure indicators, each with a recommendation for how to fix it. |
| Blast radius | The potential impact if the agent is compromised, based on the identities, tools, data, connected systems, and agents it can reach, and the device it runs on for local agents. |
| Runtime risk | Security alerts and detections associated with the agent's activity. |

Think of a house. Exposure risk is an unlocked door. Blast radius is what's inside. Runtime risk is someone trying the handle.

For supported agent types, Dynamic agent risk combines these three dimensions into an overall level of low, medium, or high.

Exposure risk looks at the agent's configuration, such as who can use it, whether it requires authentication, and how autonomously it acts. When a configuration condition is confirmed, it becomes an exposure indicator that helps explain the risk level. For example, an agent that runs on a trigger and uses tools that make decisions on its behalf is flagged as running with high autonomy. Each indicator is weighted by the inherent risk of its condition, and the indicators add up to a starting point, so no single indicator sets the level.

Exposure also produces recommendations, such as adding human approval for impactful actions. Each recommendation has its own level, is attached to the indicators it addresses, and adds weight when those conditions combine into a risky pattern. Fixing an indicator removes its whole contribution, while fixing only another part of a combination removes just the extra weight.

Blast radius maps what an attacker could reach if the agent were compromised, including its identities, tools, data, resources, and connected agents, and for a local agent, the device it runs on. It also uses indicators, such as an agent running on a device that Microsoft Defender for Endpoint identifies as critical.

Runtime risk reflects potentially malicious activity, based on alerts and detections from across the three products. It provides evidence of possible exploitation of a weakness identified through exposure assessment, which adds confidence and urgency to an investigation. It can also reveal exposure and blast radius that configuration alone doesn't show, so runtime data feeds back into those dimensions.

An alert counts more when it lines up with a weakness the agent already has. Repeats of the same alert don't stack, and detections that have proven more reliable carry more weight. Blast radius then determines the potential impact. Risk signals help prioritize investigation; they aren't definitive proof of compromise.

Risk follows an agent through its lifecycle. When an agent is created, Dynamic agent risk evaluates its configuration and access to establish exposure risk and blast radius, and it recalculates them as the agent changes. Configuration and access changes are picked up a few times a day. A newly created agent might still be under assessment and not yet appear in every report.

Once the agent is active, Microsoft Defender, Microsoft Purview, and Microsoft Entra ID Protection monitor it for runtime risk where supported. As overall risk changes, any enabled risk-based Conditional Access policy evaluates the new level and can block agents that reach its threshold. Reaching high overall risk requires medium or high runtime risk, or an administrator's confirmation of compromise. Exposure and blast radius alone cap an agent at medium, which lets you fix a risky setup before anyone attacks it and keeps these agents from being blocked by policies that target high risk.

Review agents in priority order, starting with high-risk agents. Microsoft Defender, Microsoft Entra, Microsoft Purview, and Microsoft Agent 365 show the available risk dimensions for supported agent types, so you can start in the portal you work in.

Runtime risk calls for investigation in Microsoft Defender XDR or Microsoft Entra ID Protection. Exposure risk calls for working through the agent's recommendations with its owner. Blast radius calls for removing access, tools, and connections the agent doesn't need. In the Microsoft Entra admin center, administrators can confirm compromise, disable the agent, dismiss the risk, or confirm that the agent is safe.

Over time, an alert's effect on risk fades, and alerts that have been resolved fade faster than open ones, depending on how they are classified. If nothing new happens, the agent settles back to the level that its setup and reach justify. An alert from weeks ago doesn't keep an agent at high risk indefinitely. If the weakness behind it remains, exposure risk keeps the agent on your review list, and if the activity returns, the level rises again within minutes.

Dynamic agent risk assessment is supported for the following:

| **Agent type** | **What risk is assessed** |
| --- | --- |
| Agents that act under their own identity (e.g., agents built with Microsoft Foundry or Copilot Studio) | ✅ Overall risk✅ Exposure risk✅ Runtime risk✅ Blast radius |
| Local agents running on Windows devices | For each instance of the agent:✅ Overall risk✅ Exposure risk✅ Runtime risk✅ Blast radius |
| Agents that act on behalf of a user (e.g., agents built with Agent Builder in Microsoft 365 Copilot, SharePoint agents, and agents built with Microsoft 365 Agents Toolkit) | ❌ Overall risk✅ Exposure risk❌ Runtime risk✅ Blast radius |
| Cloud agents running outside of the Microsoft cloud | Not supported |
| Local agents running on non-Windows devices | ❌ Overall risk✅ Exposure risk❌ Runtime risk✅ Blast radius |

## ID Protection agent risk detections

Microsoft Entra ID Protection generates its own agent risk detections in addition to signals from other Microsoft security products. These detections are calculated offline and apply to autonomous agent activity. In on-behalf-of flows, risky activity contributes to the user's risk instead.

| Agent risk detection | Description | `riskEventType` |
| --- | --- | --- |
| Confirmed compromised | Admin confirmed agent compromised | `adminConfirmedAgentCompromised` |
| Early life malicious activity | Newly created agent immediately exhibited multiple suspicious behavior patterns, acting like an attacker. | `earlyLifeMaliciousActivity` |
| Microsoft Entra directory reconnaissance | Agent performed suspicious reconnaissance or high-risk directory operations. | `entraDirectoryReconnaissance` |
| Failed access attempt | Agent attempted and failed to access resources for which it isn't authorized. This detection can indicate an attacker is attempting to replay an agent's token against an unauthorized resource. | `failedAccessAttempt` |
| Microsoft Entra threat intelligence | Microsoft identified activity that is consistent with known attack patterns based on its internal and external threat intelligence sources. | `threatIntelligenceAccount` |
| Sign-in spike | Agent made a higher number of sign-ins compared to its usual sign-in frequency. This spike can be an indicator that an attacker is using automation or a toolkit. | `signInSpike` |
| Suspicious credential usage | This detection flags when new credentials are added to agent blueprints and then actually used. | `suspiciousCredentialUsage` |
| Unfamiliar resource access | Agent targeted resources that it doesn't usually access. This detection can mean that an attacker is trying to access sensitive resources beyond the agent's intended purpose. | `unfamiliarResourceAccess` |

To avoid false positives, Microsoft Entra ID Protection runs a learning mode period that suppresses behavioral alerts for agents with insufficient activity history, except for the Early life malicious activity detection, which can still fire during that time.

## View the report

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a Security Reader.
2. Browse to **ID Protection** &gt; **Risky agents**.
3. Filter and sort agents by risk level or risk state.

Select an agent to view its overall risk, exposure, blast radius, runtime risk, and supporting evidence.

## Investigate risk

1. **Prioritize agents to investigate:** Start with high-risk agents.
2. **Investigate exposure risk and blast radius:**
    1. In **Microsoft Defender** &gt; **Assets** &gt; **AI Agents**, select an agent.
    2. Open the contributing findings, then follow links to Microsoft Defender for full details and a map of what the agent can reach. Work through recommendations with the agent's owner.
3. **Investigate runtime risk:** If runtime activity drives the risk level, you can investigate in Microsoft Defender XDR or Microsoft Entra ID Protection.
4. **Contain and mitigate:**
    1. In **Microsoft Entra ID Protection** &gt; **Risky Agents**, select one or more agents.
    2. **Confirm compromise** to mark the agent as compromised and raise overall risk to **High** pending resolution.
    3. **Disable** the agent if you want to temporarily block all its sign-ins.
5. **Remediate:**
    1. In **Microsoft Entra ID Protection** &gt; **Risky Agents**, select one or more agents.
    2. **Dismiss risk** clears all risk for the agent. Similar runtime risk can be flagged again, but exposure risk indicators won't be flagged again.
    3. **Confirm safe** clears risk after a false-positive finding and helps prevent similar false positives.

## Risk-based Conditional Access for agents

Use [Conditional Access for agents](../identity/conditional-access/agent-id) to block agent access based on overall risk. Start with the [agent risk policy template](https://aka.ms/CreateAgentRiskPolicy).

Existing policies now evaluate compounded Dynamic agent risk, so more agents might meet their thresholds. Review results in report-only mode before enforcing policies.

## Microsoft Graph and export

Use the [Microsoft Graph ID Protection APIs](/en-us/graph/api/resources/identityprotection-overview):

- [`/identityProtection/riskyAgents`](/en-us/graph/api/riskyagent-list?view=graph-rest-beta&amp;preserve-view=true): Query Dynamic agent risk.
- [`/identityProtection/agentRiskDetections`](/en-us/graph/api/identityprotectionroot-list-agentriskdetections?view=graph-rest-beta&amp;preserve-view=true): Query Microsoft Entra ID Protection runtime detections.

Configure [diagnostic settings](howto-export-risk-data) to export `RiskyAgents` and `AgentRiskEvents` data to Log Analytics, a storage account, an event hub, or a partner SIEM.

Note

Some details on dynamic agent risk are not included in these endpoints or tables.