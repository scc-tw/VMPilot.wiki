# The proof of calculating from OID to RealOp iff we have the key

> Refer to: `common/include/opcode_enum.hpp`

1. Each RealOpcode is associated with a unique SHA1 hash.
2. The SHA1 hash is calculated based on the opcode and the key.
3. If the key is known, the SHA1 hash can be reproduced for any given opcode.
4. By sorting the list of (SHA1, RealOpcode) pairs, we ensure that the array index represents the OI.
5. The start number is derived from the first element's SHA1 hash, specifically its last byte.
6. As the array index increases, the OID is determined by adding the array index to the start number.
7. Therefore, if the key is known and consistent, the relationship between RealOpcode and OID can be calculated by reproducing the SHA1 hash for a given opcode and following the indexing and offset logic described above.

In summary, the proof relies on the fact that the SHA1 hash is deterministic and consistent when calculated with the same key. By using this property, along with the indexing and offset calculations, the relationship between RealOpcode and OID can be established iff the key is known.

Let RealOp is $\mathbb{o}$, the key is $k$, and the one way hash function $f = SHA1(\mathbb{o}, k)$

$f$: $\mathbb{O} \rightarrow \mathbb{I}$, $\forall \mathbb{o} \in \mathbb{O}$

Even though the set of OID $\mathbb{I}$ is equivalent to the OI(opcode index) in the array.

We never know how OI maps to $\mathbb{O}$ if we don't have the key $k$.

On the other hand, the RealOp set $\mathbb{O}$ is public, so if we have the key $k$.
It is easily to calculate the OID set $\mathbb{I}$.

Hence, we could calculate from OID to RealOp iff we have the key.