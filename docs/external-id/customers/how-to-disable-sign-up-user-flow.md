---
title: Disable sign-up in a sign-up and sign-in user flow - Microsoft Entra External ID | Microsoft Learn
description: Disable sign-up in your user flow with Microsoft Graph API. Prevent new registrations and allow only sign-in for your external users.
canonicalUrl: https://learn.microsoft.com/en-us/entra/external-id/customers/how-to-disable-sign-up-user-flow
platformId: 6dad1df7-83e5-0f7b-b806-ffc8c07c88a9
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: adamstoffel
ms.author: adamstoffel
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://aka.ms/microsoftentraexternalid
ms.service: entra-external-id
ms.subservice: external
manager: adamstoffel
ms.topic: how-to
ms.date: 2026-10-12T00:00:00Z
ms.custom: it-pro, seo-july-2024, sfi-image-nochange, msecd-doc-authoring-1026
ai-usage: ai-assisted
document_id: 269ae9dc-4f96-ddab-8181-f120a2235d08
document_version_independent_id: 269ae9dc-4f96-ddab-8181-f120a2235d08
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/external-id/customers/how-to-disable-sign-up-user-flow.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: external-id/customers/how-to-disable-sign-up-user-flow
moniker_range_name: ''
source_path: docs/external-id/customers/how-to-disable-sign-up-user-flow.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/external-id/customers/how-to-disable-sign-up-user-flow.md
---

# Disable sign-up in a sign-up and sign-in user flow - Microsoft Entra External ID

**Applies to**: ![Green circle with a white check mark symbol that indicates the following content applies to external tenants.](../media/common/applies-to-yes.png) External tenants ([learn more](/en-us/entra/external-id/tenant-configurations))

To restrict access so that only existing external users can sign in, you can disable the sign-up option in your sign-up and sign-in user flow. This article shows you how to use the Microsoft Graph API to update your user flow settings, preventing new registrations while allowing sign-in for current users.

You use the [Update authenticationEventsFlow API in Microsoft Graph](/en-us/graph/api/authenticationeventsflow-update) to update the **onInteractiveAuthFlowStart** property &gt; **isSignUpAllowed** property to `false`.

## Prerequisites

- **A sign-up and sign-in user flow**: Before you begin, [create the user flow](how-to-user-flow-sign-up-sign-in-customers) that you want to associate with your application.
- **Application registration**: In your external tenant, [register your application](/en-us/entra/identity-platform/quickstart-register-app).

## Disable sign-up flow

To disable sign-up flow, you need to know the ID of the user flow whose sign-up you want to disable. You can't read the user flow ID from the Microsoft Entra admin center, but you can retrieve it via Microsoft Graph API if you know the app associated with it.

Follow these steps to disable the sign-up flow:

1. Read the application ID associated with the user flow:

    1. Browse to **Entra ID** &gt; **External Identities** &gt; **User flows**.
    2. From the list, select your user flow.
    3. In the left menu, under **Use**, select **Applications**.
    4. From the list, under **Application (client) ID** column, copy the Application (client) ID.
2. Identify the ID of the user flow whose sign-up you want to disable. To do so, [List the user flow associated with the specific application](/en-us/graph/api/identitycontainer-list-authenticationeventsflows#example-4-list-user-flow-associated-with-specific-application-id). This Microsoft Graph API endpoint requires you to know the application ID you obtained from the previous step.
3. [Update your user flow](/en-us/graph/api/authenticationeventsflow-update) to disable sign-up.

    **Example**:

    ```http
    PATCH https://graph.microsoft.com/beta/identity/authenticationEventsFlows/{user-flow-id} 
    ```

    **Request body**

    ```json
        {    
            "@odata.type": "#microsoft.graph.externalUsersSelfServiceSignUpEventsFlow",    
            "onInteractiveAuthFlowStart": {    
                "@odata.type": "#microsoft.graph.onInteractiveAuthFlowStartExternalUsersSelfServiceSignUp",    
                "isSignUpAllowed": false    
          }    
        }
    ```

    Replace `{user-flow-id}` with the user flow ID that you obtained in the previous step. Notice the `isSignUpAllowed` parameter is set to *false*. To re-enable sign-up, make a call to the Microsoft Graph API endpoint, but set the `isSignUpAllowed` parameter to *true*.