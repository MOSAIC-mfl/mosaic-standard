# Access, keys and permissions

What MOSAIC's automation relies on across repositories: which keys exist, where they are kept,
what they can do and what to do when someone leaves. It names keys and settings, never their
values. The API's own security (what it reads, what it exposes) is in
[mosaic-api/docs/security.md](https://github.com/MOSAIC-mfl/mosaic-api/blob/main/docs/security.md).

## What is public

Everything in the MOSAIC-mfl repositories is public: code, records, landscape profiles and the
published catalogue. Contact e-mails in records are public by project decision. Nothing secret is
kept in a repository: keys live in GitHub secrets or in Jenkins credentials. Local `.env` files
are ignored by git.

## GitHub

| What | Where | Can do | Notes |
|---|---|---|---|
| Organisation owners | MOSAIC-mfl | Everything | Keep at least two owners with institutional accounts |
| Branch protection | every `main` | Requires a pull request, its checks, one-commit merge | Applies to maintainers too |
| `github-pages` environments | website, catalog | Deploy Pages | Restrict deployments to `main` (Settings → Environments) |
| GitHub App "MOSAIC catalog notifier" | owned by the organisation; installed on mosaic-api only | Contents: read and write on mosaic-api, used only to send `repository_dispatch` | Its id and private key are the secrets `NOTIFIER_APP_ID` and `NOTIFIER_APP_KEY` of catalog. Since the static copy of the API was retired nothing listens to the notice; the App, its secrets and the catalogue's `notify-api` job can be removed |
| `GITHUB_TOKEN` of each workflow | every workflow | Only what the workflow's `permissions:` grant | Workflows declare the least they need |

## Hugging Face

| What | Where | Can do | Notes |
|---|---|---|---|
| Organisation admins | MOSAIC-CGIAR | Create and change the explorer datasets | Keep at least two admins; write tokens are personal and never stored in a repository |

## CIAT server and Jenkins

| What | Where | Can do | Notes |
|---|---|---|---|
| Jenkins job | CIAT Jenkins, `Jenkinsfile` of mosaic-api | Deploys the API over SSH | Give at least two people access to the job |
| `mosaic_api_host` | Jenkins credential (Secret text) | The server's address | |
| `mosaic_api_deploy` | Jenkins credential (SSH Username with private key) | Logs in as the deploy user that owns `/opt/mosaic-api` | Its public key is in that user's `~/.ssh/authorized_keys`. Rotate it when someone with access leaves |
| Server user and environment | CIAT server, managed by CIAT IT | Runs the API on port 4201 | The API needs outbound https to the hosts in `config/mosaic-api.server.yaml` only |

## When someone leaves

1. Remove them from the GitHub organisation and from MOSAIC-CGIAR on Hugging Face.
2. If they could reach Jenkins or the server: remove their Jenkins access, generate a new SSH key
   for `mosaic_api_deploy`, replace the public key on the server and the credential in Jenkins.
3. If they held the GitHub App's private key outside GitHub: generate a new key in the App's
   settings, update `NOTIFIER_APP_KEY` in catalog and delete the old key.
4. Check that each list above still has at least two people.
