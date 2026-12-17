# Permission Protocol Deploy Gate demo

This template runs a GitHub Actions check on pull requests targeting `main`. It demonstrates how to request approval for a protected change and check the receipt against the pull request commit.

**Want to try this on a repository you already administer?** [Follow the hosted GitHub App guide](https://github.com/permission-protocol/docs#get-a-signed-approval-on-your-own-github-repository). That path uses the App’s approval check and skips this template’s CI credentials.

## Run the Actions example

1. [Create a repository from this template](https://github.com/permission-protocol/pp-demo/generate). Use an isolated repository with GitHub Actions enabled and no production deployment attached.
2. Set the repository’s `PP_API_KEY` Actions secret. The [workflow](.github/workflows/deploy-gate.yml) uses it to verify receipts. A modern key with `receipts.verify` and `deployRequests.create` can also request approval, subject to workspace rules. Set `PP_REQUEST_CREATE_TOKEN` only if your setup uses a separate trusted token. Scope credentials to this example and keep them out of commits, issues and logs.
3. From a new branch in your copy, add a harmless comment to [deploy/config.yml](deploy/config.yml). Open a ready-for-review pull request into `main` with **auto-merge off**. The `protected-paths` pattern flags changes under `deploy/` and `.github/workflows/` for risk assessment. It does **not** limit which pull requests require approval. Even a README edit can require a receipt.
4. Open **Deploy Gate** in the pull request checks. Follow the link to the specific request and verify the repository, PR number and head commit before signing. If you see only the general requests page or a skip reason, [check why the request is missing](SETUP.md#if-there-is-no-signing-link).
5. After an eligible signer approves, rerun the failed job on the same commit. Compare the receipt and the checked commit with the current PR head. If a new commit arrived, inspect the new run before proceeding. Close the example PR without merging.

## Does a failed check prevent merging?

The workflow sets `fail-mode: closed`. GitHub enforces a merge requirement separately. For this example, configure a ruleset or branch protection on `main` requiring **Permission Protocol Deploy Gate**. Review the target branch, enforcement and bypass settings, then verify that GitHub shows the merge blocked while the required check fails. A passing job can still leave other review requirements outstanding.

If you opened a draft, mark it ready and rerun the check. The [workflow triggers](.github/workflows/deploy-gate.yml) determine which events start a new run.

## References

- [Example pull request #35](https://github.com/permission-protocol/pp-demo/pull/35)
- [Deploy Gate action and inputs](https://github.com/permission-protocol/deploy-gate/blob/v2/action.yml)
- [Permission Protocol](https://permissionprotocol.com)
