# Poorvank Bhatia

I build data infrastructure. My work spans stateful stream processing, cost attribution, and platform efficiency. At Uber, I worked on a self-serve Apache Flink platform that helped teams deploy and operate streaming pipelines.

## Selected Apache Flink contributions

- **[Pluggable batching for async sinks](https://github.com/apache/flink/pull/26274)** — Implemented a way for connector authors to define how records are grouped into batches without rewriting the async sink.
- **[Cassandra Table Source](https://github.com/apache/flink-connector-cassandra/pull/35)** — Added support for reading Cassandra tables directly from Flink SQL, not just through the DataStream API.
- **[Source API migration for state recovery tests](https://github.com/apache/flink/pull/26943)** — Migrated Flink’s changelog state backend recovery tests from the legacy source API to Source V2.

## Proposals and work in progress

- **[Cassandra Sink V2](https://github.com/apache/flink-connector-cassandra/pull/38)** — Open first-phase implementation of the new Cassandra sink.
- **[Column-level sharing in Delta Sharing](https://github.com/delta-io/delta-sharing/issues/1001)** — Proposed that the provider return files containing only the columns it has approved for sharing.

I’m interested in how Apache Iceberg and Delta Sharing handle a practical problem: making data easier to share without giving up control over what readers can access.
