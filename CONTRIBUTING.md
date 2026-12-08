# Contributing

This repository holds one portfolio's Anthropic configuration. Discuss a change in
an [issue](https://github.com/devantler-tech/anthropic/issues) first.

Never put an Anthropic ID, an API key or an access token in an issue, a pull request or a
file. Report a security problem through this repository's private
[Report a vulnerability](https://github.com/devantler-tech/anthropic/security/advisories/new)
form.

To change a resource, edit its file in `deploy/`, render with `kubectl kustomize deploy`, and
open a pull request with a Conventional Commit title. CI validates every field against
the provider's schema; see [README.md](README.md#render-locally) to run that check locally.
