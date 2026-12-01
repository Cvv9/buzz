# CI/CD ownership for the Cvv9 fork

This repository is the VarVik-maintained `Cvv9/buzz` fork. The dated
[deployment record](../DEPLOYMENT.md) identifies the observed relay on the
Azure business host. Suite operations own deployment; a normal Buzz source
merge does not deploy that host.

## Validation

Before opening a pull request, run the web and affected server checks required
by [AGENTS.md](../AGENTS.md); do not run the aggregate `just ci` for the
VarVik web-only scope. The CI workflow runs on pull requests, pushes to `main`
and `release`, and manual dispatch. Its path selection controls which runtime
suites run; native application validation requires explicit authorization.

Docker validation runs on pull requests only when container inputs change.
Cross-platform desktop canaries and mobile release candidates are manual. Helm
workflows remain scoped to their chart paths.

## Publication and deployment

- Relay and push-gateway container publication runs only for an intentional
  `relay-v*` tag or manual rescue dispatch. By default images publish under the
  current repository owner (`ghcr.io/cvv9/...`); repository variables may
  override the registry names.
- Sprig builds publish for `sprig-v*` tags. An operator may manually request a
  rolling `sprig-latest` release; the workflow creates it when the fork does not
  already have one.
- Business-node deployment is owned by `VarVik-Studios/varvik-suite`, which
  consumes an explicitly configured image and performs its own validation and
  health checks.

This separation prevents a fork merge from repeating the full PR suite, trying
to publish into Block's upstream package namespace, or waking production without
an explicit release/deployment action.
