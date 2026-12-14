---
layout: default
title: "Lightning Network Node Hosting: Who Holds the Keys"
description: "Who holds the keys in lightning network node hosting: the seed restores on-chain funds, and channel funds also need a static channel backup."
permalink: /lightning-network-node-hosting-keys/
topic_page: true
---

# Lightning Network Node Hosting: Who Holds the Keys

The useful question in lightning network node hosting is not the monthly price. It is who can move the bitcoin.

## Two pieces of data

[LND's recovery guide](https://github.com/lightningnetwork/lnd/blob/master/docs/recovery.md) says recovering funds takes two pieces of data: the 24-word cipher seed, and an encrypted static channel backup. The seed alone restores on-chain funds. Channel funds also need the backup. The backup is encrypted with a key derived from the seed, so the file by itself is not enough, and a seed without the backup does not restore the channel.

LND calls the backup static because it is taken once, when the channel is created, and it stays valid until the channel closes. It recovers funds that are fully settled in the channel's base outputs, not funds sitting in in-flight HTLCs. Copying `channel.db` is not a substitute. The guide says that kind of copy can be dangerous, because you may not have the latest channel state. The `channel.backup` file, by contrast, is always safe to copy.

## If you run the machine

Self-hosting means you create the wallet and you can write the seed down before any bitcoin arrives. You can also copy `channel.backup` each time a channel opens or closes, which is when LND updates that file. Hardware stacks for that path are under Self-Hosting Solutions on the [directory](/).

## If a provider runs the machine

Managed lightning network node hosting puts the process on a server you do not physically control. Before you fund it, ask three things: did you receive the seed, can you export the static channel backup, and can the provider spend without you.

[nodl](https://www.nodl.eu/) offers both a hardware box and cloud nodes that it says run in its data centers on its hardware. Those are different products. Confirm who holds the keys for the one you are buying. Marketing that says only you are in charge does not answer the three questions above.

Voltage's announcement set August 31, 2026 as the date that self-serve infrastructure would be deprecated ([announcement](https://voltage.cloud/blog/sunsetting-self-serve)). Enterprise plans were excluded from that change. The date is not a substitute for knowing where the seed is.

Hosts the directory still tracks are on the [homepage](/) under Managed Cloud Hosting. The two hosting models are [Lightning Network Node Hosting](/lightning-network-node-hosting/).
