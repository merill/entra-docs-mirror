---
title: Issues on Internet Explorer (MSAL.js) - Microsoft identity platform | Microsoft Learn
description: Use the Microsoft Authentication Library for JavaScript (MSAL.js) with Internet Explorer browser.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity-platform/msal-js-use-ie-browser
platformId: d051c5d3-282b-7fea-4c13-18cb8a81cf7c
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: adamstoffel
ms.author: adamstoffel
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: /entra/identity-platform/developer-support-help-options
ms.service: identity-platform
manager: adamstoffel
ms.date: 2021-12-01T00:00:00Z
ms.topic: concept-article
document_id: f5596300-5a08-0552-2e93-2b367e297afb
document_version_independent_id: 2cb71252-3f09-409e-bba2-768d75dfbbdd
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity-platform/msal-js-use-ie-browser.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity-platform/msal-js-use-ie-browser
moniker_range_name: ''
source_path: docs/identity-platform/msal-js-use-ie-browser.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity-platform/msal-js-use-ie-browser.md
---

# Issues on Internet Explorer (MSAL.js) - Microsoft identity platform

For better compatibility with Internet Explorer, we generate the Microsoft Authentication Library for JavaScript (MSAL.js) for [JavaScript ES5](https://262.ecma-international.org/5.1/), but there are other things to consider as you develop your application.

## Run an app in Internet Explorer

Internet Explorer lacks native support for JavaScript Promises, required by MSAL.js.

To support JavaScript Promises in an Internet Explorer app, reference a Promise polyfill before you reference MSAL.js.

```html
<script
  src="https://cdnjs.cloudflare.com/ajax/libs/bluebird/3.3.4/bluebird.min.js"
  class="pre"
></script>
```

## Debugging an application running in Internet Explorer

### Running in production

Deploying your application to production (for instance in Azure Web apps) normally works fine, provided the end user has accepted popups. We tested it with Internet Explorer 11.

### Running locally

To debug your application locally, temporarily disable Internet Explorer's *Protected Mode* during your debugging session.

1. In Internet Explorer, select **Tools** &gt; **Internet Options** &gt; **Security** tab &gt; **Internet** zone.
2. Clear the **Enable Protected Mode (requires restarting Internet Explorer)** checkbox.
3. Select **OK** to restart Internet Explorer.

When you're done debugging, follow the previous steps and select (instead of clear) the **Enable Protected Mode (requires restarting Internet Explorer)** checkbox.