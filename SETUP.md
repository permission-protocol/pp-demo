# Choose your GitHub setup

## Get a signed approval on an existing repository

Start with the [hosted GitHub App guide](https://github.com/permission-protocol/docs#get-a-signed-approval-on-your-own-github-repository). Ask the workspace owner or admin to confirm the repository connection. Coordinate ruleset changes with your team because they can block other pull requests.

Look for the App’s `permission-protocol/approval` check on the current PR head. This path needs neither a classic personal access token nor the Actions secrets from this template.

## Practice with GitHub Actions in an isolated copy

Follow [Run the Actions example](README.md#run-the-actions-example). This [workflow](.github/workflows/deploy-gate.yml) runs on pull requests targeting `main`. Its job is **Permission Protocol Deploy Gate**. To enforce it, [require that job on the target branch](README.md#does-a-failed-check-prevent-merging).

## If there is no signing link

Check the repository name, PR number and current head SHA in the run. A link to the general requests page can appear even when no request exists.

- **Repository removed.** Confirm that the credentials belong to the intended workspace. Ask its owner to review **Excluded from this workspace** in [Connections](https://app.permissionprotocol.com/c/connections). Keep intentional exclusions in place. If the owner wants to restore the repository, confirm GitHub App access and choose **Reconnect**. Recheck [Protection](https://app.permissionprotocol.com/c/protection) and the branch requirements before relying on enforcement.
- **Missing create scope.** Ask the workspace owner to check the key’s `deployRequests.create` scope or the configured trusted request-create token. Keep credentials out of logs, issues and pull requests.
- **Repository outside the allowlist.** Ask the owner whether the repository belongs in the allowed set. Do not broaden access just to make a practice run pass.

After resolving the cause, check the current head again. Reconnecting a repository does not approve a change.
