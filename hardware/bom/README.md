# BOM Specification — Processing Guide

This folder stores the board Bill of Materials as a formatted specification file.
Canonical example: [`can-fd-logger-rev1.0-specification.xlsx`](can-fd-logger-rev1.0-specification.xlsx).

Use this guide to process a new raw BOM export into the project specification format
(new board revision, added/removed parts, DNP changes).

## Input

- A raw BOM export (xlsx) from the PCB tool with exactly four columns:
  `Ref Designator`, `QTY`, `Value`, `Part Number`.
  For Rev1.0 the source was the Allegro export `can-fd-logger-rev1.0-bom.xlsx`
  from the PCB project's `Output/bom/` folder.
- Everything needed (part identity, package size) must be derivable from the
  export itself — do not pull data from PCB project files.
- The raw export carries no DNP flag. The list of DNP parts is provided by the
  owner; those rows are moved to the DNP table (see below).

## Output

- Same revision → rebuild the existing file (overwrite).
- New revision → a new file `hardware/bom/<board>-rev<version>-specification.xlsx`;
  the previous revision's file stays.
- Single sheet named `Specification`.

## Template layout

| Row | Content |
|---|---|
| 1 | Title, merged across A1:D1, centered (horizontal + vertical), row height 24.75 — `<BOARD NAME> Rev<X.Y> Specification` (e.g. `CAN-FD-LOGGER Rev1.0 Specification`) |
| 2 | Column headers (bold): `Ref Designator` \| `QTY` \| `Value` \| `Part Number` |
| 3 … n | Main data rows, ordered per the rules below |
| n+1 | Empty separator row (default formatting, no borders) |
| n+2 | `DNP` label, merged across the four columns, centered (horizontal + vertical), row height 20.25 |
| n+3 … | DNP table: the same header row (bold) + DNP rows (may be zero) |

Formatting:

- Column widths: A ≈ 46.7, B ≈ 6.7, C ≈ 12.7, D ≈ 30.7.
- Font: **GOST type B**, 11 pt, on all cells of the title, headers, data rows,
  the DNP label and the DNP header (the font must be installed on the machine —
  `gost.TTF`, family name "GOST type B").
- Thin borders on all four sides of every cell of both tables (the empty
  separator row stays default).
- `QTY` values: centered horizontally.
- The DNP section is **always** present, even when there are no DNP parts.

## Row ordering rules

1. **Component type** = the prefix of the Ref Designator. Types appear in
   alphabetical order (current set: `C, CR, D, FB, J, L, P, Q, R, SW, U, X`;
   new prefixes are inserted alphabetically). One type per group — types are
   never mixed.
2. **Package size** (within a type): extracted from the Part Number. Size groups
   are ascending (0402 → 0603 → 0805 → 1206 → …); parts with no recognizable
   size form the last group of the type.
   - `CAP-<size>-…` / `RES-<size>-…` (0201, 0402, 0603, 0805, 1206, …)
   - Crystal `TSX-3225-…` → 3225
   - Inductors with the size embedded in the model name: `FTC404020…` → 4040,
     `FTC201612…` → 2016
   - No blind "any four digits" matching: model numbers such as
     `RTL8211FI-CG` contain four-digit sequences that are not sizes.
3. **Value** (within a size group): numeric ascending, units normalized
   (pF/nF/µF, R/k/M, Hz/k/MHz, H). Examples:
   `12pF < 56pF < 10nF < 0.1uF < 2.2uF`; `0 < 22 < 1k < 511k < 1M`.
4. **Non-numeric values** (empty, `Micro SD`, `PLD-10`, `PLS-2`, …) come after
   the numeric rows, alphabetical by the value string.
5. **Ties** keep the order of the raw export (stable sort).

## DNP

- DNP parts are listed only in the DNP table at the bottom (same four columns);
  they are removed from the main table.
- The DNP section (label row + header row) is kept in the file at all times,
  even when empty — a standing rule, not a per-revision decision.

## Workflow

1. One-off Python script (Python 3 + openpyxl) in `06-scripts/oneoff/`:
   read the export, apply the ordering rules, write the formatted file.
2. Verify the result with an openpyxl dump (checklist below).
3. Copy the result to `hardware/bom/`.
4. Sync the descriptions: `hardware/README.md` (Contents table and the
   "Specification format" section) and the solution specifications
   (`shield-rev1.0-spec.md`, `sbc-shield-rev1.0-spec.md`) if the parts changed.
5. Commit + push; remove the one-off files (`06-scripts/oneoff/`) afterwards.

## Verification checklist

- [ ] Row count: data rows + title + header + empty row + `DNP` label + DNP header
- [ ] Types in alphabetical order, one type per group
- [ ] Size groups ascending within a type; no-size group last
- [ ] Values numeric ascending within each size group
- [ ] Font GOST type B, 11 pt, on all formatted cells
- [ ] Thin borders on all sides
- [ ] Title and `DNP` label merged across A:D
- [ ] `QTY` centered
- [ ] DNP section present (empty is allowed)
