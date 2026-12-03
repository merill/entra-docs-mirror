---
layout: Conceptual
title: GSATraceRT for Microsoft Entra Private Access - Global Secure Access | Microsoft Learn
canonicalUrl: https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-use-gsatracert
uhfHeaderId: MSDocsHeader-Entra
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
author: HULKsmashGithub
ms.author: jayrusso
ms.service: global-secure-access
manager: dougeby
description: Use GSATraceRT on Windows to measure latency along the Microsoft Entra Private Access path and throughput between the client and the Global Secure Access edge.
ms.topic: how-to
ms.date: 2026-12-01T00:00:00.0000000Z
ms.custom: msecd-doc-authoring-1030
ai-usage: ai-generated
locale: en-us
document_id: 9919db93-97ed-d5e1-a6c3-52b4811b6468
document_version_independent_id: 9919db93-97ed-d5e1-a6c3-52b4811b6468
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/global-secure-access/how-to-use-gsatracert.md
site_name: Docs
depot_name: MSDN.entra-docs
page_type: conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: global-secure-access/how-to-use-gsatracert
moniker_range_name: 
monikers: []
item_type: Content
source_path: docs/global-secure-access/how-to-use-gsatracert.md
cmProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/fcc3cd4a-59ea-47a2-9cc1-784142a5a25d
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/d5321f31-a36c-484d-a808-69f9088f4f84
- https://authoring-docs-microsoft.poolparty.biz/devrel/bcbcbad5-4208-4783-8035-8481272c98b8
spProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/d7a55faf-a992-4e27-aa3a-eadc9830e778
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/6032d191-3b2e-4df1-9108-c955546973aa
- https://authoring-docs-microsoft.poolparty.biz/devrel/43b2e5aa-8a6d-4de2-a252-692232e5edc8
platformId: 2080bb86-fe56-8af5-2433-e3bb1eb61fa4
---

# GSATraceRT for Microsoft Entra Private Access - Global Secure Access | Microsoft Learn

GSATraceRT helps administrators validate connectivity quality for Microsoft Entra Private Access. The diagnostic utility is included with the Global Secure Access client for Windows and supports Private Access traffic.

Use it to measure latency along the path toward the connector for a selected private resource. You can also measure download and upload throughput between the client and the Global Secure Access point of presence (PoP), or edge.

Use the graphical interface or command-line interface (CLI) to run diagnostics and review the results. Before you begin, review the client and Private Access requirements in the Prerequisites section.

## Prerequisites

- Global Secure Access client for Windows version 2.35.136 or later. For installation instructions, see [Install the Global Secure Access client for Windows](how-to-install-windows-client).
- Private Access enabled in your tenant policy and active on the endpoint.

For the version documented in this article, neither the graphical tool nor the CLI requires administrator elevation.

## Measure latency to a private resource

Use the **RTT** tab to view round-trip time (RTT) along the Private Access path in real time. The path visualization shows `Client -> PoP -> Private Access Gateway -> Connector`, with per-hop latency in milliseconds.

1. Open `GsaTracert.exe` at the following location to launch the **Private Access Diagnostic Tool**:

    ```text
    C:\Program Files\Global Secure Access Client\GSATracert\GsaTracert.exe
    ```
2. Select the **RTT** tab.
3. Enter the destination as an application ID or in `host:port` format.
4. Select **Run**.
5. Optionally, set the sample rate.
6. Review the hop-by-hop and total RTT results. The view includes current RTT, average, P95, and sample count, plus history entries with timestamps and path metrics.
7. To save the collected results, select **Export CSV**.

[![Screenshot of GSATraceRT RTT diagnostics showing per-hop latency, summary metrics, and measurement history.](media/how-to-use-gsatracert/gsatracert-rtt-diagnostics.png)](media/how-to-use-gsatracert/gsatracert-rtt-diagnostics.png#lightbox)

## Measure throughput to the Global Secure Access edge

Use the **Throughput** tab to measure download and upload throughput between the client and the Global Secure Access PoP. Unlike the RTT measurement, this measurement doesn't cover the complete path toward the connector.

1. Open `GsaTracert.exe` from `C:\Program Files\Global Secure Access Client\GSATracert\` if the tool isn't already open.
2. Select the **Throughput** tab.
3. Set **Payload (MiB)**.
4. Select **Run**.
5. Review the download and upload throughput values in Mbps. The view also includes average and P95 download and upload throughput, PoP location, and history.
6. To save the results, select **Export CSV**.

[![Screenshot of GSATraceRT throughput diagnostics showing payload controls, download and upload results, and history.](media/how-to-use-gsatracert/gsatracert-throughput-diagnostics.png)](media/how-to-use-gsatracert/gsatracert-throughput-diagnostics.png#lightbox)

## Run diagnostics from the command line

Use `GsaTracertCli.exe` to run diagnostics from the command line. The CLI is installed at `C:\Program Files\Global Secure Access Client\GSATracertCli\GsaTracertCli.exe`.

1. Open Command Prompt.
2. Run the following command to display the CLI syntax and options:

    ```cmd
    "C:\Program Files\Global Secure Access Client\GSATracertCli\GsaTracertCli.exe" --help
    ```

    The command syntax is:

    ```text
    Usage: GsaTracertCli.exe [OPTIONS]
    ```
3. Choose the private resource to probe. Use `--app-id <ID>` for an application ID or `--host <HOST>` for a destination in `host:port` format. Don't provide `--app-id` alongside `--host`.
4. Run the executable with your selected options. Use the following table to choose the probe count, logging, or throughput options.

| Option | Description |
| --- | --- |
| `-h, --help` | Prints help information. |
| `--app-id <ID>` | Specifies the Private Access backend application ID to probe. Don't provide this option alongside `--host`. |
| `--host <HOST>` | Specifies the Private Access backend destination in `host:port` format. The host can be an IP address or a domain name. |
| `-n, --count <COUNT>` | Specifies the number of times to run the probe, in the range `1..10`. |
| `--log <PATH>` | Specifies the path to the log file. If you omit this option or specify an invalid path, no logging is performed. |
| `--preview-speedtest` | Enables experimental throughput (speed-test) measurement. |
| `--preview-payload-size <SIZE>` | Specifies the payload size in MiB for throughput measurements. |