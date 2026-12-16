# Decisions

Started 2026-12-14. Earlier design choices live in `WRITEUP.md` and in code comments; decisions from here on are rows in this file. Never edit an existing row: add the next one.

## D-1 · 2026-12-14 · Accepted risk: one shared staff passcode, with no per-host accounts and no second factor (owner decision, 2026-12-08)

Staff reach `/host` with one shared `STAFF_PASSCODE` (`apps/web/lib/staff-auth.ts`). There are no per-host accounts, so there is no MFA and no record of which host acted.

Why: a host-stand tablet should not need a per-host login, and the restaurant and every guest are invented (`docs/DEMO.md`). The deployed site also sits behind the demo password.

Revisit if real guests' details go in, or the venue needs to know which host did what. The fix then is per-staff accounts with a second factor for the owner.

## D-2 · 2026-12-14 · Accepted risk: the staff cookie is revoked only by rotating the passcode (owner decision, 2026-12-08)

The staff cookie is a salted digest of the passcode and lasts 30 days. Every device holds the same value, and there is no server-side session to revoke. Signing out one tablet means rotating `STAFF_PASSCODE`, which signs out every tablet. A copied cookie works until then.

Why: the same as D-1. Fewer moving parts: no session table, no expiry sweep, no second secret. A tablet rebooted overnight comes back signed in.

Revisit with D-1, or the first time a single device has to be signed out alone. The fix then is a session table (a random id stored hashed, with expiry and revoke) checked in middleware, keeping the passcode as the login step.
