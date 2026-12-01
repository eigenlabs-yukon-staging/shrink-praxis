# One source array per group with compressed small-field moment shifts

Fix the protected field, the protected Boolean quadratic system \(S\), and the admissible parameters checked by the arithmetic model. Set \(N'=N+7079\) and \(L_0'=N'+1=N+7080\). The internal variables are the exterior variables, 7075 completion bits, and four Boolean tags. Index zero is the homogeneous unit. All proofs below use the protected generic bilinear group and random-oracle experiments. Brackets indicate group elements by exponent in a fixed generator.

## Amendment D

Set \(M_s=2^{20}\) and \(D=N+7081+\nu n_{\mathsf c}+2M_s=N+7081+\nu n_{\mathsf c}+2097152\). Choose the \(N'+1\) distinct Booleanity points \(d_0,\ldots,d_{N'}\) and a distinct key point \(\rho\). Choose \(n_{\mathsf c}\) disjoint cosets of order \(\nu\) for the exterior constraints and one further coset \(\mathcal K_s\) of order \(2M_s\) for the ordered bilinear test below. All these points are disjoint. The scored placement uses the order-\(2^{23}\) subgroup. It exists because \(2^{28}\mid q-1\), and \(D=5961142<2^{23}\). The extra coset is a union of order-\(\nu\) cosets since \(\nu\mid2M_s\). Thus the remaining subgroup slots can hold all the small cosets and singleton points. The following identities also hold for any admissible placement with these disjointness conditions.

Let \(Z_0,Z_e,Z_s\) be the monic vanishing polynomials of the singletons, the small cosets and \(\mathcal K_s\), respectively. Write \(Z_*=Z_0 Z_e Z_s\). We have \(Z_e\in\mathbb F_q[X^\nu]\) and \(Z_s=X^{2M_s}-c_s\in\mathbb F_q[X^\nu]\), where \(c_s\) is the common power on the symmetry coset. Let \(L_\rho\) be the Lagrange polynomial of the key point for the entire domain. It is nonzero off the domain because all its numerator roots are distinct domain points other than \(\rho\).

At \(d_0\) put \(A=0,B=e_0\), and at \(d_i\) for \(i>0\) put \(A=c_i(e_i-e_0),B=e_i\). Use \(c_i=1\) except at the two auxiliary tags \(b_3,b_4\), where \(c_i=Z_*'(d_i)\ne0\). At \(\rho\) use \(A=e_{b_1},B=e_{b_2}\). The left vectors at \(d_i,i>0\), span the coordinate-sum-zero hyperplane, and the left key vector has sum one. The right Booleanity vectors span the whole space. Hence the polynomial coordinate lists \(A_i\) and \(B_i\) are separately linearly independent.

An exterior constraint has \(F_t\) products \(a_{t,f}(v)b_{t,f}(v)\) and right-hand side \(v_0c_t(v)\), with the arbitrary linear coefficient vectors of the protected system, extended by zero on every completion bit and tag. Place one product at each of \(F_t\) distinct points \(p\) of its small coset by assigning \(A(p)=\nu Z_0(p)Z_s(p)a_{t,f}\), \(B(p)=b_{t,f}\). At one more point assign \(A(p)=-\nu Z_0(p)Z_s(p)e_0,B(p)=c_t\). This fits because \(F_t+1\le\nu\). At unused points set both vectors zero. The average of \(P_W/(Z_0 Z_s)\) on this coset, for \(P_W=A^\top W B\), is exactly the exterior constraint test on the ordered matrix \(W\).

Partition the extra coset into pairs \(p,-p\), using one fixed representative \(p\) per pair. Its squares \(x=p^2\) form a coset of order \(M_s\). Give indices \(i=0,\ldots,N'\) to the coordinates and put \(U(x)_i=x^i\), \(V(x)_i=i x^{i-1}\) with \(V(x)_0=0\). At \(p\) set
\[
 A(p)=Z_0(p)Z_e(p)U(x),\qquad B(p)=V(x).
\]
At \(-p\) set
\[
 A(-p)=-Z_0(-p)Z_e(-p)V(x),\qquad B(-p)=U(x).
\]
These assignments use every internal coordinate in the structured test. A single shared perturbation gives the two auxiliary left directions in C7. It vanishes at all QAP points and its contribution is removed by the single additional quotient family. The moment-shift completion in Bsearch is used to compute an honest witness's canceled search masks. The Booleanity and exterior tests do not require that particular completion, so every passing Boolean input still projects to a witness of the exterior system.

Interpolate lists of degree below \(D\) from the given vectors. For any matrix \(W\) put \(P_W=A^\top W B\). It vanishes automatically at \(d_0\). At the other singleton points it gives the Booleanity differences \(c_i(W_{ii}-W_{0i})\) and key corner \(W_{b_1,b_2}\). For any stipulated \(\chi\), if these values are correct, \(G=(P_W-\chi L_\rho)/Z_0\) is polynomial. Its unique decomposition is
\[
 G=Z_eZ_sQ_W+Z_sH_e+Z_eH_s,\quad
 \deg Q_W\le D-2,\quad \deg H_e<\nu n_{\mathsf c},\quad \deg H_s<2M_s .
\]
Indeed, first divide by \(Z_eZ_s\). For the remainder \(R\), obtain \(H_e=(Z_s^{-1}R)\bmod Z_e\) and \(H_s=(Z_e^{-1}R)\bmod Z_s\), since the divisors are coprime. Then \(R=Z_sH_e+Z_eH_s\) because both sides have degree below the product and match the two residues. The quotient degree follows from \(\deg P_W\le2D-2\). The external tests hold precisely when \(H_e\) has no multiples of \(\nu\), by averaging as in the geometric sum and evaluating the residue-zero polynomial of degree below \(n_{\mathsf c}\) on the \(n_{\mathsf c}\) distinct powers. The extra tests ask that \(H_s(p)+H_s(-p)=0\) for every pair. A polynomial of degree below \(2M_s\) whose even part vanishes on all \(2M_s\) points has zero even part, by the root bound. Thus these tests are precisely that \(H_s\) has only odd powers.

The extra test at a square \(x\) is \(U(x)^\top W V(x)-V(x)^\top W U(x)=0\). It automatically holds for every symmetric matrix and in particular for every honest moment \(vv^\top\). For a nonzero rank-one passing matrix \(W=uv^\top\), the tested function is the polynomial \(f_u f_v'-f_u'f_v\) with \(f_w(X)=\sum_i w_i X^i\). Its degree is at most \(2N'-1<M_s\), so the \(M_s\) distinct square evaluations force the polynomial to be zero. Divide \(f_u,f_v\) by their greatest common divisor to obtain coprime nonzero \(a,b\). Their equation is \(ab'-a'b=0\). Coprimality gives \(a\mid a'\) and \(b\mid b'\), hence both derivatives vanish. Their degrees are below the prime characteristic, so both are constants. Thus \(u\) is a nonzero scalar multiple of \(v\), and \(W\) is symmetric. Its Booleanity equations then force \(v_0\ne0\): otherwise a nonzero scalar multiple of \(v_i^2\) would vanish for every coordinate, a contradiction. After normalizing \(w=v/v_0\), every coordinate is Boolean and all exterior tests say it is a witness. This proves the needed rank-one classification for the whole ordered test, with no restriction on the seed form.

These tests do not add an exterior condition. The first group of singleton equations and the small-coset equations for honest moments are the ordinary witness tests and the key-tag product. The extra equations hold on all honest moments, so every exterior witness has all 16 tag choices with the prescribed binary completion, and every passing Boolean completion projects to such a witness.

## Amendment P1

Require \(\Delta\le D,\ \nu\mid\Delta,\ J'=1,\ n\le D\), and
\[
 J=2J_Q+J_e+J_s,\quad
 J_Q=\lceil D/\Delta\rceil,\quad
 J_e=\lceil\nu n_{\mathsf c}/\Delta\rceil,\quad
 J_s=\lceil2097152/\Delta\rceil .
\]
The two quotient families are the ordinary quotient and the shared auxiliary correction. Their coefficients have degree below \(D\), so all shifts are at most \(D-1\). The exterior remainder has no multiples of \(\nu\), and the symmetry remainder has only odd powers. Since \(\nu\) is even and divides \(\Delta\), chunk offsets preserve both properties. The degree, view, correctness and arithmetic consequences of the new guards are in C7, n1, and Targets. The other admissibility tests remain in force.

## Amendment C5

Require \(d_R=k=1\), the fixed \(N,\nu,n_{\mathsf c}\) of the parameter file, integral \(0\le{\rm unused\_cols}\le35000000000\), and \(m={\rm matrix\_coeffs}\ge34000000000\). The coefficient ring is \(\mathbb Z[Y]/(Y+1)=\mathbb Z\) in its unit basis, with scalar reduction. The live packing and exact uniform seed programming are in ell and msis_cols. The zero coordinates are included in the protected scalar allowance but do not require converting or reading inactive seed entries. All seed responses are independent uniform scalars at new indices.

For encryption at \(\tau\) form all \(D\) Lagrange weights by prefix and suffix products of the point factors and the stored reciprocal derivatives, at at most \(4D\) products. Their prefixes give \(Z_0,Z_e,Z_s,Z_*\) with a declared domain order that puts each block together, or with four more product trains. At external points the system data stores the normalized \(A(p),B(p)\) from D. Accumulate all their coefficient contributions with one multiplication per nonzero point coefficient, the \(S_{\rm nz}\) task priced by the protected \(2^{30}\) reference allowance. This is the same scheduled multiplication for an arbitrary allowed pair of linear forms as for a sparse form. The fixed normalizations are done in the system encoding before instance encryption. Singletons and the extra homogeneous right-hand-side coordinates incur \(O(D+N)\) further work. For every allowed external system, the coefficient contribution takes \(O(|S|)\), separate from the fixed-mode guarded cost for the reference input.

On the symmetry coset let \(x_j=c\omega^j\) be the ordered square values, \(\omega\) of order \(M_s\). One arm contributes the coefficient sums \(\sum_j u_j x_j^i\) and the other contributes derivative sums \(i\sum_j w_j x_j^{i-1}\). Here \(u_j,w_j\) are the appropriate Lagrange weights times the stored \(Z_0Z_e\) for the left and just the Lagrange weights for the right, with the signs of D. Compute each sequence by a length-\(M_s\) transform of the appropriate weight list, followed by multiplication by stored \(c^i\) or \(i c^{i-1}\). There are four transforms and at most \(10M_s\) other products for these contributions. This directly generates all coordinate sums without traversing the dense coefficient vectors.

The remaining exponent work samples the shared auxiliary amplitude as in C7, evaluates the two point perturbations and the additive seed offset per right entry, and forms the correction and power lists. The public shift weights and integer completion offsets are part of the encoded system. For each shift scalar, precompute its first three multiples and its powers-of-two multiples by additions. As each exterior weight is between −3 and 3 and each completion or homogeneous weight is an explicitly bounded integer, the claimed shift arithmetic uses only signed sums and copies, with no field multiplication. Individually powering each needed \(\tau\) exponent, and forming the inverse scales by binary powering, takes at most \(508(2J+2\Delta+D/\nu+20)\) products. The target scalar powers use at most 1016 target multiplications, at most 276 products each by search_spread, together with at most two fixed representation conversions. Charging \(20D+20(N+7080+J+\Delta)+4T(M_s)+10M_s\) for all other linear arithmetic, this is below \(8\cdot10^9<3m\) in the guarded mode: \(D<2^{23}\), \(\Delta\le D=5961142\), \(J<20000\) by P1 and \(\Delta\ge\nu\), and \(T(M_s)=10485760\). Thus the cost is within the priced coefficient traversal plus \(3m\). Form every actual group element by one scalar multiplication of the corresponding generator, with one target element, the fixed seed, and the masked message. Its exact count and the full decoder bound are in n1, n2 and the operation amendments.

## Amendment ell

Set \(\ell=N+7080+{\rm unused\_cols}\). Interpret the live coefficient input as one vector in \(\mathbb F_q^{N+7080}\) with each position copied exactly once, including its homogeneous coordinate. Remaining \(\ell-(N+7080)\) positions are zero. At the selected seed, \(H_{\mathsf{seed}}\) gives independent uniform scalars at the original column-index interface. The live block is called \(a\). The packing commutes with modular reduction and preserves the Euclidean and maximum coefficient norms and nonzeroness by coordinate equality. The enlarged coefficient dimension is included in C5. The actual programmed challenge dimension is specified in msis_cols.

## Amendment msis_cols

The challenge width is \(N+7080\). It programs exactly the live block of \(H_{\mathsf{seed}}\) at the selected seed. The remaining answers at that seed and all other seeds are independent lazy draws. Thus uniform challenge entries create the same oracle and seed law as encryption, including at repeated accesses. The reduction in Targets uses the same challenge for any norm and kernel test, with rank one because \(k=d_R=1\).

## Amendment msis_bound

Set the Euclidean search radius to \(2\). Write \(K=\mathbb F_q[T]/(T^2-5)\) and \(L=K[J]/(J^2-T)\), with both extensions justified in C6. The ordinary comparison matrices have scalar entries in \(\mathbb F_q\). For the field-stack interface extend their row spans to \(K\) and use the \(K\)-linear form \(Z(v)=J(v_0+T\langle a,v\rangle)\) on \(K^{N+7080}\). For this interface a kernel vector is a nonzero row-space vector over \(K\) with \(Z(v)=0\). If a nonzero integer vector \(x\) reduces to a nonzero \(K\)-scalar multiple of such a kernel vector, then \(x\bmod q\) is base-field valued and \(Z(x\bmod q)=0\). Its two base-field coefficients in \(1,T\), before multiplication by \(J\), give separately \(x_0=0\) and \(A x=0\bmod q\). Thus every short multiple gives the nonzero challenge solution with the same Euclidean and infinity norms. This is a statement about every kernel vector and every valid short multiple in the revised domain.

For lifting an individual \(K\)-line, divide by one nonzero coordinate; the line has a nonzero \(\mathbb F_q\)-vector exactly when all normalized coordinates lie in the base field. Indeed a base-field representative would have these same coordinate ratios. In that case this normalized vector determines all base-field representatives, up to scalar in \(\mathbb F_q^*\), and one applies the radius-two procedure below. Otherwise the line has no integer short multiple. The ordinary row-space dimensions of matrices with base-field entries are unchanged by extension, because the nonzero minors are unchanged. The guessing fiber is still the original one over \(\mathbb F_q\); extension does not change the probability of any event.

For polynomial-time Euclidean lifting at radius two, choose any nonzero residue coordinate \(j\) of the kernel vector. A possible solution has at that coordinate an integer in \(\{-2,-1,1,2\}\), since the solution is a nonzero modular scalar multiple and \(2<q/2\). For each of these four possibilities solve the scalar using the inverse coordinate, center every other residue in \((-q/2,q/2)\), and check the positive squared norm is at most four. This enumerates all valid possibilities, costs \(O(N)\) field operations plus a single inversion and bit arithmetic polynomial in \(\log q\), and returns the stated solution or failure.

The replacement for the full heavy-stack statement uses the same Euclidean short-multiple definition in all three parts. As in the reference terminology, a stack is heavy exactly when its maximum fiber mass exceeds the named threshold \(\theta\). Here \(\theta=31/(128g)\). A short multiple in the amended model is an integer vector \(x\) whose reduction is a nonzero relative scalar multiple of the kernel vector, with \(0<\|x\|_2\le2\).

**Rank and existence for every heavy stack.** The raw-heavy characterization in Bsearch is unconditional for every seed: the only nonzero ordinary stack row space with mass above \(\theta\) is the line generated by the coordinate unit vector \(e_{b_3}\) of the thinner auxiliary tag. For a stack with arbitrary \(K\) entries, expand each row into the two ordinary rows along \(1,T\). Since \(r\) is base field valued, each fiber is exactly the corresponding fiber of the expanded ordinary stack. If this stack is heavy and nonzero, the expanded ordinary row space is therefore \(\mathbb F_q e_{b_3}\), and the nonzero relative row space is its relative extension \(K e_{b_3}\). Its rank is one and, if \(v\ne0\) is any kernel vector on that line, write \(v=c e_{b_3}\) with \(c\ne0\). The integer vector \(x=e_{b_3}\) reduces to \(c^{-1}v\), so is itself a Euclidean short multiple of norm one. Linearity gives \(Z(e_{b_3})=0\); equivalently the live coefficient \(a_{b_3}\) is zero. Thus this vector solves the very same radius-two challenge. The zero stack has rank zero and contains no nonzero kernel vector. This proves both the rank and short-existence parts of B.8 over the entire ordinary and relative domains, including nonpassing stacks and every seed outcome.

**Conversion for every short multiple.** For any ordinary or relative kernel vector and any Euclidean short multiple, the independent coefficients of \(Z\) give \(x_0=0\) and \(A x=0\bmod q\). The identity embedding preserves its exact squared Euclidean norm. It therefore solves the costed SIS instance. This completes the third part of B.8 without a rank, guessing, or passing restriction. In particular all three statements use radius two with one consistent norm, including their implication for the reduction. The four-coordinate-residue trial above gives the complete amended lifting step for the same norm. No reference inverse bound or hypothetical infinity-radius conversion is used to make a radius-two output. I1–I6 can retain the original one-vector reference statement, whose mathematical sampler and norm have no change; their hypothesis checks are independent of this direct proof for the actual mask law.

## Amendment msis_norm

Set \({\rm msis\_norm}=2\), Euclidean. The bound-two radius, exact identity packing, universal rank and lift existence, conversion for every Euclidean short and complete enumeration in msis_bound all concern the same norm and radius. Specifically for every raw-heavy nonzero relative kernel vector a valid \(x=e_{b_3}\) exists, and for every qualifying \(x\) the sum \(\sum_i x_i^2\) is unchanged by packing. The lower cutoff \(\theta_c=581/(10000g^2)\) used by the actual comparison monitor includes further passing marks. C7 proves that each such good mark has a Boolean row-space generator with homogeneous coordinate one, and hence has no kernel. Its target reduction proof uses no lifting premise for these extra marks.

## Amendment C6

Require \(n=2\) and \(n\mid(q^2-1)\). There are two relative field slots over \(K\) in \(L\). The scalar of the bilinear group and each physical ciphertext cell is still \(\mathbb F_q\). Since \(q\equiv2\pmod5\), quadratic reciprocity gives that 5 is a nonsquare in \(\mathbb F_q\). Since \(q\equiv1\pmod4\), \(-5\) is also a nonsquare. The norm of \(T\) from \(K\) is \(-5\), so \(T\) is a nonsquare in \(K\) and the second quadratic extension is a field. Its relative Frobenius \(\sigma(x)=x^{q^2}\) fixes \(K\), sends \(J\) to \(-J\), and has square the identity. The two coordinates in the basis \((1,J)\) of the form \(Z(v)\) are zero and \(v_0+T\langle a,v\rangle\). Its random scalar input still comes from the exact programmed seed row. The mask exponent uses the base-field coefficient \(\langle a,v\rangle\), while the kernel and tied classification use the relative row space. These are the actual components used below.

For an assignment \(w\) take the relative honest U and V weights to be \(Z(w)^2\) and \(Z(w)\sigma(Z(w))=-Z(w)^2\). These lie in \(K\) and are nonzero because \(w_0=1\). Divide both by \(Z(w)^2\) when moving between the honest relative representation and the normalized ordinary stack in the implementation. This produces the honest normalized stack \((ww^\top,0,-ww^\top)\). The actual key weight is the scalar one, as verified in C7 and n1. The single field tower here is for the relative formal stack and kernel equations. The separately described BN254 target-field arithmetic in search_spread works over its native base prime \(p\).

## Amendment C7

Require \(K_1=K_2=1,\ n=2,\ \lambda=100,\ g=178720\cdot2^{80},\ \theta=31/(128g)\). The actual comparison cutoff is \(\theta_c=581/(10000g^2)\). There is one ordinary bilinear cell, with emitted key weight one. The actual view below replaces the old symmetric stack by an ordered bilinear matrix and a coefficient row space from the centered search mask. The actual correctness weight and post-search normalization are given here and in Targets. The independent proof of the view covers all identities, not only those of high probability.

The C7 guard also checks the field certificate in search_spread. It fixes the BN254 base-prime residue modulo 35, the square root of \(-35\), the two embedding-order modular powers, and the packed integer polynomial identities, including the twelve zero residues of native_digit. These are checked arithmetic predicates. Their algebraic implications for the actual target field and the native loop are proved in search_spread.

### Source arrays and target

Draw \(\pi,\delta,s,\zeta_0,\zeta_1,\zeta_2\) independently uniformly nonzero, \(\alpha\) uniformly in the field, and \(\tau\) uniformly off the \(D\) QAP points. Given \(\tau\), let
\[
 \widehat A=A+\eta Z_*(e_{b_3}+2e_{b_4}).
\]
Choose \(\eta\) uniformly subject to both selected values \(\widehat A_{b_3}(\tau),\widehat A_{b_4}(\tau)\) being nonzero and neither equal nor opposite. The two values and their sum and difference are affine in \(\eta\) with nonzero slopes \(Z_*,2Z_*,3Z_*,-Z_*\) respectively, and hence exclude at most four scalars in total. The full private support is thereby specified for every admissible placement. The perturbation is independent of the search conditional on \(\tau\), and \(\widehat A\) agrees with \(A\) at every QAP point.

Independently draw the shifted centered search vector defined in Bsearch. Use independent uniform seed offsets \(a\) as in ell. Condition on the seed for formal expression analyses. Send \(L_i=\pi\widehat A_i(\tau)\) in G1 and \(R_i=\delta(B_i(\tau)+s(r_i+a_i))\) and \(S=\delta s\) in G2. Send the following additional G1 powers:
- \(\zeta_0\tau^a\) for multiples \(0\le a<D\) of \(\nu\);
- \(\zeta_1\tau^a\) for nonmultiples \(0\le a<\Delta\) of \(\nu\);
- \(\zeta_2\tau^a\) for odd \(0\le a<\Delta\).

Use two quotient families with respective scales \(\pi\delta Z_*(\tau)\) and \(\pi\delta Z_*(\tau)\eta\). For each such scale \(U\), send the G2 sparse correction \(U/\zeta_0\) and the \(J_Q\) regular corrections \(U\tau^{j\Delta}/\zeta_1\). Send in addition the \(J_e\) exterior corrections \(\pi\delta Z_0Z_s(\tau)\tau^{j\Delta}/\zeta_1\), meaning \(Z_0(\tau)Z_s(\tau)\) in that product, and the \(J_s\) symmetry corrections \(\pi\delta Z_0(\tau)Z_e(\tau)\tau^{j\Delta}/\zeta_2\). All polynomials here are evaluated at \(\tau\). Any final even-count padding is one group-element copy as in n2.

The key is \(\kappa=\pi\delta L_\rho(\tau)\ne0\). Publish one target element \([\alpha\kappa]_T\), the seed, and \(m_b\mathbin{\oplus}H_{\mathsf{key}}([\kappa]_T)\). For an honest Boolean corner \(v\), let \(d_v=v_{b_1}v_{b_2}\). Pair its ordinary source sums and subtract the correction to
\[
 Z_*Q_v+Z_0(Z_sH_{e,v}+Z_eH_{s,v})
       +Z_*\eta(v_{b_3}+2v_{b_4})B_v .
\]
The subtraction is at scale \(\pi\delta\) in the target group. The ordinary correction follows from the decomposition in D. The last sum is the point perturbation of the left factor, and uses its own quotient family with coefficient polynomial \((v_{b_3}+2v_{b_4})B_v(X)\) of degree below \(D\). The exponent remaining after subtraction is
\[
 d_v\kappa+\pi\delta\widehat A_v(\tau)
       s(r(v)+a(v)).
\]
This proves the honest pairing identity with the actual constant key weight one. The form used for seed and comparison classification is independent of this emitted weight.

### Degrees and the search-fiber view

For a fixed seed, a guess-free target expression is a linear combination of bilinear source products, the target generator and the \(\alpha\kappa\) item. Source operations preserve linearity, target operations preserve this representation, and the inverse output of the name oracle negates the expression. For operand guesses include separate variables for all three groups. In particular a fresh authorized name result adds at most the inverse formal expression and no new algebraic operation besides a negation. All coefficients are fixed by the symbolic execution.

Clear \(\zeta_0\zeta_1\zeta_2\) to get polynomial degree at most \(d_f=3D+12\). The left list has degree at most \(D+2\), since the perturbation adds degree \(D+1\) before \(\pi\). The right noncorrection list has degree at most \(D+3\) even allowing search coordinates as variables. Each right correction numerator has degree at most \(2D+2\): at most \(2D-1\) from its polynomial and shift, and at most three from common scales and one auxiliary amplitude. The target item has degree \(D+2\). Clearing at most three factors and allowing guessed variables leaves the stated bound, also for differences and comparisons to \(\chi\kappa\).

For a nonzero polynomial under the actual coin law, the chance of zero is at most its total degree divided by \(q-D\), also at fixed searches and fixed seed. To prove the required version of the root bound, order \(\tau,\eta\) first, followed by the independent scalar variables and any independent guesses. At each step the new scalar is uniform on a set of size at least \(q-D\) conditional on earlier variables. Expand in the last variable and let \(j\) be its degree. The leading coefficient is a nonzero polynomial in earlier variables of degree at most \(d-j\), and its chance of failure is bounded by induction. If it is nonzero at the earlier values, at most \(j\) values of the last variable yield zero. Adding the two probabilities proves the claimed bound for degree \(d\). Thus the conditionally sampled amplitude does not weaken the protected \(\varepsilon_f\) bound. It is less than one, so any identity throughout the private supports holds formally, including at the excluded domain points or at zero amplitude when polynomials are compared.

For any guess-free formal expression \(F\), write \(f_i\) for the aggregate G1 coefficient polynomial paired with \(R_i\). It is a linear combination of G1 exponents independent of \(s,\delta,\alpha\) and the search vector. All dependence of \(F-\chi\kappa\) on that vector is exactly \(\delta s\sum_i f_i r_i\). For each distinct monomial appearing in \(f=(f_i)\), take the vector of its coefficients. Let \(V\) be their span in \(\mathbb F_q^{N+7080}\). This is the ordinary recorded row space and the mark stack kernel space. Once one fixed-search identity holds, every replacement of the search vector in the same affine fiber for these coefficient rows preserves it. Conversely any other fixed-search identity at the same target multiple must lie in that fiber by the displayed dependence. The step-generator and seed offsets are fixed in this comparison. In particular \(V=0\) if and only if the identity holds formally across all search values. This proves both directions of the amended locus statement.

Let \(W\) be the coefficient matrix of \(L_i,R_j\) pairings. In the \(\pi\) coefficient of \(f_j\), set the auxiliary amplitude to zero. The result is \(A^\top W_{*,j}\), while the generator and the three scaled power lists have no \(\pi\). The spanning vectors of D then show that the row space of \(W\) lies in \(V\). In the neutral three-\(\zeta\) sector of \(\pi\delta\), set \(s=\eta=0\). The polynomial relation at these coefficients is
\[
 P_W+Z_* Q+Z_0(Z_sH_e+Z_eH_s)=\chi L_\rho .
\]
Every \(H_e\) monomial is a nonmultiple of \(\nu\) and every \(H_s\) monomial is odd, by the power lists and offsets. Divide each by its own monic divisor \(Z_e,Z_s\) and transfer the quotient part to \(Q\). These divisors are in \(X^\nu\) and the reductions preserve the two stated support exclusions. D now proves the corresponding ordered tests, including the symmetry-coset test, and corner \(W_{b_1,b_2}=\chi\). The independent \(\alpha\) coefficient cannot contribute to these terms or to the key. If \(V=0\), the spanning argument gives \(W=0\), and evaluating at \(\rho\) gives \(\chi=0\). Thus the key has no guess-free formal expression. These assertions give the QAP and coincidence components of the amended view jointly with the exact affine fiber.

For source relations, G1 is search-independent. In G2 the \(\delta\) coefficient at \(s=0\) is a fixed scalar combination of the \(B_i(\tau)\); the correction scales carry \(\pi\) and inverse \(\zeta\) so cannot contribute to it. The linear independence of the \(B_i\) from the points \(d_i\) makes all \(R_i\) coefficients zero in any source identity at fixed searches. All remaining source terms are search-independent. This proves the source-coincidence assertion for every fixed search. The target inputs (generator and \(\alpha\kappa\)) are also search-independent.

For the fixed-search view use the relative ordered stack \((W,0,-W)\) over \(K\), with zero alpha stack. The polynomial identity from the mask still uses the base-field coefficient row, while the three field ties act on \(Z\). Since \(\sigma(Z)=-Z\) on the coordinate column of relative forms, \(\sigma^2(Z)=Z\), and \(W_U=W\), \(W_V=-W\), the exact relative ties are
\[
 W_U\sigma(Z)=W_VZ,\qquad
 W_U\sigma^2(Z)=\sigma^2(W_U)Z,\qquad
 W_V\sigma^2(Z)=\sigma^2(W_U)\sigma(Z).
\]
They hold on every fixed-search identity regardless of rank or mass. The amended B.4 view comprises both the ordinary coefficient space and the ordered cell matrix. The coefficient space specifies the affine search fiber. The ordered cell matrix specifies the passing tests and field ties. Its row space is contained in the coefficient space, with equality for the good marks proved below. The component matrices pass the same ordered tests with their signs by linearity, and preserve the same checked key corner in U0. The relative form uses the true single field action \(\sigma\) on \(L/K\); these equations do not require separate projected ties with unrelated signs. The simultaneous affine fiber and collision conclusions already proved are unchanged by this field-stack encoding.

### Guessing probability and the amended classification

At the raw-heavy threshold \(\theta=31/(128g)\), Bsearch and msis_bound prove the unconditional classification and Euclidean statements for every stack. For the actual comparisons, use the lower cutoff \(\theta_c=581/(10000g^2)\). The strengthened deterministic Fourier argument bounds every rank at least two by that cutoff, including arbitrary nonpassing stacks. Rank zero cannot give a nonformal fixed-search identity by the source argument above. A guess-free, formally different comparison that becomes an identity after fixing the search gives a good comparison mark when its coefficient-space maximum fiber mass exceeds \(\theta_c\). Its rank is one. This includes the intermediate probability interval \((\theta_c,\theta]\) with the same passing classification below. The good-kernel-free deduction and charged comparison bounds are proved in C7, Ncmp and Targets for precisely this broader monitor.

For such a rank-one fixed-search identity write \(f_i=h\,v_i\) with \(v\ne0\) and \(h\) a polynomial, since every coefficient row is proportional to \(v\). Consider the \(\delta\) sector with \(\pi\)-degree zero and \(s=0\). Its terms paired with \(R_i\) come from the G1 generator or one of the three power scales. All corrections and the key terms contain \(\pi\), and the step-generator terms vanish at this specialization. Separately for each generator or power-scale degree, the equation is \(h_0(\tau)B(\tau)^\top v=0\). No other factors occur because there are no other G2 bases without \(\pi,s\) and with \(\delta\). The second factor is a nonzero polynomial by the independent \(B_i\) of D. Therefore every \(h_0\) is zero. Thus the aggregate \(f\) has only its \(\pi\) part from the \(L_i\). In particular \(W\ne0\), because otherwise this whole part would also vanish. Its row space is contained in the rank-one space \(V\), so \(W\) has rank one and has row space \(V\). The Wronskian part of D makes it symmetric and the remaining tests give a normalized Boolean witness spanning \(V\). This exhausts the good cases. In particular \(w_0=1\) implies \(Z(cw)\ne0\) for every nonzero relative scalar \(c\).

For the full tied classification, consider any stack of \(K\)-matrices satisfying the three relative ties and the ordered Booleanity and Wronskian tests, whose row space \(\mathcal V\) over \(K\) has dimension at most three and no nonzero relative kernel vector. The restriction of \(Z\) is injective there, with image in the one-dimensional \(K\)-line \(JK\). Thus \(\dim_K\mathcal V\le1\), a consequence of the kernel condition for this form. Every dimension-two or dimension-three space has a kernel given by the usual linear dependence in that image, whether or not it has a base-field kernel. For example, for two independent vectors \(u,v\) their combination \((Z(v)/J)u-(Z(u)/J)v\) is a kernel vector when at least one image is nonzero. If both vanish, either vector is itself a kernel vector. In particular the original rank-two counterexample is classified on the kernel side in the actual relative row-space convention. The same dichotomy holds for ordinary base-field matrices extended to \(K\).

In dimension one each nonzero component matrix has rank one and is symmetric by the Wronskian test. The Wronskian argument in D applies over \(K\) because the \(\mathbb F_q\) test points remain distinct roots, their number still exceeds the degree, and the characteristic is still \(q\). Thus the component matrices are scalar multiples of \(vv^\top\) for a row-space generator \(v\). Any nonzero component forces \(v_i^2=v_0v_i\) for all \(i\), so \(w=v/v_0\) is defined and has all coordinates in \(\{0,1\}\subset\mathbb F_q\), with \(w_0=1\). Write \(W_U=\xi ww^\top\), \(W_V=\xi'ww^\top\) with \(\xi\in L,\xi'\in K\). The first tie implies \(\xi'=-\xi\), since \(ww^\top Z=wZ(w)\ne0\) and \(\sigma(Z)=-Z\). In particular \(\xi\in K\) and U1 is zero. Dividing by the nonzero honest relative U weight gives the unique coefficient of the honest stack. In the normalized representation the coefficient is \(\xi\) itself. For the physical base-field matrices this coefficient belongs to \(\mathbb F_q\), because it is the homogeneous diagonal entry of \(W_U\), using \(w_0=1\). The auxiliary relative theorem allows arbitrary \(K\)-matrices and their coefficients in \(K\). Dimension zero gives the empty decomposition. If the exterior tests also pass, any nonzero cell forces them on the same assignment, so the only possible nonzero coefficient is on a witness. This proves the entire relative kernel-free classification for the required range of dimensions, without a usability restriction on passing rank. Usable here means passing and tied. Good marks separately have rank one by the sampler and have no relative kernel because the form is nonzero on the Boolean generator. The relative Moore assertion holds for \(d\le2\): a nonzero linearized polynomial even after shifting the Frobenius powers has degree at most \((q^2)^{d-1}\) in the shifted inputs and cannot vanish at all \((q^2)^d\) linear combinations of \(d\) independent entries over \(K\).

### Algorithmic scope

The fixed selected mode is dispatched on the protected field, external shape and security parameter, using the predicate of C5 and C7. On other domains and shapes the original selector and construction are used. The fixed-domain finite counts in the operation amendments and search_spread bound every operation in this branch. The usual asymptotic bounds for the selector follow by taking the maximum of the protected branch's constants and the finite ratios of the displayed operation bounds to the stated asymptotic scales at this guarded shape. The proof's actual extraction and correctness equations are proved for every admitted parameter tuple, independently of the dispatch. The extraction, reduction and ledger obligations using this view are proved in Ncmp and Targets below.


## Amendment n1

Use
\[
 n_1=N+7080+\lceil D/\nu\rceil+\Delta-\Delta/\nu+\Delta/2 .
\]
The ordinary first-source list has \(N+7080\) entries. The multiples of \(\nu\) below \(D\) number \(\lceil D/\nu\rceil\). The nonmultiples below \(\Delta\) number \(\Delta-\Delta/\nu\), and the odd powers below even \(\Delta\) number \(\Delta/2\). These are precisely the three additional power lists of C7. Each transmitted element is a single fixed-base multiplication with the exponent computed in C5.

### Combining a Boolean corner

For a fixed exterior witness \(w\) and a tag assignment, complete the 7075 bits as in Bsearch, form \(v=(1,w,\operatorname{comp}(w),\mathbf b)\), and sum the corresponding ordinary elements in each source. Compute \(Q_v,H_{e,v},H_{s,v}\) from D and \(B_v\). The two quotient polynomials are \(Q_v\) and \((v_{b_3}+2v_{b_4})B_v\). For each form an MSM for its coefficients at multiples of \(\nu\) on the sparse power list and pair with its own sparse correction. For each regular chunk of its other coefficients use the nonmultiple power list and its regular correction. Use the same nonmultiple power list for \(H_{e,v}\) with its own exterior scale, and the odd list for \(H_{s,v}\) with its symmetry scale. Omit coefficients outside the stated support. At chunk offset \(j\Delta\) the power index \(a\) contributes exactly \(\tau^{j\Delta+a}\); the \(\zeta\) factors cancel in each paired term. Their sum in the target group is the correction in C7, including the shared perturbation product. Pair the two ordinary sums and subtract that correction to obtain \(E(v)\) as in the honest pairing equation.

### Choosing three nonzero search bases

The first-source elements for tags \(b_3,b_4\) have nonzero and unequal-up-to-sign exponents from the exact conditional law of \(\eta\). If their exponents are \(c,d\), the four sums \(0,c,d,c+d\) are distinct, since a coincidence would require one to vanish, equality or opposition. This holds for every valid coin tuple.

Compute the common first-source sum of the exterior witness and its binary completion with all tags zero once. Each tagged first-source value is obtained by adding at most four tag entries to this baseline, without repeating the exterior sum. For each of the key-zero corners \(00,10,01\), at most one of the four auxiliary choices gives \(L(v)=0\), by the four distinct shifts. Across the three corners at most three of the auxiliary choices are excluded. Select the first auxiliary choice common to all three nonzero corners and retain it also for the eventual target corner. This selection uses only first-source group values, independently of the search vector.

There are three observations, one per key-zero corner, where \(d_v=0\). Use one step pairing \(P(v)=e([L(v)]_1,[S]_2)\) at each corner. As \(L(v),\delta,s\) are nonzero, each \(P(v)\) has prime order \(q\). In additive target notation remove the known power \(a(v)P(v)\) from \(E(v)\), and at corner \(00\) also subtract the public center power \(c_{00}P(v_{00})\). The search in search_spread reads back the unique centered anchor and hence \(u(v_{00})\). At corner \(10\), subtract the now-known \(u(v_{00})P(v_{10})\) together with the public center \(\lfloor(W+3)/2\rfloor\) of the first tag draw. Do the same at corner \(01\) with its own base and the public center of the other tag draw. Each search now recovers a centered single-coordinate increment. The total raw mask at \(11\) is \(u(v_{00})+u_{b_1}+u_{b_2}\). Add the known seed offset at the target corner, scale \([S]_2\) by this final scalar, pair it with the target-corner first-source sum, and subtract from its corrected \(E(v)\). The cell equation gives \([\kappa]_T\) even when the final first-source sum is zero. The key oracle then gives the message mask.

### Scalar polynomial preparation

On the scored domain let \(M=2^{23}\), \(L=2M\), and choose a scalar \(\gamma\) of order \(2L\). The domain points belong to \(\mathcal H_M\), and the shifted coset \(\gamma\mathcal H_L\) is disjoint from them. Precompute the reciprocals and FFT tables determined by those points. Such roots and cosets exist since \(2^{28}\mid q-1\).

At ordinary points, the public vectors of D are given after fixed system normalization; take each Boolean witness dot product by adding exactly its selected entries. This handles arbitrary exterior linear factors, including the right-hand side. On the symmetry coset, evaluate \(f_v=\sum_i v_i X^i\) and its formal derivative at all \(M_s\) square values with two length-\(M_s\) DFTs and stored coset scalings. The coefficients of the derivative are \(i v_i\), obtained by selecting either \(i\) or zero. The two arms give the \(A_v,B_v\) evaluations in D, with their fixed factors. Apart from the two transforms this takes at most \(10M_s\) products. The partial-fraction and remaining scalar calculation below applies to all these point values.

For \(F=A_v\) or \(B_v\) as a polynomial, interpolation gives
\[
 F(X)=\frac{Z_*(X)}{X^M-1}
     \sum_{j=0}^{M-1}X^j\sum_p\frac{F(p)p^{-j-1}}{Z_*'(p)} .
\]
This follows by clearing \(Z_*\) in the partial fractions, checking the \(D\) point values, and replacing each \((X^M-1)/(X-p)\) by its geometric sum. The point-normalized lists store \(F(p)/(pZ_*'(p))\), with zeros outside the domain, in at most \(4D\) products. Two length-\(M\) DFTs recover the numerator coefficient arrays. Scale by the powers of \(\gamma\), zero-pad, and use two length-\(L\) DFTs for the evaluations of the numerators \(U_A,U_B\) on the shifted coset.

At each shifted point compute \(U_AU_B\) times the stored factor \(Z_*^2/(Z_0(X^M-1)^2)\), then subtract the Boolean-selected \(d_vL_\rho/Z_0\). This gives \(G=(P_v-d_v L_\rho)/Z_0\) on the shifted coset. Also multiply \(U_B\) by the stored \(Z_* /(X^M-1)\) to get \(B_v\) there. Invert both length-\(L\) transforms and unscale their coefficients. The degrees are below \(2D<L\), so no coefficient wraps. The forward scaling, the point products, and the inverse scales for these two arrays cost at most \(2M+5L\). The number of length-\(L\) transforms is four.

In each residue modulo \(\nu\), divide \(G\) by \(Z_eZ_s\) using its polynomial representation in \(X^\nu\). Obtain the quotient by reversed reciprocal multiplication and subtract its product with the divisor to obtain \(R\). The reversed polynomial identity shows the leading quotient coefficients are exactly the truncated product by the precomputed reciprocal, because the remainder begins after those terms in reverse order. For each of \(Z_e,Z_s\), first reduce \(R\) by the same two-product method, multiply by the appropriate precomputed inverse of the other divisor, and reduce the result again. Thus each residue takes at most twelve products with fixed polynomials: two for the initial division and five for each of the two remainders. The coefficient list lengths before the initial division are at most \(\lceil2D/\nu\rceil=5822\). All reciprocal truncations, dividends, quotient vectors and inverse-factor lists have length at most 5822. Thus every ordinary product has fewer than \(2\cdot5822\) coefficients and fits length 16384. This produces exactly the quotient and two remainders proved in D, with no use of an unknown secret amplitude in scalar arithmetic. The coefficient polynomial for the one shared auxiliary correction is \((v_{b_3}+2v_{b_4})B_v\). Its multiplier is 0, 1, 2, or 3, so it uses copies and field additions only.

For a radix-two transform of length \(B\), splitting into even and odd coefficients and one twiddle per combined pair gives at most \(T(B)=B\log_2(B)/2\) products by recurrence from \(T(1)=0\). A fixed kernel product at length \(B\) thus costs at most \(2T(B)+2B\): the transform of its kernel is stored, and the two variable transforms, pointwise products and inverse normalization are charged. A full corner has scalar cost at most
\[
 4D+2T(M_s)+10M_s+2T(M)+4T(L)+2M+5L+
       12\nu(2T(16384)+32768).
\]
The last term is \(6442450944\); the preceding terms sum to less than \(1.3\cdot10^9\) by direct substitution. Thus four corners take less than \(32\cdot10^9<632000000+m\) by C5. The offset sums only add selected seed entries. Outside the scored subgroup layout, exact interpolation and monic division still give the correctness equations. The type of system input is unchanged, with either general linear coefficients or their sparse special cases.

## Amendment n2

Use \(n_2=\lceil(N+7080+1+J+2)/2\rceil\), so \(2n_2\) includes \(N+7080\) ordinary right coordinates, one right step element, \(J\) regular corrections, and two sparse corrections. Pad an odd count with one copy of a correction. The duplicate exponent costs one separate fixed-base generator multiplication as in the objective. The target count stays one ciphertext element in addition to the public target generator. The complete publication and the effect of every additional exponent are in C7 and n1.

## Amendment dec_sum_g1

Set \({\rm dec\_sum\_g1}=\lfloor N/2\rfloor+7160\). Compute the common first-source sum by selecting the \(\lfloor N/2\rfloor\) exterior witness ones, at most 7075 completion bits, and the homogeneous coordinate. Each of the twelve trial key-zero corners and the final key corner is formed from that common sum using at most four tags. Thus the margin covers \(7075+1+13\cdot4<7160\) additions including trivial initialization. All group MSM work for corrective polynomials is charged separately.

## Amendment dec_sum_g2

Set \({\rm dec\_sum\_g2}=4(\lfloor N/2\rfloor+7080)+3000\). Each right-source sum selects at most the exterior witness ones, 7075 completion bits, four tags, and the homogeneous unit. The reconstructed mask needs one G2 scaling with a scalar reduced modulo \(q\). Binary square-and-multiply requires at most 508 group additions for a 254-bit scalar. Together with all extra sums and signs this is below the added 3,000. The search and the preceding offset powers use target products and are covered in search_spread.

## Amendment dec_msm_g1

Set \({\rm dec\_msm\_g1}=4(2D+\nu n_{\mathsf c}+2097152+2\lceil D/\nu\rceil)\). Each of the two quotient polynomials has degree below \(D\). Its separate sparse list has \(\lceil D/\nu\rceil\) points. The exterior and symmetry remainder supports are below \(\nu n_{\mathsf c}\) and \(2097152\) respectively. Their regular per-chunk MSMs process just these supports, omitting padding indices past those degrees. Bound the total points for one corner by the sum in parentheses and allow four corners. This prices the actual MSM points in n1.

## Amendment dec_msm_g2

Set \({\rm dec\_msm\_g2}=0\). The right arrays are only used in witness-selected sums, a final individual scalar power of the step generator, and as direct operands of pairings for the stated correction values. The powers are included in the explicit addition bound of dec_sum_g2. There are no other variable coefficient right-source combinations.

## Amendment dec_pairings

Set \({\rm dec\_pairings}=4(J+2)+8\). Each corner has one ordinary witness sum pairing, two sparse correction pairings, and \(J\) regular correction pairings. The search corners need one additional pairing each to obtain their step bases, and one pairing removes the target mask. The total is \(4(J+2)+4+3+1\).

## Amendment Bsearch

Set \(H=B_{\rm search}=(N+30500)(g+1)\). Put \(W=67g/16\) and \(W_-=33g/8\). The sampler has width \(w_i=g\) in every exterior coordinate, \(w_{b_3}=W_-\) in the thinner auxiliary tag, and \(w_i=W\) at every completion and other tag coordinate. The independent diamond has width \(W\). All widths are even integers because \(g\) is a multiple of \(2^{80}\). Draw each nonhomogeneous \(u_i\) and the diamond \(u_\diamond\) independently from \(\{2,\ldots,w_i+1\}\) and \(\{2,\ldots,W+1\}\) respectively. Set
\[
 A_0=\left\lceil\tfrac12\sum_{i>0}(w_i+1)\right\rceil,qquad
 u_0=A_0+u_\diamond-\left\lfloor\tfrac12\sum_{i>0}u_i\right\rfloor .
\]
This is an integer and is positive, since the floor is at most \(A_0\) and the diamond is positive.

Use the auxiliary field \(F=\mathbb F_7[B]/(B^7-B-1)\). To see irreducibility, a root \(b\) satisfies \(b^7=b+1\), so by iterating Frobenius its successive images are \(b+m\) for \(m=0,\ldots,6\). These are distinct and the next image is \(b\), hence the minimal polynomial has degree seven. Identify each index \(1\le i\le N<7^7\) with the distinct nonzero element \(\beta_i\) whose coefficients in the power basis are its base-seven digits. Take one constant moment with coefficient one on every exterior index. For each \(j\in\{1,\ldots,55\}\) with \(7\nmid j\), expand \(\beta_i^j\) in that basis and take one direction for each of its seven coefficients, in the unique integer representative in \([-3,3]\). There are \(55-7=48\) positive exponents and \(1+7\cdot48=337\) directions. The order of these public computations is fixed by the index and exponent, using polynomial multiplication and the displayed monic modulus.

For each direction, let \(a_i\) be its exterior integer coefficients and set its homogeneous coefficient to \(B_0=\sum_i\max(0,-a_i)\). On its own binary completion block set coefficients to \(-2^e\) for the consecutive block indices \(e\), and set all other internal coefficients to zero. The integer \(B_0+\sum_i a_i w_i\) for an exterior Boolean witness lies between zero and \(\sum_i|a_i|\). The constant direction has bound \(N<2^{19}\). The other directions have bound \(3N<2^{21}\), so allocate 19 bits to the first block and 21 to each of the remaining 336. Their total is \(19+336\cdot21=7075\). Its prescribed expansion cancels the evaluation of that direction over the integers. The completion is independent of the tags. Choosing signed copies, doublings and binary digit additions computes the shifts and honest completion without field multiplications.

The emitted vector is \(r=u+\sum_{j=0}^{336}\xi_j h_j\) over \(\mathbb F_q\), with independent uniform scalar shifts \(\xi_j\). When an honest vector has its completion, its evaluated field mask is \(u(v)\bmod q\) for every shift. The uncentered honest integer \(u(v)\) is nonnegative and at most \(\sum_{i>0}(w_i+1)+W+2\): use \(\sum_{i>0}v_i u_i\le\sum_{i>0}u_i\) and the two half-sum roundings in \(A_0\) and \(u_0\). This upper bound is at most
\[
 (N+7080\cdot67/16)g+N+7081 < H,
\]
as \(7080\cdot67/16<30500\) and \(7081<30500\). Each individual box width is below \(q\), and the checked representative range inequality gives \(2H+1<q\). The centered bound below is stronger than needed for the actual search.

### Raw rank and coordinate fibers

For a row space of rank \(d\), if any shift has a nonzero image in its stacked output, conditioning on all other shifts and the box gives mass at most \(1/q\). In all cases one also has the pivot bound \(g^{-d}\) by first conditioning on all shifts. Choose independent columns, including the homogeneous column if it is nonzero. Fix all nonpivot box draws. The fiber fixes all selected nonhomogeneous coordinates, each with probability at most \(1/g\). If the homogeneous column is selected, the fixed zeroth coordinate then fixes the independent diamond after fixing those nonhomogeneous coordinates. This gives the sharper \(g^{-(d-1)}/W\) in that case. For a nonhomogeneous coordinate unit span indexed by \(I\), write \(C_I\) for the unshifted product of boxes restricted to those coordinates and \(V_I\) for the subspace spanned by their restricted shifts. Its exact maximum mass is
\[
 \max_y\frac{|C_I\cap(y+V_I)|}{q^{\dim V_I}\prod_{i\in I}w_i}.
\]
The shifts are uniform on their image. A pivot set of \(V_I\) projects injectively on each coset, bounding the numerator by the product of the corresponding widths. If the image is nonzero this gives mass \(<g^{-|I|}\). When it is zero the mass is exactly the reciprocal box product. Every exterior coordinate has a nonzero shift from \(j=0\), and every other nonhomogeneous coordinate has widened width. This is the revised coordinate equality statement, including the zero space.

### Unrestricted centered search range

The integer search vector is \(u\). The emitted field mask is \(r=u+\sum_j \xi_j h_j\bmod q\). For every internal Boolean vector \(v\) with \(v_0=1\), its integer search value is \(u(v)\), with no completion or passing hypothesis. With the public center \(c_v\) in search_spread, the centered identity there holds: the independent centered coordinate draws have coefficients \(v_i-1/2\), the independent diamond has coefficient one, and the rounding error is at most \(3/2\). The pointwise magnitude is less than \(H/2\) and the second moment is at most \(\sigma_+^2\) for every such \(v\). Thus the full Boolean-domain range and spread hold for the integer that the search actually solves.

For the field mask, lift every shift coefficient to its canonical integer residue and lift the mask to \(u+\sum_j\xi_j h_j\). For every Boolean \(v\) on the same domain use \(c_{v,\xi}=c_v+\sum_j\xi_j h_j(v)\). The lifted mask minus this center is exactly \(u(v)-c_v\). Thus the same pointwise range and second moment hold around its translated center for every fixed shift tuple. Honest completion cancels that translation exactly, giving the public center for the actual decoder, and every exterior Boolean vector has its prescribed completion. A range bound for arbitrary masked residues around an unshifted center is not an input to correctness, security, or costs.


### Fourier bound for arbitrary rank-two fibers

Suppose a rank-two output annihilates all shifts. Otherwise its mass is at most \(1/q<\theta_c=581/(10000g^2)\) by the fixed field and \(g=178720\cdot2^{80}\). For annihilating outputs, every nonzero row supported only on exterior coordinates has at least 57 nonzero coordinates. To prove this, fix a set of \(s\le56\) distinct exterior indices. First work modulo 7. Any vector of scalar coefficients in \(\mathbb F_7^s\) that annihilates the 337 retained coordinate directions has moments zero in \(F\) for all retained exponents, including zero. When \(7\mid j\) and \(j>0\), the \(j\)-th moment is the seventh power of the \(j/7\)-th moment, since the coefficients from \(\mathbb F_7\) are fixed by Frobenius. Induction gives zero for every \(j\le55\). The first \(s\) moment equations are a square Vandermonde system over \(F\) on the distinct \(\beta_i\), so the vector is zero. The retained integer matrix on these columns therefore has an \(s\)-by-\(s\) minor with nonzero determinant modulo 7.

Choose that minor with its integer entries in \([-3,3]\). Its nonzero determinant has absolute value at most \((3\sqrt s)^s\) by multiplying its column norms. This is at most \((3\sqrt{56})^{56}<2^{253}<q\), with the middle strict inequality equivalent to the integer comparison \(504^{56}<2^{506}\). Hence the same minor remains nonzero modulo \(q\). Thus the full 337-direction matrix has independent columns at every support of size at most 56 over the actual scalar field. This proves the exterior-support bound for any nonzero row annihilating all the shifts.

Let \(\phi(t)\) be the Fourier transform of a uniform width-\(g\) interval on \(\mathbb F_q\), normalized as the expectation of \(\exp(2\pi i t U/q)\). For any sum with at least \(d\) nonzero exterior coefficients, where \(d\) is even, Fourier inversion and Hölder give maximum atom at most
\[
 F_d=\frac1q\sum_{t\in\mathbb F_q}|\phi(t)|^d.
\]
In fact retain any \(d\) nonzero factors, bound all others by one, and use that multiplication by any nonzero coefficient permutes the scalar frequencies in each Hölder sum. Translating the interval has no effect on the magnitude. The same argument in two dimensions has the following useful case. If the two-output matrix has \(d\) disjoint column pairs of rank two in the exterior coordinates, retain just those pairs in the Fourier sum. Apply Hölder to the \(d\) functions each given by the product of its two coordinate magnitudes at that pair's linear functionals. On \(\mathbb F_q^2\) those two functionals are an invertible linear change of frequency. Their \(d\)-th absolute moment factors as \(F_d^2\) under the normalized sum \(q^{-2}\sum\). Thus the maximum atom of the rank-two output is at most \(F_d^2\).

For even \(d=2m\), \(F_d\) is the mass that the sum of \(m\) independent intervals equals another such sum, by expanding the characters and summing. There is no modular wrap because \(m(g-1)<q\) at the guarded values. Reflect one half of the intervals to convert this into the central coefficient of \((1+X+\cdots+X^{g-1})^d\) divided by \(g^d\). The generating function \((1-X^g)^d(1-X)^{-d}\) gives
\[
 g F_d=g^{-(d-1)}\sum_{j=0}^{m-1}(-1)^j\binom dj
 \binom{(m-j)g+m-1}{d-1}.
\]
Terms \(j\ge m\) vanish because their upper argument is less than \(d-1\) or the indicated coefficient index is negative. In each included binomial, the normalized product of the \(d-1\) factors differs from \((m-j)^{d-1}\) by at most \((d-1)m(m+1)^{d-2}/g\), by replacing them consecutively and using that each perturbation has magnitude at most \(m/g\). Therefore
\[
 \left|gF_d-\frac{\sum_{j=0}^{m-1}(-1)^j\binom dj(m-j)^{d-1}}{(d-1)!}\right|
 \le \frac{2^d(d-1)m(m+1)^{d-2}}{g(d-1)!}.
\]
For \(d=28\) the central rational in the preceding expression is \(3607856726470666022715979/13888864094921367552000000\). For \(d=56\) it is
\[
 \frac{5219668629145058814628580293030575451439204642170294234109066921225989}
 {28340186057272937334743528677603832499063216632699635630080000000000000}.
\]
The constants follow by successive binomial coefficients in the finite alternating sums. At \(g\ge2^{97}\) the error bounds are respectively below \(3/10^{16}\) and \(6/10^4\) by substituting in the displayed exact integer expressions. Therefore \(g F_{28}<260/1000\) and \(g F_{56}<185/1000\).

For \(d=34\), the exact central rational in the same expansion is
\[
 \frac{53566213980441557762900314820839}{227014839707500300536423383040000}.
\]
It is obtained by the displayed finite alternating sum with \(m=17\). The error bound there is less than \(2/10^{13}\) at \(g\ge2^{97}\), by substituting \(d=34\) and multiplying out the positive integer denominators. These inequalities give \(g F_{34}<236/1000\), whose square is less than \(581/10000\).

#### Three distinct directions

Put \(\delta=g/q\). We first prove, for every \(a,b\in\mathbb F_q^*\), that
\[
 \frac1{q^2}\sum_{v,z\in\mathbb F_q}
  |\phi(v)\phi(z)\phi(av+bz)|^{19}
 <\frac{581}{10000g^2}.
 \tag{9}
\]
Use integer representatives of frequencies of absolute value at most \((q-1)/2\). With \(x=\delta |t|\) the absolute Fourier factor is
\(\big|\sin(\pi x)/(g\sin(\pi x/g))\big|\), with value one at zero, by the finite geometric sum. For \(0\le y<\pi\),
\[
 \sin y/y\le e^{-y^2/6}.
\]
Indeed \(\sin y-y\cos y\) starts at zero and has derivative \(y\sin y\ge0\). The function \((1-y^2/3)\sin y-y\cos y\) starts at zero and has derivative \((y/3)(\sin y-y\cos y)\ge0\). Dividing the resulting second inequality by \(y\sin y>0\) gives \(\cot y-1/y+y/3\le0\). Integration from zero proves the bound. At \(y=\pi\) it holds by continuity. Also \(\sin z/z\ge1-z^2/6\) for \(0\le z\le\pi/g\), by the alternating sine series. Since \(-\log(1-s)\le2s\) for \(0\le s\le1/2\) by integration of \(1/(1-s)\), the denominator contributes at most \(\exp((\pi x)^2/(3g^2))\). Thus for \(x\le1\),
\[
  |\phi(t)|^{19}\le e^{-(125/4)x^2}.
\]
The numerical comparison is \(19\pi^2(1-2/g^2)/6>125/4\) for \(g\ge2^{97}\), using \(\pi>6283/2000\). For \(x>1\), the numerator is at most one and \(\sin(\pi |t|/q)\ge 2|t|/q\) by concavity on \([0,\pi/2]\). Hence \(|\phi(t)|^{19}\le(2x)^{-19}\).

The following rational bounds on \(\pi\) can be checked directly. The tangent addition formula gives \(\pi=16\arctan(1/5)-4\arctan(1/239)\): the tangent of \(4\arctan(1/5)\) is \(120/119\), and subtracting the second arctangent gives tangent one at an angle between zero and \(\pi/2\). Integrating the finite alternating expansion of \(1/(1+s^2)\) for these two arguments gives
\[
 \frac{6283}{2000}<
 16\left(\frac15-\frac1{3\cdot5^3}+\frac1{5\cdot5^5}-\frac1{7\cdot5^7}\right)-\frac4{239}
 <\pi
 <16\left(\frac15-\frac1{3\cdot5^3}+\frac1{5\cdot5^5}\right)
      -4\left(\frac1{239}-\frac1{3\cdot239^3}\right)<\frac{22}{7}.
\]
The outer comparisons follow by clearing positive denominators.

Let \(f(t)=|\phi(t)|^{19}\) and \(f_{\rm tail}\) be its part with \(x>1\). For the two tails, monotonicity of \(x^{-19}\) bounds the discrete sum by first endpoint plus integral, giving
\[
 \frac1q\sum_t f_{\rm tail}(t)
 \le \frac{2^{1-19}}{g}\left(\delta+\frac1{18}\right)
 <\frac1{4000000g}.
\]
The Gaussian bound on the rest gives
\(\frac1q\sum_t f(t)<2/(5g)\). In detail, for a decreasing Gaussian on the nonnegative half-line the discrete sum over all integers is at most its integral divided by \(\delta\), plus one. The integral of \(e^{-(125/4)x^2}\) is \(\sqrt{4\pi/125}<1/3\). Adding the tail and the normalized endpoint gives the claimed \(2/(5g)\) bound. The part of the sum in (9) with any of the three arguments in the tail is bounded above by
\(3(1/(4000000g))(2/(5g))<1/(1000000g^2)\). For a tail at \(v\) or \(z\), drop the third factor, which is at most one. For a tail at \(av+bz\), use the bijective frequency variables \(v,av+bz\) and drop the remaining factor. This justifies all three terms of that upper bound.

For all three main arguments we bound the sum by a Gaussian over the full integer lattice
\[
 \mathcal L=\{(v,z,t)\in\mathbb Z^3:t\equiv av+bz\bmod q\}.
\]
It has index \(q\), since the congruence map onto \(\mathbb F_q\) is surjective. There are two independent nonzero vectors in \(\mathcal L\) of length at most \(2\sqrt q\). For the first, take the differences of two inputs in \(\{0,\ldots,\lfloor\sqrt q\rfloor\}^2\) that have the same \(av+bz\bmod q\), using more inputs than residues. Set the third coordinate zero. Both of the other coordinates are nonzero because any one nonzero coordinate of that size cannot satisfy the congruence on its own. For the second, use the same square for \(av-t\bmod q\), with the middle coordinate zero. Both its other coordinates are nonzero by the same argument, so the two vectors are independent. Each has length at most \(\sqrt{2q}<2\sqrt q\).

Choose a shortest nonzero \(b_1\in\mathcal L\), and a vector outside its real span from the two just constructed. Let \(\mathcal L_2\) be \(\mathcal L\) restricted to the real plane they generate. The vector \(b_1\) is primitive, since a proper integer multiple would give a shorter nonzero vector. Extend it to an integer basis \(b_1,b_2\) of the saturated plane lattice and that pair to \(b_1,b_2,b_3\) of \(\mathcal L\). The extension fact follows from integer elimination: a basis matrix of a saturated sublattice can be diagonalized in a basis of its ambient free integer module by the Euclidean algorithm on its rows and columns, and saturation forces all nonzero diagonal entries to be units. Appending the other coordinate vectors and undoing the transformations gives a basis extension. The plane sublattice is saturated in \(\mathcal L\) by its definition as the intersection with a real plane.

Write \(h_1,h_2,h_3\) for the positive Gram–Schmidt lengths of this ordered basis. We have \(1\le h_1\le2\sqrt q\), and \(h_2\le2\sqrt q\) since the short independent vector has a nonzero integer multiple of the second orthogonal coordinate. The area \(h_1h_2=\|b_1\times b_2\|_2\) is at least \(\sqrt3\). If the integer cross product is zero modulo \(q\), one nonzero integer component has magnitude at least \(q\). Otherwise modulo \(q\) it is a nonzero multiple of the normal \((a,b,-1)\) of the congruence plane. Each coordinate is then nonzero and contributes at least one to the squared length. Finally \(h_1h_2h_3=q\) by the index and the basis determinant. In particular \(h_3\ge1/4\).

For a line of points of spacing \(h\) with any translate, the sum of \(e^{-(125/4)\delta^2 x^2}\) over the line is at most \(1+C/(\delta h)\) for \(C=\sqrt{4\pi/125}<1\). Indeed in an interval of length \(2R\) at most \(1+2R/h\) points occur. Integrating this count over the Gaussian level sets gives one plus the integral of the Gaussian divided by \(h\). In Gram–Schmidt coordinates of the triangular lattice basis, sum successively along \(b_1\), along the projection of \(b_2\) for fixed \(b_3\), and then along the third axis. Applying the uniform translated line bound at each step gives the product \(\prod_i(1+C/(\delta h_i))\). After division by \(q^2\) this is at most
\[
 \frac1{g^2}\left(\frac{C^2}{\sqrt3}
 +\delta^2+\delta(5+2\sqrt q)+\frac4{\sqrt q}+\frac1g\right).
\]
Here \(\sum_i1/h_i\le5+2\sqrt q\), the sum of the two reciprocal pair products involving \(h_3\) equals \((h_1+h_2)/q\), and the triple product of the lengths is \(q\). The four terms after \(C^2/\sqrt3\) sum to less than \(1/10^8\), using \(g<2^{98}\), \(g>2^{97}\), \(q>2^{253}\). For example \(2\delta\sqrt q<2^{-27}\) by \(\sqrt q>2^{126}\), \(\delta<2^{-155}\), and the other three addends use these bounds directly. Combining the main and tail terms gives (9), because
\[
 \frac{(22/7)(4/125)}{1732/1000}
       +\frac1{10^8}+\frac1{10^6}<\frac{581}{10000}
\]
and \(1732/1000<\sqrt3\).

#### Rank-two mass in the sampler

Write \(W=67g/16\) for the widened width and \(W_-=33g/8\) for the thin width. The comparison cutoff is \(\theta_c=581/(10000g^2)\). A nonzero shift image gives mass \(1/q\) or less, which is below this cutoff at \(g<2^{98}\) and \(q>2^{253}\). Suppose all shifts are annihilated. If the homogeneous column is nonzero, use first a scalar equation annihilating that column, then an independent equation using the homogeneous column. The first has mass at most \(1/W_-\): it uses either a widened coordinate of width \(W\) or \(W_-\), or only exterior coordinates, where its mass is at most \(F_{56}<185/(1000g)<1/W_-\). Conditional on all nonhomogeneous draws, the second equation fixes the independent diamond, adding a factor \(1/W\). If the homogeneous column vanishes and the thin column is nonzero, use first an equation annihilating the thin column, with mass at most \(1/W\) from another widened coordinate or the exterior-only bound. Then the thin pivot adds the factor \(1/W_-\). Thus these cases have mass at most \(1/(W W_-)\).

If neither column appears, two independent widened columns give mass at most \(1/W^2\). If the span of the widened columns has dimension one, an equation annihilating that span is exterior-only and has mass at most \(F_{56}\), and one widened pivot adds \(1/W\). These three bounds are below the cutoff, since
\[
 \frac{128}{2211}<\frac{581}{10000},\qquad
 \frac{256}{4489}<\frac{581}{10000},\qquad
 \frac{185\cdot16}{1000\cdot67}<\frac{581}{10000}.
\]

It remains to bound a rank-two output supported only on exterior columns. Write \(m\) for its number of nonzero columns and group them by their one-dimensional spans. For each such span, a nonzero linear functional vanishing on it produces an exterior annihilator row supported on the remaining columns. It has at least 57 nonzero coordinates. Hence every class has size at most \(m-57\), and \(m\ge58\). If \(m\ge68\), select 68 columns with at most 34 from any class: if a class has at least 34, take 34 of it and 34 outside it, which exist by the bound on class size; if none has that size, any 68 suffice. Order the selection in contiguous class blocks. Pair position \(j\) with position \(j+34\) for \(1\le j\le34\). No class block can contain both, so these are disjoint independent pairs. The pair Hölder bound gives mass at most \(F_{34}^2<\theta_c\).

For \(58\le m<68\), every class has size at most ten. Take any 57 columns in contiguous class blocks and group positions \(j,j+19,j+38\) for \(1\le j\le19\). Every group has three pairwise independent columns. In the normalized Fourier sum for the two-output mass, discard the remaining factors of magnitude at most one and apply Hölder to the 19 triple products. In a triple, two column frequencies give an invertible linear transformation of the two Fourier variables. The remaining column frequency is \(av+bz\) with both coefficients nonzero by the distinct directions. Thus the normalized nineteenth moment of that triple product is bounded by (9). The Hölder bound is the product of their nineteenth roots, hence is at most \(\theta_c\). This completes the rank-two bound. For higher rank, a prescribed fiber is contained in the fiber of any rank-two projection, to which the same argument applies.

### Universal raw-heavy classification

Use the larger raw cutoff \(\theta=31/(128g)\). Every ordinary stack of rank at least two has mass at most \(g^{-2}<\theta\) by the pivot bound, even before examining its shifts. For a nonzero ordinary rank-one space consider a generator \(v\). If it responds to any shift, the mass is at most \(1/q<\theta\). If it has a nonzero homogeneous coefficient, condition on all nonhomogeneous draws: the diamond yields at most \(1/W<\theta\). Otherwise, if a widened coordinate other than the thinner tag appears, it has width \(W\) and gives the same bound by independence. We are left with the exterior and the thinner tag. The thinner tag has zero coefficient in every shift, so any nonzero exterior part is itself an annihilator of the shifts with at least 57 nonzeros. Its mass is at most \(F_{56}<185/(1000g)<\theta\); adding any independent thinner tag contribution cannot increase the maximum mass, by averaging its translates. Therefore the only possible raw-heavy nonzero ordinary direction is the thinner tag line. That line actually is heavy because its mass is \(1/W_->31/(128g)\). This classification uses no passing test and no restriction on the seed. Expansion of relative rows along \(1,T\) preserves fibers as proved in msis_bound, giving the full relative raw-heavy statement there.

## Amendment search_spread

Set \(\sigma_+=g\sqrt{(N+7083\cdot4489/256)/48}+2\) and
\[
 {\rm search\_spread}=\left((20/37)\left((1911/1000)\sqrt{(4012/5000)\sigma_+}+(3872/1000)\sqrt g\right)\right)^2.
\]
For the centered anchor with completed Boolean vector \(v\), let \(\mu_i=(w_i+3)/2\), \(\mu_\diamond=(W+3)/2\), and subtract the public integer
\[
 c_v=\left\lfloor A_0+\mu_\diamond+
               \sum_{i>0}(v_i-1/2)\mu_i\right\rfloor.
\]
For every internal Boolean \(v\) with \(v_0=1\), the centered integer \(X=u(v)-c_v\) is the sum of centered independent box draws with coefficients \(v_i-1/2\), the centered diamond with coefficient one, and an absolute rounding correction of at most \(3/2\). Before rounding its variance is bounded by
\[
 \frac{g^2}{48}\bigl(N+7083(67/16)^2\bigr)
     =\frac{g^2}{48}(N+7083\cdot4489/256)
\]
from the uniform interval variance \((w^2-1)/12\). Hence its root mean square is at most \(\sigma_+\). Deterministically it is at most \(\sum(w_i-1)/4+(W-1)/2+3/2<H/2\) by the formula for \(H\) in Bsearch. Condition on the seed, the completed input and the first-source values used to select the auxiliary corner. The integer box and diamond draws retain their independent laws under this conditioning. The completed witness cancels every public moment shift, so this is the actual centered log in the group.

The anchor's absolute mean is at most \((4012/5000)\sigma_+\). First independently add a centered continuous uniform of width one to each discrete box or diamond before its signed coefficient in the unrounded centered sum. Given the integer draws the added terms have mean zero, so Jensen bounds the original absolute mean by that of the smoothed sum. Each jittered draw is uniform on the centered continuous interval of the same width, and the variance of their weighted sum is \(\sigma_0^2=g^2(N+7083\cdot4489/256-133/256)/48\). The thinner tag subtracts \((67/16)^2-(33/8)^2=133/256\) in the numerator. Substitution gives \(103g<\sigma_0\le\sigma_+-2<105g-2\).

Here is a finite estimate for this sum without a normal approximation assumption. Normalize by \(\sigma_0\), and write \(Y=\sum_i Y_i\) for the independent uniform terms, with \(Y_i\) supported on \([-a_i,a_i]\) and total variance one. Put \(c=\sqrt{2/\pi}\) and, for \(x\ge0\), define
\[
 R(x)=\int_0^\infty e^{-xu-u^2/2}\,du,\qquad f(x)=-1+cR(x).
\]
Extend \(f\) to an odd function, using \(cR(0)=1\). Integration by parts gives \(R'(x)=xR(x)-1\), so \(f'(x)-xf(x)=|x|-c\) on both sides of zero and at zero. Also \(f'\) is continuous at zero, and on each side \(|f''(x)|\le c\int_0^\infty u^2e^{-u^2/2}du=1\). Hence \(f'\) is globally one-Lipschitz. The Gaussian integrals used here follow from the usual two-variable polar integration, or by one integration by parts after \(R(0)=\sqrt{\pi/2}\).

For each \(i\) put \(Y^{(i)}=Y-Y_i\), independent of \(Y_i\), with \(v_i=\mathbb E Y_i^2\). Expanding \(f(Y^{(i)}+Y_i)\) to first order with one-Lipschitz derivative gives
\[
 \left|\mathbb E[Yf(Y)]-\sum_i v_i\,\mathbb E f'(Y^{(i)})\right|
 \le\tfrac12\sum_i\mathbb E|Y_i|^3.
\]
The zeroth terms vanish by independence and centering. Since \(\sum_i v_i=1\), replacing each \(f'(Y^{(i)})\) by \(f'(Y)\) adds at most \(\sum_i v_i\mathbb E|Y_i|\). The differential identity implies
\[
 \mathbb E|Y|\le c+\sum_i\left(\tfrac12\mathbb E|Y_i|^3+v_i\mathbb E|Y_i|\right)
 =c+\tfrac7{24}\sum_i a_i^3.
\]
Indeed a centered uniform half-width \(a_i\) has those absolute moments \(a_i/2\) and \(a_i^3/4\), and variance \(a_i^2/3\). Since \(\sigma_0>103g\), the half widths are at most \(1/400\) on the exterior coordinates, \(51/5000\) on the 7079 widened ordinary coordinates, and \(51/2500\) on the diamond. The cube sum is at most \(N/400^3+7079(51/5000)^3+(51/2500)^3<14/1000\). For the Gaussian mean constant, use \(\pi>157/50\). Indeed the tangent doubling formula gives \(4\arctan(1/5)\) tangent \(120/119\), and subtracting \(\arctan(1/239)\) yields tangent one. The resulting angle is positive and less than \(4/5<\pi/2\), hence is \(\pi/4\). Integrating \(1-t^2\le(1+t^2)^{-1}\le1\) yields
\[
 \pi \ \ge\ 16(1/5-1/375)-4/239\ >\ 157/50.
\]
Since \((7981/10000)^2(157/50)>2\), the constant \(c\) is below \(7981/10000\). Thus \(\mathbb E|Y|<4011/5000\), because \(7981/10000+(7/24)(14/1000)<4011/5000\). Rescaling and adding at most \(3/2\) for rounding gives at most \((4012/5000)\sigma_+\): the gap between \(4011/5000\) and \(4012/5000\), times \(\sigma_0>100g\), exceeds \(3/2\) at \(g>2^{97}\).

The two later searches use increments \(X_j=u_{b_j}-\lfloor(W+3)/2\rfloor\) at the first two tag coordinates. Each is uniform in a centered box of even width \(W\), with absolute mean \(W/4\) and magnitude at most \(W/2\). For width \(2m\), the centered support is \(1-m,\ldots,m\) and the sum of the magnitudes is \(m^2\). The anchor and increments need not be independent. Because the preliminary search always returns the exact anchor, the later log arguments equal these draws for every run. Their unconditional marginal bounds suffice.

### Projected baby and giant progressions

Write \(M=(4012/5000)\sigma_+\) for the anchor's absolute mean bound. For an increment its absolute mean bound is \(M=W/4\). Choose a separate scale \(S\) for each equation \(U=XP\) in additive target notation: for the anchor set \(S=27M/20\), and for each increment set \(S=W/2=2M\). Put \(B=\lceil\sqrt S\rceil+1\) and \(A=2B-1\). The baby list is \(aP,\ 0\le a<B\). Store each projected key with all indices that produced it. Giants are \(U-jAP\) in signed order \(j=0,1,-1,2,-2,\ldots\). The intervals \(jA+[-B+1,B-1]\) partition the integers. For the actual log \(X\), the unique center \(j_0 A\) has \(|j_0|A\le|X|+B-1\). Its residual is \(\pm a\) for \(0\le a<B\). At each projected match explicitly verify both corresponding signs against the exact group equation.

Until all babies are emitted, emit one baby and one giant per block, and thereafter only giants. Check each new projected key against the previously emitted entries of the opposite type. If the true giant ordinal \(k\), starting at zero, is less than \(B\), the schedule emits at most \(2(\max(k,a)+1)\) entries before the true pair has been tried. If \(k\ge B\), the number is at most \(B+k+1\), since the entire baby list is already present. Through the true pair, the maximum giant ordinal that can have been emitted is at most \(\max(k,B)\). Thus tentative log values have absolute magnitude at most the larger of \(|X|+2(B-1)+A\) and \((B/2+2)A+B\). The first bound is less than \(H/2+4B\), with \(H=B_{\rm search}\) and \(|X|<H/2\) as proved above for the anchor and by the bound \(W/2<H/2\) for increments. The second bound is at most \(B^2+5B\). Here \(S<120g\): for the anchor \(\sigma_+<105g\) by its formula and \(g>2^{97}\), and \(27(4012/5000)105/20<120\); for an increment \(S=W/2\). Since \(H>2^{110}\), \(S\le H/2\), and \(B\le\sqrt{H/2}+2\), we have \(4B<H/2\) and \(B^2+5B<H\). For example the latter left hand side is at most \(H/2+9\sqrt{H/2}+14<H\), and \(4(\sqrt{H/2}+2)<H/2\) follows from the same lower bound on \(H\). These facts verify uniqueness for a confirmed candidate since \(|X-X_{\rm trial}|<3H/2<q\).

Compare to emitting the entire baby list first, whose reference work is \(B+k+1\). With \(k\le 2|j_0|\), the center bound gives \(k\le |X|/\sqrt S+1\), since \(A\ge2(B-1)\ge2\sqrt S\). Consequently the reference expected work is at most \(\sqrt S+M/\sqrt S+4\). For the anchor, conditional on the draws other than the independent diamond, its integer is uniform on an interval of length \(W\). For an increment the same uniform statement holds unconditionally. Each such interval is a union of full center cells and at most two incomplete ends. In a full cell the residual magnitudes have probability \(1/(2B-1)\) for zero and \(2/(2B-1)\) for each positive integer through \(B-1\). The cumulative mass through integer \(m\) is at least \(m/B\), so the residual is stochastically at most \(\lceil BV\rceil\) for \(V\) uniform on \([0,1]\). If \(k<B\), bound the mean interleaved work in that cell by \(2\mathbb E\max(k,BV)+4=B+k^2/B+4\). The reference-work saving is therefore at least \(B f(k/B)-6\), where \(f(t)=t-t^2\) for \(0\le t\le1\) and zero for \(t\ge1\). If \(k\ge B\), the saving is nonnegative and \(f(k/B)=0\).

In an incomplete cell an increase over reference work is at most \(2B+6\), since in the baby phase the work is at most \(2B\), and outside it the reference bound still holds. The lost function bonus is at most \(B/3\) since \(0\le f\le1/4\). The total probability of the incomplete ends is at most \(4B/W\le B/g\). Thus the extra error is bounded by \((7B/3+6)B/g<300\): \(B^2\le S+4\sqrt S+4<121g\) and \(B/g<1\) by \(S<120g\) and \(g>2^{97}\). Including the error six on full cells gives an expected saving at least \(B\mathbb E f(k/B)-306\).

The bonus can use the log magnitude instead of the ordinal. Define \(S_0=B(2B-1)/2\). The residual bound and \(|k-2|j_0||\le1\) give \(|k/B-|X|/S_0|<2/B\). The inequalities \(B-2<\sqrt S\le B-1\) imply \(S\le S_0\) and \(S_0-S<4B\). For \(|X|<2S\) the change from denominator \(S_0\) to \(S\) is at most \(8B/S_0<9/B\), since \(S_0=B^2-B/2\) and \(B>16\). For \(|X|\ge2S\), \(k/B\ge2S/S_0-2/B>1\), by \(S_0/S<1+5/B\) and the same lower bound on \(B\). In that case both function values are zero. The function \(f\) has Lipschitz constant one on \([0,\infty)\), so replacing the bonus argument by \(|X|/S\) loses at most 11 expected entries. In particular the saving is at least
\[
 B\mathbb E f(|X|/S)-330.                                           \tag{11}
\]

For an increment, add independent centered real jitter of width one and subtract the remaining offset \(1/2\) from its center. This gives a continuous uniform variable on \([-W/2,W/2]\) at distance at most one from the original log. Since \(S=W/2\), the expectation of \(f\) after jitter is \(\int_0^1(t-t^2)\,dt=1/6\). By Lipschitz continuity the pre-jitter expectation is at least \(1/6-1/S\).

For the anchor, use the same independent smoothing of each uniform box draw as in the mean bound above. Let \(Y=\sum_i Y_i\) be the smoothed, unrounded centered sum divided by \(\sigma_0\), with half-widths \(a_i\) for \(Y_i\) and total variance one. Put \(r=S/\sigma_0\). The mean bound and variance expressions give \(4/5\le M/\sigma_0\le803/1000\). The lower bound follows from \(\sigma_+\ge\sigma_0\). For the upper bound, from \(N+7083\cdot4489/256-133/256>400000\) we have
\[
 \sigma_+/\sigma_0\le 1+1/400000+2/\sigma_0<1+1/200000,
\]
and \((4012/5000)(1+1/200000)<803/1000\). Thus
\[
 27/25\le r\le2187/2000 .
\]
If \(Z\) is standard normal and \(h(y)=f(|y|/r)\), then \(h\) is even and \(1/r\)-Lipschitz. We establish an explicit comparison with the law of \(Y\) below. With \(c_G=\sqrt{2/\pi}>79/100\), which follows from \(\pi<16/5\) by the arctangent identity used above and \(\arctan(1/5)<1/5\), the Gaussian mean satisfies
\[
 \mathbb E h(Z)
 =c_G r\int_0^1(t-t^2)e^{-r^2t^2/2}\,dt
 \ge c_G r(1/6-r^2/40).
 \tag{12}
\]
Indeed \(e^{-x}\ge1-x\) and \(\int_0^1 t^2(t-t^2)\,dt=1/20\).

Here is the finite comparison for this test, including a derivative estimate. Let \(h_0=h-\mathbb E h(Z)\), \(L_h=1/r\), and
\[
 F_h(x)=e^{x^2/2}\int_{-\infty}^x h_0(t)e^{-t^2/2}\,dt.
\]
The integral of \(h_0\) against the whole Gaussian density is zero; \(h_0\) is even, so \(F_h\) is odd. Differentiation gives \(F_h'(x)-xF_h(x)=h_0(x)\). For \(x\ge0\), the zero whole integral gives the representation \(F_h(x)=-\int_0^\infty h_0(x+t)e^{-xt-t^2/2}\,dt\). Write \(R(x)=\int_0^\infty e^{-xt-t^2/2}\,dt\), \(J_1(x)=\int_0^\infty t e^{-xt-t^2/2}\,dt\), and \(J_2(x)=\int_0^\infty t^2 e^{-xt-t^2/2}\,dt\). By integration by parts \(J_1=1-xR\) and \(J_2=(1+x^2)R-x\). In particular \((1+x^2)J_1=1-x J_2\le1\). At any differentiability point of \(h\),
\[
 F_h''(x)=h'(x)-J_2(x) h_0(x)
 -(1+x^2)\int_0^\infty (h(x+t)-h(x))e^{-xt-t^2/2}\,dt .
\]
We have \(|h_0(x)|\le L_h\mathbb E|x-Z|\le L_h(x+c_G)\). Also \(J_2(x)\le J_2(0)=1/c_G\), and \(xJ_2(x)\le1/2\) because \(xt e^{-xt}\le1/e<1/2\) and \(\int_0^\infty te^{-t^2/2}dt=1\). These bounds give \(|F_h''|\le(7/2)L_h\) on \(x\ge0\). Oddness gives the same bound for \(x<0\). The derivative \(F_h'\) is continuous, with the bound on each interval between the finitely many breakpoints of \(h\), hence is globally \((7/2)L_h\)-Lipschitz.

Apply the same first-order expansion as for the anchor absolute mean, now with \(F_h\). Centering and independence give \(\mathbb E[YF_h(Y)]\) equal to \(\sum_i v_i\mathbb E F_h'(Y-Y_i)\) up to error \(\frac12(7/2)L_h\sum_i\mathbb E|Y_i|^3\), where \(v_i=\mathbb E Y_i^2\). Replacing each derivative term by its value at \(Y\) incurs at most \((7/2)L_h\sum_i v_i\mathbb E|Y_i|\). Since the variances sum to one, the Stein identity and the uniform moments give
\[
 |\mathbb E h(Y)-\mathbb E h(Z)|
 \le (7/2)L_h(7/24)\sum_i a_i^3 .
\]
The cube sum is at most \(N/400^3+7079(51/5000)^3+(51/2500)^3<14/1000\). The lower bound (12) minus this error exceeds \(1034/10000\): an explicit lower number is
\[
 \frac{79}{100}\frac{27}{25}
      \left(\frac16-\frac{(2187/2000)^2}{40}\right)
 -\frac72\frac{25}{27}\frac7{24}\frac{14}{1000}
 >\frac{1034}{10000}.
\]
The arithmetic involves only the displayed rationals. Undoing the smoothing and the at most \(3/2\) rounding moves the argument of \(f\) by at most \(100000/S\), because each ordinary jitter has absolute magnitude at most \(1/4\) after its coefficient, and the diamond jitter has absolute magnitude at most \(1/2\). There are \(N+7079<400000\) ordinary draws. With \(S>g>2^{97}\) the loss in expectation is less than \(1/10000\). We obtain the conservative bound \(\mathbb E f(|X|/S)\ge103/1000\) for the anchor.

By (11), \(B\ge\sqrt S\), and the reference cost, a common upper bound on the combined expected count of all three progressions is
\[
 C=\left((1-103/1000)\sqrt{27/20}+\sqrt{20/27}\right)\sqrt{(4012/5000)\sigma_+}
       +\frac83\sqrt{67/32}\sqrt g+1100 .                             \tag{13}
\]
Indeed the two increments use \(S=W/2\), each subtracting \(\sqrt{W/2}/6\) from the reference leading term. Their jitter allowance \(B/S\) is below one. The fixed allowance \(1100\) exceeds three times \(330+4+1\). The bound is unconditional, by averaging each conditional full-cell estimate and using the marginal variances and absolute means.

Use the BN254 base prime \(p=\text{21888242871839275222246405745257275088696311157297823662689037894645226208583}\), with its curve specified in EIP-197. The C7 predicate directly evaluates \(p^6\bmod q=q-1\) and \(p^4\bmod q\ne1\). These imply that \(p\) has order exactly twelve modulo \(q\): its order divides twelve and divides neither six nor four. Thus the degree-twelve field below contains a unique subgroup of order \(q\), the target group. [EIP-197](https://eips.ethereum.org/EIPS/eip-197)

For an explicit power basis, use \(\rho_0=\text{21732292257861014799380910051938744710691128143559385197375226755343838109469}\), whose square plus 35 reduces to zero modulo \(p\) by the exact C7 predicate. Let \(A,B,P\) be integer polynomials with these coefficient lists, in increasing order:
\[
\begin{aligned}
 A&=(2,-1,-9,13,-5,-13,24,-13,-5,13,-9,-1,2),\\
 B&=(0,1,-1,-1,3,-3,0,3,-3,1,1,-1,0),\\
 P&=(1,-1,0,0,0,1,-1,1,-1,0,1,-1,1,-1,1,0,-1,1,-1,1,0,0,0,-1,1).
\end{aligned}
\]
The checked guards give their exact identities in \(\mathbb Z[X]\):
\[
 A^2+35B^2=4P,\qquad
 P(X)(X^5-1)(X^7-1)=(X-1)(X^{35}-1).
\]
For completeness, their packed evaluations at \(b=10^5\), by Horner from the displayed signed lists, are
\[
\begin{aligned}
 A(b)&=\text{1999989999100012999949998700023999869999500012999909999900002},\\
 B(b)&=\text{-9999899999000029999700000000029999700001000009999900000},\\
 P(b)&=\text{999990000000000000000000099999000009999900000000009999900000999990000099999999990000099999000009999999999999999999900001}.
\end{aligned}
\]
The two corresponding integer equalities at \(b\) are exact conjuncts of C7. For the first identity the absolute value of each coefficient of the difference is at most \(13\cdot24^2+35\cdot13\cdot3^2+4<10^5\). For the second, each coefficient of its difference is bounded by eight since the factors \((X^5-1)(X^7-1)\) and \((X-1)(X^{35}-1)\) have just four signed monomials each and \(|P_i|\le 1\). An integer polynomial with all coefficient magnitudes below \(b\) that vanishes at \(b\) is zero, by reduction modulo \(b\) and division by \(b\) inductively. This converts the checked evaluations to the displayed polynomial identities. In particular \(P=\Phi_{35}\), since dividing \(X^{35}-1\) removes the factors of roots of orders \(1,5,7\).

The exact guard gives \(p\bmod35=33\). Here \(33^2\equiv4,\ 33^4\equiv16,\ 33^6\equiv29,\ 33^{12}\equiv1\pmod{35}\), by direct integer reductions. Thus its order modulo 35 is twelve. Each primitive 35th root over \(\mathbb F_p\) has Frobenius orbit length twelve. The polynomial \(F=(A+\rho_0B)/2\bmod p\) is monic of degree twelve and its product with \((A-\rho_0B)/2\) is \(P\bmod p\). Every root of \(F\) is therefore primitive of order 35, so its minimal polynomial has degree twelve. This proves that \(F\) itself is irreducible, and \(\mathbb F_p[X]/(F)\) is a degree-twelve power basis with the required target subgroup.

Multiply any two target elements using the twelve coefficients in this basis. The raw polynomial convolution costs 144 base-field products. Reduce leading degrees \(22\) down to \(12\) by the fixed monic \(F\), with at most twelve products per leading coefficient. Hence a full target-field product, including a square, uses at most \(144+11\cdot12=276\) base-field products.

Fix the native canonical basis to \(1,W,\ldots,W^{11}\), where \(W^{12}-18W^6+82=0\), as specified by the BN254 implementation's [field constants](https://github.com/ethereum/py_ecc/blob/main/py_ecc/fields/field_properties.py#L19-L24). The same tower arithmetic uses \(i=W^6-9,\ V=W^2\), with \(i^2=-1,\ V^3=9+i,\ W^2=V\). Its change to the native power coordinates takes column \(i^a V^bW^c\) to the reduction of \((W^6-9)^aW^{2b+c}\), for \(a,c\in\{0,1\}, b\in\{0,1,2\}\). Ordered by leading degree \(6a+2b+c\), these columns have leading coefficient one and successive degrees zero to eleven. The tower conversions are invertible and the pairing retains its native field arithmetic.

Here is the exact image \(z\) of the generator of the cyclotomic field in the native power basis, in increasing order of degree.
\[
 \begin{array}{r}
20406973060956981362958338280657890242487735482471143019418152180781781271572\\
7826733450205496965651440977602049491368392564772787019427818294150733991398\\
20911225634730499517919484957592814258131220362517728512681422614118381598773\\
9599549362641955156889998140988174395971133209988560003176868595350831930099\\
228861183635202570185552124733685880065333619829835247720243408052940214978\\
630374991162017894414437677562973433295356369675592193239243244752684567933\\
13033339673938818265858063208818243713867741435920951398771737308395208420737\\
21119505170402659217676974796752266367563120550766191789474083254571530077035\\
13717880542476269861842357352382377515308063051079831807548950542429777522371\\
15947786241618550454227192297426100841361390891681758006434496746050012997471\\
1211040026560393146684421528238607654268181428156681622442364893103630646430\\
9513205503845854467910025396705024290318526583006474631942990875271455446594
 \end{array}
\]
The following gives a complete finite procedure for the image and for checking that \(F(z)=0\). Its multiplication reduces modulo \(W^{12}-18W^6+82\) by clearing degrees in descending order. With the stated \(p,A,B,\rho_0\), the binary powering computes \(z=(2+W)^{(p^{12}-1)/35}\); the Horner loop evaluates \(A(z)+\rho_0 B(z)\).

~~~
def mul(a, b, p):
    t = [0] * 23
    for i in range(12):
        for j in range(12):
            t[i+j] += a[i] * b[j]
    for j in range(22, 11, -1):
        t[j-6] += 18 * (t[j] % p)
        t[j-12] -= 82 * (t[j] % p)
    return tuple(v % p for v in t[:12])

one = (1,) + (0,) * 11
base = (2, 1) + (0,) * 10
z = one
for bit in bin((p**12 - 1)//35)[2:]:
    z = mul(z, z, p)
    if bit == '1':
        z = mul(z, base, p)
h = (0,) * 12
for a, b in reversed(list(zip(A, B))):
    h = mul(h, z, p)
    h = ((h[0] + a + rho_0*b) % p,) + h[1:]
assert h == (0,) * 12
~~~

The checked twelve residues in the native_digit certificate below establish this identity under every admitted parameter set. The substitution is a unital homomorphism from the proved degree-twelve field to the native quotient. Its kernel is zero because its domain is a field and one is preserved. Equal dimensions make it an isomorphism and prove the native quotient is a field. The forward map has columns \(1,z,\ldots,z^{11}\). The inverse is the matrix inverse computed by elimination in that order. Compose these maps with the tower map once so either runtime conversion costs at most \(144\) base products. The native key encoding encodes the twelve canonical power residues in order as fixed-width field residues. The generic experiment instead uses its ordinary opaque label. The maps are fixed by the curve. If generated online, binary powering has fewer than \(3048\) bits and uses at most 166 products per step multiplication; Horner, the columns and matrix inversion use fewer than \(10^5\) further products. The total is below \(2\cdot10^6\) products.

Write target elements multiplicatively for the native evaluation. The three stride elements of each search are the nonidentity elements \(P\), \((AP)^{-1}\), and \(AP\) in multiplicative group notation for the corresponding additive elements. The bounds on \(B\) give \(1\le A<q\). For any stride \(Z\) define \(C_Z(T)=\prod_{k=0}^{11}(T-Z^{p^k})\). Its coefficients lie in \(\mathbb F_p\) since Frobenius permutes its roots. The exact C7 guard gives \(p^6\equiv-1\pmod q\), and thus \(p^{12}\equiv1\). Inversion pairs the twelve roots with no fixed nontrivial group element, so \(C_Z\) is reciprocal with leading and constant coefficients one. The sequence of vectors \(X_j+X_j^{-1}\), \(X_j=X_0Z^j\), satisfies this recurrence since the two geometric sequences have respective ratios \(Z,Z^{-1}\), both roots of \(C_Z\). Project a trace vector \(t\) in the certified power basis to \(\sum_{i=0}^{11}t_i h^i\) with one private uniform 192-bit integer \(h\). Its recurrence uses exactly six base-field products per step after initialization:
\[
 s_{j+12}=-s_j-c_6s_{j+6}-\sum_{i=1}^5c_i(s_{j+i}+s_{j+12-i}).
\]
Store the initial twelve projections of each progression and keep the recurrence state as other streams or verifications advance. No target-field multiplications are needed for subsequent projected steps.

Exact trace equality means equality up to inversion, by the quadratic polynomial with the trace and constant term one. In a baby table different indices have distinct exact traces, because \(a\pm a'\) cannot be zero modulo \(q\) unless the two nonnegative indices agree. An exact trace match hence gives at most one matching index and at most two sign checks, and terminates the search. A projected-only match could add further sign checks but cannot affect the returned result. Put \(H=B_{\rm search}\). For a fixed ciphertext and prior exact anchor answer, all comparisons are among at most \(B\max(2|j_0|+1,B+1)\) potential pairs. The first term gives at most \((4/3)(|X|+B-1)+B<2H\) pairs since \(B/(2B-1)\le2/3\). The other term gives \(B^2+B<2H\) by the preceding bounds. The expected number of unequal-trace projected pairs is at most \(66H/2^{192}<1\), using \(H<2^{121}\). The estimate conditions on the encryption and witness, with whole deterministic schedules before clipping at a verified hit. Each unequal trace difference has a nonzero polynomial of degree at most eleven in the independent \(h\), so it has at most eleven roots among distinct base-field elements. Extra comparisons can only terminate early, and correct earlier anchor recovery is independent of \(h\). This bounds all false verification work without assuming independence of projection outcomes. Tries on fixed-length scalar keys operate on full keys and preserve the indices of every bucket. For the generic model use exact inverse-class names and actual exponent tests in the same candidate order. The native projection is private decryption randomness and affects neither the security games nor correctness.

### Concurrent bounded traversal and finite cost

In parallel allow an exact, ordinary dyadic traversal for each current log. At width \(b=1,2,4,\ldots\), build babies for indices \([0,b-1]\), build both signed strides \(\pm bP\), and scan giants of indices \([-b,b]\) with full exact equality tests. The stored positive and negative base progressions compute the two strides in at most \(2b\) products. Two giant progressions cost at most \(2b\) more. The width covers \(|X|\le b^2\). All returns are checked against the known bounded integer range \([-H,H]\) in which the log is unique, and the true answer is present at the first covering width. The total ordinary work up to that width is at most \(16\sqrt{|X|+1}\) products plus fixed initialization. This follows from summing \(4b\) over dyadic widths and \(b_{\rm last}\le2\sqrt{|X|+1}\). Exact equality can use a trie on the full group key. Each primitive group operation or indexed table operation is interruptible with its current stored registers. Run one such action initially and one after each block of 100,000 field products spent by the native progressions, including setup and exact verification products. Suspend the main progressions for those actions. Stop both traversals when one returns. The ordinary traversal uses at most 276 products per action. This interleaving adds at most \(276/100000\) times the primary product count plus 276 for each of the three logs, and gives a pointwise bound of a fixed multiple of \(\sqrt{|X|+1}\) products plus setup. Summing over the three logs also gives a pointwise bound in their maximum magnitude.

For a loose finite ledger, each of the nine strides can initialize its characteristic polynomial using eleven 254-bit binary powers, then multiply successively by twelve linear factors using at most 156 extension-field products. Scalar polynomial addition is free in the multiplication count. Compute twelve initial trace vectors with at most twelve extension-field products for the sequence and at most twelve 254-bit inversion powers. Project each by at most eleven base-field products. The three starting observations and their offsets, stride and inverse calculations use at most twenty extra binary powers per log. Each exact candidate verification requires at most two binary powers. Counting at most three final true verifications and fewer than one false comparison in expectation, and using at most \(508\) target products per binary power and 276 per target product, these setup, verification, and initialization costs are below \(3\cdot10^8\) base-field products. This includes the \(2\cdot10^6\) products for generating both representation maps and covers \(20(J+30)\) target products for correction and final accumulation and \(144(4(J+2)+12)\) field products for the basis conversions of every pairing output and the oracle encoding. Thus the entire expected base-field count is at most
\[
 (1+276/100000)(6C+3\cdot10^8)+828
    <6\left((1911/1000)\sqrt{(4012/5000)\sigma_+}+(3872/1000)\sqrt{g}\right),
\]
as follows. Put \(M=(4012/5000)\sigma_+\). The coefficient of \(\sqrt M\) in (13) is at most \((897/1000)(1162/1000)+861/1000\), by squaring the bounds on the two roots, and the coefficient of \(\sqrt g\) is at most \(8(14471/10000)/3\). Multiplying by \(1+276/100000\) gives bounds smaller than \(1910/1000\) and \(3872/1000\), respectively. All remaining constant terms are less than \(302000000\), whereas \(6\sqrt M/1000>302000000\) since \(\sqrt M>2^{50}\). The native setup bounds use \(J<20000\) as before. The guarded definition of search_spread makes the protected search tariff exactly the last quantity. The recovered anchor has root mean square at most \(\sigma_+\) and each recovered increment at most \(W/2\). Their sum of magnitudes has root mean square at most \(\sigma_++W\), below the amended search_spread by \(100g<\sigma_+<130g\) and \(\left[(20/37)((1911/1000)(895/1000)+(3872/1000)/12)\right]^2>11/10\). This proves exact bounded search and honest correctness for every valid coin tuple and every projection, as well as the stated expected field-product count. Group pairings and source operations are charged separately. Setup, encryption, the remaining decoder costs, and the actual sampler rank bounds follow the preceding sections.

## Amendment Ncmp

Retain \(\theta=31/(128g)\) for the universal Euclidean heavy-stack result. For the actual monitor let \(\theta_c=581/(10000g^2)\) and use
\[
 N_{\rm cmp}(u)=\bigl(uL/2+u(u+2)/8\bigr)
                 \frac{\theta_c+\varepsilon_f}{\theta+\varepsilon_f}.
\]
The denominator is positive. The protected product \(N_{\rm cmp}(u)(\theta+\varepsilon_f)\) is the actual ordinary slot count at the lower comparison cutoff plus the polynomial failure allowance per slot. A low-fiber comparison on this monitor has atom at most \(\theta_c\). Every good comparison above \(\theta_c\) has the classification proved in C7, including those with probabilities at most the larger raw-heavy cutoff. The universal Euclidean theorem at the raw cutoff and the broader good-mark argument are independent deductions. No sampler exception is charged.

### Coupled transcript and comparison count

Run initially with an independent uniform masked message \(h\), taking all random-oracle outputs other than the key exception independently. To recover the law for a fixed message \(m_b\), set the target's oracle response to \(h\oplus m_b\). Until that particular query, its answer excluded, the two transcripts are identical on common coins. Thus the event of a target query and the first preceding marked events may be measured on the uniform-mask run, which need not know whether a particular key-oracle query hits when producing its answers.

For this analysis maintain a formal table for each group. A formal entry denotes the exponent polynomial, with the factors and search coordinates of C7 and with independent symbols for new valid guessed labels. Reuse names for formally equal polynomials. For a new formal value, choose a uniformly unused, untested name of that group. For a previously unseen string used as an operand, if \(k'\) names have assigned valid entries and \(t'\) names are already known invalid, its probability of validity is
\[
 \frac{q-k'}{2^{\ell_{\mathsf{lab}}}-k'-t'} .
\]
If it is valid, introduce a new independent uniform field variable as a trial value. This follows from the uniform injection: on the remaining strings the image is a uniform subset of the requisite size, and the injection on those images is a uniform bijection to unused values. Labels previously tested invalid remain invalid. Keep the protected name authorization on target-group strings. Its initially eligible labels are the one received target ciphertext label and the target generator, and thereafter the outputs of answered addition, scalar multiplication, or pairing calls. Reject a name query on any other input label, even if already tested valid. On an authorized name query on \(x\), return the unordered pair of its already assigned label and the label of its inverse. Compute the latter by negating the formal expression and reuse a name for an existing formal inverse, or assign an unused name by the same injection rule. The inverse-only output does not become eligible until an ordinary arithmetic call returns it. In particular a name call creates at most one new entry and its inverse computation requires no extra guess variable. The formal simulation ignores the trial values when choosing answers, and uses the group formulas on symbolic operands. If the trial value collides with any already assigned value, mark a redraw and couple the actual oracle using an unused value as required. This couples correctly because the uniform trial conditional on avoiding those values is uniform on the remaining values. If there is no redraw and no distinct formal entries evaluate to the same field value, the real and symbolic oracles use identical names, validity outcomes and operation results. The assertion follows by induction at each assignment or validity test using the same injection law. The symbolic transcript, with its random-oracle answers, names, validity choices and adversary coins fixed, fixes the comparisons without constraining the private exponent coins, search draws, or guessed-value variables. This permits a union bound on that unstopped transcript, without conditioning on the absence of earlier polynomial coincidences. Actual and symbolic transcripts agree at least until the first marked event on their coupling.

At initialization, distinct same-group formal expressions remain nonidentical at every fixed search value. This is the source assertion in C7 and, for the initial target group, the two search-independent expressions. The probability of their first actual collision is at most \(\sum_{s}\binom{L_s}{2}\varepsilon_f\). A comparison of the key with an initial target entry is a nonzero search-independent polynomial difference: the generator is constant and the ciphertext's target item has the independently variable coefficient \(\alpha\). The extra \(L\varepsilon_f\) term also covers these. Identically equal received labels are assigned the same name and are not charged. The protected \(L_1,L_2,L_T\) are upper bounds on the counts of received labels here, since \(L_1\ge n_1+1,\ L_2\ge 2n_2+1\) and \(L_T=2\).

After initialization a guess-free comparison that depends on search values can only arise in the target group. At the \(j\)-th call its new result can be compared against at most \(L+j-1\) earlier received or result entries and the target. It can also be compared against a pure guessed variable. At most one pure guess can give a guess-free difference, since if two could, subtracting the differences gives the difference of two distinct independent guess variables. Thus there are at most \(L+j+1\) such charged comparisons for call \(j\). The sum is \(QL+Q(Q+3)/2\le(u/2)L+u(u+2)/8\) since \(u/2=Q+1\), with difference \(L+1\). For each guess-free formally different expression, if it is a fixed-search identity with guessing probability at most \(\theta_c\), that case occurs with probability at most \(581/(10000g^2)\) on the search law. A fixed-search identity with greater fiber mass is good. Its mark kernel and classification use the ordinary space \(V\), and its search fiber determines the mass. The extractor handles these good marks. Off any fixed-search identity, the actual coincidence probability is at most \(\varepsilon_f\) by C7. Thus the stated product bounds the charged portion, including a search-independent formal difference with no identity.

For an expression genuinely depending on guess variables, its nonlinear dependence in the target group has degree at most one in each guess from either source. A product of two distinct source-sector guesses, or a target guess, has constant coefficient. A single-source guess has as its coefficient an aggregate expression in the other source. If a surviving aggregate is formally nonzero, the fixed-search source assertion proves that it is nonzero as a private-coin polynomial for every fixed search vector. Consequently any genuinely guess-dependent difference is a nonzero polynomial at fixed searches in the private coins and actual independent uniform guess values. Its coincidence probability is at most \(\varepsilon_f\) by the degree bound. The same argument for one source group uses its linear dependence on guesses with constant coefficients. This accounts also for a redraw by comparing its fresh uniform guess variable to an older entry. There are at most \(L+3Q\) entries or tested strings from the generic operations, as a call can touch two operand names and a result. Hence counting all pairs and each comparison with the key is bounded by \(\binom{L+3u}{2}+L+3u\). Overcounting cross-group pairs only enlarges the bound. All cases involving actual equalities with a prior name or key are included. These arguments prove the full amended charged-mark estimate
\[
 \Pr[\text{charged first mark}]
 \le N_{\rm cmp}(u)(\theta+\varepsilon_f)
      +\left(\binom{L+3u}{2}+L+3u\right)\varepsilon_f .
\]

A first mark from a raw unused-string key guess requires that the target label is still unassigned. When it has been assigned, a query using an unused string cannot hit it. For each such query condition on the unstopped symbolic prefix, including the validity tests and assignments to that point, and on the evaluated exponents for which no prior group collision occurred. A remaining target value has a uniform name among untouched strings by the uniform injection, since fixing the evaluated exponents fixes only which field values are assigned and distinguishes no unused string. Ignore earlier key-query misses in this conditioning, because the uniform-mask symbolic answers do not test them. A name marked invalid cannot be the target. Count every \(Q_H\le2^\lambda\) query with the lower bound \(N_{\rm free}=2^{\ell_{\mathsf{lab}}}-L-3\cdot2^{\lambda+1}-1>0\) on untouched strings, giving probability at most \(Q_H/N_{\rm free}\) for a guessed first mark. This bound uses a prefix before any prior marked event and does not require that later operations never collide. Uniform random-oracle coupling adds no error.



### Ledger and extractability consequences

The target event with extractor failure is covered by first marks. A target query using an assigned label without a prior mark would require a formal expression for the key, which C7 excludes. Therefore every such event has an initial coincidence, a charged mark, a guessed-name mark, or a good mark. The first three probabilities are bounded above. Targets proves that the probability of a good first mark and extractor failure is at most \(2/q\), conditional on any marked run apart from independent extractor probes. The protected \((8u+8)\varepsilon_f\) term covers it since \(\varepsilon_f\ge1/q\). The \(Q_H/N_{\rm free}\) bound fits the protected label term, and the other original positive terms are not needed for a smaller sum. Thus \(f_b\le E(2Q+2)+s_b\), including any nonnegative value of the explicit reduction advantage. All comparisons and initial bounds apply for each fixed seed matrix.

The protected \(E(u)\) with this amended \(N_{\rm cmp}\) is quadratic with nonnegative coefficients: the denominator and \(N_{\rm free}\) are positive, \(L\ge1\), and the expanded binomial polynomial has nonnegative coefficients. If both P5 tests hold, then \(E(2Q+2)-(Q+1)/2^\lambda\) is convex and nonpositive at \(Q=0\) and \(Q=2^\lambda-1\). It is thus nonpositive throughout their interval. The original numerical side condition used the original comparison count. With the amended \(N_{\rm cmp}\), the coefficient of the comparison-slot count in \(E\) is \(\theta_c+\varepsilon_f\). The difference between \(u=2\) and \(u=2^{\lambda+1}\) strictly bounds \(\theta_c<2^{1-2\lambda}\) by the second P5 endpoint, because the slot-count difference including its linear part exceeds \(2^{2\lambda-1}\). The chosen \(\theta_c\) also satisfies this directly. The comparison, name, and witness-sketch arguments use the same adversary class and random-oracle probability space. 

For the bit experiment couple the two real messages with the common uniform \(h\) and all common random-oracle replies except at the target. Transcripts coincide up to its first query, so its probability \(p_T\) is the same for both messages, as are their answers and extractor decisions on runs without such a query. If \(f_b=\Pr[\mathsf{Tgt}\wedge\mathsf{Fail}\mid b]\), the correct-bit-and-failure contribution without a query is at most \((1-p_T)/2\), and the contribution with a query is at most \((f_0+f_1)/2\). Since \(p_T\ge(f_0+f_1)/2\), their sum is at most \(1/2+(f_0+f_1)/4\). Substitution of the bound below gives the same factor-one-half and extractability-error statements and the same allowed budgets. For budgets outside the stated theorem, the trivial error bound \(1/2\) remains. The generic degree and view assumptions of the replaced monitored-game calculations are exactly the ones proved in C7; the random-oracle and injection support, and the relation of those bounds to P5, are unchanged.

## Amendment native_z

For \(b_0=2^{4096}\), set \({\rm native\_z}=\sum_{i=0}^{11}z_i b_0^i\). The \(z_i\) are the twelve native generator coefficients displayed in search_spread, in that order. They are fixed decimal integers between zero and \(p-1\). This packs the integer polynomial \(z(W)\) at \(b_0\) without changing its coefficients. In this certificate \({\rm native\_z}\) denotes the packed integer, while \(z\) in the field proof denotes its residue class.

## Amendment native_mod

Set \(M_0={\rm native\_mod}=b_0^{12}-18b_0^6+82\). This is the native monic modulus \(M(W)=W^{12}-18W^6+82\) evaluated at \(b_0\). It is between \(b_0^{12}/2\) and \(b_0^{12}\): the subtracted term has magnitude at most \(18b_0^6\), which is below \(b_0^{12}/2\), and \(18b_0^6>82\). Evaluating a polynomial at \(b_0\) commutes with reduction modulo \(M(W)\) followed by reduction modulo \(M_0\), because the difference is a polynomial multiple of \(M(W)\).

## Amendment native_eval

Define \({\rm native\_eval}\) to be the least nonnegative residue modulo \(M_0\) of
\[
 A({\rm native\_z})+\rho_0 B({\rm native\_z})+\lfloor M_0/2\rfloor,
\]
where \(A,B,\rho_0\) are the explicit quantities in search_spread. In the expression for each polynomial \(P=A,B\), its low block is \(\sum_{j=0}^6 P_j z^j\), and its high block is \((z^6\bmod M_0)(\sum_{j=7}^{12}P_jz^{j-6}\bmod M_0)\), with \(z={\rm native\_z}\). Their sum agrees with \(P(z)\) modulo \(M_0\) by distributivity. This is an arithmetic split only, so it does not change the coefficient lists being checked.

Let \(R(W)\) be the remainder of \(A(z(W))+\rho_0 B(z(W))\) on monic division by \(M(W)\) over the integers. The absolute coefficient sum of \(z(W)\) is below \(12p<2^{258}\), and each of the two polynomial lists has absolute coefficient sum below \(2^8\). Hence the absolute coefficient sum before division is less than \(2^{264}(2^{258})^{12}=2^{3360}\). Its degree is at most \(132\). A reduction of one monomial of degree \(j\ge12\) replaces it by two monomials \(18W^{j-6}-82W^{j-12}\), increasing the total absolute contribution by at most \(100\). The longest chain of reductions from any original monomial has at most \(\lceil(132-11)/6\rceil=21\) steps. Triangle inequality over all the descendants bounds the final absolute coefficient sum by \(2^{3360}\,100^{21}<2^{3510}\). It follows that \(|R(b_0)|<2^{3510}b_0^{11}<b_0^{12}/4<M_0/2\). In particular it lies in the centered integer residue interval. The identity modulo \(M_0\) from native_mod now gives
\[
 {\rm native\_eval}-\lfloor M_0/2\rfloor=R(b_0).
\]

## Amendment native_digit

Write \(c_i=[W^i]R(W)\). For each checked index \(i=0,\ldots,11\) the function evaluates
\[
 {\rm native\_digit}(i)=
 \left(\left[\left\lfloor\frac{{\rm native\_eval}-\lfloor M_0/2\rfloor+
                 \lfloor b_0^i/2\rfloor}{b_0^i}\right\rfloor+
                 \frac{b_0}{2}\right]_{b_0}-\frac{b_0}{2}\right)\bmod p ,
\]
where \([\,\cdot\,]_{b_0}\) is the least nonnegative remainder. Each \(|c_i|<b_0/2\) by the coefficient sum bound of native_eval. For \(i>0\) write \(R(b_0)=b_0^i(c_i+b_0 h_i)+U_i\), where \(U_i=\sum_{j<i}c_j b_0^j\). The earlier absolute coefficient sum gives
\[
 |U_i|\le b_0^{i-1}\sum_{j<i}|c_j| < 2^{3510} b_0^{i-1}<b_0^i/2
\]
because \(b_0=2^{4096}\). Thus \((U_i+b_0^i/2)/b_0^i\) belongs to \((0,1)\) and flooring removes it. The integer remaining inside the centered reduction is \(c_i+b_0h_i\). The same equation for \(i=0\) holds directly. Subtracting \(b_0/2\) after the displayed centered reduction recovers \(c_i\), so the function returns \(c_i\bmod p\).

In this evaluation the signed bit lengths of the twelve recovered digits before their reduction modulo \(p\), with sign preceding the bit length, are
\[
 (-3121, -3121, -3120, -3120, -3119, -3119, +3118, +3118, +3117, +3117, +3116, +3116).
\]
The final twelve residues are \((0,0,0,0,0,0,0,0,0,0,0,0)\); C7 checks each equality against this definition. The degree bounds prove that no coefficient can disappear into a carry or into the packed modulus. Therefore \(R(W)\equiv0\bmod p\) coefficient by coefficient, and \(A(z)+\rho_0B(z)=0\) in the native quotient. As \(2\ne0\bmod p\), this is \(F(z)=0\). This establishes the certified isomorphism and both decoding maps used by the efficiency and correctness arguments in search_spread and Targets. The new definitions serve only this arithmetic certificate. They do not participate in a generic-group or oracle assumption.

## Targets

Fix an admissible parameter set, the protected external statement and all valid evaluation points, either bit and its message, and any adversary in the stated experiment with \(Q<2^\lambda\) group calls and at most \(2^\lambda\) queries to each oracle. The encryption algorithms, target slots, coefficient maps, and exact decoder have been specified above independently of the scored subgroup choice.

### Correctness with error \(2/q\)

For each exterior witness compute its binary completion once, and combine it with any of the 16 tag assignments. These are internal witnesses by D. The key-zero vertices selected in n1 always exist. The two auxiliary directions are neither equal nor opposite, after which the three key-zero corners jointly exclude at most three of the four auxiliary choices. Use the same remaining auxiliary choice at all four primary corners. Each centered search stops and returns its unique centered scalar by search_spread. Summing the uncentered anchor and tag increments recovers the exact raw target mask. Substituting into the cell equation of C7 yields the nonzero key \([\kappa]_T\) at key corner \(11\), including when the last left sum is zero. This proves correctness for every valid coin tuple. The actual key weight is the emitted constant one, so the weight-zero and failure events are both empty. In particular the failure probability is zero and hence at most \(2/q\), with the same key oracle and masked-message decoding as in the protected statement.

### Extraction, reductions and complexity

Use three independent uniform column vectors \(b^{(1)},b^{(2)},b^{(3)}\) on the ordinary coordinate space. They are independent of all simulator, seed and adversary coins. For each G1 record, store its formal coefficient vector on the ordinary \(L_i\) list. For each G2 record, store the three dot products of its coefficients on the ordinary \(R_i\) list with those column vectors. Other received operands, including powers, corrections, the step generator and the target item, start with zero records. Guessed operand variables have zero record. Use the same linear operations as their group expressions. A pairing gives the three products of the left vector and the three stored right scalars; their columns are the sketches of the outer-product matrix for that expression. Thus any target record obtained by additions, scalings or pairs has the three vectors \(Wb^{(j)}\). A name inverse negates the original record, giving the same invariant. Store initial one-hot vectors by index, materializing on first use.

At each computed target result test its own record and the difference with a retained record for a reused label. Also test received target records, which are zero, and name-inverse records on assignment. For this mode the test inspects the three columns separately: normalize any column with nonzero homogeneous entry to that coordinate one, then verify the Boolean bits and the exterior system on the first \(N+1\) coordinates. Return the exterior witness only after these checks. Otherwise continue and eventually output \(\bot\). Initial and subsequent choices make a deterministic algorithm once the probes are fixed. It always returns a witness or \(\bot\) and does not inspect RO queries or the adversary's output.

Before a first mark all formally equal target expressions have the same matrix \(W\). Indeed their formal difference has zero search view by C7, implying zero \(W\), and setting guessed symbols to zero preserves formal equality. Formally equal source records likewise agree after guessed symbols are zero, because the ordinary left and right polynomial lists have independent coefficients in their own distinguished scale sectors, by the span in D and the shared amplitude if needed. Thus by induction the retained record and the newly evaluated expression have their correct formal sketches until the first marked comparison. At a good difference mark the guess-free difference is exactly the expression whose \(W\) is being tested, including the case of a previous pure guess with the zero record. At a good key mark the record that obtained the key label is already tested, because all assigned records are tested at their creation and an initial one cannot have nonzero \(W\). This proves the amended record and first-mark test implications. If the extraction algorithm ever finds an earlier witness, that only reduces its failure probability.

For any nonzero ordinary usable stack passing the exterior tests and having a kernel-free relative row space of dimension at most three, C7 gives \(W=\lambda_0 ww^\top\) with \(\lambda_0\ne0\) and a normalized Boolean witness \(w\), so \(Wb^{(j)}=\lambda_0 w(w^\top b^{(j)})\). The three scalar products are independent uniform elements, since \(w\ne0\). All are zero with probability \(q^{-3}<2/q\); every nonzero column normalizes to \(w\) and passes. The same argument applies to every actual good mark, by the rank-one result in C7. Conditioning on a marked run fixes \(W\) independently of extractor probes. Hence \(\Pr[\text{good first mark}\wedge\mathsf{Fail}]\le2/q\). Each update and normalization uses \(O(N+7080)\) scalar operations and a test uses \(O(N+|S|)\). Lazy initialization takes \(O(L+N)\), giving the protected extractor complexity upper bound \(O((Q+1)(nN+|S|)+L)\).

For the full relative B.16(c) test on an arbitrary nonzero usable stack of dimension at most three with a kernel-free row space, the classification in C7 gives a single normalized witness and proportional cells, at least one nonzero. Independent probes for each cell give independent uniform scalars on the witness line after summation across cells, because conditioning on all probes but a coordinate of one nonzero cell leaves a nonzero coefficient of the remaining coordinate. For probes uniform over \(K\) the failure probability is \((q^2)^{-3}\). For ordinary base-field cells and base-field probes it is \(q^{-3}\) by the same argument. Hence the prescribed \(2/q\) bound holds for the full relative kernel-free domain and for the actual scalar implementation.

For bit \(b\) receive the uniform scalar challenge of width \(N+7080\), sample a seed, and program its live block with the corresponding challenge entries, as in ell. Draw remaining seed answers and both ROs lazily with their exact laws. Generate the ciphertext for \(m_b\), run the adversary once and ignore its output. The distributions exactly match the experiment because all programmed responses are jointly uniform and private coins, queries and repeated addresses have their stated joint law. The actual group oracle including name authorization and inverse output is implemented by the lazy injection of Ncmp. Use independent trial points for private monitoring and recovery and no access to the adversary's RO-query transcript.

For detection, run the private evaluated record updates with guessed symbols set to zero. At a reused target result test the computed value against the stored value. Also take the record for the key label if it occurs. Until the first marked expression, formal records remain equal wherever reused, so no spurious private inequality can precede the first mark. A first difference mark is defined only for a guess-free and formally unequal difference. Its record difference is therefore a nonzero polynomial, including when the mark is charged, and evaluates to zero at a private point with probability at most \(\varepsilon_f\) by the complete degree bound with independent uniform formal search coordinates. A first key mark with an expression has that expression in the key-label record by the same record invariant, with no detection error. Thus for every run whose first mark has an expression, at least one of the two attempted records is the required expression except with probability at most \(\varepsilon_f\). Redraw, guess-dependent collision, and raw name guess marks have no expression, and their probabilities are charged in Ncmp.

At a good mark, the coefficient vector \(f=h v\) has \(h\) a nonzero polynomial and \(v\) spanning its common row space. Differentiating its target exponent in the formal search vector gives the gradient \((\delta s h)v\). At an independent private evaluation point, \(h\) is nonzero except with probability at most \(\varepsilon_f\) by the same degree argument (or by applying the bound to a fixed nonzero coordinate \(f_i\)). The scalar factors \(\delta,s\) are nonzero, so the gradient spans the ordinary space \(V\), and its \(K\)-span is the full relative row space. This is the recovery statement for the altered view. Compute the gradient by reverse accumulation of the saved scalar operations: for a product \(xy\) a derivative weight \(a\) contributes \(ay,ax\) to the inputs, and additions, known scalar multiplications and negation have their linear rules. Each forward and backward pass costs a constant number of operations per answered call, with independent evaluation of the input arrays and accumulation for ordinary coordinates outside the call cost. Use one common independent recovery point for the at most two candidate expressions. The claimed failure bound applies to the required expression at that same point. If the span intersects the kernel of the actual form nontrivially, select a nonzero vector in the intersection by linear algebra and try the radius-two lift. Before returning a putative solution, verify \(A\hat x=0\bmod q\) and its nonzero Euclidean norm at most two. Thus every nonfailure output is sound for the declared, programmed coefficient challenge.

This explicit reduction has success probability \(s_b\). At any good first mark the ordinary space is \(\mathbb F_q w\) for a normalized Boolean witness with \(w_0=1\). The constant coefficient of \(Z(w)/J=1+T\langle a,w\rangle\) is one, so \(Z(w)\ne0\). For each nonzero \(c\in K\), relative linearity then gives \(Z(cw)=cZ(w)\ne0\). A good kernel first mark is impossible for every programmed seed matrix. In particular the original good-kernel charge of B.14(d) holds, since its left side is zero and its right side is nonnegative. The good no-kernel first marks obey the stated witness-failure bound. The recognition, recovery, law, and soundness statements use the same actual M1 instance. No other security assumption is used.

For the finite reduction bound use
\[
 t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT},\qquad
 C_R=8I+3L+2C_{\rm post}+C_{\rm set}+C_{\rm desc}.
\]
Here \(I\) is the fixed work of preparing initial values at one evaluation point, \(C_{\rm post}\) is fixed preparation and processing of one trial's gradient apart from the expression pass and lift, and \(C_{\rm set},C_{\rm desc}\) cover fixed setup and description. The implementation below uses the reduction's unit-operation model with table access, bounded uniform sampling, comparisons, register writes and field operations. It bounds its overhead on each execution.

Keep three append-only tables per group. One records classified strings with their actual values or invalid status, one maps assigned exponent values to strings, and one maps strings with expression records to their first record. An independent append-only membership table stores the target name eligibility flags. Use the unit uniform sample from the complement of a table's keys for an unused value or string. The usual conditional injection law uses the numbers of unclassified strings and unassigned exponents, maintained in two integer counters.

A fresh ordinary operand takes a status lookup, one bounded uniform integer draw and one comparison to decide validity. On validity sample an exponent from the complement of the assigned-exponent table, insert the status and reverse exponent entries, and update both counters. Rejection only inserts the invalid status and decrements the unclassified-string count. Classify both ordinary operands even if one causes rejection. An answered call gives a guessed operand its zero expression record if no record exists. For each operand allow at most sixteen unit operations including all of these actions and field or register reads and writes. Ineligible target names are rejected by the separate membership test. An eligible target name uses the same result routine for negation and returns the unordered pair. An inverse-only output never inserts in the eligibility table. An ordinary result inserts its flag if the group is the target, even if its label was already assigned.

A result computation reads up to two actual and two private operand values, uses up to three arithmetic operations at each pair of values, and looks up the resulting actual exponent. A fresh exponent gets one uniform unused string and two insertions, followed by two counter updates. Allow six writes to log the gate and up to eight further actions for access to the first private record, the differing-value comparison and first-pair pointer, recording the expression if absent, updating the log index, eligibility and output. This is at most \(4+6+1+1+2+2+6+8=30\) operations. Allow seven more for any name-pair output or conditional branches. Inserting a record for a known label leaves the first value intact. Before the call loop, look up the true target exponent in the actual exponent table. If it was assigned while preparing the initial labels, reuse the existing label, record and eligibility. Otherwise sample its uniform hidden label and insert the status and exponent entries without either a monitor record or eligibility. Initialize its random-oracle response together with the masked message. This presamples a single injection value without exposing its label. A fresh key-oracle answer uses one lookup, sample and insertion. A fresh seed-oracle answer uses one lookup, \(d_R\) independent coordinate samples and insertion in the law of ell. Repeated entries take the lookup alone. This gives \((d_R+5)Q_H\) separately.

For the common recovery point, evaluate the saved expression log forward, using at most three arithmetic or register operations per gate for the evaluated value. At each of the at most two reverse passes, zero every adjoint once. The two predecessor contributions each use at most a product with a derivative coefficient and an accumulation, with one further multiplication when directly contributing to a derivative leaf \(R_i\). Guessed inputs and other leaves have zero derivative. Addition, known scalar multiplication, inverse and pairing have the usual constant derivative rules on the logged values. The \(R_i\) leaf has derivative \(\delta s e_i\), so no dense leaf work occurs inside either pass. Direct indexed references access the saved operand values and adjoints. Charge up to three additional register actions in each reverse pass for reading its indexed record and loop bookkeeping. This gives at most \(3+2(1+6+3)=23\) operations per call for both trials. The overall variable call count is bounded by \(2\cdot16+37+23+12=104\le148\), allowing a separate twelve for all control actions, call dispatch, known statuses and index updates. When the target required a new reserved label, that label initially has no expression record or name eligibility. Its first observation as a valid guessed operand creates the usual zero record when used. Its first appearance as a result with no record is handled by the same record insertion as any new result. Later reuse always respects its retained expression and eligibility flag. The incoming calls, responses and operation logs fit the same per-call budget whether the oracle answers or rejects.

Initial scalar values for the true run, detection point and common recovery point take at most three copies of \(I\). Initialization of label tables takes the indicated \(3L\) record allowance plus fixed work in \(C_{\rm set}\). Evaluating each QAP and correction list directly gives \(I=O((N+n)D)\). Fixed initialization includes the actual live programmed coefficient row, ordinary and sparse exponent setup and mask-message preparation, and does not materialize inactive zero challenge inputs. Descriptions have \(O((N+n)D+\mu)\) processing time. Testing the base-field part of a relative kernel, selecting a kernel vector by fixed-size relative linear algebra, and normalizing a candidate cost at most fixed polynomial work in \(D,\log q\) per trial. The reduction may first solve \(v_0=\langle a,v\rangle=0\) in its recovered ordinary span, for which coordinates are base-field valued after normalization. If a relative kernel line is selected directly, test for a base-field representative by the coordinate ratios of msis_bound. Only one line per trial is lifted. For the only needed recovery guarantee on good runs the relative row space has rank one, so neither choice has a kernel. The fixed postprocessing accordingly fits \(C_{\rm post}=O((N+n)D)\) scalar work apart from lifting and polynomial bit arithmetic in \(\log q\); the number of recovered gradients is fixed. Two lifts and verification suffice. This proves the displayed finite bound and hence \(t+O(Q+d_RQ_H+\mu)+\operatorname{poly}(D,\log q)\), using the same three outside-guard conventions as C7.

By Ncmp and the independent witness-sketch bound, for both bits
\[
 \Pr[\mathsf{Tgt}\wedge\mathsf{Fail}\mid b]\le E(2Q+2)+s_b
       \le (Q+1)/2^\lambda+s_b .
\]
The factor-one-half argument there gives the same bit experiment conclusion and the same extractability-error statement. These use the protected generic bilinear group and random-oracle models, the same external Boolean relation, and the original query budgets. Correctness with zero error was proved above for every valid evaluation layout and coin tuple. The hardness rule M1 prices precisely the uniform live-block challenge and Euclidean norm used by the reductions. All numeric changes in the declaration are the quantities and guards proved in their respective sections.

