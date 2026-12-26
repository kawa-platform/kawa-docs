---
title: Metrics
sidebar_position: 4.5
---

# Metrics

**The gateway serves Prometheus metrics at `GET /metrics` on the admin port by default, or on its own port with `metrics.port`.** Prometheus scrapes it in the Prometheus text format.

The endpoint needs no authentication and is served whether the [admin API](/docs/configuration#admin) is enabled or not. It is configured with [`metrics.enabled`](/docs/configuration#metrics).

:::warning
`/metrics` is unauthenticated. An ingress or proxy that forwards to the admin port, such as the Helm chart's admin ingress or Studio's `/api` proxy, also exposes `/metrics`. Set [`metrics.port`](/docs/configuration#metrics) so `/metrics` is never routed there. Otherwise block the `/metrics` path in that ingress or proxy. The chart and Studio do not block it.
:::

## Configuration

| Field     | Type   | Default      | Description                                                               |
|-----------|--------|--------------|---------------------------------------------------------------------------|
| `enabled` | bool   | `true`       | `false` turns the endpoint off: `/metrics` answers 404.                    |
| `port`    | int    | admin port   | Separate port serving only `GET /metrics`. Unset: the admin port.         |
| `host`    | string | `admin.host` | Bind address of the metrics port. Needs a `port` other than `admin.port`. |

Serve `/metrics` on its own port. The admin port then answers `/metrics` with 404:

```yaml title="gateway.config (metrics)"
metrics:
  port: 9404
```

`host` sets the bind address of that port and defaults to `admin.host`. It is valid only with a `port` that differs from `admin.port`; otherwise the gateway refuses to start.

Turn the endpoint off. Nothing listens on the metrics port and `/metrics` answers 404 everywhere:

```yaml title="gateway.config (metrics)"
metrics:
  enabled: false
```

## Metrics

`api` is the Kafka API name, such as `Produce` or `Fetch`.

| Metric                                  | Labels          | Description |
|-----------------------------------------|-----------------|-------------|
| `kawa_requests_total`                   | `api`, `result` | Requests received. Counted for every request. |
| `kawa_responses_total`                  | `api`, `result` | Responses sent. `result` is `ok` or `error`. |
| `kawa_request_duration_seconds`         | `api`           | Histogram, buckets from 100 µs to 10 s. The total time a client waits: for a request forwarded to a broker, from receipt to the response being handed back to the client, broker time included. Requests the gateway answers itself (ApiVersions, SaslHandshake, SaslAuthenticate, and requests an interceptor answers) are recorded too. |
| `kawa_request_broker_duration_seconds`  | `api`           | Histogram, buckets from 100 µs to 10 s. The broker's share of a forwarded request: from the request being written to the broker connection until the broker's response arrives. Network and Kafka, including a Fetch long poll (`fetch.max.wait.ms`). Recorded only for forwarded requests. |
| `kawa_request_gateway_duration_seconds` | `api`           | Histogram, buckets from 1 µs to 1 s. The time kawa itself adds: the total minus the broker's share, measured per request. For requests the gateway answers itself it equals the total. |
| `kawa_connections_client_active`        |                 | Open client connections. |
| `kawa_connections_broker_active`        |                 | Open broker connections. |
| `kawa_client_received_bytes_total`      |                 | Bytes received on client connections, including TLS. |
| `kawa_client_sent_bytes_total`          |                 | Bytes sent on client connections, including TLS. |

`kawa_requests_total` and `kawa_responses_total` take these `result` values:

- **Requests**: `forwarded`, `routed`, `answered-locally`, `short-circuited`, `rejected-unauthenticated`.
- **Responses**: `ok`, `error`.

Requests the gateway answers itself are timed in `kawa_request_duration_seconds` and `kawa_request_gateway_duration_seconds`, but not in `kawa_request_broker_duration_seconds`. Requests with `result` `rejected-unauthenticated` are counted but not timed.

The endpoint also exports the standard JVM, process and system meters: `jvm_*`, `process_*` and `system_*`.

## Prometheus

Scrape `/metrics` on the admin port, or on the metrics port when [`metrics.port`](/docs/configuration#metrics) is set. With the admin port, in the cluster and with the Service from [Getting started](/docs/getting-started):

```yaml title="prometheus.yml"
scrape_configs:
  - job_name: kawa
    metrics_path: /metrics
    static_configs:
      - targets: ['kawa-gateway.kawa.svc:8080']
```

With `metrics.port: 9404`, the scrape target uses that port instead:

```yaml title="prometheus.yml"
scrape_configs:
  - job_name: kawa
    metrics_path: /metrics
    static_configs:
      - targets: ['kawa-gateway.kawa.svc:9404']
```

The chart's Service exposes only the first listener's port and `admin.port` (see [Configuration](/docs/configuration)). Add the metrics port to the Service before this target resolves in the cluster.

Request rate per API and result:

```promql title="requests per second"
sum by (api, result) (rate(kawa_requests_total[5m]))
```

p99 total latency per API, broker time included:

```promql title="p99 latency"
histogram_quantile(0.99, sum by (le, api) (rate(kawa_request_duration_seconds_bucket[5m])))
```

p99 of the time kawa itself adds per API. Gateway time is recorded per request, so its percentiles are exact; subtracting the broker percentile from the total percentile is not, because percentiles do not subtract.

```promql title="p99 gateway latency"
histogram_quantile(0.99, sum by (le, api) (rate(kawa_request_gateway_duration_seconds_bucket[5m])))
```

## See also

- [Configuration](/docs/configuration): the startup keys these metrics depend on.
