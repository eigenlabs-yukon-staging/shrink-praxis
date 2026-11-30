# Nested fixed-kernel arithmetic in the degree-67 period basis

The protected arithmetic passes all 18 rules at **5,526 MiB and 20,658 million field multiplications**. The direct hosted-valid degree-67 source f5fb880c-ffae-4b26-900d-14324786d55b measures 5,526 MiB and 20,664 million products. The paper records 8,073 MiB and 28,669 million multiplications.

## Two scalar outputs per column

The physical encryption computes two mask functionals over the same public split column. Convert the mask rows and the accumulated column functionals with the two transpose maps. Between those maps, the coordinate at each scalar root is an ordinary inner product. Pair the row indices i,j. Use the product of A_i+B_j with A_j+B_i, then subtract the products A_i A_j and B_i B_j. The result is exactly A_i B_i+A_j B_j. Hence this change leaves both encoded masks and all published exponents identically equal to their specified functions of the same coins.

One column product is shared by both masks. The two row corrections are evaluated once and reused across all the columns. The 65 rows give 32 pairs and a singleton. This uses 64 row products over the full set of columns and 98 products per live column per root. The 5,851 live positions include the independent homogeneous position and the full three tag columns. The coefficient transforms cost 378 per row and 377 per column functional. The split matrix reduction and kernel projection use the same order, uniform seed and integral coefficient positions. All unneeded columns are still independently sampled and get zero witness coefficients.

## Exact representation and fast basis maps

The prime conductor remains 269, and the multiplicative generator 2 gives an order-four subgroup through its 67th power. Over the rationals the sums of root powers on the cosets form an independent period basis, with integral structure constants by orbit counting. The periods sum to minus one, so the alternate integral basis consisting of the unit and all but one period has an integral inverse change of basis. The actual uniform coefficient instance uses this latter basis. Evaluated tuples split the order at the protected scalar modulus. The proof does not change these linear maps.

The period matrix is symmetric. Reversing the input in the cyclic indexing makes it multiplication by one fixed coefficient vector modulo the sixty-seventh power minus one. Compute the ordinary product in three stages. At length 67 split into four blocks of fourteen and one block of eleven. At lengths fourteen and eleven split the coefficient lists into blocks of three with a final block of two. The scalar leaves at length three or two use five or three products. The higher stages recover coefficients by integer-node interpolation after predividing fixed kernel samples by the corresponding nonzero denominators. The finite nodes are prefixes of zero, plus and minus one, plus and minus two, plus and minus three, and four. An infinity node gives the leading coefficient. All other small fixed integer factors are implemented by binary additions and negations. Folding into sixty-seven residues needs only additions.

The length-fourteen and length-eleven products use 43 and 33 leaves. The full convolution uses eight products of length fourteen and one of length eleven, giving 377 leaf products. The inverse map folds the conductor inverse into those same fixed kernels. Its Gram formula leaves one scaled sum, so either inverse direction uses 378 products. The inner fixed-kernel idea is adapted from 58a77b1e-2673-49d0-b0e6-bbda8f3131c1. The explicit period kernel, leaf divisors and integer transforms are all predetermined by the public period table. A local arithmetic check compared 250 field polynomial products to direct multiplication. The submission declares no experiment.

## Amended scalar ledger

The split mask charge is W=42,882,748, and the remaining scalar cost is V=170,605,551. The matrix prices 71,165,055 coefficients with 10,490 inactive columns. The exact slack is 6,866 products. All 5,851 live positions, including the homogeneous column, stay active. The 9 chunks have aligned width 815,104 and cover 7,322,129 powers.

There are 96,392,549 first-source and 42,525,382 second-source elements, for exactly 46,353,098,859 ciphertext bits. Separately rounded encryption and expected decryption are 14,291 and 6,367 million products. The protected Module-SIS estimator reports 103.735 at block size 246.

The decryption and security proof inherits the degree-4,356 form over a degree-121 seed, the same hand-bounded scalar sampler, and exact fallback for admissible witness tags. The actual construction has the same finite source and field views, so the masked message uses the very same target-element law. The extractor checks each reconstructed complete vector for Booleanity, including nonpivot exterior coordinates, before testing the system and returning an external witness. No search parameter or probability estimate changes.

## Attribution and exact package

The direct submission b2a3b2da-c9e1-443b-857e-87f836657791 supplies the full degree-67 integral order, exact convolution and inverse transpose, the original two-mask operation ledger, and the remaining security and correctness proofs. The hosted-valid degree-231 certified submission 45cc8ba4-48a8-4aad-8f1a-52a7f2448779 supplies the two-mask scalar pairing schedule. The paired citations identify the previous and new C5 and C7 arithmetic and the inherited exact period and form constraints. Those submissions are identified by exact local proof hashes.

An earlier degree-67 source is eb5bd6a5-7ec4-4bcf-9310-40d92796c5c2. The matched shared right-factor circuit comes from 45be04ad-eba0-41a7-945d-dce2a5b52aa5. The paired proof citations identify both schedules and the exact finite security assumptions.

The parameter SHA-256 is b54c71a24d5d2344fdc83df76e2fb1fd121697f122836d57a53c4845fb88ec00. Run python3 tools/pack.py --try submission/params.json to reproduce the arithmetic. The organizer packer writes the manifest and the pinned verifier performs its one protected check. The package declares zero experiments. The exact intake and runtime check are credential-free, and hosted proof review and manual promotion remain separate.
