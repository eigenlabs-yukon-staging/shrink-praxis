# Praxis with consecutive completion and midpoint signed search

Fix the protected field, the protected Boolean quadratic system \(S\), and the admissible parameters checked by the arithmetic model. Set \(N'=N+64525\) and \(L_0'=N'+1=N+64526\). The internal variables are the exterior variables, 64521 completion bits, and four Boolean tags. Index zero is the homogeneous unit. All proofs below use the protected generic bilinear group and random-oracle experiments. Brackets indicate group elements by exponent in a fixed generator.

## Amendment D

Use symmetry half sizes \((m_i)=(2^{19},2^{18},2^{16},2^{15},2^{14},2^{13},2^{12})\) and \(M_s=\sum_i m_i=913408\). Set
\[
 D=N+64527+\nu n_{\mathsf c}+2M_s
   =N+64527+\nu n_{\mathsf c}+1826816=5748252 .
\]
Choose the \(N'+1\) distinct Booleanity points \(d_0,\ldots,d_{N'}\), a distinct key point \(\rho\), the \(n_{\mathsf c}\) exterior cosets of order \(\nu\), and the additional disjoint cosets \(\mathcal K_{s,i}\) of orders \(2m_i\). All locations are mutually disjoint. For the scored placement use the order-\(2^{23}\) subgroup, which exists since \(2^{28}\mid q-1\). Reserve the symmetry cosets by descending size. After reserving any larger coset, it is a disjoint union of cosets of the next size because all these orders divide one another. This permits choosing the next coset in the unused part since the full reserved size is less than \(2^{23}\). All symmetry cosets are unions of order-\(\nu\) cosets. Choose the small exterior cosets in the remaining part. Since total \(D<2^{23}\), enough distinct singleton points remain. The identities below hold for every placement with the stated disjointness conditions, including opposite selection-tag singleton points.

Let \(Z_0,Z_e,Z_s\) be the monic vanishing polynomials of the singletons, exterior cosets, and the union \(\mathcal K_s=\bigcup_i\mathcal K_{s,i}\), respectively. Write \(Z_*=Z_0Z_eZ_s\). Both \(Z_e\) and \(Z_s\) lie in \(\mathbb F_q[X^\nu]\), since each symmetry factor has form \(X^{2m_i}-c_i\) and \(\nu\mid2m_i\). In particular \(Z_s\) is even. Let \(L_\rho\) be the Lagrange polynomial at the key point for the full domain. It is nonzero off the domain because all its numerator roots are the distinct domain points other than \(\rho\).

At \(d_0\) put \(A=0,B=e_0\), and at \(d_i\) for \(i>0\) put \(A=c_i(e_i-e_0),B=e_i\). For the selection tags use \(c_{b_j}=G_{\mathrm{out}}'(d_{b_j})\), \(j=3,4\), where \(G_{\mathrm{out}}=Z_0Z_e\). These derivatives are nonzero because the roots of \(G_{\mathrm{out}}\) are distinct. Use \(c_i=1\) for every other coordinate. At \(\rho\) use \(A=e_{b_1},B=e_{b_2}\). The left vectors at \(d_i,i>0\), span the coordinate-sum-zero hyperplane, and the left key vector has sum one. The right Booleanity vectors span the whole space. Hence the polynomial coordinate lists \(A_i\) and \(B_i\) are separately linearly independent.

An exterior constraint has \(F_t\) products \(a_{t,f}(v)b_{t,f}(v)\) and right-hand side \(v_0c_t(v)\), with the arbitrary linear coefficient vectors of the protected system, extended by zero on every completion bit and tag. Place one product at each of \(F_t\) distinct points \(p\) of its small coset by assigning \(A(p)=\nu Z_0(p)Z_s(p)a_{t,f}\), \(B(p)=b_{t,f}\). At one more point assign \(A(p)=-\nu Z_0(p)Z_s(p)e_0,B(p)=c_t\). This fits because \(F_t+1\le\nu\). At unused points set both vectors zero. The average of \(P_W/(Z_0 Z_s)\) on this coset, for \(P_W=A^\top W B\), is exactly the exterior constraint test on the ordered matrix \(W\).

Partition the extra cosets into pairs \(p,-p\), using one fixed representative per pair. The squares in each coset have order \(m_i\) as a coset. Squares from distinct cosets cannot coincide, since any two square roots differ only by sign and all cosets are closed under negation. Thus there are \(M_s\) distinct squares. Give indices \(i=0,\ldots,N'\) to the coordinates. Put \(d_j=d_{b_j}\), \(j=3,4\), within this paragraph and the tag selection construction. At every nonselection index put \(f_i(x)=x^i\). For the two selection indices set
\[
 f_{b_3}(x)=\frac1{x-d_3^2},\qquad
 f_{b_4}(x)=
 \begin{cases}
  1/(x-d_4^2),& d_3^2\ne d_4^2,\\
  1/(x-d_3^2)^2,& d_3^2=d_4^2.
 \end{cases}
\]
The definition depends only on the public placement. In the second case the distinct singletons are opposite, which is an allowed placement. Set \(U(x)_i=f_i(x)\) and \(V(x)_i=f_i'(x)\). None of the selected squares is a pole, because both of its square roots lie in the symmetry domain disjoint from the singleton points. For a pair \(p,-p\) with square \(x\), let \(R\) have rows \(U(x)^\top,V(x)^\top\), using rows to store the corresponding coefficient vectors. Its two selection-tag columns form a two-by-two matrix \(S\). The two rows on these columns are the pair of rational functions and their derivatives. For distinct squares, their determinant is \((d_3^2-d_4^2)/[(x-d_3^2)^2(x-d_4^2)^2]\), so it is nonzero. For coincident squares, put \(z=x-d_3^2\). The determinant is \(z^{-1}(-2z^{-3})-z^{-2}(-z^{-2})=-z^{-4}\ne0\). The denominators are nonzero at every symmetry square. Define
\[
 H_p=\begin{pmatrix}1/(p-d_3)&1/(p-d_4)\\
                     1/(-p-d_3)&1/(-p-d_4)\end{pmatrix},
 \quad M_p=H_p S^{-1},
 \quad J_{\mathrm{skew}}=\begin{pmatrix}0&1\\-1&0\end{pmatrix}.
\]
The determinant of \(H_p\) has nonzero numerator \(2p(d_4-d_3)\) over the product of its four indicated denominators. Hence \(M_p\) is invertible. Take the two left point rows before their point scale from \(M_pR\), and the two right point rows from \(M_p^{-\top}J_{\mathrm{skew}}R\). At \(p\) and \(-p\) multiply the corresponding left row by \(G_{\mathrm{out}}(p)\) or \(G_{\mathrm{out}}(-p)\), respectively. In the symmetry average these factors cancel. The sum of the two test values is the same as before this change of pair basis, since
\[
 (M_pR)^\top(M_p^{-\top}J_{\mathrm{skew}}R)=R^\top J_{\mathrm{skew}}R .
\]
In particular, the ordered test on \(W\) is \(U(x)^\top W V(x)-V(x)^\top W U(x)=0\). These assignments use every internal coordinate in the structured test. The moment-shift completion in Bsearch is used to compute an honest witness's canceled search masks. The Booleanity and exterior tests do not require that particular completion, so every passing Boolean input still projects to a witness of the exterior system.

Interpolate the lists \(A_i,B_i\) to degree below \(D\). For any ordered matrix \(W\) put \(P_W=A^\top WB\). Its value at \(d_0\) is zero, the other Booleanity values are \(c_i(W_{ii}-W_{0i})\), and its key-point value is \(W_{b_1,b_2}\). For any stipulated key coefficient \(\chi\), passing at the singleton points with that key coefficient is equivalent to divisibility of \(P_W-\chi L_\rho\) by \(Z_0\). Let
\[
 G=(P_W-\chi L_\rho)/Z_0,\quad
 U=D+\nu n_{\mathsf c}+2M_s-1,\quad U_e=U-2M_s.
\]
Then \(\deg G<U\), as \(\deg P_W\le2D-2\) and \(\deg Z_0=D-\nu n_{\mathsf c}-2M_s\). Decompose \(G=\sum_{r=0}^{\nu-1}G^{[r]}\), with \(G^{[r]}\) consisting of the monomials whose exponent is \(r\bmod\nu\). Denote the sum of its even residues by \(G^{\mathrm{ev}}\). The exterior constraints say \(Z_e\mid G^{[0]}\). To see this, on an exterior coset the average of \(P_W/(Z_0 Z_s)\) is the average of \(G/Z_s\) plus the average of \(\chi L_\rho/(Z_0 Z_s)\). The second term is zero: \(L_\rho\) vanishes on the coset. Since \(Z_s\) is a polynomial in \(X^\nu\) and is nonzero there, the first average is \(G^{[0]}(p)/Z_s(p)\) by the geometric sum over the roots of unity. Vanishing at each coset is equivalent to divisibility by \(Z_e\), which has exactly the exterior coset points as simple roots.

The symmetry constraints say \(Z_s\mid G^{\mathrm{ev}}\). On each pair \(p,-p\) in the symmetry domain, the sum of \(P_W/(Z_0Z_e)\) is \(2 G^{\mathrm{ev}}(p)/Z_e(p)\), since \(L_\rho\) vanishes there and \(Z_e\) is even and nonzero. Vanishing over all pairs is equivalent to divisibility by \(Z_s\), since the even part vanishes at both signs. Each symmetry coset has order divisible by \(\nu\), so \(Z_s\) belongs to \(\mathbb F_q[X^\nu]\). Division by it preserves every residue class and in particular each even residue must separately be divisible by \(Z_s\): write the Euclidean division for each residue in \(X^\nu\), and use uniqueness of the resulting remainders in the disjoint residues. Hence passing all tests is equivalent to the decomposition
\[
 G=Z_eZ_s Q_0+Z_s T_e+T_o ,
 \tag{1}
\]
where \(Q_0\) has exponents multiples of \(\nu\) and degree less than \(D\), \(T_e\) has only even, nonmultiple exponents and degree less than \(U_e\), and \(T_o\) has only odd exponents and degree less than \(U\). The residue-zero division uses coprimality of \(Z_e,Z_s\). The bounds follow by subtracting their respective monic degrees. Conversely each term in (1) satisfies the stated divisibility condition in its own residues, giving the two families of tests. Every operator in (1) is an ordinary polynomial operation independent of the evaluation scalar.

The extra test at a square \(x\) is \(U(x)^\top W V(x)-V(x)^\top W U(x)=0\). It automatically holds for every symmetric matrix and in particular for every honest moment \(vv^\top\). For a nonzero rank-one passing matrix \(W=uv^\top\), the tested function is the rational Wronskian \(f_u f_v'-f_u'f_v\) with \(f_w(X)=\sum_i w_i f_i(X)\). The rational functions \(f_i\) are linearly independent. With distinct squares, multiply a relation by the corresponding linear factor and evaluate at each pole to force its coefficient to vanish. With equal squares, first multiply by the squared linear factor and evaluate at that pole, forcing the coefficient of the second-order pole to vanish. The first-order coefficient then vanishes by the linear-factor argument. The remaining independent monomials have zero coefficients. In both cases \(P(X)=(X-d_3^2)(X-d_4^2)\) clears every denominator, so the same degree bound below applies. Write \(P(X)=(X-d_3^2)(X-d_4^2)\), \(F_u=P f_u\), and \(F_v=P f_v\). The functions are nonzero because \(u,v\ne0\), and \(F_u,F_v\) are polynomials of degree at most \(N'+2\). The Wronskian is \((F_u F_v'-F_u'F_v)/P^2\). The numerator has degree at most \(2N'+3<M_s\). Its values vanish at \(M_s\) distinct squares whose denominators are nonzero. Thus the numerator is zero. Divide \(F_u,F_v\) by their greatest common divisor to obtain coprime nonzero \(a,b\). Their equation is \(ab'-a'b=0\). Coprimality gives \(a\mid a'\) and \(b\mid b'\), hence both derivatives vanish. Their degrees are below the prime characteristic, so both are constants. Thus \(u\) is a nonzero scalar multiple of \(v\), and \(W\) is symmetric. Its Booleanity equations then force \(v_0\ne0\): otherwise a nonzero scalar multiple of \(v_i^2\) would vanish for every coordinate, a contradiction. After normalizing \(w=v/v_0\), every coordinate is Boolean and all exterior tests say it is a witness. This proves the needed rank-one classification for the whole ordered test, with no restriction on the seed form.

These tests do not add an exterior condition. The first group of singleton equations and the small-coset equations for honest moments are the ordinary witness tests and the key-tag product. The extra equations hold on all honest moments, so every exterior witness has all sixteen tag choices with the prescribed binary completion, and every passing Boolean completion projects to such a witness.

### Admissible private evaluation points

For each selection-tag index \(b_j\), the interpolation polynomial in the left list is exactly
\[
 A_{b_j}(X)=\frac{G_{\mathrm{out}}(X)}{X-d_j},\qquad j=3,4.
\]
Indeed at every singleton and exterior point the right side vanishes except at \(d_j\), where it equals the specified derivative. At the two symmetry points the tag columns in \(M_p R\) are those of \(H_p\). This gives the same two point values after multiplication by \(G_{\mathrm{out}}\). The right side has degree below \(D\), so interpolation proves the identity.

Let \(\mathcal D\) be the full QAP domain. Sample \(\tau\) uniformly from \(\Omega=\mathbb F_q\setminus(\mathcal D\cup\{(d_3+d_4)/2\})\). The midpoint is public and need only be inserted into the list of forbidden residues if it is absent. An exact sampler draws a uniform allowed rank and skips the forbidden values in order, or uses cumulative interval lengths in a sorted table. This uses only integer comparisons and additions after preparation. Use the same law for each private evaluation by the reduction. Off the domain \(G_{\mathrm{out}}\), \(X-d_3\) and \(X-d_4\) are nonzero. The difference of the two rational tag values has nonzero numerator \(d_3-d_4\) after the common factor and denominators are removed. The sum has numerator \(2X-d_3-d_4\), which is nonzero at every point of \(\Omega\). Thus \(0,A_{b_3}(\tau),A_{b_4}(\tau),A_{b_3}(\tau)+A_{b_4}(\tau)\) are distinct for every allowed draw.

The additional public preparation forms a constant number of fixed factors and entries per symmetry pair. Every denominator used in \(S^{-1}\), \(M_p^{-\top}\), the reciprocal basis and the row weights is nonzero as just proved. For a list of \(m\) nonzero field elements, store their prefixes, invert the last product, and walk the prefixes backwards to obtain all inverses using at most \(3m\) products plus one inversion. Thus all these small matrices, row weights and reciprocal evaluations use \(O(D+\log q)\) field operations in addition to the existing tables. The two singleton derivatives can be computed by multiplying all other point differences in \(G_{\mathrm{out}}\), in \(O(D)\) products. The midpoint adds one fixed field scaling. Public sorting of residue indices uses \(O(D\log D)\) comparisons of field representatives and does not involve an extra field inversion per point. The preprocessing therefore preserves the setup bound \(O(|S|+D\log D+\log q)\).

For completeness, the public polynomial tables in this mode also fit this setup bound. Let \(M=2^{23}\), \(L=2M\), and place the domain as specified in the subgroup \(\mathcal H_M\). Here \(M<2D\). A generator of the needed power-of-two subgroups is obtained from the fixed nonsquare five by raising it to the odd part of \(q-1\), followed by squaring to the desired order. This takes \(O(\log q)\) products. For a subset \(S_0\) of the domain, a length-\(M\) Fourier transform of its indicator gives the power sums \(p_j=\sum_{s\in S_0}s^j\). Let \(B(Y)=\prod_{s\in S_0}(1-sY)\). The formal derivative rule gives
\[
 \log B(Y)=-\sum_{j=1}^{|S_0|} p_jY^j/j\pmod{Y^{|S_0|+1}} .
\]
All the denominators are nonzero and can be batch inverted. For clarity, from the known logarithm \(A\) and \(B_0=\exp(A)\) correct modulo \(Y^k\), update \(B_0\) to \(B_0(1+A-\log B_0)\) modulo \(Y^{2k}\). The error \(A-\log B_0\) has order at least \(k\), so all higher terms of its exponential vanish modulo \(Y^{2k}\). Compute the logarithm by integrating \(B_0'/B_0\) with constant zero. A series inverse doubles precision by \(C\mapsto C(2-B_0C)\), since the error is squared. In each routine the product cost at precision \(k\) is \(O(k\log(2k))\) by radix-two convolution. Summing the costs over doublings is \(O(D\log D)\) for each full series operation, including the inverse subroutines, since each inverse is bounded by its last precision times its logarithm. Reversing the resulting coefficients gives the monic vanishing polynomial. Using this for the constant number of root subsets produces \(Z_0,Z_e,Z_s,Z_*\). The same bounds apply to obtaining the needed reciprocal truncations. Evaluating these polynomials, their derivatives, and the fixed shifts of n1 uses a constant number of subgroup or shifted-subgroup transforms. Batch inversion produces the fixed reciprocal point values.

For the two inverses of one remainder divisor modulo the other, write each in \(Y=X^\nu\). The roots of each reduced divisor are a subset of the subgroup of size \(M/\nu\), with no repeated roots. Evaluate the other divisor on those roots by a transform and batch invert. Interpolate the inverse values by the partial-fraction formula of n1 in \(Y\), using a transform of length \(M/\nu\), the corresponding root polynomial, and monic division with its reversed reciprocal. The result is the unique residue of degree below the divisor that has those inverse values. This supplies the fixed remainder kernels in \(O(D\log D)\) total preparation. The constant number of fixed tables and transforms uses \(O(D)\) field elements. Preparing the normalized first- and second-source exterior coefficient lists takes one fixed scaling per stored entry. Thus all of this work, together with the pair changes and the four tag scales, obeys the stated public setup complexity.

## Amendment P1

Require \(\Delta\le D\), \(\nu\mid\Delta\), \(J'=1\), \(n\le D\), and \(\mathrm{sparse\_span}=130\). Put \(L_s=\mathrm{sparse\_span}\) and use \(U,U_e\) from D. Define the regular counts and the required \(J\) by
\[
 J_o=\left\lceil\frac{U-1}{\Delta}\right\rceil,\qquad
 J_e=\left\lceil\frac{U_e-2}{\Delta}\right\rceil,\qquad
 J=J_o+J_e.
\]
Define
\[
 J_0=\left\lceil\frac{D}{\nu L_s}\right\rceil=22,\qquad
 J_1=\left\lceil\frac{\lfloor U/\nu\rfloor}{L_s}\right\rceil=42 .
\]
Here \(D=5748252,\ U=11040283,\ U_e=9213467\), so these two sparse counts hold for every allowed span. The regular quotient for the even nonzero residues begins at offset 2 within each chunk, and the regular odd component begins at offset 1 within each chunk. They require exactly the indicated interval covers, and can omit every coefficient outside those degree caps. The sparse multiple-zero list covers \(\lceil D/\nu\rceil\) entries including zero, and the sparse list for residue \(\nu-1\) covers exactly \(\lfloor U/\nu\rfloor\) such entries. All chunk shifts used by the four scaling families are below their own polynomial length cap. The cases and operations in C7 and n1 prove how this produces the complete correcting polynomial and preserves the ordered view.


## Amendment C5

Require \(d_R=k=1\), the fixed \(N,\nu,n_{\mathsf c}\) of the parameter file, integral \(0\le{\rm unused\_cols}\le35000000000\), and \(m={\rm matrix\_coeffs}\ge5510000000\). The coefficient ring is \(\mathbb Z[Y]/(Y+1)=\mathbb Z\) in its unit basis, with scalar reduction. The live packing and exact uniform seed programming are in ell and msis_cols. The zero coordinates are included in the protected scalar allowance. Positions after the live block contribute zero form coefficients and may serve the completion code. New seed indices have independent uniform scalar responses.

### Public seed rows and their failure probability

The live width is \(M_0=N+64526\). The random tables have the following input sizes \(m_i\), row counts \(d_i\), radii \(r_i=s_i-1\), degree-zero bit lengths \(b_i\), and output sizes \(P_i\).
\[
\begin{array}{c|r|r|r|r|r}
 i&m_i&d_i&r_i&b_i&P_i\\\hline
0&391693&188&2766&19&47771\\
1&47771&44&739&16&11192\\
2&11192&14&247&14&3570\\
3&3570&5&84&12&1282\\
\end{array}
\]
Input block zero contains the exterior bits. Each subsequent input block is the output of its predecessor. The guard requires \(75914746+M_0\le\ell\), \(N+1\le2^{19}\), and \(2^{253}<q<2^{254}\). Assign random table \(i\) the range starting at \(A_i=M_0+\sum_{h<i}m_hd_h\). Its entry in row \(j\), column \(t\), is \(H_{\mathsf{seed}}(\mathrm{seed},A_i+jm_i+t-1)\), for \(0\le j<d_i\) and \(1\le t\le m_i\). These disjoint ranges follow the live indices and end below \(\ell\). At the selected seed their values are jointly uniform scalars, independently of the live responses. Repetitions reuse the same response.

A table fails if a nonzero integer input row has coordinate sum zero, absolute coefficient sum at most \(2r_i\), and zero product with every random row modulo \(q\). For each possible common positive and negative mass \(1\le t\le r_i\), allowing overlap gives at most \(\binom{m_i+t-1}{t}^2\) choices. Summing and using monotonicity gives \(r_i\binom{m_i+r_i-1}{r_i}^2\). For each fixed nonzero row, at least one coefficient is nonzero modulo \(q\), because all magnitudes are below \(q\). Each independent random row gives zero with probability \(1/q\), by fixing all entries except one with such a coefficient. The probability that the table fails is at most \(r_i(m_i+r_i-1)^{2r_i}q^{-d_i}/(r_i!)^2\).

Concavity gives \(\log k\ge\int_{k-1/2}^{k+1/2}\log x\,dx\). Summing and exponentiating twice gives
\[
 (r_i!)^2\ge\frac{(2r_i+1)^{2r_i+1}}{(2e)^{2r_i}}>
 \frac{(2r_i+1)^{2r_i+1}268^{2r_i}}{1457^{2r_i}}.
\]
For the strict bound, \(e\le\sum_{j=0}^{10}1/j!+12/(11\cdot11!)<1457/536\). The first estimate bounds the tail beginning at \(1/11!\) by a geometric series with ratio \(1/12\); the second is an exact rational comparison. Use the following upper coefficients, with common denominator \(4096\):
\[
\begin{array}{c|r}
 i&K_i\\\hline
0&1587541\\
1&730364\\
2&514553\\
3&481336\\
\end{array}
\]
The guard checks \(268(2r_i+1)K_i\ge4096\cdot1457(m_i+r_i-1)\) for each row. Therefore \((2e)(m_i+r_i-1)/(2r_i+1)<K_i/4096\). Substituting in the factorial probability bound gives an upper bound \(r_i(K_i/4096)^{2r_i}/((2r_i+1)q^{d_i})\). The exact guard further checks
\[
 r_i2^{104}K_i^{2r_i}<(2r_i+1)4096^{2r_i}q^{d_i}
\]
in each row. The union probability of a single-row failure is below \(4\cdot2^{-104}\). Amendment DensityCert also bounds failure of the pair exclusion on each random layer by \(2^{-107}\). Call a code good if neither kind of failure occurs on any layer. There are at most seven random layers, so the total failure probability is at most \(7(2^{-104}+2^{-107})<2^{-101}\). This estimate is unconditional over the independent selection of the encryption seed and the oracle table, including runs with previous adversarial queries. It applies in either message experiment. No algorithm tests this event, and the completion is defined on every seed.

For encryption at \(\tau\) form all \(D\) Lagrange weights by prefix and suffix products of the point factors and the stored reciprocal derivatives, at at most \(4D\) products. Their prefixes give \(Z_0,Z_e,Z_s,Z_*\) with a declared domain order that puts each block together, or with four more product trains. At external points the system data stores the normalized \(A(p),B(p)\) from D. Accumulate all their coefficient contributions with one multiplication per nonzero point coefficient, the \(S_{\rm nz}\) task priced by the protected \(2^{30}\) reference allowance. This is the same scheduled multiplication for an arbitrary allowed pair of linear forms as for a sparse form. The fixed normalizations are done in the system encoding before instance encryption. Singletons and the extra homogeneous right-hand-side coordinates incur \(O(D+N)\) further work. For every allowed external system, the coefficient contribution takes \(O(|S|)\), separate from the fixed-mode guarded cost for the reference input.

For each symmetry coset, write its ordered square values as \(x_j=c\omega^j\), with \(\omega\) of order \(m_i\). For one side of the source combine the two Lagrange weights of each pair by the two-by-two fixed point matrix of D, including the left point factors for the left source. This yields one weight list for the \(U\) row and one for the \(V\) row. For ordinary monomial indices a \(U\)-list contributes coordinate sums \(\sum_j u_jx_j^l\). A \(V\)-list contributes derivative sums \(l\sum_j w_jx_j^{l-1}\). Compute each list with one length-\(m_i\) transform. For a coordinate \(l\), select the frequency \(l\bmod m_i\) or \((l-1)\bmod m_i\), then multiply by the stored \(c^l\) or \(lc^{l-1}\), with zero derivative for \(l=0\). The wraparound affects only the transform index, leaving the full coset factor intact. For the two selection tags use the explicit reciprocal and derivative evaluations stored at the squares. The four transform lists for both sides are sufficient. Composing the pair weights uses at most eight products per pair, and the tag evaluations and accumulations after composition use at most eight per pair. The monomial coordinate scalings use at most \(28(N'+1)\) products over the 7 cosets. With \(T_s=\sum_i m_i\log_2(m_i)/2\), the whole calculation uses at most \(4T_s+20M_s+28(N'+1)\) products.

The completion work admits an implementation with one native base-field multiplication for each multiplication counted below. Write \(p_{\rm BN}\) for the unchanged native prime in search_spread, so \(p_{\rm BN}>2^{253}\), and keep canonical field representatives. For one auxiliary multiplication at table \(i\), its two reduced integer operands lie in \([0,p_i-1]\), with \(p_i\le391739<2^{19}\). Embed both in \(\mathbb F_{p_{\rm BN}}\), take one ordinary field multiplication, and read its canonical representative. The integer product is below \(2^{38}<p_{\rm BN}\), so this recovers the exact product before reducing it modulo \(p_i\). For the reduction scan its at most 38 binary digits from most significant to least. At each digit replace the remainder \(v\) by \(2v+\text{digit}\), then subtract \(p_i\) if the result is at least \(p_i\). The invariant \(0\le v<p_i\) makes this the exact remainder algorithm. Doubling, the comparison, and the subtraction require no field multiplications. Center the resulting representative by one comparison and, when needed, one subtraction.

For an individual input coefficient in a length-\(k\) packed row, let \(z_j\) be its signed digits from Bsearch. Assemble it from the highest digit downward using Horner steps \(v\gets B_i v+z_j\). Every signed digit has magnitude at most \((p_i-1)/2\). At a step with \(h\le k\) digits included, the magnitude of the new accumulator, and also of \(B_i v\) immediately before adding the last digit, is at most
\[
 \frac{p_i-1}{2}\sum_{j=0}^{h-1}B_i^j
 =\frac{B_i^h-1}{2(s_i-1)}<2^{252}.
\]
Here PackedLimits gives \(B_i^k<2^{253}\). Thus each Horner step uses exactly one ordinary multiplication by the public \(B_i\) in \(\mathbb F_{p_{\rm BN}}\) and one addition. The integer represented by that field result is recovered uniquely by centered lifting, since \(2^{252}<p_{\rm BN}/2\). Starting directly with the leading digit leaves \(k-1\) such steps. In particular the products being charged never involve a large full-row sum. Form the homogeneous offset by summing the magnitudes of negative coefficients. To produce a completed block, sum the selected positive coefficients and the magnitudes of the unselected negative coefficients by integer additions. These are the same nonnegative moment as adding the homogeneous offset to the Boolean linear form. Its partial sums are bounded by the full packed cap, which is less than its allotted power of two by PackedLimits. The degree-zero row uses just a count of selected bits. Fixed-limb additions, selection, and binary extraction implement these sum and completion steps without field multiplications. Embed recovered coefficients into the scalar field \(\mathbb F_q\) with one sign choice and an addition or subtraction; the signed coefficients satisfy \(|v|<2^{252}<q/2\). There is no field multiplication for such conversions, at either end of the canonical field operations. The encryption products applying these coefficients to the field amplitudes themselves are charged separately at the ordinary protected unit.

The deterministic layers compute successive reduced positive powers and the packed Horner coefficients. At layer \(i\), with \(g_i\) positive packed rows, this uses \(2(s_i-1)-g_i\) products per input. The total count is \(83987<1000000\). Read the \(75914746\) coefficients of the random tables at the seed addresses in C5. For each such table sum the entries selected by its Boolean inputs in the scalar field and extract the fixed 254-bit expansions of those residues. Count the selected bits for the degree-zero direction. These operations use queries, additions, selections and binary extraction.


At encryption use \(264\) products to scale the amplitudes by \(Z_*(\tau)\) and at most \(189(391693+1)+45(47771+1)+15(11192+1)+6(3570+1)+3(1282+1)+2(459+1)+2(162+1)+2(60+1)\) to apply them to the ordinary input and homogeneous coefficients. The successive negative powers of two on each completion direction use doubling and signs. Add the contributions on overlapping coordinates. Including the later-table preparation above, this uses at most \(76458695\) products. The completion on decryption uses at most \(1000000\) products.

For the other powers and corrections, individually powering each needed \(\tau\) exponent and each inverse scale uses at most \(508(2J+2\Delta+D/\nu+2J_0+2J_1+20)\) products. Allow 1016 ordinary target multiplications for power and tag setup at 1872 base-field products each. The remaining linear arithmetic takes at most \(20D+20(N+64526+J+\Delta)+4T_s+20M_s+28(N'+1)\) products. Substituting \(D=5748252,J\le9890,\Delta\le D,J_0+J_1=64\) gives the five bounds \(5851773412,\quad1901952,\quad303504920,\quad45986016,\quad76458695\) for powering, target setup, linear work, the separate Lagrange allowance and all completion arithmetic. Their sum is \(6279624995<16530000000\le3m\). The external coefficients use their separately protected allowance. All needed seed answers fit the guarded indices and are cached. Each source point uses one fixed-base scalar multiplication. Target arithmetic uses the explicit native bounds in search_spread.

The guard also requires \(m_i<2^{b_{i,0}}\) on every input block using the listed degree-zero capacities in Bsearch. This ensures that each degree-zero completion uses at most its allocated bits.


## Amendment ell

Set \(\ell=N+64526+{\rm unused\_cols}\). Interpret the live coefficient input as one vector in \(\mathbb F_q^{N+64526}\) with each position copied exactly once, including its homogeneous coordinate. The remaining positions hold zero input. In index order starting at zero, the live indices are \(0,\ldots,N+64525\). Their responses \(a\) at the selected seed are independent uniform scalars at the original column-index interface. The packing commutes with modular reduction and preserves the Euclidean and maximum coefficient norms and nonzeroness by coordinate equality. The actual programmed challenge dimension is in msis_cols. The next \(75914746\) addresses are used by the random tables of C5 and do not enter the form matrix.

## Amendment msis_cols

The challenge width is \(N+64526\). It programs exactly the live block of \(H_{\mathsf{seed}}\) at the selected seed. All other answers at this seed and all answers at other seeds are independent lazy draws. Uniform challenge entries create the same oracle and seed law as encryption, including at repeated accesses. The reduction uses the same challenge for any norm and kernel test, with rank one because \(k=d_R=1\).

## Amendment msis_bound

Set the Euclidean search radius to \(2\). Write \(K=\mathbb F_q[T]/(T^2-5)\) and \(L=K[J]/(J^2-T)\), with both extensions justified in C6. The ordinary comparison matrices have scalar entries in \(\mathbb F_q\). For the field-stack interface extend their row spans to \(K\) and use the \(K\)-linear form \(Z(v)=J(v_0+T\langle a,v\rangle)\) on \(K^{N+64526}\). For this interface a kernel vector is a nonzero row-space vector over \(K\) with \(Z(v)=0\). If a nonzero integer vector \(x\) reduces to a nonzero \(K\)-scalar multiple of such a kernel vector, then \(x\bmod q\) is base-field valued and \(Z(x\bmod q)=0\). Its two base-field coefficients in \(1,T\), before multiplication by \(J\), give separately \(x_0=0\) and \(A x=0\bmod q\). Thus every short multiple gives the nonzero challenge solution with the same Euclidean and infinity norms. This is a statement about every kernel vector and every valid short multiple in the revised domain.

For lifting an individual \(K\)-line, divide by one nonzero coordinate; the line has a nonzero \(\mathbb F_q\)-vector exactly when all normalized coordinates lie in the base field. Indeed a base-field representative would have these same coordinate ratios. In that case this normalized vector determines all base-field representatives, up to scalar in \(\mathbb F_q^*\), and one applies the radius-two procedure below. Otherwise the line has no integer short multiple. The ordinary row-space dimensions of matrices with base-field entries are unchanged by extension, because the nonzero minors are unchanged. The guessing fiber is still the original one over \(\mathbb F_q\); extension does not change the probability of any event.

For polynomial-time Euclidean lifting at radius two, choose any nonzero residue coordinate \(j\) of the kernel vector. A possible solution has at that coordinate an integer in \(\{-2,-1,1,2\}\), since the solution is a nonzero modular scalar multiple and \(2<q/2\). For each of these four possibilities solve the scalar using the inverse coordinate, center every other residue in \((-q/2,q/2)\), and check the positive squared norm is at most four. This enumerates all valid possibilities, costs \(O(N)\) field operations plus a single inversion and bit arithmetic polynomial in \(\log q\), and returns the stated solution or failure.

The replacement for the full heavy-stack statement uses the same Euclidean short-multiple definition in all three parts. As in the reference terminology, a stack is heavy exactly when its maximum fiber mass exceeds the named threshold \(\theta\). Here \(\theta=3/(4g)\). A short multiple in the amended model is an integer vector \(x\) whose reduction is a nonzero relative scalar multiple of the kernel vector, with \(0<\|x\|_2\le2\).

**Rank and existence for every heavy stack.** Use \(\operatorname{gp}\) for the maximum fiber mass of the unshifted bounded search sampler \(r\) of Bsearch. The raw-heavy proof in that section shows that any nonzero ordinary space above \(\theta\) is a line with a short generator \(x\) supported on at most three exterior coordinates, with each nonzero entry \(+1\) or \(-1\). In particular \(x_0=0\) and \(0<\|x\|_2\le\sqrt3<2\). For a stack with arbitrary \(K\) entries, expand each row into two ordinary rows along \(1,T\). Since \(r\) is base-field valued, every relative fiber equals the corresponding fiber of the expanded ordinary stack. A heavy nonzero expanded space is therefore \(\mathbb F_q x\), and its original relative row space, if nonzero, is \(Kx\). For any nonzero kernel vector \(v\) on that line write \(v=c x\) with \(c\ne0\); the integer \(x\) then reduces to \(c^{-1}v\). Linearity gives \(Z(x)=0\), and the two base coefficients show that \(x\) is a nonzero Euclidean solution to the costed SIS challenge. The zero space has rank zero and no nonzero kernel vector. An effective ciphertext fiber has probability at most the unshifted one by averaging its translates, so these rank and lifting statements also hold for any effective fiber whose atom exceeds \(\theta\). This proves both parts of B.8 for the entire ordinary and relative domains and for every seed, without assuming a passing test.

**Conversion for every short multiple.** For any ordinary or relative kernel vector and any Euclidean short multiple, the independent coefficients of \(Z\) give \(x_0=0\) and \(A x=0\bmod q\). The identity embedding preserves its exact squared Euclidean norm. It therefore solves the costed SIS instance. This completes the third part of B.8 without a rank, guessing, or passing restriction. In particular all three statements use radius two with one consistent norm, including their implication for the reduction. The four-coordinate-residue trial above gives the complete amended lifting step for the same norm. No reference inverse bound or hypothetical infinity-radius conversion is used to make a radius-two output. I1–I6 can retain the original one-vector reference statement, whose mathematical sampler and norm have no change; their hypothesis checks are independent of this direct proof for the actual mask law.

## Amendment msis_norm

Set \({\rm msis\_norm}=2\), Euclidean. The bound-two radius, exact identity packing, universal rank and lift existence, conversion for every Euclidean short and complete enumeration in msis_bound all concern the same norm and radius. Specifically for every raw-heavy nonzero relative kernel vector the signed generator \(x\) of support at most three is valid, and for every qualifying \(x\) the sum \(\sum_i x_i^2\) is unchanged by packing. The lower cutoff \(\theta_c=34565763/(100000000000g^2)\) used by the actual comparison monitor includes further passing marks. C7 proves that each such good mark has a Boolean row-space generator with homogeneous coordinate one, and hence has no kernel. Its target reduction proof uses no lifting premise for these extra marks.

## Amendment C6

Require \(n=2\) and \(n\mid(q^2-1)\). There are two relative field slots over \(K\) in \(L\). The scalar of the bilinear group and each physical ciphertext cell is still \(\mathbb F_q\). Since \(q\equiv2\pmod5\), quadratic reciprocity gives that 5 is a nonsquare in \(\mathbb F_q\). Since \(q\equiv1\pmod4\), \(-5\) is also a nonsquare. The norm of \(T\) from \(K\) is \(-5\), so \(T\) is a nonsquare in \(K\) and the second quadratic extension is a field. Its relative Frobenius \(\sigma(x)=x^{q^2}\) fixes \(K\), sends \(J\) to \(-J\), and has square the identity. The two coordinates in the basis \((1,J)\) of the form \(Z(v)\) are zero and \(v_0+T\langle a,v\rangle\). Its random scalar input still comes from the exact programmed seed row. The mask exponent uses the base-field coefficient \(\langle a,v\rangle\), while the kernel and tied classification use the relative row space. These are the actual components used below.

For an assignment \(w\) take the relative honest U and V weights to be \(Z(w)^2\) and \(Z(w)\sigma(Z(w))=-Z(w)^2\). These lie in \(K\) and are nonzero because \(w_0=1\). Divide both by \(Z(w)^2\) when moving between the honest relative representation and the normalized ordinary stack in the implementation. This produces the honest normalized stack \((ww^\top,0,-ww^\top)\). The actual key weight is the scalar one, as verified in C7 and n1. The single field tower here is for the relative formal stack and kernel equations. The separately described BN254 target-field arithmetic in search_spread works over its native base prime \(p\).

## Amendment C7

Use \(\mathrm{ordered\_view}=1\) and \(\mathrm{right\_mask\_mode}=1\), with the independent right-source perturbation specified below. Require \(K_1=K_2=1,\ n=2,\ \lambda=100,\ 2^{93}<g\le2^{96},\ 2097152\mid g,\ \theta=3/(4g)\). On a good code the effective-mask comparison cutoff is \(\theta_c=34565763/(100000000000g^2)\). There is one ordinary bilinear cell, with emitted key weight one. The actual view below replaces the old symmetric stack by an ordered bilinear matrix and a coefficient row space from the centered search mask. The actual correctness weight and post-search normalization are given here and in Targets. The independent proof of the view covers all identities, not only those of high probability.

The guard also checks the numerical bounds for the quantitative Gaussian comparison. Put \(d=1048576\) and use the width numerators \(r_i\) from Bsearch, starting with \(r_0=d\). Let \(R=Nd^2+\sum_{i=1}^{L} n_i' r_i^2\) and \(S_4=Nd^4+\sum_{i=1}^{L} n_i''r_i^4\), where \(L\) is the number of positive-width completion blocks. Increase the final completion count by eight in \(n_i'\) and by twenty in \(n_i''\). The four tags add four to each count, and the diamond adds four to the variance and sixteen to the fourth-power sum. The guard checks \(R=1437668340229886361\) and
\[
 48d^2\,165^2<R<48d^2\,166^2,\qquad 8000\cdot48^2 S_4<72\cdot256R^2 .
\]
These are the variance interval and fourth-power inequality used in search_spread. The guard checks \(10(N+47771(2028138/1048576)^2)h^2(1-2/2^{186})>6\) and \(4h\cdot166=1\) using \(h=1/664\), giving the combined exterior and first-completion tail estimates. The exterior half-width exceeds this h in both comparisons. It checks \(r_L/(2d\,165)<47/250\) for the diamond half-width, which implies the \(47/250\) bound used below. The integer expressions in the guard clear positive denominators.


For the discrete anchor comparison set \(S=4R-16r_L^2=5699778531529362468\) and \(V=489420366575383313159431340878641\), where \(V\) is the fourth-power sum of the ordinary signed boxes given in search_spread. The additional exact guard requires \(72\cdot16S^2>16000\cdot48^2V\), \(62500\cdot48r_L^2<8836R\), and \(10000\cdot48r_L^2<361S\). The first is the needed fourth-power bound, and the next two give \(W/\sigma_0<94/250\) and \(W/s_0<19/100\). It also requires \(1000000S\,2^{196}>1987^2R(2^{98}+1)^2\) and \(S\,2^{186}>48d^2\,2^{200}\). These yield \(s_0>1.987\sigma_+\) and \(s_0>2^{100}\) using \(\sigma_+=\sigma_0+2\), \(2/\sigma_0<2^{-98}\), and the lower guard on \(g\).

### Source arrays and target

Choose the protected uniform seed independently of all groups, statement variables, and private field draws. Obtain the live offsets by reading the seed-oracle indices in ell. Read the code entries from the disjoint addresses in C5. All later power-moment tables are fixed by the guarded shape.

Draw \(\pi,\delta,s,\zeta_0,\zeta_1\) independently uniformly nonzero, \(\alpha\) uniformly in the field, and \(\tau\) uniformly from the prepared admissible set \(\Omega\) in D. Independently draw the bounded centered integer search vector \(r\) of Bsearch and uniform seed offsets \(a\) as in ell. Independently draw \(\mu_0,\ldots,\mu_{263}\) uniformly in \(\mathbb F_q\). Define the additional right-source polynomial perturbation by
\[
 \widehat B_i(X)=B_i(X)+Z_*(X)\sum_{j=0}^{263}\mu_j h_{j,i},
\]
where the public directions \(h_j\) and the honest completion are specified in Bsearch. Thus \(\widehat B_i\) agrees with \(B_i\) at every QAP point. Publish \(L_i=\pi A_i(\tau)\) in G1, \(R_i=\delta(\widehat B_i(\tau)+s(r_i+a_i))\) in G2, and \(S=\delta s\) in G2. The polynomial perturbation is independent of \(r\) and is not part of the sampler, the search scalar or its public center. For every vector with its prescribed completion, \(\widehat B_v=B_v\) as polynomials because all \(h_j(v)=0\). In particular the honest identity below applies with the independent sampled \(r(v)\).

For ciphertext comparison analysis only, put \(\xi_j=Z_*(\tau)\mu_j/s\) and \(t=r+\sum_j\xi_jh_j\bmod q\). At each fixed \(\tau,s\) from their allowed support, \(Z_*(\tau)/s\ne0\). Multiplication by it gives a bijection of the tuple of uniform \(\mu_j\) to the tuple of \(\xi_j\), whose joint law is uniform and independent of every other private coin, the seed and \(r\). Under this change of variables the exact same publication satisfies \(R_i=\delta(B_i(\tau)+s(t_i+a_i))\), with all other exponents identical. Thus we can analyze all formal comparisons using \(t\) while the actual algorithm samples and searches \(r\). In particular all fixed-effective-mask polynomial degree arguments below use the independent coordinates in this equivalent experiment. Send the following two lists of additional G1 exponents:
\[
 \zeta_0\tau^{\nu a}\quad(0\le a<L_s),\qquad
 \zeta_1\tau^a\quad(0\le a<\Delta,\ a\text{ odd},\ a\not\equiv\nu-1\bmod\nu).
\]
For \(0\le j<J_0\) send in G2 the sparse residue-zero correction \(\pi\delta Z_*(\tau)\tau^{j\nu L_s}/\zeta_0\). For \(0\le j<J_1\) send the sparse odd correction \(\pi\delta Z_0(\tau)\tau^{j\nu L_s+\nu-1}/\zeta_0\). For \(0\le j<J_o\) send the regular odd correction \(\pi\delta Z_0(\tau)\tau^{j\Delta}/\zeta_1\). For \(0\le j<J_e\) send the regular even correction \(\pi\delta Z_0(\tau)Z_s(\tau)\tau^{j\Delta+1}/\zeta_1\). These are the matched correction types for the two G1 lists. The shift by one in the even correction changes each allowed odd residue to an even nonmultiple without using the evaluation point as a discrete logarithm.

The key is \(\kappa=\pi\delta L_\rho(\tau)\ne0\). Publish one target element \([\alpha\kappa]_T\), the seed, and \(m_b\mathbin{\oplus}H_{\mathsf{key}}([\kappa]_T)\). For an honest Boolean corner \(v\), let \(d_v=v_{b_1}v_{b_2}\). Pair its ordinary source sums and subtract the correction polynomial \(Z_0(Z_eZ_sQ_0+Z_sT_e+T_o)\), evaluated at the private point \(\tau\) as in n1.
The subtraction is at scale \(\pi\delta\) in the target group. The ordinary correction follows from the decomposition in D. The exponent remaining after subtraction is
\[
 d_v\kappa+\pi\delta A_v(\tau)
       s(r(v)+a(v)).
\]
This proves the honest pairing identity with the actual constant key weight one. The form used for seed and comparison classification is independent of this emitted weight.

### Full ordered view for the guarded construction

The following theorem is the replacement of lem:view under the amended construction. Its hypotheses quantify over every guess-free target expression \(F\), every \(\chi\in\mathbb F_q\), and every pair \(t,t'\) of fixed effective vectors in the entire ordinary coordinate space. They have no rank, probability, completion, or witness hypothesis. A fixed-effective-mask identity means equality for every allowed tuple of the other private scalar coins in the equivalent publication experiment above, with the seed fixed. The tests in clause (a) are the ordered tests of Amendment D. Both the passing object and the fiber object are specified because encryption publishes an ordered bilinear cell.

(a) **Passing and fiber certificate.** If \(F=\chi\kappa\) identically at \(t\), write \(W\) for the ordinary array pairing coefficient matrix, and let \(V\) be the coefficient row space of the G1 polynomial vector paired against the ordinary right array. Then \(W\) passes every ordered Booleanity, exterior, and symmetry-coset test of Amendment D, and \(W_{b_1,b_2}=\chi\). Put \(W_U=W,\ W_V=-W\), with second relative \(U\) slot and alpha sector zero. These component matrices satisfy all three relative field ties. The row space of every component is contained in \(V\). There is a fixed right-hand side \(b_F\) for the coefficient equations \(A_F t=b_F\), with \(A_F\) a row-basis matrix of \(V\), determined by the coefficients of \(F-\chi\kappa\).

(b) **Exact locus and formal case.** If an identity exists at \(t\), the full set of fixed-vector identities is exactly \(A_F t'=b_F\). In particular, \(V=0\) then implies a formal identity for every vector, \(W=0\), and \(\chi=0\).

(c) **Coincidence bound.** For each fixed vector at which this equality is not an identity, the coincidence probability over the valid private coin law is at most \(d_f/(q-D-1)<\varepsilon_f\), where \(d_f=3D+12\).

(d) **No formal key.** No guess-free target expression is formally \(\chi\kappa\) for nonzero \(\chi\).

(e) **Source groups.** For either source group a formally distinct pair has coincidence probability at most \(\varepsilon_f\) for every fixed effective vector.

On a good code, at an identity with \(V\ne0\) and an effective atom above \(\theta_c\), \(W\) is a nonzero symmetric rank-one matrix with row space \(V\). Its normalization is a Boolean witness. The first-mark, extraction, and recovery interfaces below use this stronger conditional conclusion, while the ordered passing and exact locus clauses hold for every fixed-mask identity.

### Degrees and the search-fiber view

For a fixed seed, its code coefficients and its live offsets, a guess-free target expression is a linear combination of bilinear source products, the target generator and the \(\alpha\kappa\) item. Source operations preserve linearity, target operations preserve this representation, and the inverse output of the name oracle negates the expression. For operand guesses include separate variables for all three groups. In particular a fresh authorized name result adds at most the inverse formal expression and no new algebraic operation besides a negation. All coefficients are fixed by the symbolic execution.

Clear \(\zeta_0\zeta_1\) to get polynomial degree at most \(d_f=3D+12\). The left list has degree at most \(D+2\). The right noncorrection list has degree at most \(D+3\) even allowing search coordinates as variables. Each right correction numerator has degree at most \(2D+2\). The sparse residue-zero monomial times \(Z_*\) has degree below \(2D\) since its shift is below \(D\). For the odd corrections, regular and sparse, the shift is below \(U\), hence \(\deg Z_0\) plus the shift is at most \(2D-2\). For the regular even correction, \(j\Delta<U_e-2\); its shift \(j\Delta+1<U_e\), so adding \(\deg(Z_0 Z_s)\) gives at most \(2D-2\). In all these estimates the two independent scalar factors \(\pi\delta\) contribute at most two more degrees. The target item has degree \(D+2\). Clearing the two scale factors and allowing guessed variables leaves the stated bound, also for differences and comparisons to \(\chi\kappa\).

For a nonzero polynomial under the actual coin law, the chance of zero is at most its total degree divided by \(q-D-1\), also at fixed effective masks and fixed seed, code coefficients and live offsets. To prove the required version of the root bound, order \(\tau\) first, followed by the independent scalar variables and any independent guesses. At each step the new scalar is uniform on a set of size at least \(q-D-1\) conditional on earlier variables. Expand in the last variable and let \(j\) be its degree. The leading coefficient is a nonzero polynomial in earlier variables of degree at most \(d-j\), and its chance of failure is bounded by induction. If it is nonzero at the earlier values, at most \(j\) values of the last variable yield zero. Adding the two probabilities proves the claimed bound for degree \(d\). This proves a bound \((3D+12)/(q-D-1)\) for every coincidence in this branch. It is smaller than the existing \(\varepsilon_f=(3D+73)/(q-D)\), since
\[
 (3D+73)(q-D-1)-(3D+12)(q-D)=61(q-D)-(3D+73)>0
\]
using \(D<2^{23}\), \(q>2^{253}\), and the guarded \(n=2,K_1=1\).

For any guess-free formal expression \(F\), write \(f_i\) for the aggregate G1 coefficient polynomial paired with \(R_i\). It is a linear combination of G1 exponents independent of \(s,\delta,\alpha\) and the effective mask. All dependence of \(F-\chi\kappa\) on that vector is exactly \(\delta s\sum_i f_i t_i\). For each distinct monomial appearing in \(f=(f_i)\), take the vector of its coefficients. Let \(V\) be their span in \(\mathbb F_q^{N+64526}\). This is the ordinary recorded row space and the mark stack kernel space. Once one fixed-effective-mask identity holds, every replacement of the effective mask in the same affine fiber for these coefficient rows preserves it. Conversely any other fixed-effective-mask identity at the same target multiple must lie in that fiber by the displayed dependence. The step-generator and seed offsets are fixed in this comparison. When an identity exists at one effective mask, \(V=0\) if and only if it holds formally across all effective masks. This proves both directions of the amended locus statement.

Let \(W\) be the coefficient matrix of \(L_i,R_j\) pairings. The \(\pi\) coefficient of \(f_j\) is \(A^\top W_{*,j}\), while the generator and the two scaled power lists have no \(\pi\). The spanning vectors of D then show that the row space of \(W\) lies in \(V\). In the neutral two-\(\zeta\) sector of \(\pi\delta\), set \(s=0\). The polynomial relation at these coefficients is
\[
 P_W+Z_0(Z_eZ_s Q_0+Z_s T_e+T_o)=\chi L_\rho .
\]
The sparse residue-zero products supply only multiples of \(Z_eZ_s\) with powers in residue zero. The sparse odd and regular odd products supply only odd powers. The regular even products supply \(Z_s\) times powers of even residue different from zero, because the first-source odd exponents omit residue \(\nu-1\) and the right corrections shift by one. A pairing at unmatched scales has a nonzero Laurent exponent in \(\zeta_0\) or \(\zeta_1\), so contributes nothing in this sector. The neutral formal polynomials may have degrees above the intended decoder intervals due to arbitrary choice of first-source index in the last chunk. This does not affect the implication: the correction terms still have the indicated residue supports and divisors for every coefficient that occurs. Hence at the singleton points the prescribed values must pass, and the resulting \(G\) satisfies both divisibility tests of D. This includes the symmetry-coset tests and \(W_{b_1,b_2}=\chi\). The independent \(\alpha\) coefficient cannot contribute to these terms or to the key. If \(V=0\), the spanning argument gives \(W=0\), and evaluating at \(\rho\) gives \(\chi=0\). Thus the key has no guess-free formal expression. These assertions give the QAP and coincidence components of the amended view jointly with the exact affine fiber.

For source relations, G1 is search-independent. In G2 the \(\delta\) coefficient at \(s=0\) is a fixed scalar combination of the \(B_i(\tau)\); the correction scales carry \(\pi\) and inverse \(\zeta\) so cannot contribute to it. The linear independence of the \(B_i\) from the points \(d_i\) makes all \(R_i\) coefficients zero in any source identity at fixed effective masks. All remaining source terms are search-independent. This proves the source-coincidence assertion for every fixed effective mask. The target inputs (generator and \(\alpha\kappa\)) are also search-independent.

For the fixed-effective-mask view use the relative ordered stack \((W,0,-W)\) over \(K\), with zero alpha stack. The polynomial identity from the mask still uses the base-field coefficient row, while the three field ties act on \(Z\). Since \(\sigma(Z)=-Z\) on the coordinate column of relative forms, \(\sigma^2(Z)=Z\), and \(W_U=W\), \(W_V=-W\), the exact relative ties are
\[
 W_U\sigma(Z)=W_VZ,\qquad
 W_U\sigma^2(Z)=\sigma^2(W_U)Z,\qquad
 W_V\sigma^2(Z)=\sigma^2(W_U)\sigma(Z).
\]
They hold on every fixed-effective-mask identity regardless of rank or mass. The amended B.4 view comprises both the ordinary coefficient space and the ordered cell matrix. The coefficient space specifies the affine search fiber. The ordered cell matrix specifies the passing tests and field ties. Its row space is contained in the coefficient space, with equality for the good marks proved below. The component matrices pass the same ordered tests with their signs by linearity, and preserve the same checked key corner in U0. The relative form uses the true single field action \(\sigma\) on \(L/K\); these equations do not require separate projected ties with unrelated signs. The simultaneous affine fiber and collision conclusions already proved are unchanged by this field-stack encoding.

### Guessing probability and the amended classification

At the raw-heavy threshold \(\theta=3/(4g)\), Bsearch and msis_bound prove the unconditional classification and Euclidean statements for every stack. For the actual comparisons on a good code use fibers of the effective mask \(t\), and the lower cutoff \(\theta_c=34565763/(100000000000g^2)\). The power-moment and weighted density argument in Bsearch bounds every rank at least two by that cutoff, including arbitrary nonpassing stacks. Rank zero cannot give a nonformal fixed-effective-mask identity by the source argument above. Thus a guess-free, formally different comparison that becomes an identity after fixing the effective ciphertext mask has a rank-one good mark when its coefficient space's maximum fiber mass exceeds \(\theta_c\). Here the rank test and atom use \(\operatorname{gp}_{\rm eff}\) as defined in Bsearch. The separate raw-heavy assertion uses \(\operatorname{gp}\). This includes the entire interval \((\theta_c,\theta]\) with the same passing classification below. Ncmp and Targets use the good-kernel deduction and charged comparison bounds for this monitor.

For such a rank-one fixed-effective-mask identity write \(f_i=h\,v_i\) with \(v\ne0\) and \(h\) a polynomial, since every coefficient row is proportional to \(v\). Consider the \(\delta\) sector with \(\pi\)-degree zero and \(s=0\). Its terms paired with \(R_i\) come from the G1 generator or one of the two independent power scales. All corrections and the key terms contain \(\pi\), and the step-generator terms vanish at this specialization. Separately for each generator or power-scale degree, the equation is \(h_0(\tau)B(\tau)^\top v=0\). No other factors occur because there are no other G2 bases without \(\pi,s\) and with \(\delta\). The second factor is a nonzero polynomial by the independent \(B_i\) of D. Therefore every \(h_0\) is zero. Thus the aggregate \(f\) has only its \(\pi\) part from the \(L_i\). In particular \(W\ne0\), because otherwise this whole part would also vanish. Its row space is contained in the rank-one space \(V\), so \(W\) has rank one and has row space \(V\). The Wronskian part of D makes it symmetric and the remaining tests give a normalized Boolean witness spanning \(V\). This exhausts the good cases. In particular \(w_0=1\) implies \(Z(cw)\ne0\) for every nonzero relative scalar \(c\).

For the full tied classification, consider any stack of \(K\)-matrices satisfying the three relative ties and the ordered Booleanity and Wronskian tests, whose row space \(\mathcal V\) over \(K\) has dimension at most three and no nonzero relative kernel vector. The restriction of \(Z\) is injective there, with image in the one-dimensional \(K\)-line \(JK\). Thus \(\dim_K\mathcal V\le1\), a consequence of the kernel condition for this form. Every dimension-two or dimension-three space has a kernel given by the usual linear dependence in that image, whether or not it has a base-field kernel. For example, for two independent vectors \(u,v\) their combination \((Z(v)/J)u-(Z(u)/J)v\) is a kernel vector when at least one image is nonzero. If both vanish, either vector is itself a kernel vector. In particular the original rank-two counterexample is classified on the kernel side in the actual relative row-space convention. The same dichotomy holds for ordinary base-field matrices extended to \(K\).

In dimension one each nonzero component matrix has rank one and is symmetric by the Wronskian test. The Wronskian argument in D applies over \(K\) because the \(\mathbb F_q\) test points remain distinct roots, their number still exceeds the degree, and the characteristic is still \(q\). Thus the component matrices are scalar multiples of \(vv^\top\) for a row-space generator \(v\). Any nonzero component forces \(v_i^2=v_0v_i\) for all \(i\), so \(w=v/v_0\) is defined and has all coordinates in \(\{0,1\}\subset\mathbb F_q\), with \(w_0=1\). Write \(W_U=\xi ww^\top\), \(W_V=\xi'ww^\top\) with \(\xi\in L,\xi'\in K\). The first tie implies \(\xi'=-\xi\), since \(ww^\top Z=wZ(w)\ne0\) and \(\sigma(Z)=-Z\). In particular \(\xi\in K\) and U1 is zero. Dividing by the nonzero honest relative U weight gives the unique coefficient of the honest stack. In the normalized representation the coefficient is \(\xi\) itself. For the physical base-field matrices this coefficient belongs to \(\mathbb F_q\), because it is the homogeneous diagonal entry of \(W_U\), using \(w_0=1\). The auxiliary relative theorem allows arbitrary \(K\)-matrices and their coefficients in \(K\). Dimension zero gives the empty decomposition. If the exterior tests also pass, any nonzero cell forces them on the same assignment, so the only possible nonzero coefficient is on a witness. This proves the entire relative kernel-free classification for the required range of dimensions, without a usability restriction on passing rank. Usable here means passing and tied. Good marks separately have rank one by the sampler and have no relative kernel because the form is nonzero on the Boolean generator. The relative Moore assertion holds for \(d\le2\): a nonzero linearized polynomial even after shifting the Frobenius powers has degree at most \((q^2)^{d-1}\) in the shifted inputs and cannot vanish at all \((q^2)^d\) linear combinations of \(d\) independent entries over \(K\).

### Use of the complete view in the dependent results

The coefficient equations and test predicate in the theorem above replace the passing-stack clause for the new ciphertext, stated on the entire fixed-mask domain. The following verifies the view demands of the protected dependency graph.

For lem:init, clause (e) holds at each fixed effective vector, so summing over its law keeps the same bound on each distinct received source pair. The two received target exponent expressions are independent of the effective vector and give the analogous comparison by clause (c). This establishes the initial ledger in Ncmp.

On a good code, for lem:charged, fix an arbitrary guess-free difference or potential key expression of the unstopped symbolic run. By clauses (a) and (b), the entire locus is one fiber of \(V\), including identities with ordered passing matrices of larger rank. If the expression is formally distinct from the target multiple, this \(V\) cannot be zero. If its fiber mass is at most \(\theta_c\), it is charged by that bound, and off the locus clause (c) gives the polynomial coincidence bound. If its mass is above \(\theta_c\), the rank-two estimate and the rank-one argument imply that \(W\) is symmetric, passing, tied, and spans \(V\). This proves the exact partition of all cases used in the charged-mark proof. Indexed name operations insert negatives of their expressions, preserving these formal identities and degrees.

For lem:extractor, every good mark therefore has a symmetric passing tied stack. At a good mark the cell's row space equals \(V\) and has no kernel. Its normalized witness and the independent probe test are established in Targets. If two target expressions are formally equal, clause (b) applied to their difference at all vectors gives \(V=0\) and \(W=0\), so their cell sketches agree. The analogous source-invariance argument is in the source part of the view proof. These statements discharge the good-stack and formal-equality demands separately.

For lem:reduction, a good mark again has the same usable symmetric tied stack. The recovery requirement supplied by the original hidden-basis coefficient matching is replaced by the exact gradient identity for the new ordinary arrays. At a good mark the entire coefficient vector is \(f=h v\), with row direction \(v\) spanning the cell row space. Its formal derivative in the effective vector equals \(\delta s h v\). The private evaluation and reverse pass in Targets recover this same row space at the stated error and time bounds. They operate on the assigned ordinary expressions and respect formal equality. The full class of private trials and the algebra used for every one are specified there. Thus the view supplies the usable-stack and recovery inputs to the reduction.

The rank-one classification theorem in D remains a statement about every nonzero rank-one passing matrix. Its symmetry proof is unconditional at that rank. The tied classification in C7 covers the whole kernel-free relative domain specified there. At higher rank the universal view uses the amended ordered predicate and the full coefficient locus. The charged, recovery, and sketch proofs have been verified against those statements. The full view and each dependent result use the same monitored distribution and unchanged error bound at the theorem targets.

### Algorithmic scope

The fixed selected mode is dispatched on the protected field, external shape and security parameter, using the predicate of C5 and C7. On other domains and shapes the original selector and construction are used. The fixed-domain finite counts in the operation amendments and search_spread bound every operation in this branch. The usual asymptotic bounds for the selector follow by taking the maximum of the protected branch's constants and the finite ratios of the displayed operation bounds to the stated asymptotic scales at this guarded shape. The proof's actual extraction and correctness equations are proved for every admitted parameter tuple, independently of the dispatch. The extraction, reduction and ledger obligations using this view are proved in Ncmp and Targets below.


## Amendment n1

Set \(n_1=N+64526+L_s+\Delta/2-\Delta/\nu\). The ordinary first-source list has \(N+64526\) entries, and the sparse powers list has \(L_s\). The regular list includes the \(\Delta/2\) odd exponents below \(\Delta\), except one position of residue \(\nu-1\) per length-\(\nu\) chunk. This gives the declared \(n_1\) for every admissible parameter set. Each is a single fixed-base multiplication with exponent prepared in C5.

### Combining a Boolean corner

Given an exterior witness \(w\) and any four tags, fill the 64521 completion bits to obtain \(v\). Sum the selected ordinary G1 and G2 entries. For this Boolean \(v\) let \(d_v=v_{b_1}v_{b_2}\) and apply (1) to \(P_v=A_vB_v\) with \(\chi=d_v\), obtaining \(Q_0,T_e,T_o\). The source operands for corrections are the MSMs on the sparse or regular G1 lists, formed separately for each matched right entry:
- For each residue-zero coefficient of \(Q_0\) at exponent \(j\nu L_s+\nu a\), use list index \(a\) with its sparse residue-zero correction. Their pairings give the \(Z_*\) multiple of \(Q_0\).
- For each missing odd coefficient of \(T_o\) at exponent \(j\nu L_s+(\nu-1)+\nu a\), use list index \(a\) with its sparse odd correction. Their pairings supply that residue of \(Z_0T_o\).
- For any other coefficient of \(T_o\) at exponent \(j\Delta+a\), use regular index \(a\) with its regular odd correction. Their pairings supply the remaining part of \(Z_0T_o\).
- For a coefficient of \(T_e\) at exponent \(j\Delta+a'\), where \(a'\) is an even nonmultiple, use regular index \(a'-1\) with its regular even correction. This index is odd and not \(\nu-1\bmod\nu\). Their pairings supply \(Z_0 Z_s T_e\).

All four families exactly partition the indicated coefficient intervals, with no need to pair a power outside a list. Pair the ordinary selected sums and subtract the four correcting contributions. Their sum at scale \(\pi\delta\) is precisely \(Z_0G\); the honest pairing identity in C7 gives the result. The independent perturbations cancel on this prescribed completion.


### Uniformly valid search bases

Form the first-source sum for the exterior witness, its prescribed completion and the homogeneous unit. For each of the four settings $(b_3,b_4)\in\{0,1\}^2$, test the first-source sums at the three key-zero corners $(b_1,b_2)=(0,0),(1,0),(0,1)$. The sums for any fixed key-tag corner as the selection tags vary have four distinct exponents, since $\pi\ne0$ and the four shifts listed in D are distinct at $\tau$. Each key-zero corner therefore forbids at most one of the four settings. At most three settings are forbidden in total. Choose the first setting in a public order for which all three sums are nonzero, and use this same setting in the key corner $(1,1)$. Checking every setting requires just group additions and identity tests. This choice uses no second-source data and depends solely on coins independent of the mask draws. It guarantees all three step bases have prime order on every honestly generated ciphertext. Every selected corner is an internal Boolean witness.

There are three observations, one per selected key-zero corner, where \(d_v=0\). Use one step pairing \(P(v)=e([L(v)]_1,[S]_2)\) at each corner. As \(L(v),\delta,s\) are nonzero, each \(P(v)\) has prime order \(q\). In additive target notation remove the known power \(a(v)P(v)\) from \(E(v)\), and at corner \(00\) also subtract the public center power \(c_{v_{00}}P(v_{00})\). The search in search_spread reads back the unique centered anchor and hence \(u(v_{00})\). At corner \(10\), subtract the now-known \(u(v_{00})P(v_{10})\) together with the public center \(\lfloor(W+3)/2\rfloor\) of the first tag draw. Do the same at corner \(01\) with its own base and the public center of the other tag draw. Each search now recovers a centered single-coordinate increment. The total raw mask at \(11\) is \(u(v_{00})+u_{b_1}+u_{b_2}\). Add the known seed offset at the target corner, scale \([S]_2\) by this final scalar, pair it with the target-corner first-source sum, and subtract from its corrected \(E(v)\). The cell equation gives \([\kappa]_T\) even when the final first-source sum is zero. The key oracle then gives the message mask.

### Scalar polynomial preparation

On the scored domain let \(M=2^{23}\), \(L=2M\), and choose a scalar \(\gamma\) of order \(2L\). The domain points belong to \(\mathcal H_M\), and the shifted coset \(\gamma\mathcal H_L\) is disjoint from them. Precompute the reciprocals and FFT tables determined by those points. Such roots and cosets exist since \(2^{28}\mid q-1\).

At ordinary points, the public vectors of D are given after fixed system normalization; take each Boolean witness dot product by adding exactly its selected entries. This handles arbitrary exterior linear factors, including the right-hand side. On symmetry coset \(\ell\), evaluate the monomial part of \(f_v=\sum_i v_i f_i\) and its derivative at the ordered squares \(c\omega^j\). Select \(v_i c^i\) and sum all monomial indices congruent modulo \(m_\ell\). For derivatives select \(v_i i c^{i-1}\) and sum at residue \(i-1\). Form both value lists by transforms of length \(m_\ell\). The public reciprocal values and derivatives at each square supply the two extra terms by Boolean selection and additions. For each pair combine these two completed lists by the fixed matrices of D for the two arms on each side, including the left point scales in those matrices. This uses at most eight products per pair. Thus the transforms and all point-side work use at most \(2T_s+20M_s\) products, allowing also scalar arrangements and normalizations. Apply the partial-fraction calculation below to the resulting point values.

For \(F=A_v\) or \(B_v\) as a polynomial, interpolation gives
\[
 F(X)=\frac{Z_*(X)}{X^M-1}
     \sum_{j=0}^{M-1}X^j\sum_p\frac{F(p)p^{-j-1}}{Z_*'(p)} .
\]
This follows by clearing \(Z_*\) in the partial fractions, checking the \(D\) point values, and replacing each \((X^M-1)/(X-p)\) by its geometric sum. The point-normalized lists store \(F(p)/(pZ_*'(p))\), with zeros outside the domain, in at most \(4D\) products. Two length-\(M\) DFTs recover the numerator coefficient arrays. Scale by the powers of \(\gamma\), zero-pad, and use two length-\(L\) DFTs for the evaluations of the numerators \(U_A,U_B\) on the shifted coset.

At each shifted point compute \(U_AU_B\) times the stored factor \(Z_*^2/(Z_0(X^M-1)^2)\), then subtract the Boolean-selected \(d_vL_\rho/Z_0\). This gives \(G=(P_v-d_v L_\rho)/Z_0\) on the shifted coset. Invert the length-\(L\) transform of this array and unscale its coefficients. The polynomial degree is below \(2D<L\), so no coefficient wraps. The original bound \(2M+5L\) covers forward scalings, pointwise products and normalization. There are two forward length-\(L\) transforms and one inverse length-\(L\) transform.

Separate the coefficients of \(G\) into residues modulo \(\nu\). In residue zero divide by the fixed monic \(Z_eZ_s\) in \(X^\nu\). In each nonzero even residue divide by the fixed monic \(Z_s\) in \(X^\nu\). The divisibilities proved in D make each remainder zero. The quotient is obtained by reversal and one truncated product by the stored inverse of the reversed monic polynomial. In the reversed identity the reversed remainder starts past the required coefficient intervals, so it does not affect their coefficients. Use one further fixed product and subtraction to check the remainder if desired. The odd coefficients are already \(T_o\). There are \(\nu/2\) even residue classes including zero, each with at most two fixed products. Thus there are at most \(\nu\) fixed products total per corner. The input lists have length at most \(\lceil2D/\nu\rceil=5614\), so each ordinary polynomial product fits into length 16384. This gives (1) for every completed witness.

For a radix-two transform of length \(B\), splitting into even and odd coefficients and one twiddle per combined pair gives at most \(T(B)=B\log_2(B)/2\) products by recurrence from \(T(1)=0\). A fixed kernel product at length \(B\) thus costs at most \(2T(B)+2B\): the transform of its kernel is stored, and the two variable transforms, pointwise products and inverse normalization are charged. A full corner has scalar cost at most
\[
 4D+2T_s+20M_s+2T(M)+3T(L)+2M+5L+
       \nu(2T(16384)+32768).
\]
With \(D=5748252\), \(M_s=913408\) and \(T_s=8302592\), the eight terms are
\[
 22993008,\quad16605184,\quad18268160,\quad192937984,\quad603979776,\quad16777216,\quad83886080,\quad536870912 .
\]
One corner takes at most \(1492318320\) products, and all four take at most \(5969273280\). The offset sums only add selected seed entries. Outside the scored subgroup layout, exact interpolation and monic division still give the correctness equations. The type of system input is unchanged, with either general linear coefficients or their sparse special cases.

## Amendment n2

Set \(n_2=\lceil(N+64526+1+J+J_0+J_1)/2\rceil\). The \(2n_2\) elements consist of the \(N+64526\) ordinary right coordinates, the one step generator, the \(J\) regular corrections, and the \(J_0+J_1\) sparse corrections. An odd count is padded by one copy of a correction. Compute the duplicate exponent as written by a fixed-base multiplication, and ignore it on decryption. It gives no independent formal expression.

## Amendment dec_sum_g1

Set \({\rm dec\_sum\_g1}=\lfloor N/2\rfloor+64549\). The common first-source sum includes at most \(\lfloor N/2\rfloor\) exterior witness ones, 64521 completion bits and the homogeneous coordinate. Form the sum of the two selection-tag entries once. Each of four settings then costs at most one addition to the common sum, and at most two further additions yield its other two key-zero sums. After choosing a setting two additions produce its full key corner. This is at most fifteen additions beyond the common sum, within the stated allowance.

## Amendment dec_sum_g2

Set \({\rm dec\_sum\_g2}=4(\lfloor N/2\rfloor+64526)+3000\). Each right-source sum selects at most the exterior witness ones, 64521 completion bits, four tags, and the homogeneous unit. The reconstructed mask needs one G2 scaling with a scalar reduced modulo \(q\). Binary square-and-multiply requires at most 508 group additions for a 254-bit scalar. Together with all extra sums and signs this is below the added 3,000. The search and the preceding offset powers use target products and are covered in search_spread.

## Amendment dec_msm_g1

Set \({\rm dec\_msm\_g1}=4(\lfloor U/2\rfloor+\lceil U_e/2\rceil-\lceil U_e/\nu\rceil+\lceil D/\nu\rceil)\). In one complete corner the \(T_o\) exponents are all odd positions below \(U\), partitioned into the regular and sparse intervals, and number at most \(\lfloor U/2\rfloor\). The even nonmultiple positions of \(T_e\) below \(U_e\) number \(\lceil U_e/2\rceil-\lceil U_e/\nu\rceil\). The \(Q_0\) coefficients use at most \(\lceil D/\nu\rceil\) positions in their residue. Four complete corners suffice. All other first-source operations are sums as in dec_sum_g1.

## Amendment dec_msm_g2

Set \({\rm dec\_msm\_g2}=0\). The right arrays are only used in witness-selected sums, a final individual scalar power of the step generator, and as direct operands of pairings for the stated correction values. The powers are included in the explicit addition bound of dec_sum_g2. There are no other variable coefficient right-source combinations.

## Amendment dec_pairings

Set \({\rm dec\_pairings}=4(J+J_0+J_1)+8\). Each of four corners uses one pairing of its ordinary witness-selected source sums, \(J_0+J_1\) sparse correction pairings and \(J\) regular correction pairings. The three search corners each need a step-base pairing, and the target corner needs one pairing to remove its final mask. Hence the total is \(4(J+J_0+J_1)+4+3+1\), as declared.

## Amendment Bsearch

Set \(H=B_{\rm search}=(N+178012)(g+1)\). The widths are
\[
 W=W_8,\quad W_1=2028138g/1048576,\quad W_2=3501628g/1048576,\quad W_3=6028007g/1048576,\quad W_4=10812735g/1048576,\quad W_5=16425723g/1048576,\quad W_6=24178009g/1048576,\quad W_7=34192868g/1048576,\quad W_8=56399706g/1048576.
\]
The exterior draw width is \(g\). The completion draw counts are \(47771\) on width \(W_1\), \(11192\) on width \(W_2\), \(3570\) on width \(W_3\), \(1282\) on width \(W_4\), \(459\) on width \(W_5\), \(162\) on width \(W_6\), \(60\) on width \(W_7\), \(25\) on width \(W_8\), and each tag and the independent diamond has width \(W\). All widths are even integers because C7 makes \(g\) a multiple of twice the common ratio denominator. Draw each nonhomogeneous \(u_i\) and the diamond \(u_\diamond\) independently from \(\{2,\ldots,w_i+1\}\) and \(\{2,\ldots,W+1\}\) respectively. Set
\[
 A_0=\left\lceil\tfrac12\sum_{i>0}(w_i+1)\right\rceil,qquad
 u_0=A_0+u_\diamond-\left\lfloor\tfrac12\sum_{i>0}u_i\right\rfloor .
\]
This is an integer and is positive, since the floor is at most \(A_0\) and the diamond is positive.

### Public completion layers

The first 4 input blocks use the random tables in C5. Each degree-zero direction has coefficient one on its input block and negative binary powers on its own \(b_i\) completion positions. Store the input Hamming weight there. For each random row use its sampled coefficients on the input block and negative powers \(-2^u\) for \(0\le u<254\) on its own 254 output positions. Store the 254 binary digits of the canonical scalar residue of its Boolean input sum. This fits because \(q<2^{254}\), and the direction then cancels in \(\mathbb F_q\). The homogeneous and tag coefficients of each random direction are zero, as are all its other coefficients. Thus each output size is \(b_i+254d_i=P_i\).

Each deterministic table then takes the entire preceding completion output as input, using indices from one. Its parameters are

\[
\begin{array}{c|r|r|r|r|l|r}
i&m_i&p_i&s_i&B_i&\text{pack lengths, counted with multiplicity}&\text{base rows}\\\hline
4&1282&1283&30&37179&1\text{ of length }13,1\text{ of length }16&3\\
5&459&467&13&5593&1\text{ of length }12&2\\
6&162&167&6&831&1\text{ of length }5&2\\
7&60&83&3&165&1\text{ of length }2&2\\
\end{array}
\]

Here \(B_i=(s_i-1)(p_i-1)+1\). Each auxiliary prime has the form \(p_i=2h_i+1\), where \(h_i\) is an odd prime greater than its largest positive exponent. Amendment AuxPrimes proves primality of both \(p_i\) and \(h_i\) using the checked inverses. The distinct nonzero input indices satisfy \(m_i<p_i\) in every row.

For coordinate \(t\) the power row \(j\) is the integer representative of \(t^j\bmod p_i\) in \([-(p_i-1)/2,(p_i-1)/2]\). Its positive-power absolute sum over the input set is at most \(A_i=(p_i^2-1)/4\). Indeed the gcd of \(j\) with \(2h_i\) is one or two. In the first case the power permutes the nonzero field residues. In the second case each square occurs exactly twice and no nonsquares occur. Since \(-1\) has odd discrete exponent \(h_i\) in the cyclic group, the squares contain exactly one element from each pair \(x,-x\). Thus the sum of absolute centered representatives with multiplicity is \(2\sum_{v=1}^{(p_i-1)/2}v=A_i\) in both cases. This proof uses only public modular powers, and never computes a discrete logarithm.

Group the positive rows in their natural order with the lengths in the table. The input coefficients of one packed row are the indicated signed power coefficients combined with successive radix weights \(1,B_i,\ldots,B_i^{k-1}\) for its length \(k\). The degree-zero row is the separate all-one input row. For each base direction the homogeneous coefficient equals the sum of the negative magnitudes of its input coefficients. The direction is zero on tags and all other positions, except its separate completion block, where the coefficients are successive negative binary powers. Hence for an input Boolean vector the associated nonnegative integer moment is bounded by the sum of the magnitudes of that direction's input coefficients. Use its exact binary expansion on that block. The packed cap is \(A_i(1+B_i+\cdots+B_i^{k-1})\) for each row length \(k\). Substitution of the exact displayed constants gives the upper bit sizes \(b\) in the table, meaning this cap is strictly below \(2^b\). The degree-zero cap is its input size \(m_i\).
\[
\begin{array}{c|l|r|r}
i&(k,b)&\text{degree-zero bits}&\text{total bits}\\\hline
4&(13,201),(16,247)&11&459\\
5&(12,153)&9&162\\
6&(5,52)&8&60\\
7&(2,19)&6&25\\
\end{array}
\]

Amendment PackedLimits checks the listed bounds directly.

The totals give \(64521\) completion bits. Fill the layers in order. This gives a Boolean completion for every exterior Boolean input at any of the sixteen tag choices, and all \(264\) directions vanish on it in the scalar field. The degree-zero and deterministic tables have exact integer cancellation as well.

### Separate layer exclusion and scalar bounds

On the good-code event each random table excludes a nonzero integer annihilator on its own inputs with absolute coefficient sum at most \(2(s_i-1)\): its degree-zero congruence is an equality over the integers, and C5 excludes a simultaneous random-row annihilation. For each deterministic table the following argument proves the corresponding absolute coefficient exclusion on its own input block. Let \(x\ne0\) be an integral vector on its input coordinates alone satisfying the field annihilator equations of that layer, and suppose \(\sum_t|x_t|\le2(s_i-1)\). The degree-zero equation \(\sum_t x_t=0\bmod q\) gives equality as an integer. Each individual positive power moment \(d_j\) of this row satisfies \(|d_j|\le2(s_i-1)(p_i-1)/2=B_i-1\). The dot product on a packed base row is zero modulo \(q\) and its magnitude is at most \(B_i^k-1<q\). Amendment PackedLimits checks that for each layer the longest radix power in the displayed table is below \(2^{253}<q\). The packed dot product is zero over the integers. Reduce it modulo \(B_i\) and use the strict digit bound to make the lowest digit zero; divide by \(B_i\) and repeat, proving all power moments zero over the integers.

The positive and negative parts of \(x\), viewed as multiplicities at input indices in \(\mathbb F_{p_i}\), give two multisets of equal size \(r\le s_i-1<p_i\) by the zeroth equation. For either multiset \(t_1,\ldots,t_r\), write \(P(T)=\prod_{\ell=1}^r(1-t_\ell T)\). The product rule and geometric series give \(-TP'(T)/P(T)=\sum_{j\ge1}(\sum_{\ell}t_\ell^j)T^j\). Its first \(r\) terms recursively determine \(P\) by comparing coefficients and dividing by \(1,\ldots,r\) in the auxiliary field. Thus the equal positive power sums imply equal products, so all multiplicities match by the distinct nonzero residues \(t_\ell\). The two supports were disjoint, a contradiction to \(x\ne0\). This proves the exclusion for every later layer, and gives it on every layer on the good-code event.

For each layer, take independent width-\(w_*\) integer draws on its input coordinates. The triples \((w_*,c_*,M_*)\) for the table inputs in order are
\[
 (g,34565763/10^{11},2893);\quad (W_1,129312680/10^{11},773);\quad (W_2,385466112/10^{11},259);\quad (W_3,1142335874/10^{11},87);\quad (W_4,3675508039/10^{11},27);\quad (W_5,8481941628/10^{11},11);\quad (W_6,18377540194/10^{11},5);\quad (W_7,36755080388/10^{11},2).
\]
In each case, with \(n_*=m_i\), the exact comparisons
\[
 (M_*+1)(c_*w_*-1)>w_*-1,\qquad
 \frac1{M_*+1}+\frac{n_*M_*^2}{w_*}<c_*
\]
follow by \(w_*\ge g>2^{93}\) and rational multiplication with the listed constants.

If a nonzero scalar row has atom above \(c_*/w_*\), its field line has a primitive integer representative with coordinates of magnitude at most \(M_*\). Here is the argument. Every nonempty subset of its supported coordinates has atom above the same threshold, since convolution with independent variables cannot raise the largest atom. For a two-coordinate subset a fiber contains more than \(c_*w_*\) points of the \(w_*\)-by-\(w_*\) integer grid. Two differences of such points lie in the same modular line; their determinant has magnitude below \(2w_*^2<q\) and vanishes modulo \(q\), so it vanishes over the integers. The points lie in one integer line of primitive step. Both step coordinates are nonzero, because both field coefficients are nonzero and the difference in a single coordinate is shorter than \(q\). Dividing by the integer gcd is invertible modulo \(q\), and Bezout's identity makes every displacement on the primitive line a multiple of its step. If a coordinate step has magnitude \(m\), the grid length gives \(m(c_*w_*-1)<w_*-1\), so \(m\le M_*\). Every pair ratio admits numerator of absolute magnitude at most \(M_*\) and positive denominator at most \(M_*\).

Induct on the support starting with a unit coefficient on one coordinate. Extending by a new coefficient uses multiplication of the old integral representative by the positive denominator of its ratio to one old coefficient, then appends the numerator times that old entry. Divide all entries by their gcd, which is invertible modulo \(q\) since the magnitudes before division are at most \(M_*^2\). Let \(M\le M_*^2\) be the new maximum. The integer sum has span below \(n_*M_*^2w_*<q\), so a fixed field output has at most one integer target. Fix an attaining coordinate of magnitude \(M\). Meeting the target requires the other draws' sum to hit a specified residue modulo \(M\), then that coordinate is fixed to one value. Each residue differs in total variation from uniform by at most \(M/w_*\), by the interval counts per residue. The ideal sum of independent uniform residues is uniform because those coefficients together with \(M\) have gcd one. Replacing residues successively changes the probability by at most \(n_*M/w_*\). Thus the atom is at most \((1/M+n_*M/w_*)/w_*\), which is less than \(c_*/w_*\) when \(M\ge M_*+1\) by the indicated guard. This completes the induction for all layers.

#### Weighted scalar concentration on any input layer

For a primitive nonzero representative \(x\) with support size \(s\) and maximum magnitude \(M\le M_*\), write \(a_i=|x_i|>0\) on its support and \(E_2=\sum_i a_i^2\). The largest atom of its weighted sum on independent width-\(w_*\) input draws is bounded by \(1415/(1000w_*\sqrt{E_2})\). To prove it, reflect the negative coordinates and translate interval starts, preserving atom sizes. Enlarge each support interval of length \(w_*\) to \(Mh\), where \(h=\lceil w_*/M\rceil\). A probability under the original law is at most \((Mh/w_*)^s\) times its probability under the enlarged law. The sum spans less than \(n_* M_*(w_*+M_*)<q\), so each output modulo \(q\) specifies at most one integer value in the enlarged range.

Choose a pivot coefficient \(a_k=M\). On the other coordinates write each enlarged draw as \(M V_i+R_i\) plus the fixed translation, with \(V_i,R_i\) independent uniforms on their respective intervals of lengths \(h,M\). The desired target modulo \(M\) is met by \(\sum_{i\ne k}a_i R_i\) with probability \(1/M\), because primitivity makes the sum map on the residue groups surjective. Given residues meeting this condition, divide the sum equation by \(M\). The pivot remains an independent uniform draw of length \(Mh\) and the other random terms are \(\sum_{i\ne k}a_i V_i\). The conditional atom is at most \(1/(Mh)\) times the probability that this latter sum lies in some interval of length \(Mh\). Add independent centered uniform jitters of width one to the \(V_i\), making the terms independent continuous uniform laws of widths \(a_i h\). The original interval event implies that the continuous sum lies in the interval enlarged in length by \(\sum_{i\ne k}a_i\). Its probability is at most that of the interval of the same length centered at its mean. Indeed the density of a centered uniform interval is even and nonincreasing on the positive half-line, and convolution by another centered uniform preserves this because the derivative at \(z>0\) is proportional to the difference of the old density at \(z+w/2\) and \(z-w/2\). Averaging an even nonincreasing density over a centered interval is nonincreasing in its length. Consequently the centered enlarged probability divided by \(Mh\) is at most \((1+n_* M_*/(Mh))\) times the density at zero after convolving with the additional continuous uniform of width \(Mh\). If the support consists only of the pivot, the desired atom bound holds directly with \(M=1\).

For independent continuous centered uniforms of widths \(a_i h\), the density at zero is at most \(\sqrt{2}/(h\sqrt{E_2})\). If \(M^2\ge E_2/2\), conditioning on all but the largest width bounds the density by \(1/(Mh)\le\sqrt{2}/(h\sqrt{E_2})\). Otherwise set \(r_i=E_2/a_i^2\ge2\), so that \(\sum_i r_i^{-1}=1\). We prove the required sinc inequality for every real \(r\ge2\):
\[
 I_r:=\int_{\mathbb R}\left|\frac{\sin(\pi z)}{\pi z}\right|^r dz
 \le \sqrt{2/r}.
 \tag{11}
\]
The even moments \(I_2=1\) and \(I_4=2/3\) are the densities at zero of sums of two or four independent centered unit-width uniforms, by Fourier inversion. The sum of two has density \(1-|x|\) on \([-1,1]\), and its convolution square gives \(I_4=\int_{-1}^1(1-|x|)^2\,dx=2/3\). The signed third sinc power similarly has integral \(3/4\), the density at zero of the sum of three widths one, computed as \(\int_{-1/2}^{1/2}(1-|x|)\,dx\). These inversion identities can be proved by convolving the distributions with a centered Gaussian and using its absolutely convergent Fourier representation, then taking the variance to zero by continuity of the densities and dominated convergence of the sinc powers, all of which are integrable.

The difference between \(I_3\) and \(3/4\) is
\[
 \frac4{\pi^3}\sum_{j\ge0}\int_{2j+1}^{2j+2}
            \frac{|\sin(\pi x)|^3}{x^3}\,dx ,
\]
since the signed sinc is negative on those positive intervals and its negative half is identical by evenness. In the first interval fold around \(3/2\) and write \(0\le u\le1/2\). The resulting weight multiplying \(\sin^3(\pi u)\) is \((1+u)^{-3}+(2-u)^{-3}\), decreasing there by differentiation. Bound it by \(9/8\) through \(u=1/4\) and by \(64/125+64/343\) thereafter. The two integrals of \(\sin^3(\pi u)\), computed from \((-\cos(\pi u)+\cos^3(\pi u)/3)/\pi\), are \((2/3-5\sqrt2/12)/\pi\) and \((5\sqrt2/12)/\pi\). The higher intervals have numerator integral \(4/(3\pi)\) each and \(x^{-3}\le(2j+1)^{-3}\). Bound their weight sum by
\(\sum_{j\ge1}(2j+1)^{-3}\le1/27+\int_1^\infty(2t+1)^{-3}\,dt=1/27+1/36\).
In consequence
\[
 \begin{split}
 I_3
 &\le \frac34+\frac4{\pi^4}\left[
  \frac{9}{8}\left(\frac23-\frac{5\sqrt2}{12}\right)
  +\left(\frac{64}{125}+\frac{64}{343}\right)\frac{5\sqrt2}{12}
  +\frac43\left(\frac1{27}+\frac1{36}\right)\right]\\
 &<\frac{31}{40}.
 \end{split}
\]
For the last comparison use \(\sqrt2>1414/1000\) by squaring (its coefficient in brackets is negative) and \(\pi>6283/2000\). Substituting these rational bounds and multiplying positive denominators gives a value below \(775/1000\).

For \(2\le r\le3\), Hölder between the second and third moments gives \(I_r\le(31/40)^{r-2}<e^{-(r-2)/4}\) for \(r>2\). The inequality \(31/40<e^{-1/4}\) follows already from the lower Taylor polynomial of degree three at \(1/4\). Since \(r e^{-(r-2)/2}\) decreases for \(r\ge2\), this proves (11) on the first interval including its endpoint. For \(3\le r\le4\), convexity of each integrand in \(r\) yields \(I_r\le11/10-13r/120\) by interpolating \(31/40\) and \(2/3\). The maximum of \(\sqrt r(11/10-13r/120)\) there occurs at \(r=44/13\), with squared value \((11/15)^2(44/13)<2\). For \(r\ge4\), use the bound \(\sin(\pi z)/(\pi z)\le e^{-\pi^2 z^2/6}\) on \(|z|\le1\), proved below in the scalar Fourier estimate, and bound the absolute value by \(1/(\pi|z|)\) on \(|z|>1\). Then
\[
 \sqrt r I_r \le \sqrt{6/\pi}+\frac4{3\pi^4}
 < \frac{1383+14}{1000}<\sqrt2
\]
using \(\pi>6283/2000\) and monotonicity of \(\sqrt r/((r-1)\pi^r)\) for \(r\ge4\). This proves (11) in all cases. Hölder now bounds the product integral by \(\sqrt{2}/(h\sqrt{E_2})\): after changing variables by \(a_i h\), the \(i\)-th powered factor integral is at most \(\sqrt{2}/(a_i h\sqrt{r_i})=\sqrt{2}/(h\sqrt{E_2})\). The reciprocal exponents sum to one. Gaussian smoothing justifies inversion of the full product by its absolute integrability as established by this bound.

Multiplying the density bound by \(1/M\), the widening factor \(1+n_* M_*/(Mh)\), and the enlargement factor proves the asserted constant. Indeed \(Mh\ge w_*>2^{93}\) and \((1+M_*/w_*)^{n_*}\le1+2n_* M_*/w_*\) by the binomial expansion bounded by a geometric series. Hence \(\sqrt2(1+n_* M_*/w_*)(1+2n_* M_*/w_*)<1415/1000\).

#### Joint density of weighted continuous boxes

For real column vectors \(a_i\in\mathbb R^2\) spanning the plane, consider the sum \(Y=\sum_i a_i U_i\) with independent continuous uniforms of width \(\ell\), centered at zero. If \(A\) has columns \(a_i\), its density is bounded by
\[
 \frac{2}{\ell^2\sqrt{\det(AA^\top)}} .
 \tag{12}
\]
We give the full inequality because its two-dimensional constant is used in the comparison cutoff. Rescale each coordinate by \(\ell^{-1}\) and whiten by \((AA^\top)^{-1/2}\). It is enough to show the bound \(2\) for columns \(b_i\) with \(\sum_i b_i b_i^\top=I_2\) and width-one uniforms. Delete zero columns. If some \(\|b_i\|^2>1/2\), take the coordinate along \(b_i\) and its perpendicular coordinate. The latter sum uses only the other draws. Its squared coefficient sum is one, by the matrix identity projected onto that perpendicular direction. Its density is therefore bounded by \(\sqrt2\) from the continuous scalar result above. Conditionally on the other draws, the first coordinate has an independent uniform term of width \(\|b_i\|\). For each rectangle in these perpendicular coordinates the probability is consequently at most the rectangle's area times \(\sqrt2/\|b_i\|<2\). This implies the claimed bound on the joint density, for example by applying the rectangle bound to a partition into rational rectangles and then approximating Borel sets by open rectangles.

Otherwise put \(c_i=\|b_i\|^2\le1/2\) and \(u_i=b_i/\sqrt{c_i}\). The absolute characteristic function of the width-one sum in frequency \(2\pi x\) is \(\prod_i f_i(u_i^\top x)^{c_i}\), where \(f_i(z)=|\sin(\pi\sqrt{c_i}z)/(\pi\sqrt{c_i}z)|^{1/c_i}\). Its integral is at most \(\prod_i(\int_{\mathbb R} f_i)^{c_i}\) by the following integration inequality valid when \(\sum_i c_i u_i u_i^\top=I_2\):
\[
 \int_{\mathbb R^2}\prod_i f_i(u_i^\top x)^{c_i}\,dx
 \le \prod_i\left(\int_{\mathbb R} f_i\right)^{c_i}.
 \tag{13}
\]
For a proof first take nonnegative continuous functions of compact support and positive integrals. For \(t>0\) let \(f_i(t,\cdot)\) be their convolution with the heat kernel \((4\pi t)^{-1/2}\exp(-z^2/(4t))\). It is positive, solves the heat equation by differentiation of the kernel, and tends pointwise to \(f_i\) as \(t\) tends to zero. Write \(F(t,x)=\prod_i f_i(t,u_i^\top x)^{c_i}\), and let \(d_i(t,x)\) be the one-dimensional logarithmic derivative of \(f_i(t,\cdot)\) at \(u_i^\top x\). Then
\[
 \partial_t F-\Delta_x F
   =F\left(\sum_i c_i d_i^2-\left\|\sum_i c_i d_i u_i\right\|^2\right)\ge0 .
\]
Indeed the second logarithmic derivative terms cancel because each \(u_i\) is unit. For any unit vector \(v\), Cauchy--Schwarz with weights \(c_i\) and \(\sum_i c_i(v^\top u_i)^2=1\) gives the inequality in parentheses. On compact positive time intervals the integrand and its derivatives needed for this computation decay in \(x\) as a Gaussian times a polynomial: compact support bounds each heat kernel by its translated Gaussian envelope, and each logarithmic derivative or second derivative quotient by a polynomial in \(|u_i^\top x|\), directly by dividing the differentiated kernel formula by the positive convolution. The matrix identity combines the envelopes into a decaying Gaussian in \(|x|\). Thus integration by parts and differentiation under the integral are valid, and \(\int F(t,x)\,dx\) is nondecreasing. On substituting \(x=\sqrt t\,y\), the heat kernels as \(t\) tends to infinity converge after their common prefactors to \(\exp(-(u_i^\top y)^2/4)\int f_i\). The remaining prefactor is \((4\pi)^{-1}\) because \(\sum_i c_i=2\), by taking the trace of the matrix identity. Compact support gives a common Gaussian envelope in \(y\) for \(t\ge1\). Dominated convergence and \(\int_{\mathbb R^2}\exp(-|y|^2/4)\,dy=4\pi\) give the right side of (13) for the limit. Fatou's lemma at \(t=0\) proves (13) for compact support. Increasing continuous compact cutoffs and monotone convergence give it for these integrable sinc powers.

By the scalar sinc integral bound, each \(\int f_i\le\sqrt2\) after scaling by \(\sqrt{c_i}\). Taking the product with \(\sum_i c_i=2\) gives \(2\). The integrable characteristic function bounds every density value by that integral: add independent centered Gaussian noise, use its Fourier integral and the characteristic function, then let the variance tend to zero. The resulting uniform density bound also holds for the original Borel probabilities by convergence against bounded continuous tests and approximation of open sets. Undoing the initial linear rescaling of the two output coordinates establishes (12).

When the whitened squared column lengths are at most \(1/3\), the scalar integration exponents in (13) satisfy \(r\ge3\). We show
\[
 \sqrt r I_r\le\sqrt{6/\pi}\left(1-\frac{7}{100r}\right).
\]
For \(3\le r\le4\), the scalar calculation before (12) gives \(rI_r^2\le(11/15)^2(44/13)\). This is less than \((21/11)(293/300)^2\) by multiplication, and the latter is the lower bound needed for the squared right side since \(\pi<22/7\) and \(r\ge3\).

For \(r\ge4\), use the sine bound with its quartic term proved in the scalar Fourier estimate below. On \(|z|\le1\) it bounds \(|\sin(\pi z)/(\pi z)|^r\) by \(\exp(-Az^2-Bz^4)\), where \(A=\pi^2r/6\) and \(B=\pi^4r/180\). For any \(x\ge0\), \(e^{-x}\le1-x+x^2/2\), by twice integrating the bound on its second derivative. The polynomial on the right is positive. Bound the remaining integral by extending this quadratic expression in \(Bz^4\) times the Gaussian to the whole line. Gaussian integration by parts gives fourth and eighth moments relative to its integral of \(3/(4A^2)\) and \(105/(16A^4)\). Thus the contribution on \(|z|\le1\) to \(\sqrt r I_r\) is at most
\[
\sqrt{6/\pi}\left(1-\frac{3}{20r}+\frac{105}{800r^2}\right)
\le\sqrt{6/\pi}\left(1-\frac{15}{128r}\right).
\]
For \(|z|>1\), use \(1/(\pi |z|)\) for the absolute sinc. Its contribution is at most \(2\sqrt r/((r-1)\pi^r)\). The function \(2r^{3/2}/((r-1)\pi^r)\) decreases for \(r\ge4\), since its logarithmic derivative is \(3/(2r)-1/(r-1)-\log\pi<0\), using \(\log\pi>1/2\) from integration over \([1,2]\). At four its value is \(16/(3\pi^4)\). Use \(\pi>314/100\) and \(\sqrt{6/\pi}>11/8\), the latter by \(\pi<22/7\) and squaring. The rational comparison
\[
 (16/3)(100/314)^4(8/11)<15/128-7/100
\]
then leaves the asserted \(7/(100r)\) saving after adding the tail.

Let \(c_j\) be the positive squared lengths of the whitened columns. In (13) the exponent is \(r_j=1/c_j\), and \(\sum_j c_j=2\) by the trace identity. After the same rescaling to the input width \(\ell\), the scalar bounds yield the density bound
\[
 \frac{6/\pi}{\ell^2\sqrt{\det(AA^\top)}}\prod_j(1-7c_j/100)^{c_j}
 \le \frac{6/\pi}{\ell^2\sqrt{\det(AA^\top)}}\exp\left(-\frac7{100}\sum_j c_j^2\right).
\]
This applies also to the widened matrix used for (14).

For the random layers a version with no quartic saving also holds whenever the squared whitened lengths are at most \(8/21\). In that case all the exponents in (13) are at least \(21/8\). Those at least three use the proved estimate \(I_r\le\sqrt{6/(\pi r)}\). For \(21/8\le r\le3\), Hölder between \(I_2=1\) and \(I_3<31/40\) gives \(I_r\le(31/40)^{r-2}\). After multiplication by \(\sqrt r\) this decreases on the interval, since its logarithmic derivative is \(1/(2r)+\log(31/40)<0\) by \(31/40<e^{-1/4}\). At the left endpoint the desired comparison follows from
\[
 (21/8)^4(31/40)^5<(42/22)^4<(6/\pi)^4 ,
\]
by multiplying positive integers in the first inequality and using \(\pi<22/7\) in the second. Thus every required scalar integral is bounded by \(\sqrt{6/(\pi r)}\). In (13) this gives the two-dimensional factor \(6/\pi\), as the leverage weights sum to two.

#### From the finite boxes to the integral row lattice

Let \(A\) be a two-by-\(n_*\) integer matrix of rank two with entries of magnitude at most \(M_*\), where \(M_*\) is the primitive coefficient cap above. Its two field rows act on independent width-\(w_*\) input draws. Pick two pivot columns as a matrix \(P\), ordering them so that \(d=\det P>0\). Then \(d\le2M_*^2<q\). Let \(\Lambda\) be the additive lattice in \(\mathbb Z^2\) generated by all columns of \(A\), and let \(h=[\mathbb Z^2:\Lambda]\). The pivot lattice \(P\mathbb Z^2\) has index \(d\) in \(\mathbb Z^2\), so \([\Lambda:P\mathbb Z^2]=d/h\). These index identities follow by comparing determinants or by counting cosets in the inclusions.

Translate the boxes to start at zero, which only translates the target, then enlarge each of them to the integer length \(d\ell\), with \(\ell=\lceil w_*/d\rceil\). The probability in the original law is at most \((d\ell/w_*)^{n_*}\) times the enlarged-law probability. Both coordinates of the integer output have span below \(NM_*(w_*+d)<q\). Therefore a specified field output has at most one integer representative in the rectangular range of the enlarged sum. Fix that integer target and split the nonpivot variables as \(dV_i+R_i\), where \(V_i,R_i\) are independent uniforms on integers \(0,\ldots,\ell-1\) and \(0,\ldots,d-1\). The quotient \(\Lambda/P\mathbb Z^2\) is killed by \(d\), since \(d\mathbb Z^2\subseteq P\mathbb Z^2\) by the adjugate formula. The independent uniform residues \(R_i\) mapped by the corresponding nonpivot columns have a uniform sum over \(\Lambda/P\mathbb Z^2\): the map from their residue product group is onto, since the remaining columns generate the quotient. Thus the necessary pivot congruence has probability at most \(h/d\), with zero probability if the target is outside \(\Lambda\).

Given any residues satisfying that condition, multiply the equation by \(P^{-1}\). The pivot draws remain two independent integer uniforms of width \(d\ell\). The other coefficients are the nonpivot columns of \(P^\# A\) where \(P^\#=dP^{-1}\) is the adjugate matrix. These coefficients are integers of magnitude at most \(2M_*^2\). The conditional probability of the equation is at most \((d\ell)^{-2}\) times the probability that the nonpivot coarse sum lies in a translated rectangle with widths \(d\ell\). Add independent centered unit jitters to \(V_i\). The resulting sum has jittered inputs, and each output coordinate changes by at most \(NM_*^2\). Therefore it lies in the corresponding wider rectangle of width \(t'=d\ell+2NM_*^2\) whenever the original event occurs. This continuous probability is at most \((t')^2\) times the largest density of the continuous nonpivot sum plus an independent centered uniform square of side \(t'\). In fact the event is strictly inside the enlarged rectangle because the integer interval has diameter \(d\ell-1\), leaving a half-unit margin. Using an open rectangle, the convolution with its indicator is lower semicontinuous by Fatou, so its essential supremum bounds its pointwise values as well. The claimed bound follows by evaluating the normalized convolution at the center.

In (12) the matrix of coefficients for that convolution is \(P^\#A\) with its two pivot columns multiplied by \(t'/(d\ell)\ge1\); use continuous width \(\ell\) in each variable. Indeed the two original pivot columns after transformation are \(d e_1,d e_2\). Increasing them increases the positive semidefinite sum of the column outer products, so cannot decrease its determinant: whiten the old positive definite sum and compare the eigenvalues of the new one with one. Also \(\det P^\#=d\) in dimension two. Accordingly (12) bounds the conditional atom by
\[
 \left(\frac{t'}{d\ell}\right)^2
 \frac{2}{d\ell^2\sqrt{\det AA^\top}} .
\]
Multiplying by \(h/d\) and the enlargement factor bounds the original maximum atom by
\[
 \frac{2000000001\,h}{10^9w_*^2\sqrt{\det AA^\top}} .
 \tag{14}
\]
For the numerical slack, \(d\ell\ge w_*\), \((d\ell/w_*)^{n_*}\le1+2Nd/w_*\) by the binomial-to-geometric bound, and \(t'/(d\ell)\le1+2NM_*^2/w_*\). In our application \(M_*<8192\), \(n_*<2^{19}\), \(d<2^{27}\), and \(w_*>2^{93}\). These give \(2(1+2Nd/w_*)(1+2NM_*^2/w_*)^2<2000000001/10^9\): the correction factors are bounded by \((1+2^{-46})^3\) from the displayed bounds on \(N,d,M_*,w_*\), and \(2((1+2^{-46})^3-1)<10^{-9}\) by expansion.

It remains to interpret the denominator in (14). The saturated row lattice is
\[
 \mathcal R= \{A^\top y:y\in\mathbb R^2,\ A^\top y\in\mathbb Z^{n_*}\}
           =A^\top\Lambda^* ,
\]
where \(\Lambda^*\) consists of vectors with integer inner products with all columns of \(A\). Use an integer basis of \(\Lambda\) of the form \((u,0),(v,w)\): take \(w>0\) to be the gcd of the second coordinates and find a vector with that coordinate using the Euclidean algorithm, then take the positive generator \(u\) of the first coordinates of the remaining kernel. Its determinant \(uw=h\) counts cosets by reducing the second coordinate modulo \(w\) and then the first modulo \(u\). The inverse transpose matrix is a basis of \(\Lambda^*\), of determinant \(1/h\) and denominators dividing \(h\). The embedding \(A^\top\) scales areas by \(\sqrt{\det AA^\top}\), by the Gram determinant. Thus the covolume of \(\mathcal R\) is \(\sqrt{\det AA^\top}/h\), and row vectors of this lattice reduce modulo \(q\) to the field row span of \(A\), since \(h\le d<q\).

In our application the field rows annihilate the public directions. Every integral row of \(\mathcal R\) therefore annihilates them modulo \(q\), including the degree-zero direction. If any nonzero integral row had squared Euclidean norm less than \(2s_i\), its absolute coefficient sum would be at most \(2s_i-1<q\) by integrality. The degree-zero equation would make its sum zero as an integer, so its absolute coefficient sum would be even and at most \(2(s_i-1)\). This violates the applicable short-row exclusion, which holds on the good-code event for random layers and unconditionally for deterministic layers. Therefore every nonzero row has squared Euclidean norm at least \(2s_i\). Choose a shortest nonzero row \(v_1\) in \(\mathcal R\); it is primitive in that lattice, so extends to a basis by the Euclidean algorithm on its two basis coordinates. Replace the second basis row by its difference from a nearest integer multiple of \(v_1\), giving parallel component at most \(\|v_1\|/2\). Its length is at least \(\|v_1\|\) by shortestness. The orthogonal component is thus at least \((\sqrt3/2)\|v_1\|\), making the covolume at least \(\sqrt3s_i\).

#### Scalars and rank-two outputs annihilating an input table

For a scalar annihilator suppose its atom exceeds \(1382/(1000w_*\sqrt{2s_i})\). The DensityCert comparison puts this above \(c_i/w_*\), so the spacing argument gives a bounded primitive representative \(a\). The coarse scalar bound and the short-row condition give
\[
 2s_i\le E_2=\|a\|_2^2<2s_i(1415/1382)^2<21s_i/10.
\]
Its absolute coefficient sum is at least \(2s_i\), because a smaller sum would make the degree-zero congruence a zero integer sum and rule out this nonzero row. Thus each magnitude \(v\) satisfies \(v^2-v<s_i/10\). If \(v\ge2\), then \(v^2\le2(v^2-v)<s_i/5\); if \(v=1\), then \(v^2/E_2\le1/(2s_i)\le1/6\). Every active coefficient has leverage \(v^2/E_2\le1/3\). In the scalar Hölder calculation of (11) all exponents \(r_j\) are therefore at least three. Use the sharper bound \(I_r\le\sqrt{6/(\pi r)}\) proved in the joint-density subsection. This replaces \(\sqrt2\) by \(\sqrt{6/\pi}\) in the continuous scalar density. The same discrete widening costs factors \((1+n_*M_*/w_*)(1+2n_*M_*/w_*)\), whose product times \(\sqrt{6/\pi}\) is less than \(1382/1000\). The last strict comparison follows from \(\pi>314159/100000\), \(n_*<2^{19}\), \(M_*<2^{14}\), and \(w_*>2^{92}\), by squaring. It follows that the atom is at most \(1382/(1000w_*\sqrt{2s_i})\), a contradiction. This proves the bound at every input table.

For a rank-two output on any input layer, suppose its atom exceeds \(c_*/w_*^2\). Choose two independent active column directions and a nonzero scalar projection killing each in turn. Each projection has atom above \(c_*/w_*\): condition on all draws but the one on the killed column, when the other output equation fixes at most one value on its independent width-\(w_*\) box. The two projected rows are independent and remain independent after scaling to the bounded primitive integer representatives. They define the integer matrix of (14). Their field row span annihilates the table. Every integral row of its saturated lattice also annihilates the table modulo \(q\) by the denominator argument in (14). Its covolume is at least \(\sqrt3 s_i\) by the degree-zero parity and coefficient exclusion. On a good random table the pair exclusion of DensityCert gives the stronger bound \(\operatorname{covol}(\mathcal R)\ge\kappa_i s_i\). For these tables the cutoff satisfies \(c_i\kappa_i s_i>C_i^{\rm rand}\). On a table with \(C_i^{\rm rand}=2000000001/10^9\), equation (14) contradicts the assumed atom directly. For each other random table the leverage argument of DensityCert applies and improves the factor in (14) to less than \(191/100\le C_i^{\rm rand}\), giving the same contradiction. The rest of this argument only concerns deterministic layers.  We refine the numerical constant as follows. Write \(s=s_i\), \(C=2000000001/10^9\), and \(C'=190985/100000\). The cutoffs satisfy \(c_i>C'/(\sqrt3\,s_i)\) from the lower bound \(1732050807568/10^{12}<\sqrt3\) and Amendment DensityCert. If the atom is above the cutoff, (14) gives \(\operatorname{covol}(\mathcal R)<C\sqrt3\,s/C'\). Take reduced basis rows \(a,b\) as in the preceding covolume proof. Write \(A_1=\|a\|_2^2\le A_2=\|b\|_2^2\), and let \(G\) be the Gram matrix. Its off-diagonal entry has magnitude at most \(A_1/2\). Thus
\[
\det G\ge A_1A_2-A_1^2/4\ge 2sA_2-s^2,
\qquad
A_2<\frac{s}{2}\bigl(1+3(C/C')^2\bigr)<43s/20 .
\]
Here the quadratic is increasing for \(2s\le A_1\le A_2\), and the final inequality follows from \(10\cdot2000000001^2<11\cdot1909850000^2\).

Each nonzero integral row of the saturated lattice has absolute coefficient sum at least \(2s\). Indeed, below \(2s\) its degree-zero congruence is an equality over the integers and makes the absolute coefficient sum even, contrary to the moment exclusion. Thus for either reduced basis row \(v\) and each coordinate \(v_j^2-|v_j|<3s/20\). After changing the sign of one row if needed write \(c=G_{12}\ge0\) for the reduced off-diagonal entry and \(u=A_1+A_2\). Since \(|A_2-A_1|<3s/20\) and \(\det G<33s^2/10\),
\[
 4c^2=u^2-(A_2-A_1)^2-4\det G>u^2-(5289/400)s^2.
\]
Here \(u\ge4s\), and the function \(u-\sqrt{u^2-(5289/400)s^2}\) decreases on that range, as seen by rationalizing it. Consequently the squared length \(d_-=u-2c\) of the row difference is strictly below
\[
 (4-\sqrt{16-5289/400})s<(1167/500)s .
\]
The last comparison follows by squaring \(833/500<\sqrt{16-5289/400}\). The row difference is nonzero and has absolute coefficient sum at least \(2s\). Thus each entry \(w\) of the difference satisfies \(w^2-|w|<(167/500)s\).

For one column \((x,y)\), let \(M,K\) be upper bounds on \(|x|,|y|\) and \(|x-y|\), respectively, obtained by these two quadratic inequalities. The whitened squared length is
\[
 \frac{A_2x^2+A_1y^2-2cxy}{\det G},\qquad \det G\ge3s^2.
\]
For equal signs the numerator is a positive definite quadratic on the square of absolute coordinates \([0,M]^2\). By convexity in each coordinate its maximum is at a vertex, giving at most \(M^2\max(A_1,A_2,d_-)<(1167/500)sM^2\). For opposite signs the sum \(t=|x|+|y|\) is at most \(K\). With \(2c\le A_1\le A_2\), the numerator is bounded by \((43s/20)(|x|^2+|y|^2+|xy|)\). At a fixed \(t\) this quadratic is maximized by assigning \(\min(M,t)\) to one absolute coordinate and \(\max(0,t-M)\) to the other, since the product of the two is then smallest. This maximum is increasing with \(t\). Use \(t=\min(K,2M)\) to obtain the stated opposite-sign bound. A zero coordinate satisfies the equal-sign bound. The following exact numerical guards give bounds for both cases, with a separate computation for \(s=6\) if present.

\[
\begin{array}{c|c|c|c|c}s&M&K&\text{equal signs}&\text{opposite signs}\\\hline
2767&20&30&\frac{1556}{13825}&\frac{1505}{8301}\\
740&11&16&\frac{47069}{370000}&\frac{2881}{14800}\\
248&6&9&\frac{3501}{31000}&\frac{903}{4960}\\
85&4&5&\frac{1556}{10625}&\frac{301}{1700}\\
30&2&3&\frac{389}{3750}&\frac{301}{1800}\\
13&1&2&\frac{389}{6500}&\frac{43}{260}\\
3&1&1&\frac{389}{1500}&\frac{43}{180}\\
\end{array}
\]
For \(s=6\), the squared norms are both 12, since \(12\le A_1\le A_2<12.9\). The squared covolume is less than \(108(C/C')^2<119\), so \(c^2>144-119=25\). Integral reduction gives \(c\le6\), hence \(c=6\). Both rows and their difference have squared norm 12 and absolute sum at least 12. All their entries have magnitude at most one. Thus if both column entries are nonzero they have the same sign. For the allowed columns up to sign \((1,0),(0,1),(1,1)\), the inverse Gram matrix \(\frac1{108}\left(\begin{smallmatrix}12&-6\\-6&12\end{smallmatrix}\right)\) gives squared whitened length \(1/9\). All the squared whitened lengths are at most \(333/1000\).


The squared lengths are invariant under an invertible real row transformation \(P\), since a column \(Pv_j\) uses inverse Gram matrix \((P^\top)^{-1}G^{-1}P^{-1}\). In particular they have the same values in the pivot matrix used for (14) before widening. If the two pivot columns are increased by \(\kappa=t'/(d\ell)\), the Gram matrix increases in the positive semidefinite order. Its inverse decreases in that order by whitening the original matrix and comparing the new eigenvalues with one. Each widened whitened squared length is therefore at most \(\kappa^2(333/1000)\le(1+2^{-46})^2(333/1000)<1/3\). This is the coefficient matrix actually used in the pivot-jitter integral.

The reduced basis of the saturated integral row lattice has \(A_1,A_2<43s/20\). Every nonzero column contributes at least one to \(A_1+A_2\) because its coordinates are integers. The number of active columns is therefore less than \(43s/10\). Invertible row changes and widening two existing columns preserve the set of active columns. Thus, in the widened matrix in (14), its positive whitened squared column lengths have sum two and
\[
 \sum_j c_j^2\ge \frac{4}{\#\{j:c_j>0\}}>\frac{40}{43s}
]
by Cauchy--Schwarz. The new density factor is at most \((6/\pi)\exp(-14/(215s))\). Its determinant is at least the pre-widening determinant, and the remaining factors in (14) are bounded by \((1+2^{-46})^3<1+2^{-44}\). The lower Machin sum in the scalar Fourier subsection exceeds \(314159/100000\) by clearing denominators. Since every \(s\le2767\), and \(e^x\ge1+x\) for \(x\ge0\), the constant multiplying the reciprocal covolume is less than
\[
 \frac{(600000/314159)(1+2^{-44})}{1+14/(215\cdot2767)}
 <\frac{190985}{100000}=C',
\]
where the last inequality follows by multiplying by the positive denominators. The resulting atom is at most \(C'/(w_*^2\operatorname{covol}(\mathcal R))\le C'/(\sqrt3 s_i w_*^2)<c_i/w_*^2\), contradicting the assumed atom. Amendment DensityCert checks the cutoff comparisons for every layer.

Index the 264 directions as \(h_0,\ldots,h_{263}\), in layer order. Write \(r=u\) for the search vector defined by these independent boxes and the displayed centering expression; it has no moment shifts. The public directions \(h_j\) are used solely in the independent polynomial perturbation of C7, only on the right ciphertext exponents. All prescribed completions cancel this perturbation regardless of \(\mu\). The uncentered honest integer \(u(v)\) is nonnegative and at most \(\sum_{i>0}(w_i+1)+W+2\), by the two half-sum roundings. This upper bound is at most
\[
 (N+47771\cdot2028138/1048576+11192\cdot3501628/1048576+3570\cdot6028007/1048576+1282\cdot10812735/1048576+459\cdot16425723/1048576+162\cdot24178009/1048576+60\cdot34192868/1048576+25\cdot56399706/1048576+5\cdot56399706/1048576)g+N+64528<H,
\]
since \(47771\cdot2028138/1048576+11192\cdot3501628/1048576+3570\cdot6028007/1048576+1282\cdot10812735/1048576+459\cdot16425723/1048576+162\cdot24178009/1048576+60\cdot34192868/1048576+25\cdot56399706/1048576+5\cdot56399706/1048576<178012\) and \(64528<178012\). Each individual box width is below \(q\), and the checked representative bound gives \(2H+1<q\). The sharper centered bound used by search_spread follows below.

### Lemma 4.5 for the bounded search sampler

For any stack \(\mathbf W\) define \(\operatorname{gp}(\mathbf W)=\max_y\Pr[\mathbf W r=y]\) on the actual sampled integer vector \(r=u\), reducing modulo \(q\) for the matrix application. If its row space has rank \(d\), choose \(d\) independent columns, including column zero when nonzero. Fix all nonpivot draws. First solve for each selected nonhomogeneous coordinate, which are independent and have probability at most \(1/g\) each. If column zero was selected, its fixed value determines the independent diamond once the nonhomogeneous coordinates are fixed. It contributes at most \(1/W\le1/g\). If column zero vanishes, it need not be fixed. Thus \(\operatorname{gp}(\mathbf W)\le g^{-d}\) for every stack. If its row space is spanned by exterior unit vectors \(e_i\), \(i\in[N]\), the output has exactly the fibers of the corresponding exterior coordinates because each linear map factors as an injective map following that projection. These exterior coordinates are independent uniforms of width \(g\), so every supported output has probability exactly \(g^{-d}\). This proves the equality clause also for the empty span. For every \(v\) in the row space, \(v^\top r\) is a fixed linear function of the stack output, so each stack fiber is contained in one fiber of \(v^\top r\); hence \(\operatorname{gp}(v^\top)\ge\operatorname{gp}(\mathbf W)\). This supplies the full rank inequality, equality clause, and row-space inequality for the sampler, independently of whether its input Boolean vectors pass the system.

For the ciphertext-specific comparison distribution write \(\operatorname{gp}_{\rm eff}(\mathbf W)=\max_y\Pr[\mathbf W t=y]\) for \(t=r+\sum_j\xi_j h_j\) in the equivalent experiment of C7. Averaging translates gives \(\operatorname{gp}_{\rm eff}\le\operatorname{gp}\). If any \(h_j\) has nonzero image, condition on the other shifts and \(r\): the output depends injectively on the remaining uniform scalar, and hence has mass at most \(1/q\). If all \(h_j\) vanish under the stack, the two output laws coincide. The joint box and Fourier proofs below bound this effective probability on rank-two and higher outputs. Neither the statement nor the proof of the preceding rank lemma uses this second distribution.

### Lemma 5.5 on the whole Boolean domain

For every \(v\in\{0,1\}^{N'+1}\) with \(v_0=1\), including a vector with invalid or absent binary completion, let \(c_v\) be the public center specified in search_spread. The search sampler has \(r(v)=u(v)\) on its entire support. The exact expansion in search_spread expresses \(r(v)-c_v\) as a sum of independent centered uniform draws with signs \(v_i-1/2\), the centered diamond, and a rounding correction of absolute value at most \(3/2\). The pointwise centered bound is below \(H/2\), and its second moment is at most \(\sigma_+^2\) by the variance calculation there. No shift or seed occurs in \(c_v\). These bounds are for arbitrary Boolean \(v\) and hold in particular for \(v=e_0\). For every completed witness the honest pairing identity in C7 has scalar \(r(v)\) because the separate right polynomial perturbation cancels. The hypothesis of completion is used for that pairing identity, not for the unrestricted range or second moment.

In the independent-coordinate variant of the background statement, let \(r_0,\ldots,r_N\) be independent width-\(g\) uniforms and \(c_v=\lfloor (1+\operatorname{wt}(v))(g+3)/2\rfloor\). Here the floor changes the mean by at most \(1/2\) since the mean is half-integral. The mean-centered sum over the \(1+\operatorname{wt}(v)\) selected entries has variance \((1+\operatorname{wt}(v))(g^2-1)/12\). Thus its centered RMS about \(c_v\) is at most \(g\sqrt{(1+\operatorname{wt}(v))/12}+1/2\). The pointwise distance is at most \((1+\operatorname{wt}(v))(g-1)/2+1/2 < (N+1)(g+1)\le H\). If the variant is used outside the guarded construction, its original bound \(B=(N+1)(g+1)\) applies by the same inequality. This establishes both sampler cases of the background range statement.

### Fourier bound for arbitrary rank-two fibers

For this subsection fix the selected public seed and its code and live responses, with a good code. The box draws are independent of these responses. The output is evaluated on the effective ciphertext mask \(t\) of C7. If a rank-two output does not annihilate all perturbation directions, its atom is at most \(1/q<\theta_c\). For outputs annihilating the directions, the shifts disappear. The proof uses the independent nonhomogeneous draws and diamond, and never assumes that the output rows are Boolean or passing.

The homogeneous coordinate is a function of all nonhomogeneous draws plus the diamond. When it appears in a rank-two output, a scalar projection eliminating its column depends only on independent nonhomogeneous draws. After conditioning on all those draws in the full output, the diamond is a single independent variable in the nonzero homogeneous direction. This gives the decomposition used below.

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
Indeed \( (6283/2000)^2(1-2/2^{186})/6>411/250\) and \( (6283/2000)^4/180>27/50\), by clearing denominators. The bounds \(6283/2000<\pi<22/7\) used here and below follow by integrating the alternating series bounds for \(1/(1+t^2)\) in \(\pi=16\arctan(1/5)-4\arctan(1/239)\). Explicitly, the lower expression is \(16(1/5-1/(3\cdot5^3)+1/(5\cdot5^5)-1/(7\cdot5^7))-4/239\) and the upper expression is \(16(1/5-1/(3\cdot5^3)+1/(5\cdot5^5))-4(1/239-1/(3\cdot239^3))\). Clearing denominators places the first above \(6283/2000\) and the second below \(22/7\). To derive the identity, the double-angle formula gives \(\tan(2\arctan(1/5))=5/12\) and \(\tan(4\arctan(1/5))=120/119\). The tangent of \(4\arctan(1/5)-\arctan(1/239)\) is one by the subtraction formula. The angle is positive and below \(4/5<\pi/2\), so it equals \(\pi/4\).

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

Let \(U\subseteq\mathbb F_q^k\) be the image of the two Fourier variables under evaluation on \(3\le k\le7\) columns of pairwise distinct directions. Projection onto every coordinate pair is an isomorphism. We bound the normalized \(a\)-th moment of the product of their absolute Fourier factors for \(9\le a\le233\). Put \(\delta=g/q\) and \(x=\delta |t|\) for the least absolute integer representative \(t\). The geometric-sum formula gives \(|\phi(t)|=|\sin(\pi x)/(g\sin(\pi x/g))|\), with value one at zero. For \(0\le y<\pi\), \(\sin y/y\le e^{-y^2/6}\). Indeed, \(\sin y-y\cos y\) has derivative \(y\sin y\ge0\), and \((1-y^2/3)\sin y-y\cos y\) has derivative \((y/3)(\sin y-y\cos y)\ge0\). Both vanish at zero. Dividing the second inequality by \(y\sin y\) and integrating yields the bound, including the endpoint by continuity. The sine series gives \(\sin z/z\ge1-z^2/6\) for \(0\le z\le 2\pi/g\). Since \(-\log(1-s)\le2s\) for \(0\le s\le1/2\), for \(x\le1\) the factor to power \(a\) is at most \(\exp(-cx^2)\), with \(c=411a/250\) because \(a\pi^2(1-2/g^2)/6>c\). The inequalities \(6283/2000<\pi<22/7\) were proved in the scalar Fourier bound above.

For \(1<x<2\) the sine lower bound gives \(g\sin(\pi x/g)>3x\). For \(x\ge2\) concavity on \([0,\pi/2]\) gives \(g\sin(\pi x/g)\ge2x\). Bound each decreasing power on a positive grid by its first endpoint plus its integral divided by the step. The normalized mass outside \(x\le1\) is then at most
\[
 \frac2g\left[3^{-a}(2^{-155}+1/(a-1))+2^{-a}(2^{-(a+155)}+2^{-(a-1)}/(a-1))\right]
 =\frac{T_a}{g}.
\]
The main part has normalized sum at most \((\delta+C)/g\), with \(C=\sqrt{\pi/c}<489/1000\) the Gaussian integral. The full normalized sum is below \(1/(2g)\), since \(\delta<2^{-155}\) and \(T_a<6/100000\) for \(a\ge9\) by bounding it at nine. For each tail coordinate drop all but it and one other coordinate. Pairwise bijective projection gives the product of the corresponding normalized one-dimensional bounds. Summing over the possible tail coordinates adds at most \(k T_a/(2g^2)\).

The main part is at most \(q^{-2}\) times the Gaussian sum on \(\mathcal L=\{z\in\mathbb Z^k:z\bmod q\in U\}\), a full-rank lattice containing \(q\mathbb Z^k\). Start with a shortest nonzero vector, then repeatedly take a shortest vector in the orthogonal projection along the already chosen span. In each projected lattice a shortest vector is primitive. It extends to an integer basis because the Euclidean algorithm sends its coordinates in an integer basis to a vector with its greatest common divisor, one, in the first coordinate and zeros elsewhere. Projecting along that vector sends the remaining basis vectors to a real basis that generates the projected lattice over the integers. Lifting the chosen vectors back gives an integer basis of \(\mathcal L\).

Write \(h_i\) for the positive orthogonal length at stage \(i\). Lift a shortest vector of stage \(i+1\) into stage \(i\) and subtract multiples of the stage \(i\) vector until the component in its direction is of size at most \(h_i/2\). Shortestness gives \(h_{i+1}\ge\sqrt3h_i/2\ge4h_i/5\), and \(h_1\ge1\). Put \(d_j=\prod_{i=1}^j h_i\). Its square is the sum of squares of the \(j\)-row minors of the first \(j\) integer basis columns by the Gram determinant formula. The reductions lie in a two-dimensional space. Subtract integer lifts of combinations of a maximal independent subset of the reduced columns from all other columns. These operations preserve the minors and leave at least \(j-2\) columns divisible by \(q\), so \(d_j\ge q^{j-2}\) for \(j\ge3\). For \(j=2\), if both reductions are independent, every pair minor is nonzero by the projection property. Otherwise a nonzero minor is divisible by \(q\). In the independent case there is a stronger bound. On every four indices the minors satisfy \(M_{ij}M_{uv}-M_{iu}M_{jv}+M_{iv}M_{ju}=0\) for \(i<j<u<v\), by expanding the two-column determinants. If all six minors on those rows had magnitude one, the left side would be odd. Therefore at \(k=4\) the six squared minors sum to at least \(9\).

For every five rows the ten squared minors sum to at least \(24\). If all absolute minors are at least two, their sum is at least 40. Otherwise use a pair of determinant \(+1\) or \(-1\) as an integer coordinate basis in the two-column row space. The resulting pair is \((1,0),(0,1)\) and a basis change of determinant \(+1\) or \(-1\) preserves all absolute minors. Replacing each remaining row by its primitive integer vector (divide by the positive greatest common divisor) only decreases the corresponding minors. The remaining three rows have both coordinates nonzero because they are independent of both coordinate axes. Each supplies to the sum of squares its squared Euclidean norm from its minors with the two axes. The axis pair contributes one. The only primitive directions with squared norm two are \((1,1),(1,-1)\). Those of squared norm five are \((1,\pm2),(2,\pm1)\), whose mutual determinants have magnitude at least three, by the four possible slopes. All other primitive nonaxis vectors have squared norm at least ten. These elementary restrictions give the following exhaustive cases.

- If both norm-two directions occur, the minor between them contributes four and the sum of their squared minors against the third row \((x,y)\) is \((x+y)^2+(x-y)^2=2(x^2+y^2)\). The axis and norm contributions give a total of \(9+3(x^2+y^2)\ge24\).
- If exactly one norm-two direction occurs and the other two are norm five, the total is at least \(1+(2+5+5)+9+1+1=24\). If their norms squared are five and ten, the norm-ten row has coordinates of magnitude one and three, so its minor with the norm-two row has magnitude at least two. The total is at least \(1+(2+5+10)+4+1+1=24\). If the larger norm squared is above ten, it is at least thirteen, since neither eleven nor twelve is a sum of two positive integer squares. Then even three unit contributions give \(1+(2+5+13)+3=24\). When both remaining norms squared are at least ten the bound is at least \(1+(2+10+10)+3>24\).
- If no norm-two direction occurs and at least two norm-five directions occur, the total is at least \(1+15+9+2>24\). If fewer than two norm-five directions occur the three norms squared alone sum to at least 25.

At \(5\le k\le7\), sum this five-row bound over all five-row subsets. Each coordinate pair occurs in \(\binom{k-2}3\) of them. Therefore the sum over all squared minors is at least \(24\binom k5/\binom{k-2}3=(24/10)\binom k2\). It is an integer, so we use \(D_3^2=3,D_4^2=9,D_5^2=24,D_6^2=36,D_7^2=51\), with \(d_2\ge D_k\). When the two basis columns were dependent modulo \(q\), any nonzero minor is divisible by \(q\) and gives the same lower bound.

A Gaussian sum along any translated line of spacing \(h\) is at most \(1+C/(\delta h)\). Integrate the bound \(1+2R/h\) on the count in a radius-\(R\) interval across Gaussian level sets. In triangular basis coordinates apply this uniform bound to each successive line. The normalized sum is at most \(g^{-2}\delta^2\prod_i(1+C/(\delta h_i))\). If \(d_2\le2^{32}\), then \(h_3\ge q/2^{32}\), and \(h_i\ge h_3/3\) for \(i\ge3\). The last at most five factors contribute at most \((1+3\cdot2^{-61})^5<1+2^{-56}\). The first two factors multiplied by \(\delta^2\) contribute at most \(C^2/d_2+3\delta+\delta^2\). If \(d_2>2^{32}\), every product of \(j\) different lengths is at least \((4/5)^{j(k-j)}d_j\), by comparing the \(r\)-th chosen index to \(r\). Each pair product is above \(d_2/10\), and each product for \(j\ge3\) is above \(d_j/15\). Expanding the product multiplied by \(\delta^2\), the pair contribution is at most \(210/2^{32}\), the terms of degree \(j\ge3\) sum to at most \(128\cdot15/g\) because \(\delta^{2-j}/d_j\le g^{2-j}\), and the remaining terms are at most \(30\delta+\delta^2\) because \(h_i\ge (4/5)^6\). With \(\delta<2^{-155}\) and \(g\ge2^{93}\), both cases give a main bound at most \(g^{-2}(\pi/(cD_k)+10^{-7})\). Add the tail and use \(\pi<22/7\). The resulting upper bound on \(g^2\) times the normalized moment is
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
 (C_2,C_3,C_4,C_5,C_6,C_7)=(1913,1105,638,392,320,271).
\]
These comparisons follow from \(aT_a\le9T_9\): in the displayed formula for \(T_a\), the factors \(a/(a-1)\), \(a/3^a\), and \(a/4^a\) decrease for \(a\ge9\). Use \(9T_9<2/10000\) and \(a10^{-7}\le233/10^7\). For \(L_3,L_4,L_5,L_6,L_7\) use the lower bounds \(1732/1000,3,4898/1000,6,714/100\), respectively. For each \(k\ge3\) it suffices to compare the rational \((22/7)/( (411/250)L_k)+233/10^7+k/10000\) with \(C_k/1000\). At \(k=2\), compare \((22/7)/(411/250)+466\cdot2^{-155}+4/10000\) with \(1913/1000\). The rounded-up millionths of these six rational upper bounds, in order, are \(1912115,1104086,637663,390830,319245,268473\) or smaller. These are all below \(1000C_k\).

#### Rank-two mass for the layered sampler

All rows in this argument have zero coefficients on the homogeneous coordinate and the four tags unless explicitly considering those coordinates. Fix a seed with a good code and its live and code responses, independently of the sampler and amplitudes. If an output does not annihilate every perturbation direction, its atom is at most \(1/q<\theta_c\) by the uniform translation in a nonzero image direction. Otherwise the output on the nonhomogeneous coordinates is given by its coefficients on the original independent draws.

The nonhomogeneous and nontag coordinates form consecutive blocks \(0,\ldots,8\), where zero means the exterior. The width on block \(i\) is \(w_i\), with \(w_0=g\) and \(w_i=W_i\) otherwise. For a row whose components vanish on all blocks above \(i<8\), its restriction to block \(i\) annihilates the next table. Indeed its evaluations on the next table's directions have contributions only from block \(i\), because both the homogeneous coefficient and the restriction to its completion block vanish. Thus the conditional scalar and rank-two bounds on block \(i\) are
\[
 F_i=1382/(1000w_i\sqrt{2s_i}),\qquad c_i/w_i^2,
 \qquad (s_i)=(2767,740,248,85,30,13,6,3),\qquad (c_i)=(34565763,129312680,385466112,1142335874,3675508039,8481941628,18377540194,36755080388)/10^{11} .
\]
For the final block the width is \(W\). A nonzero scalar row on that block has conditional atom at most \(1/W\) by fixing all but one active draw. A rank-two output has atom at most \(1/W^2\) by fixing all but two draws on independent active columns. These two estimates do not require any final parity directions. Write \(d=1048576\) and \(r_i=d w_i/g\) for \(i=0,\ldots,8\). Amendment DensityCert checks \(2\cdot10^6 s_i r_i^2>1382^2r_L^2\), so \(F_i<1/W\). It also checks \(c_0r_i^2\ge c_i d^2\) and \(c_0r_L^2>d^2\). Thus \(c_i/w_i^2\le c_0/g^2=\theta_c\) and \(1/W^2<\theta_c\).

A nonzero homogeneous-zero scalar row that uses a tag column has atom at most \(1/W\). If it uses no tag, condition on all draws below its highest active block and apply the corresponding scalar estimate. Thus the same bound holds for any nonzero homogeneous-zero scalar annihilator. For a rank-two output with nonzero homogeneous column, project away that column. The projected scalar has atom at most \(1/W\); for fixed nonhomogeneous draws the second equation fixes at most one value of the independent diamond, giving atom at most \(1/W^2\). If the homogeneous column is zero but some tag column is nonzero, project away that tag and fix its draw after the same projected bound. These cases cost at most \(\theta_c\).

When the homogeneous and tag columns vanish, take the largest active block. If that block has rank two, condition on the preceding draws and use its conditional rank-two bound. If it has rank one, one scalar projection kills that line. Its nonzero row is supported on earlier draws and has atom at most \(1/W\), by the scalar conclusion. After conditioning on those draws, the other equation uses the active block and has atom at most \(1/W\) by the corresponding scalar bound. The product is at most \(1/W^2<\theta_c\). Fibers of even higher rank are contained in a two-output fiber along any two independent outputs. This proves the global cutoff for the effective sampler.

### Universal heavy classification for the bounded search sampler

Use \(\theta=3/(4g)\) in the bounded sampler. Rank at least two gives \(\operatorname{gp}\le g^{-2}<\theta\) by the unrestricted rank lemma. For a rank-one space take a generator \(v\). A nonzero homogeneous coefficient gives mass at most \(1/W\) by conditioning on all nonhomogeneous draws and fixing the diamond. If the homogeneous coefficient is zero and a widened coordinate appears, conditioning on other coordinates gives mass at most \(1/W_1\) since this is the smallest widened width. Both are below \(\theta\) by the chosen widths. Hence a heavy generator is supported only on exterior coordinates.

If four or more exterior coefficients are nonzero, Fourier inversion and Hölder with four factors give mass at most \(F_4\). To evaluate this bound, the sum of two independent uniform variables on \(\{0,\ldots,g-1\}\) has counts \(1,2,\ldots,g-1,g,g-1,\ldots,1\). Their absolute differences are less than \(q\). Thus \(g^4 F_4=g^2+2\sum_{i=1}^{g-1} i^2=(2g^3+g)/3\), using the finite sum of squares, which follows by telescoping \((i+1)^3-i^3=3i^2+3i+1\). It follows that \(F_4\le3/(4g)\) because \(g\ge2\). A heavy generator has support at most three.

For any pair in that support divide the two coefficients by the first and call the ratio \(\alpha\ne0\). Conditioning on the other exterior coordinates shows that some equation \(x+\alpha y=z\) on two width-\(g\) consecutive boxes has more than \(3g/4\) solutions, since otherwise no atom exceeds \(\theta\). The selected \(x\) values and the selected \(y\) values are both sets of that many distinct integers in intervals of length \(g\), because either coordinate determines the other. Each set contains adjacent integers: a subset with no adjacent members has size at most \(g/2\) since \(g\) is even. Adjacency of \(y\) implies that the signed representative of \(\alpha\) has magnitude at most \(g-1\), by subtracting the two solutions. Adjacency of \(x\) gives the same bound on the signed representative of \(\alpha^{-1}\). Their integer product is congruent to one modulo \(q\) and has magnitude at most \((g-1)^2<q-1\) by \(g<2^{98}\), \(q>2^{253}\). Thus the product is one as an integer, so \(\alpha=\pm1\). Normalize by one nonzero coefficient. It follows that a heavy line has a generator \(x\) with at most three nonzero entries, all exterior and equal to \(+1\) or \(-1\). Its Euclidean norm is at most \(\sqrt3<2\). For effective atoms, averaging translations shows that heavy implies this same bounded-sampler classification. Expansion along \(1,T\) preserves fiber probabilities for both masks, as proved in msis_bound, so it gives the same rank and existence statement for every relative stack.

## Amendment search_spread

Set \(\sigma_+=g\sqrt{(N+47771\cdot4113343747044/1099511627776+11192\cdot12261398650384/1099511627776+3570\cdot36336868392049/1099511627776+1282\cdot116915238180225/1099511627776+459\cdot269804376072729/1099511627776+162\cdot584576119204081/1099511627776+60\cdot1169152222065424/1099511627776+33\cdot3180926836886436/1099511627776)/48}+2\) and
\[
 {\rm search\_spread}=\left(\frac{20}{37}\left(\frac{165189}{10^5}\sqrt{\sigma_+}+2\frac{129879}{100000}\sqrt{W/2}\right)\right)^2,\qquad W=56399706g/1048576.
\]
For the centered anchor with completed Boolean vector \(v\), let \(\mu_i=(w_i+3)/2\), \(\mu_\diamond=(W+3)/2\), and subtract the public integer
\[
 c_v=\left\lfloor A_0+\mu_\diamond+
               \sum_{i>0}(v_i-1/2)\mu_i\right\rfloor.
\]
For every internal Boolean \(v\) with \(v_0=1\), the centered integer \(X=u(v)-c_v\) is the sum of centered independent box draws with coefficients \(v_i-1/2\), the centered diamond with coefficient one, and an absolute rounding correction of at most \(3/2\). Before rounding its variance is bounded by
\[
 \frac{g^2}{48}\bigl(N+47771\cdot4113343747044/1099511627776+11192\cdot12261398650384/1099511627776+3570\cdot36336868392049/1099511627776+1282\cdot116915238180225/1099511627776+459\cdot269804376072729/1099511627776+162\cdot584576119204081/1099511627776+60\cdot1169152222065424/1099511627776+33\cdot3180926836886436/1099511627776\bigr)
     =\frac{g^2}{48}(N+47771\cdot4113343747044/1099511627776+11192\cdot12261398650384/1099511627776+3570\cdot36336868392049/1099511627776+1282\cdot116915238180225/1099511627776+459\cdot269804376072729/1099511627776+162\cdot584576119204081/1099511627776+60\cdot1169152222065424/1099511627776+33\cdot3180926836886436/1099511627776)
\]
from the uniform interval variance \((w^2-1)/12\). Hence its root mean square is at most \(\sigma_+\). Deterministically it is at most \(\sum(w_i-1)/4+(W-1)/2+3/2<H/2\) by the formula for \(H\) in Bsearch. Condition on the seed, the completed input and the first-source values used to select the decoding branch. The integer box and diamond draws retain their independent laws under this conditioning. The completed witness cancels every public moment shift, so this is the actual centered log in the group.

### Quantitative comparison with the Gaussian law

Smooth the centered log before rounding by adding an independent centered continuous uniform of width one to each discrete box or diamond before its signed coefficient. Conditional on the discrete draws, the jitter has mean zero. Each smoothed draw is uniform on the continuous interval of its original width. Let \(\sigma_0^2=g^2(N+47771\cdot4113343747044/1099511627776+11192\cdot12261398650384/1099511627776+3570\cdot36336868392049/1099511627776+1282\cdot116915238180225/1099511627776+459\cdot269804376072729/1099511627776+162\cdot584576119204081/1099511627776+60\cdot1169152222065424/1099511627776+33\cdot3180926836886436/1099511627776)/48\) be the variance of the result. The coefficients count the completion draws, the four ordinary tags, and the diamond with four times the variance of an ordinary tag. The variance weight at denominator \(1099511627776\) has numerator \(1437668340229886361\), between \(48\cdot165^2\cdot1099511627776\) and \(48\cdot166^2\cdot1099511627776\). Thus \(165g<\sigma_0=\sigma_+-2<166g\) using \(g>2^{93}\) and \(\sigma_+/\sigma_0<1+1/200000\) because \(2/\sigma_0<1/200000\).

Divide the smoothed centered sum by \(\sigma_0\) to obtain \(Y\), with \(\sum_i a_i^2=3\) for its independent normalized uniform half-widths. Since \(165g<\sigma_0\) by squaring its formula, the diamond has half-width at most \(56399706/(2097152\cdot165)\le47/250\), and every ordinary draw has half-width at most half of this because it has width at most \(W\) and is multiplied by \(1/2\). All \(N\) exterior draws have half-width \(a_e=g/(4\sigma_0)\) with \(1/664<a_e<1/660\).

Write \(\psi(t)=\mathbb E\cos(tY)=\prod_i\sin(a_i t)/(a_i t)\), using symmetry and independence. For \(0\le t\le14\), every \(a_i t\le329/125\). For \(u=y^2/6\le7/6\), the alternating sine series gives
\[
 \frac{\sin y}{y}\ge1-u+(3/10)u^2-(3/70)u^3\ge(1-u/2)^2.
\]
The last comparison uses \(3/10-(3/70)(7/6)=1/4\). The sine-series remainder after the sixth-order term is nonnegative: its terms from degree eight onward alternate, decrease to zero in absolute value, and start positive. For \(0\le z\le3/5\), the derivative of \(\log(1-z)+z+z^2\) is \(z(1-2z)/(1-z)\). It is nonnegative up to \(1/2\) and nonpositive thereafter, so the minimum is at one of the two endpoints. At zero its value is zero. At \(3/5\) its value is \(24/25-\log(5/2)>0\), since the first four exponential-series terms at \(24/25\) already exceed \(5/2\). Thus \(\log(1-z)\ge-z-z^2\) throughout this range. Apply it to \(z=u/2\) to obtain \(\log(\sin y/y)\ge-y^2/6-y^4/72\). Together with the scalar Fourier upper sine bound proved above this yields
\[
 e^{-t^2/2-t^4/8000}\le\psi(t)\le e^{-t^2/2}.
\]
Indeed \(\sum_i a_i^4/72=[N+47771(2028138/1048576)^4+11192(3501628/1048576)^4+3570(6028007/1048576)^4+1282(10812735/1048576)^4+459(16425723/1048576)^4+162(24178009/1048576)^4+60(34192868/1048576)^4+45(56399706/1048576)^4]g^4/(72\cdot256\sigma_0^4)<1/8000\). Consequently \(|\psi(t)-e^{-t^2/2}|\le(t^4/8000)e^{-t^2/2}\) on this interval. Here \(a_1=(2028138/1048576)a_e\) for the first completion block. We have \(a_e<a_1<4a_e\) by integer multiplication and \(14<\pi/a_1\) from \(a_e<1/(4\cdot165)\). For \(14<t\le\pi/a_1\), retaining exterior and first-completion factors gives \(|\psi(t)|\le\exp(-(Na_e^2+47771a_1^2)t^2/6)\le e^{-t^2/10}\) by C7 and \(a_e>1/664\). For \(\pi/a_1<t\le\pi/a_e\), the 47771 first-completion factors each have absolute value at most \(1/\pi\), giving an integral at most \(\pi^{1-47771}/a_e\). For \(t>\pi/a_e\), the exterior factors integrate to at most \(\pi^{1-N}/(a_e(N-1))\). These last two add to less than \(10^{-30}\) since \(2<\pi<4\), \(1/a_e<664\) and \(N,47771>200\). The first tail and the Gaussian tail together integrate to at most \(2e^{-196/10}/(14/10)<10^{-7}\) by \(t^2/10\ge(14/10)t\) there, with \(e>5/2\). Indeed \(2(2/5)^{19}/(14/10)<10^{-7}\). For the tail integrals weighted by \(1/t^2\) the same upper bounds hold. The Gaussian moments from integration by parts and \(\sqrt{\pi/2}<63/50\) give the interior bounds \(3(63/50)/8000\) and \((63/50)/8000\), respectively. Adding \(10^{-7}+10^{-30}\) keeps them below \(1/2100\) and \(1/6200\), respectively, by cross multiplication. Hence
\[
 \int_0^\infty|\psi(t)-e^{-t^2/2}|\,dt<1/2100,\qquad
 \int_0^\infty \frac{|\psi(t)-e^{-t^2/2}|}{t^2}\,dt<1/6200.
\]

Let \(Z\) be standard normal. For any continuous compactly supported \(h\), the first integral implies
\[
 |\mathbb E h(Y)-\mathbb E h(Z)| \le \frac{1}{2100\pi}\int_{\mathbb R}|h(x)|\,dx .
\]
To see this without any inversion assumptions on \(h\), add independent normal noise of standard deviation \(\epsilon>0\) to each law. The smoothed density is the expectation of the translated Gaussian density, whose Fourier integral converges absolutely. Interchanging expectation with that integral gives the density difference bounded uniformly by \((1/\pi)\int_0^\infty|\psi(t)-e^{-t^2/2}|\,dt\), since the smoothing multiplies by \(e^{-\epsilon^2 t^2/2}\). Dominated convergence against the bounded continuous \(h\) as \(\epsilon\) tends to zero gives the inequality. The standard normal transform used here follows by differentiating its integral in \(t\) and integrating by parts to obtain derivative \(-t\) times the transform, with initial value one.

For the absolute mean, \(\int_0^\infty(1-\cos(tx))\,dt/t^2=C|x|\) by substitution, with \(C\) finite and positive. Taking a standard normal input and interchanging nonnegative integrals gives \(C\sqrt{2/\pi}=\int_0^\infty(1-e^{-t^2/2})dt/t^2=\sqrt{\pi/2}\), the second equality by integration by parts. Thus \(C=\pi/2\), and the second comparison integral implies \(|\mathbb E|Y|-\sqrt{2/\pi}|<2/(6200\pi)\). The bounds on \(\pi\) in the scalar Fourier section give
\[
 7977/10000<\sqrt{2/\pi}<7981/10000,
\]
by squaring and clearing denominators. The resulting upper bound on \(\mathbb E|Y|\) is \(7981/10000+2/(6200\pi)\). Jensen applied conditionally on the discrete draws and the at most \(3/2\) rounding correction bound \(\mathbb E|X|\) by \(\sigma_0(7981/10000+2/(6200\pi))+3/2\). Using \(\pi>3\) and \(\sigma_0>165g>2^{99}\), this is at most \((7983/10000)\sigma_+\).

### Ordinary signed search at three scales

For the anchor set \(R_0=\sigma_+\). For both increments set \(R_1=R_2=293W/1000\). The preceding variance bound gives anchor RMS at most \(R_0\). Each centered increment is uniform on \(1-W/2,\ldots,W/2\), with absolute mean \(W/4\) and mean-square value \((W^2+2)/12\): its variance is \((W^2-1)/12\) and its mean is \(1/2\). Thus its RMS is at most \(293W/1000\), as can be seen by multiplying by \(12\) and using \(W>2^{96}\). The \(L^2\) triangle inequality bounds the RMS of the sum of the three recovered magnitudes by \(R_0+2R_1\). It is strictly below the declared spread. Put \(x=\sqrt{R_1/R_0}>15/100\) since \(R_1>15g\) and \(R_0<167g\). The square root of the declared spread divided by \(\sqrt{R_0}\) is \(a+2bx\), with \(a=(20/37)(165189/10^5)>89/100\) and \(b=(20/37)(129879/100000)\sqrt{500/293}>91/100\) by squaring. Thus
\[
 (a+2bx)^2-1-2x^2
   =(a^2-1)+4abx+(4b^2-2)x^2
   >(89/100)^2-1+4(89/100)(91/100)(15/100)>0.
\]
This proves the needed spread bound for the actual sum of the three recovered magnitudes.

### Midpoint traversal for the two increments

Each increment \(x\) is uniform on the \(W\) consecutive integers \(1-W/2,\ldots,W/2\) with \(A=W/2\), conditional on the first-source selector. Put $U=21/25$ and $b=\lfloor\sqrt{A/U}\rfloor>2^{48}$, so $Ub^2\le A<U(b+1)^2$. Use babies $iP$ for $0\le i\le b+1$. From giant ordinal zero alternate centers $2bi$ and $-2(b+1)i$, positive first at each $i$. Giant $c$ stores the sign class of $Q-cP$. Check new insertions across lists and compare giants only at distinct centers. A baby match gives $c\pm i$ and opposite giant values give $(c+c')/2$. The full signed equality and the final group check use the native verification below. For positive centers use cells with integer offsets \([-b,b-1]\), for negative centers use \([-b-1,b]\), and for zero use \([-b-1,b-1]\). They partition the integers and every absolute offset is at most \(b+1\). The valid bounded log is unique by $2H+1<q$.

At normalized giant time $u\le U$ use baby radius $h(u)=7u/8$ through $8/11$, then $h(u)=1/5+3u/5$. Insert giant $j$ at $j/b$ and baby $i$ at the first time $i/b\le h(u)$, with babies first at ties. At $U$ finish the giants through ordinal $\lceil Ub\rceil+8$, then insert the remaining babies. The nearest same-sign center has ordinal at most $|x|/b+2<Ub+4$, and residual at most $b+1$. Thus the terminal sweep covers the support. At most 12 terminal entries exceed the two axes. The same schedule is used for both increments.

At a prefix containing indices through $bu,bh$, where $0\le u\le U$, $0\le h\le1$, the ordinary signed cells cover probability at least $uh/U-16/b$. Take $\max(0,\lfloor(bu-7)/2\rfloor)$ centers on each side and the half-open integer intervals of radius $\lfloor bh\rfloor$ there. These intervals are disjoint. Their farthest endpoint has absolute value at most $(bu-7)(b+1)+b\le Ub^2-5b$, so they lie strictly inside the support. If $bu\ge9$ and $bh\ge1$ they contain at least $2(bu-9)(bh-1)$ integers. After division by $W$ the deficit from $uh/U$ is at most $(9+U)/(Ub)+2/b<16/b$, using $b^2/W\ge(1-2/b)/(2U)$. For smaller axes the asserted lower bound is nonpositive.

For positive odd $d$ and $j\ge1$, pair positive giant index $d+j$ with negative index $j$, then interchange those indices. Their midpoint targets are $db-j$ and $-d(b+1)-j$. If $2(d+j)+2\le bu$ and $j<b(1-h)-2$, the pairs have arrived. Here $j<b/2$. The targets have nearest same-sign center distance at least $b-j$, hence are outside all radius-$bh$ ordinary cells. The opposite sign centers are no closer. Both magnitudes are at most $(d+j)(b+2)\le Ub^2/2+Ub<A-1$. Offsets $0<j<b/2$ give distinct integers within each sign and never cross zero.

Define $G(z,v)=z^2/2$ for $v\ge z$, and $zv-v^2/2$ for $0\le v<z$, the area of $t,w\ge0$ with $t+w\le z,w\le v$. The rectangles $[d-1,d+1)\times[j-1,j)$ tile the quadrant. In scaled coordinates each has area $2/b^2$, which accounts for two targets. The region $t+w\le(u/2-4/b)_+$ and $w\le(1-h-3/b)_+$ lies in qualifying rectangles up to zero-area boundaries, since the sample indices satisfy $d/b\le t+1/b,j/b\le w+1/b$. Both partial slopes of $G$ are at most $1/2$ here, so this erosion loses at most $7/(2b)$. Together with $b^2/W\ge(1-2/b)/(2U)$ and $G\le U^2/8$, the additional probability is at least $G(u/2,1-h)/(2U)-4/b$.

Write $S(u,h)=1-uh/U-G(u/2,1-h)/(2U)$. Before a regular event $(u,h(u))$, all $j<bu$ and $i<bh(u)$ precede it despite ties. Apply disjoint coverage at $((u-1/b)_+,(h-1/b)_+)$, vacuous if either axis erodes to zero, since then $u\le8/(7b)$ on the regular schedule. For terminal baby \(i\le b\), the giants of the planned subprefix and all babies through \(i-1\) precede it. Apply coverage at \((U,(i-1)/b)\) for \(i\ge1\), and bound the difference from \(S(U,i/b)\) by \(2/b\) using the slope in the baby radius. Baby zero occurs in the main schedule at time zero. Thus each event in the uninterrupted order is needed with probability at most $S+24/b$ by the $20/b$ coverage error and the two slope bounds of two.

Sum giants on the $1/b$ mesh in $u$, babies through $b$ on the mesh in $h$ with $u=U$ after $h(U)$. Composed slopes are below 4 and 6 by the forward and inverse slopes $7/8,5/3$. Full cells cost at most slope$/b$ each, plus two units for the giant zero endpoint and partial cell. Mesh error is below 12. Charge up to 12 extras in full, including giants past $\lfloor Ub\rfloor$ and baby $b+1$. The expected count is at most $b\int S(du+dh)+24(2b+12)/b+24<b\int S(du+dh)+256$.

For the first segment the integrand in $u$ is $(15/8)(1-15u^2/(16U))$. On $[8/11,U]$ it is $(8/5)(1+(4-16u-9u^2)/(25U))$. For the final segment from $h(U)$ to 1 it is $1+1/(4U)-1/4-(3/4+1/(2U))h+h^2/(4U)$ in $h$. Primitives are $(15/8)(u-5u^3/(16U))$, $(8/5)(u+(4u-8u^2-3u^3)/(25U))$ and $(3/4+1/(4U))h-(3/8+1/(4U))h^2+h^3/(12U)$. At the given limits $0,8/11,U$ and $h(U)=88/125,1$, the differences are $10205/9317$, $129888016/2183671875$, $1395011/39375000$. Their sum is $I=20620561/17325000$. The squared comparison
\[
 U(12987/10000)^2-I^2=166454182817/1200622500000000>0
\]
gives the expected primary count $(12987/10000)\sqrt{W/2}+256$ for each of the two increments. Each increment has this uniform marginal law, even though it can be correlated with the anchor. The anchor uses the same midpoint indices with its own schedule.

### Local probabilities for exact anchor midpoints

Let \(K=\sum_{i>0}(2v_i-1)u_i\) be the integer sum of nonhomogeneous signed boxes at the completed anchor \(v\). Its centered continuous counterpart, obtained after independently adding centered width-one jitters before taking the signs, has variance
\[
 s_0^2=\sum_{i>0}w_i^2/12=4\sigma_0^2-W^2/3
      =g^2 S/(48d^2).
\]
Here \(d=1048576\), \(S=4R_{\mathrm{var}}-16r_{8}^2\) where \(r_{8}\) is the numerator of the widest ratio \(W/g\), and \(R_{\mathrm{var}}\) is the displayed variance numerator at denominator \(d^2\). Thus \(S=5699778531529362468\). In particular \(s_0>2^{100}\) and \(s_0<2\sigma_+\). Write \(\mu_K=\mathbb E K\), and let \(\phi_K(t)\) be the real characteristic function of \((K-\mu_K)/s_0\). Uniform boxes are symmetric about their means. Integrating the individual integer frequencies over one period yields the exact grid identity
\[
 s_0\Pr[K=k]=\frac{1}{2\pi}\int_{-\pi s_0}^{\pi s_0}
                e^{-it(k-\mu_K)/s_0}\phi_K(t)\,dt.
\]

With \(a_i=w_i/(2s_0)\) and \(z=t/(2s_0)\), each characteristic factor is \(\sin(a_i t)/(w_i\sin z)\). Its continuous counterpart is \(\sin(a_i t)/(a_i t)\). We have \(\sum_i a_i^2=3\), and \(a_i<190/1987\) since \(2s_0> (3974/1000)\sigma_0\) and \(W/\sigma_0<94/250\) by the displayed width and variance. At \(0\le t\le14\), all \(|a_i t|<27/20\). The global sinc argument already gives the lower exponent \(-y^2/6-y^4/72\) on this range. The sine upper bound gives the other direction. Thus the continuous characteristic product is between \(e^{-t^2/2-t^4/16000}\) and \(e^{-t^2/2}\). Indeed its fourth coefficient is \(\sum_i a_i^4/72=V_{\mathrm{ord},4}g^4/(72\cdot16d^4s_0^4)\), where
\[
 V_{\mathrm{ord},4}=d^4[N+47771(2028138/1048576)^4+11192(3501628/1048576)^4+3570(6028007/1048576)^4+1282(10812735/1048576)^4+459(16425723/1048576)^4+162(24178009/1048576)^4+60(34192868/1048576)^4+29(56399706/1048576)^4].
\]
The cross-multiplied difference \(72\cdot16S^2-16000\cdot48^2V_{\mathrm{ord},4}=19383579161937503539920657481432940955648\) is positive.

The discrete denominator supplies the factor \((z/\sin z)^{456218}\). For \(0\le t\le14\), \(\log(z/\sin z)\le z^2/3\) by \(\sin z/z\ge1-z^2/6\) and \(-\log(1-x)\le2x\) for \(0\le x\le1/2\). With \(s_0>2^{100}\) and fewer than \(2^{19}\) summands, the logarithm of this factor is below \((49/3)2^{-181}<2^{-176}\). The factor differs from one by less than \(2^{-160}\) using \(e^x\le1+2x\) for such \(x\). It follows that \(|\phi_K(t)-e^{-t^2/2}|\le (t^4/16000)e^{-t^2/2}+2^{-160}\) there.

For this discrete comparison put \(a_e=g/(2s_0)\) and \(a_1=(2028138/1048576)a_e\). The same inequalities \(a_e<a_1<4a_e\) and \(14<\pi/a_1\) follow from \(s_0>1.987\sigma_0\) and \(\sigma_0>165g\). At \(14<t\le\pi/a_1\) both the exterior and first-completion numerator sinc arguments lie in \([0,\pi]\). The discrete denominator correction for a width \(w\) contributes at most \(z^2/3\) to its logarithm, as before, and \(z=a_wt/w\). Combining gives a total bound \(\exp(-(Na_e^2+47771a_1^2)(1-2/g^2)t^2/6)\le e^{-t^2/10}\) by C7, \(a_e>1/664\), and \(g>2^{93}\). For \(\pi/a_1<t\le\pi/a_e\), each first-completion factor is at most \(1/2\), since \(w_1\sin z\ge 2a_1t/\pi\) for \(z\le\pi/2\). Their integral is bounded by \((\pi/a_e)2^{-47771}\). For \(\pi/a_e<t\le\pi s_0\), the exterior factors are bounded by \((\pi/(2a_et))^N\), with integral at most \(2^{-N}\pi/(a_e(N-1))\). The two latter integrals have sum below \(10^{-30}\) with the same integer bounds as above. Both earlier tails, including the Gaussian tail, contribute less than \(2e^{-196/10}/(14/10)<10^{-7}\), since \(t^2/10\ge(14/10)t\) there and \(e>5/2\). These bounds and the Gaussian Fourier integral put the pointwise inversion error below \(1/10000\): the positive half integral is below \(3(63/50)/16000+14\cdot2^{-160}+10^{-7}+10^{-30}<3/10000\), and \(\pi>3\). Thus for \(y=(k-\mu_K)/s_0\),
\[
 s_0\Pr[K=k]\ge \frac{199}{500}(1-y^2/2)-\frac1{10000},
\]
using the Gaussian density lower bound when \(1-y^2/2>0\) and nonnegativity otherwise.

Fix an integer target \(x\). Write \(M=A_0+\mu_\diamond+\mu_K/2\) and \(c_v=\lfloor M\rfloor\). Conditional on the diamond value, the two preimages under \(X=A_0-c_v+u_\diamond+\lceil K/2\rceil\) are \(k_j=2(x+c_v-A_0-u_\diamond)-j\), for \(j\in\{0,1\}\). Thus
\[
 k_j-\mu_K = 2x+2(c_v-M)-j-2(u_\diamond-\mu_\diamond).
\]
The diamond is independent of \(K\). In the square of this displacement the cross term with the diamond therefore has mean zero. For each \(j\), the mean square over the diamond is at most \((2|x|+3)^2+(W^2-1)/3\), since \(|2(c_v-M)-j|<3\) and the diamond has variance \((W^2-1)/12\). The pointwise lower bound supplied by lattice inversion holds for every preimage, including those where its polynomial right side is negative. Averaging it with this mean-square bound gives the required unconditional lower bound.

### Midpoint traversal for the anchor

Put $A_*=131/100$, $a=\sqrt{A_*\sigma_+}$, and $b=\lceil a\rceil+1$. Use the same signed strides and baby indices $0,\ldots,b+1$ as for the increments. Retain the giant cells meeting $[-\lceil H/2\rceil,\lceil H/2\rceil]$, which contains the anchor by the deterministic bound \(|X|<H/2\) proved above. The exact entry and match ranges are verified in the native ledger below. Write $r_s=43/40$, $U_s=1/r_s=40/43$, and $h(u)=\min(r_su,1)$ for $u\ge0$. Schedule baby $i$ at time $\min(i/b,1)/r_s$ and giant $j$ at time $j/b$, preferring babies on ties. Both extra baby indices are placed at $U_s$. Keep the giant table until the baby list ends, with both comparison types active before that point.

Count only primary insertions here. Fix the full scheduled prefix and outward tail with no stopping. Let $C_0(X)$ be the position by which both entries of the nearest ordinary cell match for target $X$ have been inserted. The actual primary traversal is a prefix of this list, and finishes by $C_0(X)$, because it verifies that match on arrival. A verified earlier match makes its prefix shorter. Comparisons and adaptive work are charged independently below.

For the selected ordinary center let \(I\) be the absolute residual, \(J\) the ordinal, \(x=\min(I/b,1)\), \(u=J/b\), \(v=\max(u,x/r_s)\), and \(H(x,u)=h(v)+v\). Both entries arrive by \(v\), giving \(C_0\le bH+18\) including floors and the extra babies. \(H\) is increasing and 2-Lipschitz in \(x\), with nonconstant slope \(1+1/r_s\). Condition on selector and ordinary draws: the independent diamond gives a uniform interval of \(W\) integers. In a full center cell the signed residual is uniform on \(-m,\ldots,m-1\) with \(m=b\) or \(b+1\). Its absolute value is dominated by \(mU+1\) for uniform \(U\in[0,1]\), since the discrete CDF at \(y\in[0,m)\) is \((2\lfloor y\rfloor+1)/(2m)\ge\max(0,(y-1)/m)\). Then \(x\) is dominated by \(\min(1,U+2/b)\); the full-cell conditional mean of this same \(C_0\) is at most \(bf(u)+22\), \(f(u)=\int_0^1 H(x,u)\,dx\).

At most four cells are incomplete, at zero or the uniform interval ends, with probability at most $4(2b+2)/W$. If the planned hit is at or before baby table fill, $C_0$ is at most $3b$ including endpoint indices (as $U_s<1$ and $b>2^{48}$). After fill the bound with $f(u)=1+u$ holds pointwise. The excess at the incomplete cells is therefore at most $24b(b+1)/W<3000$ since $a^2/W<15$, $b\le a+2$ and $W>2^{96}$.

For a complete cell define \(f(u)=\int_0^1 H(x,u)\,dx\). For \(u\le U_s\), split at \(x=r_su\). Below this split \(H=(1+r_s)u\); above it \(H=(1+1/r_s)x\). Hence
\[
 f(u)=(1+r_s)r_su^2+(1+1/r_s)(1-r_s^2u^2)/2
=(1+1/r_s)/2+r_s(1+r_s)u^2/2.
\]
For \(u\ge U_s\), \(v=u\) for all \(x\) and \(f(u)=1+u\). Both pieces give \(1+1/r_s\) at the join. It is increasing and $(1+r_s)$-Lipschitz. The nearest-center bound $J\le |X|/b+2$ gives $bf(J/b)\le bf(|X|/a^2)+2(1+r_s)$ since $b\ge a$. The bound $f(u)\le2+u$ and $\mathbb E|X|\le\sigma_+$ give $\mathbb E f(|X|/a^2)<3$. Replacing the exterior $b$ by $a$ costs at most six, and replacing $X$ by the centered sum $S$ costs less than one by $|X-S|<2^{18}$ for the centered, smoothed sum \(S=\sigma_0Y\); multiplying its normalized difference by \(a(1+r_s)/a^2\) is smaller than one and the Lipschitz bound. The total absolute change from replacing \(X\) by the smoothed \(S\) is at most \(3/2+(N+64521+4)/4+1/2<2^{18}\), since the ordinary boxes carry coefficients of magnitude \(1/2\) and the diamond carries coefficient one. All the additive allowances so far are below 4096.

For every \(v\ge0\), the identity \((|x|-v)_+=(|x-v|+|x+v|)/2-v\) and the absolute-moment cosine integral bound the difference of its expectations under \(Y\) and a standard normal \(G\) by \(2/(6200\pi)<1/9000\). Indeed shifting by \(v\) multiplies the symmetric characteristic functions by a cosine of magnitude at most one in that identity. Since \(\sigma_0\le\sigma_+\), \(f(|S|/a^2)\le f(|Y|/A_*)\). Integrating the explicitly piecewise derivative of \(f\) gives
\[
 f(u)-f(0)=\int (u-v)_+\left[r_s(1+r_s){\bf 1}_{[0,U_s]}(v)\,dv-r_s\,\delta_{U_s}(dv)\right].
\]
The total variation is \(1+2r_s\); taking \(u=|Y|/A_*\) or \(|G|/A_*\) shows that the Gaussian replacement adds at most \((1+2r_s)/(9000 A_*)\).

Write \(\alpha=(1+1/r_s)/2\), \(\beta=r_s(1+r_s)/2\), and \(R=A_*U_s=262/215\). With \(F=\Pr(|G|\le R)\) and \(\varphi\) the normal density, its centered derivative \(\varphi'(x)=-x\varphi(x)\) gives the respective truncated moments \(F-2R\varphi(R)\) and \(2\varphi(R)\) by integration by parts. Applying the two pieces yields
\[
\begin{aligned}
\mathbb E f(|G|/A_*)&=\alpha F+\frac{\beta}{A_*^2}(F-2R\varphi(R))+(1-F)+\frac{2}{A_*}\varphi(R)\\
 &=1+\left(\frac{83}{86}-1+\frac{3569}{3200}\frac{10000}{17161}\right)F
+\frac{1-r_s}{A_*}\varphi(R)\\
 &=1+\frac{3630743}{5903384}F-\frac{15}{262}\varphi(R).
\end{aligned}
\]
Set \(y=R^2/2\). Taylor's formula with the signed exponential remainder gives
\[
 F \le \frac{2R}{\sqrt{2\pi}}\sum_{j=0}^{10}\frac{(-y)^j}{(2j+1)j!},
 \qquad
 \varphi(R)\ge \frac{1}{\sqrt{2\pi}}\sum_{j=0}^{11}\frac{(-y)^j}{j!}.
\]
For the first inequality integrate the even-degree upper polynomial in \(x^2/2\) from zero to \(R\); the second uses the odd-degree lower polynomial. Squaring using \(6283/2000<\pi<22/7\) shows
\(250659/100000<\sqrt{2\pi}<250714/100000\).
Substituting \(R=262/215\) in the rational expressions gives the bounds
\[
 F<777025/10^6,\qquad \varphi(R)>189820/10^6.
\]
For explicit finite arithmetic the first ratio uses \(t_{10}=1\), \(t_j=1-y(2j+1)t_{j+1}/((j+1)(2j+3))\) for \(j=9,\dots,0\), with \(2R t_0/(250659/100000)<777025/10^6\). The second uses \(u_{11}=1\), \(u_j=1-y u_{j+1}/(j+1)\) for \(j=10,\dots,0\), with \(u_0/(250714/100000)>189820/10^6\). Amendment TraversalCert checks these rational comparisons directly. Using \(1144552/10^6<\sqrt{A_*}<1144553/10^6\), verified by squaring, the coefficient multiplying \(\sqrt{\sigma_+}\) before the extra giant matches is at most
\[
 U'=\frac{1144553}{10^6}
 \left(1+\frac{3630743}{5903384}\frac{777025}{10^6}
       -\frac{15}{262}\frac{189820}{10^6}
       +\frac{1+2r_s}{9000 A_*}\right)
 <\frac{16794}{10000}.
\]
This last rational comparison is by cross multiplication.

Take $X=db-j$ or $X=-d(b+1)-j$ for odd $d>0$ and $j>0$, with positive and negative giant indices $(d+j,j)$ and $(j,d+j)$, respectively. Put $v=(d+j)/b$, $w=j/b$, $A'=83/43$, $C'=83/20$ and $F_*=(A'-C'v-A'w)_+$. For $v<20/43+2/b$, $w<1/3$, the saving from $C_0$ is at least $(bF_*-9)_+$. If $bF_*>9$, then $2v<U_s-4/b$. Both giant ordinals are at most $2(d+j)+1$ and precede table fill. Their centers are retained since the first $b+1$ ordinals have magnitude below $3b^2<H/2$. Their midpoint is $X$. Through the later giant the two floor counts give at most $bC'v+6$ insertions, so traversal stops by then. The ordinary hit waits for a baby of index at least $b-j$. Adjacent same-sign centers around $db$ or $-d(b+1)$ are spaced by $2b$ or $2(b+1)$, and opposite-sign centers are no closer. Baby $b-j$ arrives at $(1-w)/r_s<U_s$, through at least $bA'(1-w)-3$ insertions with babies first at ties. Thus both counts use the order defining $C_0$. The targets are distinct, since $0<j<b/3$ and consecutive odd $d$ shift the midpoints by at least $2b$ within each sign.

For those target integers \(|X|\le db+b\), and write \(t=d/b\). Here \(s_0>1.987\sigma_+\) since \(1000000S\,2^{196}>1987^2R_{\mathrm{var}}(2^{98}+1)^2\) and \(2/\sigma_0<2^{-98}\). Expanding \(b^2\le(\sqrt{(131/100)\sigma_+}+2)^2\) gives \(b^2<(1311/1000)\sigma_+\), using \(\sigma_+>2^{99}\). Hence \(2b^2/s_0<2622/1987<33/25\). Also \((2b+3)/s_0<2^{-40}\) by the same upper bound on \(b\) and lower bounds on \(s_0,\sigma_+\). Squaring the displayed exact variance gives \(W/s_0<19/100\). Since \(t\le20/43+2/b<1/2\), the preceding mean-square estimate for either adjacent preimage, divided by \(s_0^2\), is at most
\[
 ((33/25)t+2^{-40})^2+361/30000 < (33t/25)^2+13/1000 .
\]
Indeed the additional square cross term is smaller than \(2^{-38}<13/1000-361/30000\). The two preimages are disjoint, so each target has mass at least \(2\ell(t)/s_0\ge\ell(t)/\sigma_+\), where
\[
 \ell(t)=\frac{199}{500}\left(1-\frac12\big((33t/25)^2+13/1000\big)\right)-\frac1{10000}.
\]
The polynomial is positive and below \(2/5\) on this range and its derivative has magnitude below \((2/5)(33/25)^2/2<1/2\).

Use the area-two rectangles $[d-1,d+1)\times[j-1,j)$ indexed by positive odd $d$ and positive $j$. They partition the nonnegative quadrant. At $(x,y)$ in one of them write $v=(x+y)/b$, $w=y/b$. The discrete saving lower bound is at least $(bF_*(v,w)-20)_+$, since $2C'+A'+9<20$. The density factor is at least $\ell(v-w)-1/(2b)$. A rectangle meeting the positive support has $j<(20/63)b+1<b/3$ and $d+j<(20/43)b+2$, so the distinctness and bounded-center statements apply to its indexed samples. Multiplying the lower bounds gives at least $bF_*(v,w)\ell(v-w)-10$, from $F_*<2$ and $20\ell+F_*/2<10$, also when the lower bound is zero. The two signs cancel the area-two factor. With $dx\,dy=b^2dv\,dw$ and support area below $1/2$, the expected saving is at least $b^3(I_\ell-5/b)/\sigma_+$, where
\[
 I_\ell=\int_0^{20/43}\int_0^{\min(v,(A'-C'v)/A')}(A'-C'v-A'w)\ell(v-w)\,dw\,dv .
\]
Substitute $u=v-w$ on the saving triangle, with Jacobian one. The positive range in $w$ is $[0,(A'-C'u)/(A'+C')]$ and $0\le u\le L=A'/C'=20/43$. Integrating the saving first in $w$ gives
\[
 I_\ell=\int_0^L\frac{(A'-C'u)^2\ell(u)}{2(A'+C')}\,du
=\frac{A'^2}{A'+C'}\sum_{i=0}^2\frac{c_i L^{i+1}}{(i+1)(i+2)(i+3)}
=\frac{19838777113}{1076922315000},
\]
Here \((c_0,c_1,c_2)=(395313/1000000,0,-216711/625000)\) are the coefficients of \(\ell\). Expanding \((1-u/L)^2\) gives \(L^{i+1}(1/(i+1)-2/(i+2)+1/(i+3))\); multiplying the three indicated fractions gives the displayed \(I_\ell\). Since \(b\ge a>2^{48}\), the saved coefficient of \(\sqrt{\sigma_+}\) is at least
\[
 \frac{131}{100}\frac{1144552}{10^6}
     \left(\frac{19838777113}{1076922315000}-\frac5{2^{48}}\right)
 >\frac{2762}{10^5}.
\]
The inequality uses only multiplication by positive integers. Therefore the anchor's combined schedule needs at most \((165178/10^5)\sqrt{\sigma_+}+4096\) expected ordinary candidate positions, since \(16794000/10^7-2762/10^5=165178/10^5\).

### Exact generic realization of the signed traversal

In the protected random-label model, maintain the two oracle labels of $Y$ and $-Y$ for every candidate, with the orientation recorded at insertion. A step of $Z$ updates these labels by adding $Z$ and $-Z$, respectively. Use an ordered pair of encodings as the key by sorting the two label strings. Because the encoding is injective, key equality is exactly equality of the two sign classes, including at the identity. Baby and giant entries carry their recorded indices and orientations. On a match, use the relative orientations to test the same integer equation as in the concrete execution. For giant-to-giant matches check the center indices are distinct, and use the sign and the stored centers to recover the midpoint where the equation has opposite sign. In both cases verify the signed integer by scalar multiplication through the group oracle and an exact comparison with the target label. Precompute the signed stride and initial values by public binary scalar multiplications, including group inversion as multiplication by $q-1$ if needed. This uses no operation on the representation of an abstract group element except comparison and dictionary storage of complete labels.

The auxiliary width-doubling traversal likewise stores exact labels and uses only group calls to update the babies and giants and verify the answer. The same work interleaving gives the stated pointwise square-root bound up to an absolute factor and fixed group preparation. This realizes the protected generic group search and gives its expected group-call bound over encryption coins alone. Its recovered integers are the same as in the concrete arithmetic implementation below. The six-field-product rate is the numeric physical budget of that concrete implementation. The native replay bound is conditional on encryption output, and averages over independent implementation randomness before taking the expectation over encryption coins. The exact output and its RMS do not depend on that randomness. The adversary and its simulator retain exactly the protected generic interface.

### Native signed names and their exact verification

For the group-oracle analysis the protected signed name is an exact sign class. Its native BN254 realization below uses the same six-field-product recurrence for each ordinary candidate. Let \(p\) be the native base-field prime and \(q\) the protected group order. With the BN254 integer \(v=4965661367192848881\) they are
\[
 p=36v^4+36v^3+24v^2+6v+1,\qquad
 q=36v^4+36v^3+18v^2+6v+1 .
\]
In particular \(p>2^{253}\) and \(q\mid p^6+1\). In fact \(p\equiv6v^2\bmod q\), and
\[
 1296v^8-36v^4+1
 = (36v^4+36v^3+18v^2+6v+1)(36v^4-36v^3+18v^2-6v+1).
\]
It follows that \(q\mid p^4-p^2+1\), whose product by \(p^2+1\) is \(p^6+1\). Thus on the target subgroup \(Y^{p^6}=Y^{-1}\). The map \(Y\mapsto Y^{p^6}\) is a fixed base-field linear map on the native degree-twelve representation. The sign class of \(Y\) is determined by \((Y+Y^{-1})/2\): \(Y,Y^{-1}\) are exactly the roots of the corresponding monic quadratic, with multiplicities if they coincide.

Choose a uniform linear form \(L\) on the twelve native coordinates independently of the ciphertext and witness. For an arithmetic progression of multiplicative group elements \(Y_i=Y_0 Z^i\), let \(u_i=L((Y_i+Y_i^{-1})/2)\). Each progression uses a separate state consisting of twelve consecutive \(u_i\) and its stride. The polynomial \(\prod_{j=0}^{11}(T-Z^{p^j})\) has base-field coefficients by invariance under Frobenius. Its multiset of roots is closed under reciprocal, has product one, and includes \(Z,Z^{-1}\), so its coefficients \(c_j\) satisfy \(c_0=c_{12}=1\), \(c_j=c_{12-j}\). Applying the recurrence to the two exponentials and then the linear projection yields
\[
 u_{i+12}=-u_i-c_6u_{i+6}-\sum_{j=1}^{5}c_j(u_{i+j}+u_{i+12-j}).
\]
The update uses six products and the indicated additions. Store the full canonical representative of \(u_i\) as a table key and keep every index in a colliding bucket. The full-width table keys retain the six-product update. Stored index comparisons and full-key dictionary operations have no field products. Charge six even for each of the initial output positions, and additionally charge their exact native setup below.

At each insertion check the eligible pairs with the opposite list or with a distinct-center giant in the same list. For every equal projection key replay the two underlying native elements from their stored starts, strides and indices by scalar exponentiation. Compare the full native coordinate tuples both directly and after the one fixed \(p^6\) map, using the group law. Output only after a valid equality with the required signed relation and an exact check against the original target. For a giant pair, if two centers are distinct but their residues coincide with the same sign, their center difference would be a nonzero multiple of \(q\), excluded by the sizes below. Thus their equal sign class gives the opposite-residue equality and determines the midpoint. For a baby and giant the equality gives the center plus or minus the baby index; the same verification selects its sign. An exact equality at valid distinct indices in the bounded ordinary search therefore terminates with the true integer. The tables keep the information necessary for that termination regardless of the projection. Stopping the schedule at the first valid match can only shorten the planned prefix through its guaranteed ordinary match.

The index bounds for all streams are below \(2^{70}\). For the anchor the unconditional bound \(|X|<H/2\) gives at most \(b+3\) babies and at most \(U_s b+5+|X|/b\) giants through its ordinary match. Here \(H<2^{116}\), \(2^{48}<b<2^{54}\). For the increments the terminal sweep uses at most \((1+21/25)b+13\) entries with the same absolute bounds on \(b\). For the anchor, only a center whose cell intersects the closed integer interval of radius \(R_{\rm cap}=\lceil H/2\rceil\) is retained. Every point of its cell lies within \(b+1\) of that center. Thus every retained center \(c\) satisfies \(|c|\le R_{\rm cap}+b+1\), for both signed streams and independently of their interleaving. Adding or subtracting any baby index gives absolute value at most \(R_{\rm cap}+2b+2<H\). Indeed \(R_{\rm cap}\le H/2+1/2\), \(2b+3\le b^2<400g\) since \(b>2^{48}\), and \(H>Ng\) with \(N>800\). For an increment write \(U=21/25\). Each giant has ordinal at most \(\lceil Ub\rceil+8\), so its center magnitude is at most \((Ub+10)(b+1)<2b^2\) by the two signed strides. A baby displacement is at most \(b+1\), giving magnitude below \(3b^2<1200g<H\). Its target satisfies \(|X|\le W/2<H/2\) from the displayed width and representative bounds. For a baby and giant match the equality modulo \(q\) implies \(X=c\pm i\) over the integers because \(|X-(c\pm i)|<2H<q\). Any same-sign equality of two giant entries would require \(c-c'=0\bmod q\), hence \(c=c'\) since \(|c-c'|<2H\); the algorithm only tests distinct centers. An opposite-sign equality gives \(2X=c+c'\bmod q\). Here \(|2X-c-c'|<3H<q\), using the displayed binary upper bound on \(H\) and \(q>2^{253}\). Hence this is integer equality, in particular the midpoint is integral and is the unique bounded target. The existence of the ordinary match was proved with the nearest cell and does not require an earlier giant-to-giant match.

For fixed ciphertext and witness the planned signed classes through the ordinary matches do not depend on \(L\). Each eligible unequal-class pair in those prefixes has distinct symmetrized elements, so its projection difference is uniform over \(\mathbb F_p\). Its equality probability is exactly \(1/p\), because a uniform linear form evaluated on a nonzero vector is uniform. Every actual false replay comes from one of these planned pairs. The expectation of their number over all three logs is at most \(3\cdot2^{140}/p\) by summing over pairs. A replay uses at most two 254-bit binary powers, two multiplications by the starts and one \(p^6\) matrix, so costs less than \(2^{22}\) base-field products using the 1872-product native bound below. Thus all false replays together cost less than one base-field product in expectation. The bound is unconditional because it holds for every fixed ciphertext and witness. It also bounds the number of false replay group multiplications in expectation by one.

Include a fixed allowance of \(10000\) ordinary native products per log for setup and the one terminal exact comparison. There are three progression states (one baby and two signed giant strides), each with at most 12 initial exact native values. Computing three strides needs at most \(3\cdot508\) ordinary products and the initial values at most 36. To form one stride polynomial, apply at most eleven Frobenius maps of at most 144 base products and multiply twelve linear factors successively, at most \(1+\cdots+12=78\) native products even charging multiplication by one. Symmetrization and the linear form of each initial value take a fixed \(p^6\) map and at most twelve base products, plus one multiplication by one half per native coordinate. The terminal comparison needs two powers and at most one further 254-bit power to verify the signed result, with at most ten extra native operations. Counting each linear map conservatively as one 1872-product allowance, and charging twelve further such allowances per initial value for its remaining scalar work, the total is less than \(10000\). The earlier ledger includes this allowance at the full native extension cost. Abstract group oracle names retain the protected authorization, and neither the table keys nor the replay modify the encryption experiment.

For the pointwise search bound, run a second ordinary traversal alongside the signed table. At widths \(b=1,2,4,\ldots\) construct the baby table of length \(b\) and scan the giants with stride \(b\) in the interval \(-b\le j\le b\), using exact full group equality. The intervals \(jb+[0,b-1]\) cover all \(|X|\le b^2\). Compute both signed strides by repeated addition of \(P\) or \(-P\), and precompute the latter by ordinary exponentiation. Only accept a match whose integer lies in \([-H,H]\), which by \(2H+1<q\) guarantees correctness. Each stage uses \(O(b)\) ordinary group multiplications and table actions. The first covering stage occurs at \(b\le2\sqrt{|X|+1}\), and the sum of earlier widths is smaller than that \(b\). This traversal thus has pointwise cost \(O(\sqrt{|X|+1})\) plus a fixed initialization.

Maintain the second traversal every ten million primary primitive actions. Count one primitive action for each primary candidate insertion and one for each replay group multiplication, splitting every exponentiation into its constituent multiplications. Give the second traversal two individual actions initially and two after each block, stopping both when either finds the exact result. Its own register operations and lookups use no field products, and every group multiplication is counted as one action at the full 1872-product upper bound. Since the auxiliary full-key traversal finishes after \(O(\sqrt{|X|+1})\) primitive actions, the schedule bounds the number of group operations of the union by the same order even when the primary projection creates arbitrarily many collisions. Setup and the one verified terminal match have the independent fixed allowance above.

Let \(T\) be the planned ordinary candidate count before verification and \(F\) the number of full group multiplications in false replays, ignoring any earlier stop by the auxiliary traversal. By the native bound \(\mathbb E F<1\) and the expected total of all false replay field products is less than one. The auxiliary schedule uses at most \(2+2(T+F)/10^7\) group multiplications. Hence the expected field cost per log, apart from the fixed setup and terminal allowance, is at most
\[
 6(1+624/10^7)\mathbb E T+3745+3744/10^7 .
\]
At the anchor, \(\mathbb E T\le(165178/10^5)\sqrt{\sigma_+}+4096\), so this is below \(6(165189/10^5)\sqrt{\sigma_+}\). For an increment, \(\mathbb E T\le(12987/10000)\sqrt{W/2}+256\), giving a bound below \(6(129879/100000)\sqrt{W/2}\). If \(a_j\) is the charged coefficient and \(t_j\) its ordinary coefficient, the two differences \(a_j-(1+624/10^7)t_j\) are \(216529/31250000000\) and \(56007/6250000000\). Multiplying either difference by \(6\cdot2^{48}\) exceeds \(10^7\), which exceeds \(6(1+624/10^7)\cdot4096+3745+3744/10^7\). This covers the additive terms at every allowed width. Adding the three bounds gives \(6(37/20)\sqrt{\mathrm{search\_spread}}\). This bound charges six products for each ordinary candidate and includes the entire expected extra false-replay and auxiliary cost without changing the elementary candidate tariff.

For field work outside the ordinary candidate positions, the source sums, MSMs, pairings, and scalar polynomial computation are in n1 and the operation amendments. Each of four full corners needs at most \(J+J_0+J_1+1\) target accumulations and one subtraction to combine its pairings. Each of three search inputs needs at most two scalar exponentiations of at most 508 multiplications and two target subtractions. The final recovery uses at most two more target operations after its pairing. Charge up to 508 additional ordinary multiplications per inverse for at most twelve inversions, plus \(30000\) ordinary multiplications for the fixed signed-search setup and sign checks. P1 gives \(J\le\lceil(U-1)/\nu\rceil+\lceil(U_e-2)/\nu\rceil=9890\) for every allowed span. Since \(J_0+J_1=64\), the ordinary target count is bounded by
\[
 4(J+J_0+J_1)+3064+12\cdot508+30000\le81000.
\]
The corresponding base-field cost is at most \(151632000\) using 1872 products per ordinary target multiplication. The four scalar polynomial preparations take at most \(5969273280\) products. Allow another \(1000000\) operations for the deterministic completion, including every auxiliary product as in C5.

Allow another \(1000000\) base products for the final unbatched G2 power, even though its 508 steps fit the group addition count. For addition of distinct noninverse points use the slope \((y'-y)/(x'-x)\) and for doubling the slope \(3x^2/(2y)\), then compute \(x''=s^2-x-x'\) and \(y''=s(x-x'')-y\). Identity and opposite-point cases require no inversion. Six quadratic-extension products or squares take at most 24 base products. A quadratic-extension inverse uses a conjugate, norm and two products with the inverse norm, at most eight further products plus a 362-product base-field inverse. All 508 steps thus take at most \(508(24+8+362)<1000000\). The four polynomial preparations, \(1000000\) completion products, \(151632000\) fixed native products, \(7000000\) basis products and the final \(1000000\) together cost at most \(6129905280<6142000000\le632000000+m\). This leaves the six-product variable search count separate in its protected term.

### Target group arithmetic in the scalar ledger

Use the native degree-twelve field of the unchanged target group and fix a public basis \(e_0,\ldots,e_{11}\) over its native base field. The constants \(c_{a b j}\) are the actual coordinates specified by \(e_a e_b=\sum_{j=0}^{11} c_{a b j}e_j\). They are stored once for the fixed field. Given variable coordinates \((u_a)\) and \((v_b)\), form all 144 products \(p_{a b}=u_a v_b\); for each output coordinate accumulate \(\sum_{a,b}c_{a b j}p_{a b}\). There are at most \(144+12\cdot144=1872\) scalar products, with additions and signs as indicated, and the result is the exact product in the native field. The target group uses this multiplication in the native field. A change from any fixed output basis of the native pairing to this basis is a fixed 12-by-12 linear map and takes at most 144 scalar products. A group inverse is exponentiation to \(q-1\) using at most 508 of the just-described products since \(q<2^{254}\). These are the actual auxiliary and finalized arithmetic operations. The protected tariff is six products for each ordinary signed candidate. The direct recurrence above uses exactly that allowance.

The conversion allowance outside the full search line includes one map per executed pairing, plus up to twenty maps for the protected target slot, fixed bases and final output. The number of pairings is at most \(4(J+J_0+J_1)+8\) by its amendment. With \(J\le9890\) and \(J_0+J_1=64\), this is at most \(39844\) maps and costs less than \(6\cdot10^6\) base products. In the three searches, the candidate and auxiliary tables share this basis from their fixed initial group inputs. There are no per-candidate basis conversions. This extra bound plus the displayed scalar preparation, completion work and ordinary target counts still fits \(632000000+m\) on every run outside the full search.

### Complete bounded-search efficiency

For a ciphertext produced by the stated encryption and a valid witness, the bounded search returns its three centered logs and their total magnitude \(U=|X_0|+|X_1|+|X_2|\), computed by integer absolute values and addition. The signed target-corner mask is reconstructed only in the subsequent key combination. For the complete bounded search, the proved per-log auxiliary schedule and Cauchy--Schwarz give a pointwise cost in group operations bounded by
\[
 O\left(\sum_{i=0}^2\sqrt{|X_i|+1}+\log q\right)
 \subseteq O(\sqrt{U+1})
\]
in the fixed protected field, since the sum is at most \(\sqrt{3(U+3)}\) and \(q<2^{254}\). The preceding triangle-inequality bound applies to the RMS of the returned \(U\). The expected table work, all constant setup, and the actual field, source and pairing charges obey the preceding ledgers, with the protected six-product price and the protected \(37/20\) factor. These pointwise, RMS and average statements replace the search portion of Proposition 5.7(d) for the current three-log decoder.

## Amendment Ncmp

Retain \(\theta=3/(4g)\) for the universal Euclidean heavy-stack result. For the actual monitor set \(\theta_c=34565763/(100000000000g^2)\) and \(\delta_s=2^{-101}\). Use
\[
 N_{\rm cmp}(u)=\frac{(uL/2+u(u+2)/8)(\theta_c+\varepsilon_f)+\delta_s}{\theta+\varepsilon_f} .
\]
Its denominator is positive. Multiplying by \(\theta+\varepsilon_f\) gives the slot count at the lower cutoff with its polynomial allowance, plus the constant bad-code allowance. The total probability of a bad code in either message experiment is below \(\delta_s\) by C5. Charge every run with a bad code here, regardless of its first mark. For the other runs fix the seed and all its responses. The private encryption coins and shifts retain the independent laws in C7. The good-code density result governs these runs, and the subsequent generic comparison count uses that result. No algorithm needs to recognize the good event.

### Coupled transcript and comparison count

Run initially with an independent uniform masked message \(h\), taking all random-oracle outputs other than the key exception independently. To recover the law for a fixed message \(m_b\), set the target's oracle response to \(h\oplus m_b\). Until that particular query, its answer excluded, the two transcripts are identical on common coins. Thus the event of a target query and the first preceding marked events may be measured on the uniform-mask run, which need not know whether a particular key-oracle query hits when producing its answers.

For this analysis maintain a formal table for each group. A formal entry denotes the exponent polynomial, with the factors and search coordinates of C7 and with independent symbols for new valid guessed labels. Reuse names for formally equal polynomials. For a new formal value, choose a uniformly unused, untested name of that group. For a previously unseen string used as an operand, if \(k'\) names have assigned valid entries and \(t'\) names are already known invalid, its probability of validity is
\[
 \frac{q-k'}{2^{\ell_{\mathsf{lab}}}-k'-t'} .
\]
If it is valid, introduce a new independent uniform field variable as a trial value. This follows from the uniform injection: on the remaining strings the image is a uniform subset of the requisite size, and the injection on those images is a uniform bijection to unused values. Labels previously tested invalid remain invalid. Keep the protected name authorization on target-group strings. Its initially eligible labels are the one received target ciphertext label and the target generator, and thereafter the outputs of answered addition, scalar multiplication, or pairing calls. Reject a name query on any other input label, even if already tested valid. On an authorized name query on \(x\), return the unordered pair of its already assigned label and the label of its inverse. Compute the latter by negating the formal expression and reuse a name for an existing formal inverse, or assign an unused name by the same injection rule. The inverse-only output does not become eligible until an ordinary arithmetic call returns it. In particular a name call creates at most one new entry and its inverse computation requires no extra guess variable. The formal simulation ignores the trial values when choosing answers, and uses the group formulas on symbolic operands. If the trial value collides with any already assigned value, mark a redraw and couple the actual oracle using an unused value as required. This couples correctly because the uniform trial conditional on avoiding those values is uniform on the remaining values. If there is no redraw and no distinct formal entries evaluate to the same field value, the real and symbolic oracles use identical names, validity outcomes and operation results. The assertion follows by induction at each assignment or validity test using the same injection law. The symbolic transcript, with its random-oracle answers, names, validity choices and adversary coins fixed, fixes the comparisons without constraining the private exponent coins, effective-mask draws, or guessed-value variables. This permits a union bound on that unstopped transcript, without conditioning on the absence of earlier polynomial coincidences. Actual and symbolic transcripts agree at least until the first marked event on their coupling.

At initialization, distinct same-group formal expressions remain nonidentical at every fixed effective-mask value. This is the source assertion in C7 and, for the initial target group, the two search-independent expressions. The probability of their first actual collision is at most \(\sum_{s}\binom{L_s}{2}\varepsilon_f\). A comparison of the key with an initial target entry is a nonzero search-independent polynomial difference: the generator is constant and the ciphertext's target item has the independently variable coefficient \(\alpha\). The extra \(L\varepsilon_f\) term also covers these. Identically equal received labels are assigned the same name and are not charged. The protected \(L_1,L_2,L_T\) are upper bounds on the counts of received labels here, since \(L_1\ge n_1+1,\ L_2\ge 2n_2+1\) and \(L_T=2\).

After initialization a guess-free comparison that depends on effective-mask values can only arise in the target group. At the \(j\)-th call its new result can be compared against at most \(L+j-1\) earlier received or result entries and the target. It can also be compared against a pure guessed variable. At most one pure guess can give a guess-free difference, since if two could, subtracting the differences gives the difference of two distinct independent guess variables. Thus there are at most \(L+j+1\) such charged comparisons for call \(j\). The sum is \(QL+Q(Q+3)/2\le(u/2)L+u(u+2)/8\) since \(u/2=Q+1\), with difference \(L+1\). For each guess-free formally different expression, if it is a fixed-effective-mask identity with guessing probability at most \(\theta_c\), that case occurs with probability at most \(34565763/(100000000000g^2)\) on the effective-mask law. A fixed-effective-mask identity with greater fiber mass is good. Its mark kernel and classification use the ordinary space \(V\), and its search fiber determines the mass. The extractor handles these good marks. Off any fixed-effective-mask identity, the actual coincidence probability is at most \(\varepsilon_f\) by C7. Thus the stated product bounds the charged portion, including a search-independent formal difference with no identity. Averaging over good public code values, then charging all bad-code runs adds at most \(2^{-101}\) in the comparison numerator.

For an expression genuinely depending on guess variables, its nonlinear dependence in the target group has degree at most one in each guess from either source. A product of two distinct source-sector guesses, or a target guess, has constant coefficient. A single-source guess has as its coefficient an aggregate expression in the other source. If a surviving aggregate is formally nonzero, the fixed-effective-mask source assertion proves that it is nonzero as a private-coin polynomial for every fixed effective mask. Consequently any genuinely guess-dependent difference is a nonzero polynomial at fixed effective masks in the private coins and actual independent uniform guess values. Its coincidence probability is at most \(\varepsilon_f\) by the degree bound. The same argument for one source group uses its linear dependence on guesses with constant coefficients. This accounts also for a redraw by comparing its fresh uniform guess variable to an older entry. There are at most \(L+3Q\) entries or tested strings from the generic operations, as a call can touch two operand names and a result. Hence counting all pairs and each comparison with the key is bounded by \(\binom{L+3u}{2}+L+3u\). Overcounting cross-group pairs only enlarges the bound. All cases involving actual equalities with a prior name or key are included. These arguments prove the full amended charged-mark estimate
\[
 \Pr[\text{bad code, or charged first mark on a good code}]
 \le N_{\rm cmp}(u)(\theta+\varepsilon_f)
      +\left(\binom{L+3u}{2}+L+3u\right)\varepsilon_f .
\]

A first mark from a raw unused-string key guess requires that the target label is still unassigned. When it has been assigned, a query using an unused string cannot hit it. For each such query condition on the unstopped symbolic prefix, including the validity tests and assignments to that point, and on the evaluated exponents for which no prior group collision occurred. A remaining target value has a uniform name among untouched strings by the uniform injection, since fixing the evaluated exponents fixes only which field values are assigned and distinguishes no unused string. Ignore earlier key-query misses in this conditioning, because the uniform-mask symbolic answers do not test them. A name marked invalid cannot be the target. Count every \(Q_H\le2^\lambda\) query with the lower bound \(N_{\rm free}=2^{\ell_{\mathsf{lab}}}-L-3\cdot2^{\lambda+1}-1>0\) on untouched strings, giving probability at most \(Q_H/N_{\rm free}\) for a guessed first mark. This bound uses a prefix before any prior marked event and does not require that later operations never collide. Uniform random-oracle coupling adds no error.



### Ledger and extractability consequences

On a good code a target query using an assigned label without a prior mark would require a formal expression for the key, which C7 excludes. Therefore every such event has an initial coincidence, a charged mark, a guessed-name mark, or a good mark. The bad-code event is already included in the amended comparison allowance. The first three probabilities on good-code runs are bounded above. Targets proves that the probability of a good first mark and extractor failure is at most \(2/q\), conditional on any marked run apart from independent extractor probes. The protected \((8u+8)\varepsilon_f\) term covers it since \(\varepsilon_f\ge1/q\). The \(Q_H/N_{\rm free}\) bound fits the protected label term, and the other original positive terms are not needed for a smaller sum. Thus \(f_b\le E(2Q+2)+s_b\), including any nonnegative value of the explicit reduction advantage. It holds in the full random-oracle and encryption experiment by averaging the conditional bound.

The protected \(E(u)\) with this amended \(N_{\rm cmp}\) is quadratic with nonnegative coefficients: the denominator and \(N_{\rm free}\) are positive, \(L\ge1\), and the expanded binomial polynomial has nonnegative coefficients. If both P5 tests hold, then \(E(2Q+2)-(Q+1)/2^\lambda\) is convex and nonpositive at \(Q=0\) and \(Q=2^\lambda-1\). It is thus nonpositive throughout their interval. The original numerical side condition used the original comparison count. With the amended \(N_{\rm cmp}\), the coefficient of the comparison-slot count in \(E\) is \(\theta_c+\varepsilon_f\). The difference between \(u=2\) and \(u=2^{\lambda+1}\) strictly bounds \(\theta_c<2^{1-2\lambda}\) by the second P5 endpoint, because the slot-count difference including its linear part exceeds \(2^{2\lambda-1}\). The chosen \(\theta_c\) also satisfies this directly. The comparison, name, and witness-sketch arguments use the same adversary class and random-oracle probability space. 

For the bit experiment couple the two real messages with the common uniform \(h\) and all common random-oracle replies except at the target. Transcripts coincide up to its first query, so its probability \(p_T\) is the same for both messages, as are their answers and extractor decisions on runs without such a query. If \(f_b=\Pr[\mathsf{Tgt}\wedge\mathsf{Fail}\mid b]\), the correct-bit-and-failure contribution without a query is at most \((1-p_T)/2\), and the contribution with a query is at most \((f_0+f_1)/2\). Since \(p_T\ge(f_0+f_1)/2\), their sum is at most \(1/2+(f_0+f_1)/4\). The extractability-error consequence and its running times are stated and proved in Targets. The generic degree and view assumptions of the replaced monitored-game calculations are exactly the ones proved in C7; the random-oracle and injection support, and the relation of those bounds to P5, are unchanged.


## Amendment CertProduct

Define \(\mathrm{CertProduct}=30030\prod_{17\le x\le626,\ \gcd(x,30030)=1}x\). The leading factor is \(2\cdot3\cdot5\cdot7\cdot11\cdot13\). For each integer in the indicated interval, keep it when its residues modulo all six of these divisors are nonzero. This produces the factors of the expression and includes every prime through 626 not in the leading factor.

## Amendment AuxPrimes

For each pair \((m,u)\) below require \((P_m u)\bmod m=1\), where \(P_m=\mathrm{CertProduct}\) for \(m>626\), and \(P_m=\lfloor\sqrt m\rfloor!\) otherwise. The pairs are
\[
 (1283,830),\quad(641,511),\quad(467,53),\quad(233,210),\quad(167,130),\quad(83,21),\quad(83,21),\quad(41,25).
\]
These are the deterministic-layer auxiliary primes and their half predecessors. The random tables use the protected prime \(q\) directly.

Every modulus lies between 1 and \(626^2=391876\). A composite modulus greater than 626 would have a prime divisor at most 626, which divides its \(P_m\). A composite smaller modulus has a prime divisor through \(\lfloor\sqrt m\rfloor\), which divides its factorial. The expression substitutes the factorial evaluated for each such modulus. In either case that divisor contradicts the inverse congruence. All half predecessors are odd and exceed \(s_i-1\) by the displayed completion parameters. The multiplicative group of a finite prime field is cyclic: for each prime power in the group exponent choose an element of that prime-power order, by taking a power of an element on which that power is attained. Their product has order equal to the exponent, since the orders are coprime. The polynomial with roots all group elements and degree equal to the exponent forces the exponent to be at least the group size. Thus a generator exists, which is all that the packed cap argument uses.

## Amendment PackedLimits

Require \(B_i^{k_{\max}}<2^{253}\) for the longest group of each layer. For each listed positive row length \(k\) and bit allowance \(b\) require
\[
 (p_i^2-1)(B_i^k-1)<4(B_i-1)2^b .
\]
The guard checks the maxima of the radix powers and of the positive ratios obtained by dividing each cap by its allowance. The right coefficient \(4(B_i-1)\) is substituted from the table. The absolute coefficient sum estimate and the geometric-series identity in Bsearch make the last inequality exactly the sufficient bit cap. Here \(B_i\ge2\), so the longest row bound also applies to every shorter row. The C5 zero-row inequality bounds the degree-zero moment. The group lengths count all \(s_i-1\) positive powers and their bit counts determine the completion counts in that table, by multiplying lengths and allowances by their respective multiplicities.

## Amendment DensityCert

For the density argument in Bsearch put \(u_i=10^{11}c_i\), an integer, and let \(r_i\) and \(d\) be the displayed width numerators and common denominator. For random layers let \(t_i=1000\kappa_i\) as in the table below. Require
\[
 \min_{i\text{ random}}\frac{u_i s_i t_i}{10^{14}C_i^{\rm rand}}>1,\qquad
 u_i s_i\cdot1732050807568>(100000 C_i)10^{18}\quad(i\text{ deterministic}),
\]
and require \(2\cdot10^6 s_i r_i^2>1382^2r_L^2\) at every input layer. For deterministic layers \(C_i=190985/100000\), with \(C_i=2001/1000\) if \(s_i=5\). The first comparison gives \(c_i\kappa_i s_i>C_i^{\rm rand}\). The rational \(1732050807568/10^{12}\) is less than \(\sqrt3\), as follows by squaring, so the second comparison gives \(c_i>C_i/(\sqrt3 s_i)\) for deterministic layers. Dividing the all-layer squared-width comparison and taking positive square roots gives \(1382/(1000 w_i\sqrt{2s_i})<1/W\). Finally require \(u_0r_i^2\ge u_i d^2\) for \(1\le i<L\), and \(u_0r_L^2>10^{11}d^2\). Substituting \(w_i=g r_i/d\) compares the rank-two bounds with the cutoff \(c_0/g^2\) on each layer, including the final block. The rule also checks \(2s_i u_i^2<1382^2\cdot10^{16}\), which after positive square roots gives the layer scalar comparisons. The minimum and maximum forms of the guard check these same inequalities all at once. These numerical implications apply to every admitted \(g\), and the analytic rank-two estimate is established independently in Bsearch.


### Pair exclusion on the random input tables

For the random tables the following integers give the input sizes \(m_i\), squared-length thresholds \(2s_i\), row counts \(d_i\), and probability certificates.
\[
 \begin{array}{c|r|r|r|r|r|r|r|r|r}
 i&m_i&s_i&d_i&t_i&h_i&T_i&A_i&B_i&E_i\\\hline
0&391693&2767&188&1997&109&32600&2&11&14827\\
1&47771&740&44&1996&126&8693&4&17&4018\\
2&11192&248&14&1998&89&2931&4&15&1391\\
3&3570&85&5&1999&63&1009&3&11&476\\
 \end{array}
\]
Put \(\kappa_i=t_i/1000\), \(x_i=A_i/B_i\), and \(L_3=1732050807568/10^{12}<\sqrt3\). Substituting the entries gives \(0<x_i\le1/3\), \(h_i^2\le4000000-t_i^2\), and the three inequalities
\[
 T_i+1>s_i(12-2h_i/1000),\quad
 T_i+1>s_i\left(\tfrac32(\kappa_i^2+5)-2\right),\quad
 T_i+1>10s_i\kappa_i/L_3 .
\]
It also gives, by rational multiplication,
\[
 E_i\ge(1443m_i/1000)(4x_i^3+2x_i^4+2x_i^8+200x_i^{11}).
\]
The arithmetic rule further checks
\[
 (B_i/A_i)^{T_i}<q^{2d_i}/2^{E_i+107}
\]
separately for each row. Splitting powers into products of block powers preserves these exact rational values.

Use the coordinate weight \(w(a,b)=3(a^2+b^2)-2ab\). It is nonnegative and at least \(2(a^2+b^2)\). At zero the only pair is \((0,0)\). For magnitudes at most one the four signed axes have weight three, the two equal-sign pairs with both nonzero have weight four, and the two opposite-sign pairs have weight eight. If a magnitude is at least two, the identity \(w(a,b)=(8/3)a^2+3(b-a/3)^2\), or the swapped identity, gives integer weight at least eleven. For weight \(j\ge11\) the number of pairs is at most \((2\sqrt{j/2}+1)^2\le8j\), by bounding the square-root term by \(4j\) and the constant by \(j\). Hence for \(0<x\le1/3\),
\[
 \sum_{a,b\in\mathbb Z}x^{w(a,b)}\le
 1+4x^3+2x^4+2x^8+8x^{11}(11-10x)/(1-x)^2
 \le1+4x^3+2x^4+2x^8+200x^{11}.
\]
The last inequality uses \(8\cdot11/(1-1/3)^2=198\). Each pair of input vectors of total weight at most \(T_i\) contributes at least \(x_i^{T_i}\) to the product of the coordinate sums. Therefore their count is at most \((B_i/A_i)^{T_i}2^{E_i}\) by \(1+y\le e^y\) and \(1/\log 2<1443/1000\). The latter follows by integrating the geometric series for \(1/(1-z^2)\) from zero to \(1/3\): the first four terms of \(2\sum_{j\ge0}3^{-2j-1}/(2j+1)\) exceed \(1000/1443\) by rational comparison.

For independent vectors of that weight a nonzero two-by-two integer minor has absolute value at most \(\|a\|_2\|b\|_2\le T_i/4<q\), using \(w\ge2(a^2+b^2)\) and the arithmetic-geometric mean. They remain independent modulo \(q\). A uniform field row annihilates both with probability \(1/q^2\) by solving its two pivot entries. Independent rows therefore annihilate both with probability \(q^{-2d_i}\). The checked inequality and union bound put the probability of any such independent annihilating pair below \(2^{-107}\) on each table. It is the additional failure event charged in C5, independent of the live table entries at the selected seed.

For the covolume implication choose the reduced basis of the saturated row lattice in Bsearch. Orient its second row so \(z=\langle a,b\rangle/s_i\ge0\), and put \(A=\|a\|_2^2/s_i\), \(B=\|b\|_2^2/s_i\). With a good single-row code \(2\le A\le B\) and \(z\le A/2\). Suppose \(AB-z^2<\kappa_i^2\). It follows that \(2\le A\le2\kappa_i/\sqrt3\) and \(\sqrt{A^2-\kappa_i^2}\le z\le A/2\). The normalized weight sum is \(3(A+B)-2z\), strictly below \(3(A+\kappa_i^2/A+z^2/A)-2z\). The latter is convex in \(z\), so its maximum on the closed interval lies at an endpoint. At the lower endpoint it is \(6A-2\sqrt{A^2-\kappa_i^2}\) and at the upper it is \(11A/4+3\kappa_i^2/A\). Both are convex in \(A\) on the indicated interval by their second derivatives. The four endpoint values reduce to the three numbers
\[
 12-2\sqrt{4-\kappa_i^2},\qquad
 \tfrac32(\kappa_i^2+5)-2,\qquad
 10\kappa_i/\sqrt3.
\]
The three comparisons above and the bound on \(h_i^2\) show that the total integer weight is less than \(T_i+1\), hence at most \(T_i\). Both basis vectors annihilate the table by saturation; the pair exclusion rules this out. Thus on a good code the covolume is at least \(\kappa_i s_i\) as needed.

### Leverage bound for the signed-pair certificate

Use the following constants in the rank-two cutoffs. A zero lower ratio marks a table using the coarse estimate. The other rows use the refinement below.
\[
 \begin{array}{c|r|r}
 i&C_i^{\rm rand}&R_i\\\hline
0&191/100&103537/125000\\
1&191/100&828711/1000000\\
2&191/100&413941/500000\\
3&1941/1000&420449/500000\\
 \end{array}
\]
On a table with \(R_i>0\), let \(T_*=19/50\) and \(C=2000000001/10^9\). Substituting its fixed numbers verifies
\[
 \frac45<R_i\le\frac{(1732050807568/10^{12}) C_i^{\rm rand}}{C\kappa_i},
 \qquad T_*-2+2R_i>0,qquad
 (T_*-2+2R_i)^2>R_i T_*/s_i.
\]
The comparisons use only positive denominators. If the atom is above \(c_i/w_*^2\), (14) and the certified cutoff give \(\operatorname{covol}(\mathcal R)<C\kappa_i s_i/C_i^{\rm rand}\). Take the reduced basis used above and keep \(A,B,z\) in the same normalization. Put \(D_* = AB-z^2\) and \(U_*=A+B-z\). The established covolume lower bound gives \(D_*\ge\kappa_i^2>3\). The upper bound gives \(D_*<(C\kappa_i/C_i^{\rm rand})^2<9/2\) since \(\kappa_i<2\) and \(C_i^{\rm rand}\ge191/100\). Then \(2B-1\le D_*\) by reduction and \(A\ge2\), so \(U_*/D_*<2\) by \(A\le B<11/4\) and \(D_*>3\). Also
\[
 U_*^2-3D_*=\tfrac34(A-B)^2+\tfrac14(A+B-4z)^2\ge0.
\]
Consequently \(r_*=U_*/D_*\ge\sqrt{3/D_*}>R_i\).

For a column put \(x=a_j/\sqrt{s_i}\) and \(y=b_j/\sqrt{s_i}\). Its squared whitened length is
\[
 L_* = \frac{(B-z)x^2+(A-z)y^2+z(x-y)^2}{D_*} .
\]
The basis vectors and their nonzero difference each have absolute coefficient sum at least \(2s_i\), by degree-zero parity and C5. Hence their corresponding coordinate bounds are
\[
 x^2\le A-2+|x|/\sqrt{s_i},\quad
 y^2\le B-2+|y|/\sqrt{s_i},\quad
 (x-y)^2\le A+B-2z-2+|x-y|/\sqrt{s_i} .
\]
Multiplying by \(B-z,A-z,z\), the three nonnegative weights in the quadratic numerator, and adding gives a constant term \(2D_*-2U_*\). By Cauchy--Schwarz the weighted absolute-value term, before division by \(\sqrt{s_i}\), is at most \(\sqrt{U_*D_*L_*}\). Therefore
\[
 L_*\le 2-2r_*+\sqrt{r_* L_*/s_i}.
\]
For \(L_*\ge T_*\), the function \(x-\sqrt{r_*x/s_i}\) is increasing in \(x\), by differentiation and \(r_*<2\), \(s_i\ge3\). It would give \(T_*\le2-2r_*+\sqrt{r_*T_*/s_i}\). The right side decreases for \(r_*>4/5\) by differentiation and is at most \(2-2R_i+\sqrt{R_iT_*/s_i}<T_*\) by the displayed checks. Thus every pre-widening column leverage is below \(19/50\). The two widened pivot columns multiply this bound by at most \((1+2^{-43})^2\), still below \(8/21\), by the inverse-Gram order argument in Bsearch and its larger admissible widening cap.

The extended sinc bound in the joint-density subsection, applied in (13), gives a continuous factor at most \(6/\pi\) times reciprocal covolume after rescaling. The fixed enlargement and jitter factors multiply it by at most \(1+2^{-41}\), and increasing the pivot Gram matrix cannot decrease its determinant. Since \((600000/314159)(1+2^{-41})<191/100\) by multiplication, the effective finite-box factor is below \(C_i^{\rm rand}\). This proves the refined rank-two comparisons used in Bsearch without a different reduction or sampler.

## Amendment TraversalCert

Require the following finite inequalities from the midpoint traversal in search_spread. In its notation \(R=262/215\) and \(y=R^2/2\). Require both \(t_0<(777025/10^6)(250659/100000)/(2R)\) and \(u_0>(189820/10^6)(250714/100000)\), where \(t_0,u_0\) are the two stated backward recurrences. The expression expands the recurrences with each rational multiplier simplified. These comparisons justify the upper normal interval probability and lower normal density used in the primary count. Require also
\[
 \frac{1144553}{10^6}\left(1+
 \frac{3630743\cdot777025}{5903384\cdot10^6}-
 \frac{15\cdot189820}{262\cdot10^6}+
 \frac{1+2(43/40)}{9000(131/100)}\right)<\frac{16794}{10000},
\]
the final bound on the primary count coefficient after the distribution replacement. Lastly require
\[
 6(1+624/10^7)((168/100)2^{48}+4096)+3745+3744/10^7
 <6(37/20)2^{48}.
\]
The slope of the left expression in \(2^{48}\) is less than the slope on the right, which also follows from the strict inequality since its extra additive terms are positive. Replacing \(2^{48}\) by \(\sqrt{\sigma_+}>2^{48}\) preserves the bound. The inequality then covers the expected primary, auxiliary and false replay charges. Fixed setup and terminal checks use the separate fixed ledger in search_spread.

The checked additive bound uses the larger coefficient \(168/100\), so it also applies to the direct anchor coefficient \(165178/10^5\). The sharper direct coefficient and its field-work gap were established explicitly in search_spread.

## Targets

Fix an admissible parameter set, the protected external statement and all valid evaluation points, either bit and its message, and any adversary in the stated experiment with \(Q<2^\lambda\) group calls and at most \(2^\lambda\) queries to each oracle. The encryption algorithms, target slots, coefficient maps, and exact decoder have been specified above independently of the scored subgroup choice.

### Correctness with error \(2/q\)

For each exterior witness and selected seed compute the Boolean completion in Bsearch from the seed rows and fixed later tables. Apply the first-source selection rule in n1. This fixes the two selection tags jointly for the four key-tag corners. All sixteen tag choices are internally admissible by D. The chosen three key-zero corners have nonzero step bases on every run, by the support of the private evaluation point and the four-shift argument. The three centered searches therefore recover the exact anchor and increments by search_spread. Undoing their public centers and combining them yields the exact raw mask at the key corner with the same selection tags. Substitution into the pairing identity in C7 gives \([\kappa]_T\), including when the key corner's own first-source sum is zero. The key weight is one, hence the failure probability is zero and at most \(2/q\). The algorithm then uses the same key oracle and message decoding.

### Extraction, reductions and complexity

Use three independent uniform column vectors \(b^{(1)},b^{(2)},b^{(3)}\) on the ordinary coordinate space. They are independent of all simulator, seed and adversary coins. For each G1 record, store its formal coefficient vector on the ordinary \(L_i\) list. For each G2 record, store the three dot products of its coefficients on the ordinary \(R_i\) list with those column vectors. Other received operands, including powers, corrections, the step generator and the target item, start with zero records. Guessed operand variables have zero record. Use the same linear operations as their group expressions. A pairing gives the three products of the left vector and the three stored right scalars; their columns are the sketches of the outer-product matrix for that expression. Thus any target record obtained by additions, scalings or pairs has the three vectors \(Wb^{(j)}\). A name inverse negates the original record, giving the same invariant. Store initial one-hot vectors by index, materializing on first use.

At each computed target result test its own record and the difference with a retained record for a reused label. Also test received target records, which are zero, and name-inverse records on assignment. For this mode the test inspects the three columns separately: normalize any column with nonzero homogeneous entry to that coordinate one, then verify the Boolean bits and the exterior system on the first \(N+1\) coordinates. Return the exterior witness only after these checks. Otherwise continue and eventually output \(\bot\). Initial and subsequent choices make a deterministic algorithm once the probes are fixed. It always returns a witness or \(\bot\) and does not inspect RO queries or the adversary's output.

Before a first mark all formally equal target expressions have the same matrix \(W\). Indeed their formal difference has zero search view by C7, implying zero \(W\), and setting guessed symbols to zero preserves formal equality. Formally equal source records likewise agree after guessed symbols are zero, because the ordinary left and right polynomial lists have independent coefficients in their own distinguished scale sectors, by the spans in D. Thus by induction the retained record and the newly evaluated expression have their correct formal sketches until the first marked comparison. At a good difference mark the guess-free difference is exactly the expression whose \(W\) is being tested, including the case of a previous pure guess with the zero record. At a good key mark the record that obtained the key label is already tested, because all assigned records are tested at their creation and an initial one cannot have nonzero \(W\). This proves the amended record and first-mark test implications. If the extraction algorithm ever finds an earlier witness, that only reduces its failure probability.

For any nonzero ordinary usable stack passing the exterior tests and having a kernel-free relative row space of dimension at most three, C7 gives \(W=\lambda_0 ww^\top\) with \(\lambda_0\ne0\) and a normalized Boolean witness \(w\), so \(Wb^{(j)}=\lambda_0 w(w^\top b^{(j)})\). The three scalar products are independent uniform elements, since \(w\ne0\). All are zero with probability \(q^{-3}<2/q\); every nonzero column normalizes to \(w\) and passes. The same argument applies to every actual good mark, by the rank-one result in C7. Conditioning on a marked run fixes \(W\) independently of extractor probes. Hence \(\Pr[\text{good first mark}\wedge\mathsf{Fail}]\le2/q\). Each update and normalization uses \(O(N+64526)\) scalar operations and a test uses \(O(N+|S|)\). Lazy initialization takes \(O(L+N)\), giving the protected extractor complexity upper bound \(O((Q+1)(nN+|S|)+L)\).

For the full relative B.16(c) test on an arbitrary nonzero usable stack of dimension at most three with a kernel-free row space, the classification in C7 gives a single normalized witness and proportional cells, at least one nonzero. Independent probes for each cell give independent uniform scalars on the witness line after summation across cells, because conditioning on all probes but a coordinate of one nonzero cell leaves a nonzero coefficient of the remaining coordinate. For probes uniform over \(K\) the failure probability is \((q^2)^{-3}\). For ordinary base-field cells and base-field probes it is \(q^{-3}\) by the same argument. Hence the prescribed \(2/q\) bound holds for the full relative kernel-free domain and for the actual scalar implementation.

For bit \(b\) receive the uniform scalar challenge of width \(N+64526\), sample a seed, and program its live block with the corresponding challenge entries, as in ell. Other seed answers and the key oracle are lazy with their exact laws. The private evaluation trials reuse the directions for the same selected seed and the live challenge, and independently sample only the required private evaluation variables. Generate the ciphertext for \(m_b\), run the adversary once and ignore its output. The distributions exactly match the experiment because all programmed responses are jointly uniform and private coins, queries and repeated addresses have their stated joint law. The actual group oracle including name authorization and inverse output is implemented by the lazy injection of Ncmp. Use independent trial points for private monitoring and recovery and no access to the adversary's RO-query transcript.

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

The reduction programs only the live coefficient indices with its SIS challenge. It queries or lazily samples the 75914746 disjoint code indices as ordinary independent field answers before evaluating the initial source polynomials. It returns the same answers on repetitions, including requests made by the adversary. This initializes the code with the same law as encryption, and it never tests whether this code is good. Its extra table work is \(O(75914746)\), included in \(C_{\rm set}\) and in the stated polynomial-in-\(D\) overhead.

Initial scalar values for the true run, detection point and common recovery point take at most three copies of \(I\). Initialization of label tables takes the indicated \(3L\) record allowance plus fixed work in \(C_{\rm set}\). Evaluating each QAP and correction list directly gives \(I=O((N+n)D)\). Fixed initialization includes the actual live programmed coefficient row, the deterministic generation of the later public power-moment directions, ordinary and sparse exponent setup and mask-message preparation, and does not materialize inactive zero challenge inputs. Descriptions have \(O((N+n)D+\mu)\) processing time. Testing the base-field part of a relative kernel, selecting a kernel vector by fixed-size relative linear algebra, and normalizing a candidate cost at most fixed polynomial work in \(D,\log q\) per trial. The reduction may first solve \(v_0=\langle a,v\rangle=0\) in its recovered ordinary span, for which coordinates are base-field valued after normalization. If a relative kernel line is selected directly, test for a base-field representative by the coordinate ratios of msis_bound. Only one line per trial is lifted. For the only needed recovery guarantee on good runs the relative row space has rank one, so neither choice has a kernel. The fixed postprocessing accordingly fits \(C_{\rm post}=O((N+n)D)\) scalar work apart from lifting and polynomial bit arithmetic in \(\log q\); the number of recovered gradients is fixed. Two lifts and verification suffice. This proves the displayed finite bound and hence \(t+O(Q+d_RQ_H+\mu)+\operatorname{poly}(D,\log q)\), using the same three outside-guard conventions as C7.

By Ncmp and the independent witness-sketch bound, for both bits
\[
 \Pr[\mathsf{Tgt}\wedge\mathsf{Fail}\mid b]\le E(2Q+2)+s_b
       \le (Q+1)/2^\lambda+s_b .
\]
This establishes the extraction theorem for every exterior system of the guarded shape and every admissible public evaluation layout, for both message choices and both challenge bits. The extractor is sound on all inputs, and the extraction and reduction times are the bounds proved above. Correctness holds with zero error on every valid witness and coin draw. The rate in M1 is computed for the same uniform live-block challenge and Euclidean norm used in the two reductions.

### Corollary 5.10 for the amended construction

In the protected bit experiment the construction is extractable with error \(\delta(t,Q,Q_H)\) and extractor time \(O((Q+1)(nN+|S|)+L)\). Here \(t\) includes the adversary's description and advice, \(Q\) is the group-call bound, and \(Q_H\) bounds the queries to each random oracle. Set
\[
 \delta(t,Q,Q_H)=
 \begin{cases}
  (Q+1)/2^{\lambda+1}+\operatorname{Adv}_{\mathcal I}(t_R),
       & Q<2^\lambda,\ Q_H\le2^\lambda,\\
  1/2, &\text{otherwise},
 \end{cases}
 \qquad
 t_R=t+O(Q+d_R Q_H+\mu)+\operatorname{poly}(D,\log q).
\]
The instance \(\mathcal I\) is the rank-one uniform scalar Module-SIS problem over the coefficient ring \(\mathbb F_q\), with \(N+64526\) columns and Euclidean radius two. Its task is to find a nonzero integer vector \(x\) of Euclidean length at most two with \(Ax=0\bmod q\) for the uniform input row \(A\). The maximum advantage \(\operatorname{Adv}_{\mathcal I}(t_R)\) is the largest success probability of an algorithm with any advice and total time at most \(t_R\) for that instance. Description and advice are included in the time. The two explicit reductions have that time bound and may carry the adversary's advice. They each run the adversary once and use the programmed live block and the lazy simulation above. Hence \(s_0,s_1\le\operatorname{Adv}_{\mathcal I}(t_R)\).

To prove the error assertion within the caps, let \(f_b\) be the target-query-and-extractor-failure probability for bit \(b\) and \(p_T\) the common probability of reaching the target query. The two coupled transcripts agree through the query choice. On runs without the target query the bit and everything the adversary sees have the common law. The contribution to a correct guess with extractor failure there is at most \((1-p_T)/2\). On runs with the query the contribution is at most \((f_0+f_1)/2\). Since \(p_T\ge(f_0+f_1)/2\), their sum is at most \(1/2+(f_0+f_1)/4\). Substitute the two extraction inequalities to get \(1/2+(Q+1)/2^{\lambda+1}+(s_0+s_1)/4\le1/2+\delta(t,Q,Q_H)\). The explicit reductions account for the challenge width and norm in this bound. Outside the caps the event has probability at most one, which equals \(1/2+\delta\). Soundness and the extractor's stated time follow from its verification and fixed per-record work and do not use the caps.
