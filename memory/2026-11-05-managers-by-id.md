# Manager emails: managers are found by Employee API id, not by name

2026-11-05 · dev-c · merged with dev-a's 2026-11-08 note · verified against the code 2026-12-10

Since IPR-4126 the Employee API returns `managerId` and `hrManagerId`. It matches the manager's name to an employee itself and leaves the id empty when the name is ambiguous. LeoHR works with ids only:

- `ManagerId` / `HrManagerId` go `EmployeeJson` → `ApiEmployee` → `EmployeeRef`.
- `EmailService` resolves the HR manager, the project manager and their managers with `IEmployeeLookup.GetByIdAsync`, which returns **active people only**. No id, or a manager who has left → that recipient is dropped with a warning (`Email {TemplateId} for employee {EmployeeId} is sent without {Role}`). If no To recipient is left, the send fails with 400.
- Namesakes: an ambiguous name gives an empty id, so LeoHR has no "exactly one match" check of its own.
- The name lookups (`GetEmailsByFullNamesAsync`, `GetActiveByFullNameAsync`) are gone; don't bring them back. Names are kept only for display, filters and the promotion's `HrManager` snapshot.

Why: with name matching, a renamed manager or a namesake made emails go out without them.

Known gap, accepted for now: a renamed manager can still be missed, because the HR spreadsheet behind the Employee API keeps the old name, so the API can't match it to an id.

The 2026-11-08 note said leavers still resolve and still get the email. That was wrong: `EmployeeLookup.GetByIdAsync` filters on `Active`.
