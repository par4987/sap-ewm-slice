# SAP EWM code slice - whole-flow questions over real ABAP source

**What it is.** A slice of real SAP EWM 2025 (S/4HANA) ABAP source, read from a live system over
ADT and given to **SubQ Savant** in one request, to answer questions that span whole class
hierarchies: how a goods issue travels from the public API to the posting, and which validations
can block it.

Built for [The Contextmaxxing Competition](https://subq.ai/contextmax).

> The ABAP source is SAP SE's copyrighted code. It is read into this folder on the user's
> machine and is **gitignored**: this repository ships the method and the question, not the code.

## Why long context is load-bearing

The interesting facts are not in one method. A goods-issue question needs, at the same time:

- the public API class that starts it (`/SCWM/CL_API_WHR_OUTBOUND`),
- the interface that defines its contract (`/SCWM/IF_API_WHR_OUTBOUND`),
- the goods-movement engine that posts it (`/SCWM/CL_GOODS_MOVEMENT`, ~20k lines),
- the delivery-order manager it reads and locks through (`/SCWM/CL_DLV_MANAGEMENT_PRD`).

With retrieval you get fragments of a 712k-character class and the answer silently misses
checks. With the whole windows in context, the answer can say which checks exist and which are
outside the window.

## The slice

| File | Source | Size |
| --- | --- | ---: |
| `CL_API_WHR_OUTBOUND.abap` | `/SCWM/CL_API_WHR_OUTBOUND` (first 100k chars) | 100,215 |
| `CL_GOODS_MOVEMENT-p1.abap` | `/SCWM/CL_GOODS_MOVEMENT` lines 1-3009 | 100,214 |
| `CL_GOODS_MOVEMENT-p2.abap` | `/SCWM/CL_GOODS_MOVEMENT` lines 3010-6009 | 98,016 |
| `CL_DLV_MANAGEMENT_PRD-p1.abap` | `/SCWM/CL_DLV_MANAGEMENT_PRD` (first 100k chars) | 100,214 |

~400k characters, ~100k tokens. The windows are marked as truncated where they are.

## The run

One Savant request (`subq-savant-1.4`, reasoning effort `high`, question in
`questions/ewm-code-slice.md`):

```
134,349 input tokens | 4,573 output | ~US$0.016 | 41 s
```

What the answer produced, in short:

- **Q1:** the goods-issue path `POST_GOODS_ISSUE_ODO` -> `post_dlv` -> `prepare_dlv_data` ->
  `prepare_document`, plus the cancellation path with its locking reads and the posting-date
  handling.
- **Q2:** the blocking checks grouped by purpose - document/status (`CHECK_ITEM_STATUS`,
  `CHECK_OD`, `CHECK_OD_CANCEL`, `CHECK_INCOMPLETENESS`, `CHECK_PAR_GRR_ARM`), handling units
  (`CHECK_HU`, `CHECK_HU_SPLIT`), kit (`CHECK_KIT`), serial numbers (`APPEND_GM_ITEM`), account
  assignment, batch, stock/quant, posting date and locks - each with the method and the file
  where it is visible.
- It also marked explicitly what fell outside the windows (for example the implementation of
  `CHECK_STOCK`), instead of inventing it.

## How to reproduce

1. Connect to an SAP system with ADT (this used the ADT-Lite MCP server, read-only).
2. Read the objects with `sap_read_source`; long results are truncated at 100k characters and
   paged with `startLine` / `maxLines`.
3. Save the windows as `.abap` files in a folder.
4. Ask: `python sap-help-atlas/ask_sap_help.py --corpus <folder> --question-file questions/ewm-code-slice.md`.

## Limits

- Four windows of four objects is a slice, not the whole flow: a full answer needs the whole
  delivery package (~19M tokens, far beyond 4M) - which is exactly why slicing and whole-window
  reasoning matter.
- The windows are truncated; the answer is only as complete as the window.
- One run, one question set: indicative, not a benchmark.

## Layout

```
sap-ewm-slice/
  README.md
  questions/ewm-code-slice.md
  *.abap                       <- gitignored (SAP code)
```
