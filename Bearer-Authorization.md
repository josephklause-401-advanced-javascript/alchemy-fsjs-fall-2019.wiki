JWT does not care about encryption, it cares about authorization which is to say that it can always get the answer for "have the contents of this Token been manipulated. Therefore the server will know it has been manipulated and will disregard the token.

It's like if I have a secret decoder pen, and you have a secret decoder pen, and we both know to set it to D12. It doesn't matter if jimmy over here knows we're setting it to D12, he can't read what we can if he doesn't have the same decoder pen.

Why is JWT not concerned with encrpyting contents?
* Because it assumes that this is a solved problem (another part of the code handles it)
* because it keeps things simple
* because it doesn't store sensitive data