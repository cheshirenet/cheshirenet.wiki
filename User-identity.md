User identity consists of two parts:

1. Set of cryptographic keys
2. List of subscribed groups and other bookmarks (equivalent of Netnews
.newsrc file). We call it *network fragment* (NF-file) 

Set of cryptographic keys is stored steganographically inside a PNG
image which is used as user avatar (so, if you have a slightest notion
that someone wants to track your identity and link real-life person
with cheshirenet identity, don't use your photo. Use animation
character, photo of some celebrity or photo of your kitten.).

When connected to cheshirenet node using web browser, user would be
presented with set of such pictures. He have to pick one and enter
password.

Steganographic data would be extracted from picture, keys deciphered
and nickname is calculated from the public key and presented to the
user.

If user sees his nickname (which he should remember), than password was
entered correctly.

It is possible to have several different passwords which produce
distinct identities from the same set of encrypted data.

Moreover it is recommended to people which need plausible deniability of
their cheshirenet identity to have second password which would generate
innocent identity and maintain that identity by posting some life-log
messages into local newsgroups (photos of pets, description of picnics
etc).

## Format of keys storage ##

Typical size of userpic is 100x100 pixels. We use steganographic
algorithm used in [[stepic|http://domnit.org/stepic/doc/]] module which
uses 3 pixels of RGB image to store one byte of information. So, with
100x100 image about 3Kb of info can be stored.

There is intentionally no structure which can be verified in the data
block. It contains following information:

1. 8 bytes of random salt used for PBKDF function. 
2. 32 bytes of EC private key which uses secp256k1 curve
3. 16 bytes of UUID used as name of the NF-file
4. 16 bytes of IV to decrypt NF-file
5. 32 bytes of symmetric key to decrypt NF-file

All fields except salt are encrypted using AES-256-CFB using key and iv
computed with salt and user-entered password using PKCS#5 PBKDF2
function with fixed number of iterations (2000).

As you can see, any password entered produces some valid keys and valid
name of NF-file.

User can download its userpic and upload into other cheshirenet node.

When userpic is included in the cheshirenet message, steganographic data
should be cleared from it and replaced by random bytes, but keeping
stepic "data continuation" and "end of data" markers.

== Structure of NF-file ==

We haven't yet specified structure of NF-file. There are some thoughts.

1. NF-file is stored encrypted by key and IV stored steganographically
in the userpic, with AES-256-CFB algorithm. So, without decryption it should look as completely random data
2. NF-file should be compressed before encryption (which makes it even
more random and saves space, because encrypted data are not compressed
well after encryption).
3. User would have several NF files on the different devices (as they
would be derived from same userpic, they would have same name) and want
to synchronize them. So, format of the NF file should allow merge two
files. 
4. Probably it is good idea to sync NF-files automatically during  spool
sync, if file exists on both sides of synchronization. It poses some
security risks, but greatly improves usability.


