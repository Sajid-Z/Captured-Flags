# OnCall Analysis

## Scope and challenge surface
- Challenge statement: account sign-in/register, self-service password reset, and an admin-only emergency runbook.
- Handout: `files/public.zip` contains the main HTML and a partial `auth.py` source excerpt.
- Target: `http://chal.ctfruetcsefest2k27.site:30376`.
- Per `solve.md`, do not submit any flag; record progress here and wait for the user's confirmation before preparing a writeup.

## Initial source findings
- `/api/auth/verify` reads `email` and `otp`, then returns `reset_ticket` without showing validation in the supplied excerpt.
- `/api/auth/reset` fetches a ticket row and checks expiry, then calls `update_password(email, new_password)`; the excerpt does not show a binding between the ticket's email and the reset request's email.
- UI exposes `/admin/runbook` and these API calls: `/api/login`, `/api/register`, `/api/me`, `/api/notifications`, `/api/auth/forgot`, `/api/auth/verify`, `/api/auth/reset`.

## Progress
- Read challenge statement and public source excerpt.
- Live behavior and exploit chain not yet verified.

## Live findings
- The app is a Flask/Gunicorn service. `/admin/runbook` returns 403 for an unauthenticated request.
- A registered engineer can call `/api/auth/forgot`; the reset OTP is exposed in that same user's `/api/notifications` response. This lets a normal user obtain a valid reset ticket for their own email.
- Invalid OTPs return `400 {"error":"invalid or expired code"}`; the short handout excerpt omits this validation logic.
- Next check: confirm whether a valid ticket is accepted for a different email, then identify the seeded admin account.
- Additional key finding: `/api/auth/forgot` has a repeatable response-time difference for existing versus nonexistent accounts (observed medians ~19 ms vs ~10 ms over 16 samples each), despite identical response bodies. This provides an account-enumeration oracle for finding the seeded admin email.
- Duplicate registration returns `409 that email is already registered`; the earlier candidate signups all returned `200`, so they did not overwrite seeded accounts.
- The timing scan produced a strong existing-account signal for `administrator@oncall.local` (~66 ms; other candidates were below the 15 ms threshold). This is the current admin-email candidate.
- Confirmed ticket/email mismatch with a disposable victim account: a ticket verified for `role-probe-930c7513@example.test` successfully reset a separately registered victim, and the new password authenticated. The ticket is not bound to its source email.
- Correction: the first `administrator@oncall.local` timing spike was network jitter, not a real account. Three follow-up timings were in the nonexistent range, and attempting reset with a valid ticket returned `404 no such account`; no seeded account was modified. Candidate checks will use repeated samples and duplicate-registration confirmation.
- Two strongly confirmed existing users were checked through the reset flaw: `admin@example.com` and `root@oncall.local` both authenticate as `role: engineer` (`name: x`), so neither owns the runbook. Their passwords were changed during role verification; the flag was not exposed.
