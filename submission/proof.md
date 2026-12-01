# A single pairing cell with an independent additive mask

Here $N$ is the protected external variable count and $N_\star=N+5903$ is the number of internal Boolean box coordinates. The 5903 added internal Boolean coordinates preserve the external witness relation by extension and projection.


## Amendment C5

The guard additionally checks zero native coefficient residues at indices 3, 4, with the exact centered-radix test of native_eval below.

Require $\mathrm{ring\_mode}=d_R=1$, $\mathrm{ring\_log}=0$, $\lambda=100$, $N=391693$, $\nu=2048$, $n_{\mathsf c}=1692$, $n=2$, and $K_1=K_2=1$. Take $p=\mathrm{pack\_digits}$ and $p_f=\mathrm{form\_pad}$ to be integers with $1\le p\le d_R\le4p$, $1\le p_f\le d_R$, and require an integer $0\le\mathrm{unused\_cols}\le6500000$. In particular $k=1$ follows from the two-relative-coordinate description. Use the degree-one integral ring with unit basis and reduction to the prime field. Evaluation, inverse evaluation, and both transposes are identity maps. Write $L=N+5904$, $S_0=\lceil(D-1)/\nu\rceil$, $J_Q=\lceil(D-1)/\Delta\rceil$, $J_R=\lceil\nu n_{\mathsf c}/\Delta\rceil$, $J=J_Q+J_R\le1790$, and $m=\ell+1$.

Every entry of the single coefficient row is an independent uniform scalar, including unused columns. The homogeneous column is independent of this row. Inactive coordinates are zero on witnesses. Charge at most $W=2L$ scalar row operations, including the homogeneous entry and a second complete pass over the supported columns. For the remaining work set
\[
V=2D+N+5900+n_{\mathsf c}+32+5L+\Delta-\Delta/\nu+S_0+16+(J+1)+1000000+3\cdot5900 .
\]
The two length-$D$ power and cofactor trains and the linear products for the QAP evaluations use the first four terms. The four actual source arrays use five products per coordinate by C7. The correction powers use the indicated nonmultiples, multiples, and successive shifts. The fixed allowance includes inversion of the two scales and the interpolation denominator, evaluation of the sparse public factors, and the two exponentiations with at most 304800 base-field products combined. The QAP Booleanity evaluations use at most three extra scalar products per completion coordinate. The guard requires $W+V\le3m$, which pays for this scalar arithmetic. The source-generator multiplications are charged separately in the protected cost formula. All $m$ coefficients are sampled independently; the reduction programs the initial SIS challenge columns and independently samples the remaining inactive ones, as specified in msis_cols.

Partition the QAP roots into the $N+5905$ Booleanity and key singleton factors and $n_{\mathsf c}$ constraint cosets. Their vanishing factors at $\tau$ are respectively $\tau-p$ and $\tau^\nu-a^\nu$ for a coset represented by $a$. Compute $\tau^{2^j}$ for $1\le j\le11$ by successive squaring. On the list of $b=N+5905+n_{\mathsf c}$ factor values, ordered with singletons first, use prefix and suffix products to get their product and their outer complements. Prefix values through the singleton group and the whole list give $Z_0(\tau)$ and $Z_*(\tau)$. A first value and an end complement can be copied without multiplying by one. The full prefix uses $b-1$ products, the suffix excluding its unused first product uses $b-2$, and the $b-2$ interior complement products supply the rest. At a coset node of size $2^j$, split it into its two child cosets of size $2^{j-1}$. Each child's vanishing evaluation is the precomputed power $\tau^{2^{j-1}}$ minus the corresponding public power of a representative. The two child complements are the outer complement at the parent times the sibling vanishing evaluation. With two multiplications per internal node of a $\nu$-leaf tree, this provides all $Z_*(\tau)/(\tau-p)$ using $2(\nu-1)n_{\mathsf c}$ products after the outer pass. At $\rho$ the complement is $Z(\tau)$. The sum of all products is at most $3b-5+11+2(\nu-1)n_{\mathsf c}=2D+N+5900+n_{\mathsf c}+11$, which fits the $2D+N+5900+n_{\mathsf c}+32$ term, with room for the sixteen tag and key products. The public QAP coefficients at $p$ are encoded with the fixed multiplier $1/Z_*'(p)$. Multiplying an encoded point coefficient by its cofactor now makes the exact Lagrange contribution with one multiplication. The sixteen-multiplication allowance below covers the nine tag Booleanity coefficients and the five entries at the key point. The 5900 completion variables each contribute the same three Booleanity coefficient roles as an exterior Boolean variable. Their 17700 additional scalar products are accounted for in the explicit C5 allowance. All these scalars are over $\mathbb F_q$.

For each coordinate use one product for \(L_i=sy_i\), one for \(S_i=d^{-1}(B_i-y_i)\), two for \(M_i=(sd)A_i+\Omega L_i\), and one for \(R_i=r_i+a_i+A_i-\Omega S_i+\mathcal T_i\). Precompute \(sd\), and build the mask by signed additions and doublings from the public integer direction coefficients. Thus the allocation \(5L\) suffices.

Advance the sparse train from \(\zeta_0\) by \(\tau^\nu\). Advance the non-sparse train from \(\zeta_1\tau\) by \(\tau\) or \(\tau^2\) across the skipped multiples. This uses at most \(\Delta-\Delta/\nu+S_0+16\) products including initial values. Compute \(h=(\tau^\nu)^{\Delta/\nu}\) using at most 508 products. Initialize the sparse basis and the two nonsparse correction trains using \(s,Z_*,Z_0,\zeta_0^{-1},\zeta_1^{-1}\). Using recurrence ratio \(h\) costs at most \(J+1\) products after the at-most-560-product fixed initialization allowance, including \(h\). This also works at \(\tau=0\).

The five fixed tag entries take at most 100 products using the cached \(Z_*^{-1}\). Use at most ten inversions at 508 products each and fewer than 100 further scale and key products. The original binary powers for the two target outputs use at most 508 target products each. Use the certified degree-twelve power basis of search_spread, at most 276 base-field products per target product and 144 for each fixed representation conversion. Both exponents take fewer than 305000 base products. All fixed allowances sum to less than the fixed million in \(V\). The other terms of \(V\) cover the cofactor/QAP arrays proved above, and \(W+V\le3m\) covers the complete scalar work. The separately priced source operations use one fixed-base multiplication for each listed source slot.

Defining the public selector at other shapes or levels to use the unchanged protected construction gives the original four asymptotic bounds there. At the one amended point $(100,391693)$ the admitted shape, cap on $m$, and finite list, transform and search bounds yield uniform constants over all admissible instances and parameters. In the scored subgroup setup, preparing the point and fixed spectra from D and n1 takes $O(|S|+D\log D+\log q)$, with the published auxiliary logarithm tables independent of the input instance. Sample or read at most one seed-oracle entry per matrix position and use at most one key-oracle query. Outside the search the scalar work is $O(n_1+n_2+k(\ell+1)d_R+D\log D+|S|)$ in this ring. The protected size and group tariffs are replaced only by the counts explicitly proved in n1, n2 and their decoder count amendments.

### Relative degree-two form field

Require \(n=2\) as checked in the guards of C5. The unchanged C6 predicate gives \(n\mid(q-1)\), and hence also \(n\mid(q^2-1)\). There are two relative field slots over \(K\) in \(L\). The scalar of the bilinear group and each physical ciphertext cell is still \(\mathbb F_q\). Since \(q\equiv2\pmod5\), quadratic reciprocity gives that 5 is a nonsquare in \(\mathbb F_q\). Since \(q\equiv1\pmod4\), \(-5\) is also a nonsquare. The norm of \(T\) from \(K\) is \(-5\), so \(T\) is a nonsquare in \(K\) and the second quadratic extension is a field. Its relative Frobenius \(\sigma(x)=x^{q^2}\) fixes \(K\), sends \(J\) to \(-J\), and has square the identity. The two coordinates in the basis \((1,J)\) of the form \(Z(v)\) are zero and \(v_0+T\langle a,v\rangle\). Its random scalar input still comes from the exact programmed seed row. The mask exponent uses the base-field coefficient \(\langle a,v\rangle\), while the kernel and tied classification use the relative row space. These are the actual components used below.

For an assignment \(w\) take the relative honest U and V weights to be \(Z(w)^2\) and \(Z(w)\sigma(Z(w))=-Z(w)^2\). These lie in \(K\) and are nonzero because \(w_0=1\). Divide both by \(Z(w)^2\) when moving between the honest relative representation and the normalized ordinary stack in the implementation. This produces the honest normalized stack \((ww^\top,0,-ww^\top)\). The actual key weight is the scalar one, as verified in C7 and n1. Compute the relative field representation with pairs of scalar coordinates. The relative Frobenius applies the signed coordinate map on the two slots. The other degree and ring guards continue to be imposed through C5.

## Amendment I3

The guard additionally checks zero native coefficient residues at indices 11, with the exact centered-radix test of native_eval below.

The amended (I3) is
\[
\Lambda_1\ge 2\sqrt3 R_{\rm tr}\sqrt N_\star,\qquad
\Lambda_2\ge \sqrt2\,\pi R_{\rm tr}^2 N_\star,\qquad
\Lambda_3\ge \frac{20\,\pi R_{\rm tr}^3 N_\star\sqrt N_\star}{9\sqrt2} .
\]
The rank-two and rank-three geometric lower bounds change. All three inequalities are checked by the parameter model. The independent equal-width box in the inverse estimates below is a reference box of width $g$; the emitted sampler uses the widths in Bsearch. The actual raw-heavy conclusion follows separately in msis_bound.

### Which inverse-theorem steps use the change

In `blob:admissibility`, (P3) refers to these inverse conditions, and the bounds in (P1), (P2), (P4) and (P5) have no occurrence of a geometric factor $\Lambda_d$. The box, saturation, reduction, fiber and height definitions in `blob:lattices` use the same lattice operations. The regularity test uses $m(\Theta)h(\Theta)\le\Gamma_d/g^d$, and has the same definition. In `blob:trimming` the ellipsoid depends on $R_{\rm tr}$, $g$, and the basis through $\Sigma_\Theta$, with no $\Lambda_d$. The proof of `lem:prefix` uses only the lattice indices and ceiling count in (a)–(b), and (I1), (I2), (I4) to convert the rank-three ceiling count to the height and regularity in (c). The proof of `lem:trim` applies the exponential moment bound for independent box variables, then the exponential loss inequality in (I2). Thus the prefix and trimming lemmas have the same hypotheses and arguments. We prove `lem:sparse`, `lem:regularize`, and `lem:inverse` under the amended condition below.

### Integer-lattice facts used below

For an integral basis $B$ with a largest row minor on $J$, each component of $y\in\operatorname{span}_{\mathbb R}B$ is $B_iB_J^{-1}y_J$, with entries of the row $B_iB_J^{-1}$ bounded by one in absolute value by Cramer's rule and maximality of the minor. The component is therefore at most $\|y_J\|_1$ in absolute value. When the columns of $B$ generate a saturated integer lattice, their quotient in the ambient free integer group is torsion-free and finitely generated, hence free. Extending these columns by lifts of a quotient basis gives a unimodular basis of the ambient group. Taking its transpose shows $B^\top\mathbb Z^I=\mathbb Z^d$.

For the lifting fact, let $\Delta$ be an integer matrix of rank $k'>0$ with a nonzero minor $M$ of order $k'$ on rows $I_0$ and columns $J_0$. Put $\delta=\det M$. Assume $\delta\ne0\bmod q$, so $M$ is invertible modulo the prime $q$. Given $c^\top\Delta=0\bmod q$, write $I_1$ for the remaining rows and choose an integer vector $w\equiv\delta^{-1}c_{I_1}\bmod q$. Set $u_{I_1}=\delta w$ and $u_{I_0}^\top=-w^\top\Delta_{I_1,J_0}\operatorname{adj}M$. Then $u^\top\Delta_{J_0}=0$ by the adjugate identity. Those columns span the column space over $\mathbb Q$, so $u^\top\Delta=0$. The inside rows also agree with $c$ modulo $q$, by uniqueness of the solution for them using $M$ invertible modulo $q$. For rank zero take $u=c$. These facts use no inverse-parameter condition other than the nonzero modular minor at the lifting step.

### Prefix estimates

Here are the unchanged parts of the prefix lemma on the amended parameter domain. Let $\Theta$ be a saturated lattice of rank $d$, with integral basis matrix $B$ and a largest minor on $J$. Order its coordinates with $J$ first, let $I_k$ be the first $k$ coordinates, and let $\Theta_k=\operatorname{span}_{\mathbb R}(B_{I_k})\cap\mathbb Z^{I_k}$, $k\ge d$. Let $h_k,m_k$ be its height and largest fiber density. Its rank is $d$ because the selected minor remains invertible. If $Y$ is a basis of $\Theta_k$, then $B_{I_k}=Y C$ for an integral nonsingular $d$-square matrix $C$. The fibers of the prefix are thus the level sets of $B_{I_k}^{\top}r$. The group $G_k=B_{I_k}^{\top}\mathbb Z^{I_k}=C^\top\mathbb Z^d$, by saturation and the integer-lattice lemma (b), has index $|\det C|$ in $\mathbb Z^d$. The $d$-row determinants of $B_{I_k}$ are multiplied from those of $Y$ by $\det C$. As their largest absolute value is the original $h(\Theta)$, this gives $h_k [\mathbb Z^d:G_k]=h(\Theta)$ and shows that $J$ is still a largest minor for $\Theta_k$. At $k=d$, the column span is all of $\mathbb R^J$, so $\Theta_d=\mathbb Z^J$, $h_d=1$ and $m_d=g^{-d}$. At the full set of coordinates the saturated lattice is $\Theta$.

On adding the next row to $B_{I_k}$, let $s_k$ be the order of that row as a column in the quotient $\mathbb Z^d/G_k$. Adjoining it multiplies the size of the subgroup modulo $G_k$ by $s_k$, so $h_{k+1}=s_k h_k$ by the index identity. For a fixed value of $B_{I_{k+1}}^\top r$, the new coordinate is in at most one residue class modulo $s_k$; its allowed values in an interval of $g$ integers number at most $\lceil g/s_k\rceil$. For each such value the remaining prefix has fiber density at most $m_k$. Consequently $m_{k+1}\le m_k\lceil g/s_k\rceil/g$. If $s_k\ge g$ this also makes the new coordinate constant on the fiber. If $s_k=1$, the power inequality $m_{k+1}^b h_{k+1}^{b-1}\le m_k^b h_k^{b-1}$ is immediate. For $2\le s=s_k<g$, use $\lceil g/s\rceil/g\le 1/s+1/g\le s^{-1+1/b}$. To verify the second inequality, if $s\ge2^b$ then $1/s+1/g<2/s\le s^{-1+1/b}$. Otherwise $g\ge2^b$ and the concave function $x^{1/b}-1-x/2^b$ is nonnegative on $[2,2^b]$: it is zero at $2^b$, and at $2$ it is at least $(\log 2)/b-2^{1-b}>0$ for $b\ge7$. The last strict inequality follows from $\log 2>1/2$ and $2^{b-2}>b$ for integers $b\ge7$. This proves the power inequality in all its cases.


### Rank-three height and regularity

This subsection uses the rank-three growth and range conditions in Amendment I4.

Let $\Theta$ be a rank-three saturated lattice on a set of at most $N_\star$ coordinates with $m(\Theta)\ge\mu_{\rm tr}$. Apply the preceding prefix estimates with a largest minor of size three ordered first. At the first rank-three prefix the height is 1 and density $g^{-3}$. Write $s_1,\ldots,s_a$ for the nontrivial step orders (at least 2), in the original prefix order. The height and density are bounded by
\[
   h(\Theta)=\prod_{i=1}^a s_i,\qquad
   m(\Theta)\le g^{-3}F,\qquad
   F=\prod_{i=1}^a\frac{\lceil g/s_i\rceil}{g}.
\]
Every factor of $F$ is at most 1. Empty products are 1.

We prove $h(\Theta)\le H_3$. Let $h=h(\Theta)$. Expanding $\prod_i(1/s_i+1/g)$, the term without $1/g$ is $1/h$; since $1/s_i\le1/2$, all the other terms sum to at most $(1/2+1/g)^a-(1/2)^a$. This difference is 0 if $a=0$. Otherwise the mean-value inequality bounds it by $a(1/2+1/g)^{a-1}/g\le (1+2/g)/g$. Indeed the numerator for $a=1$ is 1, at $a=2$ it is $1+2/g$, and for $a\ge2$ the ratio at successive $a$ is $(1+1/a)(1/2+1/g)<1$ because $g\ge128$. Since $\lceil g/s_i\rceil/g\le1/s_i+1/g$, we have
\[
 m(\Theta)\le g^{-3}\xi_{\rm tr}(1/h+1/g).
\]
This proves $h\le \xi_{\rm tr}/(g^3\mu_{\rm tr}-\xi_{\rm tr}/g)=H_3$ with the protected height definition and its positive denominator.

Multiplying the same density bound by $h$ and using $h\le H_3$ gives $m(\Theta)h\le g^{-3}\xi_{\rm tr}(1+H_3/g)\le g^{-3}\Gamma_3$ by (I4). This is the required rank-three regularity.

### Trimming estimate

For the trimming lemma, a centered uniform box entry can be added to a uniform independent variable on $[-1/2,1/2]$ to get the continuous uniform variable on $[-g/2,g/2]$. The added variable's moment generating function is at least one by convexity, so the centered box entry has moment generating function bounded by $\sinh(x)/x$ with $x=tg/2$ at argument $t$. Its series is bounded by $e^{x^2/6}$ because $(2j+1)!\ge6^j j!$ for $j\ge0$, by induction on $j$. Let $Y=B^\top r-\mathbb E[B^\top r]$ and $\Sigma=(g^2/12)B^\top B$. Independence of the box entries gives $\mathbb E e^{u^\top Y}\le e^{u^\top\Sigma u/2}$. With $Z$ an independent standard $d$-dimensional Gaussian, the Gaussian moment generating function gives
\[
 \mathbb E e^{(99/200)\|\Sigma^{-1/2}Y\|_2^2}
 =\mathbb E e^{\sqrt{99/100}\,Z^\top\Sigma^{-1/2}Y}
 \le \mathbb E e^{(99/200)\|Z\|_2^2}=10^d .
\]
The inequality conditions on $Z$; the last equality follows by scaling each normal density in the integral. By Markov's inequality the probability of being outside the trimming ellipsoid is at most $10^d e^{-99R_{\rm tr}^2/200}\le\varepsilon_{\rm tr}$ by (I2) and $d\le3$. Trimming any subset removes at most that absolute density. This establishes the trimming conclusion without a norm assumption.


### Projected fiber counts

The claim of `lem:sparse` is as follows. Let $B$ be a basis of an integral lattice $\Theta$ on $I\subseteq[N_\star]$, of rank $d\in[3]$. Take $i'\in[N_\star]\setminus I$. Let $F\ne\varnothing$ be a set in the box on $I\cup\{i'\}$ trimmed by $\Theta$, and $\Phi(r)=(B^\top r_I,r_{i'})$. If (a) $\Phi(F)$ has affine dimension $d+1$ and lies in a coset of an index-$q$ subgroup of $\mathbb{Z}^{d+1}$, then
$\Pr[F]\le\Lambda_d g^d h(\Theta)m(\Theta)/q$.
If (b) $F^\perp$ has rank $d'$ with $1\le d'<d$, a largest minor on $J\subseteq I$, and every vector of $F^\perp$ restricts to a vector in $\operatorname{span}_{\mathbb R}\Theta$ on $I$, then
$\Pr[F]h(F^\perp)\le\Lambda_{d-d'}\,g^{d-d'}h(\Theta)m(\Theta)$.
Here $F^\perp$ is the lattice of integer vectors normal to the differences in $F$.

For each possible image $(y,x)$, the probability of $B^\top r_I=y,r_{i'}=x$ is at most $m(\Theta)/g$ by independence, so $\Pr[F]\le|\Phi(F)|m(\Theta)/g$. We count images in $C=\mathcal{T}_\Theta\times[2,g+1]$.

For (a), put $s=d+1$, $\delta=q$, $J=\varnothing$, and let $p$ be the identity. Write $B=(B_1,B_2)$ with $B_1$ empty, and use $|\det(B_1)_J|=1$.
For (b), put $s=d+1-d'$ and let $Y$ be an integral basis matrix of $F^\perp$; $Y_J$ is invertible. The submatrix $B_J$ has row rank $d'$ since the columns $Y_J$ lie in its real column span. The integral kernel of $B_J$ is saturated in $\mathbb{Z}^d$, of rank $d-d'$. It has a basis that extends to an integral basis of $\mathbb{Z}^d$: the quotient by a saturated subgroup of $\mathbb{Z}^d$ is finitely generated and torsion-free, hence free, and lifts of a quotient basis give the extension. Using this basis change, write $B=(B_1,B_2)$ where $(B_2)_J=0$ and $(B_1)_J$ is invertible square. The columns of $B_2$ number $s-1$. Trimming is basis independent since the mean and covariance transform by the same invertible change on the image coordinates.

In case (b), the injective map $a=(a_{[d]},a_{d+1})\mapsto(Ba_{[d]},a_{d+1})$ maps the real annihilator of the differences of $\Phi(F)$ isomorphically onto the real annihilator of the differences of $F$, by the restriction assumption. The first annihilator has dimension $d'$ and its integer points form a saturated lattice with basis matrix $V$. The real annihilator of differences of $F$ is spanned by its integer points because those differences are integer vectors, so the restriction premise on integer normals suffices for this isomorphism. Split its rows into $V_1,V_2,V_3$ of lengths $d',s-1,1$. The image of its basis is $Y A$ for an integral nonsingular $d'$-square matrix $A$, as its columns are integral independent normals. At rows $J$, this gives
\[
(B_1)_J V_1=Y_J A .
\]
Consequently $V_1$ is invertible and $|\det(B_1)_J|\,\delta\ge h(F^\perp)$, where $\delta=|\det V_1|$. Write $y=(y_1,y_2)$ according to the basis split. Projection $p:(y,x)\mapsto(y_2,x)$ is injective on any affine translate of the kernel of $V^\top$, because there the first block of a difference is determined by $V_1^\top$. It therefore preserves the affine dimension of $\Phi(F)$, which is $s$. The projections of differences of image points lie in the kernel of
\[
 (y_2,x)\longmapsto V_2^\top y_2 + x V_3^\top
          \pmod{V_1^\top\mathbb{Z}^{d'}} .
\]
The map is onto because $V^\top \mathbb{Z}^{d+1}=\mathbb{Z}^{d'}$ by saturation and `lem:lattice-facts` (b), while the $y_1$ contribution vanishes in the quotient. The kernel has index $\delta$ in $\mathbb{Z}^s$. Thus in both cases $p(\Phi(F))$ has full affine dimension $s$, cardinality $|\Phi(F)|$, and lies in $p(C)$ and in a coset of an index-$\delta$ lattice.

A full-dimensional finite set $X$ of $m$ points in such a coset has $\operatorname{vol}_s\operatorname{conv}(X)\ge(m-s)\delta/s!$. To see this, start from any $s+1$ affinely independent points forming a simplex. One can add the points successively while maintaining a triangulation of their hull using all inserted points as vertices. For a point outside the hull, each boundary facet simplex strictly visible to the point gives a new simplex by coning it to the point. Those simplices have disjoint interiors and fill the new region, as rays from the point first hit the old hull in its visible boundary. At least one facet is strictly visible, so at least one full simplex is added. If a point is in the hull, take the unique smallest face of the triangulation containing it. This face has positive dimension since the point is distinct from all earlier vertices. Subdivide that face by coning its boundary faces to the point and make the corresponding subdivision of every full simplex incident to it, by adjoining the complementary simplex vertices. This covers exactly those full simplices and replaces each by at least two, since the point lies in the relative interior of the face. Hence there are at least $m-s$ full simplices. Each has volume at least $\delta/s!$, since the determinant of $s$ independent differences of coset points is a nonzero integer multiple of the determinant $\delta$ of its lattice. Since $m\ge s+1$, the region containing $X$, if convex, has volume at least $\delta/s!$. In particular, applying both consequences to $p(C)$ gives
\[
 |\Phi(F)|\le s!\operatorname{vol}_s p(C)/\delta+s
             \le (s+1)!\operatorname{vol}_s p(C)/\delta .
\]

The projection of the ellipsoid $\mathcal{T}_\Theta$ to the last $s-1$ coordinates has volume $v_{s-1}R_{\rm tr}^{s-1}(g/\sqrt{12})^{s-1}\sqrt{\det(B_2^\top B_2)}$, where $v_j$ is the volume of the Euclidean unit $j$-ball. Indeed, write the ellipsoid as the image of a unit ball by $R_{\rm tr}\Sigma_\Theta^{1/2}$ plus the center. The projected map has a Gram matrix on its range equal to the bottom-right block $R_{\rm tr}^2(g^2/12)B_2^\top B_2$, which gives the product of its nonzero singular values. The interval in $p(C)$ has length $g-1$. In either case $(B_2)_J=0$. By expansion of $\det(B_2^\top B_2)$ into squared row minors, and because $|\det(B_1)_J\det(B_2)_{J'}|=|\det B_{J\cup J'}|\le h(\Theta)$ for each $J'\subseteq I\setminus J$ of size $s-1$,
\[
 |\det(B_1)_J| \sqrt{\det(B_2^\top B_2)}
 \le h(\Theta)\sqrt{\binom{N_\star}{s-1}} .
\]
Combining with the counting bound and $\Pr[F]\le |\Phi(F)|m(\Theta)/g$ gives
\[
 \Pr[F]|\det(B_1)_J|\delta
 \le g^{j}h(\Theta)m(\Theta)
      (j+2)!v_j R_{\rm tr}^{j}\sqrt{\binom{N_\star}{j}/12^j},
 \qquad j=s-1 .
\]
Use $\binom{N_\star}{j}\le N_\star^j/j!$ and $v_1=2,v_2=\pi,v_3=4\pi/3$. The three upper bounds on the geometric factor are $2\sqrt3 R_{\rm tr}\sqrt N_\star$, $\sqrt2\pi R_{\rm tr}^2N_\star$, and $20\pi R_{\rm tr}^3N_\star^{3/2}/(9\sqrt2)$. They are at most the three allowed $\Lambda_j$. In case (a), divide by $q$ to obtain the claim. In (b), replace $|\det(B_1)_J|\delta$ by $h(F^\perp)$ on the left to obtain the claim.

### Regularization with the new count

This subsection proves regularization under the growth conditions in Amendment I4.

The claim of `lem:regularize` is that a saturated lattice $\Theta$ on $I\subseteq[N_\star]$ of rank $d\in[3]$ with $m(\Theta)\ge\mu_{\rm tr}+(3-d)\varepsilon_{\rm tr}$ is contained in a regular saturated lattice of rank in $[d,3]$ and maximum fiber density at least $m(\Theta)-(3-d)\varepsilon_{\rm tr}$.

Write $\mu=\mu_{\rm tr}$ and $e=\varepsilon_{\rm tr}$ in this paragraph and the next two. Induct downwards on rank for all such $I$ simultaneously. Each recursive normal and its regular extension use the same prefix coordinates. An extension is only to the next coordinate of $I$. For $d=3$, `lem:prefix` (c) gives regularity directly. For $d\le2$, use `lem:prefix` with a largest minor at $J$ and $J$ first in the coordinate order. Denote the prefixes by $\Theta_k$, their heights and max densities by $h_k,m_k$, and the step order by $s_k$. The densities are nonincreasing, so each is at least $\mu+(3-d)e$. Take a densest fiber of $\Theta_k$ to form $F_k$. If the preceding $F_{k-1}^\perp$ strictly contains $\Theta_{k-1}$, trim this fiber by the regular containing lattice $\widetilde\Theta_{k-1}$ specified below. Otherwise leave the fiber whole. The density of each $F_k$ is at least $m_k-e$ by `lem:trim`. Its normal lattice contains $\Theta_k$. If this inclusion is strict, saturation gives a rank $d_k>d$. Its rank is at most three since a fiber of a rank-$a$ lattice has density at most $g^{-a}$ by fixing coordinates outside an invertible $a$-row minor, and $g^{-4}<\mu\le m_k-(3-d)e$ by (I5). Its max fiber density is at least $\Pr[F_k]\ge\mu+(2-d)e\ge\mu+(3-d_k)e$. By induction let $\widetilde\Theta_k$ be a regular saturated containing lattice of rank at least $d_k$, with $m(\widetilde\Theta_k)\ge m(F_k^\perp)-(3-d_k)e\ge m_k-(3-d)e$. This constructs the trimming lattice for the next step, and if $F_{|I|}^\perp\ne\Theta$ it gives the desired final lattice.

If $F_{|I|}^\perp=\Theta$, let $j<|I|$ be the last strict index, or $j=d-1$ when there is none. For $j<k<|I|$ the step order $s_k$ is below $g$. Otherwise `lem:prefix` (b) would make the new coordinate constant in the fiber of $\Theta_{k+1}$ containing $F_{k+1}$; its unit vector would then be in $F_{k+1}^\perp=\Theta_{k+1}$ and vanish at $J$, forbidden by `lem:lattice-facts` (a). Iterating the power inequality in `lem:prefix` (b) gives
\[
 \mu(m(\Theta)h(\Theta))^{b-1}
 \le m(\Theta)^b h(\Theta)^{b-1}
 \le m_{j+1}^{b}h_{j+1}^{b-1}.
\]
When $j=d-1$, $m_d=g^{-d}, h_d=1$. The bound on $\Gamma_d^{b-1}$ in (I4) gives $m_d^{b}h_d^{b-1}\le\mu(\Gamma_d/g^d)^{b-1}$.

When $j\ge d$, let $\tilde d$ be the rank of $\widetilde\Theta_j$. The set $F_{j+1}$ was trimmed by this lattice. Its normal lattice is exactly $\Theta_{j+1}$, of rank $d<\tilde d$, and with largest minor on $J$ by `lem:prefix` (a). Restrictions to the first $j$ coordinates lie in the span of $\Theta_j$ by the definition of the prefix lattice, hence in the span of $\widetilde\Theta_j$. Apply the proved projected count (b). Since $\Pr[F_{j+1}]\ge m_{j+1}-e\ge m_{j+1}/A_{\rm inv}$ by (I4) and $m_{j+1}\ge\mu$, regularity gives
\[
 m_{j+1}h_{j+1}\le A_{\rm inv}\Lambda_{\tilde d-d}\Gamma_{\tilde d}/g^d .
\]
Also $m_{j+1}\le m_j\le\Pr[F_j]+e\le g^{-d-1}+e\le\mu P_d^{b-1}$ by the rank of $F_j^\perp$ and (I4). For $d=1$, (I4) allows $2e$ in the numerator and therefore implies the same inequality. In all three rank pairs $(d,\tilde d)\in\{(1,2),(1,3),(2,3)\}$, the last growth inequalities of (I4) imply $A_{\rm inv}\Lambda_{\tilde d-d}\Gamma_{\tilde d}P_d\le\Gamma_d$. Multiplying yields $m_{j+1}^b h_{j+1}^{b-1}\le\mu(\Gamma_d/g^d)^{b-1}$. Now $b>1$ and $\mu>0$ give $m(\Theta)h(\Theta)\le\Gamma_d/g^d$. This proves regularity and finishes the induction.

The inverse theorem under this (I3) is proved in full in the Amended inverse theorem subsection of Amendment I6. It uses the prefix, trimming, projection and regularization estimates in this section. The resulting height and norm conclusions use the geometric factors proved sufficient here.

### Dimension and finite arithmetic comparisons

Require $(N+5903)\cdot10^{13}<2^{64}$. This conservative dimension guard holds at the fixed external dimension. Also require
\[
 622000000+33n^2+81936K_2+5k\le 632000000+m.
\]
This is the expanded scalar decryption ledger in Amendment n1. The parameters also obey $2K_1K_2=n$ by C7.

For the concrete search require $\mathrm{dec\_pairings}\le7176$, the equality $520000+300(40\cdot508+400+7176)+144\cdot7308=9941152$, and $6[1663000-(10001/10000)4353]>9951154$. Its constant left side is $49759396941/5000>9951154$, which suffices for the fixed-work inventory. The complete operation inventory in search_spread proves these sufficient reserves, counting target products, basis maps and verification work. These checks are independent of the inverse theorem.

## Amendment I4

The guard additionally checks zero native coefficient residues at indices 9, 10, with the exact centered-radix test of native_eval below.

Require $g^2\le2^{200}\cdot2^\lambda$, $g<2^{150}$, $4B_{\rm search}+4<q$, $B_{\rm search}<2^{169}$ and the conjunction
\[
\begin{gathered}
 \Gamma_3\ge\xi_{\rm tr}(1+H_3/g),\qquad
 A_{\rm inv}\ge\mu_{\rm tr}/(\mu_{\rm tr}-\varepsilon_{\rm tr}),\\
 P_2^{b-1}\ge(g^{-3}+\varepsilon_{\rm tr})/\mu_{\rm tr},\qquad
 P_1^{b-1}\ge(g^{-2}+2\varepsilon_{\rm tr})/\mu_{\rm tr},\\
 \Gamma_2^{b-1}\ge g^{-2}/\mu_{\rm tr},\qquad
 \Gamma_1^{b-1}\ge g^{-1}/\mu_{\rm tr},\\
 \Gamma_2\ge A_{\rm inv}\Lambda_1\Gamma_3P_2,\qquad
 \Gamma_1\ge A_{\rm inv}\max\{\Lambda_1\Gamma_2,\Lambda_2\Gamma_3\}P_1 .
\end{gathered}
\]
The displayed conditions keep the rank-one, rank-two and rank-three growth bounds. The additional upper range constraint gives $\sqrt g\le 2^{50}2^{\lambda/4}$, so the expected $O(\sqrt g\,N_\star^{1/4})$ group work is $O(2^{\lambda/4}N_\star^{1/4})$ for the common efficiency derivation.

The checked inequality $4B_{\rm search}+4<q$ gives uniqueness for signed verification throughout the full bounded lists and their small overshoots. It also implies $g+1<q$ by the formula for $B_{\rm search}$.

The admissibility condition (P3) uses these inequalities together. The prefix and trimming proofs in I3 continue to apply: the upper range condition removes parameter choices and is not used in their estimates. The sparse projection count depends on the basis, covariance and fiber density. The regularization proof in I3 uses the displayed lower bounds on $\Gamma_1,\Gamma_2,\Gamma_3,A_{\rm inv},P_1,P_2$, with the protected rank-three height bound proved in I3. The inverse theorem in I6 applies these facts to the modular fibers and gives the stated short-multiple conclusion. For the rank-two height it uses the unchanged definition $H_2=\Gamma_2/(g^2\mu_{\rm tr})$: regularity gives $m(\Theta)h(\Theta)\le\Gamma_2/g^2$, and $m(\Theta)\ge\mu_{\rm tr}$ gives the claimed height upper bound. The inverse theorem at the original infinity radius uses these heights. Amendment msis_bound uses the normal lattices to prove the Euclidean output guarantee for the actual challenge of Amendment msis_norm.

## Amendment I6

Replace (I6) by the conjunction
\[
 2\beta<q,\quad H_1\le\beta,\quad
 4H_2q\le3\beta^2,\quad 2509\lfloor H_3\rfloor q^2\le1000\beta^3.
\]
The inverse proof uses amended (I3), (I4) and protected H3. Here the additional Euclidean guards displayed in msis_bound include $g\ge2^{64}$ and $g^3\mu_{\rm tr}\ge10^{12}$. The binomial estimate $(1+2/g)^{254}\le(1-508/g)^{-1}<2$ gives $0<H_3<2/(10^{12}-2/2^{64})<1$. Thus the integer-height used in every terminal comparison is zero under either height formula; the I3 proof still gives the protected continuous bound. The height definitions H1 and H2 and conditions (I1), (I2) and (I5) retain their meanings.

### Dependence on the inverse conditions

In `blob:admissibility`, (P3) now requires the inverse-theorem conditions with the displayed (I6). The other admissibility conditions are identical, including (P4). The boxes, fibers, densities, saturation, height, and regularity in `blob:lattices` depend on the box, the basis, the field and the $\Gamma_d$, with no dependence on $\beta$. The ellipsoid of `blob:trimming` uses only $g,R_{\mathrm{tr}}$ and the basis. The following lemmas retain their contracts and arguments.

- In `lem:prefix`, the prefix saturation, indices, and fiber count use the integral basis and $g$. The estimate for a step of index below $g$ uses (I1), and the rank-three height and regularity use (I2) and (I4). They involve no short-vector bound.
- In `lem:trim`, the moment-generating-function bound for the independent uniform entries is applied to a linear image of the box and then Markov's inequality is applied with the threshold $R_{\mathrm{tr}}^2$. The loss condition used is precisely the exponential inequality in (I2).
- In `lem:sparse`, a trimming ellipsoid is projected along the normal constraints and lattice points in the projection are bounded by its volume and the lattice index. The conversion of the volume estimate to the constants uses (I3). The new (I6) is absent from both estimates and their proofs. The sharper geometric constant from the separate (I3) amendment is proved in that section.
- In `lem:regularize`, the downward induction uses the trimming loss, the prefix lattice inequalities, and the projected density–height bound. Promotion can only reach rank three by the inequality $g^{-4}<\mu_{\mathrm{tr}}$ from (I5). The growth bounds in (I4) suffice for the final prefix. Neither a bound on a short multiple nor (I6) enters the induction.

The prefix estimates, trimming, sparse projection, and regularization used below are proved in I3, and the protected rank-three height is proved in I3. A saturated lattice of rank one or two with density at least the threshold has the respective unchanged height bound from regularity, as explained in I4.

### Volume of the terminal coordinate body

For $d=2,3$ let $a_1,\ldots,a_M$ be the rows of $BB_J^{-1}$, where $J$ is a largest $d$-row minor. These include all standard unit vectors. Every $d$-row determinant has absolute value at most 1, since it is an original minor divided by the chosen largest minor. Define the compact, centrally symmetric body
\[
 K=\{x\in\mathbb R^d:\ |a_i^\top x|\le1\text{ for every }i\}.
\]
It has the origin in its interior since the list is finite. We prove the respective volume lower bounds needed for the amended terminal norm.

#### Planar bound

Let $C=\operatorname{conv}\{\pm a_i\}$. This is the polar of $K$, since the inequalities for the vertices give those for every convex combination, and separation gives the converse. Determinant bilinearity implies $|\det(a,b)|\le1$ for all $a,b\in C$. Rotate by $\pi/2$ using $J$. Then $|a\cdot Jb|\le1$ for every $a\in C$ and $b\in C$, so $JC\subseteq K$.

Define $\|x\|_K=\inf\{s>0:x\in sK\}$. This is a norm because $K$ is bounded, centrally symmetric, convex and contains the origin in its interior. For the triangle inequality, if $x\in sK$ and $y\in tK$, then $(x+y)/(s+t)$ is a convex combination of $x/s$ and $y/t$; pass to the infimum. The polygon $K$ has a counterclockwise boundary with finitely many edges. On each edge with initial point $p$ and directed edge vector $v$, choose its outward normal $a$ scaled so that $a\cdot p=1$. Such scaling is positive since the origin is interior. As $a\cdot x\le1$ on $K$, we have $a\in C$. The counterclockwise orientation gives $v=tJa$ for $t>0$. Hence $\|v\|_K\le t$, and $\det(p,v)=t(a\cdot p)=t$. Joining the origin to the polygon's vertices divides it into triangles, so $2\operatorname{vol}_2 K=\sum_{\rm edges}\det(p,v)\ge\sum_{\rm edges}\|v\|_K$.

To lower bound this last sum, choose any $x\in\partial K$ and traverse the boundary counterclockwise from $x$ to $-x$. The continuous function $y\mapsto\|y-x\|_K$ goes from zero to two, so some intermediate $y$ satisfies $\|y-x\|_K=1$. The radial direction of each boundary point is unique since the origin is interior, so $y$ is not collinear with $x$. The six boundary points
\[
 x,\ y,\ y-x,\ -x,\ -y,\ x-y
\]
occur in this cyclic order: the direction of $y-x$ is strictly between those of $y$ and $-x$, as a positive sum of these vectors, and the other half is obtained by negation. The successive chord vectors are $y-x,-x,-y,x-y,x,y$, each of norm one. Split the boundary path at these six points. Splitting an edge does not change its norm-length by homogeneity on that ray, and the triangle inequality shows the length of each of the six resulting arcs is at least the length of its chord. Thus $\sum_{\rm edges}\|v\|_K\ge6$, and $\operatorname{vol}_2 K\ge3$. This proof uses only the finite strip description and the normalized determinants.

#### Three-dimensional bound

Maximize $\det A$ among positive semidefinite symmetric matrices with $a_i^\top A a_i\le1$ for every $i$. The domain is compact: the standard unit constraints bound all diagonal entries and positive semidefiniteness bounds each off-diagonal entry by the geometric mean of its two corresponding diagonal entries. A small positive multiple of the identity is feasible, so a maximizing $A$ is positive definite. Put $u_i=A^{1/2}a_i$, and call an index active when $\|u_i\|_2=1$. The identity lies in the cone generated by $u_i u_i^\top$ at the active indices. To prove this, the cone is closed since every generator has trace 1, so bounded traces bound the coefficients in any sequence of nonnegative combinations. If $C_0$ is the nearest cone point to $I$ in the trace inner product and $S=I-C_0$, the minimizing property gives $\langle S,X-C_0\rangle\le0$ for every cone point $X$. Test $X=0,2C_0$ to see $\langle S,C_0\rangle=0$. If $S\ne0$, then $\operatorname{tr}S=\|S\|_{\rm F}^2>0$ and $u_i^\top S u_i\le0$ for all active constraints. For small $t>0$, $A^{1/2}(I+tS)A^{1/2}$ remains feasible by those inequalities and the strict slack of all inactive constraints. Its determinant increases because $\det(I+tS)=1+t\operatorname{tr}S+O(t^2)$, a contradiction.

### A fourth-moment bound for the transformed determinants

Write $I=\sum_i w_i u_i u_i^\top$ with positive weights on active indices. Their sum is 3 by taking traces. Draw independent unit vectors $X,Y,Z$ from the active list with probabilities $w_i/3$, so $\mathbb E XX^\top=I/3$. Put $a=\sqrt{\det A}$ and $D_*=(\det(X,Y,Z))^2$. Every determinant of three transformed rows has absolute value at most $a$, by the normalized determinant bound before applying $A^{1/2}$. Thus $0\le D_*\le a^2$ for every outcome, including repeated rows.

Let $p=X\cdot Y$, $r=Y\cdot Z$, and $s=Z\cdot X$. By expanding the three-dimensional Gram determinant,
\[
 D_*=1-p^2-r^2-s^2+2prs .
\]
Isotropy gives $\mathbb E p^2=1/3$, $\mathbb E p^2r^2=1/9$ by conditioning on $Y$, and $\mathbb E prs=1/9$ by conditioning on $X,Y$, because $\mathbb E[rs\mid X,Y]=p/3$. The same conditioning gives $\mathbb E[p^3rs]=\mathbb E[p^4]/3$. The cycle permutations have the same expectations. Thus $\mathbb E D_*=2/9$. To compute its second moment, put $M=\mathbb E p^4$ and $T=\mathbb E p^2r^2s^2$. Squaring the displayed Gram formula and substituting the computed expectations gives
\[
 \mathbb E D_*^2=1-2+3M+\frac{6}{9}+\frac49-4M+4T
 =\frac19-M+4T .
\]

On the real vector space of symmetric three-by-three matrices with inner product $\langle B,C\rangle=\operatorname{tr}(BC)$, define the positive semidefinite operator $L(B)=\mathbb E[\langle XX^\top,B\rangle XX^\top]$. The trace of an outer product operator of a vector with itself equals its squared norm, so $\operatorname{tr} L=\mathbb E\|XX^\top\|_{\rm F}^2=1$. The identity matrix is an eigenvector with eigenvalue $1/3$, and its orthogonal complement has five nonnegative eigenvalues $\lambda_1,\ldots,\lambda_5$ summing to $2/3$. The trace of a product of two outer products is the square of their inner product. For three it is the product of their three cyclic inner products, by direct multiplication of the rank-one operators. Applying these identities to independent samples, whose inner products on this matrix space are squared dot products, gives $M=\operatorname{tr} L^2$ and $T=\operatorname{tr} L^3$. Therefore
\[
 \mathbb E D_*^2=\frac4{27}+\sum_{i=1}^5 (4\lambda_i^3-\lambda_i^2).
\]
Let $f(t)=4t^3-t^2$ and $m=2/15$. For each $t\ge0$, the exact identity
\[
 f(t)-f(m)-f'(m)(t-m)=(t-m)^2(4t+8m-1)\ge0
\]
holds because $8m-1=1/15$. Summing cancels the linear term and gives $\mathbb E D_*^2\ge4/27+5f(m)=8/75$. Since $D_*^2\le a^2D_*$ pointwise, we conclude
\[
 a^2\ge\frac{8/75}{2/9}=\frac{12}{25}.
\]

### A section estimate for the three-dimensional body

Set $K'=A^{-1/2}K$. It contains the unit ball since $\|u_i\|_2\le1$ for all rows. Choose an active unit vector $u=u_i$ and let $\tilde u_j$ be the projection of $u_j$ to $u^\perp$. Use oriented orthonormal coordinates in this plane with unit normal $u$. Then
\[
 |\det_2(\tilde u_j,\tilde u_k)|=|\det_3(u,u_j,u_k)|\le a ,
 \qquad a=\sqrt{\det A},
\]
by the normalized three-row determinants and the transformation $A^{1/2}$. The central section of $K'$ in this plane is described by the inequalities $|\tilde u_j\cdot x|\le1$. Scaling the row vectors by $1/\sqrt a$ divides each planar determinant by $a$, and scales the planar body by $\sqrt a$. That body is a bounded planar strip intersection with interior. The planar proof above used only these properties, central symmetry, and the determinant bound. Consequently
\[
 \operatorname{area}(K'\cap u^\perp)\ge 3/a .
\]

For completeness, for two compact convex planar sets of positive area the square root of area of their Minkowski combination with weights $1-t,t$ is at least the same combination of the square roots of their areas. To prove it, first normalize both sets to area one. The vertical slice widths $f,g$ are positive and continuous in the interiors of their respective first-coordinate intervals. Let $x_f(s),x_g(s)$ for $0<s<1$ be the inverse functions of their integrals from the left endpoints. Their derivatives are $1/f(x_f(s))$ and $1/g(x_g(s))$. At the interpolated first coordinate $(1-t)x_f(s)+t x_g(s)$, the slice of the combination contains the corresponding combination of the two interval slices. Its length is at least $(1-t)f(x_f(s))+t g(x_g(s))$. After changing variables by the strictly increasing interpolated first coordinate, the area is at least the integral over $0<s<1$ of
\[
 \big((1-t)f+t g\big)\big((1-t)/f+t/g\big)\ge1 ,
\]
where the inequality follows from $f/g+g/f\ge2$. The change of variables holds first on compact subintervals of $(0,1)$, and their integrals increase to the stated lower bound. For arbitrary positive areas let their square roots be $r_1,r_2$. Apply the area-one result to the sets scaled by $1/r_1,1/r_2$, now with normalized weights proportional to $(1-t)r_1,t r_2$, and scale back by their sum. This proves the claim, including the endpoint weights by equality.

Put $x=\pi a$ and $R=\sqrt{3/x}$. If $x\ge3$, the unit ball already gives $\operatorname{vol}_3 K\ge4x/3\ge4$. Otherwise $R>1$. The ball slice at height $z_0=\sqrt{R^2-1}/R$ in direction $u$ is a disk of radius $1/R$. The central section has area at least $\pi R^2$. For each $0\le z\le z_0$, convexity of $K'$ includes in its section at height $z$ the Minkowski combination of these two sections with weights $1-z/z_0,z/z_0$. The planar result just proved bounds the area below by
\[
 \pi\big(R-z\sqrt{R^2-1}\big)^2 .
\]
For heights $z_0\le z\le1$ use the ball section; negative heights have the same areas by symmetry. If $j=\sqrt{R^2-1}$, the volume gain beyond the ball is at least
\[
 2\pi\int_0^{j/R}[(R-jz)^2-(1-z^2)]\,dz
 =\frac{2\pi j^3}{3R}.
\]
Indeed the first two terms after integration, $(R^2-1)j/R$ and $-Rj(j/R)^2$, cancel, and the cubic term is $(j^2+1)(j/R)^3/3=j^3/(3R)$. Scaling back by $A^{1/2}$ gives
\[
 \operatorname{vol}_3 K\ge \frac{4x}{3}+\frac{2(3-x)^{3/2}}{3\sqrt3}.
\]
The right hand side is increasing on $0\le x\le3$, as its derivative is $4/3-\sqrt{(3-x)/3}\ge1/3$.

It remains to verify the rational lower volume bound used by the rule. Squaring gives
\[
 \frac{12}{25}-\left(\frac{6928}{10000}\right)^2
 =\frac{11}{390625}>0 .
\]
Also $\pi>6283/2000$. Indeed $\pi=16\arctan(1/5)-4\arctan(1/239)$ by the tangent addition formula in the first quadrant: the tangent of $4\arctan(1/5)$ is $120/119$. Integrating the alternating geometric series for $1/(1+s^2)$ gives
\[
 \pi>16\left(\frac15-\frac1{3\cdot5^3}+\frac1{5\cdot5^5}-\frac1{7\cdot5^7}\right)-\frac4{239}
 =\frac{1231847548}{392109375}>\frac{6283}{2000}.
\]
Thus $x> x_0=21764/10000$ since $(6283/2000)(6928/10000)-x_0=39/1250000$. With $c=2509/1000$ and $r=8/c-4x_0/3=1348531/4704375>0$, the exact comparison is
\[
 4(3-x_0)^3-27r^2=\frac{394261548376699}{24590160156250000}>0 .
\]
Taking the positive root verifies $4x_0/3+2(3-x_0)^{3/2}/(3\sqrt3)>8/c$. The case $x\ge3$ also exceeds $8/c$. This proves the required rank-three volume estimate with coefficient $2509/1000$.

We also use the following elementary lattice-volume implication. For a full lattice $L$ in $\mathbb{R}^d$ and a centrally symmetric compact convex body $K'$ with $\operatorname{vol}K'\ge 2^d\det L$, there is a nonzero lattice point in $K'$. For strict inequality, translate the pieces of $K'/2$ lying in distinct translates of a half-open fundamental parallelepiped for $L$ back into that parallelepiped. The sum of their volumes exceeds $\det L$, so two pieces overlap. The two corresponding distinct points of $K'/2$ differ by a nonzero lattice vector, lying in $K'$ by convexity and symmetry. For equality apply the strict argument to $(1+1/j)K'$ for each positive integer $j$; these sets lie in $2K'$, which contains only finitely many lattice points. A nonzero point occurring infinitely often lies in the closed body $K'$.

### Amended inverse theorem

For prime $q$, with the remaining hypotheses in `lem:inverse` and the (I6) above, every nonzero $v\in\mathbb{F}_q^{N_\star+1}$ with $v_0=0$ and $\operatorname{gp}(v^\top)>\theta_c$ has an integer short multiple $x$ with $x_0=0$, $0<\|x\|_\infty\le\beta$, and $x\bmod q=a v$ for some $a\in\mathbb{F}_q^*$.

Remove zero coordinates and order the nonzero coordinates as $v_1,\dots,v_{N_0}$. For a prefix of length $i$, let $p_i$ be its maximum modular fiber density for independent box coordinates uniform on $[2,g+1]\cap\mathbb{Z}$. Each fiber of the longer prefix, conditional on the last coordinate, is a fiber of the shorter prefix. Hence $p_i\ge p_{i+1}$. The single-coordinate map is injective on the box since $v_1\neq0$ and $g+1<q$, so
\[
\theta_c<p_{N_0}\le p_i\le p_1=1/g.
\]
Inductively we construct a saturated regular lattice $\Theta$ on the first $i$ coordinates with rank $d\in\{1,2,3\}$, $v_{[i]}\in\bar\Theta$, and $m(\Theta)\ge p_i-3\varepsilon_{\mathrm{tr}}$. This gives $m(\Theta)>\mu_{\mathrm{tr}}$ and $h(\Theta)\le H_d$, using regularity when $d\le2$ and `lem:prefix` (c) when $d=3$. For $i=1$ use $\mathbb{Z}$. Its height is 1, density is $1/g$ and $\Gamma_1\ge1$ follows from (I4) and $\mu_{\mathrm{tr}}<1/g$.

For the extension step choose any integral basis $B$ of $\Theta$, with a largest minor on row set $J$. Its determinant in those coordinates has absolute value $h=h(\Theta)$. The proof uses normalized features to bound the modular rank of the difference matrix.

Let $v_{[i]}=Bc'\bmod q$, and $c=(c',v_{i+1})$ over $\mathbb{F}_q$. Take a densest modular fiber of $v_{[i+1]}$ and trim it by $\Theta$, obtaining $F$ of density at least $p_{i+1}-\varepsilon_{\mathrm{tr}}$, by `lem:trim`. Write $\Phi(r)=(B^\top r_{[i]},r_{i+1})$. The points $\Phi(F)$ lie in one coset of the subgroup $c^\top y=0\bmod q$ of index $q$ in $\mathbb{Z}^{d+1}$, since the last entry of $c$ is nonzero. If their affine dimension were $d+1$, `lem:sparse` (a) and regularity would give
\[
\Pr[F]\le \Lambda_d\, g^d h(\Theta)m(\Theta)/q \le \Lambda_d\Gamma_d/q<\mu_{\mathrm{tr}},
\]
using (I5). This contradicts $\Pr[F]>\theta_c-\varepsilon_{\mathrm{tr}}$. Let $k'\le d$ be the actual dimension and $\Delta_*$ the integer matrix whose columns are differences of points of $\Phi(F)$ from any fixed point. Its rank is $k'$.

Put $P=BB_J^{-1}$, with entries bounded by one by the largest-minor argument. The normalized features are $(P^\top r_{[i]},r_{i+1})$. They are obtained from $\Phi$ by $A^{-1}$ where $A=\operatorname{diag}(B_J^\top,1)$ is integral and $|\det A|=h$. The ellipsoid condition is unchanged after the corresponding covariance change. Each normalized feature's deviation from its center is at most $R_{\rm tr}(g/\sqrt{12})\sqrt{N_\star}$, since its row of coefficients has Euclidean norm at most $\sqrt{N_\star}$. Thus every entry of the normalized differences $A^{-1}\Delta_*$ has magnitude at most $T_*$, also for the last row since $g-1<T_*$.

For any square minor $M'$ of $A^{-1}$, $h\det M'$ is an integer: take the chosen columns of $A^{-1}$ and append the standard basis columns indexed by the complementary chosen-row set. Expansion in the standard columns gives $\pm\det M'$. Multiplication by $A$ makes the full square matrix integral, proving the divisibility assertion. Cauchy--Binet then shows that $h$ times each $k'$-minor of $A^{-1}\Delta_*$ is integral. A nonzero such minor exists if $k'>0$, and its multiple by $h$ has magnitude at most $h k'!T_*^{k'}\le h d!T_*^d<q$ by the stronger I6 guard, since $h\le H_d$ and $T_*\ge1$. In particular $q\nmid h$. Reducing that minor modulo $q$ through the invertible denominator $h$ shows the normalized difference matrix has rank at least $k'$ over $\mathbb F_q$. As $A$ is invertible there, the integral $\Delta_*$ also has rank $k'$ (larger integer minors vanish). Its nonzero modular maximal minor is enough for the lifting fact of I3, which gives an integral $u\equiv c\bmod q$ with $u^\top\Delta_*=0$. If $k'=0$, take any integral representative of $c$. Consequently $u^\top\Phi(r)$ is constant on $F$, and $(Bu_{[d]},u_{d+1})$ lies in the saturated normal lattice $F^\perp$, reducing to $v_{[i+1]}$. In particular $F^\perp$ has positive rank. A rank-$s$ lattice fiber has density at most $g^{-s}$, since fixing the coordinates outside an invertible row minor leaves at most one assignment to the remaining $s$ coordinates. Since $\Pr[F]>\theta_c-\varepsilon_{\mathrm{tr}}>\mu_{\mathrm{tr}}$ and $g^{-4}<\mu_{\mathrm{tr}}$, its normal lattice has rank at most three. Its maximum fiber density is at least $\Pr[F]>\mu_{\mathrm{tr}}+2\varepsilon_{\mathrm{tr}}$. Apply `lem:regularize` to $F^\perp$ to get a regular saturated containing lattice with density at least $m(F^\perp)-2\varepsilon_{\mathrm{tr}}\ge p_{i+1}-3\varepsilon_{\mathrm{tr}}$. It contains the lift of $v_{[i+1]}$. This proves the induction.

For the terminal lattice choose $J$ as above. Let $z_0\in\mathbb{Z}^d$ with $Bz_0\equiv v_{[N_0]}\bmod q$. It is nonzero mod $q$ because $v_{[N_0]}\ne0$. The preimage $Z\subseteq\mathbb{Z}^d$ of the line $\mathbb{F}_q z_0$ has index $q^{d-1}$, since reduction of $\mathbb{Z}^d$ is onto and the line has $q$ elements out of $q^d$. Hence $L=B_J Z$ has determinant $h(\Theta)q^{d-1}$. Consider the body of feasible first coordinates
\[
K_B=\{u\in\mathbb{R}^d:\|B B_J^{-1}u\|_\infty\le1\}.
\]
The rows indexed by $J$ are the unit rows. Each $d$-row determinant has absolute value at most 1 because it is a minor of $B$ divided by its largest minor, up to sign. The body is symmetric, closed, convex and bounded. In rank one the unit interval lies in it by the largest-minor bound and has length 2. Since $h(\Theta)\le H_1\le\beta$, $\operatorname{vol}(\beta K_B)\ge2\det L$. In rank two the planar bound gives
\[
 \operatorname{vol}_2(\beta K_B)\ge3\beta^2\ge4H_2q\ge4h(\Theta)q=4\det L.
\]
In rank three, $h(\Theta)\le\lfloor H_3\rfloor$ by the I3 height bound and integrality. Hence
\[
 \operatorname{vol}_3(\beta K_B)\ge (8/(2509/1000))\,\beta^3
 \ge (8/(2509/1000))\,(2509/1000)\lfloor H_3\rfloor q^2
 \ge 8\det L .
\]
The volume implication gives a nonzero $u=B_J z$ in $L\cap\beta K_B$ in each rank. Put $x'=Bz$. It is nonzero because its coordinates in $J$ are $u$, and its norm is at most $\beta$ by the definition of $K_B$. Modulo $q$, $x'$ is a multiple of $v_{[N_0]}$ since $z\in Z$. If that multiple were zero, each integer entry of $x'$ would be divisible by $q$. As $\|x'\|_\infty\le\beta<q/2$ this would force $x'=0$. Extend $x'$ by zeros in the deleted positions, including coordinate 0, to obtain the required short multiple.

### Conditions for the usable-stack argument

Write $B_{\rm E}=\mathrm{beta\_sis}$, $N_\star=N+5903$, $\mu=\mu_{\rm tr}$ and $e=\varepsilon_{\rm tr}$. In addition to the four inequalities on the original inverse bound, require
\[
 R_{\rm tr}=20,\quad g\ge2^{55},\quad g\ge2^{64},\quad 16777216N_\star\le g,\quad
 16777216H_3\le g,\quad H_2^{10}<g^{19},\quad 1000e\le\mu,\quad g^4\mu\ge10000,
\]
\[
 B_{\rm E}\in\mathbb Z,\qquad 3\le B_{\rm E},\qquad 2B_{\rm E}<q,\qquad
 2B_{\rm E}^2<q,\qquad g^3\mu\ge10^{12},\qquad 100000000g^2\mu\ge489749,\quad g/200\in\mathbb Z,\quad 2^{85}\le g<2^{110},\qquad 2g^2<q,\qquad H_1<g^4,\qquad 2g\theta=1,\qquad \theta>\theta_c,\qquad 1000g e\le1,
\qquad H_1T_*\!<q,\quad 4H_2T_*^2<q,\quad 54H_3T_*^3<q,\qquad T_*=R_{\rm tr}g\sqrt{(N+5903)/3}.
\]
The rank geometry, height, and inverse induction above apply to the independent reference sampler with all widths $g$. For the actual mixed-width sampler, the named raw threshold is $\theta=1/(2g)$ and the charged comparison cutoff is $\theta_c=\mathrm{theta\_charged}$. Bsearch and msis_bound separately prove the actual universal raw-heavy rank and kernel conclusions, without passing or tie hypotheses, and rule out every usable rank-two good mark at the lower cutoff.

The fourth generic ledger term and the first-mark partition are proved with the lower cutoff $\theta_c$ in Ncmp, E, and Targets. In particular, usable marks with guessing probability in $(\theta_c,\theta]$ are included in the extraction argument even though they are below the cutoff for the Euclidean raw inverse theorem. Separating the cutoffs never charges the larger one in P5.

## Amendment Ncmp

The unscaled number of comparison slots in the count is \(u(u+10)/8\). The amended model definition is
\[
 N_{\rm cmp}(u)=\frac{u(u+10)}8\frac{\theta_c+\varepsilon_f}{\theta+\varepsilon_f}.
\]
Thus the term \(N_{\rm cmp}(u)(\theta+\varepsilon_f)\) in the original \(E\) charges the actual slot count at the proved lower comparison cutoff, without changing the raw norm classification. The denominator is positive. Every appearance below of the slot count multiplied by \(\theta_c+\varepsilon_f\) is this same term.

### Coupling and bad events

Fix the uniform matrix realization $M$ for the expressions, and fix the adversary's call budget $Q$. The run up to the first query at the target label has the same law as the run with a uniform string in place of the masked message up to that query without its answer, by the coupling of the protected symbolic-game block. In the latter run the oracle answers and the uniform string can be chosen independently of the valid encryption coins and the search vector. The symbolic simulation with formal equality, including its label images, can therefore be sampled before evaluating the expressions at those coins. Every valid newly guessed operand, with validity sampled as in the conservative generic envelope, enters as a fresh formal variable of its group. An invalid operand enters no expression. The simulation uses at most three new entries per call, for two operands and one result. Received entries are present at initialization. If a result is already formally equal to an entry, the simulation returns that label rather than inserting a new entry.

Evaluate the symbolic simulation at the independent coins and uniformly independent guess-variable values. Within a group a collision means equality of evaluated values for two formally distinct entries. One can couple the evaluated symbolic and random-mask runs until the first such collision. In the real run conditional on the label images, each newly guessed string in any of the three groups, conditional on being valid, has a uniform exponent among the field values not already assigned in its group, and each evaluated result with a new value receives a uniform label among strings neither assigned valid nor classified invalid. Use the same fresh labels in the symbolic and real simulations for new values. Use the uniform guess-variable value for the real guess if it is new in that group, and redraw from the unused field values if it is already assigned. This has the required uniform unused law and disagrees only at a collision. Inductively, before a collision all assigned labels and their expressions agree between the two simulations, and calls and oracle queries agree because the adversary sees the same transcript. The first call on which a collision occurs is common to both runs, even when the answers at that call differ.

The initial collisions are an $\mathsf{init}$ mark. Suppose a non-initial collision occurs first, before a target-label query has set a mark. If the collision is good for the amended lower-cutoff monitor, its two entries lie in the target group and their difference has no guess variable. Its later entry cannot be a guessed operand, because that would introduce a new formal variable absent from the earlier entry. It is a result. The real result takes the earlier label, so the monitor sets a good difference mark. Thus a collision that gives a charged first mark must be a bad event. If a target-label query sets a charged first mark before a collision, the queried label has an entry, since otherwise the mark is $\mathsf{guess}$. This entry has the target value and its expression is bad by the monitor definition. If the first evaluated-symbolic collision instead triggers a redraw of a guessed operand in the real simulation, that collision already contains the fresh guess variable and is bad. It covers any later charged mark even if the real monitor made no mark at the redraw. Hence a charged first mark is covered by the bad collisions after initialization and the bad key-value events in the symbolic simulation.

For a fixed simulation a collision uses the difference expression $D$ and $\chi=0$, and a key-value event uses the entry $D$ and $\chi=1$. We bound the probability of a bad event over its evaluation. In either source group, if the difference has no guess variable, the source-group coincidence estimate proved in the algebraic view subsection bounds its probability by $\varepsilon_f$. If the expression contains a guess variable in any group, there is a nonzero formal coefficient of a guess monomial. Such a coefficient is either a nonzero field constant or a formally nonzero expression in one of the source groups, since products of guesses arise only through a pairing of source-group expressions. In the latter case for every fixed $r$ it is nonzero on some valid encryption coins by the source-group coincidence estimate and $\varepsilon_f<1$. Thus after clearing the factor $\varpi$, the event equation is a nonzero polynomial in coins and guess values for each fixed $r$. Its total degree is at most $d_f+1$. The terms without guesses have degree at most $d_f$ by the degree lemma. A term with one guess multiplying a source-group expression adds one degree to the cleared source expression, and terms with two guess variables and no other exponents have degree at most eight after clearing. All independent sampled field coordinates have support size at least $q-D$. The polynomial root bound gives probability at most $(d_f+1)/(q-D)\le\varepsilon_f$.

The remaining case is a guess-free target-group difference or key-value expression. For any $r$ at which $D$ is not identically $\chi\kappa$, the probability of coincidence over coins is at most $\varepsilon_f$ by the view lemma. For an $r$ at which it is identical, the mark stack is nonzero. For a collision this follows since the two entries were formally distinct, and for a key-value expression it follows from the no-formal-key conclusion of the view lemma. The view lemma also places every such $r$ in a single fiber of the fixed stack, specified by the stack's fixed vectors $u_c$. Thus the event in this case is bad only for a low-fiber stack, explicitly $\operatorname{gp}(W)\le\theta_c$, and the probability over $r$ is at most $\theta_c$. The combined bound on the bad event is $\theta_c+\varepsilon_f$.

### Counting the low-fiber comparison charges

Only the last case uses the $\theta_c$ summand. At call $j$ a collision in this case must have a result as its later entry, since an operand entering as a fresh guessed entry has its own new guess variable. Among earlier target-group entries, the received ones number at most two and results of earlier calls at most $j-1$. All remaining earlier target-group entries are single guessed variables introduced as operands. For a fixed result expression the part involving guess variables can be exactly one of those variables at most once. Thus the result can have guess-free difference with at most one entry of this last type, even if one or both operands of call $j$ have just been guessed. Indeed if it had guess-free difference with two distinct such entries, their subtraction would be guess-free by linearity, whereas it is the difference of two distinct formal variables. This gives at most $j+2$ candidate target-group comparisons at call $j$. The possible guess-free key-value entries in the target group number at most $Q+2$ since they must be received elements or results; any fresh guessed entry contains its guessed variable. Therefore the total number of events that can incur a $\theta_c$ charge is at most
\[
 \sum_{j=1}^Q(j+2)+Q+2
 = \frac{Q(Q+1)}2+3Q+2
 = \frac{u(u+10)}8-1 .
\]
The full count for all other bad events is bounded by the number of pairs plus the number of entries in a table of at most $L+3Q$ entries, and hence by $\binom{L+3u/2}{2}+L+3u/2$. The pair count may overcount comparisons between different groups, which only increases the bound. Combining the union bounds establishes the amended charged-mark estimate
\[
 \Pr[\text{charged first mark}]
 \le N_{\mathrm{cmp}}(u)(\theta+\varepsilon_f)
       +\left(\binom{L+3u/2}{2}+L+3u/2\right)\varepsilon_f .
\]
This argument holds for every realized $M$, independent of the form packing.

### Generic ledger and scope of the amendment

The generic ledger has the same implication from (P5). In the original $E$ with this amended count, all coefficients as a polynomial in $u$ are nonnegative and its degree is two. Here $L\ge1$, $N_{\mathrm{free}}>0$ by (P2), and $\binom{L+3u}{2}$ expands with nonnegative constant, linear and quadratic coefficients. The new $N_{\mathrm{cmp}}$ has nonnegative coefficients. For real $Q$ on $[0,2^\lambda-1]$, the function $Q\mapsto E(2Q+2)-(Q+1)/2^\lambda$ is convex because its quadratic coefficient is nonnegative. At the first endpoint it is at most zero by the first P5 test. At the second it is $E(2^{\lambda+1})-1$, at most zero by adding the P5 tests. By convexity it is at most zero throughout. The threshold side conclusion of the generic ledger becomes $\theta_c<2^{1-2\lambda}$ for $\lambda\ge1$. Indeed putting $U=2^{\lambda+1}$, we have $N_{\mathrm{cmp}}(U)-N_{\mathrm{cmp}}(2)=U^2/8+5U/4-3>2^{2\lambda-1}$. Every other term in $E(U)-E(2)$ is nonnegative, so the second P5 bound implies the stated strict threshold limit.

The changed count enters admissibility through $E$ in P5. (P1) uses the same degree and support checks and depends on neither cutoff. (P3) supplies the inverse conditions, including the typed $\theta$ for the raw Euclidean statement in I6. The lower cutoff $\theta_c$ remains the one in (P5). The expression, monitor and symbolic-game definitions retain the formal polynomial expressions and the exact oracle label law. In both the symbolic bad-event test and the actual monitor a noninitial, recorded target-group equality is good precisely when the difference or key expression is guess-free, holds identically in the valid private coins at the realized search vector, and its nonzero stack satisfies $\operatorname{gp}(W)>\theta_c$. Usability follows from the formal view, rather than from a second probabilistic test. For a first collision the same two pre-collision records exist in both descriptions, with the difference expression identical by shared formal evaluation and label coupling. If the later record is a guessed operand, its fresh guess term prevents goodness. If it is a result, both definitions use that same target difference and the identical smaller cutoff. For the target-value query, both definitions use the expression of the already recorded label, with the same key identity and cutoff. Thus the good collision and recorded-key cases coincide under the coupling, and all other such events are charged with the root bound or the low-fiber bound above. The initial and unrecorded-label cases retain their separate probabilities. The view lemma uses degree, coin ranges, algebraic identities of the factors and polynomial root bounds, all independent of this count. The implication $\varepsilon_f<1$ used by the comparisons follows as before because $E(2)\ge24\varepsilon_f$ from its fourth term and (P5) remains in force. The factor-one-half lemma concerns the uniform-mask coupling and the two actual failure probabilities, so its argument has no count or bound $E$ as a premise. The initial and guessed-label bounds use only the distinct received-expression comparisons and the uniform as-yet-unassigned target label respectively. The reduction lemma uses the private polynomial degree, gradient distribution, rank and short-vector properties, with no $\theta_c$-charge count. Its success probability refers to the same run and the same instance. Thus those results in the background list of the bound block apply with the same statements and arguments. The charged-mark and generic-ledger results are proved above, and extraction is derived in Targets.

The extractability-error corollary follows with its original statement from Targets and the factor-one-half lemma. For allowable budgets, in the combined bit experiment with uniform $b$, put $f_i=\Pr[\mathsf{Tgt}\wedge\mathsf{Fail}\mid b=i]$. The probability of both a correct bit and extraction failure is at most $1/2+(f_0+f_1)/4$. The target-query bound in Targets gives $f_i\le (Q+1)/2^\lambda+s_i$ for each $i$. Both reductions run in time bounded by $t_R=t+O(Q+d_R Q_H+\mu)+\operatorname{poly}(D,\log q)$, including fixed description and advice, so each $s_i$ is bounded by $\operatorname{Adv}^{\mathrm{MSIS}}(t_R)$ by its defining maximum. Substitution gives extractability error at most $(Q+1)/2^{\lambda+1}+\operatorname{Adv}^{\mathrm{MSIS}}(t_R)$ at the same extractor time. Outside the stated budgets, the trivial probability upper bound 1 yields error $1/2$ as in the corollary. This accounts for every result in the background list of the bound block.

For the factor-one-half step, couple both bits with the same uniform masked string $h$, all coins and non-target oracle values. Set the target answer to $h\oplus m_b$, giving the real law in each bit. Transcripts coincide up to the first target query, so its probability $p_T$ is common. Without it both outputs and the extractor failure agree, and with uniform bit the correct-and-failing contribution is at most $(1-p_T)/2$. On a query it is at most $(f_0+f_1)/2$. Since $p_T\ge(f_0+f_1)/2$, their sum is at most $1/2+(f_0+f_1)/4$. This uses the preserved pad and transcript law, independently of the changed comparison bound.

### Conservative original generic envelope

Use the original form of \(E\) with the amended comparison count. The proof needs the initial term
\[
 \left(\binom{L_1}{2}+\binom{L_2}{2}+\binom{L_T}{2}+L\right)\varepsilon_f,
\]
the actual comparison term \(N_{\rm cmp}(u)(\theta+\varepsilon_f)\), the postinitial polynomial collision bound \(\left(\binom{L+3u/2}{2}+L+3u/2\right)\varepsilon_f\), the independent detection and recovery term \((8u+8)\varepsilon_f\), and the raw guessed-name term \(2^\lambda/N_{\rm free}\). The original envelope has the same first, second and fourth terms. Its third term is at least the stated third term because \(u\ge0\), \(L\ge1\) and \(x(x-1)/2+x\) is increasing for \(x\ge1\). Its guessed-name term has numerator \(2L+4u+2^{\lambda+2}\), at least \(2^\lambda\), with the same positive denominator. Its additional terms \(4u/2^{126}\) and \(1/2^{128}\) are nonnegative. Thus the original form bounds all actual first-mark, recovery and guessed-name contributions, and the endpoint proof uses exactly the \(E\) evaluated by the original protected formula.

For a good first mark the threshold test is $\operatorname{gp}(W)>\theta_c$, not the larger raw-heavy cutoff. The intermediate interval $(\theta_c,\theta]$ is included. Such marks have rank at most two, since $g^{-3}<\mu_{\rm tr}<\theta_c$ by I6, and are usable by the view proof of C7.

Amendment msis_bound rules out every good mark with a kernel vector under the actual mixed widths. A good mark without a kernel yields a witness in its rank-one row space, and the extractor's probe failure probability is less than $2/q$. The sum of all good-mark failure terms is thus at most $2/q$, within the fourth term because $\varepsilon_f\ge1/q$. Every target query has one of the first marks. Exact random-oracle coupling incurs no separate error.

It follows for the fixed witness-extraction experiment that $\Pr[\mathsf{Tgt}\wedge\mathsf{Fail}]\le E(2Q+2)+s_b$ for each message bit. The initial, charged and guessed-mark estimates are uniform for each fixed matrix. The private and probe bounds are conditional on the marked run. The absence of a good kernel mark holds for every matrix realization. Average the other bounds over the programmed uniform matrix and then use the unconditional reduction success probability $s_b$. $E$ is still a quadratic polynomial with nonnegative coefficients, since $L\ge1$, $N_{\mathrm{free}}>0$ and the amended $N_{\mathrm{cmp}}$ has these properties. With the two unchanged tests of P5, subtract $(Q+1)/2^\lambda$ from $E(2Q+2)$ and use convexity between $Q=0$ and $Q=2^\lambda-1$. This yields the stipulated bound for every allowed $Q$. The positive slope terms still give $\theta_c<2^{1-2\lambda}$ as in Ncmp, and the fourth term of $E(2)$ remains $24\varepsilon_f$. Hence the inverse, degree, view and charged-mark arguments that depend on these two inferences retain them in full. The correctness and group-count proofs use none of the removed terms. The factor-one-half statement applies to the same two actual failure probabilities and gives the unchanged extractability-error corollary by the displayed bound. This establishes the use of the amended function through the generic ledger and extraction target under the same model and oracle budgets.

## Amendment D

The external system $S$ and its number $N$ of Boolean unknowns are fixed. First append 5900 Boolean completion coordinates. These have their own Booleanity tests and zero coefficients in the exterior constraints. Place the three tags after these completion coordinates. Internally extend an assignment with three auxiliary Boolean coordinates $\mathsf b_1,\mathsf b_2,\mathsf b_3$, all unconstrained except for their Booleanity. Put $N_\star=N+5903$. The extended assignment vector has $N_\star+1=N+5904$ coordinates including the homogeneous coordinate zero. Every completed witness of the external system has all eight extended tags, and projecting any extended witness onto coordinates zero through $N$ gives an external witness. The encoding uses no tag as an extra condition on the external system.

Use $N_\star+1$ distinct Booleanity points $d_0,\ldots,d_{N_\star}$, a distinct key point $\rho$, and the same $n_{\mathsf c}$ cosets of size $\nu$ for the external constraints. Hence $D=N+5905+\nu n_{\mathsf c}$. The finite setup selects $n_{\mathsf c}$ distinct order-$\nu$ cosets and $N+5905$ unused singleton points inside $\mathcal H_M$ of order $M=2^{22}$, available by C3. There are $M/\nu=2048$ small cosets to choose from and $M-\nu n_{\mathsf c}=729088$ unused singleton positions. Any such arrangement has the same finite counts; there is no larger-block condition. The public constraint and term labels fix which raw point-value records are used in each position. For an externally supplied labelled record, setup can use any arrangement inside the stated subgroup, keep the raw vectors and apply the corresponding $Z_0$ factors. Every constraint sum divides out precisely those factors, so its predicate is unchanged. If the evaluation points are externally prescribed in the field, the same scheme uses them directly with general interpolation instead of the subgroup FFT; the polynomial identities and correction arrays do not require subgroup membership beyond the constraint coset definition.

 At $d_0$ set $A=0,B=e_0$. At $d_i$, $i>0$, set $A=e_i-e_0,B=e_i$, including the 5903 new Booleanity points for the completion and tag coordinates. Fix a public primitive eighth root $\omega_8$ in the scalar field, which exists because $8\mid q-1$. Set $c_*=(\omega_8+\omega_8^{-1})^{-1}$; indeed $(\omega_8+\omega_8^{-1})^2=2$ since $\omega_8^2+\omega_8^{-2}=0$. At $\rho$ set $A=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$ and $B=c_*(e_{\mathsf b_1}+e_{\mathsf b_2}-e_0)$. On the constraint cosets keep the protected evaluations, extending those linear forms by zero in every completion and tag entry. The coordinate polynomials are the unique interpolants of degree below $D$. Store their sparse point-value descriptions rather than a dense coordinate-by-degree table. Define $Z_0$ to vanish at all $d_i$ and $\rho$, $Z$ at every evaluation point except $\rho$, $Z_*=(X-\rho)Z$, and $L_\rho=Z/Z(\rho)$. Thus $Z_*=Z_0Z_{\mathcal K}$, where $Z_{\mathcal K}=\prod_t(X^\nu-\delta_t^\nu)$ is the monic coset vanishing polynomial.

Here is the QAP criterion under this setup. For a symmetric $W$, $P_W=A^\top W B$ takes values $0$ at $d_0$, $W_{ii}-W_{0i}$ at $d_i$ with $i>0$, and $c_*^2(W_{\mathsf b_1,\mathsf b_1}+W_{\mathsf b_2,\mathsf b_2}+2W_{\mathsf b_1,\mathsf b_2}-W_{0,\mathsf b_1}-W_{0,\mathsf b_2})$ at $\rho$. Once the Booleanity tests hold, this last expression equals $W_{\mathsf b_1,\mathsf b_2}$, using symmetry and $2c_*^2=1$. On each constraint coset $P_W/Z_0$ is the list of terms in that constraint's quadratic test. Let $R_W$ be the polynomial of degree below $\nu n_{\mathsf c}$ interpolating these coset values. The sum of $X^a$ on $\delta_t\mathcal G$ is zero unless $\nu\mid a$, in which case it is $\nu\delta_t^a$. Among degrees below $\nu n_{\mathsf c}$, the multiples of $\nu$ give an invertible Vandermonde matrix in the distinct $\delta_t^\nu$. Consequently all coset sums vanish if and only if $R_W$ omits all divisible powers. Under the Booleanity and constraint tests, $P_W-W_{\mathsf b_1,\mathsf b_2} L_\rho-Z_0 R_W$ vanishes at every evaluation point. It is therefore divisible by $Z_*$, with quotient degree below $D-1$ from $\deg P_W\le2D-2$. Equivalently $P_W-Z_0R_W$ is divisible by $Z$ with quotient degree below $D$. Conversely, either such identity with an allowed $R$ implies the Booleanity values and the coset sum tests by evaluation, and $R$ is the unique interpolated remainder. In the key identity, evaluation at $\rho$ gives exactly the specified corner $W_{\mathsf b_1,\mathsf b_2}$. For a witness vector $v$, these identities apply to $vv^\top$, with $P_v=A_v B_v$ and key corner $\mathsf b_1\mathsf b_2$.

The new key evaluation has $A(\rho)=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$, which together with $A(d_i)=e_i-e_0$ for $i>0$ spans all form coordinates: the differences span the hyperplane of coordinate sum zero and $A(\rho)$ has coordinate sum $2c_*\ne0$. The vectors $B(d_i)=e_i$ are still a basis. These properties, the QAP criterion and the updated $D$ are the only changes in the generic comparison and coincidence arguments, explicitly used in C7. The point descriptions consist of the nonzero input terms and $O(D)$ point data. For evaluation of all coordinate polynomials at a scalar off the point set, tabulate the $D$ Lagrange weights there and accumulate the listed nonzero coordinate entries times their weights. For a witness, accumulate the point values of the two scalar witness polynomials and interpolate only those two polynomials, not the coordinate table. The same subgroup interpolation and vanishing-polynomial algorithms therefore give $O(|S|+D\log D+\log q)$ setup and the claimed scalar polynomial work with these point sets. The 5903 extra Booleanity evaluations and the key evaluation have three added nonzero coefficients per Booleanity point and five at the key point. The extra coefficients are charged in C5 on top of the protected original nonzero-coefficient allowance.

## Amendment ell

Set $p=\mathrm{pack\_digits}$ and $\ell=\lceil(N+5900)/p\rceil+3+\mathrm{unused\_cols}$. Divide the ordinary coordinates into successive blocks of $p$, padding the final block with zeros. Place each block in positions zero through $p-1$ of its ring column and zero-fill other positions. The range $1\le p\le d_R$ from C5 provides these distinct positions. Put each of the three tag coordinates in the constant position of its own separate following column. Append $\mathrm{unused\_cols}$ inactive columns whose input coefficients are identically zero. Column zero takes the independent homogeneous entry. All matrix columns have uniform independent entries in the ring.

The placement of nonhomogeneous coordinates is injective, preserves their coefficient Euclidean norm, and commutes with reduction and ordinary scalar scaling. Let \(a_0\) be the independent homogeneous scalar and let \(A\) be the programmed active nonhomogeneous row. The form is \(Z(v)=J(v_0+T(a_0 v_0+A\hat v))\) on the relative row space, where \(\hat v\) packs the nonhomogeneous entries. For any integer short multiple of a relative kernel vector, its reduction is base-field valued and separating the two coordinates of \(Z(x)/J=0\) gives \(x_0=0\) and \(A\hat x=0\). Because the omitted homogeneous integer coordinate is zero by the norm guard, the packing preserves the norm and nonzeroness. The truncated and unprogrammed columns have zero witness coefficients from msis_cols, where the actual challenge width and seed law are specified. A fixed honest witness has homogeneous coordinate one, so its relative form is nonzero for every seed row. Its actual offset is the base-field scalar \(a_0v_0+A\hat v\).

## Amendment Bsearch

Put $A=5900$, $\kappa=\frac{1429}{100}$ and $\kappa_\diamond=\frac{1429}{100}$. The divisibility guard on $g$ in I6 makes all widths integers, with the widths specified below. Exterior coordinates have width $g$ and each low-order balance position has width $G$ and for each tag coordinate use width $G=\kappa g$. Write $w_i$ for the width of coordinate $i$ in this paragraph. Draw the nonhomogeneous coordinates $u_i$ independently and uniformly from $\{2,\ldots,w_i+1\}$. Independently draw $u_\diamond$ uniformly from $\{2,\ldots,G_\diamond+1\}$, where $G_\diamond=\kappa_\diamond g$. At $L=N_\star$ the final coordinate is the third tag. Define 
\[
 A_0=\left\lceil\tfrac12\sum_{i=1}^{L-1}(w_i+1)\right\rceil,\qquad
 u_0=A_0+u_\diamond-\left\lfloor\tfrac12\sum_{i=1}^{L-1}u_i\right\rfloor,\qquad r=u .
\]
For every Boolean vector $v$ with $v_0=1$, put $a_i=(w_i+3)/2$, $a_\diamond=(G_\diamond+3)/2$, and use the public integer center
\[
 c_v=\left\lfloor A_0+a_\diamond+
           \sum_{i=1}^{L-1}(v_i-1/2)a_i+v_L a_L\right\rfloor .
\]
With $X_i=u_i-a_i$, $X_\diamond=u_\diamond-a_\diamond$, the centered log is $X_\diamond+\sum_{i=1}^{L-1}(v_i-1/2)X_i+v_L X_L+E$ where $|E|\le3/2$ from the two floors. Its unrounded variance is
\[
 \frac{G_\diamond^2-1}{12}+
 \frac{\sum_{i=1}^{L-1}(w_i^2-1)}{48}+\frac{v_L(G^2-1)}{12}.
\]
The first and second tag increments are the actual corresponding wide tag draws, each with mean $(G+3)/2$. All choices of the standard four-corner identity and the third-tag alternatives remain unchanged because the completion bits are shared. All width multipliers are below 40. The deterministic bounds $|X_i|\le(w_i-1)/2$ and $|X_\diamond|\le(G_\diamond-1)/2$ and the number of terms bound every centered log and tag increment by
\[
 B_{\rm search}=(N+\mathrm{5910})(128g+1).
\]
The exact inequality $4B_{\rm search}+4<q$ guarantees uniqueness of bounded field representatives and the separate $B_{\rm search}<2^{169}$ support bound is checked in I4. These centering and sampler operations require only the indicated independent draws and integer additions, floors and shifts.

Use the exterior auxiliary prime \(p_0=391889\). For prime 391889, trial primes (2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 101, 103, 107, 109, 113, 127, 131, 137, 139, 149, 151, 157, 163, 167, 173, 179, 181, 191, 193, 197, 199, 211, 223, 227, 229, 233, 239, 241, 251, 257, 263, 269, 271, 277, 281, 283, 293, 307, 311, 313, 317, 331, 337, 347, 349, 353, 359, 367, 373, 379, 383, 389, 397, 401, 409, 419, 421, 431, 433, 439, 443, 449, 457, 461, 463, 467, 479, 487, 491, 499, 503, 509, 521, 523, 541, 547, 557, 563, 569, 571, 577, 587, 593, 599, 601, 607, 613, 617, 619) through its square root give nonzero remainders (1, 2, 4, 1, 3, 4, 5, 14, 15, 12, 18, 22, 11, 30, 3, 7, 11, 25, 6, 40, 25, 49, 46, 22, 9, 9, 77, 55, 34, 5, 94, 68, 69, 48, 19, 44, 17, 37, 107, 44, 58, 24, 148, 99, 56, 58, 62, 78, 87, 70, 216, 168, 23, 78, 221, 19, 225, 23, 211, 175, 217, 148, 157, 29, 13, 77, 316, 295, 126, 311, 59, 220, 300, 239, 3, 80, 166, 50, 112, 67, 124, 359, 110, 24, 301, 277, 361, 240, 39, 191, 76, 67, 341, 71, 174, 52, 468, 97, 162, 205, 237, 318, 41, 417, 183, 106, 360, 509, 143, 37, 374, 182, 94, 62). Its predecessor has distinct prime factors (2, 7, 3499) with exponents (4, 1, 1). Trial primes for 3499 are (2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59), with nonzero remainders (1, 1, 4, 6, 1, 2, 14, 3, 3, 19, 27, 21, 14, 16, 21, 1, 18). For the base 3, successive squares modulo 391889 are (3, 9, 81, 6561, 330820, 207037, 284327, 236786, 50566, 236520, 339428, 311963, 374776, 113686, 7376, 324694, 214856, 144092, 225244). Multiplying at the set bits of the respective exponents (195944, 55984, 112) gives (391888, 121562, 180517). Since none is one and the element order divides 391888 by Fermat, its order is 391888.

For each \(1\le j\le 194\) use query \(t_j=N+j<p_0\). With input index \(i=1,\ldots,N\), use the centered logarithm of \(t_j-i\) to base 3, with representatives \([-195944,195943]\). Enumerate successive powers of the generator once to construct the inverse log table. Each fixed query has distinct nonzero differences. The complete centered list has absolute sum \(195944+2\sum_{i=1}^{195943}i=195944^2\), so the same expression bounds the sum for any query subset.

Use blocks 8 (24 blocks), 2 (1 blocks) consecutively in radix \(R=134217728=2^{27}\). In a block of length \(t\), let \(C_i\) be the sum of centered logarithms for input \(i\), with powers \(R^0,\ldots,R^{t-1}\) in evaluation order. The sum of absolute values of the \(C_i\) is at most \(38394051136\sum_{j=0}^{t-1} R^j\). The capacities satisfy
\[
\begin{gathered}
t=8:\qquad 30125420851240696315920800384461183809370317766059925750175822690880<2^{225}\\
t=2:\qquad 5153162350583790144<2^{63}
\end{gathered}
\]
For this block put \(d=\sum_i\max(0,-C_i)\). The direction has \(C_i\) on inputs, \(d\) on the homogeneous entry, \(-2^j\) on its designated output bits, and zero elsewhere. Encode \(d+\sum_i C_i v_i\) in those bits. It is between zero and \(\sum_i|C_i|\). The logarithmic blocks supply 5463 bits. A separate direction with ones on inputs and \(-2^j\) on its own 19 bits encodes the input Hamming weight. Its lowest 9 bits use width \(G\), and the remaining 10 bits join the logarithmic bits as the input class of the next level, or as terminal bits when there is no next level. The resulting output class has 5473 bits, each of width \((287/100)g\).

### Auxiliary logarithmic level 1

For prime 5501, trial primes (2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73) through its square root give nonzero remainders (1, 2, 1, 6, 1, 2, 10, 10, 4, 20, 14, 25, 7, 40, 2, 42, 14, 11, 7, 34, 26). Its predecessor has distinct prime factors (2, 5, 11) with exponents (2, 3, 1).  For the base 2, successive squares modulo 5501 are (2, 4, 16, 256, 5025, 1035, 4031, 4508, 1370, 1059, 4778, 134, 1453). Multiplying at the set bits of the respective exponents (2750, 1100, 500) gives (5500, 3901, 4772). Since none is one and the element order divides 5500 by Fermat, its order is 5500.

Index the 5473 output bits of the previous level by \(1,\ldots,5473\). For \(j=1,\ldots,23\) take the centered logarithm to base 2 of \((5473+j)-i\), where \(i\) is the input index. The query and input ranges are disjoint and lie below the prime. Enumerating the generator powers constructs the table. 
Use blocks 14 (1 blocks), 9 (1 blocks) consecutively in radix \(R=131072=2^{17}\). In a block of length \(t\), let \(C_i\) be the sum of centered logarithms for input \(i\), with powers \(R^0,\ldots,R^{t-1}\) in evaluation order. The sum of absolute values of the \(C_i\) is at most \(15050750\sum_{j=0}^{t-1} R^j\). The capacities satisfy
\[
\begin{gathered}
t=14:\qquad 50721314135493869636448594386451772039754223399723665101259555000924874750<2^{245}\\
t=9:\qquad 1311115240502886263465632980884680145808767690750<2^{160}
\end{gathered}
\]
For this block put \(d=\sum_i\max(0,-C_i)\). The direction has \(C_i\) on inputs, \(d\) on the homogeneous entry, \(-2^j\) on its designated output bits, and zero elsewhere. Encode \(d+\sum_i C_i v_i\) in those bits. It is between zero and \(\sum_i|C_i|\). The logarithmic blocks supply 405 bits. A separate direction with ones on inputs and \(-2^j\) on its own 13 bits encodes the input Hamming weight. Its lowest 6 bits use width \(G\), and the remaining 7 bits join the logarithmic bits as the input class of the next level, or as terminal bits when there is no next level. The resulting output class has 412 bits, each of width \((1429/200)g\).

This ordered assignment determines 5885 output bits and 15 wide balance bits for every exterior Boolean assignment. It annihilates all 29 directions over the integers. Tags are free and all direction coefficients on them are zero. The published directions specify the independent additive mask in C7; the actual search vector is the bounded draw $r=u$.

### Full-domain rank and guessing law

For an arbitrary stack of rank \(d>0\), choose a basis of its row space; this injectively re-expresses each possible output as \(d\) scalar equations with prescribed right-hand sides. If all rows have zero homogeneous coefficient, choose \(d\) independent ordinary columns. Conditioning on all other ordinary draws, the square invertible minor fixes the \(d\) pivot draws. Each is independent and has width at least \(g\), so their joint probability is at most \(g^{-d}\).

If the homogeneous coefficient is nonzero on the row space, its evaluation is a nonzero linear functional. Choose a basis \(w_1,\ldots,w_{d-1}\) of its kernel and a vector \(w_d\) extending this basis, normalized to homogeneous coefficient one. The first \(d-1\) equations contain no homogeneous coordinate, including no floor or diamond. Their restriction to ordinary coordinates has rank \(d-1\). Choose an invertible ordinary minor of that size, and condition on all ordinary draws outside it. The fixed fiber value for these rows now fixes the pivots with probability at most \(g^{-(d-1)}\); each ordinary box has fewer than \(q\) integers, so a field residue fixes at most one integer. With all ordinary values thus fixed, the floor in \(r_0\) is fixed. The equation for \(w_d\) consequently fixes one residue of the independent width-\(G_\diamond\) diamond, giving an additional factor at most \(1/G_\diamond\). If \(d=1\), the empty pivot minor contributes factor one. Thus each fiber mass is at most \(g^{-(d-1)}/G_\diamond\le g^{-d}\). Rank zero has mass one. A scalar from the row space is a linear image of the stack output, so its maximum atom is at least the stack's maximum atom.

If the row space is spanned by exterior coordinate unit vectors, say on the index set $I$, the distinct outputs of the stack are in bijection with the possible tuples $r_I$. These coordinates are independent uniform on $\{2,\ldots,g+1\}$. Therefore each of the $g^{|I|}$ atoms has mass exactly $g^{-|I|}$ under the actual unconditional law, as asserted in Lemma 4.5. The independent cell mask coins are additional primitive encryption coins, external to the law of $r$. For a coordinate-unit space on any set of nonhomogeneous indices, its exact atom is $\prod_{i\in I}w_i^{-1}$ by the same bijection; in particular this gives the stated equality for every index set in the original $\{1,\ldots,N\}$.

## Amendment mu_tr

Set $\mu_{\rm tr}=\theta_c-100\varepsilon_{\rm tr}$ with $\theta_c=\mathrm{theta\_charged}$, the exact comparison cutoff used in the monitor and E. The raw-heavy threshold remains the original named parameter $\theta$. Its universal Euclidean inverse is proved in I6 and msis_bound. The raw infinity and Euclidean assertions for the actual bounded sampler follow in msis_bound.

The internal box has $N+5903$ coordinates. The unamended scored $T_{\rm tr}=R_{\rm tr}g\sqrt{N/3}$ still occurs in (I5). For the internal induction use $T_*=R_{\rm tr}g\sqrt{(N+5903)/3}$ and check the three at-least-as-strong dimension inequalities in I6 explicitly. Thus all three required feature-minor bounds for the internal inverse construction hold at $T_*$, while the original (I5) with its smaller value remains checked. For the independent equal-width reference box, trimming, regularization, prefix mass and determinant arguments use $\mu_{\rm tr}$ only as the lower mass level, and their checked inequalities and deductions are restated in I3, I4 and I6. E and the comparisons use $\theta_c$ independently, so the changed trimmed level neither increases the charged probability nor removes any actual good mark.

## Amendment C7

The guard additionally checks zero native coefficient residues at indices 0, 1, 2, with the exact centered-radix test of native_eval below.

Also require the exact BN254 embedding and cyclotomic field predicates in search_spread. The protected gate checks the finite packed polynomial identities, the base-prime residue modulo 35, the square root of \(-35\) and the subgroup embedding powers. The algebraic derivation and the existing finite arithmetic charges are in search_spread.

Require $\mathrm{base\_degree}=\mathrm{base\_left}=\mathrm{base\_right}=\mathrm{scalar\_rel}=1$, $K_1=K_2=1$, $n=2$, $\mathrm{mask\_stride}=1$ and $C_{\rm mask}=0$, $\mathrm{independent\_masks}=1$, and $\mathrm{mask\_directions}=29$. Use the single pairing cell below with honest weight one, so its key weight is $\xi_{\rm key}(w)=1$ for every witness and all coins. Passing means symmetry, zero Booleanity residual and the exterior constraint identities of D. A good target identity gives a passing nonzero stack. The sampler proof in msis_bound shows that every good passing stack has rank one, so usability in this construction means passing and rank at most one. No field-trace masking or extra cancellation arrays enter the cell.

### Coins, factors and target

Write $z'(v)=\sum_{i=0}^{N_\star}a_i v_i$, where $a_i$ are the scalars of the actual seed row on the packed ordinary and tag positions. Column zero is independently uniform, and the inactive nonconstant columns have zero witness coefficient and the same uniform seed law. The relative form is $Z(v)=J(v_0+Tz'(v))$ in the extension of C5, and on scalar inputs the coefficient of $T$ in $Z(v)/J$ is the actual seed offset. This places the actual coefficient row in the right exponents below. Decryption uses this row in all center translations and in the final removal of the seed offset. The coefficient layout and kernel remain exactly those in n and ell.

Independently sample $s,d,\zeta_0,\zeta_1$ uniformly nonzero and $\Omega,\alpha,y_i$ uniformly in $\mathbb F_q$. Sample $\tau$ uniformly off all $D$ QAP points. Sample the actual bounded \(r\) of Bsearch independently of the other coins. Draw independent uniform \(\eta_b\in\mathbb F_q\), one per published direction \(H^{(b)}\), and put \(\mathcal T=\sum_b\eta_bH^{(b)}\). These mask coins are also independent of the seed and \(r\). At $\tau$ write $A_i=A_i(\tau)$ and $B_i=B_i(\tau)$. Publish the following two left and two right exponents per coordinate, including the homogeneous, completion and tag positions:
\[
 L_i=s y_i,\qquad M_i=s(d A_i+\Omega y_i),\qquad
 S_i=d^{-1}(B_i-y_i),\qquad R_i=r_i+a_i+A_i-\Omega S_i+\mathcal T_i .
\]
The actual ciphertext group entries are these exponents, with $L,M$ in the first source group and $R,S$ in the second. Form $\mathcal T$ by signed additions and doublings with the 253-bit public integer direction coefficients from Bsearch. It occupies the actual $R$ slots and costs no scalar products. Public group generators have exponent one. The sparse first-group powers and fixed tag polynomials carry scale $\zeta_0$. The non-sparse first-group powers carry $\zeta_1$. The second-group corrections carry $s\zeta_0^{-1}Z_*(\tau)$, $s\zeta_1^{-1}\tau^{j\Delta}Z_*(\tau)$ for quotient chunks and $s\zeta_1^{-1}\tau^{j\Delta}Z_0(\tau)$ for remainder chunks. The exact published arrays and actual finite work are in n1 and n2.

The target exponent is $\kappa=sL_\rho(\tau)$. It is nonzero on all valid coins, because $s\ne0$ and $\tau$ is off the evaluation points. Send $[\alpha\kappa]_T$ and mask the message with the random-oracle value at $[\kappa]_T$. The auxiliary $\alpha$ occurs only in that transmitted target-group element. For a completed tagged witness \(v\), the mask term is \(sy(v)\mathcal T(v)=0\) by Bsearch, so the two matched pairings sum in the exponent to
\[
 L(v)R(v)+M(v)S(v)=s\bigl(y(v)(r(v)+z'(v))+P_v(\tau)\bigr),
\]
because the two terms containing $\Omega$ cancel and $y(v)A_v+A_v(B_v-y(v))=A_vB_v$. The published correction bases remove $s(Z_*Q_v+Z_0R_v)$ for the indicated witness, where its remainder has no powers divisible by $\nu$. After correction the cell exponent is
\[
 s y(v)(r(v)+z'(v))+s d_v L_\rho(\tau).
\]
Its base $[s y(v)]_T$ comes by pairing the left sum $[L(v)]_1$ with the second source generator. All subsequent search and normalization steps operate on these actual cell and base values.

### Cleared degrees and independent coin supports

Condition on the uniform coefficient matrix and all public description data. The remaining primitive private coins other than $r$ are independent. Every scalar support has at least $q-D$ elements. Each new mask term is degree one in its independent scalar coin with a fixed direction coefficient. The actual box law for $r$ is analyzed separately. For comparing a fixed formal expression at a fixed $r$, clear the denominator $d\zeta_0\zeta_1$; none of these denominators vanishes. An expression in either source group is a linear combination of the received source exponents, the generator and any guessed variables. In the target group it is a linear combination of bilinear products of source exponents, the target generator and the received $\alpha\kappa$ exponent, with any guessed variables of all relevant groups. Every coefficient in this representation is fixed after fixing the symbolic execution.

The maximum left total degree is $D+1$ since $s d A_i$ has degree at most $D+1$, and the scaled power lists and fixed tag numerators have degree at most $D$. A right correction before its scalar denominator has degree at most $2D$ since $Z_*$ has degree $D$ and each chunk start is at most $D-1$. The other right numerators have degree at most $D+1$ before $d$, and $\alpha\kappa$ has degree at most $D+1$. Clearing the common denominator yields total degree at most $3D+4$ for a target expression without guesses, also allowing the formal $r_i$ as additional degree-one coordinates. With guessed variables the single-guess times a source exponent adds at most one, and terms with two guesses add only two to the clearing degree. A single source expression has no greater bound. Use the protected degree bound $d_f=3D+2n+2K_1+6=3D+12$. All these cleared polynomials are within $d_f$, and $d_f/(q-D)\le\varepsilon_f$ by the protected expression for $\varepsilon_f$. The polynomial root bound on a product of finite sets gives that error whenever the polynomial is nonzero. In particular a cleared identity for all valid choices of primitive coins is a formal polynomial identity, since the error bound is strictly below one. This permits evaluation of such an identity at a QAP point despite the exclusion of those points from the actual $\tau$ draw.

### Form of a target identity and the comparison fiber

Define the stack of every formal target expression to be its coefficient matrix for the ordered pairs $L_i,R_j$, prior to making any identity assumption. Consider a guess-free expression, compare its target exponent to $\chi\kappa$ for arbitrary $\chi\in\mathbb F_q$ (in particular $0$ for equality and $1$ for a recorded key hit), and suppose this relation is an identity in the private coins at a fixed $r$. The coefficient of $\alpha$ against nonzero $\kappa$ must vanish. Other terms can be grouped by the powers of $s,\zeta_0,\zeta_1,d,\Omega$; using cleared Laurent monomials is equivalent because the same nonzero denominator multiplies all terms.

There is only one source of degree $s\Omega^2d^{-1}$ with neutral $\zeta$ powers: pairing $M_i$ with $R_j$. If $U$ is the matrix of those coefficients, that monomial has coefficient $-y^\top U(B-y)$. Its part linear in $y$ is $-UB$, so $U B(\tau)=0$ as a polynomial in $\tau$. At the Booleanity points $B(d_i)=e_i$ for all internal indices, including $d_0$. Evaluating there forces $U=0$. Now the monomial $s\Omega d^{-1}$ with neutral $\zeta$ powers occurs exactly in the two pair types $L_i R_j$ and $M_i S_j$ with opposite signs. Its linear coefficient in $y$ is the difference of their coefficient matrices times $B(\tau)$. The same spanning argument forces their coefficient matrices equal. Call the common matrix $W$.

No other $r$ dependence remains in the identity. The only other possibilities would pair $R_j$ with the first generator or with a scaled power or tag polynomial. For such terms the monomial $\Omega d^{-1}$ with $s$-degree zero in each separate $\zeta$ class gives $-\sum_j c_j(\tau)(B_j-y_j)$. Its coefficient at $y_j$ forces the aggregate coefficient polynomial $c_j$ to vanish for that class. Thus all these terms, even if there are internal polynomial relations among the first-group power bases, vanish as sums for every $r$. Terms using a right correction instead of $R_j$ do not depend on $r$. Consequently the full surviving dependence on replacing $r$ by $r'$ is exactly $s\,y^\top W(r'-r)$.

The slice of degree one in $s$ and zero in $\zeta_0,\zeta_1,\Omega,d$ is
\[
 y^\top(W(r+a)-u)+y^\top(W-W^\top)A(\tau)+\sum_b\eta_b y^\top W H^{(b)}
   +(P_W+Z_*Q+Z_0R)(\tau)=\chi L_\rho(\tau).
\]
Here $a$ is the vector of scalar seed offsets, the pairings $L_i$ with the generator give the arbitrary linear term $-u$, and the scale-matched power/correction pairs give the displayed polynomial terms. Pairing $L_i$ with $S_j$ has degree $d^{-1}$; the extra terms from pairing $M_i$ with the generator have nonzero $d$ or $\Omega$ degree. Pairing the first generator with a right correction carries a nonzero inverse $\zeta$ power, and pairing a left factor with such a correction has degree two in $s$. These cases exhaust the other products. The initial raw remainder polynomial $R$ has no powers divisible by $\nu$ because its factors are precisely the nonmultiple powers with block offsets $j\Delta$ divisible by $\nu$. Divide by $Z_{\mathcal K}$, a monic polynomial in $X^\nu$, and transfer the quotient contribution to $Q$ using $Z_*=Z_0Z_{\mathcal K}$. This keeps the residue exclusion in the canonical remainder of degree below $\nu n_c$. The compatible physical chunk division appears in n1.

The independent \(\eta_b\) coefficients force \(W H^{(b)}=0\) for every direction. For the remaining terms, the linear coefficient in $y$ at $d_0$, where $A(d_0)=0$, gives $W(r+a)=u$. Subtract it from the coefficient at all other evaluation points. The vectors $A(d_i)$ and $A(\rho)$ span all internal coordinates by D, so $W=W^\top$. Then the constant coefficient is exactly the QAP relation of D, with permitted remainder and key corner $\chi$. It yields symmetry, all Booleanity and exterior tests, and the stated key corner. In particular every such relation at a fixed $r$ lies in the fiber $Wr=u-Wa$. Replacing $r$ by any $r\prime$ in that fiber preserves the identity because its difference is $s y^\top W(r\prime-r)=0$. A formal relation for all $r$ forces $W=0$ by that equation. Conversely if a fixed-$r$ identity has $W=0$, all its $r$ dependence has vanished and it is formal for all $r$. The key-corner condition then forces $\chi=0$. This gives the claimed witness view and both coincidence cases. A formally distinct source expression cannot vanish identically at a fixed $r$: pair it with the other generator, giving a target identity with zero matched matrix, hence a formal equality for every $r$. Nonidentity probability bounds follow from the cleared degrees above.

### Unconditional relative ties and classification

For the fixed-search view use the relative ordered stack \((W,0,-W)\) over \(K\), with zero alpha stack. The polynomial identity from the mask still uses the base-field coefficient row, while the three field ties act on \(Z\). Since \(\sigma(Z)=-Z\) on the coordinate column of relative forms, \(\sigma^2(Z)=Z\), and \(W_U=W\), \(W_V=-W\), the exact relative ties are
\[
 W_U\sigma(Z)=W_VZ,\qquad
 W_U\sigma^2(Z)=\sigma^2(W_U)Z,\qquad
 W_V\sigma^2(Z)=\sigma^2(W_U)\sigma(Z).
\]
They hold on every fixed-search identity regardless of rank or mass. For each fixed-search identity the actual coefficient space is exactly the base-field row space of \(W\), and its scalar extension has the same dimension. The preceding identity gives its full search fiber and proves \(W\) symmetric. The component matrices pass the same ordered tests with their signs by linearity, and preserve the same checked key corner in U0. The relative form uses the true single field action \(\sigma\) on \(L/K\); these equations do not require separate projected ties with unrelated signs. The simultaneous affine fiber and collision conclusions already proved are unchanged by this field-stack encoding.

For the full tied classification, consider any stack whose U0, U1, and V0 entries are symmetric \(K\)-matrices satisfying the three relative ties and Booleanity tests, whose row space \(\mathcal V\) over \(K\) has dimension at most three and no nonzero relative kernel vector. The restriction of \(Z\) is injective there, with image in the one-dimensional \(K\)-line \(JK\). Thus \(\dim_K\mathcal V\le1\), a consequence of the kernel condition for this form. Every dimension-two or dimension-three space has a kernel given by the usual linear dependence in that image, whether or not it has a base-field kernel. For example, for two independent vectors \(u,v\) their combination \((Z(v)/J)u-(Z(u)/J)v\) is a kernel vector when at least one image is nonzero. If both vanish, either vector is itself a kernel vector. In particular a base-field rank-two counterexample to an unconditional classification is classified on the kernel side in the actual relative row-space convention. The same dichotomy holds for ordinary base-field matrices extended to \(K\).

In dimension one the symmetric component matrices are scalar multiples of \(vv^\top\) for a row-space generator \(v\). Any nonzero component forces \(v_i^2=v_0v_i\) for all \(i\), so \(w=v/v_0\) is defined and has all coordinates in \(\{0,1\}\subset\mathbb F_q\), with \(w_0=1\). Write \(W_U=\xi ww^\top\), \(W_V=\xi'ww^\top\) with \(\xi\in L,\xi'\in K\). The first tie implies \(\xi'=-\xi\), since \(ww^\top Z=wZ(w)\ne0\) and \(\sigma(Z)=-Z\). In particular \(\xi\in K\) and U1 is zero. Dividing by the nonzero honest relative U weight gives the unique coefficient of the honest stack. In the normalized representation the coefficient is \(\xi\) itself. For the physical base-field matrices this coefficient belongs to \(\mathbb F_q\), because it is the homogeneous diagonal entry of \(W_U\), using \(w_0=1\). The auxiliary relative theorem allows arbitrary \(K\)-matrices and their coefficients in \(K\). Dimension zero gives the empty decomposition. If the exterior tests also pass, any nonzero cell forces them on the same assignment, so the only possible nonzero coefficient is on a witness. This proves the entire relative kernel-free classification for the required range of dimensions, without a usability restriction on passing rank. Usable here means passing and tied. Good marks separately have rank one by the sampler and have no relative kernel because the form is nonzero on the Boolean generator. The relative Moore assertion holds for \(d\le2\): a nonzero linearized polynomial even after shifting the Frobenius powers has degree at most \((q^2)^{d-1}\) in the shifted inputs and cannot vanish at all \((q^2)^d\) linear combinations of \(d\) independent entries over \(K\).

### Good stacks and recovery data

At the charged cutoff a good stack is a nonzero passing $W$ by the view. The mixed-width Bsearch/msis_bound arguments give rank one for all such stacks, independently of the seed matrix. A nonzero rank-one symmetric matrix $W$ has the form $a vv^\top$ for $a\ne0$. The Booleanity equations give $v_i^2=v_0v_i$ at each nonhomogeneous coordinate. The generator $v$ must have $v_0\ne0$ or every coordinate would vanish. Normalize by $v_0$. The normalized vector is Boolean and satisfies the exterior constraints by D, so it projects to a witness. Its form is nonzero by the constant coefficient of $Z(w)/J$, and the row space has no form kernel. This proves the single-cell classification for every nonzero passing stack of rank at most one, including identities that did not arise as good marks. The zero stack has the empty decomposition. In particular every fixed-search identity has the passing and fiber conclusions above, and its nonzero stack is usable if its mass exceeds $\theta_c$. The rank and raw-heavy norm predicates in msis_bound cover the stated arbitrary raw stacks separately.

Recovery uses the formal gradient in $r$ of the recognized expression. At a good fixed-$r$ identity, the coefficient comparison proves its surviving derivative is $sW^\top y=sWy$, and the independent $\alpha$ sector has zero derivative. With uniform independent $y$ and nonzero $s$, each recovery gradient is uniform in the row space of $W$. In particular it lies in that row space and fails to enlarge a proper current span with probability at most $1/q$. One independent private recovery point suffices for the rank-one mark, with error at most $1/q$. Its base-field span then extends to all of the relative mark space. All recognition and extraction error accounting for the exact first-mark partition is in Targets and E. The kernel case has an empty premise for good stacks, but the raw form, norm and seed law are the actual degree-two coefficient instance just defined.

The running time with the revised exponent lists has the bound
\[
 t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT},\qquad
 C_R=8I+3L+2C_{\rm post}+C_{\rm set}+C_{\rm desc},
\]
with $I$ for computing the initial exponents at one point, $C_{\rm post}$ for processing one tried expression, $C_{\rm set}$ for fixed transcript initialization, and $C_{\rm desc}$ for the description. Here $I,C_{\rm post},C_{\rm set},C_{\rm desc}$ are the costs for the revised exponent lists, and $C_R=O((N_\star+n)D+\mu)$. We give the dependence on the form indices explicitly.

Keep three append-only tables per group. One records classified strings with their actual values or invalid status, one maps assigned exponent values to strings, and one maps strings with expression records to their first record. An independent append-only membership table stores the target name eligibility flags. Use the unit uniform sample from the complement of a table's keys for an unused value or string. The usual conditional injection law uses the numbers of unclassified strings and unassigned exponents, maintained in two integer counters.

A fresh ordinary operand takes a status lookup, one bounded uniform integer draw and one comparison to decide validity. On validity sample an exponent from the complement of the assigned-exponent table, insert the status and reverse exponent entries, and update both counters. Rejection only inserts the invalid status and decrements the unclassified-string count. Classify both ordinary operands even if either causes rejection. An answered call installs the zero record of a used guessed operand if absent. For each operand allow at most sixteen unit operations including all of these actions and field or register reads and writes. Ineligible target names are rejected by the separate membership test. An eligible target name uses the same result routine for negation and returns the unordered pair. An inverse-only output never inserts in the eligibility table. An ordinary result inserts its flag if the group is the target, even if its label was already assigned.

A result computation reads up to two actual and two private operand values, uses up to three arithmetic operations at each pair of values, and looks up the resulting actual exponent. A fresh exponent gets one uniform unused string and two insertions, followed by two counter updates. Allow six writes to log the gate and up to eight further actions for access to the first private record, the differing-value comparison and first-pair pointer, recording the expression if absent, updating the log index, eligibility and output. This is at most \(4+6+1+1+2+2+6+8=30\) operations. Allow seven more for any name-pair output or conditional branches. Inserting a record for a known label leaves the first value intact. Before the call loop, look up the true target exponent in the actual exponent table. If it was assigned while preparing the initial labels, reuse the existing label, record and eligibility. Otherwise sample its uniform hidden label and insert the status and exponent entries without either a monitor record or eligibility. Initialize its random-oracle response together with the masked message. This presamples a single injection value without exposing its label. A fresh key-oracle answer uses one lookup, sample and insertion. A fresh seed-oracle answer uses one lookup, \(d_R\) independent coordinate samples and insertion in the law of ell. Repeated entries take the lookup alone. This gives \((d_R+5)Q_H\) separately.

For the common recovery point, evaluate the saved expression log forward, using at most three arithmetic or register operations per gate for the evaluated value. At each of the at most two reverse passes, zero every adjoint once. The two predecessor contributions each use at most a product with a derivative coefficient and an accumulation, with one further multiplication when directly contributing to a derivative leaf \(R_i\). Guessed inputs and other leaves have zero derivative. Addition, known scalar multiplication, inverse and pairing have the usual constant derivative rules on the logged values. The \(R_i\) leaf has derivative \(e_i\), so no dense leaf work occurs inside either pass. Direct indexed references access the saved operand values and adjoints. Charge up to three additional register actions in each reverse pass for reading its indexed record and loop bookkeeping. This gives at most \(3+2(1+6+3)=23\) operations per call for both trials. The overall variable call count is bounded by \(2\cdot16+37+23+12=104\le148\), allowing a separate twelve for all control actions, call dispatch, known statuses and index updates. When the target required a new reserved label, that label initially has no expression record or name eligibility. Its first observation as a valid guessed operand creates the usual zero record when used. Its first appearance as a result with no record is handled by the same record insertion as any new result. Later reuse always respects its retained expression and eligibility flag. The incoming calls, responses and operation logs fit the same per-call budget whether the oracle answers or rejects.

Initial scalar values for the true run, detection point and common recovery point take at most three copies of \(I\). Initialization of label tables takes the indicated \(3L\) record allowance plus fixed work in \(C_{\rm set}\). Evaluating each QAP and correction list directly gives \(I=O((N_\star+n)D)\). Fixed initialization includes the actual live programmed coefficient row, ordinary and sparse exponent setup and mask-message preparation, and uses at most the guarded seed width, bounded by the finite setup allowance. Descriptions have \(O((N_\star+n)D+\mu)\) processing time. Testing the base-field part of a relative kernel, selecting a kernel vector by fixed-size relative linear algebra, and normalizing a candidate cost at most fixed polynomial work in \(D,\log q\) per trial. The reduction may first solve \(v_0=\langle a,v\rangle=0\) in its recovered ordinary span, for which coordinates are base-field valued after normalization. If a relative kernel line is selected directly, test for a base-field representative by the coordinate ratios of msis_bound. Only one line per trial is lifted. For the only needed recovery guarantee on good runs the relative row space has rank one, so neither choice has a kernel. The fixed postprocessing accordingly fits \(C_{\rm post}=O((N_\star+n)D)\) scalar work apart from lifting and polynomial bit arithmetic in \(\log q\); the number of recovered gradients is fixed. Two lifts and verification suffice. This proves the displayed finite bound and hence \(t+O(Q+d_RQ_H+\mu)+\operatorname{poly}(D,\log q)\), including the protected outside-guard branch.

## Amendment P1

The guard additionally checks zero native coefficient residues at indices 5, 6, 7, 8, with the exact centered-radix test of native_eval below.

Require $\Delta\le D$, $J=\lceil(D-1)/\Delta\rceil+\lceil\nu n_{\mathsf c}/\Delta\rceil$, $J'=1$, $\nu\mid\Delta$, and $n\le D$. These are $J_Q$ quotient chunks of length $\Delta$ spanning $[0,D-1)$, and $J_R$ remainder chunks spanning $[0,\nu n_{\mathsf c})$. The quotient right multiplier has degree $D$; the remainder right multiplier has degree $D-\nu n_{\mathsf c}$. A complete allowed interval therefore produces terms of degrees at most $2D-2$ and $D-1$, respectively, when truncated at the supported coefficient lengths. The formal comparison permits every padded position. The ceiling definition gives $(J_Q-1)\Delta<D-1$. This bound on the integer highest quotient shift is at most $D-2$, so its right source polynomial part has degree at most $2D-2$. Likewise the highest remainder shift satisfies $(J_R-1)\Delta<\nu n_{\mathsf c}$, so its right source polynomial part has degree below $D$. The bounds in C7 apply before imposing any honest coefficient restrictions. All shifts are multiples of $\nu$.

## Amendment n1

For $L=N+5904$ internal coordinates including zero, put $S_0=\lceil(D-1)/\nu\rceil$ and take the count
\[
 n_1=2L+S_0+\Delta-\Delta/\nu+5 .
\]
The two factor arrays are the actual $[L_i]_1$ and $[M_i]_1$ from C7. For sparse quotient powers send $[\zeta_0\tau^{\nu j}]_1$, $0\le j<S_0$. For non-sparse exponents send $[\zeta_1\tau^a]_1$ for $1\le a<\Delta$ with $\nu\nmid a$. There are $\Delta-\Delta/\nu$ such entries because $\nu\mid\Delta$. The five additional fixed entries are defined below, each at scale $\zeta_0$. There are no other first-group entries in the ciphertext. The public generator comes from setup.

The second-group factor arrays are $[R_i]_2,[S_i]_2$. For $J_Q=\lceil(D-1)/\Delta\rceil$ and $J_R=\lceil\nu n_c/\Delta\rceil$ send the correction bases
\[
 [s Z_*(\tau)/\zeta_0]_2,\qquad
 [s Z_*(\tau)\tau^{j\Delta}/\zeta_1]_2\quad(0\le j<J_Q),\qquad
 [s Z_0(\tau)\tau^{j\Delta}/\zeta_1]_2\quad(0\le j<J_R).
\]
The counts are $1+J$ with $J=J_Q+J_R$ in P1. The optional generator repeat in n2 makes the length even. There is one target ciphertext element $[\alpha\kappa]_T$, and the seed and masked message. Each transmitted source-group slot uses one fixed-base generator multiplication, including the optional padding for the counted implementation. The key itself is computed by fixed-base exponentiation at $\kappa$. This accounts for the published exponents used by the two count formulas.

### Quotient/remainder and tagged differences on completed witnesses

For any tagged completed witness $v$ use the identity from D
\[
 P_v-d_v L_\rho= Z_*Q_v+Z_0R_v,\qquad d_v=b_1b_2 .
\]
The canonical remainder $R_v$ has degree below $\nu n_c$ and no exponent divisible by $\nu$. This follows from the exterior constraints because the new tag terms and the completion Booleanity coordinates do not change $P_v/Z_0$ on the constraint cosets. The quotient degree is at most $D-2$. The same $Z_*$ appears in every used variant, including the zero-key corners.

Let $w$ be the completed ordinary vector, with the homogeneous coordinate one and all three tags presently outside $w$. Write $v_0=(w,0,0,t)$ and $v=(w,b_1,b_2,t)$. Let $d_1',d_2',d_3'$ be the tag points and $L_1,L_2,L_3$ their Lagrange polynomials. The tag polynomials have $A_i=B_i=L_i+c_*L_\rho$ for $i=1,2$ and $A_3=B_3=L_3$, where $2c_*^2=1$ in D. Over all ordinary indices $0\le j\le N+5900$, including each completion coordinate, put $S_j^{\rm ord}=A_j^{\rm ord}+B_j^{\rm ord}$ and
\[
 U=(X-d_1')(X-d_2')(X-\rho),\qquad
 G_j=\frac{S_j^{\rm ord}+\mathbf1_{j=0}(L_1+L_2+c_*L_\rho)}{U},
 \qquad
 G_w=\sum_{j=0}^{N+5900}w_jG_j .
\]
The numerator vanishes at the three roots by the point values in D, so $G_j$ and $G_w$ have degree at most $D-4$. In particular a completion $c$ contributes $2w_cL_c/U$ to $G_w$, and this division is exact because $d_c$ is outside those roots. For $i=1,2$, $U A_i$ vanishes at every QAP point, so $UA_i/Z_*$ has degree at most two. Define fixed polynomials
\[
 F_i=-A_iL_{3-i}/Z_*\quad(i=1,2),\qquad
 F_{i,i'}=(2A_iA_{i'}-\mathbf1_{\{i,i'\}=\{1,2\}}L_\rho)/Z_*
       \quad(1\le i<i'\le3).
\]
The five numerators vanish at all QAP points. The tags overlap only at $\rho$ for $(1,2)$ and the overlap there is $2c_*^2=1$ before its subtraction. Thus these are polynomials of degree at most $D-2$. Their five published first-group values are $[\zeta_0 F(\tau)]_1$.

Define $F_v=b_1F_1+b_2F_2+b_1b_2 F_{1,2}+tb_1 F_{1,3}+tb_2 F_{2,3}$. Expanding $P_v-P_{v_0}$, the linear term for $b_i$ is $A_i(\sum_j w_jS_j^{\rm ord}+A_i)$, equal to $UA_iG_w-A_iL_{3-i}$. The mixed terms are $2A_iA_{i'}$ with the tag products, and their key corner subtracts $d_vL_\rho$. Therefore
\[
 P_v-P_{v_0}-d_vL_\rho
 =Z_*\bigl(b_1Q_1+b_2Q_2+F_v\bigr),\qquad
 Q_i=(UA_i/Z_*)G_w .
\]
In particular the term $2w_cL_c$ for every completion appears in the difference multiplied by $b_1A_1+b_2A_2$, with no omitted ordinary slot. Both $Q_i$ have degree at most $D-2$. Thus obtain all correction polynomials for the four variants from the shared $Q_{v_0},R_{v_0}$ and two directions, plus the five fixed group values. No per-variant interpolation is required.

For the baseline and each direction, divide its quotient polynomial into powers divisible by $\nu$ and those not divisible. The former are evaluated by an MSM on the sparse powers. Chunk the remaining exponents at multiples of $\Delta$ and evaluate a separate MSM on the non-sparse powers for each chunk. Similarly chunk the entire remainder, which is non-sparse in residue modulo $\nu$. Pair each resulting left element with its corresponding published right correction base. The five fixed values combine at the sparse scale and pair with the same sparse right base, so they supply $sZ_* F_v(\tau)$ without demanding sparse support of the fixed $F_v$ itself. All of these products are subtracted from the two factor pairings. The resulting actual cell is exactly the one in C7. At most four variants need an entire correction, all sharing one third tag. The other tag variants needed for primary selection use only the first left sum.

For a prescribed admissible placement outside the scored subgroup setup, compute the same $P_{v_0}$ and $G_w$ by ordinary polynomial evaluation, multiplication and division of the setup's Lagrange basis polynomials. Divide by $Z_0$ and then use quotient and remainder by $Z_{\mathcal K}$ as above. Each $Q_i$ uses the same quadratic multiplier. This computes precisely the same scalar polynomials and the same group operands; it establishes correctness at all permitted placements. The finite FFT pricing below applies to the designated subgroup setup of D.

### Bounded finite scalar decryption

Only the baseline interpolation, sparse division and the two direction polynomials require long scalar computation. For the baseline, the degree-$D$ point system lies in the subgroup of order $M=2^{22}$. For either ordinary witness polynomial $F=A_{(w,0,0,0)}$ or $B_{(w,0,0,0)}$, its partial fractions give
\[
 F(X)=\frac{Z_*(X)}{X^M-1}
       \sum_{j=0}^{M-1}X^j\sum_{p\in\mathcal P}
        \frac{F(p)p^{-1-j}}{Z_*'(p)} .
\]
Indeed $F/Z_*$ has this simple pole expansion and multiplication by $X^M-1$ gives the geometric sums because $p^M=1$. Public point coefficients may be stored with multiplier $1/(pZ_*'(p))$, so sums over selected completed Boolean bits are additions. For each polynomial use one length-$M$ transform for the ordinary numerator and one on each of the two cosets in the shifted order-$2M$ subgroup. The shifted subgroup is disjoint from all QAP points. The input scaling costs at most $4M$ for both polynomials. For the primary common direction $G_w$ on the first shifted coset, evaluate the sum of the ordinary numerators with its fixed factor $Z_*/((X^M-1)U)$ and add $(L_1+L_2+c_*L_\rho)/U$. A length-$M$ unnormalized inverse and its fixed point and coefficient factors need at most $T(M)+2M$ products, where $T(B)=B\log_2(B)/2-(B-1)$ counts nonunit radix-two twiddles. Multiplying $G_w$ by each of the two fixed quadratics $UA_i/Z_*$ uses four products per two consecutive coefficients by interpolation at $0,1,-1$ and the leading term. Over the two quadratics this costs at most $4(D-3)+2$. The resulting direction budget is $65,782,895$ products, computed as the unpadded $65,759,295$ plus $4\cdot5900$. These operations include the completion terms through the initial selected input coefficients.

For $t=1$, add the precomputed third-tag numerator entries to the two arrays. The products of the two numerators times the fixed factors, followed by the unnormalized inverse of length $2M$ and undoing its coefficient shift, recover $G_{\rm base}=P_{v_0}/Z_0$. The combined baseline count is $6T(M)+4M+4M+T(2M)+U_*=380,621,092$, where $U_*=(D-1)+\nu n_c$ is the needed coefficient length. This is the original unpadded count $380,615,192$ plus 5900. Both transform lengths suffice on the padded degree. Dividing $G_{\rm base}$ by $Z_{\mathcal K}$ with polynomial variable $Y=X^\nu$ gives $Q_{v_0},R_{v_0}$ in each residue. The reversed quotient is a low product with the fixed reciprocal of the reversed divisor, truncated at $S_0=1887$ coefficients; the remainder is a low product with the fixed divisor truncated at $1692$ coefficients.

For either truncation, split the varying and fixed factors at $Y^{1024}$. The required terms are $A_0H_0+Y^{1024}(A_0H_1+A_1H_0)$, with block degrees at most 1023. Two forward transforms of length 2048, three pointwise products with fixed spectra including normalizations, and the two needed inverse prefixes compute them without wrap. The degree bound is 2046. The nonunit twiddle count $R(B,i,o)$ for input prefix $i$, output prefix $o$ is zero when either length is zero or $B\le2$. Otherwise, split even/odd, take both subtransforms through the prefix $\min(o,B/2)$, and charge that prefix minus one nonunit products when the odd part is nonempty. For the quotient truncation at 1887, a full length-2048 transform bounds each of the four transforms. Its radix-two twiddle count is $R(B,B,B)=2R(B/2,B/2,B/2)+B/2-1$, with value zero at $B=2$, hence $R(2^j,2^j,2^j)=(j-2)2^{j-1}+1$ and $R(2048,2048,2048)=9217$. The three pointwise products bring the bound to $4\cdot9217+3\cdot2048=43012$. Retain the exact remainder truncation counts $(9217,8861,9217,8861)$ at length 1692, including a cost of $42300$ with pointwise products. Thus the residue products cost at most $2048(43012+42300)=174718976$.

Adding gives the complete QAP scalar subtotal
\[
 380621092+65782895+174718976=621122963 .
\]
The one seed coefficient and all witness form sums use only additions. Additional scalar setup for the decoder uses at most $10000$ products, even allowing the previously counted generic two inverse costs of at most 508 products each and binary exponentiation for the public center arithmetic. Integer index checks and sampling use no field multiplications. Thus the scalar decoder workload outside group and search is at most $621132963$, which is below the checked ledger constant $622000000+33n^2+81936K_2+5k$ in I3. The guarded budget is $632000000+m$. No mask polynomial transforms or field product ledgers are required for the single-cell operation; the retained I3 budget safely bounds this exact smaller implementation.

The baseline, remainder, and two direction polynomials are computed once and used for all selected corners.

### Actual tag choice and recovery

Use third-tag value $t=0$ for the first trial and $t=1$ only if the first trial fails. For that value set $c=(w,0,0,t)$, $a=(w,1,0,t)$ and $b=(w,0,1,t)$. Before computing the long scalar quotient, check their three $[L(\cdot)]_1$ values. Use that triple if all three are nonzero. If not, try the same triple for the other $t$; use the evaluation-point fallback below if both fail. Only one triple and its target $v=(w,1,1,t)$ need full cell values. The selector depends on the independent $y$, while the sampled search residues are independent of the selection.

For each of the three corners the cell has exponent $P_x(r(x)+z'(x))$ in additive exponent notation, with nonzero base exponent $P_x=s y(x)$. The center for the anchor $c$ is $c_c$ from Bsearch; start its centered search by subtracting the multiple with scalar $c_c+z'(c)$ from its target group value. After recovering $r(c)$, the first and second increments are found at their respective bases by subtracting the multiples with scalars $r(c)+z'(a)+\lfloor(G+3)/2\rfloor$ and $r(c)+z'(b)+\lfloor(G+3)/2\rfloor$. The resulting centered logs are the honest ones from Bsearch, since the separate additive mask vanishes in the cell on completed witnesses. The known seed offsets are combined with the corresponding scalar before exponentiation, and do not add a group multiplication. Reconstruct $r(v)=r(a)+r(b)-r(c)$ using the shared-completion corner identity. From the full target cell subtract $[s y(v)]_T$ multiplied by the single scalar $r(v)+z'(v)$. The result is exactly $[sL_\rho(\tau)]_T=[\kappa]_T$, even if the final base happens to be zero. Query its random-oracle key and recover the message. This proves finite correctness on the ordinary success branch, with the exact integer searches bounded and charged in Bsearch and search_spread. The two triples' combined selection failure is bounded in Targets. The evaluation-point path below covers every failed pair of triples.

### Exact evaluation-point fallback

If both triples have a zero first-source search base, use the following mode of the same search. The non-sparse list contains $P_1=[\zeta_1\tau]_1$ and $P_2=[\zeta_1\tau^2]_1$ because $\nu=2048$ and $\Delta\ge\nu$. Check whether $P_1$ is zero. When it is, $\tau=0$ since $\zeta_1\ne0$. In that case use $E_*=[sZ_*(\tau)]_T$ obtained by pairing the sparse entry $[\zeta_0]_1$ with its published matching right correction. Return the integer $j=0$ and use the target $K=E_*/((-\rho)Z(\rho))$. Its denominator is nonzero since $\tau=0$ is outside the QAP points on this branch.

When $P_1\ne0$, pair $P_1,P_2$ with the existing unshifted non-sparse quotient right correction $[s Z_*(\tau)/\zeta_1]_2$. These pairings give $E_0=[sZ_*(\tau)\tau]_T\ne0$ and $E_1=[sZ_*(\tau)\tau^2]_T$. The group has prime order $q$, so $jE_0=E_1$ has a unique solution $j$ in $[0,q-1]$, the representative of $\tau$. At stage $h$ set $w=2^h$, tabulate $iE_0$ for $0\le i<w$, and test $E_1-k wE_0$ for $0\le k<w$. Verify index $kw+i<q$. The first stage with $w^2>j$ suffices. Use one generator inverse across stages and at most $h$ doublings to prepare each inverse stride. The traversal counts at most $4w$ target operations per stage and fewer than $16\sqrt{j+1}$ over all stages. After this mode returns $j$, compute
\[
 K=\frac{E_0}{j(j-\rho)Z(\rho)} .
\]
Here division of a target-group element by a scalar means multiplication by its field inverse. This denominator is nonzero. In both modes $K=[sL_\rho(\tau)]_T=[\kappa]_T$ because $Z_*=(X-\rho)Z$. Query the key oracle at $K$ and recover the message. These operations use the actual existing transmitted entries, including at any prescribed admissible placement. There are at most two pairings on this path and no source MSMs. The ordinary mode returns the three centered logarithms $T=(t_0,t_1,t_2,0)$, while the evaluation-point mode returns $T=(0,0,0,j)$. The single signed result is the largest-magnitude component, with a fixed tie convention. The bounded witness logs retain their integer range $B_{\rm search}$. The separate fourth coordinate has the exact index range $[0,q-1]$. The search ledger covers both modes.

## Amendment n2

Two right factor arrays of length $L=N+5904$ and $J+1$ right correction entries are transmitted. If the count is odd include one generator as padding. This gives $n_2=\lceil(2L+J+1)/2\rceil$, with $2n_2$ actual slots.

## Amendment dec_sum_g1

The protected tariff scores a witness with $\lfloor N/2\rfloor$ exterior one bits. Other valid witnesses use the same sum and correctness argument. Each of the two left arrays uses at most $(N+1)/2+5900$ additions for the completed ordinary witness and at most 24 further additions across the trials and corner variants for their three tags. Each direction can be added to at most two quotient variants, for at most $4J_Q$ additions in those lists. The sparse combinations, the target base sum, and the remaining adjustments of n1 fit in 64 additions. This gives $2((N+1)/2+5924)+64+4J_Q$.

## Amendment dec_sum_g2

The protected tariff scores a witness with $\lfloor N/2\rfloor$ exterior one bits. Other valid witnesses use the same sum and correctness argument. Each of the two right arrays uses at most $(N+1)/2+5900$ additions for the completed ordinary witness and at most 12 more for the four full variants' three tags. This gives $2((N+1)/2+5912)$.

## Amendment dec_msm_g1

The baseline uses at most $D-1$ quotient points and $(\nu-1)n_c$ remainder points. Each direction adds at most $D-1$ quotient points, including its sparse terms. The resulting bound is $3(D-1)+(\nu-1)n_c$.

## Amendment dec_msm_g2

The fixed right corrections are paired directly, and Boolean coordinate sums are counted separately. There is no right-group MSM.

## Amendment dec_pairings

Each of the four selected corners needs a search base paired with the right generator. The other potential triple is checked directly for zero in the first group before computing pairings. Each full corner uses two factor pairings and $J+1$ correction pairings. The two modes are mutually exclusive. The fallback performs at most two pairings without an ordinary full value, so a common bound is $4+4(J+3)\le7176$.

## Amendment search_spread

Put $N_o=N+5900$ in this section. Write $u$ for the integer sampler vector of Bsearch before reduction into the field. Its logs agree with those of the emitted vector on the completed witness and all its tags.

### Guessing probability for the centered sampler

This gives the amended stack and cutoff definitions and the corresponding Lemma 4.5. On internal coordinates let $W$ be the vertical concatenation of any finite family of matrices. Its rank $d$ is the dimension of its row space, and $\operatorname{gp}(W)=\max_y\Pr[Wr=y]$ for the bounded integer sampler. Passing means that each matrix is symmetric and passes the Booleanity and constraint tests in D; Usability means passing and satisfying the relative ties in C7. Every good mark has rank one and no kernel by msis_bound.

Use the original raw threshold and a separate comparison cutoff. A raw stack is heavy when $\operatorname{gp}(W)>\theta=1/(2g)$ and light for this definition otherwise. This definition applies to every raw stack, including matrices that fail Booleanity or another passing test. Below we establish Lemma B.8 universally on exactly this heavy domain using the actual costed Euclidean instance. For the generic monitor and P5, a separate designation of a low-fiber expression means $\operatorname{gp}(W)\le\theta_c$, where $\theta_c$ is the new comparison parameter appearing in $E$. A good first mark requires the actual formal identity, usability derived in C7, and $\operatorname{gp}(W)>\theta_c$. In particular good first marks are allowed in the entire interval $(\theta_c,\theta]$. Their extraction proof is given explicitly in Targets. The named heavy assertion uses the higher raw threshold throughout.

The arbitrary-stack pivot bound and its homogeneous improvement are proved in Bsearch for these widths. The raw and usable cases are proved in msis_bound. In the formulas below $G$ is the common width of the tag and diamond draws, so $G_\diamond=G$. Completion draws use the layer-specific widths in Bsearch and width $G$ on the 15 wide balance positions. The honest logs use the literal bounded integer sampler. The additive mask vanishes on the completed witness by C7.

Put $\sigma_0=g\sqrt{N/48}$ for the exterior-only reference and
$\sigma_F=g\sqrt{(N+\frac{704018621}{10000})/48}$ for the primary upper deviation. Let $C_A=1633/1000$. Here $\kappa$ and $\kappa_\diamond$ are fixed as in Bsearch. For the primary unrounded variance, the coefficient of $g^2/48$ is bounded by $N+\frac{5534131}{80}+2\kappa^2+4\kappa_\diamond^2=N+\frac{704018621}{10000}$.

The amended spread is
\[
 \max\left\{\sqrt{(\sigma_F+3/2)^2+g^2/2^{235}},
 \sqrt{(\sigma_F+3/2)^2+G^2+g^2/2^{235}+135},
 \left[\frac{20}{37}\left(\frac{10001}{10000}
    (C_A\sqrt{\sigma_F}+(12593/5000)\sqrt{G/2})+\mathrm{1663000}\right)\right]^2 \right\}.
\]
For ordinary search its record consists of the anchor and the two centered tag increments (with a zero fourth entry). The selector tries third tag zero first and tests only the three source $L$ values; it is independent of the integer sampler. It does not use sampled search coordinates. On the primary branch the anchor has second moment at most $(\sigma_F+3/2)^2$ by Bsearch. The sum of the two squared increments is at most $G^2$ since each has magnitude at most $(G+1)/2$. In the secondary ordinary case add $4G^2/48$ to the unrounded upper variance of the anchor to account for tag three. For the fixed admitted shape, the exact unrounded variance coefficient including the third tag and allowing the two increment squares is
\[
 (N+\frac{5534131}{80}+6\kappa^2+4\kappa_\diamond^2)/48+\kappa^2=\frac{4727134753}{480000}<25000 .
\]
The floor errors fit in the strict gap by $g\ge2^{64}$. Its rare contribution is below $9\cdot25000g^2/q<g^2/2^{235}$ since $q>2^{253}$ and $9\cdot25000<2^{18}$.

The target's own centered log has the same primary bound without the increment contribution, and the same secondary bound. The rare evaluation-point mode has probability at most $36/q^2$ by Targets and returns a fourth entry below $q$. Its contribution to the second moment of the actual signed search result is less than $36<135$. It does not change the independent witness-sampler target-log bound. These estimates prove the first two terms of the displayed spread for the actual returned signed integer and the target log.

### Full-domain range and squared moment

Fix any Boolean vector $v$ of the entire internal dimension with $v_0=1$, including vectors whose completion bits do not cancel the public shifts or whose exterior assignment fails a constraint. The center $c_v$ in Bsearch is deterministic and depends only on this Boolean vector and the publicly fixed widths. Let $z_v=r(v)-c_v$ as an integer, where the actual search vector $r=u$ as in Bsearch. The integer identity in Bsearch is
\[
 z_v=X_\diamond+\sum_{i<L}(v_i-\tfrac12)X_i+v_LX_L+E_v,\qquad
 |E_v|\le\tfrac32 ,
\]
where the sum starts at nonhomogeneous index one. Indeed subtracting the sampler's floor of the half-sum and the public center's floor leaves errors bounded by $1/2$ for the first floor and by one for the second. Before these errors, the centered independent sum has exact variance
\[
 V_v=\frac{G_\diamond^2-1}{12}+
      \frac{\sum_{i<L}(w_i^2-1)}{48}
      +\frac{v_L(G^2-1)}{12}.
\]
The ordinary coefficient magnitude is $1/2$ for each Boolean entry and $v_L^2=v_L$, which proves the formula without a witness premise. The deterministic interval bound in Bsearch gives $|z_v|\le B_{\rm search}$ on the entire support, using only the coordinate widths and Booleanity. Minkowski's inequality gives $\mathbb E[z_v^2]\le(\sqrt{V_v}+3/2)^2$ even when the floor errors are correlated with the box. The bound also gives a unique signed representative by $2B_{\rm search}<q$.

This proves the centered case of Lemma 5.5 on the entire stated Boolean domain for the actual $r$, without conditioning on mask coins or on orthogonality. For the independent-coordinate convention from Figure [enc], replace the homogeneous draw by an independent $G_\diamond$-point draw and center at the nearest integer to the sum of the selected draw means. The variance before flooring is $(G_\diamond^2-1+\sum_{i\ge1}v_i(w_i^2-1))/12$. All centered support remains within $B_{\rm search}$ by the same width bound, and the moment is at most the square of the square root of that variance plus $1/2$. With common widths $g$ this gives the original independent-coordinate constant. The scored construction uses the centered case above.

For the actual decoded value, the private cell masks in C7 vanish for each tagged witness variant, leaving the bounded integer projection just proved on the full domain. The proof of expected search work below is for these three ordinary logs and the exact rare fallback. Thus the bounded range result and the honest group cancellation have distinct hypotheses and are both established.

### A shifted grid and the finite concurrent search

For base $P\ne0$, target $Q=xP$ and $|x|\le B=B_{\rm search}$, take a public integer width $b$ and ratio $r_s$ specified below. Draw an independent uniform 256-bit integer and set $\delta$ to its residue modulo $2b$ minus $b$. This requires a fixed number of bits and no rejection. The ideal comparison distribution takes $\delta$ exactly uniform on $\{-b,\ldots,b-1\}$. If $2^{256}=a(2b)+r$, each residue has either $a$ or $a+1$ preimages, so the total variation from ideal is at most $2b/2^{256}$. This draw is private decoder randomness and leaves the correctness of the exact bounded index search unchanged.

Baby entries are $iP$ for $0\le i\le b$. Giant centers are $\delta,\delta+2b,\delta-2b,\delta+4b,\delta-4b,\ldots$, omitting centers whose radius-$b$ cells miss $[-B,B]$. The giant entry at center $c$ is $Q-cP$. Compare the two lists up to inversion whenever a new entry is inserted, keeping all earlier entries in both lists. Only baby--giant pairs are compared. Test both bounded answers $c+i,c-i$ as necessary by exact exponentiation. Width, shift multiple and strides are prepared before [full-search]. The nearest center has a unique chosen integer residual in $\{-b,\ldots,b-1\}$ if endpoint ties use that set. Its nominal giant ordinal $J$ satisfies $J\le |x|/b+2$, since it differs from $\delta$ by $2bk$ with $|k|\le (|x|+|\delta|+b)/(2b)$. No omitted center increases the number of earlier insertions.

Schedule baby $i$ at time $i/(r_s b)$ and giant with nominal ordinal $j$ at time $j/b$. Prefer babies on a tie. A missing giant has no work and can be skipped in the index schedule. For the nearest center put $I$ for the absolute residual, $u=J/b$, $z=I/b$ and $v=\max(u,z/r_s)$. Both planned entries are available by $v$, with total count at most $bH(z,u)+2$, where
\[
 h(v)=\min(r_s v,1),\qquad H(z,u)=h(v)+v.
\]
The count includes initial index zero in each list. For fixed $z$, $H$ is increasing in $u$. As a function of $z\in[0,1]$ it has Lipschitz constant at most $1+1/r_s\le2$, because when the baby determines $v$ it equals $(1+1/r_s)z$.

For a fixed $x$ under the ideal shift, the residual is uniform on the complete set $\{-b,\ldots,b-1\}$, by reduction modulo $2b$. This is exact for every $x$, without incomplete endpoint cells. With $U$ uniform on $[0,1]$, $I\le bU+1$ in stochastic order since for $0\le y<b$ its cumulative probability is $(2\lfloor y\rfloor+1)/(2b)\ge\max(0,(y-1)/b)$. For every shift, $u\le |x|/b^2+2/b$, a bound independent of the residual. Define $f(u)=\int_0^1 H(z,u)\,dz$. Averaging the planned count gives at most $bf(|x|/b^2+2/b)+4$: the Lipschitz bound contributes the extra two. Direct integration gives
\[
 f(u)=\begin{cases}
 (1+1/r_s)/2+r_s(1+r_s)u^2/2, & 0\le u\le 1/r_s,\\
 1+u,&u\ge 1/r_s.
 \end{cases}
\]
At the boundary the two agree. Before it the derivative is $r_s(1+r_s)u$ and after it is one. For $1\le r_s\le61/50$, $f$ is increasing, at most 3-Lipschitz, and $f(u)\le2+u$. Thus the conditional expected count is at most $bf(|x|/b^2)+10$. For the widths below, $2\le b\le B$ and $b<2^{80}$, from $b^2<240g$ and $g<2^{150}$. Each full list computation has at most $b+1$ babies and $B/b+3$ giants since the latter centers are in $[-B-b,B+b]$ with spacing $2b$. Each traversal has fewer than $16B$ candidate entries. Switching all three traversals to the actual 256-bit shift changes their total expectation by at most $3\cdot16B\,2^{81}/2^{256}<1$ over the triple, using $B<2^{169}$. This comparison can be made one search at a time with its own ideal shift, since the first returned value is exact under every shift, so the targets for the next searches are the same.

### The primary anchor distribution

The exterior part of the unrounded primary anchor is
\[
 S=\sum_{i=1}^{N}(v_i-1/2)X_i,\qquad X_i=u_i-(g+3)/2.
\]
It is centered, with independent symmetric summands and variance $\sigma_S^2=N(g^2-1)/48$. Divide each summand by $\sigma_S$ to get $Y_i$, with variance $v_i'=1/N$. Then $\sum_i v_i'=1$ and $v_{\max}=1/N\le1/90000$ on the fixed shape. The bounded uniform support gives $|Y_i|^2\le3v_i'$, so $\mathbb E Y_i^4\le3(v_i')^2$.

Write $\phi_i(t)=\mathbb E\cos(tY_i)$, $\psi_i(t)=\exp(-v_i't^2/2)$. For $0\le t\le300$ and $N\ge359994$, put $w_i=v_i't^2\le1$. Both $\phi_i(t)$ and $\psi_i(t)$ belong to $[1-w_i/2,1-w_i/2+w_i^2/8]$. For cosine the lower bound follows from $1-\cos x\le x^2/2$, and the upper bound follows from Taylor's theorem to degree three with fourth derivative at most one and the fourth-moment estimate above. For the exponential use Taylor's theorem with its second derivative at most one on the nonnegative half-axis for $\exp(-x)$. Both functions are nonnegative on this interval and at most $1-3w_i/8\le \exp(-w_i/3)$. Symmetry and independence make $\phi=\prod_i\phi_i$ the characteristic function of $S/σ_S$. The product $\psi=\prod_i\psi_i$ is the characteristic function of a standard normal. Telescoping the products, using one difference $|\phi_i-\psi_i|\le w_i^2/8$ and bounding each other factor by its exponential, yields
\[
 |\phi(t)-\psi(t)|
 \le \frac{t^4}{8}\sum_i(v_i')^2
          \exp(-(1-v_{\max})t^2/3)
 \le \frac{t^4}{720000}\exp(-t^2/4).
\]
The last inequality uses $v_{\max}\le1/90000$, $\sum_i(v_i')^2\le v_{\max}$, and $1-v_{\max}\ge3/4$.

For real $x$ the absolute-value integral is
\[
 |x|=\frac2π\int_0^\infty\frac{1-\cos(tx)}{t^2}\,dt .
\]
Scale by $|x|$ and integrate by parts. The sine integral is $π/2$: damping by $e^{-at}$ gives $\arctan(1/a)$ by differentiation and the limit at infinity. Integration by parts bounds the tail uniformly by $2/T$, allowing $a\downarrow0$. Tonelli and the characteristic-function comparison give the corresponding bound for expected absolute values.

For the scored range $359994\le N\le479993$ and $g\ge10^{12}$, the cosine bound can be continued beyond frequency 300. Each of the $N$ ordinary summands has spacing $1/(2σ_S)$ after normalization, up to sign, with distribution symmetric about zero. The finite geometric sum yields its characteristic function
\[
 \frac{\sin(gu)}{g\sin u},\ u=\frac{t}{4σ_S}.
\]
Here $σ_S/g\le100$ by $N\le480000$. Also $σ_S\ge g$ since $g\ge2$ and $N\ge360000$. Thus $300\le t\le10^6$ gives $gu\ge3/4$ and $0<u<1/100$. The function $\sin v/v$ decreases from 1 on $[0,π]$: the derivative numerator $v\cos v-\sin v$ is zero at zero and has derivative $-v\sin v\le0$ there. For $v\geπ$, its absolute value is at most $1/π$. Taylor's bound on $\sin(3/4)/(3/4)$ and the lower bound $\sin u\ge u-u^3/6$ therefore give
\[
 \left|\frac{\sin(gu)}{g\sin u}\right|
 \le \frac{1-(3/4)^2/6+(3/4)^4/120}{1-(1/100)^2/6}<\frac{91}{100}.
\]
Both Taylor bounds follow from the alternating power series on the given fixed intervals. Since $(91/100)^8<1/2$ and $N\ge320$, the product of the ordinary factors is bounded in absolute value by $2^{-40}$ on this frequency interval. The normal factor is also at most $2^{-40}$ for $t\ge300$. Thus the middle integral contributes less than $2^{-40}$ after its $2/π$ normalization. The tail above $10^6$ contributes at most $4/(π10^6)$.

For the numerical bounds below we use $π>314159/100000$. It follows from $π/4=4\arctan(1/5)-\arctan(1/239)$ by using the alternating series through $-x^7/7$ for the first arctangent and the upper bound $x$ for the second.

By integrating the bound up to 300, the contribution to $(2/\pi)\int_0^\infty|\phi(t)-\psi(t)|\,dt/t^2$ there is at most $4/(\sqrt\pi\,720000)$, because $\int_0^\infty t^2 e^{-t^2/4}\,dt=2\sqrt\pi$ by integration by parts and the Gaussian integral. With the two remaining bounds just proved, the total is less than $1/150000$. For any $v\ge0$, the identity
\[
 (|x|-v)_+=(|x-v|+|x+v|)/2-v
\]
and the absolute-value integral show that the difference in expectations of $(|S/\sigma_S|-v)_+$ and $(|G|-v)_+$ for a standard normal $G$ has magnitude at most $1/150000$: the factor multiplying the difference of characteristic functions is $\cos(tv)$ of absolute value at most one.

For the actual primary anchor the exterior sum $S$ just considered is independent of the remaining unrounded centered sum $T$, because all integer box draws are independent. The latter includes the $A+2$ completion and first-two-tag draws with coefficients of magnitude $1/2$, and the diamond with coefficient one. Put
\[
 M=N+\frac{5534131}{80}+2\kappa^2+4\kappa_\diamond^2,\qquad
 \sigma^2=\operatorname{Var}(S+T)=\frac{g^2M-(N+A+6)}{48},\qquad
 b_0=\frac{\operatorname{Var}(S)}{\sigma^2}>\frac{N-1}{M}>\frac{7}{20} .
\]
Both strict bounds follow from $g^2>N+A+6$ and the exact fixed-shape comparison. With $v_i$ the variances of the independent normalized summands of $T/\sigma$,
\[
 \sum_i v_i^2<
 \frac{\frac{165645686150923}{80000000}+2\kappa^4+16\kappa_\diamond^4}{(M-1)^2}
 =\mathrm{\frac{1128463494843647}{85412294956197526564}}<\frac1{4500}.
\]
An output draw at layer multiplier $w$ has variance $(w^2g^2-1)/48$ after its half coefficient. The wide balance and two tag variances use $\kappa$. The diamond variance is $(\kappa_\diamond^2g^2-1)/12$. The denominator bound follows from $g^2>N+A+6$. These comparisons use the displayed rational widths and $A=\mathrm{5900}$.

Write $\phi_S,\phi_T$ for the characteristic functions of $S/\sigma$ and $T/\sigma$. The normalized Fourier integral for $\phi_S-e^{-b_0t^2/2}$ is bounded by $1/150000$ using the exterior comparison above, after rescaling the integral by $\sqrt{b_0}\le1$. Multiplication by $\phi_T$ cannot increase its absolute integrand. For each summand of $T/\sigma$, the centered uniform law is symmetric and its fourth moment is at most $3v_i^2$, because its squared maximum absolute value is at most three times its variance. Its characteristic function and its Gaussian factor both lie in $[1-v_i t^2/2,1-v_i t^2/2+v_i^2t^4/8]$ for all real $t$ by the cosine and exponential Taylor inequalities. Telescoping these factors, whose moduli are at most one, gives
\[
 |\phi_T(t)-e^{-(1-b_0)t^2/2}|\le \frac{t^4}{8}\sum_i v_i^2.
\]
Multiplying by $e^{-b_0t^2/2}$ and integrating with weight $(2/\pi)t^{-2}$ gives a normalized error at most
\[
 \frac{\sum_i v_i^2}{16\sqrt{\pi}(b_0/2)^{3/2}}
 < \frac35\sum_i v_i^2 <\frac{3}{5\cdot4500}.
\]
The Gaussian moment integral follows by integration by parts and scaling. Its denominator is greater than $5/3$, since $\pi>3$, $b_0/2>7/40$, and $256\cdot3(7/40)^3>25/9$ by integer multiplication. Including the exterior error gives less than $1/150000+3/(5\cdot4500)<1/7000$. The positive-part identity gives this bound uniformly in the threshold.

### Local mass of the primary integer anchor

Let $K=\sum_{i=1}^{L-1}(2v_i-1)r_i$ for the primary tag corner , let \(r_\diamond\) denote the diamond coin \(u_\diamond\), and put $\mu_K=\mathbb E K$, $s_K^2=\operatorname{Var}K$. The integer identity $X=A_0-c_v+r_\diamond+\lceil K/2\rceil$ follows because $\sum v_i r_i$ is an integer and the first floor in Bsearch subtracts half the sum of the ordinary draws. The last tag is zero here. Write $M=N+\frac{704018621}{10000}$, so $\sigma_F^2=g^2M/48$. The actual widths give
\[
 s_K^2/g^2 = (M-4\kappa^2-(N+A+2)/g^2)/12 .
\]
The sum of the fourth powers of the width multipliers is \(\frac{1018265082320063}{400000000}\), using multiplier one on exteriors, the stated layer widths on intermediate and terminal bits, and the common multiplier of the wide balance draws and two tags. Here $g^2>N+A+2$. The exact rational width checks yield
\[
 196<s_K/g<350,\qquad (1993/2000)^2 M<M-4\kappa^2-1,\qquad
 \frac{\frac{1018265082320063}{400000000}+1}{1760\cdot196^4}<\frac1{50000},
 \qquad 14\kappa<2(196),\qquad \kappa<196/7 .
\]
These are direct powers and products of the displayed positive rationals. In particular $s_K>(1993/1000)\sigma_F$.

Inverting the characteristic function of the centered integer sum on one period, the atom times $s_K$ differs from the corresponding standard normal density $\varphi((j-\mu_K)/s_K)$ by at most $1/\pi$ times the positive-frequency integral of the absolute characteristic-function difference. This follows from orthogonality of $e^{it(k-j)/s_K}$ on $[-\pi s_K,\pi s_K]$ and the Gaussian Fourier integral. The centered factor for a draw of width $w$ is $\operatorname{sinc}(wt/(2s_K))/\operatorname{sinc}(t/(2s_K))$ by the finite geometric series, unchanged under negation. On $|x|\le1$ the logarithm of $\operatorname{sinc}x$ lies between $-x^2/6-x^4/110$ and $-x^2/6$. The lower Taylor bound gives $\operatorname{sinc}x\ge1-x^2/6+(41/5040)x^4$ by retaining the term $-x^6/5040$ and using $x^2\le1$. For $y=x^2/6-(41/5040)x^4$ in $[0,1/6]$, $\log(1-y)\ge-y-y^2/[2(1-y)]$. Since the quadratic penalty is at most $x^4/60$, the fourth-order loss is at most $(43/5040)x^4<x^4/110$. For the upper bound, the fourth Taylor upper polynomial is at most $e^{-x^2/6}$ by using the alternating exponential lower polynomial through degree three in $x^2/6$.

On $0\le t\le14$, every argument is at most one by the width checks. The quadratic terms of the log product give exactly $-t^2/2$. The remainder in magnitude is below $t^4/50000$ because the width numerator fourth powers are bounded by the displayed sum, plus the denominator contribution $(N+A+2)/g^4<1$. The positive part of the log error is below $t^2/100$: it can only come from the common denominators, and their full log correction is at most $(N+A+2)t^2/(20s_K^2)<t^2/100$ by the same log bound. Thus pointwise the difference is below $(t^4/50000)e^{-49t^2/100}$. Its normalized integral, extended to infinity, is
\[
 \frac3{8\cdot50000(49/100)^{5/2}\sqrt\pi}
 <\frac1{38000}
\]
by $\pi>3$ and squaring.

On $14\le t\le300$ retain only the $N$ exterior factors. Their numerator arguments are below one and their quadratic variance fraction is above $(N-1)/M>7/20$. The denominator correction just bounded is still below $t^2/100$, so their product is below $e^{-t^2/7}$. Its integral is at most $(7/28)e^{-196/7}<2^{-42}$ by $t^2\ge196+28(t-14)$ and $\log2<7/10$ (the exponential series through degree three at $7/10$ exceeds two). On $300\le t\le4000$ the exterior numerator argument is at least $2/5$, while the denominator argument is below $11/g$. The absolute numerator sinc is below $974/1000$ by the Taylor bound at $2/5$, its monotonicity up to $\pi$ and the bound $1/\pi$ beyond. The denominator is above $99/100$ by the quadratic Taylor lower bound. Their ratio is below $99/100$, and the integral of all exterior factors is below $3700(99/100)^N<2^{-100}$. In the remaining interval through $\pi s_K$, concavity of sine on $[0,\pi/2]$ bounds the same ratio by $\pi s_K/(gt)<1400/t$. Integrating its $N$-th power from 4000 gives less than $1400\cdot2^{-(N-1)}/(N-1)$. Finally the standard normal Fourier tail above 14 is at most $e^{-98}/14$. The combined tail is less than $2^{-41}$. This establishes the uniform local comparison error $1/37000$ for $K$.

### Uniform local comparison for the exact anchor

Let $s=s_K/2$ and $D_\diamond=r_\diamond-\mathbb E r_\diamond$. Each value $X=x$ corresponds, conditional on the diamond draw, to two consecutive $K$ values by the ceiling identity. After normalizing by $s_K$ their deviations from the mean differ from $(x-D_\diamond)/s$ by at most $3/s_K$, since the public center rounds down by less than one. With $\widehat\sigma=b^2/A_*$ for the width below, the local bound already established gives
\[
 \left|\widehat\sigma\Pr[X=x]
 -\frac{\widehat\sigma}{s}\,
      \mathbb E\varphi\big((x-D_\diamond)/s\big)\right|
 \le \frac{\widehat\sigma}{s}\left(\frac1{37000}+\frac3{s_K}\right).
\]
Here $|\varphi'|\le1$ by its derivative $-z\varphi(z)$ and $\varphi(0)<2/5$.

Replace $D_\diamond/s$ by an independent centered Gaussian $Z$ of the same variance $v$. Put $a_\diamond=1/7$. Since $s_K>196g$ and $\kappa_\diamond<196(1/7)$, the absolute scaled box endpoints are below $a_\diamond$. The variance is at most $a_\diamond^2/3$. All odd moments vanish. Put $m=G_\diamond$. In unscaled units add a uniform jitter $J$ on $[-1/2,1/2]$. The sum $D_\diamond+J$ is continuous uniform on $[-m/2,m/2]$, so its fourth moment is $m^4/80$. Expanding by independence gives
\[
 \mathbb E D_\diamond^4=m^4/80
    -6\big((m^2-1)/12\big)(1/12)-1/80
    =\frac{(m^2-1)(3m^2-7)}{240}.
\]
Thus the difference of the scaled fourth moments is
\[
 3v^2-\mathbb E(D_\diamond/s)^4
  =\frac{m^4-1}{120s^4}\le \frac{2}{15}a_\diamond^4.
\]
The sixth moment of the scaled uniform is at most $a_\diamond^6/7$ by Jensen's inequality after adding the same jitter, and the Gaussian has sixth moment $15v^3\le5a_\diamond^6/9$ by integration by parts.

The Gaussian Fourier integral can be differentiated to degrees four and six by absolute integrability. Each derivative in absolute value is bounded by the integral of $|t|^j e^{-t^2/2}$ divided by $2\pi$. By integration by parts these integrals give $3\varphi(0)<6/5$ and $15\varphi(0)<6$, respectively. Applying Taylor's degree-five formula to $\varphi(x/s-y)$ in $y$, the constant and quadratic terms cancel, as do all odd terms. The fourth-moment difference and sixth-order remainders give error at most
\[
 \frac{(6/5)(2/15)a_\diamond^4}{4!}
   +\frac{6(1/7+5/9)a_\diamond^6}{6!}
  = a_\diamond^4/150+(11/1890)a_\diamond^6 .
\]

The convolution with the replacement normal equals $(s/\widetilde\sigma)\varphi(x/\widetilde\sigma)$ by completing the square in the Gaussian integral, where $\widetilde\sigma^2=s^2+(G_\diamond^2-1)/12$. The exact width expression gives $\widetilde\sigma^2=\sigma_F^2-(N+A+6)/48$. For $b=\lceil\sqrt{A_*\sigma_F}\rceil>2^{24}$, the rounding gives $\widehat\sigma/\sigma_F<1+2^{-22}$, since its ratio is at most $(1+1/(b-1))^2$. The omitted variance gives $\sigma_F/\widetilde\sigma<1+2^{-64}$ from $g\ge2^{64}$. Consequently $\widehat\sigma/\widetilde\sigma<1+2^{-21}$ and $\widehat\sigma/s<1004/1000$ by $s_K>(1993/1000)\sigma_F$. To compare the scaled densities, the derivative of $r\varphi(rz)$ in $r$ is $(1-r^2z^2)\varphi(rz)$ of absolute value below one, using $z^2e^{-z^2/2}\le2/e$. Together these bounds give uniformly in $x$
\[
 \left|\widehat\sigma\Pr[X=x]-\varphi(x/\widehat\sigma)\right|
 \le\frac{1004}{1000}\left(\frac1{37000}
           +\frac3{196g}+(1/7)^4/150+(11/1890)(1/7)^6\right)+2^{-21}
 <\frac1{24000}.
\]

### Two-slope staggered anchor schedule and ordinary tail

Use \(A_*=25/16\), \(b=\lceil\sqrt{A_*\sigma_F}\rceil\), and \(U=V=3\). The signed centers through \(t_A=\lfloor Ub/2\rfloor\) are \(C_i=2bi+(i-1)1_{i\ {\rm odd}}\) and \(-C_i\), the same staggered centers as for the increments. Above \(t_A\) use \(C_i=2bi\) and its negative. Emit center zero once and continue in signed ordinal order \(2i,2i+1\). Compare distinct-center midpoints only among the staggered prefix. The search retains centers whose radius-\(7b/4+2\) cells can meet \([-B,B]\); the centers partition the entire actual search interval into covered gaps at the final radius. The bound \(b^2<300g\) follows from \(\sigma_F/g<180\) and the ceiling, and gives the required \(2\le b\le B\) and cutoff separation.

Through ordinal \(bu\), \(0\le u\le U\), insert babies through \(bh(u)\) for \(h(u)=(11/12)u\) up to \(t_0=6/7\), and \(h(u)=11/14+(9/20)(u-t_0)\) thereafter, preferring babies at ties. At \(U\) add two final baby indices and fix the radius thereafter. Here \(h(U)=7/4=1+U/4\). The largest staggered gap is at most \(2b+t_A+2\), including the transition to the regular tail; the final radius is at least half that gap. The unchanged exact sign-class comparison and integer verification apply to each candidate. There are four staggered giant streams and two regular tail streams.

### Bound on anchor prefix survival

Fix \(0\le u\le U=V=3\) and the current baby radius \(bh\), and put \(t=\max(0,\lfloor(bu-8)/2\rfloor)\). When \(t>0\), the largest signed ordinal through \(t\) is \(2t+1\le bu-7\), so both signs have arrived. Use only complete gaps between \(C_k\) and \(C_{k+1}\) for \(0\le k<t\) and their reflections. When \(t=0\) take the list of gaps to be empty. For a selected positive gap let \(d=2k+1,\ \xi=d/b,\ \eta=(x-bd)/b\). In particular \(\xi\le u\). Set
\[
 (L,R)=
 \begin{cases}
 (-1,1+\xi/2),&k\ {\rm even},\\
 (-1+\xi/2,1),&k\ {\rm odd}.
 \end{cases}
\]
These are ideal endpoints. The actual endpoints in \(\eta\) are \((-1,1+\xi/2-1/(2b))\) for even \(k\), and \((-1+\xi/2-3/(2b),1)\) for odd \(k\), by substituting in \(C_k,C_{k+1}\). Hence each endpoint moves by less than \(2/b\). Both ideal gaps have center \(\xi/4\) and radii \(1+\xi/4\) and \(1-\xi/4\), respectively.

Every integer \(r=x-bd\) in \([(d-t+1)/2,(t-1)/2]\) gives a hit by the following actual center pairs. For \(r\ge0\), put \(i=2r+1\), odd and at most \(t\). If \(i\le d\) use \(C_i,C_{d-i}\), where \(d-i\) is even and at most \(t\) by the lower bound on \(r\). If \(i>d\), use \(C_i,-C_{i-d}\), with even index \(i-d\le t\). For \(r<0\), put \(i=1-2r\) and use \(C_{d+i},-C_i\), where \(d+i\le t\) by the lower bound on \(r\). In all three cases the displayed center formula gives sum \(2bd+2r\), and the two centers are distinct. Reflect both centers for the negative side. That interval can be empty. In \(\eta=r/b\), compare it to the ideal midpoint interval
\[
 I=[\xi/2-u/4,u/4].
\]
Both actual endpoints move inward from the corresponding ideal endpoints by the same amount
\[
 \delta=\frac{bu/2-t+1}{2b},\qquad 0\le\delta\le3/b.
\]
Thus the real actual interval is \(I'=[\inf I+\delta,\sup I-\delta]\) if the endpoints are in order, and empty otherwise. In the latter case \(|I|<2\delta\le6/b\). In the former case \(I\setminus I'\) has length at most \(2\delta\le6/b\), even if \(I'\) contains no integer point. Integer rounding for that case is counted below. This applies even at the last selected gap and for either parity. The ideal interval \(I\) has center \(\xi/4\), and its radius \((u-\xi)/4\) is at most \(1-\xi/4\) because \(u\le3<4\). Thus it lies within either ideal gap.

For the ideal ordinary coverage in a gap use the portions of \([L,L+h]\) and \([R-h,R]\) in \([L,R]\). Its complement there is an interval centered at \(\xi/4\), with radius \((1\pm\xi/4-h)_+\) for the two parities. Removing the concentric ideal midpoint interval \(I\) leaves length
\[
 2(1-u/4+\xi/2-h)_+\quad\hbox{or}\quad
 2(1-u/4-h)_+
\]
respectively. This equality is for the ideal real sets. Below we compare the actual covered integers to the ideal union, including empty actual midpoint intervals. After \(U\), the fixed radius \(h=7/4>1\) gives full ordinary coverage once the two ordinary centers of each tail gap are present.

For a standard normal put $F(t)=2\int_0^{A_*t}\varphi(z)\,dz$, $t=\min(u,U)$ and $c=1-t/4-h$. The ideal survival is
\[
 S(u,h)=1-F(u)+J(t,h),\qquad
 J(t,h)=A_*\int_0^t \varphi(A_*\xi)\big((c+\xi/2)_++c_+\big)\,d\xi.
\]
The factor in the integral uses odd-index gaps of both parities and both signs. For a positive gap the width is $b$ times its normalized length, and the number of gaps per unit of $\xi$ is $b/2$. The negative side doubles this count. The sum of the two parity lengths divided by two yields the integrand. The first term is the normal mass beyond the giant reach. The expression for $u\ge U$ uses the same midpoint prefix and full ordinary coverage between $U$ and $u$.

Compare the ideal covered union in each selected gap to the actual real union obtained from its two ordinary bands of radius \(\lfloor bh\rfloor/b\) and \(I'\), all clipped to the actual gap. Use half-open gaps for integer counting. The part of the ideal gap outside the actual gap has length below \(4/b\). In the common gap the ordinary band at either endpoint loses at most \(5/b\), since one of its edges moves by at most \(2/b\) and the other by at most \(3/b\) including the baby floor. The two bands together lose at most \(10/b\). Independently, the lost part of the ideal midpoint interval in that common gap has length at most \(6/b\), by the preceding explicit cases for \(I'\). The union can lose no more than the sum of these lengths. The actual clipped union has at most three intervals. Each interval of length \(L'\) in unnormalized integer coordinates has at least \(L'-2\) integers, regardless of its open or closed endpoints, and an empty interval contributes zero. Thus the actual count is at least \(b\) times the ideal covered length minus \(4+10+6+6=26\) integers. Reflection gives the same bound on the negative side.

Every point in the selected positive gap has \(|x-bd|\le(5/2)b\), since \(0\le\xi\le3\) and the displayed actual endpoints have magnitude at most \(5/2\). Use the same bound after reflection. Each gap has fewer than \(4b\) integers. Since \(|\varphi'|\le1\), replacing its Gaussian weight by the value at \(bd\) changes each term by at most \((5/2)A_*/b\). The weighted deficit is at most
\[
 26(2/5)+4b\,(5/2) A_*/b=26(2/5)+10A_*<29 .
\]
There are at most \(Vb+4\) gaps over both signs. Dividing by \(\widehat\sigma=b^2/A_*\) makes this deficit below \(145/b\). Half-open choices make neighboring integer gaps disjoint; the one potential duplicate at zero after reflection is handled separately below.

For the comparison at each \(0\le u\le V=U\), use only complete gaps between centers indexed \(0\) through \(t=\max(0,\lfloor(bu-8)/2\rfloor)\), whose signs have already arrived. Assign every positive-side integer to a half-open gap \([C_k,C_{k+1})\), and reflect it for the negative side, removing the possible duplicate at zero. The one endpoint of each half-open gap is included in the earlier six-integer allowance for rounding interval endpoints.

For fixed \(u,h\), let \(\ell_+(\xi)\) and \(\ell_-(\xi)\) be the covered ideal lengths in the even and odd gaps. They equal \(2+\xi/2\) and \(2-\xi/2\), respectively, less the displayed unhit lengths for their parities. Thus they are each at most \(7/2\) and 2-Lipschitz, by the slopes of these affine functions and the positive parts. Set \(f_\pm(\xi)=\ell_\pm(\xi)\varphi(A_*\xi)\). Their Lipschitz constants are at most \((7/2)A_*+2(2/5)<7\). Form \(p=\lfloor t/2\rfloor\) pairs. For \(j=0,\dots,p-1\), the exact mesh interval is
\[
 I_j=[4j/b,4(j+1)/b],
\]
with even-gap sample \(x_j=(4j+1)/b\) and odd-gap sample \(y_j=(4j+3)/b\). Shared endpoints between intervals have measure zero. The sample weights are one for each parity. In fact
\[
 \frac b2\int_{I_j}\frac{f_+(\xi)+f_-(\xi)}2\,d\xi
 =\frac b4\int_{I_j}f_+(\xi)\,d\xi
  +\frac b4\int_{I_j}f_-(\xi)\,d\xi .
\]
Since each integral on the right averages over an interval of length \(4/b\), any point there has distance at most \(4/b\) from either sample. The absolute difference from \(f_+(x_j)+f_-(y_j)\) is therefore at most \(56/b\). The common normalization for the discrete sum is \(2A_*/b\), from both signs, a factor \(b\) converting normalized covered length to integer length, and division by \(\widehat\sigma=b^2/A_*\). As \(p\le Vb/4\), the normalized mesh error is at most \((2A_*/b)(Vb/4)(56/b)<132/b\).

These pairs cover \([0,4p/b]\), with \(4p/b\ge2t/b-2/b\ge u-12/b\) and \(4p/b\le u\). This includes empty meshes by the same inequality. On the omitted interval the averaged density-weighted length is at most \((7/2)(2/5)\), so the contribution after scaling by \(A_*\) is below \(27/b\). The full averaged integral scaled by \(A_*\) equals \(F(u)-J(u,h)\), because the average of the two complete lengths is two. No ordinary-tail gaps enter these prefix estimates. Removing the duplicate at zero costs below \(1/b\). With the separate \(145/b\) gap-perturbation bound, the finite loss is below \(335/b\).

At prefix time $u$ the compared set is contained in $[-ub^2-4b,ub^2+4b]$. Indeed the retained gaps are between safely emitted centers and each such center has magnitude at most $ub^2+ub/2$; the displayed interval also allows the endpoint rounding. Thus at most $2ub^2+8b+1$ positions contribute to the local comparison. Its error is at most $Δ_{\rm loc}(u)=A_*(2u+8/b+1/b^2)/24000$. The probability of no hit on the uninterrupted prefix is at most $S(u,h(u))+Δ_{\rm loc}(u)+335/b$.

On this path the absolute variation rate of $S(u,h(u))$ is at most six. For $u\le U$, the two terms from differentiating the integration endpoints have sum in absolute value at most $2A_*(2/5)(1+U/4)$, the derivative of $F$ is bounded by $2A_*(2/5)$, and variation in the integrand at fixed $\xi$ is bounded by $1/4+h'(u)$ against total normalized mass at most one. For $u\ge U$ use the same mass bound with derivative $h'(u)$ and $|F'|\le2A_*(2/5)$. All slopes of $h$ are in $[0,2]$. The positive-part functions are Lipschitz, so these bounds hold across their breakpoints as well. Prefix lag of at most two grid time units costs at most $12/b$. The separate giant and baby meshes on each segment differ from the integral of $S+Δ_{\rm loc}$ by at most six times the length of that segment per mesh, apart from one partial interval at each end. Indeed the three displayed bounds on the variation rate of $S$ sum to at most $2A_*(2/5)(1+U/4)+2A_*(2/5)+1/4+11/12<5$, and $Δ_{\rm loc}$ has slope $2A_*/24000<1$. In one complete interval the range of $S+Δ_{\rm loc}$ is therefore bounded by six times its width in giant time. Summing those widths gives the stated bound. The bound $S+Δ_{\rm loc}$ is below $1+1/2500$, so the eight partial intervals add at most nine candidates. Thus both meshes together cost at most $12U+9=45$ candidates, including their partial intervals for both segments. The main prefix error per candidate, including lag, is below $350/b$. The prefix has at most $(19/4)b+4$ candidates before the two final babies. The total discrete allowance is below 1800, since $350(19/4+4/b)+45+2<1800$.

### Two endpoint integrals for the staggered anchor

Put \(A=A_*=25/16\), \(t_0=6/7\), \(U=3\), \(a=11/12\), and \(d=9/20\). The two baby slopes are \(a,d\). Then \(c=1-u/4-h(u)\) equals \(1-7u/6\) on the first segment and \(3/5-7u/10\) on the second. It vanishes at \(t_0\). Write \(P(z)=\int_0^z e^{-x^2/2}dx\), \(E(z)=e^{-z^2/2}\), \(p_*=\varphi(0)\), and \(z_0=At_0=75/56,\ z_1=AU=75/16\). For \(u\ge t_0\), set \(L=-2Ac=(7A/5)(u-t_0)\); it rises from zero to \(z_1\), with \(L\le Au\). Integrating the positive parts in \(J\) gives
\[
(S-1)/p_*=\begin{cases}
 -(7u/3)P(Au)+(1-E(Au))/(2A),&u\le t_0,\\
 -(7/5+7u/10)P(Au)+(L/(2A))P(L)+(E(L)-E(Au))/(2A),&u\ge t_0.
\end{cases}
\]
Indeed the first line uses both terms throughout the integral. In the second, only the term \(c+\xi/2\) survives, on \(\xi\ge L/A\). The integral of the term linear in \(\xi\) uses \(E'(z)=-zE(z)\).

Define \(G_0(z)=zP(z)+E(z)\) and \(G_1(z)=((z^2-1)P(z)+zE(z))/2\). Direct differentiation gives \(G_0'=P\) and \(G_1'=zP\). Denote the integral of \((S-1)/p_*\) over the two segments by \(I_0,I_1\). The first is
\[
 I_0=\frac{t_0}{2A}-\frac{7G_1(z_0)}{3A^2}-\frac{P(z_0)}{2A^2}.
\]
On the second segment \(dL/du=7A/5\). Integrate each term to obtain
\[
 I_1=-\frac7{5A}[G_0]_{z_0}^{z_1}
     -\frac7{10A^2}[G_1]_{z_0}^{z_1}
     +\frac5{14A^2}G_1(z_1)
     +\frac5{14A^2}P(z_1)-\frac{[P]_{z_0}^{z_1}}{2A^2}.
\]
Here \(G_1(0)=P(0)=0\). The normalized main expected count is
\(U+h(U)+p_*((1+a)I_0+(1+d)I_1)\).

With the final baby radius fixed, the ordinary tail contributes at most
\[
 \frac bA\big(\mathbb E(|Z|-z_1)_++1/7000\big)+6
\]
for standard normal \(Z\). The nearest signed ordinal is at most \(|x|/b+3\), so charge \((|x|/b-Ub)_++4\) and use the uniform positive-part comparison and the \(3/2\) rounding allowance. Using \(\sigma_F\le b^2/A\) only increases the bound on this positive part. Integration by parts gives \((\mathbb E(|Z|-z_1)_+)/A=2p_*G_0(z_1)/A-U\). Thus the combined normal coefficient of \(b\) is \(7/4+p_*H\), with
\[
\begin{aligned}
 H&=(1+a)I_0+(1+d)I_1+2G_0(z_1)/A\\
  &=\frac{92}{175}
  +\frac{(1+d)7}{5A}G_0(z_0)
  +\frac{-(1+a)7/3+(1+d)7/10}{A^2}G_1(z_0)
  +\frac{d-a}{2A^2}P(z_0)\\
  &\quad+\frac{2-(1+d)7/5}{A}G_0(z_1)
  +\frac{(1+d)(5/14-7/10)}{A^2}G_1(z_1)
  +\frac{(1+d)(5/14-1/2)}{A^2}P(z_1)\\
  &=\frac{92}{175}+\frac{608887}{562500}P(z_0)+\frac{658}{1875}E(z_0)
     -\frac{1010701}{437500}P(z_1)-\frac{2172}{4375}E(z_1).
\end{aligned}
\]
The displayed intermediate line keeps the two endpoints separate, and the last line substitutes the two definitions of \(G_0,G_1\).

At \(z_0=75/56\) the Taylor polynomials through degree six in \(-z_0^2/2\) bound \(E,P\) above by the Taylor remainder sign and integration. Summing \((-5625/6272)^j/j!\) for \(0\le j\le6\), and the same terms multiplied by \(75/(56(2j+1))\) for \(P\), gives respectively
\[
 \frac{397329499953130874601589}{973993998136743993278464}<\frac{408}{1000},
 \qquad
 \frac{8011323141224848142083104525}{7799743937079045898173939712}<\frac{10272}{10000}.
\]
At \(z_1=75/16\), the Gaussian integral omitted from \(P(z_1)\) is at most \(E(z_1)/z_1\), by replacing the integrand by \(xE(x)/z_1\) and integrating it. Since \(z_1^2/32>17/25\), the exponential series gives
\[
 e^{z_1^2/32}>\sum_{j=0}^4(17/25)^j/j!=6164107/3125000>197/100,
 \qquad (197/100)^{16}>50000.
\]
Thus \(E(z_1)<1/50000\). The alternating arctangent lower bound in the Machin formula for \(\pi\), through the negative degree-seven term at \(1/5\) and the degree-one upper term at \(1/239\), is \(1231847548/392109375>2(125331/100000)^2\). Therefore \(P(z_1)>125331/100000-1/(50000z_1)>12533/10000\).

Discarding the negative \(E(z_1)\) contribution and inserting the three directed bounds gives \(H<-2089756469/1875000000\). The upper Machin bound \(\pi<314160/10^5\) follows by keeping terms through degree nine at \(1/5\) and the negative degree-three term at \(1/239\). Squaring gives \(p_*>398941/10^6\). Since \(H<0\), use this lower bound on \(p_*\). The prefix contribution from \(\Delta_{\rm loc}\) is at most
\[
 \int_0^U(1+h'(u))\Delta_{\rm loc}(u)\,du
 =\frac{A}{24000}\big((1+a)t_0^2+(1+d)(U^2-t_0^2)\big)
   +\frac{A(8/b+1/b^2)}{24000}(U+h(U))
 <\frac{25}{28672}+\frac1{10^8},
\]
where the last term uses \(b>2^{24}\). The tail contributes error \(1/(7000A)\). Using \(b\le(5/4)\sqrt{\sigma_F}+1\), the coefficient is bounded above by
\[
 \frac54\left(\frac74-\frac{398941}{10^6}\frac{2089756469}{1875000000}
 +\frac{25}{28672}+\frac1{10^8}+\frac{16}{25\cdot7000}\right)
 =\frac{612341695519699}{375000000000000}<\frac{1633}{1000}.
\]
The finite rounding allowance, the fixed tail charge, and the extra unit in the upper bound on \(b\) fit within 2000 candidates. The expected anchor count is at most \((1633/1000)\sqrt{\sigma_F}+2000\).

### The increments and rare paths

The two primary increments are each uniform on $G$ consecutive integers in $[-A,A]$, $A=G/2$, by independent tag draws and selection using only the first-source $L$ tests, independently of the box. Let
\[
 U=13/15,\quad b=\lfloor\sqrt{A/U}\rfloor>2^{24},\quad
 T=\lceil Ub/2\rceil+4,\quad h_0=3U/4=13/20 .
\]
Then $Ub^2\le A<U(b+1)^2$ and $b^2\le A/U=(\kappa/(2U))g<24g$, since $\kappa=\frac{1429}{100}$ and $U=13/15$. Use babies $iP$ up to integer radius $b+\lceil T/2\rceil+3$. Giant centers are the two signs of
\[
 C_i=2bi+(i-1)1_{i\ {\rm odd}}\quad(0\le i\le T).
\]
Emit center zero once at ordinal zero and leave ordinal one empty. For $i\ge1$ emit positive center $C_i$ at ordinal $2i$ and negative center $-C_i$ at ordinal $2i+1$. Empty ordinals affect the time index only. Compare each new giant with the babies and with all earlier distinct giant centers. A true giant pair gives $(C+C')/2$, since all centers are even. A true baby pair gives one of $C\pm i$. Verify the exact value as below. At normalized time $u\le U$ insert all giants through ordinal $bu$ and babies through index $3bu/4$, with babies first at ties. Then insert the remaining giants and add babies in increasing order through the radius. The center $C_T\ge 2bT>U(b+1)^2$ reaches past the support. The largest gap is at most $2b+T$, and the terminal radius exceeds half this gap. Thus all targets are covered.

### Certified midpoint cells

Fix $t\le T$ such that both signs of centers through index $t$ are present. For positive odd $d$ and integer $r$ in
\[
 (d-t+1)/2\le r\le(t-1)/2
\]
the target $x=bd+r$ is the midpoint of two distinct centers. For $r\ge0$ let $i=2r+1$, an odd index at most $t$. If $i\le d$, take $C_i,C_{d-i}$; the second index is even and at most $t$ by the lower bound on $r$. If $i>d$, take $C_i,-C_{i-d}$, with the second index even and at most $t$. For $r<0$ put $i=1-2r$ and take $C_{d+i},-C_i$, whose indices are within range by the lower bound on $r$. Substitution gives $bd+r$ in all cases. Same-sign pairs have different parities, and opposite-sign pairs have distinct centers. Reflecting gives the negative targets. For $t\le Ub/2$ one has $|r|\le t/2<b/2$, so distinct $d$ or sign never duplicate a certified target.

Write $k=(d-1)/2$. The target lies between $C_k$ and $C_{k+1}$. Its distance to the lower center is at least $b+r-(d-1)/2\ge b-t/2$ and its distance to the upper is at least $b-r\ge b-t/2$. The same holds on the reflected side. In the main schedule $b-t/2\ge b(1-U/4)>3Ub/4$ since $U<1$. Thus none of these targets is in an ordinary cell at the main-prefix radius.

### Main-prefix expectation

At normalized time $u\in[0,U]$ put $h=3u/4$ and $t=\max(0,\lfloor(ub-8)/2\rfloor)$. Both signs through $t$ are present upon completion of the prefix: if $t>0$, their greatest ordinal is $2t+1\le ub-7<bu$, and the zero center has its single entry from ordinal zero. The $2t$ ordinary cells at signed indices $1$ through $t$ are disjoint at radius $\lfloor hb\rfloor$ since the gaps are at least $2b-t>2hb$. Their largest positive endpoint is at most $(ub-8)b+ub/2+hb\le Ub^2-6b$ when $t>0$. They are inside the actual run of $G$ integers, whose endpoints differ from those of $[-A,A]$ by at most one. They contain at least $4t\lfloor hb\rfloor$ integers. Using $t\ge ub/2-5$, $\lfloor hb\rfloor\ge hb-1$, and $2Ub^2\le G<2U(b+1)^2$ gives ordinary mass at least $uh/U-11/b$. For $ub<10$ the stated bound is negative. Otherwise the numerator can lose at most $(2u+20h)b$ from $2uhb^2$, and dividing by $G$ instead of $2Ub^2$ costs a further at most $2uh/(Ub)$. The total loss is at most $11/b$ since $u/U\le1$, $h/U\le3/4$ and $h\le13/20$.

For $d=2k+1$ with $0\le k<t$, the number of certified integers $r$ is at least $(t-k-2)_+$. The two signs give at least $t^2-3t$ integers, with zero sufficient if this is negative. They lie in the support since $|x|\le 2tb+t/2\le Ub^2-7b$ when $t>0$. For $ub\ge10$, using $ub/2-5\le t\le ub/2$ gives at least $u^2b^2/4-13ub/2$ integers. Dividing by $G$ gives additional mass at least $u^2/(8U)-4/b$: the deficits are at most $13u/(4Ub)$ from the numerator and $u^2/(4Ub)$ from the denominator. For $ub<10$ this bound is negative. Together the prefix survival probability is at most
\[
 S(u)+16/b,\qquad S(u)=1-7u^2/(8U).
\]
This count applies to the uninterrupted traversal. Before a candidate at time $u$, all candidates through time $(u-2/b)_+$ are present apart from zero-time initialization. Since $|S'|\le7/4$, a noninitial candidate is entered with probability at most $S(u)+20/b$. The sums of the decreasing $S$ on meshes $j/b$ and $4i/(3b)$ are bounded by their mesh densities times the integral plus two each by interval comparison. Fewer than $2b+2$ entries and the zero-time effects give main expected count at most
\[
 b\frac74\int_0^U S(u)\,du+64
 =b\frac74\left(U-\frac7{24}U^2\right)+64.
\]
At most twelve terminal giant entries beyond the main sequence are charged in full.

### Terminal baby expectation

For a surviving target the terminal baby count is at most $(\operatorname{dist}(x,\{C\})-h_0 b)_++1$. Omit certified midpoint targets at $t_0=\lfloor(Ub-8)/2\rfloor$, whose pairs were present at time $U$. Bound the remaining positive targets in full gaps even when the support ends partway through a gap. Negative targets use the reflected gaps. Counting zero twice adds at most one to the bound.

For the gap from $C_k$ to $C_{k+1}$ set $d=2k+1$, $\xi=d/b$ and $\eta=(x-bd)/b$. Up to endpoint changes of at most $2/b$ in these units, the gap with lower index even has endpoints $-1,1+\xi/2$, and that with lower index odd has endpoints $-1+\xi/2,1$. Use $s=1$ in the first case and $s=-1$ in the second. The ideal nearest-center distance in units $b$ is $D_s(\eta)=1+s\xi/4-|\eta-\xi/4|$. For $\xi\le U$, the ideal midpoint interval
\[
 I_\xi=[(\xi-U/2)/2,U/4]
\]
is centered at $\xi/4$ and has length $(U-\xi)/2$. It is inside both ideal gaps. On it $D_s\ge1-U/4>h_0$. Since $t_0\ge Ub/2-5$, the certified bounds for $r$ remove at most $3/b$ at each end of $I_\xi$, and the integer endpoints remove at most another $1/b$ at each end. All integer points of the shortened interval have certified hits. This also covers an empty shortened interval by the same bound on omitted length.

The integral of $(D_s-h_0)_+$ over the whole ideal gap is $(1+s\xi/4-h_0)^2$ by two equal triangular integrals. Its integral on $I_\xi$ is $(U-\xi)(1+s\xi/4-h_0)/2-(U-\xi)^2/16$, by the integral of the absolute distance from the center. Put
\[
 f_s(\xi)=(1+s\xi/4-h_0)^2
        -(U-\xi)(1+s\xi/4-h_0)/2+(U-\xi)^2/16 .
\]
The sum of the remaining actual distances above radius $h_0b$, in integer log units over one gap with $\xi\le U$, is at most $b^2f_s(\xi)+64b$. For the error, the endpoints move by at most two units before normalization and the distance to either endpoint changes by at most two on the shared domain. Gap length is at most $3b$ and distance at most $2b$. Replacing the whole-gap ideal integral costs at most $6b+8b$. In the excluded midpoint interval, clipping and integer endpoint selection lose at most eight units of length, each with integrand at most $2b$, and the distance perturbation costs at most $6b$. Each integer sum differs from its integral by at most $3b+2$ on either the gap or the clipped interval, by integrating the one-Lipschitz distance on the unit intervals. Their combined error is below $64b$. Every gap with $C_k\le A$ has $k<Ub/2+2$, so at most three gaps lie beyond $\xi=U$. Bound each of those whole-gap sums by $6b^2+6b$.

The polynomials $f_s$ have absolute derivative below two and lie between zero and two on $[0,U]$, directly from the formula and $h_0=13/20$. Consecutive pairs of gaps have one of each sign and mesh length $4/b$ in $\xi$. Replace their sums by $(b/2)$ times the integral of $(f_++f_-)/2$. On a mesh interval each sampled point is within $4/b$, so each pair contributes error at most $16/b$. There are fewer than $b/4+1$ complete pairs, and the possible incomplete endpoints contribute at most eight more. The grid reaches past $A$ and contains every gap with $\xi\le U$ except possibly the last. An omitted gap can be included in the upper bound since $f_s\ge0$. Sum both signs of $x$ and divide by $G\ge2Ub^2$. The $64b$ errors contribute less than 38, the extra gaps less than 22, and the mesh error and integer rounding less than 18. In particular the terminal expected baby count is at most
\[
 \frac b{2U}\int_0^U \frac{f_+(\xi)+f_-(\xi)}2\,d\xi+128
 =b\left(\frac{(1-h_0)^2}2-\frac{(1-h_0)U}8+\frac{U^2}{48}\right)+128 .
\]
For the equality, the mean of the initial squares is $(1-h_0)^2+\xi^2/16$ and the mean of their subtractions is $(U-\xi)(1-h_0)/2-(U-\xi)^2/16$.

The main and terminal coefficients of $b$ sum to $I=1/2+7U/8-11U^2/96=25321/21600$. Including the terminal giants and the finite allowances gives at most $bI+512$ candidates. Direct squaring yields
\[
 U(12593/10000)^2-I^2=259735639/1458000000000>0 .
\]
Since $b\le\sqrt{A/U}$, the expected count is at most $(12593/10000)\sqrt{G/2}+512$ for each primary increment. The two expectations add to the anchor expectation by marginal uniformity.


For the secondary mode use the ordinary shifted grid for all three logs, with anchor $r_s=61/50$ and $b=\lceil\sqrt{(61/50)\sigma_F}\rceil$, and two increment ratios one and widths $\lceil\sqrt{G/2}\rceil$. Across three traversals the count is below $48B$ and their probability is at most $9/q$; since $B<2^{169}$ and $q>2^{253}$ their expected contribution is less than one. Their widths satisfy $b^2<240g$ from $\sigma_F/g<180$ and $g\ge2^{64}$. The primary increment width satisfies $b^2\le G/(2U)<24g$. Thus the three primary candidate bounds, shift comparison when applicable and secondary contribution fit $C_A\sqrt{\sigma_F}+(12593/5000)\sqrt{G/2}+3100$. The existing allowance 4353 covers their finite parts.

**Proposition 5.7(d).** The independent adaptive traversal below gives $O(\sqrt{\|T\|_\infty}+1)$ pointwise work for the actual log record. Its expected cost is included along with the concurrent projected streams. This gives $O(\sqrt g N_o^{1/4})$ expected group work. Prepare widths, shifts and fixed strides from the known bases before entering [full-search]. In the evaluation-point mode the prescription in n1 has at most $16\sqrt{j+1}$ group operations and a worst-case cost below $16\sqrt q+600$ target operations including final normalization. Its pointwise guarantee is the same since $j=\|T\|_\infty$ in that mode.

### Six-product candidate streams

In multiplicative notation let a stream consist of $X_j=X_0Z^j$ for a fixed stride $Z\ne1$. Form $C(T)=\prod_{r=0}^{11}(T-Z^{p^r})$, with $p$ the BN254 base prime. Its coefficients are in $\mathbb F_p$. Inversion permutes the roots because $p^6\equiv-1\bmod q$, so $C$ is reciprocal with leading and constant coefficients one. Both $Z$ and $Z^{-1}$ satisfy $C$, so the traces $X_j+X_j^{-1}$ satisfy its recurrence. In the certified native power basis below, project a trace with coordinates $t_i$ to $\sum_{i=0}^{11}t_i a^i$ for private uniform 192-bit $a$. The scalar recurrence is
\[
 s_{j+12}=-s_j-c_6s_{j+6}-\sum_{i=1}^5c_i(s_{j+i}+s_{j+12-i}).
\]
It uses exactly six products per step. Retain each stream's twelve terms while other streams advance. In additive notation the shifted grids use $P,-2bP,2bP$. The staggered primary anchor and increment centers have even-index part $4bk$ and odd-index part $2b+(4b+2)k$. They use one baby stride $P$ and four giant strides of coefficients $\pm4b,\pm(4b+2)$. Their initial targets are the common center-zero target and the two offsets for the first odd centers. The primary anchor additionally uses the two ordinary tail strides $\pm2bP$ with their own starts. All stride coefficients are nonzero modulo $q$ from the bounded widths and $P\ne0$.

Retain all indices in each scalar bucket. For each baby–giant projected match test both bounded answers $c\pm i$ by actual exponentiation. For the primary anchor compare all distinct-center giant pairs in the staggered prefix. For each primary increment compare all its distinct giant centers through the shared giant table. Test each proposed pair midpoint by actual exponentiation. Their centers have the same parity, are distinct and differ by less than $q$. Thus exact trace agreement of distinct giant entries means they are inverses. Equal traces are equivalent to equality up to inversion because each group element and its inverse are the roots of the quadratic with that trace and constant one. A false projected collision cannot change the returned answer. A valid log is unique in the bounded range. The traversal stops at its first verified match, whether it is a baby–giant or a distinct-center giant match. Interleave the adaptive traversal between individual comparison attempts.

The generic-group experiment uses the same schedule with exact inversion-class names and generic scalar-multiplication checks. The ciphertext retains its original 104-bit seed and 104-bit masked message, 13 bytes each, and its native target slot of 384 bytes. Independently of this ciphertext, at the start of decryption draw a uniform private 192-bit integer $a$ for the projection, by reading 192 independent bits. This does not change the transcript of the generic encryption and extraction games. It adds no ciphertext data or field multiplication and each proposed match is still verified exactly, so the returned integer and failure behavior are independent of this decoder randomness.

Fix the ciphertext coins, witness, shift draws and search draws and list the uninterrupted comparisons for each of at most sixteen traversal choices with branch tests removed. In the increment comparisons the verified anchor is the true log. The compared trace vectors are fixed under this conditioning. For unequal trace vectors their projected difference is a nonzero polynomial in $a$ of degree at most eleven, with at most eleven roots among the $2^{192}$ distinct field values. A schedule uses $b+1$ babies and at most $B/b+3$ giants from the spacing and width of the retained shifted grid. Thus $(b+1)(B/b+3)\le16B$, using $2\le b\le B$ and $B\ge4$. A primary increment has fewer than $2b$ baby candidates and fewer than $2b$ giant candidates, by the explicit terminal radius and ordinal limit. All its baby–giant and giant–giant pairs together number at most $8b^2<192g<B$. The staggered anchor has at most $2b$ baby entries and $B/b+10$ giant entries, with $B/b^2>50$ by $b^2<300g$ and the definition of $B$. Thus its ordinary pairs are below $16B$. Its midpoint comparisons use only the staggered prefix of fewer than $3b+2$ ordinals, for at most $10b^2<B$ pairs. The secondary anchor uses only ordinary shifted-grid pairs, below $16B$. Thus all traversals have at most $20B$ comparisons. Count each pair only once. Early termination only discards comparisons and a false collision cannot affect the next primary candidate. The expected number of false comparisons is below $16\cdot20B\cdot11/2^{192}<1/4$ since $B=B_{\rm search}<2^{169}$ by I4. The bit draws give distinct elements because $2^{192}<p$. These bounds give the integer uniqueness range also used by exact verification.

### Adaptive pointwise traversal

At adaptive stage $j$ set $w=2^j$, tabulate $iP$ for $0\le i<w$ using full twelve-coordinate keys, and double $P$ in two runs of $j$ steps to form $wP,w^2P$. Cache the inverse of $P$ once by the $p^6$ Frobenius map (144 base products) and double it $j$ times for $-wP$. Test $2w+1$ residuals starting at $xP+w^2P$ with stride $-wP$. A baby $i$ at giant $j'$ gives $x=j'w+i-w^2$, covering $[-w^2,w^2+w-1]$. Accept only in $[-B,B]$, uniquely since $2B+1<q$. Each stage costs $O(w)$ at constant table access, and the widths sum to less than twice the last, giving $O(\sqrt{|x|}+1)$ operations.

Execute one bounded adaptive group update or table action initially and per million primary units, stopping at the first valid return. A primary candidate or verified comparison attempt is one unit with bounded cost. Adaptive work of $T$ operations therefore needs at most $10^6(T+1)$ such units. All ordinary traversals retain $O(\sqrt{|t_i|}+1)$ pointwise work. The three public translations, three shifts and all fixed strides are precomputed before [full-search]. Each of the two in-line subtractions of $t_0\Psi$ uses at most $2\lceil\log_2(|t_0|+1)\rceil$ products and a Frobenius inverse, within $O(\sqrt{|t_0|}+1)$. Thus the ordinary line costs $O(\sqrt{\max_i|t_i|}+1)$, including bounded largest-component selection and key recombination. The expected additional verified comparison units are charged below.

**Charged implementation.** Use the BN254 base prime \(p=\text{21888242871839275222246405745257275088696311157297823662689037894645226208583}\), with its curve specified in EIP-197. The C7 predicate directly evaluates \(p^6\bmod q=q-1\) and \(p^4\bmod q\ne1\). These imply that \(p\) has order exactly twelve modulo \(q\): its order divides twelve and divides neither six nor four. Thus the degree-twelve field below contains a unique subgroup of order \(q\), the target group. [EIP-197](https://eips.ethereum.org/EIPS/eip-197)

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

The coefficient checks in native_eval establish this same zero identity under the admitted conditions. The substitution is a unital homomorphism from the proved degree-twelve field to the native quotient. Its kernel is zero because its domain is a field and one is preserved. Equal dimensions make it an isomorphism and prove the native quotient is a field. The forward map has columns \(1,z,\ldots,z^{11}\). The inverse is the matrix inverse computed by elimination in that order. Compose these maps with the tower map once so either runtime conversion costs at most \(144\) base products. The native key encoding encodes the twelve canonical power residues in order as fixed-width field residues. The generic experiment instead uses its ordinary opaque label. Setup stores the two matrices as curve constants from the finite procedure above, in the same manner as the fixed Frobenius matrices. In the cyclotomic basis \(1,X,\ldots,X^{11}\), for the \(k\)-th Frobenius map column \(j\) is the coefficient vector of \(X^{j p^k}\bmod F\), formed by binary modular powering; this gives all conjugation maps and the \(k=6\) inverse map on the order-\(q\) subgroup. Applying any such matrix costs at most 144 products. Setup depends only on the fixed group, not on the statement, the witness, or ciphertext coins.

Charge 300 base-field products for each full target product in this implementation. Pairing and shared final exponentiation retain the protected tariff. Computed values and inverse-class comparisons use the certified power basis.

There are at most seventeen streams. For each, eleven fixed maps produce the twelve conjugate roots. Appending the monic linear factors uses at most $1+\cdots+12=78$ products. Eleven stride products generate the first twelve elements from the start. Form their traces with twelve inverse maps, then project with twelve base products per trace. With eleven base products for seed powers this is $17[300(78+11)+144(11+12)+144]+11=512663<520000$.

The scalar multiples are three center translations, two in-line multiples by $t_0$, two final key multiples, at most fourteen strides, three shift multiples, and at most eight powers for the odd-center offsets and tail starts. The verification of each of at most three true pairs and fewer than $1/4$ false pairs in expectation uses two multiples, so $32+2(3+1/4)<40$. Each uses at most $2\cdot254=508$ products by binary doubling and multiplication.

Outside multiples, streams and accumulations, use one product for each of the three center, three shift, two in-line and one final subtractions, and each of eight odd-center and tail initializations, after inversion when needed. Each finalized sum may use one extra product when starting from the identity or applying its sign. Reserve up to fourteen finalized sums, covering the four base and four full ordinary sums or the fallback sums. This is $3+3+2+1+8+14<400$. Negate signed source inputs before Miller evaluation. The additional accumulator reserve is one product per included pairing, at most 7176. Shared final exponentiation is charged by the protected pairing tariff.

Use at most one map per pairing output, two per finalized sum for conversion around final exponentiation, and one each for the ciphertext target and the returned key. Charge one inverse map per signed multiple, seventeen more for the subtractions and new initializations, fourteen for opposite strides, three stored adaptive inverses, and one extra map as slack. Each adaptive stage reuses a stored inverse. Stream maps were charged above. Thus $7176+28+2+40+17+14+3+1=7281<7308$ in expectation. Remaining table and equality operations consume no field products. The scalar denominators use their separate ledger. The resulting reserve is
\[
 520000+300(40\cdot508+400+7176)+144\cdot7308=9941152.
\]

The primary total is bounded by $C_A\sqrt{\sigma_F}+(12593/5000)\sqrt{G/2}+3100$, including the boundary and secondary allowances. The implementation retains the larger additive allowance 4353 in I3. Adaptive termination can only decrease the counts.

The rare fallback contributes less than two expected scalar products beyond its two pairing tariffs: $300(36/q^2)(16\sqrt q+600)<1$, and a denominator inversion and field preparations costing at most $1000$ products contribute $1000(36/q^2)<1$. The 14-sum and one extra map allowances also cover its target conversions. The adaptive traversal consumes at most one ordinary field operation or table action before primary traversal and after each million primary scheduling units, counting a candidate or a projected pair check as one unit, including both baby–giant signs or the single distinct-center giant midpoint. Charge up to two full target products per such action, including initialization effects that are also covered by the fixed allowance. Relative to the schedule without those attempts, the extra number of adaptive actions is at most the number of additional comparison attempts. Its expectation is below four. At up to 600 base products per action, this contributes less than 10000 products. Initialization is already charged above and does not recur. The portion proportional to primary candidate work has relative charge at most $600/(6\cdot10^6)=1/10000$. Including the prior additive candidate allowance 4353, the total fixed charge is bounded by $1663000$ six-product units, as $6(1663000-(10001/10000)4353)>9951154$. No change to the protected six-product tariff is needed, since the changed primary progression explicitly uses exactly six products per update. Actual searches use integer index checks and exact exponentiation to verify any projected match.

### Two relative form coordinates

Use the original \(n=(k+1)d_R\), which is two at the guarded \(k=d_R=1\). The two relative coefficients are zero and \(v_0+T(a_0v_0+A\hat v)\) in the basis \((1,J)\). Encryption and decryption's physical group operations use the scalar offset \(a_0v_0+A\hat v\) as directly specified in C7. The relative form and its Frobenius are used in the tied field view and kernel conditions. For every valid integer short multiple of a relative kernel vector, its two base-field coefficients give \(x_0=0\) and \(A\hat x=0\). Honest witnesses have \(Z(w)\ne0\) because \(w_0=1\).

## Amendment msis_bound

Set $\mathrm{msis\_bound}=\mathrm{beta\_sis}=B_{\rm E}$. An infinity-short multiple of a nonzero relative vector $v$ is an integer $x\equiv a v\bmod q$ with $a\in K^*$, with $0<\|x\|_\infty\le\beta$. For the amended Euclidean problem, a short multiple instead means such a congruence with $0<\|x\|_2\le B_{\rm E}$. Preserve the original infinity theorem as a separate assertion.

The infinity estimate from I6 at the charged cutoff concerns the equal-width reference box. The two named raw-heavy conclusions for the actual bounded mixed-width sampler and the statements for good marks are established below directly.

### Scalar directions with homogeneous coordinate zero

Set \(c_*=34991/500000\) and \(\gamma=489749/100000000\). Suppose a nonzero homogeneous-zero row annihilates every mask direction and has an atom above \(c_*/g\). The tag and low-order balance positions have width \(G=\kappa g\). Conditioning on all other draws would give atom at most \(1/G<c_*/g\) if any of their coefficients were nonzero, since \(\kappa=1429/100>1/c_*\). Thus these coefficients vanish. Actual formal rows satisfy mask orthogonality by C7.

### Primitive residue bounds

Deleting independent factors cannot decrease the maximum atom. Each two-coordinate rectangle of side lengths \(w_i,w_j\) for supported coordinates has a fiber with more than \(c_*w_iw_j/g\) points. All such widths lie between \(g\) and \(20g\). Differences of fiber points have zero two-by-two determinant modulo \(q\), since both lie in the kernel of the same nonzero field row. The magnitude is below \(2(20g)^2<q\) as \(g<2^{110}\) and \(q>2^{253}\). Thus all fiber points lie on an integer line. Its primitive step has two nonzero components, since both coefficients are nonzero and coordinate differences have magnitude below \(q\). It obeys the modular relation since its dividing gcd is invertible modulo \(q\). A component of magnitude at least \(15\) would span more than \(15(c_*w_iw_j/g-1)>w_i-1\) in the first coordinate, using \(c_*>1/15\) and \(w_i,w_j\ge g\ge2^{85}\). The same argument applies to the second coordinate. All pair ratios have numerator and denominator of magnitude at most \(14\).

Build the primitive representative of the row inductively, starting at one coordinate with entry one. If a new coefficient has ratio \(b/a\) to an earlier one, multiply old entries by \(a\), append \(b\) times that earlier entry, and divide the common gcd. Provisional magnitudes are at most \(196<q\). The weighted sum has range below \(20g(N+A)196<q\). For a pivot coefficient of magnitude \(m\), the nonpivot draws must hit a prescribed residue modulo \(m\). Independent uniform residues give a uniform weighted residue because the coefficient list is primitive. Consecutive draws of width at least \(g\) have variation distance at most \(m/g\) from uniform residues by counting multiplicities. Joint variation distance is at most \((N+A)m/g\) by coupling each coordinate. Multiplying the residue bound by the pivot hit probability at most \(1/g\) shows that a largest coefficient of magnitude \(m\ge15\) would give normalized atom at most \(1/15+(N+A)196/2^{85}<c_*\), since \(N+A<500000\) and \(c_*\) has the stated rational value. This contradicts the premise on the prefix, proving the induction.

A terminal output pivot, whether a logarithmic or high-order balance bit, has width \(\psi g\) where \(\psi=\kappa/2=1429/200\). If its coefficient magnitude is at least two, the same residue argument gives normalized atom at most
\[
 (1/2+500000\cdot 14/2^{85})/\psi<c_*.
\]
The strict comparison follows by the displayed rationals. Hence supported terminal coefficients have magnitude one. There can be no row supported only there, since the largest signed power of two in any occupied block exceeds the sum of all smaller powers. Its integer contribution has magnitude between one and \(2^{245}<q\), contradicting that block's direction. This also applies to the high positions in the last balance block because their weights are distinct powers of two. Every remaining row has nonzero input at some level. No supported singleton annihilates every direction: a nonterminal coordinate has nonzero weight in its own input balance direction, and a terminal coordinate has nonzero weight in its defining output direction. Thus the integer-jitter comparison below applies.

### Continuous comparison for the weighted box

Write $a_i=|x_i|$ on its support, $s$ for support size, and $w_i=k_i g$ with $k_i$ the appropriate width multiplier from Bsearch on exterior or any layer output. The maximum atom is preserved by reflecting negative coefficients. Let $D_a$ denote the central density of the sum of independent centered interval uniforms of widths $a_i k_i$. When at least two coordinates occur, the normalized integer atom is below $D_a+2^{-53}$.

To prove this, isolate a pivot of magnitude $M=\max_i a_i$, and write each other draw as $M Y_i+r_i$ with $0\le r_i<M$. The primitive residue argument above bounds the necessary residue probability by $1/M+sM/g$. Conditional on legal residues the independent $Y_i$ are uniform on consecutive intervals of lengths at least $\lfloor k_i g/M\rfloor\ge k_i w$, where $w=\lfloor g/M\rfloor-1$. Indeed $g/M\ge w+1$ and $k_i\ge1$, so flooring loses less than the spare $k_i$. The pivot hits with probability $1/(k_p g)$ when the other weighted quotient sum lies in an interval of $k_p g$ consecutive integers. Jitter every quotient independently by a uniform on $[0,1]$. The interval extends by at most $A_1=\sum_{i\ne p}a_i$, and extra length costs at most $A_1/w$ in probability, since one jittered summand already has density bounded by $1/w$. Convolution preserves even unimodality for centered interval densities: the derivative is proportional to the difference of the two endpoint values and is nonpositive to the right of zero. Thus the remaining interval of length $k_p g$ is bounded by its centered probability. Dividing that probability by $k_p g$ gives the central density after including a uniform of width $k_p g$. Decrease each ordered width to $a_i k_i w$, including the pivot since $g\ge Mw$. This increases the central density by the average-value property of the other even unimodal densities. The resulting central density is $D_a/w$ by scaling. The normalized atom is at most
\[
 \frac{g}{Mw}(1+sM^2/g)\bigl(D_a+A_1/(k_p g)\bigr)< D_a+2^{-53}.
\]
For the exact strict bound use $D_a\le1$, $g/(Mw)\le g/(g-2M)<1+2^{-78}$, $sM^2/g<2^{-54}$ and $A_1/(k_p g)<2^{-60}$ since $s\le N+A=397593$, $M\le14$ and $g\ge2^{85}$. The original sum has range below $q$, as already verified, so each modular atom has at most one integer representative to which this calculation applies.

A centered interval of any positive integer width $w$ has no larger probability in any centered subinterval than the sum of $w$ centered unit uniforms. The latter has the same support and an even unimodal density. Its average on any $[0,v]$ within half its support is at least the average over the full half, which is the constant density of the original interval. Convolution with the remaining even unimodal density preserves this comparison at zero: its superlevel sets are centered intervals, and integrate their probabilities to obtain the comparison of expectations.

### Carries at the first supported input level

Choose the first level with a nonzero input coefficient. Let \(H\) count its evaluations, \(u\) the input absolute-coefficient sum and \(t'\) the supported logarithmic output bits. High-order balance bits are excluded from \(t'\). Suppose \(u+4t'<2H+2\), so \(u\le2H+1\). The applicable balance direction has total integer magnitude below
\[
 500000\cdot 14+14\,(2^{20}-1)<2^{27}<q .
\]
It is therefore zero over the integers. All low balance coefficients vanish. If the direction uses no high bits, the input sum is exactly zero. Otherwise if \(\ell\) is the low width, each remaining balance term is divisible by \(2^\ell\), and \(2^\ell\ge2H+2>u\) by the choice of low width. Reducing the integer equation modulo \(2^\ell\) forces the input sum to be exactly zero. Each signed logarithm digit \(m_j\) obeys \(|m_j|\le(2H+1)\lfloor p/2\rfloor\) for the auxiliary prime \(p\). The tabulated radix check below gives \(|m_j|+15<R\). In a block of length \(t\) the input contribution is below \(R^t\) in magnitude; the bit contribution is at most \(14(2^w-1)\) for bit count \(w\). Their sum is below \(q\) by the displayed comparison, so modular zero is integer zero.

Group the bit positions into radix digits of \(\log_2R\) bits and let \(d_j\) be the signed contribution in each. Then \(|d_j|\le 14(R-1)\). Exact division gives integer carries \(c_{j+1}=(m_j-d_j+c_j)/R\), starting with \(c_0=0\), since higher bits vanish in every lower-prefix congruence. These bounds give \(|c_j|\le 15\) inductively. With no supported bit in digit \(j\), its numerator has magnitude below \(R\), so its outgoing carry is zero. If its incoming carry is also zero, \(m_j=0\). Each supported bit spoils at most its own evaluation and its successor; at least \(H-2t'\) exact evaluations remain.

Make two monic products of \(Z-i\) over the auxiliary field, one for each sign of input coefficient, with multiplicities given by their magnitudes. Their degrees agree at \(u/2\), and their disjoint nonempty root supports make them distinct. Exponentiating each surviving log equation gives a distinct root of their difference. Its degree is at most \(u/2-1\), thus \(u/2-1\ge H-2t'\), a contradiction. Therefore \(u+4t'\ge2H+2\). The logarithmic directions at this level have zero coefficients on balance outputs. As proved above, the balance congruence remains valid even when a high-order output coefficient is nonzero.

### Layerwise Fourier bounds

In the continuous comparison, discard all factors outside the chosen input and logarithmic output positions, including this level’s high-order balance outputs. Convolving even unimodal densities can only decrease the central density, since it averages translates of the remaining density, each at most the central value. After splitting coefficient magnitudes into unit factors, the number of retained factors is \(u+t'\ge\lceil(2H+2)/4\rceil>1\) by the carry bound. Thus the final density is continuous. If the input width is \(ag\) and output width \(bg\), reduce each continuous output width to \(b\). Replace a continuous input width \(a_i a\) by the sum of \(a_i\) independent uniforms of width \(a\), using the centered-interval comparison. Divide by \(a\) to normalize all widths to \(u\) unit widths and \(t'\) widths \(\alpha=b/a\ge1\). Restoring the original scale divides the central density by \(a\).

Fourier inversion bounds the normalized central density by
\[
 (2/\pi)\int_0^\infty|\operatorname{sinc}y|^u|\operatorname{sinc}(\alpha y)|^{t'}\,dy .
\]
To justify inversion, first smooth by a centered Gaussian of positive variance, then let its variance tend to zero. The product of interval characteristic functions is integrable since there are at least two factors, and the density is continuous. On \(0<x<\pi\), \(\sin x/x\) decreases, since its derivative numerator is \(-\int_0^x t\sin t\,dt\). The positive integral is at least \(x^2\sin x/3\) by that same monotonicity. Dividing by \(x\sin x\) gives \(\cot x-1/x\le-x/3\), and integrating gives \(\operatorname{sinc} x\le e^{-x^2/6}\). On \(y\le\pi/\alpha\), extend the Gaussian majorant to infinity. With scale restored, this contribution is bounded by
\[
 \sqrt{\frac6{\pi(a^2u+b^2t')}}\le
 \sqrt{\frac6{\pi\,n\min(a^2,b^2/4)}} ,\qquad n=2H+2.
\]
On the middle interval \([\pi/\alpha,2]\), when nonempty, bound the unit factor by the fourth-degree Taylor upper polynomial at \(x_0=\min(2,(314159/10^5)/\alpha)\), using monotonicity and \(\pi>314159/10^5\). Choose \(\beta\) above that polynomial with \(\beta^4>1/4\). For the wide factor at argument \(x\ge\pi\), the absolute sinc is at most \(1/4\): for \(\pi\le x\le4\), \(|\sin x|/x\le(x-\pi)/x<1/4\) by \(\pi>3\), and otherwise \(1/x\le1/4\). This gives middle contribution below \(2\beta^n/a\).

Beyond two use \(\alpha^{-t'}y^{-u-t'}\), whose integral is \(2/[2^{u+t'}\alpha^{t'}(u+t'-1)]\). Since \(\alpha\le3\), \(2\ge(2\alpha)^{1/4}\), so \(2^{u+t'}\alpha^{t'}\ge(2\alpha)^{n/4}\). Thus the sum of both tails and the prior jitter is at most
\[
 \frac{2\beta^m}{a}
 +\frac{2}{a(\lceil m/4\rceil-1)(2\alpha)^{\lfloor m/4\rfloor}}
 +2^{-53}
\]
for any integer \(4<m\le n\). The following inequalities use only displayed rational bases, integer powers and positive denominators, with \(314159/10^5<\pi\) for the radical.

Level 0 uses widths \(a=1,b=287/100\), root target \(n=390\), and ratio \(\alpha=287/100\). Its low-order balance bit count is 9. The quadratic width sum is at least \(n\min(a^2,b^2/4)=390\). Its radix check is \((n-1)\lfloor p/2\rfloor+15=76222231<134217728\). The total dot product is bounded above in magnitude by \(754983818971886471437374340464233329294158938926536578582155397955570<2^{253}\), using the largest block length and output width.
Here \(x_0=314159/287000\) and \(\beta=407/500\). The Taylor value is \(\frac{661309521197092431952961}{814158259320000000000000}<\beta\), and \(\beta^4=\frac{27439591201}{62500000000}>1/4\). The radical comparison is
\[
314159\cdot(n\min(a^2,b^2/4))\cdot69980^2=600014836380804000>6\cdot10^{17}.
\]
For \(m=160\) the two terms are bounded by \(2\beta^m/a<1/10^{12}\) and \(2/[a(\lceil m/4\rceil-1)(2\alpha)^{\lfloor m/4\rfloor}]<1/10^{12}\), by exponentiation and cross-multiplication of the displayed rationals. Jitter is below \(1/10^{12}\). The sum is below \(1/10^6\) since \(1+1+1<1000000\).
The resulting atom is below \((69980+1)/10^6<c_*\).

Level 1 uses widths \(a=287/100,b=1429/200\), root target \(n=48\), and ratio \(\alpha=1429/574\). Its low-order balance bit count is 6. The quadratic width sum is at least \(n\min(a^2,b^2/4)=\frac{247107}{625}\). Its radix check is \((n-1)\lfloor p/2\rfloor+15=129265<131072\). The total dot product is bounded above in magnitude by \(791989196786910775735713104708013224719669656774496197978009979729416814578<2^{253}\), using the largest block length and output width.
Here \(x_0=90163633/71450000\) and \(\beta=757/1000\). The Taylor value is \(\frac{2363500394454212954201490878998721}{3127448584260750000000000000000000}<\beta\), and \(\beta^4=\frac{328385156401}{1000000000000}>1/4\). The radical comparison is
\[
314159\cdot(n\min(a^2,b^2/4))\cdot69503^2=\frac{375008969603772663117}{625}>6\cdot10^{17}.
\]
For \(m=48\) the two terms are bounded by \(2\beta^m/a<1095848/10^{12}\) and \(2/[a(\lceil m/4\rceil-1)(2\alpha)^{\lfloor m/4\rfloor}]<273/10^{12}\), by exponentiation and cross-multiplication of the displayed rationals. Jitter is below \(1/10^{12}\). The sum is below \(2/10^6\) since \(1095848+273+1<2000000\).
The resulting atom is below \((69503+2)/10^6<c_*\).

Every possible earliest level contradicts the assumed atom. This proves the homogeneous-zero scalar bound on the mask-orthogonal domain. For the rank-two arguments the exact margins \(1/2-c_*,\ \gamma-c_*^2,\ \gamma-c_*/\kappa_\diamond\) are \(\frac{215009}{500000},\ \frac{2419}{250000000000},\ \frac{31321}{142900000000}\), all positive.

### Usable good stacks and the raw-heavy statement

Pick the base-field generator of any nonzero raw-heavy ordinary rank-one row space before applying the homogeneous-coordinate and shortness argument. The relative line has a kernel exactly when that base-field generator has zero relative form.

For a good candidate rank-two stack with a nonzero homogeneous column, its row space contains a nonzero scalar direction $v$ of homogeneous coordinate zero and another direction whose homogeneous coordinate is nonzero. The mask directions are annihilated by every constituent by C7, and therefore by both row directions. At any specified stack output, the first direction fixes its scalar value with probability at most $c_*/g$. Conditional on the nonhomogeneous box coordinates, the second equation fixes at most one diamond draw, which is independent of those coordinates, with chance at most $1/G_\diamond$. Thus the joint fiber is at most $c_*/(g G_\diamond)\le c_*^2/g^2<\gamma/g^2\le\mu_{\rm tr}<\theta_c$. Here $\kappa_\diamond=\kappa$ and $1/\kappa\le c_*$. 

For a passing homogeneous-zero rank-two stack, pick a basis $x,y$ with two pivot rows $(1,0)$ and $(0,1)$. Symmetry writes each nonzero cell as $[x\ y]M_c[x\ y]^\top$ with $M_c$ symmetric. The Booleanity test makes the diagonal at each coordinate zero in the homogeneous-zero sector. At the pivots it forces both diagonal entries of each $M_c$ to vanish. Some off-diagonal entry is nonzero as the stack is nonzero. Then $2(M_c)_{12}x_i y_i=0$ at every coordinate, and the two directions have disjoint nonempty supports. If this stack were good, it would annihilate every mask direction by C7, so its maximal joint fiber in the actual bounded law would be the product of the two scalar maxima by independence of the coordinate supports. Each scalar has guessing probability at most $1/g$ by the pivot bound, hence each would have mass greater than $\gamma/g$. Both have normalized mass at most $c_*$ by the scalar bound for rows annihilating the masks, so their product is at most $c_*^2<\gamma$. This rules out the homogeneous-zero rank-two sector as well.

For the named raw cutoff $\theta=1/(2g)$ arbitrary heavy stacks have rank at most one, because $g^{-2}<\theta$ by the full-domain pivot bound; this assertion requires neither orthogonality to the mask directions nor passing or ties. Take the base-field generator of a nonzero raw-heavy row line that has a relative kernel. Its homogeneous coordinate is zero, and its own mass is greater than $\theta$ by the linear-image inequality. A nonzero coefficient on a completion or tag coordinate would bound its mass by $1/(wg)$ for its width multiplier $w>2$, which is less than $\theta$. Thus it uses only exterior coordinates.

Consider any pair of its nonzero components. Their two-coordinate maximum atom exceeds $1/(2g)$ by conditioning on the other coordinates, so a fiber in the $g$-by-$g$ integer square has more than $g/2$ points. The determinant argument above applies since $2g^2<q$: they lie on one integer line with both step components nonzero and the primitive step gives the same modular relation. Since $g$ is even by the divisibility guard, this fiber has at least $g/2+1$ points. A step component of magnitude at least two would require length at least $g$ in a coordinate of span $g-1$. Thus both primitive step components have magnitude one. Fixing a nonzero component as a pivot, all nonzero component ratios to it are now $\pm1$. The singleton case needs no pair and gives the same conclusion. The line therefore has a primitive representative with entries in $\{0,\pm1\}$, and its integer range is below $Ng<q$ by $g<2^{110}$.

Let $F_8$ be the density at zero of a sum of eight independent uniforms on $[-1/2,1/2]$. The representative cannot have eight or more nonzero components. For any eight such components their signs are harmless by reflection and their normalized integer atom is at most $F_8+2^{-53}$ by the quotient-jitter comparison above, applied to these exterior coordinates with $M=1$ (their gcd is one and its proof did not use mask orthogonality). The inclusion-exclusion formula follows by differentiating the volume of the part of the unit cube whose coordinate sum is at most $y$: before the upper constraints the simplex has volume $y^8/8!$, and each violated constraint shifts the threshold down by one. At $y=4$ this gives
\[
 F_8=\frac{4^7-8\cdot3^7+28\cdot2^7-56}{7!}=\frac{151}{315},
 \qquad F_8+2^{-53}<\frac12 .
\]
Adding further independent draws cannot increase a maximum atom. Therefore the representative has at most seven nonzero components and norm at most $\sqrt7<3\le B_{\rm E}$. Its infinity norm is one. This proves the actual raw inverse assertion at $\theta$ for every nonzero homogeneous-zero row and the kernel part of B.8 for arbitrary raw-heavy stacks. It also proves the raw rank conclusion just stated. Its coefficient packing into the uniform SIS instance is verified for every eligible short multiple in msis_norm and Targets.

Actual good marks have rank at most two from $g^3\mu_{\rm tr}\ge10^{12}$. By the two rank-two cases above they have rank one, as the formal view excludes a zero stack for a good mark. In a nonzero rank-one usable stack write each symmetric cell as a scalar multiple of $v v^\top$ for a generator $v$. Diagonal Booleanity then gives $v_i^2=v_0 v_i$ at every nonhomogeneous coordinate. If $v_0=0$ all coordinates vanish, contradicting rank one. Normalization by $v_0$ yields a Boolean witness by the constraint evaluation, so the stack has no form kernel. Consequently the good-kernel event has probability zero. The extraction proof separately retains the no-kernel probe and detection obligations. The Euclidean lifting procedure below remains a valid implementation whenever a candidate kernel vector is presented, without changing the zero-probability argument on actual good marks.

### Exact polynomial-time lifting

First normalize the input relative line at a nonzero coordinate. A scalar representative with all coordinates in the base field exists exactly when all these coordinate ratios lie in \(\mathbb F_q\). When the test succeeds apply the procedure below to that base-field normalized representative. When it fails there is no integer short multiple of the line.

For a stack with arbitrary entries in \(K\), expand each row into its two scalar rows in the basis \(1,T\). A stack fiber is exactly the corresponding fiber of the scalar expansion because the search vector is base field valued. Thus if the stack is raw-heavy, its ordinary expanded row space has dimension at most one by the same universal pivot bound. The nonzero relative row space is contained in its scalar extension and has dimension one, so every relative kernel vector is a relative scalar multiple of an ordinary generator. The same proof of existence and norm conversion applies to that generator and to every relative line representative. This covers every raw-heavy stack and does not require the stack to be usable.

For B.8 on any raw-heavy base-field stack, the rank bound already proved gives rank at most one, and hence this base-field representative always exists for its nonzero relative line. Its kernel property is equivalent to that of the base-field generator, whose zero homogeneous coordinate and short representative are established by the same raw proof. The generalized integer-multiple claim outside raw-heavy stacks follows directly from ell and msis_norm.

Given a nonzero modular kernel vector $v$, choose any coordinate $j$ with $v_j\ne0$. For every coordinate $i\ne j$ form $a_i=v_i/v_j\bmod q$, using its least nonnegative integer representative. The integer pairs satisfying $u\equiv a_i d\bmod q$ form the rank-two lattice generated by $(q,0)$ and $(a_i,1)$, of determinant $q$. If a primitive short multiple $x$ of $v$ exists, then $x_j\ne0$ and the reduced rational $x_i/x_j=u_i/d_i$ has $d_i>0$ and $|u_i|,d_i\le B_{\rm E}$. This pair is in the stated lattice, is primitive as an integer pair, and has length at most $\sqrt2 B_{\rm E}$.

Find a shortest nonzero vector of each such lattice by two-dimensional reduction. Order a basis $u,v'$ so $\|u\|\le\|v'\|$. Subtract from $v'$ the nearest integer multiple of $u$ in its projection, obtaining $r$ with $|u^\top r|\le\|u\|^2/2$. If $\|r\|<\|u\|$, swap and repeat. Otherwise use the reduced basis $u,r$. For a lattice vector with second coefficient zero, the smallest nonzero length is $\|u\|$. With second coefficient $\pm1$, minimizing the first coefficient gives length at least $\|r\|\ge\|u\|$ since the projection coefficient is at most one half in magnitude. With second coefficient of magnitude at least two, the perpendicular length alone is at least $2\sqrt{\|r\|^2-\|u\|^2/4}\ge\sqrt3\,\|u\|$. Therefore the reported $u$ is shortest. If a swap has $\|r\|^2\ge\|u\|^2/2$, the next projection multiplier has magnitude at most one. When it is zero the next reduction stops. When it is $\pm1$, the squared next remainder is at least $\|u\|^2+\|r\|^2-2|u^\top r|\ge\|r\|^2$, so it also stops. Every swap except possibly the final swap thus reduces the squared shorter length by at least a factor of two. Starting from the displayed lattice basis with coordinates of magnitude at most $q$, the integer arithmetic uses polynomial bit time in $\log q$.

If the pair $(u_i,d_i)$ exists, the selected shortest pair has no greater length. If they were independent, the absolute determinant of their two columns would be a nonzero multiple of $q$ and also at most $2B_{\rm E}^2<q$, a contradiction. They are collinear, and the primitive integer pair must equal the shortest up to sign, since the shortest cannot be a proper nonzero multiple of an available shorter pair. Orient the returned pair with positive second coordinate and check its size and congruence. Return failure if no such pair is found in any coordinate.

Let $l$ be the least common multiple of the resulting positive denominators and set the coordinate $j$ of the candidate equal to $l$, with coordinate $i$ equal to $u_i l/d_i$. This is the primitive integer vector with the ratios computed, since any proper integer divisor would contradict minimality of $l$. If the short generator exists this candidate is that generator up to sign. In every case check the line membership with a nonzero modular scalar and the exact squared Euclidean bound before returning a vector. The least common multiple and coordinate arithmetic have bit length bounded by $O(N_\star\log q)$ and the independent two-dimensional computations are polynomial in $N_\star,\log q$. Denote this total bound by $T_{\rm LIFT}$. It gives the same costed packing and success implication in Targets.

## Amendment msis_norm

Set \({\rm msis\_norm}=2\) in the stated integer coefficient basis. An integer short multiple \(x\) of a relative kernel vector has \(Z(x\bmod q)=0\) by relative linearity. Its coefficients are base-field valued, so separating the two coordinates gives \(x_0=0\bmod q\) and \(A\hat x=0\bmod q\). The norm guard \(2B_{\rm E}<q\) makes the omitted homogeneous integer coordinate zero. Packing copies all others once and preserves the norm. It yields a nonzero solution to the exact programmed challenge. The same argument at the guarded infinity norm uses the corresponding infinity bound. The raw-heavy existence theorem on the actual base-field domain in msis_bound gives an eligible integer short vector, as does any valid output of the lift. These imply the kernel norm and reduction soundness clauses.

## Amendment msis_cols

Use $h_{\rm SIS}=\min(\ell,4000000)$. The full published coefficient row remains sampled at every position, including its independently uniform homogeneous column. The ordered active nonconstant positions are exactly $1$ through $N+5903$, all within $h_{\rm SIS}$ by ell. All remaining witness coefficients are zero, including every position beyond $h_{\rm SIS}$. Uniform input to the amended SIS instance programs the first $h_{\rm SIS}$ columns. Sampling the other coefficient positions independently from the same law yields exactly the full oracle and ciphertext distribution, including under repeated queries as in Targets. Assume a nonzero modular form-kernel vector has a nonzero Euclidean-short integer multiple with norm at most $B_{\rm E}$. Its homogeneous coordinate is zero over the integers because $2B_{\rm E}<q$. Pack the active coordinates in the initial challenge columns and zero every other coordinate. This gives a nonzero vector with unchanged norm and satisfies the SIS equation because the coefficient form's nonconstant part is exactly the challenge inner product on that packing. All unused columns enter only as extra independent oracle coins, so the reduction uses one SIS instance of precisely the rank, width, bound and norm scored by the unchanged M1 rule.

## Amendment native_z

The C7 guard fixes the radix parameter \(b_0=2^{4096}\). At this radix, set \({\rm native\_z}=\sum_{i=0}^{11}z_i b_0^i\). The \(z_i\) are the twelve native generator coefficients displayed in search_spread, in that order. They are fixed decimal integers between zero and \(p-1\). This packs the integer polynomial \(z(W)\) at \(b_0\) without changing its coefficients. In this certificate \({\rm native\_z}\) denotes the packed integer, while \(z\) in the field proof denotes its residue class.

### Packed native modulus

Set \(M_0=b_0^{12}-18b_0^6+82\), the inline modulus in the model expressions. This is the native monic modulus \(M(W)=W^{12}-18W^6+82\) evaluated at \(b_0\). It is between \(b_0^{12}/2\) and \(b_0^{12}\): the subtracted term has magnitude at most \(18b_0^6\), which is below \(b_0^{12}/2\), and \(18b_0^6>82\). Evaluating a polynomial at \(b_0\) commutes with reduction modulo \(M(W)\) followed by reduction modulo \(M_0\), because the difference is a polynomial multiple of \(M(W)\).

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

### Exact native digits and zero checks

Write \(c_i=[W^i]R(W)\). For each checked index \(i=0,\ldots,11\) the exact guard expression evaluates
\[
 d_i=
 \left(\left[\left\lfloor\frac{{\rm native\_eval}-\lfloor M_0/2\rfloor+
                 \lfloor b_0^i/2\rfloor}{b_0^i}\right\rfloor+
                 \frac{b_0}{2}\right]_{b_0}-\frac{b_0}{2}\right)\bmod p ,
\]
where \([\,\cdot\,]_{b_0}\) is the least nonnegative remainder. All coefficients of \(R\) have magnitude below \(b_0/2\). For \(i>0\), the total contribution of lower digits to \(R(b_0)\) has magnitude below \((b_0/2)(b_0^i-1)/(b_0-1)\le b_0^i/2\), and is strictly smaller here by the stronger coefficient bound. Thus the floor after the addition of \(b_0^i/2\) removes the lower digits exactly, leaving \(c_i+b_0 h_i\) for some integer \(h_i\). The same equation for \(i=0\) holds directly. Subtracting \(b_0/2\) after the displayed centered reduction recovers \(c_i\), so the test reduces \(c_i\bmod p\).

In this evaluation the signed bit lengths of the twelve recovered digits before their reduction modulo \(p\), with sign preceding the bit length, are
\[
 (-3121, -3121, -3120, -3120, -3119, -3119, +3118, +3118, +3117, +3117, +3116, +3116).
\]
The final twelve residues are \((0,0,0,0,0,0,0,0,0,0,0,0)\); The guards check these equalities using precisely this expression, at the index lists stated in their sections. The degree bounds prove that no coefficient can disappear into a carry or into the packed modulus. Therefore \(R(W)\equiv0\bmod p\) coefficient by coefficient, and \(A(z)+\rho_0B(z)=0\) in the native quotient. As \(2\ne0\bmod p\), this is \(F(z)=0\). This establishes the certified isomorphism and both decoding maps used by the efficiency and correctness arguments in search_spread and Targets. The new definitions serve only this arithmetic certificate. They do not participate in a generic-group or oracle assumption.

## Targets

Fix any parameter set satisfying the amended model, the protected system shape, any admissible evaluation points, and the stated group and oracle models. In the chosen modes use the coefficient positions of the two-relative-coordinate description, the relative form field in Amendment C5 and the mask and scale coins of Amendment C7, and the single-sector QAP encryption and decryption of Amendment n1. The amended inverse theorem applies to the equal-width reference box by (P3); msis_bound proves the actual mixed-sampler bounds separately with Amendments I3, I4 and I6. The charged-mark bound is proved in Amendment Ncmp. Correctness and extraction use the same external witness relation, oracle model, budgets and probability bounds. Internally the projected witness forgets its Boolean tags.

For an arbitrary nonzero usable stack, passing the exterior tests and satisfying the ties with kernel-free relative row dimension at most three, C7 gives a single normalized witness with proportional symmetric cells, at least one nonzero. The three independent summed probes are uniform on that witness line, since one nonzero cell already gives a surjective linear map to the line. Their all-zero probability is \((q^2)^{-3}\) over the relative coefficient field and \(q^{-3}\) for the base-field physical cells with base-field probes. Both are below \(2/q\). This proves the full-domain sketch statement. For actual good marks the sampler gives rank one and the normalized line is kernel-free as shown in C7.

### Correctness with error $2/q$

Fix a witness. Its completion and all eight tag variants are internal witnesses by Bsearch and D. Conditional on the seed and on all other scalar coins, the first third-tag value is zero before sampling $y$. Each corner's $y$ value is a uniform linear form, with homogeneous coefficient one. For any two distinct corners, a differing Boolean coordinate and the homogeneous coordinate give a two-by-two coefficient determinant $1$ or $-1$, hence their forms are jointly uniform. The probability that one of the three first-triple values is zero is at most $3/q$. The probability that both disjoint triples have a zero is at most $9/q^2$, by the union bound over nine pairs. This is the fallback probability, not a correctness error. These events are independent of the integer sampler. When a triple passes, n1 recovers the three centered logarithms exactly, reconstructs its target using the corner identity, and removes its one known seed and search scalar to obtain $[\kappa]_T$. This argument works even if the final target's linear base vanishes. If both triples fail, the evaluation-point mode of n1 gives the same key for every admissible coin tuple. The decoder therefore always recovers the message from an honest ciphertext and a witness. Since the actual one-cell key weight is $\xi_{\rm key}(w)=1$ for every such input, decryption fails exactly when $\xi_{\rm key}(w)=0$, with both events empty. The auxiliary honest relative U weight is $Z(w)^2=T(1+Tz'(w))^2\in K$, which is nonzero because the coefficient of $1$ in $1+Tz'(w)$ is one and $K$ is a field. Normalizing that relative stack yields the actual scalar weight one. This proves Theorem 5.6 in full, with error zero, at most $2/q$.

### Extraction and the reduction

For the protected budget $Q<2^\lambda$, use three independent uniform vectors $b_1,b_2,b_3$ to sketch the single stack. A G1 record stores the coefficients of its $L_i$ entries, obtained under source additions and scales. A G2 record stores its three coefficient dot products on the $R_i$ entries with the $b_j$. At a pairing their products are exactly the three sketches $Wb_j$ of its $L_iR_ell$ coefficient matrix. GT additions and scales act coordinatewise on these sketches. Initial GT records, including the alpha item, have zero stack; the same zero is used for pure guessed labels. Under formal equality the sketches agree by C7. Store initial source coefficients through indexed coordinate records and materialize full vectors on first use. Test the result and existing-record difference as in Ncmp. Row reduction of their three sketches and enumeration of the at most four possible Boolean pivot assignments with homogeneous bit one permits a direct internal witness check. Return its ordinary projection only on success. Each update costs $O(N_\star)$, and each check costs $O(N_\star+|S|)$. Initialization costs $O(N_\star+L_{\rm labels})$ including the labels. This gives the target bound $O((Q+1)(nN+|S|)+L_{\rm labels})$ and always outputs a witness or $\bot$.

The reduction receives a uniform scalar SIS matrix $A$ with $h_{\rm SIS}=\min(\ell,4000000)$ columns, as defined in msis_cols. At the selected seed program columns $1$ through $h_{\rm SIS}$ with its entries in the public degree-one evaluation basis. The coefficient array used by encryption has all $\ell$ columns. Sample each remaining column and the independent homogeneous column exactly as fresh uniform scalar oracle entries and cache them on repetition. The seed oracle at all other inputs remains lazy independent uniform. This gives exactly the uniform full ciphertext coefficient law since the programmed slice was itself jointly independent uniform and the additional columns are independent. Every active position belongs to that slice. The $O(\ell+1)$ operations for seed initialization are within the fixed reduction setup cost because $\ell+1\le N+5904+6500000<2D$. Run the adversary once and simulate all labels, names and random oracles by the stated lazy tables. Both output procedures use the answered generic-group transcript, independent private sampling, and their programmed uniform seed rows.

The reduction keeps records evaluated at its private test point, using the protected rules for guessed operands and for existing records. It tries the first GT result whose label has an existing record of different private value, using the difference expression, and also the target label's record if present. For each tried expression it computes one gradient at the common independent recovery point and tests its relative span over $K$ for a kernel vector. If the span contains a relative kernel, select a nonzero vector in the intersection and apply Euclidean LIFT with radius $B_{\rm E}$. An output from LIFT is a short multiple of that kernel vector. The returned short multiple has a base-field reduction. Its two coefficients in $Z(x)/J=0$ give $x_0=0\bmod q$ and $A\hat x=0\bmod q$. The norm guard forces $x_0=0$ as an integer, and the lift gives $\|x\|_2\le B_{\rm E}$. Reduction and packing commute, and packing preserves all ordinary and tag coordinates by Amendment ell and adds only zeros. This packs the output into a nonzero Euclidean-norm-at-most-$B_{\rm E}$ solution to $A\hat x=0$, exactly for the challenge whose rank, columns, bound, and norm are costed by M1. If no such output is found the reduction returns $\bot$. Denote its success probability by $s_b$. The cost is $t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT}$ with $Q_H$ the maximum per-oracle query count, $C_R=O((N_\star+n)D+\mu)$ for the fixed simulation setup and postprocessing, and $T_{\rm LIFT}$ the time of the lifting step. The reduction-time argument in C7 proves this reduction-time bound on the revised lists, including the original private record and gradient loop costs and the new fixed setup. The inverse conditions and comparison count do not enter those time calculations. The Euclidean lifting-time proof in Amendment msis_bound applies since $2B_{\rm E}<q$ and $2B_{\rm E}^2<q$ by (I6). In particular the cost is $t+O(Q+d_R Q_H+\mu)+\operatorname{poly}(D,\log q)$ using $n,N_\star\le D$.

Here is how the first-mark bounds apply to these algorithms. The degree and view for the field encoding and the relevant gradient formula are derived in C7. The record invariant uses no inverse premise: setting guesses to zero commutes with additions and pairings, and pre-mark label reuse comes from formally equal expressions. Formally equal target expressions have identical stacks, because their fiber equations hold for every formal field search vector. Thus their records also have equal sketches. A good mark is defined at the lower cutoff $\theta_c$, and passes the single-cell QAP tests by C7. Its stack is nonzero by the view, and has rank at most two by Bsearch and $g^{-3}<\mu_{\rm tr}<\theta_c$. The two rank-two alternatives are excluded for the mixed widths by msis_bound. Rank-one usable stacks have a homogeneous Boolean witness and no kernel by the same amendment.

For the detection statement of Lemma B.14(c), take any first mark carrying an expression. This includes charged guess-free target comparisons and recorded-key hits. At a difference mark the guess-free difference is formally nonzero, and setting all guess variables to zero therefore preserves it. The earlier operand records supply that difference, including the zero record assigned to an old pure guess if it is used as an operand. Clearing denominators gives a polynomial nonzero at some formal search vector and valid coin tuple, hence a nonzero polynomial jointly in the coordinates and coins. The test samples the formal search coordinates uniformly and independently of the valid private coins. The actual law of the emitted vector is used for first-mark probabilities but is unnecessary for this private identity test. Earlier formal equalities still hold at every private point, so a nonzero private evaluation identifies exactly the marked difference. The product-set root bound gives failure probability at most $d_f/(q-D)\le\varepsilon_f$. A recorded-key mark carrying an expression already has its guess-free expression in the table, by the record invariant; that record persists. A collision whose difference contains a guess does not carry an expression. Name negatives are target results and obey the same invariant.

For Lemma B.14(d), conditional on recognition of a good first mark, C7 gives the recovery gradient $sWy$. Each valid coin sample has independent uniform $y$ and nonzero $s$, so that gradient is uniform in the row space of $W$. The alpha item has zero stack and derivative. Every good stack has rank one by msis_bound. One independent recovery point fails to span with probability $1/q\le\varepsilon_f$. The recovered ordinary line spans the relative row space over $K$. Thus the simultaneous recognition and recovery claims hold with their prescribed separate failure allowances. For the normalized witness $w$ one has $Z(w)\ne0$ and $Z(cw)=cZ(w)\ne0$ for every nonzero $c\in K$. Thus the good-kernel event has probability zero, at most $s_b+2\varepsilon_f$, while the ordinary reduction and lifting are defined for all programmed inputs.

For a good first mark with no kernel the C7 classification of the one-cell rank-one stack gives an extended witness in its row space. Its ordinary projection satisfies the external system. In that sector the linear map from a probe to $Wb$ has image the row space by symmetry. Uniform independent probes give three independent uniform vectors in this space, even conditional on the run. In dimension $a\le3$, the chance of failing to span is bounded by $\sum_{j=0}^{a-1}q^{j-3}<2/q$: equivalently the $a$ rows of the random $a$-by-3 coordinate matrix are independent uniform three-dimensional vectors and the next row falls in the span of $j$ independent previous rows with probability $q^{j-3}$. At a difference mark the extractor tests the record difference. If the old entry is a pure guess, a guess-free difference requires the result to contain that same guessed variable with coefficient one. The label has therefore been used in an answered call, possibly the current call, and has a zero record by the test. At a key mark it tests the record of the result that obtained the target label. An initially received record has zero stack and thus is no good mark. These facts from the record invariant show that if the sampled vectors span, the witness is among the assignments tested. So the probability of a good first mark with no kernel vector and with extractor failure is at most $2/q$.

Let $u=2Q+2$. Every target query run has a first mark. The initial and guessed-mark estimates in the conservative generic envelope and the charged-mark estimate of Amendment Ncmp bound their three probabilities by
\[
\left(\binom{L_1}{2}+\binom{L_2}{2}+\binom{L_T}{2}\right)\varepsilon_f,\quad
N_{\rm cmp}(u)(\theta+\varepsilon_f)
+\left(\binom{L+3u/2}{2}+L+3u/2\right)\varepsilon_f,\quad
2^\lambda/N_{\rm free},
\]
respectively. These estimates concern the same sampler, oracle and record laws and use only the already checked view and degree properties, budget, and label counts. Together with the two good-mark cases they cover the event of a target key query and no witness. Their sum is at most $s_b+E(u)$: the good-mark excess is $2/q\le (8u+8)\varepsilon_f$, using $\varepsilon_f\ge1/q$; the exact guess term is $2^\lambda/N_{\rm free}$ by the conservative generic envelope. By (P5) and the generic-ledger implication of Amendment Ncmp $E(2Q+2)\le(Q+1)/2^\lambda$. Hence for each $b$ the target-query and no-witness probability is at most $(Q+1)/2^\lambda+s_b$, with exactly the stated oracle budgets and one MSIS instance. This proves Theorem 5.9 with its extraction time and soundness as above.
