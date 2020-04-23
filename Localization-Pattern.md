### Symbol Choice
Although a visual pattern may consist of any set of symbols (such micro-dots of various offsets), binary pixel blocks were the obvious choice for this particular application, primarily because they can be sampled using very low resolution images, in turn significantly reducing real-time processing requirements.

### Uniqueness
For a pattern to be usable for positioning, the minimum requirement is that every local window of that pattern must be unique, otherwise the mapping from local pattern to position will not be 1-to-1 leading to ambiguities.

### De Bruijn Sequences
In the 1-D case, a valid positioning sequence can be defined as any string where every substring of length *n* is unique. The longest of such strings for a given code length *n* is called [De Bruijn Sequences](https://en.wikipedia.org/wiki/De_Bruijn_sequence), which are cyclic sequences of length 2^*n* that contain every possible code as substring once. There exist various methods to construct De Bruijn Sequences that will not be detailed here. The significant takeaway is that 2^*n* is established as the theoretical maximum number of positions that can be decoded from a *n*-bit code.

A 2D generalization also exists called the [De bruijn Torus](https://en.wikipedia.org/wiki/De_Bruijn_torus), which are of size (2^*n*)(2^*n*) and densely contain every matrix of size *n* x *n* uniquely. It would seem that this makes the ideal basis for a 2D positioning pattern, but in practice, there is no known algorithm to efficiently decode it. Another shortcoming is that because the pattern is maximally dense, it has no buffer to detect or correct decoding errors, since every single bit flip will map to another position.

### 1D Separable Pattern
The structure of the 2D is pattern primarily inspired by a method detailed by [Bruckstien et al](https://www.researchgate.net/publication/51966183_Simple_and_Robust_Binary_Self-Location_Patterns), where the outer product of two 1D sequences are taken using XOR as the composition operator.
For example: 
|   |   |   |   |   |   |
|---|---|---|---|---|---|
|   |   | 1 | 0 | 0 | 1 |
|   |   |   |   |   |   |
| 1 |   | 0 | 1 | 1 | 0 |
| 0 |   | 1 | 0 | 0 | 1 |
| 1 |   | 0 | 1 | 1 | 0 |
| 0 |   | 1 | 0 | 0 | 1 |
