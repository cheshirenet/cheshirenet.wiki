Cheshirenet user nicknames are algorithmically derived from SHA-256 hash
of public key. It is essential that all cheshirenet implementations use
same algorighm to derive human-readable names from the hash.

Following algorithm is proposed:

1. We have dictionary of names and dictionary of places, also we have
base of syllabies. Dictionary of names and dictionary of places have
size of some power of two.
2. First bit of hash chooses between male and female given names
dictionary.
3. Some following bits used to construct family name from dictionary of
syllabies.
3. Next blocks for n bits where 2^n is size of names dictionary is used
for choose given name.
4. Blocks of m bits where 2^m is size of places dictionary, counted from
the end of hash is used to choose place.

So, we first compute family name, one given name and one place and get
something like

don Pedro Alvares de Grenada. If it is not enoug to distingusish user,
we get next unused n bit from the start and compute next given name. We
know that Spanish aristocrates can have up do dozen of given names.

Something like Pedro-Jose Alvares de Grenada.

If it is still not enough, to distingush users, we get next unused m
bits from the end and achive something like Pedro-Jose Alvares de
Grenada de Cordoba. And so on untill all 256 bits of hash would be used.

Typically people has some expectation how their nick would look like.
I.e. female user would prefer female nickname (or may be vice versa).
So, when generating user identity we should allow several attempts to
generate private key, so nickname generated from the hash of public key
would look satisfactory for user.

