---
layout: Conceptual
title: Native authentication sign-in API reference - Microsoft identity platform | Microsoft Learn
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity-platform/reference-native-authentication-sign-in
uhfHeaderId: MSDocsHeader-Entra
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: /entra/identity-platform/developer-support-help-options
author: adamstoffel
ms.author: adamstoffel
ms.service: identity-platform
description: Discover sign-in methods, verify passwords and email passcodes, and handle policy-driven challenges with the Native Authentication API.
ms.subservice: external
ms.topic: reference
ms.custom: msecd-doc-authoring-1030
ms.date: 2026-11-13T00:00:00.0000000Z
ai-usage: ai-generated
locale: en-us
document_id: 55221d5f-2822-02d4-7eb8-66269f1fe751
document_version_independent_id: 55221d5f-2822-02d4-7eb8-66269f1fe751
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity-platform/reference-native-authentication-sign-in.md
site_name: Docs
depot_name: MSDN.entra-docs
page_type: conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity-platform/reference-native-authentication-sign-in
moniker_range_name: 
monikers: []
item_type: Content
source_path: docs/identity-platform/reference-native-authentication-sign-in.md
cmProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/1ae5c491-970a-4062-8301-6336e69f9026
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/57eae307-c3a1-4cac-b645-1a899934bac8
- https://authoring-docs-microsoft.poolparty.biz/devrel/68ec7f3a-2bc6-459f-b959-19beb729907d
spProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/f2c3e52e-3667-4e8a-bf11-20b9eaccdc8c
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/ee561821-1ac7-45a8-9409-6ba5eb7a5b97
- https://authoring-docs-microsoft.poolparty.biz/devrel/90370425-aca4-4a39-9533-d52e5e002a5d
platformId: f0bfa3a4-fdfd-d7c9-62bc-433328a327fd
---

# Native authentication sign-in API reference - Microsoft identity platform | Microsoft Learn

**Applies to**: ![Green circle with a white check mark symbol that indicates the following content applies to external tenants.](../external-id/media/common/applies-to-yes.png) External tenants ([learn more](/en-us/entra/external-id/tenant-configurations))

**Authentication approach:** Embedded native authentication.

Sign-in discovers the methods allowed for a customer's identifier and completes the required credential checks. Email-with-password and email one-time passcode (OTP) first-factor sign-in use the same response-driven model. The application selects allowed operations from the response through user choice or application flow logic, then satisfies the remaining authentication requirements before resuming authorization.

For existing V1 integrations, use the [V1 API reference](reference-native-authentication-api-v1).

The examples use a [tenant-verified custom-domain authority](reference-native-authentication#operations-and-authority). `custom_domain` is the authentication domain and `tenant` is the tenant GUID.

## Start sign-in discovery

Important

The Native Authentication API V2 is in preview. The [Native Authentication API V1](reference-native-authentication-api-v1) remains generally available. See the [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) for legal terms that apply to preview features.

The diagram shows one possible sign-in sequence. Policy requirements can add, repeat, or reorder actions; always follow the current response.

[!\[Sequence diagram of native sign-in, credential verification, additional policy interactions, and authorization-code exchange.\](media/native-authentication-v2/native-sign-in-sequence.svg)
 Only when the current response permits continuation does the application resume authorization and exchange the resulting authorization code for tokens.](media/native-authentication-v2/native-sign-in-sequence.svg#lightbox)

[Start authorization](reference-native-authentication#start-authorization), then follow the returned `sign_in` link. Send the OAuth response's `continuation_token` value as `continuationToken`:

```http
POST https://{custom_domain}/{tenant}/api/v2.0/signin/start
Content-Type: application/json
Accept: application/hal+json
```

```json
{
  "continuationToken": "******",
  "username": "user@contoso.com"
}
```

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| **`continuationToken`** | String. | Yes. | Token from the current authorization challenge. |
| **`username`** | String. | Yes. | Sign-in identifier accepted by tenant policy. This example uses email. |

A password method-selection response can be:

```json
{
  "continuationToken": "******",
  "state": "interactionRequired",
  "action": "challenge",
  "_embedded": {
    "methods": [
      {
        "id": "{password_method_id}",
        "type": "password",
        "_links": {
          "challenge": {
            "href": "/{tenant}/api/v2.0/auth/methods/password/{password_method_id}/challenge"
          },
          "verify": {
            "href": "/{tenant}/api/v2.0/auth/methods/password/{password_method_id}/verify"
          }
        }
      }
    ]
  }
}
```

Email-OTP sign-in returns an email method with its own `id`, masked `hint`, and allowed links. Your app can present returned choices or select an available method through application flow logic. Not every account offers both password and email OTP. Use generic discovery failures and protect account-existence information.

## Challenge the selected method

Follow the method's `challenge` link with `POST` and the latest continuation token:

```json
{
  "continuationToken": "******"
}
```

The [shared challenge contract](reference-native-authentication#challenge-or-resend) defines headers, response fields, and resend behavior.

| Returned method | Interaction |
| --- | --- |
| **`password`** | No code is sent. Collect the password when the response requests `verify`. |
| **`email`** | Collect the delivered passcode. Use the returned masked `hint` and `codeLength`. |
| **`sms`** | When advertised for a required factor, collect the SMS passcode using its own hint, length, and links. |

Use `resend` only when the service advertises it and the customer requests another code. Don't resend automatically after a delivery delay.

## Verify the credential

Follow the current `verify` link using `POST`. Use JSON, `Accept: application/hal+json`, and one of these bodies.

Password:

```json
{
  "continuationToken": "******",
  "password": "******"
}
```

Email or SMS one-time passcode:

```json
{
  "continuationToken": "******",
  "otp": "{one_time_passcode}"
}
```

Use the credential field for the returned method type. Don't submit a password in `otp` or a passcode in `password`. Don't automatically replay verification after an ambiguous network failure.

## Complete additional policy requirements

A successful verification can return another `interactionRequired` response with `action: challenge` and `_embedded.methods`. Select an advertised method and repeat challenge and verification with the new token and links.

Multifactor authentication (MFA) uses the same shared credential operations and supports email and SMS one-time passcodes as second factors. MFA through system policies is supported. Select a method from those returned for the required factor. The SMS example describes a second-factor interaction.

If the next response requires `enroll` or `activate`, use the [inline registration contract](reference-native-authentication#authentication-method-enrollment). Email-with-password accounts can register an offered email or SMS factor. Email-OTP first-factor accounts can't reuse email as their second factor; use an offered alternative such as SMS.

If a required interaction isn't supported by your client, or the service returns `state: redirect`, stop native requests and offer a separately configured browser sign-in or a clear failure.

## Resume authorization and acquire tokens

When policy requirements are satisfied, a response can return:

```json
{
  "continuationToken": "******",
  "state": "continue",
  "_links": {
    "continue": {
      "href": "/{tenant}/oauth2/v2.0/authorize-challenge"
    }
  }
}
```

Post the token as form-encoded `continuation_token` to the returned link. Then [exchange the authorization code](reference-native-authentication#exchange-the-authorization-code) for tokens. Neither a challenge response nor a successful verification response substitutes for that exchange.

## Errors

Use the [shared error envelope](reference-native-authentication#errors) with these sign-in conditions:

| Condition | Status or error | Handling |
| --- | --- | --- |
| **Missing username or token** | `400` | Correct the request. |
| **Incorrect email or SMS passcode** | `400 invalidGrant`, with `innerError.code: invalidOneTimeCode` | Let the user correct the code using the usable current state or an advertised resend. |
| **Missing passcode** | `400 invalidRequest` | Correct the missing input. |
| **Invalid transaction state** | `400` with the native error envelope | Restart instead of replaying an earlier token. |
| **Throttling** | `429` | Stop automatic retries and honor server guidance. |
| **Unsupported native interaction** | `state: redirect`, or OAuth `invalid_grant` with `web_redirect_required` | Stop native requests. A separate browser sign-in restarts authentication. |

For other credential, discovery, or delivery failures, handle the actual status and stable error codes without exposing account-existence details. This table isn't an exhaustive error catalog. Preserve only safe request IDs, correlation IDs, timestamps, and status information, not credentials or whole response bodies.