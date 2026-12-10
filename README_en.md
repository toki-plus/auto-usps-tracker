# Auto USPS Tracker · Batch tracking with Excel export

[简体中文](./README.md)

Auto USPS Tracker turns a batch of USPS tracking numbers into an Excel report. Paste one tracking number per line and optionally include an internal order ID. The app queries shipments in the background, exports the latest status, details, and history, and marks shipments for which it received no result.

[Screenshots](#screenshots-and-demo) · [Walkthrough](#from-input-to-excel-export) · [Availability](#availability) · [Contact](#contact)

## Background

E-commerce and support teams often need to match internal order records to carrier tracking numbers. Checking USPS pages one at a time makes it difficult to review pending shipments, delivery exceptions, and unresolved lookups together. This desktop tool brings input validation, tracking, and export into one window so the team can filter the resulting spreadsheet.

## Who it is for

- Cross-border e-commerce operators who regularly review USPS shipment status.
- Customer support teams who need to follow up on delivery exceptions.
- Developers building a batch tracking workflow or an Excel report for operations.

## Example workflow

For a batch of orders due for review today, put the internal order ID and USPS tracking number on the same line. When the report is ready, filter for exceptions and unresolved results, then check the status details and history. Use the internal ID in the report to get back to the original order.

## Screenshots and demo

<p align="center">
  <img src="./images/cover_software01.png" alt="Main interface" width="800"/>
  <br>
  <em>Main interface: import tracking numbers, configure parameters, and follow query progress.</em>
</p>
<p align="center">
  <img src="./images/cover_software02.png" alt="Exported report" width="800"/>
  <br>
  <em>The exported Excel report: grouped by status, consistently formatted, ready for follow-up.</em>
</p>

## From input to Excel export

### Paste and validate tracking numbers

Paste one tracking number per line. To carry an internal ID into the report, put it before the number, separated by whitespace:

```text
INTERNAL_ID USPS_TRACKING_NUMBER
```

This example shows the input format. The historical version accepts tracking numbers made of more than 15 digits. It skips invalid numbers and keeps the first associated ID for duplicates. A line with more than two fields stops the submission, so correct the line and start again.

### Follow progress and exceptions

Start the query to process consecutive groups of 35 in the background. The screen shows the log and progress. A failed or empty batch can be attempted up to three times. The report marks results still missing after the query so they can be distinguished from actual USPS shipment states. Lookup depends on the USPS site being reachable and its page remaining parseable.

### Open the report and follow up

On a normal run with results, the app creates `output/usps_tracking_results_<timestamp>.xlsx`. Open the output directory from the app. The report contains:

| Field | Purpose |
| --- | --- |
| Tracking number | Identify the parcel in USPS records. |
| Custom ID | Match the shipment to an internal order or ticket if an ID was provided. |
| Latest status and detailed status | Read the current delivery stage and any exception details. |
| Tracking history | Review how the parcel’s status changed. |

A manual stop or fatal error skips normal export. Use the generated spreadsheet and source USPS records to verify any result you act on.

## Availability

This repository contains the public project write-up and sanitized screenshots. The workflow was checked against version 1.2.0 in a historical source copy. The examples show the interface and report format. Use only tracking records you are authorized to access, and verify results before sharing them with customers.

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

## Contact

If you’re interested in this project, consider giving it a star. Your support encourages me to keep improving it.

If you’d like to learn more, share feedback, or discuss a collaboration, you can reach me through [my GitHub profile](https://github.com/toki-plus).

## License

See [LICENSE](./LICENSE).
