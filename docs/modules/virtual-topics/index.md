---
title: Virtual topics
sidebar_position: 1
---

# Virtual topics

**A virtual topic is to a Kafka topic what a SQL view is to a table.** It is a topic name that exists only on the gateway, backed by a physical topic and optionally filtered. Clients produce, consume, commit offsets and join groups on it like on any topic, within the [limits of shared physical topics](#shared-physical-topics). Nothing is copied: partitions, offsets, retention and storage are the physical topic's.

![Consumers use the virtual topics orders.eu, orders.us and orders, backed by the physical topic orders-v2, next to the ordinary physical topic payments, which passes through unchanged](../../img/virtual-topics.svg)

That makes the topic name an interface you control, independent of where the data lives:

- **An alias for clients**: clients use `orders`; the data is in `orders-v2`.
- **Filtered views without copies**: one physical topic, many consumer-specific views. No stream-processing job, no duplicate storage; filtered records never leave the gateway.
- **Per-view access**: ACLs apply to the virtual name, so a team can read `orders.eu` but not `orders-v2`.
- **Hidden physical layout**: a client sees a physical topic under its own name only if it may DESCRIBE it, and sees each virtual topic under its own name if it may DESCRIBE that virtual topic. The physical layout is hidden only through [access control](/docs/modules/rbac): without RBAC, every client may DESCRIBE every topic, so clients see the physical topic and its virtual topics and can come to depend on its name. Other physical topics stay visible and usable as before.

## Definition

| Field                 | Default  | Description                                                                         |
|-----------------------|----------|-------------------------------------------------------------------------------------|
| `name`                | required | Name clients use. Unique on the gateway.                                            |
| `topic`               | required | Physical topic. Need not exist yet. Changing it under running consumers is not supported: they can skip records.                                                 |
| `filter`              | none     | [Consume filter](#filters).                                                         |
| `valueFormat`         | none     | [Value format](#value-formats), so `cel` filters see decoded values. Required with value steps or `convert`. |
| `transformations`     | none     | [Transformation](/docs/modules/virtual-topics/transformations) steps, applied in order to each record on fetch. |

A name that is both virtual and physical resolves to the virtual topic.

A virtual topic has its own topic id, which clients can look it up by, for example with `Admin.describeTopics`. The id stays the same as long as the virtual name and the physical topic do. It can be unknown for about 10 seconds after the physical topic was created or recreated.

## Shared physical topics

Several virtual topics can be backed by the same physical topic, such as `orders.eu` and `orders.us` on `orders-v2`. The broker keeps records, fetch positions and committed offsets per physical partition, so two of those names in one request or one consumer group would collide:

- **One name per request**: a produce, fetch, list-offsets, offset-commit or offset-fetch request that names two virtual topics backed by the same physical topic is refused with `INVALID_REQUEST` and not sent to the broker.
- **One name per producer**: to write to several of them, use one producer per virtual topic.

:::warning[One virtual topic per physical topic in a consumer group]

Multiple virtual topics backed by the same physical topic are not supported in one consumer group. The broker keeps one committed offset per group and physical partition, so the virtual topics overwrite each other's progress and consumers skip or reread records.

The gateway refuses this only when a single consumer subscribes to them. You get **no error** when:

- two consumers in the group each subscribe to a different one, such as `orders.eu` and `orders.us`
- the group switches from one to the other later, and resumes from the old one's offsets
- a `classic` consumer subscribes to a virtual topic and its physical topic, such as `orders.eu` and `orders-v2`

**You can still read them all**: give each virtual topic its own consumer group, for example one group for `orders.eu` and another for `orders.us`. Each group then keeps its own offsets.

:::

## Consumer group protocols

Consumers can use both group protocols on a virtual topic: `classic`, and `consumer` from [KIP-848](https://cwiki.apache.org/confluence/display/KAFKA/KIP-848%3A+The+Next+Generation+of+the+Consumer+Rebalance+Protocol).

### Subscribing with a pattern

Kafka has two ways to subscribe with a regex. They look alike, but differ in who matches the topic names:

| | `Pattern` | `SubscriptionPattern` |
|---|---|---|
| Class | `java.util.regex.Pattern` | `org.apache.kafka.clients.consumer.SubscriptionPattern` |
| Matched by | the consumer | the Kafka broker |
| Group protocol | `classic` and `consumer` | `consumer` only |
| With virtual topics | supported | **not supported** |

```java
// Supported: the consumer matches the topic names it gets from the gateway
consumer.subscribe(Pattern.compile("orders\\.eu.*"));

// Not supported: the broker matches, and it knows only physical topics
consumer.subscribe(new SubscriptionPattern("orders\\.eu.*"));
```

:::warning[`SubscriptionPattern` is not supported]

While the virtual topics module is on, the gateway refuses every `SubscriptionPattern`, also one meant for a physical topic. The consumer fails with an `InvalidRequestException`.

The broker does not know virtual topics. With the pattern `orders.*`, a consumer would read the physical topic `orders-v2` without the filters of `orders.eu` and `orders.us`.

:::

Make sure a `Pattern` does not match several topics backed by the same physical topic. For example, `orders.*` matches both `orders.eu` and `orders.us`, and [one consumer group cannot read both](#shared-physical-topics).

## Filters

Applied during Fetch. `type` selects the filter:

| Type               | Keeps a record when                                     | Fields            |
|--------------------|---------------------------------------------------------|-------------------|
| `headerEquals`     | header `header` equals `value`                          | `header`, `value` |
| `headerContains`   | header `header` contains `value`                        | `header`, `value` |
| `headerStartsWith` | header `header` starts with `value`                     | `header`, `value` |
| `headerMatches`    | header `header` fully matches regex `value` (anchored)  | `header`, `value` |
| `cel`              | the [CEL](https://cel.dev) `expression` is `true`       | `expression`      |

Every filter also takes `errorHeader` (default `true`), see [error headers](#error-headers).

An invalid `headerMatches` regex is rejected when the topic is written.

CEL bindings:

| Binding     | Type                     | Notes                                                                 |
|-------------|--------------------------|-----------------------------------------------------------------------|
| `key`       | string                   | `""` without a key.                                                   |
| `value`     | string or decoded value  | Raw string, or with a `valueFormat` the decoded record (`value.region`). |
| `headers`   | map(string, string)      | Test presence with `has(headers.region)`.                             |
| `timestamp` | int                      | Epoch milliseconds.                                                   |

Examples as [`VirtualTopic` operator resources](#virtualtopic-operator-resource):

```yaml title="VirtualTopic orders.us: header filter"
apiVersion: kawa-platform.github.io/v1alpha1
kind: VirtualTopic
metadata:
  name: orders.us
spec:
  physicalTopic: orders-v2
  filter:
    type: headerEquals
    header: region
    value: us
```

```yaml title="VirtualTopic orders.eu: CEL filter"
apiVersion: kawa-platform.github.io/v1alpha1
kind: VirtualTopic
metadata:
  name: orders.eu
spec:
  physicalTopic: orders-v2
  filter:
    type: cel
    expression: headers.region == "eu" && value.severity != "nominal"
```

Filtering drops records from the fetched batches without renumbering: surviving records keep their physical offsets and dropped ones leave gaps, as on a compacted topic. Commits, seeks and rebalances work unchanged. CEL expressions are compiled once, when the filter is created.

## Value formats

| Type   | Value                                                                                                     |
|--------|-----------------------------------------------------------------------------------------------------------|
| `json` | A JSON document.                                                                                          |
| `avro` | Schema registry wire format. Needs the cluster's [`schemaRegistry`](/docs/configuration#schema-registry). |
| `xml`  | An XML document. Elements become fields, attributes `@name` fields; every scalar is a string.            |

`onDecodeError` applies to a record whose value does not decode, or that the [transformations](/docs/modules/virtual-topics/transformations#errors) cannot transform: `skip` (default) drops it, leaving an offset gap, `include` delivers it as stored (unfiltered, untransformed), `fail` delivers the records before it, then fails its partition with `CORRUPT_MESSAGE`, and a Java consumer's `poll()` throws a `KafkaException`. An unreachable schema registry is not a decode error. See [Errors](/docs/modules/virtual-topics/transformations#errors).

When transformations encode values as `avro`, it needs `subject` (and optionally `version`); as `xml`, it needs `root`. A topic with only header steps encodes nothing and needs neither. See [Formats](/docs/modules/virtual-topics/transformations#formats).

### Error headers

Under `include`, a record the filter cannot decode is delivered as if it matched, and one a transformation fails on is delivered with its stored value, untransformed. Such a record carries headers that say why:

| Header             | Value                                                                                          |
|--------------------|------------------------------------------------------------------------------------------------|
| `kawa-error`       | Exception type and message, e.g. `PayloadDecodeException: record value is not valid JSON at line 1, column 1`. Cut at 256 characters. |
| `kawa-error-stage` | `filter` or `transformation`.                                                                  |
| `kawa-error-step`  | Transformations only. 0-based index of the failing step.                                       |

- **Payload**: the reason never contains record content or a stack trace; it names types, field paths and parse locations.
- **Step**: a value that does not decode counts as the first value step; a result that does not encode counts as the `convert` step, or the last value step without one. Header steps never fail.
- **Header steps**: the error headers are added after them, so a header step cannot remove or overwrite them.
- **Existing headers**: kept. A `kawa-error*` header the record already had is replaced, not repeated.
- **Opt-out**: set `errorHeader: false` on the filter or on a transformation step. Default `true`. A record that filter or step fails on is still delivered, without the headers.
- **Other policies**: `skip` and `fail` never add the headers.

```yaml title="VirtualTopic orders.eu: no error headers from the filter"
apiVersion: kawa-platform.github.io/v1alpha1
kind: VirtualTopic
metadata:
  name: orders.eu
spec:
  physicalTopic: orders-v2
  valueFormat:
    type: json
    onDecodeError: include
  filter:
    type: cel
    expression: value.region == "eu"
    errorHeader: false
```

## Managing

Create virtual topics in Studio, or declare them as `VirtualTopic` resources with the operator. Changes are checked by [governance](/docs/modules/governance) and apply live. A virtual topic owned by the operator can only be changed through its resource.

### `VirtualTopic` operator resource

Requires the [Kubernetes operator](/docs/operator).

```yaml
apiVersion: kawa-platform.github.io/v1alpha1
kind: VirtualTopic
metadata:
  name: orders-eu
  namespace: team-a
spec:
  virtualTopic: orders.eu
  physicalTopic: orders-v2
  filter:
    type: headerEquals
    header: region
    value: eu
```

| Field                 | Description                                                                         |
|-----------------------|-------------------------------------------------------------------------------------|
| `physicalTopic`       | Required. `topic` above.                                                            |
| `virtualTopic`        | `name` above. Defaults to `metadata.name`; set it for names Kubernetes rejects. Immutable. |
| `filter`, `valueFormat`, `transformations` | As above.                               |
| `deletionPolicy`      | `Delete` (default) removes the virtual topic on deletion, `Retain` keeps it.        |

Ownership, adoption and status are described in [Kubernetes operator](/docs/operator#ownership).
