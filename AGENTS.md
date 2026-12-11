# AGENTS.md

Postman (postman.gov.sg) lets Singapore public officers send templated email, SMS and Telegram messages to many recipients, from the web app or through an API key. It is a government product that holds recipient contact details and agencies' messaging credentials, and a mistake in the sending path reaches the public as a duplicate or missing message. Review conventions for PRs are in [REVIEW.md](REVIEW.md).

README.md and `docs/` are out of date in places. Where they disagree with the code, the code is right.

## Repo shape

This is not an npm workspace. The root `postinstall` runs `npm install` inside `shared`, `backend`, `worker` and `frontend`. `sst` and `e2e` are installed separately.

- `backend`: Express API with Sequelize models. Code is split by channel into `core`, `email`, `sms` and `telegram`.
- `worker`: one process that runs as either a sender or a logger, never both. It has no models. It calls plpgsql functions with raw SQL.
- `shared`: templating, the HTML sanitiser config and vendor clients, imported as `@shared/*`.
- `frontend`: Create React App with react-app-rewired, React contexts, axios services and SCSS modules.
- `sst`: three scheduled Lambdas that send digest emails through Postman's own API. It keeps its own drizzle copy of the tables it reads.
- `archived/` is untracked local scratch. Ignore it.

## Commands

Node is pinned in `.nvmrc`. Run `nvm use` first.

```bash
npm install                 # root, installs every package
npm run dev:services        # postgres and redis in docker
npm run dev                 # shared watch, backend :4000, sender, logger, frontend :3000
npm run lint                # inside a package: tsc --noEmit, oxlint --fix, oxfmt

# backend
cd backend && npm run build && npm run db:migrate
docker-compose -f docker-compose.test.yml up -d
cd backend && npx jest src/path/to/file.test.ts -t "test name"

# frontend
cd frontend && npm run compile
cd frontend && CI=true npm test -- src/path/to/file.test.tsx -t "test name"
```

- `@shared/*` resolves to `shared/src` for type checking and jest, and to `shared/build` at runtime. After editing `shared/`, keep `npm run dev` running or run `npm run build` in `shared/`. Otherwise tests pass while the running backend and worker use the old code.
- `db:migrate` reads its config from `backend/build`, so build the backend first.
- Backend tests need Postgres on 5432 and Redis on 6379. They create tables with `sequelize.sync()` from the models and never run migrations. So the plpgsql functions do not exist in a test database unless the test runs that migration's `up`.
- The frontend needs `npm run compile` before `start` or `test`, because the compiled Lingui catalogues are gitignored. After changing a user-facing string, run `npm run extract` and commit `messages.po`.
- The pre-commit hook needs `pip install detect-secrets==1.2.0`. It also rejects unquoted values in `.env*` files.
- No test covers the worker's sender and logger loops. Verify a change to them by sending a campaign locally or in staging, and say how in the PR description.

## Environment and deploy

- Do not read `.env` files. Config keys, formats and defaults are declared with convict in `backend/src/core/config.ts` and `worker/src/core/config.ts`.
- A new backend or worker env var goes in the convict schema, the package's `.env-example` with a quoted value, and `docs/configure`. Production values live in one AWS secret that the backend and worker share, so say in the PR's Deployment Checklist that it must be added there. Frontend variables are `REACT_APP_*` in `amplify.yml` and `frontend/src/config.ts`.
- Local dev has no mocks. It talks to real SES, S3 and Secrets Manager unless `AWS_ENDPOINT` points at localstack.
- A push to `staging` deploys to staging and a push to `master` deploys to production. PRs target `master`.
- No workflow runs migrations. A person runs them by hand, so list every migration in the Deployment Checklist and write it so that the release before it and the release after it both work against the new schema.

## Database

- A schema change needs both a migration in `backend/src/database/migrations` and the matching model change. Tests only see the model, so a missing or wrong migration passes CI and fails in production.
- Migrations are plain JavaScript and are excluded from linting and type checking. Check every `await` and every column name by hand.
- The plpgsql functions the worker calls, such as `get_next_job`, `enqueue_messages_email` and `log_next_job_email`, exist only inside migrations. To change one, add a new migration that recreates it with `force: true`. Its `down` must restore the previous body, not drop the function.
- Raw SQL returns snake_case columns and JSON keys. Sequelize models use camelCase. Map between them explicitly when a value crosses from one to the other.

## Sending pipeline

Read [docs/sending.md](docs/sending.md) before changing this path. In short: the backend inserts rows into `job_queue`. A sender picks a job, copies its messages into the channel's `*_ops` table, sends them and records the result. A logger copies the results back to `*_messages` and finalises the job. Provider callbacks update `*_messages` directly.

- Senders run in parallel. `FOR UPDATE SKIP LOCKED`, the `status = 'ENQUEUED'` check and the `sent_at IS NULL` check are what stop two senders from sending the same message. Do not weaken them.
- `log_job_*` uses `COALESCE` so that a status already written by a callback wins over the worker's own result. Keep that order, otherwise a delivered message is overwritten as merely sent.
- One bad recipient must not stop a campaign. A send error is recorded on that message's row and the loop moves on.
- Some values are produced in one package and checked in another, and both sides must change in the same PR:
  - The unsubscribe link HMAC is signed in the worker's email sender and verified in the backend's `unsubscriber.service.ts`.
  - The Twilio callback credential is generated in both `worker/src/sms/services/twilio-client.class.ts` and `shared/src/clients/twilio-client.class`, and verified in the backend's `sms-callback.service.ts`.
  - The one.gov.sg login is switched on by `ONE_GOV_SG_CLIENT_ID` in the backend and `REACT_APP_ONE_GOV_SG_ENABLED` in the frontend.

## Rules that apply everywhere

- There is no global auth middleware. Every router mounted in `backend/src/core/routes/index.ts` that is not meant to be public needs `authMiddleware.getAuthMiddleware([...])` with the narrowest set of auth types. Settings and API key management accept cookies only. Transactional routes accept API keys only.
- A route that takes a campaign id must also pass the channel's ownership middleware, such as `isEmailCampaignOwnedByUser`. Authentication alone lets one officer read another officer's campaign.
- User-authored template HTML is sanitised with the `xss` options in `shared/src/templating/xss-options.ts`. The frontend imports the same file. Do not add a second sanitiser or a second copy of the config.
- Never log message bodies, recipients, OTPs, API keys, Twilio or Telegram credentials, or callback secrets, and never return them in an error response. The request logger in `express.loader.ts` redacts a fixed list of fields. A new sensitive field needs a new entry there.
- The transactional API has external clients that cannot be updated in step with a deploy. Do not tighten validation, rename a field or change a status code on `/transactional/*` without saying so in the PR description.
- Return a 4xx for an error the caller caused and can fix. Keep 5xx for failures that should alert the team, and log those before returning.
- Wrap writes that must succeed or fail together in one Sequelize transaction. Prefer one `bulkCreate`, `upsert` or `findCreateFind` over a loop of single queries or a hand-written helper.
- Every changed line should trace to the task. Reviewers on this repo most often ask "why is this here?", so leave unrelated cleanup out and explain a non-obvious change in the PR description.
- Prefer simple code over speculative guards. Validate at trust boundaries: request bodies with celebrate, uploaded CSVs, callbacks. Do not validate config that operators control.
- Reuse before writing. Check `shared/src/utils` and the channel's existing services before adding a helper or a constant that already exists elsewhere.
- Write as few comments as possible. Most code needs none. Make the code say it first, with a clearer name or a smaller function. Keep a comment only when removing it would leave a reader unable to tell what breaks, such as a non-obvious condition, threshold or config choice. Do not restate the code, describe history or leave follow-up notes.
- A test asserts what a caller sees: the response, the stored row, the message sent. Name it after the behaviour in plain words.
- This repository is public. Keep internal links, incident details and people's names out of code, commits and PRs.
- Keep this file and `REVIEW.md` true. Before you open a PR, read both against your diff. If the change makes a sentence false, fix that sentence in the same PR. Changes that usually do: a new package or npm script, a CI job, a new public router, a plpgsql function the worker calls, a step in the sending pipeline, and a value that one package produces and another checks. If the change adds a check that enforces a rule written here, delete the rule.
