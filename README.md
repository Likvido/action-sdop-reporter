# ENGP reporter

## Description

The **ENGP reporter** GitHub Action reports a production deployment to the Visma Hubble Tracking API, so Likvido's deployments show up in Visma's Engineering Performance v2 (DORA) metrics in Hubble.

On every invocation it:

1. Looks up the SHA of the last successful run of the same workflow on the same branch (falling back to the repo's initial commit).
2. Walks `git log --first-parent` between that SHA and `HEAD` to compute number of changes, total delivery lead time, and deployment time.
3. Gets a token from Visma Connect with the client credentials flow.
4. Creates a deployment with `POST /deployments` for Hubble application `1664`, with a per-service label (`sub-<repo>-<app-name>`), the changelog as description, and a link to the workflow run.
5. Sets its status with `PATCH /deployments/{key}/status`: `2` (Released) on success, `3` (Failed) on any other deployment status.

On non-success deployment statuses the duration, lead time and number of changes are reported as `0`, so the failed deployment is still counted.

The create call is not retried, because the Hubble API creates a second deployment when the same body is posted twice. The token and status calls are retried on transient errors.

Up to v1 this action reported to the SDOP project in Visma's Jira. Visma's Jira is switched off at the end of 2026.

## Inputs

- `client-id`: Visma Connect client id of the Developer Portal application with the `VismaHubbleTrackingApi` integration (scopes `deploymentsWrite` and `deploymentsRead`). (**Required**)
- `client-secret`: Client secret for `client-id`. (**Required**)
- `application-external-id`: Hubble product id. Defaults to `1664` (Likvido). (**Optional**)
- `app-name`: Service name, e.g. `webapp-api`. Becomes part of the per-service label. (**Required**)
- `repo-name`: The GitHub repository in `owner/name` form, typically `${{ github.repository }}`. Used to namespace the per-service label. (**Required**)
- `deployment-start`: ISO 8601 UTC timestamp captured immediately before the production deploy step. (**Required**)
- `deployment-status`: Outcome of the production deploy step: `success`, `failure`, `cancelled`, or `skipped`. (**Required**)
- `exclude-from-metrics`: If `true`, the deployment is created with `isExcludedFromMetrics: true` and does not count in the metrics. Use it for test deployments. Default `false`. (**Optional**)
- `dry-run`: If `true`, log the payload but don't call Visma Connect or the Hubble API. (**Optional**)
- `github-token`: Token used to query the GitHub API for the previous successful run. Defaults to `${{ github.token }}`. (**Optional**)
- `api-url`: Hubble Tracking API base URL. Override only for testing. Defaults to `https://k8s.hubble.visma.com/tracking-system/api`. (**Optional**)
- `token-url`: Visma Connect token endpoint. Override only for testing. Defaults to `https://connect.visma.com/connect/token`. (**Optional**)

## Outputs

- `deployment-key`: Key of the created Hubble deployment, e.g. `DPL_42` (empty on dry-run).
- `from-sha`: The SHA used as the start of the lead-time range.

## Usage

This action is intended to be invoked by `likvido/action-deployment-pipeline` on the production branch. If you need to call it directly:

```yaml
- name: Record deployment start
  id: engp_start
  shell: bash
  run: echo "ts=$(date -u +%FT%TZ)" >> "$GITHUB_OUTPUT"

- name: Build & deploy to production
  id: prod_deploy
  uses: likvido/action-release@v3.22
  with:
    ...

- name: Report to Visma ENGP
  if: always()
  uses: likvido/action-sdop-reporter@v2
  with:
    client-id: ${{ vars.HUBBLE_CLIENT_ID }}
    client-secret: ${{ secrets.HUBBLE_CLIENT_SECRET }}
    app-name: webapp-api
    repo-name: ${{ github.repository }}
    deployment-start: ${{ steps.engp_start.outputs.ts }}
    deployment-status: ${{ steps.prod_deploy.outcome }}
```

## Important notes

- **Production only**: ENGP only wants production data. Gate the calling step on the production branch.
- **`if: always()`**: invoke even on deploy failure so failed deployments are also reported (status `Failed` instead of `Released`).
- **Unshallow checkout**: this action calls `git fetch --unshallow` itself, so calling workflows don't need `fetch-depth: 0`.
- **Credentials**: the client belongs to the application "Likvido (1664) Hubble ENGP deployment reporting" in the Visma Developer Portal. The client id is the org-level GitHub variable `HUBBLE_CLIENT_ID` and the secret is the org-level GitHub secret `HUBBLE_CLIENT_SECRET`, both available to private repositories.

## Releasing new version

Either create the new release + new version tag directly in the GitHub UI, or create it like this:

1. Commit and push your changes
2. Create a new tag: `git tag -a -m "Description of this release" <version>`
3. Push the tag: `git push --follow-tags`

### Example

```
git tag -a -m "Report to the Hubble Tracking API" v2
git push --follow-tags
```
