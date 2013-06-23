This page describes the structure of the Uniform Resource Identifiers (URIs) used to identify objects within the Cryptosphere.

URL Schemes
===========

The Cryptosphere seeks to be a [RFC 2718-friendly URL scheme participant][schemes] with hopes of eventually submitting URL schemes to the IETF via the [RFC 2717][registration] process.

[schemes]: http://tools.ietf.org/html/rfc2718
[registration]: http://tools.ietf.org/html/rfc2717

The proposed new URL schemes are as follows:

* **crypt.node**: identifies the address of a particular node
* **crypt.block**: identifies an individual encrypted block in the system
* **crypt.file**: identifies a particular file (i.e. a collection of blocks, or a tree)
* **crypt.writehead**: capability to change the value a readhead will read
* **crypt.readhead**: capability to read the location of an object pointer
* **crypt.repairhead**: capability to read the shadow tree of a piece of content

### crypt.node: Secure peer address

These addresses are globally unique in a cryptographically verifiable manner and likewise map to only a single network address. Running multiple nodes with the same credentials is considered an error in the same way IP address or MAC address reuse is considered an error.

Node URIs take the following form:

    crypt.node:<address><version>

An example node URI is:

    crypt.node:ud2fcell727vgj6q524l5hzk7xprpkzurokcv745rpntcd67qhqa0

with the following subcomponents:

* address: Base32-encoded string in lower-case (i.e. "Zooko-style Base32") matching the regex `[a-z0-9]{52}`
* version: a character matching `[a-z0-9]` identifying the addressing protocol this URI corresponds to. The only version at the present time is "0", which indicates the addressing scheme is based on Ed25519 public keys.

### crypt.block: Secure block address

Blocks are the primitive for encrypted storage in the system, and represent 1MiB chunks of encrypted data.

Block URIs take the following form:

    crypt.block:<ID><version>#<key>

An example URI that provides both read and verify access is:

    crypt.block:epmx35b3vnfz2pptk647lsnmuydrxaqzb545jjjxkmgyz3wvavxa0#7ormyvtshlg3myd2q3d5oqzxls5dqg4aujxsa7grua6lj2ixzu2q

An example URI that provides only verify access to the same block as above is:

    crypt.block:epmx35b3vnfz2pptk647lsnmuydrxaqzb545jjjxkmgyz3wvavxa0

with the following subcomponents:

* **ID**: a secure identifier for obtaining and verifying the integrity of a block matching the regex `[a-z0-9]{52}`
* **version**: a character matching `[a-z0-9]` identifying the addressing protocol this URI corresponds to. The only version at the present time is "0", which indicates blocks are based on a BLAKE2bXSalsa20Poly1305 primitive described in the [Data Model page](https://github.com/cryptosphere/cryptosphere/wiki/Data-Model).
* **key** *(optional)*: a secret key with which the block can be decrypted