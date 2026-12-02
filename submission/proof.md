# Praxis with full symmetry domain and one centered search

Fix the protected field, the protected Boolean quadratic system \(S\), and the admissible parameters checked by the arithmetic model. Set \(N'=N+366492\) and \(L_0'=N'+1=N+366493\). The internal variables are the exterior variables, 366488 completion bits, and four Boolean tags. Index zero is the homogeneous unit. All proofs below use the protected generic bilinear group and random-oracle experiments. Brackets indicate group elements by exponent in a fixed generator.

## Amendment D

Use symmetry half sizes \((m_i)=(2^{20},2^{18},2^{17},2^{16},2^{13},2^{10})\) and \(M_s=\sum_i m_i=1516544\). Set
\[
 D=N+366494+\nu n_{\mathsf c}+2M_s
   =N+366494+\nu n_{\mathsf c}+3033088=7256491 .
\]
Choose the \(N'+1\) distinct Booleanity points \(d_0,\ldots,d_{N'}\), a distinct key point \(\rho\), the \(n_{\mathsf c}\) exterior cosets of order \(\nu\), and the additional disjoint cosets \(\mathcal K_{s,i}\) of orders \(2m_i\). All locations are mutually disjoint. Public Setup places the full domain in the order-\(2^{23}\) subgroup, which exists since \(2^{28}\mid q-1\). The proof of setup complexity below concerns this placement algorithm on every protected system and admitted shape. Correctness and extraction of this construction use the domain produced by Public Setup. The point identities also hold for an arbitrary disjoint placement as algebraic statements.

Public Setup generates the subgroup by successive powers and orders locations by exponent. For each coset order in descending order it takes the required lowest unused exponent residues modulo \(2^{23}/L\) for coset order \(L\). A coset of order \(L\) consists of the exponents in one residue class modulo \(2^{23}/L\). All earlier reserved regions are unions of these classes, so one Boolean flag per subgroup position suffices: a class is available when its least exponent is unmarked. Mark each chosen class by stepping with stride \(2^{23}/L\). Finally the singleton points are the lowest remaining unmarked exponents in index order, with the key point last. There are a constant number of order passes, and the flags, scans and point generation take \(O(2^{23})=O(D)\) work and space. Reserve the symmetry cosets by descending size. After reserving any larger coset, it is a disjoint union of cosets of the next size because all these orders divide one another. This permits choosing the next coset in the unused part since the full reserved size is less than \(2^{23}\). All symmetry cosets are unions of order-\(\nu\) cosets. Choose the small exterior cosets in the remaining part. Since total \(D<2^{23}\), enough distinct singleton points remain. The identities below hold for every placement with the stated disjointness conditions, including opposite selection-tag singleton points.

Let \(Z_0,Z_e,Z_s\) be the monic vanishing polynomials of the singletons, exterior cosets, and the union \(\mathcal K_s=\bigcup_i\mathcal K_{s,i}\), respectively. Write \(Z_*=Z_0Z_eZ_s\). Both \(Z_e\) and \(Z_s\) lie in \(\mathbb F_q[X^\nu]\), since each symmetry factor has form \(X^{2m_i}-c_i\) and \(\nu\mid2m_i\). In particular \(Z_s\) is even. Let \(L_\rho\) be the Lagrange polynomial at the key point for the full domain. It is nonzero off the domain because all its numerator roots are the distinct domain points other than \(\rho\).

At \(d_0\) put \(A=e_0,B=0\), and at \(d_i\) for \(i>0\) put \(A=c_i(e_i-e_0),B=e_i\). For the selection tags use \(c_{b_j}=G_{\mathrm{out}}'(d_{b_j})\), \(j=3,4\), where \(G_{\mathrm{out}}=Z_0Z_e\). These derivatives are nonzero because the roots of \(G_{\mathrm{out}}\) are distinct. Use \(c_i=1\) for every other coordinate. Let \(A^{(0)}\) and \(A^{(1)}\) denote two lists of left coefficient vectors with the same prescribed point values outside \(\rho\). Write \(A\) for either of these in prescriptions away from \(\rho\). At \(\rho\) put \(A^{(0)}=0,\ A^{(1)}=B=e_0\). There is only one right list. For either left list, the rows at \(d_i\), \(i>0\), span the coordinate-sum-zero hyperplane, and the row at \(d_0\) has sum one. For the right list the rows at \(d_i\), \(i>0\), and at \(\rho\) span the entire space. Thus the coordinate polynomials of each list are linearly independent.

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

Interpolate \(A_i^{(h)},B_i\) to degree below \(D\). In mode \(h\), for an ordered matrix \(W\) use \(P_W=(A^{(h)})^\top WB\). Its value at \(d_0\) is zero, its Booleanity values are \(c_i(W_{ii}-W_{0i})\), and its value at \(\rho\) is zero in mode zero and \(W_{00}\) in mode one. For the stipulated mode key coefficient \(\chi\), passing all these point tests means \(Z_0\mid(P_W-\chi L_\rho)\). Put
\[
 G=(P_W-\chi L_\rho)/Z_0,\qquad U=D+\nu n_{\mathsf c}+2M_s-1,\qquad U_e=D+\nu n_{\mathsf c}-1 .
\]
Then \(\deg G<U\), as \(\deg P_W\le2D-2\) and \(\deg Z_0=D-\nu n_{\mathsf c}-2M_s\). Decompose \(G=\sum_{r=0}^{\nu-1}G^{[r]}\), with \(G^{[r]}\) consisting of the monomials whose exponent is \(r\bmod\nu\). Denote the sum of its even residues by \(G^{\mathrm{ev}}\). The exterior constraints say \(Z_e\mid G^{[0]}\). To see this, on an exterior coset the average of \(P_W/(Z_0 Z_s)\) is the average of \(G/Z_s\) plus the average of \(\chi L_\rho/(Z_0 Z_s)\). The second term is zero: \(L_\rho\) vanishes on the coset. Since \(Z_s\) is a polynomial in \(X^\nu\) and is nonzero there, the first average is \(G^{[0]}(p)/Z_s(p)\) by the geometric sum over the roots of unity. Vanishing at each coset is equivalent to divisibility by \(Z_e\), which has exactly the exterior coset points as simple roots.

The symmetry constraints say \(Z_s\mid G^{\mathrm{ev}}\). On each pair \(p,-p\) in the symmetry domain, the sum of \(P_W/(Z_0Z_e)\) is \(2 G^{\mathrm{ev}}(p)/Z_e(p)\), since \(L_\rho\) vanishes there and \(Z_e\) is even and nonzero. Vanishing over all pairs is equivalent to divisibility by \(Z_s\), since the even part vanishes at both signs. Each symmetry coset has order divisible by \(\nu\), so \(Z_s\) belongs to \(\mathbb F_q[X^\nu]\). Division by it preserves every residue class and in particular each even residue must separately be divisible by \(Z_s\): write the Euclidean division for each residue in \(X^\nu\), and use uniqueness of the resulting remainders in the disjoint residues. Hence passing all tests is equivalent to the decomposition
\[
 G=Z_eZ_s Q_0+Z_s T_e+T_o ,
 \tag{1}
\]
where \(Q_0\) has exponents multiples of \(\nu\) and degree less than \(D\), \(T_e\) has only even, nonmultiple exponents and degree less than \(U_e\), and \(T_o\) has only odd exponents and degree less than \(U\). The residue-zero division uses coprimality of \(Z_e,Z_s\). The bounds follow by subtracting their respective monic degrees. Conversely each term in (1) satisfies the stated divisibility condition in its own residues, giving the two families of tests. Every operator in (1) is an ordinary polynomial operation independent of the evaluation scalar.

The extra test at a square \(x\) is \(U(x)^\top W V(x)-V(x)^\top W U(x)=0\). It automatically holds for every symmetric matrix and in particular for every honest moment \(vv^\top\). For a nonzero rank-one passing matrix \(W=uv^\top\), the tested function is the rational Wronskian \(f_u f_v'-f_u'f_v\) with \(f_w(X)=\sum_i w_i f_i(X)\). The rational functions \(f_i\) are linearly independent. With distinct squares, multiply a relation by the corresponding linear factor and evaluate at each pole to force its coefficient to vanish. With equal squares, first multiply by the squared linear factor and evaluate at that pole, forcing the coefficient of the second-order pole to vanish. The first-order coefficient then vanishes by the linear-factor argument. The remaining independent monomials have zero coefficients. In both cases \(P(X)=(X-d_3^2)(X-d_4^2)\) clears every denominator, so the same degree bound below applies. Write \(P(X)=(X-d_3^2)(X-d_4^2)\), \(F_u=P f_u\), and \(F_v=P f_v\). The functions are nonzero because \(u,v\ne0\), and \(F_u,F_v\) are polynomials of degree at most \(N'+2\). The Wronskian is \((F_u F_v'-F_u'F_v)/P^2\). The numerator has degree at most \(2N'+3=1516373<1516544=M_s\). The symmetry cosets together give more evaluation squares than this bound. Its values vanish at \(M_s\) distinct squares whose denominators are nonzero. Thus the numerator is zero. Divide \(F_u,F_v\) by their greatest common divisor to obtain coprime nonzero \(a,b\). Their equation is \(ab'-a'b=0\). Coprimality gives \(a\mid a'\) and \(b\mid b'\), hence both derivatives vanish. Their degrees are below the prime characteristic, so both are constants. Thus \(u\) is a nonzero scalar multiple of \(v\), and \(W\) is symmetric. Its Booleanity equations then force \(v_0\ne0\): otherwise a nonzero scalar multiple of \(v_i^2\) would vanish for every coordinate, a contradiction. After normalizing \(w=v/v_0\), every coordinate is Boolean and all exterior tests say it is a witness. This proves the needed rank-one classification for the whole ordered test, with no restriction on the seed form.

These tests do not add an exterior condition. The first group of singleton equations and the small-coset equations for honest moments are the ordinary witness tests and the corresponding mode key value. The extra equations hold on all honest moments, so every exterior witness has all sixteen tag choices with the prescribed binary completion, and every passing Boolean completion projects to such a witness.

### Admissible private evaluation points

For each selection-tag index \(b_j\), the interpolation polynomial in either left list is exactly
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
 J_0=\left\lceil\frac{D}{\nu L_s}\right\rceil=28,\qquad
 J_1=\left\lceil\frac{\lfloor U/\nu\rfloor}{L_s}\right\rceil=52 .
\]
Here \(D=7256491,\ U=13754794,\ U_e=10721706\), so these two sparse counts hold for every allowed span. The regular quotient for the even nonzero residues begins at offset 2 within each chunk, and the regular odd component begins at offset 1 within each chunk. They require exactly the indicated interval covers, and can omit every coefficient outside those degree caps. The sparse multiple-zero list covers \(\lceil D/\nu\rceil\) entries including zero, and the sparse list for residue \(\nu-1\) covers exactly \(\lfloor U/\nu\rfloor\) such entries. All chunk shifts used by the four scaling families are below their own polynomial length cap. The cases and operations in C7 and n1 prove how this produces the complete correcting polynomial and preserves the ordered view.


## Amendment C5

Require \(d_R=k=1\), the fixed \(N,\nu,n_{\mathsf c}\) of the parameter file, integral \(0\le{\rm unused\_cols}\le35000000000\), and \(m={\rm matrix\_coeffs}\ge2710000000\). The coefficient ring is \(\mathbb Z[Y]/(Y+1)=\mathbb Z\) in its unit basis, with scalar reduction. The live packing and exact uniform seed programming are in ell and msis_cols. The zero coordinates are included in the protected scalar allowance. Positions after the live block contribute zero form coefficients. They may serve the completion code. All seed responses at new indices are independent uniform scalars.

### Public seed rows and their failure probability

The live width is \(M_0=N+366493\). The random tables have the following input sizes \(m_i\), row counts \(d_i\), radii \(r_i=s_i-1\), degree-zero bit lengths \(b_i\), and output sizes \(P_i\).
\[
\begin{array}{c|r|r|r|r|r}
 i&m_i&d_i&r_i&b_i&P_i\\\hline
0&391693&553&10442&19&140481\\
1&140481&218&4216&18&55390\\
2&55390&91&1782&16&23130\\
3&23130&38&738&15&9667\\
4&9667&16&305&14&4078\\
5&4078&7&129&12&1790\\
6&1790&3&49&11&773\\
\end{array}
\]
Input block zero contains the exterior bits. Each subsequent input block is the output of its predecessor. The guard requires \(253339105+M_0\le\ell\), \(N+1\le2^{19}\), and \(2^{253}<q<2^{254}\). Assign random table \(i\) the range starting at \(A_i=M_0+\sum_{h<i}m_hd_h\). Its entry in row \(j\), column \(t\), is \(H_{\mathsf{seed}}(\mathrm{seed},A_i+jm_i+t-1)\), for \(0\le j<d_i\) and \(1\le t\le m_i\). These disjoint ranges follow the live indices and end below \(\ell\). At the selected seed their values are jointly uniform scalars, independently of the live responses. Repetitions reuse the same response.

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
0&428767\\
1&382085\\
2&357110\\
3&359834\\
4&363398\\
5&361622\\
6&413424\\
\end{array}
\]
The guard checks \(268(2r_i+1)K_i\ge4096\cdot1457(m_i+r_i-1)\) for each row. Therefore \((2e)(m_i+r_i-1)/(2r_i+1)<K_i/4096\). Substituting in the factorial probability bound gives an upper bound \(r_i(K_i/4096)^{2r_i}/((2r_i+1)q^{d_i})\). The exact guard further checks
\[
 r_i2^{104}K_i^{2r_i}<(2r_i+1)4096^{2r_i}q^{d_i}
\]
in each row. The union probability of a single-row failure is below \(7\cdot2^{-104}\). Amendment DensityCert also bounds failure of the pair exclusion on each random layer by \(2^{-107}\). Call a code good if neither kind of failure occurs on any layer. There are at most seven random layers, so the total failure probability is at most \(7(2^{-104}+2^{-107})<2^{-101}\). This estimate is unconditional over the independent selection of the encryption seed and the oracle table, including runs with previous adversarial queries. It applies in either message experiment. No algorithm tests this event, and the completion is defined on every seed.

For encryption at \(\tau\) form all \(D\) Lagrange weights by prefix and suffix products of the point factors and the stored reciprocal derivatives, at at most \(4D\) products. Their prefixes give \(Z_0,Z_e,Z_s,Z_*\) with a declared domain order that puts each block together, or with four more product trains. At external points the system data stores the normalized \(A(p),B(p)\) from D. Accumulate all their coefficient contributions with one multiplication per nonzero point coefficient, the \(S_{\rm nz}\) task priced by the protected \(2^{30}\) reference allowance. This is the same scheduled multiplication for an arbitrary allowed pair of linear forms as for a sparse form. The fixed normalizations are done in the system encoding before instance encryption. Singletons and the extra homogeneous right-hand-side coordinates incur \(O(D+N)\) further work. For every allowed external system, the coefficient contribution takes \(O(|S|)\), separate from the fixed-mode guarded cost for the reference input.

For each symmetry coset, write its ordered square values as \(x_j=c\omega^j\), with \(\omega\) of order \(m_i\). For one side of the source combine the two Lagrange weights of each pair by the two-by-two fixed point matrix of D, including the left point factors for the left source. This yields one weight list for the \(U\) row and one for the \(V\) row. For ordinary monomial indices a \(U\)-list contributes coordinate sums \(\sum_j u_jx_j^l\). A \(V\)-list contributes derivative sums \(l\sum_j w_jx_j^{l-1}\). Compute each list with one length-\(m_i\) transform. For a coordinate \(l\), select the frequency \(l\bmod m_i\) or \((l-1)\bmod m_i\), then multiply by the stored \(c^l\) or \(lc^{l-1}\), with zero derivative for \(l=0\). The wraparound affects only the transform index, leaving the full coset factor intact. For the two selection tags use the explicit reciprocal and derivative evaluations stored at the squares. The four transform lists for both sides are sufficient. Composing the pair weights uses at most eight products per pair, and the tag evaluations and accumulations after composition use at most eight per pair. The monomial coordinate scalings use at most \(24(N'+1)\) products over the 6 cosets. With \(T_s=\sum_i m_i\log_2(m_i)/2\), the whole calculation uses at most \(4T_s+20M_s+24(N'+1)\) products.

The completion work admits an implementation with one native base-field multiplication for each multiplication counted below. Write \(p_{\rm BN}\) for the unchanged native prime in search_spread, so \(p_{\rm BN}>2^{253}\), and keep canonical field representatives. For one auxiliary multiplication at table \(i\), its two reduced integer operands lie in \([0,p_i-1]\), with \(p_i\le391739<2^{19}\). Embed both in \(\mathbb F_{p_{\rm BN}}\), take one ordinary field multiplication, and read its canonical representative. The integer product is below \(2^{38}<p_{\rm BN}\), so this recovers the exact product before reducing it modulo \(p_i\). For the reduction scan its at most 38 binary digits from most significant to least. At each digit replace the remainder \(v\) by \(2v+\text{digit}\), then subtract \(p_i\) if the result is at least \(p_i\). The invariant \(0\le v<p_i\) makes this the exact remainder algorithm. Doubling, the comparison, and the subtraction require no field multiplications. Center the resulting representative by one comparison and, when needed, one subtraction.

For an individual input coefficient in a length-\(k\) packed row, let \(z_j\) be its signed digits from Bsearch. Assemble it from the highest digit downward using Horner steps \(v\gets B_i v+z_j\). Every signed digit has magnitude at most \((p_i-1)/2\). At a step with \(h\le k\) digits included, the magnitude of the new accumulator, and also of \(B_i v\) immediately before adding the last digit, is at most
\[
 \frac{p_i-1}{2}\sum_{j=0}^{h-1}B_i^j
 =\frac{B_i^h-1}{2(s_i-1)}<2^{252}.
\]
Here PackedLimits gives \(B_i^k<2^{253}\). Thus each Horner step uses exactly one ordinary multiplication by the public \(B_i\) in \(\mathbb F_{p_{\rm BN}}\) and one addition. The integer represented by that field result is recovered uniquely by centered lifting, since \(2^{252}<p_{\rm BN}/2\). Starting directly with the leading digit leaves \(k-1\) such steps. In particular the products being charged never involve a large full-row sum. Form the homogeneous offset by summing the magnitudes of negative coefficients. To produce a completed block, sum the selected positive coefficients and the magnitudes of the unselected negative coefficients by integer additions. These are the same nonnegative moment as adding the homogeneous offset to the Boolean linear form. Its partial sums are bounded by the full packed cap, which is less than its allotted power of two by PackedLimits. The degree-zero row uses just a count of selected bits. Fixed-limb additions, selection and binary extraction implement these steps before the final layer. For the final rows use integer shifts, comparisons and subtractions to implement binary long division by each fixed radix. This obtains the mixed-radix quotient and remainder without field products. Embed recovered coefficients into the scalar field \(\mathbb F_q\) with one sign choice and an addition or subtraction; the signed coefficients satisfy \(|v|<2^{252}<q/2\). There is no field multiplication for such conversions, at either end of the canonical field operations. The encryption products applying these coefficients to the field amplitudes themselves are charged separately at the ordinary protected unit.

For the later tables, compute the increasing positive powers and assemble their adjacent radix groups by the native procedure proved above. Table \(i\) needs \(2(s_i-1)-g_i\) products per input, where \(g_i\) is the number of packed positive rows. The total preparation takes \(28746<1000000\) products.

Read the \(253339105\) coefficients of the random tables at the seed addresses in C5. For each such table sum the entries selected by its Boolean inputs in the scalar field and extract the fixed 254-bit expansions of those residues. Count the selected bits for the degree-zero direction. These operations use queries, additions, selections and binary extraction.

Scale the \(937\) amplitudes by \(Z_*(\tau)\). Applying them to input coefficients and homogeneous offsets needs at most \(554(391693+1)+219(140481+1)+92(55390+1)+39(23130+1)+17(9667+1)+8(4078+1)+4(1790+1)+2(773+1)+2(249+1)\) products. For a final row initialize the running multiple of its amplitude to the amplitude itself. At radix \(B_j\) generate its multiples \(0,1,\ldots,B_j\) by successive additions, and take the last multiple as the input for the next radix. For a binary position the negative of the input is the coefficient. For a one-hot group the negatives of the first \(B_j\) multiples are the coefficients. Earlier binary rows use the same procedure at radix two. This uses no further scalar products. Sum contributions where a position occurs in two blocks. Including the \(937\) scale products and later coefficient preparation above, this work uses at most \(253997998\) products. Decryption uses at most \(1000000\) products for its completion.

Since \(A^{(1)}-A^{(0)}=e_0L_\rho\), obtain the second left list from the first by one extra addition to its homogeneous coordinate, before the independent mode scaling. Bound its extra mode-scale products by \(2(N'+1+L_s+\Delta)<17000000\), using \(N'+1=758186\), \(L_s=130\), \(\Delta\le D=7256491\) and \(2(758186+130+7256491)<17000000\).
For the other powers and corrections, individually powering each needed \(\tau\) exponent and each inverse scale uses at most \(508(2J+2\Delta+D/\nu+2J_0+2J_1+20)\) products. Allow 1016 ordinary target multiplications for the power and tag setup at 1872 base-field products each. The remaining linear arithmetic takes at most \(20D+20(N+366493+J+\Delta)+4T_s+20M_s+24(N'+1)\) products. Using \(D=7256491,J\le11953,\Delta\le D,J_0+J_1=80\) gives the six bounds \(7386630896,\quad1901952,\quad412357060,\quad58051928,\quad253997998,\quad17000000\) for powering, target setup, linear work, the separate Lagrange allowance, all completion arithmetic and extra mode scaling. Their sum is \(8129939834<8130000000\le3m\). The external coefficient products use the separately protected allowance. Both algorithms cache seed responses within the guarded indices. Each ciphertext source group point is formed with one fixed-base scalar multiplication. The two native key target powers have the setup cost counted above.

The guard also requires \(m_i<2^{b_{i,0}}\) on every input block using the listed degree-zero capacities in Bsearch. This bounds the logical binary capacity of each degree-zero row. The final physical representation uses the separate mixed-radix capacity checked by PackedLimits.


## Amendment ell

Set \(\ell=N+366493+{\rm unused\_cols}\). Interpret the live coefficient input as one vector in \(\mathbb F_q^{N+366493}\) with each position copied exactly once, including its homogeneous coordinate. The remaining positions hold zero input. In index order starting at zero, the live indices are \(0,\ldots,N+366492\). Their responses \(a\) at the selected seed are independent uniform scalars at the original column-index interface. The packing commutes with modular reduction and preserves the Euclidean and maximum coefficient norms and nonzeroness by coordinate equality. The actual programmed challenge dimension is in msis_cols. The code reads only the next \(253339105\) addresses, as specified in C5, and the guard puts them within \(\ell\). Their values do not enter the form matrix.

## Amendment msis_cols

The challenge width is \(N+366493\). It programs exactly the live block of \(H_{\mathsf{seed}}\) at the selected seed. All other answers at this seed and all answers at other seeds are independent lazy draws. Uniform challenge entries create the same oracle and seed law as encryption, including at repeated accesses. The reduction uses the same challenge for any norm and kernel test, with rank one because \(k=d_R=1\).

## Amendment msis_bound

Set the Euclidean search radius to \(2\). Write \(K=\mathbb F_q[T]/(T^2-5)\) and \(L=K[J]/(J^2-T)\), with both extensions justified in C6. The ordinary comparison matrices have scalar entries in \(\mathbb F_q\). For the field-stack interface extend their row spans to \(K\) and use the \(K\)-linear form \(Z(v)=J(v_0+T\langle a,v\rangle)\) on \(K^{N+366493}\). For this interface a kernel vector is a nonzero row-space vector over \(K\) with \(Z(v)=0\). If a nonzero integer vector \(x\) reduces to a nonzero \(K\)-scalar multiple of such a kernel vector, then \(x\bmod q\) is base-field valued and \(Z(x\bmod q)=0\). Its two base-field coefficients in \(1,T\), before multiplication by \(J\), give separately \(x_0=0\) and \(A x=0\bmod q\). Thus every short multiple gives the nonzero challenge solution with the same Euclidean and infinity norms. This is a statement about every kernel vector and every valid short multiple in the revised domain.

For lifting an individual \(K\)-line, divide by one nonzero coordinate; the line has a nonzero \(\mathbb F_q\)-vector exactly when all normalized coordinates lie in the base field. Indeed a base-field representative would have these same coordinate ratios. In that case this normalized vector determines all base-field representatives, up to scalar in \(\mathbb F_q^*\), and one applies the radius-two procedure below. Otherwise the line has no integer short multiple. The ordinary row-space dimensions of matrices with base-field entries are unchanged by extension, because the nonzero minors are unchanged. The guessing fiber is still the original one over \(\mathbb F_q\); extension does not change the probability of any event.

For polynomial-time Euclidean lifting at radius two, choose any nonzero residue coordinate \(j\) of the kernel vector. A possible solution has at that coordinate an integer in \(\{-2,-1,1,2\}\), since the solution is a nonzero modular scalar multiple and \(2<q/2\). For each of these four possibilities solve the scalar using the inverse coordinate, center every other residue in \((-q/2,q/2)\), and check the positive squared norm is at most four. This enumerates all valid possibilities, costs \(O(N)\) field operations plus a single inversion and bit arithmetic polynomial in \(\log q\), and returns the stated solution or failure.

The replacement for the full heavy-stack statement uses the same Euclidean short-multiple definition in all three parts. As in the reference terminology, a stack is heavy exactly when its maximum fiber mass exceeds the named threshold \(\theta\). Here \(\theta=3/(4g)\). A short multiple in the amended model is an integer vector \(x\) whose reduction is a nonzero relative scalar multiple of the kernel vector, with \(0<\|x\|_2\le2\).

**Rank and existence for every heavy stack.** Use \(\operatorname{gp}\) for the maximum fiber mass of the unshifted bounded search sampler \(r\) of Bsearch. The raw-heavy proof in that section shows that any nonzero ordinary space above \(\theta\) is a line with a short generator \(x\) supported on at most three exterior coordinates, with each nonzero entry \(+1\) or \(-1\). In particular \(x_0=0\) and \(0<\|x\|_2\le\sqrt3<2\). For a stack with arbitrary \(K\) entries, expand each row into two ordinary rows along \(1,T\). Since \(r\) is base-field valued, every relative fiber equals the corresponding fiber of the expanded ordinary stack. A heavy nonzero expanded space is therefore \(\mathbb F_q x\), and its original relative row space, if nonzero, is \(Kx\). For any nonzero kernel vector \(v\) on that line write \(v=c x\) with \(c\ne0\); the integer \(x\) then reduces to \(c^{-1}v\). Linearity gives \(Z(x)=0\), and the two base coefficients show that \(x\) is a nonzero Euclidean solution to the costed SIS challenge. The zero space has rank zero and no nonzero kernel vector. An effective ciphertext fiber has probability at most the unshifted one by averaging its translates, so these rank and lifting statements also hold for any effective fiber whose atom exceeds \(\theta\). This proves both parts of B.8 for the entire ordinary and relative domains and for every seed, without assuming a passing test.

**Conversion for every short multiple.** For any ordinary or relative kernel vector and any Euclidean short multiple, the independent coefficients of \(Z\) give \(x_0=0\) and \(A x=0\bmod q\). The identity embedding preserves its exact squared Euclidean norm. It therefore solves the costed SIS instance. This completes the third part of B.8 without a rank, guessing, or passing restriction. In particular all three statements use radius two with one consistent norm, including their implication for the reduction. The four-coordinate-residue trial above gives the complete amended lifting step for the same norm. No reference inverse bound or hypothetical infinity-radius conversion is used to make a radius-two output. I1–I6 can retain the original one-vector reference statement, whose mathematical sampler and norm have no change; their hypothesis checks are independent of this direct proof for the actual mask law.

## Amendment msis_norm

Set \({\rm msis\_norm}=2\), Euclidean. The bound-two radius, exact identity packing, universal rank and lift existence, conversion for every Euclidean short and complete enumeration in msis_bound all concern the same norm and radius. Specifically for every raw-heavy nonzero relative kernel vector the signed generator \(x\) of support at most three is valid, and for every qualifying \(x\) the sum \(\sum_i x_i^2\) is unchanged by packing. The lower cutoff \(\theta_c=9181609/(100000000000g^2)\) used by the actual comparison monitor includes further passing marks. C7 proves that each such good mark has a Boolean row-space generator with homogeneous coordinate one, and hence has no kernel. Its target reduction proof uses no lifting premise for these extra marks.

## Amendment C6

Require \(n=2\) and \(n\mid(q^2-1)\). There are two relative field slots over \(K\) in \(L\). The scalar of the bilinear group and each physical ciphertext cell is still \(\mathbb F_q\). Since \(q\equiv2\pmod5\), quadratic reciprocity gives that 5 is a nonsquare in \(\mathbb F_q\). Since \(q\equiv1\pmod4\), \(-5\) is also a nonsquare. The norm of \(T\) from \(K\) is \(-5\), so \(T\) is a nonsquare in \(K\) and the second quadratic extension is a field. Its relative Frobenius \(\sigma(x)=x^{q^2}\) fixes \(K\), sends \(J\) to \(-J\), and has square the identity. The two coordinates in the basis \((1,J)\) of the form \(Z(v)\) are zero and \(v_0+T\langle a,v\rangle\). Its random scalar input still comes from the exact programmed seed row. The mask exponent uses the base-field coefficient \(\langle a,v\rangle\), while the kernel and tied classification use the relative row space. These are the actual components used below.

For a Boolean witness \(w\) the relative honest weights are \(Z(w)^2\) and \(Z(w)\sigma(Z(w))=-Z(w)^2\), both nonzero in \(K\). Normalize by \(Z(w)^2\). The two ordinary cells \(W_0,W_1\) are represented as \(M=W_0+TW_1\) in \(K\), and their relative stack is \((M,0,-M)\). This map on base-field cells is injective. The normalized witness stack for either basis cell is obtained with \(M=ww^\top\) or \(M=Tww^\top\). Only the second cell contributes to the physical key, with weight \(w_0^2=1\). The native BN254 target arithmetic in search_spread uses its separate base prime \(p\).

## Amendment C7

Use \(\mathrm{ordered\_view}=1\) and \(\mathrm{right\_mask\_mode}=1\), with the independent right-source perturbation specified below. Require \(K_1=K_2=1,\ n=2,\ \lambda=100,\ 2^{92}<g\le2^{96},\ 2097152\mid g,\ \theta=3/(4g)\). On a good code the effective-mask comparison cutoff is \(\theta_c=9181609/(100000000000g^2)\). There are two independently scaled left lists acting on one shared right array. Only mode one has key weight one. The actual view below replaces the old symmetric stack by two ordered bilinear matrices and a coefficient row space from the centered search mask. The actual correctness weight and post-search normalization are given here and in Targets. The independent proof of the view covers all identities, not only those of high probability.

The guard checks the variance and fourth-power sums for the quantitative Gaussian comparison. Put \(d=1048576\), use the width numerators \(r_i\) from Bsearch, and let \(b_i=2|v_i-\gamma_i|r_i\) for each nonhomogeneous coordinate of a prescribed decoding completion. The diamond contributes an additional \(b_\diamond=2r_L\). Define \(R=\sum_i b_i^2+b_\diamond^2\) and \(S=\sum_i b_i^4+b_\diamond^4\). A one-hot group of size \(B\) contributes one effective numerator \(2(1-1/B)r_L\) and \(B-1\) copies of \(2r_L/B\), integers because \(r_L=109437625\) is a multiple of \(26125\), the least common multiple of the numerators of the reduced rationals \(B/2\). On the ordinary branch all four tags have zero coefficients; on the rare branch only \(b_3\) has coefficient one. The displayed sums apply to the ordinary branch and are independent of the exterior assignment. Require \(D<2^{24}\), \((D-1)2^{220}<q-D-1\) and \(4r_L^2<2^{220}\), all checked by this guard. With all counts substituted, the guard checks \(R=4034067925462926630\) and
\[
 48d^2\,276^2<R<48d^2\,277^2,\qquad 6200\cdot48^2 S<72\cdot256R^2 .
\]
These are the variance interval and fourth-power inequality used in search_spread. The guard checks \(10(N+140481(1650102/1048576)^2+55390(2537681/1048576)^2)h^2>6\) and \(4h\cdot277=1\) using \(h=1/1108\), giving the combined first-three-block tail estimate with exterior half-width at least h. It checks \(r_L/(2d\,276)<219/1000\) for the diamond half-width, which implies the \(219/1000\) bound used below. The integer expressions in the guard clear positive denominators.


### Source arrays and target

Choose the protected uniform seed independently of all groups, statement variables, and private field draws. Obtain the live offsets by reading the seed-oracle indices in ell. Read all random table coefficients from their disjoint seed addresses in C5. The deterministic power-moment tables are fixed by the guarded shape.

Draw \(\pi_0,\pi_1,\delta,s,\zeta_0,\zeta_1\) independently uniformly nonzero, \(\alpha\) uniformly in the field, and \(\tau\) uniformly from the prepared admissible set \(\Omega\) in D. Independently draw the bounded centered integer search vector \(r\) of Bsearch and uniform seed offsets \(a\) as in ell. For every one of the 937 public directions \(h_j\) of Bsearch, draw its coefficient \(\mu_j\) independently uniformly in \(\mathbb F_q\), for \(j=0,\ldots,936\). Define the additional right-source polynomial perturbation by
\[
 \widehat B_i(X)=B_i(X)+Z_*(X)\sum_{j=0}^{936}\mu_j h_{j,i},
\]
where the public directions \(h_j\) and the honest completion are specified in Bsearch. Thus \(\widehat B_i\) agrees with \(B_i\) at every QAP point. Publish \(L_i^{(h)}=\pi_h A_i^{(h)}(\tau)\) in G1 for \(h=0,1\), \(R_i=\delta(\widehat B_i(\tau)+s(r_i+a_i))\) in G2, and \(S=\delta s\) in G2. The polynomial perturbation is independent of \(r\) and is not part of the sampler, the search scalar or its public center. For every vector with its prescribed completion, \(\widehat B_v=B_v\) as polynomials because all \(h_j(v)=0\). In particular the honest identity below applies with the independent sampled \(r(v)\).

For ciphertext comparison analysis only, put \(\xi_j=Z_*(\tau)\mu_j/s\) and \(t=r+\sum_j\xi_jh_j\bmod q\). At each fixed \(\tau,s\) from their allowed support, \(Z_*(\tau)/s\ne0\). Multiplication by it gives a bijection of the tuple of uniform \(\mu_j\) to the tuple of \(\xi_j\), whose joint law is uniform and independent of every other private coin, the seed and \(r\). Under this change of variables the exact same publication satisfies \(R_i=\delta(B_i(\tau)+s(t_i+a_i))\), with all other exponents identical. Thus we can analyze all formal comparisons using \(t\) while the actual algorithm samples and searches \(r\). In particular all fixed-effective-mask polynomial degree arguments below use the independent coordinates in this equivalent experiment. For each mode \(h=0,1\), send the following additional G1 exponents:
\[
 \pi_h\zeta_0\tau^{\nu a}\quad(0\le a<L_s),\qquad
 \pi_h\zeta_1\tau^a\quad(0\le a<\Delta,\ a\text{ odd},\ a\not\equiv\nu-1\bmod\nu).
\]
Both modes use the same G2 correcting entries. They are \(\delta Z_*(\tau)\tau^{j\nu L_s}/\zeta_0\) for \(0\le j<J_0\), \(\delta Z_0(\tau)\tau^{j\nu L_s+\nu-1}/\zeta_0\) for \(0\le j<J_1\), \(\delta Z_0(\tau)\tau^{j\Delta}/\zeta_1\) for \(0\le j<J_o\), and \(\delta Z_0(\tau)Z_s(\tau)\tau^{j\Delta+1}/\zeta_1\) for \(0\le j<J_e\). The shift by one in the fourth list maps the allowed odd residues to the even nonmultiples.

The key is \(\kappa=\pi_1\delta L_\rho(\tau)\ne0\). Publish \([\alpha\kappa]_T\), the seed, and \(m_b\mathbin{\oplus}H_{\mathsf{key}}([\kappa]_T)\). For the same completed Boolean witness \(v\) in both modes, pair its ordinary left sum with the common right sum, and apply (1) to subtract the polynomial correction in that mode. The resulting exponent is
\[
 E_h(v)=\mathbf 1_{h=1}\kappa+\delta s L^{(h)}(v)(r(v)+a(v)),\qquad
 L^{(h)}(v)=\pi_h A_v^{(h)}(\tau).
\]
The correction is exactly at scale \(\pi_h\delta\), and the perturbation directions cancel on this witness. The two modes therefore use exactly the same raw bounded scalar.

### Full ordered view for the guarded construction

The following theorem is the replacement of lem:view under the amended construction. Its hypotheses quantify over every guess-free target expression \(F\), every \(\chi\in\mathbb F_q\), and every pair \(t,t'\) of fixed effective vectors in the entire ordinary coordinate space. They have no rank, probability, completion, or witness hypothesis. A fixed-effective-mask identity means equality for every allowed tuple of the other private scalar coins in the equivalent publication experiment above, with the seed fixed. The tests in clause (a) are the ordered tests of Amendment D. Both the passing object and the fiber object are specified because encryption publishes an ordered bilinear cell.

(a) **Passing and fiber certificate.** If \(F=\chi\kappa\) identically at \(t\), let \(W_h\) be the ordinary coefficient matrix for the mode-\(h\) left list paired against the common ordinary right list. Each \(W_h\) passes the Booleanity, exterior, and symmetry-coset tests. Their key coefficients are zero in mode zero and \((W_1)_{00}=\chi\) in mode one. Let \(V\) be the coefficient row space of the G1 polynomial vector paired against the common right list. It contains the row spaces of both matrices. With \(M=W_0+TW_1\) set \(W_U=M,\ W_V=-M\), and put the second relative U slot and the alpha sector equal to zero. These pass the relative ties. There is a fixed right-hand side \(b_F\) with coefficient equations \(A_Ft=b_F\), where \(A_F\) is a row-basis matrix of \(V\).

(b) **Exact locus and formal case.** If an identity exists at \(t\), the entire fixed-vector identity locus is \(A_Ft'=b_F\). When \(V=0\), the relation is formal, \(W_0=W_1=0\), and \(\chi=0\).

(c) **Coincidence bound.** For each fixed vector at which this equality is not an identity, the coincidence probability over the valid private coin law is at most \(d_f/(q-D-1)<\varepsilon_f\), where \(d_f=3D+16\).

(d) **No formal key.** No guess-free target expression is formally \(\chi\kappa\) for nonzero \(\chi\).

(e) **Source groups.** For either source group a formally distinct pair has coincidence probability at most \(\varepsilon_f\) for every fixed effective vector.

On a good code, at an identity with \(V\ne0\) and effective atom above \(\theta_c\), the two cells are proportional to the same normalized Boolean moment \(ww^\top\) and at least one is nonzero. Every nonzero one has row space \(V\), and \(w\) gives an exterior witness. This additional conclusion is used for the first-mark, recovery and extraction statements. The full passing certificate and exact locus hold on every fixed-mask identity.

### Degrees and the search-fiber view

For fixed seed, live offsets and code coefficients, a guess-free target expression is a linear combination of bilinear source products, the target generator and the \(\alpha\kappa\) item. Source operations preserve linearity, target operations preserve this representation, and the inverse output of the name oracle negates the expression. For operand guesses include separate variables for all three groups. In particular a fresh authorized name result adds at most the inverse formal expression and no new algebraic operation besides a negation. All coefficients are fixed by the symbolic execution.

Clear \(\zeta_0\zeta_1\) to get polynomial degree at most \(d_f=3D+16\). The left list has degree at most \(D+2\). The right noncorrection list has degree at most \(D+3\) even allowing search coordinates as variables. Each right correction numerator has degree at most \(2D+2\). The sparse residue-zero monomial times \(Z_*\) has degree below \(2D\) since its shift is below \(D\). For the odd corrections, regular and sparse, the shift is below \(U\), hence \(\deg Z_0\) plus the shift is at most \(2D-2\). For the regular even correction, \(j\Delta<U_e-2\); its shift \(j\Delta+1<U_e\), so adding \(\deg(Z_0 Z_s)\) gives at most \(2D-2\). In all these estimates the two independent scalar factors \(\pi\delta\) contribute at most two more degrees. The target item has degree \(D+2\). Clearing the two scale factors and allowing guessed variables leaves the stated bound, also for differences and comparisons to \(\chi\kappa\).

For a nonzero polynomial under the actual coin law, the chance of zero is at most its total degree divided by \(q-D-1\), also at fixed effective masks and fixed seed, live offsets and code coefficients. To prove the required version of the root bound, order \(\tau\) first, followed by the independent scalar variables and any independent guesses. At each step the new scalar is uniform on a set of size at least \(q-D-1\) conditional on earlier variables. Expand in the last variable and let \(j\) be its degree. The leading coefficient is a nonzero polynomial in earlier variables of degree at most \(d-j\), and its chance of failure is bounded by induction. If it is nonzero at the earlier values, at most \(j\) values of the last variable yield zero. Adding the two probabilities proves the claimed bound for degree \(d\). This proves a bound \((3D+16)/(q-D-1)\) for every coincidence in this branch. It is smaller than the existing \(\varepsilon_f=(3D+73)/(q-D)\), since
\[
 (3D+73)(q-D-1)-(3D+16)(q-D)=57(q-D)-(3D+73)>0
\]
using \(D<2^{23}\), \(q>2^{253}\), and the guarded \(n=2,K_1=1\).

For any guess-free formal expression \(F\), write \(f_i\) for the aggregate G1 coefficient polynomial paired with \(R_i\). It is a linear combination of G1 exponents independent of \(s,\delta,\alpha\) and the effective mask. All dependence of \(F-\chi\kappa\) on that vector is exactly \(\delta s\sum_i f_i t_i\). For each distinct monomial appearing in \(f=(f_i)\), take the vector of its coefficients. Let \(V\) be their span in \(\mathbb F_q^{N+366493}\). This is the ordinary recorded row space and the mark stack kernel space. Once one fixed-effective-mask identity holds, every replacement of the effective mask in the same affine fiber for these coefficient rows preserves it. Conversely any other fixed-effective-mask identity at the same target multiple must lie in that fiber by the displayed dependence. The step-generator and seed offsets are fixed in this comparison. When an identity exists at one effective mask, \(V=0\) if and only if it holds formally across all effective masks. This proves both directions of the amended locus statement.

For each \(\pi_h\), the coefficient of \(f_j\) in its neutral auxiliary-scale sector is \((A^{(h)})^\top (W_h)_{*,j}\), so the left lists' linear independence puts both row spaces in \(V\). Next set \(s=0\) and extract the coefficient of \(\pi_h\delta\) with both auxiliary Laurent powers zero. The only correction pairings in this coefficient are the matched left and right correction lists in mode \(h\). Their polynomial supports give
\[
 (A^{(h)})^\top W_h B+Z_0(Z_eZ_s Q^{(h)}_0+Z_s T^{(h)}_e+T^{(h)}_o)
     =\mathbf1_{h=1}\chi L_\rho .
\]
Every residue-zero term has the required \(Z_eZ_s\) divisor, every odd term is on its prescribed residue, and every even nonzero term has \(Z_s\) and an allowed nonzero even residue. Unmatched correction list pairings have different auxiliary powers, as do pairings between one correcting and one ordinary operand. These divisibilities imply the tests in D, irrespective of the upper degrees of adversarial corrections. Evaluation at \(\rho\) gives the key coefficients in (a). When \(V=0\) the ordinary matrices vanish and \(\chi=0\).

For source relations G1 is search-independent. In G2 the neutral auxiliary coefficient of \(\delta\) at \(s=0\) is a linear combination of \(B_i(\tau)\). Thus in a source identity all \(R_i\) coefficients are zero, by the spanning property in D. The remaining source elements and the received targets are independent of the search mask, and the same degree bound applies to their nonformal coincidences.

For the relative view \(M=W_0+TW_1\) faithfully encodes the two ordinary cells since \(1,T\) are independent over the base field. Its row space lies in the \(K\)-extension of \(V\). With \(W_U=M,W_V=-M\), the three ties are \(W_U\sigma(Z)=W_VZ\), \(W_U\sigma^2(Z)=\sigma^2(W_U)Z\) and \(W_V\sigma^2(Z)=\sigma^2(W_U)\sigma(Z)\). They follow since \(\sigma(Z)=-Z,\ \sigma^2(Z)=Z\), and \(M\) has entries in \(K\). The linear Booleanity, exterior and symmetry tests away from \(\rho\) pass on the bundle because they pass on each base-field component. The key test keeps the two mode coefficients separate. This representation does not alter the base-field coefficient equations or the degree bound.

### Guessing probability and the amended classification

At the raw-heavy threshold \(\theta=3/(4g)\), Bsearch and msis_bound prove the unconditional classification and Euclidean statements for every stack. For the actual comparisons on a good code use fibers of the effective mask \(t\), and the lower cutoff \(\theta_c=9181609/(100000000000g^2)\). The power-moment and weighted density argument in Bsearch bounds every rank at least two by that cutoff, including arbitrary nonpassing stacks. Rank zero cannot give a nonformal fixed-effective-mask identity by the source argument above. Thus a guess-free, formally different comparison that becomes an identity after fixing the effective ciphertext mask has a rank-one good mark when its coefficient space's maximum fiber mass exceeds \(\theta_c\). Here the rank test and atom use \(\operatorname{gp}_{\rm eff}\) as defined in Bsearch. The separate raw-heavy assertion uses \(\operatorname{gp}\). This includes the entire interval \((\theta_c,\theta]\) with the same passing classification below. Ncmp and Targets use the good-kernel deduction and charged comparison bounds for this monitor.

At a rank-one fixed-effective-mask identity \(f_i=H v_i\) for a nonzero polynomial \(H\) and nonzero base-field vector \(v\). The G1 operands give the scalar sectors \(1,\pi_0,\pi_1\) and \(\pi_h\zeta_k\) for \(h,k\in\{0,1\}\). In the generator sector and in each positive auxiliary sector, the corresponding coefficient after setting \(s=0\) is the coefficient of \(H\) times \(B(\tau)^\top v\). To see that there are no other terms in any of these five sectors, note that a right correction contributes a negative auxiliary power. If paired with a left correction, the total auxiliary weight is zero or has one positive and one negative exponent. A left ordinary term with a right correction gives negative weight. In the generator sector a left correction cannot contribute because it carries a \(\pi_h\). The key has weight \(\pi_1\) and is neutral in the auxiliary scales, and the step generator vanishes at \(s=0\). Since \(B(\tau)^\top v\) is a nonzero polynomial, all five coefficients of \(H\) vanish. The two remaining sectors come from \(W_0,W_1\), so at least one matrix is nonzero. Each nonzero cell has rank one since its rows lie in \(V\). D makes it symmetric and forces a Boolean normalized witness spanning \(V\). Both cells are therefore \(\lambda_h ww^\top\) for the same \(w\), with \((\lambda_0,\lambda_1)\ne(0,0)\).

For the full tied classification, consider any stack of \(K\)-matrices satisfying the three relative ties and the ordered Booleanity and Wronskian tests, whose row space \(\mathcal V\) over \(K\) has dimension at most three and no nonzero relative kernel vector. The restriction of \(Z\) is injective there, with image in the one-dimensional \(K\)-line \(JK\). Thus \(\dim_K\mathcal V\le1\), a consequence of the kernel condition for this form. Every dimension-two or dimension-three space has a kernel given by the usual linear dependence in that image, whether or not it has a base-field kernel. For example, for two independent vectors \(u,v\) their combination \((Z(v)/J)u-(Z(u)/J)v\) is a kernel vector when at least one image is nonzero. If both vanish, either vector is itself a kernel vector. In particular the original rank-two counterexample is classified on the kernel side in the actual relative row-space convention. The same dichotomy holds for ordinary base-field matrices extended to \(K\).

In dimension one each nonzero component matrix has rank one and is symmetric by the Wronskian test. The Wronskian argument in D applies over \(K\) because the \(\mathbb F_q\) test points remain distinct roots, their number still exceeds the degree, and the characteristic is still \(q\). Thus the component matrices are scalar multiples of \(vv^\top\) for a row-space generator \(v\). Any nonzero component forces \(v_i^2=v_0v_i\) for all \(i\), so \(w=v/v_0\) is defined and has all coordinates in \(\{0,1\}\subset\mathbb F_q\), with \(w_0=1\). Write \(W_U=\xi ww^\top\), \(W_V=\xi'ww^\top\) with \(\xi\in L,\xi'\in K\). The first tie implies \(\xi'=-\xi\), since \(ww^\top Z=wZ(w)\ne0\) and \(\sigma(Z)=-Z\). In particular \(\xi\in K\) and U1 is zero. Dividing by the nonzero honest relative U weight gives the unique coefficient of the honest stack. In the normalized representation the coefficient is \(\xi\) itself. For the physical matrices the two coordinates of this coefficient in the basis \(1,T\) are the homogeneous diagonal entries of \(W_0,W_1\), using \(w_0=1\). Both belong to the base field. The auxiliary relative theorem allows arbitrary \(K\)-matrices and their coefficients in \(K\). Dimension zero gives the empty decomposition. If the exterior tests also pass, any nonzero cell forces them on the same assignment, so the only possible nonzero coefficient is on a witness. This proves the entire relative kernel-free classification for the required range of dimensions, without a usability restriction on passing rank. Usable here means passing and tied. Good marks separately have rank one by the sampler and have no relative kernel because the form is nonzero on the Boolean generator. The relative Moore assertion holds for \(d\le2\): a nonzero linearized polynomial even after shifting the Frobenius powers has degree at most \((q^2)^{d-1}\) in the shifted inputs and cannot vanish at all \((q^2)^d\) linear combinations of \(d\) independent entries over \(K\).

### Use of the complete view in the dependent results

The coefficient equations and test predicate in the theorem above replace the passing-stack clause for the new ciphertext, stated on the entire fixed-mask domain. The following verifies the view demands of the protected dependency graph.

For lem:init, clause (e) holds at each fixed effective vector, so summing over its law keeps the same bound on each distinct received source pair. The two received target exponent expressions are independent of the effective vector and give the analogous comparison by clause (c). This establishes the initial ledger in Ncmp.

On a good code, for lem:charged, fix an arbitrary guess-free difference or potential key expression of the unstopped symbolic run. By clauses (a) and (b), the entire locus is one fiber of \(V\), including identities with ordered passing matrices of larger rank. If the expression is formally distinct from the target multiple, this \(V\) cannot be zero. If its fiber mass is at most \(\theta_c\), it is charged by that bound, and off the locus clause (c) gives the polynomial coincidence bound. If its mass is above \(\theta_c\), the rank-two estimate and the rank-one argument give two passing symmetric cells, at least one nonzero, with the same row line \(V\); their bundle is tied. This proves the exact partition of all cases used in the charged-mark proof. Indexed name operations insert negatives of their expressions, preserving these formal identities and degrees.

For lem:extractor, every good mark has the symmetric passing tied bundle specified above. Each nonzero ordinary cell has row space \(V\) and has no kernel. Its normalized witness and the independent probe test are established in Targets. If two target expressions are formally equal, clause (b) gives \(V=0\) and both \(W_h=0\) on their formal difference, so both cell sketches agree. The analogous source-invariance argument is in the source part of the view proof. These statements discharge the good-stack and formal-equality demands separately.

For lem:reduction, a good mark again has the same usable symmetric tied stack. The recovery requirement supplied by the original hidden-basis coefficient matching is replaced by the exact gradient identity for the new ordinary arrays. At a good mark the entire coefficient vector is \(f=h v\), with row direction \(v\) spanning the cell row space. Its formal derivative in the effective vector equals \(\delta s h v\). The private evaluation and reverse pass in Targets recover this same row space at the stated error and time bounds. They operate on the assigned ordinary expressions and respect formal equality. The full class of private trials and the algebra used for every one are specified there. Thus the view supplies the usable-stack and recovery inputs to the reduction.

The rank-one classification theorem in D remains a statement about every nonzero rank-one passing matrix. Its symmetry proof is unconditional at that rank. The tied classification in C7 covers the whole kernel-free relative domain specified there. At higher rank the universal view uses the amended ordered predicate and the full coefficient locus. The charged, recovery, and sketch proofs have been verified against those statements. The full view and each dependent result use the same monitored distribution and unchanged error bound at the theorem targets.

### Algorithmic scope

The fixed selected mode is dispatched on the protected field, external shape and security parameter, using the predicate of C5 and C7. On other domains and shapes the original selector and construction are used. The fixed-domain finite counts in the operation amendments and search_spread bound every operation in this branch. The usual asymptotic bounds for the selector follow by taking the maximum of the protected branch's constants and the finite ratios of the displayed operation bounds to the stated asymptotic scales at this guarded shape. The proof's actual extraction and correctness equations are proved for every admitted parameter tuple, independently of the dispatch. The extraction, reduction and ledger obligations using this view are proved in Ncmp and Targets below.


## Amendment n1

Set \(n_1=2(N+366493+L_s+\Delta/2-\Delta/\nu)\). Each mode uses \(N+366493\) ordinary entries, \(L_s\) sparse powers, and the same \(\Delta/2-\Delta/\nu\) regular odd exponents, with its own left scales. Both modes share the right array.

### Combining a Boolean corner

Given an exterior witness \(w\), form the prescribed completion, fix tags \(b_1,b_2,b_4\) to zero, and choose the same \(b_3\) for both modes as described below. Call the resulting Boolean witness \(v\). Form the two ordinary first-source sums and the common second-source sum. Compute (1) separately for \(P_v=A_v^{(h)}B_v\) and \(\chi=\mathbf1_{h=1}\). The source operands for corrections are the MSMs on the sparse or regular G1 lists, formed separately for each matched right entry:
- For each residue-zero coefficient of \(Q_0\) at exponent \(j\nu L_s+\nu a\), use list index \(a\) with its sparse residue-zero correction. Their pairings give the \(Z_*\) multiple of \(Q_0\).
- For each missing odd coefficient of \(T_o\) at exponent \(j\nu L_s+(\nu-1)+\nu a\), use list index \(a\) with its sparse odd correction. Their pairings supply that residue of \(Z_0T_o\).
- For any other coefficient of \(T_o\) at exponent \(j\Delta+a\), use regular index \(a\) with its regular odd correction. Their pairings supply the remaining part of \(Z_0T_o\).
- For a coefficient of \(T_e\) at exponent \(j\Delta+a'\), where \(a'\) is an even nonmultiple, use regular index \(a'-1\) with its regular even correction. This index is odd and not \(\nu-1\bmod\nu\). Their pairings supply \(Z_0 Z_s T_e\).

All four families exactly partition the indicated coefficient intervals, with no need to pair a power outside a list. Pair the ordinary selected sums and subtract the four correcting contributions. Their sum at scale \(\pi_h\delta\) is precisely \(Z_0G\); the honest pairing identity in C7 gives the result. The independent perturbations cancel on this prescribed completion.


### Uniformly valid search bases

With the other tags zero, the two settings of \(b_3\) yield sums differing by \(\pi_0G_{\mathrm{out}}(\tau)/(\tau-d_{b_3})\ne0\), by D. Try zero then one and use the first nonzero sum. Use it for the same witness in mode one. Selection uses the first source alone and is independent of the bounded draws. Fix the seed and exterior input. The zero-tag baseline polynomial \(A_v^{(0)}\) of degree at most \(D-1\) takes value one at the homogeneous point \(d_0\). Its root set thus has size at most \(D-1\), so the conditional probability \(\varepsilon\) of selecting \(b_3=1\) is at most \((D-1)/(q-D-1)<2^{-220}\). This applies separately to every seed and fixed exterior Boolean input. The step base \(P=e([L^{(0)}(v)]_1,[S]_2)\) has order \(q\) since the left sum, \(\delta\) and \(s\) are all nonzero.

The corrected mode-zero target exponent represents \((r(v)+a(v))P\) in additive notation. Subtract the known offset and public center power. The single search in search_spread recovers the exact centered integer and hence \(r(v)\). Raise \([S]_2\) to \(r(v)+a(v)\), pair with the mode-one first-source sum, and subtract from its corrected \(E_1(v)\). The identity in C7 yields \([\kappa]_T\), including when the mode-one first-source sum is zero. Use the key oracle to remove the message mask.

### Scalar polynomial preparation

On the scored domain let \(M=2^{23}\), \(L=2M\), and choose a scalar \(\gamma\) of order \(2L\). The domain points belong to \(\mathcal H_M\), and the shifted coset \(\gamma\mathcal H_L\) is disjoint from them. Precompute the reciprocals and FFT tables determined by those points. Such roots and cosets exist since \(2^{28}\mid q-1\).

At ordinary points, the public vectors of D are given after fixed system normalization; take each Boolean witness dot product by adding exactly its selected entries. This handles arbitrary exterior linear factors, including the right-hand side. On symmetry coset \(\ell\), evaluate the monomial part of \(f_v=\sum_i v_i f_i\) and its derivative at the ordered squares \(c\omega^j\). Select \(v_i c^i\) and sum all monomial indices congruent modulo \(m_\ell\). For derivatives select \(v_i i c^{i-1}\) and sum at residue \(i-1\). Form both value lists by transforms of length \(m_\ell\). The public reciprocal values and derivatives at each square supply the two extra terms by Boolean selection and additions. For each pair combine these two completed lists by the fixed matrices of D for the two arms on each side, including the left point scales in those matrices. This uses at most eight products per pair. Thus the transforms and all point-side work use at most \(2T_s+20M_s\) products, allowing also scalar arrangements and normalizations. Apply the partial-fraction calculation below to the resulting point values.

For \(F=A_v\) or \(B_v\) as a polynomial, interpolation gives
\[
 F(X)=\frac{Z_*(X)}{X^M-1}
     \sum_{j=0}^{M-1}X^j\sum_p\frac{F(p)p^{-j-1}}{Z_*'(p)} .
\]
This follows by clearing \(Z_*\) in the partial fractions, checking the \(D\) point values, and replacing each \((X^M-1)/(X-p)\) by its geometric sum. The point-normalized lists store \(F(p)/(pZ_*'(p))\), with zeros outside the domain, in at most \(4D\) products. Two length-\(M\) DFTs recover the numerator coefficient arrays. Scale by the powers of \(\gamma\), zero-pad, and use two length-\(L\) DFTs for the evaluations of the numerators \(U_A,U_B\) on the shifted coset.

At each shifted point compute \(U_AU_B\) times the stored factor \(Z_*^2/(Z_0(X^M-1)^2)\), then subtract the Boolean-selected \(\mathbf1_{h=1}L_\rho/Z_0\). This gives \(G=(P_v-\mathbf1_{h=1}L_\rho)/Z_0\) on the shifted coset. Invert the length-\(L\) transform of this array and unscale its coefficients. The polynomial degree is below \(2D<L\), so no coefficient wraps. The original bound \(2M+5L\) covers forward scalings, pointwise products and normalization. There are exactly two forward length-\(L\) transforms and one inverse length-\(L\) transform in this calculation.

Separate the coefficients of \(G\) into residues modulo \(\nu\). In residue zero divide by the fixed monic \(Z_eZ_s\) in \(X^\nu\). In each nonzero even residue divide by the fixed monic \(Z_s\) in \(X^\nu\). The divisibilities proved in D make each remainder zero. The quotient is obtained by reversal and one truncated product by the stored inverse of the reversed monic polynomial. In the reversed identity the reversed remainder starts past the required coefficient intervals, so it does not affect their coefficients. Use one further fixed product and subtraction to check the remainder if desired. The odd coefficients are already \(T_o\). There are \(\nu/2\) even residue classes, including zero. The quotient product and the optional remainder check use at most two fixed products per active even residue, or at most \(\nu\) fixed products per mode. The input lists have length at most \(\lceil2D/\nu\rceil=7087\), so each ordinary polynomial product fits into length 16384. This gives (1) for every completed witness.

For a radix-two transform of length \(B\), splitting into even and odd coefficients and one twiddle per combined pair gives at most \(T(B)=B\log_2(B)/2\) products by recurrence from \(T(1)=0\). A fixed kernel product at length \(B\) thus costs at most \(2T(B)+2B\): the transform of its kernel is stored, and the two variable transforms, pointwise products and inverse normalization are charged. One mode has scalar cost at most
\[
 4D+2T_s+20M_s+2T(M)+3T(L)+2M+5L+
       \nu(2T(16384)+32768).
\]
Here \(D=7256491\), \(T_s=14541824\), and \(M_s=1516544\). The terms in the displayed sum are, in order,
\[
 29025964,\quad29083648,\quad30330880,\quad192937984,\quad603979776,\quad16777216,\quad83886080,\quad536870912.
\]
They sum to \(1522892460\), so the two modes together use at most \(3045784920\) products for these polynomial tasks. The combined decryption ledger in search_spread adds the other scalar work. The offset sums only add selected seed entries. Outside the scored subgroup layout, exact interpolation and monic division still give the correctness equations. The type of system input is unchanged, with either general linear coefficients or their sparse special cases.

## Amendment n2

Set \(n_2=\lceil(N+366493+1+J+J_0+J_1)/2\rceil\). The \(2n_2\) elements consist of the \(N+366493\) ordinary right coordinates, the one step generator, the \(J\) regular corrections, and the \(J_0+J_1\) sparse corrections. An odd count is padded by one copy of a correction. Compute the duplicate exponent as written by a fixed-base multiplication, and ignore it on decryption. It gives no independent formal expression.

## Amendment dec_sum_g1

Set \({\rm dec\_sum\_g1}=2(\lfloor N/2\rfloor+366516)\). Each mode selects at most \(\lfloor N/2\rfloor\) exterior entries, \(366488\) completion entries, the unit, and the selection tags. In the first mode, compute the common sum and, if needed, its sum with the one active selection entry. This uses no more than the candidate allowance in the displayed count. In the second mode add only the chosen selection entries.

## Amendment dec_sum_g2

Set \({\rm dec\_sum\_g2}=\lfloor N/2\rfloor+366493+3000\). Form the one shared sum of the witness-selected right entries. The one final G2 scalar exponentiation uses at most 508 group additions, which with all sign and sum operations fits the added 3000.

## Amendment dec_msm_g1

Set \({\rm dec\_msm\_g1}=2(\lfloor U/2\rfloor+\lceil U_e/2\rceil-\lceil U_e/\nu\rceil+\lceil D/\nu\rceil)\). In one complete corner the \(T_o\) exponents are all odd positions below \(U\), partitioned into the regular and sparse intervals, and number at most \(\lfloor U/2\rfloor\). The even nonmultiple positions of \(T_e\) below \(U_e\) number \(\lceil U_e/2\rceil-\lceil U_e/\nu\rceil\). The \(Q_0\) coefficients use at most \(\lceil D/\nu\rceil\) positions in their residue. Two complete modes suffice. All other first-source operations are sums as in dec_sum_g1.

## Amendment dec_msm_g2

Set \({\rm dec\_msm\_g2}=0\). The right arrays are only used in witness-selected sums, a final individual scalar power of the step generator, and as direct operands of pairings for the stated correction values. The powers are included in the explicit addition bound of dec_sum_g2. There are no other variable coefficient right-source combinations.

## Amendment dec_pairings

Set \({\rm dec\_pairings}=2(J+J_0+J_1)+4\). Each mode uses its one ordinary pairing plus \(J+J_0+J_1\) corrections. One more pairing makes the mode-zero step base, and one removes the mask in mode one.

## Amendment Bsearch

Set \(H=B_{\rm search}=(N+14256275)(g+1)\). The widths are
\[
 W=W_9,\quad W_1=1650102g/1048576,\quad W_2=2537681g/1048576,\quad W_3=3939784g/1048576,\quad W_4=6117972g/1048576,\quad W_5=9423307g/1048576,\quad W_6=15335900g/1048576,\quad W_7=27084672g/1048576,\quad W_8=40627008g/1048576,\quad W_9=109437625g/1048576.
\]
The exterior draw width is \(g\). The completion draw counts are \(140481\) on width \(W_1\), \(55390\) on width \(W_2\), \(23130\) on width \(W_3\), \(9667\) on width \(W_4\), \(4078\) on width \(W_5\), \(1790\) on width \(W_6\), \(773\) on width \(W_7\), \(249\) on width \(W_8\), \(130930\) on width \(W_9\), and each tag and the independent diamond has width \(W\). All widths are even integers because C7 makes \(g\) a multiple of twice the common ratio denominator. Draw each nonhomogeneous \(u_i\) and the diamond \(u_\diamond\) independently from \(\{2,\ldots,w_i+1\}\) and \(\{2,\ldots,W+1\}\) respectively. Set
\[
 A_0=\left\lceil\tfrac12\sum_{i>0}(w_i+1)\right\rceil,qquad
 u_0=A_0+u_\diamond-\left\lfloor\sum_{i>0}\gamma_i u_i\right\rfloor .
\]
Here \(\gamma_i=0\) on all four tags and \(\gamma_i=1/2\) on the remaining ordinary positions outside the one-hot groups. Within a group of \(B\) positions every \(\gamma_i=1/B\). These are fixed public rational coefficients and satisfy \(0\le\gamma_i\le1/2\). The sampler uses the least common multiple of their denominators for the exact floor. This is an integer and is positive, since the floor is at most \(A_0\) and the diamond is positive.

### Public completion layers

The first 7 input blocks use the random tables in C5. Each degree-zero direction has coefficient one on its input block and negative binary powers on its own \(b_i\) completion positions. Store the input Hamming weight there. For each random row use its sampled coefficients on the input block and negative powers \(-2^u\) for \(0\le u<254\) on its own 254 output positions. Store the 254 binary digits of the canonical scalar residue of its Boolean input sum. This fits because \(q<2^{254}\), and the direction then cancels in \(\mathbb F_q\). The homogeneous and tag coefficients of each random direction are zero, as are all its other coefficients. Thus each output size is \(b_i+254d_i=P_i\).

Each deterministic table then takes the entire preceding completion output as input, using indices from one. Its parameters are

\[
\begin{array}{c|r|r|r|r|l|r}
i&m_i&p_i&s_i&B_i&\text{pack lengths, counted with multiplicity}&\text{base rows}\\\hline
7&773&839&18&14247&1\text{ of length }17&2\\
8&249&263&8&1835&1\text{ of length }7&2\\
\end{array}
\]

Here \(B_i=(s_i-1)(p_i-1)+1\). Each auxiliary prime has the form \(p_i=2h_i+1\), where \(h_i\) is an odd prime greater than its largest positive exponent. Amendment AuxPrimes proves primality of both \(p_i\) and \(h_i\) using the checked inverses. The distinct nonzero input indices satisfy \(m_i<p_i\) in every row.

For coordinate \(t\) the power row \(j\) is the integer representative of \(t^j\bmod p_i\) in \([-(p_i-1)/2,(p_i-1)/2]\). Its positive-power absolute sum over the input set is at most \(A_i=(p_i^2-1)/4\). Indeed the gcd of \(j\) with \(2h_i\) is one or two. In the first case the power permutes the nonzero field residues. In the second case each square occurs exactly twice and no nonsquares occur. Since \(-1\) has odd discrete exponent \(h_i\) in the cyclic group, the squares contain exactly one element from each pair \(x,-x\). Thus the sum of absolute centered representatives with multiplicity is \(2\sum_{v=1}^{(p_i-1)/2}v=A_i\) in both cases. This proof uses only public modular powers, and never computes a discrete logarithm.

Group the positive rows in their natural order with the lengths in the table. The input coefficients of one packed row are the indicated signed power coefficients combined with successive radix weights \(1,B_i,\ldots,B_i^{k-1}\) for its length \(k\). The degree-zero row is the separate all-one input row. For each base direction the homogeneous coefficient equals the sum of the negative magnitudes of its input coefficients. The direction is zero on tags and all other positions, except its separate completion block. For an input Boolean vector its nonnegative integer moment is bounded by the sum of the magnitudes of the input coefficients. Before the final layer use successive negative binary powers on the completion block and fill it by exact binary expansion. The final rows instead use the mixed-radix positions specified below. The packed cap is \(A_i(1+B_i+\cdots+B_i^{k-1})\) for each row length \(k\). Substitution of the exact displayed constants gives the upper bit sizes \(b\) in the table, meaning this cap is strictly below \(2^b\). The degree-zero cap is its input size \(m_i\). The table counts logical binary positions, with the final physical count given below.
\[
\begin{array}{c|l|r|r}
i&(k,b)&\text{degree-zero bits}&\text{total bits}\\\hline
7&(17,239)&10&249\\
8&(7,80)&8&88\\
\end{array}
\]

Amendment PackedLimits checks the listed logical binary bounds and the final mixed-radix capacity. In the final layer, specify each radix list by its number of leading binary positions, followed by its one-hot radices. In row order (degree zero, then the 1 packed positive rows), these lists are
\[
 (0;250), (0;55,26125,26125,26125,26125,26125).
\]
For a row let its successive radices be \(B_0,\ldots,B_{k-1}\) and its place values be \(P_j=\prod_{h<j}B_h\), starting at \(P_0=1\). For a bounded nonnegative moment take repeated quotient and remainder by these radices. Since the row capacity is their product, the final quotient is zero, and the moment is exactly the sum of the remainders times \(P_j\). For each leading binary radix use one Boolean position with coefficient \(-P_j\). For every one-hot radix \(B_j\) use \(B_j\) Boolean positions indexed by \(z=0,\ldots,B_j-1\) with coefficient \(-zP_j\). Select exactly the remainder's index, including at zero. This integer expansion cancels the whole moment exactly. The listed row capacities are \((250, 669336001669158935546875)\), and the caps are \((249, 660538864669104405334812)\) by the degree-zero and packed bounds. The final block uses \(130930\) positions with the same public directions. The baseline is \(1/B_j\) on the positions of each one-hot group.

The totals give \(366488\) completion bits. Fill the layers in order. This gives a Boolean completion with one selected position in every replaced chunk for every exterior Boolean input at any of the sixteen tag choices, and all \(937\) directions vanish on it in the scalar field. The degree-zero and deterministic tables have exact integer cancellation as well.

### Separate layer exclusion and scalar bounds

On the good-code event each random table excludes a nonzero integer annihilator on its own inputs with absolute coefficient sum at most \(2(s_i-1)\): its degree-zero congruence is an equality over the integers, and C5 excludes a simultaneous random-row annihilation. For each deterministic table the following argument proves the corresponding absolute coefficient exclusion on its own input block. Let \(x\ne0\) be an integral vector on its input coordinates alone satisfying the field annihilator equations of that layer, and suppose \(\sum_t|x_t|\le2(s_i-1)\). The degree-zero equation \(\sum_t x_t=0\bmod q\) gives equality as an integer. Each individual positive power moment \(d_j\) of this row satisfies \(|d_j|\le2(s_i-1)(p_i-1)/2=B_i-1\). The dot product on a packed base row is zero modulo \(q\) and its magnitude is at most \(B_i^k-1<q\). Amendment PackedLimits checks that for each layer the longest radix power in the displayed table is below \(2^{253}<q\). The packed dot product is zero over the integers. Reduce it modulo \(B_i\) and use the strict digit bound to make the lowest digit zero; divide by \(B_i\) and repeat, proving all power moments zero over the integers.

The positive and negative parts of \(x\), viewed as multiplicities at input indices in \(\mathbb F_{p_i}\), give two multisets of equal size \(r\le s_i-1<p_i\) by the zeroth equation. For either multiset \(t_1,\ldots,t_r\), write \(P(T)=\prod_{\ell=1}^r(1-t_\ell T)\). The product rule and geometric series give \(-TP'(T)/P(T)=\sum_{j\ge1}(\sum_{\ell}t_\ell^j)T^j\). Its first \(r\) terms recursively determine \(P\) by comparing coefficients and dividing by \(1,\ldots,r\) in the auxiliary field. Thus the equal positive power sums imply equal products, so all multiplicities match by the distinct nonzero residues \(t_\ell\). The two supports were disjoint, a contradiction to \(x\ne0\). This proves the exclusion for every later layer, and gives it on every layer on the good-code event.

For each layer, take independent width-\(w_*\) integer draws on its input coordinates. The triples \((w_*,c_*,M_*)\) for the table inputs in order are
\[
 (g,9181609/10^{11},10891);\quad (W_1,22737381/10^{11},4398);\quad (W_2,53776520/10^{11},1859);\quad (W_3,129617541/10^{11},771);\quad (W_4,312560344/10^{11},319);\quad (W_5,741524609/10^{11},134);\quad (W_6,1963981991/10^{11},50);\quad (W_7,6125846732/10^{11},16);\quad (W_8,13783155146/10^{11},7).
\]
In each case, with \(n_*=m_i\), the exact comparisons
\[
 (M_*+1)(c_*w_*-1)>w_*-1,\qquad
 \frac1{M_*+1}+\frac{n_*M_*^2}{w_*}<c_*
\]
follow by \(w_*\ge g>2^{92}\) and rational multiplication with the listed constants.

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

Multiplying the density bound by \(1/M\), the widening factor \(1+n_* M_*/(Mh)\), and the enlargement factor proves the asserted constant. Indeed \(Mh\ge w_*>2^{92}\) and \((1+M_*/w_*)^{n_*}\le1+2n_* M_*/w_*\) by the binomial expansion bounded by a geometric series. Hence \(\sqrt2(1+n_* M_*/w_*)(1+2n_* M_*/w_*)<1415/1000\).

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
For the numerical slack, \(d\ell\ge w_*\), \((d\ell/w_*)^{n_*}\le1+2Nd/w_*\) by the binomial-to-geometric bound, and \(t'/(d\ell)\le1+2NM_*^2/w_*\). In our application \(M_*<16384\), \(n_*<2^{19}\), \(d<2^{29}\), and \(w_*>2^{92}\). These give \(2(1+2Nd/w_*)(1+2NM_*^2/w_*)^2<2000000001/10^9\): the correction factors are bounded by \((1+2^{-43})^3\) from the displayed bounds on \(N,d,M_*,w_*\), and \(2((1+2^{-43})^3-1)<10^{-9}\) by expansion.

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
For equal signs the numerator is a positive definite quadratic on the square of absolute coordinates \([0,M]^2\). By convexity in each coordinate its maximum is at a vertex, giving at most \(M^2\max(A_1,A_2,d_-)<(1167/500)sM^2\). For opposite signs the sum \(t=|x|+|y|\) is at most \(K\). With \(2c\le A_1\le A_2\), the numerator is bounded by \((43s/20)(|x|^2+|y|^2+|xy|)\). At a fixed \(t\) this quadratic is maximized by assigning \(\min(M,t)\) to one absolute coordinate and \(\max(0,t-M)\) to the other, since the product of the two is then smallest. This maximum is increasing with \(t\). Use \(t=\min(K,2M)\) to obtain the stated opposite-sign bound. A zero coordinate satisfies the equal-sign bound. The following exact numerical guards give bounds for both cases, for the listed layers.

\[
\begin{array}{c|c|c|c|c}s&M&K&\text{equal signs}&\text{opposite signs}\\\hline
10443&40&59&\frac{6224}{52215}&\frac{39001}{208860}\\
4217&25&38&\frac{1945}{16868}&\frac{16039}{84340}\\
1783&16&24&\frac{24896}{222875}&\frac{4816}{26745}\\
739&11&16&\frac{47069}{369500}&\frac{2881}{14780}\\
306&7&10&\frac{19061}{153000}&\frac{3397}{18360}\\
130&4&7&\frac{778}{8125}&\frac{1591}{7800}\\
50&3&4&\frac{3501}{25000}&\frac{559}{3000}\\
18&2&3&\frac{389}{2250}&\frac{301}{1080}\\
8&1&2&\frac{389}{4000}&\frac{43}{160}\\
\end{array}
\]
All the squared whitened lengths are at most \(333/1000\).


The squared lengths are invariant under an invertible real row transformation \(P\), since a column \(Pv_j\) uses inverse Gram matrix \((P^\top)^{-1}G^{-1}P^{-1}\). In particular they have the same values in the pivot matrix used for (14) before widening. If the two pivot columns are increased by \(\kappa=t'/(d\ell)\), the Gram matrix increases in the positive semidefinite order. Its inverse decreases in that order by whitening the original matrix and comparing the new eigenvalues with one. Each widened whitened squared length is therefore at most \(\kappa^2(333/1000)\le(1+2^{-43})^2(333/1000)<1/3\). This is the coefficient matrix actually used in the pivot-jitter integral.

The reduced basis of the saturated integral row lattice has \(A_1,A_2<43s/20\). Every nonzero column contributes at least one to \(A_1+A_2\) because its coordinates are integers. The number of active columns is therefore less than \(43s/10\). Invertible row changes and widening two existing columns preserve the set of active columns. Thus, in the widened matrix in (14), its positive whitened squared column lengths have sum two and
\[
 \sum_j c_j^2\ge \frac{4}{\#\{j:c_j>0\}}>\frac{40}{43s}
]
by Cauchy--Schwarz. The new density factor is at most \((6/\pi)\exp(-14/(215s))\). Its determinant is at least the pre-widening determinant, and the remaining factors in (14) are bounded by \((1+2^{-43})^3<1+2^{-41}\). The lower Machin sum in the scalar Fourier subsection exceeds \(314159/100000\) by clearing denominators. Since every \(s\le10443\), and \(e^x\ge1+x\) for \(x\ge0\), the constant multiplying the reciprocal covolume is less than
\[
 \frac{(600000/314159)(1+2^{-41})}{1+14/(215\cdot10443)}
 <\frac{190985}{100000}=C',
\]
where the last inequality follows by multiplying by the positive denominators. The resulting atom is at most \(C'/(w_*^2\operatorname{covol}(\mathcal R))\le C'/(\sqrt3 s_i w_*^2)<c_i/w_*^2\), contradicting the assumed atom. Amendment DensityCert checks the cutoff comparisons for every layer.

Index the 937 directions as \(h_0,\ldots,h_{936}\), in layer order. Write \(r=u\) for the search vector defined by these independent boxes and the displayed centering expression; it has no moment shifts. The public directions \(h_j\) are used solely in the independent polynomial perturbation of C7, only on the right ciphertext exponents. All prescribed completions cancel this perturbation regardless of \(\mu\). For ordinary coordinates \(\sum(v_i-\gamma_i)u_i\) is bounded above by half the sum of their \(w_i+1\). In a one-hot group its upper bound is \((1-1/B)(W+1)\), which is at most \(B(W+1)/2\). The honest decoder fixes three of the four zero-baseline tags to zero, so their total contribution is at most W+1, below their four-position allowance. Thus the honest vector keeps this same whole-coordinate upper bound after including all groups and tags. The uncentered honest integer \(u(v)\) is nonnegative and at most \(\sum_{i>0}(w_i+1)+W+2\), by the ceiling and floor in the sampler. This upper bound is at most
\[
 (N+140481\cdot1650102/1048576+55390\cdot2537681/1048576+23130\cdot3939784/1048576+9667\cdot6117972/1048576+4078\cdot9423307/1048576+1790\cdot15335900/1048576+773\cdot27084672/1048576+249\cdot40627008/1048576+130930\cdot109437625/1048576+5\cdot109437625/1048576)g+N+366495<H,
\]
since \(140481\cdot1650102/1048576+55390\cdot2537681/1048576+23130\cdot3939784/1048576+9667\cdot6117972/1048576+4078\cdot9423307/1048576+1790\cdot15335900/1048576+773\cdot27084672/1048576+249\cdot40627008/1048576+130930\cdot109437625/1048576+5\cdot109437625/1048576<14256275\) and \(366495<14256275\). Each individual box width is below \(q\), and the checked representative bound gives \(2H+1<q\). The sharper centered bound used by search_spread follows below.

### Lemma 4.5 for the bounded search sampler

For any stack \(\mathbf W\) define \(\operatorname{gp}(\mathbf W)=\max_y\Pr[\mathbf W r=y]\) on the actual sampled integer vector \(r=u\), reducing modulo \(q\) for the matrix application. If its row space has rank \(d\), choose \(d\) independent columns, including column zero when nonzero. Fix all nonpivot draws. First solve for each selected nonhomogeneous coordinate, which are independent and have probability at most \(1/g\) each. If column zero was selected, its fixed value determines the independent diamond once the nonhomogeneous coordinates are fixed. It contributes at most \(1/W\le1/g\). If column zero vanishes, it need not be fixed. Thus \(\operatorname{gp}(\mathbf W)\le g^{-d}\) for every stack. If its row space is spanned by exterior unit vectors \(e_i\), \(i\in[N]\), the output has exactly the fibers of the corresponding exterior coordinates because each linear map factors as an injective map following that projection. These exterior coordinates are independent uniforms of width \(g\), so every supported output has probability exactly \(g^{-d}\). This proves the equality clause also for the empty span. For every \(v\) in the row space, \(v^\top r\) is a fixed linear function of the stack output, so each stack fiber is contained in one fiber of \(v^\top r\); hence \(\operatorname{gp}(v^\top)\ge\operatorname{gp}(\mathbf W)\). This supplies the full rank inequality, equality clause, and row-space inequality for the sampler, independently of whether its input Boolean vectors pass the system.

For the ciphertext-specific comparison distribution write \(\operatorname{gp}_{\rm eff}(\mathbf W)=\max_y\Pr[\mathbf W t=y]\) for \(t=r+\sum_j\xi_j h_j\) in the equivalent experiment of C7. Averaging translates gives \(\operatorname{gp}_{\rm eff}\le\operatorname{gp}\). If any \(h_j\) has nonzero image, condition on the other shifts and \(r\): the output depends injectively on the remaining uniform scalar, and hence has mass at most \(1/q\). If all \(h_j\) vanish under the stack, the two output laws coincide. The joint box and Fourier proofs below bound this effective probability on rank-two and higher outputs. Neither the statement nor the proof of the preceding rank lemma uses this second distribution.

### Lemma 5.5 for every exterior Boolean input

For each fixed exterior Boolean vector with homogeneous coordinate one, fix \(b_1,b_2,b_4\) to zero, fill its deterministic completion for the seed, and use the first-source rule of n1 to select \(b_3\). This procedure is defined on all exterior assignments. Let \(c_v\) be the public center in search_spread. For either choice of \(b_3\) and every sampled integer vector \(r=u\), the centered form \(r(v)-c_v\) is bounded by \(H/2\). For the prescribed selector its RMS, over the encryption point and independent mask draws, is at most the declared spread for every fixed exterior vector and seed. The fixed alternate completion \(b_3=1\) has the separate bound \(g\sqrt{(R+4r_L^2)/(48d^2)}+2\). The root count in n1 and the expansion, moment calculation and rounding bound in search_spread establish these statements. Arbitrary ambient vectors and matrices still satisfy the following rank and mass estimates on the sampler before a witness is chosen. For an exterior witness, the polynomial perturbation cancels because all of its completion directions vanish, so the honest pairing uses precisely this unshifted scalar.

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
Indeed \( (6283/2000)^2(1-2/2^{184})/6>411/250\) and \( (6283/2000)^4/180>27/50\), by clearing denominators. The bounds \(6283/2000<\pi<22/7\) used here and below follow by integrating the alternating series bounds for \(1/(1+t^2)\) in \(\pi=16\arctan(1/5)-4\arctan(1/239)\). Explicitly, the lower expression is \(16(1/5-1/(3\cdot5^3)+1/(5\cdot5^5)-1/(7\cdot5^7))-4/239\) and the upper expression is \(16(1/5-1/(3\cdot5^3)+1/(5\cdot5^5))-4(1/239-1/(3\cdot239^3))\). Clearing denominators places the first above \(6283/2000\) and the second below \(22/7\). To derive the identity, the double-angle formula gives \(\tan(2\arctan(1/5))=5/12\) and \(\tan(4\arctan(1/5))=120/119\). The tangent of \(4\arctan(1/5)-\arctan(1/239)\) is one by the subtraction formula. The angle is positive and below \(4/5<\pi/2\), so it equals \(\pi/4\).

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

A Gaussian sum along any translated line of spacing \(h\) is at most \(1+C/(\delta h)\). Integrate the bound \(1+2R/h\) on the count in a radius-\(R\) interval across Gaussian level sets. In triangular basis coordinates apply this uniform bound to each successive line. The normalized sum is at most \(g^{-2}\delta^2\prod_i(1+C/(\delta h_i))\). If \(d_2\le2^{32}\), then \(h_3\ge q/2^{32}\), and \(h_i\ge h_3/3\) for \(i\ge3\). The last at most five factors contribute at most \((1+3\cdot2^{-61})^5<1+2^{-56}\). The first two factors multiplied by \(\delta^2\) contribute at most \(C^2/d_2+3\delta+\delta^2\). If \(d_2>2^{32}\), every product of \(j\) different lengths is at least \((4/5)^{j(k-j)}d_j\), by comparing the \(r\)-th chosen index to \(r\). Each pair product is above \(d_2/10\), and each product for \(j\ge3\) is above \(d_j/15\). Expanding the product multiplied by \(\delta^2\), the pair contribution is at most \(210/2^{32}\), the terms of degree \(j\ge3\) sum to at most \(128\cdot15/g\) because \(\delta^{2-j}/d_j\le g^{2-j}\), and the remaining terms are at most \(30\delta+\delta^2\) because \(h_i\ge (4/5)^6\). With \(g>2^{92}\) and \(C<1/2\), the former tail factors have \(C/(\delta h_i)<3\cdot2^{-61}\). Using \(\delta<2^{-155}\), the excess over \(C^2/d_2\) in the first case is below \(10^{-7}\) by expansion of the displayed bounds. In the second case \(210/2^{32}+1920/2^{92}+30\cdot2^{-155}+2^{-310}<10^{-7}\). Both cases give a main bound at most \(g^{-2}(\pi/(cD_k)+10^{-7})\). Add the tail and use \(\pi<22/7\). The resulting upper bound on \(g^2\) times the normalized moment is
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

The nonhomogeneous and nontag coordinates form consecutive blocks \(0,\ldots,9\), where zero means the exterior. The width on block \(i\) is \(w_i\), with \(w_0=g\) and \(w_i=W_i\) otherwise. For a row whose components vanish on all blocks above \(i<9\), its restriction to block \(i\) annihilates the next table. Indeed its evaluations on the next table's directions have contributions only from block \(i\), because both the homogeneous coefficient and the restriction to its completion block vanish. Thus the conditional scalar and rank-two bounds on block \(i\) are
\[
 F_i=1382/(1000w_i\sqrt{2s_i}),\qquad c_i/w_i^2,
 \qquad (s_i)=(10443,4217,1783,739,306,130,50,18,8),\qquad (c_i)=(9181609,22737381,53776520,129617541,312560344,741524609,1963981991,6125846732,13783155146)/10^{11} .
\]
For the final block the width is \(W\). A nonzero scalar row on that block has conditional atom at most \(1/W\) by fixing all but one active draw. A rank-two output has atom at most \(1/W^2\) by fixing all but two draws on independent active columns. These two estimates do not require any final parity directions. Write \(d=1048576\) and \(r_i=d w_i/g\) for \(i=0,\ldots,9\). Amendment DensityCert checks \(2\cdot10^6 s_i r_i^2>1382^2r_L^2\), so \(F_i<1/W\). It also checks \(c_0r_i^2\ge c_i d^2\) and \(c_0r_L^2>d^2\). Thus \(c_i/w_i^2\le c_0/g^2=\theta_c\) and \(1/W^2<\theta_c\).

A nonzero homogeneous-zero scalar row that uses a tag column has atom at most \(1/W\). If it uses no tag, condition on all draws below its highest active block and apply the corresponding scalar estimate. Thus the same bound holds for any nonzero homogeneous-zero scalar annihilator. For a rank-two output with nonzero homogeneous column, project away that column. The projected scalar has atom at most \(1/W\); for fixed nonhomogeneous draws the second equation fixes at most one value of the independent diamond, giving atom at most \(1/W^2\). If the homogeneous column is zero but some tag column is nonzero, project away that tag and fix its draw after the same projected bound. These cases cost at most \(\theta_c\).

When the homogeneous and tag columns vanish, take the largest active block. If that block has rank two, condition on the preceding draws and use its conditional rank-two bound. If it has rank one, one scalar projection kills that line. Its nonzero row is supported on earlier draws and has atom at most \(1/W\), by the scalar conclusion. After conditioning on those draws, the other equation uses the active block and has atom at most \(1/W\) by the corresponding scalar bound. The product is at most \(1/W^2<\theta_c\). Fibers of even higher rank are contained in a two-output fiber along any two independent outputs. This proves the global cutoff for the effective sampler.

### Universal heavy classification for the bounded search sampler

Use \(\theta=3/(4g)\) in the bounded sampler. Rank at least two gives \(\operatorname{gp}\le g^{-2}<\theta\) by the unrestricted rank lemma. For a rank-one space take a generator \(v\). A nonzero homogeneous coefficient gives mass at most \(1/W\) by conditioning on all nonhomogeneous draws and fixing the diamond. If the homogeneous coefficient is zero and a widened coordinate appears, conditioning on other coordinates gives mass at most \(1/W_1\) since this is the smallest widened width. Both are below \(\theta\) by the chosen widths. Hence a heavy generator is supported only on exterior coordinates.

If four or more exterior coefficients are nonzero, Fourier inversion and Hölder with four factors give mass at most \(F_4\). To evaluate this bound, the sum of two independent uniform variables on \(\{0,\ldots,g-1\}\) has counts \(1,2,\ldots,g-1,g,g-1,\ldots,1\). Their absolute differences are less than \(q\). Thus \(g^4 F_4=g^2+2\sum_{i=1}^{g-1} i^2=(2g^3+g)/3\), using the finite sum of squares, which follows by telescoping \((i+1)^3-i^3=3i^2+3i+1\). It follows that \(F_4\le3/(4g)\) because \(g\ge2\). A heavy generator has support at most three.

For any pair in that support divide the two coefficients by the first and call the ratio \(\alpha\ne0\). Conditioning on the other exterior coordinates shows that some equation \(x+\alpha y=z\) on two width-\(g\) consecutive boxes has more than \(3g/4\) solutions, since otherwise no atom exceeds \(\theta\). The selected \(x\) values and the selected \(y\) values are both sets of that many distinct integers in intervals of length \(g\), because either coordinate determines the other. Each set contains adjacent integers: a subset with no adjacent members has size at most \(g/2\) since \(g\) is even. Adjacency of \(y\) implies that the signed representative of \(\alpha\) has magnitude at most \(g-1\), by subtracting the two solutions. Adjacency of \(x\) gives the same bound on the signed representative of \(\alpha^{-1}\). Their integer product is congruent to one modulo \(q\) and has magnitude at most \((g-1)^2<q-1\) by \(g<2^{98}\), \(q>2^{253}\). Thus the product is one as an integer, so \(\alpha=\pm1\). Normalize by one nonzero coefficient. It follows that a heavy line has a generator \(x\) with at most three nonzero entries, all exterior and equal to \(+1\) or \(-1\). Its Euclidean norm is at most \(\sqrt3<2\). For effective atoms, averaging translations shows that heavy implies this same bounded-sampler classification. Expansion along \(1,T\) preserves fiber probabilities for both masks, as proved in msis_bound, so it gives the same rank and existence statement for every relative stack.

## Amendment search_spread

Set \(\sigma_+=g\sqrt{(4034067925462926630+1)/(48\cdot1048576^2)}+2\) and use this value as the declared spread.
For the centered anchor with completed Boolean vector \(v\), let \(\mu_i=(w_i+3)/2\), \(\mu_\diamond=(W+3)/2\), and subtract the public integer
\[
 c_v=\left\lfloor A_0+\mu_\diamond+
               \sum_{i>0}(v_i-\gamma_i)\mu_i\right\rfloor.
\]
For every prescribed decoding completion \(v\) of an exterior Boolean input with \(v_0=1\) and \(b_1=b_2=b_4=0\), the centered integer \(X=u(v)-c_v\) is the sum of centered independent box draws with coefficients \(v_i-\gamma_i\), the centered diamond with coefficient one, and a rounding correction of absolute value less than \(2\). On the ordinary branch \(b_3=0\), its variance before rounding is bounded by
\[
 \frac{g^2}{48}\bigl(N+140481\cdot2722836610404/1099511627776+55390\cdot6439824857761/1099511627776+23130\cdot15521897966656/1099511627776+9667\cdot37429581392784/1099511627776+4078\cdot88798714816249/1099511627776+1790\cdot235189828810000/1099511627776+773\cdot733579457347584/1099511627776+249\cdot1650553779032064/1099511627776+4\cdot11976593765640625/1099511627776+1\cdot47523890564063001/1099511627776+249\cdot766502001001/1099511627776+1\cdot46180161878490000/1099511627776+54\cdot15836818202500/1099511627776+1\cdot47902707659064384/1099511627776+26124\cdot70190884/1099511627776+1\cdot47902707659064384/1099511627776+26124\cdot70190884/1099511627776+1\cdot47902707659064384/1099511627776+26124\cdot70190884/1099511627776+1\cdot47902707659064384/1099511627776+26124\cdot70190884/1099511627776+1\cdot47902707659064384/1099511627776+26124\cdot70190884/1099511627776\bigr)
     =\frac{g^2}{48}(N+140481\cdot2722836610404/1099511627776+55390\cdot6439824857761/1099511627776+23130\cdot15521897966656/1099511627776+9667\cdot37429581392784/1099511627776+4078\cdot88798714816249/1099511627776+1790\cdot235189828810000/1099511627776+773\cdot733579457347584/1099511627776+249\cdot1650553779032064/1099511627776+4\cdot11976593765640625/1099511627776+1\cdot47523890564063001/1099511627776+249\cdot766502001001/1099511627776+1\cdot46180161878490000/1099511627776+54\cdot15836818202500/1099511627776+1\cdot47902707659064384/1099511627776+26124\cdot70190884/1099511627776+1\cdot47902707659064384/1099511627776+26124\cdot70190884/1099511627776+1\cdot47902707659064384/1099511627776+26124\cdot70190884/1099511627776+1\cdot47902707659064384/1099511627776+26124\cdot70190884/1099511627776+1\cdot47902707659064384/1099511627776+26124\cdot70190884/1099511627776)
\]
by the uniform interval variance \((w^2-1)/12\). Each group contributes one effective width numerator \(2(1-1/B)r_L\) and \(B-1\) copies of \(2r_L/B\). The ordinary positions retain their old width numerators and all tags contribute zero on this branch. Rounding the sample center and the public mean contributes
\[
 \left(\sum_i\gamma_i u_i-\left\lfloor\sum_i\gamma_i u_i\right\rfloor\right)
 +\left(A_0+\mu_\diamond+\sum_i(v_i-\gamma_i)\mu_i-c_v\right),
\]
with both terms in \([0,1)\). On the rare branch \(b_3=1\) the additional independent centered tag contributes variance at most \(g^2(4r_L^2)/(48d^2)\). For the fixed seed and exterior input, the variance of the pre-rounding sum, averaging over branch selection and the masks, is at most \(g^2(R+\varepsilon 4r_L^2)/(48d^2)\). The conditional means of the pre-rounding sums are both zero. The guard gives \(\varepsilon 4r_L^2<1\). The triangle inequality in mean square now bounds the root mean square of \(X\) by \(\sigma_+\), also after averaging over the seed. Deterministically it is at most \(\sum_{i>0}(w_i-1)/4+(W-1)/2+2<H/2\) because the sum of absolute coefficients in a group is \(2(1-1/B)\le B/2\) and the sum across the four tags is at most one and the representative limit in Bsearch exceeds \(\sum_{i>0}(w_i+1)+W+2\). In fact \(H>\sum_{i>0}w_i+W+N+366495\) by the displayed weighted-width bound, and \(N>4\). Condition on the seed, the completed input and the first-source values used to select the decoding branch. The integer box and diamond draws retain their independent laws under this conditioning. The completed witness cancels every public moment shift, so this is the actual centered log in the group.

### Quantitative comparison with the Gaussian law

On the ordinary branch \(b_3=0\), smooth the centered log before rounding by adding an independent centered continuous uniform of width one to each discrete box or diamond before its signed coefficient. Conditional on the discrete draws, the jitter has mean zero. Each smoothed draw is uniform on the continuous interval of its original width. Let \(\sigma_0^2=g^2(N+140481\cdot2722836610404/1099511627776+55390\cdot6439824857761/1099511627776+23130\cdot15521897966656/1099511627776+9667\cdot37429581392784/1099511627776+4078\cdot88798714816249/1099511627776+1790\cdot235189828810000/1099511627776+773\cdot733579457347584/1099511627776+249\cdot1650553779032064/1099511627776+4\cdot11976593765640625/1099511627776+1\cdot47523890564063001/1099511627776+249\cdot766502001001/1099511627776+1\cdot46180161878490000/1099511627776+54\cdot15836818202500/1099511627776+1\cdot47902707659064384/1099511627776+26124\cdot70190884/1099511627776+1\cdot47902707659064384/1099511627776+26124\cdot70190884/1099511627776+1\cdot47902707659064384/1099511627776+26124\cdot70190884/1099511627776+1\cdot47902707659064384/1099511627776+26124\cdot70190884/1099511627776+1\cdot47902707659064384/1099511627776+26124\cdot70190884/1099511627776)/48\) be the variance of the result. The ordinary coefficients count the corresponding binary draws. All four tags have zero coefficient on this branch. The displayed last terms count the one-hot selected and unselected coefficients separately. The diamond contributes four times the variance of a final-width binary position centered at one half. The variance weight at denominator \(1099511627776\) has numerator \(4034067925462926630\), between \(48\cdot276^2\cdot1099511627776\) and \(48\cdot277^2\cdot1099511627776\). Thus \(276g<\sigma_0\le\sigma_+-2<277g\) because \(R+1<48d^2\cdot277^2\) by direct comparison. Moreover \((\sigma_+-2)/\sigma_0=\sqrt{1+1/R}\le1+1/(2R)\), so \(\sigma_+/\sigma_0\le1+1/(2R)+2/\sigma_0<1+1/200000\) by \(R>2^{61}\) and \(\sigma_0>2^{99}\).

Divide the smoothed centered sum by \(\sigma_0\) to obtain \(Y\), with \(\sum_i a_i^2=3\) for its independent normalized uniform half-widths. Since \(276g<\sigma_0\) by squaring its formula, the diamond has half-width at most \(109437625/(2097152\cdot276)\le219/1000\), and every other draw has half-width at most this value because \(|v_i-\gamma_i|\le1\) and \(w_i\le W\). All \(N\) exterior draws have half-width \(a_e=g/(4\sigma_0)\) with \(1/1108<a_e<1/1104\).

Write \(\psi(t)=\mathbb E\cos(tY)=\prod_i\sin(a_i t)/(a_i t)\), using symmetry and independence. For \(0\le t\le12\), every \(a_i t\le657/250\). For \(u=y^2/6\le7/6\), the alternating sine series gives
\[
 \frac{\sin y}{y}\ge1-u+(3/10)u^2-(3/70)u^3\ge(1-u/2)^2.
\]
The last comparison uses \(3/10-(3/70)(7/6)=1/4\). The sine-series remainder after the sixth-order term is nonnegative: its terms from degree eight onward alternate, decrease to zero in absolute value, and start positive. For \(0\le z\le3/5\), the derivative of \(\log(1-z)+z+z^2\) is \(z(1-2z)/(1-z)\). It is nonnegative up to \(1/2\) and nonpositive thereafter, so the minimum is at one of the two endpoints. At zero its value is zero. At \(3/5\) its value is \(24/25-\log(5/2)>0\), since the first four exponential-series terms at \(24/25\) already exceed \(5/2\). Thus \(\log(1-z)\ge-z-z^2\) throughout this range. Apply it to \(z=u/2\) to obtain \(\log(\sin y/y)\ge-y^2/6-y^4/72\). Together with the scalar Fourier upper sine bound proved above this yields
\[
 e^{-t^2/2-t^4/6200}\le\psi(t)\le e^{-t^2/2}.
\]
Indeed \(\sum_i a_i^4/72=[N+140481(1650102/1048576)^4+55390(2537681/1048576)^4+23130(3939784/1048576)^4+9667(6117972/1048576)^4+4078(9423307/1048576)^4+1790(15335900/1048576)^4+773(27084672/1048576)^4+249(40627008/1048576)^4+16(109437625/1048576)^4+1(217999749/1048576)^4+249(875501/1048576)^4+1(214895700/1048576)^4+54(3979550/1048576)^4+1(218866872/1048576)^4+26124(8378/1048576)^4+1(218866872/1048576)^4+26124(8378/1048576)^4+1(218866872/1048576)^4+26124(8378/1048576)^4+1(218866872/1048576)^4+26124(8378/1048576)^4+1(218866872/1048576)^4+26124(8378/1048576)^4]g^4/(72\cdot256\sigma_0^4)<1/6200\). Consequently \(|\psi(t)-e^{-t^2/2}|\le(t^4/6200)e^{-t^2/2}\) on this interval. Put \(a_1=(1650102/1048576)a_e\) and \(a_2=(2537681/1048576)a_e\) for the first two ordinary completion blocks. We have \(a_e<a_1<a_2<6a_e\) and \(12<\pi/a_2\), using \(a_e<1/(4\cdot276)\). For \(12<t\le\pi/a_2\), all three retained numerator arguments are at most \(\pi\), and their factors give
\[
 \exp(-(Na_e^2+140481a_1^2+55390a_2^2)t^2/6)\le\exp(-t^2/10)
\]
by the C7 comparison with \(a_e>1/1108\). From \(\pi/a_2\) to \(\pi/a_1\), each second-completion factor is at most \(1/\pi\), giving integral at most \(\pi^{1-55390}/a_e\). From \(\pi/a_1\) to \(\pi/a_e\), each first-completion factor is at most \(1/\pi\), giving integral at most \(\pi^{1-140481}/a_e\). Beyond \(\pi/a_e\), integrating the exterior bound \((a_e t)^{-N}\) gives \(\pi^{1-N}/(a_e(N-1))\). The three latter bounds sum to less than \(10^{-30}\), since \(1/a_e<1108\), \(\pi>2\), and \(N,140481,55390>200\).
The first tail and the Gaussian tail together integrate to at most \(2e^{-144/10}/(12/10)<5\cdot10^{-6}\), since \(t^2/10\ge(12/10)t\) for \(t\ge12\) and \(e>5/2\) gives \(2(2/5)^{14}/(12/10)<5\cdot10^{-6}\). For tails weighted by \(1/t^2\) the same upper bounds hold. On the interior, \(\sqrt{\pi/2}<63/50\) and Gaussian integration by parts give the unweighted and weighted bounds \(3(63/50)/6200\) and \((63/50)/6200\). Adding \(5\cdot10^{-6}+10^{-30}\) leaves them below \(1/1600\) and \(1/4800\), respectively. Hence
\[
 \int_0^\infty|\psi(t)-e^{-t^2/2}|\,dt<1/1600,\qquad
 \int_0^\infty \frac{|\psi(t)-e^{-t^2/2}|}{t^2}\,dt<1/4800.
\]

Let \(Z\) be standard normal. For any continuous compactly supported \(h\), the first integral implies
\[
 |\mathbb E h(Y)-\mathbb E h(Z)| \le \frac{1}{1600\pi}\int_{\mathbb R}|h(x)|\,dx .
\]
To see this without any inversion assumptions on \(h\), add independent normal noise of standard deviation \(\epsilon>0\) to each law. The smoothed density is the expectation of the translated Gaussian density, whose Fourier integral converges absolutely. Interchanging expectation with that integral gives the density difference bounded uniformly by \((1/\pi)\int_0^\infty|\psi(t)-e^{-t^2/2}|\,dt\), since the smoothing multiplies by \(e^{-\epsilon^2 t^2/2}\). Dominated convergence against the bounded continuous \(h\) as \(\epsilon\) tends to zero gives the inequality. The standard normal transform used here follows by differentiating its integral in \(t\) and integrating by parts to obtain derivative \(-t\) times the transform, with initial value one.

For the absolute mean, \(\int_0^\infty(1-\cos(tx))\,dt/t^2=C|x|\) by substitution, with \(C\) finite and positive. Taking a standard normal input and interchanging nonnegative integrals gives \(C\sqrt{2/\pi}=\int_0^\infty(1-e^{-t^2/2})dt/t^2=\sqrt{\pi/2}\), the second equality by integration by parts. Thus \(C=\pi/2\), and the second comparison integral implies \(|\mathbb E|Y|-\sqrt{2/\pi}|<2/(4800\pi)\). The bounds on \(\pi\) in the scalar Fourier section give
\[
 7977/10000<\sqrt{2/\pi}<7981/10000,
\]
by squaring and clearing denominators. The resulting upper bound on \(\mathbb E|Y|\) is \(7981/10000+2/(4800\pi)\). Jensen applied conditionally on the discrete draws and the less-than-two rounding correction bound \(\mathbb E|X|\) by \(\sigma_0(7981/10000+2/(4800\pi))+2\). Using \(\pi>3\) and \(\sigma_0>276g>2^{99}\), this is at most \((7983/10000)\sigma_+\).

### Midpoint traversal for the anchor

Put $A_*=131/100$, $a=\sqrt{A_*\sigma_+}$, and $b=\lceil a\rceil+1$. Use babies $iP$ for $0\le i\le b+1$. From ordinal zero alternate giant centers $2bi$ and $-2(b+1)i$, positive first at each $i$. Giant center $c$ records the sign class of $Q-cP$. For positive centers use cells of offsets $[-b,b-1]$, for negative centers use $[-b-1,b]$, and for the zero center use $[-b-1,b-1]$. These cells partition the integers, have maximum residual $b+1$, and assign ordinal at most $|X|/b+2$. A baby and a giant give $c\pm i$, and two giants at distinct centers can give the midpoint. Full verification and bounds are given below. Retain the giant cells meeting $[-\lceil H/2\rceil,\lceil H/2\rceil]$, which contains the anchor by the deterministic bound \(|X|<H/2\) proved above. The exact entry and match ranges are verified in the native ledger below. Write $r_s=43/40$, $U_s=1/r_s=40/43$, and $h(u)=\min(r_su,1)$ for $u\ge0$. Schedule baby $i$ at time $\min(i/b,1)/r_s$ and giant $j$ at time $j/b$, preferring babies on ties. Both extra baby indices are placed at $U_s$. Keep the giant table until the baby list ends, with both comparison types active before that point.

Count only primary insertions here. Fix the full scheduled prefix and outward tail with no stopping. Let $C_0(X)$ be the position by which both entries of the nearest ordinary cell match for target $X$ have been inserted. The actual primary traversal is a prefix of this list, and finishes by $C_0(X)$, because it verifies that match on arrival. A verified earlier match makes its prefix shorter. Comparisons and adaptive work are charged independently below.

For the selected ordinary center let \(I\) be the absolute residual, \(J\) the ordinal, \(x=\min(I/b,1)\), \(u=J/b\), \(v=\max(u,x/r_s)\), and \(H(x,u)=h(v)+v\). Both entries arrive by \(v\), giving \(C_0\le bH+18\) including floors and the extra babies. \(H\) is increasing and 2-Lipschitz in \(x\), with nonconstant slope \(1+1/r_s\). Condition on selector and ordinary draws: the independent diamond gives a uniform interval of \(W\) integers. In a full center cell the signed residual is uniform on \(-m,\ldots,m-1\) with \(m=b\) or \(b+1\). Its absolute value is dominated by \(mU+1\) for uniform \(U\in[0,1]\), since the discrete CDF at \(y\in[0,m)\) is \((2\lfloor y\rfloor+1)/(2m)\ge\max(0,(y-1)/m)\). Then \(x\) is dominated by \(\min(1,U+2/b)\); the full-cell conditional mean of this same \(C_0\) is at most \(bf(u)+22\), \(f(u)=\int_0^1 H(x,u)\,dx\).

At most four cells are incomplete, at zero or the uniform interval ends, with probability at most $4(2b+2)/W$. If the planned hit is at or before baby table fill, $C_0$ is at most $3b$ including endpoint indices (as $U_s<1$ and $b>2^{48}$). After fill the bound with $f(u)=1+u$ holds pointwise. The excess at the incomplete cells is therefore at most $24b(b+1)/W<3000$ since $a^2/W<15$, $b\le a+2$ and $W>2^{96}$.

For a complete cell define \(f(u)=\int_0^1 H(x,u)\,dx\). For \(u\le U_s\), split at \(x=r_su\). Below this split \(H=(1+r_s)u\); above it \(H=(1+1/r_s)x\). Hence
\[
 f(u)=(1+r_s)r_su^2+(1+1/r_s)(1-r_s^2u^2)/2
=(1+1/r_s)/2+r_s(1+r_s)u^2/2.
\]
For \(u\ge U_s\), \(v=u\) for all \(x\) and \(f(u)=1+u\). Both pieces give \(1+1/r_s\) at the join. It is increasing and $(1+r_s)$-Lipschitz. The nearest-center bound $J\le |X|/b+2$ gives $bf(J/b)\le bf(|X|/a^2)+2(1+r_s)$ since $b\ge a$. The bound $f(u)\le2+u$ and $\mathbb E|X|\le\sigma_+$ give $\mathbb E f(|X|/a^2)<3$. Replacing the exterior $b$ by $a$ costs at most six, and replacing $X$ by the centered sum $S$ costs less than one by $|X-S|<2^{18}$ for the centered, smoothed sum \(S=\sigma_0Y\); multiplying its normalized difference by \(a(1+r_s)/a^2\) is smaller than one and the Lipschitz bound. The total absolute change from replacing \(X\) by the smoothed \(S\) is at most \(2+(N+366488+4)/4+1/2<2^{18}\), since the total absolute coefficient in each one-hot group is at most half its number of positions, the other ordinary coefficients have magnitude \(1/2\), and the diamond has coefficient one. All the additive allowances so far are below 4096.

For every \(v\ge0\), the identity \((|x|-v)_+=(|x-v|+|x+v|)/2-v\) and the absolute-moment cosine integral bound the difference of its expectations under \(Y\) and a standard normal \(G\) by \(2/(4800\pi)<1/7000\). Indeed shifting by \(v\) multiplies the symmetric characteristic functions by a cosine of magnitude at most one in that identity. Since \(\sigma_0\le\sigma_+\), \(f(|S|/a^2)\le f(|Y|/A_*)\). Integrating the explicitly piecewise derivative of \(f\) gives
\[
 f(u)-f(0)=\int (u-v)_+\left[r_s(1+r_s){\bf 1}_{[0,U_s]}(v)\,dv-r_s\,\delta_{U_s}(dv)\right].
\]
The total variation is \(1+2r_s\); taking \(u=|Y|/A_*\) or \(|G|/A_*\) shows that the Gaussian replacement adds at most \((1+2r_s)/(7000 A_*)\).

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
       +\frac{1+2r_s}{7000 A_*}\right)
 <\frac{16795}{10000}.
\]
This last rational comparison is by cross multiplication.

The ordinary schedule therefore has expected primary count below \((168/100)\sqrt{\sigma_+}+4096\). Any earlier verified midpoint match only shortens this time. The pointwise auxiliary traversal and the native arithmetic costs are given next.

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

The index bounds for all streams are below \(2^{72}\). For the anchor the unconditional bound \(|X|<H/2\) gives at most \(b+3\) babies and at most \(U_s b+5+|X|/b\) giants through its ordinary match. Here \(H<2^{120}\), since \(N+B_{\mathrm{add}}=14647968<2^{24}\) and \((2^{24}-1)(2^{96}+1)<2^{120}\), \(2^{48}<b<2^{54}\). For the anchor, only a center whose cell intersects the closed integer interval of radius \(R_{\rm cap}=\lceil H/2\rceil\) is retained. Every point of its cell lies within \(b+1\) of that center. Thus every retained center \(c\) satisfies \(|c|\le R_{\rm cap}+b+1\), for both signed streams and independently of their interleaving. Adding or subtracting any baby index gives absolute value at most \(R_{\rm cap}+2b+2<H\). Indeed \(R_{\rm cap}\le H/2+1/2\), \(2b+3\le b^2<400g\) since \(b>2^{48}\), and \(H>Ng\) with \(N>800\). For a baby and giant match the equality modulo \(q\) implies \(X=c\pm i\) over the integers because \(|X-(c\pm i)|<2H<q\). Any same-sign equality of two giant entries would require \(c-c'=0\bmod q\), hence \(c=c'\) since \(|c-c'|<2H\); the algorithm only tests distinct centers. An opposite-sign equality gives \(2X=c+c'\bmod q\). Here \(|2X-c-c'|<3H<q\), using the displayed binary upper bound on \(H\) and \(q>2^{253}\). Hence this is integer equality, in particular the midpoint is integral and is the unique bounded target. The existence of the ordinary match was proved with the nearest cell and does not require an earlier giant-to-giant match.

For fixed ciphertext and witness the planned signed classes through the ordinary matches do not depend on \(L\). Each eligible unequal-class pair in those prefixes has distinct symmetrized elements, so its projection difference is uniform over \(\mathbb F_p\). Its equality probability is exactly \(1/p\), because a uniform linear form evaluated on a nonzero vector is uniform. Every actual false replay comes from one of these planned pairs. The expectation of their number for the one log is at most \(2^{144}/p\) by summing over pairs. A replay uses at most two 254-bit binary powers, two multiplications by the starts and one \(p^6\) matrix, so costs less than \(2^{22}\) base-field products using the 1872-product native bound below. Thus all false replays together cost less than one base-field product in expectation. The bound is unconditional because it holds for every fixed ciphertext and witness. It also bounds the number of false replay group multiplications in expectation by one.

Include a fixed allowance of \(10000\) ordinary native products per log for setup and the one terminal exact comparison. There are three progression states (one baby and two signed giant strides), each with at most 12 initial exact native values. Computing three strides needs at most \(3\cdot508\) ordinary products and the initial values at most 36. To form one stride polynomial, apply at most eleven Frobenius maps of at most 144 base products and multiply twelve linear factors successively, at most \(1+\cdots+12=78\) native products even charging multiplication by one. Symmetrization and the linear form of each initial value take a fixed \(p^6\) map and at most twelve base products, plus one multiplication by one half per native coordinate. The terminal comparison needs two powers and at most one further 254-bit power to verify the signed result, with at most ten extra native operations. Counting each linear map conservatively as one 1872-product allowance, and charging twelve further such allowances per initial value for its remaining scalar work, the total is less than \(10000\). The earlier ledger includes this allowance at the full native extension cost. Abstract group oracle names retain the protected authorization, and neither the table keys nor the replay modify the encryption experiment.

For the pointwise search bound, run a second ordinary traversal alongside the signed table. At widths \(b=1,2,4,\ldots\) construct the baby table of length \(b\) and scan the giants with stride \(b\) in the interval \(-b\le j\le b\), using exact full group equality. The intervals \(jb+[0,b-1]\) cover all \(|X|\le b^2\). Compute both signed strides by repeated addition of \(P\) or \(-P\), and precompute the latter by ordinary exponentiation. Only accept a match whose integer lies in \([-H,H]\), which by \(2H+1<q\) guarantees correctness. Each stage uses \(O(b)\) ordinary group multiplications and table actions. The first covering stage occurs at \(b\le2\sqrt{|X|+1}\), and the sum of earlier widths is smaller than that \(b\). This traversal thus has pointwise cost \(O(\sqrt{|X|+1})\) plus a fixed initialization.

Maintain the second traversal every ten million primary primitive actions. Count one primitive action for each primary candidate insertion and one for each replay group multiplication, splitting every exponentiation into its constituent multiplications. Give the second traversal two individual actions initially and two after each block, stopping both when either finds the exact result. Its own register operations and lookups use no field products, and every group multiplication is counted as one action at the full 1872-product upper bound. Since the auxiliary full-key traversal finishes after \(O(\sqrt{|X|+1})\) primitive actions, the schedule bounds the number of group operations of the union by the same order even when the primary projection creates arbitrarily many collisions. Setup and the one verified terminal match have the independent fixed allowance above.

Let \(T\) be the planned ordinary candidate count before verification and \(F\) the number of full group multiplications in false replays, ignoring any earlier stop by the auxiliary traversal. By the native bound \(\mathbb E F<1\) and the expected total of all false replay field products is less than one. The auxiliary schedule uses at most \(2+2(T+F)/10^7\) group multiplications. Hence the expected field cost per log, apart from the fixed setup and terminal allowance, is at most
\[
 6(1+624/10^7)\mathbb E T+3745+3744/10^7 .
\]
On the ordinary branch the planned count obeys \(\mathbb E[T\mid b_3=0]\le(168/100)\sqrt{\sigma_+}+4096\). For the rare branch run just the full-key width-doubling traversal above. Its width at its last stage is at most \(2^{60}\) since \(|X|<H/2<2^{119}\). A stage at width \(b\) uses at most \(8b+2048\) exact target products, allowing construction of the two strides, both tables, one terminal verification and initialization. Summing powers of two through \(2^{60}\) gives fewer than \(2^{65}\) products, so the branch takes fewer than \(2^{76}\) base-field products at the native upper bound of 1872 products. Its expected contribution is less than one base-field product by the selector probability. The ordinary-branch upper bound with the indicated native replay and auxiliary allowances, plus one, is below \(6(37/20)\sqrt{\sigma_+}\), since \(\sqrt{\sigma_+}>2^{48}\). Each main candidate retains the six-field-product tariff. Both branches have the pointwise full-key group bound.

The fixed setup and terminal check fit the \(10000\)-operation native allowance above. For each of the two modes there are at most \(J+J_0+J_1+2\) target operations to accumulate and subtract its corrections. The search input uses at most two 508-multiplication target powers and two subtractions. The final correction needs one further target subtraction. Allow twelve 508-product inversions, including conversions for the mode bases, and the stated 10000 native setup allowance. Thus a bound on the ordinary native count is
\[
 2(J+J_0+J_1+2)+2\cdot508+2+1+12\cdot508+10000\le 42000<80000.
\]
Each such product costs at most 1872 base products, so the scalar ledger reserves \(149760000\) for this native work. The two mode preparations use at most \(3045784920\) products as counted in n1. The completion is bounded by \(1000000\) products as in C5. Allow \(6000000\) base products for fixed basis maps and \(1000000\) for the final unbatched G2 power. For addition of distinct noninverse points use slope \((y'-y)/(x'-x)\), for doubling use \(3x^2/(2y)\), and compute \(x''=s^2-x-x'\), \(y''=s(x-x'')-y\). Identity and opposite-point cases need no inversion. There are at most six quadratic-extension products or squares at four base products each. The quadratic-extension inverse uses a conjugate, norm and two products with the inverse norm, at most eight further products and one 362-product base inverse. All 508 steps therefore cost at most \(508(24+8+362)<1000000\). The sum of the preceding product bounds is \(3203544920<3342000000\le632000000+m\). The separate signed traversal is paid at the protected six-product rate above.

### Target group arithmetic in the scalar ledger

Use the native degree-twelve field of the unchanged target group and fix a public basis \(e_0,\ldots,e_{11}\) over its native base field. The constants \(c_{a b j}\) are the actual coordinates specified by \(e_a e_b=\sum_{j=0}^{11} c_{a b j}e_j\). They are stored once for the fixed field. Given variable coordinates \((u_a)\) and \((v_b)\), form all 144 products \(p_{a b}=u_a v_b\); for each output coordinate accumulate \(\sum_{a,b}c_{a b j}p_{a b}\). There are at most \(144+12\cdot144=1872\) scalar products, with additions and signs as indicated, and the result is the exact product in the native field. The target group uses this multiplication in the native field. A change from any fixed output basis of the native pairing to this basis is a fixed 12-by-12 linear map and takes at most 144 scalar products. A group inverse is exponentiation to \(q-1\) using at most 508 of the just-described products since \(q<2^{254}\). These are the actual auxiliary and finalized arithmetic operations. The protected tariff for each ordinary signed candidate is still six products, without a revised unit or native batching.

The conversion allowance outside the full search line includes one map per executed pairing, plus up to twenty maps for the protected target slot, fixed bases and final output. The number of pairings is at most \(2(J+J_0+J_1)+4\) by its amendment. With \(J\le11953\) and \(J_0+J_1\le80\), this is fewer than \(39{,}000\) maps and costs less than \(6\cdot10^6\) base products. The main and auxiliary tables share this basis from their fixed initial group inputs. There are no per-candidate basis conversions. This extra bound plus the displayed scalar preparation, completion work and ordinary target counts still fits \(632000000+m\) on every run outside the full search.

### Complete bounded-search efficiency

With an honest ciphertext and a valid witness the bounded search returns the one centered integer \(X\) defined above. The auxiliary traversal bounds its total group work pointwise by \(O(\sqrt{|X|+1}+\log q)\). The added \(\log q\) covers fixed powers and verification and is constant on the protected field. Its RMS is at most \(\sigma_+\) by the explicit variance and rounding estimate. The expected candidate work, fixed setup, and source and pairing charges are bounded by the stated ledgers at the protected six-product tariff and \(37/20\) factor. This proves the search guarantee for the one-log decoder.

## Amendment Ncmp

Retain \(\theta=3/(4g)\) for the universal Euclidean heavy-stack result. For the actual monitor set \(\theta_c=9181609/(100000000000g^2)\) and \(\delta_s=2^{-101}\). Use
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

After initialization a guess-free comparison that depends on effective-mask values can only arise in the target group. At the \(j\)-th call its new result can be compared against at most \(L+j-1\) earlier received or result entries and the target. It can also be compared against a pure guessed variable. At most one pure guess can give a guess-free difference, since if two could, subtracting the differences gives the difference of two distinct independent guess variables. Thus there are at most \(L+j+1\) such charged comparisons for call \(j\). The sum is \(QL+Q(Q+3)/2\le(u/2)L+u(u+2)/8\) since \(u/2=Q+1\), with difference \(L+1\). For each guess-free formally different expression, if it is a fixed-effective-mask identity with guessing probability at most \(\theta_c\), that case occurs with probability at most \(9181609/(100000000000g^2)\) on the effective-mask law. A fixed-effective-mask identity with greater fiber mass is good. Its mark kernel and classification use the ordinary space \(V\), and its search fiber determines the mass. The extractor handles these good marks. Off any fixed-effective-mask identity, the actual coincidence probability is at most \(\varepsilon_f\) by C7. Thus the stated product bounds the charged portion, including a search-independent formal difference with no identity. Averaging this conditional bound over good public code values and charging the bad event adds at most \(\delta_s\) in the numerator above.

For an expression genuinely depending on guess variables, its nonlinear dependence in the target group has degree at most one in each guess from either source. A product of two distinct source-sector guesses, or a target guess, has constant coefficient. A single-source guess has as its coefficient an aggregate expression in the other source. If a surviving aggregate is formally nonzero, the fixed-effective-mask source assertion proves that it is nonzero as a private-coin polynomial for every fixed effective mask. Consequently any genuinely guess-dependent difference is a nonzero polynomial at fixed effective masks in the private coins and actual independent uniform guess values. Its coincidence probability is at most \(\varepsilon_f\) by the degree bound. The same argument for one source group uses its linear dependence on guesses with constant coefficients. This accounts also for a redraw by comparing its fresh uniform guess variable to an older entry. There are at most \(L+3Q\) entries or tested strings from the generic operations, as a call can touch two operand names and a result. Hence counting all pairs and each comparison with the key is bounded by \(\binom{L+3u}{2}+L+3u\). Overcounting cross-group pairs only enlarges the bound. All cases involving actual equalities with a prior name or key are included. These arguments prove the full amended charged-mark estimate
\[
 \Pr[\text{bad code, or charged first mark on a good code}]
 \le N_{\rm cmp}(u)(\theta+\varepsilon_f)
      +\left(\binom{L+3u}{2}+L+3u\right)\varepsilon_f .
\]

A first mark from a raw unused-string key guess requires that the target label is still unassigned. When it has been assigned, a query using an unused string cannot hit it. For each such query condition on the unstopped symbolic prefix, including the validity tests and assignments to that point, and on the evaluated exponents for which no prior group collision occurred. A remaining target value has a uniform name among untouched strings by the uniform injection, since fixing the evaluated exponents fixes only which field values are assigned and distinguishes no unused string. Ignore earlier key-query misses in this conditioning, because the uniform-mask symbolic answers do not test them. A name marked invalid cannot be the target. Count every \(Q_H\le2^\lambda\) query with the lower bound \(N_{\rm free}=2^{\ell_{\mathsf{lab}}}-L-3\cdot2^{\lambda+1}-1>0\) on untouched strings, giving probability at most \(Q_H/N_{\rm free}\) for a guessed first mark. This bound uses a prefix before any prior marked event and does not require that later operations never collide. Uniform random-oracle coupling adds no error.



### Ledger and extractability consequences

On a good code a target query using an assigned label without a prior mark would require a formal expression for the key, which C7 excludes. Therefore every such event has an initial coincidence, a charged mark, a guessed-name mark, or a good mark. The probability of a bad code is already included in the amended comparison allowance. The first three probabilities on good-code runs are bounded as above. Targets proves that the probability of a good first mark and extractor failure is at most \(2/q\), conditional on any marked run apart from independent extractor probes. The protected \((8u+8)\varepsilon_f\) term covers it since \(\varepsilon_f\ge1/q\). The \(Q_H/N_{\rm free}\) bound fits the protected label term, and the other original positive terms are not needed for a smaller sum. Thus \(f_b\le E(2Q+2)+s_b\), including any nonnegative value of the explicit reduction advantage. It holds in the full random-oracle and encryption experiment by averaging the conditional bound.

The protected \(E(u)\) with this amended \(N_{\rm cmp}\) is quadratic with nonnegative coefficients: the denominator and \(N_{\rm free}\) are positive, \(L\ge1\), and the expanded binomial polynomial has nonnegative coefficients. If both P5 tests hold, then \(E(2Q+2)-(Q+1)/2^\lambda\) is convex and nonpositive at \(Q=0\) and \(Q=2^\lambda-1\). It is thus nonpositive throughout their interval. The original numerical side condition used the original comparison count. With the amended \(N_{\rm cmp}\), the coefficient of the comparison-slot count in \(E\) is \(\theta_c+\varepsilon_f\). The difference between \(u=2\) and \(u=2^{\lambda+1}\) strictly bounds \(\theta_c<2^{1-2\lambda}\) by the second P5 endpoint, because the slot-count difference including its linear part exceeds \(2^{2\lambda-1}\). The chosen \(\theta_c\) also satisfies this directly. The comparison, name, and witness-sketch arguments use the same adversary class and random-oracle probability space. 

For the bit experiment couple the two real messages with the common uniform \(h\) and all common random-oracle replies except at the target. Transcripts coincide up to its first query, so its probability \(p_T\) is the same for both messages, as are their answers and extractor decisions on runs without such a query. If \(f_b=\Pr[\mathsf{Tgt}\wedge\mathsf{Fail}\mid b]\), the correct-bit-and-failure contribution without a query is at most \((1-p_T)/2\), and the contribution with a query is at most \((f_0+f_1)/2\). Since \(p_T\ge(f_0+f_1)/2\), their sum is at most \(1/2+(f_0+f_1)/4\). The extractability-error consequence and its running times are stated and proved in Targets. The generic degree and view assumptions of the replaced monitored-game calculations are exactly the ones proved in C7; the random-oracle and injection support, and the relation of those bounds to P5, are unchanged.


## Amendment CertProduct

Define \(\mathrm{CertProduct}=30030\prod_{17\le x\le626,\ \gcd(x,30030)=1}x\). The leading factor is \(2\cdot3\cdot5\cdot7\cdot11\cdot13\). For each integer in the indicated interval, keep it when its residues modulo all six of these divisors are nonzero. This produces the factors of the expression and includes every prime through 626 not in the leading factor.

## Amendment AuxPrimes

For each pair \((m,u)\) below require \((P_m u)\bmod m=1\), where \(P_m=\mathrm{CertProduct}\) for \(m>626\), and \(P_m=\lfloor\sqrt m\rfloor!\) otherwise. The pairs are
\[
 (839,271),\quad(419,296),\quad(263,21),\quad(131,63).
\]
These are the deterministic-layer auxiliary primes and their half predecessors. The random tables use the protected prime \(q\) directly.

Every modulus lies between 1 and \(626^2=391876\). A composite modulus greater than 626 would have a prime divisor at most 626, which divides its \(P_m\). A composite smaller modulus has a prime divisor through \(\lfloor\sqrt m\rfloor\), which divides its factorial. The expression substitutes the factorial evaluated for each such modulus. In either case that divisor contradicts the inverse congruence. All half predecessors are odd and exceed \(s_i-1\) by the displayed completion parameters. The multiplicative group of a finite prime field is cyclic: for each prime power in the group exponent choose an element of that prime-power order, by taking a power of an element on which that power is attained. Their product has order equal to the exponent, since the orders are coprime. The polynomial with roots all group elements and degree equal to the exponent forces the exponent to be at least the group size. Thus a generator exists, which is all that the packed cap argument uses.

## Amendment PackedLimits

Require \(B_i^{k_{\max}}<2^{253}\) for the longest group of each layer. For each listed positive row length \(k\) and bit allowance \(b\) require
\[
 (p_i^2-1)(B_i^k-1)<4(B_i-1)2^b .
\]
The guard checks the maxima of the radix powers and of the positive ratios obtained by dividing each cap by its allowance. The right coefficient \(4(B_i-1)\) is substituted from the table. The absolute coefficient sum estimate and the geometric-series identity in Bsearch make the last inequality exactly the sufficient bit cap. Here \(B_i\ge2\), so the longest row bound also applies to every shorter row. The C5 zero-row inequality bounds the degree-zero moment. For the final layer also require \(\max_j (a_j+1)/c_j\le1\), where \((a_j)=(249, 660538864669104405334812)\) and \((c_j)=(250, 669336001669158935546875)\) are the ordered caps and mixed-radix capacities in Bsearch. This states exactly that every allowed integer moment has an expansion in the assigned slots. The group lengths count all \(s_i-1\) positive powers and their bit counts determine the completion counts in that table, by multiplying lengths and allowances by their respective multiplicities.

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
0&391693&10443&553&1992&178&121598&2&7&60432\\
1&140481&4217&218&1992&178&49102&9&31&22793\\
2&55390&1783&91&1992&178&20761&8&27&9583\\
3&23130&739&38&1994&154&8640&5&17&3910\\
4&9667&306&16&1997&109&3605&5&17&1634\\
5&4078&130&7&1999&63&1543&8&27&706\\
6&1790&50&3&1999&63&593&9&32&263\\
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
0&191/100&6643/8000\\
1&191/100&6643/8000\\
2&191/100&6643/8000\\
3&191/100&414771/500000\\
4&191/100&103537/125000\\
5&1927/1000&52177/62500\\
6&1963/1000&850429/1000000\\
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
 \frac{1+2(43/40)}{7000(131/100)}\right)<\frac{16795}{10000},
\]
the final bound on the primary count coefficient after the distribution replacement. Lastly require
\[
 6(1+624/10^7)((168/100)2^{48}+4096)+3745+3744/10^7+1
 <6(37/20)2^{48}.
\]
The slope of the left expression in \(2^{48}\) is less than the slope on the right, which also follows from the strict inequality since its extra additive terms are positive. Replacing \(2^{48}\) by \(\sqrt{\sigma_+}>2^{48}\) preserves the bound. The inequality then covers the expected primary, auxiliary, false replay and rare branch charges. Fixed setup and terminal checks use the separate fixed ledger in search_spread.

## Targets

Fix an admissible parameter set, the protected external statement and all valid evaluation points, either bit and its message, and any adversary in the stated experiment with \(Q<2^\lambda\) group calls and at most \(2^\lambda\) queries to each oracle. The encryption algorithms, target slots, coefficient maps, and exact decoder have been specified above independently of the scored subgroup choice.

### Correctness with error \(2/q\)

Given an exterior witness and any seed, fill the Boolean completion of Bsearch and use the first-source selector in n1 with tags \(b_1,b_2,b_4\) fixed to zero. Mode zero then has a nonzero order-\(q\) search base independently of the bounded mask. Its single centered search returns the exact \(r(v)\) after undoing the public center. The same \(v\), seed offset and bounded scalar occur at mode one, so its corrected equation in C7 yields the key with coefficient one after subtracting the computed offset. The mask is removed by the key oracle. This is exact on every private coin draw, hence meets the \(2/q\) error bound.

### Extraction, reductions and complexity

Take three independent uniform vectors \(b^{(j)}\) over the ordinary coordinate space. For a G1 expression keep its pair of ordinary coefficient vectors for the two left lists, and for a G2 expression keep its three right coefficient dot products against the \(b^{(j)}\). Corrections, the step element, target slots and guessed operands start with zero records. Ordinary vectors are initialized as lazy one-hot coordinates in their modes. Source linear operations act linearly on records. Pairing yields the outer products of each of the two stored left vectors with the three scalars, and target linear operations and name negation preserve their invariants. Thus the record of a target expression contains the six columns \(W_h b^{(j)}\). For a target result, including assigned or reused labels or name-inverse output, test every column of its current record and of its difference from the retained record if there is one. Normalize any column with nonzero homogeneous entry and verify its Boolean assignment and exterior constraints before returning the exterior witness. The routine only inspects group-operation records, never random-oracle queries or adversary outputs.

Before a first mark, formally equal target expressions have identical matrices in both modes. Their formal difference has zero view, so the two matrices vanish by C7, also after guessed symbols are set to zero. The G1 records follow from the separate \(\pi_h\) neutral scales and span of each ordinary left list; the G2 ones follow from the neutral \(\delta\) coefficient at \(s=0\). Thus the record induction preserves both cell sketches. At a good difference mark, those differences have exactly the matrices of the marked expression, even if one operand was a pure guess. At a good key mark the already assigned record containing the key expression was tested at assignment. The two cases are the ones used by Ncmp.

At such a mark some mode has \(W_h=\lambda_h ww^\top\ne0\). Conditional on the marked symbolic execution the probes are independent. The three columns for this one mode are \(\lambda_h w(w^\top b^{(j)})\), each a uniform scalar multiple on the witness line and all three independent. Every nonzero multiple normalizes to the verified witness. Failure at a good mark is thus at most \(q^{-3}<2/q\). The same argument applies to any nonzero ordinary usable stack of dimension at most three without a relative kernel, by the complete classification in C7 and nonzero coefficient in at least one ordinary mode. Each record update or column normalization costs \(O(N)\), and verification costs \(O(N+|S|)\). Lazy initialization costs \(O(L+N)\), so the full bound remains \(O((Q+1)(nN+|S|)+L)\).

For the full relative B.16(c) test on an arbitrary nonzero usable stack of dimension at most three with a kernel-free row space, the classification in C7 gives a single normalized witness and proportional cells, at least one nonzero. Independent probes for each cell give independent uniform scalars on the witness line after summation across cells, because conditioning on all probes but a coordinate of one nonzero cell leaves a nonzero coefficient of the remaining coordinate. For probes uniform over \(K\) the failure probability is \((q^2)^{-3}\). For ordinary base-field cells and base-field probes it is \(q^{-3}\) by the same argument. Hence the prescribed \(2/q\) bound holds for the full relative kernel-free domain and for the actual scalar implementation.

For bit \(b\) receive the uniform scalar challenge of width \(N+366493\), sample a seed, and program its live block with the corresponding challenge entries, as in ell. Other seed answers and the key oracle are lazy with their exact laws. The private evaluation trials reuse the same selected-seed directions, including its exterior rows and the live challenge, and independently sample only the required private evaluation variables. Generate the ciphertext for \(m_b\), run the adversary once and ignore its output. The distributions exactly match the experiment because all programmed responses are jointly uniform and private coins, queries and repeated addresses have their stated joint law. The actual group oracle including name authorization and inverse output is implemented by the lazy injection of Ncmp. Use independent trial points for private monitoring and recovery and no access to the adversary's RO-query transcript.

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

The reduction programs only the live coefficient indices with its SIS challenge. It queries or lazily samples the 253339105 disjoint code indices as ordinary independent field answers before evaluating the initial source polynomials. It returns the same answers on repetitions, including requests made by the adversary. This initializes the code with the same law as encryption, and it never tests whether this code is good. Its extra table work is \(O(253339105)\), included in \(C_{\rm set}\) and in the stated polynomial-in-\(D\) overhead.

Initial scalar values for the true run, detection point and common recovery point take at most three copies of \(I\). Initialization of label tables takes the indicated \(3L\) record allowance plus fixed work in \(C_{\rm set}\). Evaluating each QAP and correction list directly gives \(I=O((N+n)D)\). Fixed initialization includes the actual live programmed coefficient row, the deterministic generation of the public power-moment directions in input layers 7 through 8, ordinary and sparse exponent setup and mask-message preparation, and does not materialize inactive zero challenge inputs. Descriptions have \(O((N+n)D+\mu)\) processing time. Testing the base-field part of a relative kernel, selecting a kernel vector by fixed-size relative linear algebra, and normalizing a candidate cost at most fixed polynomial work in \(D,\log q\) per trial. The reduction may first solve \(v_0=\langle a,v\rangle=0\) in its recovered ordinary span, for which coordinates are base-field valued after normalization. If a relative kernel line is selected directly, test for a base-field representative by the coordinate ratios of msis_bound. Only one line per trial is lifted. For the only needed recovery guarantee on good runs the relative row space has rank one, so neither choice has a kernel. The fixed postprocessing accordingly fits \(C_{\rm post}=O((N+n)D)\) scalar work apart from lifting and polynomial bit arithmetic in \(\log q\); the number of recovered gradients is fixed. Two lifts and verification suffice. This proves the displayed finite bound and hence \(t+O(Q+d_RQ_H+\mu)+\operatorname{poly}(D,\log q)\), using the same three outside-guard conventions as C7.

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
The instance \(\mathcal I\) is the rank-one uniform scalar Module-SIS problem over the coefficient ring \(\mathbb F_q\), with \(N+366493\) columns and Euclidean radius two. Its task is to find a nonzero integer vector \(x\) of Euclidean length at most two with \(Ax=0\bmod q\) for the uniform input row \(A\). The maximum advantage \(\operatorname{Adv}_{\mathcal I}(t_R)\) is the largest success probability of an algorithm with any advice and total time at most \(t_R\) for that instance. Description and advice are included in the time. The two explicit reductions have that time bound and may carry the adversary's advice. They each run the adversary once and use the programmed live block and the lazy simulation above. Hence \(s_0,s_1\le\operatorname{Adv}_{\mathcal I}(t_R)\).

To prove the error assertion within the caps, let \(f_b\) be the target-query-and-extractor-failure probability for bit \(b\) and \(p_T\) the common probability of reaching the target query. The two coupled transcripts agree through the query choice. On runs without the target query the bit and everything the adversary sees have the common law. The contribution to a correct guess with extractor failure there is at most \((1-p_T)/2\). On runs with the query the contribution is at most \((f_0+f_1)/2\). Since \(p_T\ge(f_0+f_1)/2\), their sum is at most \(1/2+(f_0+f_1)/4\). Substitute the two extraction inequalities to get \(1/2+(Q+1)/2^{\lambda+1}+(s_0+s_1)/4\le1/2+\delta(t,Q,Q_H)\). The explicit reductions account for the challenge width and norm in this bound. Outside the caps the event has probability at most one, which equals \(1/2+\delta\). Soundness and the extractor's stated time follow from its verification and fixed per-record work and do not use the caps.
