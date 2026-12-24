# Artifact Management & Binary Repositories in Production — Cheat Sheet

## The one-liner

Build once, store the artifact immutably with a traceable version, promote the same bytes through environments, and protect the repository like production.

## Repository types

| Type | What it holds | Example |
|---|---|---|
| Hosted | Artifacts your pipelines publish | Internal images in Nexus / ECR |
| Proxy | Cached copies of a public registry | Docker Hub / Maven Central pull-through |
| Virtual / group | One URL over several repos | Single endpoint for developers |

## Rules that prevent incidents

- **Immutable versions:** a published release can never be overwritten; a fix is a new version.
- **Pin by digest** in production deploys; tags are for humans.
- **Build once, promote everywhere:** promotion changes status/metadata, never contents.
- **Traceable tags:** commit SHA and/or semver, plus build metadata (who, which pipeline).
- **Snapshots vs releases:** dev builds disposable, releases permanent — separate repos, separate policies.

## Promotion gates

Tests green → scan clean → (manual approval for prod) → mark approved for the next environment. Audit trail: which artifact, approved by whom, when.

## Retention

- Releases: keep long-term.
- Dev/snapshot builds: keep days to a few weeks.
- Untagged images: delete quickly.
- Never delete: currently deployed artifacts or rollback targets.
- Tools: ECR lifecycle policies, Nexus cleanup tasks, Artifactory cleanup policies.

## Security

- Pipelines push with short-lived OIDC credentials, not stored passwords.
- Least privilege: a service pushes only its own repo, pulls only what it needs.
- Scan on push; block promotion on critical findings.
- Sign artifacts; verify signatures at deploy time.

## Availability

- Registry down = running pods fine, but deploys, rollouts and autoscaling cannot pull.
- Prefer managed (ECR/GAR) or HA self-hosted with backups.
- Per-cluster pull-through cache buys time during upstream outages.
- Small images (multi-stage builds) + same-region registry = fast rollouts.

## Quick commands

```bash
# Tag by commit and push
docker build -t registry.example.com/app:$(git rev-parse --short HEAD) .
docker push registry.example.com/app:$(git rev-parse --short HEAD)

# Digest behind a tag
curl -sI -H 'Accept: application/vnd.docker.distribution.manifest.v2+json' \
  https://registry.example.com/v2/app/manifests/1.0.0 | grep -i docker-content-digest

# Deploy pinned by digest
kubectl set image deployment/app app=registry.example.com/app@sha256:<digest>
```

## Interview traps

- Rebuilding per environment ("it worked in staging" — different artifact).
- Deploying `latest` or a mutable tag to production.
- Cleanup policy deleting the rollback image.
- Long-lived registry passwords in CI variables.
- Treating the registry as a file share instead of tier-one infrastructure.
