This page describes the structure of the Uniform Resource Identifiers (URIs) used to identify objects within the Cryptosphere.

URL Schemes
===========

The Cryptosphere seeks to be a [RFC 2718-friendly URL scheme participant][schemes] with hopes of eventually submitting URL schemes to the IETF via the [RFC 2717][registration] process.

[schemes]: http://tools.ietf.org/html/rfc2718
[registration]: http://tools.ietf.org/html/rfc2717

The proposed new URL schemes are as follows:

* ***crypt***: identifies an arbitrary block
* ***crypt.node***: identifies the address of a particular node
* ***crypt.file***: identifies a particular file (i.e. a collection of blocks, or a tree)
* ***crypt.head***: identifies a pointer to another object