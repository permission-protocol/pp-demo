# Permission Protocol Deploy Gate demo

This template runs a GitHub Actions check on pull requests targeting `main`. It demonstrates how to request approval for a protected change and check the receipt against the pull request commit.

**Want to try this on a repository you already administer?** [Follow the hosted GitHub App guide](https://github.com/permission-protocol/docs#get-a-signed-approval-on-your-own-github-repository). That path uses the App’s approval check and skips this template’s CI credentials.

## Run the Actions example

1. [Create a repository from this template](https://github.com/permission-protocol/pp-demo/generate). Use an isolated repository with GitHub Actions enabled and no production deployment attached.
2. Configure the repository’s Actions secrets. The [workflow](.github/workflows/deploy-gate.yml) reads `PP_API_KEY` for verification and `PP_REQUEST_CREATE_TOKEN` to create a request when a receipt is missing. Use credentials scoped to the example. Keep them out of commits, issues and logs.
3. From a new branch in your copy, add a harmless comment to [deploy/config.yml](deploy/config.yml). Open a ready-for-review pull request into `main` with **auto-merge off**. The `protected-paths` pattern flags changes under `deploy/` and `.github/workflows/` for risk assessment. It does **not** limit which pull requests require approval. Even a README edit can require a receipt.
4. Open **Deploy Gate** in the pull request checks. If the job reports a missing approval, follow the request link and verify the repository, PR number and head commit before signing. If request creation was skipped because the repository was removed, ask a workspace administrator to review repository access in [Protection](https://app.permissionprotocol.com/c/protection). Confirm that the repository is meant to be connected before restoring access. A failed job alone doesn't prove that a request was created.
5. After an eligible signer approves, rerun the failed job on the same commit. Compare the receipt and the checked commit with the current PR head. If a new commit arrived, inspect the new run before proceeding. Close the example PR without merging.

## Does a failed check prevent merging?

The workflow sets `fail-mode: closed`. GitHub enforces a merge requirement separately. For this example, configure a ruleset or branch protection on `main` requiring **Permission Protocol Deploy Gate**. Review the target branch, enforcement and bypass settings, then verify that GitHub shows the merge blocked while the required check fails. A passing job can still leave other review requirements outstanding.

If you opened a draft, mark it ready and rerun the check. The [workflow triggers](.github/workflows/deploy-gate.yml) determine which events start a new run.

## References

- [Example pull request #35](https://github.com/permission-protocol/pp-demo/pull/35)
- [Deploy Gate action and inputs](https://github.com/permission-protocol/deploy-gate/blob/v2/action.yml)
- [Permission Protocol](https://permissionprotocol.com)
