# Maintaining device support

Update the support tables in the same milestone as a change in hardware
support, a new test result, a regression or a change of default build.
Do this before handing off work, even if the implementation lives elsewhere.

1. Update the affected rows in [FEATURES.md](FEATURES.md). Use its
   [stage definitions](FEATURES.md#stage-definitions) and local status badges.
   Record the date, exact build or app revision, observed result and remaining
   limit. Add rows for new functions, sensors and SoC blocks.
2. Keep the dated [README](README.md) summary, camera section, default kernel,
   fallback and recovery warnings consistent. On a default change, check
   earlier passes against the new evidence. Reserve **Working** for operations
   demonstrated on the default setup. Keep trials, detection, host tests and
   earlier builds distinct. Record failures until a comparable check passes.
3. Update [STOCK.md](STOCK.md) when a comparison changes. Cite the stock
   source and distinguish advertised modes from measured results. A sensor
   frame, processed photo and stable recording are separate results.
4. For camera changes, update the affected checklist rows and recalculate
   every displayed total and percentage from those rows. Count 1 for a full
   result on the default build, 0.5 for partial or earlier hardware success,
   and 0 for no demonstrated result. Divide by the number of scored rows.
   Explain any change in scope. Processing blocks do not earn extra points.
   Feature coverage cannot establish image quality.

Check links, table rendering and badge references. Keep private logs, media,
firmware, calibration, tuning, identifiers and restricted source out of this
repository. Summarize evidence in your own words. If a table cannot be
updated, identify the affected row and reason in the handoff.
