# Praxis with a quadratic form and one pairing cell

Here $N$ is the protected external variable count and $N_\star=N+10246$ is the number of internal Boolean box coordinates. The 10246 internal Boolean coordinates preserve the external witness relation by extension and projection.


## Amendment C5

Require $\mathrm{ring\_mode}=d_R=1$, $\mathrm{ring\_log}=0$, $\lambda=100$, $N=391693$, $\nu=2048$, $n_{\mathsf c}=1692$, $n=2$, and $K_1=K_2=1$. Take $p=\mathrm{pack\_digits}$ and $p_f=\mathrm{form\_pad}$ to be integers with $1\le p\le d_R\le4p$, $1\le p_f\le d_R$, and require an integer $0\le\mathrm{unused\_cols}\le4000000$. In particular $k=1$ follows from Amendment n. Use the degree-one integral ring with unit basis and reduction to the prime field. Evaluation, inverse evaluation, and both transposes are identity maps. Write $L=N+10247$, $S_0=\lceil(D-1)/\nu\rceil$, $J_Q=\lceil(D-1)/\Delta\rceil$, $J_R=\lceil\nu n_{\mathsf c}/\Delta\rceil$, $J=J_Q+J_R\le597$, and $m=\ell+1$.

Every entry of the single coefficient row is an independent uniform scalar, including unused columns. The homogeneous column is independent of this row. Inactive coordinates are zero on witnesses. Charge at most $W=2L$ scalar row operations, including the homogeneous entry and a second complete pass over the supported columns. For the remaining work set
\[
V=2D+N+10243+n_{\mathsf c}+32+5L+\Delta-\Delta/\nu+S_0+16+J+1+1000000+3\cdot10243 .
\]
The two length-$D$ power and cofactor trains and the linear products for the QAP evaluations use the first four terms. The two left and two right factor arrays per coordinate require at most five field products by C7, and the physical correction arrays use the indicated common nonmultiples, multiples, and successive shifts. The fixed allowance includes inversion of the two scales and the interpolation denominator, evaluation of the sparse public factors, and the two exponentiations with at most 189336 field operations combined. The completion contributes at most three extra scalar operations per coordinate. The guard requires $W+V\le3m$, which pays for this scalar arithmetic. The source-generator multiplications are charged separately in the protected cost formula. The challenge coefficients are programmed in all $m$ columns; no omitted coefficient has a reduced randomness requirement.

Partition the QAP roots into the $N+10248$ Booleanity and key singleton factors and $n_{\mathsf c}$ constraint cosets. Their vanishing factors at $\tau$ are respectively $\tau-p$ and $\tau^\nu-a^\nu$ for a coset represented by $a$. Compute $\tau^{2^j}$ for $1\le j\le11$ by successive squaring. On the list of $b=N+10248+n_{\mathsf c}$ factor values, ordered with singletons first, use prefix and suffix products to get their product and their outer complements. Prefix values through the singleton group and the whole list give $Z_0(\tau)$ and $Z_*(\tau)$. A first value and an end complement can be copied without multiplying by one. The full prefix uses $b-1$ products, the suffix excluding its unused first product uses $b-2$, and the $b-2$ interior complement products supply the rest. At a coset node of size $2^j$, split it into its two child cosets of size $2^{j-1}$. Each child's vanishing evaluation is the precomputed power $\tau^{2^{j-1}}$ minus the corresponding public power of a representative. The two child complements are the outer complement at the parent times the sibling vanishing evaluation. With two multiplications per internal node of a $\nu$-leaf tree, this provides all $Z_*(\tau)/(\tau-p)$ using $2(\nu-1)n_{\mathsf c}$ products after the outer pass. At $\rho$ the complement is $Z(\tau)$. The sum of all products is at most $3b-5+11+2(\nu-1)n_{\mathsf c}=2D+N+10243+n_{\mathsf c}+11$, which fits the $2D+N+10243+n_{\mathsf c}+32$ term, with room for the sixteen tag and key products. The public QAP coefficients at $p$ are encoded with the fixed multiplier $1/Z_*'(p)$. Multiplying an encoded point coefficient by its cofactor now makes the exact Lagrange contribution with one multiplication. The sixteen-multiplication allowance below covers the nine tag Booleanity coefficients and the five entries at the key point. The 10243 completion variables each contribute the same three Booleanity coefficient roles as an exterior Boolean variable. Their 30729 additional scalar products are accounted for in the explicit C5 allowance. All these scalars are over $\mathbb F_q$.

For the factors compute $s y_i$, both products in $d A_i+\Omega y_i$, its product by $s$, $d^{-1}(B_i-y_i)$, and $\Omega S_i$. This direct order uses six products, so instead compute $M_i=(sd)A_i+\Omega L_i$, sharing $sd$ across all coordinates. The local cost is then one for $L_i$, two for $M_i$, one for $S_i$ and one for $R_i$.

Advance the sparse train from $\zeta_0$ by $\tau^\nu$. Advance the non-sparse train from $\zeta_1\tau$ by $\tau$ or $\tau^2$, depending on whether the next omitted multiple of $\nu$ causes a gap. The available powers and both progressions cost at most $\Delta-\Delta/\nu+S_0+16$. For the right bases prepare $h=(\tau^\nu)^{\Delta/\nu}$ by at most 508 binary products; multiply initial values from $Z_*,Z_0,s$ and the inverse scales, then advance each of the two chunk trains by $h$. The resulting linear progression cost is at most $J+1$, apart from a fixed allowance of 520 products including computing $h$. This recurrence is also valid when $\tau=0$.

The five tag numerators of n1 use at most 100 products when evaluated with the cached inverse of $Z_*(\tau)$. Fewer than ten inversions each cost at most 508 products by Fermat powering. Computing $\kappa$ and $\alpha\kappa$ takes two field products. Both exponentiations use the shared table of generator powers from two to seven, costing six target-field products. For each exponent use 85 three-bit windows with three squares and at most one table product per window. The combined count is $6+2\cdot85\cdot4=686$ target products, with at most $686\cdot276=189336$ scalar products by search_spread. The 520, 100, inversion and target allowances sum to below the fixed one million. This yields $S_{\rm nz}+3m$ field products before the fixed-base source-group operations. The sampled shift application uses bounded addition tables by Bsearch.

Defining the public selector at other shapes or levels to use the unchanged protected construction gives the original four asymptotic bounds there. At the one amended point $(100,391693)$ the admitted shape, cap on $m$, and finite list, transform and search bounds yield uniform constants over all admissible instances and parameters. In the scored subgroup setup, preparing the point and fixed spectra from D and n1 takes $O(|S|+D\log D+\log q)$, with the published finite moment table independent of the input instance. Sample or read at most one seed-oracle entry per matrix position and use at most one key-oracle query. Outside the search the scalar work is $O(n_1+n_2+k(\ell+1)d_R+D\log D+|S|)$ in this ring. The protected size and group tariffs are replaced only by the counts explicitly proved in n1, n2 and their decoder count amendments.

## Amendment C6

Require $n=2$, seed mode one, $s_0=n/2=1$, odd $q$, $2n\le D$ and $\Delta\ge n+3$. The fixed prime satisfies $q\equiv2\pmod5$. Quadratic reciprocity gives $(5/q)=(q/5)=-1$, so $T^2-5$ is irreducible over $\mathbb F_q$. Frobenius fixes $1$ and sends $T$ to $-T$, since it permutes the roots and does not fix a degree-two generator. Each Frobenius matrix and its transpose is diagonal in the basis $(1,T)$ and takes at most $ns_0$ products. The actual form is $z(v)=v_0+T\sum_i a_i v_i$. Its seed-dependent coefficient is computed from the actual public row above, and its constant coefficient is the actual homogeneous Boolean coordinate.

## Amendment I3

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

Require $(N+10246)\cdot10^{13}<2^{64}$. This conservative dimension guard holds at the fixed external dimension. Also require
\[
 620998364+33n^2+81936K_2+5k\le 632000000+m.
\]
This is the expanded scalar decryption ledger in Amendment n1. The parameters also obey $2K_1K_2=n$ by C7.

For the concrete search require $\mathrm{dec\_pairings}\le2404$, the equality $300000+300(23\cdot508+400+2404)+144\cdot2504=5006976$, and $6[840518-(10001/10000)4353]>5016977$. Its constant left side is $25084936941/5000>5016978$, which suffices for the fixed-work inventory. The complete operation inventory in search_spread proves these sufficient reserves, counting target products, basis maps and verification work. These checks are independent of the inverse theorem.

## Amendment I4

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

Write $B_{\rm E}=\mathrm{beta\_sis}$, $N_\star=N+10246$, $\mu=\mu_{\rm tr}$ and $e=\varepsilon_{\rm tr}$. In addition to the four inequalities on the original inverse bound, require
\[
 R_{\rm tr}=20,\quad g\ge2^{55},\quad g\ge2^{64},\quad 16777216N_\star\le g,\quad
 16777216H_3\le g,\quad H_2^{10}<g^{19},\quad 1000e\le\mu,\quad g^4\mu\ge10000,
\]
\[
 B_{\rm E}\in\mathbb Z,\qquad 2\le B_{\rm E},\qquad 2B_{\rm E}<q,\qquad
 2B_{\rm E}^2<q,\qquad g^3\mu\ge10^{12},\qquad 1000000g^2\mu\ge6671,\quad g/1000\in\mathbb Z,\qquad g<2^{100},\qquad 2g^2<q,\qquad H_1<g^4,\qquad 2g\theta=1,\qquad \theta>\theta_c,\qquad 1000g e\le1,
\qquad H_1T_*\!<q,\quad 4H_2T_*^2<q,\quad 54H_3T_*^3<q,\qquad T_*=R_{\rm tr}g\sqrt{(N+10246)/3}.
\]
The rank geometry, height, and inverse induction above apply to the independent reference sampler with all widths $g$. For the actual mixed-width sampler, the named raw threshold is $\theta=1/(2g)$ and the charged comparison cutoff is $\theta_c=\mathrm{theta\_charged}$. Bsearch and msis_bound separately prove the actual universal raw-heavy rank and kernel conclusions, without passing or tie hypotheses, and rule out every usable rank-two good mark at the lower cutoff.

The fourth generic ledger term and the first-mark partition are proved with the lower cutoff $\theta_c$ in Ncmp, E, and Targets. In particular, usable marks with guessing probability in $(\theta_c,\theta]$ are included in the extraction argument even though they are below the cutoff for the Euclidean raw inverse theorem. Separating the cutoffs never charges the larger one in P5.

## Amendment Ncmp

For the variable $u$ used by the bound $E$, set
\[
N_{\mathrm{cmp}}(u)=\frac{u(u+10)}8 .
\]
Amendment E proves the revised function $E$. The value $u=2Q+2$ and the two tests in P5 retain their protected definitions. The new count applies to the bad events that can pay a $\theta_c$ charge. The other pair and entry terms continue to pay for the full collection of possible coincidences.

### Coupling and bad events

Fix the uniform matrix realization $M$ for the expressions, and fix the adversary's call budget $Q$. The run up to the first query at the target label has the same law as the run with a uniform string in place of the masked message up to that query without its answer, by the coupling of the protected symbolic-game block. In the latter run the oracle answers and the uniform string can be chosen independently of the valid encryption coins and the search vector. The symbolic simulation with formal equality, including its label images, can therefore be sampled before evaluating the expressions at those coins. Every valid newly guessed operand, with validity sampled as in Amendment E, enters as a fresh formal variable of its group. An invalid operand enters no expression. The simulation uses at most three new entries per call, for two operands and one result. Received entries are present at initialization. If a result is already formally equal to an entry, the simulation returns that label rather than inserting a new entry.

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
 \le N_{\mathrm{cmp}}(u)(\theta_c+\varepsilon_f)
       +\left(\binom{L+3u/2}{2}+L+3u/2\right)\varepsilon_f .
\]
This argument holds for every realized $M$, independent of the form packing.

### Generic ledger and scope of the amendment

The generic ledger has the same implication from (P5). In the amended $E$, all coefficients as a polynomial in $u$ are nonnegative and its degree is two. Here $L\ge1$, $N_{\mathrm{free}}>0$ by (P2), and $\binom{L+3u/2}{2}$ expands with nonnegative constant, linear and quadratic coefficients. The new $N_{\mathrm{cmp}}$ has nonnegative coefficients. For real $Q$ on $[0,2^\lambda-1]$, the function $Q\mapsto E(2Q+2)-(Q+1)/2^\lambda$ is convex because its quadratic coefficient is nonnegative. At the first endpoint it is at most zero by the first P5 test. At the second it is $E(2^{\lambda+1})-1$, at most zero by adding the P5 tests. By convexity it is at most zero throughout. The threshold side conclusion of the generic ledger becomes $\theta_c<2^{1-2\lambda}$ for $\lambda\ge1$. Indeed putting $U=2^{\lambda+1}$, we have $N_{\mathrm{cmp}}(U)-N_{\mathrm{cmp}}(2)=U^2/8+5U/4-3>2^{2\lambda-1}$. Every other term in $E(U)-E(2)$ is nonnegative, so the second P5 bound implies the stated strict threshold limit.

The changed count enters admissibility through $E$ in P5. (P1) uses the same degree and support checks and depends on neither cutoff. (P3) supplies the inverse conditions, including the typed $\theta$ for the raw Euclidean statement in I6. The lower cutoff $\theta_c$ remains the one in (P5). The expression, monitor and symbolic-game definitions retain the formal polynomial expressions and the exact oracle label law. In both the symbolic bad-event test and the actual monitor a noninitial, recorded target-group equality is good precisely when the difference or key expression is guess-free, holds identically in the valid private coins at the realized search vector, and its nonzero stack satisfies $\operatorname{gp}(W)>\theta_c$. Usability follows from the formal view, rather than from a second probabilistic test. For a first collision the same two pre-collision records exist in both descriptions, with the difference expression identical by shared formal evaluation and label coupling. If the later record is a guessed operand, its fresh guess term prevents goodness. If it is a result, both definitions use that same target difference and the identical smaller cutoff. For the target-value query, both definitions use the expression of the already recorded label, with the same key identity and cutoff. Thus the good collision and recorded-key cases coincide under the coupling, and all other such events are charged with the root bound or the low-fiber bound above. The initial and unrecorded-label cases retain their separate probabilities. The view lemma uses degree, coin ranges, algebraic identities of the factors and polynomial root bounds, all independent of this count. The implication $\varepsilon_f<1$ used by the comparisons follows as before because $E(2)\ge24\varepsilon_f$ from its fourth term and (P5) remains in force. The factor-one-half lemma concerns the uniform-mask coupling and the two actual failure probabilities, so its argument has no count or bound $E$ as a premise. The initial and guessed-label bounds use only the distinct received-expression comparisons and the uniform as-yet-unassigned target label respectively. The reduction lemma uses the private polynomial degree, gradient distribution, rank and short-vector properties, with no $\theta_c$-charge count. Its success probability refers to the same run and the same instance. Thus those results in the background list of the bound block apply with the same statements and arguments. The charged-mark and generic-ledger results are proved above, and extraction is derived in Targets.

The extractability-error corollary follows with its original statement from Targets and the factor-one-half lemma. For allowable budgets, in the combined bit experiment with uniform $b$, put $f_i=\Pr[\mathsf{Tgt}\wedge\mathsf{Fail}\mid b=i]$. The probability of both a correct bit and extraction failure is at most $1/2+(f_0+f_1)/4$. The target-query bound in Targets gives $f_i\le (Q+1)/2^\lambda+s_i$ for each $i$. Both reductions run in time bounded by $t_R=t+O(Q+d_R Q_H+\mu)+\operatorname{poly}(D,\log q)$, including fixed description and advice, so each $s_i$ is bounded by $\operatorname{Adv}^{\mathrm{MSIS}}(t_R)$ by its defining maximum. Substitution gives extractability error at most $(Q+1)/2^{\lambda+1}+\operatorname{Adv}^{\mathrm{MSIS}}(t_R)$ at the same extractor time. Outside the stated budgets, the trivial probability upper bound 1 yields error $1/2$ as in the corollary. This accounts for every result in the background list of the bound block.

For the factor-one-half step, couple both bits with the same uniform masked string $h$, all coins and non-target oracle values. Set the target answer to $h\oplus m_b$, giving the real law in each bit. Transcripts coincide up to the first target query, so its probability $p_T$ is common. Without it both outputs and the extractor failure agree, and with uniform bit the correct-and-failing contribution is at most $(1-p_T)/2$. On a query it is at most $(f_0+f_1)/2$. Since $p_T\ge(f_0+f_1)/2$, their sum is at most $1/2+(f_0+f_1)/4$. This uses the preserved pad and transcript law, independently of the changed comparison bound.

## Amendment E

For $u\ge0$ set
\[
\begin{split}
E(u)={}&\left(\binom{L_1}2+\binom{L_2}2+\binom{L_T}2+L\right)\varepsilon_f
+N_{\mathrm{cmp}}(u)(\theta_c+\varepsilon_f)\\
&+\left(\binom{L+3u/2}2+L+3u/2\right)\varepsilon_f
 +(8u+8)\varepsilon_f
 +2^\lambda/N_{\mathrm{free}} .
\end{split}
\]
Here $L_1,L_2,L_T,L,N_{\mathrm{free}},\varepsilon_f$ have their protected definitions, and $N_{\mathrm{cmp}}$ is the function proved above. This removes the two separate positive terms $4u\,2^{-126}$ and $2^{-128}$. The third term uses the exact upper table size $L+3u/2$ and the fifth uses the direct label-guess bound. The proof below accounts for each event using these five terms.

Fix a uniform coefficient challenge realization, and use the exact generic oracle and random oracle laws of the construction. Each initial first mark costs at most the total number of same-group received pairs times $\varepsilon_f$: a formally distinct pair has a nonzero cleared difference at every fixed $r$ by the view and degree argument, and a product-set root probability at most $\varepsilon_f$. Formally equal received labels agree and do not cause that mark. The first term covers this bound. If a charged first mark occurs, the symbolic coupling and union bound of Ncmp show that the second and third terms cover all relevant bad results after initialization. In particular, the likelihood of a bad guess-dependent comparison or a redraw is included in that union via its nonzero guess coefficient and the degree bound. There is no replacement of this probability by a computational indistinguishability statement.

The generic oracle here uses an exact uniformly random injection in each group. Perform the validity and collision coupling on the unstopped uniform-mask simulations of Ncmp, where oracle answers do not reveal the analytical target-hit test. The following law imposes no condition on earlier target-label misses. With $k$ assigned valid strings and $t$ strings already tested invalid in one group, among the $2^{\ell_{\mathsf{lab}}}-k-t$ remaining strings exactly $q-k$ are in the unused image. The next previously unseen operand is valid with that ratio, and conditional on validity its field value is uniform among the remaining $q-k$ values. This follows by permuting the unassigned strings and then the unassigned values. Before the first coincidence these counts coincide in the symbolic and actual runs, so one can share the validity bit and evaluate a fresh guess using the exact uniform-collision coupling of Ncmp. Returned values have uniform labels among the still-available strings. The deferred-validity transcript stores the internal validity bits even if an invalid call with two operands does not disclose which one failed. The adversary receives only the actual oracle output. Rejecting an invalid name or operand needs no numerical approximation to this law. For the separate target-guess estimate, an unknown target value has a uniform label among strings neither classified by the exposed partial injection nor ruled out by prior key misses. Permute this residual set while fixing all classified positions and misses. A call that touches a label without classifying it does not remove it from this set. At most $L+3Q+2^\lambda+1$ assigned or excluded positions have been used, including both operands and the result of each generic call and prior unsuccessful key guesses. This is at most $L+3\cdot2^{\lambda+1}+1$. Each generic call touches at most two supplied operand strings, including invalid ones, and one fresh result. A failed name query has no result, and a successful name query returns its already supplied label and at most one inverse label. With at most $2^\lambda$ key oracle queries, the first correct guess before the target label has an accounted record has probability at most $2^\lambda/N_{\mathrm{free}}$, by summing the conditional probability at each guess. This is exactly the fifth term. Other recorded-key first marks already belong to the charged or good cases.

For a good first mark the threshold test is $\operatorname{gp}(W)>\theta_c$, not the larger raw-heavy cutoff. The intermediate interval $(\theta_c,\theta]$ is included. Such marks have rank at most two, since $g^{-3}<\mu_{\rm tr}<\theta_c$ by I6, and are usable by the view proof of C7.

Amendment msis_bound rules out every good mark with a kernel vector under the actual mixed widths. A good mark without a kernel yields a witness in its rank-one row space, and the extractor's probe failure probability is less than $2/q$. The sum of all good-mark failure terms is thus at most $2/q$, within the fourth term because $\varepsilon_f\ge1/q$. Every target query has one of the first marks. Exact random-oracle coupling incurs no separate error.

It follows for the fixed witness-extraction experiment that $\Pr[\mathsf{Tgt}\wedge\mathsf{Fail}]\le E(2Q+2)+s_b$ for each message bit. The initial, charged and guessed-mark estimates are uniform for each fixed matrix. The private and probe bounds are conditional on the marked run. The absence of a good kernel mark holds for every matrix realization. Average the other bounds over the programmed uniform matrix and then use the unconditional reduction success probability $s_b$. $E$ is still a quadratic polynomial with nonnegative coefficients, since $L\ge1$, $N_{\mathrm{free}}>0$ and the amended $N_{\mathrm{cmp}}$ has these properties. With the two unchanged tests of P5, subtract $(Q+1)/2^\lambda$ from $E(2Q+2)$ and use convexity between $Q=0$ and $Q=2^\lambda-1$. This yields the stipulated bound for every allowed $Q$. The positive slope terms still give $\theta_c<2^{1-2\lambda}$ as in Ncmp, and the fourth term of $E(2)$ remains $24\varepsilon_f$. Hence the inverse, degree, view and charged-mark arguments that depend on these two inferences retain them in full. The correctness and group-count proofs use none of the removed terms. The factor-one-half statement applies to the same two actual failure probabilities and gives the unchanged extractability-error corollary by the displayed bound. This establishes the use of the amended function through the generic ledger and extraction target under the same model and oracle budgets.

## Amendment D

The external system $S$ and its number $N$ of Boolean unknowns are fixed. First append 10243 Boolean completion coordinates. These have their own Booleanity tests and zero coefficients in the exterior constraints. Place the three tags after these completion coordinates. Internally extend an assignment with three auxiliary Boolean coordinates $\mathsf b_1,\mathsf b_2,\mathsf b_3$, all unconstrained except for their Booleanity. Put $N_\star=N+10246$. The extended assignment vector has $N_\star+1=N+10247$ coordinates including the homogeneous coordinate zero. Every completed witness of the external system has all eight extended tags, and projecting any extended witness onto coordinates zero through $N$ gives an external witness. The encoding uses no tag as an extra condition on the external system.

Use $N_\star+1$ distinct Booleanity points $d_0,\ldots,d_{N_\star}$, a distinct key point $\rho$, and the same $n_{\mathsf c}$ cosets of size $\nu$ for the external constraints. Hence $D=N+10248+\nu n_{\mathsf c}$. The finite setup selects $n_{\mathsf c}$ distinct order-$\nu$ cosets and $N+10248$ unused singleton points inside $\mathcal H_M$ of order $M=2^{22}$, available by C3. There are $M/\nu=2048$ small cosets to choose from and $M-\nu n_{\mathsf c}=729088$ unused singleton positions. Any such arrangement has the same finite counts; there is no larger-block condition. The public constraint and term labels fix which raw point-value records are used in each position. For an externally supplied labelled record, setup can use any arrangement inside the stated subgroup, keep the raw vectors and apply the corresponding $Z_0$ factors. Every constraint sum divides out precisely those factors, so its predicate is unchanged. If the evaluation points are externally prescribed in the field, the same scheme uses them directly with general interpolation instead of the subgroup FFT; the polynomial identities and correction arrays do not require subgroup membership beyond the constraint coset definition.

 At $d_0$ set $A=0,B=e_0$. At $d_i$, $i>0$, set $A=e_i-e_0,B=e_i$, including the 10246 new Booleanity points for the completion and tag coordinates. Fix a public primitive eighth root $\omega_8$ in the scalar field, which exists because $8\mid q-1$. Set $c_*=(\omega_8+\omega_8^{-1})^{-1}$; indeed $(\omega_8+\omega_8^{-1})^2=2$ since $\omega_8^2+\omega_8^{-2}=0$. At $\rho$ set $A=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$ and $B=c_*(e_{\mathsf b_1}+e_{\mathsf b_2}-e_0)$. On the constraint cosets keep the protected evaluations, extending those linear forms by zero in every completion and tag entry. The coordinate polynomials are the unique interpolants of degree below $D$. Store their sparse point-value descriptions rather than a dense coordinate-by-degree table. Define $Z_0$ to vanish at all $d_i$ and $\rho$, $Z$ at every evaluation point except $\rho$, $Z_*=(X-\rho)Z$, and $L_\rho=Z/Z(\rho)$. Thus $Z_*=Z_0Z_{\mathcal K}$, where $Z_{\mathcal K}=\prod_t(X^\nu-\delta_t^\nu)$ is the monic coset vanishing polynomial.

Here is the QAP criterion under this setup. For a symmetric $W$, $P_W=A^\top W B$ takes values $0$ at $d_0$, $W_{ii}-W_{0i}$ at $d_i$ with $i>0$, and $c_*^2(W_{\mathsf b_1,\mathsf b_1}+W_{\mathsf b_2,\mathsf b_2}+2W_{\mathsf b_1,\mathsf b_2}-W_{0,\mathsf b_1}-W_{0,\mathsf b_2})$ at $\rho$. Once the Booleanity tests hold, this last expression equals $W_{\mathsf b_1,\mathsf b_2}$, using symmetry and $2c_*^2=1$. On each constraint coset $P_W/Z_0$ is the list of terms in that constraint's quadratic test. Let $R_W$ be the polynomial of degree below $\nu n_{\mathsf c}$ interpolating these coset values. The sum of $X^a$ on $\delta_t\mathcal G$ is zero unless $\nu\mid a$, in which case it is $\nu\delta_t^a$. Among degrees below $\nu n_{\mathsf c}$, the multiples of $\nu$ give an invertible Vandermonde matrix in the distinct $\delta_t^\nu$. Consequently all coset sums vanish if and only if $R_W$ omits all divisible powers. Under the Booleanity and constraint tests, $P_W-W_{\mathsf b_1,\mathsf b_2} L_\rho-Z_0 R_W$ vanishes at every evaluation point. It is therefore divisible by $Z_*$, with quotient degree below $D-1$ from $\deg P_W\le2D-2$. Equivalently $P_W-Z_0R_W$ is divisible by $Z$ with quotient degree below $D$. Conversely, either such identity with an allowed $R$ implies the Booleanity values and the coset sum tests by evaluation, and $R$ is the unique interpolated remainder. In the key identity, evaluation at $\rho$ gives exactly the specified corner $W_{\mathsf b_1,\mathsf b_2}$. For a witness vector $v$, these identities apply to $vv^\top$, with $P_v=A_v B_v$ and key corner $\mathsf b_1\mathsf b_2$.

The new key evaluation has $A(\rho)=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$, which together with $A(d_i)=e_i-e_0$ for $i>0$ spans all form coordinates: the differences span the hyperplane of coordinate sum zero and $A(\rho)$ has coordinate sum $2c_*\ne0$. The vectors $B(d_i)=e_i$ are still a basis. These properties, the QAP criterion and the updated $D$ are the only changes in the generic comparison and coincidence arguments, explicitly used in C7. The point descriptions consist of the nonzero input terms and $O(D)$ point data. For evaluation of all coordinate polynomials at a scalar off the point set, tabulate the $D$ Lagrange weights there and accumulate the listed nonzero coordinate entries times their weights. For a witness, accumulate the point values of the two scalar witness polynomials and interpolate only those two polynomials, not the coordinate table. The same subgroup interpolation and vanishing-polynomial algorithms therefore give $O(|S|+D\log D+\log q)$ setup and the claimed scalar polynomial work with these point sets. The 10246 extra Booleanity evaluations and the key evaluation have three added nonzero coefficients per Booleanity point and five at the key point. The extra coefficients are charged in C5 on top of the protected original nonzero-coefficient allowance.

## Amendment ell

Set $p=\mathrm{pack\_digits}$ and $\ell=\lceil(N+10243)/p\rceil+3+\mathrm{unused\_cols}$. Divide the ordinary coordinates into successive blocks of $p$, padding the final block with zeros. Place each block in positions zero through $p-1$ of its ring column and zero-fill other positions. The range $1\le p\le d_R$ from C5 provides these distinct positions. Put each of the three tag coordinates in the constant position of its own separate following column. Append $\mathrm{unused\_cols}$ inactive columns whose input coefficients are identically zero. Column zero takes the independent homogeneous entry. All matrix columns have uniform independent entries in the ring.

The placement is injective, preserves coefficient Euclidean norm, and commutes with reduction and field scaling. The slot-zero form is $v_0$, and all subsequent slots contain the matrix coefficient list in the order of Amendment n. A form-kernel vector has $v_0=0$ and $A\hat v=0$. Thus the short multiple used by the reduction packs to a nonzero solution of the same norm to the uniform Module-SIS problem with dimensions $kd_R,\ell d_R$. For any fixed tag variant of an external witness, condition on all columns except column zero. Since its homogeneous coordinate is one, the independent uniform column zero adds a uniform coefficient vector to the remaining fixed vector. Consequently each form value is uniform on the affine space where the constant is one and every padding slot is zero.

## Amendment Bsearch

Put $A=10243$, $\kappa=\frac{3061}{250}$ and $\kappa_\diamond=\frac{3061}{250}$. Put $\kappa_p=\frac{6123}{1000}$. The divisibility guard on $g$ in I6 makes all the widths integers. Use width $g$ for each exterior coordinate, $G_{\rm pad}=\kappa_p g$ for completion bits, and $G=\kappa g$ for each tag. Write $w_i$ for the width of coordinate $i$ in this paragraph. Draw the nonhomogeneous coordinates $u_i$ independently and uniformly from $\{2,\ldots,w_i+1\}$. Independently draw $u_\diamond$ uniformly from $\{2,\ldots,G_\diamond+1\}$, where $G_\diamond=\kappa_\diamond g$. At $L=N_\star$ the final coordinate is the third tag. Define 
\[
 A_0=\left\lceil\tfrac12\sum_{i=1}^{L-1}(w_i+1)\right\rceil,\qquad
 u_0=A_0+u_\diamond-\left\lfloor\tfrac12\sum_{i=1}^{L-1}u_i\right\rfloor .
\]
For a completed Boolean vector $v$ with $v_0=1$, put $a_i=(w_i+3)/2$, $a_\diamond=(G_\diamond+3)/2$, and use the public integer center
\[
 c_v=\left\lfloor A_0+a_\diamond+
           \sum_{i=1}^{L-1}(v_i-1/2)a_i+v_L a_L\right\rfloor .
\]
With $X_i=u_i-a_i$, $X_\diamond=u_\diamond-a_\diamond$, the centered log is $X_\diamond+\sum_{i=1}^{L-1}(v_i-1/2)X_i+v_L X_L+E$ where $|E|\le3/2$ from the two floors. Its unrounded variance is
\[
 \frac{G_\diamond^2-1}{12}+
 \frac{\sum_{i=1}^{L-1}(w_i^2-1)}{48}+\frac{v_L(G^2-1)}{12}.
\]
The first and second tag increments are the actual corresponding wide tag draws, each with mean $(G+3)/2$. All choices of the standard four-corner identity and the third-tag alternatives remain unchanged because the completion bits are shared. The deterministic bounds $|X_i|\le(w_i-1)/2$ and $|X_\diamond|\le(G_\diamond-1)/2$ and the number of terms bound every centered log and tag increment by
\[
 B_{\rm search}=(N+\mathrm{10253})(13g+1).
\]
The exact inequality $4B_{\rm search}+4<q$ guarantees uniqueness of bounded field representatives and the separate $B_{\rm search}<2^{169}$ support bound is checked in I4. These centering and sampler operations require only the indicated independent draws and integer additions, floors and shifts.

Use $h=285$ public shift directions over the prime $p_0=392177$. The factorization $p_0-1=2^4\cdot127\cdot193$ has prime factors by trial division through 15. The residues of $3^{(p_0-1)/2}$, $3^{(p_0-1)/127}$, and $3^{(p_0-1)/193}$ are $392176,357633,221869$, while the residue at exponent $392176$ is one. The rows below give $j$ and $3^{2^j}\bmod p_0$. For each exponent multiply rows at its set bits modulo $p_0$.

```text
0 3
1 9
2 81
3 6561
4 299428
5 366683
6 106747
7 219274
8 186876
9 61880
10 310349
11 183663
12 169445
13 329855
14 302853
15 328088
16 130200
17 189175
18 245021
```

Thus 3 has order $p_0-1$, proving primality since a composite odd number has fewer than $p_0-1$ units. The exterior indices $1,\ldots,N$ and the distinct row points $y_j=N+j$ with $1\le j<h$ lie in disjoint sets below $p_0$.

Set $a_{i0}=1$. For $1\le j<h$ let $a_{ij}$ be the centered integer representative of $1/(y_j-i)$ in $\mathbb F_{p_0}$. For fixed $j$ the map $i\mapsto1/(y_j-i)$ is injective and nonzero. Thus, summing absolute magnitudes over the full nonzero residue set bounds the actual sum by $196088\cdot196089<2^{36}$, and each signed magnitude is less than $2^{18}$. The zeroth absolute sum is $391693<2^{19}$. Assign 19 completion bits to the zeroth direction and 36 to each of the others. This yields the exact completion count and as in the following definition allows every exterior assignment its integer completion, independent of the tags.

For a fixed direction set $b_j=\sum_i\max(0,-a_{ij})$ and use homogeneous weight $b_j$, exterior weights $a_{ij}$, and weights $-2^e$ on the bits of its own completion block. The other completion blocks and all tags receive zero weights in that direction. All $a_{ij}$ and $b_j$ are deterministic public constants for the fixed shape. They can be obtained by modular integer powers and ordinary sums before instance setup. For a witness with exterior bits $v_i$, its integer completion target is $s_j=b_j+\sum_i a_{ij}v_i$. It is nonnegative and at most $\sum_i|a_{ij}|$. Hence it has a binary expansion within the 19-bit zeroth block or the 36-bit positive block as appropriate, padded with zeros to that length. Those binary digits annihilate the full direction over the integers; the same completion works for all tag variants. Exterior constraint forms ignore the completion coordinates and each added coordinate has its own Booleanity condition in the internal QAP. Completion uses integer additions and bit extraction.

Independently of the centered sampler $u$ and every other private coin, draw uniform independent $\eta_{H,0},\ldots,\eta_{H,h-1}$ in $\mathbb F_q$ and emit
\[
 r=u+\sum_{j=0}^{h-1}\eta_{H,j}H^{(j)}.
\]
To apply these shifts without general field multiplications, for each sampled $\eta_{H,j}$ tabulate $2^e\eta_{H,j}$ for $0\le e<36$ by 35 doublings (field additions). For each $0\le a<9$, tabulate the 16 multiples $0,\ldots,15$ of $2^{4a}\eta_{H,j}$ by successive field additions. Each signed exterior weight, homogeneous offset, and padding power has a public magnitude below $2^{36}$. Its base-16 digits select the corresponding table entries, whose sum with the appropriate sign gives the exact field multiple. The power-of-two entries for pads can be read directly. Summing the selected terms and adding $u$ uses only field additions and subtractions. Each exterior term has at most five digits, each homogeneous term at most nine, and the table for each fixed shift uses at most $35+9\cdot15$ additions. Thus the field-multiplication tariff for application of the sampler shifts is zero, with a finite addition cost linear in the number of nonzero weights. This does not change the sampled vector or its distribution. All honest logs agree with the bounded integer logs from $u$ because the completed witness annihilates every direction. The weights and their padding offsets are fixed public constants for the scored shape, so they are available to both algorithms.

For a row stack $W$ with $WH^{(j)}\ne0$ for any $j$, condition on $u$ and all other shifts. The stack value is uniform on a line, so every output has mass at most $1/q$. If all these images vanish then its law is the unshifted law. The same statements hold for scalar rows, without a passing or tie hypothesis. The charged cutoff exceeds $1/q$ since $\Lambda_3\Gamma_3<q\mu_{\rm tr}$ and $\Lambda_3\Gamma_3>1$. At scalar cutoff $\gamma/g$ with $\gamma=\mathrm{6671/1000000}$, the guards $2g^2<q$ and $g\ge2^{64}$ also imply $\gamma/g>1/q$.

For a rank-$d$ stack, choose a nonsingular $d$-column minor of a basis of the row space. Condition on every uniform shift, which translates a fiber, so we may work with $u$. If the homogeneous column is zero, fix all nonpivot coordinates. The pivot draws are independent, each with at least $g$ distinct values, and a fiber fixes their tuple. If the homogeneous column is nonzero, include it in the pivot basis. Fixing the other nonpivot draws forces the nonhomogeneous pivot tuple, with mass at most $g^{-(d-1)}$, and after it is fixed the homogeneous coordinate fixes at most one of the independent $G_\diamond$ diamond values. In all cases $\operatorname{gp}(W)\le g^{-d}$. When the homogeneous column is nonzero the sharper bound is $g^{-(d-1)}/G_\diamond$. These bounds are uniform in the shift. Also any row space scalar has guessing probability at least the joint maximum fiber, because the joint output fixes its output. The actual raw-heavy inverse and the usable rank-two alternatives appear in msis_bound.

### Full-domain search range and rank laws

The witness-search scalar has the original exterior domain: every Boolean assignment of the fixed system's $N$ exterior variables with homogeneous entry one. The input need not satisfy any constraint. Let $\iota(w,t)$ be its deterministic Boolean encoding, where $t\in\{0,1\}^3$ is any of the tag choices and the extra bits are the unique padded binary expansions of the integer moment sums in the completion rule. The arithmetic capacity proof above applies to *every* exterior Boolean assignment, including those that are not witnesses. For every such $w,t$ and every sampler outcome, the actual scalar searched is $r(\iota(w,t))=u(\iota(w,t))$ because each shift annihilates that encoding. Its fixed center is the displayed $c_{\iota(w,t)}$. The integer centered representative has absolute value at most $B_{\rm search}$. Its second moment is at most $(\sqrt{V_{\iota}}+3/2)^2$, where
\[
 V_\iota=(G_\diamond^2-1)/12+\sum_{i=1}^{L-1}(w_i^2-1)/48+t_3(G^2-1)/12 .
\]
This follows from the independent centered summands and the rounding error bound above, using Cauchy–Schwarz for the cross term with the bounded error. This is the amended Lemma 5.5 for the complete exterior Boolean domain, simultaneously for all eight tag choices. It uses no hypothesis of being a witness, a successful triple, or a good mark.

For completeness the two cases on the entire raw internal Boolean domain also have an exact law. For any raw internal Boolean vector with homogeneous entry one, before the shifts its centered integer has that same range and moment bound, with its own third-tag bit. If that raw vector annihilates all the shifts, the emitted scalar has this same law. If it does not, its emitted field scalar is exactly uniform: condition on $u$ and all but one shift with nonzero dot product and vary the remaining uniform scalar. This case is possible in the raw coefficient algebra because that algebra includes every Boolean pad string. The theorem's witness-search scalar on an exterior assignment uses $\iota$ by definition at every call site. If the search interface is given an internal Boolean string, it projects to the exterior bits and retains the three tag bits, then recomputes the completion before the first group sum. Thus on even that input representation the implemented search always uses the normalized scalar, and the stated range applies to every such input. An initially provided raw pad string is never used as the completion. Recognizing a raw QAP witness in extraction only requires projecting to that exterior input, for which the same map $\iota$ is always defined. Thus no bounded-search claim on a raw, nonannihilating field scalar is used in correctness, efficiency, or extraction.

Here is the amended Lemma 4.5 on the entire raw stack domain, including its exact equality behavior. Let $W$ be any linear stack of rank $d$ (without assuming passing tests, a tie, or Booleanity). Let $V_H=W(\operatorname{span}\{H^{(0)},\ldots,H^{(h-1)}\})$ have dimension $a$. In $\operatorname{im}(W)$ let $C$ range over its cosets modulo $V_H$. Then
\[
 \operatorname{gp}(W)
 =q^{-a}\max_C\Pr[Wu\in C]\le g^{-d},
 \qquad
 \operatorname{gp}(v^\top)\ge\operatorname{gp}(W)\quad(v\in\operatorname{rowspan}(W)).
\]
Indeed the image of the independent uniform shift is uniform on $V_H$. Given $u$, each result in its translated coset has the same probability $q^{-a}$, proving the exact equality formula. For the bound, condition on the shifts and use the full-rank pivot minor argument above. For the second inequality, applying the corresponding linear combination to a specified stack output determines the scalar output.

If the row space is spanned by exterior coordinate unit vectors indexed by $I$, evaluation is equivalent to the projection to those coordinates. Before the shifts those coordinates have exactly independent uniform width-$g$ laws, giving the protected equality $g^{-d}$ for the reference box, with $d=|I|$. In the emitted distribution the restriction of the shift matrix to these columns has rank $a=\min(d,h)$: every square minor up to that dimension is nonzero by the Cauchy root argument in msis_bound, including when the all-ones row is chosen. Therefore for $d\le h$ the output is exactly uniform with guessing probability $q^{-d}$, an explicit stronger equality on that entire unit-span case. For $d>h$ the displayed coset expression is the exact equality, with $a=h$ and the product of $d$ independent width-$g$ draws before quotienting. There is no case in which the pre-shift equality is silently applied to a shifted stack. The dependent generic and inverse steps use the proved arbitrary-stack inequalities and never need to equate the pre-shift and post-shift distributions.

## Amendment mu_tr

Set $\mu_{\rm tr}=\theta_c-100\varepsilon_{\rm tr}$ with $\theta_c=\mathrm{theta\_charged}$, the exact comparison cutoff used in the monitor and E. The raw-heavy threshold remains the original named parameter $\theta$. Its universal Euclidean inverse is proved in I6 and msis_bound. The raw infinity and Euclidean assertions for the emitted sampler follow in msis_bound.

The internal box has $N+10246$ coordinates. The unamended scored $T_{\rm tr}=R_{\rm tr}g\sqrt{N/3}$ still occurs in (I5). For the internal induction use $T_*=R_{\rm tr}g\sqrt{(N+10246)/3}$ and check the three at-least-as-strong dimension inequalities in I6 explicitly. Thus all three required feature-minor bounds for the internal inverse construction hold at $T_*$, while the original (I5) with its smaller value remains checked. For the independent equal-width reference box, trimming, regularization, prefix mass and determinant arguments use $\mu_{\rm tr}$ only as the lower mass level, and their checked inequalities and deductions are restated in I3, I4 and I6. E and the comparisons use $\theta_c$ independently, so the changed trimmed level neither increases the charged probability nor removes any actual good mark.

## Amendment C7

Require $\mathrm{base\_degree}=\mathrm{base\_left}=\mathrm{base\_right}=\mathrm{scalar\_rel}=1$, $K_1=K_2=1$, $n=2$, $\mathrm{mask\_stride}=1$ and $C_{\rm mask}=0$. Use the single pairing cell below with honest weight one, so its key weight is $\xi_{\rm key}(w)=1$ for every witness and all coins. Passing means symmetry, zero Booleanity residual and the exterior constraint identities of D. A good target identity gives a passing nonzero stack. The sampler proof in msis_bound shows that every good passing stack has rank one. Every good raw stack consequently admits the degree-two tied lift proved below. Usability of a physical matrix means passing and admitting that tied lift, with the same row space. No field-trace masking or extra cancellation arrays enter the cell.

### Coins, factors and target

Write $z'(v)=\sum_{i=0}^{N_\star}a_i v_i$, where $a_i$ are the scalars of the actual seed row on the packed ordinary and tag positions. Column zero is independently uniform, and the inactive nonconstant columns have zero witness coefficient and the same uniform seed law. The degree-two form is $z(v)=v_0+Tz'(v)$ in the basis of C6. This places the actual coefficient row in the right exponents below. Decryption uses this row in all center translations and in the final removal of the seed offset. The coefficient layout and kernel remain exactly those in n and ell.

Independently sample $s,d,\zeta_0,\zeta_1$ uniformly nonzero and $\Omega,\alpha,y_i$ uniformly in $\mathbb F_q$. Sample $\tau$ uniformly off all $D$ QAP points. Sample $r$ by Bsearch with the public moment directions. At $\tau$ write $A_i=A_i(\tau)$ and $B_i=B_i(\tau)$. Publish the following two left and two right exponents per coordinate, including the homogeneous, completion and tag positions:
\[
 L_i=s y_i,\qquad M_i=s(d A_i+\Omega y_i),\qquad
 S_i=d^{-1}(B_i-y_i),\qquad R_i=r_i+a_i+A_i-\Omega S_i .
\]
The actual ciphertext group entries are the indicated exponents in their first or second source groups. Public group generators have exponent one. The sparse first-group powers and fixed tag polynomials carry scale $\zeta_0$. The non-sparse first-group powers carry $\zeta_1$. The second-group corrections carry $s\zeta_0^{-1}Z_*(\tau)$, $s\zeta_1^{-1}\tau^{j\Delta}Z_*(\tau)$ for quotient chunks and $s\zeta_1^{-1}\tau^{j\Delta}Z_0(\tau)$ for remainder chunks. The exact published arrays and actual finite work are in n1 and n2.

The target exponent is $\kappa=sL_\rho(\tau)$. It is nonzero on all valid coins, because $s\ne0$ and $\tau$ is off the evaluation points. Send $[\alpha\kappa]_T$ and mask the message with the random-oracle value at $[\kappa]_T$. The auxiliary $\alpha$ occurs only in that transmitted target-group element. For a Boolean vector $v$, the two matched pairings sum in the exponent to
\[
 L(v)R(v)+M(v)S(v)=s\bigl(y(v)(r(v)+z'(v))+P_v(\tau)\bigr),
\]
because the two terms containing $\Omega$ cancel and $y(v)A_v+A_v(B_v-y(v))=A_vB_v$. The published correction bases remove $s(Z_*Q_v+Z_0R_v)$ for the indicated witness, where its remainder has no powers divisible by $\nu$. After correction the cell exponent is
\[
 s y(v)(r(v)+z'(v))+s d_v L_\rho(\tau).
\]
Its base $[s y(v)]_T$ comes by pairing the left sum $[L(v)]_1$ with the second source generator. All subsequent search and normalization steps operate on these actual cell and base values.

### Cleared degrees and independent coin supports

Condition on the uniform coefficient matrix and all public description data. The remaining primitive private coins other than $r$ are independent. Each support has at least $q-D$ elements. The actual box law for $r$ is analyzed separately. For comparing a fixed formal expression at a fixed $r$, clear the denominator $d\zeta_0\zeta_1$; none of these denominators vanishes. An expression in either source group is a linear combination of the received source exponents, the generator and any guessed variables. In the target group it is a linear combination of bilinear products of source exponents, the target generator and the received $\alpha\kappa$ exponent, with any guessed variables of all relevant groups. Every coefficient in this representation is fixed after fixing the symbolic execution.

The maximum left total degree is $D+1$ since $s d A_i$ has degree at most $D+1$, and the scaled power lists and fixed tag numerators have degree at most $D$. A right correction before its scalar denominator has degree at most $2D$ since $Z_*$ has degree $D$ and each chunk start is at most $D-1$. The other right numerators have degree at most $D+1$ before $d$, and $\alpha\kappa$ has degree at most $D+1$. Clearing the common denominator yields total degree at most $3D+4$ for a target expression without guesses, also allowing the formal $r_i$ as additional degree-one coordinates. With guessed variables the single-guess times a source exponent adds at most one, and terms with two guesses add only two to the clearing degree. A single source expression has no greater bound. Use the protected degree bound $d_f=3D+2n+2K_1+6=3D+12$. All these cleared polynomials are within $d_f$, and $d_f/(q-D)\le\varepsilon_f$ by the protected expression for $\varepsilon_f$. The polynomial root bound on a product of finite sets gives that error whenever the polynomial is nonzero. In particular a cleared identity for all valid choices of primitive coins is a formal polynomial identity, since the error bound is strictly below one. This permits evaluation of such an identity at a QAP point despite the exclusion of those points from the actual $\tau$ draw.

### Form of a target identity and the comparison fiber

Define the stack of every formal target expression to be its coefficient matrix for the ordered pairs $L_i,R_j$, prior to making any identity assumption. Consider a guess-free expression, compare its target exponent to $\chi\kappa$ for arbitrary $\chi\in\mathbb F_q$ (in particular $0$ for equality and $1$ for a recorded key hit), and suppose this relation is an identity in the private coins at a fixed $r$. The coefficient of $\alpha$ against nonzero $\kappa$ must vanish. Other terms can be grouped by the powers of $s,\zeta_0,\zeta_1,d,\Omega$; using cleared Laurent monomials is equivalent because the same nonzero denominator multiplies all terms.

There is only one source of degree $s\Omega^2d^{-1}$ with neutral $\zeta$ powers: pairing $M_i$ with $R_j$. If $U$ is the matrix of those coefficients, that monomial has coefficient $-y^\top U(B-y)$. Its part linear in $y$ is $-UB$, so $U B(\tau)=0$ as a polynomial in $\tau$. At the Booleanity points $B(d_i)=e_i$ for all internal indices, including $d_0$. Evaluating there forces $U=0$. Now the monomial $s\Omega d^{-1}$ with neutral $\zeta$ powers occurs exactly in the two pair types $L_i R_j$ and $M_i S_j$ with opposite signs. Its linear coefficient in $y$ is the difference of their coefficient matrices times $B(\tau)$. The same spanning argument forces their coefficient matrices equal. Call the common matrix $W$.

No other $r$ dependence remains in the identity. The only other possibilities would pair $R_j$ with the first generator or with a scaled power or tag polynomial. For such terms the monomial $\Omega d^{-1}$ with $s$-degree zero in each separate $\zeta$ class gives $-\sum_j c_j(\tau)(B_j-y_j)$. Its coefficient at $y_j$ forces the aggregate coefficient polynomial $c_j$ to vanish for that class. Thus all these terms, even if there are internal polynomial relations among the first-group power bases, vanish as sums for every $r$. Terms using a right correction instead of $R_j$ do not depend on $r$. Consequently the full surviving dependence on replacing $r$ by $r'$ is exactly $s\,y^\top W(r'-r)$.

The slice of degree one in $s$ and zero in $\zeta_0,\zeta_1,\Omega,d$ is
\[
 y^\top(W(r+a)-u)+y^\top(W-W^\top)A(\tau)
   +(P_W+Z_*Q+Z_0R)(\tau)=\chi L_\rho(\tau).
\]
Here $a$ is the vector of scalar seed offsets, the pairings $L_i$ with the generator give the arbitrary linear term $-u$, and the scale-matched power/correction pairs give the displayed polynomial terms. Pairing $L_i$ with $S_j$ has degree $d^{-1}$; the extra terms from pairing $M_i$ with the generator have nonzero $d$ or $\Omega$ degree. Pairing the first generator with a right correction carries a nonzero inverse $\zeta$ power, and pairing a left factor with such a correction has degree two in $s$. These cases exhaust the other products. The initial raw remainder polynomial $R$ has no powers divisible by $\nu$ because its factors are precisely the nonmultiple powers with block offsets $j\Delta$ divisible by $\nu$. Divide by $Z_{\mathcal K}$, a monic polynomial in $X^\nu$, and transfer the quotient contribution to $Q$ using $Z_*=Z_0Z_{\mathcal K}$. This keeps the residue exclusion in the canonical remainder of degree below $\nu n_c$. The compatible physical chunk division appears in n1.

The linear coefficient in $y$ at $d_0$, where $A(d_0)=0$, gives $W(r+a)=u$. Subtract it from the coefficient at all other evaluation points. The vectors $A(d_i)$ and $A(\rho)$ span all internal coordinates by D, so $W=W^\top$. Then the constant coefficient is exactly the QAP relation of D, with permitted remainder and key corner $\chi$. It yields symmetry, all Booleanity and exterior tests, and the stated key corner. In particular every such relation at a fixed $r$ lies in the fiber $Wr=u-Wa$. Replacing $r$ by any $r\prime$ in that fiber preserves the identity because its difference is $s y^\top W(r\prime-r)=0$. A formal relation for all $r$ forces $W=0$ by that equation. Conversely if a fixed-$r$ identity has $W=0$, all its $r$ dependence has vanished and it is formal for all $r$. The key-corner condition then forces $\chi=0$. This gives the claimed witness view and both coincidence cases. A formally distinct source expression cannot vanish identically at a fixed $r$: pair it with the other generator, giving a target identity with zero matched matrix, hence a formal equality for every $r$. Nonidentity probability bounds follow from the cleared degrees above.

### Good stacks and recovery data

At the charged cutoff a good stack is a nonzero passing $W$ by the view. The mixed-width Bsearch/msis_bound arguments give rank one for all such stacks, independently of the seed matrix. The full-domain tied classification and the lift below then give usability. A nonzero rank-one symmetric matrix $W$ has the form $a vv^\top$ for $a\ne0$. The Booleanity equations give $v_i^2=v_0v_i$ at each nonhomogeneous coordinate. The generator $v$ must have $v_0\ne0$ or every coordinate would vanish. Normalize by $v_0$. The normalized vector is Boolean and satisfies the exterior constraints by D, so it projects to a witness. Its form is nonzero by the constant form coefficient, and the row space has no form kernel. This establishes the explicit rank-one lift needed for good marks. The classification theorem on the entire tied-stack domain is proved below. The rank and raw-heavy norm predicates in msis_bound cover the stated arbitrary raw stacks separately.

Recovery uses the formal gradient in $r$ of the recognized expression. At a good fixed-$r$ identity, the coefficient comparison proves its surviving derivative is $sW^\top y=sWy$, and the independent $\alpha$ sector has zero derivative. With uniform independent $y$ and nonzero $s$, each recovery gradient is uniform in the row space of $W$. In particular it lies in that row space and fails to enlarge a proper current span with probability at most $1/q$. Three independent private evaluations suffice for the indicated span bound (and rank one here). All recognition and extraction error accounting for the exact first-mark partition is in Targets and E. The kernel case has an empty premise for good stacks, but the raw form, norm and seed law are the actual degree-two coefficient instance just defined.

The running time with the revised exponent lists has the bound
\[
 t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT},\qquad
 C_R=8I+3L+2C_{\rm post}+C_{\rm set}+C_{\rm desc},
\]
with $I$ for computing the initial exponents at one point, $C_{\rm post}$ for processing one tried expression, $C_{\rm set}$ for fixed transcript initialization, and $C_{\rm desc}$ for the description. Here $I,C_{\rm post},C_{\rm set},C_{\rm desc}$ are the costs for the revised exponent lists, and $C_R=O((N_\star+n)D+\mu)$. We give the dependence on the form indices explicitly.

The per-call bound can be checked by the following implementation in the reduction's unit-operation model. Keep per group a table of assigned exponents indexed both by label and by field value, and a label table status for excluded strings. Both allocated and excluded strings are keys of the same label table, so unused-string sampling excludes both. A label record includes its value at the independent test point and a reference to its first expression node, if any. The reference or zero record is kept on repeated assignments. For an unclassified operand in an addition, scalar product or pairing, keep counters of the remaining exponents and unclassified strings in its group. Draw an integer uniformly below the latter count and compare it to the former count to decide membership. If it is a label, sample a uniformly unused exponent. Insert the relevant forward and reverse entries and update the counts. A rejection only writes its status and updates the unclassified-string count. This gives at most eight operations per unclassified operand: one status lookup, one integer sample and comparison, one exponent sample, two insertions and two counter updates. The conditional laws follow from a uniform injection after the already assigned and excluded labels have been fixed. Record-less labels in answered calls use the common zero expression, at most two further record writes per call.

For a result, allow at most 24 main operations. This includes two lookups of operands and up to three arithmetic operations each at the true and private test points. A result-label lookup, a fresh unused string sample when needed, and the two table insertions use at most four more. Updating both counts uses two. Allow six writes for an expression node (operation tag, operand references, scalar operands if needed, and result reference). The remaining four cover the private-value comparison, recording the first differing target pair, advancing the expression-log index, and checking or recording eligibility for name calls. A name call uses the same routine for negation, and then returns the two labels, with at most two label writes. It is rejected if the input's eligibility flag is absent. Repeated name calls return the already assigned opposite exponent label. An insertion at a known exponent leaves the old reverse entry in place and the private comparison uses its stored record.

For the at most six recovery passes, the forward evaluation at each point takes at most three arithmetic operations per logged gate. The private test point above uses the full exponents. At recovery points, the ordinary left values and the right derivative leaves are prepared before the call loop as described above. Only the right operand of a pairing can contribute a derivative in $r$, as every G1 value is independent of $r$. For each of the at most two trial expressions, traverse the resulting straight-line expression log backwards. A sum or scalar multiplication adds the adjoint times the corresponding scalar derivative to the adjoint of each predecessor. A pairing uses the evaluated first operand as its derivative with respect to the second. For a predecessor that is an input leaf, skip it if its derivative is zero in the current sector. Otherwise it is a right coordinate of type $R_j$ with derivative equal to the coordinate vector for its index $j$; directly accumulate the adjoint contribution times this scalar in coordinate $j$ of the gradient. This is at most three field operations for each of two precursors: a product by the gate derivative, an additional product for a leaf, and an accumulation. A non-leaf involves just the first product and accumulation. The references in the stored log give direct accesses to indexed registers, and each field operation computes its result in its destination register. Neither uses a label-table lookup. Initialize all node adjoint registers to zero before each reverse pass, using one field write per node and pass, then set the starting adjoints for the trial. These updates compute the derivatives by the chain rule in reverse order. Each recovery point therefore costs at most $3+2(6+1)=17$ operations per call for both expression trials. Initializing the output vectors and the at most two starting adjoints per trial is fixed postprocessing. Including six passes, the call bound is at most $24+2\cdot 8+2+2+6\cdot17=146\le148$. A fresh key-oracle answer takes one lookup, sample and insertion. A fresh seed-oracle answer replaces its one sample by $d_R$ coordinate samples. This gives $(d_R+5)Q_H$ when each oracle has at most $Q_H$ queries.

The fixed work uses at most eight evaluated points. At each, evaluating all QAP polynomials and preparing their powers and corrections costs $O((N_\star+n)D)$. The scalar factors and the single public seed row are linear in the internal dimension plus the matrix width $\ell+1$, which is below $2D$ on the scored branch. At postprocessing, normalizing a nonzero recovered gradient and checking its Boolean and exterior constraints takes $O(N_\star D)$ by direct evaluation. Generic label records, public parameters and transcript initialization cost $O((N_\star+n)D+\mu)$. Lifting is needed at most once per tried expression. Thus the displayed $C_R$ also holds for these arrays.

For one independent entry its nonzero Frobenius image is a basis. For two independent entries the degree-two Moore determinant $a,b$ is $ab^q-ba^q\ne0$, since its vanishing would put $a/b$ in $\mathbb F_q$. Frobenius preserves nonvanishing, so the same test applies to the shifted pair of powers.

### Classification on the complete tied-stack domain

The auxiliary forms and ties used in the classification theorem are retained as algebraic data, with the actual degree-two form $z=e_0+Ta$ and involution $\sigma(T)=-T$. A tied triple has scalar symmetric matrices $U_0,U_1,V_0$, with representatives $U=U_0+TU_1$ and $V=V_0$. The three protected relations in this degree reduce to $U\sigma(z)=Vz$, the identity $Uz=Uz$, and the first relation in reverse order. The honest tied triple of a normalized Boolean vector $w$ has representatives
\[
 U=z(w)^2ww^\top,\qquad V=z(w)\sigma(z(w))ww^\top .
\]
These are the original degree-two copies and ties as mathematical objects. The physical ciphertext only uses one coefficient matrix. For that matrix the tied projection means $W=(U_0+V_0)/2$ from a tied triple with the same row space. A Booleanity-passing physical tied certificate requires each of the three lift matrices to pass Booleanity. A full passing tied certificate additionally requires each lift matrix to pass the exterior constraint tests. These are the entrywise test conditions in the classification statement below. The certificate contains no extra transmitted arrays. All original tied triples are covered by the following result, including those that never arise in the generic execution.

Let a tied triple pass Booleanity and have row space $\mathcal V$ of dimension at most three with no form-kernel vector. Then the triple is a linear combination of honest tied triples of Boolean vectors in $\mathcal V$ with homogeneous entry one. If its matrices also pass the exterior tests, every such representation has nonzero coefficients only on witnesses. Consequently the same statement for the projected matrix follows, with ordinary honest matrix $ww^\top$. Here no rank-one premise is part of the theorem.

To prove it, the zero triple has the empty expansion. Otherwise let $A$ be a matrix with a basis of $\mathcal V$ as columns, with row vectors $b_i^\top$. Injectivity of $z$ on $\mathcal V$ forces $d=\dim\mathcal V\le2$. If every vector in this space has homogeneous coordinate zero, its form image lies in the one-dimensional space $T\mathbb F_q$. Then $d=1$ and any nonzero constituent matrix is a scalar multiple of $ww^\top$ with $w_0=0$. Its diagonal Booleanity tests give $w_i^2=0$ at every nonhomogeneous coordinate, contradicting nonzero $w$. Thus $b_0\ne0$.

For $Z=U,V$, write $Z=A X_Z A^\top$ with a unique symmetric $d$-by-$d$ matrix $X_Z$ over the extension. Such a representation follows from the row and column spaces by using a left inverse of $A$ on both sides, and uniqueness follows by applying that left inverse. Put $h_0=A^\top z$, $h_1=A^\top\sigma(z)$. The entries of $h_0$ are independent over $\mathbb F_q$ by injectivity. If $d=2$ then $h_0,h_1$ are independent over the extension: a vanishing determinant would imply a ratio of their two nonzero degree-two entries is fixed by $\sigma$, contrary to independence. If $d=1$ both are nonzero and span. The ties give $X_Uh_1=X_Vh_0$. Thus the map on the spanning family $X(h_0)=X_U$, $X(h_1)=X_V$ is well-defined and linear. For $d=1$, the tie guarantees consistency of the single possible linear dependence. The trilinear form $C(h,b,c)=b^\top X(h)c$ is symmetric in the last two arguments, and the tie makes it symmetric in the first and last on the spanning $h_0,h_1$, then on all arguments by linearity. It is fully symmetric. The Booleanity tests give $C(h,b_i,b_i-b_0)=0$ for every $h$, since they first give it on $h_0,h_1$.

If $d=1$, let $p$ satisfy $b_0^\top p=1$. The symmetric form $C$ is a multiple of the cube of the corresponding linear functional. If $d=2$, take the coordinate-row basis $b_0,b_j$ with $b_j$ independent of $b_0$. For $\delta=0,1$ choose $p_\delta$ by $b_0^\top p_\delta=1$, $b_j^\top p_\delta=\delta$. Their cubes span the allowed forms: the Booleanity equation for $j$ gives
\[
 C(b_0,b_j,b_j)=C(b_0,b_0,b_j),\qquad
 C(b_j,b_j,b_j)=C(b_0,b_j,b_j),
\]
so only the all-$b_0$ value and the common value containing $b_j$ are free. The two cubes have respective value pairs $(1,0)$ and $(1,1)$ on those entries. In both dimensions, using the one or two corresponding $p_\delta$, there are coefficients $c_\delta$ over the extension with
\[
 X(h)=\sum_\delta c_\delta(h^\top p_\delta)p_\delta p_\delta^\top .
\]
The square matrices $p_\delta p_\delta^\top$ are linearly independent, by testing on $b_0,b_j$ for two of them, or on $b_0$ for one. Set $w_\delta=A p_\delta$, $z_\delta=z(w_\delta)\ne0$. Since $X_V$ is fixed by $\sigma$, compare each square's coefficient in $X(h_1)$ and its conjugate to obtain
$c_\delta\sigma(z_\delta)=\sigma(c_\delta)z_\delta$. Therefore $\chi_\delta=c_\delta/z_\delta$ belongs to $\mathbb F_q$. Substituting $h_0,h_1$ gives precisely the stated honest tied representatives with scalar coefficients $\chi_\delta$.

For each Booleanity test $f$ and, when applicable, each exterior constraint test $f$, evaluate the linear functional $f$ on both representatives. Because $h_0,h_1$ span, vanishing says $\sum_\delta c_\delta f(w_\delta w_\delta^\top)p_\delta=0$. The chosen vectors $p_\delta$ are independent. Hence every nonzero coefficient corresponds to a vector for which all those tests vanish. Its homogeneous entry is one by construction. Every possible normalized Boolean vector in $\mathcal V$ is already among the one or two pivot assignments enumerated here. In dimension one there is no nonzero vector with zero homogeneous entry. In dimension two a nonzero Boolean vector with zero homogeneous entry could have only pivot values $(0,1)$, since $(0,0)$ would give the zero vector. Its square matrix is independent of the two square matrices from $(1,0)$ and $(1,1)$: the off-diagonal entry isolates $(1,1)$, then the two diagonal entries isolate the others. Its nonzero form value by injectivity means the coefficient of its square in the $U$ representative forces its scalar coefficient to be zero, even in a representation that initially includes that candidate. A zero vector contributes the zero honest stack and is deleted from an indexing set of assignments. Thus all coefficients on actual nonzero Boolean assignments are uniquely determined and each nonzero one is a witness whenever the triple passes the exterior tests. Finally the constant coefficients of $z(w)^2$ and $z(w)\sigma(z(w))$ sum to two when $w_0=1$. Projecting the triple consequently replaces each honest tied triple by $ww^\top$. This proves classification on the full tied-triple and tied-projection domains.

The amended view statement for each fixed-search identity is the conjunction of the full raw passing, fiber and corner properties above and this alternative: either the raw matrix admits a tied lift on its row space, or its maximal fiber probability is at most the charged cutoff. Clauses on the locus, absence of a formal key scalar, target coincidence, and source coincidence are on their complete original domains as already proved. The zero raw matrix has the zero tied lift. For the use of ties there, every good raw stack is passing, nonzero and has rank one by msis_bound. Direct rank-one Booleanity gives $W=a ww^\top$ with $w_0=1$ and exterior witness projection. Multiplying the honest tied triple displayed above by $a$ is an actual tied lift on the identical row space and projects back to $W$. This proves applicability of the full classification theorem on every good mark. The charged and comparison laws apply to every raw matrix, including matrices without a tied lift, and do not invoke classification on them. Neither the auxiliary field ties nor the stated classification domain are inferred by assuming all passing matrices have rank one. This is also the full classification used by the C6 form field, Amendment n form layout, and Amendment ell coefficient placement.

## Amendment P1

Require $\Delta\le D$, $J=\lceil(D-1)/\Delta\rceil+\lceil\nu n_{\mathsf c}/\Delta\rceil$, $J'=1$, $\nu\mid\Delta$, and $n\le D$. These are $J_Q$ quotient chunks of length $\Delta$ spanning $[0,D-1)$, and $J_R$ remainder chunks spanning $[0,\nu n_{\mathsf c})$. The quotient right multiplier has degree $D$; the remainder right multiplier has degree $D-\nu n_{\mathsf c}$. A complete allowed interval therefore produces terms of degrees at most $2D-2$ and $D-1$, respectively, when truncated at the supported coefficient lengths. The formal comparison permits every padded position. The ceiling definition gives $(J_Q-1)\Delta<D-1$. This bound on the integer highest quotient shift is at most $D-2$, so its right source polynomial part has degree at most $2D-2$. Likewise the highest remainder shift satisfies $(J_R-1)\Delta<\nu n_{\mathsf c}$, so its right source polynomial part has degree below $D$. The bounds in C7 apply before imposing any honest coefficient restrictions. All shifts are multiples of $\nu$.

## Amendment n1

For $L=N+10247$ internal coordinates including zero, put $S_0=\lceil(D-1)/\nu\rceil$ and take the count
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

Let $w$ be the completed ordinary vector, with the homogeneous coordinate one and all three tags presently outside $w$. Write $v_0=(w,0,0,t)$ and $v=(w,b_1,b_2,t)$. Let $d_1',d_2',d_3'$ be the tag points and $L_1,L_2,L_3$ their Lagrange polynomials. The tag polynomials have $A_i=B_i=L_i+c_*L_\rho$ for $i=1,2$ and $A_3=B_3=L_3$, where $2c_*^2=1$ in D. Over all ordinary indices $0\le j\le N+10243$, including each completion coordinate, put $S_j^{\rm ord}=A_j^{\rm ord}+B_j^{\rm ord}$ and
\[
 U=(X-d_1')(X-d_2')(X-\rho),\qquad
 G_j=\frac{S_j^{\rm ord}+\mathbf1_{j=0}(L_1+L_2+c_*L_\rho)}{U},
 \qquad
 G_w=\sum_{j=0}^{N+10243}w_jG_j .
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
Indeed $F/Z_*$ has this simple pole expansion and multiplication by $X^M-1$ gives the geometric sums because $p^M=1$. Public point coefficients may be stored with multiplier $1/(pZ_*'(p))$, so sums over selected completed Boolean bits are additions. For each polynomial use one length-$M$ transform for the ordinary numerator and one on each of the two cosets in the shifted order-$2M$ subgroup. The shifted subgroup is disjoint from all QAP points. The input scaling costs at most $4M$ for both polynomials. For the primary common direction $G_w$ on the first shifted coset, evaluate the sum of the ordinary numerators with its fixed factor $Z_*/((X^M-1)U)$ and add $(L_1+L_2+c_*L_\rho)/U$. A length-$M$ unnormalized inverse and its fixed point and coefficient factors need at most $T(M)+2M$ products, where $T(B)=B\log_2(B)/2-(B-1)$ counts nonunit radix-two twiddles. Multiplying $G_w$ by each of the two fixed quadratics $UA_i/Z_*$ uses four products per two consecutive coefficients by interpolation at $0,1,-1$ and the leading term. Over the two quadratics this costs at most $4(D-3)+2$. The resulting direction budget is $65,800,267$ products, computed as the unpadded $65,759,295$ plus $4\cdot10243$. These operations include the completion terms through the initial selected input coefficients.

For $t=1$, add the precomputed third-tag numerator entries to the two arrays. The products of the two numerators times the fixed factors, followed by the unnormalized inverse of length $2M$ and undoing its coefficient shift, recover $G_{\rm base}=P_{v_0}/Z_0$. The combined baseline count is $6T(M)+4M+4M+T(2M)+U_*=380,625,435$, where $U_*=(D-1)+\nu n_c$ is the needed coefficient length. This is the original unpadded count $380,615,192$ plus 10243. Both transform lengths suffice on the padded degree. Dividing $G_{\rm base}$ by $Z_{\mathcal K}$ with polynomial variable $Y=X^\nu$ gives $Q_{v_0},R_{v_0}$ in each residue. The reversed quotient is a low product with the fixed reciprocal of the reversed divisor, truncated at $S_0=1889$ coefficients; the remainder is a low product with the fixed divisor truncated at $1692$ coefficients.

For either truncation, split the varying and fixed factors at $Y^{1024}$. The required terms are $A_0H_0+Y^{1024}(A_0H_1+A_1H_0)$, with block degrees at most 1023. Two forward transforms of length 2048, three pointwise products with fixed spectra including normalizations, and the two needed inverse prefixes compute them without wrap. The degree bound is 2046. The nonunit twiddle count $R(B,i,o)$ for input prefix $i$, output prefix $o$ is zero when either length is zero or $B\le2$. Otherwise, split even/odd, take both subtransforms through the prefix $\min(o,B/2)$, and charge that prefix minus one nonunit products when the odd part is nonempty. Its exact values at the low product lengths are $(9217,9058,9217,9058)$ for truncation 1889 and $(9217,8861,9217,8861)$ for 1692, in forward-forward-inverse-inverse order. They give respectively $42694$ and $42300$ products including pointwise work, and $2048(42694+42300)=174067712$ products in total. These are the same independently certified radix-two counts as in the source.

Adding gives the complete QAP scalar subtotal
\[
 380625435+65800267+174067712=620493414 .
\]
The one seed coefficient and all witness form sums use only additions. Additional scalar setup for the decoder uses at most $10000$ products, even allowing the previously counted generic two inverse costs of at most 508 products each and binary exponentiation for the public center arithmetic. Integer index checks and sampling use no field multiplications. Thus the scalar decoder workload outside group and search is at most $620503414$, which is below the checked ledger constant $620998364+33n^2+81936K_2+5k$ in I3. The guarded budget is $632000000+m$. No mask polynomial transforms or field product ledgers are required for the one-cell operation; the retained I3 budget safely bounds this exact smaller implementation.

### Actual tag choice and recovery

Use third-tag value $t=0$ for the first trial and $t=1$ only if the first trial fails. For that value set $c=(w,0,0,t)$, $a=(w,1,0,t)$ and $b=(w,0,1,t)$. Before computing the long scalar quotient, check their three $[L(\cdot)]_1$ values. Use that triple if all three are nonzero. If not, try the same triple for the other $t$; use the evaluation-point fallback below if both fail. Only one triple and its target $v=(w,1,1,t)$ need full cell values. The selector depends on the independent $y$, while the sampled search residues are independent of the selection.

For each of the three corners the cell has exponent $P_x(r(x)+z'(x))$ in additive exponent notation, with nonzero base exponent $P_x=s y(x)$. The center for the anchor $c$ is $c_c$ from Bsearch; start its centered search by subtracting the multiple with scalar $c_c+z'(c)$ from its target group value. After recovering $r(c)$, the first and second increments are found at their respective bases by subtracting the multiples with scalars $r(c)+z'(a)+\lfloor(G+3)/2\rfloor$ and $r(c)+z'(b)+\lfloor(G+3)/2\rfloor$. The resulting centered logs are the honest ones from Bsearch, since the uniform shifts vanish on completed witnesses. The known seed offsets are combined with the corresponding scalar before exponentiation, and do not add a group multiplication. Reconstruct $r(v)=r(a)+r(b)-r(c)$ using the shared-completion corner identity. From the full target cell subtract $[s y(v)]_T$ multiplied by the single scalar $r(v)+z'(v)$. The result is exactly $[sL_\rho(\tau)]_T=[\kappa]_T$, even if the final base happens to be zero. Query its random-oracle key and recover the message. This proves finite correctness on the ordinary success branch, with the exact integer searches bounded and charged in Bsearch and search_spread. The two triples' combined selection failure is bounded in Targets. The evaluation-point path below covers every failed pair of triples.

### Exact evaluation-point fallback

If both triples have a zero first-source search base, use the following mode of the same search. The non-sparse list contains $P_1=[\zeta_1\tau]_1$ and $P_2=[\zeta_1\tau^2]_1$ because $\nu=2048$ and $\Delta\ge\nu$. Check whether $P_1$ is zero. When it is, $\tau=0$ since $\zeta_1\ne0$. In that case use $E_*=[sZ_*(\tau)]_T$ obtained by pairing the sparse entry $[\zeta_0]_1$ with its published matching right correction. Return the integer $j=0$ and use the target $K=E_*/((-\rho)Z(\rho))$. Its denominator is nonzero since $\tau=0$ is outside the QAP points on this branch.

When $P_1\ne0$, pair $P_1,P_2$ with the existing unshifted non-sparse quotient right correction $[s Z_*(\tau)/\zeta_1]_2$. These pairings give $E_0=[sZ_*(\tau)\tau]_T\ne0$ and $E_1=[sZ_*(\tau)\tau^2]_T$. The group has prime order $q$, so $jE_0=E_1$ has a unique solution $j$ in $[0,q-1]$, the representative of $\tau$. At stage $h$ set $w=2^h$, tabulate $iE_0$ for $0\le i<w$, and test $E_1-k wE_0$ for $0\le k<w$. Verify index $kw+i<q$. The first stage with $w^2>j$ suffices. Use one generator inverse across stages and at most $h$ doublings to prepare each inverse stride. The traversal counts at most $4w$ target operations per stage and fewer than $16\sqrt{j+1}$ over all stages. After this mode returns $j$, compute
\[
 K=\frac{E_0}{j(j-\rho)Z(\rho)} .
\]
Here division of a target-group element by a scalar means multiplication by its field inverse. This denominator is nonzero. In both modes $K=[sL_\rho(\tau)]_T=[\kappa]_T$ because $Z_*=(X-\rho)Z$. Query the key oracle at $K$ and recover the message. These operations use the actual existing transmitted entries, including at any prescribed admissible placement. There are at most two pairings on this path and no source MSMs. The ordinary mode returns the three centered logarithms $T=(t_0,t_1,t_2,0)$, while the evaluation-point mode returns $T=(0,0,0,j)$. The single signed result is the largest-magnitude component, with a fixed tie convention. The bounded witness logs retain their integer range $B_{\rm search}$. The separate fourth coordinate has the exact index range $[0,q-1]$. The search ledger covers both modes.

## Amendment n2

Two right factor arrays of length $L=N+10247$ and $J+1$ right correction entries are transmitted. If the count is odd include one generator as padding. This gives $n_2=\lceil(2L+J+1)/2\rceil$, with $2n_2$ actual slots.

## Amendment dec_sum_g1

The protected tariff scores a witness with $\lfloor N/2\rfloor$ exterior one bits. Other valid witnesses use the same sum and correctness argument. Each of the two left arrays uses at most $(N+1)/2+10243$ additions for the completed ordinary witness and at most 24 further additions across the trials and corner variants for their three tags. Each direction can be added to at most two quotient variants, for at most $4J_Q$ additions in those lists. The sparse combinations, the target base sum, and the remaining adjustments of n1 fit in 64 additions. This gives $2((N+1)/2+10267)+64+4J_Q$.

## Amendment dec_sum_g2

The protected tariff scores a witness with $\lfloor N/2\rfloor$ exterior one bits. Other valid witnesses use the same sum and correctness argument. Each of the two right arrays uses at most $(N+1)/2+10243$ additions for the completed ordinary witness and at most 12 more for the four full variants' three tags. This gives $2((N+1)/2+10255)$.

## Amendment dec_msm_g1

The baseline uses at most $D-1$ quotient points and $(\nu-1)n_c$ remainder points. Each direction adds at most $D-1$ quotient points, including its sparse terms. The resulting bound is $3(D-1)+(\nu-1)n_c$.

## Amendment dec_msm_g2

The fixed right corrections are paired directly, and Boolean coordinate sums are counted separately. There is no right-group MSM.

## Amendment dec_pairings

Each of the four selected corners needs a search base paired with the right generator. The other potential triple is checked directly for zero in the first group before computing pairings. Each full corner uses two factor pairings and $J+1$ correction pairings. The two modes are mutually exclusive. The fallback performs at most two pairings without an ordinary full value, so a common bound is $4+4(J+3)\le2404$.

## Amendment search_spread

Put $N_o=N+10243$ in this section. Write $u$ for the integer sampler vector of Bsearch before reduction into the field. Its logs agree with those of the emitted vector on the completed witness and all its tags.

### Guessing probability for the centered sampler

This gives the amended stack and cutoff definitions and the corresponding Lemma 4.5. On internal coordinates let $W$ be the vertical concatenation of any finite family of matrices. Its rank $d$ is the dimension of its row space, and $\operatorname{gp}(W)=\max_y\Pr[Wr=y]$ for the emitted shifted sampler. Passing means that each matrix is symmetric and passes the Booleanity and constraint tests in D; usable for the one-cell branch means passing with a tied lift as defined and proved in C7; the lower-cutoff argument guarantees such a lift for every good raw stack.

Use the original raw threshold and a separate comparison cutoff. A raw stack is heavy when $\operatorname{gp}(W)>\theta=1/(2g)$ and light for this definition otherwise. This definition applies to every raw stack, including matrices that fail Booleanity or another passing test. Below we establish Lemma B.8 universally on exactly this heavy domain using the actual costed Euclidean instance. For the generic monitor and P5, a separate designation of a low-fiber expression means $\operatorname{gp}(W)\le\theta_c$, where $\theta_c$ is the new comparison parameter appearing in $E$. A good first mark requires the actual formal identity, usability derived in C7, and $\operatorname{gp}(W)>\theta_c$. In particular good first marks are allowed in the entire interval $(\theta_c,\theta]$. Their extraction proof is given explicitly in Targets. The named heavy assertion uses the higher raw threshold throughout.

The arbitrary-stack pivot bound and its homogeneous improvement are proved in Bsearch for these widths. The raw and usable cases are proved in msis_bound. In the formulas below $G$ is the width of the tag draws, with the separate completion width $G_{\rm pad}=\kappa_p g$, and $G_\diamond$ is the diamond width. The honest logs use the mixed-width integer sampler before the field shift, which cancels on the completed witness.

Put $\sigma_0=g\sqrt{N/48}$ for the exterior-only reference and
$\sigma_F=g\sqrt{(N+\frac{384921127563}{1000000})/48}$ for the primary upper deviation. Let $C_A=8373/5000$. Here $\kappa$ and $\kappa_\diamond$ are fixed as in Bsearch. For the primary unrounded variance, the coefficient of $g^2/48$ is bounded by $N+A\kappa_p^2+2\kappa^2+4\kappa_\diamond^2=N+\frac{384921127563}{1000000}$.

The amended spread is
\[
 \max\left\{\sqrt{(\sigma_F+3/2)^2+g^2/2^{236}},
 \sqrt{(\sigma_F+3/2)^2+G^2+g^2/2^{236}+135},
 \left[\frac{20}{37}\left(\frac{10001}{10000}
    (C_A\sqrt{\sigma_F}+(8/3)\sqrt{G/2})+\mathrm{840518}\right)\right]^2 \right\}.
\]
For ordinary search its record consists of the anchor and the two centered tag increments (with a zero fourth entry). The selector tries third tag zero first and depends only on the independent first-group linear bases. It does not use sampled search coordinates. On the primary branch the anchor has second moment at most $(\sigma_F+3/2)^2$ by Bsearch. The sum of the two squared increments is at most $G^2$ since each has magnitude at most $(G+1)/2$. In the secondary ordinary case add $4G^2/48$ to the unrounded upper variance of the anchor to account for tag three. For the fixed admitted shape, the resulting anchor second moment plus $G^2$ is below $25000g^2$. Indeed the exact unrounded variance coefficient uses $(N+A\kappa_p^2+6\kappa^2+4\kappa_\diamond^2)/48<10840$, and the rounding terms and the two increment bound close below $25000g^2$ by $g\ge2^{64}$. Its rare contribution is therefore below $3\cdot25000g^2/q<g^2/2^{236}$ by $q>2^{253}$ and $3\cdot25000<2^{17}$. The target's own centered log has the same primary bound without the increment contribution, and the same secondary bound. The rare evaluation-point mode has probability at most $9/q^2$ by Targets and returns a fourth entry below $q$. Its contribution to the second moment of the actual signed search result is less than $9<135$. It does not change the independent witness-sampler target-log bound. These estimates prove the first two terms of the displayed spread for the actual returned signed integer and the target log.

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
At the boundary the two agree. Before it the derivative is $r_s(1+r_s)u$ and after it is one. For $1\le r_s\le61/50$, $f$ is increasing, at most 3-Lipschitz, and $f(u)\le2+u$. Thus the conditional expected count is at most $bf(|x|/b^2)+10$. For the widths below, $2\le b\le B$ and $b<2^{80}$, from $b^2<190g$ and $g<2^{150}$. Each full list computation has at most $b+1$ babies and $B/b+3$ giants since the latter centers are in $[-B-b,B+b]$ with spacing $2b$. Each traversal has fewer than $16B$ candidate entries. Switching all three traversals to the actual 256-bit shift changes their total expectation by at most $3\cdot16B\,2^{81}/2^{256}<1$ over the triple, using $B<2^{169}$. This comparison can be made one search at a time with its own ideal shift, since the first returned value is exact under every shift, so the targets for the next searches are the same.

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
 M=N+A\kappa_p^2+2\kappa^2+4\kappa_\diamond^2,\qquad
 \sigma^2=\operatorname{Var}(S+T)=\frac{g^2M-(N+A+6)}{48},\qquad
 b_0=\frac{\operatorname{Var}(S)}{\sigma^2}>\frac{N-1}{M}>\frac25 .
\]
Both strict bounds follow from $g^2>N+A+6$ and the exact fixed-shape comparison. With $v_i$ the variances of the independent normalized summands of $T/\sigma$,
\[
 \sum_i v_i^2<
 \frac{A\kappa_p^4+2\kappa^4+16\kappa_\diamond^4}{(M-1)^2}
 =\mathrm{\frac{1644660961656579899}{67014216655909390035441}}<\frac1{20000}.
\]
Indeed the pad and tag variances before normalization are $(\kappa_p^2g^2-1)/48$ and $(\kappa^2g^2-1)/48$, respectively, and the diamond variance is $(\kappa_\diamond^2g^2-1)/12$. The denominator bound follows from $g^2>N+A+6$. These comparisons use the displayed rational widths and $A=\mathrm{10243}$.

Write $\phi_S,\phi_T$ for the characteristic functions of $S/\sigma$ and $T/\sigma$. The normalized Fourier integral for $\phi_S-e^{-b_0t^2/2}$ is bounded by $1/150000$ using the exterior comparison above, after rescaling the integral by $\sqrt{b_0}\le1$. Multiplication by $\phi_T$ cannot increase its absolute integrand. For each summand of $T/\sigma$, the centered uniform law is symmetric and its fourth moment is at most $3v_i^2$, because its squared maximum absolute value is at most three times its variance. Its characteristic function and its Gaussian factor both lie in $[1-v_i t^2/2,1-v_i t^2/2+v_i^2t^4/8]$ for all real $t$ by the cosine and exponential Taylor inequalities. Telescoping these factors, whose moduli are at most one, gives
\[
 |\phi_T(t)-e^{-(1-b_0)t^2/2}|\le \frac{t^4}{8}\sum_i v_i^2.
\]
Multiplying by the preceding Gaussian factor $e^{-b_0t^2/2}$ gives a normalized Fourier integral error at most
\[
 \frac{2}{\pi}\frac{\sum_i v_i^2}{8}
       \int_0^\infty t^2 e^{-t^2/5}\,dt
 <\frac5{12\cdot20000}.
\]
The Gaussian integral is $\sqrt\pi/[4(1/5)^{3/2}]<5$, by squaring and using $\pi<16/5$ from the explicit Machin bound below. Hence the sum of these two integral bounds is less than $1/24000$. The identity for $(|x|-v)_+$ gives an expectation error at most $1/24000$ for every $v\ge0$ between $Y=(S+T)/\sigma$ and a standard normal.

Set $A_*=r_s=61/50$, $a=\sqrt{A_*\sigma_F}$ and $b=\lceil a\rceil$. The rounded anchor is $X=S+T+E$ with $|E|\le3/2$. Monotonicity allows $a^2$ in place of $b^2$ in $f$; the change of the outside factor costs less than four, as $f(u)\le2+u$ and $\mathbb E|X|\le\sigma_F+3/2$. The rounding correction after the factor $a$ is less than one by the $3$-Lipschitz bound and $3(3/2)/a<1$. Adding the fixed ten gives allowance sixteen. Because $\sigma\le\sigma_F$, the remaining cost at $X=S+T$ is bounded by using $f(|Y|/A_*)$. The function $f(u)-f(0)$ is the integral of $(u-v)_+$ against the finite signed measure of derivative increments. Its total variation is $1+2r_s$ since the slope rises to $1+r_s$ and then jumps down to one. Thus the normalized comparison adds at most $(1+2r_s)/(24000A_*)$ to the normal expectation.

At $R=A_*/r_s=1$, write $F(R)=\Pr(|G|\le R)$ and $\varphi$ for the normal density. Integration of the quadratic and linear pieces with $\mathbb E[G^2\mathbf1_{|G|\le R}]=F(R)-2R\varphi(R)$ and $\mathbb E[|G|\mathbf1_{|G|>R}]=2\varphi(R)$, from integration by parts, gives
\[
 \mathbb E f(|G|/A_*)=1+\frac{50}{61}F(R)-\frac{11}{61}\varphi(R).
\]
Use $398941/10^6<\varphi(0)<398943/10^6$ from the bounds on $\pi$ by squaring. The upper bound $\pi<314160/100000$ follows by Machin's identity with the positive ninth-power partial sum for $\arctan(1/5)$ and the cubic lower sum for $\arctan(1/239)$. Since $R^2/2<1$, alternating series give the finite rational checks
\[
 \frac{2\cdot398943}{10^6}\sum_{j=0}^{10}\frac{(-1)^j R^{2j+1}}{2^j j!(2j+1)}
   <\frac{682691}{10^6},\qquad
 \frac{398941}{10^6}\sum_{j=0}^{9}\frac{(-1)^j (R^2/2)^j}{j!}
   >\frac{241969}{10^6}.
\]
At $R=1$, the two unscaled sums are $3083926372267513/3604299271372800$ and $112690097/185794560$. The denominators are common multiples of the term denominators. For the first these signed numerator terms in increasing $j$ are
3604299271372800, -600716545228800, 90107481784320, -10727081164800, 1042910668800, -85329054720, 6016792320, -372468096, 20540520, -1021020, 46189. For the second they are 185794560, -92897280, 23224320, -3870720, 483840, -48384, 4032, -288, 18, -1. Summing and subtracting the scaled fractions gives
\[
 \frac{682691}{10^6}-\frac{7194800226500107829}{10538886758400000000}
 =\frac{2913478746571}{10538886758400000000}>0,\qquad
 \frac{44956699987277}{185794560000000}-\frac{241969}{10^6}
 =\frac{176098637}{185794560000000}>0.
\]
The first bounds $F(R)$ above and the second bounds $\varphi(R)$ below. With $\sqrt{A_*}<1104537/10^6$, the resulting expected coefficient of $\sqrt{\sigma_F}$ is at most
\[
 \frac{1104537}{10^6}
 \left(1+\frac{50}{61}\frac{682691}{10^6}
 -\frac{11}{61}\frac{241969}{10^6}+\frac{1+2r_s}{24000A_*}\right)
 =\frac{102147645454967}{61000000000000}
 <\frac{8373}{5000}.
\]
Thus the anchor expected count is at most $C_A\sqrt{\sigma_F}+16$ under the ideal shift.

### The increments and rare paths

For each primary increment take $r_s=1$, $a=\sqrt{G/2}$ and $b=\lceil a\rceil$. The same $f$ then satisfies $f(u)\le1+u^2$ everywhere, using $1+u\le1+u^2$ for $u\ge1$. The centered and rounded increment $X$ has second moment at most $G^2/12+1/4$ because its mean before rounding is zero and the shift is at most $1/2$. Hence
\[
 b\,\mathbb E f(|X|/b^2)
 \le b+\frac{G^2/12+1/4}{b^3}
 \le (4/3)\sqrt{G/2}+2
\]
by $a\le b\le a+1$. The ideal additive allowance for each increment is at most 12 including the conditional ten. All prepared widths satisfy $b^2<190g$ since $(\sqrt{183g}+1)^2<190g$ and $\sigma_F/g<150$, $A_*=61/50$ and $g\ge2^{55}$.

The secondary branch uses the same three traversals with a combined bound of $48B$ entries, so contributes less than one entry in expectation by $B<2^{169}$, $q>2^{253}$ and probability at most $3/q$. Counting the two increment allowances, the anchor allowance, the shift comparison and this rare contribution, the total expected primary candidates are at most $C_A\sqrt{\sigma_F}+(8/3)\sqrt{G/2}+42$. An early return by the primary or independent adaptive traversal only reduces those counts. The established reserve below dominates the additive 42 with the retained allowance 4353.

**Proposition 5.7(d).** The independent adaptive traversal below gives $O(\sqrt{\|T\|_\infty}+1)$ pointwise work for the actual log record. Its expected cost is included along with the concurrent projected streams. This gives $O(\sqrt g N_o^{1/4})$ expected group work. Prepare widths, shifts and fixed strides from the known bases before entering [full-search]. In the evaluation-point mode the prescription in n1 has at most $16\sqrt{j+1}$ group operations and a worst-case cost below $16\sqrt q+600$ target operations including final normalization. Its pointwise guarantee is the same since $j=\|T\|_\infty$ in that mode.

### Six-product candidate streams

In multiplicative notation let a stream consist of $X_j=X_0Z^j$ for a fixed stride $Z\ne1$. Form $C(T)=\prod_{r=0}^{11}(T-Z^{p^r})$, with $p$ the BN254 base prime. Its coefficients are in $\mathbb F_p$. Inversion permutes the roots because $p^6\equiv-1\bmod q$, so $C$ is reciprocal with leading and constant coefficients one. Both $Z$ and $Z^{-1}$ satisfy $C$, so the traces $X_j+X_j^{-1}$ satisfy its recurrence. In the fixed native power basis below, project a trace with coordinates $t_i$ to $\sum_{i=0}^{11}t_i a^i$ for private uniform 192-bit $a$. The scalar recurrence is
\[
 s_{j+12}=-s_j-c_6s_{j+6}-\sum_{i=1}^5c_i(s_{j+i}+s_{j+12-i}).
\]
It uses exactly six products per step. Retain each stream's twelve terms while other streams advance. In additive notation the strides are $P,-2bP,2bP$ for the shifted concurrent traversals. All stride coefficients are nonzero modulo $q$ from the bounded widths and $P\ne0$.

Retain all indices in each scalar bucket. For each baby–giant projected match test both bounded answers $c\pm i$ by actual exponentiation. Equal traces are equivalent to equality up to inversion because each group element and its inverse are the roots of the quadratic with that trace and constant one. A false collision cannot change the returned answer, and there is at most one true compared baby index per giant because $0\le i\le b<q/2$. Stop on the first verified match. Interleave the adaptive traversal between individual comparison attempts.

The generic-group experiment uses the same schedule with exact inversion-class names and generic scalar-multiplication checks. The ciphertext retains its original 104-bit seed and 104-bit masked message, 13 bytes each, and its native target slot of 384 bytes. Independently of this ciphertext, at the start of decryption draw a uniform private 192-bit integer $a$ for the projection, by reading 192 independent bits. This does not change the transcript of the generic encryption and extraction games. It adds no ciphertext data or field multiplication and each proposed match is still verified exactly, so the returned integer and failure behavior are independent of this decoder randomness.

Fix the ciphertext coins, witness, shift draws and search draws and list the uninterrupted comparisons for each of at most sixteen traversal choices with branch tests removed. In the increment comparisons the verified anchor is the true log. The compared trace vectors are fixed under this conditioning. For unequal trace vectors their projected difference is a nonzero polynomial in $a$ of degree at most eleven, with at most eleven roots among the $2^{192}$ distinct field values. A schedule uses $b+1$ babies and at most $B/b+3$ giants from the spacing and width of the retained shifted grid. Thus $(b+1)(B/b+3)\le16B$, using $2\le b\le B$ and $B\ge4$. Count each baby--giant pair once. Early termination only discards comparisons and a false collision cannot affect the next primary candidate. The expected number of false comparisons is below $16\cdot16B\cdot11/2^{192}<1/4$ since $B=B_{\rm search}<2^{169}$ by I4. The bit draws give distinct elements because $2^{192}<p$. These bounds give the integer uniqueness range also used by exact verification.

### Adaptive pointwise traversal

At adaptive stage $j$ set $w=2^j$, tabulate $iP$ for $0\le i<w$ using full twelve-coordinate keys, and double $P$ in two runs of $j$ steps to form $wP,w^2P$. Cache the inverse of $P$ once by the $p^6$ Frobenius map (144 base products) and double it $j$ times for $-wP$. Test $2w+1$ residuals starting at $xP+w^2P$ with stride $-wP$. A baby $i$ at giant $j'$ gives $x=j'w+i-w^2$, covering $[-w^2,w^2+w-1]$. Accept only in $[-B,B]$, uniquely since $2B+1<q$. Each stage costs $O(w)$ at constant table access, and the widths sum to less than twice the last, giving $O(\sqrt{|x|}+1)$ operations.

Execute one bounded adaptive group update or table action initially and per million primary units, stopping at the first valid return. A primary candidate or verified comparison attempt is one unit with bounded cost. Adaptive work of $T$ operations therefore needs at most $10^6(T+1)$ such units. All ordinary traversals retain $O(\sqrt{|t_i|}+1)$ pointwise work. The three public translations, three shifts and all fixed strides are precomputed before [full-search]. Each of the two in-line subtractions of $t_0\Psi$ uses at most $2\lceil\log_2(|t_0|+1)\rceil$ products and a Frobenius inverse, within $O(\sqrt{|t_0|}+1)$. Thus the ordinary line costs $O(\sqrt{\max_i|t_i|}+1)$, including bounded largest-component selection and key recombination. The expected additional verified comparison units are charged below.

**Charged implementation.** For the auxiliary computations use the native degree-twelve target field with a fixed public power basis. Such a basis is obtained by choosing a generator of the cyclic nonzero group and taking its powers through exponent eleven. The basis-change matrices and Frobenius matrices are fixed, so any one map costs at most 144 base-field products. For a product in this basis compute the ordinary product by 144 coefficient products and reduce its top eleven coefficients in descending order using at most twelve products each. Thus at most 276 products suffice; charge 300. The unchanged pairing and shared final-exponentiation tariff remains the protected amount. We additionally charge this full upper bound for the changed target-side accumulations and operations in the traversal, without obtaining a saving in any protected operation. Set $A=147946756881789318990833708069417712966$, so the native BN254 base prime is $p=q+A$. Direct multiplication gives
\[
 A^4-A^2+1=q\cdot21888242871839275213430563804664787404649310511694458087810267520700626816493.
\]
Multiplication by $A^2+1$ shows $p^6\equiv-1\bmod q$, so target inversion uses the corresponding fixed Frobenius matrix.

There are at most nine streams. For each, eleven fixed maps produce the twelve conjugate roots. Appending the monic linear factors uses at most $1+\cdots+12=78$ products. Eleven stride products generate the first twelve elements from the start. Form their traces with twelve inverse maps, then project with twelve base products per trace. With eleven base products for seed powers this is $9[300(78+11)+144(11+12)+144]+11<300000$.

The scalar multiples are three center translations, two in-line multiples by $t_0$, two final key multiples, at most six strides, and the three shift multiples. The verification of each of at most three true pairs and fewer than $1/4$ false pairs in expectation uses two multiples, so $16+2(3+1/4)<23$. Each uses at most $2\cdot254=508$ products by binary doubling and multiplication.

Outside multiples, streams and accumulations, use one product for each of the three center, three shift, two in-line and one final subtractions, after inversion. Each finalized sum may use one extra product when starting from the identity or applying its sign. Reserve up to fourteen finalized sums, covering the four base and four full ordinary sums or the fallback sums. This is $3+3+2+1+14<400$. Negate signed source inputs before Miller evaluation. The additional accumulator reserve is one product per included pairing, at most 2404. Shared final exponentiation is charged by the protected pairing tariff.

Use at most one map per pairing output, two per finalized sum for conversion around final exponentiation, and one each for the ciphertext target and the returned key. Charge one inverse map per signed multiple, nine more for the subtractions, six for opposite strides, three stored adaptive inverses, and one extra map as slack. Each adaptive stage reuses a stored inverse. Stream maps were charged above. Thus $2404+28+2+23+9+6+3+1=2476<2504$ in expectation. Remaining table and equality operations consume no field products. The scalar denominators use their separate ledger. The resulting reserve is
\[
 300000+300(23\cdot508+400+2404)+144\cdot2504=5006976.
\]

The primary total is bounded by $C_A\sqrt{\sigma_F}+(8/3)\sqrt{G/2}+42$, including the shift comparison and the secondary contribution. The implementation retains the larger additive allowance 4353 in I3. Adaptive termination can only decrease the counts.

The rare fallback contributes less than two expected scalar products beyond its two pairing tariffs: $300(9/q^2)(16\sqrt q+600)<1$, and a denominator inversion and field preparations costing at most $1000$ products contribute $1000(9/q^2)<1$. The 14-sum and one extra map allowances also cover its target conversions. The adaptive traversal consumes at most one ordinary field operation or table action before primary traversal and after each million primary scheduling units, counting a candidate or verified comparison attempt as one unit. Charge up to two full target products per such action, including initialization effects that are also covered by the fixed allowance. The additional actions due to verified comparisons contribute less than 10000 products because their expected number is below four. The portion proportional to primary candidate work has relative charge at most $600/(6\cdot10^6)=1/10000$. Including the prior additive candidate allowance 4353, the total fixed charge is bounded by $840518$ six-product units, as $6(840518-(10001/10000)4353)>5016978$. No change to the protected six-product tariff is needed, since the changed primary progression explicitly uses exactly six products per update. Actual searches use integer index checks and exact exponentiation to verify any projected match.

## Amendment n

Use $n=kd_R+\mathrm{form\_pad}$. With $d_R=1$ the padding guard gives $k=n-1$ and $\mathrm{form\_pad}=1$. Place $v_0$ in slot zero and the matrix coefficients in slots $1$ through $n-1$ in row and coefficient order. Encryption and decryption use this order and the same Frobenius representatives of C6. The kernel is exactly $v_0=0$ and $A\hat v=0$. For any fixed witness variant, the uniform independent column zero makes the coefficient matrix slots uniform, with homogeneous slot one and all $n-1$ coefficient slots uniform. The costed coefficient instance and its Euclidean packing are preserved.

## Amendment msis_bound

Set $\mathrm{msis\_bound}=\mathrm{beta\_sis}=B_{\rm E}$. An infinity-short multiple of $v\ne0$ is an integer $x\equiv a v\bmod q$, $a\ne0$, with $0<\|x\|_\infty\le\beta$. For the amended Euclidean problem, a short multiple instead means such a congruence with $0<\|x\|_2\le B_{\rm E}$. Preserve the original infinity theorem as a separate assertion.

The infinity estimate from I6 at the charged cutoff concerns the equal-width reference box. The two named raw-heavy conclusions for the emitted mixed-width sampler and the statements for actual good marks are established below directly.

### Scalar bound for a homogeneous-zero direction

Put $\gamma=6671/1000000$ and $c_*=\frac{1506640011440967739}{18446744073709551616}$. For every nonzero row $v$ with homogeneous coordinate zero, the actual shifted sampler satisfies $\operatorname{gp}(v)\le c_*/g$. A row that does not annihilate a shift has mass at most $1/q<\gamma/g<c_*/g$. The first strict comparison follows from $g<2^{100}$, $q>2^{253}$ and the displayed positive $\gamma>1/1000$. If a row using a tag coordinate annihilates the shifts, conditioning on all other unshifted draws bounds its mass by $1/G\le c_*/g$. For all other rows, it suffices to consider a mass strictly above $\gamma/g$, since $\gamma<c_*$. We may analyze the unshifted draws.

For any two nonzero coordinates, condition on all others at a choice attaining a two-coordinate fiber of mass above $\gamma/g$. The two independent coordinate lengths $w_i,w_j$ are each at least $g$ and at most $G_{\rm pad}$. The fiber has more than $\gamma w_iw_j/g$ points in its rectangle. Any determinant of two displacements vanishes modulo $q$, and has magnitude at most $2G_{\rm pad}^2<q$ by $g<2^{100}$ and the admitted width multiplier. Hence its points lie on an integer line. A nonzero displacement has both components nonzero since both field coefficients are nonzero and point differences are smaller than $q$. Their primitive step is still a modular relation because the divisor is smaller than $q$. Let $m_i$ be the absolute step in coordinate $i$. The point-count lower bound and interval length then give
\[
 m_i(\gamma w_iw_j/g-1)< w_i-1.
\]
Using $w_j\ge g$ and $w_i\ge2^{64}$, the displayed strict check $150(\gamma 2^{64}-1)>2^{64}-1$ and its positive slope imply $m_i\le 149$. The same holds for $m_j$. Thus every nonzero coefficient ratio admits a reduced signed fraction with numerator and positive denominator at most 149 in magnitude.

Every subset of the nonzero coordinates has unshifted guessing probability above $\gamma/g$. Indeed the full sum is a convolution of that subset's share and the independent complementary share, and convolution cannot increase the largest atom of the subset. We prove by induction on the size of the subset that its field line has a primitive integral representative of maximum magnitude at most 149. For one coordinate use the unit representative. In the induction, let $x$ be the previous representative. Choose a nonzero old coordinate $i$. For the added coordinate $j$, the two-coordinate spacing result supplies a reduced fraction $p/r$ for the field ratio $v_j/v_i$, with $|p|,r\le 149$ and $r>0$. Multiplying every old entry by $r$ and using $p x_i$ as the new entry gives a representative of the full enlarged field line. Divide its integer gcd to make it primitive. All entries before this division are of magnitude at most $149^2<q$, so this gcd is invertible modulo $q$ and the line is preserved. Every resulting magnitude is at most $149^2$.

Let $M$ be their largest absolute magnitude and select a coordinate attaining it. For these bounded integers the entire sum's span is at most $(N+A+3)149^2G_{\rm pad}<q$, by $g<2^{100}$ and the fixed width multipliers. After reflecting signs and translating, an output modulo $q$ therefore specifies at most one integer target. A necessary condition is that the other coordinates' weighted sum hit its specified residue modulo $M$, because the largest coefficient contributes zero modulo $M$. For an independent draw on $w_i$ consecutive integers, its reduction modulo $M$ has total variation from uniform at most $M/w_i$, since residue class counts differ by at most one. Replace each of the other residues by an independent uniform residue. Their weighted sum modulo $M$ is then uniform, since the coefficients together with $M$ have gcd one and therefore the associated linear map of finite abelian groups is surjective. A telescoping replacement of the independent draws, or coupling each residue and taking a union bound, changes that residue probability by at most $(N+A+3)M/g$. Conditional on the other draws, if the residue condition holds, the largest-coefficient coordinate has at most one legal value and hits it with probability at most $1/g$. This proves the upper bound
\[
 \frac{1/M +(N+A+3)M/g}{g} .
\]
If $M\ge 150$ then this is strictly below $\gamma/g$, by the explicit positive margin
\[
 \gamma-\frac1{150}-\frac{(N+A+3)149^2}{2^{64}}=\frac{3746576603359487047}{864691128455135232000000} >0 .
\]
This contradicts the lower bound for the subset, so $M\le 149$. The induction gives a primitive integer representative of the original whole homogeneous-zero direction with every magnitude at most 149. In particular all of its nonzero entries survive modulo $p_0$.

If the row has no exterior support, take a completion block with a nonzero entry. The shift equation on that block is $\sum_e x_e2^e=0$, first modulo $q$ and then over the integers, since the absolute bound 149 times $2^{36}$ is below $q$. If all nonzero magnitudes in the block were equal, dividing by that common magnitude would express zero as a sum of distinct powers of two with signs. The largest strictly exceeds the sum of all smaller ones, a contradiction. Thus two nonzero entries in that block have unequal absolute magnitudes. Fix all other draws. A two-coordinate fiber within their $G_{\rm pad}$ square is on an integer line by the same determinant argument, even if its mass is small. When there are at least two points, the line's primitive step has a component of magnitude at least two: otherwise the modular ratio would be $1$ or $-1$, impossible for the two unequal integral magnitudes below $q/2$. Thus the conditional mass is at most $1/(2G_{\rm pad})+1/G_{\rm pad}^2$, which also covers a single point. Multiplying by $g$ and using $g\ge 2^{64}$, this is below $1/\kappa$ by the exact margin
\[
 \frac1\kappa-\frac1{2\kappa_p}-\frac1{2^{64}\kappa_p^2}=\frac{441208648294232704299875}{33077417657122408957829185536}>0.
\]
This proves the claimed bound for pad-only rows.

Otherwise let $s_e$ be the size of the exterior support and $m$ the number of completion blocks it occupies, meaning blocks with at least one nonzero pad coefficient in the row. For each untouched direction the exterior weighted sum is zero modulo $q$ by shift annihilation. Each integer sum has absolute value below $2^{44}<q$ by the integral coefficient bound, $N=391693$ and individual weight bound $2^{18}$, so it is zero as an integer. Reduce modulo $p_0$. If $s_e\le h-m$, select $s_e$ untouched rows, using only Cauchy rows if possible. Put $p(X)=\prod_{i\text{ in exterior support}}(X-i)$ and
\[
 f(X)=p(X)\sum_{i\text{ in exterior support}}\frac{x_i}{X-i}.
\]
The untouched Cauchy rows give roots at their distinct $y_j$. If all selected rows are Cauchy rows, $\deg f\le s_e-1$ and there are $s_e$ roots. If one selected row is the zeroth row, its equation $\sum_i x_i=0$ cancels the leading coefficient, and the other $s_e-1$ rows already give enough roots for the resulting degree at most $s_e-2$. In either case $f=0$. But $f(i)=x_i\prod_{l\ne i}(i-l)$ is nonzero at every supported index because the indices are distinct and each supported coefficient survives mod $p_0$. This contradiction proves $s_e\ge h-m+1$. Since at least $m$ nonzero pad coordinates occur, the total support is at least $h+1$.

Select $s=h+1=286$ supported coordinates, fixing all remaining box draws. Reflect negative coefficients and translate each chosen box to start at zero. The span of its integer weighted sum is bounded by $s$ times the coefficient cap times $G_{\rm pad}$, below $2^{118}<q$ by $g<2^{100}$. Thus any field target specifies at most one integer target. Its preimage is an antichain in the product of the $s$ chains, since all coefficients are positive. The product of chains with any lengths has a symmetric chain decomposition. For a rectangle take the bottom row followed by the rightmost column as one saturated chain. The remaining rectangle starts and ends one rank inward and repeat. Forming the product with a new chain gives the rectangle construction on each existing symmetric chain, whose rank shift preserves the common midpoint. Therefore every antichain has size at most the central layer. The probability is at most the maximal atom of the unweighted sum of those independent integer boxes of lengths $w_i$.

To bound that atom, isolate a shortest box of length $w\ge g$. Conditional on the other draws its chance is $1/w$ when the other sum is in the specified interval of $w$ consecutive integers. Add independent uniform jitters in $[0,1]$ to the other draws, expanding this interval by at most $s$ units of length, and divide all coordinates by $w$. The other boxes become continuous uniform intervals of lengths at least one. The resulting central interval of length one has probability at most that for $s-1$ unit intervals. Indeed the convolution of centered uniform intervals is even and unimodal: differentiating convolution by an interval gives the difference of its endpoint values, nonpositive to the right of the center. For a symmetric unimodal density the centered interval mass after convolution by a uniform variable decreases with that uniform's half-width, since the interval mass as a function of the displacement is even and decreasing in absolute value. Apply this one width at a time. Any extra interval length costs at most $s/w$ because the density is at most one, found by conditioning on any one of the remaining continuous uniforms. Thus the maximal atom is at most $(F_s+s/w)/w\le c_*/g$.

Here $F_s$ is the central density of the sum of $s$ unit intervals. By simplex-volume inclusion–exclusion, differentiating the volume formula at the central point gives
\[
 F_s=\frac{\sum_{i=0}^{\lfloor(s-1)/2\rfloor}(-1)^i\binom si(s-2i)^{s-1}}{2^{s-1}(s-1)!}\le 1506640011440967453/2^{64}.
\]
For each signed summand with its displayed denominator, round it upward after multiplying by $2^{64}$. The following integers in index order are the ceilings $J_i$, so each row satisfies $J_i-1<2^{64}A_i\le J_i$ for the exact signed term $A_i$. They can be checked by integer division of the signed numerator times $2^{64}$ by the stated denominator.

```text
0 113029885905738376578869301104052142163651363735067913480
1 -4374886536284964892503615966790864432348268676865656893397
2 83186071673059568383248864583790319417563914261354250444419
3 -1035835432645718564293192607135215201313628718641396808154552
4 9500470441522623091005721513243355936753398413460682208091003
5 -68445636579338588907644435004310272146715614558624971816426890
6 403387885837346891301717027122605409574140166401003894228584604
7 -1999908328600811853999352424315643801640158181651232039824564157
8 8512545394332532198641736577541828536276849772257350422191494402
9 -31594045571023314888632873205432220766248298413463794974804091989
10 103498761031549159684575274506544417931835758135261666939436999497
11 -302206823426691257283411710965925419976986313783358721721750266233
12 792874739854393821939116720536010321457516242213680970243946655737
13 -1881689398040108073152220672730986085330588506181722241984130553880
14 4062511254994821736564492178167225242759859737129871772576433392481
15 -8017632327806768042997857542583866991772209765880712794122363310586
16 14524947373550710229663653455136193047101955066344731614955034057729
17 -24242326516109147788718743537005915533676532237999204780469427425157
18 37394042738749108765833901368301832716765477546780736791782481563896
19 -53457688631297964762128161489047530470538157539032612959853879476647
20 71001566689483714293843847405579886123934721621281410903895742820844
21 -87806214800809579743255688517116018358879765755419484290022328943390
22 101304152292142800190118797331124121181457471901387647331094455419974
23 -109226475711468979423324154682427655973488767973592572016487645980281
24 110230379109373713427162265579447333818022951968631230067090727014359
25 -104267910163083922207349426066748842864939055224065454019120434373632
26 92558507677358939600241217095836973358776753930804046551264161924692
27 -77193771441042137691186728092517744728801876173745213421439165138434
28 60545457267275626327775812165443434263350193546561878000648892418626
29 -44699369954256036513147050947070863017463955124290266005296794781001
30 31087588326754253026236603883545158660556912039605416728424217991301
31 -20381933106973152315377157245810396159219156295948022078816296379185
32 12605151425624382646722467421194129748145529811802163487543552749993
33 -7357565886393088989912916891612001412110348386347059711732111032068
34 4055201202307945367563048805680314721605213579094935133708086775478
35 -2111364932484947442408815634272570671264071996813838641967726297287
36 1038821313163947482641579113702981303041076560129924586189050089152
37 -483141224987223519150352805019702440892817717282023228757098511983
38 212455745856994166383925068651421296490952604358052263493800441929
39 -88350094848413817939952730885835807796177660180683264538436367794
40 34749721062050297514797693247946401059420873189801019749567001695
41 -12928331646336164773324270253658557164280118623791506864862291026
42 4549900027709018830212495008051359015802223855047021709206854428
43 -1514717688293175630768082029319438566382349525395976554665487448
44 476997117261260617336974997122340323718240733300856236599991478
45 -142075671924087832062318724247356309894325256062283217007605325
46 40021339761198015104715529617350354427651499797285856041171873
47 -10660121563602111374567258132092741566148617995365576822332331
48 2684385670523618142314999167781568995128190725201945731098344
49 -638905398065766998477888859670917824540739805471069931508641
50 143686829193957599028490587176822225012547768445839029208985
51 -30524548129833198504426148508729638620030305669916631483306
52 6123218827674525844245623484482284175616291482514443683840
53 -1159412949642337661797483531893149488941011278776564138226
54 207127141454540436433402232611004975557168212400123189254
55 -34895704929204560691644626029035993540407189941192414454
56 5541423757931893846825948517102106718973969053777895170
57 -828983622758422102884131655597547656819276473989424673
58 116758542147767106701055322517191439958339624327291428
59 -15472988335927344107928357857563961140974966788756262
60 1928006991770258905749942898221377071765692503980206
61 -225724557757289297184647346859611816284155217374028
62 24811446856440694295136736294113174326964989897031
63 -2558441385654984495927065177294636053179873106699
64 247272082135119268901222690499419380452434452420
65 -22379761430499910567124639823891686481349000937
66 1894954114283154509419959669969913387320243580
67 -149955949863469263935866430261687797767254733
68 11078607364279320670958913389642233223113942
69 -763260223935041246266205727823989080436719
70 48978934738666518445531606050385890724208
71 -2923823054882384907538384978121765598736
72 162152986481860820921463817233086257133
73 -8343108358329129568193794584402936087
74 397672192672426160306132161805680117
75 -17532711339542698988763682687370783
76 713832955383491755490949122957735
77 -26793412066700268559214450556005
78 925475061684267697607881370115
79 -29362086002639270353046670844
80 853947701124793920721030044
81 -22718956915598507405246743
82 551696041298885606791642
83 -12199873401334230801509
84 245069370106118949221
85 -4460425866642905047
86 73354985078218942
87 -1086911556145314
88 14465832083626
89 -172374749038
90 1832730682
91 -17323810
92 145024
93 -1070
94 7
95 0
96 1
97 0
98 1
99 0
100 1
101 0
102 1
103 0
104 1
105 0
106 1
107 0
108 1
109 0
110 1
111 0
112 1
113 0
114 1
115 0
116 1
117 0
118 1
119 0
120 1
121 0
122 1
123 0
124 1
125 0
126 1
127 0
128 1
129 0
130 1
131 0
132 1
133 0
134 1
135 0
136 1
137 0
138 1
139 0
140 1
141 0
142 1
```

Their sum is $1506640011440967453$. The upper scalar constant is $c_*=(\sum_i J_i+s)/2^{64}<1/2$, covering the discrete smoothing error as well. The exact positive margins $\gamma-c_*^2=\frac{930400855329535851706270914900275359}{5316911983139663491615228241121378304000000}$ and $c_*-1/\kappa=\frac{139056593414345079}{56465483609624937496576}$ close the comparisons for the three uses above. This establishes the scalar conclusion for every row, including those with guessing probability at most $\gamma/g$.

### Usable good stacks and the raw-heavy statement

For a good candidate rank-two stack with a nonzero homogeneous column, its row space contains a nonzero scalar direction $v$ of homogeneous coordinate zero and another direction whose homogeneous coordinate is nonzero. The shifts must be annihilated by the stack by Bsearch. At any specified stack output, the first direction fixes its scalar value with probability at most $c_*/g$. Conditional on the nonhomogeneous box coordinates, the second equation fixes at most one diamond draw, which is independent of those coordinates, with chance at most $1/G_\diamond$. Thus the joint fiber is at most $c_*/(g G_\diamond)\le c_*^2/g^2<\gamma/g^2\le\mu_{\rm tr}<\theta_c$. Here $\kappa_\diamond=\kappa$ and $1/\kappa\le c_*$. 

For a passing homogeneous-zero rank-two stack, pick a basis $x,y$ with two pivot rows $(1,0)$ and $(0,1)$. Symmetry writes each nonzero cell as $[x\ y]M_c[x\ y]^\top$ with $M_c$ symmetric. The Booleanity test makes the diagonal at each coordinate zero in the homogeneous-zero sector. At the pivots it forces both diagonal entries of each $M_c$ to vanish. Some off-diagonal entry is nonzero as the stack is nonzero. Then $2(M_c)_{12}x_i y_i=0$ at every coordinate, and the two directions have disjoint nonempty supports. If this stack were good, it would annihilate every shift, so its maximal joint fiber in the unshifted law would be the product of the two scalar maxima by independence of the coordinate supports. Each scalar has guessing probability at most $1/g$ by the pivot bound, hence each would have mass greater than $\gamma/g$. Both have normalized mass at most $c_*$ by the scalar lemma, so their product is at most $c_*^2<\gamma$. This rules out the homogeneous-zero rank-two sector as well.

For the named raw cutoff $\theta=1/(2g)$, every stack with mass above $\theta$ has rank at most one, because $g^{-2}<\theta$ by the pivot bound. If its row space contains any nonzero form-kernel direction, that direction has zero homogeneous coordinate by Amendment n, and its scalar guessing probability is at least the joint fiber mass. It is strictly above $\theta\ge\gamma/g$. The scalar lemma gives at most $c_*/g<\theta$. Thus every raw-heavy stack has no nonzero form-kernel direction, including when it is not usable. In particular both short-lift conclusions (the original infinity norm and the amended Euclidean norm) hold for every raw-heavy kernel vector, and the rank conclusion holds as proved. The coefficient packing claim for any eligible short multiple is independently verified in msis_norm.

Actual good marks have rank at most two from $g^3\mu_{\rm tr}\ge10^{12}$. By the two rank-two cases above they have rank one, as the formal view excludes a zero stack for a good mark. In a nonzero rank-one usable stack write each symmetric cell as a scalar multiple of $v v^\top$ for a generator $v$. Diagonal Booleanity then gives $v_i^2=v_0 v_i$ at every nonhomogeneous coordinate. If $v_0=0$ all coordinates vanish, contradicting rank one. Normalization by $v_0$ yields a Boolean witness by the constraint evaluation, so the stack has no form kernel. Consequently the good-kernel event has probability zero. The extraction proof separately retains the no-kernel probe and detection obligations. The Euclidean lifting procedure below remains a valid implementation whenever a candidate kernel vector is presented, without changing the zero-probability argument on actual good marks.

### Exact polynomial-time lifting

Given a nonzero modular kernel vector $v$, choose any coordinate $j$ with $v_j\ne0$. For every coordinate $i\ne j$ form $a_i=v_i/v_j\bmod q$, using its least nonnegative integer representative. The integer pairs satisfying $u\equiv a_i d\bmod q$ form the rank-two lattice generated by $(q,0)$ and $(a_i,1)$, of determinant $q$. If a primitive short multiple $x$ of $v$ exists, then $x_j\ne0$ and the reduced rational $x_i/x_j=u_i/d_i$ has $d_i>0$ and $|u_i|,d_i\le B_{\rm E}$. This pair is in the stated lattice, is primitive as an integer pair, and has length at most $\sqrt2 B_{\rm E}$.

Find a shortest nonzero vector of each such lattice by two-dimensional reduction. Order a basis $u,v'$ so $\|u\|\le\|v'\|$. Subtract from $v'$ the nearest integer multiple of $u$ in its projection, obtaining $r$ with $|u^\top r|\le\|u\|^2/2$. If $\|r\|<\|u\|$, swap and repeat. Otherwise use the reduced basis $u,r$. For a lattice vector with second coefficient zero, the smallest nonzero length is $\|u\|$. With second coefficient $\pm1$, minimizing the first coefficient gives length at least $\|r\|\ge\|u\|$ since the projection coefficient is at most one half in magnitude. With second coefficient of magnitude at least two, the perpendicular length alone is at least $2\sqrt{\|r\|^2-\|u\|^2/4}\ge\sqrt3\,\|u\|$. Therefore the reported $u$ is shortest. If a swap has $\|r\|^2\ge\|u\|^2/2$, the next projection multiplier has magnitude at most one. When it is zero the next reduction stops. When it is $\pm1$, the squared next remainder is at least $\|u\|^2+\|r\|^2-2|u^\top r|\ge\|r\|^2$, so it also stops. Every swap except possibly the final swap thus reduces the squared shorter length by at least a factor of two. Starting from the displayed lattice basis with coordinates of magnitude at most $q$, the integer arithmetic uses polynomial bit time in $\log q$.

If the pair $(u_i,d_i)$ exists, the selected shortest pair has no greater length. If they were independent, the absolute determinant of their two columns would be a nonzero multiple of $q$ and also at most $2B_{\rm E}^2<q$, a contradiction. They are collinear, and the primitive integer pair must equal the shortest up to sign, since the shortest cannot be a proper nonzero multiple of an available shorter pair. Orient the returned pair with positive second coordinate and check its size and congruence. Return failure if no such pair is found in any coordinate.

Let $l$ be the least common multiple of the resulting positive denominators and set the coordinate $j$ of the candidate equal to $l$, with coordinate $i$ equal to $u_i l/d_i$. This is the primitive integer vector with the ratios computed, since any proper integer divisor would contradict minimality of $l$. If the short generator exists this candidate is that generator up to sign. In every case check the line membership with a nonzero modular scalar and the exact squared Euclidean bound before returning a vector. The least common multiple and coordinate arithmetic have bit length bounded by $O(N_\star\log q)$ and the independent two-dimensional computations are polynomial in $N_\star,\log q$. Denote this total bound by $T_{\rm LIFT}$. It gives the same costed packing and success implication in Targets.

## Amendment msis_norm

Set $\mathrm{msis\_norm}=2$ in the concatenated integer coefficient basis of C5. For any kernel vector $v$ and any Euclidean-short multiple $x\equiv a v\bmod q$, $a\ne0$, the bound $2B_{\rm E}<q$ forces $x_0=0$. Packing copies all other coordinates once, inserts zeros and commutes with reduction. Thus $A\hat x=aA\hat v=0\bmod q$ and $0<\|\hat x\|_2=\|x\|_2\le B_{\rm E}$, which proves the universal Euclidean packing clause. The original infinity clause remains true at its own norm and radius, as shown in msis_bound. There the universal raw-heavy inverse proves existence at the declared Euclidean radius for every kernel direction in that domain; the separate usable-mark lemma shows there is no good kernel mark above the charged cutoff for this sampler. The explicit reduction verifies any vector it lifts. Neither the public seed law, ring matrix, ciphertext nor decryption operation counts use the solution norm. Targets proves extraction and the reduction cost.

## Targets

Fix any parameter set satisfying the amended model, the protected system shape, any admissible evaluation points, and the stated group and oracle models. In the chosen modes use the coefficient positions of Amendment n, the base field of Amendment C6 and the mask and scale coins of Amendment C7, and the single-sector QAP encryption and decryption of Amendment n1. The amended inverse theorem applies to the equal-width reference box by (P3); msis_bound proves the actual mixed-sampler bounds separately with Amendments I3, I4 and I6. The charged-mark bound is proved in Amendment Ncmp. Correctness and extraction use the same external witness relation, oracle model, budgets and probability bounds. Internally the projected witness forgets its Boolean tags.

### Correctness with error $2/q$

Fix a witness. Its completion and all eight tag variants are internal witnesses by Bsearch and D. Conditional on the seed and on all other scalar coins, the first third-tag value is zero before sampling $y$. Each corner's $y$ value is a uniform linear form, with homogeneous coefficient one. For any two distinct corners, a differing Boolean coordinate and the homogeneous coordinate give a two-by-two coefficient determinant $1$ or $-1$, hence their forms are jointly uniform. The probability that one of the three first-triple values is zero is at most $3/q$. The probability that both disjoint triples have a zero is at most $9/q^2$, by the union bound over nine pairs. This is the fallback probability, not a correctness error. These events are independent of the integer sampler. When a triple passes, n1 recovers the three centered logarithms exactly, reconstructs its target using the corner identity, and removes its one known seed and search scalar to obtain $[\kappa]_T$. This argument works even if the final target's linear base vanishes. If both triples fail, the evaluation-point mode of n1 gives the same key for every admissible coin tuple. The decoder therefore always recovers the message from an honest ciphertext and a witness. Since the actual one-cell key weight is $\xi_{\rm key}(w)=1$ for every such input, decryption fails exactly when $\xi_{\rm key}(w)=0$, with both events empty. The original form-based key-weight expression also never vanishes on this degree-two field. Its $U_0$ is the constant coefficient of $z(w)^2$, since $n/2-1=0$. As $z(w)=1+Tz'(w)$ and $T^2=5$, this coefficient is $1+5(z'(w))^2$. The fixed prime is one modulo four, so $-1$ is a square. Five is a nonsquare by C6, hence $-1/5$ is a nonsquare. Thus that original zero set is also empty for every seed, witness and tag extension. This proves Theorem 5.6 in full, with error zero, at most $2/q$.

### Extraction and the reduction

For the protected budget $Q<2^\lambda$, use three independent uniform vectors $b_1,b_2,b_3$ to sketch the single stack. A G1 record stores the coefficients of its $L_i$ entries, obtained under source additions and scales. A G2 record stores its three coefficient dot products on the $R_i$ entries with the $b_j$. At a pairing their products are exactly the three sketches $Wb_j$ of its $L_iR_ell$ coefficient matrix. GT additions and scales act coordinatewise on these sketches. Initial GT records, including the alpha item, have zero stack; the same zero is used for pure guessed labels. Under formal equality the sketches agree by C7. Store initial source coefficients through indexed coordinate records and materialize full vectors on first use. Test the result and existing-record difference as in Ncmp. Row reduction of their three sketches and enumeration of the at most four possible Boolean pivot assignments with homogeneous bit one permits a direct internal witness check. Return its ordinary projection only on success. Each update costs $O(N_\star)$, and each check costs $O(N_\star+|S|)$. Initialization costs $O(N_\star+L_{\rm labels})$ including the labels. This gives the target bound $O((Q+1)(nN+|S|)+L_{\rm labels})$ and always outputs a witness or $\bot$.

The reduction on input a uniform $A\in R_q^{k\times\ell}$ samples the seed and programs the raw seed-oracle answers on columns $1,\ldots,\ell$ as $E(A_{ij})$. It samples every other answer lazily as an independent uniform tuple, including column zero, and returns the same tuple on repeated queries. Thus each programmed conceptual coefficient entry is exactly $A_{ij}$, and the raw tuple law is the same as in encryption by invertibility of $E$. If the challenge is supplied in the coefficient representation, the reduction performs these forward transforms once during its initialization. This costs $O(k(\ell+1)d_R^2)$ field operations, within $O(nD)$ for the fixed-degree scored branch because $kd_R\le n$, $\ell+1\le L+4000000<2D$, and $d_R$ is guarded by C5. This term belongs to $C_R$. It samples encryption coins as specified, produces the ciphertext for $m_b$, and simulates all generic labels and names and random oracles by the protected lazy tables. It runs $\mathcal A$ once. The extraction steps use the answered generic transcript without its output or the random-oracle query transcript, while the lazy tables implement exactly the direct oracle law. Because the programmed entries are jointly independent uniform ring elements for uniform $A$, all oracle answers including entries at the selected seed have exactly the joint law of the experiment. Private evaluation points are sampled independently of the run.

The reduction keeps records evaluated at its private test point, using the protected rules for guessed operands and for existing records. It tries the first GT result whose label has an existing record of different private value, using the difference expression, and also the target label's record if present. For each tried expression it computes three independent gradient vectors in the plain sector at private recovery points, tests their span for a kernel vector, and applies Euclidean LIFT with radius $B_{\rm E}$ if there is such a vector, selecting any nonzero vector in the computed kernel intersection. An output from LIFT is a short multiple of that kernel vector. The coefficient of $T^0$ in $z(v)$ is $v_0$. All $kd_R$ remaining row coefficients give the equations of $A$ on the packed input once $v_0=0$. Its inactive positions are zero as in ell. Thus a nonzero kernel vector has $v_0=0$ and satisfies $A\hat v=0$. Its short multiple has $x_0=0$ and $\|x\|_2\le B_{\rm E}$ by that lifting algorithm. Reduction and packing commute, and packing preserves all ordinary and tag coordinates by Amendment ell and adds only zeros. This packs the output into a nonzero Euclidean-norm-at-most-$B_{\rm E}$ solution to $A\hat x=0$, exactly for the challenge whose rank, columns, bound, and norm are costed by M1. If no such output is found the reduction returns $\bot$. Denote its success probability by $s_b$. The cost is $t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT}$ with $Q_H$ the maximum per-oracle query count, $C_R=O((N_\star+n)D+\mu)$ for the fixed simulation setup and postprocessing, and $T_{\rm LIFT}$ the time of the lifting step. The reduction-time argument in C7 proves this reduction-time bound on the revised lists, including the original private record and gradient loop costs and the new fixed setup. The inverse conditions and comparison count do not enter those time calculations. The Euclidean lifting-time proof in Amendment msis_bound applies since $2B_{\rm E}<q$ and $2B_{\rm E}^2<q$ by (I6). In particular the cost is $t+O(Q+d_R Q_H+\mu)+\operatorname{poly}(D,\log q)$ using $n,N_\star\le D$.

Here is how the first-mark bounds apply to these algorithms. The degree and view for the field encoding and the relevant gradient formula are derived in C7. The record invariant uses no inverse premise: setting guesses to zero commutes with additions and pairings, and pre-mark label reuse comes from formally equal expressions. Formally equal target expressions have identical stacks, because their fiber equations hold for every formal field search vector. Thus their records also have equal sketches. A good mark is defined at the lower cutoff $\theta_c$, and passes the single-cell QAP tests by C7. Its stack is nonzero by the view, and has rank at most two by Bsearch and $g^{-3}<\mu_{\rm tr}<\theta_c$. The two rank-two alternatives are excluded for the mixed widths by msis_bound. Rank-one usable stacks have a homogeneous Boolean witness and no kernel by the same amendment.

For the detection statement of Lemma B.14(c), take any first mark carrying an expression. This includes charged guess-free target comparisons and recorded-key hits. At a difference mark the guess-free difference is formally nonzero, and setting all guess variables to zero therefore preserves it. The earlier operand records supply that difference, including the zero record assigned to an old pure guess if it is used as an operand. Clearing denominators gives a polynomial nonzero at some formal search vector and valid coin tuple, hence a nonzero polynomial jointly in the coordinates and coins. The test samples the formal search coordinates uniformly and independently of the valid private coins. The actual law of the emitted vector is used for first-mark probabilities but is unnecessary for this private identity test. Earlier formal equalities still hold at every private point, so a nonzero private evaluation identifies exactly the marked difference. The product-set root bound gives failure probability at most $d_f/(q-D)\le\varepsilon_f$. A recorded-key mark carrying an expression already has its guess-free expression in the table, by the record invariant; that record persists. A collision whose difference contains a guess does not carry an expression. Name negatives are target results and obey the same invariant.

For Lemma B.14(d), conditional on recognition of a good first mark, C7 gives the recovery gradient $sWy$. Each valid coin sample has independent uniform $y$ and nonzero $s$, so that gradient is uniform in the row space of $W$. The alpha item has zero stack and derivative. Every good stack has rank one by msis_bound. Three independent recovery points fail to span with probability $q^{-3}\le\varepsilon_f$. Thus the simultaneous recognition and recovery claims hold with their prescribed separate failure allowances. A good stack with a nonzero form kernel cannot occur, so the short-solution conditional claim has an empty premise; the ordinary reduction and lifting are defined for all programmed inputs.

For a good first mark with no kernel the C7 classification of the one-cell rank-one stack gives an extended witness in its row space. Its ordinary projection satisfies the external system. In that sector the linear map from a probe to $Wb$ has image the row space by symmetry. Uniform independent probes give three independent uniform vectors in this space, even conditional on the run. In dimension $a\le3$, the chance of failing to span is bounded by $\sum_{j=0}^{a-1}q^{j-3}<2/q$: equivalently the $a$ rows of the random $a$-by-3 coordinate matrix are independent uniform three-dimensional vectors and the next row falls in the span of $j$ independent previous rows with probability $q^{j-3}$. At a difference mark the extractor tests the record difference. If the old entry is a pure guess, a guess-free difference requires the result to contain that same guessed variable with coefficient one. The label has therefore been used in an answered call, possibly the current call, and has a zero record by the test. At a key mark it tests the record of the result that obtained the target label. An initially received record has zero stack and thus is no good mark. These facts from the record invariant show that if the sampled vectors span, the witness is among the assignments tested. So the probability of a good first mark with no kernel vector and with extractor failure is at most $2/q$.

Let $u=2Q+2$. Every target query run has a first mark. The initial and guessed-mark estimates in Amendment E and the charged-mark estimate of Amendment Ncmp bound their three probabilities by
\[
\left(\binom{L_1}{2}+\binom{L_2}{2}+\binom{L_T}{2}\right)\varepsilon_f,\quad
N_{\rm cmp}(u)(\theta_c+\varepsilon_f)
+\left(\binom{L+3u/2}{2}+L+3u/2\right)\varepsilon_f,\quad
2^\lambda/N_{\rm free},
\]
respectively. These estimates concern the same sampler, oracle and record laws and use only the already checked view and degree properties, budget, and label counts. Together with the two good-mark cases they cover the event of a target key query and no witness. Their sum is at most $s_b+E(u)$: the good-mark excess is $2/q\le (8u+8)\varepsilon_f$, using $\varepsilon_f\ge1/q$; the exact guess term is $2^\lambda/N_{\rm free}$ by Amendment E. By (P5) and the generic-ledger implication of Amendment Ncmp $E(2Q+2)\le(Q+1)/2^\lambda$. Hence for each $b$ the target-query and no-witness probability is at most $(Q+1)/2^\lambda+s_b$, with exactly the stated oracle budgets and one MSIS instance. This proves Theorem 5.9 with its extraction time and soundness as above.
