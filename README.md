# anthropic

Declarative configuration of my [Anthropic](https://www.anthropic.com) organization, as
Kubernetes resources that [Crossplane](https://www.crossplane.io/) reconciles with
[`provider-anthropic`](https://github.com/devantler-tech/provider-anthropic).

This is one portfolio's Anthropic configuration, not a general-purpose tool. The
[platform](https://github.com/devantler-tech/platform) applies every release of this
repository. Nothing here is a credential: the provider signs in with its own pod's identity,
and the objects are adopted by name, so their IDs stay on the cluster.

## What it declares

| Resource | Anthropic object | What it is for |
| --- | --- | --- |
| `Workspace` `kagent-agentic-engineer` | the workspace of the same name | where the kagent lanes' Claude API usage is billed |
| `ServiceAccount` `kagent-agentic-engineer` | the service account of the same name | the developer identity those calls act as |
| `FederationIssuer` `platform-prod` | the production cluster's issuer, named `platform-prod` | trusts the cluster's service-account tokens, by its public key; only ever observed (see below) |
| `FederationRule` `platform-prod-kagent-lane` | the rule of the same name | lets the platform's model proxy trade its token for a Claude API access token |

All four already exist and were adopted in place, so nothing was recreated. The provider
corrects a setting that differs from these files, except on the issuer, which it only observes.
It never creates or archives any of them: a new object would have another ID, and the model
proxy would lose its access. CI refuses a resource that may be created or deleted.

What is not declared here stays outside Git on purpose:

- **The provider's own sign-in.** It uses a federation rule with the `org:admin` scope, which
  only the Claude Console can create. The platform's runbook covers it.
- **Changes to the `platform-prod` issuer.** The provider's own sign-in rule trusts this issuer too,
  because the Console allows one issuer per URL, and Anthropic lets only the Console change an
  issuer that an `org:admin` rule uses. So the issuer is declared and observed here, but a new
  signing key after a service-account key rotation is pasted in the Console.
- **The workspace's monthly spend limit.** The Admin API has no field for it, so it is set in
  the Console.

## Render locally

You need Git and `kubectl` with its built-in Kustomize command. No Anthropic account,
credentials or cluster are needed:

```sh
git clone https://github.com/devantler-tech/anthropic.git
cd anthropic
kubectl kustomize deploy
```

Success is a zero exit status and four rendered resources. The render does not apply
anything or contact Anthropic.

CI also checks every field against the provider's own schema with
[`crossplane resource validate`](https://docs.crossplane.io/latest/cli/command-reference/), for
the provider release the platform pins. To run that check locally, you need the Crossplane
CLI v2 (CI pins `CROSSPLANE_CLI_VERSION`; v1 has only `beta validate`), network access,
`curl` and `yq` (v4). `CROSSPLANE_IMAGE` is the Crossplane version CI pins in
[`ci.yaml`](.github/workflows/ci.yaml):

```sh
kubectl kustomize deploy > "${TMPDIR:-/tmp}/anthropic-manifests.yaml"
CROSSPLANE_IMAGE=xpkg.crossplane.io/crossplane/crossplane:v2.4.3 \
  bash scripts/validate-crossplane-schemas.sh "$(command -v crossplane)" "${TMPDIR:-/tmp}/anthropic-manifests.yaml"
```

Expect `0 failure cases`. A misspelled field, a wrong value type, a missing required field
or a kind no schema covers makes the check fail.

## Release and delivery

semantic-release releases a merged change to `main` only when its type releases: `feat`, `fix`,
`perf`, `build(deps)` or a breaking change. Other types, such as `docs`, `chore` or `ci`, merge
without a release, so a change to `deploy/` needs a releasing type to reach the platform. The
release tag publishes `deploy/` as a signed OCI artifact, and the platform applies the newest
stable release.

## License

[Apache-2.0](LICENSE)
