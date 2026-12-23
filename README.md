# property-tracker

## Tax forms

The Tax tab fills the official IRS PDFs in `tax-forms/<year>/`.

- `<form>.pdf` is the final IRS form. `<form>-draft.pdf` is used only while the final one is missing.
- To replace a draft, add the final PDF from irs.gov next to it (for example `tax-forms/2026/f4562.pdf`).
- For a new tax year, add that year's PDFs, check the field names in `taxFormFields`, then add the year to `TAX_FORM_YEARS` and its figures to `TAX_TABLES` in `index.html`.

Wages, filing status and the other income fields are stored only on the device, never in `data.json`.
