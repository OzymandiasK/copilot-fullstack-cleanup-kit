---
name: xlsx-report-parity
description: Build and verify golden-master Excel (.xlsx) export tests using openpyxl and syrupy so refactoring never alters exported sheets, values, formulas, or formatting.
disable-model-invocation: true
argument-hint: "<excel export module path>"
---

# Excel Export Parity & Golden-Master Verification

Adapted from Anthropic's public `xlsx` skill principles for local/containerized workflows.

## Goal
Guarantee 100% parity of generated `.xlsx` workbook exports across dead-code removal and refactoring.

## Procedure
1. **Create Deterministic Test Fixture:** Seed an isolated test database (or mocked repository fixture) with anonymized representative data covering baseline rows, user overrides, calculated totals/variances, zero/null edge cases, and a finalized/locked version.
2. **Build a Normalized `openpyxl` Snapshot Dumper** (used with `pytest` + `syrupy`):
   - Extract deterministic workbook state: ordered sheet names, cell coordinates, raw values and formula strings (`data_only=False`), number formats (`cell.number_format`), merged cell ranges, freeze panes, and column widths.
   - Strip volatile ZIP/XML metadata (creation/modification timestamps, author metadata) so diffs are 100% deterministic.
3. **Assert Zero Excel Formula Errors:**
   - Verify no cell contains `#REF!`, `#DIV/0!`, `#VALUE!`, `#NAME?`, `#N/A`, or `#NUM!`.
   - If LibreOffice (`soffice`) is available locally or inside a Podman container, optionally run headless recalculation (`soffice --headless --convert-to xlsx ...`) and inspect `data_only=True` cached values as well; otherwise verify recalculated values once in desktop Excel before committing the golden master.
4. **Red/Green Proof:** Temporarily tweak one cell format or formula by hand, run `pytest` to confirm the golden-master snapshot catches the drift, revert the tweak, and commit the passing test **before** refactoring the export module.
