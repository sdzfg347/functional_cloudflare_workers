# Company setup

Use this guide for a GitHub organization repository.
It describes setup permissions, team approval, and future Worker projects.

The deployment model uses:

- One repository with multiple Worker folders.
- Separate dev and prod source files in each folder.
- Two shared GitHub environments: `dev` and `prod`.
- One Cloudflare deployment token for each environment.
- Three GitHub secrets: the Account ID, the dev token, and the prod token.
- No Worker URL in GitHub.
- Two locked branches: `development_rc` deploys to dev, and `production_rc` deploys to prod.
- Manual deployments that a person starts from one of these branches.
- A prod code owner approval on each pull request into `production_rc`.
- `PROD_DEPLOYERS` and `DEV_DEPLOYERS` variables that list who can deploy each environment.

## Existing company repository

Use this section when the company repository already exists with its Cloudflare targets, the two deployment tokens, the `dev` and `prod` environments, and the three secrets.
Skip Steps 2, 3, 5, 6 and 8.
Steps 9 and 12 describe the npm workspace of this POC; for those, follow the company repository's own README.

### Developer: one pull request into `main`

Copy these files from this repository:

- `.github/workflows/deploy.yml`: replaces the existing deploy workflow.
- `.github/workflows/promotion-guard.yml`: use it unchanged.
- `.github/workflows/tested-on-dev.yml`: use it unchanged.

Adapt `deploy.yml` to the company repository:

1. Set `inputs.worker.options` to the company Worker folders.
2. If the repository has no root `package.json`, delete the `- run: npm ci` step.
   Then add `wranglerVersion: '4.170.0'` under `with:` of the **Deploy** step.
   Keep the `actions/setup-node` step, because Wrangler 4.157.0 and later need Node.js 22 or later.
3. If the Workers do not read `GIT_SHA`, delete `--var GIT_SHA:${{ steps.target.outputs.sha }}` from `command`.
   The Cloudflare deployment message still names the branch and the commit.
4. Update the repository README with the flow in Step 11.

The three workflows must be on `main` before the administrator creates the rc branches.
GitHub runs **Deploy Worker** and both pull request checks from the default branch.

### Administrator: settings, in this order

At any time, also before the pull request merges:

1. Step 7, **Deployment branch rules**: `dev` → `development_rc`, `prod` → `production_rc`. Remove any other rule.
   Until this rule exists, a workflow on any branch can read the tokens.
   After it, the old deploy workflow cannot deploy from `main` or a feature branch.
2. Step 7, **Deployers**: add `PROD_DEPLOYERS` to `prod` and `DEV_DEPLOYERS` to `dev`.
3. Step 10, **Allow merge commits**. Squash merges into `main` stay available.

After the pull request merges into `main`:

4. Step 10, **Create the rc branches**, with `.github/CODEOWNERS` on `production_rc` only.
   Do this before the rulesets; after them, each change needs a pull request.
5. Step 10, **Rulesets for the rc branches**.
6. Step 10, **Protect the main branch**: add the required check `Tested on dev` to the existing rule.
   Turn off **Require branches to be up to date before merging**.
   Add the check after the pull request merges; the pull request that adds the check cannot pass it.

Then run the checks in Step 11.

## 1. Confirm the required access

### GitHub

Use these repository roles:

- **Developers:** Write access to push branches and start workflows.
- **Prod approvers:** Write access. They are the code owners of `production_rc` and approve pull requests into it.
- **Deployers:** Write access. Their logins are in `PROD_DEPLOYERS` (prod) or `DEV_DEPLOYERS` (dev).
- **Repository administrators:** Admin access to configure environments, secrets, and protection rules.

An organization owner or authorized team manager must configure the teams.
Developers do not need repository Admin access.

### Cloudflare

Use these permissions for the setup operators:

- Workers product **Admin** to create the initial targets.
- **API Token Provisioning** capabilities to create account-owned tokens.
- The permissions that the operator will grant to those tokens.

A Super Administrator can also perform these setup operations.
The deployment tokens use the smaller permission set in Step 6.
Developers need no Cloudflare dashboard access for GitHub deployments.

Cloudflare permits token creators to grant only permissions that they hold.
See [account API tokens](https://developers.cloudflare.com/fundamentals/api/get-started/account-owned-tokens/).

### GitHub plan

Confirm that the repository plan supports environment secrets, deployment branch rules, and rulesets.

GitHub Team supports these features in private repositories.
GitHub Team does not support required reviewers for private environments; that needs GitHub Enterprise.
This setup does not use required reviewers.
The prod approval is a code owner review on the pull request into `production_rc`.
See [environment availability](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments).

## 2. Prepare the organization repository

1. Create an empty repository in the company GitHub organization.
2. Create a development team, for example, `developers`.
3. Create a prod approvers team, for example, `leads`. Give it Write access, so that it can be a code owner.
4. Create an administration team, for example, `platform-admins`.
5. Assign the repository roles from Step 1.
6. Limit administration access to the setup and maintenance operators.

GitHub teams belong to organizations.
A personal repository cannot use an organization team as a code owner.

## 3. Copy the project

Use Git, Node.js 24, and npm.

1. Clone the POC:

   ```sh
   git clone https://github.com/sdzfg347/functional_cloudflare_workers.git company-cloudflare-workers
   cd company-cloudflare-workers
   ```

2. Replace `YOUR_ORG` and `YOUR_REPO` in the following command.
3. Set the company repository as the destination:

   ```sh
   git remote set-url origin https://github.com/YOUR_ORG/YOUR_REPO.git
   ```

4. Confirm the destination:

   ```sh
   git remote -v
   ```

Git copies source files and history.
It does not copy secrets, environments, or repository permissions.

### Folder structure

```text
.
├── .github/
│   └── workflows/
│       ├── build.yml
│       └── deploy.yml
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
├── DEMO_SETUP.md
├── README.md
├── SETUP.md
├── package.json
└── package-lock.json
```

The root package uses npm workspaces.
Each `workers/*` folder contains one project.
All projects use the root lock file.

A future project can use this structure:

```text
workers/fixture-cache/
├── README.md
├── fixture-cache.dev.js
├── fixture-cache.prod.js
├── package.json
└── wrangler.jsonc
```

Use Git commits or branches for old and new versions.
Keep stable source filenames for dev and prod.

## 4. Configure the organization workflow

`.github/workflows/deploy.yml` needs no change in a copy of this repository.
For an existing repository, see [Existing company repository](#existing-company-repository).
The `PROD_DEPLOYERS` and `DEV_DEPLOYERS` variables list who can deploy, not the workflow file.

The workflow has these controls:

- Manual `workflow_dispatch` deployment.
- The environment comes from the branch: `development_rc` → `dev`, `production_rc` → `prod`.
- **Check the deployer** compares `github.triggering_actor` with `PROD_DEPLOYERS` for a run from `production_rc`, and with `DEV_DEPLOYERS` for a run from `development_rc`.
- **Select the commit** deploys the branch head by default. A person can enter an earlier commit of the same branch to roll back. A re-run of an older run without a commit fails.
- Static Worker choices.
- Checkout of the captured `github.sha`.
- Node.js 24.
- `npm ci`, so the deployment uses the Wrangler version in `package-lock.json`.
- `cloudflare/wrangler-action` for the deploy step.
- A separate concurrency group for each Worker and branch.
- Full commit references for external actions.
- `persist-credentials: false`.

Two other workflows add the pull request checks:

- `promotion-guard.yml` adds `Source branch (<branch>)`. Pull requests into `production_rc` come from `main` only.
- `tested-on-dev.yml` adds `Tested on dev`. A Worker change merges into `main` only after a dev deployment includes its head commit.

Both use `pull_request_target`, which runs the workflow file from the default branch.
A pull request cannot change them.
They check out no code and use no environment or secret.

`github.actor` identifies a user.
It does not identify a team such as `bet-technology/leads`.
For this reason, the deployer variables list logins.

Keep the workflow token permission:

```yaml
permissions:
  contents: read
```

The deploy job reads the branch head with the workflow token.
It authenticates to Cloudflare with the separate deployment token.

## 5. Create the Cloudflare targets

The copied prod configuration disables `workers.dev` addresses for the current POC test.
For this guide's public endpoint checks, set `env.prod.workers_dev` to `true` in your copies.
Alternatively, use an approved company route and verify that address.

1. Select the company Cloudflare account.
2. Copy its Account ID.
3. Open **Workers & Pages**.
4. Create a dev target with the intended Worker name.
5. Create a prod target with the intended Worker name.
6. Confirm that both targets have a `workers.dev` URL.
7. Record both base URLs.
8. Set the corresponding names in the project's `wrangler.jsonc`.

For the copied projects, the target names are:

```text
cloudflare-workers-clock-dev
cloudflare-workers-clock-prod
cloudflare-workers-poc-dev
cloudflare-workers-poc-prod
```

The `cloudflare-workers-poc-*` targets belong to the `health-api` project.
Create both environment targets for each project.

Each Wrangler environment must identify its target and source:

```jsonc
"env": {
  "dev": {
    "name": "company-worker-dev",
    "main": "worker.dev.js",
    "vars": { "ENVIRONMENT": "dev", "GIT_SHA": "local" }
  },
  "prod": {
    "name": "company-worker-prod",
    "main": "worker.prod.js",
    "vars": { "ENVIRONMENT": "prod", "GIT_SHA": "local" }
  }
}
```

This example is the environment section of a Wrangler file.
Replace its target and source names with the actual project values.

Wrangler's `main` property identifies the JavaScript entrypoint.
It does not select the Git branch.
Keep runtime secrets outside `vars`.

Create targets before deployment tokens.
Individual Worker permissions cannot select a target that does not exist.
See [Worker roles](https://developers.cloudflare.com/workers/authorization/workers/).

## 6. Create the deployment tokens

Create one account-owned token for dev and another for prod.

```text
dev_workers_deployment_token  → selected dev targets
prod_workers_deployment_token → selected prod targets
```

Each token requires only **Individual Workers → Editor** on its selected targets.
It can read and edit only those targets.
It has no account-level permission.

The POC verified this permission with Wrangler 4.157.0.
With Wrangler 4.134.0, deployment failed after upload during the account `workers.dev` subdomain lookup.
Keep Wrangler at 4.157.0 or later.

### Token procedure

1. Open **Manage account → Account API tokens**.
2. Select **Create Token**.
3. Enter the dev or prod token name.
4. Select **Start from scratch**.
5. Select scope **Specified Workers**.
6. Select only that environment's existing targets.
7. Select **Individual Workers → Editor**.
8. Close the policy editor.
9. Set an expiration date.
10. Select **Review token** or **Continue to summary**.
11. Check the policy and the selected targets.
12. Create the token.
13. Save its one-time value in the approved secret store.
14. Record its owner and expiration date.
15. Repeat the procedure for the other environment.

A token name does not enforce resource selection.
Do not grant account-wide Workers Editor or Admin to a dev token.

This flow needs no Pages, KV, R2, D1, DNS, or Workers Routes write permission.
Additional infrastructure operations can require additional permissions.
Review those operations separately.

## 7. Configure GitHub environments

1. Open repository **Settings → Environments**.
2. Create `dev`.
3. Create `prod`.

Use these two environments for all Worker projects.

### Deployment branch rules

The deployment branch rule is the main protection.
GitHub gives an environment's secrets only to jobs that run from a branch that the rule allows.
A job from any other branch, tag, or pull request fails before its first step.

1. Open `dev`.
2. Set **Deployment branches and tags** to **Selected branches and tags**.
3. Select **Add deployment branch or tag rule**.
4. Set **Ref type** to **Branch** and the name pattern to `development_rc`.
5. Save the rule.
6. Open `prod` and do steps 2 to 5 with the name pattern `production_rc`.

Do not add other rules.
Do not enable **Required reviewers**.

### Deployers

1. Open `prod`.
2. Under **Environment variables**, select **Add environment variable**.
3. Set the name to `PROD_DEPLOYERS`.
4. Set the value to the GitHub logins that can deploy prod, separated by spaces.
5. Save the variable.
6. Open `dev` and add `DEV_DEPLOYERS` with the logins that can deploy dev.

Only repository administrators can edit environment variables.
The deploy job stops when the person who starts it is not in the list for its branch.
A run from `production_rc` also stops when `PROD_DEPLOYERS` is not set.
Without `DEV_DEPLOYERS`, anyone with write access can deploy dev.

The workflow reads the variables at any level.
Repository or organization variables with the same names also work.
An environment variable replaces a repository or organization variable with the same name.

## 8. Add secrets

### Account secret

1. Open **Settings → Secrets and variables → Actions**.
2. Select **Secrets**.
3. Add repository secret `CLOUDFLARE_ACCOUNT_ID`.
4. Use the shared Cloudflare Account ID.

For separate Cloudflare accounts, create this secret in each environment instead.
An environment secret overrides a repository secret with the same name.

### Deployment secrets

1. Open the `dev` environment.
2. Add secret `DEV_WORKERS_DEPLOYMENT_TOKEN` with the dev token value.
3. Open the `prod` environment.
4. Add secret `PROD_WORKERS_DEPLOYMENT_TOKEN` with the prod token value.

Do not place either deployment token at repository scope.
GitHub hides saved secret values.

The deploy job selects the environment from its branch and passes that environment's secret to `cloudflare/wrangler-action`:

```yaml
deploy:
  environment: ${{ github.ref_name == 'production_rc' && 'prod' || 'dev' }}
  steps:
    - name: Deploy
      uses: cloudflare/wrangler-action@953926a2e2182532811c01a25e53647d93bf07c0 # v4.1.3
      with:
        apiToken: ${{ github.ref_name == 'production_rc' && secrets.PROD_WORKERS_DEPLOYMENT_TOKEN || secrets.DEV_WORKERS_DEPLOYMENT_TOKEN }}
        accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
        workingDirectory: workers/${{ inputs.worker }}
```

A job receives only the secrets of the environment that it selects.
The dev job therefore cannot read the prod token.

### No Worker URL

Do not add Worker URL variables to GitHub.
Wrangler selects the destination by account ID and target name.
The workflow needs no Worker URL.

`preview_urls: false` disables version-specific URLs.
`workers_dev: true` keeps the normal Worker address enabled.
Deployment still works by target name if both address types are disabled.
Verify the deployed version through Cloudflare when no HTTP route is available.

## 9. Publish the initial configuration

1. Replace the example names and URLs in the project READMEs.
2. Update the token owners and expiration dates in the root README.
3. Open **Settings → Actions → General**.
4. Enable Actions.
5. Permit the pinned checkout and Node setup actions.
6. Set default workflow permissions to read-only.
7. Install dependencies locally:

   ```sh
   npm ci
   ```

8. Check all projects:

   ```sh
   npm run check
   ```

9. Commit the workflow, configuration, and documentation changes.
10. Publish the initial `main` branch through the company's approved setup process.
11. Set `main` as the repository default branch.
12. Confirm that **Build Worker** succeeds.

The manual workflow must exist on the default branch before manual dispatch.
Publish the initial configuration before the feature-branch deployment test.

## 10. Protect the branches

### Allow merge commits

1. Open **Settings → General → Pull Requests**.
2. Select **Allow merge commits**.

The rc branches accept merge commits only.
A squash merge would remove the feature commit that the `Tested on dev` check looks for.

### Create the rc branches

1. Create `development_rc` from `main`.
2. Create `production_rc` from `main`.
3. On `production_rc` only, add `.github/CODEOWNERS` with the prod approvers, for example `* @<org>/<prod-approvers-team>`.

GitHub reads `.github/CODEOWNERS` before the root `CODEOWNERS`.
On `production_rc`, the prod file replaces the owners from `main`.
Do not add `.github/CODEOWNERS` to `main`.
Do not merge `production_rc` into another branch.

A code owner team must be visible and have write access.
After the change, `GET /repos/<owner>/<repo>/codeowners/errors?ref=production_rc` must return no errors.

### Rulesets for the rc branches

1. Open **Settings → Rules → Rulesets → New ruleset → New branch ruleset**.
2. Set the name to `production_rc` and **Enforcement status** to **Active**.
3. Leave the bypass list empty.
4. Add the target branch `production_rc`.
5. Select **Restrict deletions** and **Block force pushes**.
6. Select **Require a pull request before merging** with these settings:
   - **Required approvals**: 1
   - **Dismiss stale pull request approvals when new commits are pushed**
   - **Require review from Code Owners**
   - **Require approval of the most recent reviewable push**
   - **Allowed merge methods**: Merge
7. Select **Require status checks to pass** and add `Source branch (production_rc)` from GitHub Actions.
8. Save the ruleset.
9. Create the same ruleset for `development_rc`, with the check `Source branch (development_rc)`.

### Protect the main branch

1. Open **Settings → Branches**.
2. Create a protection rule for `main`, or edit the existing rule.
3. Require pull requests.
4. Require at least one approving review.
5. Require the `validate` status check from `build.yml`, if the repository has that workflow.
6. Require the `Tested on dev` status check from `tested-on-dev.yml`.
7. Do not require the branch to be current before merge.
8. Enable dismissal of stale approvals.
9. Require conversation resolution.
10. Disable force pushes.
11. Disable branch deletion.
12. Configure administrator bypass according to company policy.
13. Save the rule.

**Update branch** makes a new head commit that is not on dev.
For this reason, step 7 leaves the "current before merge" setting off.

GitHub can list a check only after it runs once.
Add the checks after the first pull request runs them, or type the names.

## 11. Verify the deployment flow

Each expected result was seen on the personal repository on 2 December 2026.
Steps 1 and 2 push a test workflow. Delete the test branch and the test tag after the checks.

1. Push a branch with a workflow that uses `environment: prod` and prints only whether the token is set.
   The job fails with "Branch … is not allowed to deploy to prod due to environment protection rules", also for an administrator.
2. Push a tag named `production_rc` with the same workflow. The job fails with "Tag … is not allowed".
3. Push a commit straight to `production_rc`. GitHub rejects it: "Changes must be made through a pull request".
4. Open a pull request from a feature branch into `production_rc`. `Source branch (production_rc)` fails, and the merge stays blocked after a code owner approves.
5. Open a pull request from a feature branch into `development_rc`.
   The author cannot approve it.
   A squash merge is rejected.
   After one approval, merge it with a merge commit.
6. Open a pull request from the feature branch into `main`. `Tested on dev` fails.
7. Run **Deploy Worker** from `development_rc`.
   Verify the deployment: the dev endpoint's `commit`, or the Cloudflare deployment message, which names the branch and the commit.
8. Re-run `Tested on dev`. It passes.
9. Merge into `main`. Open a pull request from `main` into `production_rc`. The prod code owner is requested, and the merge is blocked until that person approves.
10. Run **Deploy Worker** from `production_rc` as a person who is not in `PROD_DEPLOYERS`. The job stops at **Check the deployer**. Do the same from `development_rc` with `DEV_DEPLOYERS`.
11. Run it as a person in `PROD_DEPLOYERS`. Verify the prod deployment.
12. Move `development_rc` forward, then re-run an older dev deployment. The job stops at **Select the commit**.
13. Run **Deploy Worker** from `development_rc` with **Commit** set to an earlier commit of that branch.
    The run is named "Roll back …", and the dev endpoint shows that commit.
    Run it again with a commit from another branch. The job stops at **Select the commit**.

Also inspect both Cloudflare token policies.
Confirm that the dev token grants no prod edit permission.

A packaging dry-run does not verify API permissions.
A successful dev deployment does not verify the separate prod source or credential.

## 12. Add a Worker

1. Create a lowercase project folder under `workers/`.
2. Use hyphens between words in the folder name.
3. Add the dev and prod source files.
4. Add `wrangler.jsonc` with both target and entrypoint pairs.
5. Add a unique workspace package name.
6. Add a `deploy` command that invokes `wrangler deploy`.
7. Add a `check` command that packages both environments without deployment.
8. Add a README with the required information listed below.
9. Update the lock file with `npm install --package-lock-only`.
10. Add the folder name to `worker.options` in `.github/workflows/deploy.yml`.
11. Create both Cloudflare targets.
12. Add the dev target to the dev token's selected resources.
13. Add the prod target to the prod token's selected resources.
14. Check both source files.
15. Complete the deployment checks in Step 11.

The new project uses the existing shared environments and prod approval rules.
It does not require another token for the same environment.

Each Worker README must include:

- Purpose and owner.
- Folder structure.
- Source files and target names.
- HTTP endpoints or event triggers.
- Runtime variables, bindings, and dependencies.
- Local commands.
- Deployment and verification steps.
- Failure correction and restore instructions.
- Actual ClickUp task links or other available references.

Do not invent task links.

## 13. Replace deployment tokens

1. Create a replacement token with the same policies and selected targets.
2. Replace the matching GitHub environment secret.
3. Deploy that environment.
4. Verify the endpoint.
5. Revoke the old token.
6. Record the new expiration date.

If you suspect token exposure, revoke it immediately.
Do not wait for a normal replacement cycle.

## Correct a setup failure

- **No manual workflow:** Check that `deploy.yml` exists on the default branch.
- **"Branch … is not allowed to deploy":** Start the run from `development_rc` (dev) or `production_rc` (prod), and check the deployment branch rule of that environment.
- **"… is not in PROD_DEPLOYERS" or "… is not in DEV_DEPLOYERS":** Add the login to that variable, or ask a listed person to start the run.
- **"PROD_DEPLOYERS is not set":** Add the `PROD_DEPLOYERS` variable to the `prod` environment.
- **"… is not the head of …":** Start a new run. A re-run of an older run cannot deploy.
- **"Commit … is not in the history of …":** Enter a commit from the selected branch. A rollback can deploy only code that was on that branch.
- **`Tested on dev` fails:** Merge the branch into `development_rc`, run **Deploy Worker** from `development_rc` for each changed Worker, then re-run the check.
- **Pull request into `production_rc` merges without a prod approval:** Check the `production_rc` ruleset (code owner review, empty bypass list) and `GET /repos/<owner>/<repo>/codeowners/errors?ref=production_rc`.
- **Cloudflare error 10000:** Check the token, account, target list, expiration, and failing API operation.
- **Subdomain read fails after `Uploaded`:** Check that Wrangler is 4.157.0 or later. Earlier versions read the account's `workers.dev` subdomain, which a per-Worker token cannot read. The new version is already live when this step fails.
- **New target cannot deploy:** Create the target before you add it to the token.
- **Check name is absent:** Complete an initial build before you configure the required status check.

Do not solve a dev permission failure with account-wide edit access.
That permission would allow changes to prod targets in the same account.
