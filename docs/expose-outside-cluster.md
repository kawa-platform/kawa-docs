---
title: Exposing the gateway
sidebar_position: 3.5
---

# Exposing the gateway outside the cluster

Clients outside the cluster connect through an address they can reach. Each [listener](/docs/configuration#listeners) advertises its own endpoint, and the gateway returns the endpoint of the listener a client connected to. This page covers an external listener next to the internal one.

## Why clients need a reachable address

A Kafka client connects to a bootstrap address. The gateway answers its Metadata request with the broker addresses to use, and the client sends all later traffic to those addresses. An in-cluster name such as `kawa.kafka.svc:9092` does not resolve or route from a workstation. The external listener therefore advertises an address the workstation can reach, and the gateway returns that address to clients connected to it.

## External listener

Add the external listener to `listeners` in `gateway.config`. When you set `listeners`, list the internal listener too:

```yaml title="gateway.config (listeners)"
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
```

- `advertised.host` and `advertised.port` are the address clients use after bootstrap. They must be reachable from the clients' network.
- The keystore certificate must name `advertised.host`. Mount the keystore with `gateway.extraVolumes` and resolve its password from `gateway.extraEnv`, as in the [configuration example](/docs/configuration#example).
- Each listener binds its own port. The external port must also reach the gateway pod, which the Kubernetes setup below covers.