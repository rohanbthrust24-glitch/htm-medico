# 0018 Redpanda: closed source and a new licence since November 2026
Status: Proposed (project owner to decide, legal to confirm) · Date: 24/12/2026 · Decider: project owner
## Context
The plan chose Redpanda for jobs and telemetry (ADR 0003, 0013). In November 2026 that changed (checked on 23/12/2026):
- The source repository `redpanda-data/redpanda` is **archived**. Images are still released: v26.3.2 on 09/12/2026.
- The free edition has a new licence, dated 05/11/2026. It allows production use on **at most 50 cores in total, over all clusters and environments of the company, non-production included**. Laptops and CI containers count too. It is for "Your internal business purposes only", revocable, without support, and forbids offering Redpanda itself as a streaming or queuing service.
- From 26.3 a cluster over 50 cores without a licence key cannot upgrade to the next feature release. Tiered storage, continuous balancing and audit logging need a paid licence.

Our plan needs 6 cores in production, and 12 more with the telemetry cluster. The number is not the problem. Two things are: we can no longer read or fix the source, and HTM Medico serves other companies, so legal must confirm that this is "internal business purposes". Our reading: customers never reach Redpanda or create topics, so it is not a "Streaming or Queuing Service". That is not legal advice.
## Decision (proposal)
Stay on Redpanda now: nothing is in production, and the application speaks the Kafka protocol through `franz-go`. Before the first production deployment:
1. Legal confirms the licence for our use.
2. We use no paid feature, and count the cores of every environment once a quarter.
3. The drills run against Apache Kafka once, so that a move is known work and not a hope.
## Consequences
`infra/ha` uses v26.3.2, the newest stable release, under the new licence. The `make up` stack and the container tests still use older versions, which came out before it (follow-up REDPANDA-26.3). Runbook and dashboards use Redpanda's metric names and `rpk`; a move to Kafka changes both.
## Alternatives considered
- **Apache Kafka 4.4.0** (22/10/2026, Apache 2.0, no ZooKeeper): the natural replacement, same protocol. Needs a JVM and more memory per broker. We have not tested it.
- **Paid Redpanda licence:** support and tiered storage; price not requested.
- **Amazon MSK or SQS:** the owner chose self-managed (MASTER-PLAN §8.10).
## Sources
<https://github.com/redpanda-data/redpanda> · <https://www.redpanda.com/legal/redpanda-community-edition-license> · <https://docs.redpanda.com/streaming/current/get-started/licensing/overview/> · <https://docs.redpanda.com/streaming/current/reference/releases/redpanda/> · <https://hub.docker.com/r/apache/kafka/tags>
