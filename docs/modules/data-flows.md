---
title: Data flows
sidebar_position: 7
---

# Data flows

**Data flows is a map of which application writes to and reads from which topic, built from the traffic that goes through the gateway.** Use it to see who depends on a topic before you change or delete it. It records who touches what, not how much.

![Applications send requests through the kawa replicas. Each replica records which application writes and reads which topic, writes its changes to the compacted flows topic on the Kafka cluster every 30 seconds, and reads the whole topic back, so every replica builds the same graph](../img/data-flows.svg)

Each replica records the traffic it sees, writes the edges that changed to the flows topic every 30 seconds, and reads the topic back. Every replica therefore builds the same graph, whichever replica a client reached.

The module is off by default. Until it is switched on in Studio's Modules page, nothing is recorded and the Data flows page reports that it is off.

## What is recorded

- **Writes**: an application wrote records to a topic. Only produce requests that carry records count; a produce without records is not a write.
- **Reads**: an application read records from a topic. Only fetch responses that carry records count.
- **Consumer groups**: the group a read belongs to, learned from the group and offset requests of the client.
- **First and last seen**: when an edge was first and last active. Last seen is kept to within 5 minutes: an edge is rewritten only once its last seen has moved 5 minutes on.
- **Transactional lineage**: records of one topic end up in another. Exact, because it is seen in a transaction: the application read topic A, committed the offsets of a group and wrote topic B, all in one transaction that committed.
- **Inferred lineage**: one application reads topic A and writes topic B, outside a transaction. Likely, not certain: see [Limits](#limits).
- **Kafka Streams**: the internal `-repartition` and `-changelog` topics of a Streams application that no other application uses are folded into the application. The application then appears to read the source topics and write the sink topics directly.
- **Kafka Connect**: a connector's clients are named after the connector, so a connector shows as one application.
- **Applications**: named from the client id, with the instance number and any UUID removed, so the instances of one application count together. A consumer with a default, library-generated client id is named after its consumer group first, and is unnamed only when it has no group. A client without a usable client id is shown in Studio as an unnamed client under its principal. It may be several applications. Setting `client.id` gives it a name.

## What is not recorded

- **Rates and volumes**: no message counts, bytes or rates.
- **kawa's own traffic**: what the gateway sends itself, including the reads and writes of the flows topic, is not recorded.
- **Denied requests**: a request that [access control](/docs/modules/rbac) or [governance](/docs/modules/governance) refuses never appears, because the flow capture runs after those checks.

## Keeping the graph small

- **Internal topics**: Kafka Streams internal topics are folded into their application, as described above.
- **System topics**: topics whose names start with `__` (such as `__consumer_offsets`), plus `_schemas`, `connect-configs`, `connect-offsets` and `connect-status`, are left out. Naming one of them in the Flows tab still shows who writes and reads it, but no lineage through it.
- **Window**: the graph shows the edges whose last seen is within the window you choose: `15m`, `1h`, `24h`, `7d` or `30d`. Edges older than [`dataFlows.retention`](#configuration) are removed, so no window reaches further back than the retention.

## Using it in Studio

The **Data flows** page is in the **Kafka** section of the menu. Only the on/off switch is under Modules. The page starts with a table of topics and applications, most recently active first. Tabs show topics nobody reads, topics nobody writes and unnamed clients, and a name filter narrows the table. Choosing a row puts it on the canvas, where more topics, applications or principals can be added. The canvas shows what is around them within the chosen window. **Direct connections** shows their immediate neighbourhood. **Everything downstream** follows the data from the topics on the canvas through lineage, adding what is downstream. It is offered only when the canvas holds topics; with only applications or principals on it, it is not offered.

Every topic has a **Flows** tab in its detail drawer, which shows the same neighbourhood for that topic. The tab appears only while the module is on.

AI agents can ask the same questions through the [MCP server](/docs/modules/mcp#tools), for example which applications consume from `orders`.

## Configuration

| Setting                  | Kind    | Default        | Description                                                                                                                 |
|--------------------------|---------|----------------|-----------------------------------------------------------------------------------------------------------------------------|
| `modules` `data-flows`   | Dynamic | off            | Records flows while on. Switched on and off in Studio's Modules page.                                                        |
| `dataFlows.retention`    | Dynamic | `30d`          | How long an edge is kept after it was last seen. `<number><m\|h\|d>`, for example `12h`. Ten or more digits keep flows for ever. Changed on Studio's Modules page, or through the admin API. |
| `flowsTopic`             | Static  | `__kawa_flows` | The compacted topic that holds the flows, in `gateway.config`. Created on the cluster when the module is switched on, if missing. |

The gateway creates the flows topic with one partition and `cleanup.policy=compact`. An existing topic is used as it is, and the gateway logs a warning when it is not compacted or does not have one partition.

## Metrics

The module exposes these meters on `/metrics`. Each one is per replica.

| Metric                            | Type    | Counts                                                                                          |
|-----------------------------------|---------|-------------------------------------------------------------------------------------------------|
| `kawa_flows_edges`                | gauge   | Edges this instance tracks.                                                                     |
| `kawa_flows_dropped_total`        | counter | Captures not recorded because a cap was full: 50,000 cells, open transactions or lineage entries. Edges past the 50,000 edge cap are not counted here; see [Limits](#limits). |
| `kawa_flows_flush_errors_total`   | counter | Failed writes to the flows topic.                                                               |
| `kawa_flows_capture_errors_total` | counter | Requests the capture failed to record.                                                          |

## Broker ACLs

The gateway's broker principal, the identity in [`auth.brokerAuth`](/docs/configuration), needs these ACLs on the flows topic. Use the name of your `flowsTopic`.

| Resource                    | Operations                             | Used for                                                              |
|-----------------------------|----------------------------------------|-----------------------------------------------------------------------|
| Topic `__kawa_flows`        | `DESCRIBE`, `DESCRIBE_CONFIGS`, `CREATE` | Checking the topic, and creating it when it is missing.               |
| Topic `__kawa_flows`        | `DESCRIBE`, `WRITE`                    | Writing the flow records.                                             |
| Topic `__kawa_flows`        | `DESCRIBE`, `READ`                     | Reading the whole topic into each replica's graph.                    |
| Cluster                     | `IDEMPOTENT_WRITE`                     | The idempotent producer that writes the records.                      |

The reader consumes without a consumer group, so it needs no group ACL. Without the topic ACLs the gateway logs that the flows topic could not be provisioned, or could not be read, and it tries again.

## Limits

- **Inferred lineage is a guess.** It pairs everything an application reads with everything it writes. An application that reads `orders` and separately writes `audit` shows an edge from `orders` to `audit`. Use inferred lineage to find where to look, then confirm it.
- **Exact lineage needs a transaction.** A read-process-write in one committed transaction is exact. A plain consume-then-produce loop, the common case, shows as inferred.
- **Groups and exact lineage need one replica.** Consumer groups and transactions are tracked in memory by the replica that sees their requests. If a client's requests reach different replicas, its group or transaction is split and the graph misses or fragments it (kawa-gateway#224).
- **Freshness.** Last seen lags by up to 5 minutes, and a new edge appears at the next flush, up to 30 seconds later. After a restart a replica writes nothing until it has read the flows topic to the end.
- **Caps per replica.** The graph holds at most 50,000 edges. Edges past that are dropped, and the graph reports how many as a warning. The capture holds at most 50,000 cells, 50,000 open transactions and 50,000 lineage entries. Captures it cannot hold are counted in `kawa_flows_dropped_total`, see [Metrics](#metrics).

## See also

- [Configuration](/docs/configuration): where `flowsTopic` and the module state live.
- [Access control](/docs/modules/rbac): the ACLs that decide which requests reach the flow capture.
