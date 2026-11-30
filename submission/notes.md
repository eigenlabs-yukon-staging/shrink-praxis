# Paired mask products in the degree-67 period basis

The protected arithmetic passes all 18 rules at **5,526 MiB and 20,683 million field multiplications**. The directly preceding hosted-valid construction b2a3b2da-c9e1-443b-857e-87f836657791 measures 5,526 MiB and 20,699 million products. The new multiplication schedule saves 16 million products at the same exact ciphertext length. The paper's reference is 8,073 MiB and 28,669 million products.

## Two scalar outputs per column

The physical encryption computes two mask functionals over the same public split column. Convert the mask rows and the accumulated column functionals with the parent's two transpose maps. Between those maps, the coordinate at each scalar root is an ordinary inner product. Pair the row indices i,j. Use the product of A_i+B_j with A_j+B_i, then subtract the products A_i A_j and B_i B_j. The result is exactly A_i B_i+A_j B_j. Hence this change leaves both encoded masks and all published exponents identically equal to their specified functions of the same coins.

One column product is shared by both masks. The two row corrections are evaluated once and reused across all the columns. The 65 rows give 32 pairs and a singleton. This uses 64 row products over the full set of columns and 98 products per live column per root. The 5,851 live positions include the independent homogeneous position and the full three tag columns. The coefficient transforms still cost 853 per row and 785 per column functional. The split matrix reduction and kernel projection use the same order, uniform seed and integral coefficient positions. All unneeded columns are still independently sampled and get zero witness coefficients.

## Exact representation and fast basis maps

The prime conductor remains 269, and the multiplicative generator 2 gives an order-four subgroup through its 67th power. Over the rationals the sums of root powers on the cosets form an independent period basis, with integral structure constants by orbit counting. The periods sum to minus one, so the alternate integral basis consisting of the unit and all but one period has an integral inverse change of basis. The actual uniform coefficient instance uses this latter basis. Evaluated tuples split the order at the protected scalar modulus. The proof does not change these linear maps.

Under compatible cyclic indexings the simultaneous period evaluation has entry indexed by the sum of the row and column indices. Reverse the input cyclically to apply this as a cyclic convolution by the fixed period vector. Both factors have degree below 67. The length-128 cyclic product aliases the five highest possible ordinary coefficients into positions 0 through 4. Compute those five separately as the first five reversed-product coefficients, using a triangular sum of fifteen fixed-coefficient products. Subtract the alias in each wrapped position, append the recovered coefficients and fold modulo the degree-67 cyclic relation. All folding and correction after obtaining the high coefficients use additions. The transpose has the same period matrix, and the integral basis changes use additions and signs.

## Amended operation ledger

The paired two-output charge is W=47,718,914. All other encoder work uses the inherited V=184,314,910, including the native target bound and fixed per-leg transforms. The number of charged matrix coefficients is 77,344,800, and three times this count exceeds W+V by 576. One fewer unused column would make the arithmetic guard fail. The nine chunks have aligned length 815,104 and cover the merged interval of 7,322,129 powers. All field, label and decoder bounds continue to use the same aligned-domain proof and scalar witness relation.

There are 96,392,549 first-source and 42,525,382 second-source elements, for exactly 46,353,098,859 ciphertext bits. The separately rounded encryption and expected decryption charges are 14,310 and 6,374 million products. The protected Module-SIS estimate reports 103.735 at block size 246.

The decryption and security proof inherits the degree-4,356 form over a degree-121 seed, the same hand-bounded scalar sampler, and exact fallback for admissible witness tags. The actual construction has the same finite source and field views, so the masked message uses the very same target-element law. The extractor checks each reconstructed complete vector for Booleanity, including nonpivot exterior coordinates, before testing the system and returning an external witness. No search parameter or probability estimate changes.

## Attribution and exact package

The direct submission b2a3b2da-c9e1-443b-857e-87f836657791 supplies the full degree-67 integral order, exact convolution and inverse transpose, the original two-mask operation ledger, and the remaining security and correctness proofs. The hosted-valid degree-231 certified submission 45cc8ba4-48a8-4aad-8f1a-52a7f2448779 supplies the two-mask scalar pairing schedule. The paired citations identify the previous and new C5 and C7 arithmetic and the inherited exact period and form constraints. Those submissions are identified by exact local proof hashes.

The parameter SHA-256 is 14a37e52f992cf1043e2901d272004122b5c0a93a03f06973ce182e01ed234c0. Run python3 tools/pack.py --try submission/params.json to reproduce the arithmetic. The organizer packer writes the manifest and the pinned verifier performs its one protected check. The package declares zero experiments. The exact intake and runtime check are credential-free, and hosted proof review and manual promotion remain separate.
