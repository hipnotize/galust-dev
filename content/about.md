---
title: "About"
description: "Galust Arakelyan, DevOps engineer."
---

I'm Galust, a DevOps engineer. Right now I run production Kubernetes for a fintech lending group: managed Kubernetes in the cloud, VMware and bare metal, plus all the stateful pieces that come with money — PostgreSQL, RabbitMQ, Redis, Redpanda and Vault.

A recent example: in October 2026 our cloud provider lost two of its three availability zones within a few days. Production went down, the surviving worker nodes had no internet access, and everything had to be pulled out and started somewhere else. I backed up the clusters with Velero running outside the cluster, saved the images and the state of Vault, Redis, RabbitMQ and Redpanda, and then restored them on new Kubernetes in our office within a day. The backup part is described in [this post](/blog/velero-without-internet/).

In December we moved production to a new cluster in Yandex Cloud. The services and RabbitMQ were on me: I deployed more than a hundred services ahead of time at zero replicas, moved RabbitMQ to quorum queues and wrote the cutover-night script. That night I brought the services up on the new cluster within 20 minutes and moved every message from the old RabbitMQ over shovel.

## How I work

- **Evidence before guesses.** Audit logs, Helm history, log offsets and metrics usually answer "who did this" and "where did the data go" faster than theories.
- **Dry run first.** Anything that touches production in bulk gets a dry run, check-and-set writes and a rollback log.
- **Write it down.** After an incident I leave a runbook, so the next person doesn't start from zero.

## Community

Alongside my job I run a community of DevOps engineers at ProstoDevops: I make lessons and labs on Linux, networking, Docker and Kubernetes, go through practice tasks with students and run mock interviews.

## Contact

I speak Russian, Armenian and English. The fastest way to reach me is [Telegram](https://t.me/thelastbroken); email works too: [galust.arakelyan25@gmail.com](mailto:galust.arakelyan25@gmail.com). My CV is [here](/cv/).
