> **Attribution:** This is an unofficial community translation of a file by the original author **Jakub Krehel**, from the original repository <https://github.com/jakubkrehel/skills>, under the MIT License. This translation is not affiliated with the author and is not endorsed by them. It was written from the original `reporting.md` keeping every value and format exactly as specified.

# Reporting

The severity ladder and format for a standalone review. `better-interface` replaces both when it orchestrates.

**Severity.** `HIGH` breaks an interaction, as a hover state stuck on touch does. `MEDIUM` is a behavior defect short of a broken interaction, such as scroll chaining, or a visible inconsistency in surfaces or icons. `LOW` is isolated polish.

**Format.** Group findings under the principle each violates, ordered by severity, one row per root cause listing every location it appears in:

| Severity | Location | Before | After | Why |
| --- | --- | --- | --- | --- |

`Location` is `path/to/file:line`. `Why` names the principle and the user impact.

End with `Block` when any `HIGH` remains, `Approve` otherwise, leaving the rest in the table as work to do. Never `Approve` coverage you did not inspect. With nothing to report, state "No actionable UI-polish findings" and report verification.
