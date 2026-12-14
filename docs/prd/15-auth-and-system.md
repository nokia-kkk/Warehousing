# 15 — Authentication, roles, system and settings

> Part of the Warehouse PRD v1.1 (includes the v1.1 appendix on login, recovery and permissions).

## 7.8 Login and users
**Decision:** username + password login with a server-side session cookie. OTP login via Telegram or email is **not part of the core** because it needs internet, which contradicts offline-first; it may be added later as an optional online method. Accounts are created only by the manager; there is no public sign-up.

| ID | Requirement | Priority |
|---|---|---|
| FR-AUT-01 | First-run setup: create the manager account with username and password | Must |
| FR-AUT-02 | Login with username and password; session via HttpOnly cookie; "remember me" (about 30 days) | Must |
| FR-AUT-03 | Strongly hashed passwords, minimum password rules, change password, temporary lockout after repeated failures | Must |
| FR-AUT-04 | Logout and terminate all sessions | Should |
| FR-AUT-05 | Permission-based access model from the start; the manager can add a staff user from the UI | Should |
| FR-AUT-06 | Record the user on every movement and invoice; activity log (login, reversal, import, settings change) | Must |
| FR-AUT-07 | **Recovery codes:** at first-run, 8 one-time codes are shown once to print or save; stored hashed. One code allows setting a new password | Must |
| FR-AUT-08 | **Local password reset:** a command or executable `reset-password` runnable only on the machine itself (for lost recovery codes); revokes all sessions and is logged | Must |
| FR-AUT-09 | Manager resets a staff password: a temporary password is generated and must be changed at next login | Must |
| FR-AUT-10 | After any reset or password change, all previous sessions of that user are revoked and the event is logged | Must |
| FR-AUT-11 | Failed login and recovery attempts are rate limited (lockout with increasing delay) | Must |
| FR-AUT-12 | Optional OTP login via Telegram or email, only when online (outside v1) | Could |

**Cookie details:** HttpOnly, `SameSite=Lax`; the `Secure` flag is set only when the app is served over HTTPS (it stays off on `localhost` and plain-HTTP LAN, otherwise the browser rejects the cookie). The session is stored server-side; "remember me" keeps it up to 30 days.

## Permission matrix
Enforced on the server, not only by hiding buttons.
| Action | Manager | Staff |
|---|---|---|
| View products, stock, movements | yes | yes |
| Create and edit products and variants | yes | yes |
| **Archive** product, variant, category, attribute | yes | **no** |
| Record entries and exits (quick and batch) | yes | yes |
| Adjust stock (reason mandatory) | yes | yes |
| Reverse a movement | yes | no |
| Create and confirm invoices | yes | yes |
| Cancel a confirmed invoice | yes | no |
| Create and edit suppliers | yes | yes |
| Archive a supplier | yes | no |
| See purchase price, stock value and profit | yes | configurable (default: no) |
| Import | yes | no |
| Settings, users, backup, reset others' passwords | yes | no |

## 7.9 Settings, backup and running
| ID | Requirement | Priority |
|---|---|---|
| FR-SYS-01 | Shop settings: name, logo, address and phone (invoice header), invoice number format | Must |
| FR-SYS-02 | Default threshold, digit style (Persian or Latin), theme (light, dark, follow system) | Must |
| FR-SYS-03 | Automatic backup on app close and daily, into a user-chosen folder (USB or second disk), keeping the last N copies | Must |
| FR-SYS-04 | "Back up now" and "Restore from backup" buttons (a safety backup is taken before restore) | Must |
| FR-SYS-05 | Health check: stored stock vs sum of movements, with a warning in settings | Should |
| FR-SYS-06 | Start with one script, auto-open the browser, show the address | Must |
| FR-SYS-07 | Access from the local network (optional, off by default) | Could |
| FR-SYS-08 | Separate command to generate seed data for the public demo | Should |
