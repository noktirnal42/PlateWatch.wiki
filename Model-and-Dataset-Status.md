# Model and Dataset Status

The plate-state work covers the 50 states plus Washington, D.C. The current Commons rebuild retained 48 jurisdictions for a grouped train/validation/test split; New Hampshire, North Dakota, and Wyoming were below the minimum-data threshold.

The headless baseline measured 98.2% train, 56.0% validation, and 55.5% test accuracy. The fixed real-photo acceptance set failed: the model did not correctly identify the Massachusetts and Minnesota examples and did not meet the project’s precision/coverage bar. It is not registered and is not wired into evidence decisions.

## Next data work

- collect targeted standard-issue specimens for NH, ND, and WY
- increase weak classes to at least 20 clean examples
- exclude specialty, vanity, disabled, and motorcycle plates unless explicitly labelled
- create a separate owner-approved fleet Review plate-crop holdout
- keep that holdout out of training and tuning
- rerun coverage, overlap, and real-photo acceptance checks before conversion or registry entry

Model weights and local evaluation data are intentionally not committed to GitHub.
