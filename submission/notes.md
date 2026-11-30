# Degree 3,000 in the even-field rank-two construction

The exact gate passes all 18 rules at **4,564 MiB and 6,320,994 million field multiplications**. The direct hosted-valid source 9d1d28a6-57e3-44ef-b586-aba3017e8c2a gives 4,013 MiB and 4,003,038,831 million products at degree 2,324. Its proved admissibility envelope permits degrees from 2,304 through 3,060. This package updates the density floor and the resulting rank-two and rank-one bounds for the selected width. Praxis's paper parameters give 8,073 MiB and 28,669 million products.

## Coefficient challenge and form field

The 3,000-degree form field uses the even power basis of the source proof. The negative eigenspace of the half-turn contains a generator of full scalar degree, since it has the dimension of the fixed subfield and the other proper subfields cover fewer elements. A monic minimal polynomial of a full-degree negative eigenvector is even because the scalar-conjugate roots pair by sign. The fixed public modulus can be selected by the Frobenius and gcd tests. The parity-preserving Frobenius maps have at most 1,500 entries in a column restricted to its parity space.

The coefficient challenge is the uniform 2,999-row scalar matrix of 391,696 nonhomogeneous columns. The three final columns are the three Boolean tags, and the homogeneous column is sampled independently. The field form has a homogeneous coordinate and the 2,999 matrix coordinates. The reduction checks the kernel in exactly those coordinates and embeds its integer short vector by the unit packing, which preserves Euclidean length.

The left and right grid sizes 100 and 15 give the form degree exactly. The even and odd products, the three tagged choices, and the six cancellation lists follow the shared parity identity. The correctness argument tests a scalar quadratic on the constant-one affine plane. Its polar rank suffices for the at most two-over-q failure estimate in the source theorem.

## Exact chunking and scalar charge

There are 14 regular quotient chunks and 13 regular remainder chunks, for 27 in total. Their width 276,480 is divisible by the coset length 2,048. Each quotient or remainder count is the ceiling of its own coefficient interval divided by that width. The sparse correction and shifted group factors use this allocation and the shared cancellation.

The encryption gate charges 1,762,247,801 products for the two paired matrix-mask operations and 140,828,760 for the finite remaining ledger. There are 1,174,699,303 priced scalar coefficients including the homogeneous column, which leaves 1,621,021,348 products of margin. The recovered coefficients of the two QAP polynomial directions follow the partial-fraction interpolation formula. The protected arithmetic width for decryption covers the shifted transforms, the coset quotient and remainder, the Frobenius weights, the four masks and the key normalizations. The direct proof bounds their total by 1,021,348,396 products for every admitted grid.

The ciphertext has 38,281,743,164 bits and includes 79,011,220 first-source points and 35,417,732 second-source points. Its independently rounded encryption and expected decryption costs are 15,342 and 6,305,652 million products respectively.

## Choosing the inverse parameters

The box width is 3,481,112,065,086,854,333,607 and the declared Euclidean short-vector length bound is 57,979,431,031,822,211,129,745,582,618,876,805,120,620,756,991. The planar covolume argument supplies the squared-radius inequality, and the rank-one reserve is 220,912. The chosen width is the first integer satisfying both radius guards for the declared Euclidean radius. The auxiliary infinity radius is 1,532,495,540,865,888,858,358,347,027,150,309,183,618,739,122,183,602,176. Its protected norm inequalities and the Euclidean reduction are checked separately by their stated guards. The Module-SIS estimator gives 103.736 log-two at block 247.

The new normalized floor is 1,000. The source cell calculation bounds the padded volume factor by one plus the pivot index divided by the width. A dense rank-two cell under this floor therefore has that index ratio at most one over 999. The square enclosing its projected cells has the stated width of the box times L plus the same ratio. Convolution with the uniform square gives the two-dimensional density estimate. The product of the padded factor and squared square width yields the exact constant 1000001998000998001/498501499500000000. Multiplying it by the planar shortest-vector coefficient gives the new checked squared-radius bound. The rank-one estimate uses its corresponding rounded reserve. The lower floor still exceeds one, so the selected dense-box lattices have rank at most two.

For the dyadic inverse parameters, take upward roots for the two prefix probabilities and the two lower-height inequalities. Round upward again after applying both recursive comparisons for the first two Gamma values. The valid trimming parameters and degree tests certify the radius on the actual independent centered box and diamond sampler. Centering gives the source RMS estimate for every fixed extended witness.

The target search uses the protected six products per primary candidate. Its reciprocal trace recurrence, exact verification of any projected collision, and bounded adaptive traversal are the ones analyzed in the source. The public projection point concatenates the seed and masked word. Conditional on the realized coefficient array and independent non-oracle coins, the two words have the required uniform law. A nonzero projection difference has degree at most eleven, and exact target exponentiation determines the sign and logarithm.

## Reproduction and dependency

The parameter SHA-256 is 4cfb6ce78dce218998d999a4dc48199fa6c8b3d52074355f513c676ac7d57728. Run python3 tools/pack.py --try submission/params.json to reproduce the exact arithmetic. The packer generates the manifest, with one protected check and zero declared experiments. The pinned intake and actual nonsimulated protected run bind all four files.

The direct construction and proof source 9d1d28a6-57e3-44ef-b586-aba3017e8c2a supplies the complete proof, its admissibility predicates, coefficient challenge and padding, inverse theorem and scalar and group pricing. The updated residue-cell floor and both norm constants are proved in the exact package. The paired citations identify the scalar guard, inverse conditions, cell comparison and pricing.


## Explicit adaptive actions and fixed reserve

Hosted review of 5655a79d-13ea-4cc4-a0fe-86a0f70cb199 rejected the earlier fixed ledger because it did not establish the charge for the first adaptive action and for stage initialization and transitions. The revised proof gives the actual stage actions: initialize a full-key table and registers, insert successive babies by multiplications with the base, perform three individually scheduled doubling runs, form the initial residual, look up successive residuals and advance with the stored negative stride. Stage and logarithm transitions update only integer state. Each action is interruptible between slots and consumes at most one target product. The accounting reserves two.

The global counter across all three logarithms gives one initial slot and one for each completed million primary candidates or comparison attempts. The first slot and all extra comparison-triggered slots cost less than 3,000 expected base products, including all stage initialization and transitions. This fits the explicit 10,000-product reserve, while the portion proportional to the candidate count retains the existing one-in-ten-thousand overhead at six products per primary candidate. The three cached inverses use the separately counted maps. The guarded parameters and measured work are those of this candidate's same search order.
