Cheshirenet protocol stack
==========================
CheshireNet protocol stack consist of following layers:

1. High level cheshirenet document description. If make analogy with Network
News, this is roughly like RFC 5537 and 5536. It describes what
attributes cheshirenet document has, how it should be searched, stored,
verified and propagated.
2. Node synchroinzation protocol. It is ekivalent of RFC 4643 - it
describes how two CheshireNet nodes should talk one with another to
exchane information.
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
distribute publically available imnformation, it is possible to send
private messages. Private messages are propagated through CheshireNet
nodes until copy of message would be delivered to the node, where
addressee can read it. To ensure that no one but intended recipient
could read the message, it is encrypted by recipient's public key.
4. Delivery receipt. Once private message is read by its recipient,
he sends a short message meanind "private message with ID so-and-so is
read by me" signed by same key message was encrypted by. If some node
sees that all recipients of private message have send delivery receipts, 
it can drop original message and no more try to send it to other nodes.
5. Filter. Filter is the search criteria which is used to indicate
interest in particular documents. If some node recieves a filter and
cannot find matching documents for it, it can store that filter and
later present it to its other peers. 
6. User preferences. User preferences document stores information about 
filters user interested to see neweer documents matcing and documents
which he've already seen. This document is encrypted by special key
stored steganographically in user's userpic, but has an ID and can be
exchangend between nodes in case there is more than one node where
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
quoes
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
2. In-Reply-To (ID of document tags apply yo)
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
1. SHA-256 hash of public key of recpient
2. 256-byte AES-256 session key which is encrypted by ECDSA shared key
derived from ephemeral key pair above and key pair of recipient using
AES-256-ECB.

Delivery Receipt.
-----------------

Contain UUID, in-reply-to, signing date, signature and siging key.

Filter document
--------------

1. Filter expression (see [[Filter lanuage]]
2. Filter priority (16-bit unsigned integer). Typically if node recieves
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




## Basic protocol structure ##

Cheshirenet synchronization protocol works following way:

1. Host (first) which initiates connection, sends  "hello" message containing
its public key.
2. Host (second) which accepts connection, replies with identical hello message.
3. First host sends block of filters, set of criteria which allows to
select articles it is interested in.
4. Second host sends its block of filters.
5. Second host begins to send document identifiers of the articles it
has, starting with highest rank. Each message identifier is associated
with relatively short (32-bit) article number
6. First host sends back numbers of articles it is interested in. It
also can send its own document offers starting with highest rank.
7. Second host sends entire articles. On this stage of the connection
each host can send three types of protocol messages: 
1.1 document offer
1.2 document offer acknowledgement
1.3 document itself
It is allowed to send unsolicited documents if its size is smaller than
indicated in the hello message.

8. When there is no more documents to offer, end of session packet is
send. There can be up to three end of session packets - no more offers,
no more acknowledgements, no more documents to send. When last of those
received, host can shutdown its receiving side of connection.

Filters may be stored by receiving peer and offered to its peers.

## User profile synchronization ##

There should be way to synchronize user profile (list of group
subscriptions, list of seen articles) between  nodes where same user can
work. 

User profiles are stored encrypted using symmetric encryption key,
stored along with  user signature key in the userpic, encrypted by user
password (PBKDF2). So, device can keep several profiles for same user
and not be able to merge them until user logs in.

It is not a good idea for node to advertise which user profiles it has
to potentially malicious node attempting to sync.

So we should hide ids of real user profiles among some random ids. 

But if malicious node connects with our node several times, profile real ids
would be same, but fake random UUIDs would change.

Threat model for profile information disclosure is yet to be defined.

## Basic message structure ##

* Connection is assumed to be 8-bit clean.
* Zero bytes or zero unicode characters are allowed everywhere unless
opposite is explicitly specified.
* Protocol messages have TLV (tag-length-value) structure.
* Tag and length fields are encoded in the way similar to [[UTF-8 as defined in RFC 2044|http://www.ietf.org/rfc/rfc2044.txt]]. In addition to the types of sequences defined in RFC 2044 (which cover values up to 2<sup>31</sup>), two more sequences are supported: 0xFE + six continuation octets and 0xFF and seven continuation octets, so length values up to 4TB are supported.
* Bit 6 of tag (0x40 mask) identifies compound structure, i.e.
structure which value is sequence of TLV structures. If tag & 0x40 is
zero, value of the block is byte stream interpreted on application
level.
* If there is digital signature block, it signature applicable to all
previous TLV blocks on the same level.
* Public key for the digital signature immediately follows signature.

## Defined tags ##

There are up to 16 billions possible tags. But I doubt that there would
be more than 254 of them.

### Simple Tags ###

0x1 Data block (interpreted according to corresponding content type
block. If context is textual, encoding is assumed to be utf-8)

0x2 Content type (ascii string like text/html)

0x3 Digital signature (ASN.1 der encoded)

0x4 Public key (ASN.1 der encoded)

0x5 Document tag name (utf-8 string)

0x6 Document tag value (utf-8 string)

0x7 Document ID (256 bit hash somehow constructed unique document id)

0x8 Version id (sequence of utf-8 characters which unicode values are
version numbers)

0x9. Part id (identifier of multimedia part within document such as
embedded image in html document).

0xA. In reply to (other document id). There can be only one such block
per document.

0xB. References (other document id). There can be several such blocks

0xC. Quotes (other document id). There can be several of them

0xD Signing date ( number of seconds since epoch.) Interpreted as big endian
number with number of bits 8×length.

0xE Session-specific article number

0xF  Mentions-person - contains 256-bit hash of person public key

0x10 size - big endian number with 8×length bits

0x11 Expiration hint. Length 1 byte. Values 0 - see other document
(mentioned by in-reply-to block), 1 - like newspaper (few days), 2 -
like magazine (at leas month) 2 - like almanac (at least year), 3 - like
book (possible indefinite), 4 - stone engraving (keep for eternity).

0x12 End of session mask. Length 1 byte. Bit 0 is set if there is no
more offers, bit 1 if there is no more acks, bit 2 if there is no more
acknowledged or unsolicited articles to send. Bit 3 is "no more space".
Can be sent during session to indicate that no more articles would be
acknowledged. Send as protocol message without outer compound tag.

0x13 Encrypted block.  Contains raw encrypted data. It is expected that
decryption of encryption block would end up with correct TLV structure.

0x14 Encrypted session key. AES-256-ECB encrypted random 256-bit session
key

0x15 Initialization vector. Raw 16 bytes of AES-256-CFB initialization
vector
.

0x16 Filter priority. Length 2 bytes. 0x8000 means "My local users want
this article". When filter block is stored by peer, its priority is
halved. If two peers send filters which match same article, their
priorities are summed up.

0x17 Message subject. Utf-8 string

0x19 UUID - 128bit integer which uniquely identifies something.

### Compound tags ###

0x41. Data block. Contains content-type, part id and data

0x42. Cheshirenet article. Contains document id, version id, subject, 0 or more 
tags, 0 or 1 in-reply-to, 0 or more references, 0 or more quotes, 0 or
more mentions-person, 1 or more datablock, signing time, digital signature and
publishers key

0x43, "Like" (group of signed tags added to document by someone other
than it original publisher) Contains document id, in-reply-to 0 or more
tags, signing date, signature, signer's key

0x44, Tag. Contains tag name and one or more tag values.

0x45. Cancel message. Contains document id, in-reply-to (id of document
to cancel), signing time, signature, signer's key

0x46. Hello message. Contains public key, size of messages which can be
send without offer-ack protocol and time of last synchronization with
this peer if known.

0x47. Article offer. Contain document-id, size and session-specific
document number

0x48. Article acknowledgement. Contains one or more session specific
document numbers.

0x49. Encrypted message. Contains encrypted block, public key of sender
(typically ephemeral) and 1 or more recipient block

0x4a. Encrypted message recipient block. Contains public key of recipient
and encrypted session key block

0x4b Filter block. Contains filter priority and data block with filter
text. Content type implied.

0x4c User profile request. Contains 1 or more UUIDs. Typically there
should be five random-generated UUIDs of nonexistent user profiles per
one real user profile.

0x4d User profile block. Contains uuid, public key of host where this
profile was last changed, timestamp of last change and encrypted data block.


## CryptoAlgorithms Used ##

*  Hash algorithm SHA-256
*  Public key algorithm - elliptic curve secp256k1
*  Signature algorithm ECDSA
*  Key exchange algorithm ECDH.
*  Symmetric encryption algorithm AES-256-CFB

## Compression ##

Compression is assumed to be handled by transport level protocol (I.e.
TLS).

## Article rank computation ##

Algorithm of article rank computation is to be defined yet. It should
sort article in the approximate order of priority to send over link. 
Priority should take into account signing date and filter priority at
least. The newer article is the higher priority should be.
