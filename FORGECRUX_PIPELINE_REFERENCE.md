# ForgeCrux cross-organization pipeline reference

Application: `Probestack-test/app-rtl-lds-demo-service-1`  
Private executor: `ForgeCrux/pipeline-template`  
Receiving workflow: `.github/workflows/cloud-run-dispatch.yaml`

The application stays in Probestack-test. The caller uses the GitHub REST API
instead of a direct `uses: ForgeCrux/pipeline-template/...` reusable workflow
call. The pipeline runs inside ForgeCrux, reads the application at its exact
commit SHA, and returns its result to the caller.

## Files to review

* `.github/workflows/ci-cd.yml`: calls the private executor on a push to
  `feature-dev` or `release`, or on a manual run.
* `.github/scripts/dispatch_forgecrux.py`: dispatches, links to the execution,
  waits for completion, and fails the caller if the executor fails.
* In ForgeCrux/pipeline-template, `scripts/cloud-run/dispatch-repositories.json`
  is the executor-owned allowlist and deployment configuration.

## One required caller secret

An authorized ForgeCrux account must create a fine-grained personal access token
with resource owner **ForgeCrux**, repository access **only pipeline-template**,
and repository permission **Actions: read and write**. Complete any required
organization approval. Set an appropriate expiration and rotation owner.

In this application repository, open **Settings → Secrets and variables →
Actions → New repository secret**, and store it as:

```text
FORGECRUX_DISPATCH_TOKEN
```

Paste the token directly into the GitHub secret form. Never commit it, send it
through chat, or use a broad personal administrator token. No platform App key,
ForgeSphere client secret, or Google Cloud credential belongs in this caller.

For production, ForgeSphere should perform the dispatch from its backend using
a short-lived GitHub App installation token. The current ForgeCrux App needs
its owner to grant and approve Actions write before it can mint such a token.
Its current Contents write permission cannot dispatch this workflow.

## Verify the integration

1. Configure the caller secret above.
2. Open **Actions → CI/CD - ForgeCrux cross-organization reference → Run workflow**.
3. Select `feature-dev`, choose **verify**, and run it.
4. Follow the ForgeCrux execution link in the step summary.

A successful verify run confirms API dispatch and authorized cross-org source
checkout. It executes no application code and does not deploy or change Cloud
Run. A missing token causes an explicit configuration error, without attempting
the inaccessible cross-org reusable workflow call.

The executor checks the allowlisted repository, allowed branch, visibility, and
commit ancestry. It checks out the exact application SHA. The request UUID
correlates concurrent calls, and the caller propagates remote failures.

This application is currently public. The pipeline executor remains private.
For a private application, install a Contents-read GitHub App in the customer
organization and configure its source credentials in the executor. Update the
executor registry's `private` flag; token generation is scoped to that source
repository. A public-source verification does not prove private-source access.

## Deployment is a separate check

The initial reference defaults to verify. Deployment is gated until the approved
ForgeSphere tenant UUID is registered in ForgeCrux and Google Workload Identity
trusts the executor repository. Selecting deploy before that configuration
fails validation. Keep ForgeSphere service credentials in the executor.

After configuration, deploy calls the existing Cloud Run workflow, using the
application SHA for checkout, Docker tags, and ForgeSphere commit metadata.

GitHub documentation: [workflow dispatch API](https://docs.github.com/en/rest/actions/workflows#create-a-workflow-dispatch-event).
