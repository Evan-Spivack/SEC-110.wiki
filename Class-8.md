# Summery

* Week 7 Review
> We talked about the CIA triad and added two new terms, NR and Authenticity.
* Hash Functions
> We went over what hashes are, what they do, and some properties, like that the message will always produce a hash with the same length. For example, SHA256 will always give 256 bit hashes. Hashes are supposed to be impossible to reverse, meaning it should be impossible to revert a hash back into it's unencrypted form. Hashes are collision resistant, meaning hashes will never be mappable to multiple inputs. Each hash has its own input.
* Where Hashes are used
> We went over how hashes are used in the real world, with examples including:
** Password files, which is how password hashes are stored. It's impossible to see the plain text of the password, providing an extra layer of security.
** Digital signatures for when sighing a message digitally, the hash value is encrypted instead of the message itself.
** File signatures, where hashes serve as a fingerprint or signature for to help verify if a file is safe to install.
* Hash algorithms
> * Message Digest Algorithms (MD)
> > * MD4: 128 bit digests used in TLS certificates
> > * MD5: Similar to MD4
> * Secure Hash Algorithm (SHA)
> >* SHA1 designed by NSA and published by NIST in 1993 as Federal Info Processing Standard
> >* SHA2 current standard