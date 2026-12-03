<!-- Maintained by /post-ideas. Scoring rules: .claude/content/post-idea-rubric.md -->

# Post Ideas: In Review

The top-ranked ideas awaiting the author's decision, at most 20, in rank order. Approve an idea to move it to `approved.md`; decline it to move it to the backlog's Declined table.

Evidence lines are research leads, not verified citations.

## 1. `log-waits-slowest-reader`: Your Replica Isn't Isolated From Your Primary

- **Research question:** When a read replica, a CDC connector, or a stream consumer falls behind or holds a long read, what does the primary do on its behalf, and who decided that?
- **Origin:** R
- **Scores:** U 5, D 4, S 5, E 5 = **19**
- **Hypothesis:** Any reader whose position the primary must preserve makes the primary keep history for it, so the primary's health is bounded by its slowest reader. A long report on a Postgres standby with `hot_standby_feedback` holds back vacuum on the primary. On an Aurora MySQL replica it grows the writer's undo history. On a SQL Server readable secondary it blocks ghost cleanup on the primary. An abandoned logical replication slot keeps WAL until the disk fills. Systems that don't wait drop the reader instead: Kafka expires idle consumer-group offsets and `auto.offset.reset` silently skips or replays. Every log makes this choice between primary availability and reader completeness. The defaults make it differently per engine, and usually nobody on the team has made it on purpose.
- **Evidence:**
  - AWS, "Aurora MySQL isolation levels" and the "InnoDB history list length increased significantly" proactive insight: long-running queries on Aurora Replicas cause purge lag on the writer; `aurora_read_replica_read_committed` as the mitigation
  - Microsoft Learn, "Active Secondaries: Readable Secondary Replicas": read workloads on a secondary map to snapshot isolation, and long transactions there defer ghost and version cleanup on the primary
  - PostgreSQL docs: `hot_standby_feedback`, `max_slot_wal_keep_size` (PostgreSQL 13), and `idle_replication_slot_timeout` (PostgreSQL 18, default disabled)
  - Apache Kafka KIP-186 (Kafka 2.0): offsets retention raised from 1 day to 7 because consumers offline longer than retention lost their offsets and fell back to `auto.offset.reset`
  - Debezium documentation on WAL growth from stopped PostgreSQL connectors
- **Lens and backing:** Relocate authority. A downstream reader gains authority over the primary's availability without anyone granting it. Backing: Reporting and Production Make Terrible Roommates (`/blog/2026/03/11/reporting-and-production-make-terrible-roommates.html`), the replication-and-consistency guide (`/study-guides/data/replication-and-consistency.html`), the messaging patterns guide
- **Experience:** Aurora, SQL Server, and Snowflake offload in production, if the author has seen a reporting replica or CDC pipeline slow the writer
- **Reader's check this week:** Find the longest-running query on your read replica and check whether it holds back cleanup on the primary (`hot_standby_feedback`, `RollbackSegmentHistoryListLength`, or ghost cleanup on an AG primary). List every replication slot or CDC consumer, and check what `max_slot_wal_keep_size` or log-reuse wait says happens if it stops. For Kafka, compare `offsets.retention.minutes` with your longest planned consumer outage, and check `auto.offset.reset`.
- **Hook:** You moved reporting to a replica to protect the primary. The replica can still reach back into it.
- **Note:** Corrects a claim in the site's own reporting post, which offers a dedicated reporting replica as a way to keep analytical queries "from competing with production traffic". The committed position (separate models for reporting and production) stands, and this strengthens it, but the post should say plainly that it revises that line. Replication lag itself was declined as guide material (`replica-lag-read-your-writes`). This idea is about the opposite direction, the reader's pressure on the writer, which the lag literature doesn't cover. Each engine's behavior is documented separately. The cross-engine mechanism and the "every log must choose" framing are the contribution.
- **Could change if:** The engines' defaults turn out to already bound the damage well enough (feedback off by default, slot limits common in managed services), so that the problem is a rare misconfiguration rather than a default most teams run with.

## 2. `since-cursor-skips-rows`: Your "Changes Since" Query Silently Skips Rows

- **Research question:** When a sync endpoint, outbox relay, incremental ETL, or projection reads "everything after the last ID or timestamp I saw", does it see every committed row?
- **Origin:** R
- **Scores:** U 5, D 4, S 4, E 5 = **18**
- **Hypothesis:** Identity values, sequences, rowversions, and `updated_at` timestamps are assigned when a row is written, not when its transaction commits. Under concurrent writes, a reader that advances a high-water mark past a visible row can pass over a lower-numbered row whose transaction commits a moment later, and it never comes back for it. That loss is silent and permanent, and it hits outbox relays, incremental extracts, mobile sync, and event-store projections alike. The cursor has to be safe at commit time: SQL Server's `MIN_ACTIVE_ROWVERSION`, PostgreSQL's snapshot `xmin`, a CDC log position, or a deliberate lag window with gap detection.
- **Evidence:**
  - Microsoft Learn, `MIN_ACTIVE_ROWVERSION` (Transact-SQL): built for synchronization, because using `@@DBTS` "can miss changes that are active when synchronization occurs"
  - Marten documentation on the async daemon's high-water mark and sequence gaps, and Marten discussion #4953 (projection progress advancing past committed events during concurrent appends)
  - PostgreSQL `pg_current_snapshot()` and `pg_snapshot_xmin()`, and the pgsql-hackers threads on sequence order versus commit order
  - Debezium and other log-based CDC tools as the commit-ordered alternative
- **Lens and backing:** Name the real thing. A sequence number looks like commit order, but it's only allocation order. Backing: Reporting and Production Make Terrible Roommates (`/blog/2026/03/11/reporting-and-production-make-terrible-roommates.html`), the replication-and-consistency guide, the messaging patterns guide (outbox)
- **Experience:** Snowflake loads and integration pipelines at TMI, if any used an ID or timestamp watermark
- **Reader's check this week:** Grep for `WHERE Id > @last`, `RowVersion > @last`, or `UpdatedAt > @since` in sync, outbox, and ETL code. For each one, check whether the cursor comes from a commit-safe source or has a lag window and gap check. If not, two concurrent transactions committing out of order will reproduce the skip in a test.
- **Hook:** Your incremental sync reads every row. Except the ones that committed late.
- **Note:** Event-store and sync-framework authors know this mechanism well (it's why Marten tracks gaps). Application teams writing their own outbox relay or ETL watermark mostly don't. The post has to show it's common outside those libraries, not just restate their docs. Distinct from declined `replica-lag-read-your-writes`, which is about stale reads, not permanently skipped rows.
- **Could change if:** Common outbox and ETL libraries already default to commit-safe cursors, so that only hand-rolled code is exposed, which would make the post a narrower warning.

## 3. `breaker-never-opens-scaled-out`: Your Circuit Breaker Never Opens in Production

- **Research question:** When a service scales out, does each instance's circuit breaker still see enough traffic to trip at the thresholds the team configured?
- **Origin:** R
- **Scores:** U 5, D 4, S 4, E 5 = **18**
- **Hypothesis:** A circuit breaker decides on the traffic one process sees, per client or per endpoint, never across the fleet. Its minimum-throughput gate is a fixed number. Scaling out divides each breaker's sample, so a dependency that is failing for everyone can sit below every instance's minimum, and no breaker opens. .NET's standard resilience handler won't evaluate a failure ratio until it sees 100 calls in a 30-second window: about 3.3 requests per second, per instance, per client. A fleet of ten instances calling a dependency at 30 requests per second in total never trips. The breaker passes in a load test against one instance and is inert in production. Breaker thresholds have to be sized against per-instance traffic, recalculated when the fleet scales, or replaced with a signal aggregated across instances.
- **Evidence:**
  - Microsoft Learn, "Build resilient HTTP apps" (standard resilience handler defaults: failure ratio 10%, minimum throughput 100, sampling duration 30 s, break duration 5 s; the hedging handler's breakers are per endpoint authority)
  - Polly documentation, circuit breaker strategy (`MinimumThroughput`, `SamplingDuration`)
  - Resilience4j documentation, `minimumNumberOfCalls` gating failure-rate evaluation (exact default unverified)
  - Envoy outlier detection (per-host, per-proxy consecutive-error thresholds) as the mesh-level version of the same per-process view
- **Lens and backing:** Name the real thing. The configuration reads as "open at 10% failures", but what it says is "open at 10% failures once this one process has seen 100 calls in 30 seconds". Backing: the drafted retry-load-amplifier post's sources (Builders' Library on retries and timeouts), the resilience and ASP.NET HTTP client guides
- **Experience:** EKS and Lambda services at TMI and Alkami, if a breaker was configured and never observed to open
- **Reader's check this week:** For each breaker, find the minimum throughput and sampling window, then divide the dependency's peak and off-peak call rate by your instance count. If per-instance calls per window fall below the minimum, the breaker can't open. Check whether it's keyed per client name, per endpoint, or per host.
- **Hook:** Your circuit breaker trips at 10% failures. Once each of your ten pods has seen 100 calls in 30 seconds.
- **Note:** Circuit breakers are well covered as a pattern (Nygard, *Release It!*), but the per-instance division of the minimum-throughput gate isn't part of that standard material. Distinct from the drafted retry-load-amplifier post, which is about retries multiplying load, not breakers failing to engage. The post must check whether Polly's or Resilience4j's docs already warn about scale-out. If they state it plainly, this becomes guide material for the resilience guide.
- **Could change if:** Breakers turn out to trip anyway through timeouts piling up in each instance, or production traffic per instance is usually well above 100 calls per 30 seconds, so that only small services are exposed.

## 4. `ambient-context-outlives-request`: Your Tenant Context Outlives the Request

- **Research question:** In a multi-tenant .NET service, where does the current tenant or user context survive past the request that set it?
- **Origin:** R
- **Scores:** U 5, D 3, S 5, E 4 = **17**
- **Hypothesis:** Multi-tenant services put the current tenant in ambient state: an `AsyncLocal`, a field on a pooled `DbContext`, or a database session variable used by row-level security. Each of those lives longer than the request. A timer or background task created during a request captures its `ExecutionContext` and keeps the tenant's `AsyncLocal` value. A pooled `DbContext` keeps custom fields between rentals, and `OnConfiguring` runs only once per instance. A plain `SET app.current_tenant` stays on the physical connection, and transaction-mode PgBouncer hands that connection to the next client. Each layer documents its own case. Together they mean tenant context has to be bound to the unit of work explicitly (set per rental, `SET LOCAL` per transaction, flow suppressed for background work), never inherited from whatever ran before.
- **Evidence:**
  - ASP.NET Core source, `NonCapturingTimer` (suppresses `ExecutionContext` flow so timers don't root `AsyncLocal` values)
  - MongoDB C# driver ticket CSHARP-3997, "ServerMonitor captures execution context for background tasks"
  - Microsoft Learn, EF Core advanced performance topics (context pooling: EF resets its own state but not driver state, and `OnConfiguring` can't carry a tenant ID)
  - Citus Data, "PgBouncer Connection Pooler for Postgres Now Supports More Session Vars" (2024), and the PgBouncer docs' feature table for transaction pooling
  - AWS RDS Proxy documentation on session pinning
- **Lens and backing:** Relocate authority. The unit of work should decide the tenant, but ambient state lets the previous unit of work decide. Backing: the multi-tenant-architecture guide, the ASP.NET dependency injection and EF Core guides, the auth-sessions post's request-bound internal context
- **Experience:** The multi-vertical inventory platform and 200+ banking institutions on one platform, if tenant context was ambient
- **Reader's check this week:** Find where your tenant ID is stored. If it's an `AsyncLocal`, grep for timers, `Task.Run`, and cached lazy initialization reached during requests. If you use `AddDbContextPool`, confirm the tenant is set on every rental, not in the constructor or `OnConfiguring`. If Postgres RLS reads a session variable, confirm it's set with `SET LOCAL` or `set_config(..., true)`, and check what your pooler does with session state.
- **Hook:** Request A set the tenant. Request B inherited it.
- **Note:** The PgBouncer-and-RLS leak has recent blog coverage, and the DbContext pooling warning is in the docs, so neither alone is new. The contribution is that three layers of one stack share the failure, and that tests with one tenant or one instance never show it. The unification test doesn't catch it: no famous incident ties these together and the mechanism has no established name. If a .NET multi-tenancy source (Finbuckle, ABP docs) already covers all three layers, demote to guide material. Principle-adjacent to the auth-sessions post (request-bound context), but that post doesn't cover ambient state outliving the request.
- **Could change if:** The common multi-tenancy libraries already bind the tenant per unit of work at every layer by default, so that only hand-rolled tenant plumbing is exposed.

## 5. `commit-outcome-unknown`: Your Retry Policy Can Commit Twice

- **Research question:** When a database connection drops during commit and a resilience policy retries the transaction, what happens to writes that had already committed?
- **Origin:** R
- **Scores:** U 5, D 3, S 4, E 5 = **17**
- **Hypothesis:** A connection failure during commit leaves the outcome unknown: the server may have committed and lost only the acknowledgement. Connection-resiliency features (EF Core's `EnableRetryOnFailure`, Polly around `SaveChanges`, driver-level retry) treat the failure as transient and replay the unit of work. Writes with database-generated keys then insert twice, and side effects inside the retried block run again. EF Core's own docs describe this, and `ExecuteInTransaction` with a `verifySucceeded` delegate is the fix, but teams turn retries on as a one-line resilience setting without it. A transaction retry is only safe when the unit of work is idempotent or verifies its own commit.
- **Evidence:**
  - Microsoft Learn, EF Core "Connection Resiliency" (transaction commit failure and the idempotency issue; `ExecuteInTransaction` with `verifySucceeded`)
  - Microsoft Learn (EF6), "Handling transaction commit failures" (EF 6.1's commit verification)
  - Microsoft Learn, .NET microservices architecture guide, "Implement resilient Entity Framework Core SQL connections"
  - Jepsen analyses' "indeterminate" outcome class for operations whose result the client never learned
- **Lens and backing:** Name the real thing. A retried commit isn't a retry of a failed operation. It's a second attempt at an operation that may have succeeded. Backing: the drafted retry-load-amplifier post, the EF Core and data-access guides, the loan servicing case study
- **Experience:** Aurora and SQL Server data layers at TMI, if retry-on-failure was enabled
- **Reader's check this week:** Grep for `EnableRetryOnFailure`, `CreateExecutionStrategy`, and Polly policies wrapping `SaveChanges`. For each one, check whether inserts use client-generated keys or a natural unique constraint, and whether anything inside the retried block sends email, publishes a message, or calls another service.
- **Hook:** The commit succeeded. The acknowledgement didn't arrive. Your resilience policy did it again.
- **Note:** EF Core's docs state the problem plainly, so the post can't rest on that alone. It earns a place by showing how often teams enable retries without verification, and by covering side effects inside the retried block, which the docs don't discuss. Distinct from the drafted retry-load-amplifier post (load, not correctness) and declined `idempotency-is-a-contract` (API idempotency keys, not commit ambiguity). Guide-material risk if the investigation finds nothing beyond the EF docs.
- **Could change if:** Commit-time connection loss proves rare enough in practice (managed databases, short commits) that the risk sits below other sources of duplicates, which would make this a footnote in a retries guide.
