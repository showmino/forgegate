---
sidebar_position: 8
---

# Deploy and Release

A service has two environments, **staging** and **production**. Forge
deploys by committing the new version to its GitOps repo
(by default `my-org/forge-deploys`). Argo CD then applies it, and forge watches until
Argo CD reports it Synced and Healthy.

```text
push to main ──> CI builds image ──> staging (v0.3.1-rc.1)
                                        │  forge deploy promote
                                        ▼
                                     production (v0.3.1, tag + GitHub release)
```

## See What Runs Where

```sh
forge deploy status                      # every service, or this repo's service
forge deploy status payments
forge deploy status payments --env production   # one deployment in detail
forge deploy history payments --env production --limit 5
```

`status` shows the version, the image (commit), the sync and health state,
when it was deployed, by whom, and the URL.

## Deploy to Staging

Normally CI does this on every push to `main` (see [From CI](#from-ci)). By
hand:

```sh
forge deploy start payments --env staging                  # main
forge deploy start payments --env staging --ref feature/x  # a branch, tag or commit
forge deploy start --env staging --ref v1.4.2              # inside the repo
forge deploy start payments --env staging --dry-run        # resolve and check only
```

The image for the commit must exist (`ghcr.io/my-org/<service>:<sha7>`),
so CI must have built it first.

## Promote Staging to Production

```sh
forge deploy promote payments --dry-run       # what it would do, and the version
forge deploy promote payments                 # asks you to type the service name
forge deploy promote payments --yes           # no prompt
forge deploy promote payments --bump minor    # v0.3.1 -> v0.4.0 (or --bump major)
```

A promotion deploys exactly the image that runs in staging, and releases it:

- the commit gets the next final version (a patch unless you `--bump`),
- a Git tag `v0.3.1`,
- a GitHub release marked Latest, with notes since the last release,
- the image tag `ghcr.io/my-org/<service>:v0.3.1`, if the repo has a
  workflow that adds it when a release is published.

A commit that was released before keeps its version.

Any member of the service's team can promote it, and so can an admin. CI can
never do it.

### Staging must be ready

Forge promotes only a staging that works. Argo CD must report it:

- **Synced**: it runs what the deploy repo says,
- **Healthy**: its pods are up and pass their health check,
- **at its latest deploy**: not still on the deploy before.

Otherwise the promotion is refused, for admins too, and nothing changes:

```text
$ forge deploy promote payments --dry-run
error: promoting services/payments to production is denied by policy: staging is Degraded; it must be Healthy to be promoted
```

The exit code is 5. `--dry-run` checks it too, so a script can ask first.
Look at staging (`forge deploy status payments --env staging`), fix it or
wait for the deploy to finish, then promote again. There is no flag to skip
the check.

A rollback is never checked: you can always roll production back.

## Roll Back

```sh
forge deploy history payments --env production          # find the commit to go back to
forge deploy rollback payments --env production         # to the version before the current
forge deploy rollback payments --env production --to 9f8e7d6 --dry-run
forge deploy rollback payments --env production --yes
```

A rollback commits the earlier version to the GitOps repo and restores the
image of that commit. The address is worked out again from the domain that
commit asked for. Rolling back to a deploy from before public addresses does
not take the service off the internet, and a rollback never makes an internal
staging public.

Services that are parts of one application can be promoted and rolled back
together: see [Releasing an Application](12-catalog.md#releasing-an-application).

## Restart and Scale

Between deploys, the service's team can give an environment new pods or
change how many it runs:

```sh
forge service restart payments --env production                 # new pods, the same version
forge service scale payments --env production --replicas 4      # 1 to 10 pods
forge service scale payments --env staging --replicas 2 --dry-run
```

- **Restart** replaces the pods one at a time, each new one ready before an
  old one stops. Forge marks the pods in the GitOps repo, and Argo CD rolls
  them.
- **Scale** sets the pod count until the next deploy, promote or rollback of
  that environment. That deploy runs `forge.yaml`'s count again: `run.replicas`
  in production, one pod in staging. To keep a production count, set
  `run.replicas` (see [Run Options](./09-run-options.md)).
- Both wait until the pods are healthy (`--wait=false` returns at once with the
  operation). Neither is a deploy, so `forge deploy history` and a rollback
  skip them. The [audit log](./15-audit-log.md) records them as
  `deploy.restart` and `deploy.scale`.
- An autoscaled environment (`run.autoscaling`) refuses a scale, because KEDA
  sets its count; change `run.autoscaling` instead. A service that runs a
  chart refuses both: its chart decides its pods.
- A personal token can do both with the `deploy` scope.

```text
$ forge service scale payments --env production --replicas 4
deployments/payments/production runs 4 pods (was 2) until the next deploy; set run.replicas: 4 in forge.yaml to keep it.
```

A restart needs the service chart of the same release as forge-api, which is
the default. A Forge that pins an older one (`deploys.chartRevision`) accepts
the restart, but the pods are not replaced.

## A Service With One Environment

A service can have staging only or production only (chosen at
[create](04-create-a-service.md#choose-its-environments); `forge service get`
shows `environments`). Forge refuses a deploy or a rollback in an
environment the service does not have, and a promote unless it has both;
each refusal says what to do:

```text
error: services/tool has production only, not staging: add it with 'forge service update tool --environments staging,production'
```

A production-only service is deployed by a person. The deploy cuts the
final version, as a promote does:

```sh
forge deploy start tool --env production
```

Its owning team changes the environments:

```sh
forge service update sandbox --environments staging,production   # add production
forge deploy remove tool --env staging --yes                     # take staging down first...
forge service update tool --environments production              # ...then drop it
```

`forge deploy remove` takes down what runs in one environment: its version
leaves the GitOps repo, Argo CD removes its workloads, Forge its namespace.
The service stays in the catalog, with its other environment and previews.
An environment that still runs something cannot be dropped:

```text
error: services/tool still runs in staging: take it down first with 'forge deploy remove tool --env staging'
```

An infrastructure repo keeps the environments it was made with.

## Versions

| Where | Version | Example |
| --- | --- | --- |
| Staging | A release candidate, published as a GitHub pre-release | `v0.3.1-rc.2` |
| Production | The final version, on the same commit, marked Latest | `v0.3.1` |

- Deploying the same commit again keeps its number.
- A service's first release is `v0.1.0`.
- `--bump` is only for production. A staging deploy refuses it.
- If the tag cannot be made, the deploy fails with `release_failed` before it
  changes anything. Run it again.
- If the image CI built runs as root, or as a user given by name, the deploy
  fails with `image_runs_as_root` before it changes anything: every service
  runs as a non-root user, so its pod would not start. Give the last stage of
  the Dockerfile a numeric `USER` (such as `USER 65532:65532`) and push again.
  A preview checks the same.

## From CI

The template CI deploys `main` to staging:

```yaml
  deploy:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions: {contents: read, id-token: write}
    env:
      FORGE_API_URL: ${{ vars.FORGE_API_URL }}
    steps:
      - run: curl -fsS -o "$RUNNER_TEMP/forge" "$FORGE_API_URL/cli/forge-linux-amd64" && chmod +x "$RUNNER_TEMP/forge"
      - run: '"$RUNNER_TEMP/forge" deploy start --env staging'
```

- **No secret is needed.** With `id-token: write`, the CLI logs in with the
  job's GitHub OIDC token.
- **What that token may do:** deploy only its own repo's service, only to
  staging, only the commit the job runs at (`GITHUB_SHA`), only from the
  default branch, and follow that deploy.
- **The runner must reach the API.** `FORGE_API_URL` is an organization or
  repository variable with your Forge's address. If the API is not on the
  internet, run the job on your own runners in its network.
- **Production stays with people:** `forge deploy promote`.

In a service made from the `nextjs` or `nextjs-infra` template (templates
v1.13.0 or later), CI tests and builds each change once, on its pull request:

- **On a pull request** from the repo, the tests run, then the image is built
  and tagged `ghcr.io/my-org/<service>:<sha7>` (the branch's commit, which a
  preview runs) and `:tree-<tree>` (the commit's Git tree, that is the code).
- **On `main`** the tests do not run again. If an image of the same tree
  exists, CI tags it with the merge commit's `<sha7>` instead of building it
  again, and deploys it to staging. A branch that contains the current `main`
  when it merges gives `main` exactly that tree.
- **A branch that is behind `main`** merges into code no pull request tested:
  CI builds that image without tests and deploys it to staging. Forge does not
  stop this. Merge only branches that contain the current `main`, or turn on
  "Require branches to be up to date before merging" in the repo's settings.

## Wait or Don't Wait

Deploy, promote and rollback watch until Argo CD reports the result. To start
one and come back later:

```sh
forge deploy promote payments --yes --wait=false   # prints the operation id
forge op watch op_9f2c4a1b0c3d
```

See [Operations](11-operations.md).

## A Service That Runs an Image

A service made with `forge create --image` has no repo, so there is no
commit to deploy. Instead, `--ref` is the image tag to run:

```sh
forge deploy start web --env staging --ref 1.28
forge deploy promote web
```

- **The tag:** Forge checks it against the image rules and looks it up in its
  registry. The tag is pinned to its digest, so production gets exactly what
  staging ran, even if the tag is later pushed again.
- **The version:** the tag (`1.28`). There is no repo to tag a release in.
- **Without `--ref`:** the tag the service's forge.yaml names.
- **A new tag:** once it is deployed, it is written into that forge.yaml, so
  the next plain `forge deploy start` runs it again. A deploy that fails
  leaves forge.yaml as it was.
- **Rollback:** works as for any service. It runs an earlier digest and leaves
  forge.yaml as it is.
- **CI:** a CI token cannot deploy such a service, since it belongs to a repo.

## A Service That Runs a Chart

A service made with `forge create --chart` runs its chart's version: `--ref`
is the version to run, and `--values` a YAML file of new chart values for
every environment:

```sh
forge deploy start podinfo --env staging --ref 6.8.0
forge deploy start podinfo --env staging --values podinfo.yaml
forge deploy promote podinfo
```

- **The version:** the chart's (`6.8.0`); Forge finds it in the repository
  first. Without `--ref`, the version its forge.yaml names.
- **New version or values:** once deployed, written into that forge.yaml, so
  the next plain `forge deploy start` runs them again. A deploy that fails
  leaves forge.yaml as it was.
- **The steps:** `commit` writes Forge's part (the address), `namespace` waits
  for the namespace and makes it refuse privileged pods, `chart` writes the
  chart and its values, then `address` and `sync` wait for both to be Synced
  and Healthy. A chart that makes something Forge does not allow fails with
  `chart_not_allowed` and the object's kind.
- **Promote:** production runs staging's version and shared values, with
  production's own values (`chart.environments.production.values`) from
  forge.yaml as it is now.
- **Rollback:** runs an earlier version with the values it had, and leaves
  forge.yaml as it is.
- **Status:** `forge deploy status` shows the chart's version and reports the
  worse of Forge's part and the chart.
- **CI:** a CI token cannot deploy such a service, since it belongs to a repo.

## In the Dashboard

The dashboard's menu has four places: **Home**, **Services**, **Activity**
and **Docs**. Admins also see **Platform**.

**Home** (`https://forge.example.com/`) shows what needs you, and says so
when nothing does. **Needs you** lists, in order:

- production runs waiting for your team's approval, with **Approve** and
  **Reject**;
- services that are degraded, not running or out of sync;
- deploys that failed in the last 24 hours;
- previews that failed or end within six hours, with **Extend**.

A team member sees only their team's. A reader sees the problems, without
the buttons. Below the list are three cards:

- **Your team's services** (for others, **Services that need a look
  first**), each in the environment where it hurts most;
- **Running now**: the work in progress;
- the open previews, with the time each has left.

**Activity** (`https://forge.example.com/activity`) has three views:

- **Running**: the operations.
- **Deploys** (the default): every deploy, promotion and rollback of the
  last 7 days. Search, or pick a service, an environment or a status. Click
  a row to see its details, its operation and its Argo CD application.
- **Everything**: the audit log.

A service's page in the dashboard shows both environments. Each
environment's row has **Roll back**, **Restart** and **Scale**, for whoever
may use them, all behind a confirmation. Under each status are the pod
count, whether it is autoscaled and when it was last restarted (see
[Restart and Scale](#restart-and-scale)). **Promote** is at the top of the
page. For a service that runs
an image, **Deploy** asks for an image tag instead of a branch; left empty,
it is the tag in the service's forge.yaml. Such a service offers no preview
environments.
