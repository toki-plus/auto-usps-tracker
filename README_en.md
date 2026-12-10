# Auto USPS Tracker

[简体中文](./README.md) · [English](./README_en.md)

Paste a list of USPS tracking numbers into a desktop window, look up current status and available history, and export **one Excel report for operational follow-up**. Each line can include an internal order ID so results are easy to reconcile with the original order list.

> This repository is a sanitized cross-border e-commerce case study. The full application and runtime configuration are private.

**Contents** · [Who it is for](#background-and-audience) · [Features](#features) · [Workflow](#workflow) · [Report fields](#excel-report) · [FAQ](#faq) · [Contact](#contact)

## Background and Audience

An individual tracking lookup answers where one parcel is. Operations teams also need to know which orders have updates, which returned no record, and which need follow-up. Opening a tracking page for each parcel and copying data back into an order sheet makes those handoffs tedious. Auto USPS Tracker combines validation, sequential batch lookup, tracking history, and a formatted report in one desktop run.

| Audience | Typical task |
| --- | --- |
| Cross-border sellers and operations teams | Review a list of USPS shipments and match results back to the original orders |
| Customer support and fulfillment teams | See current status and history together, and identify records that need another check |
| Warehouse and supply chain staff | Save a point-in-time record and hand off parcels without usable results |

## Highlights and Positioning

- **Preserve order references.** An optional custom ID travels with the tracking number. The export preserves the order of accepted inputs.
- **Current status and history in one row.** The report includes the latest status, available detail, and multiline events with time, status, and location when available.
- **Retain unresolved records.** Finished batches include rows for accepted tracking numbers that returned no usable result, so they can be checked manually.
- **A desktop workflow for one-off reconciliation.** Go from a pasted list to a local XLSX for review or handoff.

| Workflow | Best suited to |
| --- | --- |
| [USPS official tracking](https://www.usps.com/manage/) | Checking official tracking status for a parcel or a group of parcels on the carrier's site |
| [AfterShip Tracking CSV import](https://support.aftership.com/en/tracking/articles/15441408-understanding-aftership-tracking-s-csv-import-feature) | Importing shipments into an ongoing tracking workflow with account-based management and notifications |
| **Auto USPS Tracker** | Reviewing an existing batch of USPS numbers and producing a local Excel report with internal IDs, history, and unresolved rows |

## Features

| Area | Behavior |
| --- | --- |
| Plain-text input | Paste one tracking number per line, optionally preceded by a whitespace-separated internal ID |
| Validation and deduplication | Accepts numeric tracking numbers longer than 15 digits. Skips invalid numbers, keeps the first duplicate mapping, and stops submission if a line has more than two fields |
| Background batches | One background process queries batches of 35 sequentially. The interface displays batch progress and logs |
| Status and history extraction | Reads current status, available details, and tracking events. Label-created records can return the label status and description |
| Failure handling | Empty result sets or batch errors get up to three attempts. Unresolved numbers receive a failure status in the report |
| Task controls | Start or stop a lookup, view the log, and open the report folder |
| Formatted Excel | Tracking numbers and custom IDs, colored headers, cell borders, multiline wrapping, and content-based column widths |

## Workflow

1. **Prepare the list.** Copy tracking numbers from the order sheet. If needed, put an internal order ID before each number. Keep IDs free of spaces and preserve tracking numbers as digit strings.
2. **Start the lookup.** Paste the list and select Start Tracking. The app validates and deduplicates the list, then starts a background worker.
3. **Watch progress.** The log shows which batch is running and any failures. Use Stop Tracking to end the run.
4. **Open and review.** A completed run with results writes an XLSX. Open the report folder and review failure markers and incomplete records before using the file for a handoff or customer communication.

Two input forms are supported. Angle brackets indicate placeholders.

```text
<USPS_TRACKING_NUMBER>
<INTERNAL_ORDER_ID> <USPS_TRACKING_NUMBER>
```

## Excel Report

A completed run with results saves `output/usps_tracking_results_<timestamp>.xlsx`.

| Field | Meaning |
| --- | --- |
| Custom ID / number | Included when two-field input is used. Single-field rows use the tracking number as their ID |
| Tracking number | A deduplicated input number that passed format validation |
| Latest status | The current status parsed from USPS, or a query failure marker |
| Status details | The additional status description when the page provides one |
| Tracking history | Available events, one per line, with date and time, status, and location where available |

## Architecture

```text
PyQt5 desktop window → validation and deduplication
  → background browser process → USPS batches and page parsing
  → status and tracking events → pandas / openpyxl → local Excel
```

## Screenshots

<p align="center">
  <img src="./images/cover_software01.png" alt="USPS batch tracking input and progress" width="800"/>
</p>

<p align="center">
  <img src="./images/cover_software02.png" alt="Example USPS Excel report" width="800"/>
</p>

## FAQ

- **Why is a tracking number missing from the report?** Preflight skips invalid formats and keeps one row per duplicate. An accepted number with no usable result is flagged when the report is generated normally.
- **Why is the tracking history empty?** USPS may show a label-created status only or display no tracking events. Page changes or access errors can also affect available data.
- **Will stopping the run export partial results?** Stopping terminates the background process. Standard export happens when a run completes normally and returns results.
- **Does the report keep updating?** Each run produces a point-in-time snapshot. Start a new lookup to refresh the status.

Automated queries should follow USPS service terms and permitted access methods. Redact real tracking numbers, internal order IDs, and customer details before sharing issues, logs, or screenshots.

## 📂 More Projects

- [video-mover](https://github.com/toki-plus/video-mover) — Automated multi-platform content distribution pipeline: media processing, metadata generation, scheduling, platform adapters
- [ai-highlight-clip](https://github.com/toki-plus/ai-highlight-clip) — Long-video smart triage: Whisper transcription + LLM scoring + human review
- [ai-ttv-workflow](https://github.com/toki-plus/ai-ttv-workflow) — Desktop text-to-video workflow with human-in-the-loop checkpoints
- [ai-video-workflow](https://github.com/toki-plus/ai-video-workflow) — Multi-model AIGC video pipeline orchestrating image, video and music services
- [ai-mixed-cut](https://github.com/toki-plus/ai-mixed-cut) — Video re-creation workflow via structured asset library and script reassembly
- [ai-trader-for-mt4](https://github.com/toki-plus/ai-trader-for-mt4) — LLM×MT4 controlled-execution framework: constrained tools, risk rules, state management
- [ai-trader-for-mt5](https://github.com/toki-plus/ai-trader-for-mt5) — AI trading assistant and EA engineering framework for MetaTrader 5
- [AB-Video-Deduplicator](https://github.com/toki-plus/AB-Video-Deduplicator) — Experimental video re-creation tool based on high-frame-rate blending
- [netease-downloader](https://github.com/toki-plus/netease-downloader) — Netease Cloud Music desktop downloader: QR login, queue, ID3 tagging

## License

The public repository uses the MIT License. See [LICENSE](https://github.com/toki-plus/auto-usps-tracker/blob/main/LICENSE) for the terms.

## Contact

- Email · [toki.lai@outlook.com](mailto:toki.lai@outlook.com)
- GitHub · [@toki-plus](https://github.com/toki-plus)
- WeChat · Scan the code and include the project name and the reason for reaching out.

<img src="https://raw.githubusercontent.com/toki-plus/ai-ttv-workflow/main/assets/images/wechat.png" alt="Toki’s WeChat contact QR code" width="180"/>
