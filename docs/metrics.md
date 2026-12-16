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

| Metric                                    | Labels            | Description                                                                 |
|-------------------------------------------|-------------------|-----------------------------------------------------------------------------|
| `gateway_requests_total`                  | `api`, `result`   | Requests received. Counted for every request.                              |
| `gateway_responses_total`                 | `api`, `result`   | Responses sent. `result` is `ok` or `error`.                               |
| `gateway_request_latency_seconds`         | `api`             | Histogram, buckets from 100 µs to 10 s. Recorded only for requests forwarded to a broker, from receipt to the forwarded response. |
| `gateway_connections_client_active`       |                   | Open client connections.                                                    |
| `gateway_connections_broker_active`       |                   | Open broker connections.                                                    |
| `gateway_bytes_in_total`                  |                   | Bytes received on client connections, including TLS.                       |
| `gateway_bytes_out_total`                 |                   | Bytes sent on client connections, including TLS.                           |

`gateway_requests_total` and `gateway_responses_total` take these `result` values:

- **Requests**: `forwarded`, `routed`, `answered-locally`, `short-circuited`, `rejected-unauthenticated`.
- **Responses**: `ok`, `error`.

Locally answered and short-circuited requests are counted but not timed, so they do not appear in the latency histogram.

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
sum by (api, result) (rate(gateway_requests_total[5m]))
```

p99 latency of forwarded requests per API:

```promql title="p99 latency"
histogram_quantile(0.99, sum by (le, api) (rate(gateway_request_latency_seconds_bucket[5m])))
```

## See also

- [Configuration](/docs/configuration): the startup keys these metrics depend on.
