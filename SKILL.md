---
name: pablo-blockpad-docs
description: Reference notes on computational engineering documents in Blockpad (.bpad) format — units-aware equations, live formulas, engineering calc sheets. Use when the user wants to generate calculation sheets with live recomputation, equations in math-block style, or convert a hand/PDF calculation into a live document. The full implementation lives in the cloned repo at C:\Users\Usuario\pablo-repos\repos-externos\blockpad-documents-skill — read SKILL.md, references/ and assets/ there for templates.
version: 1.0.0
author: ported-from AHMalik2000/blockpad-documents-skill (MIT)
license: MIT
platforms: [windows, macos, linux]
tags: [calculation, engineering-document, blockpad, units-aware, equation]
---

# Blockpad Documents — Methodology Reference

## What this is

A reference skill that captures the methodology from `AHMalik2000/blockpad-documents-skill`: creating live, units-aware calculation documents in Blockpad format. Blockpad must be installed locally — see https://blockpad.net.

## When to use this skill

- User wants a **calculation sheet** with live recomputation when inputs change.
- User uploads a hand/PDF/Word calculation and wants it converted into a recomputable `.bpad` file.
- User wants to author named inputs, equations, table-formulas, drawings with dimension labels.
- User mentions: "Blockpad", ".bpad", "calculadora con unidades", "ecuaciones recomputables", "live calculation".

## Methodology to apply

Whether you actually produce a .bpad file or generate Markdown/PDF, follow these principles borrowed from Blockpad:

1. **Named inputs at the top** — every variable has a name and an explicit unit (`P_input`, `V_supply`, not `P, V,`).
2. **Equations use `formula="..."` math-block syntax** with consistent LaTeX-like notation.
3. **Cross-references**: when a section uses a value, reference it by name (`using P_input from §2.1`) rather than copying digits.
4. **Demand/capacity checks**: every final design includes a check `demand ≤ capacity` with margin.
5. **Tables** are first-class: columns may have live formulas (e.g., `column_E = column_C * column_D`).
6. **Headers, footers, page numbering**: same as any technical report.
7. **Units consistency**: never mix `kW` and `W` without conversion; SI base units in equations.
8. **Greek letters and symbols** should be Unicode (π not pi) for readability; multi-character escapes break.
9. **Manual `2*pi` on `rpm`/`Hz` is an anti-pattern** — use the implicit 2π from angular frequency units.
10. **Non-breaking spaces** around `≤`, `≥`, units, etc., for clean PDF rendering.

## Reference files

The original repo at `C:\Users\Usuario\pablo-repos\repos-externos\blockpad-documents-skill\` has:

- `references/document-structure.md` — document skeleton, headings, page setup, XML escaping
- `references/equations-units.md` — units discipline, math-block syntax, named values
- `references/tables-spreadsheets.md` — table and spreadsheet conventions
- `references/drawings.md` — 2D primitives and dimension labels
- `references/solver-scripts.md` — solver sections, step-by-step
- `references/conversion.md` — converting existing PDFs/Word/fotos to .bpad
- `assets/template.bpad` — polished starter template
- `scripts/validate_bpad.py` — XML and schema validator

If the user wants to actually create a `.bpad` file, the template at `assets/template.bpad` is a useful starting point.

## This is methodology, not a generator

This skill does NOT generate .bpad files. It captures the *principles* that make calculation documents professional, so you can apply them when generating any kind of technical document (Markdown, PDF via reportlab, LaTeX, etc.).
