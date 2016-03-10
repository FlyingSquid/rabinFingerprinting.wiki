Flying Squid's **Rabin Fingerprinting** implements a class-based library that allows for partial file caching across a network. It utilizes a [djb2](http://www.cse.yorku.ca/~oz/hash.html)-based hashing and fingerprinting system and TCP.

While it does not use Rabin Fingerprinting, the implementation's name is an acknowledgement of the [Value Based Web Caching](http://www.cs.berkeley.edu/~brewer/papers/vbwc.pdf) paper by Rhea, Liang, and Brewer at Berkeley. The underlying protocol is heavily based on the Rabin cryptosystem based approach detailed in this paper.

API's for both server and client-side implementations are provided in `Client/rabinclient.h` and `Server/rabinserver.h` respectively.





