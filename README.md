# TTR Official — Country Archive Build

This package was generated from `serface of ttr dd.xlsx` and the previously confirmed TTR historical archive.

## Data model
- `Historical Record`: periods 1–29.
- `Countries Master`: source data for periods 23–27 only.
- `COUNTRIES MASTER 2`: source data for periods 28–29 only.
- `Official Record`: period 30 onward. No results were supplied for period 30+, so this section is intentionally empty and ready for future data.

The two country sheets are **not alternatives**. Their period ranges are distinct. They are kept as separate source blocks and combined only in the derived totals where the workbook structure supports it. The paired summary columns in `COUNTRIES MASTER 2` are preserved as slot A / slot B because the two subcolumns are not explicitly named in the sheet. Aggregate totals sum both slots without guessing their competition type.

## Important source limitations
- 188 country rows were found in `Countries Master`; 182 country rows were found in `COUNTRIES MASTER 2`.
- Six countries have no row in the newer sheet. This is shown as missing data, not as zero appearances.
- Some fields are blank in the workbook.
- `Tournaments` includes placeholders such as `333`, `50000`, and `70000`; these are preserved verbatim and not interpreted.
- Country names remain in the source language because English translations were not provided in the source workbook.
- No new results have been invented.

## Files
- `data/countries.json`: 188 country profiles with separate period blocks, election, debt, membership fee history, and fixed rewards.
- `data/tournaments.json` and `data/tournament-sheet1.json`: raw tournament tables, kept separate.
- `data/prizes.json`: prize ledger.
- `data/hosts-venues.json`: host and venue records.
- `data/historical/world-cup-champions.json`: confirmed known champions through period 29, with unknown/not-held periods marked.
- `data/audit.json`: extraction scope and caveats.

## Publish
Upload the contents of this folder to the root of the existing `TTR-Official` GitHub repository. Keep `index.html` at the repository root and keep the `data/` and `assets/` folders in place.
