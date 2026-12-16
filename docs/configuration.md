---
title: Configuration
sidebar_position: 3
---

# Configuration

kawa is configured through the values of the `kawa` Helm chart. The operator has its own chart, `kawa-operator` (see [Kubernetes operator](/docs/operator)).

There are two kinds of gateway configuration:

- **Static**: `gateway.config`, read at startup. Holds listeners, the upstream cluster, the advertised endpoint, the admin server and the config topic name. A change rolls the gateway pods.
- **Dynamic**: stored in the [config topic](#config-topic) and changed through the admin API, Studio or the operator. Applies live.

| Section                                                                  | Kind    | Changed through                  |
|--------------------------------------------------------------------------|---------|----------------------------------|
| `listeners`, `clusters`, `advertised`, `admin`, `metrics`, `configTopic` | Static  | Chart values                     |
| `auth.brokerAuth`                                                        | Static  | Chart values                     |
| `virtualTopics`                                                          | Dynamic | `/topics`, Studio, the operator  |
| `auth.clients`, client mechanisms                                        | Dynamic | `/auth/clients`, Studio          |
| `rbac`                                                                   | Dynamic | `/rbac`, Studio                  |
| `governance`                                                             | Dynamic | `/governance`, Studio            |
| `adminUsers`                                                             | Dynamic | `/admin/users`, Studio           |
| `modules`                                                                | Dynamic | `/modules`, Studio               |
| `oauthClients`                                                           | Dynamic | Studio                           |
| `virtualClusters`                                                        | Dynamic | `/virtual-clusters`              |

## Chart values

| Value                                                 | Default     | Description                                                                                                    |
|-------------------------------------------------------|-------------|----------------------------------------------------------------------------------------------------------------|
| `gateway.config`                                      | `{}`        | The gateway config, described in the sections below. Mounted as `/etc/kawa/config.yaml`.                        |
| `gateway.existingConfigMap`                           | none        | A ConfigMap with a `config.yaml` key, used instead of `gateway.config`. Set `gateway.service.kafkaPort` and `adminPort` to match. |
| `gateway.secrets.adminPassword`, `.signingKey`        | generated   | Exposed as `KAWA_ADMIN_PASSWORD` and `KAWA_SIGNING_KEY`. Generated on first install and kept across upgrades. `KAWA_ADMIN_PASSWORD` counts only when `bootstrapUser.password` references it. |
| `gateway.secrets.existingSecret`                      | none        | A Secret with keys `admin-password` and `signing-key`, used instead.                                           |
| `gateway.logLevel`                                    | `INFO`      | Gateway log level.                                                                                             |
| `gateway.adminReset`                                  | `false`     | Resets the bootstrap admin's password on start. Set for one upgrade, then unset. See [Recovering from a lockout](/docs/modules/authentication#recovering-from-a-lockout). |
| `gateway.extraEnv`                                    | `[]`        | More environment variables, e.g. from a Secret, for `${VAR}` references.                                       |
| `gateway.extraVolumes`, `gateway.extraVolumeMounts`   | `[]`        | Mount TLS stores; point store `location` at the mount path.                                                    |
| `gateway.service.type`                                | `ClusterIP` | `LoadBalancer` or `NodePort` exposes the first listener's port only, so an external listener must be the first listener to be reached this way until the chart's Service port is decided. |
| `gateway.replicaCount`, `gateway.resources`           | `1`, 512Mi–1Gi | The JVM heap is sized from the memory limit.                                                                |
| `ingress.enabled`, `.host`, `.className`, `.tls`      | off         | Serves Studio and `/api`. The host must match `loginUrl`, `redirectUris` and `cors.allowedOrigins`.             |
| `gateway.adminIngress.*`                              | off         | Exposes the admin API on its own host.                                                                         |

The Service exposes the first listener's port and `admin.port`. When the internal listener's `advertised.host` is unset, the chart sets it to the Service's cluster DNS name.

The chart puts the Service DNS name on the first listener's `advertised.host` when that listener has none; listeners with their own host are left alone. The Service exposes only the first listener's port, and the gateway's port follows `listeners[0].port`.

The chart does not render an external listener for you. Its values are described in [Exposing the gateway](/docs/expose-outside-cluster).

### Secrets

`${VAR}` and `${VAR:-default}` are resolved in secret fields only: store `password` and `keyPassword`, `auth.brokerAuth.password`, `schemaRegistry.basicAuth.password`, `admin.auth.bootstrapUser.password`, and every string in `admin.auth.settings`. Provide variables other than `KAWA_ADMIN_PASSWORD` and `KAWA_SIGNING_KEY` with `gateway.extraEnv`.

## Example

```yaml
gateway:
  extraEnv:
    - name: KAFKA_PASSWORD
      valueFrom:
        secretKeyRef: { name: kafka-credentials, key: password }
    - name: EXTERNAL_KEYSTORE_PASSWORD
      valueFrom:
        secretKeyRef: { name: kawa-external-tls, key: keystore-password }
  extraVolumes:
    - name: external-tls
      secret:
        secretName: kawa-external-tls
  extraVolumeMounts:
    - name: external-tls
      mountPath: /etc/kawa/tls
      readOnly: true
  config:
    listeners:
      - name: internal
        port: 9092
        securityProtocol: SASL_PLAINTEXT
        advertised:
          host: kawa.kafka.svc
          port: 9092
      - name: external
        port: 9093
        securityProtocol: SASL_SSL
        tls:
          keystore:
            location: /etc/kawa/tls/external.p12
            password: ${EXTERNAL_KEYSTORE_PASSWORD}
        advertised:
          host: kafka.example.com
          port: 443
    clusters:
      default:
        bootstrapServers: [kafka.kafka.svc:9092]
    auth:
      brokerAuth:
        mechanism: PLAIN
        username: kawa
        password: ${KAFKA_PASSWORD}
    admin:
      enabled: true
      publicUrl: https://kawa-admin.example.com
      cors:
        allowedOrigins: [https://studio.example.com]
      auth:
        type: oauth
        bootstrapUser:
          username: admin@example.com
          password: ${KAWA_ADMIN_PASSWORD}
        settings:
          signingKey: ${KAWA_SIGNING_KEY}
          loginUrl: https://studio.example.com/admin/login
          redirectUris: [https://studio.example.com/admin/auth/callback]
ingress:
  enabled: true
  host: studio.example.com
```

- `internal` (9092) is for clients in the cluster. They connect to `kawa.kafka.svc:9092` and get that address back.
- `external` (9093, `SASL_SSL`) is for clients outside the cluster. They connect to its address, `kafka.example.com:443`, and get that back. Its keystore must name `kafka.example.com`.
- A client gets the advertised endpoint of the listener it connected to, not of the other listener.
- The chart's Service exposes only the first listener's port, so `external` is not reachable through the chart Service yet. Its advertised address alone does not make it reachable.

## Gateway config

The sections below are keys of `gateway.config`. It is strict: unknown keys and dynamic sections fail startup. Fields are optional unless marked required.

### listeners

Client-facing listeners. Every entry is bound, and each binds its own port: two listeners cannot share one. Default: one `SASL_PLAINTEXT` listener on `0.0.0.0:9092`.

Each listener has a `name`, unique across `listeners`; startup fails on a duplicate. Each listener also has its own [`advertised`](#advertised) endpoint. A client gets the endpoint of the listener it connected to, so a client inside the cluster and a client outside it can each get an address they can reach. See [Exposing the gateway](/docs/expose-outside-cluster) for the external case.

| Field              | Type   | Default          | Description                                                                                       |
|--------------------|--------|------------------|---------------------------------------------------------------------------------------------------|
| `name`             | string | required         | Unique across `listeners`. Required when there are two or more listeners.                         |
| `host`             | string | `0.0.0.0`        | Bind address.                                                                                     |
| `port`             | int    | `9092`           | Bind port. `0` is ephemeral.                                                                      |
| `securityProtocol` | enum   | `SASL_PLAINTEXT` | `PLAINTEXT`, `SSL`, `SASL_PLAINTEXT` or `SASL_SSL`, as on a broker.                               |
| `tls`              | object | none             | Required for `SSL` and `SASL_SSL`, rejected otherwise.                                            |
| `advertised`       | object | see below        | This listener's [advertised endpoint](#advertised).                                               |
| `virtualCluster`   | string | none             | Pins every connection on this listener to a virtual cluster. Unset: chosen by SNI hostname or login. |

Identity follows the protocol. `PLAINTEXT` clients are anonymous, and RBAC denies anonymous clients everything. `SSL` identifies clients by certificate when `clientAuth` asks for one. On `SASL_*`, only `ApiVersions`, `SaslHandshake` and `SaslAuthenticate` are accepted before login; anything else closes the connection.

#### Listener tls

| Field                   | Type   | Default  | Description                                                                         |
|-------------------------|--------|----------|-------------------------------------------------------------------------------------|
| `keystore`              | store  | required | Certificate presented to clients. Must name the advertised host.                    |
| `truststore`            | store  | none     | CAs for client certificates. Required unless `clientAuth` is `NONE`.               |
| `clientAuth`            | enum   | `NONE`   | `NONE`, `REQUESTED` or `REQUIRED`.                                                  |
| `principalMappingRules` | string | CN       | Kafka `ssl.principal.mapping.rules` syntax. Default takes the subject's CN.         |

On `SSL`, a trusted certificate is the credential and needs no client entry. On `SASL_SSL`, the principal is the SASL login.

#### Stores

Used by listener, cluster and schema registry TLS. A store file that does not exist fails startup.

| Field         | Type   | Default  | Description                                                              |
|---------------|--------|----------|--------------------------------------------------------------------------|
| `location`    | string | required | Path to the file.                                                        |
| `type`        | enum   | `PKCS12` | `PKCS12`, `JKS` or `PEM`.                                                |
| `password`    | string | none     | Required for `PKCS12` and `JKS`, rejected for `PEM`.                     |
| `keyPassword` | string | none     | Keystore only: the key's password, or an encrypted `PEM` key's passphrase. |

A `PEM` keystore holds a PKCS#8 key followed by its certificate chain.

### clusters

The upstream Kafka cluster, keyed by name. Only the first entry is used. Required.

| Field              | Type        | Default  | Description                                                     |
|--------------------|-------------|----------|-----------------------------------------------------------------|
| `bootstrapServers` | string list | required | `host:port`. Only the first address is used.                    |
| `tls`              | object      | none     | `truststore` (required), `keystore` for mTLS, `verifyHostname` (default `true`). |
| `schemaRegistry`   | object      | none     | For virtual topics that decode or encode Avro. Without it, such a virtual topic is refused. |

The broker protocol follows from what is set: neither `tls` nor `auth.brokerAuth` is `PLAINTEXT`, `brokerAuth` only is `SASL_PLAINTEXT`, `tls` only is `SSL`, both is `SASL_SSL`.

#### Schema registry

| Field       | Type   | Default  | Description                                                    |
|-------------|--------|----------|----------------------------------------------------------------|
| `url`       | string | required | Absolute `http://` or `https://` URL.                          |
| `basicAuth` | object | none     | `username` and `password`.                                     |
| `tls`       | object | JVM CAs  | As cluster `tls`. Only for `https`.                            |

### auth.brokerAuth

The SASL identity kawa uses toward the brokers; broker ACLs apply to it. All fields required. `mechanism` must be `PLAIN`.

### advertised

The endpoint kawa returns in Metadata, DescribeCluster and FindCoordinator responses to clients that connected to a listener, so all traffic flows through the gateway. Each listener sets its own `advertised`. Clients get the endpoint of the listener they connected to.

| Field    | Type   | Default     | Description                                                                 |
|----------|--------|-------------|-----------------------------------------------------------------------------|
| `host`   | string | `localhost` | Must resolve from the clients' network on that listener.                    |
| `port`   | int    | bound port  | `0` means the listener's bound port.                                        |

The legacy top-level `advertised` is still supported. It takes the same `host` and `port` and maps onto the single listener, which needs no `name`, so a config with one listener behaves as before. The top-level form also takes `nodeId` (advertised broker id, default `1`).

A listener without its own `advertised` advertises `localhost` with its own bound port. It does not use the top-level `advertised` host.

Advertised ports are per listener. Use `port: 0` to advertise whatever port the listener bound.

### admin

The admin HTTP server: admin API, Studio backend and `/docs`.

| Field       | Type   | Default                | Description                                                                                    |
|-------------|--------|------------------------|------------------------------------------------------------------------------------------------|
| `enabled`   | bool   | `false`                | Start the admin server.                                                                        |
| `host`      | string | `0.0.0.0`              | Bind address.                                                                                  |
| `port`      | int    | `8080`                 | Bind port. `0` is ephemeral.                                                                   |
| `publicUrl` | string | `http://<host>:<port>` | The absolute `http(s)` URL clients reach the admin API at, e.g. through an ingress: scheme, host and optional port, no path. Required with `oauth` and the default `0.0.0.0` bind address. See below. |
| `cors`      | object | none                   | Omit to disable CORS.                                                                          |
| `auth`      | object | `type: oauth`          | See below.                                                                                     |

With `type: none`, the API is open and every request runs as principal `admin`; kawa logs a warning on every start.

`publicUrl` is the URL clients reach the admin API at. kawa uses it in the URLs it hands out:

- **OAuth**: the token issuer and the login addresses MCP clients discover.
- **MCP**: the URL agents connect to, `<publicUrl>/mcp`.

Unset, it defaults to the bind address, `http://<host>:<port>`. Set it whenever clients reach kawa some other way, such as through an ingress. Unset is not enough when:

- **`type: oauth` with a wildcard bind address**, such as the default `0.0.0.0` or `::`: startup fails. A wildcard address only says which interfaces kawa listens on; no client can reach kawa at it. The token issuer and the login addresses would name it, so OAuth logins could not work.
- **[MCP](/docs/modules/mcp)**: it cannot be switched on. The bind address is never used as the URL agents connect to.

Serve the admin API at the root of its host. OAuth clients look for `/.well-known/...` right after the host, so a `publicUrl` with a path, such as `https://example.com/kawa`, is refused.

#### cors

| Field              | Type        | Default                                  | Description                                                     |
|--------------------|-------------|------------------------------------------|-----------------------------------------------------------------|
| `allowedOrigins`   | string list | `["*"]`                                  |                                                                 |
| `allowedMethods`   | string list | `GET, POST, PUT, PATCH, DELETE, OPTIONS` |                                                                 |
| `allowedHeaders`   | string list | `["*"]`                                  | `*` also allows `Authorization`; an explicit list must name it. |
| `allowCredentials` | bool        | `false`                                  |                                                                 |
| `maxAge`           | int         | none                                     | Preflight cache, in seconds.                                    |

#### admin.auth

Read from the file only, never written to the config topic.

| Field           | Type   | Default | Description                                                                                         |
|-----------------|--------|---------|-----------------------------------------------------------------------------------------------------|
| `type`          | string | `oauth` | `oauth` or `none`.                                                                                  |
| `bootstrapUser` | object | none    | `username` (an email) and `password`. Seeds the first admin user when none exist; ignored afterwards. Unset: the first admin user is created in Studio, see [First admin user](/docs/modules/authentication#first-admin-user). |
| `settings`      | object | `{}`    | Settings for the selected `type`.                                                                   |

With `oauth`, startup fails with one message naming every missing setting: `loginUrl`, `redirectUris`, and `admin.publicUrl` when the bind address is a wildcard.

`oauth` settings:

| Setting          | Type     | Default   | Description                                                                                   |
|------------------|----------|-----------|-----------------------------------------------------------------------------------------------|
| `loginUrl`       | string   | required  | UI login page `/oauth/authorize` redirects to. For Studio: `<origin>/admin/login`.            |
| `redirectUris`   | list     | required  | Allowed post-login redirects. For Studio: `<origin>/admin/auth/callback`.                     |
| `tokenTtl`       | duration | `PT15M`   | Access token lifetime.                                                                        |
| `sessionTtl`     | duration | `PT8H`    | Login lifetime. Refreshing does not extend it.                                                |
| `signingKey`     | string   | generated | PEM EC P-256 key. Unset, a temporary key is generated and tokens die on restart; set it for anything beyond one replica. |
| `operatorSecret` | string   | none      | Enables the `kawa-operator` client (client credentials). See [Authentication](/docs/modules/authentication#operator-client). |
| `clientIdMetadataDocuments` | list | `[]`  | `https` URLs of the [client ID metadata documents](/docs/modules/mcp#client-id-metadata-documents) allowed to sign in. Empty: any. |

See [Authentication](/docs/modules/authentication#studio-and-the-admin-api) for admin users and sign-in.

### metrics

Prometheus metrics at `GET /metrics` on the admin port, or on `port` when it is set. See [Metrics](/docs/metrics).

| Field     | Type   | Default      | Description                                                               |
|-----------|--------|--------------|---------------------------------------------------------------------------|
| `enabled` | bool   | `true`       | `false` turns the endpoint off: `/metrics` answers 404.                    |
| `port`    | int    | admin port   | Separate port serving only `GET /metrics`. Unset: the admin port.         |
| `host`    | string | `admin.host` | Bind address of the metrics port. Needs a `port` other than `admin.port`. |

## Config topic

`configTopic` names the topic holding dynamic config, default `__kawa`. Create it with one partition and `cleanup.policy=compact`. An empty topic is a valid first boot: no virtual topics, no clients, default-deny RBAC.

Each record is a full JSON snapshot of the dynamic sections; the latest wins. It never contains static settings or file secrets. Replicas can share the topic: writes are transactional under a shared transactional id and retried on conflict, so brokers need transaction support. Single-broker dev clusters need `transaction.state.log.replication.factor=1` and `transaction.state.log.min.isr=1`.

## Modules

Toggled in Studio; a module that was never toggled has its default. `virtual-topics`, `rbac`, `governance` and `mcp-cimd` are on by default. `mcp`, the [MCP server](/docs/modules/mcp), is off by default and can only be switched on while [`admin.publicUrl`](#admin) is set. Disabling `rbac` fails open; see [Access control](/docs/modules/rbac#switching-access-control-off).
