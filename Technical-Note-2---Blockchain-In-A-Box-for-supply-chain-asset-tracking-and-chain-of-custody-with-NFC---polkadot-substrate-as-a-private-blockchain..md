# Technical Note 2 -  Blockchain-In-A-Box for supply chain asset tracking and chain of custody 

(with NFC + polkadot substrate as a private blockchain)

## Rev 4

This document is released under the terms of the [Apache 2.0 License](https://raw.githubusercontent.com/IoTone/IoToneSpec_UniversalServiceMetadata/master/LICENSE)

Copyright 2021 IoTone, Inc.

## Abstract

Decentralized blockchains offer very appealing possibilities to enterprise supply chains to organize logistics and even allow customers to verify the integrity of the products they purchase.  As part of the Blockchain-in-a-Box project, this paper explored how to deploy a private enterprise blockchain onto low cost embedded devices in a federated supply chain.  NFC will be incorporated as an a mechanism for decentralized identity verification, and rapid scanning from mobile devices.  Hence, "Blockchain-In-A-Box" as a concept, is a way for an enterprise or non-technical individual to obtain and deploy simple vertical DAPPs onto low cost, reliable infrastructure, and have instant integration to the services enabled in the blockchain.  As such, standards will be adopted for configuration, deployment, packaging, and security.  

NOTE: This document will focus on Polkadot Substrate v3 and seeks to make it possible to deploy low cost DAPPs for enterprise use.  As such, the code base is made available under Academic OSS licenses, to simplify adoption by enterprises.  Where possible, the choices are driven by availability of complete code bases, and not open core or client apis.  Inspection of source, ability to patch/distribute/sell/modify/combine into a greater work, is important. 

NOTE2: Most blockchains make assumptions that devices have infinite compute resources, infinite bandwidth, unlimited storage, and substantial RAM.  As we focus on tiny devices in the IoT vertical space, we have to rethink the practicality of these assumptions.  Network may not always be on, devices may not be able to run full nodes, ram may be finite, mining compute may be too expensive in terms of resource use, etc.

NOTE3: Most blockchains assume Internet with a capital I.  In fact, some vertical dApp deployments will not be on the Internet.  They will be in completely closed environments.  This document explores challenges and considerations for private networks.  And simply because the focus is on IoT devices, it does not preclude the usefulness of these concepts for larger scale cloud deployments.

## Conformance

 The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119 [RFC2119].

 The terms "JSON", "JSON text", "JSON value", "member", "element", "object", "array", "number", "string", "boolean", "true", "false", and "null" in this document are to be interpreted as defined in RFC 4627 [RFC4627]. 

## Terminology

- Consortium network with a
  [proof-of-authority consensus](https://en.wikipedia.org/wiki/Proof_of_authority)
  ([Aura](https://substrate.dev/docs/en/knowledgebase/advanced/consensus#aura) for block production,
  [GRANDPA](https://substrate.dev/docs/en/knowledgebase/advanced/consensus#grandpa) for block
  finalization). Substrate and FRAME ship with a number of well-research and battle-tested
  [consensus mechanisms](https://substrate.dev/docs/en/knowledgebase/advanced/consensus#consensus-in-substrate)
  and also make it possible to design and implement custom consensus mechanisms.
- Dynamic set of
  [authority](https://substrate.dev/docs/en/knowledgebase/getting-started/glossary#authority) nodes.
- Role-based access control (RBAC) built on
  [signed extensions](https://substrate.dev/docs/en/knowledgebase/learn-substrate/extrinsics#signed-extension).
- Reliable real-world data integration with
  [off-chain workers](https://substrate.dev/docs/en/knowledgebase/runtime/off-chain-workers).
- Flexible blockchain runtime development that uses FRAME pallets to encapsulate domain-specific
  logic (e.g. separate pallets for product [registry](chain/pallets/registrar) &
  [tracking](https://github.com/stiiifff/pallet-product-tracking)).
- [NFC Digital Protocol](https://members.nfc-forum.org/apps/group_public/download.php/14778/NFC8_DigitalProtocol.pdf)
- [Supply Chain and Chain of Custody, ISO 22095](https://www.iso.org/news/ref2574.html)

## Requirements 

The project will use the following blockchain as building blocks:

- [Polkadot](https://polkadot.network/about/) a blockchain for web3 projects 
- [Substrate](https://www.substrate.io/) framework for building blockchains
- [FRAME](https://substrate.dev/docs/en/knowledgebase/runtime/frame) blockchain runtime scaffolding

## Requirements

The goal is to create a simple coffee "supply chain" example that shows the harvest -> retail progression of the beans.  The asset tracking + chain of custody app would use an NFC tag to encode the data into the blockchain, with different scans of the tag carrying out actions related to the asset.  The requirements are specified below:

1. harvest a batch (a tag for a big bag gets created)
1. process the harvested beans from the previous step
1. roast a batch of beans from the previous step
1. bag the batch from the previous step
1. grind the batch after roasting
1. bag(s) transported
1. bag(s) sold to retailer
1. bag(s) receive retail packaging
1. bag(s) purchased by customer
1. verify chain of custody
1. At any point in the process someone can scan a tag and get the chain of custody and track the asset, just by scanning the tag.  This all lives on the blockchain.  
1. The system will use private blockchain that doesn't have fees associated with it for now
1. Any supply chain members would run nodes as participants in a distributed manner
1. NFC can be used to identify coffee beans
1. NFC can be used to identify account owners in the supply chain's decentralized organization
1. Users can interact with the coffee supply chain via a web browser
1. Users can interact with the coffee supply chain via a mobile app
1. A single blockchain node can be deployed and accessed on a LAN
1. The web application frontend will provide a basic UX based on the original substrate enterprise example
1. Web Forms should present tooltip icons to explain each input field with an example value if the units or format need explanation
1. Web Forms should enforce constraints on input and perform validation (no invalid input or data out of a valid range)
1. Web Forms should scrub incoming data for whitespace and nonprintable characters

Rules that apply to steps in the process are as follows:

- beans are always harvested.  You can't skip harvesting
- processing is optional (this step can be skipped since processing is a step that is often just skipped and they go with "natural" process)
- packing is optional  (some beans go straight from processing or harvesting into roasting without being packed and sold / distributed)
- Transport is an optional step that can go anywhere in between each step (for example, you could harvest, transport, process, transport, package, transport, roast, transport, package for retail, transport).  Part of the goal here is to start to give the consumer (and the manufacturer / brand) an idea of the carbon footprint of the beans.

![Architecture](https://user-images.githubusercontent.com/64202/143393161-7b40484f-6d5a-4445-a711-7a1a153bd8e0.png "Architecture")

## Implementation

The proposed implementation alternatives should be capable of running on a local development environment and will use a private blockchain deployment.  Several alternative implementations are explored below.  Not included in this implementation: a multi-node blockchain example.  This will be explored in a future implementation.

### Alternative 1

Use Polkadot Substrate v3, based on the existing port of the original Substrate Enterprise Sample, ported by IoTone here: https://github.com/IoTone/substrate-enterprise-sample-v3 .  Polkadot was chosen because the project provided a good starting example of a private blockchain use case, and because it is very well aligned with the goals of Web3.

We need the following high level concepts as modifications to the original enterprise sample:

- Raw materials (i.e. unroasted beans,  roasted beans)
- coffee products (i.e. bagged, roasted, ground/whole beans, labeled for sale to market)
- Supply Chain Transactions (i.e. anything that happens between producers of beans, harvesting, to roasting, to distribution to retail)
- Retail Transactions (i.e. transactions from B2C sales)

We will likely need:

- A Retail Transaction Pallet (new)
- A Supply Chain Transaction Pallet (modification of Product Tracking Pallet)
- A Raw Materials Pallet (modification of Product Registry Pallet)
- A Coffee Products pallet (modification of Product Registry Pallet)

The pros of this approach:

- open source
- already have a working example for this design
- should scale down to a single embedded node
- team is familiar with Rust and Substrate

The cons of this approach:

- The original sample was broken (no longer worked with substrate v2 and the project got archived for some reason, so some amount of effort needed for the port)
- Rust may be a bit more difficult to get started vs JS or Python

###  Alternative 2

Use Cosmos SDK + Blockchain and develop a private blockchain solution.  The SDK has very extensive samples and decent documentation.  Alternative 1 was chosen because its sample was a better match for the project's ultimate requirements.

### Alternative 3

Use IoTa blockchain and develop a private blockchain solution based on Iota's Chrysallis 1.5 release.  While this solution looks very interesting, the original sample code was buggy and was not immediately working.  While the community was responsive, it was decided that Alternative 1 was a better choice to start.

## Conclusion 

This design will use Alternative 1.  In the future, the team may explore the other alternatives.

## Normative References 

* http://tools.ietf.org/html/rfc4122

## Non-Normative References 

*  Metadata Standards: https://en.wikipedia.org/wiki/Metadata_standards
*  Coffee Processing Methods: https://www.craftcoffeeguru.com/coffee-processing-methods/
*  Coffee Process from harvest to grind: https://www.ncausa.org/About-Coffee/10-Steps-from-Seed-to-Cup 