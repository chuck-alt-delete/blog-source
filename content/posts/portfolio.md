---
title: "Portfolio"
date: 2021-07-23T18:54:05-07:00
draft: false
---

This page displays exemplars of my work.

{{< note >}}
Any of this content may have been modified or deleted since being recorded here.
{{< /note >}}

## Kafka Community Spotlight

I was featured on Stanislav Kozlovski's Kafka Community Spotlight:
- https://topicpartition.io/kafka/community/chuck-larrieu-casias

## Conduktor Assets

As a Senior Solutions Architect at Conduktor, I partner with some of our largest enterprise customers to scale, secure, share, and govern their real-time data using Conduktor technologies. Here are some public assets I can highlight.

### Talks and Workshops

See [Conduktor Talks and Workshops](/posts/conduktor-talks) for the embedded videos.

- Confluent Current 2026 (San Francisco): [The Partition Tax: A Playbook for Right-Sizing Your Kafka Clusters](https://vimeo.com/1254444483) -- [session page](https://current.confluent.io/san-francisco-2026-sessions/the-partition-tax-a-playbook-for-right-sizing-your-kafka-clusters-sf26) -- [slides](https://chuck-alt-delete.github.io/partition-tax)
- [Tales From Field Engineering, Ep. 1: Achieving FedRAMP High Without Re-platforming Kafka](https://youtu.be/JUsQAD97tt8)
- [Kafka Self-Service Done Right: Delegate Ownership Without Losing Control](https://youtu.be/2LMsUolPguc)
- I developed hands-on workshops in collaboration with AWS MSK to train customers and prospects on how to effectively use Conduktor's Kafka proxy.
  - [Kafka Field-Level Encryption End to End: Encrypt, Rotate Keys, and Control Who Decrypts](https://youtu.be/qWLNev-9vZQ)
  - [Workshop: Advanced Kafka Virtualization: Virtual Clusters, Topic Views, and External Data Sharing](https://youtu.be/MCu5fMHcGN4)
  - [Introduction to Kafka Proxy Capabilities (authentication, networking, virtualization)](https://youtu.be/D0OMx-guT-0)

### Open Source Repositories for Customers

- [self-service-template](https://github.com/conduktor/self-service-template) -- I wrote this opinionated template repo to make it easier for customers to adopt Conduktor Self-Service, Conduktor's GitOps framework for federated Kafka ownership. It covers both the Conduktor CLI and Terraform, including ApplicationGroups with application API keys.
- [self-service-getting-started](https://github.com/conduktor/self-service-getting-started) -- I'm the top contributor to this end-to-end example of a Self-Service setup. I rebuilt it around ResourcePolicy and extended it with a second application, cross-team data sharing, and an Avro producer with schema subject grants.
- [conduktor-gateway-kubernetes-tutorial](https://github.com/conduktor/conduktor-gateway-kubernetes-tutorial) -- A hands-on tutorial I co-created to help customers deploy Conduktor's Kafka proxy into their Kubernetes environments with proper SNI routing.
- [skills](https://github.com/conduktor/skills) -- Agent Skills that give AI coding assistants Conduktor platform expertise. I'm the second-largest contributor and built out the Self-Service skill, including bootstrapping Self-Service with the CLI.
- [conduktor-reference-architecture](https://github.com/conduktor/conduktor-reference-architecture) -- Reference deployments of the Conduktor platform. I contributed a Kafka 4 client OIDC example and fixes to the Gateway reference configuration.

### Documentation

I've contributed 20+ merged changes to the [Conduktor documentation](https://docs.conduktor.io), including:

- Rewriting the Self-Service quick start around ResourcePolicy, cross-team sharing, and application API keys
- Adding Gateway on Amazon ECS to the AWS deployment guide
- Documenting the Data Quality interceptor
- Improving the SNI routing guide and linking it to the hands-on Kubernetes tutorial

## Materialize Assets

As a Field Engineer at Materialize, I help folks find success using Materialize, a Postgres-compatible operational data warehouse that incrementally materializes and serves even the most complex joins and aggregations, always up-to-date. Here are a couple of assets to highlight:

- I wrote [When to Use Indexes and Materialized Views](https://materialize.com/blog/views-indexes/), which is the first and most highly emphasized resource we share with all new users. Sharing this post prevents a common scenario where users would query Materialize without indexes and leave with a bad impression about the product. This post has helped numerous customers find success with Materialize.
- I wrote the joins section of our [optimization documentation](https://materialize.com/docs/transform-data/optimization/#join), which is critical to minimizing cost for our customers.
- I wrote the [temporal filter documentation](https://materialize.com/docs/transform-data/patterns/temporal-filters/) to help customers learn how to continuously compute results over recent time windows, saving memory resources and boosting developer productivity.
- I documented the solution for a common pattern called a [rules execution engine](https://materialize.com/docs/transform-data/patterns/rules-engine/).
- I've contributed several GitHub repositories to demo Materialize or help customers with common needs.
  - [datagen CLI](https://github.com/chuck-alt-delete/datagen) -- This tool has been key to creating demos and helping a few prospects run authentic proof-of-concept workloads without needing to complete complex security reviews first.
  - [mz-auction-house](https://github.com/chuck-alt-delete/mz-auction-house) -- A full stack demo application to illustrate how to use Materialize as a real-time backend for complex alerting. I have since expanded this into one of our official demos, which unfortunately is in a private repository.
  - [mz-sqlalchemy-example](https://github.com/chuck-alt-delete/mz-sqlalchemy-example) -- A best practice template for integrating Materialize with SQL Alchemy, a Python ORM.
  - [dbtmz](https://github.com/chuck-alt-delete/dbtmz) -- A best practice template for integrating Materialize with `dbt`.
  - [fastapi_psycopg3_example
](https://github.com/chuck-alt-delete/fastapi_psycopg3_example) -- A best practice template for integrating Postgres (and, by protocol compatibility, Materialize) with Python FastAPI webserver framework.
  - [nodejs-subscription](https://github.com/MaterializeInc/demos/issues/91) -- A best practice example for creating a Node application backed by Materialize's real-time `SUBSCRIBE` functionality.

Outisde of these publicly available assets, I have several custom solutions I've built for specific customers as well as demos.

## Confluent Technical Marketing Assets

As a Technical Marketing Manager at Confluent, I create and review blogs, whitepapers, demos, and videos. Here are a couple of assets to highlight:

- SIEM Optimization
  - I heavily refactored a SIEM Optimization demo created by our enterprise sales engineers
  - I added self-paced learning modules and executive brief documentation
  - I added 0-setup, 1-click deployment with Gitpod ([click here](https://gitpod.io/#https://github.com/confluentinc/demo-siem-optimization) to run demo in your browser) 
  - [Demo Repo](https://github.com/confluentinc/demo-siem-optimization)

- Confluent Platform Demo
  - I took ownership of our flagship showcase demo and am sole maintainer (as of writing)
  - I refactored the demo to use Confluent Cluster Linking instead of Confluent Replicator and added Schema Linking
  - GitHub Repo: https://github.com/confluentinc/cp-demo

- 10x Storage (10x Campaign)
  - [Video conversation](https://www.confluent.io/en-gb/resources/online-talk/10x-apache-kafka-storage/)
  - [Demo repo: Training Machine Learning Models using Confluent Infinite Storage](https://github.com/confluentinc/demo-10x-storage)

- Trust Confluent Campaign
  - [Demo repo](https://github.com/confluentinc/demo-trust)
  - [Video](https://www.confluent.io/resources/online-talk/trusted-data-streaming-with-confluent-cloud/)

## Confluent Courses 

As a Senior Curriculum Developer at [Confluent](https://www.confluent.io), I have written many courses related distributed systems, databases, and stream processing. I'll highlight two courses here. Sign up for the [free self-paced courses](https://training.confluent.io/packagedetail/confluent-education-free-self-paced) and then check out:

### Automate Deployment with Confluent for Kubernetes
- [Whole course is free](https://training.confluent.io/learningpath/automate-deployment-with-confluent-for-kubernetes), including fully managed hands-on labs
- Labs are available on GitHub at [https://github.com/confluentinc/confluent-kubernetes-examples](https://github.com/confluentinc/confluent-kubernetes-examples)
- In particular, I contributed heavily to:
  - [Configure external access with host-based routing](https://github.com/confluentinc/confluent-kubernetes-examples/tree/master/networking/external-access-static-host-based)
  - [Production grade security](https://github.com/confluentinc/confluent-kubernetes-examples/tree/master/security/production-secure-deploy)
- See my [merged pull requests](https://github.com/confluentinc/operator-earlyaccess/pulls?q=is%3Apr+is%3Aclosed+author%3Achuck-confluent) for details
### Create an Event Streaming App with ksqlDB
- [Whole course is free](https://training.confluent.io/learningpath/create-an-event-streaming-app-with-ksqldb-using-confluent-platform), including fully managed hands-on labs

## GitHub Profiles

- https://github.com/chuck-alt-delete
- https://github.com/chuck-confluent

## Coding Puzzles

While I enjoy solving coding puzzles for fun, I have significant anxiety when doing these coding challenges in interview conditions under time pressure, and as a dad with young kids and a full time job, I can't grind these out in my free time anymore like I used to in order to prepare for new interviews. I may therefore opt out of such interview questions and direct interviewers to this section of my portfolio instead.

Here are some links to dozens of data structure and algorithm style coding puzzles that I've done. I mostly like to do them in Python, but I'm conversant in Java, Go, and Javascript as well. Ask me to explain any of the solutions and I'll happily get into recursion, depth first search, breadth first search, topological sort, quicksort, mergesort, dynamic programming, regular expressions, hashmaps, arrays, trees, generators, minheaps, queues, stacks, functional programming, object oriented programming, whatever other nerdy things you'd like to talk about.

- https://github.com/chuckinator0/Projects/tree/master/scripts
- https://github.com/chuck-alt-delete/exercism/tree/main/
