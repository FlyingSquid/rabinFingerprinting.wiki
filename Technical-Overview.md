Flying Squid's Rabin Fingerprinting library provides a clean file transfer abstraction to the user, hiding the intricacies of a partial file transfer abstraction.

- Server-side files are split into blocks of maximum size 1 KB using a djb-2 based uniform random function of the form *f: byte * byte x byte --> {0, 1, ..., 1023}*. Block boundaries are determined when *f* returns 0.

- These blocks are treated as first-class objects and are locally cached. A custom protocol based on the [Value Based Web Caching](http://www.cs.berkeley.edu/~brewer/papers/vbwc.pdf) paper is then implemented to transfer files based on deltas in the blocks. Any changed block is transmitted in its entirety, while only the digests of old blocks are transmitted. Blocks of size 0 denote EOF.

- The client side library receives blocks and re-assembles them into files, using the inverse of the above approach.

