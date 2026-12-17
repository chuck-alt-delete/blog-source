---
title: "Conduktor Talks and Workshops"
date: 2026-12-11T08:00:00-08:00
draft: false
tags: [kafka, conduktor, talks]
---

Here are some talks and workshops I've given as a Senior Solutions Architect at [Conduktor](https://www.conduktor.io). They cover topics I work on with enterprise customers every day: compliance, self-service governance, encryption, and Kafka proxy patterns.

## Confluent Current 2026: The Partition Tax: A Playbook for Right-Sizing Your Kafka Clusters

{{< vimeo 1254444483 >}}

At [Current 2026 in San Francisco](https://current.confluent.io/san-francisco-2026-sessions/the-partition-tax-a-playbook-for-right-sizing-your-kafka-clusters-sf26), I presented a playbook for cutting the cost of over-partitioned Kafka clusters. Kafka makes over-provisioning partitions the path of least resistance, and once a topic is keyed, you can't take partitions back. The talk covers four layers, organized by who can act and when:

| Layer | Who acts | When |
|-------|----------|------|
| **Prevent** | platform team | at provisioning |
| **Clean** | app teams | quarterly |
| **Optimize** | app teams | at design time |
| **Patch** | platform team | without app changes |

[Watch the recording on the Current site](https://current.confluent.io/san-francisco-2026-sessions/the-partition-tax-a-playbook-for-right-sizing-your-kafka-clusters-sf26), or [view the slides](https://chuck-alt-delete.github.io/partition-tax) ([source](https://github.com/chuck-alt-delete/partition-tax)).

## Tales From Field Engineering, Ep. 1: Achieving FedRAMP High Without Re-platforming Kafka

{{< youtube JUsQAD97tt8 >}}

## Kafka Self-Service Done Right: Delegate Ownership Without Losing Control

{{< youtube 2LMsUolPguc >}}

If you want to try this yourself, start with the [self-service-template](https://github.com/conduktor/self-service-template) and [self-service-getting-started](https://github.com/conduktor/self-service-getting-started) repos.

## Kafka Field-Level Encryption End to End: Encrypt, Rotate Keys, and Control Who Decrypts

{{< youtube qWLNev-9vZQ >}}

## Workshop: Advanced Kafka Virtualization: Virtual Clusters, Topic Views, and External Data Sharing

{{< youtube MCu5fMHcGN4 >}}

## Introduction to Kafka Proxy Capabilities (authentication, networking, virtualization)

{{< youtube D0OMx-guT-0 >}}

To deploy the proxy on Kubernetes with SNI routing, see the [conduktor-gateway-kubernetes-tutorial](https://github.com/conduktor/conduktor-gateway-kubernetes-tutorial).

See my [portfolio](/posts/portfolio) for more of my work.
