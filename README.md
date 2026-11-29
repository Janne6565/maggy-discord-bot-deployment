# maggy-discord-bot-deployment

GitOps manifests for the Maggy Discord bot
([EcoFreshKase/telekom_maggy_discord_bot](https://github.com/EcoFreshKase/telekom_maggy_discord_bot))
on `k3s-01`. Registered in `cluster-deployment` as `apps/maggy-discord-bot.yaml`; ArgoCD syncs
`overlays/main` into namespace `maggy-discord-bot`.

- `base/` — Deployment (1 replica, Recreate), PVC for `/data`, sealed secrets
- `overlays/main/` — namespace + image tag pin (CI-owned)
- `docs/secrets.md` — how to (re)seal the bot token and the ghcr pull secret

No ingress: the bot only connects outward to the Discord gateway.
