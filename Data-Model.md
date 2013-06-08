The Cryptosphere exposes a "blob store" model similar to Amazon S3. All files in the system are immutable. Files provide both the base abstraction for all persistent distributed state in the system and a way to store user-provided data in a distributed manner. All files are encrypted. Access is controlled using a [capability-based security](http://en.wikipedia.org/wiki/Capability-based_security) model.

## Blocks

Blocks are the fundamental cryptographic building component of the system. Blocks contain between 0 and 1 Mebibyte (1048576 bytes) of plaintext. Every block in the entire system is convergently encrypted with a unique key.

### Version 0

The following describes the initial block format. Versioning is being included in the system in advance in the event that security issues arise in the ciphers used in the system.

The following cryptographic primitives are used:

* [BLAKE2b hash function](https://blake2.net/): an extremely fast hash function optimized for 64-bit platforms, with similar security properties to SHA3. BLAKE2b was created after feedback from the SHA3 competition, in which the original BLAKE function was a finalist.
* [secretbox](http://nacl.cr.yp.to/secretbox.html): an authenticated symmetric key encryption system from the [Networking and Cryptography Library (NaCl)](http://nacl.cr.yp.to/) which combines the [XSalsa20 stream cipher](http://cr.yp.to/snuffle/xsalsa-20110204.pdf) with the [Poly1305 MAC](http://cr.yp.to/mac.html). XSalsa20 is based on (and provably secure as) the Salsa20 stream cipher, one of the four finalist stream ciphers in the [eSTREAM portfolio](http://www.ecrypt.eu.org/stream/)