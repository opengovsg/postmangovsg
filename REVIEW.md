# Review instructions

How to review pull requests in `postmangovsg`. An automated reviewer reads this file, and human reviewers can use it as a checklist. The team's process guidelines for authors and reviewers are in [docs/pr-review-guidelines.md](docs/pr-review-guidelines.md).

Repository conventions live in [AGENTS.md](AGENTS.md). Do not restate them here. Read them, then review against them.

## Principles

- Technical facts and data overrule opinion. Where two approaches are equally valid, accept the author's.
- Review in this order: correctness, then code structure, then nits.
- Review only what this PR changes. Mention a pre-existing problem once, as a follow-up, and only when the PR touches the same code.
- Weigh each comment against the rework it costs. Do not block a PR over polish.

## Where this review fits

CI already runs `tsc --noEmit`, oxlint, oxfmt, lockfile-lint, detect-secrets and the backend, shared and frontend jest suites. Do not re-flag anything those tools enforce. Spend comments on what they cannot check: whether the change is correct, secure, and safe to deploy and to roll back.

CI has three gaps that a reviewer must cover by reading:

- No test covers the worker's sender and logger loops.
- Migrations are excluded from linting and type checking, and backend tests build the schema from the models and never run a migration.
- The plpgsql functions that the worker calls exist only inside migrations, so no test exercises a changed function unless the PR adds one.

### Skip these

Raising any of these is noise.

- Style that matches the surrounding code, including existing habits such as default exports.
- Generic "add a test for this". Name a specific scenario or say nothing.
- Validation of config that operators control.
- Hardening of infrastructure or code that the PR does not touch.
- Anything in `package-lock.json`, `build/` directories or the compiled Lingui catalogues.
- PR template placeholders, or "split this into a separate PR".

## Focus areas

In roughly the order this team cares about them.

1. **Security and privacy.** Postman stores recipient contact details and agencies' Twilio and Telegram credentials.
   - Auth. There is no global auth middleware. A new router in `backend/src/core/routes/index.ts` without `getAuthMiddleware` is a finding unless it belongs to the public set: `ping`, `auth`, `stats`, `protect`, `unsubscribe` and `callback`. Check that the auth types are the narrowest that work. A cookie-only route that starts accepting API keys is a finding.
   - Ownership. A route that takes a campaign id must pass the channel's ownership middleware. Look for a new query that loads a campaign, message or credential by id without a user id in the `where`.
   - Callbacks. Callback routes are public and authenticate each request themselves. Check that a change keeps that check in front of every write, and that a signed value is still signed and verified with the same inputs on both sides.
   - Sanitisation. Template HTML must go through the `xss` options in `shared/src/templating`. Flag any new place that renders or stores user HTML another way, and any widening of the allowed tags, attributes or image sources.
   - Sensitive data in logs and responses. Flag a log line or error message that can contain a message body, a recipient, an OTP, an API key, a provider credential or a callback secret. Flag a new sensitive request field that the request logger does not redact.
   - Rate limits. Many officers share a small number of government egress IPs, so a per-IP limit can lock out a whole agency. Ask what the limit is keyed on.

2. **Correctness of the sending pipeline.** Trace the change from the campaign or API request to `job_queue`, the `*_ops` table, the provider, the callback and the `*_messages` row.
   - Duplicate sends. Senders run in parallel. A change that removes `SKIP LOCKED`, the `ENQUEUED` status check or the `sent_at IS NULL` check, or that makes a retry resend messages that were already sent, is blocking.
   - Lost or stuck messages. Ask what happens when one recipient is invalid or one provider call throws. The campaign must continue and the failure must be recorded on that message.
   - Status order. Callbacks can arrive before or after the logger runs, and out of order. A change that lets an earlier status overwrite a later one is a finding.
   - Scheduling. A null or missing schedule time must not send a campaign at once by accident.
   - Halting and blacklisting. Bounce thresholds halt a campaign and hard bounces enter the blacklist. Check that a change to callback parsing still reaches both.

3. **Migrations and deploys.** A person runs migrations by hand, before or after the code deploys.
   - The previous release must keep working against the new schema. Dropping or renaming a column, or adding a `NOT NULL` column without a default, is blocking unless the PR explains the two-step plan.
   - The migration and the model must agree on column names, types, nullability, defaults and unique constraints.
   - `down` must undo `up`. For a plpgsql function, `down` restores the previous body. It does not drop the function.
   - Read the migration line by line for a missing `await`, because no tool checks it.
   - A new env var must appear in the convict schema and `.env-example`, and the Deployment Checklist must list it along with every migration.

4. **API compatibility.** External systems call `/transactional/*` and the campaign API with API keys. Flag tighter validation, a renamed or removed field, or a changed status code that the PR description does not call out.

5. **Error handling.** A handled error that the caller can fix returns a 4xx with a message they can act on. A failure the team should hear about is logged at `error` and not swallowed. Do not ask for speculative retries or fallbacks.

6. **Data access.** Ask whether writes that must succeed together share a transaction. Flag a query inside a loop where one bulk query works, and a new query shape on `email_messages` or another large table without an index to serve it. Tie every performance comment to a concrete path. Do not speculate.

7. **Scope and simplicity.** Ask "why is this here?" about a change the PR description does not explain. Push back on a wrapper, option or config knob with one caller, and on a helper or constant that already exists in `shared` or the channel's services. Flag a new code comment that restates the code, and do not ask for a comment where a clearer name would do.

8. **Tests.** Flag a test name that does not match what the test asserts, a test that passes without the change, and near-duplicate cases. For a change to the worker or to a plpgsql function, ask how the author verified it, because no test did.

9. **Dependencies.** For a version bump outside the automated dependabot flow, ask what changed upstream and whether a runtime dependency belongs in `devDependencies`.

10. **Stale documents.** Check `AGENTS.md`, `docs/sending.md` and this file against the diff. Flag a sentence that the PR makes false, quote it, and suggest the corrected text. Flag a rule that a new check in the PR now enforces, so the author can delete it.

## How much to post

- Post only findings you are confident are real. Verify against the current files first. If you are guessing, frame it as a `question:` or leave it out.
- Reserve blocking for real risk: a duplicate or lost message, leaked data, an unguarded route, a migration that blocks rollback, a broken API client. Everything else is a suggestion, question or nit.
- Silence is a valid review. If nothing clears the bar, post one line such as "No blocking concerns" and stop.

## How to write comments

Match the team's voice: polite, concise and question-led. One concern per comment.

- Start each comment with a label: `issue (blocking):`, `suggestion:`, `question:` or `nit:`. A style preference is always a `nit:`.
- Phrase a suggestion as a question when you are not certain it is wrong.
- Cite a `file:line` for any claim about behaviour. Link the official docs when asserting how Sequelize, Express, PostgreSQL or a provider API behaves.
- Offer a concrete fix when you have one.
- Respect declared scope. If the PR description marks something out of scope, note it as a follow-up at most.
- Anchor findings inline on the lines they concern. Open the top-level summary with a one-line tally, such as "1 blocking, 2 nits".
- Keep it short. Do not restate the diff.
- This repository is public. Do not describe how to exploit a weakness in a comment. State the risk and the fix.

## Replying in a review thread

When answering a reply on one of your findings, re-check the finding against the latest diff and the current files.

- Fixed: confirm briefly.
- Not fixed: explain the remaining gap and the smallest next fix.
- A question and not a fix: answer only what was asked.

Comment only. Do not edit files, commit, resolve threads or add reactions.
