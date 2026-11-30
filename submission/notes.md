# Degree 2,492 in the even-field rank-two construction

The exact gate passes all 18 rules at **4,157 MiB and 743,417,313 million field multiplications**. The direct hosted-valid source 9d1d28a6-57e3-44ef-b586-aba3017e8c2a gives 4,013 MiB and 4,003,038,831 million products at degree 2,324. Its proved admissibility envelope permits degrees from 2,304 through 3,060. This package uses that complete proof and selects a different grid, Euclidean radius and width. Praxis's paper parameters give 8,073 MiB and 28,669 million products.

## Coefficient challenge and form field

The 2,492-degree form field uses the even power basis of the source proof. The negative eigenspace of the half-turn contains a generator of full scalar degree, since it has the dimension of the fixed subfield and the other proper subfields cover fewer elements. A monic minimal polynomial of a full-degree negative eigenvector is even because the scalar-conjugate roots pair by sign. The fixed public modulus can be selected by the Frobenius and gcd tests. The parity-preserving Frobenius maps have at most 1,246 entries in a column restricted to its parity space.

The coefficient challenge is the uniform 2,491-row scalar matrix of 391,696 nonhomogeneous columns. The three final columns are the three Boolean tags, and the homogeneous column is sampled independently. The field form has a homogeneous coordinate and the 2,491 matrix coordinates. The reduction checks the kernel in exactly those coordinates and embeds its integer short vector by the unit packing, which preserves Euclidean length.

The left and right grid sizes 89 and 14 give the form degree exactly. The even and odd products, the three tagged choices, and the six cancellation lists follow the shared parity identity. The correctness argument tests a scalar quadratic on the constant-one affine plane. Its polar rank suffices for the at most two-over-q failure estimate in the source theorem.

## Exact chunking and scalar charge

There are 15 regular quotient chunks and 13 regular remainder chunks, for 28 in total. Their width 268,288 is divisible by the coset length 2,048. Each quotient or remainder count is the ceiling of its own coefficient interval divided by that width. The sparse correction and shifted group factors use this allocation and the shared cancellation.

The encryption gate charges 1,463,774,179 products for the two paired matrix-mask operations and 129,793,364 for the finite remaining ledger. There are 975,717,227 priced scalar coefficients including the homogeneous column, which leaves 1,333,584,138 products of margin. The recovered coefficients of the two QAP polynomial directions follow the partial-fraction interpolation formula. The protected arithmetic width for decryption covers the shifted transforms, the coset quotient and remainder, the Frobenius weights, the four masks and the key normalizations. The direct proof bounds their total by 1,021,348,396 products for every admitted grid.

The ciphertext has 34,866,550,446 bits and includes 70,385,698 first-source points and 33,043,348 second-source points. Its independently rounded encryption and expected decryption costs are 13,799 and 743,403,515 million products respectively.

## Choosing the inverse parameters

The box width is 48,475,674,686,084,090,419,237,029 and the declared Euclidean short-vector length bound is 4,157,347,468,668,673,394,595,504,561,666,665,834,610,687. The planar covolume argument supplies the squared-radius inequality, and the rank-one reserve is 220,251. The chosen width is the first integer satisfying both radius guards for the declared Euclidean radius. The auxiliary infinity radius is 1,532,495,540,865,888,858,358,347,027,150,309,183,618,739,122,183,602,176. Its protected norm inequalities and the Euclidean reduction are checked separately by their stated guards. The Module-SIS estimator gives 103.599 log-two at block 247.

For the dyadic inverse parameters, take upward roots for the two prefix probabilities and the two lower-height inequalities. Round upward again after applying both recursive comparisons for the first two Gamma values. The valid trimming parameters and degree tests certify the radius on the actual independent centered box and diamond sampler. Centering gives the source RMS estimate for every fixed extended witness.

The target search uses the protected six products per primary candidate. Its reciprocal trace recurrence, exact verification of any projected collision, and bounded adaptive traversal are the ones analyzed in the source. The public projection point concatenates the seed and masked word. Conditional on the realized coefficient array and independent non-oracle coins, the two words have the required uniform law. A nonzero projection difference has degree at most eleven, and exact target exponentiation determines the sign and logarithm.

## Reproduction and dependency

The parameter SHA-256 is 57dd137c2ba1cc82b46d0fb667fd42d3436ec57cc048ddb0660e11f306dc2e0b. Run python3 tools/pack.py --try submission/params.json to reproduce the exact arithmetic. The packer generates the manifest, with one protected check and zero declared experiments. The pinned intake and actual nonsimulated protected run bind all four files.

The sole direct source 9d1d28a6-57e3-44ef-b586-aba3017e8c2a supplies the complete proof, its admissibility predicates, coefficient challenge and padding, inverse theorem and scalar and group pricing. The proof bytes match the restored source. The paired citations identify the envelope, the inverse guard and the allocation and search arguments.
