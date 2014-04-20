[Twister](http://twister.net.co/) is a distributed microblogging peer-to-peer platform.

# Differences from cheshirenet
1. Unlike cheshirenet twister supports unique nicknames. [Paper](http://arxiv.org/abs/1312.7152):
> The ability to provide easy to remember user logins must be considered
a fundamental requirement.

2. In order to support distributed nickname database CPU-capable nodes have right to broadcast "promoted messages", it works like bitcoin chainblock.
3. The messages are limited by 140 characters.
4. Twister is not designed to be protected from massive attacks; twister FAQ says:
> the current threat model clearly assumes that the attacker is not a government but rather an user just like you.
> 
>we should leave the problem of secure anonymizing technology implementation to the experts of the field

5. Operates only online.

# Cryptography
>twister uses the same elliptic curve parameters of Bitcoin, namely secp256k1. This is not the curve that was supposedly compromised by NSA, which is called sec256r1. A (non-compromised) 256-bit ECC public key should provide comparable security to a 3072-bit RSA public key (at least that is what we are told by the experts).
