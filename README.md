# Orkestia registry login

Log a GitHub Actions job into the Orkestia registry with **no stored secret**. The job proves who it is with the identity token GitHub issues to it, and gets a one-hour credential for your organization's namespace.

One step covers Docker images, Python packages (pip, uv, twine) and npm packages.

```yaml
permissions:
  id-token: write   # lets GitHub issue the job's identity token
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: orkestia/registry-login@v1
        id: orkestia
        with:
          namespace: acme   # your organization's registry namespace
      - run: |
          docker build -t ${{ steps.orkestia.outputs.registry }}/api:${{ github.sha }} .
          docker push ${{ steps.orkestia.outputs.registry }}/api:${{ github.sha }}
```

The repository must belong to the GitHub organization connected to your Orkestia organization.

## What the step sets up

| Tool | After the step |
|---|---|
| Docker / buildx | `docker login registry.orkestia.dev` is done, with your namespace as the username |
| pip, uv | Requests to `packages.orkestia.dev` are authenticated for this job. Point them at your index: `pip install --extra-index-url "${{ steps.orkestia.outputs.pip-index-url }}" my-package` |
| twine, uv publish | Use the outputs: `twine upload --repository-url "${{ steps.orkestia.outputs.pip-upload-url }}" -u "$ORKESTIA_NAMESPACE" -p "$ORKESTIA_TOKEN" dist/*` |
| npm | Packages in the `@<namespace>` scope, and in any [extra npm scope](#extra-npm-scopes) your organization owns, resolve from and publish to the registry. Other packages still come from the public registry |

The credential is also exported to later steps as `ORKESTIA_TOKEN`, with the username in `ORKESTIA_NAMESPACE`. Nothing is written to your home directory except the Docker login. The pip and npm settings live in the job's temporary directory, which the runner empties after the job.

## Who can push

By default:

| Job | Access |
|---|---|
| Any repository of the connected GitHub organization, any event | pull / install |
| A push or a manual run on the repository's **default branch** | pull and push |
| A tag (`refs/tags/...`) or a job with a GitHub `environment:` | pull and push |
| `pull_request`, including from forks | pull only, always |

An organization admin can replace these defaults with your own rules (by repository, branch or tag, environment, event and workflow) in Orkestia. Ask for less access when a job only reads:

```yaml
      - uses: orkestia/registry-login@v1
        with:
          scope: pull
```

`scope: push` makes the step fail when the job may only pull, instead of failing later at the push.

`namespace` names the registry you log into. Set it: the login then checks only that organization's connection to this repository's GitHub account, so the same GitHub account can be connected to more than one Orkestia organization. Without it the login falls back to an older lookup that refuses an account connected to more than one organization. That fallback will be removed.

## Inputs

| Input | Default | |
|---|---|---|
| `scope` | empty | `pull`, `push`, or empty for the widest access the job is allowed |
| `docker` | `true` | Run `docker login` when Docker is installed |
| `python` | `true` | Authenticate pip and uv to the package index for this job |
| `npm` | `true` | Map the `@<namespace>` scope, and any extra npm scopes, to your npm registry for this job |
| `exchange-url` | Orkestia's | Leave the default |

## Outputs

| Output | Example |
|---|---|
| `namespace` | `acme` |
| `scope` | `push` |
| `registry` | `registry.orkestia.dev/acme` |
| `pip-index-url` | `https://packages.orkestia.dev/acme/simple/` |
| `pip-upload-url` | `https://packages.orkestia.dev/acme/` |
| `npm-registry` | `https://packages.orkestia.dev/acme/npm/` |
| `npm-scopes` | `acme-ui,acme-sdk` (the [extra npm scopes](#extra-npm-scopes), comma-separated; empty when none) |

## Extra npm scopes

Besides `@<namespace>`, your organization may own more npm scopes, for example `@acme-ui` and `@acme-sdk` beside the `acme` namespace. These scopes are claimed for your organization in Orkestia; nothing changes in the workflow. The step maps each of them to `https://packages.orkestia.dev/<scope>/npm/` with the same one-hour credential, prints one `npm: @<scope> packages resolve from ...` line per scope, and lists them in the `npm-scopes` output.

## Jobs longer than an hour

The credential is valid for one hour. Run the step again before a push that starts later than that, or use the Docker credential helper below, which fetches a fresh credential whenever Docker needs one.

## Docker credential helper

`docker-credential-orkestia` lets Docker fetch a credential by itself, with no login step. It needs `bash`, `curl` and `jq`, and a job with `permissions: id-token: write`.

```bash
sudo install -m 0755 docker-credential-orkestia /usr/local/bin/
sudo install -D -m 0644 lib.sh /usr/local/lib/orkestia/lib.sh
# ~/.docker/config.json
{ "credHelpers": { "registry.orkestia.dev": "orkestia" } }
```

Orkestia runner pools come with it installed.

## If the login is refused

The step prints the reason as `orkestia: login refused (<code>: <reason>)`.

| Message | Fix |
|---|---|
| `this job cannot request a GitHub identity token` | Add `permissions: id-token: write` to the workflow or the job |
| `invalid_grant: no organization is federated for this repository owner` | The repository's GitHub organization is not connected to an Orkestia organization. Connect it in Orkestia |
| `invalid_grant: the repository belongs to another organization` | The repository's GitHub organization is connected to a different Orkestia organization |
| `invalid_target: the organization has no active registry` | Turn on the registry for your Orkestia organization |
| `access_denied: no trust rule admits this job` | Your organization's rules do not admit this repository, branch, tag, environment or event. An organization admin can add a rule in Orkestia |
| `invalid_scope: this job may pull, not push` | The job asked for `scope: push` but may only pull (for example a pull request, or a branch other than the default). Remove `scope: push` to log in for pull only |
| `limit_exceeded: ...` | A limit of your organization was reached; the reason says which. When only pushes are paused, a job without `scope: push` still logs in for pull |
| `temporarily_unavailable: ...` | Run the step again |
| `invalid_grant: subject_token was refused` | GitHub's identity token was not accepted, for example because it expired. Run the job again |

## License

MIT
