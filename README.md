# Cloudflare Workers deployment POC

This proof of concept (POC) uses GitHub Actions to deploy Cloudflare Workers.
The repository contains two independent projects: `clock-api` and `health-api`.
Each project has separate dev and prod source files.

Pushes and pull requests start build checks.
An operator starts each deployment manually.
All projects use the same GitHub environments: `dev` and `prod`.
Dev deployments run from any branch.
Prod deployments run from `main` only.

## Choose a guide

- [Personal demo setup](DEMO_SETUP.md): reproduce the complete flow with your own accounts.
- [Company setup](SETUP.md): configure organization access, team approval, and deployment permissions.
- [Clock Worker instructions](workers/clock-api/README.md): inspect deployment identity and the current UTC time.
- [Health Worker instructions](workers/health-api/README.md): inspect health status and deployment identity.

## Folder structure

```text
.
├── .github/
│   └── workflows/
│       ├── build.yml
│       ├── deploy.yml
│       ├── prod-environment-guard.yml
│       └── tested-on-dev.yml
├── workers/
│   ├── clock-api/
│   │   ├── README.md
│   │   ├── clock.dev.js
│   │   ├── clock.prod.js
│   │   ├── package.json
│   │   └── wrangler.jsonc
│   └── health-api/
│       ├── README.md
│       ├── health.dev.js
│       ├── health.prod.js
│       ├── package.json
│       └── wrangler.jsonc
├── .gitignore
├── CODEOWNERS
├── DEMO_SETUP.md
├── README.md
├── SETUP.md
├── package.json
└── package-lock.json
```

The root `package.json` defines npm workspaces under `workers/*`.
The root lock file fixes dependency versions for installation.
Each Worker folder contains its source files, configuration, commands, and instructions.

The POC has no test, scripts, or smoke folder.
Build checks use Wrangler dry-run commands.
Operators verify the public endpoints after deployment.

## Deployment flow

`main` is the only long-lived branch.
A feature branch deploys to dev, and `main` deploys to prod.

A change goes through these steps:

1. A developer creates a feature branch from `main`.
2. The developer starts **Deploy Worker** from the feature branch, with environment `dev`, for each changed Worker. QA tests on dev.
3. For a fix, the developer pushes to the same branch and deploys dev again.
4. The developer opens a pull request into `main`. The **Tested on dev** check passes only when a successful dev deployment of the pull request's head commit exists for each changed Worker.
5. A prod code owner approves the pull request, and it merges into `main`.
6. A person in `PROD_DEPLOYERS` starts **Deploy Worker** from `main`, with environment `prod`.

The **environment** input selects the GitHub environment and its token:

- `dev` → `DEV_WORKERS_DEPLOYMENT_TOKEN`. The `dev` environment has no branch rule, so any branch can deploy dev.
- `prod` → `PROD_WORKERS_DEPLOYMENT_TOKEN`. The `prod` environment allows `main` only. A prod run from any other branch, tag, or pull request fails before its first step and receives no token.

The job installs dependencies from `package-lock.json`.
`cloudflare/wrangler-action` then deploys the selected source file to its configured target.

The action uses the Wrangler version that `npm ci` installs (4.157.0).
The build workflow checks both source files on every push.

The workflow deploys the head commit of the selected branch.
A person can enter an earlier commit of that branch to roll back; see [Roll back a Worker](#roll-back-a-worker).
A re-run of an older run without a commit fails, so a re-run cannot put older code live by mistake.

All branches share the same dev targets.
A dev deployment replaces the previous one, also when it came from another branch.
Announce a dev deployment before you start it.
After a merge or an abandoned branch, deploy `main` to dev again.
The Cloudflare deployment message shows the branch and the commit that dev runs.

## Source files and targets

A **Worker project** is a folder in this repository.
A **target** is an existing Worker in Cloudflare.

The projects have these source and target pairs:

```text
clock-api + dev  → clock.dev.js  → cloudflare-workers-clock-dev
clock-api + prod → clock.prod.js → cloudflare-workers-clock-prod
health-api + dev  → health.dev.js  → cloudflare-workers-poc-dev
health-api + prod → health.prod.js → cloudflare-workers-poc-prod
```

Each project's `wrangler.jsonc` defines its pairs under `env.dev` and `env.prod`.
The health project reuses the original `cloudflare-workers-poc-*` targets.

- `main` identifies the JavaScript entrypoint.
- `name` identifies the Cloudflare target.
- `vars.ENVIRONMENT` identifies the environment inside the Worker.
- `vars.GIT_SHA` supplies the default value `local`.

Wrangler's `main` property does not identify the Git branch.
The configuration has no default entrypoint.
Deployment requires `--env dev` or `--env prod`.

GitHub supplies `GITHUB_SHA` for the selected commit.
The deploy command replaces the default `GIT_SHA` value with that commit:

```sh
wrangler deploy --env dev --var GIT_SHA:<commit> --message "<branch> <short-commit> deployed by <github-user>, run <run-number>"
```

The prod job uses `--env prod`.
Cloudflare lists the message under the Worker's **Deployments**.
The two source files can contain different code.
A successful dev deployment does not verify the prod source.

## Secrets

GitHub stores three secrets and two variables:

- Repository secret `CLOUDFLARE_ACCOUNT_ID`: the shared Cloudflare account.
- `dev` environment secret `DEV_WORKERS_DEPLOYMENT_TOKEN`: the dev deployment credential.
- `prod` environment secret `PROD_WORKERS_DEPLOYMENT_TOKEN`: the prod deployment credential.
- `prod` environment variable `PROD_DEPLOYERS`: the GitHub logins that can deploy prod.
- `dev` environment variable `DEV_DEPLOYERS`: the GitHub logins that can deploy dev.

GitHub hides saved secret values.
A job receives environment secrets only from the environment that it selects.
GitHub releases the prod token only after the prod protection rules pass.

The deploy job passes its environment's token and the account ID to `cloudflare/wrangler-action`:

```yaml
deploy:
  environment: ${{ inputs.environment }}
  steps:
    - run: npm ci
    - name: Deploy
      uses: cloudflare/wrangler-action@953926a2e2182532811c01a25e53647d93bf07c0 # v4.1.3
      with:
        apiToken: ${{ inputs.environment == 'prod' && secrets.PROD_WORKERS_DEPLOYMENT_TOKEN || secrets.DEV_WORKERS_DEPLOYMENT_TOKEN }}
        accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
        workingDirectory: workers/${{ inputs.worker }}
        command: deploy --env <dev|prod> --var GIT_SHA:<commit> --message "<branch> <short-commit> deployed by <github-user>, run <run-number>"
```

Each environment holds only its own token, so the other secret is empty in the job.

The action gives the token to Wrangler as `CLOUDFLARE_API_TOKEN`.

These credentials authorize deployment.
They are not Worker runtime bindings.

### Deployment without a Worker URL

Wrangler does not require a Worker URL as deployment input.
The account ID and the selected Wrangler target name identify the deployment destination.
GitHub stores no Worker URL and shows no deployment link.
Each project README lists its endpoints for verification.

### Normal URLs and version URLs

Both Worker configurations contain these independent settings:

```json
{
  "workers_dev": true,
  "preview_urls": false,
  "env": {
    "prod": { "workers_dev": false }
  }
}
```

The prod override disables both prod `workers.dev` addresses for the current test.
Dev inherits the enabled top-level setting.
Version-specific URLs remain disabled in both environments.

`workers_dev: true` enables the normal address for the deployed Worker.
Cloudflare combines the target name with the account subdomain:

```text
<worker-name>.<account-subdomain>.workers.dev
```

`preview_urls: false` disables version-specific URLs and their aliases.
It does not disable the normal Worker address.
It also does not prevent Wrangler from deploying code.

The clock dev address remains `cloudflare-workers-clock-dev.n-liu.workers.dev`.
The health dev address remains `cloudflare-workers-poc-dev.n-liu.workers.dev`.

If you disable the normal address, set `workers_dev: false` to keep it disabled during deployment.
With `workers_dev: true`, Wrangler re-enables the normal address.
Wrangler can deploy by target name even when both address types are disabled.
An HTTP endpoint check requires an enabled route or domain.
Without one, inspect the version in Cloudflare's **Deployments** page.

See [workers.dev routing](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/) and [version URLs](https://developers.cloudflare.com/workers/versions-and-deployments/version-urls/).

### Current prod URL test

Both prod Workers still deploy by account ID and Worker name.
Their normal public addresses remain disabled after deployment.

For prod verification, inspect the successful Actions run and the target's Cloudflare **Deployments** page.
Do not expect a prod health response during this test.
Dev health endpoints remain available.

To restore a prod address:

1. Set `env.prod.workers_dev` to `true` in that project's `wrangler.jsonc`.
2. Commit the change.
3. Merge the change into `main` and deploy that project to prod from `main`.
4. Verify its health endpoint.

## Access rules

The personal repository uses only features that a private repository on GitHub Team also has.

| Rule | Where | Setting |
|---|---|---|
| Prod token only for `main` | `prod` environment | Deployment branch: `main` |
| Dev token for any branch | `dev` environment | No deployment branch rule |
| Approved code into `main` | `main` protection | Pull request, 1 approval, code owner review, approval of the most recent push, no force push, no deletion, no bypass (also for administrators) |
| Prod approvers | `CODEOWNERS` | `theideasaler` |
| Prod deployers | `prod` environment variable `PROD_DEPLOYERS` | `sdzfg347` |
| Dev deployers | `dev` environment variable `DEV_DEPLOYERS` | `sdzfg347`, `theideasaler` |
| Tested before `main` | Required check on `main` | `Tested on dev` |
| Only `deploy.yml` uses environments | Required check on `main` | `Prod environment guard` |

The `prod` environment has no required reviewers.
A private repository needs GitHub Enterprise for that rule.
Both environments keep the default administrator bypass, as on GitHub Team.

`main` is the default branch and the prod branch.
GitHub runs scheduled, comment, `workflow_run`, `repository_dispatch` and `pull_request_target` workflows on the default branch.
The **Prod environment guard** check stops any workflow except `deploy.yml` from using a deployment environment.
Those workflows therefore cannot get the prod token.

Any branch can run a job in the `dev` environment, so anyone with write access can use the dev token.
`DEV_DEPLOYERS` and **Tested on dev** read files that a branch can change.
They stop mistakes; the code owner review stops the rest.

The earlier setup with locked `development_rc` and `production_rc` branches is kept as the tags `option-a/main`, `option-a/development_rc` and `option-a/production_rc`.

Cloudflare uses two account-owned tokens:

- `dev_workers_deployment_token`: Individual Workers Editor on the selected dev targets.
- `prod_workers_deployment_token`: Individual Workers Editor on the selected prod targets.

Each token selects the clock and health targets for its environment.
Each token has no other permission.
It can read and edit only its selected targets.
A token name alone does not restrict access.

Deployment with these tokens requires Wrangler 4.157.0 or later.
Wrangler 4.134.0 also read the account's `workers.dev` subdomain after upload.
A per-Worker token cannot read that account setting, so the deployment failed with error 10000.

Any branch can run code with the dev credential.
That credential must not permit prod changes.

The configured tokens expire at **2027-02-02 12:59 UTC**.
This is **2 February 2027, 23:59 AEDT**.
Replace the tokens before this time.

## Check the project locally

Use Node.js 24.

1. Open a terminal in the repository root.
2. Install the locked dependencies:

   ```sh
   npm ci
   ```

3. Check all Worker configurations:

   ```sh
   npm run check
   ```

A successful check confirms that Wrangler can package both source files.
It does not deploy a Worker or verify deployment permissions.

For local commands, use the selected project's README.

## Deploy a Worker

1. Open GitHub **Actions**.
2. Select **Deploy Worker**.
3. Select **Run workflow**.
4. In **Use workflow from**, select the branch: a feature branch or `main` for dev, `main` for prod.
5. Select Worker `clock-api` or `health-api`.
6. Select environment `dev` or `prod`.
7. Leave **Commit** empty, then select **Run workflow** to start the run.
8. Confirm that the deployment job succeeds.
9. For an enabled address, open the selected target's health endpoint.
10. Compare its `commit` value with the workflow commit.
11. Check its `environment` and `entrypoint` values.

During the current URL test, verify prod through Actions and Cloudflare instead of the HTTP endpoint.

- [Clock dev](https://cloudflare-workers-clock-dev.n-liu.workers.dev/health)
- [Clock prod — disabled for testing](https://cloudflare-workers-clock-prod.n-liu.workers.dev/health)
- [Health dev](https://cloudflare-workers-poc-dev.n-liu.workers.dev/health)
- [Health prod — disabled for testing](https://cloudflare-workers-poc-prod.n-liu.workers.dev/health)

The enabled dev URLs return JSON.
The prod URLs do not serve the Worker during this test.
The independent health Worker also returns `status: ok`.
It does not check the clock Worker or external systems.

## Roll back a Worker

Use a rollback when a deployment does not work.

1. Find the last good commit. The Cloudflare deployment message and the **Deploy Worker** run list show the branch and the commit of each deployment.
2. Open **Actions → Deploy Worker → Run workflow**.
3. In **Use workflow from**, select the branch that holds the good commit: `main` for prod.
4. Select the Worker and the environment.
5. In **Commit**, enter the good commit (7 to 40 characters).
6. Select **Run workflow**. The run is named "Roll back <worker> on <environment> to <commit> (<branch>)".

The commit must be in the history of the selected branch, so a prod rollback deploys only code that was on `main`.
The same deployer list applies.
The workflow and its checks come from the branch head.
The Worker source, its `wrangler.jsonc` and `package-lock.json` come from the selected commit.

A rollback does not change the branch.
The next deployment without a commit puts the branch head live again, with the bad change.
After a rollback, revert or fix the change through the normal flow.

Cloudflare can also roll back at once, without GitHub: Worker → **Deployments** → **Rollback**.

## Add another Worker

1. Create `workers/<worker-name>` with a lowercase name and hyphens.
2. Add separate dev and prod source files.
3. Add a package with `deploy` and `check` commands.
4. Configure both targets and entrypoints in `wrangler.jsonc`.
5. Add a README with the function, commands, owner, verification steps, and available task links.
6. Update the root lock file with `npm install --package-lock-only`.
7. Add the folder name to `worker.options` in `.github/workflows/deploy.yml`.
8. Create both targets in Cloudflare.
9. Add the dev target to the dev token's selected resources.
10. Add the prod target to the prod token's selected resources.
11. Check both source files.
12. Deploy the branch to dev.
13. Verify the dev endpoint.
14. Merge the branch into `main` after the code owner review.
15. Deploy prod from `main` and verify it.

The existing environments, tokens, and prod approval rules serve the new project.
GitHub requires a workflow edit for each new dropdown option.
The new project needs no new GitHub secret or variable.
