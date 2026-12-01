# A single pairing cell with the 333-moment Cauchy sampler

Here $N$ is the protected external variable count and $N_\star=N+10318$ is the number of internal Boolean box coordinates. The 10318 internal Boolean coordinates preserve the external witness relation by extension and projection.


## Amendment C5

Require also the finite numerical comparisons \(V_{7}\le t_{7}/10^9\), as defined by the checked anchor table in search_spread.

Require $\mathrm{ring\_mode}=d_R=1$, $\mathrm{ring\_log}=0$, $\lambda=100$, $N=391693$, $\nu=2048$, $n_{\mathsf c}=1692$, $n=2$, and $K_1=K_2=1$. Take $p=\mathrm{pack\_digits}$ and $p_f=\mathrm{form\_pad}$ to be integers with $1\le p\le d_R\le4p$, $1\le p_f\le d_R$, and require an integer $0\le\mathrm{unused\_cols}\le4500000$. In particular $k=1$ follows from Amendment n. Also require seed mode one, seed degree one, odd $q$, $2n\le D$ and $\Delta\ge n+3$. Use the degree-one integral ring with unit basis and reduction to the prime field. Evaluation, inverse evaluation, and both transposes are identity maps. Write $L=N+10319$, $S_0=\lceil(D-1)/\nu\rceil$, $J_Q=\lceil(D-1)/\Delta\rceil$, $J_R=\lceil\nu n_{\mathsf c}/\Delta\rceil$, $J=J_Q+J_R\le597$, and $m=\ell+1$.

Every entry of the single coefficient row is an independent uniform scalar, including unused columns. The homogeneous column is independent of this row. Inactive coordinates are zero on witnesses. Charge at most $W=2L$ scalar row operations, including the homogeneous entry and a second complete pass over the supported columns. For the remaining work set
\[
V=2D+N+10315+n_{\mathsf c}+32+5L+\Delta-\Delta/\nu+S_0+16+J+1+1000000+3\cdot10315 .
\]
The two length-$D$ power and cofactor trains and the linear products for the QAP evaluations use the first four terms. The two left and two right factor arrays per coordinate require at most five field products by C7, and the physical correction arrays use the indicated common nonmultiples, multiples, and successive shifts. The fixed allowance includes inversion of the two scales and the interpolation denominator, evaluation of the sparse public factors, and the two exponentiations with at most 304800 base-field products combined. The completion contributes at most three extra scalar operations per coordinate. The guard requires $W+V\le3m$, which pays for this scalar arithmetic. The source-generator multiplications are charged separately in the protected cost formula. Program all $\ell$ challenge columns, including the inactive ones, and sample the independent homogeneous column separately. Every one of the $m=\ell+1$ coefficients is jointly uniform.

Partition the QAP roots into the $N+10320$ Booleanity and key singleton factors and $n_{\mathsf c}$ constraint cosets. Their vanishing factors at $\tau$ are respectively $\tau-p$ and $\tau^\nu-a^\nu$ for a coset represented by $a$. Compute $\tau^{2^j}$ for $1\le j\le11$ by successive squaring. On the list of $b=N+10320+n_{\mathsf c}$ factor values, ordered with singletons first, use prefix and suffix products to get their product and their outer complements. Prefix values through the singleton group and the whole list give $Z_0(\tau)$ and $Z_*(\tau)$. A first value and an end complement can be copied without multiplying by one. The full prefix uses $b-1$ products, the suffix excluding its unused first product uses $b-2$, and the $b-2$ interior complement products supply the rest. At a coset node of size $2^j$, split it into its two child cosets of size $2^{j-1}$. Each child's vanishing evaluation is the precomputed power $\tau^{2^{j-1}}$ minus the corresponding public power of a representative. The two child complements are the outer complement at the parent times the sibling vanishing evaluation. With two multiplications per internal node of a $\nu$-leaf tree, this provides all $Z_*(\tau)/(\tau-p)$ using $2(\nu-1)n_{\mathsf c}$ products after the outer pass. At $\rho$ the complement is $Z(\tau)$. The sum of all products is at most $3b-5+11+2(\nu-1)n_{\mathsf c}=2D+N+10315+n_{\mathsf c}+11$, which fits the $2D+N+10315+n_{\mathsf c}+32$ term, with room for the sixteen tag and key products. The public QAP coefficients at $p$ are encoded with the fixed multiplier $1/Z_*'(p)$. Multiplying an encoded point coefficient by its cofactor now makes the exact Lagrange contribution with one multiplication. The sixteen-multiplication allowance below covers the nine tag Booleanity coefficients and the five entries at the key point. The 10315 completion variables each contribute the same three Booleanity coefficient roles as an exterior Boolean variable. Their 30945 additional scalar products are accounted for in the explicit C5 allowance. All these scalars are over $\mathbb F_q$.

For the factors compute $s y_i$, both products in $d A_i+\Omega y_i$, its product by $s$, $d^{-1}(B_i-y_i)$, and $\Omega S_i$. This direct order uses six products, so instead compute $M_i=(sd)A_i+\Omega L_i$, sharing $sd$ across all coordinates. The local cost is then one for $L_i$, two for $M_i$, one for $S_i$ and one for $R_i$.

Advance the sparse train from $\zeta_0$ by $\tau^\nu$. Advance the non-sparse train from $\zeta_1\tau$ by $\tau$ or $\tau^2$, depending on whether the next omitted multiple of $\nu$ causes a gap. The available powers and both progressions cost at most $\Delta-\Delta/\nu+S_0+16$. For the right bases prepare $h=(\tau^\nu)^{\Delta/\nu}$ by at most 508 binary products; multiply initial values from $Z_*,Z_0,s$ and the inverse scales, then advance each of the two chunk trains by $h$. The resulting linear progression cost is at most $J+1$, apart from a fixed allowance of 520 products including computing $h$. This recurrence is also valid when $\tau=0$.

The five tag numerators of n1 use at most 100 products when evaluated with the cached inverse of $Z_*(\tau)$. Fewer than ten inversions each cost at most 508 products by Fermat powering. Computing $\kappa$ and $\alpha\kappa$ takes two field products. Use the original binary powers for the two target exponents, with at most 508 target products per exponent below $q$. The native tower has degrees two, three, and two. Schoolbook multiplication and its binomial reductions require at most five, eleven, and five products in the respective lower fields: four, nine, and four coefficient products plus one, two, and one reductions. Thus each target product uses at most $5\cdot11\cdot5=275$ base products, and the two powers fit the conservative bound $2\cdot508\cdot300=304800$. The 520, 100, inversion and target allowances sum to below the fixed one million. This yields $S_{\rm nz}+3m$ field products before the fixed-base source-group operations. The sampled shift application uses bounded addition tables by Bsearch.

Defining the public selector at other shapes or levels to use the unchanged protected construction gives the original four asymptotic bounds there. At the one amended point $(100,391693)$ the admitted shape, cap on $m$, and finite list, transform and search bounds yield uniform constants over all admissible instances and parameters. In the scored subgroup setup, preparing the point and fixed spectra from D and n1 takes $O(|S|+D\log D+\log q)$, with the published finite moment table independent of the input instance. Sample or read at most one seed-oracle entry per matrix position and use at most one key-oracle query. Outside the search the scalar work is $O(n_1+n_2+k(\ell+1)d_R+D\log D+|S|)$ in this ring. The protected size and group tariffs are replaced only by the counts explicitly proved in n1, n2 and their decoder count amendments.

### Degree-two form field

The checked C5 rule requires seed mode one and seed degree one, odd $q$, $2n\le D$ and $\Delta\ge n+3$. The checked form dimension is $n=2$, so $s_0=n/2=1$. The fixed prime satisfies $q\equiv2\pmod5$. Quadratic reciprocity gives $(5/q)=(q/5)=-1$, so $T^2-5$ is irreducible over $\mathbb F_q$. Frobenius fixes $1$ and sends $T$ to $-T$, since it permutes the roots and does not fix a degree-two generator. Each Frobenius matrix and its transpose is diagonal in the basis $(1,T)$ and takes at most $ns_0$ products. The actual form is $z(v)=v_0+T\sum_i a_i v_i$. Its seed-dependent coefficient is computed from the actual public row above, and its constant coefficient is the actual homogeneous Boolean coordinate.

## Amendment I3

Require also the finite numerical comparisons \(V_{6}\le t_{6}/10^9,\quad V_{10}\le t_{10}/10^9\), as defined by the checked anchor table in search_spread.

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

Require $(N+10318)\cdot10^{13}<2^{64}$. This conservative dimension guard holds at the fixed external dimension. Also require
\[
 623000000+33n^2+81936K_2+5k\le 632000000+m.
\]
This is the expanded scalar decryption ledger in Amendment n1. The parameters also obey $2K_1K_2=n$ by C7.

For the concrete search require $\mathrm{dec\_pairings}\le2404$, the equality $520000+300(40\cdot508+400+2404)+144\cdot2536=7822384$, and $6[1310000-(10001/10000)4353]>7832386$. The constant left side is $39169396941/5000>7832386$, which covers the fixed target products, basis maps and verification work counted in search_spread. These checks are independent of the inverse theorem.

## Amendment I4

Require also the finite numerical comparisons \(V_{1}\le t_{1}/10^9,\quad V_{4}\le t_{4}/10^9\), as defined by the checked anchor table in search_spread.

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

Write $B_{\rm E}=\mathrm{beta\_sis}$, $N_\star=N+10318$, $\mu=\mu_{\rm tr}$ and $e=\varepsilon_{\rm tr}$. In addition to the four inequalities on the original inverse bound, require
\[
 R_{\rm tr}=20,\quad g\ge2^{55},\quad g\ge2^{64},\quad 16777216N_\star\le g,\quad
 16777216H_3\le g,\quad H_2^{10}<g^{19},\quad 1000e\le\mu,\quad g^4\mu\ge10000,
\]
\[
 B_{\rm E}\in\mathbb Z,\qquad 2\le B_{\rm E},\qquad 2B_{\rm E}<q,\qquad
 2B_{\rm E}^2<q,\qquad g^3\mu\ge10^{12},\qquad 500000000g^2\mu\ge2856513,\quad g/1000000\in\mathbb Z,\qquad g<2^{100},\qquad 2g^2<q,\qquad H_1<g^4,\qquad 2g\theta=1,\qquad \theta>\theta_c,\qquad 1000g e\le1,
\qquad H_1T_*\!<q,\quad 4H_2T_*^2<q,\quad 54H_3T_*^3<q,\qquad T_*=R_{\rm tr}g\sqrt{(N+10318)/3}.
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

The external system $S$ and its number $N$ of Boolean unknowns are fixed. First append 10315 Boolean completion coordinates. These have their own Booleanity tests and zero coefficients in the exterior constraints. Place the three tags after these completion coordinates. Internally extend an assignment with three auxiliary Boolean coordinates $\mathsf b_1,\mathsf b_2,\mathsf b_3$, all unconstrained except for their Booleanity. Put $N_\star=N+10318$. The extended assignment vector has $N_\star+1=N+10319$ coordinates including the homogeneous coordinate zero. Every completed witness of the external system has all eight extended tags, and projecting any extended witness onto coordinates zero through $N$ gives an external witness. The encoding uses no tag as an extra condition on the external system.

Use $N_\star+1$ distinct Booleanity points $d_0,\ldots,d_{N_\star}$, a distinct key point $\rho$, and the same $n_{\mathsf c}$ cosets of size $\nu$ for the external constraints. Hence $D=N+10320+\nu n_{\mathsf c}$. The finite setup selects $n_{\mathsf c}$ distinct order-$\nu$ cosets and $N+10320$ unused singleton points inside $\mathcal H_M$ of order $M=2^{22}$, available by C3. There are $M/\nu=2048$ small cosets to choose from and $M-\nu n_{\mathsf c}=729088$ unused singleton positions. Any such arrangement has the same finite counts; there is no larger-block condition. The public constraint and term labels fix which raw point-value records are used in each position. For an externally supplied labelled record, setup can use any arrangement inside the stated subgroup, keep the raw vectors and apply the corresponding $Z_0$ factors. Every constraint sum divides out precisely those factors, so its predicate is unchanged. If the evaluation points are externally prescribed in the field, the same scheme uses them directly with general interpolation instead of the subgroup FFT; the polynomial identities and correction arrays do not require subgroup membership beyond the constraint coset definition.

 At $d_0$ set $A=0,B=e_0$. At $d_i$, $i>0$, set $A=e_i-e_0,B=e_i$, including the 10318 new Booleanity points for the completion and tag coordinates. Fix a public primitive eighth root $\omega_8$ in the scalar field, which exists because $8\mid q-1$. Set $c_*=(\omega_8+\omega_8^{-1})^{-1}$; indeed $(\omega_8+\omega_8^{-1})^2=2$ since $\omega_8^2+\omega_8^{-2}=0$. At $\rho$ set $A=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$ and $B=c_*(e_{\mathsf b_1}+e_{\mathsf b_2}-e_0)$. On the constraint cosets keep the protected evaluations, extending those linear forms by zero in every completion and tag entry. The coordinate polynomials are the unique interpolants of degree below $D$. Store their sparse point-value descriptions rather than a dense coordinate-by-degree table. Define $Z_0$ to vanish at all $d_i$ and $\rho$, $Z$ at every evaluation point except $\rho$, $Z_*=(X-\rho)Z$, and $L_\rho=Z/Z(\rho)$. Thus $Z_*=Z_0Z_{\mathcal K}$, where $Z_{\mathcal K}=\prod_t(X^\nu-\delta_t^\nu)$ is the monic coset vanishing polynomial.

Here is the QAP criterion under this setup. For a symmetric $W$, $P_W=A^\top W B$ takes values $0$ at $d_0$, $W_{ii}-W_{0i}$ at $d_i$ with $i>0$, and $c_*^2(W_{\mathsf b_1,\mathsf b_1}+W_{\mathsf b_2,\mathsf b_2}+2W_{\mathsf b_1,\mathsf b_2}-W_{0,\mathsf b_1}-W_{0,\mathsf b_2})$ at $\rho$. Once the Booleanity tests hold, this last expression equals $W_{\mathsf b_1,\mathsf b_2}$, using symmetry and $2c_*^2=1$. On each constraint coset $P_W/Z_0$ is the list of terms in that constraint's quadratic test. Let $R_W$ be the polynomial of degree below $\nu n_{\mathsf c}$ interpolating these coset values. The sum of $X^a$ on $\delta_t\mathcal G$ is zero unless $\nu\mid a$, in which case it is $\nu\delta_t^a$. Among degrees below $\nu n_{\mathsf c}$, the multiples of $\nu$ give an invertible Vandermonde matrix in the distinct $\delta_t^\nu$. Consequently all coset sums vanish if and only if $R_W$ omits all divisible powers. Under the Booleanity and constraint tests, $P_W-W_{\mathsf b_1,\mathsf b_2} L_\rho-Z_0 R_W$ vanishes at every evaluation point. It is therefore divisible by $Z_*$, with quotient degree below $D-1$ from $\deg P_W\le2D-2$. Equivalently $P_W-Z_0R_W$ is divisible by $Z$ with quotient degree below $D$. Conversely, either such identity with an allowed $R$ implies the Booleanity values and the coset sum tests by evaluation, and $R$ is the unique interpolated remainder. In the key identity, evaluation at $\rho$ gives exactly the specified corner $W_{\mathsf b_1,\mathsf b_2}$. For a witness vector $v$, these identities apply to $vv^\top$, with $P_v=A_v B_v$ and key corner $\mathsf b_1\mathsf b_2$.

The new key evaluation has $A(\rho)=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$, which together with $A(d_i)=e_i-e_0$ for $i>0$ spans all form coordinates: the differences span the hyperplane of coordinate sum zero and $A(\rho)$ has coordinate sum $2c_*\ne0$. The vectors $B(d_i)=e_i$ are still a basis. These properties, the QAP criterion and the updated $D$ are the only changes in the generic comparison and coincidence arguments, explicitly used in C7. The point descriptions consist of the nonzero input terms and $O(D)$ point data. For evaluation of all coordinate polynomials at a scalar off the point set, tabulate the $D$ Lagrange weights there and accumulate the listed nonzero coordinate entries times their weights. For a witness, accumulate the point values of the two scalar witness polynomials and interpolate only those two polynomials, not the coordinate table. The same subgroup interpolation and vanishing-polynomial algorithms therefore give $O(|S|+D\log D+\log q)$ setup and the claimed scalar polynomial work with these point sets. The 10318 extra Booleanity evaluations and the key evaluation have three added nonzero coefficients per Booleanity point and five at the key point. The extra coefficients are charged in C5 on top of the protected original nonzero-coefficient allowance.

## Amendment ell

Set $p=\mathrm{pack\_digits}$ and $\ell=\lceil(N+10315)/p\rceil+3+\mathrm{unused\_cols}$. Divide the ordinary coordinates into successive blocks of $p$, padding the final block with zeros. Place each block in positions zero through $p-1$ of its ring column and zero-fill other positions. The range $1\le p\le d_R$ from C5 provides these distinct positions. Put each of the three tag coordinates in the constant position of its own separate following column. Append $\mathrm{unused\_cols}$ inactive columns whose input coefficients are identically zero. Column zero takes the independent homogeneous entry. All matrix columns have uniform independent entries in the ring.

The placement is injective, preserves coefficient Euclidean norm, and commutes with reduction and field scaling. The slot-zero form is $v_0$, and all subsequent slots contain the matrix coefficient list in the order of Amendment n. A form-kernel vector has $v_0=0$ and $A\hat v=0$. Thus the short multiple used by the reduction packs to a nonzero solution of the same norm to the uniform Module-SIS problem with dimensions $kd_R,\ell d_R$. The unchanged msis_cols charges the full $\ell d_R$, including every inactive column. Such columns carry zero in the packed short vector and independent uniform coefficients in the matrix, so $A\hat v=0$ is the full-width relation. Column zero is independent and outside the costed challenge. For any fixed tag variant of an external witness, condition on all columns except column zero. Since its homogeneous coordinate is one, the independent uniform column zero adds a uniform coefficient vector to the remaining fixed vector. Consequently each form value is uniform on the affine space where the constant is one and every padding slot is zero.

## Amendment Bsearch

Put $A=10315$, $\kappa=\frac{13230217}{1000000}$ and $\kappa_\diamond=\frac{13230217}{1000000}$. Put $\kappa_p=\frac{661511}{100000}$. The divisibility guard on $g$ in I6 makes all the widths integers. Use width $g$ for each exterior coordinate, 991 ordinary-type completion slots, and the highest binary place in each of 37 packed completion blocks. The other 9287 completion bits have width $G_{\rm pad}=\kappa_p g$. Each tag has width $G=\kappa g$. Write $w_i$ for the width of coordinate $i$ in this paragraph. Draw the nonhomogeneous coordinates $u_i$ independently and uniformly from $\{2,\ldots,w_i+1\}$. Independently draw $u_\diamond$ uniformly from $\{2,\ldots,G_\diamond+1\}$, where $G_\diamond=\kappa_\diamond g$. At $L=N_\star$ the final coordinate is the third tag. Define 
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
The first and second tag increments are the actual corresponding wide tag draws, each with mean $(G+3)/2$. All choices of the standard four-corner identity and the third-tag alternatives remain unchanged because the completion bits are shared. The width multipliers are below fourteen, so each individual centered term has magnitude below $7g$. The number of terms, the floor error and the same bound for the centered tag increments give the uniform bound
\[
 B_{\rm search}=(N+\mathrm{10325})(13g+1).
\]
The exact inequality $4B_{\rm search}+4<q$ guarantees uniqueness of bounded field representatives and the separate $B_{\rm search}<2^{169}$ support bound is checked in I4. These centering and sampler operations require only the indicated independent draws and integer additions, floors and shifts.

Use 333 auxiliary moments and 37 actual shift directions. The first 991 completion slots are ordinary-type coordinates of width $g$, with their own Booleanity tests and no entries in the exterior constraints. With the exterior coordinates they give $N'=392684$ ordinary coordinates indexed $1,\ldots,N'$. These indices describe their moment weights independently of seed order.

Use $p_0=393017$ with predecessor $2\cdot2\cdot2\cdot13\cdot3779$. 2 is prime by its square-root bound. For 13, trial primes `2,3` have respective nonzero remainders `1,1`. For 3779, trial primes `2,3,5,7,11,13,17,19,23,29,31,37,41,43,47,53,59,61` have respective nonzero remainders `1,2,4,6,6,9,5,17,7,9,28,5,7,38,19,16,3,58`. The successive squares of 5 modulo $p_0$ are `5,25,625,390625,219426,42840,269227,231270,129370,360972,321621,351343,373170,100375,149830,290877,336352,366352,54472`. Multiplying at the increasing set bits gives the chains below. The complementary pairs satisfy $a(x-1)+bp_0=1$ at their last residue $x$.

- 393016: 390625,203720,29298,26312,246442,5041,185461,152755,10904,367668,343881,159012,1.
- 196508: 625,77068,380509,272977,98938,392946,352912,227486,64654,148546,94470,187584,393016, Bezout pair (196508,-196507).
- 30232: 390625,203720,197987,162587,198398,27860,30243, Bezout pair (231545,-17817).
- 104: 390625,104157,113689, Bezout pair (362924,-104983).

The full exponent gives one. Thus 5 has order $p_0-1$ modulo any prime divisor of $p_0$, which forces that divisor to equal $p_0$. For $1\le i\le N'$, set $a_{i0}=1$ and for $1\le j<333$ set $a_{ij}$ to the centered representative of $(N'+j-i)^{-1}$ in the auxiliary field. The row points and indices are disjoint below $p_0$. Each row has total absolute weight at most $196508\cdot196509$, by distinct nonzero residues in a Cauchy row and the same bound on the all-ones row.

Partition the moments into 37 consecutive length-nine blocks. Use integer radix $B_0=142868480=545\cdot2^{18}$. In block $b$ beginning at $j_b$ use ordinary weights $C_{ib}=\sum_{e=0}^8B_0^e a_{i,j_b+e}$. The 251 broad completion places have weights $-2^e$ for $0\le e\le250$. The one narrow place has weight $-P_*$, where
\[
 B_0^8=173576686579859554400050372256036374555807110111759538585600000000,\qquad
 P_*=20846709658 B_0^8=3618502788527997160995106490996408738251849542351887032406051179724800000000.
\]
The exponent base is unrelated to the field modulus. The integer differences $2^{251}-P_*=138133945991486790525088382162837478449380593826998320522485301248$ and $B_0^8-(2^{251}-P_*)=35442740588372763874961990093198896106426516284761218063114698752$ are positive. The 251 broad bits encode every value in $[0,2^{251}-1]$. Adding the narrow bit gives a second interval with left endpoint $P_*\le2^{251}$, so their union contains every integer in $[0,2^{251}-1+P_*]$. The exact absolute-sum bound is
\[
 2^{251}-1+P_*-196508\cdot196509\sum_{e=0}^8B_0^e
 =534239268466263798176609711924511885569268165974588499287618053749694847315>0.
\]
The 37 blocks use $37\cdot252=9324$ completion bits. With the 991 ordinary-type slots these use all 10315 coordinates. Define the homogeneous weight $b_b=\sum_i\max(0,-C_{ib})$, set the other blocks' completion places and all tags to zero, and reduce the integer weights modulo $q$ to define $H^{(b)}$.

Given any exterior Boolean assignment and tags, set the 991 ordinary-type extra bits to zero. The ordinary expression $b_b+\sum_i C_{ib}v_i$ lies between zero and the absolute-sum bound and therefore has a public deterministic representation. Take the narrow bit zero when the value is below $2^{251}$ and one otherwise, then decompose the remaining nonnegative integer in the 251 broad places. Use its digits in that block. This annihilates every $H^{(b)}$ over the integers and hence over the field; the construction would work for arbitrary prescribed values of the 991 extra bits as well. They are zero in the actual encoding so that the exterior assignment and tags determine it. The added coordinates have only Booleanity tests and are ignored by exterior constraints, just as in D. This completion procedure and the public moment table do not depend on the truth of those exterior constraints.

Draw independent uniform $\eta_b\in\mathbb F_q$ for all 37 blocks and emit $r=u+\sum_b\eta_b H^{(b)}$. To apply a direction prepare all $2^e\eta_b$ for $0\le e\le251$ by doublings. For $0\le t\le62$, build the sixteen multiples of $2^{4t}\eta_b$ by additions. For each fixed signed weight select its at most 63 base-16 digits and apply its sign. This gives the exact scalar times the field weight using only additions and gives the whole linear shift. The power-of-two weights can also be read directly. Thus the sampler adds no field products to the charged ledger. The same shifts annihilate all completed witnesses and preserve precisely their bounded integer logs.

For a row stack $W$ with $WH^{(j)}\ne0$ for any $j$, condition on $u$ and all other shifts. The stack value is uniform on a line, so every output has mass at most $1/q$. If all these images vanish then its law is the unshifted law. The same statements hold for scalar rows, without a passing or tie hypothesis. The charged cutoff exceeds $1/q$ since $\Lambda_3\Gamma_3<q\mu_{\rm tr}$ and $\Lambda_3\Gamma_3>1$. At scalar cutoff $\gamma/g$ with $\gamma=\mathrm{2856513/500000000}$, the guards $2g^2<q$ and $g\ge2^{64}$ also imply $\gamma/g>1/q$.

For a rank-$d$ stack, choose a nonsingular $d$-column minor of a basis of the row space. Condition on every uniform shift, which translates a fiber, so we may work with $u$. If the homogeneous column is zero, fix all nonpivot coordinates. The pivot draws are independent, each with at least $g$ distinct values, and a fiber fixes their tuple. If the homogeneous column is nonzero, include it in the pivot basis. Fixing the other nonpivot draws forces the nonhomogeneous pivot tuple, with mass at most $g^{-(d-1)}$, and after it is fixed the homogeneous coordinate fixes at most one of the independent $G_\diamond$ diamond values. In all cases $\operatorname{gp}(W)\le g^{-d}$. When the homogeneous column is nonzero the sharper bound is $g^{-(d-1)}/G_\diamond$. These bounds are uniform in the shift. Also any row space scalar has guessing probability at least the joint maximum fiber, because the joint output fixes its output. The actual raw-heavy inverse and the usable rank-two alternatives appear in msis_bound.

### Full-domain search range and rank laws

The witness-search scalar has the original exterior domain: every Boolean assignment of the fixed system's $N$ exterior variables with homogeneous entry one. The input need not satisfy any constraint. Let $\iota(w,t)$ be its deterministic Boolean encoding, where $t\in\{0,1\}^3$ is any tag choice, the 991 ordinary-type completion coordinates are zero, and the remaining extra bits are the deterministic mixed-radix encodings of the packed integer moment sums. The arithmetic capacity proof above applies to *every* exterior Boolean assignment, including those that are not witnesses. For every such $w,t$ and every sampler outcome, the actual scalar searched is $r(\iota(w,t))=u(\iota(w,t))$ because each shift annihilates that encoding. Its fixed center is the displayed $c_{\iota(w,t)}$. The integer centered representative has absolute value at most $B_{\rm search}$. Its second moment is at most $(\sqrt{V_{\iota}}+3/2)^2$, where
\[
 V_\iota=(G_\diamond^2-1)/12+\sum_{i=1}^{L-1}(w_i^2-1)/48+t_3(G^2-1)/12 .
\]
This follows from the independent centered summands and the rounding error bound above, using Cauchy–Schwarz for the cross term with the bounded error. This is the amended Lemma 5.5 for the complete exterior Boolean domain, simultaneously for all eight tag choices. It uses no hypothesis of being a witness, a successful triple, or a good mark.

For completeness the two cases on the entire raw internal Boolean domain also have an exact law. For any raw internal Boolean vector with homogeneous entry one, before the shifts its centered integer has that same range and moment bound, with its own third-tag bit. If that raw vector annihilates all the shifts, the emitted scalar has this same law. If it does not, its emitted field scalar is exactly uniform: condition on $u$ and all but one shift with nonzero dot product and vary the remaining uniform scalar. This case is possible in the raw coefficient algebra because that algebra includes every Boolean pad string. The theorem's witness-search scalar on an exterior assignment uses $\iota$ by definition at every call site. If the search interface is given an internal Boolean string, it projects to the exterior bits and retains the three tag bits, then recomputes the completion before the first group sum. Thus on even that input representation the implemented search always uses the normalized scalar, and the stated range applies to every such input. An initially provided raw pad string is never used as the completion. Recognizing a raw QAP witness in extraction only requires projecting to that exterior input, for which the same map $\iota$ is always defined. Thus no bounded-search claim on a raw, nonannihilating field scalar is used in correctness, efficiency, or extraction.

Here is the amended Lemma 4.5 on the entire raw stack domain, including its exact equality behavior. Let $W$ be any linear stack of rank $d$ (without assuming passing tests, a tie, or Booleanity). Let $V_H=W(\operatorname{span}\{H^{(1)},\ldots,H^{(37)}\})$ have dimension $a$. In $\operatorname{im}(W)$ let $C$ range over its cosets modulo $V_H$. Then
\[
 \operatorname{gp}(W)
 =q^{-a}\max_C\Pr[Wu\in C]\le g^{-d},
 \qquad
 \operatorname{gp}(v^\top)\ge\operatorname{gp}(W)\quad(v\in\operatorname{rowspan}(W)).
\]
Indeed the image of the independent uniform shift is uniform on $V_H$. Given $u$, each result in its translated coset has the same probability $q^{-a}$, proving the exact equality formula. For the bound, condition on the shifts and use the full-rank pivot minor argument above. For the second inequality, applying the corresponding linear combination to a specified stack output determines the scalar output.

If the row space is an ordinary-type coordinate unit span indexed by a nonempty $I$, its value is equivalent to projection onto $I$. Before the shifts these coordinates have independent width-$g$ laws, hence guessing probability $g^{-d}$ with $d=|I|$. After the shifts the exact coset formula uses the actual scalar-field rank $a$ of the packed direction matrix restricted to $I$. The first packed direction has coefficient $1$ modulo $B_0$ in each ordinary coordinate, because its lowest moment is the all-ones row. That nonzero integer belongs to $(-q,q)$, so $a\ge1$ for any nonempty $I$. In particular for a single unit direction the emitted scalar is exactly uniform and the probability is $1/q$. In larger spans the appropriate actual value is $q^{-a}\max_C\Pr[Wu\in C]$. Within each $a$-dimensional coset, choose $a$ independent coordinate projections, giving an injection into those coordinates. At most $g^a$ points are in the width-$g$ box, and thus the probability is at most $q^{-a}g^{a-d}<g^{-d}$. This statement does not transfer a determinant between fields. For the empty span the output is fixed and the probability is one.

## Amendment mu_tr

Set $\mu_{\rm tr}=\theta_c-100\varepsilon_{\rm tr}$ with $\theta_c=\mathrm{theta\_charged}$, the exact comparison cutoff used in the monitor and E. The raw-heavy threshold remains the original named parameter $\theta$. Its universal Euclidean inverse is proved in I6 and msis_bound. The raw infinity and Euclidean assertions for the emitted sampler follow in msis_bound.

The internal box has $N+10318$ coordinates. The unamended scored $T_{\rm tr}=R_{\rm tr}g\sqrt{N/3}$ still occurs in (I5). For the internal induction use $T_*=R_{\rm tr}g\sqrt{(N+10318)/3}$ and check the three at-least-as-strong dimension inequalities in I6 explicitly. Thus all three required feature-minor bounds for the internal inverse construction hold at $T_*$, while the original (I5) with its smaller value remains checked. For the independent equal-width reference box, trimming, regularization, prefix mass and determinant arguments use $\mu_{\rm tr}$ only as the lower mass level, and their checked inequalities and deductions are restated in I3, I4 and I6. E and the comparisons use $\theta_c$ independently, so the changed trimmed level neither increases the charged probability nor removes any actual good mark.

## Amendment C7

Require also the finite numerical comparisons \(V_{2}\le t_{2}/10^9,\quad V_{3}\le t_{3}/10^9\), as defined by the checked anchor table in search_spread.

Require $\mathrm{base\_degree}=\mathrm{base\_left}=\mathrm{base\_right}=\mathrm{scalar\_rel}=1$, $K_1=K_2=1$, $n=2$, $\mathrm{mask\_stride}=1$ and $C_{\rm mask}=0$. Use the single pairing cell below with honest weight one, so its key weight is $\xi_{\rm key}(w)=1$ for every witness and all coins. Passing means symmetry, zero Booleanity residual and the exterior constraint identities of D. A good target identity gives a passing nonzero stack. The sampler proof in msis_bound shows that every good passing stack has rank one, so usability in this construction means passing and rank at most one. No field-trace masking or extra cancellation arrays enter the cell.

### Coins, factors and target

Write $z'(v)=\sum_{i=0}^{N_\star}a_i v_i$, where $a_i$ are the scalars of the actual seed row on the packed ordinary and tag positions. Column zero is independently uniform, and the inactive nonconstant columns have zero witness coefficient and the same uniform seed law. The degree-two form is $z(v)=v_0+Tz'(v)$ in the basis of the degree-two form field in Amendment C5. This places the actual coefficient row in the right exponents below. Decryption uses this row in all center translations and in the final removal of the seed offset. The coefficient layout and kernel remain exactly those in n and ell.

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

At the charged cutoff a good stack is a nonzero passing $W$ by the view. The mixed-width Bsearch/msis_bound arguments give rank-one usability for all such stacks, independently of the seed matrix. A nonzero rank-one symmetric matrix $W$ has the form $a vv^\top$ for $a\ne0$. The Booleanity equations give $v_i^2=v_0v_i$ at each nonhomogeneous coordinate. The generator $v$ must have $v_0\ne0$ or every coordinate would vanish. Normalize by $v_0$. The normalized vector is Boolean and satisfies the exterior constraints by D, so it projects to a witness. Its form is nonzero by the constant form coefficient, and the row space has no form kernel. This proves the single-cell classification for every nonzero passing stack of rank at most one, including identities that did not arise as good marks. The zero stack has the empty decomposition. In particular every fixed-search identity has the passing and fiber conclusions above, and its nonzero stack is usable if its mass exceeds $\theta_c$. The rank and raw-heavy norm predicates in msis_bound cover the stated arbitrary raw stacks separately.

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

The single cell has weight one and the honest coefficient stack is $vv^\top$. Its usable stack has rank one, so there is no need for copied cells or ties. In any decomposition of a usable stack with normalized Boolean vectors spanning its row space, each such vector is the unique vector with coordinate zero equal to one in that row space. It therefore projects to the witness proved above. For one independent entry its nonzero Frobenius image is a basis. For two independent entries the degree-two Moore determinant $a,b$ is $ab^q-ba^q\ne0$, since its vanishing would put $a/b$ in $\mathbb F_q$. Frobenius preserves nonvanishing, so the same test applies to the shifted pair of powers.

## Amendment P1

Require also the finite numerical comparisons \(V_{5}\le t_{5}/10^9,\quad V_{8}\le t_{8}/10^9,\quad V_{9}\le t_{9}/10^9\), as defined by the checked anchor table in search_spread.

Require $\Delta\le D$, $J=\lceil(D-1)/\Delta\rceil+\lceil\nu n_{\mathsf c}/\Delta\rceil$, $J'=1$, $\nu\mid\Delta$, and $n\le D$. These are $J_Q$ quotient chunks of length $\Delta$ spanning $[0,D-1)$, and $J_R$ remainder chunks spanning $[0,\nu n_{\mathsf c})$. The quotient right multiplier has degree $D$; the remainder right multiplier has degree $D-\nu n_{\mathsf c}$. A complete allowed interval therefore produces terms of degrees at most $2D-2$ and $D-1$, respectively, when truncated at the supported coefficient lengths. The formal comparison permits every padded position. The ceiling definition gives $(J_Q-1)\Delta<D-1$. This bound on the integer highest quotient shift is at most $D-2$, so its right source polynomial part has degree at most $2D-2$. Likewise the highest remainder shift satisfies $(J_R-1)\Delta<\nu n_{\mathsf c}$, so its right source polynomial part has degree below $D$. The bounds in C7 apply before imposing any honest coefficient restrictions. All shifts are multiples of $\nu$.

## Amendment n1

For $L=N+10319$ internal coordinates including zero, put $S_0=\lceil(D-1)/\nu\rceil$ and take the count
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

Let $w$ be the completed ordinary vector, with the homogeneous coordinate one and all three tags presently outside $w$. Write $v_0=(w,0,0,t)$ and $v=(w,b_1,b_2,t)$. Let $d_1',d_2',d_3'$ be the tag points and $L_1,L_2,L_3$ their Lagrange polynomials. The tag polynomials have $A_i=B_i=L_i+c_*L_\rho$ for $i=1,2$ and $A_3=B_3=L_3$, where $2c_*^2=1$ in D. Over all ordinary indices $0\le j\le N+10315$, including each completion coordinate, put $S_j^{\rm ord}=A_j^{\rm ord}+B_j^{\rm ord}$ and
\[
 U=(X-d_1')(X-d_2')(X-\rho),\qquad
 G_j=\frac{S_j^{\rm ord}+\mathbf1_{j=0}(L_1+L_2+c_*L_\rho)}{U},
 \qquad
 G_w=\sum_{j=0}^{N+10315}w_jG_j .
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
Indeed $F/Z_*$ has this simple pole expansion and multiplication by $X^M-1$ gives the geometric sums because $p^M=1$. Public point coefficients may be stored with multiplier $1/(pZ_*'(p))$, so sums over selected completed Boolean bits are additions. For each polynomial use one length-$M$ transform for the ordinary numerator and one on each of the two cosets in the shifted order-$2M$ subgroup. The shifted subgroup is disjoint from all QAP points. The input scaling costs at most $4M$ for both polynomials. For the primary common direction $G_w$ on the first shifted coset, evaluate the sum of the ordinary numerators with its fixed factor $Z_*/((X^M-1)U)$ and add $(L_1+L_2+c_*L_\rho)/U$. A length-$M$ unnormalized inverse and its fixed point and coefficient factors need at most $T(M)+2M$ products, where $T(B)=B\log_2(B)/2-(B-1)$ counts nonunit radix-two twiddles. Multiplying $G_w$ by each of the two fixed quadratics $UA_i/Z_*$ uses four products per two consecutive coefficients by interpolation at $0,1,-1$ and the leading term. Over the two quadratics this costs at most $4(D-3)+2$. The resulting direction budget is $65,800,555$ products, computed as the unpadded $65,759,295$ plus $4\cdot10315$. These operations include the completion terms through the initial selected input coefficients.

For $t=1$, add the precomputed third-tag numerator entries to the two arrays. The products of the two numerators times the fixed factors, followed by the unnormalized inverse of length $2M$ and undoing its coefficient shift, recover $G_{\rm base}=P_{v_0}/Z_0$. The combined baseline count is $6T(M)+4M+4M+T(2M)+U_*=380,625,507$, where $U_*=(D-1)+\nu n_c$ is the needed coefficient length. This is the original unpadded count $380,615,192$ plus 10315. Both transform lengths suffice on the padded degree. Dividing $G_{\rm base}$ by $Z_{\mathcal K}$ with polynomial variable $Y=X^\nu$ gives $Q_{v_0},R_{v_0}$ in each residue. The reversed quotient is a low product with the fixed reciprocal of the reversed divisor, truncated at $S_0=1889$ coefficients; the remainder is a low product with the fixed divisor truncated at $1692$ coefficients.

Here $D=3867229$, $U_*=7332444$, $T(M)=41943041$ and $T(2M)=88080385$. The six forward transforms are one length-$M$ numerator transform followed by a length-$M$ evaluation transform on each shifted coset for each of the two polynomials. Scaling the numerator coefficients for the two cosets costs at most $4M$. At the $2M$ shifted points use $2M$ products of the two varying numerator values and $2M$ products by their fixed factors. After the length-$2M$ inverse, apply its fixed normalization and coset undoing together on the first $U_*$ coefficients, one product each. This yields the stated $380625507$. The common direction uses its one inverse of size $M$, one fixed factor per evaluation and one combined normalization per coefficient. For a pair of consecutive coefficients $a,b$ multiplied by a fixed quadratic $c+dX+eX^2$, compute $ac,(a+b)(c+d+e)/2,(a-b)(c-d+e)/2,be$. If these are $p_0,p_+,p_-,p_\infty$, the four output coefficients are $p_0,p_+-p_--p_\infty,p_++p_--p_0,p_\infty$. The fixed divided coefficients are precomputed. The two direction polynomials hence cost at most $T(M)+2M+4(D-3)+2=65800555$ as charged.

For the quotient truncate the reversed residue dividend and reciprocal at 1889; zero-pad shorter residue lists. For the remainder truncate the residue quotient and fixed divisor at 1692, since coefficients of larger index cannot enter the required low product. In each case split both factors at $Y^{1024}$. Only $A_0H_0+Y^{1024}(A_0H_1+A_1H_0)$ contributes below either truncation. Each of the three block products has degree at most 2046, so a full length-2048 cyclic product gives its ordinary coefficients. Use two full forward transforms for $A_0,A_1$. With the precomputed spectra of $H_0,H_1$ use three pointwise products, incorporating inverse scaling into those fixed spectra. Use one full unnormalized inverse for $A_0H_0$ and one for the sum of the two cross terms. Keep the first 1889 or 1692 coefficients after adding the shifted cross term. All partial block tails outside the required prefix are simply discarded. At length $2^j$ the radix-two recurrence is $T(2^j)=2T(2^{j-1})+2^{j-1}-1$, with $T(2)=0$, so $T(2048)=9217$. Each low product costs at most $4\cdot9217+3\cdot2048=43012$. For both products in every residue the cost is at most $2048\cdot2\cdot43012=176177152$.

Adding gives the complete QAP scalar subtotal
\[
 380625507+65800555+176177152=622603214 .
\]
The one seed coefficient and all witness form sums use only additions. Additional scalar setup for the decoder uses at most $10000$ products, even allowing the previously counted generic two inverse costs of at most 508 products each and binary exponentiation for the public center arithmetic. Integer index checks and sampling use no field multiplications. Thus the scalar decoder workload outside group and search is at most $622613214$, which is below the checked ledger constant $623000000+33n^2+81936K_2+5k$ in I3. The guarded budget is $632000000+m$. No mask polynomial transforms or field product ledgers are required for the one-cell operation; the retained I3 budget safely bounds this exact smaller implementation.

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

Two right factor arrays of length $L=N+10319$ and $J+1$ right correction entries are transmitted. If the count is odd include one generator as padding. This gives $n_2=\lceil(2L+J+1)/2\rceil$, with $2n_2$ actual slots.

## Amendment dec_sum_g1

The protected tariff scores a witness with $\lfloor N/2\rfloor$ exterior one bits. Other valid witnesses use the same sum and correctness argument. Each of the two left arrays uses at most $(N+1)/2+10315$ additions for the completed ordinary witness and at most 24 further additions across the trials and corner variants for their three tags. Each direction can be added to at most two quotient variants, for at most $4J_Q$ additions in those lists. The sparse combinations, the target base sum, and the remaining adjustments of n1 fit in 64 additions. This gives $2((N+1)/2+10339)+64+4J_Q$.

## Amendment dec_sum_g2

The protected tariff scores a witness with $\lfloor N/2\rfloor$ exterior one bits. Other valid witnesses use the same sum and correctness argument. Each of the two right arrays uses at most $(N+1)/2+10315$ additions for the completed ordinary witness and at most 12 more for the four full variants' three tags. This gives $2((N+1)/2+10327)$.

## Amendment dec_msm_g1

The baseline uses at most $D-1$ quotient points and $(\nu-1)n_c$ remainder points. Each direction adds at most $D-1$ quotient points, including its sparse terms. The resulting bound is $3(D-1)+(\nu-1)n_c$.

## Amendment dec_msm_g2

The fixed right corrections are paired directly, and Boolean coordinate sums are counted separately. There is no right-group MSM.

## Amendment dec_pairings

Each of the four selected corners needs a search base paired with the right generator. The other potential triple is checked directly for zero in the first group before computing pairings. Each full corner uses two factor pairings and $J+1$ correction pairings. The two modes are mutually exclusive. The fallback performs at most two pairings without an ordinary full value, so a common bound is $4+4(J+3)\le2404$.

## Amendment search_spread

Put $N_o=N+10315$ in this section. Write $u$ for the integer sampler vector of Bsearch before reduction into the field. Its logs agree with those of the emitted vector on the completed witness and all its tags.

### Guessing probability for the centered sampler

This gives the amended stack and cutoff definitions and the corresponding Lemma 4.5. On internal coordinates let $W$ be the vertical concatenation of any finite family of matrices. Its rank $d$ is the dimension of its row space, and $\operatorname{gp}(W)=\max_y\Pr[Wr=y]$ for the emitted shifted sampler. Passing means that each matrix is symmetric and passes the Booleanity and constraint tests in D; usable for the single pairing cell means passing with rank at most one. Amendment msis_bound proves this for every good mark from the C7 view.

Use the original raw threshold and a separate comparison cutoff. A raw stack is heavy when $\operatorname{gp}(W)>\theta=1/(2g)$ and light for this definition otherwise. This definition applies to every raw stack, including matrices that fail Booleanity or another passing test. Below we establish Lemma B.8 universally on exactly this heavy domain using the actual costed Euclidean instance. For the generic monitor and P5, a separate designation of a low-fiber expression means $\operatorname{gp}(W)\le\theta_c$, where $\theta_c$ is the new comparison parameter appearing in $E$. A good first mark requires the actual formal identity, usability derived in C7, and $\operatorname{gp}(W)>\theta_c$. In particular good first marks are allowed in the entire interval $(\theta_c,\theta]$. Their extraction proof is given explicitly in Targets. The named heavy assertion uses the higher raw threshold throughout.

The arbitrary-stack pivot bound and its homogeneous improvement are proved in Bsearch for these widths. The raw and usable cases are proved in msis_bound. In the formulas below $G$ is the width of the tag draws, with completion widths $G_{\rm pad}=\kappa_p g$ for 9287 slots and $g$ for 1028 slots, and $G_\diamond$ is the diamond width. The honest logs use the mixed-width integer sampler before the field shift, which cancels on the completed witness.

Put $\sigma_0=g\sqrt{N/48}$ for the exterior-only reference and
$\sigma_F=g\sqrt{(N+\frac{204237191454837617}{500000000000})/48}$ for the primary upper deviation. Let $C_A=162867139/100000000$. Here $\kappa$ and $\kappa_\diamond$ are fixed as in Bsearch. For the primary unrounded variance, the coefficient of $g^2/48$ is bounded by $N+9287\kappa_p^2+1028+2\kappa^2+4\kappa_\diamond^2=N+\frac{204237191454837617}{500000000000}$.

The amended spread is
\[
 \max\left\{\sqrt{(\sigma_F+3/2)^2+g^2/2^{236}},
 \sqrt{(\sigma_F+3/2)^2+G^2+g^2/2^{236}+135},
 \left[\frac{20}{37}\left(\frac{10001}{10000}
    (C_A\sqrt{\sigma_F}+(125921837/50000000)\sqrt{G/2})+\mathrm{1310000}\right)\right]^2 \right\}.
\]
For ordinary search its record consists of the anchor and the two centered tag increments (with a zero fourth entry). The selector tries third tag zero first and depends only on the independent first-group linear bases. It does not use sampled search coordinates. On the primary branch the anchor has second moment at most $(\sigma_F+3/2)^2$ by Bsearch. The sum of the two squared increments is at most $G^2$ since each has magnitude at most $(G+1)/2$. In the secondary ordinary case add $4G^2/48$ to the unrounded upper variance of the anchor to account for tag three. For the fixed admitted shape, the resulting anchor second moment plus $G^2$ is below $25000g^2$. Indeed the exact unrounded variance coefficient uses $(N+9287\kappa_p^2+1028+6\kappa^2+4\kappa_\diamond^2)/48=26695584582571453/1600000000000<17000$. With rounding its squared contribution is less than $(17000+1)g^2$: the extra amount is at most $3g\sqrt{17000}+9/4<g^2$ for $g\ge2^{64}$. The two increments contribute at most $G^2$, and $(17000+1+\kappa^2)g^2<25000g^2$. Its rare contribution is therefore below $3\cdot25000g^2/q<g^2/2^{236}$ by $q>2^{253}$ and $3\cdot25000<2^{17}$. The target's own centered log has the same primary bound without the increment contribution, and the same secondary bound. The rare evaluation-point mode has probability at most $9/q^2$ by Targets and returns a fourth entry below $q$. Its contribution to the second moment of the actual signed search result is less than $9<135$. It does not change the independent witness-sampler target-log bound. These estimates prove the first two terms of the displayed spread for the actual returned signed integer and the target log.

### The secondary branch shifted grid

For base $P\ne0$, target $Q=xP$ and $|x|\le B=B_{\rm search}$, take a public integer width $b$ and ratio $r_s$ specified below. Draw an independent uniform 256-bit integer and set $\delta$ to its residue modulo $2b$ minus $b$. This requires a fixed number of bits and no rejection. The finite cap below holds for every shift residue.

Baby entries are $iP$ for $0\le i\le b$. Giant centers are $\delta,\delta+2b,\delta-2b,\delta+4b,\delta-4b,\ldots$, omitting centers whose radius-$b$ cells miss $[-B,B]$. The giant entry at center $c$ is $Q-cP$. Compare the two lists up to inversion whenever a new entry is inserted, keeping all earlier entries in both lists. Only baby--giant pairs are compared. Test both bounded answers $c+i,c-i$ as necessary by exact exponentiation. Width, shift multiple and strides are prepared before [full-search]. The nearest center has a unique chosen integer residual in $\{-b,\ldots,b-1\}$ if endpoint ties use that set. Its nominal giant ordinal $J$ satisfies $J\le |x|/b+2$, since it differs from $\delta$ by $2bk$ with $|k|\le (|x|+|\delta|+b)/(2b)$. No omitted center increases the number of earlier insertions.

Schedule baby $i$ at time $i/(r_s b)$ and giant with nominal ordinal $j$ at time $j/b$. Prefer babies on a tie. A missing giant has no work and can be skipped in the index schedule.

The radius-$b$ cells cover the integers, and the selected center's cell meets $[-B,B]$. The two matching entries occur in the complete lists. There are $b+1$ babies and at most $B/b+3$ giants, by their spacing $2b$ within $[-B-b,B+b]$. With the secondary widths $2\le b\le B$ shown below, the total is strictly below $16B$ for every shift. The staggered schedules for the primary anchor and both primary increments use unshifted centers.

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
 M=N+9287\kappa_p^2+1028+2\kappa^2+4\kappa_\diamond^2,\qquad
 \sigma^2=\operatorname{Var}(S+T)=\frac{g^2M-(N+A+6)}{48},\qquad
 b_0=\frac{\operatorname{Var}(S)}{\sigma^2}>\frac{N-1}{M}= \frac{195846000000000000}{400083691454837617}>\frac25 .
\]
Both strict bounds follow from $g^2>N+A+6$ and the exact fixed-shape comparison. With $v_i$ the variances of the independent normalized summands of $T/\sigma$,
\[
 \sum_i v_i^2<
 \frac{9287\kappa_p^4+1028+2\kappa^4+16\kappa_\diamond^4}{(M-1)^2}
 =\frac{9168143560513408072158136840289}{320133120169376503198537903676477378}<\frac1{20000}.
\]
Before normalization the broad and narrow pad variances are $(\kappa_p^2g^2-1)/48$ and $(g^2-1)/48$, the tag variances are $(\kappa^2g^2-1)/48$, and the diamond variance is $(\kappa_\diamond^2g^2-1)/12$. The denominator bound follows from $g^2>N+A+6$. These comparisons use the displayed rational widths and $A=\mathrm{10315}$.

Write $\phi_S,\phi_T$ for the characteristic functions of $S/\sigma$ and $T/\sigma$. The normalized Fourier integral for $\phi_S-e^{-b_0t^2/2}$ is bounded by $1/150000$ using the exterior comparison above, after rescaling the integral by $\sqrt{b_0}\le1$. Multiplication by $\phi_T$ cannot increase its absolute integrand. For each summand of $T/\sigma$, the centered uniform law is symmetric and its fourth moment is at most $3v_i^2$, because its squared maximum absolute value is at most three times its variance. Its characteristic function and its Gaussian factor both lie in $[1-v_i t^2/2,1-v_i t^2/2+v_i^2t^4/8]$ for all real $t$ by the cosine and exponential Taylor inequalities. Telescoping these factors, whose moduli are at most one, gives
\[
 |\phi_T(t)-e^{-(1-b_0)t^2/2}|\le \frac{t^4}{8}\sum_i v_i^2.
\]
Multiplying by \(e^{-b_0t^2/2}\) and integrating the last bound against the positive absolute-error kernel \((2/\pi)t^{-2}\) gives \(V/[16\sqrt\pi(b_0/2)^{3/2}]\), where \(V=\frac{9168143560513408072158136840289}{320133120169376503198537903676477378}\) is the exact upper fraction above. This integral is obtained by integration by parts and scaling the Gaussian integral. The exact variance share above exceeds \(12/25\). The square of the denominator then exceeds \(256\cdot3(6/25)^3>(13/4)^2\), since \(\pi>3\). Thus the interior term is below \(4V/13\); the exterior comparison adds at most \(1/150000\). For any threshold scale to \(\widehat\sigma=b^2/A_*\ge\sigma_F\ge\sigma\), reducing this normalized error and bounding the reference tail by coupling with the same standard normal. The rounding and centering add at most \(3/(2\widehat\sigma)\le3/2^{65}\) by Bsearch and \(g\ge2^{64}\). The exact positive slack is
\[
 1/64500-1/150000-4V/13-3/2^{65}=\frac{261535702446436679846858501620719201021895551632164591}{10316019622315530938225088846353038586802551248249264537600000}>0.
\]
This gives the uniform positive-part error bound \(1/64500\).

### Local mass of the primary anchor

For the primary anchor the third tag is zero. Put
\[
 K=\sum_{i=1}^{L-1}(2v_i-1)u_i,qquad s_K^2=\operatorname{Var}K,
 \qquad X=A_0-c_v+u_\diamond+\lceil K/2\rceil .
\]
The last identity holds exactly, since subtracting $\lfloor\sum_i u_i/2\rfloor$ from the integer $\sum_i v_i u_i$ gives $\lceil K/2\rceil$. Write $\mu_K=\mathbb E K$. The exact box widths give
\[
 s_K^2/g^2=
 \frac{N+9287\kappa_p^2+1028+2\kappa^2-(N+A+2)/g^2}{12}.
\]
The primary spread $\sigma_F$ includes the diamond term; thus $s_K\le2\sigma_F$. The missing variance numerator is at most $4\cdot14^2+1$, since $g\ge2^{64}$, while the full numerator $M=N+9287\kappa_p^2+1028+2\kappa^2+4\kappa_\diamond^2$ is greater than 800000. This gives $s_K>(1999/1000)\sigma_F$, since $(1999/2000)^2\cdot800000<800000-785$. Direct comparison of the displayed rational width factors gives $125<\sigma_F/g<130$ and
\[
 N+9287\kappa_p^4+1028+2\kappa^4+(N+A+2)/g^4<19000000 .
\]
The first four terms of this last sum are exactly 9118881851340007735166606168921/500000000000000000000000<19000000-1 after substituting $\kappa_p=661511/100000$ and $\kappa=13230217/1000000$; the final term is below one. In particular $257<s_K/g<300$, since $M-4\kappa_\diamond^2-1>12\cdot257^2$.

We show, uniformly in every integer $k$,
\[
 \left|s_K\Pr[K=k]-
   \varphi\bigl((k-\mu_K)/s_K\bigr)\right|<1/130000 .
\]
Indeed the centered characteristic function $\Phi(t)$ of $K/s_K$ is the product of factors $\operatorname{sinc}(w_i t/(2s_K))/\operatorname{sinc}(t/(2s_K))$ for its widths. Reflecting a sign preserves the centered factor. Orthogonality on $[-\pi s_K,\pi s_K]$ gives the integer mass times $s_K$ as its normalized Fourier integral. The normal density has the corresponding integral with $e^{-t^2/2}$ on the real line. Bound their absolute difference by the integral of the absolute differences with factor $1/\pi$ on the positive half.

For $|x|\le1$, $λ(x)=\log\operatorname{sinc}(x)$ lies between $-x^2/6-x^4/60$ and $-x^2/6$. The upper bound follows from the analytic sinc inequality. For the lower bound use $\operatorname{sinc}(x)\ge1-x^2/6$ and $\log(1-y)\ge-y-y^2/(2(1-y))$ at $y=x^2/6\le1/6$, from its series. On $0\le t\le30$, all factor arguments are at most $14\cdot30/(2\cdot240)<1$. The quadratic log terms sum exactly to $-t^2/2$. The error in the log has absolute value at most $t^4/220000$: its coefficient is at most
\[
 \frac{19000000}{960\cdot257^4}<\frac1{220000}.
\]
Its positive part, which can only come from the denominators, is at most $(N+A+2)t^4/(960s_K^4)<t^2/100$. Thus exponentiation bounds the normalized integral over this range by
\[
 \frac1{220000\pi}\int_0^\infty t^4e^{-49t^2/100}\,dt
 =\frac{3\sqrt\pi}{8(49/100)^{5/2}\cdot220000\pi}
 <\frac5{660000}.
\]

The strict central bound follows from $\pi>3$ by squaring: $(5/660000)^2-9/(64\cdot220000^2\cdot3\cdot(49/100)^5)=10338659/447440794416000000>0$.

For $30\le t\le300$ keep only the $N$ exterior factors. Their arguments have absolute value at most $300/(2\cdot240)<1$, and their variance fraction is
$N(g^2-1)/(12 s_K^2)>(N-1)/M>2/5$. The upper log estimate and denominator error at most $t^2/30$ give exterior product at most $e^{-t^2/6}$. The integral over this range is below $270\cdot2^{-150}$. For $300\le t\le2000$ the exterior numerator argument is at least $1/2$. Its sinc absolute value is below $24/25$ by the Taylor bound at $1/2$, monotonicity up to $\pi$, and $1/\pi$ afterwards. The denominator is above $99/100$, since its argument is below $5/g$. The ratio is therefore below $97/100$. The integral is less than $1700(97/100)^N<2^{-100}$, since $(100/97)^{100}>2$ by its linear binomial term. For $2000\le t\le\pi s_K$, the denominator sine at $t/(2s_K)$ is at least $t/(\pi s_K)$ by concavity on $[0,\pi/2]$. Hence each exterior factor in absolute value is below $1000/t$, since $s_K/g<300$ and $\pi<16/5$. This last tail is at most $1000\cdot2^{-(N-1)}/(N-1)$. The normal tail beyond 30 is bounded by $e^{-450}/15$ using $t^2/2\ge15t$. Each of the four tail bounds is below $2^{-100}$ using $2^9>270$, $N>8400$, and $\log 2<7/10$. The latter follows from the positive exponential series through degree three at $7/10$. The Fourier factor $1/\pi$ is below one, and the exact margin is $1/130000-5/660000=1/8580000>4\cdot2^{-100}$. Thus the local estimate holds at the claimed $1/130000$ uniformly on the entire admitted width range.

### Uniform local comparison for the exact anchor

Let $s=s_K/2$ and $D_\diamond=u_\diamond-\mathbb E u_\diamond$. Each value $X=x$ corresponds, conditional on the diamond draw, to two consecutive $K$ values by the ceiling identity. After normalizing by $s_K$ their deviations from the mean differ from $(x-D_\diamond)/s$ by at most $3/s_K$, since the public center rounds down by less than one. With $\widehat\sigma=b^2/A_*$ for the width below, the local bound already established gives
\[
 \left|\widehat\sigma\Pr[X=x]
 -\frac{\widehat\sigma}{s}\,
      \mathbb E\varphi\big((x-D_\diamond)/s\big)\right|
 \le \frac{\widehat\sigma}{s}\left(\frac1{130000}+\frac3{s_K}\right).
\]
Here $|\varphi'|\le1$ by its derivative $-z\varphi(z)$ and $\varphi(0)<2/5$.

Replace $D_\diamond/s$ by a normal of the same variance. Let $a=1/19$, which bounds its absolute uniform support since $G_\diamond/g<53/4$ and $s_K/g>257$. Its variance is at most $a^2/3$. A uniform interval of $m=G_\diamond$ integers has variance $(m^2-1)/12$ and centered fourth moment $(m^2-1)(3m^2-7)/240$ by summing the corresponding powers; their scaled fourth-moment difference from the Gaussian is $(m^4-1)/(120s^4)\le(2/15)a^4$. Adding an independent centered unit jitter and applying convexity bounds the uniform sixth moment by $a^6/7$ after scaling, and the Gaussian sixth moment is at most $5a^6/9$. The fourth and sixth derivatives of the standard normal density have supremum at most $6/5$ and $6$, by taking absolute Gaussian Fourier integrals and integrating by parts. In the degree-five Taylor expansion all odd moments vanish and the variances match. Thus the convolution error is at most $a^4/150+11a^6/1890$.

The convolution with the replacement normal equals $(s/\widetilde\sigma)\varphi(x/\widetilde\sigma)$ by completing the square in the Gaussian integral, where $\widetilde\sigma^2=s^2+(G_\diamond^2-1)/12$. The exact width expression gives $\widetilde\sigma^2=\sigma_F^2-(N+A+6)/48$. Here $b=\lceil\sqrt{A_*\sigma_F}\rceil>2^{35}$ since $A_*\sigma_F>(25/16)125g$ and $g\ge2^{64}$. The rounding gives $\widehat\sigma/\sigma_F<1+2^{-33}$, since its ratio is at most $(1+1/(b-1))^2$. All terms in the full width sum $M$ have squared multipliers at least one, with the diamond counted four times, so $M\ge N+A+6$. Therefore $(\sigma_F/\widetilde\sigma)^2\le(1-g^{-2})^{-1}\le 1+2g^{-2}$. Since $(1+g^{-2})^2\ge1+2g^{-2}$ and $g\ge2^{64}$, the ratio is at most $1+2^{-128}<1+2^{-64}$. Consequently $\widehat\sigma/\widetilde\sigma<1+2^{-32}$ and $\widehat\sigma/s<1001/1000$ by $s_K>(1999/1000)\sigma_F$. To compare the scaled densities, the derivative of $r\varphi(rz)$ in $r$ is $(1-r^2z^2)\varphi(rz)$ of absolute value below one, using $z^2e^{-z^2/2}\le2/e$. Together these bounds give uniformly in $x$
\[
 \left|\widehat\sigma\Pr[X=x]-\varphi(x/\widehat\sigma)\right|
 \le\frac{1001}{1000}\left(\frac1{130000}
           +\frac3{257g}+(1/19)^4/150+(11/1890)(1/19)^6\right)+2^{-32}
 <\frac1{125000}.
\] The final strict inequality can be checked at the worst width $g=2^{64}$: the difference of the right-hand cap and its displayed upper estimate is $935047202146593730567641684127/3763728026741301671750365347840000000>0$.

By the preceding positive-part comparison, the unrounded location in deviation \(\sigma\le\widehat\sigma\) has an error at most \(1/24000\). Scaling to \(\widehat\sigma\) multiplies the error by \(\sigma/\widehat\sigma\le1\) and decreases the Gaussian tail relative to that reference, by coupling with the same standard normal. Rounding contributes at most \(3/(2\widehat\sigma)\le3/2^{65}\) since \(\widehat\sigma\ge\sigma_F>g\ge2^{64}\). The combined error is below \(1/23999\) since \(1/23999-1/24000=1/(23999\cdot24000)>3/2^{65}\).

### Seven-segment staggered anchor schedule and ordinary tail

Use \(A_*=25/16\), \(b=\lceil\sqrt{A_*\sigma_F}\rceil\), and \(U=V=256333/100000\). The signed centers through \(t_A=\lfloor Ub/2\rfloor\) are \(C_i=2bi+(i-1)1_{i\ {\rm odd}}\) and \(-C_i\), the same staggered centers as for the increments. Above \(t_A\) use \(C_i=2bi\) and its negative. Emit center zero once and continue in signed ordinal order \(2i,2i+1\). Compare distinct-center midpoints only among the staggered prefix. The search retains centers whose radius-\((656333/400000)b+2\) cells can meet \([-B,B]\); the centers partition the entire actual search interval into covered gaps at the final radius. The bound \(b^2<205g\) follows from \(\sigma_F/g<130\), \(g\ge2^{64}\) and the ceiling. Thus \(2\le b\le B\) and \(4B+8b<q\) from \(B<2^{169}\), \(g<2^{100}\) and \(q>2^{253}\). At the transition the gap is at least \(2b-t_A\ge(2-U/2)b>0\).

Through ordinal \(bu\) insert babies through \(bh(u)\), preferring babies at ties. Let \(h\) be the continuous piecewise linear function through \((0,0),(20973/50000,6853/20000),(71419/100000,397073/500000),(102927/125000,397073/500000),(24567/25000,397073/500000),(137607/100000,2479/2500),(120057/50000,1101819/800000),(256333/100000,656333/400000)\). At \(U=256333/100000\) add two final baby indices and fix the radius thereafter. Here \(h(U)=656333/400000=1+U/4\). The largest staggered gap is at most \(2b+t_A+2\), including the transition to the regular tail; the final radius is at least half that gap. The unchanged exact sign-class comparison and integer verification apply to each candidate. There are four staggered giant streams and two regular tail streams.

### Bound on anchor prefix survival

Fix \(0\le u\le U=V=256333/100000\) and the current baby radius \(bh\), and put \(t=\max(0,\lfloor(bu-8)/2\rfloor)\). When \(t>0\), the largest signed ordinal through \(t\) is \(2t+1\le bu-7\), so both signs have arrived. Use only complete gaps between \(C_k\) and \(C_{k+1}\) for \(0\le k<t\) and their reflections. When \(t=0\) take the list of gaps to be empty. For a selected positive gap let \(d=2k+1,\ \xi=d/b,\ \eta=(x-bd)/b\). In particular \(\xi\le u\). Set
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
respectively. This equality is for the ideal real sets. Below we compare the actual covered integers to the ideal union, including empty actual midpoint intervals. After \(U\), the fixed radius \(h=656333/400000>1\) gives full ordinary coverage once the two ordinary centers of each tail gap are present.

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
Since each integral on the right averages over an interval of length \(4/b\), any point there has distance at most \(4/b\) from either sample. The absolute difference from \(f_+(x_j)+f_-(y_j)\) is therefore at most \(56/b\). The common normalization for the discrete sum is \(2A_*/b\), from both signs, a factor \(b\) converting normalized covered length to integer length, and division by \(\widehat\sigma=b^2/A_*\). As \(p\le Vb/4\), the normalized mesh error is at most \((2A_*/b)(Vb/4)(56/b)<145/b\).

These pairs cover \([0,4p/b]\), with \(4p/b\ge2t/b-2/b\ge u-12/b\) and \(4p/b\le u\). This includes empty meshes by the same inequality. On the omitted interval the averaged density-weighted length is at most \((7/2)(2/5)\), so the contribution after scaling by \(A_*\) is below \(27/b\). The full averaged integral scaled by \(A_*\) equals \(F(u)-J(u,h)\), because the average of the two complete lengths is two. No ordinary-tail gaps enter these prefix estimates. Removing the duplicate at zero costs below \(1/b\). With the separate \(145/b\) gap-perturbation bound, the finite loss is below \(345/b\).

Let \(K(u)\) contain the integers counted in the actual clipped coverage union of the selected half-open gaps and their reflections, with the possible duplicate zero removed. In each selected gap the two ordinary endpoint bands use a baby index within the attained radius and one of the attained giant centers. The midpoint part uses the explicit attained pairs above. Thus every member of \(K(u)\) guarantees a hit by this prefix. Extra comparisons are unnecessary for this bound.

Every positive-side member of \(K(u)\) lies between \(C_0=0\) and \(C_t\). For \(t>0\), \(C_t\le2bt+t\le ub^2+ub/2\le ub^2+(3/2)b\). Reflection gives the negative endpoints, and for \(t=0\) the set is empty. In particular \(|K(u)|\le2ub^2+8b+1\). Apply the local probability comparison only to these finitely many certified integers. The Gaussian sum over \(K(u)\) was bounded below by \(F(u)-J(u,h)-345/b\) in the gap and mesh estimates. Since the per-integer local error is at most \(1/(125000\widehat\sigma)\), with \(\widehat\sigma=b^2/A_*\), their total error is at most \(\Delta_{\rm loc}(u)=A_*(2u+8/b+1/b^2)/125000\). It follows that the probability of no hit is at most \(S(u,h(u))+\Delta_{\rm loc}(u)+345/b\).

The seven baby slopes lie between zero and \(13/8\). The endpoint term in the derivative of \(J\) is bounded by \(2A_*(2/5)(1+U/4)\), while \(|F'|\le2A_*(2/5)\) and the integrand variation in \(J\) is bounded by \(1/4+13/8\) against mass at most one. Their sum is below \(11/2\), including one-sided limits. The positive parts are Lipschitz, so these bounds also give a global Lipschitz bound across all knots. The slope of \(\Delta_{\rm loc}\) is below \(1/2\), since it equals \(2A_*\) divided by the displayed local-error denominator. A noninitial candidate at time \(u\) has all prior insertions through \((u-2/b)_+\), apart from the zero-time initialization, so this changes survival by at most \(12/b\). Each full giant or baby mesh interval on any of the seven segments contributes at most six times its width in \(u\) to the discrepancy between the sampled count and the density times the integral. This follows by fixing the interval's constant candidate density and using the Lipschitz bound six for \(S+\Delta_{\rm loc}\). The flat segment has zero baby density. There are at most twenty-eight partial endpoints across the two meshes, contributing below twenty-nine since \(S+\Delta_{\rm loc}<1+1/2500\). Summing the full interval widths for both meshes bounds the total mesh cost by \(12U+29<65\). The finite loss per candidate including lag is below \(360/b\); with at most \((19/4)b+4\) main candidates plus the two final babies the total allowance is below 1800.

### Seven endpoint integrals for the staggered anchor

Set \(A=A_*=25/16,\ z=Au,\ c=1-u/4-h(u)\). Write \(E(z)=e^{-z^2/2}\), \(P(z)=\int_0^z E(x)\,dx\), \(p_*=\varphi(0)\), \(G_0=zP+E\), and \(G_1=((z^2-1)P+zE)/2\). Differentiation gives \(G'_0=P,\ G'_1=zP\). On the seven segments, the intercept and slope of \(c=c_0+c_1u\) are
\[
(1,\frac{-89503}{83892}),\quad(\frac{19156263883}{14736500000},\frac{-1050357}{589460}),\quad(\frac{102927}{500000},\frac{-1}{4}),\quad(\frac{102927}{500000},\frac{-1}{4}),\quad(\frac{1527861121}{2185500000},\frac{-197201}{262260}),\quad(\frac{14381991071}{27335200000},\frac{-513553}{820056}),\quad(\frac{2819663}{800000},\frac{-15}{8}).\]
Thus \(c\ge0\) on the first three, and \(c\le0\le c+u/2\) on the last four, by checking both endpoints of each affine segment. The first three use both positive parts throughout. The last four retain the positive part \(c+\xi/2\) for \(\xi\ge -2c\). Put \(l=-2Ac\) there, with \(0\le l\le z\). Integration of the Gaussian in \(J\), using \(E'=-zE\), gives
\[
 (S-1)/p_*=
 \begin{cases}
 (-2+2c)P(z)+(1-E(z))/(2A),&c\ge0,\\
 (-2+c)P(z)+(lP(l)+E(l)-E(z))/(2A),&c\le0.
 \end{cases}
\]
An antiderivative for the first line is \((-2+2c_0)G_0(z)/A+2c_1G_1(z)/A^2+u/(2A)-P(z)/(2A^2)\). For the second it is \((-2+c_0)G_0(z)/A+c_1G_1(z)/A^2-(G_1(l)+P(l))/(4A^2c_1)-P(z)/(2A^2)\) since \(l'=-2Ac_1>0\).

Let \(I_i\) be the endpoint difference on segment \(i=0,\ldots,6\), with baby slope \(a_i\). The normal main count per \(b\) is \(U+h(U)+p_*\sum_i(1+a_i)I_i\). With the final radius fixed, the tail contributes at most \(b(\mathbb E(|Z|-AU)_++1/64500)/A+6\) for standard normal \(Z\): its nearest signed ordinal is at most \(|x|/b+3\), so use \((|x|/b-Ub)_++4\) and the uniform positive-part comparison including the rounding allowance. Using \(\sigma_F\le b^2/A\) only increases that positive part. Integration by parts makes the combined normal coefficient of \(b\) equal to \(656333/400000+p_*H\) where \(H=\sum_i(1+a_i)I_i+2G_0(AU)/A\).

For the checked evaluation put \(T_m(y)=\sum_{j=0}^m(-y)^j/((2j+1)j!)\). The exact Horner recurrence for this sum has \(z_m=1\) and \(z_j=1-y(2j+1)z_{j+1}/((j+1)(2j+3))\). By the signed Taylor remainder integrated over \([0,x]\), \(xT_m(x^2/2)\) bounds \(P(x)\) from above for even \(m\) and from below for odd \(m\).

For the larger arguments let \(C_m(x)\) designate \(1/(x+R_1)\) obtained by substituting \(R_{m+1}=0\) and \(R_j=j/(x+R_{j+1})\) for \(j=m,\ldots,1\). The normalized normal-tail integral equals \(C(x)=I_0\) for \(I_j=\int_0^\infty t^j e^{-xt-t^2/2}\,dt\). Integration of the derivatives of \(t^j e^{-xt-t^2/2}\) gives \(xI_0+I_1=1\) and \(j I_{j-1}=x I_j+I_{j+1}\) for \(j\ge1\). Its positive ratios \(R_j=I_j/I_{j-1}\) therefore obey the same recurrence with a positive last remainder. Each update reverses the inequality. Hence \(C_m\ge C\) for even \(m\) and \(C_m\le C\) for odd \(m\). Since \(P(x)=\sqrt{\pi/2}-E(x)C(x)\) by substituting \(z=x+t\) in the Gaussian tail, these give lower and upper bounds for \(P\), respectively.

On substituting \(G_0=xP+E,\ G_1=((x^2-1)P+xE)/2\) in the displayed antiderivatives, collect terms with the same \(x\). This gives \(H=\frac{808781}{1562500}+\sum_i(c_iE(x_i)+d_iP(x_i))\), where the constant is the sum of the \(u/(2A)\) increments over the first three segments. At \(x=0\) the \(P,G_1\) terms vanish and there is no \(G_0\) contribution. The table gives every remaining \(x_i,c_i,d_i\).

For explicit collection, use two initially zero coefficient maps $e(x),p(x)$, keyed by the exact rational argument, and two updates. Adding $fG_0(x)$ increments $(e(x),p(x))$ by $(f,fx)$, and adding $fG_1(x)$ increments them by $(fx/2,f(x^2-1)/2)$. Adding $fP(x)$ increments $p(x)$ by $f$. For each segment compute $a_i=(h_{i+1}-h_i)/(u_{i+1}-u_i)$ and its displayed $c_0,c_1$. At each endpoint take $w=+(1+a_i)$ on the right or $w=-(1+a_i)$ on the left. Apply these updates:
- For the first three segments use $G_0(Au)$ with $f=w(-2+2c_0)/A$, $G_1(Au)$ with $f=2wc_1/A^2$, and $P(Au)$ with $f=-w/(2A^2)$. Add $wu/(2A)$ to the constant.
- For the last four segments use $G_0(Au)$ with $f=w(-2+c_0)/A$, $G_1(Au)$ with $f=wc_1/A^2$, and $P(Au)$ with $f=-w/(2A^2)$. At $l=-2A(c_0+c_1u)$ add both $G_1(l)$ and $P(l)$ with $f=-w/(4A^2c_1)$.
- Finally use $G_0(AU)$ with $f=2/A$ for the tail. Drop $P(0)=0$; its $E(0)$ coefficient is zero. Sort the remaining rational arguments in increasing order. The resulting maps are exactly $(c_i,d_i)$ in the table, with coinciding arguments combined before applying any inequality.

For a Taylor row define \(V_i=c_iE(x_i)+d_i x_i T_m(x_i^2/2)\). For a tail row define \(V_i=(c_i-d_i C_m(x_i))E(x_i)+d_i\sqrt{\pi/2}\). The tables choose the directed parity of \(m\) with the sign of \(d_i\), so \(c_iE(x_i)+d_iP(x_i)\le V_i\) in each row. The named rules check \(V_i\le t_i/10^9\) exactly by the displayed recursions and the protected exponential and positive square-root intervals.

```
i x_i c_i d_i approximation degree rule t_i
1 4977/40000 982728558/77031640625 160408720016583/1540632812500000 Taylor 2 I4 25580719
2 20973/32000 -80048934555020978483/284661852348703125000 -208593159371808747303088592107/191046816937899220500000000000 Taylor 5 C7 -894363329
3 134247/128000 -2721668651094429/253182912882500000 -697538351716561809963/32407412848960000000000 Taylor 5 C7 -25240159
4 71419/64000 137780112068577/3393194253906250 320778434701649700763/217164432250000000000 Taylor 8 I4 1383497694
5 102927/80000 102927/1562500 16993967329/125000000000 Taylor 8 P1 165403876
6 24567/16000 169596847656763/447788460937500 10838097215647089863/21493846125000000000 Taylor 10 I3 669702625
7 137607/64000 -22588948895930333213/322272936130500000000 -7528293386014836119323873/61876403737056000000000000 Taylor 13 C5 -154623221
8 782047/256000 200214198611/1604853125000 173354981349136717/410842400000000000 CF 5 P1 528819145
9 120057/32000 -6478791411812141/8756404207500000 -2817452930188718636111/840614803920000000000 CF 4 P1 -4200591735
10 256333/64000 9114051/100000000 5805544034983/6400000000000 CF 3 I3 1136861135
```

Thus \(H\le \frac{808781}{1562500}+\sum_i t_i/10^9=\frac{-84733341}{100000000}<0\). The reference normal density at zero satisfies \(p_*>398941/10^6\) by \(\pi<314160/10^5\), using Machin’s formula with the degree-nine upper sum at \(1/5\) and degree-three lower sum at \(1/239\). The local term is \(A\sum_i(1+a_i)(u_{i+1}^2-u_i^2)/125000=\frac{209143439473}{1600000000000000}\). The remaining local terms cost less than \(10^{-8}\) since \(b>2^{24}\) and \(U+h(U)<9/2\). The positive-part tail error contributes \(16/(25\cdot64500)\). Including the width rounding \(b\le(5/4)\sqrt{\sigma_F}+1\), the normalized coefficient is bounded by
\[
 \frac54\left(\frac{656333}{400000} + \frac{398941}{10^6}\left(\frac{-84733341}{100000000}\right)
 + \frac{209143439473}{1600000000000000} + \frac1{10^8} + \frac{16}{25\cdot64500}\right)
 = \frac{268926219341249633}{165120000000000000} < \frac{162867139}{100000000} .
\]
The mesh, fixed tail and ceiling allowances remain below 2000 candidates by the finite inequalities above and \(U+h(U)<9/2\). The expected anchor count is at most \((162867139/100000000)\sqrt{\sigma_F}+2000\).

### The increments and rare paths

The two primary increments are each uniform on $G$ consecutive integers in $[-A,A]$, $A=G/2$, by independent tag draws and selection using only the first-group tests, independently of the box. Let
\[
 U=86617/100000,\quad b=\lfloor\sqrt{A/U}\rfloor>2^{24},\quad
 T=\lceil Ub/2\rceil+4,\quad h_0=3U/4=259851/400000 .
\]
Then $Ub^2\le A<U(b+1)^2$ and $b^2\le A/U=(\kappa/(2U))g<8g$, since $\kappa=13230217/1000000$ and $U=86617/100000$. Use babies $iP$ up to integer radius $b+\lceil T/2\rceil+3$. Giant centers are the two signs of
\[
 C_i=2bi+(i-1)1_{i\ {\rm odd}}\quad(0\le i\le T).
\]
Emit center zero once at ordinal zero and leave ordinal one empty. For $i\ge1$ emit positive center $C_i$ at ordinal $2i$ and negative center $-C_i$ at ordinal $2i+1$. Empty ordinals affect the time index only. Compare each new giant with the babies and with all earlier distinct giant centers. A true giant pair gives $(C+C')/2$, since all centers are even. A true baby pair gives one of $C\pm i$. Verify the exact value as below. At normalized time $u\le U$ insert all giants through ordinal $bu$ and babies through index $3bu/4$, with babies first at ties. Then insert the remaining giants and add babies in increasing order through the radius. The center $C_T\ge 2bT>U(b+1)^2$ reaches past the support. The largest gap is at most $2b+T$, and the terminal radius exceeds half this gap. Thus all targets are covered.

### Certified midpoint cells

Fix $0\le t\le Ub/2$ such that both signs of centers through index $t$ are present. For $0\le k<t$, set $d=2k+1$, so $1\le d\le2t-1$. For integer $r$ in
\[
 (d-t+1)/2\le r\le(t-1)/2
\]
the target $x=bd+r$ is the midpoint of two distinct centers. For $r\ge0$ let $i=2r+1$, an odd index at most $t$. If $i\le d$, take $C_i,C_{d-i}$; the second index is even and at most $t$ by the lower bound on $r$. If $i>d$, take $C_i,-C_{i-d}$, with the second index even and at most $t$. For $r<0$ put $i=1-2r$ and take $C_{d+i},-C_i$, whose indices are within range by the lower bound on $r$. Substitution gives $bd+r$ in all cases. Same-sign pairs have different parities, and opposite-sign pairs have distinct centers. Reflecting gives the negative targets. For $t\le Ub/2$ one has $|r|\le t/2<b/2$, so distinct $d$ or sign never duplicate a certified target.

The two distances $x-C_k,C_{k+1}-x$ are $(b+r,b+k-r)$ for even $k$ and $(b+r-(k-1),b-r)$ for odd $k$, by substituting the center formula. The certified range is $k+1-t/2\le r\le(t-1)/2$. For even $k$ the distances are at least $b+1-t/2$ and $b-(t-1)/2$. For odd $k$ they are at least $b+2-t/2$ and $b-(t-1)/2$. Thus the target lies in this selected actual gap and is at least $b-t/2$ from every giant center. Reflection reverses the distances. Throughout the main schedule $b-t/2\ge b(1-U/4)>3Ub/4$ since $U<1$. Thus these targets never overlap the ordinary cells at the main-prefix radius.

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
is centered at $\xi/4$ and has length $(U-\xi)/2$. It is inside both ideal gaps. On it $D_s\ge1-U/4>h_0$. Since $t_0\ge Ub/2-5$, the certified bounds for $r$ remove at most $3/b$ at each end of $I_\xi$, and the integer endpoints remove at most another $1/b$ at each end. All integer points of the shortened interval have certified hits. For $k<t_0$ this also covers an empty shortened interval. For $k\ge t_0$, certify no midpoint targets. Here $d=2k+1\ge 2t_0+1\ge Ub-9$, so the entire ideal interval has length at most $9/(2b)<8/b$ and can be discarded within the same $8/b$ loss allowance.

The integral of $(D_s-h_0)_+$ over the whole ideal gap is $(1+s\xi/4-h_0)^2$ by two equal triangular integrals. Its integral on $I_\xi$ is $(U-\xi)(1+s\xi/4-h_0)/2-(U-\xi)^2/16$, by the integral of the absolute distance from the center. Put
\[
 f_s(\xi)=(1+s\xi/4-h_0)^2
        -(U-\xi)(1+s\xi/4-h_0)/2+(U-\xi)^2/16 .
\]
The sum of the remaining actual distances above radius $h_0b$, in integer log units over one gap with $\xi\le U$, is at most $b^2f_s(\xi)+64b$. For the error, the endpoints move by at most two units before normalization and the distance to either endpoint changes by at most two on the shared domain. Gap length is at most $3b$ and distance at most $2b$. Replacing the whole-gap ideal integral costs at most $6b+8b$. In the excluded midpoint interval, clipping and integer endpoint selection lose at most eight units of length, each with integrand at most $2b$, and the distance perturbation costs at most $6b$. Each integer sum differs from its integral by at most $3b+2$ on either the gap or the clipped interval, by integrating the one-Lipschitz distance on the unit intervals. Their combined error is below $64b$. Every gap with $C_k\le A$ has $k<Ub/2+2$, so at most three gaps lie beyond $\xi=U$. Bound each of those whole-gap sums by $6b^2+6b$.

The polynomials $f_s$ have absolute derivative below two and lie between zero and two on $[0,U]$, directly from the formula and $16/25<h_0<13/20$. Consecutive pairs of gaps have one of each sign and mesh length $4/b$ in $\xi$. Replace their sums by $(b/2)$ times the integral of $(f_++f_-)/2$. On a mesh interval each sampled point is within $4/b$, so each pair contributes error at most $16/b$. There are fewer than $b/4+1$ complete pairs, and the possible incomplete endpoints contribute at most eight more. The grid reaches past $A$ and contains every gap with $\xi\le U$ except possibly the last. An omitted gap can be included in the upper bound since $f_s\ge0$. Sum both signs of $x$ and divide by $G\ge2Ub^2$. The $64b$ errors contribute less than 38, the extra gaps less than 22, and the mesh error and integer rounding less than 18. In particular the terminal expected baby count is at most
\[
 \frac b{2U}\int_0^U \frac{f_+(\xi)+f_-(\xi)}2\,d\xi+128
 =b\left(\frac{(1-h_0)^2}2-\frac{(1-h_0)U}8+\frac{U^2}{48}\right)+128 .
\]
For the equality, the mean of the initial squares is $(1-h_0)^2+\xi^2/16$ and the mean of their subtractions is $(U-\xi)(1-h_0)/2-(U-\xi)^2/16$.

The main and terminal coefficients of $b$ sum to $I=1/2+7U/8-11U^2/96=1125055248421/960000000000$. Including the terminal giants and the finite allowances gives at most $bI+512$ candidates. Direct squaring yields
\[
 U(125921837/100000000)^2-I^2=77291594014394179/4608000000000000000000000>0 .
\]
Since $b\le\sqrt{A/U}$, the expected count is at most $(125921837/100000000)\sqrt{G/2}+512$ for each primary increment. The two expectations add to the anchor expectation by marginal uniformity.


For the secondary branch use the original equally spaced shifted grids, with $r_s=1,b=\lceil\sqrt{G/2}\rceil$ for both increments and $r_s=61/50,b=\lceil\sqrt{(61/50)\sigma_F}\rceil$ for its anchor. Any of these three shifted traversals uses fewer than $16B$ entries, so the secondary branch contributes less than one entry in expectation by $B<2^{169}$, $q>2^{253}$ and event probability at most $3/q$. The primary midpoint width satisfies $b^2\le G/(2U)<8g$. For the secondary widths $b^2<190g$ follows from $(\sqrt{183g}+1)^2<190g$, $\sigma_F/g<150$, $A_*=61/50$ and $g\ge2^{55}$. Thus one always has $2\le b\le B$. Counting the 2000 anchor allowance, two allowances of 512 and the secondary contribution gives an additive bound 3100. The expected projected candidates, summed over both ordinary branches, are at most $C_A\sqrt{\sigma_F}+(125921837/50000000)\sqrt{G/2}+3100$. The fixed-work accounting below keeps the larger allowance 4353. Early exact termination only discards candidates.

**Proposition 5.7(d).** The independent adaptive traversal below gives $O(\sqrt{\|T\|_\infty}+1)$ pointwise work for the actual log record. Its expected cost is included along with the concurrent projected streams. This gives $O(\sqrt g N_o^{1/4})$ expected group work. Prepare widths, shifts and fixed strides from the known bases before entering [full-search]. In the evaluation-point mode the prescription in n1 has at most $16\sqrt{j+1}$ group operations and a worst-case cost below $16\sqrt q+600$ target operations including final normalization. Its pointwise guarantee is the same since $j=\|T\|_\infty$ in that mode.

### Six-product candidate streams

In multiplicative notation let a stream consist of $X_j=X_0Z^j$ for a fixed stride $Z\ne1$. Form $C(T)=\prod_{r=0}^{11}(T-Z^{p^r})$, with $p$ the BN254 base prime. Its coefficients are in $\mathbb F_p$. Inversion permutes the roots because $p^6\equiv-1\bmod q$, so $C$ is reciprocal with leading and constant coefficients one. Both $Z$ and $Z^{-1}$ satisfy $C$, so the traces $X_j+X_j^{-1}$ satisfy its recurrence. In the fixed native power basis below, project a trace with coordinates $t_i$ to $\sum_{i=0}^{11}t_i a^i$ for private uniform 192-bit $a$. The scalar recurrence is
\[
 s_{j+12}=-s_j-c_6s_{j+6}-\sum_{i=1}^5c_i(s_{j+i}+s_{j+12-i}).
\]
It uses exactly six products per step. Retain each stream's twelve terms while other streams advance. In additive notation the shifted grids use $P,-2bP,2bP$. The staggered primary anchor and increment centers have even-index part $4bk$ and odd-index part $2b+(4b+2)k$. They use one baby stride $P$ and four giant strides of coefficients $\pm4b,\pm(4b+2)$. Their initial targets are the common center-zero target and the two offsets for the first odd centers. The primary anchor additionally uses the two ordinary tail strides $\pm2bP$ with their own starts. All stride coefficients are nonzero modulo $q$ from the bounded widths and $P\ne0$.

Retain all indices in each scalar bucket. For each baby–giant projected match test both bounded answers $c\pm i$ by actual exponentiation. For the primary anchor compare all distinct-center giant pairs in the staggered prefix. For each primary increment compare all its distinct giant centers through the shared giant table. Test each proposed pair midpoint by actual exponentiation. Their centers have the same parity, are distinct and differ by less than $q$. Thus exact trace agreement of distinct giant entries means they are inverses. Equal traces are equivalent to equality up to inversion because each group element and its inverse are the roots of the quadratic with that trace and constant one. A false projected collision cannot change the returned answer. A valid log is unique in the bounded range. The traversal stops at its first verified match, whether it is a baby–giant or a distinct-center giant match. Interleave the adaptive traversal between individual comparison attempts.

The generic-group experiment uses the same schedule with exact inversion-class names and generic scalar-multiplication checks. The ciphertext retains its original 104-bit seed and 104-bit masked message, 13 bytes each, and its native target slot of 384 bytes. Independently of this ciphertext, at the start of decryption draw a uniform private 192-bit integer $a$ for the projection, by reading 192 independent bits. This does not change the transcript of the generic encryption and extraction games. It adds no ciphertext data or field multiplication and each proposed match is still verified exactly, so the returned integer and failure behavior are independent of this decoder randomness.

Fix the ciphertext coins, witness, shift draws and all other decoder draws except $a$ and list the uninterrupted comparisons for each of at most sixteen traversal choices with branch tests removed. In the increment comparisons the verified anchor is the true log. The compared trace vectors are fixed under this conditioning. For unequal trace vectors their projected difference is a nonzero polynomial in $a$ of degree at most eleven, with at most eleven roots among the $2^{192}$ distinct field values. Each secondary grid uses at most $b+1$ babies and $B/b+3$ giants. Its width obeys $b^2<300g$ by the secondary bounds above. Since $g\ge2^{55}$ and $B>g$, one has $2\le b\le B/8$ and $B>24$. Thus $(b+1)(B/b+3)=B+B/b+3b+3<2B$ ordinary comparisons per grid, or fewer than $6B$ across a secondary triple. A primary increment has fewer than $2b$ baby candidates and fewer than $2b$ giant candidates, by the explicit terminal radius and ordinal limit. All its baby–giant and giant–giant pairs together number at most $8b^2<64g<B$. A staggered anchor has at most $2b$ baby entries and $B/b+10$ giant entries, with $B/b^2>50$ by $b^2<205g$ and the definition of $B$. Thus its ordinary pairs are below $16B$. Its midpoint comparisons use only the staggered prefix of $2\lfloor Ub/2\rfloor+1<3b$ ordinals, for at most $9b^2<B$ pairs. A primary triple therefore uses fewer than $17B+2B=19B$ comparisons. Together the two branch bounds give fewer than $20B$ for any uninterrupted ordinary traversal. Count each pair only once. Early termination only discards comparisons and a false collision cannot affect the next primary candidate. The expected number of false comparisons is below $16\cdot20B\cdot11/2^{192}<1/4$ since $B=B_{\rm search}<2^{169}$ by I4. The bit draws give distinct elements because $2^{192}<p$. These bounds give the integer uniqueness range also used by exact verification.

### Adaptive pointwise traversal

For centered target $Q=xP$, cache $-P$ once per log by the fixed $p^6$ map, charged in the fixed inventory. Each action is suspendible with its current registers, indices and trie. Within stage $j$, the adaptive action inventory is:

| Count | Action |
|---|---|
|1| Set $w=2^j$, open a fresh table generation, and assign the identity to the baby register and zero to its index. |
|$w$| Record each full key for $iP$, $0\le i<w$, with its index. |
|$w-1$| Between those records multiply the register by $P$ and advance its index. |
|3| Copy $P$, then the completed $wP$, then $-P$ into the registers starting the three doubling runs. |
|$3j$| Run $j$ separate doublings on each copied value to obtain $wP,w^2P,-wP$. |
|1| Multiply to form $Y=Q+w^2P$, setting its index $r=0$. |
|$2w+1$| At $r=0,\ldots,2w$ look up the full key of $Y$. On a hit the integer test checks $x=rw+i-w^2\in[-B,B]$ using the stored baby index $i$. |
|$2w$| Between lookups multiply $Y$ by the stored $-wP$ and increment $r$. |
|at most 2| On failure invalidate the generation and increment $j$. On success store $x$ and select the next unresolved log or terminate. |

Generation numbers, indices, range checks, lookups and assignments use no field products. A fixed-length key trie implements the exact records and lookups. Each listed multiplication or doubling uses one product. The total is at most $6w+3j+7\le8w+3j+8$. The tested integers cover $[-w^2,w^2]$ by quotient and remainder, and $2B+1<q$ gives uniqueness. For $j\ge0$, $3j+8\le8\cdot2^j$, so the action count summed through the first $w^2\ge|x|$ is below $32w\le64\sqrt{|x|+1}$. Use one global counter across the three logs, one initial slot and one after each million completed primary candidate or comparison units. Termination cancels any unused slots for that log. The number of primary units before the adaptive bound or earlier termination is at most the interval length times one plus the total actions. This gives the stated pointwise traversal bound. The fixed translations, shifts and strides occur before traversal. Each of the two in-line subtractions of $t_0\Psi$ uses at most $2\lceil\log_2(|t_0|+1)\rceil$ products and a fixed inverse map. Largest-component selection and recombination retain $O(\sqrt{\max_i|t_i|}+1)$ pointwise work.

**Charged implementation.** For the auxiliary computations use the native degree-twelve target field with a fixed public power basis. Such a basis is obtained by choosing a generator of the cyclic nonzero group and taking its powers through exponent eleven. The basis-change matrices and Frobenius matrices are fixed, so any one map costs at most 144 base-field products. For a product in this basis compute the ordinary product by 144 coefficient products and reduce its top eleven coefficients in descending order using at most twelve products each. Thus at most 276 products suffice; charge 300. The unchanged pairing and shared final-exponentiation tariff remains the protected amount. We additionally charge this full upper bound for the changed target-side accumulations and operations in the traversal, without obtaining a saving in any protected operation. Set $A=147946756881789318990833708069417712966$, so the native BN254 base prime is $p=q+A$. Direct multiplication gives
\[
 A^4-A^2+1=q\cdot21888242871839275213430563804664787404649310511694458087810267520700626816493.
\]
Multiplication by $A^2+1$ shows $p^6\equiv-1\bmod q$, so target inversion uses the corresponding fixed Frobenius matrix.

There are at most seventeen streams. For each, eleven fixed maps produce the twelve conjugate roots. Appending the monic linear factors uses at most $1+\cdots+12=78$ products. Eleven stride products generate the first twelve elements from the start. Form their traces with twelve inverse maps, then project with twelve base products per trace. With eleven base products for seed powers this is $17[300(78+11)+144(11+12)+144]+11=512663<520000$.

The scalar multiples are three center translations, two in-line multiples by $t_0$, at most two final key multiples, at most fourteen strides, three shift multiples, and at most eight powers for the odd-center offsets and tail starts. The verification of each of at most three true pairs and fewer than $1/4$ false pairs in expectation uses two multiples, so $32+2(3+1/4)<40$. Each uses at most $2\cdot254=508$ products by binary doubling and multiplication.

Outside multiples, streams and accumulations, use one product for each of the three center, three shift, two in-line and one final subtractions, and each of eight odd-center and tail initializations, after inversion when needed. Each finalized sum may use one extra product when starting from the identity or applying its sign. Reserve up to fourteen finalized sums, covering the four base and four full ordinary sums or the fallback sums. This is $3+3+2+1+8+14<400$. Negate signed source inputs before Miller evaluation. The additional accumulator reserve is one product per included pairing, at most 2404. Shared final exponentiation is charged by the protected pairing tariff.

Use at most one map per pairing output, two per finalized sum for conversion around final exponentiation, and one each for the ciphertext target and the returned key. Charge one inverse map per signed multiple, seventeen more for the subtractions and new initializations, fourteen for opposite strides, three stored adaptive inverses, and one extra map as slack. Each adaptive stage reuses a stored inverse. Stream maps were charged above. Thus $2404+28+2+40+17+14+3+1=2509<2536$ in expectation. Remaining table and equality operations consume no field products. The scalar denominators use their separate ledger. The resulting reserve is
\[
 520000+300(40\cdot508+400+2404)+144\cdot2536=7822384.
\]

The ordinary projected-candidate total is bounded by $C_A\sqrt{\sigma_F}+(125921837/50000000)\sqrt{G/2}+3100$, including the boundary and secondary allowances. The implementation retains the larger additive allowance 4353 in I3. Adaptive termination can only decrease the counts.

The rare fallback contributes less than two expected scalar products beyond its two pairing tariffs: $300(9/q^2)(16\sqrt q+600)<1$, and a denominator inversion and field preparations costing at most $1000$ products contribute $1000(9/q^2)<1$. The 14-sum and one extra map allowances also cover its target conversions. Let $N_p$ count all scheduled ordinary projected candidates, including the secondary branch, and $F_p$ count their comparison attempts, with at most three true attempts and fewer than $1/4$ false attempts in expectation as above. The global counter gives at most $1+\lfloor(N_p+F_p)/10^6\rfloor$ adaptive slots. This is at most $1+N_p/10^6+F_p$, allowing all comparison attempts and the initial slot separately. At up to 600 base products per slot the terms independent of the candidate count cost at most $600(1+\mathbb EF_p)<3000<10000$. All stage initializations, advances, doublings, table actions and the first slot are included in this count. The three fixed inverse maps were accounted for separately in the displayed map ledger. The term proportional to $N_p$ costs at most $600/10^6$ products per primary candidate, or $1/10000$ of their fixed six-product cost. Including the prior additive candidate allowance 4353, the total fixed charge is bounded by $1310000$ six-product units, as $6(1310000-(10001/10000)4353)>7832386$. No change to the protected six-product tariff is needed, since the changed primary progression explicitly uses exactly six products per update. Actual searches use integer index checks and exact exponentiation to verify any projected match.

Put $A=C_A\sqrt{\sigma_F}+(125921837/50000000)\sqrt{G/2}$. The preceding ordinary schedules give $\mathbb E N_p\le A+4353$. Thus the complete search work is at most
\[
 6(10001/10000)\mathbb E N_p+7832386
 <6((10001/10000)A+1310000)
 \le6(37/20)\sqrt{\mathrm{search\_spread}} .
\]
The first bound charges all fixed products, comparisons, replays and adaptive actions. The last uses the squared work term in the spread.

## Amendment n

Use $n=kd_R+\mathrm{form\_pad}$. With $d_R=1$ the padding guard gives $k=n-1$ and $\mathrm{form\_pad}=1$. Place $v_0$ in slot zero and the matrix coefficients in slots $1$ through $n-1$ in row and coefficient order. Encryption and decryption use this order and the same degree-two Frobenius representatives specified in C5. The kernel is exactly $v_0=0$ and $A\hat v=0$. For any fixed witness variant, the uniform independent column zero makes the coefficient matrix slots uniform, with homogeneous slot one and all $n-1$ coefficient slots uniform. The costed coefficient instance and its Euclidean packing are preserved.

## Amendment msis_bound

Set $\mathrm{msis\_bound}=\mathrm{beta\_sis}=B_{\rm E}$. An infinity-short multiple of $v\ne0$ is an integer $x\equiv a v\bmod q$, $a\ne0$, with $0<\|x\|_\infty\le\beta$. For the amended Euclidean problem, a short multiple instead means such a congruence with $0<\|x\|_2\le B_{\rm E}$. Preserve the original infinity theorem as a separate assertion.

The infinity estimate from I6 at the charged cutoff concerns the equal-width reference box. The two named raw-heavy conclusions for the emitted mixed-width sampler and the statements for actual good marks are established below directly.

### Scalar bound for a homogeneous-zero direction

Put $\gamma=2856513/500000000$ and $c_*=\frac{75584555571}{1000000000000}$. For every nonzero row $v$ with homogeneous coordinate zero, the actual shifted sampler satisfies $\operatorname{gp}(v)\le c_*/g$. A row that does not annihilate a shift has mass at most $1/q<\gamma/g<c_*/g$. The first strict comparison follows from $g<2^{100}$, $q>2^{253}$ and the displayed positive $\gamma>1/1000$. If a row using a tag coordinate annihilates the shifts, conditioning on all other unshifted draws bounds its mass by $1/G\le c_*/g$. For all other rows consider a mass strictly above $c_*/g$, the bound to prove. We may analyze the unshifted draws.

For any two nonzero coordinates, condition on all others at a choice attaining a two-coordinate fiber of mass above $c_*/g$. The two independent coordinate lengths $w_i,w_j$ are each at least $g$ and at most $G_{\rm pad}$. The fiber has more than $c_* w_iw_j/g$ points in its rectangle. Any determinant of two displacements vanishes modulo $q$, and has magnitude at most $2G_{\rm pad}^2<q$ by $g<2^{100}$ and the admitted width multiplier. Hence its points lie on an integer line. A nonzero displacement has both components nonzero since both field coefficients are nonzero and point differences are smaller than $q$. Their primitive step is still a modular relation because the divisor is smaller than $q$. Let $m_i$ be the absolute step in coordinate $i$. The point-count lower bound and interval length then give
\[
 m_i(c_* w_iw_j/g-1)< w_i-1.
\]
Using $w_j\ge g$ and $w_i\ge2^{64}$, the displayed strict check $14(c_* 2^{64}-1)>2^{64}-1$ and its positive slope imply $m_i\le 13$. The same holds for $m_j$. Thus every nonzero coefficient ratio admits a reduced signed fraction with numerator and positive denominator at most 13 in magnitude.

Every subset of the nonzero coordinates has unshifted guessing probability above $c_*/g$. Indeed the full sum is a convolution of that subset's share and the independent complementary share, and convolution cannot increase the largest atom of the subset. We prove by induction on the size of the subset that its field line has a primitive integral representative of maximum magnitude at most 13. For one coordinate use the unit representative. In the induction, let $x$ be the previous representative. Choose a nonzero old coordinate $i$. For the added coordinate $j$, the two-coordinate spacing result supplies a reduced fraction $p/r$ for the field ratio $v_j/v_i$, with $|p|,r\le 13$ and $r>0$. Multiplying every old entry by $r$ and using $p x_i$ as the new entry gives a representative of the full enlarged field line. Divide its integer gcd to make it primitive. All entries before this division are of magnitude at most $13^2<q$, so this gcd is invertible modulo $q$ and the line is preserved. Every resulting magnitude is at most $13^2$.

Let $M$ be their largest absolute magnitude and select a coordinate attaining it. For these bounded integers the entire sum's span is at most $(N+A+3)13^2G_{\rm pad}<q$, by $g<2^{100}$ and the fixed width multipliers. After reflecting signs and translating, an output modulo $q$ therefore specifies at most one integer target. A necessary condition is that the other coordinates' weighted sum hit its specified residue modulo $M$, because the largest coefficient contributes zero modulo $M$. For an independent draw on $w_i$ consecutive integers, its reduction modulo $M$ has total variation from uniform at most $M/w_i$, since residue class counts differ by at most one. Replace each of the other residues by an independent uniform residue. Their weighted sum modulo $M$ is then uniform, since the coefficients together with $M$ have gcd one and therefore the associated linear map of finite abelian groups is surjective. A telescoping replacement of the independent draws, or coupling each residue and taking a union bound, changes that residue probability by at most $(N+A+3)M/g$. Conditional on the other draws, if the residue condition holds, the largest-coefficient coordinate has at most one legal value and hits it with probability at most $1/g$. This proves the upper bound
\[
 \frac{1/M +(N+A+3)M/g}{g} .
\]
If $M\ge 14$ then this is strictly below $c_*/g$, by the explicit positive margin
\[
 c_*-\frac1{14}-\frac{(N+A+3)13^2}{2^{64}}=\frac{131018220330284875154129387}{31525197391593472000000000000} >0 .
\]
This contradicts the lower bound for the subset, so $M\le 13$. The induction gives a primitive integer representative of the original whole homogeneous-zero direction with every magnitude at most 13. In particular all of its nonzero entries survive modulo $p_0$.

### Divisor counts for sparse Cauchy equations

Under the concentration proof's premise of mass above $c_*/g$, the primitive coefficient magnitudes are integers between 1 and 13. For an integer $d\ge2$, suppose $k$ supported coefficients are divisible by $d$ and select them. The full integer span is at most $13(N+A+3)G_{\rm pad}<q$, so a specified field output has at most one integer representative in the sum's range. Its complement must supply a specified residue modulo $d$. Replacing the complement coordinate residues by independent uniforms changes that probability by at most $(N+A+3)d/g$. The ideal weighted residue is uniform because the complement coefficients together with $d$ have gcd one by primitivity. Conditional on a complement satisfying the residue, divide the selected coefficients and target by $d$, then reflect signs. Its positive weighted fiber is an antichain, and the product-of-chains argument below bounds its mass by the largest atom of the unweighted selected boxes. The unequal-width comparison is as follows. Write $w_i\ge g$ for the selected integer widths. To bound the unweighted sum at an integer, condition on the sum of all draws except draw one. The latter hits with probability $1/w_1$ if that sum is in the relevant $w_1$ consecutive integers, and zero otherwise. Jitter the other draws by independent uniform $[0,1]$ variables. The event implies that their continuous sum lies in an interval of length at most $w_1+k$. Its centered density is even and nonincreasing away from zero: this holds for one interval, and convolution by another interval has derivative proportional to the difference of its two displaced endpoint densities, which is nonpositive on the positive half. The maximum density is at most $1/g$ by conditioning on all but one continuous draw. Recenter the interval by unimodality and shorten it to length $w_1$, at cost at most $k/g$ in probability. The recentered probability divided by $w_1$ is the density at zero of the sum of all $k$ continuous boxes with their actual widths. Each width can be lowered to $g$ to upper bound this density. Indeed, with the other boxes fixed, the density at zero is the average of their even unimodal density on the centered interval of the chosen width, and that average is nonincreasing in the width. Repeating for every coordinate gives density at most $F_k/g$. The interval enlargement costs at most $k/(w_1 g)\le k/g^2$. This proves the bound $(F_k+k/g)/g$ for the unweighted integer atom at all selected widths. Consequently
\[
 g\operatorname{gp}(x)\le
 \left(\frac1d+\frac{(N+A+3)d}{g}\right)(F_k+k/g).
\]
For $k=84,37$, the analytic sinc inequality below with $\pi>314159/100000$ bounds the main density term respectively by $150520/10^6$ and $226297/10^6$, by squaring. The tails are below $10^{-6}$ since $2/((k-1)3^k)<10^{-6}$. For the smaller $k$, inclusion-exclusion for the simplex of $k$ nonnegative coordinates of sum at most $k/2$ inside the unit cube, followed by differentiation in its sum bound, gives numerator $\sum_{j<k/2}(-1)^j\binom{k}{j}(k-2j)^{k-1}$ over $2^{k-1}(k-1)!$. These are the complete signed numerator terms and denominator for the needed values.

- $k=21$: `278218429446951548637196401,-789389442608465122060467621,853488595395990229704336210,-442259145100593566894531250,113744708192661584641223985,-13689789646882663627231149,659723558470265184457464,-9278244725086323476280,19406318664550781250,-1024870538985930,352716`, denominator $2551082656125828464640000$, giving $9093099984535515162569/30370031620545576960000$.
- $k=14$: `793714773254144,-1497904875307008,910000000000000,-200111116255232,13073754710016,-134351945728,24600576`, denominator $51011754393600$, giving $27085381/74131200$.

- $k=9$: `43046721,-51883209,14062500,-551124,126`, denominator $10321920$, giving $259723/573440$.
- $k=7$: `117649,-109375,15309,-35`, denominator $46080$, giving $5887/11520$.
- $k=5,4,3$: numerator terms $(625,-405,10),(64,-32),(9,-3)$ with denominators $384,48,8$, giving $115/192,2/3,3/4$.

Use the pairs $(d,k)=(2,84),(3,37),(4,21),(5,14),(6,9),(7,7),(8,5),(9,4),(10,3),(11,3),(12,3),(13,3)$. The bounds just displayed are all below $d c_*-10^{-6}$ by direct rational comparison. Because $g\ge2^{64}$, $(N+A+3)d/g<2^{-40}$ and $k/g<2^{-55}$. Since $F_k\le1$, the additive error in the product relative to $F_k/d$ is below $2^{-38}<10^{-6}/d$. Thus $k$ divisible coordinates would violate the working concentration premise. The permitted counts $t_d=k-1$ are $(83,36,20,13,8,6,4,3,2,2,2,2)$.

For each positive integer $m$, $m-1=\sum_{d\mid m,d\ge2}\varphi(d)$ by counting the nonzero residues modulo $m$ by their reduced denominator. The values of $\varphi(d)$ for $d=2,\dots,13$ are $(1,2,2,4,2,6,4,6,4,10,4,12)$. Thus the total absolute coefficient on any subset of at most 333 supported coordinates is at most
\[
 333+\sum_{d=2}^{13}\varphi(d)t_d
  =333+83+72+40+52+16+36+16+18+8+20+8+24=726 .
\]

If the row has no ordinary-type support, take a block with at least one nonzero coefficient. Its modular relation is the signed sum of its 251 ordinary binary weights and its narrow weight $P_*$. If two broad entries have distinct magnitudes or a broad entry is larger than the narrow entry, choose such an unequal pair with larger magnitude $a$ in a broad box. If the smaller magnitude is $d$, the step in its box on the resulting integer fiber is $a/\gcd(a,d)\ge2$. Fixing other draws and using variation at most $13(G_{\rm pad}+w)<q$ for the two chosen boxes yields mass at most $1/(2G_{\rm pad})+1/(G_{\rm pad}g)$. Its product by $g$ is below $1/\kappa$ by the positive margin
\[
 \frac1\kappa-\frac1{2\kappa_p}-\frac1{2^{64}\kappa_p}=\frac{86469112845472178771875}{5045146502648708955682537209856}>0.
\]
Otherwise the broad coefficients all have a common magnitude $d$, and if the narrow coefficient is present its magnitude $a$ is at least $d$. If only the broad entries are present, divide by their common magnitude in the field. The largest signed power dominates all smaller powers, and the absolute sum is below $q$, so this is impossible. A narrow entry alone cannot vanish either. Reflect the whole relation if needed to make the narrow coefficient positive. Then $aP_*+d Z=hq$, with $Z$ a signed sum of the supported broad powers, $1\le d\le a\le13$, and $|h|\le4$ by $13(2^{251}-1+P_*)<5q$. If $h=0$, then $|Z|\ge P_*>2^{251}-2^{224}$. All 27 broad positions from 224 to 250 must occur, since omission of any one makes $|Z|\le2^{251}-1-2^{224}$.

For $h\ne0$ reduce modulo $2^{144}$, which divides $B_0^8$ and hence $P_*$. For a word of 144 bits define its transition count as the number of cyclically adjacent unequal bits, computed by XOR with its cyclic right shift. Adding or subtracting one binary power modulo $2^{144}$ complements one contiguous interval of bits, the carry or borrow run and its endpoint, so changes at most two transitions. A signed sum of $t$ powers thus has at most $2t$ transitions. Every integer $d\le13$ has at most three binary ones. If the block had at most eight supported broad places, the residue $dZ$ would be a signed sum of at most 24 binary powers and would have at most 48 transitions. For $h=1,2,3,4$ the fixed residues and the 18 byte population counts of the XOR word, from high byte to low, are

- 1: residue `585d2833e84879b9709143e1f593f0000001`, counts `5,5,5,3,3,4,3,4,3,5,4,2,4,4,1,0,0,1`, total $56$.
- 2: residue `b0ba5067d090f372e12287c3eb27e0000002`, counts `4,6,4,3,3,4,3,5,3,5,3,2,4,4,1,0,0,2`, total $56$.
- 3: residue `0917789bb8d96d2c51b3cba5e0bbd0000003`, counts `4,4,3,5,3,5,6,5,5,4,4,6,1,5,3,0,0,1`, total $64$.
- 4: residue `6174a0cfa121e6e5c2450f87d64fc0000004`, counts `3,5,4,3,4,4,3,5,3,5,2,2,5,3,1,0,0,2`, total $54$.

For negative $h$ negate the signed-power representation to obtain the same upper bound for positive $-h$. The listed transition counts force at least nine broad places. In all cases left open select eight broad coordinates. The independent-box antichain and jitter argument below, with shortest width $G_{\rm pad}$, gives mass at most $(F_8+8/G_{\rm pad})/G_{\rm pad}$. Here inclusion-exclusion gives $F_8=(2097152-2239488+458752-7168)/645120=151/315$, so $F_8+8/2^{64}<1/2$. The preceding margin completes the pad-only case.

Otherwise let $1\le s_e$ be the supported ordinary count, including the 991 extras. If $s_e\ge334$, select 334 such width-$g$ coordinates. When $s_e<334$, the moment sums $L_j=\sum_i x_i a_{ij}$ have $|L_j|\le726\cdot196508=142664808<B_0$. The packed ordinary sum of a block has magnitude less than $B_0^9<q$. In an untouched block the modular equation thus says this sum is zero over the integers. Reducing successively modulo $B_0$ yields all nine individual zero moments because every $|L_j|<B_0$.

In a block with only its narrow completion place touched, the modular equation would require a signed residue $aP_*$, $1\le a\le13$, within distance $B_0^9$ of zero modulo $q$. The respective integer floors of the distances divided by $B_0^9$ for $a=1,\ldots,13$ are
\[
 (145,291,437,298,153,7,138,284,430,306,160,14,131).
\]
The complete quotient/remainder certificate uses
$q=21888242871839275222246405745257275088548364400416034343698204186575808495617$ and $B_0^9=24798637375100933150612508607654087657498836994859715403226021888000000000$. In each row $\alpha$ is the quotient in $aP_*=\alpha q+r$, and the smaller of $r$ and $q-r$ equals $f B_0^9+e$ with $0\le e<B_0^9$. The displayed choice of smaller remainder follows from $2r\le q$ or $2r>q$, respectively. Thus the listed divisions are proved by their two exact quotient-and-remainder identities and nonnegative remainder bounds.

```text
a alpha r smaller f e
1 0 3618502788527997160995106490996408738251849542351887032406051179724800000000 r 145 22700369138361854156292742886566027914518178097228298938278005964800000000
2 0 7237005577055994321990212981992817476503699084703774064812102359449600000000 r 291 20602100901622775161972977165477968171537519199596882473329990041600000000
3 0 10855508365583991482985319472989226214755548627055661097218153539174400000000 r 437 18503832664883696167653211444389908428556860301965466008381974118400000000
4 0 14474011154111988643980425963985634953007398169407548129624204718899200000000 q-r 298 24237779947208499383452216190722013606312806540291023912644945052608495617
5 0 18092513942639985804975532454982043691259247711759435162030255898624000000000 q-r 153 1537410808846645227159473304155985691794628443062724974366939087808495617
6 0 21711016731167982965970638945978452429511097254111322194436307078348800000000 q-r 7 3635679045585724221479239025244045434775287340694141439314955011008495617
7 1 3441276647856704904719339691717586079214582396047174883144154071497791504383 r 138 19064690092776129934813503861321982479742890756534157498963050953791504383
8 1 7059779436384702065714446182713994817466431938399061915550205251222591504383 r 284 16966421856037050940493738140233922736762231858902741034015035030591504383
9 1 10678282224912699226709552673710403555718281480750948947956256430947391504383 r 430 14868153619297971946173972419145862993781572961271324569067019107391504383
10 1 14296785013440696387704659164706812293970131023102835980362307610672191504383 q-r 306 3074821617693290454318946608311971383589256886125449948733878175616991234
11 1 17915287801968693548699765655703221032221980565454723012768358790396991504383 q-r 160 5173089854432369448638712329400031126569915783756866413681894098816991234
12 1 21533790590496690709694872146699629770473830107806610045174409970121791504383 q-r 14 7271358091171448442958478050488090869550574681388282878629910022016991234
13 2 3264050507185412648443572892438763420177315249742462733882256963270783008766 r 131 15429011047190405713334264836077937044967603415840016059648095942783008766
```

These are obtained by dividing $aP_*$ by $q$, taking its remainder $r_a$, and taking $\lfloor\min(r_a,q-r_a)/B_0^9\rfloor$; the displayed values all exceed one. The narrow-only case is impossible. Let $m$ count nine lost moments per broad-touched block. At least $333-m$ distinct moments are zero. If $s_e\le333-m$, select $s_e$ zero moments, using all Cauchy rows when possible. Over the auxiliary field put $p(X)=\prod_{i\text{ supported}}(X-i)$ and $f(X)=p(X)\sum_i x_i/(X-i)$. Each selected Cauchy row gives a distinct root. With only such rows there are $s_e$ roots and degree at most $s_e-1$. If the all-ones row is selected, it cancels the leading coefficient and the other $s_e-1$ roots exceed degree $s_e-2$. Either way $f=0$, whereas at a supported $i$ it equals $x_i\prod_{j\ne i}(i-j)\ne0$. Thus $s_e+m\ge334$.

Select all $s_e$ ordinary-type supported coordinates and one broad pad per touched block, counting as nine effective coordinates per pad because narrow-only blocks have been excluded. Thus the total effective count is $s_e+m\ge334$ while the physical selected count is at most $333+37=370$. In the earlier case $s_e\ge334$, all 334 selected coordinates count as one each. In both cases select no tags and include at least one width-$g$ ordinary-type draw. Condition on the unselected independent draws. Reflect signs and translate. The weighted integer variation on these axes is at most $371\cdot13G_{\rm pad}<2^{119}<q$. The selected points in a field fiber therefore belong to an integer fiber of positive coefficients. They form an antichain in the product of chains. Products of chains have a symmetric chain decomposition: on a rectangle use the bottom row followed by the rightmost column for the first saturated chain, then recurse on the inner rectangle. Iterating this construction with a new factor chain preserves the common rank midpoint. Each antichain consequently has size at most the central layer, giving the upper mass bound of the largest atom of the ordinary unweighted sum of the selected boxes.

To bound the atom, isolate one selected width-$g$ uniform draw. Conditioning on the other draws fixes it with mass $1/g$ precisely when their sum is in an interval of $g$ consecutive integers. Add independent uniform jitters on $[0,1]$ to those other draws and extend that interval by at most 371 units. Divide by $g$. Each jittered draw is now a continuous uniform of width one or $\kappa_p$. Their convolution is even and unimodal after centering: convolution by a centered box has derivative equal to a positive constant times the difference of the two displaced endpoint values, and that difference is nonpositive to the right of center. The density is bounded by one by conditioning on all but any one of the continuous uniforms. The extension therefore adds at most $371/g$ to the conditional interval probability.

If the selected boxes are all of width $g$, the centered interval of length one, including the isolated draw's interval indicator, gives the density $F_u$ of at least $u=334$ unit widths, at most $F_{334}$. If at least one broad draw is selected, let $u$ count all width-one factors after dividing by $g$, including the isolated interval indicator, and let $v$ count the width-$\kappa_p$ factors. Then $v\ge1$, $u+9v\ge334$, and $u+v\ge38$. By the same Fourier inversion used below for $F_s$, after the substitution to the sinc variable the central density is at most
\[
 \frac2\pi\int_0^\infty
      |\operatorname{sinc}(t)|^u |\operatorname{sinc}(\kappa_p t)|^v\,dt,
 \qquad \operatorname{sinc}(x)=\sin(x)/x .
\]
Use $6<\kappa_p<7$. On $[0,2/5]$ both arguments are below $\pi$. The logarithmic comparison below gives $\operatorname{sinc}(x)\le e^{-x^2/6}$ there. The contribution over this interval is at most the full Gaussian integral with variance parameter $u+\kappa_p^2v\ge334+(36-9)v\ge361$. It is below $\sqrt{2/361}<3/40$, using $\pi>3$ and $361\cdot3^2=3249>3200=2\cdot40^2$.

On $[2/5,1]$, each unit factor is at most $e^{-2/75}\le75/77<39/40$. Each broad factor is at most $5/12<(39/40)^9$, using $(39/40)^9\ge1-9/40$. The product is therefore at most $(39/40)^{319}<2187/4194304$. In fact the first five binomial terms of $(1+1/39)^{40}$ sum to $488407/177957>8/3$, proving $(39/40)^{40}<3/8$, and $(1+1/39)^{39}>2$ proves the factor for the remaining 39 powers. The normalized contribution is below $(2/5)(2187/4194304)$.

On $[1,3]$ each unit factor is at most $e^{-1/6}\le6/7<7/8$, because $3<\pi$, and each broad factor is at most $1/6<(7/8)^9$. Thus the product is below $(7/8)^{319}<2^{-39}$, from $(8/7)^8>2$. This normalized integral is below $2^{-37}$. On $[3,\infty)$ each factor is at most $1/t$, giving a normalized bound below $3^{-37}/37<2^{-60}$; use $37>3^2$ and $3^{13}=1594323>2^{20}$. All three tail contributions sum to less than $1/3000$. Thus in the mixed case the density plus the finite interval expansion satisfies
\[
 3/40+1/3000+371/2^{64}
   < 75584555571/10^{12}=c_* .
\]
Together with the all-unit case and the explicit sinc certificate below, both cases give guessing probability at most $c_*/g$ for the original scalar row.

### Analytic upper bound for the central uniform atom

Let $F_s$ be the density at zero of the sum of $s$ independent uniforms on $[-1/2,1/2]$, for integer $s\ge2$. Its characteristic function is $(\sin(t/2)/(t/2))^s$, by integrating each uniform density and independence. The density is continuous there, and the characteristic function is integrable since it is bounded by $\min(1,(2/|t|)^s)$. For example, convolve the density with the centered normal kernel of variance $\epsilon$ and evaluate it at zero. For its Gaussian Fourier identity, the derivative of the transform of $e^{-t^2/2}$ is $-x$ times that transform by integration by parts, and the value at zero is $\sqrt{2\pi}$ by the Gaussian integral. Rescaling to variance $\epsilon$ writes the result as the integral of the characteristic function times $\exp(-\epsilon t^2/2)$ divided by $2\pi$. The integrable bound permits the limit $\epsilon\downarrow0$ under the integral, and continuity of the density gives its actual value in the other representation. By changing variable and using evenness,
\[
 F_s=\frac2\pi\int_0^\infty \left(\frac{\sin x}{x}\right)^s\,dx.
\]

For $0<x<\pi$ the function $\sin x/x$ decreases, since $\sin x-x\cos x=\int_0^x t\sin t\,dt>0$. In fact this integral is at least $x^2\sin x/3$ by $\sin t/t\ge\sin x/x$ throughout the integration interval. Let
\[
 f(x)=(1-x^2/3-x^4/45)\sin x-x\cos x .
\]
Its derivative is
\[
 f'(x)=(x/3+x^3/45)(\sin x-x\cos x)-(x^3/9)\sin x
 \ge (x^5/135)\sin x\ge0 .
\]
Since $f(0)=0$, dividing by $x\sin x>0$ gives $\cot x\le1/x-x/3-x^3/45$. Integrating the logarithmic derivative of $\sin x/x$ from zero yields $\sin x/x\le\exp(-x^2/6-x^4/180)$ there. For $z\ge0$, Taylor's theorem gives $\exp(-z)\le1-z+z^2/2$, and the latter is positive. Consequently the central part of the integral is upper-bounded by integrating $\exp(-s x^2/6)(1-s x^4/180+s^2x^8/(2\cdot180^2))$ over the nonnegative half-line. For the tail starting at $\pi$, use $|\sin x/x|^s\le x^{-s}$. The Gaussian moment ratios for the quartic and octic integrals relative to the integral without a power are $27/s^2$ and $8505/s^4$ respectively, by successive integration by parts. Thus
\[
 F_s\le \sqrt{\frac{6}{\pi s}}\left(1-\frac{3}{20s}+\frac{21}{160s^2}\right)
        +\frac{2}{(s-1)\pi^s}.
\]
All signs in this estimate are valid for odd or even $s$, since the tail was bounded in absolute value.

Use $s=334$ and $\pi>314159/100000$. The rounded square-root upper bound is $\frac{7558455557}{100000000000}$. By squaring its excess over the squared comparison factor is
\[
 (\frac{7558455557}{100000000000})^2-\frac{6(1-3/(20s)+21/(160s^2))^2}{(314159/100000)s}
 =\frac{16643651668992836855408737}{408067363063095130000000000000000000000}>0.
\]
For the tail, $\pi>3$, $3^s>3^{40}>2^{60}$ and $s-1>32$ give $2/((s-1)3^s)<2^{-64}$. With the discrete allowance the total error beyond the rounded upper bound is less than $372/2^{64}<10^{-12}$, since $372\cdot10^{12}<2^{64}$. Thus $F_s+371/2^{64}<c_*=\frac{75584555571}{1000000000000}$. The strict margins $\gamma-c_*^2=\frac{959134412863959}{1000000000000000000000000}>0$ and $c_*-1/\kappa=\frac{72052888907}{13230217000000000000}>0$ are exact. The primitive and pad-only cases together with this estimate prove the scalar bound over its whole domain.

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

Fix any parameter set satisfying the amended model, the protected system shape, any admissible evaluation points, and the stated group and oracle models. In the chosen modes use the coefficient positions of Amendment n, the degree-two form field in Amendment C5 and the mask and scale coins of Amendment C7, and the single-sector QAP encryption and decryption of Amendment n1. The amended inverse theorem applies to the equal-width reference box by (P3); msis_bound proves the actual mixed-sampler bounds separately with Amendments I3, I4 and I6. The charged-mark bound is proved in Amendment Ncmp. Correctness and extraction use the same external witness relation, oracle model, budgets and probability bounds. Internally the projected witness forgets its Boolean tags.

### Correctness with error $2/q$

Fix a witness. Its completion and all eight tag variants are internal witnesses by Bsearch and D. Conditional on the seed and on all other scalar coins, the first third-tag value is zero before sampling $y$. Each corner's $y$ value is a uniform linear form, with homogeneous coefficient one. For any two distinct corners, a differing Boolean coordinate and the homogeneous coordinate give a two-by-two coefficient determinant $1$ or $-1$, hence their forms are jointly uniform. The probability that one of the three first-triple values is zero is at most $3/q$. The probability that both disjoint triples have a zero is at most $9/q^2$, by the union bound over nine pairs. This is the fallback probability, not a correctness error. These events are independent of the integer sampler. When a triple passes, n1 recovers the three centered logarithms exactly, reconstructs its target using the corner identity, and removes its one known seed and search scalar to obtain $[\kappa]_T$. This argument works even if the final target's linear base vanishes. If both triples fail, the evaluation-point mode of n1 gives the same key for every admissible coin tuple. The decoder therefore always recovers the message from an honest ciphertext and a witness. Since the actual one-cell key weight is $\xi_{\rm key}(w)=1$ for every such input, decryption fails exactly when $\xi_{\rm key}(w)=0$, with both events empty. For the same degree-two field and actual form, the original form-based key-weight expression has the same zero set. Its $U_0$ is the constant coefficient of $z(w)^2$, since $n/2-1=0$. Writing $z(w)=1+Tz'(w)$ and $T^2=5$, this coefficient is $1+5(z'(w))^2$. As $q\equiv1\pmod4$ and $5$ is a nonsquare by the form-field calculation in C5, $-1/5$ is a nonsquare. Therefore $U_0$ never vanishes either, for any seed or tag extension. This proves Theorem 5.6 in full, with error zero, at most $2/q$.

### Extraction and the reduction

For the protected budget $Q<2^\lambda$, use three independent uniform vectors $b_1,b_2,b_3$ to sketch the single stack. A G1 record stores the coefficients of its $L_i$ entries, obtained under source additions and scales. A G2 record stores its three coefficient dot products on the $R_i$ entries with the $b_j$. At a pairing their products are exactly the three sketches $Wb_j$ of its $L_iR_ell$ coefficient matrix. GT additions and scales act coordinatewise on these sketches. Initial GT records, including the alpha item, have zero stack; the same zero is used for pure guessed labels. Under formal equality the sketches agree by C7. Store initial source coefficients through indexed coordinate records and materialize full vectors on first use. Test the result and existing-record difference as in Ncmp. Row reduction of their three sketches and enumeration of the at most four possible Boolean pivot assignments with homogeneous bit one permits a direct internal witness check. Return its ordinary projection only on success. Each update costs $O(N_\star)$, and each check costs $O(N_\star+|S|)$. Initialization costs $O(N_\star+L_{\rm labels})$ including the labels. This gives the target bound $O((Q+1)(nN+|S|)+L_{\rm labels})$ and always outputs a witness or $\bot$.

The reduction on input a uniform $A\in R_q^{k\times\ell}$ samples the seed and programs the raw seed-oracle answers on columns $1,\ldots,\ell$ as $E(A_{ij})$. It samples every other answer lazily as an independent uniform tuple, including column zero, and returns the same tuple on repeated queries. Thus each programmed conceptual coefficient entry is exactly $A_{ij}$, and the raw tuple law is the same as in encryption by invertibility of $E$. If the challenge is supplied in the coefficient representation, the reduction performs these forward transforms once during its initialization. This costs $O(k(\ell+1)d_R^2)$ field operations, within $O(nD)$ for the fixed-degree scored branch because $kd_R\le n$, $\ell+1\le L+4500000<2D$, and $d_R$ is guarded by C5. This term belongs to $C_R$. It samples encryption coins as specified, produces the ciphertext for $m_b$, and simulates all generic labels and names and random oracles by the protected lazy tables. It runs $\mathcal A$ once. The extraction steps use the answered generic transcript without its output or the random-oracle query transcript, while the lazy tables implement exactly the direct oracle law. Because the programmed entries are jointly independent uniform ring elements for uniform $A$, all oracle answers including entries at the selected seed have exactly the joint law of the experiment. Private evaluation points are sampled independently of the run.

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
