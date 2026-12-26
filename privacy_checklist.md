# De-identification checklist (practice)

A learning checklist inspired by common de-identification practice (for example the DPDP Act 2023 in India and the HIPAA Safe Harbor list). It is not legal advice.

## Direct identifiers

- [x] No names, phone numbers, e-mail addresses, ID numbers or addresses anywhere, including free text. (notes column removed)
- [ ] patient_key cannot be reversed by the analytics team. (NOT VERIFIED: confirm key creation and storage with the clinic)

## Quasi-identifiers

- [x] Home pincode removed or generalised to district. (removed)
- [x] Ages 90 and over grouped as "90+". (90+ band)
- [x] Rare combinations (for example one patient of a given sex and age in a district) checked. (checked; small groups remain (see Justification))

## Clinical values

- [x] Unit conversions are documented and reversible. (rules in notebook, originals in log)
- [x] No missing clinical value was filled with a guess.
- [x] Impossible values are blank and logged. (see exception log)

## Sharing

- [x] Only the columns needed for the question are shared. (review payer and visit_id before sharing for a narrower question)
- [x] The justification explains who could still re-link records.
