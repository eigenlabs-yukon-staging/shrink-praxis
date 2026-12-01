# One source array per group with seeded high-distance moment shifts

Fix the protected field, the protected Boolean quadratic system \(S\), and the admissible parameters checked by the arithmetic model. Set \(N'=N+6974\) and \(L_0'=N'+1=N+6975\). The internal variables are the exterior variables, 6970 completion bits, and four Boolean tags. Index zero is the homogeneous unit. All proofs below use the protected generic bilinear group and random-oracle experiments. Brackets indicate group elements by exponent in a fixed generator.

## Amendment D

Set \(M_s=2^{20}\) and \(D=N+6976+\nu n_{\mathsf c}+2M_s=N+6976+\nu n_{\mathsf c}+2097152\). Choose the \(N'+1\) distinct Booleanity points \(d_0,\ldots,d_{N'}\) and a distinct key point \(\rho\). Choose \(n_{\mathsf c}\) disjoint cosets of order \(\nu\) for the exterior constraints and one further coset \(\mathcal K_s\) of order \(2M_s\) for the ordered bilinear test below. All these points are disjoint. The scored placement uses the order-\(2^{23}\) subgroup. It exists because \(2^{28}\mid q-1\), and \(D=5961037<2^{23}\). The extra coset is a union of order-\(\nu\) cosets since \(\nu\mid2M_s\). Thus the remaining subgroup slots can hold all the small cosets and singleton points. The following identities also hold for any admissible placement with these disjointness conditions.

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

Require \(d_R=k=1\), the fixed \(N,\nu,n_{\mathsf c}\) of the parameter file, integral \(0\le{\rm unused\_cols}\le35000000000\), and \(m={\rm matrix\_coeffs}\ge34000000000\). The coefficient ring is \(\mathbb Z[Y]/(Y+1)=\mathbb Z\) in its unit basis, with scalar reduction. The live packing and exact uniform seed programming are in ell and msis_cols. The padded coefficient coordinates are included in the protected scalar allowance. The sampler reads only its explicitly reserved indices among the padded tail of the seed oracle. No extra row coordinates enter the coefficient challenge. All seed responses are independent uniform scalars at new indices.

For encryption at \(\tau\) form all \(D\) Lagrange weights by prefix and suffix products of the point factors and the stored reciprocal derivatives, at at most \(4D\) products. Their prefixes give \(Z_0,Z_e,Z_s,Z_*\) with a declared domain order that puts each block together, or with four more product trains. At external points the system data stores the normalized \(A(p),B(p)\) from D. Accumulate all their coefficient contributions with one multiplication per nonzero point coefficient, the \(S_{\rm nz}\) task priced by the protected \(2^{30}\) reference allowance. This is the same scheduled multiplication for an arbitrary allowed pair of linear forms as for a sparse form. The fixed normalizations are done in the system encoding before instance encryption. Singletons and the extra homogeneous right-hand-side coordinates incur \(O(D+N)\) further work. For every allowed external system, the coefficient contribution takes \(O(|S|)\), separate from the fixed-mode guarded cost for the reference input.

On the symmetry coset let \(x_j=c\omega^j\) be the ordered square values, \(\omega\) of order \(M_s\). One arm contributes the coefficient sums \(\sum_j u_j x_j^i\) and the other contributes derivative sums \(i\sum_j w_j x_j^{i-1}\). Here \(u_j,w_j\) are the appropriate Lagrange weights times the stored \(Z_0Z_e\) for the left and just the Lagrange weights for the right, with the signs of D. Compute each sequence by a length-\(M_s\) transform of the appropriate weight list, followed by multiplication by stored \(c^i\) or \(i c^{i-1}\). There are four transforms and at most \(10M_s\) other products for these contributions. This directly generates all coordinate sums without traversing the dense coefficient vectors.

The remaining exponent work samples the shared auxiliary amplitude as in C7, evaluates the two point perturbations and the additive seed offset per right entry, and forms the correction and power lists. The separately seeded sampler coefficients and their integer completion offsets are derived as in Bsearch. Applying all 205 shifts by a direct scalar product at every coordinate costs at most \(205(N+6975)<82\cdot10^6\) products, included in the finite bound. Integer table projections, offsets, and their binary encodings use only integer arithmetic. Individually powering each needed \(\tau\) exponent, and forming the inverse scales by binary powering, takes at most \(508(2J+2\Delta+D/\nu+20)\) products. The target scalar powers use at most 1016 target multiplications, at most 276 products each by search_spread, together with at most two fixed representation conversions. Charging \(20D+20(N+6975+J+\Delta)+4T(M_s)+10M_s+82000000\) for all other linear arithmetic, this is below \(8\cdot10^9<3m\) in the guarded mode: \(D<2^{23}\), \(\Delta\le D=5961037\), \(J<20000\) by P1 and \(\Delta\ge\nu\), and \(T(M_s)=10485760\). Thus the cost is within the priced coefficient traversal plus \(3m\). Form every actual group element by one scalar multiplication of the corresponding generator, with one target element, the fixed seed, and the masked message. Its exact count and the full decoder bound are in n1, n2 and the operation amendments.

## Amendment ell

Set \(\ell=N+6975+{\rm unused\_cols}\). Interpret the live coefficient input as one vector in \(\mathbb F_q^{N+6975}\) with each position copied exactly once, including its homogeneous coordinate. Remaining \(\ell-(N+6975)\) positions are zero. At the selected seed, \(H_{\mathsf{seed}}\) gives independent uniform scalars at the original column-index interface. The live block is called \(a\). The packing commutes with modular reduction and preserves the Euclidean and maximum coefficient norms and nonzeroness by coordinate equality. The enlarged coefficient dimension is included in C5. The actual programmed challenge dimension is specified in msis_cols.

## Amendment msis_cols

The challenge width is \(N+6975\). It programs exactly the live block of \(H_{\mathsf{seed}}\) at the selected seed. The next \(205N\) distinct indices are reserved for the sampler matrix and are independent lazy draws, as are all other answers. The total number of these coefficient and sampler entries is at most the protected seed width by C5. Thus uniform challenge entries create the same oracle and seed law as encryption, including at repeated accesses. The reduction in Targets uses the same challenge for any norm and kernel test, with rank one because \(k=d_R=1\).

## Amendment msis_bound

Set the Euclidean search radius to \(2\). Write \(K=\mathbb F_q[T]/(T^2-5)\) and \(L=K[J]/(J^2-T)\), with both extensions justified in C6. The ordinary comparison matrices have scalar entries in \(\mathbb F_q\). For the field-stack interface extend their row spans to \(K\) and use the \(K\)-linear form \(Z(v)=J(v_0+T\langle a,v\rangle)\) on \(K^{N+6975}\). For this interface a kernel vector is a nonzero row-space vector over \(K\) with \(Z(v)=0\). If a nonzero integer vector \(x\) reduces to a nonzero \(K\)-scalar multiple of such a kernel vector, then \(x\bmod q\) is base-field valued and \(Z(x\bmod q)=0\). Its two base-field coefficients in \(1,T\), before multiplication by \(J\), give separately \(x_0=0\) and \(A x=0\bmod q\). Thus every short multiple gives the nonzero challenge solution with the same Euclidean and infinity norms. This is a statement about every kernel vector and every valid short multiple in the revised domain.

For lifting an individual \(K\)-line, divide by one nonzero coordinate; the line has a nonzero \(\mathbb F_q\)-vector exactly when all normalized coordinates lie in the base field. Indeed a base-field representative would have these same coordinate ratios. In that case this normalized vector determines all base-field representatives, up to scalar in \(\mathbb F_q^*\), and one applies the radius-two procedure below. Otherwise the line has no integer short multiple. The ordinary row-space dimensions of matrices with base-field entries are unchanged by extension, because the nonzero minors are unchanged. The guessing fiber is still the original one over \(\mathbb F_q\); extension does not change the probability of any event.

For polynomial-time Euclidean lifting at radius two, choose any nonzero residue coordinate \(j\) of the kernel vector. A possible solution has at that coordinate an integer in \(\{-2,-1,1,2\}\), since the solution is a nonzero modular scalar multiple and \(2<q/2\). For each of these four possibilities solve the scalar using the inverse coordinate, center every other residue in \((-q/2,q/2)\), and check the positive squared norm is at most four. This enumerates all valid possibilities, costs \(O(N)\) field operations plus a single inversion and bit arithmetic polynomial in \(\log q\), and returns the stated solution or failure.

The reference infinity-bounded result holds with the original norm. For every nonzero ordinary kernel vector \(v\) and every integer \(\beta\)-short lift on its line, \(x_0=0\) and \(\langle a,x\rangle=0\) by the two coefficients of \(Z\). The original infinity norm is unchanged by the identity packing and is at most \(\beta\). This proves the general infinity-norm conversion for the reference radius, including abstract heavy stacks and all kernel vectors that arise from them. The reference lifting theorem (Lemma B.9) takes \(q,\beta,v\) with \(v_0=0\), has hypotheses \(2\beta<q\) and \(24\beta^4<q^3\) still checked by I6 and P4, and enumerates exactly the same infinity-bounded multiples. Its proof and algorithm keep all of their inputs and norm tests.

The infinity existence statement applies to every abstract heavy ordinary stack, on every sampler matrix and seed. Write each nonhomogeneous draw or diamond of width \(j g\), for \(j=1,6,30\) as appropriate, as a width-\(g\) uniform draw plus an independent uniform offset in \(\{0,g,\ldots,(j-1)g\}\). All offsets are even, so the floor of the half sum in the zeroth coordinate splits additively. The reference homogeneous offset is \(\lceil(N+6974)(g+1)/2\rceil\); draw width offsets and the difference from the actual homogeneous offset belong to the separate translate. The actual field mask is consequently the sum of the centered width-\(g\) reference law and an independent translate, also including the moment shifts. A fiber mass of the shifted law is the average of translated reference fiber masses and is bounded by their maximum. A nonzero ordinary kernel \(v\) in a heavy stack has scalar mass above \(\theta\), since the stack's maximum fiber lies in a fiber of \(v^\top r\). Its zeroth coordinate is zero. The unchanged one-vector integer inverse theorem (Lemma B.7) applies to the centered single-width reference law, in dimension \(N+6974\) beyond the homogeneous coordinate. I1, I2, I4 and I6 are independent of this dimension. C7 checks the substituted I3 and I5 inequalities for it. This theorem concerns only the stated single-width law and the original infinity bound, both of which are kept in this application; it yields the reference \(\beta\)-short lift. For the rank conclusion the universal pivot bound gives \(g^{-3}<\theta\) for rank at least three, so every abstract heavy ordinary stack has rank at most two. These arguments establish the heavy-stack rank, infinity existence and infinity conversion as mathematical statements on the full ordinary domain.

## Amendment msis_norm

The priced norm is mode 2, Euclidean, at radius two. Its reduction uses a Euclidean short multiple, defined as an integer \(x\) reducing to a nonzero scalar multiple of a kernel vector and satisfying \(0<\sum_i x_i^2\le4\). For every such multiple of every ordinary or relative kernel vector, the independent coefficients of \(Z\) give the exact equation \(A x=0\bmod q\), and the coefficient map preserves the squared Euclidean norm by coordinate identity. Thus every such multiple is a solution of the actual challenge directly. The construction in msis_bound finds one if one exists. This gives the full conversion for the changed norm, without a rank restriction.

The reference infinity-radius implication and the actual Euclidean conversion are separate statements. An arbitrary reference \(\beta\)-short multiple is not used as a Euclidean output. For the reduction with the changed instance, a nonexceptional good mark has rank one and its normalized generator has homogeneous coordinate one, by C7. Its relative line therefore has no nonzero kernel. The sampler exception is charged at initialization. Thus every good kernel event is impossible for this reduction. Targets proves law, soundness, detection and recovery for the reduction. The good first mark with a kernel has probability zero. The reduction can still output a verified Euclidean solution on another path. The extraction bound uses no implication from the reference infinity norm to the costed Euclidean norm.

## Amendment C6

Require \(n=2\) and \(n\mid(q^2-1)\). There are two relative field slots over \(K\) in \(L\). The scalar of the bilinear group and each physical ciphertext cell is still \(\mathbb F_q\). Since \(q\equiv2\pmod5\), quadratic reciprocity gives that 5 is a nonsquare in \(\mathbb F_q\). Since \(q\equiv1\pmod4\), \(-5\) is also a nonsquare. The norm of \(T\) from \(K\) is \(-5\), so \(T\) is a nonsquare in \(K\) and the second quadratic extension is a field. Its relative Frobenius \(\sigma(x)=x^{q^2}\) fixes \(K\), sends \(J\) to \(-J\), and has square the identity. The two coordinates in the basis \((1,J)\) of the form \(Z(v)\) are zero and \(v_0+T\langle a,v\rangle\). Its random scalar input still comes from the exact programmed seed row. The mask exponent uses the base-field coefficient \(\langle a,v\rangle\), while the kernel and tied classification use the relative row space. These are the actual components used below.

For an assignment \(w\) take the relative honest U and V weights to be \(Z(w)^2\) and \(Z(w)\sigma(Z(w))=-Z(w)^2\). These lie in \(K\) and are nonzero because \(w_0=1\). Divide both by \(Z(w)^2\) when moving between the honest relative representation and the normalized ordinary stack in the implementation. This produces the honest normalized stack \((ww^\top,0,-ww^\top)\). The actual key weight is the scalar one, as verified in C7 and n1. The single field tower here is for the relative formal stack and kernel equations. The separately described BN254 target-field arithmetic in search_spread works over its native base prime \(p\).

## Amendment C7

Require the exact power inequalities \(N^{107}<2^{1417}107!\) and \(65535^{99}>2^{1583}\) used below, and require \(K_1=K_2=1,\ n=2,\ \lambda=100,\ g=139506\cdot2^{80},\ \theta=354/(10000g^2)\). There is one ordinary bilinear cell, with emitted key weight one. The actual view below replaces the old symmetric stack by an ordered bilinear matrix and a coefficient row space from the centered search mask. The actual correctness weight and post-search normalization are given here and in Targets. The independent proof of the view covers all identities, not only those of high probability.

For the reference inverse step the guard also checks
\[
 \Lambda_1\ge 2\sqrt3\,R_{\rm tr}\sqrt{N+6974},\qquad
 \Lambda_2\ge 27\sqrt2\,\pi R_{\rm tr}^2 (N+6974),\qquad
 \Lambda_3\ge 144\sqrt2\,\pi R_{\rm tr}^3 (N+6974)\sqrt{N+6974}.
\]
For \(T'=R_{\rm tr} g\sqrt{(N+6974)/3}\), it checks \(H_1 T'<q\), \(4H_2(T')^2<q\), and \(54H_3(T')^3<q\). These are exactly the dimension-dependent I3 and I5 hypotheses. The reference infinity lemma keeps its original sampler and statement.

The C7 guard also checks the field certificate in search_spread. It fixes the BN254 base-prime residue modulo 35, the square root of \(-35\), the two embedding-order modular powers, and the packed integer polynomial identities. These are checked arithmetic predicates. Their algebraic implications for the actual target field and the native loop are proved in search_spread.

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

For any guess-free formal expression \(F\), write \(f_i\) for the aggregate G1 coefficient polynomial paired with \(R_i\). It is a linear combination of G1 exponents independent of \(s,\delta,\alpha\) and the search vector. All dependence of \(F-\chi\kappa\) on that vector is exactly \(\delta s\sum_i f_i r_i\). For each distinct monomial appearing in \(f=(f_i)\), take the vector of its coefficients. Let \(V\) be their span in \(\mathbb F_q^{N+6975}\). This is the ordinary recorded row space and the mark stack kernel space. Once one fixed-search identity holds, every replacement of the search vector in the same affine fiber for these coefficient rows preserves it. Conversely any other fixed-search identity at the same target multiple must lie in that fiber by the displayed dependence. The step-generator and seed offsets are fixed in this comparison. In particular \(V=0\) if and only if the identity holds formally across all search values. This proves both directions of the amended locus statement.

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

The pivot bound applies to every stack, and the nonexceptional Fourier bound gives atom at most \(\theta=354/(10000g^2)\) for every rank at least two. This is the one threshold used both in the definition of a heavy stack and by the comparison monitor. On a nonexceptional seed, a guess-free, formally different comparison that is an identity after fixing the search mask gives a good mark exactly when its coefficient row space is heavy. Its nonzero rank is then one. On an exceptional matrix the monitor makes the initial charged mark. All these tests refer to the same probabilities at the fixed public seed and live row.

For such a rank-one fixed-search identity write \(f_i=h\,v_i\) with \(v\ne0\) and \(h\) a polynomial, since every coefficient row is proportional to \(v\). Consider the \(\delta\) sector with \(\pi\)-degree zero and \(s=0\). Its terms paired with \(R_i\) come from the G1 generator or one of the three power scales. All corrections and the key terms contain \(\pi\), and the step-generator terms vanish at this specialization. Separately for each generator or power-scale degree, the equation is \(h_0(\tau)B(\tau)^\top v=0\). No other factors occur because there are no other G2 bases without \(\pi,s\) and with \(\delta\). The second factor is a nonzero polynomial by the independent \(B_i\) of D. Therefore every \(h_0\) is zero. Thus the aggregate \(f\) has only its \(\pi\) part from the \(L_i\). In particular \(W\ne0\), because otherwise this whole part would also vanish. Its row space is contained in the rank-one space \(V\), so \(W\) has rank one and has row space \(V\). The Wronskian part of D makes it symmetric and the remaining tests give a normalized Boolean witness spanning \(V\). This exhausts the good cases. In particular \(w_0=1\) implies \(Z(cw)\ne0\) for every nonzero relative scalar \(c\).

For the full tied classification, consider any stack of \(K\)-matrices satisfying the three relative ties and the ordered Booleanity and Wronskian tests, whose row space \(\mathcal V\) over \(K\) has dimension at most three and no nonzero relative kernel vector. The restriction of \(Z\) is injective there, with image in the one-dimensional \(K\)-line \(JK\). Thus \(\dim_K\mathcal V\le1\), a consequence of the kernel condition for this form. Every dimension-two or dimension-three space has a kernel given by the usual linear dependence in that image, whether or not it has a base-field kernel. For example, for two independent vectors \(u,v\) their combination \((Z(v)/J)u-(Z(u)/J)v\) is a kernel vector when at least one image is nonzero. If both vanish, either vector is itself a kernel vector. In particular the original rank-two counterexample is classified on the kernel side in the actual relative row-space convention. The same dichotomy holds for ordinary base-field matrices extended to \(K\).

In dimension one each nonzero component matrix has rank one and is symmetric by the Wronskian test. The Wronskian argument in D applies over \(K\) because the \(\mathbb F_q\) test points remain distinct roots, their number still exceeds the degree, and the characteristic is still \(q\). Thus the component matrices are scalar multiples of \(vv^\top\) for a row-space generator \(v\). Any nonzero component forces \(v_i^2=v_0v_i\) for all \(i\), so \(w=v/v_0\) is defined and has all coordinates in \(\{0,1\}\subset\mathbb F_q\), with \(w_0=1\). Write \(W_U=\xi ww^\top\), \(W_V=\xi'ww^\top\) with \(\xi\in L,\xi'\in K\). The first tie implies \(\xi'=-\xi\), since \(ww^\top Z=wZ(w)\ne0\) and \(\sigma(Z)=-Z\). In particular \(\xi\in K\) and U1 is zero. Dividing by the nonzero honest relative U weight gives the unique coefficient of the honest stack. In the normalized representation the coefficient is \(\xi\) itself. For the physical base-field matrices this coefficient belongs to \(\mathbb F_q\), because it is the homogeneous diagonal entry of \(W_U\), using \(w_0=1\). The auxiliary relative theorem allows arbitrary \(K\)-matrices and their coefficients in \(K\). Dimension zero gives the empty decomposition. If the exterior tests also pass, any nonzero cell forces them on the same assignment, so the only possible nonzero coefficient is on a witness. This proves the entire relative kernel-free classification for the required range of dimensions, without a usability restriction on passing rank. Usable here means passing and tied. Good marks separately have rank one by the sampler and have no relative kernel because the form is nonzero on the Boolean generator. The relative Moore assertion holds for \(d\le2\): a nonzero linearized polynomial even after shifting the Frobenius powers has degree at most \((q^2)^{d-1}\) in the shifted inputs and cannot vanish at all \((q^2)^d\) linear combinations of \(d\) independent entries over \(K\).

### Algorithmic scope

The fixed selected mode is dispatched on the protected field, external shape and security parameter, using the predicate of C5 and C7. On other domains and shapes the original selector and construction are used. The fixed-domain finite counts in the operation amendments and search_spread bound every operation in this branch. The usual asymptotic bounds for the selector follow by taking the maximum of the protected branch's constants and the finite ratios of the displayed operation bounds to the stated asymptotic scales at this guarded shape. The proof's actual extraction and correctness equations are proved for every admitted parameter tuple, independently of the dispatch. The extraction, reduction and ledger obligations using this view are proved in Ncmp and Targets below.


## Amendment n1

Use
\[
 n_1=N+6975+\lceil D/\nu\rceil+\Delta-\Delta/\nu+\Delta/2 .
\]
The ordinary first-source list has \(N+6975\) entries. The multiples of \(\nu\) below \(D\) number \(\lceil D/\nu\rceil\). The nonmultiples below \(\Delta\) number \(\Delta-\Delta/\nu\), and the odd powers below even \(\Delta\) number \(\Delta/2\). These are precisely the three additional power lists of C7. Each transmitted element is a single fixed-base multiplication with the exponent computed in C5.

### Combining a Boolean corner

For a fixed exterior witness \(w\) and a tag assignment, complete the 6970 bits as in Bsearch, form \(v=(1,w,\operatorname{comp}(w),\mathbf b)\), and sum the corresponding ordinary elements in each source. Compute \(Q_v,H_{e,v},H_{s,v}\) from D and \(B_v\). The two quotient polynomials are \(Q_v\) and \((v_{b_3}+2v_{b_4})B_v\). For each form an MSM for its coefficients at multiples of \(\nu\) on the sparse power list and pair with its own sparse correction. For each regular chunk of its other coefficients use the nonmultiple power list and its regular correction. Use the same nonmultiple power list for \(H_{e,v}\) with its own exterior scale, and the odd list for \(H_{s,v}\) with its symmetry scale. Omit coefficients outside the stated support. At chunk offset \(j\Delta\) the power index \(a\) contributes exactly \(\tau^{j\Delta+a}\); the \(\zeta\) factors cancel in each paired term. Their sum in the target group is the correction in C7, including the shared perturbation product. Pair the two ordinary sums and subtract that correction to obtain \(E(v)\) as in the honest pairing equation.

### Choosing three nonzero search bases

The first-source elements for tags \(b_3,b_4\) have nonzero and unequal-up-to-sign exponents from the exact conditional law of \(\eta\). If their exponents are \(c,d\), the four sums \(0,c,d,c+d\) are distinct, since a coincidence would require one to vanish, equality or opposition. This holds for every valid coin tuple.

Compute the common first-source sum of the exterior witness and its binary completion with all tags zero once. Each tagged first-source value is obtained by adding at most four tag entries to this baseline, without repeating the exterior sum. For each of the key-zero corners \(00,10,01\), at most one of the four auxiliary choices gives \(L(v)=0\), by the four distinct shifts. Across the three corners at most three of the auxiliary choices are excluded. Select the first auxiliary choice common to all three nonzero corners and retain it also for the eventual target corner. This selection uses only first-source group values, independently of the search vector.

There are three observations, one per key-zero corner, where \(d_v=0\). Use one step pairing \(P(v)=e([L(v)]_1,[S]_2)\) at each corner. As \(L(v),\delta,s\) are nonzero, each \(P(v)\) has prime order \(q\). In additive target notation remove the known power \(a(v)P(v)\) from \(E(v)\), and at corner \(00\) also subtract the public center power \(c_{00}P(v_{00})\). The search in search_spread reads back the unique centered anchor and hence \(u(v_{00})\). At corner \(10\), subtract the now-known \(u(v_{00})P(v_{10})\) together with the public center \(\lfloor(6g+3)/2\rfloor\) of the first tag draw. Do the same at corner \(01\) with its own base and the public center of the other tag draw. Each search now recovers a centered single-coordinate increment. The total raw mask at \(11\) is \(u(v_{00})+u_{b_1}+u_{b_2}\). Add the known seed offset at the target corner, scale \([S]_2\) by this final scalar, pair it with the target-corner first-source sum, and subtract from its corrected \(E(v)\). The cell equation gives \([\kappa]_T\) even when the final first-source sum is zero. The key oracle then gives the message mask.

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

Use \(n_2=\lceil(N+6975+1+J+2)/2\rceil\), so \(2n_2\) includes \(N+6975\) ordinary right coordinates, one right step element, \(J\) regular corrections, and two sparse corrections. Pad an odd count with one copy of a correction. The duplicate exponent costs one separate fixed-base generator multiplication as in the objective. The target count stays one ciphertext element in addition to the public target generator. The complete publication and the effect of every additional exponent are in C7 and n1.

## Amendment dec_sum_g1

Set \({\rm dec\_sum\_g1}=\lfloor N/2\rfloor+7050\). Compute the common first-source sum by selecting the \(\lfloor N/2\rfloor\) exterior witness ones, at most 6970 completion bits, and the homogeneous coordinate. Each of the twelve trial key-zero corners and the final key corner is formed from that common sum using at most four tags. Thus the margin covers \(6970+1+13\cdot4<7050\) additions including trivial initialization. All group MSM work for corrective polynomials is charged separately.

## Amendment dec_sum_g2

Set \({\rm dec\_sum\_g2}=4(\lfloor N/2\rfloor+6975)+3000\). Each right-source sum selects at most the exterior witness ones, 6970 completion bits, four tags, and the homogeneous unit. The reconstructed mask needs one G2 scaling with a scalar reduced modulo \(q\). Binary square-and-multiply requires at most 508 group additions for a 254-bit scalar. Together with all extra sums and signs this is below the added 3,000. The search and the preceding offset powers use target products and are covered in search_spread.

## Amendment dec_msm_g1

Set \({\rm dec\_msm\_g1}=4(2D+\nu n_{\mathsf c}+2097152+2\lceil D/\nu\rceil)\). Each of the two quotient polynomials has degree below \(D\). Its separate sparse list has \(\lceil D/\nu\rceil\) points. The exterior and symmetry remainder supports are below \(\nu n_{\mathsf c}\) and \(2097152\) respectively. Their regular per-chunk MSMs process just these supports, omitting padding indices past those degrees. Bound the total points for one corner by the sum in parentheses and allow four corners. This prices the actual MSM points in n1.

## Amendment dec_msm_g2

Set \({\rm dec\_msm\_g2}=0\). The right arrays are only used in witness-selected sums, a final individual scalar power of the step generator, and as direct operands of pairings for the stated correction values. The powers are included in the explicit addition bound of dec_sum_g2. There are no other variable coefficient right-source combinations.

## Amendment dec_pairings

Set \({\rm dec\_pairings}=4(J+2)+8\). Each corner has one ordinary witness sum pairing, two sparse correction pairings, and \(J\) regular correction pairings. The search corners need one additional pairing each to obtain their step bases, and one pairing removes the target mask. The total is \(4(J+2)+4+3+1\).

## Amendment Bsearch

Set \(H=B_{\rm search}=(N+43000)(g+1)\). The sampler has width \(w_i=g\) in every exterior coordinate, \(w_i=6g\) in every completion or tag coordinate, and width \(30g\) in the independent diamond coordinate. Draw each nonhomogeneous \(u_i\) and the diamond \(u_\diamond\) independently from \(\{2,\ldots,w_i+1\}\) and \(\{2,\ldots,30g+1\}\) respectively. Set
\[
 A_0=\left\lceil\tfrac12\sum_{i>0}(w_i+1)\right\rceil,qquad
 u_0=A_0+u_\diamond-\left\lfloor\tfrac12\sum_{i>0}u_i\right\rfloor .
\]
This is an integer and is positive, since the floor is at most \(A_0\) and the diamond is positive.

The \(205\times N\) public sampler matrix \(M\) uses the next \(205N\) consecutive seed-oracle positions after the actual programmed coefficient row. Position \((j,i)\), for \(1\le j\le205,\ 1\le i\le N\), is the entry with index \(N+6975+(j-1)N+i\) using one-based indices. No programmed coefficient position or other matrix entry shares such an address. Reduce the canonical integer representative of its uniform scalar oracle value modulo \(65536\), then subtract \(32768\). The resulting independent integer coefficients are in \([-32768,32767]\). Any given value has mass at most \(1/65536+1/q<1/65535\), by counting the preimages among \(0,\ldots,q-1\). These entries are public given the seed and the oracle. The deterministic public setup preceding encryption need not prepare or publish them. The ciphertext seed already identifies their addresses.

For each row let \(a_i\) be its integer exterior coefficients and give its direction the homogeneous coefficient \(\sum_i\max(0,-a_i)\). Assign \(-2^e\) to its own 34 consecutive binary positions and zero to every other auxiliary coordinate. The integer \(\sum_i\max(0,-a_i)+\sum_i a_i w_i\) for a Boolean witness lies between zero and \(\sum_i |a_i|\le 32768N<2^{34}\). Its binary expansion cancels the row's complete shift exactly, regardless of the rank of \(M\). This uses \(205\cdot34=6970\) Boolean positions and no ciphertext metadata. The completion depends on the ciphertext seed and does not affect the exterior relation. As the completion bits are unconstrained beyond Booleanity, the domain construction and the exterior tests remain deterministic and independent of \(M\).

Call \(M\) exceptional if a nonempty set of at most 107 columns is linearly dependent over \(\mathbb F_q\). For a fixed set of \(s\le107\) columns, reveal them sequentially. At the first dependence the next column lies in a fixed subspace of dimension at most \(s-1\). For a subspace of dimension \(d\), select \(d\) coordinates on which its projection is injective; after observing these coordinates, all other coordinates are fixed if the column lies in that space. Each independent remaining coordinate has maximum mass below \(1/65535\), giving probability at most \(65535^{-(205-d)}\). Thus for each fixed subset the total probability is at most \(s\,65535^{-(206-s)}\). There are \(\binom Ns\) subsets. Since \(107<N/2\), these binomial coefficients increase for \(s\le107\), and the union bound is at most
\[
 \frac{107^2\binom N{107}}{65535^{99}}<2^{-150}.
\]
Indeed \(\binom N{107}<N^{107}/107!<2^{1417}\). The stored value of \(107!\) in the checked C7 inequality is obtained by multiplying the integers 1 through 107, and \(107^2<2^{14}\), while \(65535^{99}>2^{1583}\) by the other checked inequality. Their ratio is below \(2^{-152}\). This probability is over the reserved seed-oracle coordinates, even after conditioning on the actual uniformly programmed coefficient row and the sampled seed, since the corresponding addresses are distinct. It is uniform in the system and its evaluation points.

The emitted vector is \(r=u+\sum_{j=1}^{205}\xi_j h_j\) over \(\mathbb F_q\), with independent uniform scalar shifts \(\xi_j\). When an honest vector has its completion, its evaluated field mask is \(u(v)\bmod q\) for every shift. The uncentered honest integer \(u(v)\) is nonnegative and at most \(\sum_{i>0}(w_i+1)+30g+2\): use \(\sum_{i>0}v_i u_i\le\sum_{i>0}u_i\) and the two half-sum roundings in \(A_0\) and \(u_0\). This upper bound is at most
\[
 (N+6\cdot6974)g+N+6974+30g+2 < H.
\]
Each individual box width is below \(q\), and the checked representative range inequality gives \(2H+1<q\). The centered bound below is stronger than needed for the actual search.

### Raw rank and coordinate fibers

For a row space of rank \(d\), if any shift has a nonzero image in its stacked output, conditioning on all other shifts and the box gives mass at most \(1/q\). In all cases one also has the pivot bound \(g^{-d}\) by first conditioning on all shifts. Choose independent columns, including the homogeneous column if it is nonzero. Fix all nonpivot box draws. The fiber fixes all selected nonhomogeneous coordinates, each with probability at most \(1/g\). If the homogeneous column is selected, the fixed zeroth coordinate then fixes the independent diamond after fixing those nonhomogeneous coordinates. This gives the sharper \(g^{-(d-1)}/(30g)\) in that case. In particular rank at least three gives mass at most \(g^{-3}<\theta\), even on an exceptional matrix. For a nonhomogeneous coordinate unit span indexed by \(I\), write \(C_I\) for the unshifted product of boxes restricted to those coordinates and \(V_I\) for the subspace spanned by their restricted shifts. Its exact maximum mass is
\[
 \max_y\frac{|C_I\cap(y+V_I)|}{q^{\dim V_I}\prod_{i\in I}w_i}.
\]
The shifts are uniform on their image. A pivot set of \(V_I\) projects injectively on each coset, bounding the numerator by the product of the corresponding widths. If the image is nonzero this gives mass \(<g^{-|I|}\). When it is zero the mass is exactly the reciprocal box product. Off the exceptional event every exterior coordinate has a nonzero shift, since each individual column is independent. When the sampler matrix is exceptional, the displayed coordinate fiber law still holds, and there can be equality for exterior coordinates whose shift images vanish. Every other nonhomogeneous coordinate has widened width. This is the revised coordinate equality statement, including the zero space.

### Unrestricted centered search range

The integer search vector is \(u\). The emitted field mask is \(r=u+\sum_j \xi_j h_j\bmod q\). For every internal Boolean vector \(v\) with \(v_0=1\), its integer search value is \(u(v)\), with no completion or passing hypothesis. With the public center \(c_v\) in search_spread, the centered identity there holds: the independent centered coordinate draws have coefficients \(v_i-1/2\), the independent diamond has coefficient one, and the rounding error is at most \(3/2\). The pointwise magnitude is less than \(H/2\) and the second moment is at most \(\sigma_+^2\) for every such \(v\). Thus the full Boolean-domain range and spread hold for the integer that the search actually solves.

For the field mask, lift every shift coefficient to its canonical integer residue and lift the mask to \(u+\sum_j\xi_j h_j\). For every Boolean \(v\) on the same domain use \(c_{v,\xi}=c_v+\sum_j\xi_j h_j(v)\). The lifted mask minus this center is exactly \(u(v)-c_v\). Thus the same pointwise range and second moment hold around its translated center for every fixed shift tuple. Honest completion cancels that translation exactly, giving the public center for the actual decoder, and every exterior Boolean vector has its prescribed completion. A range bound for arbitrary masked residues around an unshifted center is not an input to correctness, security, or costs.


### Fourier bound for arbitrary rank-two fibers

Suppose the sampler matrix is nonexceptional. If a rank-two output responds to any shift, its atom is at most \(1/q<354/(10000g^2)\). Otherwise every row annihilates the 205 directions. A nonzero row supported only on exterior coordinates has at least 108 nonzeros, since 107 or fewer would contradict the sampler matrix's support property.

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
For \(d=54\) and \(d=56\) the central rational values in the preceding expression are
\[
 \frac{412403220864167541115400504890282391947905224415832982206794611521}
 {2199014035010301216202681971908127391816020467266879488000000000000},
 \qquad
 \frac{5219668629145058814628580293030575451439204642170294234109066921225989}
 {28340186057272937334743528677603832499063216632699635630080000000000000}.
\]
They follow by the alternating binomial sums already given. At \(g\ge2^{97}\) the finite errors from the displayed rational bound are below \(7/10^5\) and \(6/10^4\), respectively. Thus \(gF_{54}<188/1000\) and \(gF_{56}<185/1000\).

Now perform the rank-two split. With a nonzero homogeneous column the diamond pivot gives \(1/(30g^2)\). Otherwise the relevant nonhomogeneous draws are independent. Two independent widened columns give \(1/(36g^2)\) by their two widened pivots. If the widened span is one-dimensional, select one widened pivot and a nonzero functional annihilating that entire span. Its scalar equation uses at least 108 active exterior coordinates and has mass at most \(F_{56}\). After conditioning on those exterior draws and on all other widened coordinates, the vector equation fixes the selected widened pivot with probability at most \(1/(6g)\). This gives at most \(F_{56}/(6g)\). If there are no widened columns, select 54 disjoint nonsingular exterior pairs greedily. Failure after at most 53 pairs would produce a nonzero row supported on at most 106 removed coordinates. Fourier Hölder gives the bound \(F_{54}^2\). All four bounds are less than \(354/(10000g^2)\), since \(1/30,1/36,(185/1000)/6,(188/1000)^2\) are strictly less than \(354/10000\). Rank at least three has the pivot bound \(g^{-3}<354/(10000g^2)\). This applies before the ordered tests or ties, on every nonexceptional sampler matrix. The remaining probability is already charged in Ncmp.

## Amendment search_spread

Set \(\sigma_+=g\sqrt{(N+254664)/48}+2\) and
\[
 {\rm search\_spread}=\left((20/37)\left((203/100)\sqrt{(81/100)\sigma_+}+(403/100)\sqrt{3g/2}\right)\right)^2.
\]
For the centered anchor with completed Boolean vector \(v\), let \(\mu_i=(w_i+3)/2\), \(\mu_\diamond=(30g+3)/2\), and subtract the public integer
\[
 c_v=\left\lfloor A_0+\mu_\diamond+
               \sum_{i>0}(v_i-1/2)\mu_i\right\rfloor.
\]
For every internal Boolean \(v\) with \(v_0=1\), the centered integer \(X=u(v)-c_v\) is the sum of centered independent box draws with coefficients \(v_i-1/2\), the centered diamond with coefficient one, and an absolute rounding correction of at most \(3/2\). Before rounding its variance is bounded by
\[
 \frac{g^2}{48}\bigl(N+36\cdot6974+4\cdot900\bigr)
     =\frac{g^2}{48}(N+254664)
\]
from the uniform interval variance \((w^2-1)/12\). Hence its root mean square is at most \(\sigma_+\). Deterministically it is at most \(\sum(w_i-1)/4+(30g-1)/2+3/2<H/2\) by the formula for \(H\) in Bsearch. Condition on the seed, the completed input and the first-source values used to select the auxiliary corner. The integer box and diamond draws retain their independent laws given this information. The completed witness cancels every public moment shift, so this is the actual centered log in the group.

The anchor's absolute mean is at most \(81\sigma_+/100\). First independently add a centered continuous uniform of width one to each discrete box or diamond before its signed coefficient in the unrounded centered sum. Given the integer draws the added terms have mean zero, so Jensen bounds the original absolute mean by that of the smoothed sum. Each jittered draw is uniform on the centered continuous interval of the same width, and the variance of their weighted sum is \(\sigma_0^2=g^2(N+254664)/48\).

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
Indeed a centered uniform half-width \(a_i\) has those absolute moments \(a_i/2\) and \(a_i^3/4\), and variance \(a_i^2/3\). Since \(\sigma_0>115g\), the half widths are at most \(1/460\) on the exterior coordinates, \(3/230\) on the 6974 widened ordinary coordinates, and \(3/23\) on the diamond. The cube sum is below \(23/1000\) by direct substitution. Using \(c<4/5\) gives \(\mathbb E|Y|<807/1000\). Rescaling and adding at most \(3/2\) for rounding gives \((807/1000)\sigma_0+3/2<(81/100)(\sigma_0+2)\), as required.

The two later searches use increments \(X_j=u_{b_j}-\lfloor(6g+3)/2\rfloor\) at the first two tag coordinates. Each is uniform in a centered box of even width \(6g\), with absolute mean \(3g/2\) and magnitude at most \(3g\). For width \(2m\), the centered support is \(1-m,\ldots,m\) and the sum of the magnitudes is \(m^2\). The anchor and increments need not be independent. Because the preliminary search always returns the exact anchor, the later log arguments equal these draws for every run. Their unconditional marginal bounds suffice.

### Projected baby and giant progressions

Each equation is \(U=XP\) in additive target notation. For the anchor take the bound \(M=81\sigma_+/100\) on its absolute mean, and for each increment take \(M=3g/2\). Set \(B=\lceil\sqrt M\rceil+1\) and \(A=2B-1\). Store projected keys for babies \(aP\), \(0\le a<B\), keeping every index of each key. Scan giants \(U-jAP\) in signed order \(j=0,+1,-1,+2,-2,\ldots\). The signed intervals \(jA+[-(B-1),B-1]\) partition the integers. Hence the actual solution has a center \(j_0A\) with \(|j_0|A\le |X|+B-1\) and residual \(\pm a_0\) for some \(0\le a_0<B\). At a projected match test both candidate integers \(jA\pm a\) against the exact group equation. One baby and two giant progressions suffice, sharing the center-zero entry.

Before the correct hit, the absolute candidate bound is \(|Y|\le |X|+2(B-1)\), including the negative sign. Both choices of \(M\) satisfy \(M\le H/2\) and hence \(2B\le2\sqrt{H/2}+4\le H/2\) since \(H>100\). Since \(|X|\le H/2\), one has \(|X-Y|\le3H/2<q\). An exact hit therefore recovers the actual integer. At most \(B+2|j_0|+1\) candidates are emitted. Their expected count is at most
\[
 B+\frac{2M+2(B-1)}{2B-1}+1
 \le B+\frac{M}{B-1}+2\le2\sqrt M+4 .
\]
This uses \(\sqrt M\le B-1<\sqrt M+1\). The three expected candidate counts therefore sum to at most
\[
 C=2\sqrt{(81/100)\sigma_+}+4\sqrt{3g/2}+12.
\]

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

The substitution is a unital homomorphism from the proved degree-twelve field to the native quotient. Its kernel is zero because its domain is a field and one is preserved. Equal dimensions make it an isomorphism and prove the native quotient is a field. The forward map has columns \(1,z,\ldots,z^{11}\). The inverse is the matrix inverse computed by elimination in that order. Compose these maps with the tower map once so either runtime conversion costs at most \(144\) base products. The native key encoding encodes the twelve canonical power residues in order as fixed-width field residues. The generic experiment instead uses its ordinary opaque label. The maps are fixed by the curve. If generated online, binary powering has fewer than \(3048\) bits and uses at most 166 products per step multiplication; Horner, the columns and matrix inversion use fewer than \(10^5\) further products. The total is below \(2\cdot10^6\) products.

Write target elements multiplicatively for the native evaluation. The three stride elements of each search are the nonidentity elements \(P\), \((AP)^{-1}\), and \(AP\) in multiplicative group notation for the corresponding additive elements. The bounds on \(B\) give \(1\le A<q\). For any stride \(Z\) define \(C_Z(T)=\prod_{k=0}^{11}(T-Z^{p^k})\). Its coefficients lie in \(\mathbb F_p\) since Frobenius permutes its roots. The exact C7 guard gives \(p^6\equiv-1\pmod q\), and thus \(p^{12}\equiv1\). Inversion pairs the twelve roots with no fixed nontrivial group element, so \(C_Z\) is reciprocal with leading and constant coefficients one. The sequence of vectors \(X_j+X_j^{-1}\), \(X_j=X_0Z^j\), satisfies this recurrence since the two geometric sequences have respective ratios \(Z,Z^{-1}\), both roots of \(C_Z\). Project a trace vector \(t\) in the certified power basis to \(\sum_{i=0}^{11}t_i h^i\) with one private uniform 192-bit integer \(h\). Its recurrence uses exactly six base-field products per step after initialization:
\[
 s_{j+12}=-s_j-c_6s_{j+6}-\sum_{i=1}^5c_i(s_{j+i}+s_{j+12-i}).
\]
Store the initial twelve projections of each progression and keep the recurrence state as other streams or verifications advance. No target-field multiplications are needed for subsequent projected steps.

Exact trace equality means equality up to inversion, by the quadratic polynomial with the trace and constant term one. In a baby table different indices have distinct exact traces, because \(a\pm a'\) cannot be zero modulo \(q\) unless the two nonnegative indices agree. An exact trace match hence gives at most one matching index and at most two sign checks, and terminates the search. A projected-only match could add further sign checks but cannot affect the returned result. Put \(H=B_{\rm search}\). For a fixed ciphertext and prior exact anchor answer, the possible compared baby–giant pairs up to the true index have cardinality at most \(B(2|j_0|+1)\le(4/3)(|X|+B-1)+B<2H\), since \(B/(2B-1)\le2/3\) and \(B\le H/4\) in each search. The expected number of unequal-trace projected pairs is at most \(66H/2^{192}<1\), using \(H<2^{121}\). The estimate conditions on the encryption and witness, with whole deterministic schedules before clipping at a verified hit. Each unequal trace difference has a nonzero polynomial of degree at most eleven in the independent \(h\), so it has at most eleven roots among distinct base-field elements. Extra comparisons can only terminate early, and correct earlier anchor recovery is independent of \(h\). This bounds all false verification work without assuming independence of projection outcomes. Tries on fixed-length scalar keys operate on full keys and preserve the indices of every bucket. For the generic model use exact inverse-class names and actual exponent tests in the same candidate order. The native projection is private decryption randomness and affects neither the security games nor correctness.

### Concurrent bounded traversal and finite cost

In parallel allow an exact, ordinary dyadic traversal for each current log. At width \(b=1,2,4,\ldots\), build babies for indices \([0,b-1]\), build both signed strides \(\pm bP\), and scan giants of indices \([-b,b]\) with full exact equality tests. The stored positive and negative base progressions compute the two strides in at most \(2b\) products. Two giant progressions cost at most \(2b\) more. The width covers \(|X|\le b^2\). All returns are checked against the known bounded integer range \([-H,H]\) in which the log is unique, and the true answer is present at the first covering width. The total ordinary work up to that width is at most \(16\sqrt{|X|+1}\) products plus fixed initialization. This follows from summing \(4b\) over dyadic widths and \(b_{\rm last}\le2\sqrt{|X|+1}\). Exact equality can use a trie on the full group key. Each primitive group operation or indexed table operation is interruptible with its current stored registers. Run one such action initially and one after each block of 100,000 field products spent by the native progressions, including setup and exact verification products. Suspend the main progressions for those actions. Stop both traversals when one returns. The ordinary traversal uses at most 276 products per action. This interleaving adds at most \(276/100000\) times the primary product count plus 276 for each of the three logs, and gives a pointwise bound of a fixed multiple of \(\sqrt{|X|+1}\) products plus setup. Summing over the three logs also gives a pointwise bound in their maximum magnitude.

For a loose finite ledger, each of the nine strides can initialize its characteristic polynomial using eleven 254-bit binary powers, then multiply successively by twelve linear factors using at most 156 extension-field products. Scalar polynomial addition is free in the multiplication count. Compute twelve initial trace vectors with at most twelve extension-field products for the sequence and at most twelve 254-bit inversion powers. Project each by at most eleven base-field products. The three starting observations and their offsets, stride and inverse calculations use at most twenty extra binary powers per log. Each exact candidate verification requires at most two binary powers. Counting at most three final true verifications and fewer than one false comparison in expectation, and using at most \(508\) target products per binary power and 276 per target product, these setup, verification, and initialization costs are below \(3\cdot10^8\) base-field products. This includes the \(2\cdot10^6\) products for generating both representation maps and covers \(20(J+30)\) target products for correction and final accumulation and \(144(4(J+2)+12)\) field products for the basis conversions of every pairing output and the oracle encoding. Thus the entire expected base-field count is at most
\[
 (1+276/100000)(6C+3\cdot10^8)+828
    <6\left((203/100)\sqrt{(81/100)\sigma_+}+(403/100)\sqrt{3g/2}\right),
\]
using \(\sqrt{\sigma_+}>2^{50}\) and \(J<20000\). The guarded definition of search_spread makes the protected search tariff exactly the last quantity. The recovered anchor has root mean square at most \(\sigma_+\) and each recovered increment at most \(3g\); even their sum of magnitudes has root mean square at most \(\sigma_++6g\), below the amended search_spread by \(60g<\sigma_+<130g\) and \(\left[(20/37)((203/100)(9/10)+(403/100)/11)\right]^2>11/10\). This proves exact bounded search and honest correctness for every valid coin tuple and every projection, as well as the stated expected field-product count. Group pairings and source operations are charged separately. Setup, encryption, the remaining decoder costs, and the actual sampler rank bounds follow the preceding sections.

## Amendment Ncmp

With the single heavy threshold \(\theta=354/(10000g^2)\), use
\[
 N_{\rm cmp}(u)=uL/2+u(u+2)/8+\frac{2^{-150}}{\theta+\varepsilon_f}.
\]
The denominator is positive. The ordinary comparison count is charged at \(\theta+\varepsilon_f\). The additive term pays once for the initial exceptional-sampler event, separately from any other marks. At every other seed, a light comparison has atom at most \(\theta\) by the definition of light used by the monitor. A polynomial failure costs at most \(\varepsilon_f\) per comparison by C7.

### Coupled transcript and comparison count

Run initially with an independent uniform masked message \(h\), taking all random-oracle outputs other than the key exception independently. To recover the law for a fixed message \(m_b\), set the target's oracle response to \(h\oplus m_b\). Until that particular query, its answer excluded, the two transcripts are identical on common coins. Thus the event of a target query and the first preceding marked events may be measured on the uniform-mask run, which need not know whether a particular key-oracle query hits when producing its answers.

For this analysis maintain a formal table for each group. A formal entry denotes the exponent polynomial, with the factors and search coordinates of C7 and with independent symbols for new valid guessed labels. Reuse names for formally equal polynomials. For a new formal value, choose a uniformly unused, untested name of that group. For a previously unseen string used as an operand, if \(k'\) names have assigned valid entries and \(t'\) names are already known invalid, its probability of validity is
\[
 \frac{q-k'}{2^{\ell_{\mathsf{lab}}}-k'-t'} .
\]
If it is valid, introduce a new independent uniform field variable as a trial value. This follows from the uniform injection: on the remaining strings the image is a uniform subset of the requisite size, and the injection on those images is a uniform bijection to unused values. Labels previously tested invalid remain invalid. Keep the protected name authorization on target-group strings. Its initially eligible labels are the one received target ciphertext label and the target generator, and thereafter the outputs of answered addition, scalar multiplication, or pairing calls. Reject a name query on any other input label, even if already tested valid. On an authorized name query on \(x\), return the unordered pair of its already assigned label and the label of its inverse. Compute the latter by negating the formal expression and reuse a name for an existing formal inverse, or assign an unused name by the same injection rule. The inverse-only output does not become eligible until an ordinary arithmetic call returns it. In particular a name call creates at most one new entry and its inverse computation requires no extra guess variable. The formal simulation ignores the trial values when choosing answers, and uses the group formulas on symbolic operands. If the trial value collides with any already assigned value, mark a redraw and couple the actual oracle using an unused value as required. This couples correctly because the uniform trial conditional on avoiding those values is uniform on the remaining values. If there is no redraw and no distinct formal entries evaluate to the same field value, the real and symbolic oracles use identical names, validity outcomes and operation results. The assertion follows by induction at each assignment or validity test using the same injection law. The symbolic transcript, with its random-oracle answers, names, validity choices and adversary coins fixed, fixes the comparisons without constraining the private exponent coins, search draws, or guessed-value variables. This permits a union bound on that unstopped transcript, without conditioning on the absence of earlier polynomial coincidences. Actual and symbolic transcripts agree at least until the first marked event on their coupling.

At initialization, distinct same-group formal expressions remain nonidentical at every fixed search value. This is the source assertion in C7 and, for the initial target group, the two search-independent expressions. The probability of their first actual collision is at most \(\sum_{s}\binom{L_s}{2}\varepsilon_f\). A comparison of the key with an initial target entry is a nonzero search-independent polynomial difference: the generator is constant and the ciphertext's target item has the independently variable coefficient \(\alpha\). The extra \(L\varepsilon_f\) term also covers these. Identically equal received labels are assigned the same name and are not charged. The protected \(L_1,L_2,L_T\) are upper bounds on the counts of received labels here, since \(L_1\ge n_1+1,\ L_2\ge 2n_2+1\) and \(L_T=2\).

After initialization a guess-free comparison that depends on search values can only arise in the target group. At the \(j\)-th call its new result can be compared against at most \(L+j-1\) earlier received or result entries and the target. It can also be compared against a pure guessed variable. At most one pure guess can give a guess-free difference, since if two could, subtracting the differences gives the difference of two distinct independent guess variables. Thus there are at most \(L+j+1\) such charged comparisons for call \(j\). The sum is \(QL+Q(Q+3)/2\le(u/2)L+u(u+2)/8\) since \(u/2=Q+1\), with difference \(L+1\). For each guess-free formally different expression, if it is a fixed-search identity with guessing probability at most \(\theta\), that case occurs with probability at most \(354/(10000g^2)\) on the search law. A fixed-search identity with greater fiber mass is good. Its mark kernel and classification use the ordinary space \(V\), and its search fiber determines the mass. The extractor handles these good marks. Off any fixed-search identity, the actual coincidence probability is at most \(\varepsilon_f\) by C7. Thus the stated product bounds the charged portion, including a search-independent formal difference with no identity.

For an expression genuinely depending on guess variables, its nonlinear dependence in the target group has degree at most one in each guess from either source. A product of two distinct source-sector guesses, or a target guess, has constant coefficient. A single-source guess has as its coefficient an aggregate expression in the other source. If a surviving aggregate is formally nonzero, the fixed-search source assertion proves that it is nonzero as a private-coin polynomial for every fixed search vector. Consequently any genuinely guess-dependent difference is a nonzero polynomial at fixed searches in the private coins and actual independent uniform guess values. Its coincidence probability is at most \(\varepsilon_f\) by the degree bound. The same argument for one source group uses its linear dependence on guesses with constant coefficients. This accounts also for a redraw by comparing its fresh uniform guess variable to an older entry. There are at most \(L+3Q\) entries or tested strings from the generic operations, as a call can touch two operand names and a result. Hence counting all pairs and each comparison with the key is bounded by \(\binom{L+3u}{2}+L+3u\). Overcounting cross-group pairs only enlarges the bound. All cases involving actual equalities with a prior name or key are included. On any nonexceptional sampler matrix apply the conditional comparison estimate just proved. Averaging over the reserved oracle entries adds the exceptional matrix probability once, and that is bounded by the constant already included in \(N_{\rm cmp}(u)(\theta+\varepsilon_f)\). Thus the full amended charged-mark estimate is
\[
 \Pr[\text{charged first mark}]
 \le N_{\rm cmp}(u)(\theta+\varepsilon_f)
      +\left(\binom{L+3u}{2}+L+3u\right)\varepsilon_f .
\]

A first mark from a raw unused-string key guess requires that the target label is still unassigned. When it has been assigned, a query using an unused string cannot hit it. For each such query condition on the unstopped symbolic prefix, including the validity tests and assignments to that point, and on the evaluated exponents for which no prior group collision occurred. A remaining target value has a uniform name among untouched strings by the uniform injection, since fixing the evaluated exponents fixes only which field values are assigned and distinguishes no unused string. Ignore earlier key-query misses in this conditioning, because the uniform-mask symbolic answers do not test them. A name marked invalid cannot be the target. Count every \(Q_H\le2^\lambda\) query with the lower bound \(N_{\rm free}=2^{\ell_{\mathsf{lab}}}-L-3\cdot2^{\lambda+1}-1>0\) on untouched strings, giving probability at most \(Q_H/N_{\rm free}\) for a guessed first mark. This bound uses a prefix before any prior marked event and does not require that later operations never collide. Uniform random-oracle coupling adds no error.



### Ledger and extractability consequences

The target event with extractor failure is covered by first marks, with exceptional sampler matrices charged to the added constant in Ncmp. A target query using an assigned label without a prior mark would require a formal expression for the key, which C7 excludes. Therefore every such event has an initial coincidence, a charged mark, a guessed-name mark, or a good mark. The first three probabilities are bounded above. Targets proves that the probability of a good first mark and extractor failure is at most \(2/q\), conditional on any marked run apart from independent extractor probes. The protected \((8u+8)\varepsilon_f\) term covers it since \(\varepsilon_f\ge1/q\). The \(Q_H/N_{\rm free}\) bound fits the protected label term, and the other original positive terms are not needed for a smaller sum. Thus \(f_b\le E(2Q+2)+s_b\), including any nonnegative value of the explicit reduction advantage. The comparison and initial bounds hold for each fixed programmed coefficient row and nonexceptional sampler matrix. Averaging over the reserved oracle entries gives the same ledger with the additive exceptional bound.

The protected \(E(u)\) with this amended \(N_{\rm cmp}\) is quadratic with nonnegative coefficients: the denominator and \(N_{\rm free}\) are positive, \(L\ge1\), and the expanded binomial polynomial has nonnegative coefficients. If both P5 tests hold, then \(E(2Q+2)-(Q+1)/2^\lambda\) is convex and nonpositive at \(Q=0\) and \(Q=2^\lambda-1\). It is thus nonpositive throughout their interval. The original numerical side condition \(\theta<2^{-(2\lambda+1)}\) used the original comparison count. Under the amended count its replacement is derived here using the same P5 endpoints. Since \(U=2^{\lambda+1}\) has \(U(U+2)/8>2^{2\lambda-1}\), the second P5 test applied to the difference of this polynomial between \(2\) and \(U\) gives \(\theta<2^{1-2\lambda}\) (its difference including the linear terms is still larger than \(2^{2\lambda-1}\)). The chosen \(354/(10000g^2)\) also satisfies it directly. The comparison, name, and witness-sketch arguments use the same adversary class and random-oracle probability space. The additional initial mark depends only on the reserved independently sampled oracle positions.

For the bit experiment couple the two real messages with the common uniform \(h\) and all common random-oracle replies except at the target. Transcripts coincide up to its first query, so its probability \(p_T\) is the same for both messages, as are their answers and extractor decisions on runs without such a query. If \(f_b=\Pr[\mathsf{Tgt}\wedge\mathsf{Fail}\mid b]\), the correct-bit-and-failure contribution without a query is at most \((1-p_T)/2\), and the contribution with a query is at most \((f_0+f_1)/2\). Since \(p_T\ge(f_0+f_1)/2\), their sum is at most \(1/2+(f_0+f_1)/4\). Substitution of the bound below gives the same factor-one-half and extractability-error statements and the same allowed budgets. For budgets outside the stated theorem, the trivial error bound \(1/2\) remains. The generic degree and view assumptions of the replaced monitored-game calculations are exactly the ones proved in C7; the random-oracle and injection support, and the relation of those bounds to P5, are unchanged.

## Targets

Fix an admissible parameter set, the protected external statement and all valid evaluation points, either bit and its message, and any adversary in the stated experiment with \(Q<2^\lambda\) group calls and at most \(2^\lambda\) queries to each oracle. The encryption algorithms, target slots, coefficient maps, and exact decoder have been specified above independently of the scored subgroup choice.

### Correctness with error \(2/q\)

For each exterior witness compute its binary completion once, and combine it with any of the 16 tag assignments. These are internal witnesses by D. The key-zero vertices selected in n1 always exist. The two auxiliary directions are neither equal nor opposite, after which the three key-zero corners jointly exclude at most three of the four auxiliary choices. Use the same remaining auxiliary choice at all four primary corners. Each centered search stops and returns its unique centered scalar by search_spread. Summing the uncentered anchor and tag increments recovers the exact raw target mask. Substituting into the cell equation of C7 yields the nonzero key \([\kappa]_T\) at key corner \(11\), including when the last left sum is zero. This proves correctness for every valid coin tuple. The actual key weight is the emitted constant one, so the weight-zero and failure events are both empty. In particular the failure probability is zero and hence at most \(2/q\), with the same key oracle and masked-message decoding as in the protected statement.

### Extraction, reductions and complexity

Use three independent uniform column vectors \(b^{(1)},b^{(2)},b^{(3)}\) on the ordinary coordinate space. They are independent of all simulator, seed and adversary coins. For each G1 record, store its formal coefficient vector on the ordinary \(L_i\) list. For each G2 record, store the three dot products of its coefficients on the ordinary \(R_i\) list with those column vectors. Other received operands, including powers, corrections, the step generator and the target item, start with zero records. Guessed operand variables have zero record. Use the same linear operations as their group expressions. A pairing gives the three products of the left vector and the three stored right scalars; their columns are the sketches of the outer-product matrix for that expression. Thus any target record obtained by additions, scalings or pairs has the three vectors \(Wb^{(j)}\). A name inverse negates the original record, giving the same invariant. Store initial one-hot vectors by index, materializing on first use.

At each computed target result test its own record and the difference with a retained record for a reused label. Also test received target records, which are zero, and name-inverse records on assignment. For this mode the test inspects the three columns separately: normalize any column with nonzero homogeneous entry to that coordinate one, then verify the Boolean bits and the exterior system on the first \(N+1\) coordinates. Return the exterior witness only after these checks. Otherwise continue and eventually output \(\bot\). Initial and subsequent choices make a deterministic algorithm once the probes are fixed. It always returns a witness or \(\bot\) and does not inspect RO queries or the adversary's output.

Before a first mark all formally equal target expressions have the same matrix \(W\). Indeed their formal difference has zero search view by C7, implying zero \(W\), and setting guessed symbols to zero preserves formal equality. Formally equal source records likewise agree after guessed symbols are zero, because the ordinary left and right polynomial lists have independent coefficients in their own distinguished scale sectors, by the span in D and the shared amplitude if needed. Thus by induction the retained record and the newly evaluated expression have their correct formal sketches until the first marked comparison. At a good difference mark the guess-free difference is exactly the expression whose \(W\) is being tested, including the case of a previous pure guess with the zero record. At a good key mark the record that obtained the key label is already tested, because all assigned records are tested at their creation and an initial one cannot have nonzero \(W\). This proves the amended record and first-mark test implications. If the extraction algorithm ever finds an earlier witness, that only reduces its failure probability.

For any nonzero ordinary usable stack passing the exterior tests and having a kernel-free relative row space of dimension at most three, C7 gives \(W=\lambda_0 ww^\top\) with \(\lambda_0\ne0\) and a normalized Boolean witness \(w\), so \(Wb^{(j)}=\lambda_0 w(w^\top b^{(j)})\). The three scalar products are independent uniform elements, since \(w\ne0\). All are zero with probability \(q^{-3}<2/q\); every nonzero column normalizes to \(w\) and passes. The same argument applies to every actual good mark, by the rank-one result in C7. Conditioning on a marked run fixes \(W\) independently of extractor probes. Hence \(\Pr[\text{good first mark}\wedge\mathsf{Fail}]\le2/q\). Each update and normalization uses \(O(N+6975)\) scalar operations and a test uses \(O(N+|S|)\). Lazy initialization takes \(O(L+N)\), giving the protected extractor complexity upper bound \(O((Q+1)(nN+|S|)+L)\).

For the full relative B.16(c) test on an arbitrary nonzero usable stack of dimension at most three with a kernel-free row space, the classification in C7 gives a single normalized witness and proportional cells, at least one nonzero. Independent probes for each cell give independent uniform scalars on the witness line after summation across cells, because conditioning on all probes but a coordinate of one nonzero cell leaves a nonzero coefficient of the remaining coordinate. For probes uniform over \(K\) the failure probability is \((q^2)^{-3}\). For ordinary base-field cells and base-field probes it is \(q^{-3}\) by the same argument. Hence the prescribed \(2/q\) bound holds for the full relative kernel-free domain and for the actual scalar implementation.

For bit \(b\) receive the uniform scalar challenge of width \(N+6975\), sample a seed, and program its live block with the corresponding challenge entries, as in ell. Draw remaining seed answers and both ROs lazily with their exact laws. Generate the ciphertext for \(m_b\), run the adversary once and ignore its output. The distributions exactly match the experiment because all programmed responses are jointly uniform and private coins, queries and repeated addresses have their stated joint law. The actual group oracle including name authorization and inverse output is implemented by the lazy injection of Ncmp. Use independent trial points for private monitoring and recovery and no access to the adversary's RO-query transcript.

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

Initial scalar values for the true run, detection point and common recovery point take at most three copies of \(I\). Initialization of label tables takes the indicated \(3L\) record allowance plus fixed work in \(C_{\rm set}\). Evaluating each QAP and correction list directly gives \(I=O((N+n)D)\). Fixed initialization includes the actual live programmed coefficient row, the separate sampled sampler coordinates, ordinary and sparse exponent setup and mask-message preparation. It does not materialize the other inactive zero challenge inputs. The initial oracle table stores all sampler answers for exact replay, of size at most \(205N\). Descriptions have \(O((N+n)D+\mu)\) processing time. Testing the base-field part of a relative kernel, selecting a kernel vector by fixed-size relative linear algebra, and normalizing a candidate cost at most fixed polynomial work in \(D,\log q\) per trial. The reduction may first solve \(v_0=\langle a,v\rangle=0\) in its recovered ordinary span, for which coordinates are base-field valued after normalization. If a relative kernel line is selected directly, test for a base-field representative by the coordinate ratios of msis_bound. Only one line per trial is lifted. For the only needed recovery guarantee on good runs the relative row space has rank one, so neither choice has a kernel. The fixed postprocessing accordingly fits \(C_{\rm post}=O((N+n)D)\) scalar work apart from lifting and polynomial bit arithmetic in \(\log q\); the number of recovered gradients is fixed. Two lifts and verification suffice. This proves the displayed finite bound and hence \(t+O(Q+d_RQ_H+\mu)+\operatorname{poly}(D,\log q)\), using the same three outside-guard conventions as C7.

By Ncmp and the independent witness-sketch bound, for both bits
\[
 \Pr[\mathsf{Tgt}\wedge\mathsf{Fail}\mid b]\le E(2Q+2)+s_b
       \le (Q+1)/2^\lambda+s_b .
\]
The factor-one-half argument there gives the same bit experiment conclusion and the same extractability-error statement. These use the protected generic bilinear group and random-oracle models, the same external Boolean relation, and the original query budgets. Correctness with zero error was proved above for every valid evaluation layout and coin tuple. The hardness rule M1 prices precisely the uniform live-block challenge and Euclidean norm used by the reductions. All numeric changes in the declaration are the quantities and guards proved in their respective sections.

