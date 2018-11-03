Technical Note 1 -  Blockchain-In-A Box as a way to simplify vertical market DAPP deployment for IoT
====================================================================================================

This document is released under the terms of the [Apache 2.0 License](https://raw.githubusercontent.com/IoTone/IoToneSpec_UniversalServiceMetadata/master/LICENSE)

Copyright 2018 IoTone, Inc.

# Abstract

As with the cloud architecture's change from traditional client server model to SOA/distributed microservices, DAPPS provide a leap from monolithic application "install" onto a device, to potentially having an application distributed in functionality, network, compute, and security, across the blockchain.  As with the migration to microservices, DAPPS increase complexity in terms of (1) configuration (2) deployment (3) security and trust.  To simplify deployment for enterprise use cases, this technical note intends to outline a deployment strategy for specific vertically focused DAPP applications, with the core functionality existing in easily deployed embedded systems (like a Raspi3, etc.).  Current strategies for DAPPs focus on the "mobile app" (wallets, blockchain apps like Cryptokitties), or on asset trading platforms (Binance, Coinbase, etc.), and less on the infrastructure or end to end vertical solutions.  The author intends to outline a strategy for deployment of vertical DAPPS onto low cost embedded devices.  Hence, "Blockchain-In-A-Box" as a concept, is a way for an enterprise or non-technical individual to obtain and deploy simple vertical DAPPs onto low cost, reliable infrastructure, and have instant integration to the services enabled in the blockchain.  As such, standards will be adopted for configuration, deployment, packaging, and security.  

NOTE: Most of the current blockchain work is focused on Ethereum and Bitcoin.  This document will not preclude use of any particular blockchain.  That said, a focus will be on use of code bases available under Academic OSS licenses, to simplify adoption by enterprises.  Where possible, the choices are driven by availability of complete code bases, and not open core or client apis.  Inspection of source, ability to patch/distribute/sell/modify/combine into a greater work, is important. 

NOTE2: Most blockchains make assumptions that devices have infinite compute resources, infinite bandwidth, unlimited storage, and substantial RAM.  As we focus on tiny devices in the IoT vertical space, we have to rethink the practicality of these assumptions.  Network may not always be on, devices may not be able to run full nodes, mining compute may be too expensive in terms of resource use, etc.

NOTE3: Most blockchains assume Internet with a capital I.  In fact, some vertical DAPP deployments will not be on the Internet.  They will be in completely closed environments.  This document explores challenges and considerations for private networks.  And simply because the focus is on IoT devices, it does not preclude the usefulness of these concepts for larger scale cloud deployments.

# Conformance

 The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119 [RFC2119].

 The terms "JSON", "JSON text", "JSON value", "member", "element", "object", "array", "number", "string", "boolean", "true", "false", and "null" in this document are to be interpreted as defined in RFC 4627 [RFC4627]. 

# Terminology

## Some larger terminology to explain

todo


# Requirements 

TBD

# Implementation

TBD

## Alternative Implementation 1: FOO

TODO



# Alternatives 

In survey of the possible existing alternatives, there are hints of solutions that come close to what we are looking for.  

 

## Alternative 1


TBD


# Conclusion 

wrap it up

# Normative References 

* https://github.com/IoTone/IoToneSpec_UniversalDeviceMetadata/blob/master/IOTONE_SPEC_1.md
* http://tools.ietf.org/html/rfc4122

# Non-Normative References 

*  Metadata Standards: https://en.wikipedia.org/wiki/Metadata_standards