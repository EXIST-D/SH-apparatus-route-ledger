# Real transcript of the example run (invented material; commands run in order; times and temp paths vary)

## $ figctl.py prepare

```
== TASK ==
EXAMPLE task (fictional): draw the figure described by the source material.


WORKORDER (raw; it wins over everything here):
{"workorder": "apparatus_and_technical_route", "note": "EXAMPLE work order written by the skill author; the real figure-workorder.json of a case has its own fields"}

case.json:
{"case_id": "EX-APPARATUS", "kind": "example-fictional-NOT-A-CASE", "output_contract": ["case_id", "status", "editable_source", "export_artifact", "content_map", "compliance_checks", "exceptions"]}

KIND: apparatus (workorder/case text: 'apparatus').  change with: figctl mode kind=<schematic|pathway|apparatus|route|chart|abstract>
export constraints found: {"formats": []}
(sources indexed in 0s)

text sources: source.txt
  E001  Fictional example for tests only (not a real paper).
  E002  Nitrogen carrier gas from a gas cylinder passes through a mass flow controller (MFC) at 50 mL/min into a quart
  E003  Samples were first dried at 60 °C for 12 h, then ground and sieved to 200 µm. The sieved powder was weighed (5

(no auto-draft: no unambiguous two-entity relation sentence found)

NEXT: read what matters (`figctl read E012 fig:2 D:table`), then submit the figure as blocks:  figctl spec <<'EOF' ... EOF   (see SKILL.md: block format).  Then `figctl make`.
[elapsed 0s of 900]
```

## $ figctl.py spec  < blocks

```
figure: font, kind, title, width_mm
  group gas added
  group furnace added
  node cyl added
  node mfc added
  node chamber added
  node tc added
  node trap added
  node ms added
  node pc added
  edge f1 added
  edge f2 added
  edge f3 added
  edge f4 added
  edge f5 added
  edge m1 added
figure built [draw]: canvas 1249x358 | 7 nodes, 6 edges, 2 groups, 0 charts, 0 panels | saved as v001
  warn  RELATION_NOT_STATED        edge m1 - the sentence names both endpoints but no relation verb (The chamber is heated to 450 °C by a tube furnace and the temperature is monitor): check that 'association' is really what the source says
  warn  SMALL_TEXT_AT_PRINT_SIZE   png - smallest text is 4.9 pt at 180 mm width (minimum 6 pt): it reaches 6 pt only at <= 220 mm width - shrink the canvas / use fewer panels per row, raise the font sizes, or print wider
  (2 warning(s) acknowledged with `ack:`)
  -> 0 error(s), 2 open warning(s).  files in /tmp/example/out
[elapsed 0s of 900]
```

## $ figctl.py make

```
figure built [draw]: canvas 1249x358 | 7 nodes, 6 edges, 2 groups, 0 charts, 0 panels
  warn  RELATION_NOT_STATED        edge m1 - the sentence names both endpoints but no relation verb (The chamber is heated to 450 °C by a tube furnace and the temperature is monitor): check that 'association' is really what the source says
  warn  SMALL_TEXT_AT_PRINT_SIZE   png - smallest text is 4.9 pt at 180 mm width (minimum 6 pt): it reaches 6 pt only at <= 220 mm width - shrink the canvas / use fewer panels per row, raise the font sizes, or print wider
  (2 warning(s) acknowledged with `ack:`)
  -> 0 error(s), 2 open warning(s).  files in /tmp/example/out

result.json status: success
  [pass] source_grounding: no problem found
  [warn] relation_type_and_direction: RELATION_NOT_STATED: the sentence names both endpoints but no relation verb (The chamber is heated to 450 °C by a tube furnace and 
  [pass] numbers_units_provenance: no problem found
  [pass] data_mapping_readback: no problem found
  [pass] layout_and_text_fit: no problem found
  [warn] contrast_and_print_size: SMALL_TEXT_AT_PRINT_SIZE: smallest text is 4.9 pt at 180 mm width (minimum 6 pt): it reaches 6 pt only at <= 220 mm width - shrink the c
  [pass] png_export: no problem found
  [pass] pdf_export: no problem found
  [pass] editable_svg: no problem found
  [pass] fonts: no problem found
  [pass] legend_present: 3 legend item(s), built from what is drawn
  [pass] deterministic_rebuild: rebuilding from the saved spec gives the identical SVG
  [pass] edit_record_present: edit_record.json / .md list every version with its element-level diff
  [pass] png_facts: [3904, 1120] px at 300 dpi, ink 14.0%, min text 4.9 pt at print width
  [pass] pdf_facts: 1 page, [937.0, 268.8] pt, fonts embedded: Arial Bold.ttf, Arial.ttf, 20/20 labels selectable
exceptions (2):
  - [warn RELATION_NOT_STATED] edge m1: the sentence names both endpoints but no relation verb (The chamber is heated to 450 °C by a tube furnace and the temperature is monitor): check that 'association' is really what the s
  - [warn SMALL_TEXT_AT_PRINT_SIZE] png: smallest text is 4.9 pt at 180 mm width (minimum 6 pt): it reaches 6 pt only at <= 220 mm width - shrink the canvas / use fewer panels per row, raise the font sizes, or print wider
[elapsed 1s of 900]
```

## $ figctl.py spec --label invented element on purpose  < blocks

```
node zz added
  edge zze added
figure built [draw]: canvas 1249x358 | 8 nodes, 7 edges, 2 groups, 0 charts, 0 panels | 2 NOT drawn (failed verification) | saved as v002
  ERROR NODE_NOT_IN_SOURCE         node zz - 'Zzzq9 valve' (or its aliases) does not occur in the cited text: fix the label, the alias list or the anchor
  ERROR EDGE_NOT_IN_SOURCE         edge zze - the cited text does not mention 'Zzzq9 valve': the relation cannot come from it
  warn  RELATION_NOT_STATED        edge m1 - the sentence names both endpoints but no relation verb (The chamber is heated to 450 °C by a tube furnace and the temperature is monitor): check that 'association' is really what the source says
  warn  SMALL_TEXT_AT_PRINT_SIZE   png - smallest text is 4.9 pt at 180 mm width (minimum 6 pt): it reaches 6 pt only at <= 220 mm width - shrink the canvas / use fewer panels per row, raise the font sizes, or print wider
  (2 warning(s) acknowledged with `ack:`)
  -> 2 error(s), 2 open warning(s).  files in /tmp/example/out
[elapsed 2s of 900]
```

## $ figctl.py rollback --to v001

```
figure built [draw]: canvas 1249x358 | 7 nodes, 6 edges, 2 groups, 0 charts, 0 panels | saved as v003
  warn  RELATION_NOT_STATED        edge m1 - the sentence names both endpoints but no relation verb (The chamber is heated to 450 °C by a tube furnace and the temperature is monitor): check that 'association' is really what the source says
  warn  SMALL_TEXT_AT_PRINT_SIZE   png - smallest text is 4.9 pt at 180 mm width (minimum 6 pt): it reaches 6 pt only at <= 220 mm width - shrink the canvas / use fewer panels per row, raise the font sizes, or print wider
  (2 warning(s) acknowledged with `ack:`)
  -> 0 error(s), 2 open warning(s).  files in /tmp/example/out
```

## $ figctl.py make

```
figure built [draw]: canvas 1249x358 | 7 nodes, 6 edges, 2 groups, 0 charts, 0 panels
  warn  RELATION_NOT_STATED        edge m1 - the sentence names both endpoints but no relation verb (The chamber is heated to 450 °C by a tube furnace and the temperature is monitor): check that 'association' is really what the source says
  warn  SMALL_TEXT_AT_PRINT_SIZE   png - smallest text is 4.9 pt at 180 mm width (minimum 6 pt): it reaches 6 pt only at <= 220 mm width - shrink the canvas / use fewer panels per row, raise the font sizes, or print wider
  (2 warning(s) acknowledged with `ack:`)
  -> 0 error(s), 2 open warning(s).  files in /tmp/example/out

result.json status: success
  [pass] source_grounding: no problem found
  [warn] relation_type_and_direction: RELATION_NOT_STATED: the sentence names both endpoints but no relation verb (The chamber is heated to 450 °C by a tube furnace and 
  [pass] numbers_units_provenance: no problem found
  [pass] data_mapping_readback: no problem found
  [pass] layout_and_text_fit: no problem found
  [warn] contrast_and_print_size: SMALL_TEXT_AT_PRINT_SIZE: smallest text is 4.9 pt at 180 mm width (minimum 6 pt): it reaches 6 pt only at <= 220 mm width - shrink the c
  [pass] png_export: no problem found
  [pass] pdf_export: no problem found
  [pass] editable_svg: no problem found
  [pass] fonts: no problem found
  [pass] legend_present: 3 legend item(s), built from what is drawn
  [pass] deterministic_rebuild: rebuilding from the saved spec gives the identical SVG
  [pass] edit_record_present: edit_record.json / .md list every version with its element-level diff
  [pass] png_facts: [3904, 1120] px at 300 dpi, ink 14.0%, min text 4.9 pt at print width
  [pass] pdf_facts: 1 page, [937.0, 268.8] pt, fonts embedded: Arial Bold.ttf, Arial.ttf, 20/20 labels selectable
exceptions (2):
  - [warn RELATION_NOT_STATED] edge m1: the sentence names both endpoints but no relation verb (The chamber is heated to 450 °C by a tube furnace and the temperature is monitor): check that 'association' is really what the s
  - [warn SMALL_TEXT_AT_PRINT_SIZE] png: smallest text is 4.9 pt at 180 mm width (minimum 6 pt): it reaches 6 pt only at <= 220 mm width - shrink the canvas / use fewer panels per row, raise the font sizes, or print wider
[elapsed 3s of 900]
```
