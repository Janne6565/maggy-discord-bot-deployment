# Secrets

Both are SealedSecrets in `base/`, sealed for namespace `maggy-discord-bot`. Plaintext never
enters Git.

## `maggy-bot-token`

Key `BOT_TOKEN`: the bot token from the Discord Developer Portal (app › Bot › Reset Token).
Not the OAuth2 client secret.

```sh
kubectl create secret generic maggy-bot-token -n maggy-discord-bot --dry-run=client -o yaml \
  --from-literal=BOT_TOKEN="$(pbpaste)" \
  | kubeseal --controller-namespace kube-system --format yaml > base/sealed-maggy-bot-token.yaml
```

Reloader restarts the pod after ArgoCD syncs the new secret.

## `ghcr-pull-secret`

The bot image's package is private, like its source repo. A token with **`read:packages`
only**, from an account that can read `EcoFreshKase/telekom_maggy_discord_bot`.

```sh
kubectl create secret docker-registry ghcr-pull-secret -n maggy-discord-bot --dry-run=client -o yaml \
  --docker-server=ghcr.io --docker-username=Janne6565 --docker-password="$(pbpaste)" \
  | kubeseal --controller-namespace kube-system --format yaml > base/sealed-ghcr-pull-secret.yaml
```

## State

`STORAGE.json` (channel IDs, reaction roles, LeetCode links, Provadis cookie) lives on the
`maggy-data` PVC. The old server and its copy are gone; the instance was configured fresh on
the cluster. See the bot repo's README for the setup commands.
