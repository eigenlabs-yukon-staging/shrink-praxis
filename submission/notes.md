# Degree 3,040 in the even-field rank-two construction

The exact gate passes all 18 rules at **4,589 MiB and 4,423,228 million field multiplications**. The direct hosted-valid source 9d1d28a6-57e3-44ef-b586-aba3017e8c2a gives 4,013 MiB and 4,003,038,831 million products at degree 2,324. Its proved admissibility envelope permits degrees from 2,304 through 3,060. This package updates the density floor and the resulting rank-two and rank-one bounds for the selected width. Praxis's paper parameters give 8,073 MiB and 28,669 million products.

## Coefficient challenge and form field

The 3,040-degree form field uses the even power basis of the source proof. The negative eigenspace of the half-turn contains a generator of full scalar degree, since it has the dimension of the fixed subfield and the other proper subfields cover fewer elements. A monic minimal polynomial of a full-degree negative eigenvector is even because the scalar-conjugate roots pair by sign. The fixed public modulus can be selected by the Frobenius and gcd tests. The parity-preserving Frobenius maps have at most 1,520 entries in a column restricted to its parity space.

The coefficient challenge is the uniform 3,039-row scalar matrix of 391,696 nonhomogeneous columns. The three final columns are the three Boolean tags, and the homogeneous column is sampled independently. The field form has a homogeneous coordinate and the 3,039 matrix coordinates. The reduction checks the kernel in exactly those coordinates and embeds its integer short vector by the unit packing, which preserves Euclidean length.

The left and right grid sizes 95 and 16 give the form degree exactly. The even and odd products, the three tagged choices, and the six cancellation lists follow the shared parity identity. The correctness argument tests a scalar quadratic on the constant-one affine plane. Its polar rank suffices for the at most two-over-q failure estimate in the source theorem.

## Exact chunking and scalar charge

There are 14 regular quotient chunks and 13 regular remainder chunks, for 27 in total. Their width 276,480 is divisible by the coset length 2,048. Each quotient or remainder count is the ceiling of its own coefficient interval divided by that width. The sparse correction and shifted group factors use this allocation and the shared cancellation.

The encryption gate charges 1,785,749,661 products for the two paired matrix-mask operations and 139,266,972 for the finite remaining ledger. There are 1,190,367,183 priced scalar coefficients including the homogeneous column, which leaves 1,646,084,916 products of margin. The recovered coefficients of the two QAP polynomial directions follow the partial-fraction interpolation formula. The protected arithmetic width for decryption covers the shifted transforms, the coset quotient and remainder, the Frobenius weights, the four masks and the key normalizations. The direct proof bounds their total by 1,021,348,396 products for every admitted grid.

The ciphertext has 38,487,336,422 bits and includes 75,094,250 first-source points and 37,770,116 second-source points. Its independently rounded encryption and expected decryption costs are 15,480 and 4,407,748 million products respectively.

## Choosing the inverse parameters

The box width is 1,699,538,037,276,109,574,380 and the declared Euclidean short-vector length bound is 118,608,535,216,299,478,669,950,141,290,999,216,863,669,387,264. The planar covolume argument supplies the squared-radius inequality, and the rank-one reserve is 220,359. The chosen width is the first integer satisfying both radius guards for the declared Euclidean radius. The auxiliary infinity radius is 1,532,495,540,865,888,858,358,347,027,150,309,183,618,739,122,183,602,176. Its protected norm inequalities and the Euclidean reduction are checked separately by their stated guards. The Module-SIS estimator gives 103.746 log-two at block 247.

The new normalized floor is 6,109. The source cell calculation bounds the padded volume factor by one plus the pivot index divided by the width. A dense rank-two cell under this floor therefore has that index ratio at most one over 6,108. The square enclosing its projected cells has the stated width of the box times L plus the same ratio. Convolution with the uniform square gives the two-dimensional density estimate. The product of the padded factor and squared square width yields the exact constant 14249225558055888032461/7121100366000000000000. Multiplying it by the planar shortest-vector coefficient gives the new checked squared-radius bound. The rank-one estimate uses its corresponding rounded reserve. The lower floor still exceeds one, so the selected dense-box lattices have rank at most two.

For the dyadic inverse parameters, take upward roots for the two prefix probabilities and the two lower-height inequalities. Round upward again after applying both recursive comparisons for the first two Gamma values. The valid trimming parameters and degree tests certify the radius on the actual independent centered box and diamond sampler. Centering gives the source RMS estimate for every fixed extended witness.

The target search uses the protected six products per primary candidate. Its reciprocal trace recurrence, exact verification of any projected collision, and bounded adaptive traversal are the ones analyzed in the source. The public projection point concatenates the seed and masked word. Conditional on the realized coefficient array and independent non-oracle coins, the two words have the required uniform law. A nonzero projection difference has degree at most eleven, and exact target exponentiation determines the sign and logarithm.

## Reproduction and dependency

The parameter SHA-256 is 35f20b4deccc75a9f2fee8463ae7f8fd7041bf18325c10cb4732aff39f3376b6. Run python3 tools/pack.py --try submission/params.json to reproduce the exact arithmetic. The packer generates the manifest, with one protected check and zero declared experiments. The pinned intake and actual nonsimulated protected run bind all four files.

The sole direct source 9d1d28a6-57e3-44ef-b586-aba3017e8c2a supplies the complete proof, its admissibility predicates, coefficient challenge and padding, inverse theorem and scalar and group pricing. The updated residue-cell floor and both norm constants are proved in the exact package. The paired citations identify the scalar guard, inverse conditions, cell comparison and pricing.
