# Design and pipeline

Load this file when you design new infrastructure or edit its pipeline. The hard stops in `SKILL.md` still apply.

## Before you design
- Ask for the targets, or state your assumption in numbers: RPO (data loss you accept), RTO (downtime you accept), and the traffic you expect. Pick the cheapest design that meets them.
- Single region is the default. Multi-region doubles cost and adds conflict problems, so build it only when the user asks or the numbers require it.
- Backups go to a second region or account, with delete protection or a retention lock. A backup that was never restored is not a backup, so include a restore test in the plan.
- Prefer managed services (databases, queues, caches) to self-hosting on a cluster, unless cost says otherwise.

## Blast radius
- One state and one account or subscription per environment. A mistake in dev must not reach prod.
- Separate networks for separate tiers. Public access is opt-in, per resource.
- Assign roles to groups or workload identities, never to individual users. Grant the narrowest role at the narrowest scope.

## Storage and data
- Buckets and containers: private, encrypted, versioned (or soft delete on), with a lifecycle rule for old data. Serve public content through a CDN, not an open bucket.
- Give clients short-lived signed URLs (presigned URL on AWS, SAS token on Azure). Never expose the bucket directly.
- Retention for compliance data: use a retention lock, not only a lifecycle rule.

## Logging, monitoring and certificates
- Create logging, metrics and alerts together with the resource, not later: AWS CloudTrail, Azure activity logs and diagnostic settings. You can only investigate what you logged. Set retention explicitly.
- Alert on the SLO, not on every metric. Avoid high-cardinality labels.
- Use managed certificates with automatic renewal. No self-signed certificate in production. Set a minimum of TLS 1.2.

## Containers and clusters
- If the code provisions a cluster, keep workloads stateless and keep data outside the cluster.
- Health checks are separate: `/livez` for the process (a failure restarts the pod) and `/readyz` for dependencies (a failure removes the pod from traffic).

## Pipeline
- Run `tofu plan` on every pull request and post the plan summary. Apply only from the pipeline, on the main branch, behind an environment approval. Protect `main` and require review.
- The pipeline authenticates with OIDC to a narrow, short-lived role. Never store an admin key in CI.
- Build once and promote. The same pinned module version goes dev, then staging, then prod. Only variables differ between environments.
- Run the checks from `SKILL.md` in the pipeline too. Keep it fast, about 10 minutes. Fix or remove a flaky test.
- Pin provider and module sources to trusted registries. Scan them in CI, and record what you depend on.
- In an incident, roll back to the last known-good version first and find the cause later. Snapshot a system before you rebuild it.
