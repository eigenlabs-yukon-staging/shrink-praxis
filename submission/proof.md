# One source array per group with a bounded search and independent right perturbation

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

The remaining exponent work samples the shared auxiliary amplitude as in C7, evaluates the left perturbation, independent right polynomial perturbation, and additive seed offset, and forms the correction and power lists. The public shift weights and integer completion offsets are part of the encoded system. Form the 337 scalars \(\mu_j Z_*(\tau)\) with 337 products, then precompute their first three multiples and powers-of-two multiples by additions. As each exterior weight is between −3 and 3 and each completion or homogeneous weight is an explicitly bounded integer, the claimed shift arithmetic uses only signed sums and copies, with no field multiplication. Individually powering each needed \(\tau\) exponent, and forming the inverse scales by binary powering, takes at most \(508(2J+2\Delta+D/\nu+20)\) products. The target scalar powers use at most 1016 target multiplications, at most 276 products each by search_spread, together with at most two fixed representation conversions. Charging \(337+20D+20(N+7080+J+\Delta)+4T(M_s)+10M_s\) for all other linear arithmetic, this is below \(8\cdot10^9<3m\) in the guarded mode: \(D<2^{23}\), \(\Delta\le D=5961142\), \(J<20000\) by P1 and \(\Delta\ge\nu\), and \(T(M_s)=10485760\). Thus the cost is within the priced coefficient traversal plus \(3m\). Form every actual group element by one scalar multiplication of the corresponding generator, with one target element, the fixed seed, and the masked message. Its exact count and the full decoder bound are in n1, n2 and the operation amendments.

## Amendment ell

Set \(\ell=N+7080+{\rm unused\_cols}\). Interpret the live coefficient input as one vector in \(\mathbb F_q^{N+7080}\) with each position copied exactly once, including its homogeneous coordinate. Remaining \(\ell-(N+7080)\) positions are zero. At the selected seed, \(H_{\mathsf{seed}}\) gives independent uniform scalars at the original column-index interface. The live block is called \(a\). The packing commutes with modular reduction and preserves the Euclidean and maximum coefficient norms and nonzeroness by coordinate equality. The enlarged coefficient dimension is included in C5. The actual programmed challenge dimension is specified in msis_cols.

## Amendment msis_cols

The challenge width is \(N+7080\). It programs exactly the live block of \(H_{\mathsf{seed}}\) at the selected seed. The remaining answers at that seed and all other seeds are independent lazy draws. Thus uniform challenge entries create the same oracle and seed law as encryption, including at repeated accesses. The reduction in Targets uses the same challenge for any norm and kernel test, with rank one because \(k=d_R=1\).

## Amendment msis_bound

Set the Euclidean search radius to \(2\). Write \(K=\mathbb F_q[T]/(T^2-5)\) and \(L=K[J]/(J^2-T)\), with both extensions justified in C6. The ordinary comparison matrices have scalar entries in \(\mathbb F_q\). For the field-stack interface extend their row spans to \(K\) and use the \(K\)-linear form \(Z(v)=J(v_0+T\langle a,v\rangle)\) on \(K^{N+7080}\). For this interface a kernel vector is a nonzero row-space vector over \(K\) with \(Z(v)=0\). If a nonzero integer vector \(x\) reduces to a nonzero \(K\)-scalar multiple of such a kernel vector, then \(x\bmod q\) is base-field valued and \(Z(x\bmod q)=0\). Its two base-field coefficients in \(1,T\), before multiplication by \(J\), give separately \(x_0=0\) and \(A x=0\bmod q\). Thus every short multiple gives the nonzero challenge solution with the same Euclidean and infinity norms. This is a statement about every kernel vector and every valid short multiple in the revised domain.

For lifting an individual \(K\)-line, divide by one nonzero coordinate; the line has a nonzero \(\mathbb F_q\)-vector exactly when all normalized coordinates lie in the base field. Indeed a base-field representative would have these same coordinate ratios. In that case this normalized vector determines all base-field representatives, up to scalar in \(\mathbb F_q^*\), and one applies the radius-two procedure below. Otherwise the line has no integer short multiple. The ordinary row-space dimensions of matrices with base-field entries are unchanged by extension, because the nonzero minors are unchanged. The guessing fiber is still the original one over \(\mathbb F_q\); extension does not change the probability of any event.

For polynomial-time Euclidean lifting at radius two, choose any nonzero residue coordinate \(j\) of the kernel vector. A possible solution has at that coordinate an integer in \(\{-2,-1,1,2\}\), since the solution is a nonzero modular scalar multiple and \(2<q/2\). For each of these four possibilities solve the scalar using the inverse coordinate, center every other residue in \((-q/2,q/2)\), and check the positive squared norm is at most four. This enumerates all valid possibilities, costs \(O(N)\) field operations plus a single inversion and bit arithmetic polynomial in \(\log q\), and returns the stated solution or failure.

The replacement for the full heavy-stack statement uses the same Euclidean short-multiple definition in all three parts. As in the reference terminology, a stack is heavy exactly when its maximum fiber mass exceeds the named threshold \(\theta\). Here \(\theta=3/(4g)\). A short multiple in the amended model is an integer vector \(x\) whose reduction is a nonzero relative scalar multiple of the kernel vector, with \(0<\|x\|_2\le2\).

**Rank and existence for every heavy stack.** Use \(\operatorname{gp}\) for the maximum fiber mass of the unshifted bounded search sampler \(r\) of Bsearch. The raw-heavy proof in that section shows that any nonzero ordinary space above \(\theta\) is a line with a short generator \(x\) supported on at most three exterior coordinates, with each nonzero entry \(+1\) or \(-1\). In particular \(x_0=0\) and \(0<\|x\|_2\le\sqrt3<2\). For a stack with arbitrary \(K\) entries, expand each row into two ordinary rows along \(1,T\). Since \(r\) is base-field valued, every relative fiber equals the corresponding fiber of the expanded ordinary stack. A heavy nonzero expanded space is therefore \(\mathbb F_q x\), and its original relative row space, if nonzero, is \(Kx\). For any nonzero kernel vector \(v\) on that line write \(v=c x\) with \(c\ne0\); the integer \(x\) then reduces to \(c^{-1}v\). Linearity gives \(Z(x)=0\), and the two base coefficients show that \(x\) is a nonzero Euclidean solution to the costed SIS challenge. The zero space has rank zero and no nonzero kernel vector. An effective ciphertext fiber has probability at most the unshifted one by averaging its translates, so these rank and lifting statements also hold for any effective fiber whose atom exceeds \(\theta\). This proves both parts of B.8 for the entire ordinary and relative domains and for every seed, without assuming a passing test.

**Conversion for every short multiple.** For any ordinary or relative kernel vector and any Euclidean short multiple, the independent coefficients of \(Z\) give \(x_0=0\) and \(A x=0\bmod q\). The identity embedding preserves its exact squared Euclidean norm. It therefore solves the costed SIS instance. This completes the third part of B.8 without a rank, guessing, or passing restriction. In particular all three statements use radius two with one consistent norm, including their implication for the reduction. The four-coordinate-residue trial above gives the complete amended lifting step for the same norm. No reference inverse bound or hypothetical infinity-radius conversion is used to make a radius-two output. I1–I6 can retain the original one-vector reference statement, whose mathematical sampler and norm have no change; their hypothesis checks are independent of this direct proof for the actual mask law.

## Amendment msis_norm

Set \({\rm msis\_norm}=2\), Euclidean. The bound-two radius, exact identity packing, universal rank and lift existence, conversion for every Euclidean short and complete enumeration in msis_bound all concern the same norm and radius. Specifically for every raw-heavy nonzero relative kernel vector the signed generator \(x\) of support at most three is valid, and for every qualifying \(x\) the sum \(\sum_i x_i^2\) is unchanged by packing. The lower cutoff \(\theta_c=405/(10000g^2)\) used by the actual comparison monitor includes further passing marks. C7 proves that each such good mark has a Boolean row-space generator with homogeneous coordinate one, and hence has no kernel. Its target reduction proof uses no lifting premise for these extra marks.

## Amendment C6

Require \(n=2\) and \(n\mid(q^2-1)\). There are two relative field slots over \(K\) in \(L\). The scalar of the bilinear group and each physical ciphertext cell is still \(\mathbb F_q\). Since \(q\equiv2\pmod5\), quadratic reciprocity gives that 5 is a nonsquare in \(\mathbb F_q\). Since \(q\equiv1\pmod4\), \(-5\) is also a nonsquare. The norm of \(T\) from \(K\) is \(-5\), so \(T\) is a nonsquare in \(K\) and the second quadratic extension is a field. Its relative Frobenius \(\sigma(x)=x^{q^2}\) fixes \(K\), sends \(J\) to \(-J\), and has square the identity. The two coordinates in the basis \((1,J)\) of the form \(Z(v)\) are zero and \(v_0+T\langle a,v\rangle\). Its random scalar input still comes from the exact programmed seed row. The mask exponent uses the base-field coefficient \(\langle a,v\rangle\), while the kernel and tied classification use the relative row space. These are the actual components used below.

For an assignment \(w\) take the relative honest U and V weights to be \(Z(w)^2\) and \(Z(w)\sigma(Z(w))=-Z(w)^2\). These lie in \(K\) and are nonzero because \(w_0=1\). Divide both by \(Z(w)^2\) when moving between the honest relative representation and the normalized ordinary stack in the implementation. This produces the honest normalized stack \((ww^\top,0,-ww^\top)\). The actual key weight is the scalar one, as verified in C7 and n1. The single field tower here is for the relative formal stack and kernel equations. The separately described BN254 target-field arithmetic in search_spread works over its native base prime \(p\).

## Amendment C7

Use \(\mathrm{right\_mask\_mode}=1\), with the independent right-source perturbation specified below. Require \(K_1=K_2=1,\ n=2,\ \lambda=100,\ g=149215\cdot2^{80},\ \theta=3/(4g)\). The actual effective-mask comparison cutoff is \(\theta_c=405/(10000g^2)\). There is one ordinary bilinear cell, with emitted key weight one. The actual view below replaces the old symmetric stack by an ordered bilinear matrix and a coefficient row space from the centered search mask. The actual correctness weight and post-search normalization are given here and in Targets. The independent proof of the view covers all identities, not only those of high probability.

The C7 guard also checks the field certificate in search_spread. It fixes the BN254 base-prime residue modulo 35, the square root of \(-35\), the two embedding-order modular powers, and the packed integer polynomial identities, including the twelve zero residues of native_digit. These are checked arithmetic predicates. Their algebraic implications for the actual target field and the native loop are proved in search_spread.

### Source arrays and target

Draw \(\pi,\delta,s,\zeta_0,\zeta_1,\zeta_2\) independently uniformly nonzero, \(\alpha\) uniformly in the field, and \(\tau\) uniformly off the \(D\) QAP points. Given \(\tau\), let
\[
 \widehat A=A+\eta Z_*(e_{b_3}+2e_{b_4}).
\]
Choose \(\eta\) uniformly subject to both selected values \(\widehat A_{b_3}(\tau),\widehat A_{b_4}(\tau)\) being nonzero and neither equal nor opposite. The two values and their sum and difference are affine in \(\eta\) with nonzero slopes \(Z_*,2Z_*,3Z_*,-Z_*\) respectively, and hence exclude at most four scalars in total. The full private support is thereby specified for every admissible placement. The perturbation is independent of the search conditional on \(\tau\), and \(\widehat A\) agrees with \(A\) at every QAP point.

Independently draw the bounded centered integer search vector \(r\) of Bsearch and uniform seed offsets \(a\) as in ell. Independently draw \(\mu_0,\ldots,\mu_{336}\) uniformly in \(\mathbb F_q\). Define the additional right-source polynomial perturbation by
\[
 \widehat B_i(X)=B_i(X)+Z_*(X)\sum_{j=0}^{336}\mu_j h_{j,i},
\]
where the public directions \(h_j\) and the honest completion are specified in Bsearch. Thus \(\widehat B_i\) agrees with \(B_i\) at every QAP point. Publish \(L_i=\pi\widehat A_i(\tau)\) in G1, \(R_i=\delta(\widehat B_i(\tau)+s(r_i+a_i))\) in G2, and \(S=\delta s\) in G2. The polynomial perturbation is independent of \(r\) and is not part of the sampler, the search scalar or its public center. For every vector with its prescribed completion, \(\widehat B_v=B_v\) as polynomials because all \(h_j(v)=0\). In particular the honest identity below applies with the independent sampled \(r(v)\).

For ciphertext comparison analysis only, put \(\xi_j=Z_*(\tau)\mu_j/s\) and \(t=r+\sum_j\xi_jh_j\bmod q\). At each fixed \(\tau,s\) from their allowed support, \(Z_*(\tau)/s\ne0\). Multiplication by it gives a bijection of the tuple of uniform \(\mu_j\) to the tuple of \(\xi_j\), whose joint law is uniform and independent of every other private coin, the seed and \(r\). Under this change of variables the exact same publication satisfies \(R_i=\delta(B_i(\tau)+s(t_i+a_i))\), with all other exponents identical. Thus we can analyze all formal comparisons using \(t\) while the actual algorithm samples and searches \(r\). In particular all fixed-effective-mask polynomial degree arguments below use the independent coordinates in this equivalent experiment. Send the following additional G1 powers:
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

For a nonzero polynomial under the actual coin law, the chance of zero is at most its total degree divided by \(q-D\), also at fixed effective masks and fixed seed. To prove the required version of the root bound, order \(\tau,\eta\) first, followed by the independent scalar variables and any independent guesses. At each step the new scalar is uniform on a set of size at least \(q-D\) conditional on earlier variables. Expand in the last variable and let \(j\) be its degree. The leading coefficient is a nonzero polynomial in earlier variables of degree at most \(d-j\), and its chance of failure is bounded by induction. If it is nonzero at the earlier values, at most \(j\) values of the last variable yield zero. Adding the two probabilities proves the claimed bound for degree \(d\). Thus the conditionally sampled amplitude does not weaken the protected \(\varepsilon_f\) bound. It is less than one, so any identity throughout the private supports holds formally, including at the excluded domain points or at zero amplitude when polynomials are compared.

For any guess-free formal expression \(F\), write \(f_i\) for the aggregate G1 coefficient polynomial paired with \(R_i\). It is a linear combination of G1 exponents independent of \(s,\delta,\alpha\) and the effective mask. All dependence of \(F-\chi\kappa\) on that vector is exactly \(\delta s\sum_i f_i t_i\). For each distinct monomial appearing in \(f=(f_i)\), take the vector of its coefficients. Let \(V\) be their span in \(\mathbb F_q^{N+7080}\). This is the ordinary recorded row space and the mark stack kernel space. Once one fixed-effective-mask identity holds, every replacement of the effective mask in the same affine fiber for these coefficient rows preserves it. Conversely any other fixed-effective-mask identity at the same target multiple must lie in that fiber by the displayed dependence. The step-generator and seed offsets are fixed in this comparison. In particular \(V=0\) if and only if the identity holds formally across all effective masks. This proves both directions of the amended locus statement.

Let \(W\) be the coefficient matrix of \(L_i,R_j\) pairings. In the \(\pi\) coefficient of \(f_j\), set the auxiliary amplitude to zero. The result is \(A^\top W_{*,j}\), while the generator and the three scaled power lists have no \(\pi\). The spanning vectors of D then show that the row space of \(W\) lies in \(V\). In the neutral three-\(\zeta\) sector of \(\pi\delta\), set \(s=\eta=0\). The polynomial relation at these coefficients is
\[
 P_W+Z_* Q+Z_0(Z_sH_e+Z_eH_s)=\chi L_\rho .
\]
Every \(H_e\) monomial is a nonmultiple of \(\nu\) and every \(H_s\) monomial is odd, by the power lists and offsets. Divide each by its own monic divisor \(Z_e,Z_s\) and transfer the quotient part to \(Q\). These divisors are in \(X^\nu\) and the reductions preserve the two stated support exclusions. D now proves the corresponding ordered tests, including the symmetry-coset test, and corner \(W_{b_1,b_2}=\chi\). The independent \(\alpha\) coefficient cannot contribute to these terms or to the key. If \(V=0\), the spanning argument gives \(W=0\), and evaluating at \(\rho\) gives \(\chi=0\). Thus the key has no guess-free formal expression. These assertions give the QAP and coincidence components of the amended view jointly with the exact affine fiber.

For source relations, G1 is search-independent. In G2 the \(\delta\) coefficient at \(s=0\) is a fixed scalar combination of the \(B_i(\tau)\); the correction scales carry \(\pi\) and inverse \(\zeta\) so cannot contribute to it. The linear independence of the \(B_i\) from the points \(d_i\) makes all \(R_i\) coefficients zero in any source identity at fixed effective masks. All remaining source terms are search-independent. This proves the source-coincidence assertion for every fixed effective mask. The target inputs (generator and \(\alpha\kappa\)) are also search-independent.

For the fixed-effective-mask view use the relative ordered stack \((W,0,-W)\) over \(K\), with zero alpha stack. The polynomial identity from the mask still uses the base-field coefficient row, while the three field ties act on \(Z\). Since \(\sigma(Z)=-Z\) on the coordinate column of relative forms, \(\sigma^2(Z)=Z\), and \(W_U=W\), \(W_V=-W\), the exact relative ties are
\[
 W_U\sigma(Z)=W_VZ,\qquad
 W_U\sigma^2(Z)=\sigma^2(W_U)Z,\qquad
 W_V\sigma^2(Z)=\sigma^2(W_U)\sigma(Z).
\]
They hold on every fixed-effective-mask identity regardless of rank or mass. The amended B.4 view comprises both the ordinary coefficient space and the ordered cell matrix. The coefficient space specifies the affine search fiber. The ordered cell matrix specifies the passing tests and field ties. Its row space is contained in the coefficient space, with equality for the good marks proved below. The component matrices pass the same ordered tests with their signs by linearity, and preserve the same checked key corner in U0. The relative form uses the true single field action \(\sigma\) on \(L/K\); these equations do not require separate projected ties with unrelated signs. The simultaneous affine fiber and collision conclusions already proved are unchanged by this field-stack encoding.

### Guessing probability and the amended classification

At the raw-heavy threshold \(\theta=3/(4g)\), Bsearch and msis_bound prove the unconditional classification and Euclidean statements for every stack. For the actual comparisons use fibers of the effective mask \(t\), and the lower cutoff \(\theta_c=405/(10000g^2)\). The strengthened deterministic Fourier argument bounds every rank at least two by that cutoff, including arbitrary nonpassing stacks. Rank zero cannot give a nonformal fixed-effective-mask identity by the source argument above. A guess-free, formally different comparison that becomes an identity after fixing the effective ciphertext mask gives a good comparison mark when its coefficient-space maximum fiber mass exceeds \(\theta_c\). Its rank is one. Here the rank test and atom are evaluated with \(\operatorname{gp}_{\rm eff}\) as defined in Bsearch, while the separate heavy-stack assertion above uses \(\operatorname{gp}\). The effective comparison rule includes the intermediate probability interval \((\theta_c,\theta]\) with the same passing classification below. The good-kernel-free deduction and charged comparison bounds are proved in C7, Ncmp and Targets for precisely this broader monitor.

For such a rank-one fixed-effective-mask identity write \(f_i=h\,v_i\) with \(v\ne0\) and \(h\) a polynomial, since every coefficient row is proportional to \(v\). Consider the \(\delta\) sector with \(\pi\)-degree zero and \(s=0\). Its terms paired with \(R_i\) come from the G1 generator or one of the three power scales. All corrections and the key terms contain \(\pi\), and the step-generator terms vanish at this specialization. Separately for each generator or power-scale degree, the equation is \(h_0(\tau)B(\tau)^\top v=0\). No other factors occur because there are no other G2 bases without \(\pi,s\) and with \(\delta\). The second factor is a nonzero polynomial by the independent \(B_i\) of D. Therefore every \(h_0\) is zero. Thus the aggregate \(f\) has only its \(\pi\) part from the \(L_i\). In particular \(W\ne0\), because otherwise this whole part would also vanish. Its row space is contained in the rank-one space \(V\), so \(W\) has rank one and has row space \(V\). The Wronskian part of D makes it symmetric and the remaining tests give a normalized Boolean witness spanning \(V\). This exhausts the good cases. In particular \(w_0=1\) implies \(Z(cw)\ne0\) for every nonzero relative scalar \(c\).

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

Set \(H=B_{\rm search}=(N+37000)(g+1)\). Put \(W=319g/64\) and \(W_-=159g/32\). The sampler has width \(w_i=g\) in every exterior coordinate, \(w_{b_3}=W_-\) in the thinner auxiliary tag, and \(w_i=W\) at every completion and other tag coordinate. The independent diamond has width \(W\). All widths are even integers because \(g\) is a multiple of \(2^{80}\). Draw each nonhomogeneous \(u_i\) and the diamond \(u_\diamond\) independently from \(\{2,\ldots,w_i+1\}\) and \(\{2,\ldots,W+1\}\) respectively. Set
\[
 A_0=\left\lceil\tfrac12\sum_{i>0}(w_i+1)\right\rceil,qquad
 u_0=A_0+u_\diamond-\left\lfloor\tfrac12\sum_{i>0}u_i\right\rfloor .
\]
This is an integer and is positive, since the floor is at most \(A_0\) and the diamond is positive.

Use the auxiliary field \(F=\mathbb F_7[B]/(B^7-B-1)\). To see irreducibility, a root \(b\) satisfies \(b^7=b+1\), so by iterating Frobenius its successive images are \(b+m\) for \(m=0,\ldots,6\). These are distinct and the next image is \(b\), hence the minimal polynomial has degree seven. Identify each index \(1\le i\le N<7^7\) with the distinct nonzero element \(\beta_i\) whose coefficients in the power basis are its base-seven digits. Take one constant moment with coefficient one on every exterior index. For each \(j\in\{1,\ldots,55\}\) with \(7\nmid j\), expand \(\beta_i^j\) in that basis and take one direction for each of its seven coefficients, in the unique integer representative in \([-3,3]\). There are \(55-7=48\) positive exponents and \(1+7\cdot48=337\) directions. The order of these public computations is fixed by the index and exponent, using polynomial multiplication and the displayed monic modulus.

For each direction, let \(a_i\) be its exterior integer coefficients and set its homogeneous coefficient to \(B_0=\sum_i\max(0,-a_i)\). On its own binary completion block set coefficients to \(-2^e\) for the consecutive block indices \(e\), and set all other internal coefficients to zero. The integer \(B_0+\sum_i a_i w_i\) for an exterior Boolean witness lies between zero and \(\sum_i|a_i|\). The constant direction has bound \(N<2^{19}\). The other directions have bound \(3N<2^{21}\), so allocate 19 bits to the first block and 21 to each of the remaining 336. Their total is \(19+336\cdot21=7075\). Its prescribed expansion cancels the evaluation of that direction over the integers. The completion is independent of the tags. Choosing signed copies, doublings and binary digit additions computes the shifts and honest completion without field multiplications.

Write \(r=u\) for the search vector defined by these independent boxes and the displayed centering expression; it has no moment shifts. The public directions \(h_j\) are used solely in the independent polynomial perturbation of C7, only on the right ciphertext exponents. All prescribed completions cancel this perturbation regardless of \(\mu\). The uncentered honest integer \(u(v)\) is nonnegative and at most \(\sum_{i>0}(w_i+1)+W+2\): use \(\sum_{i>0}v_i u_i\le\sum_{i>0}u_i\) and the two half-sum roundings in \(A_0\) and \(u_0\). This upper bound is at most
\[
 (N+7080\cdot319/64)g+N+7081 < H,
\]
as \(7080\cdot319/64<37000\) and \(7081<37000\). Each individual box width is below \(q\), and the checked representative range inequality gives \(2H+1<q\). The centered bound below is stronger than needed for the actual search.

### Lemma 4.5 for the bounded search sampler

For any stack \(\mathbf W\) define \(\operatorname{gp}(\mathbf W)=\max_y\Pr[\mathbf W r=y]\) on the actual sampled integer vector \(r=u\), reducing modulo \(q\) for the matrix application. If its row space has rank \(d\), choose \(d\) independent columns, including column zero when nonzero. Fix all nonpivot draws. First solve for each selected nonhomogeneous coordinate, which are independent and have probability at most \(1/g\) each. If column zero was selected, its fixed value determines the independent diamond once the nonhomogeneous coordinates are fixed. It contributes at most \(1/W\le1/g\). If column zero vanishes, it need not be fixed. Thus \(\operatorname{gp}(\mathbf W)\le g^{-d}\) for every stack. If its row space is spanned by exterior unit vectors \(e_i\), \(i\in[N]\), the output has exactly the fibers of the corresponding exterior coordinates because each linear map factors as an injective map following that projection. These exterior coordinates are independent uniforms of width \(g\), so every supported output has probability exactly \(g^{-d}\). This proves the equality clause also for the empty span. For every \(v\) in the row space, \(v^\top r\) is a fixed linear function of the stack output, so each stack fiber is contained in one fiber of \(v^\top r\); hence \(\operatorname{gp}(v^\top)\ge\operatorname{gp}(\mathbf W)\). This supplies the full rank inequality, equality clause, and row-space inequality for the sampler, independently of whether its input Boolean vectors pass the system.

For the ciphertext-specific comparison distribution write \(\operatorname{gp}_{\rm eff}(\mathbf W)=\max_y\Pr[\mathbf W t=y]\) for \(t=r+\sum_j\xi_j h_j\) in the equivalent experiment of C7. Averaging translates gives \(\operatorname{gp}_{\rm eff}\le\operatorname{gp}\). If any \(h_j\) has nonzero image, condition on the other shifts and \(r\): the output depends injectively on the remaining uniform scalar, and hence has mass at most \(1/q\). If all \(h_j\) vanish under the stack, the two output laws coincide. The Fourier proof below bounds this effective probability on rank-two and higher outputs. Neither the statement nor the proof of the preceding rank lemma uses this second distribution.

### Lemma 5.5 on the whole Boolean domain

For every \(v\in\{0,1\}^{N'+1}\) with \(v_0=1\), including a vector with invalid or absent binary completion, let \(c_v\) be the public center specified in search_spread. The search sampler has \(r(v)=u(v)\) on its entire support. The exact expansion in search_spread expresses \(r(v)-c_v\) as a sum of independent centered uniform draws with signs \(v_i-1/2\), the centered diamond, and a rounding correction of absolute value at most \(3/2\). The pointwise centered bound is below \(H/2\), and its second moment is at most \(\sigma_+^2\) by the variance calculation there. No shift or seed occurs in \(c_v\). These bounds are for arbitrary Boolean \(v\) and hold in particular for \(v=e_0\). For every completed witness the honest pairing identity in C7 has scalar \(r(v)\) because the separate right polynomial perturbation cancels. The hypothesis of completion is used for that pairing identity, not for the unrestricted range or second moment.

In the independent-coordinate variant of the background statement, let \(r_0,\ldots,r_N\) be independent width-\(g\) uniforms and \(c_v=\lfloor (1+\operatorname{wt}(v))(g+3)/2\rfloor\). Here the floor changes the mean by at most \(1/2\) since the mean is half-integral. The mean-centered sum over the \(1+\operatorname{wt}(v)\) selected entries has variance \((1+\operatorname{wt}(v))(g^2-1)/12\). Thus its centered RMS about \(c_v\) is at most \(g\sqrt{(1+\operatorname{wt}(v))/12}+1/2\). The pointwise distance is at most \((1+\operatorname{wt}(v))(g-1)/2+1/2 < (N+1)(g+1)\le H\). If the variant is used outside the guarded construction, its original bound \(B=(N+1)(g+1)\) applies by the same inequality. This establishes both sampler cases of the background range statement.

### Fourier bound for arbitrary rank-two fibers

For this subsection the output is evaluated on the effective ciphertext mask \(t\), whose law in C7 is independent of the other exponent coins. Suppose a rank-two output annihilates all shifts. Otherwise its mass is at most \(1/q<\theta_c=405/(10000g^2)\) by the fixed field and \(g=149215\cdot2^{80}\). For annihilating outputs, every nonzero row supported only on exterior coordinates has at least 57 nonzero coordinates. To prove this, fix a set of \(s\le56\) distinct exterior indices. First work modulo 7. Any vector of scalar coefficients in \(\mathbb F_7^s\) that annihilates the 337 retained coordinate directions has moments zero in \(F\) for all retained exponents, including zero. When \(7\mid j\) and \(j>0\), the \(j\)-th moment is the seventh power of the \(j/7\)-th moment, since the coefficients from \(\mathbb F_7\) are fixed by Frobenius. Induction gives zero for every \(j\le55\). The first \(s\) moment equations are a square Vandermonde system over \(F\) on the distinct \(\beta_i\), so the vector is zero. The retained integer matrix on these columns therefore has an \(s\)-by-\(s\) minor with nonzero determinant modulo 7.

Choose that minor with its integer entries in \([-3,3]\). Its nonzero determinant has absolute value at most \((3\sqrt s)^s\) by multiplying its column norms. This is at most \((3\sqrt{56})^{56}<2^{253}<q\), with the middle strict inequality equivalent to the integer comparison \(504^{56}<2^{506}\). Hence the same minor remains nonzero modulo \(q\). Thus the full 337-direction matrix has independent columns at every support of size at most 56 over the actual scalar field. This proves the exterior-support bound for any nonzero row annihilating all the shifts.

Let \(\phi(t)\) be the Fourier transform of a uniform width-\(g\) interval on \(\mathbb F_q\), normalized as the expectation of \(\exp(2\pi i t U/q)\). For any sum with at least \(d\) nonzero exterior coefficients, where \(d\) is a positive integer, Fourier inversion and Hölder give maximum atom at most
\[
 F_d=\frac1q\sum_{t\in\mathbb F_q}|\phi(t)|^d.
\]
In fact retain any \(d\) nonzero factors, bound all others by one, and use that multiplication by any nonzero coefficient permutes the scalar frequencies in each Hölder sum. Translating the interval has no effect on the magnitude. The same argument in two dimensions has the following useful case. If the two-output matrix has \(d\) disjoint column pairs of rank two in the exterior coordinates, retain just those pairs in the Fourier sum. Apply Hölder to the \(d\) functions each given by the product of its two coordinate magnitudes at that pair's linear functionals. On \(\mathbb F_q^2\) those two functionals are an invertible linear change of frequency. Their \(d\)-th absolute moment factors as \(F_d^2\) under the normalized sum \(q^{-2}\sum\). Thus the maximum atom of the rank-two output is at most \(F_d^2\).

### Scalar Fourier bounds with explicit slack

Let \(\delta=g/q\) and write \(x=\delta|t|\) for the least absolute integer frequency representative. The width-\(g\) factor is \(|\sin(\pi x)/(g\sin(\pi x/g))|\), with value one at zero. We use a fourth-order envelope for \(\sin y/y\) on \(0\le y\le\pi\). Put \(H_0(y)=\sin y-y\cos y\), \(K(y)=(1-4y^2/15)\sin y-(y+y^3/15)\cos y\), and \(H(y)=(1-y^2/3-y^4/45)\sin y-y\cos y\). They all vanish at zero, and
\[
 H_0'=y\sin y,\qquad
 K'=(7y/15)H_0+(y^3/15)\sin y,\qquad H'=(y/3)K.
\]
Thus \(H\ge0\) on the interval. Dividing by \(y\sin y\) on its interior and integrating \(\cot y-1/y+y/3+y^3/45\le0\) from zero gives
\(\sin y/y\le\exp(-y^2/6-y^4/180)\), including the endpoint by continuity. The denominator satisfies \(\sin z/z\ge1-z^2/6\) for \(0\le z\le\pi/g\) by the sine series and \(-\log(1-s)\le2s\) for \(0\le s\le1/2\) by integration. For \(x\le1\) this gives \(|\phi(t)|^a\le e^{-c_a x^2-v_a x^4}\) where
\[
 c_a=411a/250,\qquad v_a=27a/50 .
\]
Indeed \( (6283/2000)^2(1-2/2^{194})/6>411/250\) and \( (6283/2000)^4/180>27/50\), by clearing denominators. The bounds \(6283/2000<\pi<22/7\) used here and below follow by integrating the alternating series bounds for \(1/(1+t^2)\) in \(\pi=16\arctan(1/5)-4\arctan(1/239)\). Explicitly, the lower expression is \(16(1/5-1/(3\cdot5^3)+1/(5\cdot5^5)-1/(7\cdot5^7))-4/239\) and the upper expression is \(16(1/5-1/(3\cdot5^3)+1/(5\cdot5^5))-4(1/239-1/(3\cdot239^3))\). Clearing denominators places the first above \(6283/2000\) and the second below \(22/7\). To derive the identity, the double-angle formula gives \(\tan(2\arctan(1/5))=5/12\) and \(\tan(4\arctan(1/5))=120/119\). The tangent of \(4\arctan(1/5)-\arctan(1/239)\) is one by the subtraction formula. The angle is positive and below \(4/5<\pi/2\), so it equals \(\pi/4\).

For \(x>1\), the concave sine lower bound on \([0,\pi/2]\) gives \(|\phi(t)|^a\le(2x)^{-a}\). Monotonicity on each positive grid bounds the normalized tail after multiplication by \(g\) by \(2^{1-a}(\delta+1/(a-1))\). The main grid sum after normalization and multiplication by \(g\) is at most the whole-line integral plus the zero-grid-point allowance \(\delta\), again by monotonicity. For the integral, \(e^{-s}\le1-s+s^2/2\) for \(s\ge0\), by integrating the second derivative bound \(e^{-s}\le1\) twice. Substitute \(s=v_a x^4\), multiply by the Gaussian and integrate. Integration by parts gives the fourth and eighth Gaussian moments relative to its integral as \(3/(4c_a^2)\) and \(105/(16c_a^4)\). Therefore
\[
 gF_a\le
 \sqrt{\pi/c_a}\left(1-\frac{3v_a}{4c_a^2}+\frac{105v_a^2}{32c_a^4}\right)
 +\delta+2^{1-a}(\delta+1/(a-1)).
\]
For \(a\ge28\) the last two terms sum to less than \(10^{-9}\), using \(\delta<2^{-155}\) and the worst exponent 28. The following small rational certificate supplies the scalar constants. For each row the displayed \(R\) satisfies \(R^2c_a>22/7\), and \(R(1-3v_a/(4c_a^2)+105v_a^2/(32c_a^4))+10^{-9}<M\).
\[
\begin{array}{c|rr}
 a & R & M\\\hline
 28&2613/10000&260/1000\\
 37&228/1000&228/1000\\
 43&211/1000&2104/10000\\
 56&185/1000&185/1000
\end{array}
\]
For an additional check on the second comparison, multiplying the left side by \(10^6\) yields numbers below \(259946,227120,210281,184513\), respectively. Each is below \(10^6 M\). These are rational comparisons using \(c_a=411a/250,v_a=27a/50\). This proves \(gF_{56}<185/1000\) directly from the width-\(g\) Fourier factor.

#### Fourier moments with multiple distinct directions

Let \(U\subseteq\mathbb F_q^k\) be the image of the two Fourier variables under evaluation on \(3\le k\le7\) columns of pairwise distinct directions. Projection onto every coordinate pair is an isomorphism. We bound the normalized \(a\)-th moment of the product of their absolute Fourier factors for \(9\le a\le57\). Put \(\delta=g/q\) and \(x=\delta |t|\) for the least absolute integer representative \(t\). The geometric-sum formula gives \(|\phi(t)|=|\sin(\pi x)/(g\sin(\pi x/g))|\), with value one at zero. For \(0\le y<\pi\), \(\sin y/y\le e^{-y^2/6}\). Indeed, \(\sin y-y\cos y\) has derivative \(y\sin y\ge0\), and \((1-y^2/3)\sin y-y\cos y\) has derivative \((y/3)(\sin y-y\cos y)\ge0\). Both vanish at zero. Dividing the second inequality by \(y\sin y\) and integrating yields the bound, including the endpoint by continuity. The sine series gives \(\sin z/z\ge1-z^2/6\) for \(0\le z\le 2\pi/g\). Since \(-\log(1-s)\le2s\) for \(0\le s\le1/2\), for \(x\le1\) the factor to power \(a\) is at most \(\exp(-cx^2)\), with \(c=411a/250\) because \(a\pi^2(1-2/g^2)/6>c\). The inequalities \(6283/2000<\pi<22/7\) were proved in the scalar Fourier bound above.

For \(1<x<2\) the sine lower bound gives \(g\sin(\pi x/g)>3x\). For \(x\ge2\) concavity on \([0,\pi/2]\) gives \(g\sin(\pi x/g)\ge2x\). Bound each decreasing power on a positive grid by its first endpoint plus its integral divided by the step. The normalized mass outside \(x\le1\) is then at most
\[
 \frac2g\left[3^{-a}(2^{-155}+1/(a-1))+2^{-a}(2^{-(a+155)}+2^{-(a-1)}/(a-1))\right]
 =\frac{T_a}{g}.
\]
The main part has normalized sum at most \((\delta+C)/g\), with \(C=\sqrt{\pi/c}<489/1000\) the Gaussian integral. The full normalized sum is below \(1/(2g)\), since \(\delta<2^{-155}\) and \(T_a<6/100000\) for \(a\ge9\) by bounding it at nine. For each tail coordinate drop all but it and one other coordinate. Pairwise bijective projection gives the product of the corresponding normalized one-dimensional bounds. Summing over the possible tail coordinates adds at most \(k T_a/(2g^2)\).

The main part is at most \(q^{-2}\) times the Gaussian sum on \(\mathcal L=\{z\in\mathbb Z^k:z\bmod q\in U\}\), a full-rank lattice containing \(q\mathbb Z^k\). Start with a shortest nonzero vector, then repeatedly take a shortest vector in the orthogonal projection along the already chosen span. In each projected lattice a shortest vector is primitive. It extends to an integer basis because the Euclidean algorithm sends its coordinates in an integer basis to a vector with its greatest common divisor, one, in the first coordinate and zeros elsewhere. Projecting along that vector sends the remaining basis vectors to a real basis that generates the projected lattice over the integers. Lifting the chosen vectors back gives an integer basis of \(\mathcal L\).

Write \(h_i\) for the positive orthogonal length at stage \(i\). Lift a shortest vector of stage \(i+1\) into stage \(i\) and subtract multiples of the stage \(i\) vector until the component in its direction is of size at most \(h_i/2\). Shortestness gives \(h_{i+1}\ge\sqrt3h_i/2\ge4h_i/5\), and \(h_1\ge1\). Put \(d_j=\prod_{i=1}^j h_i\). Its square is the sum of squares of the \(j\)-row minors of the first \(j\) integer basis columns by the Gram determinant formula. The reductions lie in a two-dimensional space. Subtract integer lifts of combinations of a maximal independent subset of the reduced columns from all other columns. These operations preserve the minors and leave at least \(j-2\) columns divisible by \(q\), so \(d_j\ge q^{j-2}\) for \(j\ge3\). For \(j=2\), if both reductions are independent, every pair minor is nonzero by the projection property. Otherwise a nonzero minor is divisible by \(q\). In the independent case there is a stronger bound. On every four coordinate indices the two-column minors satisfy \(M_{ij}M_{uv}-M_{iu}M_{jv}+M_{iv}M_{ju}=0\) for \(i<j<u<v\), as follows by expanding the two-by-two determinants. If all six had magnitude one, the left hand side would be an odd integer, so each four-set contains at least one minor of magnitude at least two. A fixed pair belongs to \(\binom{k-2}{2}\) four-sets. Consequently at least \(\lceil \binom k2/6\rceil\) of the minors have magnitude at least two for \(k\ge4\), since each covers \(\binom{k-2}{2}\) four-sets and \(\binom k4/\binom{k-2}{2}=\binom k2/6\). Their squares are at least four. Hence \(d_2\ge D_k\) with \(D_k=\sqrt{\binom k2+3\lceil\binom k2/6\rceil}\) for \(k\ge4\), and \(D_3=\sqrt3\). These inequalities also hold when a nonzero minor is divisible by \(q\).

A Gaussian sum along any translated line of spacing \(h\) is at most \(1+C/(\delta h)\). Integrate the bound \(1+2R/h\) on the count in a radius-\(R\) interval across Gaussian level sets. In triangular basis coordinates apply this uniform bound to each successive line. The normalized sum is at most \(g^{-2}\delta^2\prod_i(1+C/(\delta h_i))\). If \(d_2\le2^{32}\), then \(h_3\ge q/2^{32}\), and \(h_i\ge h_3/3\) for \(i\ge3\). The last at most five factors contribute at most \((1+3\cdot2^{-65})^5<1+2^{-60}\). The first two factors multiplied by \(\delta^2\) contribute at most \(C^2/d_2+3\delta+\delta^2\). If \(d_2>2^{32}\), every product of \(j\) different lengths is at least \((4/5)^{j(k-j)}d_j\), by comparing the \(r\)-th chosen index to \(r\). Each pair product is above \(d_2/10\), and each product for \(j\ge3\) is above \(d_j/15\). Expanding the product multiplied by \(\delta^2\), the pair contribution is at most \(210/2^{32}\), the terms of degree \(j\ge3\) sum to at most \(128\cdot15/g\) because \(\delta^{2-j}/d_j\le g^{2-j}\), and the remaining terms are at most \(30\delta+\delta^2\) because \(h_i\ge (4/5)^6\). With \(\delta<2^{-155}\) and \(g\ge2^{97}\), both cases give a main bound at most \(g^{-2}(\pi/(cD_k)+10^{-7})\). Add the tail and use \(\pi<22/7\). The resulting upper bound on \(g^2\) times the normalized moment is
\[
 A_{a,k}=\frac{22/7}{(411a/250)L_k}+10^{-7}+\frac{kT_a}{2},
 \qquad L_k=\frac{\lfloor\sqrt{10^{12}D_k^2}\rfloor}{10^6}.
 \tag{9}
\]
For \(k=2\), the normalized moment equals \(F_a^2\) by invertible projection. Dropping the quartic correction gives \(gF_a\le \sqrt{\pi/c_a}+2^{-155}+T_a\) from the one-dimensional main and tail grid bounds of this section. Since \(\sqrt{\pi/c_a}<1/2\) and \(2^{-155}+T_a<1\), the square is bounded by
\[
  A_{a,2}=\frac{22/7}{411a/250}+2(2^{-155}+T_a).
\]
Thus (9) and this expression bound all the group sizes. For later use,
\[
 1000 a A_{a,k} < C_k,\qquad
 (C_2,C_3,C_4,C_5,C_6,C_7)=(1913,1105,638,479,391,334).
\]
These comparisons follow from \(aT_a\le9T_9\): in the displayed formula for \(T_a\), the factors \(a/(a-1)\), \(a/3^a\), and \(a/4^a\) decrease for \(a\ge9\). Use \(9T_9<2/10000\) and \(a10^{-7}\le57/10^7\). For \(L_3,L_4,L_5,L_6,L_7\) use the lower bounds \(1732/1000,3,4,4898/1000,5744/1000\), respectively. For each \(k\ge3\) it suffices to compare the rational \((22/7)/( (411/250)L_k)+57/10^7+k/10000\) with \(C_k/1000\). At \(k=2\), compare \((22/7)/(411/250)+114\cdot2^{-155}+4/10000\) with \(1913/1000\). The rounded-up millionths of these six rational upper bounds, in order, are \(1912114,1104067,637644,478435,390911,333525\) or smaller. These are all below \(1000C_k\).

#### Rank-two mass in the sampler

Write \(W=319g/64\) for the widened width and \(W_-=159g/32\) for the thin width. The comparison cutoff is \(\theta_c=405/(10000g^2)\). A nonzero shift image gives mass \(1/q\) or less, which is below this cutoff at \(g<2^{98}\) and \(q>2^{253}\). Suppose all shifts are annihilated. If the homogeneous column is nonzero, use first a scalar equation annihilating that column, then an independent equation using the homogeneous column. The first has mass at most \(1/W_-\): it uses either a widened coordinate of width \(W\) or \(W_-\), or only exterior coordinates, where its mass is at most \(F_{56}<185/(1000g)<1/W_-\). Conditional on all nonhomogeneous draws, the second equation fixes the independent diamond, adding a factor \(1/W\). If the homogeneous column vanishes and the thin column is nonzero, use first an equation annihilating the thin column, with mass at most \(1/W\) from another widened coordinate or the exterior-only bound. Then the thin pivot adds the factor \(1/W_-\). Thus these cases have mass at most \(1/(W W_-)\).

If neither column appears, two independent widened columns give mass at most \(1/W^2\). If the span of the widened columns has dimension one, an equation annihilating that span is exterior-only and has mass at most \(F_{56}\), and one widened pivot adds \(1/W\). These three bounds are below the cutoff, since
\[
 \frac{2048}{50721}<\frac{405}{10000},\qquad
 \frac{4096}{101761}<\frac{405}{10000},\qquad
 \frac{185\cdot64}{1000\cdot319}<\frac{405}{10000}.
\]

It remains to bound a rank-two output supported only on exterior columns. Write \(m\) for its number of nonzero columns and group them by their one-dimensional spans. For each such span, a nonzero linear functional vanishing on it produces an exterior annihilator row supported on the remaining columns. It has at least 57 nonzero coordinates. Hence every class has size at most \(m-57\), and \(m\ge58\). If \(m>114\), select 114 columns with at most 57 from any class. If a class has at least 57, take 57 of it and 57 outside, which exist by the class bound. Otherwise any 114 suffice. For \(58\le m\le114\), use all \(m\) columns. Let \(m'=\min(m,114)\) and \(b=\max(9,\lceil m'/7\rceil,m'-57)\). Order the chosen columns in contiguous class blocks and put positions congruent modulo \(b\) in the same group. No class block has length exceeding \(b\), so each group has distinct directions. Put \(k=\lfloor m'/b\rfloor\), \(r=m'-kb\). There are \(b-r\) groups of size \(k\) and \(r\) of size \(k+1\). All sizes actually used are between two and seven, since \(2b\le m'\le7b\). Discard extra factors of magnitude at most one and apply Hölder with exponent \(b\) to the \(b\) group products. The upper bound on \(g^2\) times the maximum atom is at most \((A_{b,k}^{b-r}A_{b,k+1}^{r})^{1/b}\), with the second factor omitted if \(r=0\).

At \(m'=58\) we have \(b=9,k=6,r=4\). Directly using (9) at \(a=9\) gives \(A_{9,6}<4342/100000\) and \(A_{9,7}<3704/100000\). For these two comparisons, use \(T_9<155/10^7\), \(L_6\ge4898/1000\), \(L_7\ge5744/1000\), and substitute them in (9). Since \(4342^5\,3704^4 < 4050^9\), the moment product gives the strict cutoff. The last comparison can also be checked from \(4342^5\,3704^4<292\cdot10^{30}\) and \(4050^9>293\cdot10^{30}\).

For \(m'\ge59\) the weighted arithmetic mean bounds the geometric mean above by \(((b-r)C_k+rC_{k+1})/(1000 b^2)\). The following comparisons show that the numerator divided by \(b^2\) is always below \(81/2\).
- For \(59\le m'\le63\), \(b=9\), and the largest numerator has four groups of size six and five of size seven, giving \(3234/81<81/2\). As \(m'\) increases in this range, size seven replaces size six.
- For \(64\le m'\le67\), \(b=10\), and the corresponding maximum is \((6\cdot391+4\cdot334)/100<81/2\). At \(m'=68\) the bound is \((9\cdot391+2\cdot334)/121<81/2\).
- For \(69\le m'\le71\), \(b\ge12\) and the smallest group size is five, giving \(479/12<81/2\). At \(m'=72\), \(b=15\) with three groups of size four and twelve of size five, giving \((3\cdot638+12\cdot479)/225<81/2\). For \(73\le m'\le76\), \(b\ge16\) and the smallest group size is four, giving \(638/16<81/2\).
- For \(77\le m'\le85\), \(b=m'-57\) and \(k=3\) with \(r=57-2b\). Substitution gives \((2039b-26619)/b^2\). The inequality with \(81/2\) follows from \(2039^2=4157521<4312278=162\cdot26619\), so the quadratic \((81/2)b^2-2039b+26619\) is strictly positive.
- For \(86\le m'\le114\), \(b=m'-57\) and \(k=2\) with \(r=57-b\). Here the bound is \((2721b-46056)/b^2\). Since \(2721^2=7403841<7461072=162\cdot46056\), the analogous quadratic is strictly positive.

This yields an atom strictly below \(405/(10000g^2)\) on the whole support range. This completes the rank-two bound. For higher rank, a prescribed fiber is contained in the fiber of any rank-two projection, to which the same argument applies.

### Universal heavy classification for the bounded search sampler

Use \(\theta=3/(4g)\) in the bounded sampler. Rank at least two gives \(\operatorname{gp}\le g^{-2}<\theta\) by the unrestricted rank lemma. For a rank-one space take a generator \(v\). A nonzero homogeneous coefficient gives mass at most \(1/W\) by conditioning on all nonhomogeneous draws and fixing the diamond. If the homogeneous coefficient is zero and a widened coordinate appears, conditioning on other coordinates gives mass at most \(1/W_-\). Both are below \(\theta\) by the chosen widths. Hence a heavy generator is supported only on exterior coordinates.

If four or more exterior coefficients are nonzero, Fourier inversion and Hölder with four factors give mass at most \(F_4\). To evaluate this bound, the sum of two independent uniform variables on \(\{0,\ldots,g-1\}\) has counts \(1,2,\ldots,g-1,g,g-1,\ldots,1\). Their absolute differences are less than \(q\). Thus \(g^4 F_4=g^2+2\sum_{i=1}^{g-1} i^2=(2g^3+g)/3\), using the finite sum of squares, which follows by telescoping \((i+1)^3-i^3=3i^2+3i+1\). It follows that \(F_4\le3/(4g)\) because \(g\ge2\). A heavy generator has support at most three.

For any pair in that support divide the two coefficients by the first and call the ratio \(\alpha\ne0\). Conditioning on the other exterior coordinates shows that some equation \(x+\alpha y=z\) on two width-\(g\) consecutive boxes has more than \(3g/4\) solutions, since otherwise no atom exceeds \(\theta\). The selected \(x\) values and the selected \(y\) values are both sets of that many distinct integers in intervals of length \(g\), because either coordinate determines the other. Each set contains adjacent integers: a subset with no adjacent members has size at most \(g/2\) since \(g\) is even. Adjacency of \(y\) implies that the signed representative of \(\alpha\) has magnitude at most \(g-1\), by subtracting the two solutions. Adjacency of \(x\) gives the same bound on the signed representative of \(\alpha^{-1}\). Their integer product is congruent to one modulo \(q\) and has magnitude at most \((g-1)^2<q-1\) by \(g<2^{98}\), \(q>2^{253}\). Thus the product is one as an integer, so \(\alpha=\pm1\). Normalize by one nonzero coefficient. It follows that a heavy line has a generator \(x\) with at most three nonzero entries, all exterior and equal to \(+1\) or \(-1\). Its Euclidean norm is at most \(\sqrt3<2\). For effective atoms, averaging translations shows that heavy implies this same bounded-sampler classification. Expansion along \(1,T\) preserves fiber probabilities for both masks, as proved in msis_bound, so it gives the same rank and existence statement for every relative stack.

## Amendment search_spread

Set \(\sigma_+=g\sqrt{(N+7083\cdot101761/4096)/48}+2\) and
\[
 {\rm search\_spread}=\left((20/37)\left((1885/1000)\sqrt{(3992/5000)\sigma_+}+(4223/1000)\sqrt g\right)\right)^2.
\]
For the centered anchor with completed Boolean vector \(v\), let \(\mu_i=(w_i+3)/2\), \(\mu_\diamond=(W+3)/2\), and subtract the public integer
\[
 c_v=\left\lfloor A_0+\mu_\diamond+
               \sum_{i>0}(v_i-1/2)\mu_i\right\rfloor.
\]
For every internal Boolean \(v\) with \(v_0=1\), the centered integer \(X=u(v)-c_v\) is the sum of centered independent box draws with coefficients \(v_i-1/2\), the centered diamond with coefficient one, and an absolute rounding correction of at most \(3/2\). Before rounding its variance is bounded by
\[
 \frac{g^2}{48}\bigl(N+7083(319/64)^2\bigr)
     =\frac{g^2}{48}(N+7083\cdot101761/4096)
\]
from the uniform interval variance \((w^2-1)/12\). Hence its root mean square is at most \(\sigma_+\). Deterministically it is at most \(\sum(w_i-1)/4+(W-1)/2+3/2<H/2\) by the formula for \(H\) in Bsearch. Condition on the seed, the completed input and the first-source values used to select the auxiliary corner. The integer box and diamond draws retain their independent laws under this conditioning. The completed witness cancels every public moment shift, so this is the actual centered log in the group.

### Quantitative comparison with the Gaussian law

Smooth the centered log before rounding by adding an independent centered continuous uniform of width one to each discrete box or diamond before its signed coefficient. Conditional on the discrete draws, the jitter has mean zero. Each smoothed draw is uniform on the continuous interval of its original width. Let \(\sigma_0^2=g^2(N+7083\cdot101761/4096-637/4096)/48\) be the variance of the result. The subtraction \(637/4096\) is the difference of the squared broad and thin widths in units of \(g^2\). Thus \(108g<\sigma_0\le\sigma_+-2<109g-2\) and \(\sigma_+/\sigma_0<1+1/200000\) by \(\sqrt{1+x}\le1+x/2\) and \(2/\sigma_0<2^{-97}\).

Divide the smoothed centered sum by \(\sigma_0\) to obtain \(Y\). Its independent centered uniform summands have half-widths \(a_i\le1/40\), because the widest contribution is the diamond with \(a_i\le319/(128\cdot108)<1/40\). The coefficients of the ordinary draws have absolute value \(1/2\), giving smaller half-widths. The variance identity gives \(\sum_i a_i^2=3\). All \(N\) exterior draws have half-width \(a_e=g/(4\sigma_0)\) with \(1/440<a_e<1/432\).

Write \(\psi(t)=\mathbb E\cos(tY)=\prod_i\sin(a_i t)/(a_i t)\), using symmetry and independence. For \(0\le t\le40\), every \(a_i t\le1\). The sine series gives \(\sin y/y\ge1-y^2/6\), while \(\log(1-s)\ge-s-s^2\) for \(0\le s\le1/2\), since the difference has derivative \((s-2s^2)/(1-s)\ge0\) and vanishes at zero. Together with the scalar Fourier upper sine bound proved above this yields
\[
 e^{-t^2/2-t^4/19200}\le\psi(t)\le e^{-t^2/2}.
\]
Indeed \(\sum_i a_i^4/36\le3/(1600\cdot36)=1/19200\). Consequently \(|\psi(t)-e^{-t^2/2}|\le(t^4/19200)e^{-t^2/2}\) on this interval. For \(40<t\le\pi/a_e\) retain just the exterior factors and bound them by \(\exp(-Na_e^2 t^2/6)\le\exp(-t^2/4)\), from \(N=391693\) and \(a_e>1/440\). Beyond \(\pi/a_e\) they give \((a_e t)^{-N}\), since the sine numerator is at most one. The integral of the latter bound is \(\pi^{1-N}/(a_e(N-1))<10^{-30}\). The first tail and the Gaussian tail together integrate to at most \(e^{-400}/5<10^{-30}\) by \(t^2/4\ge10t\) there, with \(e>2\). For the tail integrals weighted by \(1/t^2\) the same upper bounds hold. The Gaussian moments from integration by parts and \(\sqrt{\pi/2}<63/50\) now give
\[
 \int_0^\infty|\psi(t)-e^{-t^2/2}|\,dt<1/5000,\qquad
 \int_0^\infty \frac{|\psi(t)-e^{-t^2/2}|}{t^2}\,dt<1/15000.
\]

Let \(Z\) be standard normal. For any continuous compactly supported \(h\), the first integral implies
\[
 |\mathbb E h(Y)-\mathbb E h(Z)| \le \frac{1}{5000\pi}\int_{\mathbb R}|h(x)|\,dx .
\]
To see this without any inversion assumptions on \(h\), add independent normal noise of standard deviation \(\epsilon>0\) to each law. The smoothed density is the expectation of the translated Gaussian density, whose Fourier integral converges absolutely. Interchanging expectation with that integral gives the density difference bounded uniformly by \((1/\pi)\int_0^\infty|\psi(t)-e^{-t^2/2}|\,dt\), since the smoothing multiplies by \(e^{-\epsilon^2 t^2/2}\). Dominated convergence against the bounded continuous \(h\) as \(\epsilon\) tends to zero gives the inequality. The standard normal transform used here follows by differentiating its integral in \(t\) and integrating by parts to obtain derivative \(-t\) times the transform, with initial value one.

For the absolute mean, \(\int_0^\infty(1-\cos(tx))\,dt/t^2=C|x|\) by substitution, with \(C\) finite and positive. Taking a standard normal input and interchanging nonnegative integrals gives \(C\sqrt{2/\pi}=\int_0^\infty(1-e^{-t^2/2})dt/t^2=\sqrt{\pi/2}\), the second equality by integration by parts. Thus \(C=\pi/2\), and the second comparison integral implies \(|\mathbb E|Y|-\sqrt{2/\pi}|<2/(15000\pi)\). The bounds on \(\pi\) in the scalar Fourier section give
\[
 7977/10000<\sqrt{2/\pi}<7981/10000,
\]
by squaring and clearing denominators. In particular \(\mathbb E|Y|<799/1000\), and more precisely \(7981/10000+2/(15000\pi)<3991/5000\). Jensen applied conditionally on the discrete draws and the at most \(3/2\) rounding correction now show that the anchor absolute mean is at most \((3992/5000)\sigma_+\). The gap \(\sigma_0/5000\) between the normalized estimates easily pays the rounding term since \(g>2^{97}\).

The two later searches use increments \(X_j=u_{b_j}-\lfloor(W+3)/2\rfloor\) at the first two tag coordinates. Each is uniform in a centered box of even width \(W\), with absolute mean \(W/4\) and magnitude at most \(W/2\). For width \(2m\), the centered support is \(1-m,\ldots,m\) and the sum of the magnitudes is \(m^2\). The anchor and increments need not be independent. Because the preliminary search always returns the exact anchor, the later log arguments equal these draws for every run. Their unconditional marginal bounds suffice.

### Projected baby and giant progressions

Write \(M=(3992/5000)\sigma_+\) for the anchor's absolute mean bound. For an increment its absolute mean bound is \(M=W/4\). Choose a separate scale \(S\) for each equation \(U=XP\) in additive target notation: for the anchor set \(S=27M/20\), and for each increment set \(S=W/2=2M\). Put \(B=\lceil\sqrt S\rceil+1\) and \(A=2B-1\). The baby list is \(aP,\ 0\le a<B\). Store each projected key with all indices that produced it. Giants are \(U-jAP\) in signed order \(j=0,1,-1,2,-2,\ldots\). The intervals \(jA+[-B+1,B-1]\) partition the integers. For the actual log \(X\), the unique center \(j_0 A\) has \(|j_0|A\le|X|+B-1\). Its residual is \(\pm a\) for \(0\le a<B\). At each projected match explicitly verify both corresponding signs against the exact group equation.

Use the following ratio schedule. For the anchor put \(v=17/20\); for each increment put \(v=1\). After emitting the \(j\)-th baby, counting from one, emit new giants until the total giant count is \(\lfloor vj\rfloor\). Once all \(B\) babies have been emitted, continue the same giant progression alone. Check each new projected key against entries previously emitted on the opposite side. Write \(k\) for the ordinal of the true giant starting at zero. If \(k+1\le\lfloor vB\rfloor\), the true pair has been evaluated by the end of stage \(\max(a+1,\lceil(k+1)/v\rceil)\), and by then at most \(1+v\) times that stage number of entries were emitted. If \(k+1>\lfloor vB\rfloor\), all babies are present before the true giant is emitted, so the number is at most \(B+k+1\). Through the true pair, the maximum giant ordinal that can have been emitted is at most \(\max(k,B)\). Thus tentative log values have absolute magnitude at most the larger of \(|X|+2(B-1)+A\) and \((B/2+2)A+B\). The first bound is less than \(H/2+4B\), with \(H=B_{\rm search}\) and \(|X|<H/2\) as proved above for the anchor and by the bound \(W/2<H/2\) for increments. The second bound is at most \(B^2+5B\). Here \(S<120g\): for the anchor \(\sigma_+<109g\) by its formula and \(g>2^{97}\), and \(27(3992/5000)109/20<120\); for an increment \(S=W/2\). Since \(H>2^{110}\), \(S\le H/2\), and \(B\le\sqrt{H/2}+2\), we have \(4B<H/2\) and \(B^2+5B<H\). For example the latter left hand side is at most \(H/2+9\sqrt{H/2}+14<H\), and \(4(\sqrt{H/2}+2)<H/2\) follows from the same lower bound on \(H\). These facts verify uniqueness for a confirmed candidate since \(|X-X_{\rm trial}|<3H/2<q\).

Compare to emitting the entire baby list first, whose reference work is \(B+k+1\). With \(k\le 2|j_0|\), the center bound gives \(k\le |X|/\sqrt S+1\), since \(A\ge2(B-1)\ge2\sqrt S\). Consequently the reference expected work is at most \(\sqrt S+M/\sqrt S+4\). For the anchor, conditional on the draws other than the independent diamond, its integer is uniform on an interval of length \(W\). For an increment the same uniform statement holds unconditionally. Each such interval is a union of full center cells and at most two incomplete ends. In a full cell the residual magnitudes have probability \(1/(2B-1)\) for zero and \(2/(2B-1)\) for each positive integer through \(B-1\). The cumulative mass through integer \(m\) is at least \(m/B\), so the residual is stochastically at most \(\lceil BV\rceil\) for \(V\) uniform on \([0,1]\). If \(k+1\le\lfloor vB\rfloor\), the stage bound and the residual comparison show that the expected work within the cell is at most
\[
 (1+v)\bigl(B\mathbb E\max(V,k/(vB))+1+1/v\bigr).
\]
Indeed \(\lceil BV\rceil+1\le BV+2\) and \(\lceil(k+1)/v\rceil\le k/v+1+1/v\). Since \(\mathbb E\max(V,u)=(1+u^2)/2\) for \(0\le u\le1\) and \((1+v)(1+1/v)<5\), the saving versus \(B+k+1\) is at least \(B f_v(k/B)-5\), with \(f_v(z)=(1-v)/2+z-(1+v)z^2/(2v^2)\) on \(0\le z\le v\) and zero beyond. If \(k+1>\lfloor vB\rfloor\), there is no extra work over the reference. Even if \(k/B<v\), its distance to \(v\) is less than \(2/B\) and \(f_v\) is \(1/v\)-Lipschitz, so the bound \(B f_v(k/B)-5\) on the saving still holds.

In an incomplete cell, any extra work before the end of the baby phase is at most \(2B+6\), and afterwards the reference cost bounds it. The function bonus is at most \(B/3\) since the maximum of \(f_v\) is \((1-v)/2+v^2/(2(1+v))<1/3\) for either chosen ratio. There are at most two incomplete ends in the uniform interval, of total probability at most \(4B/W\le B/g\). Hence the lost saving in incomplete cells is at most \((7B/3+6)B/g<300\), using \(B^2<121g\) and \(B/g<1\). Including the error on full cells gives expected saving at least \(B\mathbb E f_v(k/B)-305\).

The bonus can use the log magnitude instead of the ordinal. Define \(S_0=B(2B-1)/2\). The residual bound and \(|k-2|j_0||\le1\) give \(|k/B-|X|/S_0|<2/B\). The inequalities \(B-2<\sqrt S\le B-1\) imply \(S\le S_0\) and \(S_0-S<4B\). For \(|X|<2S\) the change from denominator \(S_0\) to \(S\) is at most \(8B/S_0<9/B\), since \(S_0=B^2-B/2\) and \(B>16\). For \(|X|\ge2S\), \(k/B\ge2S/S_0-2/B>1\), by \(S_0/S<1+5/B\) and the same lower bound on \(B\). In that case both function values are zero. The relevant \(f_v\) is \(1/v\)-Lipschitz on \([0,\infty)\), so replacing the bonus argument by \(|X|/S\) loses at most \(11/v<13\) expected entries. In particular the saving is at least
\[
 B\mathbb E f_v(|X|/S)-350.                                           \tag{11}
\]

For an increment, add independent centered real jitter of width one and subtract the remaining offset \(1/2\) from its center. This gives a continuous uniform variable on \([-W/2,W/2]\) at distance at most one from the original log. Since \(S=W/2\), the expectation of \(f_1\) after jitter is \(\int_0^1(t-t^2)\,dt=1/6\). By Lipschitz continuity the pre-jitter expectation is at least \(1/6-1/S\).

For the anchor, take \(v=17/20\) as the ratio of giants to baby entries during the first phase. Let \(M=(3992/5000)\sigma_+\) and \(r=(27/20)M/\sigma_0\). The bound \(\sigma_+/\sigma_0<1+1/200000\) implies \(r_{\min}=1077/1000<r<1079/1000=r_{\max}\). Apply the compact-test comparison above with \(h(y)=f_v(|y|/r)\), where
\[
 f_v(z)=
 \begin{cases}
  (1-v)/2+z-(1+v)z^2/(2v^2),&0\le z\le v,\\
  0,&z>v.
 \end{cases}
\]
It is nonnegative, at most \(1/3\) (the vertex gives \((1-v)/2+v^2/(2(1+v))<1/3\)), and Lipschitz with constant \(1/v\) by its derivative on the two intervals. Thus \(h\) is continuous and supported on \([-rv,rv]\), with integral below one. For the Gaussian mean let
\[
 I_j=\int_0^v f_v(z)z^{2j}\,dz
 =\frac{(1-v)v^{2j+1}}{2(2j+1)}
  +\frac{v^{2j+2}}{2j+2}
  -\frac{(1+v)v^{2j+1}}{2(2j+3)}.
\]
Integrating the Gaussian over the two half-lines after the change \(y=rz\), and using \(e^{-x}\ge1-x+x^2/2-x^3/6\) for \(x\ge0\) by integrating the signed Taylor remainder, gives
\[
 \mathbb E h(Z)\ge
 \frac{7977}{10000}r_{\min}
 \left(I_0-\frac{r_{\max}^2 I_1}{2}
          +\frac{r_{\min}^4 I_2}{8}-\frac{r_{\max}^6 I_3}{48}\right)
 >\frac{12528}{100000}.
\]
The lower expression in parentheses is positive. For an explicit rational check, one may use \(I_0>1629166/10^7,\ I_1<322416/10^7,\ I_2>108813/10^7,\ I_3<45479/10^7\). Substituting these four rational values in the indicated directions still gives a number above \(12528/100000\). Smoothing changes the expectation by at most \(1/(5000\pi)\) from the compact-test estimate, and undoing all jitter and rounding changes it by at most \(100000/(vS)<1/100000\), since the original and smoothed centered sums can differ by at most \(100000\) before division by \(S\). Hence the anchor satisfies \(\mathbb E f_v(|X|/S)>125/1000\).

By (11), \(B\ge\sqrt S\), and the reference cost, a common upper bound on the combined expected count of all three progressions is
\[
 C=\left((1-125/1000)\sqrt{27/20}+\sqrt{20/27}\right)\sqrt{(3992/5000)\sigma_+}
       +\frac83\sqrt{319/128}\sqrt g+1200 .                             \tag{13}
\]
Indeed the two increments use \(S=W/2\), each subtracting \(\sqrt{W/2}/6\) from the reference leading term. Their jitter allowance \(B/S\) is below one. The fixed allowance \(1200\) exceeds three times \(350+4+1\). The bound is unconditional, by averaging each conditional full-cell estimate and using the marginal variances and absolute means.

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
    <6\left((1885/1000)\sqrt{(3992/5000)\sigma_+}+(4223/1000)\sqrt{g}\right),
\]
as follows. Put \(M=(3992/5000)\sigma_+\). The coefficient of \(\sqrt M\) in (13) is at most \((875/1000)(1162/1000)+861/1000\), by squaring the bounds on the two roots, and the coefficient of \(\sqrt g\) is at most \(8(1579/1000)/3\). Multiplying by \(1+276/100000\) gives bounds smaller than \(1884/1000\) and \(4223/1000\), respectively. All remaining constant terms are less than \(302000000\), whereas \(6\sqrt M/1000>302000000\) since \(\sqrt M>2^{50}\). The native setup bounds use \(J<20000\) as before. The guarded definition of search_spread makes the protected search tariff exactly the last quantity. The recovered anchor has root mean square at most \(\sigma_+\) and each recovered increment at most \(W/2\). Their sum of magnitudes has root mean square at most \(\sigma_++W\). We have \((1+W/\sigma_+)^2<(1+(319/64)/108)^2<11/10\) by \(\sigma_+>108g\), while \({\rm search\_spread}/\sigma_+^2>11/10\) by \(108g<\sigma_+<130g\) and \(\left[(20/37)((1885/1000)(893/1000)+(4223/1000)/12)\right]^2>11/10\). This proves exact bounded search and honest correctness for every valid coin tuple and every projection, as well as the stated expected field-product count. Group pairings and source operations are charged separately. Setup, encryption, the remaining decoder costs, and the actual sampler rank bounds follow the preceding sections.

## Amendment Ncmp

Retain \(\theta=3/(4g)\) for the universal Euclidean heavy-stack result. For the actual monitor let \(\theta_c=405/(10000g^2)\) and use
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
If it is valid, introduce a new independent uniform field variable as a trial value. This follows from the uniform injection: on the remaining strings the image is a uniform subset of the requisite size, and the injection on those images is a uniform bijection to unused values. Labels previously tested invalid remain invalid. Keep the protected name authorization on target-group strings. Its initially eligible labels are the one received target ciphertext label and the target generator, and thereafter the outputs of answered addition, scalar multiplication, or pairing calls. Reject a name query on any other input label, even if already tested valid. On an authorized name query on \(x\), return the unordered pair of its already assigned label and the label of its inverse. Compute the latter by negating the formal expression and reuse a name for an existing formal inverse, or assign an unused name by the same injection rule. The inverse-only output does not become eligible until an ordinary arithmetic call returns it. In particular a name call creates at most one new entry and its inverse computation requires no extra guess variable. The formal simulation ignores the trial values when choosing answers, and uses the group formulas on symbolic operands. If the trial value collides with any already assigned value, mark a redraw and couple the actual oracle using an unused value as required. This couples correctly because the uniform trial conditional on avoiding those values is uniform on the remaining values. If there is no redraw and no distinct formal entries evaluate to the same field value, the real and symbolic oracles use identical names, validity outcomes and operation results. The assertion follows by induction at each assignment or validity test using the same injection law. The symbolic transcript, with its random-oracle answers, names, validity choices and adversary coins fixed, fixes the comparisons without constraining the private exponent coins, effective-mask draws, or guessed-value variables. This permits a union bound on that unstopped transcript, without conditioning on the absence of earlier polynomial coincidences. Actual and symbolic transcripts agree at least until the first marked event on their coupling.

At initialization, distinct same-group formal expressions remain nonidentical at every fixed effective-mask value. This is the source assertion in C7 and, for the initial target group, the two search-independent expressions. The probability of their first actual collision is at most \(\sum_{s}\binom{L_s}{2}\varepsilon_f\). A comparison of the key with an initial target entry is a nonzero search-independent polynomial difference: the generator is constant and the ciphertext's target item has the independently variable coefficient \(\alpha\). The extra \(L\varepsilon_f\) term also covers these. Identically equal received labels are assigned the same name and are not charged. The protected \(L_1,L_2,L_T\) are upper bounds on the counts of received labels here, since \(L_1\ge n_1+1,\ L_2\ge 2n_2+1\) and \(L_T=2\).

After initialization a guess-free comparison that depends on effective-mask values can only arise in the target group. At the \(j\)-th call its new result can be compared against at most \(L+j-1\) earlier received or result entries and the target. It can also be compared against a pure guessed variable. At most one pure guess can give a guess-free difference, since if two could, subtracting the differences gives the difference of two distinct independent guess variables. Thus there are at most \(L+j+1\) such charged comparisons for call \(j\). The sum is \(QL+Q(Q+3)/2\le(u/2)L+u(u+2)/8\) since \(u/2=Q+1\), with difference \(L+1\). For each guess-free formally different expression, if it is a fixed-effective-mask identity with guessing probability at most \(\theta_c\), that case occurs with probability at most \(405/(10000g^2)\) on the effective-mask law. A fixed-effective-mask identity with greater fiber mass is good. Its mark kernel and classification use the ordinary space \(V\), and its search fiber determines the mass. The extractor handles these good marks. Off any fixed-effective-mask identity, the actual coincidence probability is at most \(\varepsilon_f\) by C7. Thus the stated product bounds the charged portion, including a search-independent formal difference with no identity.

For an expression genuinely depending on guess variables, its nonlinear dependence in the target group has degree at most one in each guess from either source. A product of two distinct source-sector guesses, or a target guess, has constant coefficient. A single-source guess has as its coefficient an aggregate expression in the other source. If a surviving aggregate is formally nonzero, the fixed-effective-mask source assertion proves that it is nonzero as a private-coin polynomial for every fixed effective mask. Consequently any genuinely guess-dependent difference is a nonzero polynomial at fixed effective masks in the private coins and actual independent uniform guess values. Its coincidence probability is at most \(\varepsilon_f\) by the degree bound. The same argument for one source group uses its linear dependence on guesses with constant coefficients. This accounts also for a redraw by comparing its fresh uniform guess variable to an older entry. There are at most \(L+3Q\) entries or tested strings from the generic operations, as a call can touch two operand names and a result. Hence counting all pairs and each comparison with the key is bounded by \(\binom{L+3u}{2}+L+3u\). Overcounting cross-group pairs only enlarges the bound. All cases involving actual equalities with a prior name or key are included. These arguments prove the full amended charged-mark estimate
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

For detection, run the private evaluated record updates with guessed symbols set to zero. At a reused target result test the computed value against the stored value. Also take the record for the key label if it occurs. Until the first marked expression, formal records remain equal wherever reused, so no spurious private inequality can precede the first mark. A first difference mark is defined only for a guess-free and formally unequal difference. Its record difference is therefore a nonzero polynomial, including when the mark is charged, and evaluates to zero at a private point with probability at most \(\varepsilon_f\) by the complete degree bound with independent uniform formal effective-mask coordinates. A first key mark with an expression has that expression in the key-label record by the same record invariant, with no detection error. Thus for every run whose first mark has an expression, at least one of the two attempted records is the required expression except with probability at most \(\varepsilon_f\). Redraw, guess-dependent collision, and raw name guess marks have no expression, and their probabilities are charged in Ncmp.

At a good mark, the coefficient vector \(f=h v\) has \(h\) a nonzero polynomial and \(v\) spanning its common row space. Differentiating its target exponent in the formal effective-mask coordinates gives the gradient \((\delta s h)v\). At an independent private evaluation point, \(h\) is nonzero except with probability at most \(\varepsilon_f\) by the same degree argument (or by applying the bound to a fixed nonzero coordinate \(f_i\)). The scalar factors \(\delta,s\) are nonzero, so the gradient spans the ordinary space \(V\), and its \(K\)-span is the full relative row space. This is the recovery statement for the altered view. Compute the gradient by reverse accumulation of the saved scalar operations: for a product \(xy\) a derivative weight \(a\) contributes \(ay,ax\) to the inputs, and additions, known scalar multiplications and negation have their linear rules. Each forward and backward pass costs a constant number of operations per answered call, with independent evaluation of the input arrays and accumulation for ordinary coordinates outside the call cost. Use one common independent recovery point for the at most two candidate expressions. The claimed failure bound applies to the required expression at that same point. If the span intersects the kernel of the actual form nontrivially, select a nonzero vector in the intersection by linear algebra and try the radius-two lift. Before returning a putative solution, verify \(A\hat x=0\bmod q\) and its nonzero Euclidean norm at most two. Thus every nonfailure output is sound for the declared, programmed coefficient challenge.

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

