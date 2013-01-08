This page describes the structure of the Uniform Resource Identifiers (URIs) used to identify objects within the Cryptosphere.

URL Schemes
===========

The Cryptosphere seeks to be a [RFC 2718-friendly URL scheme participant][schemes] with hopes of eventually submitting URL schemes to the IETF via the [RFC 2717][registration] process.

[schemes]: http://tools.ietf.org/html/rfc2718
[registration]: http://tools.ietf.org/html/rfc2717

The proposed new URL schemes are as follows:

* **crypt**: identifies a pointer to an object in the system (i.e. a head)
* **crypt.node**: identifies the address of a particular node
* **crypt.file**: identifies a particular file (i.e. a collection of blocks, or a tree)
* **crypt.block**: identifies an individual encrypted block in the system

### crypt.node: Verifiable address of a peer in the system

These addresses are globally unique in a cryptographically verifiable manner and likewise map to only a single network address. Running multiple nodes with the same credentials is considered an error in the same way IP address or MAC address reuse is considered an error.

URIs take the following form:

    crypt.node:<address><version ID>

with the following subcomponents:

* address: presently assumed to be a Base32-encoded string, but in lower-case (i.e. "Zooko-style Base32") matching the regex [a-z0-9]+
* version ID: a character matching [a-z0-9] identifying the addressing protocol this URI corresponds to. The only version at the present time is "0", which indicates the addressing scheme is based on Curve25519 public keys.