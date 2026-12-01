# Degree-109 period interpolation at degree 3,816

The protected arithmetic passes all 18 rules at **5,140 MiB and 159,109 million field multiplications**. The direct hosted-valid point e7210e42-3f03-4751-856d-b272ebd1927c reports 5,140 MiB and 159,121 million products. This candidate saves twelve million products at the same reported size. The objective counts field multiplications, and the changed basis method trades additional field additions for fewer multiplications.

## Integral order and exact integer-point basis maps

The coefficient order remains the degree-109 period order at conductor 122,081. The scalar splitting guard maps the modulus into the stabilizing subgroup. The period evaluation is invertible by the Gram identity. The integral unit basis conversion only adds or changes signs. The period matrix becomes a fixed cyclic convolution after reversing the input. An inverse convolution commutes with cyclic shift and is determined by its first column. Thus the two inverse and two forward maps, including their transposes, all use one fixed cyclic convolution plus signs and index changes.

For degree at most 108 in each factor, evaluate at the 216 points from minus 107 through 108. Store the fixed factor's value divided by the derivative of the entire point product at each point. After multiplication by these factors and the one leading-coefficient product, reconstruct by interpolation. The leading coefficient and all point values agree with the ordinary product. The difference has degree below 216, so it is identically zero. Folding modulo the degree-109 cyclic relation yields the required map.

Horner and the product tree use signed binary additions and doublings to scale by small integers or multiply by their corresponding linear factors. The tree joins two partial interpolation sums after multiplying each by the other child's linear factors. The number of coefficient updates is bounded by sums of squared node sizes plus the leading term and Horner evaluations. The resulting bound is under 5.7 million additions or doublings per map and 217 field multiplications. This adds work in the unscored additive operations relative to the direct source. The method is the degree-109 instantiation of the reviewed small-point method in ab6df438-1e0d-4788-addd-1c9949a3ee65. The seed law is still independent uniform split tuples through the same bijective evaluation.

## Paired mask multiplication

At each split root pair adjacent rows. The identity (a+v)(b+u) minus ab minus uv gives au+bv for a row functional and a matrix column. The ab term is precomputed once per mask and reused across columns. The uv term is shared between both masks. There are three products per complete pair per column after setup, with two for a final unpaired row. The two transpose conversions each use the updated 217-product map. The full matrix-mask cost is 22,366,074 products including setup, both transforms and the homogeneous column. Inactive columns remain uniform coefficient-ring entries and are still charged in the matrix, with zero honest input coefficients.

## Pruned exact low products

For each of the 2,048 residues in the QAP division, the reverse-quotient and remainder products respectively need at most 1,884 and 1,692 coefficients. Split each factor into a low block of length 1,024 and a high block shifted by 1,024. The low product needs the ordinary low-block product and the shifted sum of cross products. All these products fit a length-2,048 cyclic convolution without alias. The two fixed block spectra are pre-scaled by the inverse length. There are three pointwise products, two forward transforms and two unnormalized inverse transforms. In the high-block forward transform only a prefix of the input can be nonzero. For the cross inverse the same length of output prefix suffices.

The proof gives an even/odd recurrence that bounds the number of nonunit twiddles given both a contiguous input prefix and a contiguous output prefix. At each join, the children need the parent output prefix length capped at the child length, since the paired indices coincide modulo that length. A useful shared twiddle is multiplied once. The full low-block forward and inverse bounds are each 9,217. Both high-block and cross transform bounds are 9,053 for the 1,884-coefficient product and 8,861 for the 1,692-coefficient product. Including the pointwise products this yields 42,684 and 42,300 products per residue, or 174,047,232 for the entire division. The prior two-block calculation charged 176,177,152.

## Exact cost binding

The non-mask encryption ledger remains 163,100,955 products. The protected coefficient charge is 61,825,890. The guard has 10,641 products to spare, and removing one column fails by 804. The actual ciphertext length remains 43,114,799,509 bits. Protected Module-SIS hardness is 103.636 log-two.

The finite scalar decryption ledger is now 691,759,393 products before generic charges and expected search. It uses 780,766 products to evaluate all live and homogeneous witness words, and 30,380 to invert the baseline and three tag directions. The rest keeps the direct source's pruned QAP, weight and mask computations. These are the same mathematical maps and terms in encryption and decryption. The shifted native search and the inverse and extraction proofs remain those of the direct source.

## Reproduction and attribution

Parameter SHA-256 is be43ea0efd803bbbbb94888391e03f437ca97338e58547d0b21ce7b57e71fe46. The protected packer evaluates the candidate with python3 tools/pack.py --try submission/params.json and writes its manifest. The manifest declares one protected check and zero experiments. Pinned structure, credential-free intake, prepared runtime and nonsimulated protected execution bind this package. Hosted proof review and manual promotion are separate.

The direct degree-3,816 dependency supplies the concrete scheme, paired masks, pruned QAP and native search. The earlier degree-4,332 dependency supplies the consecutive-integer interpolation method. Exact proof windows identify both uses and the new cost calculations.

## Hosted workflow retry

The earlier upload 074e925c-5280-4662-972c-eb81fef2177d ended at the credentialed initial review workflow step without a proof judgment or official score. The mathematical proof and exact parameters of this retry match that upload byte for byte. The credential-free verifier runs the same protected check on the bound payload. The declared dependencies are the mathematical inputs used above.
