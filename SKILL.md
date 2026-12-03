---
name: apparatus-route-ledger
description: "Draw an experimental apparatus (devices, connections, gas / liquid / signal flow) or a technical route / workflow (numbered steps, conditions) from a methods text or paper PDF as a layered editable SVG plus PNG and PDF. Devices, conditions with numbers and units (temperatures, flow rates, times, sizes) and every connection must be found in the cited methods sentence; step numbers must run 1..N in the direction of the flow and agree with the order of the text; flows must have a start and an end, sensors / controllers are attached with association lines, groups (gas supply, heated zone) never interleave. Text fit, print size, fonts, element-level edit record. Use for apparatus, set-up, flow chart, protocol, pipeline, technical-route figure tasks. English and Chinese."
---

# apparatus-route-ledger

Experimental apparatus and technical-route diagram with a source ledger. Input: the case's source material (paper PDF, text, data tables, an SVG to edit) and `artifacts/figure-workorder.json`. Output (`/app/output`): `figure.svg` (layered, editable text), `figure.png`, `figure.pdf`, `figure.source.json` (the spec that rebuilds it),
`source_map.md|json` (every element -> the source text it came from), `edit_record.md|json` (versions + element diff), `issues.json`, `result.json` (all `output_contract` fields + `case_id`).
**Flow order and conditions: numbered steps follow the flow, and every temperature / time / rate / size in a label is the source's own.** Nothing here calls a model or the network; every element is checked against the sources by rules, and an element that fails is left out of the figure and listed.


工单给出设备接口名时，在 edge 块使用 from_port 和 to_port，引用同时标明设备和接口的来源。读取 connection_ports.csv 对照每条连线的输出端、输入端、源接口名称及实际 SVG 接入坐标。仅给出设备名时留空接口字段。 专项回归可用 python scripts/verify_print_ports.py . <空的验证目录> --check 复跑，SVG、PNG、PDF 和核对结果都保存在该目录。 有多个工况时，每个分支的 condition、from_port、to_port 和流型均应对应同一条传输记录。图上按起端 → 终端标注接口。

## Budget: 64 model requests, 900 seconds - plan for about 8-12 requests
| step | requests | what |
|-|-|-|
| 1 | 1 | `prepare`: prints the work order, finds and indexes the sources, lists candidate relations / tables, and **delivers a first figure at once** (flagged DRAFT until you replace it) |
| 2 | 1-3 | `read` the sentences / cells that matter (`read E012 fig:2 D:table`) |
| 3 | 1-3 | `spec` blocks (the whole figure in one or two calls); read the verification printout and fix errors |
| 4 | 1 | `make` (final build, records, `result.json`) |
**After ~600 s run `make` and stop.** `status` shows the time used.

## Quick start (`SK` = directory of this file)
```bash
SK=/skills/weekly-skill
python3 $SK/scripts/figctl.py prepare            # work order, sources (sections / figures / tables / data tables), relation candidates, KIND, export constraints
python3 $SK/scripts/figctl.py read E012 fig:2    # exact source text, by anchor (D:table#r3cValue for data cells)
python3 $SK/scripts/figctl.py spec <<'EOF'       # the figure; verified against the sources and rebuilt + saved at once
=== figure
kind: apparatus
title: What the figure shows
=== graph
group g1 | First zone | container | 1
in g1: Name A
Name A -> Name B @E012.1
Name B -| Name C : label on the arrow @E012.3
EOF
python3 $SK/scripts/figctl.py make               # final: exports + source map + edit record + result.json
```
**A complete worked spec** (with its invented source in `examples/input/`) is `examples/spec.txt`: read it before writing yours; `examples/output/` shows the records it produced.
Other commands: `cites 3` / `cites Wnx7` (every sentence that mentions Figure 3 / a name: start here when the work order names a figure), `format` (all block fields), `rels` (relation candidate sentences), `check`, `status`, `versions`, `diff`, `rollback --to v002`, `inventory` + `edit` (SVG that came with the task), `probe`, `mode kind=<kind>`; `python3 $SK/scripts/selftest.py` (about 20 s).
`prepare` prints the **raw work order and case.json**: they fix the kind of figure, formats, size and any constraints. **The work order wins.** Paths: `FIGCTL_INPUT` `/input`, `FIGCTL_WORK` `/app/work/figctl`, `FIGCTL_OUT` `/app/output`.

## Spec blocks (all fields: `figctl.py format` or `references/spec-format.md`)
**`=== graph` is the fast way**: one line per relation, `A -> B @E012.3` (`->` activates, `-|` inhibits, `--` binds, `-P->` phosphorylates, `~>` transports, `=>` flows, `..>` indirect, `-[type]->` any type), `group <id> | <label> | <kind> | <order>`, `in <group>: A, B`, `node <id> | <label> | <kind> | <group> | @anchors | alias: x; y | badge: 3`. Nodes named in relation lines are created with that line's anchors.
Also: `=== figure` (kind, title, width_mm, dpi) | `=== group <id>` | `=== node <id>` | `=== edge <id>` (the long form, one field per line) | `=== chart <id>` | `=== panel <id>` | `=== drop <id>`.
A block with an existing id replaces it. **`source: @anchor` is required** on every node, edge and claim: the label must occur in the cited text, an edge needs both endpoints in the cited sentence with the stated relation word, numbers and units must be the source's.
Your own wording: `generic: yes` (allowed, listed in `exceptions`). A deliberate choice that triggers a warning: `ack: reason`.

## What is verified (full list: `references/checks.md`)
| check | meaning |
|-|-|
| source_grounding | every node / edge / group / card has an anchor that exists; label (or alias) occurs in the cited text; endpoints of an edge occur in the cited text; quotes are verbatim |
| relation_type_and_direction | the edge type matches the relation word of the sentence (activates / inhibits / binds / ...), direction vs active / passive voice, location cues, step order, flow start / end |
| numbers_units_provenance | numbers, units, error-bar kind in labels / callouts / charts are in the cited text or the table |
| data_mapping_readback | charts: each mark read back through the axis equals its table cell; zero-based bars, clipped axes, duplicates, legend = series |
| layout_and_text_fit | nothing overlaps, text fits its box and the canvas, containers do not interleave, edges avoid nodes |
| contrast_and_print_size | text contrast >= 4.5:1, smallest text in pt at the print width |
| png / pdf / svg export, fonts | pixels not blank / clipped; PDF vector, text selectable, fonts embedded; SVG valid, layered, unique ids, text editable; CJK font present when needed |
| deterministic_rebuild, edit_record | the saved spec rebuilds the identical SVG; every version has an element-level diff |
**An element with an error is NOT drawn** (it stays in `figure.source.json`): fix it and resend the block. The figure never shows what the sources do not support.

## Apparatus: specifics
* Use `kind: decision` for a documented decision point in a technical route. Each branch edge can use `condition: <exact phrase>` from its citation. The decision diamond and its legend remain editable; verify that each labelled branch leads to the stated outcome. Ordinary apparatus components remain device nodes.
* **Steps.** `badge: 1..N` on the nodes of the main flow; numbers must be consecutive and follow the arrows (`STEP_NUMBERING`, `STEP_ORDER`); the numbering is compared with the order of the methods text (`STEP_VS_SOURCE_ORDER`).
* **Flows.** Select `material_flow`, `signal_flow` or `energy_flow` when the cited clause identifies the transfer. Distinct stroke patterns survive grayscale printing. Each rendered typed stream has a row in `stream_register.csv` with its SVG id, endpoints, medium and evidence anchors. Use `precedes` for sequence, `association` for attachment. See [worked examples](references/domain-guide.md).
* **Containers.** `container` groups draw a box around devices that sit in one zone (`Heated zone (450 °C)`); sibling containers are separated, never interleaved.
* **Conditions in labels** (`450 °C`, `50 mL/min`, `5 mg`, `200 µm`) are checked number-by-number against the cited text; a unit must appear next to the number in the source.
* **Start and end.** A route needs an input and an output node (`FLOW_NO_START_OR_END`); a node nothing touches is `FLOW_ISOLATED`.
* **Kinds.** `device` (grey), `material` / `input` / `output` (teal), `process` / `step` (green), `result` (orange).
* A figure is `kind: apparatus` (left-to-right) or `kind: route` (left-to-right with numbered steps); `mode: tb` in the figure block draws it top-down.

## Editing
* **Own figure**: resend the blocks that change (`=== node a` ... or `=== drop a`); add `reason:` to the block. `figctl.py diff` shows the element ids added / removed / changed; unchanged elements keep geometry, text and source anchors.
* **An SVG that came with the task** is the source: `figctl.py inventory` lists elements, `figctl.py edit` applies `=== edit` blocks (set_text, set_attr, recolor, move, delete, add_text) **in place**, refuses an edit that invents a number, and `make` proves the rest is byte-identical (`edit_record.md`: leaf elements untouched).

## Outputs
`figure.svg` `figure.png` `figure.pdf` (+ `figure.tiff` / `.eps` only when the work order asks) `figure.source.json` `source_map.json|md` `datamap.csv|json` (charts) `edit_record.json|md` `issues.json` `change_log.md` `result.json`.
`status`: `success` only if nothing failed and the figure is not a draft; `partial` (reasons in `exceptions`); `failed` (no figure); `cannot_determine` (no readable source).

## Exceptions to report, never hide
a draft not yet replaced - elements left out because verification failed - generic labels - warnings not acknowledged - values computed (mean of listed rows) - cells not drawn (empty / non-numeric) - fonts missing or substituted - EPS / CMYK limits - print size too small - parser warnings. All land in `result.json` -> `exceptions`.

## Dependencies
Python 3.9+, `pymupdf`, `Pillow`, `lxml`, `numpy` (optional: `openpyxl` for XLSX, OCR for scanned PDFs, LibreOffice / rsvg-convert / inkscape only to export an SVG that came with the task). `figctl.py probe` reports what exists. A Latin font file (Arial, Liberation Sans or DejaVu) is needed; a CJK font for Chinese labels.

## Examples and honesty notes
`examples/` has an invented source, the spec, the failure-path spec, and the real outputs of that run (an example, not an organiser case, not a score). `README.md` lists what was tested and what was not.
