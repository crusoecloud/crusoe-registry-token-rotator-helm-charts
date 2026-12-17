<!-- chart-version: 1.4.0 -->

## What changed

New value `targetSecret.namespacePrefixes`. Each run also writes the secret into every namespace
whose name starts with one of these prefixes. A namespace created after the install gets the
secret at the next run, with no change to the release.

```yaml
targetSecret:
  namespaces: []
  namespacePrefixes:
    - team-a-
```

The rotator now tries every namespace before it fails. Before, the first namespace that failed
stopped the run, and the namespaces after it kept the old token. A namespace matched by a prefix
that is deleted during the run is skipped.

## Permissions

With `namespacePrefixes` set, the chart binds its ClusterRole with one ClusterRoleBinding instead
of a RoleBinding in each namespace, and adds `get` and `list` on namespaces. The rotator can then
create secrets in every namespace, and update only the secret named in `targetSecret.name`.
Without `namespacePrefixes`, nothing changes.

## Upgrading

`namespacePrefixes` needs the rotator image built from this release. The chart uses the `latest`
tag with `pullPolicy: Always`, so the next run pulls it.

```sh
helm repo update
helm upgrade crusoe-registry-token-rotator crusoe/crusoe-registry-token-rotator \
  --namespace crusoe-system
```
