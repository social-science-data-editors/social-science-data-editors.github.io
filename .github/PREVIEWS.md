# Pull request previews

Every pull request is built by `workflows/pr-build.yml`. `workflows/pr-preview.yml`
then publishes the result to Cloudflare Pages and comments the link on the pull request.

| Pull request from | Preview |
|---|---|
| a branch of this repository | published automatically |
| a fork | published after a maintainer approves it |

## Approving a preview for a fork

1. Look at the changes in the pull request.
2. Follow the "review and approve" link in the preview comment.
3. Click **Review deployments**, tick `preview-fork`, then **Approve and deploy**.

Each new push to the fork needs a new approval. For first-time contributors, GitHub
may also ask a maintainer to approve the *PR build* run first, on the pull request itself.

## One-time setup

1. In Cloudflare, create a Pages project (direct upload) named like this repository,
   in lowercase and with `.` and `_` replaced by `-`.
2. Add the repository secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.
   Without them, no previews are published.
3. Under Settings → Environments, create `preview-fork` and add the maintainers as
   **required reviewers**, with deployments limited to the default branch. Previews
   of forks fail if there are no required reviewers.

## Limitations

- `workflow_run` workflows run from the default branch: changes to `pr-preview.yml`
  take effect only once merged.
- Links to sites served by other repositories (such as `/reference/`) do not work in a preview.
