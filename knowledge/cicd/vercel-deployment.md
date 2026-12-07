# Deploying Node.js and Vite to Vercel

Use this guide when moving a Node.js application with a static frontend, a database, and scheduled work to Vercel. Check the project's configuration and current plan limits before selecting a deployment model.

## Choose the runtime and storage

- Build the Vite frontend and publish its configured output directory. Run backend HTTP handlers as Node.js Functions. Keep the frontend and API on the same origin where possible.
- Use a durable database for updates, history, sessions, and audit logs. Vercel Functions have a read-only filesystem and temporary writable space in `/tmp`. For SQLite workloads, Turso is one option. Verify migration behavior, concurrent updates, and persistence across deployments.
- Run background work through a scheduler calling an authenticated endpoint. Vercel Hobby Cron supports one run per day per job. For hourly captures, an external scheduler such as GitHub Actions can call the endpoint. Make writes idempotent by time slot and account for delayed runs.

References: [Function runtimes](https://vercel.com/docs/functions/runtimes), [Cron usage and pricing](https://vercel.com/docs/cron-jobs/usage-and-pricing), and [Turso integration](https://vercel.com/marketplace/tursocloud/database).

## Add Web Analytics pageview tracking

For Vite and plain React applications, install `@vercel/analytics` in the
frontend workspace and mount `Analytics` from
`@vercel/analytics/react` at the client composition root. Set `mode` explicitly
to `production` for production builds and `development` for local builds.
The React integration starts pageview tracking once and follows browser history
push-state navigation.

This setup tracks page visits and requires no custom-event tracking code. Custom
events, including button-event names and properties, are a separate Pro or
Enterprise feature; do not add `track()` calls unless the deployed project is on
a plan that supports custom events and a product event contract has been
approved.

Enable Web Analytics for the Vercel project, deploy the application, open
production Analytics, and verify page and route panels receive visits. Remove
the package and disable Web Analytics in the Vercel dashboard to stop collection.

References: [Using Web Analytics](https://vercel.com/docs/analytics/using-web-analytics),
[Getting started](https://vercel.com/docs/analytics/quickstart),
[Advanced package configuration](https://vercel.com/docs/analytics/package),
and [Custom events](https://vercel.com/docs/analytics/custom-events).

## Configure production

1. Connect the Git provider and grant the integration access to the intended repository. Import the application root that contains `vercel.json`. For a project that deliberately builds its frontend and API together, verify the preset and root if Vercel detects multiple services.
2. Set the install and build commands, output directory, and runtime version from the repository configuration. Verify the deployed function includes required seed files and any assets it serves. Test routing on the deployed domain, including query strings and static assets.
3. Connect the database to the intended environment. Store credentials as sensitive server-side variables. Keep production credentials out of preview builds and client-side variables. Redeploy after changing environment variables so the new deployment receives them.
4. Determine the production origin from an explicit setting or `VERCEL_PROJECT_PRODUCTION_URL`. Use the same origin for browser write checks and the scheduler token audience. Use HTTPS for administrator sessions.
5. For GitHub Actions OIDC, grant only `id-token: write` when the job needs no repository permissions. Verify signature, issuer, audience, expiration, and the intended repository, branch, and workflow claims server-side. Keep tokens out of logs.

References: [Project configuration](https://vercel.com/docs/project-configuration), [System environment variables](https://vercel.com/docs/environment-variables/system-environment-variables), and [GitHub Actions OIDC claims](https://docs.github.com/en/actions/reference/security/oidc).

## Verify and troubleshoot

| Symptom | Check |
|---|---|
| Private repository absent from Import | Check GitHub App repository access. Signing in with GitHub and granting repository access are separate steps. |
| Deployment blocked on a Hobby project | Verify the commit author's email maps to the GitHub account connected to the Vercel project owner. Use a verified email or the correct GitHub no-reply address. Set it with `git config --local user.email` to avoid affecting other repositories. Trigger a new deployment and confirm the selected commit. |
| Build is ready but the API returns 503 | Check which deployment the production domain serves, then inspect function logs, production variable names, database connectivity and initialization. Redeploy if the integration was connected after the previous build. |
| UI and session endpoint work but prices are empty | Check the scheduler run and trigger the initial capture. Verify the snapshot timestamp and history response from the public domain. A healthy session endpoint alone does not prove the capture job works. |

Before handoff, verify the deployed revision, frontend and asset responses, a successful database-backed read, scheduler authentication and a successful capture. Verify administrator access separately if enabled. Record evidence by capability and preserve a rollback path for both application and database changes.

Reference: [Vercel deployment collaboration troubleshooting](https://vercel.com/docs/deployments/troubleshoot-project-collaboration).

## Topwar Atlas example

The application uses Vercel Hobby, Turso, and a once-daily GitHub Actions workflow. Its `vercel.json` builds `frontend/dist` and routes API requests to `api/runtime.mjs`. Turso supplies `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN`. The workflow sends an HTTP Basic credential to `POST /api/jobs/capture`; the server also triggers the existing capture logic when the server restarts or the serverless runtime initializes. Verify that `/api/topwar-payment-estimates` returns a timestamped snapshot and `/api/history` includes it.

See the [Topwar Atlas deployment instructions](../../projects/game-topup/README.md#triển-khai-vercel-hobby) for application-specific settings.
