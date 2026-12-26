# Saanjh Community Health: governance and cleaning

**Result:** 2,669 raw rows minus 30 exact duplicates and 12 second versions = 2,627 clean rows.

## Files
- `data/saanjh_visits_clean.csv`: de-identified (pseudonymised) dataset
- `notebooks/01_governance_cleaning.ipynb`: all cleaning rules and checks
- `data_dictionary_privacy.xlsx`: privacy class, decision and justification
- `exception_log.xlsx`: rule counts, exception log, record-level changes
- `privacy_checklist.md`

The raw file is deliberately not included: it holds pincodes and identifying notes. To rerun, place it in `data/`.

## Method
Read everything as text, remove duplicates, validate, convert units by written rules, blank impossible values, then drop or generalise identifying fields. No clinical value was filled by guessing. `dq_flags` marks rows needing care.

## Limits and open questions for the clinic
- HbA1c values of 61 to 98 were divided by 10 (assumed missing decimal). They could be IFCC mmol/mol readings.
- 9 patient codes have conflicting sex.
- 12 visits have conflicting medicine counts.
- Small groups remain, so the file is not anonymous (see the Justification sheet).
