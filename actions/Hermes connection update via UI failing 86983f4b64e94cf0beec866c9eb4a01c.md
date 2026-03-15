# Hermes connection update via UI failing

Feedback Type: Bug
Reporter: Sidharth, Ajit Kumar Satpathy
Severity: High
Sprint: 191
Status: Testing
Ticket Link: https://thevetted.atlassian.net/browse/OS3-6863

Hermes Connection UI - Update flow. Hermes connection Update using UI is not functioning.

### Summary from Sayari / Hermes connection thread

- During initial creation of a Hermes (Sayari) connection, a value was added to one of the auth properties (for example, `grant_type` or credentials).
- When the user manually clears this value in the UI and clicks **Update**, the backend does not clear it, so the old value remains.
- There is currently no way to delete the connection from the UI, so the workaround is to create a new connection when a field was set by mistake.
- Front-end is sending an empty string for `grant_type`, but Hermes still persists a value (displayed as dots), which implies empty-string updates do not overwrite the stored secret.
- As a result, users can edit credentials but cannot truly clear them; sending unintended extra credentials is effectively the same as sending incorrect credentials.
- Expected behavior: when the user passes an empty string, the backend should clear that value (or treat it as a delete) instead of only updating the UI.
- Aman acknowledged this gap from the thread and noted it for follow-up.