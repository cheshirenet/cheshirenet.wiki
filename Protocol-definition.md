Cheshirenet protocol stack
==========================
CheshireNet protocol stack consist of following layers:

1. High level cheshirenet document description. If make analogy with Network
News, this is roughly like RFC 5537 and 5536. It describes what
attributes cheshirenet document has, how it should be searched, stored,
verified and propagated.
2. Node synchroinzation protocol. It is equivalent of RFC 4643 - it
describes how two CheshireNet nodes should talk one with another to
exchange information.
3. Binary message format (equivalent of RFC 2822 which describes MIME).
It describes exact byte layout of either CheshireNet documents or
synchronization protocol messages. CheshireNet do not use text-based
format on low level, because all links were 8-bit clean even before
current millenium begins, and most of cheshirenet data blocks are
digitally signed, so no ambiquity with end-of-lines and whitespace is
allowed.


Cheshirenet Documents
=====================

Cheshirenet document is a piece of information, which is digitally
signed, has identifier which can be referenced from another document
(thus making pool of locally stored cheshirenet documents AKA network
fragment effectively a minuscule web).

There are following types of cheshirenet documents:

1. Document with content. It is basic type of document/ CheshireNet
exists to exchange this type of documents. All other types of documents
needed only to supplement life cycle of this documents.
2. Tag set. If user wants to attach some metainformation to document,
created with another user, it can create tag set, which references some
document and sign it with his own digital signature. Tag set matches all
the search criteria as document it refers to, and typically is propagated
along with that document.
3. Private message. Although CheshireNet is created to publish and
distribute publically available information, it is possible to send
private messages. Private messages are propagated through CheshireNet
nodes until copy of message would be delivered to the node, where
addressee can read it. To ensure that no one but intended recipient
could read the message, it is encrypted by recipient's public key.
4. Delivery receipt. Once private message is read by its recipient,
he sends a short message meaning "private message with ID so-and-so is
read by me" signed by same key message was encrypted by. If some node
sees that all recipients of private message have send delivery receipts, 
it can drop original message and no more try to send it to other nodes.
5. Filter. Filter is the search criteria which is used to indicate
interest in particular documents. If some node recieves a filter and
cannot find matching documents for it, it can store that filter and
later present it to its other peers. 
6. User preferences. User preferences document stores information about 
filters user interested to see newer documents matching and documents
which he've already seen. This document is encrypted by special key
stored steganographically in user's userpic, but has an ID and can be
exchanged between nodes in case there is more than one node where
user can work interactively (i.e. user's desktop and user's mobile
phone).

Document with content
---------------------

Document with content has following *required* attributes

1. Document ID - it is UUID according to [[RFC 4122|http://www.ietf.org/rfc/rfc4122.txt]]
2. Subject - it is text string with short, human readable description of
document.
3. One or more content-block. Content block consist of content-type
which specifies how content should be interpreted, content itself and
optional block label, which allow to make hyperlink to particular part
of content (which is neccessary, for example, if first content block is
html with inline images, and subsequent content blocks are images)
4. Publication date (really it is timestamp of signing operation)
4. Digital signature (which protects all required and optional fields,
except itself and signing public key)
5. Signing public key. Nickname of document author is derived from this
key by applying [[Cheshire net nikname computation algorithm]] to
SHA-256 hash of the key.

Document can also have following *optional* fields:

1. Version. Document can exist in several versions. Other documents can
link either just document UUID or specific version. 
2. In-reply-to - UUID (or UUID+version) of document given document is
answer to.
3. Document References - list of UUIDs of documents which given document
hyperlinks to.'
4. Documents quoted - list of UUIDs of documents which given document
quotes
4. User references - list of SHA-256 hashes of public keys of
Cheshirenet users, referenced by this document. If document has
In-Reply-to field, user references should contain at least author
(signer) of this document.
6. List of name-values pairs can be used to search for message. In
particular, there is Newsgroup tag which is used to subscription
7. Expiration hint. Indicates whether this document should never become
obsolete (as a book), or its lifespan is more like monthly magazine or
daily newspaper. This is only a hint, and node can choose to keep 
messages with "daily" expiration hint forever, or delete read messaes
with "book" expiration hint as soon as someone reads them. As a rule,
if some document with longer lifespan links document with shorter
lifespan, nodes should treat linked document as having same lifespan
as shorter document

Tag Set
-------

Tag set has following *required* attributes

1. ID
2. In-Reply-To (ID of document tags apply to)
3. List of tags
4. Publication date
5. Signature
6. Signer key

There are no optional attributes.

Private message
---------------

Private message has following required attributes:

1. Id
2. Initialization vector (16 bytes of random data)
3. Encrypted block. It is AES-256-CFB encrypted block which contain
gzipped cheshirenet document.
4. Ephemeral public key.
5. One or more recipient info block

Recipient info block contains:
1. SHA-256 hash of public key of recipient
2. 256-byte AES-256 session key which is encrypted by ECDH shared key
derived from secret key ephemeral key pair above and public key of recipient using
AES-256-ECB.

Delivery Receipt.
-----------------

Contain UUID, in-reply-to, signing date, signature and signing key.

Delivery Receipt should be stored and propagated at least for one  year
since its signing date.


Filter document
--------------
1. Filter expression (see [[Filter lanuage]]
2. Filter priority (16-bit unsigned integer). Typically if node receives
a filter from peer and decides to store it and propagate further, it
divides filter priority by two.
3. Propagation flag. If node sends filter to its peer, it may set this
flag to True, to indicate that if node have no matching documents, it is
desirable to store this filter and ask other peers about matching
documents.

User settings
-------------

Contain UUID and encrypted data block. This block is encrypted by key
stored steganoraphically in the userpic along with user private key
and UUID of user settings document. 

Format of the decrypted settings file should be specified in this
document, so different interpretations could interpret user settings
same way.

It should be possible to merge two versions of settings file, but only
after user enters password and decrypts setting encryption key.

Message propagation guidelines
==============================

Node should accept any private messages it haven't seen before. 
If node is very resource-constrained it can choose to not store messages
which are not addressed to its users. 

Node should always accept delivery notifications.

Node may choose to not accept public message based on any criteria or
not propagate them to other peers.

*To be continued*

Node synchronization protocol
===============================

All cheshirenet nodes are equal unless declared itself handicapped
(limited bandwidth, limited storage etc)

Protocol is designed to be as symmetic as possbile.

Protocol session contains following steps:

1. Node 1 establishes TCP(or TLS) connection to node 2
2. Node 2 sends handshake message
3. Node 1 sends its handshake message

Now protocol enters symmetric bidirectional stage, where each node can
send 

* filter
* document offer
* document request
* document 
* flow control messages

Typically, document offer is send in reply to filter and lists
documents matching filter, but if first filter in session doesn't
match private messages and delivery notification, there can be
unsolicited offer.

Some short documents can be send directly as a response to the filter,
along with offer to the larger documents.

Document requests use short session-wide identificators for document,
provided by offer.

So, if node needs exactly one document with known ID, it should send a
filter, which explicitely matches this id.  If such filter matches
exactly one document, it is sent back regardless of the size. If there
is more than one version, document offer is sent as it is done for
every normal filter.

Handshake message
-----------------
Handshake message contains following information

1. Node id (node public key)
2. Max size of filter which can be sent as one block
3. Max size of document which can be sent without offer (unsolicited)
4. Max size of offer 

Handshake message is signed by node private key.

Filter message
--------------

Contains some integer identifier (i.e. sequentual number of request in
the session) and filter document as defined above.

Offer message
-------------

Contains protocol message identifier, identifier of filter this offer is sent
as response to, and list of documents

Each entry in the document list contain 

1. short (32-bit) session-unique number, 
2. document id, 
3. version, 
4. date 
5. Document type (content, tagset, private message etc)
6. expiration field of the document (if available)
7. Document size

Request message
---------------

Contains list of either session-unique document numbers or partial
document request. 

Partial document request is a sequence of session-unique document number
and byte range. Response to partial document request is partial document
(below)

Document
--------

Send as is, because its integrity is ensured twice - by format and by
signature, and low-level format of document is same as any other
protocol messages.

Partial document
----------------

Partial document is used if for some techinical reason big document was
not received completely. This protocol feature allows to download big
document over poor connection with several sequential sessions.

Partial document protocol message contain

1. session-unique document number of document being send
2. byte range 
3. raw binary data cut from original document. (send with Data Block
tag)

Partial document is not signed. Signature of the document can be
verified only after all parts would be received and assembled.

So, it is not recommended to request parts of the one document from
different peers, because it would be impossible to find out which peer
have sent corrupted part. 

Binary message format
=====================

* Connection is assumed to be 8-bit clean.
* Zero bytes or zero unicode characters are allowed everywhere unless
opposite is explicitly specified.
* Protocol messages have TLV (tag-length-value) structure.
* Tag and length fields are encoded in the way similar to [[UTF-8 as defined in RFC 2044|http://www.ietf.org/rfc/rfc2044.txt]]. In addition to the types of sequences defined in RFC 2044 (which cover values up to 2<sup>31</sup>), two more sequences are supported: 0xFE + six continuation octets and 0xFF and seven continuation octets, so length values up to 4TB are supported.
* Bit 0 of tag (0x01 mask) identifies compound structure, i.e.
structure which value is sequence of TLV structures. If tag & 0x01 is
zero, value of the block is byte stream interpreted on application
level.
* If there is digital signature block, it signature applicable to all
previous TLV blocks on the same level.
* Public key for the digital signature immediately follows signature.

## Defined tags ##

There are up to 16 billions possible tags. But I doubt that there would
be more than 254 of them.

### Simple Tags ###

0x2 Data block (interpreted according to corresponding content type
block. If context is textual, encoding is assumed to be utf-8)

0x4 Content type (ascii string like text/html)

0x6 Digital signature (ASN.1 der encoded)

0x8 Public key (ASN.1 der encoded)

0xA Document tag name (utf-8 string)

0xC Document tag value (utf-8 string)

0xE Document ID (128-bit big-endian binary representation of uuid)

0x10 Version id (sequence of utf-8 characters which unicode values are
version numbers)

0x12. Part id (identifier of multimedia part within document such as
embedded image in html document).

0x14. In reply to (other document id). There can be only one such block
per document.

0x16. References (other document id). There can be several such blocks

0x18. Quotes (other document id). There can be several of them

0x1A Signing date ( number of seconds since epoch.) Interpreted as big endian
number with number of bits 8×length.

0x1C Session-specific article number

0x1E  Mentions-person - contains 256-bit hash of person public key

0x20 size - big endian number with 8×length bits

0x22 Expiration hint. Length 1 byte. Values 0 - see other document
(mentioned by in-reply-to block), 1 - like newspaper (few days), 2 -
like magazine (at least month) 2 - like almanac (at least year), 3 - like
book (possible indefinite), 4 - stone engraving (keep for eternity).

0x24 End of session mask. Length 1 byte. Bit 0 is set if there is no
more offers, bit 1 if there is no more acks, bit 2 if there is no more
acknowledged or unsolicited articles to send. Bit 3 is "no more space".
Can be sent during session to indicate that no more articles would be
acknowledged. Send as protocol message without outer compound tag.

0x26 Encrypted block.  Contains raw encrypted data. It is expected that
decryption of encryption block would end up with gzipped TLV structure


0x28 Encrypted session key. AES-256-ECB encrypted random 256-bit session
key

0x2A Initialization vector. Raw 16 bytes of AES-256-CFB initialization
vector
.

0x2C Filter priority. Length 2 bytes. 0x8000 means "My local users want
this article". When filter block is stored by peer, its priority is
halved. If two peers send filters which match same article, their
priorities are summed up.

0x2E Message subject. Utf-8 string

0x30 UUID - 128bit integer which uniquely identifies something. (i.e.
document part id)

0x32 protocol statement id - 32 bit number identifies statement within
session.

0x34 byte range. Contain either one or two sequences, equivalent to
packet length sequence. If there is only one sequence, it is interpreted
as "from this position to the end of document", if there is two "from
first to last".

### Compound tags ###

0x1. Data block. Contains content-type, part id and data

0x3. Cheshirenet article. Contains document id, version id, subject, 0 or more 
tags, 0 or 1 in-reply-to, 0 or more references, 0 or more quotes, 0 or
more mentions-person, 1 or more datablock, signing time, digital signature and
publishers key

0x5, Tag set (group of signed tags added to document by someone other
than it original publisher) Contains document id, in-reply-to 0 or more
tags, signing date, signature, signer's key

0x7, Tag. Contains tag name and one or more tag values.

0x9. Cancel message. Contains document id, in-reply-to (id of document
to cancel), signing time, signature, signer's key

0xB. Hello message. Contains public key, size of messages which can be
send without offer-ack protocol and time of last synchronization with
this peer if known.

0xD. Article offer. Contain document-id, size and session-specific
document number

0xF. Article acknowledgement. Contains one or more session specific
document numbers.

0x11. Encrypted message. Contains encrypted block, public key of sender
(typically ephemeral) and 1 or more recipient block

0x13. Encrypted message recipient block. Contains public key of recipient
and encrypted session key block

0x15 Filter block. Contains filter priority and data block with filter
text. Content type implied.

0x17 User profile request. Contains 1 or more UUIDs. Typically there
should be five random-generated UUIDs of nonexistent user profiles per
one real user profile.

0x19 User profile block. Contains uuid, public key of host where this
profile was last changed, timestamp of last change and encrypted data block.

0x1A Partial document

Algoritms used
==============


CryptoAlgorithms 
----------------

*  Hash algorithm SHA-256
*  Public key algorithm - elliptic curve secp256k1
*  Signature algorithm ECDSA
*  Key exchange algorithm ECDH.
*  Symmetric encryption algorithm AES-256-CFB

Compression
-----------

Compression is assumed to be handled by transport level protocol (I.e.
TLS), except for encrypted blocks, such as private messages and user
profiles which should always be gzipped before encryption.

Article rank computation
------------------------

Algorithm of article rank computation is to be defined yet. It should
sort article in the approximate order of priority to send over link. 
Priority should take into account signing date and filter priority at
least. The newer article is the higher priority should be.
