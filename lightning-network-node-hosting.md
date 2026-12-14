---
layout: default
title: "Lightning Network Node Hosting"
description: "Lightning network node hosting is who runs the machine: your hardware, or a provider's server. Check who holds the keys."
permalink: /lightning-network-node-hosting/
topic_page: true
---

# Lightning Network Node Hosting

Lightning network node hosting is who runs the computer the node software runs on. The software holds two different pools of bitcoin. [LND's recovery guide](https://github.com/lightningnetwork/lnd/blob/master/docs/recovery.md) separates them: on-chain outputs the wallet can spend immediately, and off-chain funds that sit in a 2-of-2 output, the payment channel. Hosting does not change that split. It changes whose machine the process runs on. If the seed and the channel backup are stored on that machine, whoever can read the machine can read them.

## Self-hosting

Self-hosting means the machine is hardware you control. You install Bitcoin and a Lightning implementation, create the wallet, and open channels from that box. Stacks for that path are listed under Self-Hosting Solutions on the [directory](/).

On that machine you hold the 24-word cipher seed. LND's guide says the seed alone restores on-chain funds. Funds inside a channel also need an encrypted static channel backup. That file is safe to copy, unlike `channel.db`, which can be a stale channel state. If you self-host, copying `channel.backup` when a channel opens is part of running the node, not an optional extra.

## Managed hosting

Managed lightning network node hosting means a provider runs the server. The directory lists hosts it still tracks under Managed Cloud Hosting on the [same page](/).

[nodl](https://www.nodl.eu/) sells a hardware node and also cloud nodes. Its site says the cloud nodes run in its data centers, on its hardware. A cloud host is still someone else's machine. Confirm who receives the seed, and whether you can export the channel backup, before you send bitcoin to it. A line that says you are the only one in charge is not the same thing as holding the seed yourself.

Voltage is not a current self-serve host. Its announcement set August 31, 2026 as the date self-serve infrastructure would be deprecated, and said enterprise plans were not part of that change ([announcement](https://voltage.cloud/blog/sunsetting-self-serve)).

## What to read next

The key question, seed versus channel backup, is [Lightning Network Node Hosting: Who Holds the Keys](/lightning-network-node-hosting-keys/). Install paths, backups, and the host list stay on the [directory](/).
