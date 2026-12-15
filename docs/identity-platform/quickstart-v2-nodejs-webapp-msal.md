---
title: 'Quickstart: Add authentication to a Node.js web app with MSAL Node - Microsoft identity platform | Microsoft Learn'
description: In this quickstart, you learn how to implement authentication with a Node.js web app and the Microsoft Authentication Library (MSAL) for Node.js.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-v2-nodejs-webapp-msal
platformId: 9ee9afba-6408-6c31-bbd5-e759870824d6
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
ROBOTS: NOINDEX
ms.date: 2021-11-22T00:00:00Z
ms.topic: quickstart
document_id: 947d3d39-1df6-d570-0ddc-ab155c76545e
document_version_independent_id: e9174aa0-fccc-810b-a6a9-838cfc23223c
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity-platform/quickstart-v2-nodejs-webapp-msal.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity-platform/quickstart-v2-nodejs-webapp-msal
moniker_range_name: ''
source_path: docs/identity-platform/quickstart-v2-nodejs-webapp-msal.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity-platform/quickstart-v2-nodejs-webapp-msal.md
---

# Quickstart: Add authentication to a Node.js web app with MSAL Node - Microsoft identity platform

Welcome! This probably isn't the page you were expecting. While we work on a fix, this link should take you to the right article:

> 
> [Quickstart: Add authentication to a Node.js web app with MSAL Node](quickstart-web-app-nodejs-sign-in)

We apologize for the inconvenience and appreciate your patience while we work to get this resolved.

In this quickstart, you download and run a code sample that demonstrates how a Node.js web app can sign in users by using the authorization code flow. The code sample also demonstrates how to get an access token to call Microsoft Graph API.

See How the sample works for an illustration.

This quickstart uses the Microsoft Authentication Library for Node.js (MSAL Node) with the authorization code flow.

## Prerequisites

- An Azure subscription. [Create an Azure subscription for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- [Node.js](https://nodejs.org/en/download/)
- [Visual Studio Code](https://code.visualstudio.com/download) or another code editor

#### Step 1: Configure the application in Azure portal

For the code sample for this quickstart to work, you need to create a client secret and add the following reply URL: `http:/> /localhost:3000/redirect`.

![Already configured](media/quickstart-v2-windows-desktop/green-check.png) Your application is configured with these &gt; attributes.

#### Step 2: Download the project

Run the project with a web server by using Node.js.

#### Step 3: Your app is configured and ready to run

Run the project by using Node.js.

1. To start the server, run the following commands from within the project directory:

    ```console
    npm install
    npm start
    ```
2. Go to `http://localhost:3000/`.
3. Select **Sign In** to start the sign-in process.

    The first time you sign in, you're prompted to provide your consent to allow the application to access your profile and sign you in. After you're signed in successfully, you will see a log message in the command line.

## More information

### How the sample works

The sample hosts a web server on localhost, port 3000. When a web browser accesses this site, the sample immediately redirects the user to a Microsoft authentication page. Because of this, the sample does not contain any HTML or display elements. Authentication success displays the message "OK".

### MSAL Node

The MSAL Node library signs in users and requests the tokens that are used to access an API that's protected by Microsoft identity platform. You can download the latest version by using the Node.js Package Manager (npm):

```console
npm install @azure/msal-node
```