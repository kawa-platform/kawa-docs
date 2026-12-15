---
title: Metrics
sidebar_position: 4.5
---

# Metrics

**The gateway serves Prometheus metrics at `GET /metrics` on the admin port.** Prometheus scrapes it in the Prometheus text format.

The endpoint needs no authentication and is served whether the [admin API](/docs/configuration#admin) is enabled or not. It is configured with [`metrics.enabled`](/docs/configuration#metrics).

:::warning
`/metrics` is unauthenticated. An ingress or proxy that forwards to the admin port, such as the Helm chart's admin ingress or Studio's `/api` proxy, also exposes `/metrics`. Block the `/metrics` path there. The chart and Studio do not block it yet; support is planned.
:::

## Configuration

| Field     | Type | Default | Description                                                                 |
|-----------|------|---------|-----------------------------------------------------------------------------|
| `enabled` | bool | `true`  | `false` turns the endpoint off: `/metrics` answers 404.                    |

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

Scrape the admin port. In the cluster, with the Service from [Getting started](/docs/getting-started):

```yaml title="prometheus.yml"
scrape_configs:
  - job_name: kawa
    metrics_path: /metrics
    static_configs:
      - targets: ['kawa-gateway.kawa.svc:8080']
```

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
