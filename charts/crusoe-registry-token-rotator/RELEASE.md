<!-- chart-version: 1.5.0 -->

## What changed

Rotator runs no longer pile up. When the credentials secret is missing, each scheduled pod used to
wait in `CreateContainerConfigError` indefinitely, and with the default `concurrencyPolicy: Allow`
a new one joined every run. When the secret appeared, they all started, and each minted a token.
The CronJob now defaults to:

```yaml
concurrencyPolicy: Forbid
startingDeadlineSeconds: 600
activeDeadlineSeconds: 300
backoffLimit: 2
```

All four can be overridden in values.

New, off by default: `installJob.enabled` runs the rotator once as a Helm `post-install` hook, so
the pull secret exists right after install instead of at the first scheduled run. Under Argo CD it
runs as a PostSync hook on every sync. If it fails, for example because the credentials secret does
not exist yet, the install or sync fails after `activeDeadlineSeconds`.

## Upgrading

```sh
helm repo update
helm upgrade crusoe-registry-token-rotator crusoe/crusoe-registry-token-rotator \
  --namespace crusoe-system
```

If you upgrade with `--reuse-values`, use `--reset-then-reuse-values` instead. `--reuse-values`
keeps only the values of the old release, so the new CronJob defaults above do not apply.
