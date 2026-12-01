# Docker release timestamps for Forgejo/Gitea registries (renovatebot/renovate#48525)

This repository has one Dockerfile that uses `codeberg.org/k8s-gateway/k8s_gateway:1.9.2` from Codeberg's Forgejo container registry, and sets `minimumReleaseAge` to `14 days`.

## Current behavior

The Docker datasource only gets release timestamps from Docker Hub.
Tags of `codeberg.org/k8s-gateway/k8s_gateway` have no `releaseTimestamp`, so with the default `minimumReleaseAgeBehaviour` (`timestamp-required`) every update is held back.
The Dependency Dashboard lists the updates as pending, and they never become old enough to be proposed.

## Expected behavior

Renovate reads each tag's push time from the Forgejo packages API (`GET https://codeberg.org/api/v1/packages/k8s-gateway?type=container&q=k8s_gateway`) and uses it as the `releaseTimestamp`.
Tags pushed more than 14 days ago are proposed as usual, and only newer tags stay pending until they are 14 days old.

For example, `1.10.0` was pushed on 2026-10-30, so Renovate proposes it.
`1.11.0` (pushed 2026-11-28) and `1.12.0` (pushed 2026-11-30) are listed as pending until they are 14 days old.

## Link to the Renovate issue or Discussion

- PR: https://github.com/renovatebot/renovate/pull/48525
- Discussion: https://github.com/renovatebot/renovate/discussions/45636
- Related issue: https://github.com/renovatebot/renovate/issues/37196
