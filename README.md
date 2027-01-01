---
title: "Lightning Network Node Hosting: How to Run One"
description: "How to run a Lightning Network node: self-host or use Lightning Network node hosting. Setup, channels, backups, and tools for node operators."
permalink: /
---

# Lightning Network Node Hosting: How to Run One

## Lightning Network Node

A Lightning Network node is software that opens payment channels, sends and receives Lightning payments, and can route payments between other nodes. It runs on top of Bitcoin: channel updates stay off-chain, and the channel open and the final close settle on the base chain. Operators usually run [LND](https://github.com/lightningnetwork/lnd) or [Core Lightning](https://github.com/ElementsProject/lightning).

## How to Run a Lightning Node

1. Install Bitcoin and a Lightning implementation on the same machine. [RaspiBlitz](https://github.com/raspiblitz/raspiblitz), [Umbrel](https://getumbrel.com/), and [MyNode](https://mynodebtc.com/) ship that stack. A manual path is the [LND installation docs](https://github.com/lightningnetwork/lnd/blob/master/docs/INSTALL.md).
2. Create the wallet and write the seed down before you send funds to the node.
3. Open a channel to another node. You need balance on your side of that channel to send.
4. Back up channel state, not only the seed. The LND seed restores on-chain funds; channel funds also need a static channel backup ([LND recovery](https://github.com/lightningnetwork/lnd/blob/master/docs/recovery.md)).

More install paths are under Node Installation, Self-Hosting Solutions, and Backups and Recovery.

## Lightning Network Node Hosting

Hosting is who runs the machine. Self-hosted means the node runs on hardware you control: RaspiBlitz, Umbrel, MyNode, and Minibolt, listed under Self-Hosting Solutions. Managed hosting means a provider runs the server. [nodl](https://www.nodl.eu/) offers a hardware node and cloud nodes; check who holds the keys before you fund one. Voltage ended self-serve node hosting on 2026-08-31 and now sells enterprise infrastructure only ([announcement](https://voltage.cloud/blog/sunsetting-self-serve)). Other tracked hosts are under Managed Cloud Hosting.

Two longer notes on this site: [Lightning Network Node Hosting](/lightning-network-node-hosting/) and [Lightning Network Node Hosting: Who Holds the Keys](/lightning-network-node-hosting-keys/).

A curated collection of essential tools, guides, and communities for Bitcoin Lightning Network node operators.

## What is the Lightning Network?

The Lightning Network is a Layer-2 payment protocol on top of Bitcoin that enables fast, low-cost, peer-to-peer transactions. It uses payment-channel state updates to keep most transactions off-chain, settling only the final balance on the Bitcoin base chain. A **Lightning node** is the software that participates in this network — opening channels, routing payments, and (optionally) serving as a routing hub for others.

## Where to start

If you've never set one up: [RaspiBlitz](https://github.com/raspiblitz/raspiblitz) or [Umbrel](https://getumbrel.com/) get you from zero to a running node in a day. For a deeper understanding of how channels, liquidity, and routing actually work, start with [Jameson Lopp's liquidity guide](https://blog.lopp.net/lightning-network-liquidity-management-guide/) and the [LND installation docs](https://github.com/lightningnetwork/lnd/blob/master/docs/INSTALL.md).

If you're choosing between implementations: [LND](https://github.com/lightningnetwork/lnd) (Lightning Network Daemon, Go) and [Core Lightning (CLN)](https://github.com/ElementsProject/lightning) are the two main ones. CLN is plugin-driven and lighter; LND is more GUI-friendly and has more third-party tooling.

This site is a curated index of node-operator resources — not a tutorial itself. It's organized by the workflow you'll actually follow: install → secure → fund channels → manage liquidity → monitor → scale.

## Maintenance

## Table of Contents

1. [Lightning Network Node](#lightning-network-node)
2. [How to Run a Lightning Node](#how-to-run-a-lightning-node)
3. [Lightning Network Node Hosting](#lightning-network-node-hosting)
4. [Essential Reading](#essential-reading)
5. [Node Installation](#node-installation)
6. [Backups and Recovery](#backups-and-recovery)
7. [Self-Hosting Solutions](#self-hosting-solutions)
8. [Managed Cloud Hosting](#managed-cloud-hosting)
9. [Lightning Network Implementations](#lightning-network-implementations)
10. [Node Management Web Interfaces](#node-management-web-interfaces)
11. [Security Tools](#security-tools)
12. [Node Management Tools](#node-management-tools)
13. [Node Services](#node-services)
14. [Channel Management](#channel-management)
15. [Tutorials and Guides](#tutorials-and-guides)
16. [Liquidity Management](#liquidity-management)
17. [Network Explorers](#network-explorers)
18. [Communities](#communities)
19. [Watchtowers](#watchtowers)
20. [Mempool Resources](#mempool-resources)
21. [Educational Resources](#educational-resources)
22. [Network Statistics](#network-statistics)
23. [Further Reading](#further-reading)

## Essential Reading

- [Understanding Lightning Network: Comprehensive Guide by Diamond Hands](https://docsend.com/view/x2yscafayexddzps)
- [Jameson Lopp's Lightning Network Liquidity Management Guide](https://blog.lopp.net/lightning-network-liquidity-management-guide/)
- [Alex Bosworth's In-Depth Liquidity Management Strategies](https://github.com/alexbosworth/run-lnd/blob/master/LIQUIDITY.md)
- [Lightning Network Node Profitability: PLEBNET Insights](https://www.youtube.com/watch?v=LRZy-VtCPe4)
- [Running a Lightning Network Node: A Beginner's Journey](https://medium.com/coinmonks/adventures-in-running-a-bitcoin-lightning-node-part-1-the-awakening-61345585acc3)
- [Mastering Inbound Liquidity: Step-by-Step Guide](https://www.youtube.com/watch?v=WWs1D9LLcpc)

## Node Installation

### LND (Lightning Network Daemon)

- [Alex Bosworth's Comprehensive LND Installation Guide](https://github.com/alexbosworth/run-lnd)
- [Official LND Installation Documentation](https://github.com/lightningnetwork/lnd/blob/master/docs/INSTALL.md)
- [Bitcoin Kit Makefile: Streamlined Installation](https://github.com/Perlover/bitcoin-kit-makefile)
- [LND with PostgreSQL Integration](https://github.com/blckbx/lnd_postgres)
- [Secure LND Setup via VPN](https://github.com/Wired4ncer/lnd_via_vpn)


### CLN (Core Lightning)

- [Video Tutorial: Step-by-Step CLN Installation](https://www.youtube.com/watch?v=_Hrnls92TxQ)
- [Core Lightning Plugins Repository](https://github.com/lightningd/plugins)
- [RaspiBolt CLN Installation and Configuration](https://raspibolt.org/docs/bonus/lightning/cln)

## Backups and Recovery

- [LND Backup and Recovery Strategies](https://github.com/lightningnetwork/lnd/blob/master/docs/recovery.md)
- [Core Lightning Backup Best Practices](https://lightning.readthedocs.io/BACKUP.html)
- [Aezeed Mnemonic Checker](https://github.com/lightninglabs/aezeedcheck)
- [Chantools: Channel Recovery and Fund-Rescue Tools for LND](https://github.com/lightninglabs/chantools)
- [cln-backup: Core Lightning Plugin for Off-Site Static Channel Backups](https://github.com/BoltzExchange/cln-backup)
- [Lifeboat: Seed-Only LND Channel Recovery Using Encrypted Nostr Backups](https://github.com/ANSHSINGH5999/lifeboat)
- [VSS Server: Versioned Storage Service for LDK Node Backups](https://github.com/synonymdev/vss-server)

## Self-Hosting Solutions

- [RaspiBlitz: DIY Bitcoin & Lightning Node](https://github.com/raspiblitz/raspiblitz)
- [Umbrel: User-Friendly Bitcoin Node](https://getumbrel.com/)
- [MyNode: Full Bitcoin Node & Lightning Network Box](https://mynodebtc.com/)
- [NixBitcoin: Nix-based Bitcoin Node](https://nixbitcoin.org/)
- [Blockstream's Guide: Building a High-Quality Lightning Network Node](https://medium.com/blockstream/build-a-pretty-good-lightning-network-node-468778a078b7)
- [Minibolt: Step-by-Step Guide to Building a Bitcoin & Lightning Node](https://github.com/minibolt-guide/minibolt)
- [Awning: Portable Docker-Only Bitcoin + Lightning Node](https://github.com/giovantenne/awning)
- [TunnelSats: Pre-Configured VPN for Lightning Nodes](https://github.com/Tunnelsats/tunnelsats)
- [bitcoinix: NixOS Lightning Node Modules](https://github.com/bitcoinix/bitcoinix)
- [Polar: One-Click Local Lightning Networks for Testing](https://github.com/jamaljsr/polar)
- [Allod: Self-Custodial Lightning Node Stack Built on LDK Server](https://github.com/allodme/allod)
- [ldk-node-bundle: Docker, Umbrel, and StartOS Packages for Self-Hosting LDK Server](https://github.com/vincenzopalazzo/ldk-node-bundle)
- [phoenixd on StartOS](https://github.com/Start9Labs/phoenixd-startos)

## Managed Cloud Hosting

- [Nodl: Professional Bitcoin & Lightning Node Solutions](https://www.nodl.eu/)
- [Voltage: Cloud-Native Bitcoin Infrastructure](https://voltage.cloud/)
- [Rizful: Instant Lightning Node](https://rizful.com/)

## Lightning Network Implementations

- [LND (Lightning Network Daemon)](https://github.com/lightningnetwork/lnd)
- [Core Lightning (formerly c-lightning)](https://github.com/ElementsProject/lightning)
- [Eclair: Scala-based Lightning Implementation](https://github.com/ACINQ/eclair)
- [LDK-node](https://github.com/lightningdevkit/ldk-node)
- [LDK Server: Fully-Functional Lightning Node Daemon](https://github.com/lightningdevkit/ldk-server)
- [phoenixd: Server-Side Lightning Node for Receiving and Sending Payments](https://github.com/ACINQ/phoenixd)
- [Spark: Statechain-Based Bitcoin Layer for Instant Transfers and Lightning Interop](https://github.com/buildonspark/spark)
- [Breez SDK (Spark): Non-Custodial SDK for Bitcoin, Lightning, and Spark](https://github.com/breez/spark-sdk)
- [LNI: Unified Remote Interface for CLN, LND, Phoenixd, and Spark](https://github.com/lightning-node-interface/lni)

## Node Management Web Interfaces

- [Ride The Lightning (RTL): Feature-Rich Web Interface](https://github.com/Ride-The-Lightning/RTL)
- [Thunderhub: Powerful Lightning Node Management Dashboard](https://github.com/apotdevin/thunderhub)
- [LNCLi Web: User-Friendly LND Web Client](https://github.com/mably/lncli-web)
- [Lightning Terminal: All-in-One Node Management Tool](https://github.com/lightninglabs/lightning-terminal)
- [LNDG: LND Dashboard and Graph](https://github.com/cryptosharks131/lndg)
- [Torq: Advanced Lightning Network Management Platform](https://github.com/lncapital/torq)
- [Core Lightning Application: Official Desktop App for Core Lightning](https://github.com/ElementsProject/cln-application)
- [Bitcoin Connect: Enable WebLN in All Browsers with a Single Button](https://github.com/getAlby/bitcoin-connect)
- [Lightning Driver UI: Node Manager for CLN and LND](https://github.com/jfrader/lightning-driver-ui)
- [LDK Server GUI: Web Dashboard for LDK Server](https://github.com/randomlogin/ldk-server-gui)
- [Lightning Mate: Umbrel Autopilot for LND Fees and Rebalances](https://github.com/opensourceminers/lightningmate)
- [Lightning Control Center: Self-Hosted Dashboard for LND](https://github.com/lioranecho-cpu/lightning-control-center)
- [LightningOS Light: Mainnet Manager for LND](https://github.com/jvxis/brln-os-light)
- [ZEUS: Mobile Wallet and Remote Node Manager for LND and Core Lightning](https://github.com/ZeusLN/zeus)
- [Phoenixd Dashboard: Self-Hosted Web Dashboard for phoenixd](https://github.com/MiguelMedeiros/phoenixd-dashboard)
- [LDK Pocket: Android Companion for LDK Server with BOLT11 and BOLT12](https://github.com/thesimplekid/ldk-pocket)
- [Zeus Control: Self-Hosted Web Dashboard for Core Lightning and LND](https://github.com/EarthSkyman/zeus-control)

## Security Tools

- [Validated Lightning Signer: Enhanced Security for Lightning Nodes](https://vls.tech/)
- [Sphinx Key: Hardware Security Module for Lightning](https://github.com/stakwork/sphinx-key)
- [Lightning Vault: Secure Key Management Solution](https://github.com/bolt-observer/lightning-vault/)
- [Validating Lightning Signer (VLS): Library for Securing Lightning Nodes](https://gitlab.com/lightning-signer/validating-lightning-signer)
- [ngx_l402: Nginx Module for L402 Lightning Network Authentication](https://github.com/ngx-l402/ngx-l402)

## Node Management Tools

### CLN Tools 
- [CLN Cheatsheet: Quick Reference for Core Lightning Commands](https://github.com/grubles/cln-cheatsheet)
- [lnurl-commando](https://github.com/jb55/lnurl-commando) - An lnurl/lnaddress server that fetches invoices over commando
- [CLBOSS: Automated Core Lightning Node Manager](https://github.com/ksedgwic/clboss)
- [Rune Workshop](https://jb55.com/runes) - A web UI for constructing commando auth runes
- [circular](https://github.com/giovannizotta/circular) - Core Lightning plugin that helps routing nodes rebalance their channels 
- [consolidator](https://github.com/daywalker90/consolidator/) - Core lightning (CLN) plugin to help consolidate your UTXO's
- [sling](https://github.com/daywalker90/sling) - Core Lightning plugin to automatically rebalance multiple channels
- [nostrify](https://github.com/joelklabo/nostrify) - Core Lightning plugin that sends events to Nostr
- [glightning](https://github.com/ElementsProject/glightning) - Python bindings and utilities for Core Lightning
- [Macwarden](https://github.com/ZilverZtream/macwarden) - Lightning credential hygiene: track, scan, rotate and revoke LND macaroons, and inspect Core Lightning runes and L402 tokens, with verification at each step.
- [Summars](https://github.com/daywalker90/summars) - Core Lightning plugin that summarizes channel state and recent forwards at a glance.
- [Clnrod](https://github.com/daywalker90/clnrod) - Core Lightning plugin to allow or deny incoming channel opens via lists and custom rules.
- [Folgore](https://github.com/coffee-tools/folgore) - Neutrino (BIP 157) Bitcoin backend plugin so Core Lightning can run without a full indexer.
- [clnaddress](https://github.com/daywalker90/clnaddress) - Core Lightning plugin that receives LNURL, Lightning addresses, and optional Zaps.
- [payany](https://github.com/daywalker90/payany) - Core Lightning plugin that pays LNURL and Lightning addresses from the CLI.
- [vitality](https://github.com/daywalker90/vitality) - Core Lightning plugin that watches channel health, gossip, and Amboss online status.
- [xrebalance](https://github.com/ksedgwic/xrebalance) - Core Lightning plugin that circular-rebalances channels using askrene.
- [cln-nip47](https://github.com/daywalker90/cln-nip47) - Core Lightning plugin that accepts NIP-47 connections for a single user.
- [CLN Plugins](https://github.com/Blockstream/cln-plugins) - Core Lightning plugins for Prometheus metrics, node events, signed balances, and RPC logs.
- [CLN exporter](https://github.com/niftynei/exporter) - Core Lightning plugin that exposes Prometheus metrics and compact channel history.
- [barq](https://github.com/coffee-tools/barq) - Core Lightning plugin that pays BOLT11 and BOLT12 invoices with LDK pathfinding.
- [cln-mint](https://github.com/lnurlcash/cln-mint) - Core Lightning plugin that runs an LNURLcash mint funded by the node.
- [hold](https://github.com/BoltzExchange/hold) - Core Lightning plugin for creating and settling hold invoices.
- [payto](https://github.com/urza/payto) - Core Lightning companion app that pays Lightning addresses, LNURL, BIP353 DNS payment instructions, and BOLT12 offers.
- [BumpIt](https://github.com/ca-ruz/bumpit) - Core Lightning plugin that creates CPFP transactions to speed up stuck channel-opening transactions.
- [Zappit](https://github.com/niftynei/zappit) - Core Lightning probe and policy plugin with a Chrome dashboard and a terminal liquidity cockpit.
- [LNRadar](https://github.com/Lagrang3/lnradar) - Core Lightning plugin written in Rust that probes the network to learn about channel liquidity.
- [cln-hub](https://github.com/jjacke13/cln-hub) - LndHub-compatible HTTP API server implemented as a Core Lightning plugin.
- [canopus](https://github.com/takinbrrrr/canopus) - Core Lightning plugin that hosts bLIP-17 hosted channels, written in Rust.
- [superscalar-cln](https://github.com/8144225309/superscalar-cln) - SuperScalar channel factory plugin for Core Lightning implementing bLIP-56.
- [cln-peer-inspect](https://github.com/PersianLightning/cln-peer-inspect) - Local-only Core Lightning tool that fingerprints peers, decodes BOLT 9 feature bits, and scans client diversity.

### LND Tools
- [Balance of Satoshis: Advanced Node Management Toolkit](https://github.com/alexbosworth/balanceofsatoshis)
- [BOS Commands Document: Comprehensive Guide to Balance of Satoshis](https://github.com/niteshbalusu11/BOS-Commands-Document)
- [Charge-LND: Automated Fee Management for LND](https://github.com/accumulator/charge-lnd)
- [CircuitBreaker: Automated Channel Management](https://github.com/lightningequipment/circuitbreaker)
- [LNDPyTools: Python-based LND Management Utilities](https://github.com/Gridflare/lndpytools)
- [Lightning Jet: Advanced Node Optimization Tool](https://github.com/drneski/lightning-jet)
- [LNDManage: Python-based LND Management Suite](https://github.com/bitromortac/lndmanage)
- [Suez: Channel Rebalancing Script](https://github.com/prusnak/suez)
- [Lnaudit](https://github.com/0xciph3r/lnaudit) - A security auditing framework for Lightning Network infrastructure. Comprehensive configuration scanning and runtime checks for LND nodes.
- [LNDmon: Drop-in LND Monitoring with Prometheus+Grafana](https://github.com/lightninglabs/lndmon)
- [LNC Web: Lightning Node Connect for Web Applications](https://github.com/lightninglabs/lnc-web)
- [Lightning Node Connect: Remote Node Access for LND Applications](https://github.com/lightninglabs/lightning-node-connect)
- [LNDinit: Cloud Infrastructure Tooling for LND Provisioning](https://github.com/lightninglabs/lndinit)
- [LndHub.go: Accounting Wrapper for Lightning Network (LndHub Compatible)](https://github.com/getAlby/lndhub.go)
- [NodeGuard: Self-Hosted Treasury and Channel Management for LND](https://github.com/Lunar-Rails/NodeGuard)
- [Regolancer: Flexible CLI Rebalancer for LND](https://github.com/rkfg/regolancer)
- [Liquidator: LND Channel Liquidity Daemon](https://github.com/Lunar-Rails/ep-liquidator)
- [RaspiBolt Helper: Status banner and updater for a hand-installed RaspiBolt LND node](https://github.com/satcat21/raspibolt-helper)
- [LNDK: BOLT12 Offers Daemon for LND](https://github.com/lndk-org/lndk)
- [BOLT12 Pay](https://github.com/Alex71btc/lndk-pay) - Self-hosted Lightning address, payment, and identity server with native BOLT12 support for LND on Umbrel and StartOS.
- [AcceptLND](https://github.com/aftermath2/acceptlnd) - Policy-based manager for incoming channel-open requests on LND.
- [Lightning Python Tools](https://github.com/TrezorHannes/Lightning-Python-Tools) - Python scripts that automate Lightning node operation tasks.
- [ln-health](https://github.com/shadowbipnode/ln-health) - Scores Lightning node health from 0 to 100, supporting LND and Core Lightning.


## Node Services

- [LNRouter: Comprehensive Lightning Network Analysis](https://lnrouter.app/)
- [LN Node Insight: Advanced Node Metrics and Analysis](https://lnnodeinsight.com/)
- [Lightning Watch: Real-Time Lightning Network Monitoring](https://lightning.watch/)
- [Alby Hub: Your Own Bitcoin Lightning Node](https://github.com/getAlby/hub)
- [Lightning.Pub: Nostr Native Lightning Node](https://github.com/shocknet/Lightning.Pub)
- [unbeholden-lnurl: Lightning Address Server for Your Own Node](https://github.com/unbeholdendev/unbeholden-lnurl)
- [Flint: Nodeless Lightning for BTCPay Server Using Breez SDK Spark](https://github.com/sethforprivacy/flint)
- [Bolt12 Server: BOLT12 Offers Server for Umbrel (LND + LNDK)](https://github.com/Silexperience210/bolt12-server)

## Channel Management

### Channel Opening Suggestions


- [Lightning Terminal: Channel Management Platform](https://terminal.lightning.engineering/#/)
- [Lightning Network Autopilot: Automated Channel Management](https://github.com/renepickhardt/lightning-network-autopilot)
- [Faraday: Lightning Channel Management & Optimization Tool](https://github.com/lightninglabs/faraday)
- [PeerSwap Web: Lightweight Web UI for PeerSwap](https://github.com/Impa10r/peerswap-web)
- [ldk-boss: Autopilot Daemon for LDK Server Channel, Fee, and Rebalance Management](https://github.com/toneloc/ldk-boss)

## Tutorials and Guides

- [Lightning Node Management by Openoms: Comprehensive Guide](https://github.com/openoms/lightning-node-management)
- [Bitcoin Tutorials by Openoms: In-Depth Learning Resources](https://github.com/openoms/bitcoin-tutorials)
- [Lightning node tutorials by DarthCoin](https://darth-coin.github.io/nodes/nodes-en.html)
- [Recovering Funds from Stuck Closing Transactions: Troubleshooting Guide](https://community.umbrel.com/t/the-guide-where-your-lightning-close-transaction-cant-get-the-channel-closed/15096)
- [Autoswap to Automate Your Lightning Liquidity Management with Boltz Client](https://blog.boltz.exchange/p/guide-how-to-use-boltz-clients-autoswap)
- [Chantools command generator - helps you do recover funds from broken nodes](https://guggero.github.io/chantools/doc/command-generator.html) -

## Liquidity Management

### Inbound Liquidity

- [Comprehensive Inbound Liquidity Guide](https://github.com/openoms/lightning-node-management/blob/master/docs/createinboundliquidity.md)
- [Inbound Liquidity Explained in 45 Seconds](https://pennyops.github.io/explainers/inbound-liquidity/) - Short animated explainer for beginners: why a new channel can send but not receive, and four ways to get inbound (spend, swap out, buy a channel from an LSP or marketplace, let the wallet manage it), with sources

### Swaps and Exchanges

- [Coinos: Instant Bitcoin-to-Lightning Swaps](https://coinos.io/login)
- [FixedFloat: Cryptocurrency Exchange with Lightning Support](https://fixedfloat.com/)
- [Boltz Exchange: Non-Custodial Bitcoin Exchange](https://boltz.exchange/) - swaps LN, BTC, L-BTC
- [Lightning Loop: Submarine Swaps for Liquidity Management](https://github.com/lightninglabs/loop)
- [Boltz Client: Non-Custodial Swap Client for CLN & LND](https://github.com/BoltzExchange/boltz-client)
- [PeerSwap: Channel-Aware Bitcoin and Liquid Swaps for Lightning Nodes](https://github.com/ElementsProject/peerswap)
- [ZigZag: Fast Crypto Exchange with Lightning Support](https://zigzag.io/)
- [AceChange: Crypto Swaps with Lightning Support](https://www.acechange.io/) - swaps LN BTC to and from on-chain BTC, stablecoins and other coins; no account, optional "More anonymous" mode

### Liquidity Marketplaces

- [Lightning Pool: Marketplace for Lightning Liquidity](https://lightning.engineering/pool/)
- [Lightning Pool: Non-Custodial Batched Channel Lease Auction](https://github.com/lightninglabs/pool)
- [Voltage Flow: Liquidity Management Platform](https://voltage.cloud/flow)
- [Amboss Magma: Advanced Liquidity Marketplace](https://amboss.space/magma)

### Channel Leasing and LSPs

- [LNBIG: Large-Scale Lightning Network Service Provider](https://lnbig.com/)
- [Lightning Network Plus (LN+): Collaborative Channel Opening](https://lightningnetwork.plus/)

- [Bitrefill Thor Channels: On-Demand Lightning Channels](https://www.bitrefill.com/buy/lightning-channel/)
- [Voltage Flow: Automated Liquidity Management](https://voltage.cloud/flow/)
- [Blocktank: Professional Lightning Service Provider](https://blocktank.to/)
- [LIJOX LND Adapter: Turns an LND Node into an LSP for Lightning Wallets](https://github.com/dav1dpgit/lijox-lnd-adapter)
- [Megalith LSPS1 Client Example: Buying an Inbound Channel with LDK Node](https://github.com/MegalithicBTC/lsps1-client-example)
- [Megalith LSPS2 Client Example: Just-In-Time Channels with LDK Node](https://github.com/MegalithicBTC/lsps2-client-example)
- [Alby LSP Price Board: LSP Channel Price Comparison](https://github.com/NodeDiver/alby-lsp-priceboard)

## Network Explorers

- [1ML: Comprehensive Lightning Network Explorer](https://1ml.com/)
- [Amboss Space: Advanced Lightning Network Analytics](https://amboss.space/)
- [Mempool Lightning Explorer: Bitcoin and Lightning Integration](https://mempool.space/lightning)
- [Gossip Observer: Lightning Gossip Propagation Metrics](https://gossip-observer.jharveyb.xyz/)
- [Sparkscan: Spark Network Explorer for Balances, Tokens, and Transactions](https://sparkscan.io/)
- [LN Lighthouse: Visual Lightning Network Explorer](https://lnlighthouse.online/)

## Communities

- [Lightning Liquidity & Pool Telegram Group](https://t.me/LNBalancedChannels)
- [Plebnet Telegram Community](https://t.me/plebnet)
- [Lightning Network Matrix Chat](https://matrix.to/#/#btcln:matrix.org)
- [r/lightningnetwork Subreddit](https://www.reddit.com/r/lightningnetwork/)
- [r/TheLightningNetwork Subreddit](https://www.reddit.com/r/TheLightningNetwork/)
- [Rings of Fire Telegram Group](https://t.me/theRingsOfFire)
- [Rings of Fire GitHub Wiki](https://github.com/Rings-of-Fire/ring-of-fire/wiki)
- [Reddit Liquidity Swaps Thread](https://www.reddit.com/r/TheLightningNetwork/search?sort=new&restrict_sr=on&q=flair%3ALiquidity%2BSwaps)

## Watchtowers

- [The Eye of Satoshi: Rust-based Watchtower Implementation](https://github.com/talaia-labs/rust-teos)
- [LND Watchtower: Built-in Watchtower Functionality](https://docs.lightning.engineering/lightning-network-tools/lnd/watchtower)

## Mempool Resources

- [Mempool.space: Real-Time Bitcoin Mempool Visualizer](https://mempool.space/)

- [Johoe's Bitcoin Mempool Statistics: Historical Mempool Data](https://jochen-hoenicke.de/queue/#BTC,24h,weight)
- [TX Street: Visual Bitcoin and Ethereum Transaction Monitor](https://txstreet.com/v/btc)
- [Stuck Transaction? RBF vs CPFP Explained in 46 Seconds](https://pennyops.github.io/explainers/stuck-tx/) - Short animated explainer with worked numbers: why a low-fee transaction (e.g. a channel open) waits in the mempool, and how Replace-By-Fee and Child-Pays-For-Parent bump it

## Educational Resources

- [Lightning Curriculum by Chaincode Labs: Comprehensive Learning Path](https://github.com/chaincodelabs/lightning-curriculum)
- [Mastering the Lightning Network: Open-Source Book](https://github.com/lnbook/lnbook)
- [Professional Lightning Network Node Rebalancing Tutorial](https://www.youtube.com/watch?v=0r3Th42zfDk)
- [Comprehensive Bitcoin Lightning Network Node Setup Tutorial](https://www.youtube.com/watch?v=KItleddMYFU)
- [T-bast's Lightning Network Documentation](https://github.com/t-bast/lightning-docs)
- [Interactive Lightning Network Workshop](https://github.com/roeierez/lightning-workshop)
- [Cyberhub's Lightning Network Resources](https://cyberhubnode.notion.site/cyberhubnode/Cyberhub-Home-34858179510a44)
- [BitVPS guides](https://github.com/BitVPSLLC/vps-guides)
- [BOLT 12: Offers Explained](https://bolt12.org/)
- [Twelve Cash: BIP-353 DNS Payment Instructions for BOLT12 Offers](https://github.com/ATLBitLab/twelvecash)

## Network Statistics

- [1ML.com Lightning Network Statistics](https://1ml.com/statistics)
- [Bitcoin Visuals - Lightning Network Metrics](https://bitcoinvisuals.com/lightning)
- [Optaimaze: Routing Health Ranking and Alerts for the 500 Largest Lightning Nodes](https://optaimaze.com/nodes)

## Further Reading

- [Diamond Hands Lightning Network Routing Report](https://medium.com/@coin_and_peace/diamond-hands-lightning-routing-report-jan-2022-85733104fa8d)
- [Jameson Lopp's Comprehensive Lightning Network Resource Collection](https://www.lopp.net/lightning-information.html)
- [LND Security Case Study: Recovering Funds from a Hacked Node](https://medium.com/@goryachev/bitcoin-node-security-case-study-e1ca00a378b5)

## Related Resources

To explore other aspects of the Bitcoin and freedom tech ecosystem, check out these additional resource directories:
- [nostr.net](https://www.nostr.net) - A complete guide to Nostr - projects, implementations, developer tools and all other resources
- [liquidnetwork.wiki](https://liquidnetwork.wiki) - A curated list of Liquid Network resources, libraries, tools and applications
- [pubky.tech](https://pubky.tech) - Pubky, an open protocol for censorship resistant web applications
- [dlc.wiki](https://www.dlc.wiki) - Everything you need to know about Discreet Log Contracts
- [ungovernable.tech](https://ungovernable.tech) - A collection of resources on encryption, privacy tools, and decentralized technologies
- [lightning-network.tech](https://www.lightning-network.tech/)  - Essential tools, guides, and communities for Bitcoin Lightning Network node operators.
- [ark-protocol.com](https://ark-protocol.com) - A directory of Ark protocol resources, libraries, tools and applications

## Contributing

If you'd like to add something to this list, please submit a [Pull Request on GitHub](https://github.com/aljazceru/lightning-network.tech).

This directory is maintained by [aljaz](https://disobey.dev/contact/). Your contributions help keep this information up-to-date and valuable for the Lightning Network community.
