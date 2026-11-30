# Consecutive-node fixed-kernel arithmetic in the degree-67 period basis

The protected arithmetic passes all 18 rules at **5,526 MiB and 20,654 million field multiplications**. The direct hosted-valid degree-67 source f5fb880c-ffae-4b26-900d-14324786d55b measures 5,526 MiB and 20,664 million products. The paper records 8,073 MiB and 28,669 million multiplications.

## Two scalar outputs per column

The physical encryption computes two mask functionals over the same public split column. Convert the mask rows and the accumulated column functionals with the two transpose maps. Between those maps, the coordinate at each scalar root is an ordinary inner product. Pair the row indices i,j. Use the product of A_i+B_j with A_j+B_i, then subtract the products A_i A_j and B_i B_j. The result is exactly A_i B_i+A_j B_j. Hence this change leaves both encoded masks and all published exponents identically equal to their specified functions of the same coins.

One column product is shared by both masks. The two row corrections are evaluated once and reused across all the columns. The 65 rows give 32 pairs and a singleton. This uses 64 row products over the full set of columns and 98 products per live column per root. The 5,851 live positions include the independent homogeneous position and the full three tag columns. The coefficient transforms cost 134 per row and 133 per column functional. The split matrix reduction and kernel projection use the same order, uniform seed and integral coefficient positions. All unneeded columns are still independently sampled and get zero witness coefficients.

## Exact representation and fast basis maps

The prime conductor remains 269, and the multiplicative generator 2 gives an order-four subgroup through its 67th power. Over the rationals the sums of root powers on the cosets form an independent period basis, with integral structure constants by orbit counting. The periods sum to minus one, so the alternate integral basis consisting of the unit and all but one period has an integral inverse change of basis. The actual uniform coefficient instance uses this latter basis. Evaluated tuples split the order at the protected scalar modulus. The proof does not change these linear maps.

The period matrix is symmetric. Reversing the coefficient positions turns its multiplication into one fixed convolution in sixty-seven residues. The circuit evaluates the length-67 coefficient polynomial at all 132 consecutive integer nodes from minus 65 to 66. Each value is multiplied by one precomputed field element, with the public interpolation denominator and the fixed kernel evaluation combined in it. A final product at the prescribed top coefficient carries the degree-132 term, including when it vanishes. The field characteristic exceeds all differences of the integer nodes.

For reconstruction a balanced product tree combines the weighted values by its fixed integer polynomials. Each reconstruction scalar is an actual signed integer coefficient of a product of factors of the form X-t. The sum of the absolute values of the coefficients at any tree node is bounded by 66! times 67!. Multiplication by those signed coefficients is implemented through binary doubling, additions and signs. The fold into cyclic residues uses additions. The implementation has a quadratic bound on the number of integer scalings and uses more field additions per map than the short nested schedule. The benchmark prices the actual sampled matrix dimensions and counts field multiplications. The 132 finite products and final coefficient product are all counted. The inverse additionally requires one product for the rank-one correction, for 134 in total.

## Amended scalar ledger

The split mask charge is W=39,995,740, and the remaining scalar cost is V=170,605,551. The matrix prices 70,202,600 coefficients with 10,269 inactive columns. The exact slack is 6,509 products. All 5,851 live positions, including the homogeneous column, stay active. The 9 chunks have aligned width 815,104 and cover 7,322,129 powers.

There are 96,392,549 first-source and 42,525,382 second-source elements, for exactly 46,353,098,859 ciphertext bits. Separately rounded encryption and expected decryption are 14,288 and 6,366 million products. The protected Module-SIS estimator reports 103.735 at block size 246.

The decryption and security proof inherits the degree-4,356 form over a degree-121 seed, the same hand-bounded scalar sampler, and exact fallback for admissible witness tags. The actual construction has the same finite source and field views, so the masked message uses the very same target-element law. The extractor checks each reconstructed complete vector for Booleanity, including nonpivot exterior coordinates, before testing the system and returning an external witness. No search parameter or probability estimate changes.

## Attribution and exact package

The direct submission b2a3b2da-c9e1-443b-857e-87f836657791 supplies the full degree-67 integral order, exact convolution and inverse transpose, the original two-mask operation ledger, and the remaining security and correctness proofs. The hosted-valid degree-231 certified submission 45cc8ba4-48a8-4aad-8f1a-52a7f2448779 supplies the two-mask scalar pairing schedule. The paired citations identify the previous and new C5 and C7 arithmetic and the inherited exact period and form constraints. Those submissions are identified by exact local proof hashes.

An earlier degree-67 source is eb5bd6a5-7ec4-4bcf-9310-40d92796c5c2. The matched shared right-factor circuit comes from 45be04ad-eba0-41a7-945d-dce2a5b52aa5. The paired proof citations identify both schedules and the exact finite security assumptions.

The parameter SHA-256 is da1d81397f667c7703d06799f361929b4ad314398033b3cb77075cd9366a7160. Run python3 tools/pack.py --try submission/params.json to reproduce the arithmetic. The organizer packer writes the manifest and the pinned verifier performs its one protected check. The package declares zero experiments. The exact intake and runtime check are credential-free, and hosted proof review and manual promotion remain separate.

## Sampled dimensions and prior submission

The direct published circuit source is 7f3e5b30-950f-49e8-83c4-f60b2d8669c5, which has completed hosted model review at 5,526 MiB and 20,658 million field multiplications. The current 9-chunk circuit samples 16,120 homogeneous and nonhomogeneous columns in total, including 5,851 live ones. The parameter guard charges all sampled coefficient slots even when the witness completion sets their coefficients to zero. With the explicit bounded-multiplication convolution, fewer independent inactive columns are needed to cover the unchanged protected coefficient tariff. The six-product primary search tariff and all adaptive charges are carried forward in full. The exact package declares one protected checker and zero experiments.


The hosted decision for 1a03a274-0bd6-43b7-ae64-70b358d47d39 found that the opening C5 guard still stated the predecessor's inverse and forward counts while the exact checked expression and later circuit used 134 and 133. The opening guard and the mask-ledger references here consistently use 134 and 133, and C5 describes the paired dot-product circuit that it charges. The exact source sections are disclosed in the attribution. The full-certificate payload lets hosted review evaluate the same guard as the checker.
