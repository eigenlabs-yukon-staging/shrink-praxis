# Packed Cauchy shifts and staggered search with full interval certificates for all three logarithms

Here $N$ is the protected external variable count and $N_\star=N+10318$ is the number of internal Boolean box coordinates. The 10318 internal Boolean coordinates preserve the external witness relation by extension and projection.


## Amendment C5

Require $\mathrm{ring\_mode}=d_R=1$, $\mathrm{ring\_log}=0$, $\lambda=100$, $N=391693$, $\nu=2048$, $n_{\mathsf c}=1692$, $n=2$, and $K_1=K_2=1$. Take $p=\mathrm{pack\_digits}$ and $p_f=\mathrm{form\_pad}$ to be integers with $1\le p\le d_R\le4p$, $1\le p_f\le d_R$, and require an integer $0\le\mathrm{unused\_cols}\le6500000$. In particular $k=1$ follows from Amendment n. Use the degree-one integral ring with unit basis and reduction to the prime field. Evaluation, inverse evaluation, and both transposes are identity maps. Write $L=N+10319$, $S_0=\lceil(D-1)/\nu\rceil$, $J_Q=\lceil(D-1)/\Delta\rceil$, $J_R=\lceil\nu n_{\mathsf c}/\Delta\rceil$, $J=J_Q+J_R\le597$, and $m=\ell+1$.

Every entry of the single coefficient row is an independent uniform scalar, including unused columns. The homogeneous column is independent of this row. Inactive coordinates are zero on witnesses. Charge at most $W=2L$ scalar row operations, including the homogeneous entry and a second complete pass over the supported columns. For the remaining work set
\[
V=2D+N+10315+n_{\mathsf c}+32+19L+\Delta-\Delta/\nu+S_0+16+3(J+1)+1000000+3\cdot10315 .
\]
The two length-$D$ power and cofactor trains and the linear products for the QAP evaluations use the first four terms. The four left and four right factor arrays use at most 19 field products per coordinate by C7, and the physical correction arrays use the indicated common nonmultiples, multiples, and successive shifts. The fixed allowance includes inversion of the two scales and the interpolation denominator, evaluation of the sparse public factors, and the two exponentiations with at most 304800 base-field products combined. The completion contributes at most three extra scalar operations per coordinate. The guard requires $W+V\le3m$, which pays for this scalar arithmetic. The source-generator multiplications are charged separately in the protected cost formula. All $m$ coefficients are sampled independently; the reduction programs the initial SIS challenge columns and independently samples the remaining inactive ones, as specified in msis_cols.

Partition the QAP roots into the $N+10320$ Booleanity and key singleton factors and $n_{\mathsf c}$ constraint cosets. Their vanishing factors at $\tau$ are respectively $\tau-p$ and $\tau^\nu-a^\nu$ for a coset represented by $a$. Compute $\tau^{2^j}$ for $1\le j\le11$ by successive squaring. On the list of $b=N+10320+n_{\mathsf c}$ factor values, ordered with singletons first, use prefix and suffix products to get their product and their outer complements. Prefix values through the singleton group and the whole list give $Z_0(\tau)$ and $Z_*(\tau)$. A first value and an end complement can be copied without multiplying by one. The full prefix uses $b-1$ products, the suffix excluding its unused first product uses $b-2$, and the $b-2$ interior complement products supply the rest. At a coset node of size $2^j$, split it into its two child cosets of size $2^{j-1}$. Each child's vanishing evaluation is the precomputed power $\tau^{2^{j-1}}$ minus the corresponding public power of a representative. The two child complements are the outer complement at the parent times the sibling vanishing evaluation. With two multiplications per internal node of a $\nu$-leaf tree, this provides all $Z_*(\tau)/(\tau-p)$ using $2(\nu-1)n_{\mathsf c}$ products after the outer pass. At $\rho$ the complement is $Z(\tau)$. The sum of all products is at most $3b-5+11+2(\nu-1)n_{\mathsf c}=2D+N+10315+n_{\mathsf c}+11$, which fits the $2D+N+10315+n_{\mathsf c}+32$ term, with room for the sixteen tag and key products. The public QAP coefficients at $p$ are encoded with the fixed multiplier $1/Z_*'(p)$. Multiplying an encoded point coefficient by its cofactor now makes the exact Lagrange contribution with one multiplication. The sixteen-multiplication allowance below covers the nine tag Booleanity coefficients and the five entries at the key point. The 10315 completion variables each contribute the same three Booleanity coefficient roles as an exterior Boolean variable. Their 30945 additional scalar products are accounted for in the explicit C5 allowance. All these scalars are over $\mathbb F_q$.

For each coordinate compute $L_i=s y_i$ once, each $M_{c,i}=(s d\alpha_c) A_i+\Omega_c L_i$ with two products, and the common $S_i=d^{-1}(B_i-y_i)$ with one. For each $R_{c,i}$ use one product each for $\lambda_c(r_i+a_i)$, $\alpha_c A_i$ and $\Omega_c S_i$. The tie vectors need the two shared products $\omega_0 a_i,\omega_1 a_i$ and additions for $5$ or signs. Thus $1+6+1+9+2=19$ products suffice. The common scale precomputations cost fewer than 100 products.

Advance the sparse train from $\zeta_0$ by $\tau^\nu$. Advance the non-sparse train from $\zeta_1\tau$ by $\tau$ or $\tau^2$, depending on whether the next omitted multiple of $\nu$ causes a gap. The available powers and both progressions cost at most $\Delta-\Delta/\nu+S_0+16$. For the right bases prepare $h=(\tau^\nu)^{\Delta/\nu}$ by at most 508 binary products; multiply initial values from $Z_*,Z_0,s$ and the inverse scales, then advance both chunk trains for each of the three independent scales $\alpha_c$ by $h$. The linear progression cost is at most $3(J+1)$ apart from a fixed allowance of 560 products including $h$, all scale initializations and the two nonkey corrections. This recurrence is also valid when $\tau=0$.

The five tag numerators of n1 use at most 100 products when evaluated with the cached inverse of $Z_*(\tau)$. Fewer than ten inversions each cost at most 508 products by Fermat powering. Computing $\kappa=s\alpha_0L_\rho(\tau)$ and $h\kappa$ takes three field products. Use the original binary powers for the two target exponents, with at most 508 target products per exponent below $q$. The native tower has degrees two, three, and two. Schoolbook multiplication and its binomial reductions require at most five, eleven, and five products in the respective lower fields: four, nine, and four coefficient products plus one, two, and one reductions. Thus each target product uses at most $5\cdot11\cdot5=275$ base products, and the two powers fit the conservative bound $2\cdot508\cdot300=304800$. The 560, 100, scale, inversion and target allowances sum to below the fixed one million. This yields $S_{\rm nz}+3m$ field products before the fixed-base source-group operations. The sampled shift application uses bounded addition tables by Bsearch.

Defining the public selector at other shapes or levels to use the unchanged protected construction gives the original four asymptotic bounds there. At the one amended point $(100,391693)$ the admitted shape, cap on $m$, and finite list, transform and search bounds yield uniform constants over all admissible instances and parameters. In the scored subgroup setup, preparing the point and fixed spectra from D and n1 takes $O(|S|+D\log D+\log q)$, with the published finite moment table independent of the input instance. Sample or read at most one seed-oracle entry per matrix position and use at most one key-oracle query. Outside the search the scalar work is $O(n_1+n_2+k(\ell+1)d_R+D\log D+|S|)$ in this ring. The protected size and group tariffs are replaced only by the counts explicitly proved in n1, n2 and their decoder count amendments.

### Degree-two form field

The checked C5 rule requires seed mode one and seed degree one, odd $q$, $2n\le D$ and $\Delta\ge n+3$. The checked form dimension is $n=2$, so $s_0=n/2=1$. The fixed prime satisfies $q\equiv2\pmod5$. Quadratic reciprocity gives $(5/q)=(q/5)=-1$, so $T^2-5$ is irreducible over $\mathbb F_q$. Frobenius fixes $1$ and sends $T$ to $-T$, since it permutes the roots and does not fix a degree-two generator. Each Frobenius matrix and its transpose is diagonal in the basis $(1,T)$ and takes at most $ns_0$ products. The actual form is $z(v)=v_0+T\sum_i a_i v_i$. Its seed-dependent coefficient is computed from the actual public row above, and its constant coefficient is the actual homogeneous Boolean coordinate.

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

Require $(N+10318)\cdot10^{13}<2^{64}$. This conservative dimension guard holds at the fixed external dimension. Also require
\[
 620998724+33n^2+81936K_2+5k\le 632000000+m.
\]
This is the expanded scalar decryption ledger in Amendment n1. The parameters also obey $2K_1K_2=n$ by C7.

For the concrete search require $\mathrm{dec\_pairings}\le2420$, the equality $520000+300(40\cdot508+400+2420)+144\cdot2560=7830640$, and $6[1320000-(10001/10000)4353]>7833042$. Its constant left side is $39469396941/5000>7833042$, which suffices for the fixed-work inventory. The complete operation inventory in search_spread proves these sufficient reserves, counting target products, basis maps and verification work. These checks are independent of the inverse theorem.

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

The placement is injective, preserves coefficient Euclidean norm, and commutes with reduction and field scaling. The slot-zero form is $v_0$, and all subsequent slots contain the matrix coefficient list in the order of Amendment n. A form-kernel vector has $v_0=0$ and $A\hat v=0$. Thus the short multiple used by the reduction packs to a nonzero solution of the same norm to the uniform Module-SIS problem with dimensions $kd_R,h_{\rm SIS}d_R$, where $h_{\rm SIS}=\min(\ell,4000000)$ in msis_cols. The full-row relation implies this challenge relation because every packed coefficient beyond the prefix is zero. For any fixed tag variant of an external witness, condition on all columns except column zero. Since its homogeneous coordinate is one, the independent uniform column zero adds a uniform coefficient vector to the remaining fixed vector. Consequently each form value is uniform on the affine space where the constant is one and every padding slot is zero.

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

Require $\mathrm{base\_degree}=\mathrm{base\_left}=\mathrm{base\_right}=\mathrm{scalar\_rel}=1$, $K_1=K_2=1$, $n=2$, $\mathrm{mask\_stride}=1$ and $C_{\rm mask}=0$. Use all three degree-two pairing cells $U_0,U_1,V_0$, indexed $c=0,1,2$ respectively. The full stack includes the plain triple and the three additional triples induced by the shared factor, defined below. Passing requires symmetry and every Booleanity and constraint test on every matrix. Usability also requires the two scalar ties in each sector.

### Actual coins, factors, and target

Write the coefficient form $z(v)=v_0+T(a\cdot v)$ with the independent homogeneous scalar and the actual public seed row $a$ on all ordinary, completion and tag positions. For $v_0=1$ and $u=a\cdot v$, the honest weights on the three cells are $\xi_0=1+5u^2$, $\xi_1=2u$, $\xi_2=1-5u^2$. They are the coefficients of $z(v)^2$ and $z(v)\sigma(z(v))$. Since $q\equiv1\bmod4$ and $5$ is nonsquare, $-5$ is nonsquare and $\xi_0\ne0$.

For $c=0,1,2$ define the pairs of vectors $(b_{c,0},b_{c,1})$ to be $(e_0,-a)$, $(-5a,e_0)$, and $(-e_0,-a)$. For scalar symmetric matrices $W_0,W_1,W_2$, the extension-vector equality
\[
 (W_0+TW_1)(e_0-Ta)=W_2(e_0+Ta)
\]
is precisely the two equalities $\sum_c W_c b_{c,j}=0$ for $j=0,1$. These equations are the three degree-two ties: the displayed extension equality and its reverse, together with an identity. In particular $W_c=\xi_c vv^\top$ satisfies both equalities on every normalized Boolean witness by $z(v)^2\sigma(z(v))=z(v)\sigma(z(v))z(v)$.

Draw $b\in\mathbb F_q$ and $t\in\mathbb F_q^*$ uniformly and independently, and set
\[
 \lambda_0=(b^2-5t^2+1/5)/2,\qquad \lambda_1=-b,\qquad
 \lambda_2=(b^2-5t^2-1/5)/2.
\]
These three scalar polynomials are linearly independent, since they span $1,b,b^2-5t^2$. The honest weighted scalar is
\[
 \Lambda(v)=\sum_c\lambda_c\xi_c=(u-b)^2-5t^2\ne0
\]
by the nonzero $t$ and nonsquare $5$. Thus the public group elements $[\lambda_c]_2$ permit an honest decoder to form a search base without any new zero-base event.

Draw $s,d,\alpha_c,\zeta_0,\zeta_1$ independently uniformly nonzero, and $\Omega_c,\omega_0,\omega_1,h,y_i$ independently uniformly over the field. Choose $\tau$ off all $D$ QAP points and draw the actual emitted $r$ by Bsearch, independently of all these coins. At $\tau$ let $A_i=A_i(\tau)$ and $B_i=B_i(\tau)$. Use the following exponents per internal coordinate:
\[
 L_i=s y_i,\quad M_{c,i}=s(d\alpha_c A_i+\Omega_c y_i),\qquad
 S_i=d^{-1}(B_i-y_i),\quad
 R_{c,i}=\lambda_c(r_i+a_i)+\alpha_c A_i
             +\omega_0 b_{c,0,i}+\omega_1 b_{c,1,i}-\Omega_c S_i.
\]
Send $[L_i]_1,[M_{c,i}]_1,[R_{c,i}]_2$ and the single $[S_i]_2$ array; all correction lists are in n1. The target exponent is $\kappa=s\alpha_0 L_\rho(\tau)\ne0$. Send the single target element $[h\kappa]_T$ and mask the string by the oracle at $[\kappa]_T$. Send $[s\alpha_cL_\rho(\tau)]_2$ for $c=1,2$ as the nonkey corrections; they are second-source slots, not additional target slots.

For any completed tagged Boolean witness $v$, sum the two pairings per cell with weights $\xi_c(v)$. Within a cell $L(v)R_c(v)+M_c(v)S(v)$ cancels both $\Omega_c$ terms and has QAP term $s\alpha_c P_v(\tau)$, because $y(v)A(v)+A(v)(B(v)-y(v))=P_v$. The two $\omega$ terms vanish in the weighted sum by the two ties. The per-corner correction operands in n1 subtract the weighted $s\alpha_c(Z_*Q_v+Z_0R_v)$ and the nonkey corners $d_v\sum_{c=1,2}\xi_c s\alpha_c L_\rho$. The result is
\[
 s y(v)\Lambda(v)(r(v)+a\cdot v)+d_v\xi_0(v)\kappa .
\]
Its log base is the pairing of $[L(v)]_1$ with the weighted sum of $[\lambda_c]_2$. This base is zero exactly when $y(v)=0$.

### Cleared degree and complete view

Fix the seed matrix and public data. Every source expression without guesses is linear in the published values and its generator. A target expression is linear in their products, the target generator and $h\kappa$. With guesses, terms can also have the product of two guesses, a guess times a source expression, or a single target guess. Coefficients are fixed after fixing the symbolic transcript. Clear denominators by the nonzero $d\zeta_0\zeta_1$. The largest left degree is at most $D+2$ from $s d\alpha_c A_i$; right Laurent numerators have degree at most $2D+2$ including $s\alpha_c$ times the largest quotient power, and treating the search coordinates as formal variables also fits. Clearing adds at most three to each product. The target term itself has degree at most $D+2$ before clearing. The same conservative bound $d_f=3D+20$ therefore covers all expressions, including guesses. The independent private uniform supports each have size at least $q-D$. The protected bound $\varepsilon_f$ has numerator $3D+2n+2K_1+67>d_f$, and product-set root counting gives the same coincidence bound and formal-identity implication.

For a target expression put $W_e$ equal to the coefficient matrix of the ordered pairs $L_i,R_{e,j}$ and $U_{ce}$ equal to that of $M_{c,i},R_{e,j}$. They are four sectors, each with three matrices indexed by the right cell $e$: the plain $W$ sector and three $U_c$ sectors. Stack means their full vertical concatenation for fiber rank and guessing probability. Consider an identity $\mathsf D=\chi\kappa$ at any fixed $r$, with any $\chi\in\mathbb F_q$. Guesses vanish in the guess-free slice; identities including formal guesses separately have zero coefficients of those variables. The $h$ coefficient first excludes the transmitted target slot.

The monomial $s\Omega_c\Omega_e d^{-1}$, with neutral $\zeta$ and all other private scales, only occurs in $M_cR_e$ and $M_eR_c$ (one occurrence type if $c=e$). Its linear coefficient in $y$ is minus $B(\tau)$ multiplied by $U_{ce}+U_{ec}$ or $U_{cc}$ on the diagonal. The Booleanity evaluations span $B$, so $U_{cc}=0$ and $U_{ce}=-U_{ec}$. For $s\Omega_e d^{-1}$ the opposing terms $M_e S$ and $L R_e$ give equality of their coefficient matrices by the same test. Products of a first-source generator, power or fixed-tag entry with $R_e$ contribute an $\Omega_e d^{-1}$ term separately in their $\zeta$ class with no $s$ in that left factor. Its linear $y$ coefficients force their aggregate left polynomial on each right coordinate to vanish. Therefore the only $r$ dependence comes from $L R_e$ and $M_c R_e$.

For each $c\ne e$, the coefficient of $s\alpha_c\Omega_e$ with neutral $d,\zeta$ comes from the $d\alpha_c A$ part in $M_c$ against the $-\Omega_e S$ part in $R_e$, and from the $\Omega_e y$ part in $M_e$ against the $\alpha_c A$ part in $R_c$. Using $U_{ec}=-U_{ce}$ this is
\[
 -A^\top U_{ce}B + y^\top(U_{ce}^\top-U_{ce})A.
\]
There is no matching term from $L R_e$ or $M_eS$ because they would lack one indicated factor or have nonneutral $d$. Pairing $M_e$ with a quotient or nonkey correction contributes degree two in $s$ or nonneutral $\zeta$; pairing it with the generator or a $\lambda$ slot cannot provide $\alpha_c$. Independently varying $y$ first gives symmetry because $A$ spans by D. The constant then forces $P_{U_{ce}}=0$ as a polynomial. Applying D to the zero-quotient, zero-remainder identity proves all Booleanity and exterior tests for each $U_{ce}$, with zero tagged corner. The already-zero diagonal matrices also pass.

In the slice with factor $s\Omega_c$ and neutral $d,\alpha,\zeta$, the linear coefficient in $y$ is
\[
 \sum_e\lambda_e U_{ce}(r+a) - u_c(b,t)
 + \sum_{j=0}^1\omega_j \sum_e U_{ce} b_{e,j}.
\]
The right generator and $\lambda$ slots paired with $M_c$ contribute $u_c$, which lies in the vector-coefficient span of the three $\lambda$ polynomials because $1=5(\lambda_0-\lambda_2)$. All other terms are excluded from this slice by their extra factor of $s,d^{\pm1},\zeta$ or $\alpha$. Thus the independent $\omega_j$ coefficients enforce both actual ties within each $U_c$ sector. Linear independence of the $\lambda_e$ then yields $U_{ce}(r+a)=u_{ce}$ for fixed vectors $u_{ce}$. Each of the three additional sectors passes and is tied at every fixed-search identity.

For the plain slice of degree one in $s$ and neutral $d,\Omega,\zeta$, no $M_cR_e$ terms enter: their left terms contain either $d$ or $\Omega_c$, and the right term with $d^{-1}$ necessarily contains $\Omega_e$. The coefficient linear in $y$ is
\[
 \sum_e\lambda_e W_e(r+a)-u(b,t)
 +\sum_{j=0}^1\omega_j\sum_e W_e b_{e,j}
 +\sum_e\alpha_e(W_e-W_e^\top)A.
\]
Pairing $L$ with the right generator and $\lambda$ slots supplies $u$; pairing it with a correction carries a second $s$, and pairing it with $S$ carries $d^{-1}$. The source power lists have no $y$. The independent $\alpha_e$ force symmetry by the full span of $A$, the $\omega_j$ prove the two ties, and the independence of the three $\lambda_e$ yields $W_e(r+a)=u_e$ after absorbing the constant part of $u$ using $1=5(\lambda_0-\lambda_2)$.

The constant part of this same slice at $\alpha_e$ gives
\[
 P_{W_e}+Z_*Q_e+Z_0R_e^{\rm pol}=\chi_e L_\rho,\qquad \chi_0=\chi .
\]
Only powers or fixed-tag entries paired with scale-matched right corrections can supply the $Q_e,R_e^{\rm pol}$ terms. The two nonkey corrections paired with the left generator supply independent $\chi_1,\chi_2$; there is no such source term for $\alpha_0$. Pairing a left power with a nonkey correction has nonneutral $\zeta$, and pairing the left generator with a quotient or remainder basis also has nonneutral $\zeta$. Pairing the left row factors with a right correction has degree two in $s$. This exhausts the constant slice. The initial remainder has no powers divisible by $\nu$ by the non-sparse lists and aligned offsets. Divide it by $Z_{\mathcal K}$, monic in $X^\nu$, transferring the resulting quotient to the $Z_*$ term. The reduced remainder still has no divisible powers. Apply D cellwise to obtain all passes and the exact tagged corner $(W_0)_{\mathsf b_1,\mathsf b_2}=\chi$. This is the amended key functional, used on the actual witnesses in correctness. Its implication from zero stack to zero key scalar is what the downstream comparison, monitor and extraction need.

Replacing $r$ by $r'$ changes the complete expression only by
\[
 s y^\top\sum_e\lambda_e W_e(r'-r)
 +s\sum_c(d\alpha_c A+\Omega_c y)^\top
          \sum_e\lambda_e U_{ce}(r'-r).
\]
It vanishes if all the fiber equations remain satisfied. Conversely the identity at both points implies all the equations by the coefficient tests, or by independence of $\lambda$ in the $y$ slices with and without $\Omega_c$. Thus a fixed-search identity persists on its whole joint fiber and only there. For a formal identity at all $r$ every matrix is zero, and $\chi=0$ by the tagged corner. If every matrix is zero, the fixed-search identity is formal for all $r$. A source comparison paired with the other generator has zero stack and hence cannot be an identity at any fixed $r$ without being formally equal. This proves the full pass, tie, fiber, key and coincidence clauses.

### Off-diagonal sectors at good marks

The off-diagonal sectors have additional structure on the full domain. Write $P=U_{01},Q=U_{02},H=U_{12}$. The two ties in each $U_c$ sector and skewness give
\[
 Qe_0=-5Pa=5Ha,\qquad Pa=Ha,\qquad
 Qa=Pe_0=He_0,\qquad He_0=-Pe_0.
\]
For instance the first equality comes from the real tie in rows zero and two, the second from the imaginary tie in row one, and the last two from the remaining real and imaginary ties. As $q$ is odd, $P,Q,H$ all annihilate both $e_0$ and $a$. By symmetry their row spaces are contained in the actual form kernel. This conclusion does not assume any fiber-mass bound.

By msis_bound a good mark's complete passing stack is nonzero and has rank one. Any nonzero matrix in such a stack is a scalar multiple of $vv^\top$ for a generator $v$ of that common row space. The Booleanity tests in one nonzero matrix give $v_i^2=v_0v_i$ for every $i$, hence $v_0\ne0$. Therefore no kernel vector belongs to the row space and all $U_{ce}=0$ on a good mark. The remaining plain tied triple is nonzero; normalizing $v$ makes it Boolean and the exterior tests make it a witness. The classification below applies independently to every passing tied sector on its whole domain.

At a good mark the formal recovery derivative is consequently $s\sum_e\lambda_e W_e y$. Writing $W_e=a_e vv^\top$, the nonzero coefficient vector $(a_e)$ makes $\sum_e\lambda_e a_e$ a nonzero degree-two polynomial. The zero probability is at most $2/(q-1)$. Independent uniform $y$ adds at most $1/q$ for $v^\top y=0$. Each gradient is therefore zero with probability below $4/q$, and three independently evaluated gradients fail to span the line with probability below $64/q^3<1/q$. The exact transcript extractor can retain just the plain sketches because the extra matrices vanish on all good marks. Formal equality still implies equal plain sketches, as it implies equality for all sectors.

The running time with the revised exponent lists has the bound
\[
 t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT},\qquad
 C_R=8I+3L+2C_{\rm post}+C_{\rm set}+C_{\rm desc},
\]
with $I$ for computing the initial exponents at one point, $C_{\rm post}$ for processing one tried expression, $C_{\rm set}$ for fixed transcript initialization, and $C_{\rm desc}$ for the description. Here $I,C_{\rm post},C_{\rm set},C_{\rm desc}$ are the costs for the revised exponent lists, and $C_R=O((N_\star+n)D+\mu)$. We give the dependence on the form indices explicitly.

The per-call bound can be checked by the following implementation in the reduction's unit-operation model. Keep per group a table of assigned exponents indexed both by label and by field value, and a label table status for excluded strings. Both allocated and excluded strings are keys of the same label table, so unused-string sampling excludes both. A label record includes its value at the independent test point and a reference to its first expression node, if any. The reference or zero record is kept on repeated assignments. For an unclassified operand in an addition, scalar product or pairing, keep counters of the remaining exponents and unclassified strings in its group. Draw an integer uniformly below the latter count and compare it to the former count to decide membership. If it is a label, sample a uniformly unused exponent. Insert the relevant forward and reverse entries and update the counts. A rejection only writes its status and updates the unclassified-string count. This gives at most eight operations per unclassified operand: one status lookup, one integer sample and comparison, one exponent sample, two insertions and two counter updates. The conditional laws follow from a uniform injection after the already assigned and excluded labels have been fixed. Record-less labels in answered calls use the common zero expression, at most two further record writes per call.

For a result, allow at most 24 main operations. This includes two lookups of operands and up to three arithmetic operations each at the true and private test points. A result-label lookup, a fresh unused string sample when needed, and the two table insertions use at most four more. Updating both counts uses two. Allow six writes for an expression node (operation tag, operand references, scalar operands if needed, and result reference). The remaining four cover the private-value comparison, recording the first differing target pair, advancing the expression-log index, and checking or recording eligibility for name calls. A name call uses the same routine for negation, and then returns the two labels, with at most two label writes. It is rejected if the input's eligibility flag is absent. Repeated name calls return the already assigned opposite exponent label. An insertion at a known exponent leaves the old reverse entry in place and the private comparison uses its stored record.

For the at most six recovery passes, the forward evaluation at each point takes at most three arithmetic operations per logged gate. The private test point above uses the full exponents. At recovery points, the ordinary left values and the right derivative leaves are prepared before the call loop as described above. Only the right operand of a pairing can contribute a derivative in $r$, as every G1 value is independent of $r$. For each of the at most two trial expressions, traverse the resulting straight-line expression log backwards. A sum or scalar multiplication adds the adjoint times the corresponding scalar derivative to the adjoint of each predecessor. A pairing uses the evaluated first operand as its derivative with respect to the second. For a predecessor that is an input leaf, skip it if its derivative is zero in the current sector. Otherwise it is a right coordinate of type $R_{c,j}$ with derivative $\lambda_c$ times the coordinate vector for its index $j$; directly accumulate the adjoint contribution times this scalar in coordinate $j$ of the gradient. This is at most three field operations for each of two precursors: a product by the gate derivative, an additional product for a leaf, and an accumulation. A non-leaf involves just the first product and accumulation. The references in the stored log give direct accesses to indexed registers, and each field operation computes its result in its destination register. Neither uses a label-table lookup. Initialize all node adjoint registers to zero before each reverse pass, using one field write per node and pass, then set the starting adjoints for the trial. These updates compute the derivatives by the chain rule in reverse order. Each recovery point therefore costs at most $3+2(6+1)=17$ operations per call for both expression trials. Initializing the output vectors and the at most two starting adjoints per trial is fixed postprocessing. Including six passes, the call bound is at most $24+2\cdot 8+2+2+6\cdot17=146\le148$. A fresh key-oracle answer takes one lookup, sample and insertion. A fresh seed-oracle answer replaces its one sample by $d_R$ coordinate samples. This gives $(d_R+5)Q_H$ when each oracle has at most $Q_H$ queries.

The fixed work uses at most eight evaluated points. At each, evaluating all QAP polynomials and preparing their powers and corrections costs $O((N_\star+n)D)$. The scalar factors and the single public seed row are linear in the internal dimension plus the matrix width $\ell+1$, which is below $2D$ on the scored branch. At postprocessing, normalizing a nonzero recovered gradient and checking its Boolean and exterior constraints takes $O(N_\star D)$ by direct evaluation. Generic label records, public parameters and transcript initialization cost $O((N_\star+n)D+\mu)$. Lifting is needed at most once per tried expression. Thus the displayed $C_R$ also holds for these arrays.

For one independent entry its nonzero Frobenius image is a basis. For two independent entries the degree-two Moore determinant $a,b$ is $ab^q-ba^q\ne0$, since its vanishing would put $a/b$ in $\mathbb F_q$. Frobenius preserves nonvanishing, so the same test applies to the shifted pair of powers.

### Classification on the complete physical tied-stack domain

The three emitted cells have the actual degree-two form $z=e_0+Ta$ and involution $\sigma(T)=-T$. A tied triple has scalar symmetric matrices $U_0,U_1,V_0$, with representatives $U=U_0+TU_1$ and $V=V_0$. The three protected relations in this degree reduce to $U\sigma(z)=Vz$, the identity $Uz=Uz$, and the first relation in reverse order. The honest tied triple of a normalized Boolean vector $w$ has representatives
\[
 U=z(w)^2ww^\top,\qquad V=z(w)\sigma(z(w))ww^\top .
\]
In each of the four actual sectors, the row space is the joint span of its three matrices and each linear test is applied separately in every cell. The following classification covers the full tied domain in every sector regardless of fiber mass.

Let a tied triple pass Booleanity and have row space $\mathcal V$ of dimension at most three with no form-kernel vector. Then the triple is a linear combination of honest tied triples of Boolean vectors in $\mathcal V$ with homogeneous entry one. If its matrices also pass the exterior tests, every such representation has nonzero coefficients only on witnesses. Here no rank-one premise is part of the theorem.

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

For each Booleanity test $f$ and, when applicable, each exterior constraint test $f$, evaluate the linear functional $f$ on both representatives. Because $h_0,h_1$ span, vanishing says $\sum_\delta c_\delta f(w_\delta w_\delta^\top)p_\delta=0$. The chosen vectors $p_\delta$ are independent. Hence every nonzero coefficient corresponds to a vector for which all those tests vanish. Its homogeneous entry is one by construction. Every possible normalized Boolean vector in $\mathcal V$ is already among the one or two pivot assignments enumerated here. In dimension one there is no nonzero vector with zero homogeneous entry. In dimension two a nonzero Boolean vector with zero homogeneous entry could have only pivot values $(0,1)$, since $(0,0)$ would give the zero vector. Its square matrix is independent of the two square matrices from $(1,0)$ and $(1,1)$: the off-diagonal entry isolates $(1,1)$, then the two diagonal entries isolate the others. Its nonzero form value by injectivity means the coefficient of its square in the $U$ representative forces its scalar coefficient to be zero, even in a representation that initially includes that candidate. A zero vector contributes the zero honest stack and is deleted from an indexing set of assignments. Thus all coefficients on actual nonzero Boolean assignments are uniquely determined and each nonzero one is a witness whenever the triple passes the exterior tests. This proves classification on the full physical tied-triple domain.

The view gives all four actual tied sectors on every identity. The separate rank bound applies to their combined stack. The three off-diagonal sectors vanish on every good mark by the proof above.

## Amendment P1

Require $\Delta\le D$, $J=\lceil(D-1)/\Delta\rceil+\lceil\nu n_{\mathsf c}/\Delta\rceil$, $J'=1$, $\nu\mid\Delta$, and $n\le D$. These are $J_Q$ quotient chunks of length $\Delta$ spanning $[0,D-1)$, and $J_R$ remainder chunks spanning $[0,\nu n_{\mathsf c})$. The quotient right multiplier has degree $D$; the remainder right multiplier has degree $D-\nu n_{\mathsf c}$. A complete allowed interval therefore produces terms of degrees at most $2D-2$ and $D-1$, respectively, when truncated at the supported coefficient lengths. The formal comparison permits every padded position. The ceiling definition gives $(J_Q-1)\Delta<D-1$. This bound on the integer highest quotient shift is at most $D-2$, so its right source polynomial part has degree at most $2D-2$. Likewise the highest remainder shift satisfies $(J_R-1)\Delta<\nu n_{\mathsf c}$, so its right source polynomial part has degree below $D$. The bounds in C7 apply before imposing any honest coefficient restrictions. All shifts are multiples of $\nu$.

## Amendment n1

For $L=N+10319$ internal coordinates including zero, put $S_0=\lceil(D-1)/\nu\rceil$ and take
\[
 n_1=4L+S_0+\Delta-\Delta/\nu+5 .
\]
Transmit the common $[L_i]_1$ and the three $[M_{c,i}]_1$ arrays. For the sparse quotient powers send $[\zeta_0\tau^{\nu j}]_1$ for $0\le j<S_0$. For non-sparse exponents send $[\zeta_1\tau^a]_1$ for $1\le a<\Delta$ with $\nu\nmid a$. Since $\nu\mid\Delta$ there are $\Delta-\Delta/\nu$ such entries. The five fixed tag entries below are each at scale $\zeta_0$. These exhaust the first-group ciphertext slots.

The second-group factor arrays are the three $[R_{c,i}]_2$ and the one shared $[S_i]_2$. For $J_Q=\lceil(D-1)/\Delta\rceil$ and $J_R=\lceil\nu n_c/\Delta\rceil$ send for each $c$
\[
 [s\alpha_c Z_*(\tau)/\zeta_0]_2,qquad
 [s\alpha_c Z_*(\tau)\tau^{j\Delta}/\zeta_1]_2\ (0\le j<J_Q),\qquad
 [s\alpha_c Z_0(\tau)\tau^{j\Delta}/\zeta_1]_2\ (0\le j<J_R).
\]
Their count is $3(J+1)$ with $J=J_Q+J_R$. Send the three right $[\lambda_c]_2$ slots and the two nonkey correction slots of C7. An optional generator repeat makes the second-group count even as specified in n2. Each transmitted source slot uses one fixed-base generator multiplication, including the optional padding. There is one target ciphertext element $[h\kappa]_T$, the seed and the masked message. The key itself uses a fixed-base exponentiation at $\kappa$. The source generators come from setup.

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

For the baseline and each direction, divide its quotient polynomial into powers divisible by $\nu$ and those not divisible. The former are evaluated by an MSM on the sparse powers. Chunk the remaining exponents at multiples of $\Delta$ and evaluate a separate MSM on the non-sparse powers for each chunk. Similarly chunk the entire remainder, which is non-sparse in residue modulo $\nu$. Pair each resulting left element with the weighted right correction bases as specified below. The five fixed values combine at the sparse scale and pair with the same sparse right base, so they supply $s\sum_c \xi_c\alpha_c Z_* F_v(\tau)$ without demanding sparse support of the fixed $F_v$ itself. Subtract these products from the weighted factor pairings. The resulting actual corner value is exactly the one in C7. At most four variants need an entire correction, all sharing one third tag. The other tag variants needed for primary selection use only the first left sum.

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

For either truncation, split the varying and fixed factors at $Y^{1024}$. The required terms are $A_0H_0+Y^{1024}(A_0H_1+A_1H_0)$, with block degrees at most 1023. Two forward transforms of length 2048, three pointwise products with fixed spectra including normalizations, and the two needed inverse prefixes compute them without wrap. The degree bound is 2046. The nonunit twiddle count $R(B,i,o)$ for input prefix $i$, output prefix $o$ is zero when either length is zero or $B\le2$. Otherwise, split even/odd, take both subtransforms through the prefix $\min(o,B/2)$, and charge that prefix minus one nonunit products when the odd part is nonempty. Its exact values at the low product lengths are $(9217,9058,9217,9058)$ for truncation 1889 and $(9217,8861,9217,8861)$ for 1692, in forward-forward-inverse-inverse order. They give respectively $42694$ and $42300$ products including pointwise work, and $2048(42694+42300)=174067712$ products in total. These are the same independently certified radix-two counts as in the source.

Adding gives the complete QAP scalar subtotal
\[
 380625507+65800555+174067712=620493774 .
\]
The seed-row witness sums use only additions, and the weights require one square and one product by five per corner plus additions. Additional scalar setup for the decoder uses at most $10000$ products, including a 508-product inverse for the key weight, the prior two generic inverses, and binary exponentiation for the public center arithmetic. Integer index checks and sampling use no field multiplications. Thus the scalar decoder workload outside group and search is at most $620503774$, which is below the checked ledger constant $620998724+33n^2+81936K_2+5k$ in I3. The guarded budget is $632000000+m$. The three cells reuse the identical scalar correction polynomials for each corner, and their right-group weight multiplications are charged in dec_msm_g2.

### Actual tag choice and recovery

Try the third tag $t'=0$ first and $t'=1$ only if the first trial fails. For each value set $c=(w,0,0,t')$, $a'=(w,1,0,t')$ and $b'=(w,0,1,t')$. Test their three $[L(\cdot)]_1$ sums for nonzero. Use that triple if all are nonzero. Only one triple and its target $v=(w,1,1,t')$ need full values and long scalar quotient work. If both triples fail, use the evaluation-point fallback below. By C7 the protective weighted scalar $\Lambda$ never vanishes, so the selector depends only on $y$; the sampled search residues stay independent of this selection.

For each of the four selected corners $x$, compute $u=a\cdot x$ by adding the selected seed digits and compute the three weights $\xi_i(x)$. Sum the $R$ arrays on $x$ and take their three-term weighted right MSM. Pair it with $[L(x)]_1$. Combine the three $[M_i(x)]_1$ sums with weights $\xi_i(x)$ by a three-term left MSM and pair once with the shared $[S(x)]_2$. For each quotient or remainder block combine its three right bases with a three-term right MSM using the same weights and pair once against the corresponding left value calculated above. The shared tag directions enter those left values identically in all three cells. For the target corner only, combine the two nonkey corrections with weights $\xi_1(v),\xi_2(v)$ and pair with the left generator to remove them. The final full corner value is the C7 exponent $s y(x)\Lambda(x)(r(x)+a\cdot x)+d_x\xi_0(x)\kappa$. Its base $P_x$ is obtained by one pairing of $[L(x)]_1$ with the right three-term weighted sum of the published $[\lambda_i]_2$ slots.

For the three zero-key corners the exponents are precisely logs at those nonzero bases. The center for $c$ is $c_c$ from Bsearch. Start its centered search by subtracting $(c_c+a\cdot c)P_c$. After recovering $r(c)$, start each increment at its own base after subtracting the multiple with scalar $r(c)+a\cdot x+\lfloor(G+3)/2\rfloor$. These are the unchanged two centered increments, since the sampler shifts vanish on completed witnesses. Reconstruct $r(v)=r(a')+r(b')-r(c)$ and subtract $(r(v)+a\cdot v)P_v$ from the target corner. The remainder is $\xi_0(v)[\kappa]_T$. Divide by nonzero $\xi_0(v)$ to query the key oracle. This works also when $P_v$ vanishes. The four outputs and the actual returned search integer are as below.

### Exact evaluation-point fallback

If both triples have a zero first-source search base, use the following mode of the same search. The non-sparse list contains $P_1=[\zeta_1\tau]_1$ and $P_2=[\zeta_1\tau^2]_1$ because $\nu=2048$ and $\Delta\ge\nu$. Check whether $P_1$ is zero. When it is, $\tau=0$ since $\zeta_1\ne0$. In that case use $E_*=[s\alpha_0Z_*(\tau)]_T$ obtained by pairing the sparse entry $[\zeta_0]_1$ with its published matching right correction. Return the integer $j=0$ and use the target $K=E_*/((-\rho)Z(\rho))$. Its denominator is nonzero since $\tau=0$ is outside the QAP points on this branch.

When $P_1\ne0$, pair $P_1,P_2$ with the existing unshifted non-sparse quotient right correction $[s\alpha_0 Z_*(\tau)/\zeta_1]_2$. These pairings give $E_0=[s\alpha_0Z_*(\tau)\tau]_T\ne0$ and $E_1=[s\alpha_0Z_*(\tau)\tau^2]_T$. The group has prime order $q$, so $jE_0=E_1$ has a unique solution $j$ in $[0,q-1]$, the representative of $\tau$. At stage $h$ set $w=2^h$, tabulate $iE_0$ for $0\le i<w$, and test $E_1-k wE_0$ for $0\le k<w$. Verify index $kw+i<q$. The first stage with $w^2>j$ suffices. Use one generator inverse across stages and at most $h$ doublings to prepare each inverse stride. The traversal counts at most $4w$ target operations per stage and fewer than $16\sqrt{j+1}$ over all stages. After this mode returns $j$, compute
\[
 K=\frac{E_0}{j(j-\rho)Z(\rho)} .
\]
Here division of a target-group element by a scalar means multiplication by its field inverse. This denominator is nonzero. In both modes $K=[s\alpha_0 L_\rho(\tau)]_T=[\kappa]_T$ because $Z_*=(X-\rho)Z$. Query the key oracle at $K$ and recover the message. These operations use the actual existing transmitted entries, including at any prescribed admissible placement. There are at most two pairings on this path and no source MSMs. The ordinary mode returns the three centered logarithms $T=(t_0,t_1,t_2,0)$, while the evaluation-point mode returns $T=(0,0,0,j)$. The single signed result is the largest-magnitude component, with a fixed tie convention. The bounded witness logs retain their integer range $B_{\rm search}$. The separate fourth coordinate has the exact index range $[0,q-1]$. The search ledger covers both modes.

## Amendment n2

Four right factor arrays of length $L=N+10319$, $3(J+1)$ right correction bases, the three $\lambda$ slots and two nonkey correction bases are transmitted. Append a generator if the count is odd. Thus $n_2=\lceil(4L+3(J+1)+5)/2\rceil$, with exactly $2n_2$ slots.

## Amendment dec_sum_g1

For the tariff's $\lfloor N/2\rfloor$ exterior ones, each of the four left arrays uses at most $(N+1)/2+10315$ additions for the completed ordinary witness. Add at most 24 per array for the trial tag sums and all four full corners. Each tag direction enters at most two corners, costing at most $4J_Q$ additions in the non-sparse lists. All sparse combinations and fixed-term adjustments fit in 64 additions. The bound is $4((N+1)/2+10339)+64+4J_Q$. For a different exterior weight replace the first term by its actual count; the algorithm and identities are the same.

## Amendment dec_sum_g2

Each of the four right arrays uses at most $(N+1)/2+10315$ additions for the completed ordinary witness, plus at most 12 for the tags on the four full corners. Allow 50 additional fixed additions; the weighted sums below are separately charged as MSMs. Thus the bound is $4((N+1)/2+10327)+50$.

## Amendment dec_msm_g1

The shared baseline quotient and two direction quotients use at most $3(D-1)$ slots. The shared remainder uses at most $(\nu-1)n_c$ slots. Each quotient or remainder left value is computed once and paired with the weighted right value. Four three-term weighted $M$ sums add 12 slots. The total left MSM length is $3(D-1)+(\nu-1)n_c+12$.

## Amendment dec_msm_g2

For each of the four full corners compute one three-term $R$ sum, one three-term $\lambda$ sum, and one three-term right base sum for each of the $J+1$ correction positions. The nonkey target correction takes two further terms. Thus the total right MSM length is at most $4(3(J+1)+6)+2$.

## Amendment dec_pairings

Each full corner uses two factor pairings, one search-base pairing and $J+1$ correction pairings. A final pairing subtracts the combined nonkey correction on the target corner. The other potential triple needs only first-group zero tests. The rare fallback independently costs at most two pairings and does not use ordinary corner evaluation. The bound in both modes is $4(J+4)+1\le2420$.

## Amendment search_spread

Put $N_o=N+10315$ in this section. Write $u$ for the integer sampler vector of Bsearch before reduction into the field. Its logs agree with those of the emitted vector on the completed witness and all its tags.

### Guessing probability for the centered sampler

This gives the amended stack and cutoff definitions and the corresponding Lemma 4.5. On internal coordinates let $W$ be the vertical concatenation of any finite family of matrices. Its rank $d$ is the dimension of its row space, and $\operatorname{gp}(W)=\max_y\Pr[Wr=y]$ for the emitted shifted sampler. Passing means that each matrix is symmetric and passes the Booleanity and constraint tests in D; usable for the one-cell branch means passing with a tied lift as defined and proved in C7; the lower-cutoff argument guarantees such a lift for every good raw stack.

Use the original raw threshold and a separate comparison cutoff. A raw stack is heavy when $\operatorname{gp}(W)>\theta=1/(2g)$ and light for this definition otherwise. This definition applies to every raw stack, including matrices that fail Booleanity or another passing test. Below we establish Lemma B.8 universally on exactly this heavy domain using the actual costed Euclidean instance. For the generic monitor and P5, a separate designation of a low-fiber expression means $\operatorname{gp}(W)\le\theta_c$, where $\theta_c$ is the new comparison parameter appearing in $E$. A good first mark requires the actual formal identity, usability derived in C7, and $\operatorname{gp}(W)>\theta_c$. In particular good first marks are allowed in the entire interval $(\theta_c,\theta]$. Their extraction proof is given explicitly in Targets. The named heavy assertion uses the higher raw threshold throughout.

The arbitrary-stack pivot bound and its homogeneous improvement are proved in Bsearch for these widths. The raw and usable cases are proved in msis_bound. In the formulas below $G$ is the width of the tag draws, with completion widths $G_{\rm pad}=\kappa_p g$ for 9287 slots and $g$ for 1028 slots, and $G_\diamond$ is the diamond width. The honest logs use the mixed-width integer sampler before the field shift, which cancels on the completed witness.

Put $\sigma_0=g\sqrt{N/48}$ for the exterior-only reference and
$\sigma_F=g\sqrt{(N+\frac{204237191454837617}{500000000000})/48}$ for the primary upper deviation. Let $C_A=16299/10000$. Here $\kappa$ and $\kappa_\diamond$ are fixed as in Bsearch. For the primary unrounded variance, the coefficient of $g^2/48$ is bounded by $N+9287\kappa_p^2+1028+2\kappa^2+4\kappa_\diamond^2=N+\frac{204237191454837617}{500000000000}$.

The amended spread is
\[
 \max\left\{\sqrt{(\sigma_F+3/2)^2+g^2/2^{236}},
 \sqrt{(\sigma_F+3/2)^2+G^2+g^2/2^{236}+135},
 \left[\frac{20}{37}\left(\frac{10001}{10000}
    (C_A\sqrt{\sigma_F}+(12593/5000)\sqrt{G/2})+\mathrm{1320000}\right)\right]^2 \right\}.
\]
For ordinary search its record consists of the anchor and the two centered tag increments (with a zero fourth entry). The selector tries third tag zero first and depends only on the independent first-group linear bases. It does not use sampled search coordinates. On the primary branch the anchor has second moment at most $(\sigma_F+3/2)^2$ by Bsearch. The sum of the two squared increments is at most $G^2$ since each has magnitude at most $(G+1)/2$. In the secondary ordinary case add $4G^2/48$ to the unrounded upper variance of the anchor to account for tag three. For the fixed admitted shape, the resulting anchor second moment plus $G^2$ is below $25000g^2$. Indeed the exact unrounded variance coefficient uses $(N+9287\kappa_p^2+1028+6\kappa^2+4\kappa_\diamond^2)/48=26695584582571453/1600000000000<17000$. With rounding its squared contribution is less than $(17000+1)g^2$: the extra amount is at most $3g\sqrt{17000}+9/4<g^2$ for $g\ge2^{64}$. The two increments contribute at most $G^2$, and $(17000+1+\kappa^2)g^2<25000g^2$. Its rare contribution is therefore below $3\cdot25000g^2/q<g^2/2^{236}$ by $q>2^{253}$ and $3\cdot25000<2^{17}$. The target's own centered log has the same primary bound without the increment contribution, and the same secondary bound. The rare evaluation-point mode has probability at most $9/q^2$ by Targets and returns a fourth entry below $q$. Its contribution to the second moment of the actual signed search result is less than $9<135$. It does not change the independent witness-sampler target-log bound. These estimates prove the first two terms of the displayed spread for the actual returned signed integer and the target log.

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
Multiplying by the preceding Gaussian factor $e^{-b_0t^2/2}$ gives a normalized Fourier integral error at most
\[
 \frac{2}{\pi}\frac{\sum_i v_i^2}{8}
       \int_0^\infty t^2 e^{-t^2/5}\,dt
 <\frac5{12\cdot20000}.
\]
The Gaussian integral is $\sqrt\pi/[4(1/5)^{3/2}]<5$, by squaring and using $\pi<16/5$ from the explicit Machin bound below. Hence the sum of these two integral bounds is less than $1/24000$. The identity for $(|x|-v)_+$ gives an expectation error at most $1/24000$ for every $v\ge0$ between $Y=(S+T)/\sigma$ and a standard normal.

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
   \varphi\bigl((k-\mu_K)/s_K\bigr)\right|<1/100000 .
\]
Indeed the centered characteristic function $\Phi(t)$ of $K/s_K$ is the product of factors $\operatorname{sinc}(w_i t/(2s_K))/\operatorname{sinc}(t/(2s_K))$ for its widths. Reflecting a sign preserves the centered factor. Orthogonality on $[-\pi s_K,\pi s_K]$ gives the integer mass times $s_K$ as its normalized Fourier integral. The normal density has the corresponding integral with $e^{-t^2/2}$ on the real line. Bound their absolute difference by the integral of the absolute differences with factor $1/\pi$ on the positive half.

For $|x|\le1$, $λ(x)=\log\operatorname{sinc}(x)$ lies between $-x^2/6-x^4/60$ and $-x^2/6$. The upper bound follows from the analytic sinc inequality. For the lower bound use $\operatorname{sinc}(x)\ge1-x^2/6$ and $\log(1-y)\ge-y-y^2/(2(1-y))$ at $y=x^2/6\le1/6$, from its series. On $0\le t\le30$, all factor arguments are at most $14\cdot30/(2\cdot240)<1$. The quadratic log terms sum exactly to $-t^2/2$. The error in the log has absolute value at most $t^4/180000$: its coefficient is at most
\[
 \frac{19000000}{960\cdot250^4}<\frac1{180000}.
\]
Its positive part, which can only come from the denominators, is at most $(N+A+2)t^4/(960s_K^4)<t^2/100$. Thus exponentiation bounds the normalized integral over this range by
\[
 \frac1{180000\pi}\int_0^\infty t^4e^{-49t^2/100}\,dt
 =\frac{3\sqrt\pi}{8(49/100)^{5/2}\cdot180000\pi}
 <\frac5{540000}.
\]

For $30\le t\le300$ keep only the $N$ exterior factors. Their arguments have absolute value at most $300/(2\cdot240)<1$, and their variance fraction is
$N(g^2-1)/(12 s_K^2)>(N-1)/M>2/5$. The upper log estimate and denominator error at most $t^2/30$ give exterior product at most $e^{-t^2/6}$. The integral over this range is below $270\cdot2^{-150}$. For $300\le t\le2000$ the exterior numerator argument is at least $1/2$. Its sinc absolute value is below $24/25$ by the Taylor bound at $1/2$, monotonicity up to $\pi$, and $1/\pi$ afterwards. The denominator is above $99/100$, since its argument is below $5/g$. The ratio is therefore below $97/100$. The integral is less than $1700(97/100)^N<2^{-100}$, since $(100/97)^{100}>2$ by its linear binomial term. For $2000\le t\le\pi s_K$, the denominator sine at $t/(2s_K)$ is at least $t/(\pi s_K)$ by concavity on $[0,\pi/2]$. Hence each exterior factor in absolute value is below $1000/t$, since $s_K/g<300$ and $\pi<16/5$. This last tail is at most $1000\cdot2^{-(N-1)}/(N-1)$. The normal tail beyond 30 is bounded by $e^{-450}/15$ using $t^2/2\ge15t$. Summing these explicit bounds proves the local estimate.

### Uniform local comparison for the exact anchor

Let $s=s_K/2$ and $D_\diamond=u_\diamond-\mathbb E u_\diamond$. Each value $X=x$ corresponds, conditional on the diamond draw, to two consecutive $K$ values by the ceiling identity. After normalizing by $s_K$ their deviations from the mean differ from $(x-D_\diamond)/s$ by at most $3/s_K$, since the public center rounds down by less than one. With $\widehat\sigma=b^2/A_*$ for the width below, the local bound already established gives
\[
 \left|\widehat\sigma\Pr[X=x]
 -\frac{\widehat\sigma}{s}\,
      \mathbb E\varphi\big((x-D_\diamond)/s\big)\right|
 \le \frac{\widehat\sigma}{s}\left(\frac1{10^5}+\frac3{s_K}\right).
\]
Here $|\varphi'|\le1$ by its derivative $-z\varphi(z)$ and $\varphi(0)<2/5$.

Replace $D_\diamond/s$ in the expectation by an independent centered normal of the same variance $v$. The odd moments through degree three vanish on both sides. Also $|D_\diamond/s|<1/19$ because $G_\diamond<(53/4)g$ and $s_K>257g$. Thus $v<1/(3\cdot19^2)$ from the exact variance of a uniform integer interval. The normal fourth moment is $3v^2$ by two integrations by parts. The fourth derivative is $(z^4-6z^2+3)\varphi(z)$, whose absolute value is less than six: for $j=1,2$ maximize $z^{2j}e^{-z^2/2}$ at $z^2=2j$ and use $e>2$. Taylor's degree-three remainder therefore bounds the replacement error by $(19^{-4}+3v^2)/4<1/(3\cdot19^4)$.

The convolution with the replacement normal equals $(s/\widetilde\sigma)\varphi(x/\widetilde\sigma)$ by completing the square in the Gaussian integral, where $\widetilde\sigma^2=s^2+(G_\diamond^2-1)/12$. The exact width expression gives $\widetilde\sigma^2=\sigma_F^2-(N+A+6)/48$. For $b=\lceil\sqrt{A_*\sigma_F}\rceil>2^{24}$, the rounding gives $\widehat\sigma/\sigma_F<1+2^{-22}$, since its ratio is at most $(1+1/(b-1))^2$. The omitted variance gives $\sigma_F/\widetilde\sigma<1+2^{-64}$ from $g\ge2^{64}$. Consequently $\widehat\sigma/\widetilde\sigma<1+2^{-21}$ and $\widehat\sigma/s<1001/1000$ by $s_K>(1999/1000)\sigma_F$. To compare the scaled densities, the derivative of $r\varphi(rz)$ in $r$ is $(1-r^2z^2)\varphi(rz)$ of absolute value below one, using $z^2e^{-z^2/2}\le2/e$. Together these bounds give uniformly in $x$
\[
 \left|\widehat\sigma\Pr[X=x]-\varphi(x/\widehat\sigma)\right|
 \le\frac{1001}{1000}\left(\frac1{10^5}
           +\frac3{257g}+\frac1{3\cdot19^4}\right)+2^{-21}
 <\frac1{60000}.
\]

### Four staggered anchor streams and ordinary tails

Use $A_*=25/16$, $b=\lceil\sqrt{A_*\sigma_F}\rceil$, and cutoffs $U=42/25$, $V=14/5$. The signed centers through index $t_A=\lfloor Ub/2\rfloor$ are the same $C_i=2bi+(i-1)1_{i\ {\rm odd}}$ and $-C_i$ as in the increment construction below. At higher indices use $C_i=2bi$ and its negative. Center zero is emitted once, and the remaining centers are interleaved by ordinal $2i$ or $2i+1$. Only pairs among the staggered prefix use midpoint comparisons. Retain centers up to distance $B+3b$ with the same order, so every valid $x\in[-B,B]$ has a nearest center. For integer recovery the total possible difference $4B+6b$ is below $q$ by $B<2^{169}$, $b^2<205g$ and $g<2^{100}$. The width bound follows from $\sigma_F/g<130$, $A_*=25/16$, the ceiling, and $g\ge2^{64}$. The transition to the regular tail has positive gaps because $t_A<b$, and every gap is at most $2b+t_A+2$.

At giant time $u$ insert through ordinal $bu$. Insert babies through index $bh(u)$, where $h$ is the polygonal path with vertices
\[
 (0,0),\ (11/25,19/50),\ (7/10,79/100),\ (1,79/100),\
 (42/25,11/10),\ (54/25,67/50),\ (14/5,71/50).
\]
Use babies first at ties. At $V$ add two final baby indices and then keep the baby radius fixed. Since $71/50=1+U/4$, the final radius exceeds half of the greatest gap. All exact known comparisons use the trace dictionaries and verified integer candidates below. Each newly generated giant is a term of one of the four signed staggered streams or one of the two regular tail streams.

### Bound on anchor prefix survival

In normalized coordinates put $\xi=d/b$, $\eta=(x-bd)/b$ for the gap with lower index $k=(d-1)/2$, where $d$ is odd. The ideal distance to the nearest center is $1+\xi/4-|\eta-\xi/4|$ if $k$ is even and $1-\xi/4-|\eta-\xi/4|$ if $k$ is odd. The midpoint index construction below uses only the displayed center identities and is valid for every $0\le t<b$, independent of the increment-specific terminal limit. Apply it to both signs up through index $t=\max(0,\lfloor(b\,\min(u,U)-8)/2\rfloor)$. The certified integers $r=x-bd$ satisfy $(d-t+1)/2\le r\le(t-1)/2$. Consequently their normalized interval is the ideal interval centered at $\xi/4$ of radius $(\min(u,U)-\xi)/4$, with at most four grid units of clipping at each end. This is inside both ideal gaps, since the half-length is at most $U/4<1-U/4$. Its central location implies that the union of ordinary hits at radius $h$ and midpoint hits leaves length
\[
 2(1-\min(u,U)/4+\xi/2-h)_+\quad\hbox{or}\quad
 2(1-\min(u,U)/4-h)_+
\]
in the two ideal gap types, respectively. This follows by taking the smaller of the centered midpoint interval and the centered interval where the ideal distance exceeds $h$. The ordinary tail after $U$ has full gap coverage because there $h\ge11/10>1$.

For a standard normal put $F(t)=2\int_0^{A_*t}\varphi(z)\,dz$, $t=\min(u,U)$ and $c=1-t/4-h$. The ideal survival is
\[
 S(u,h)=1-F(u)+J(t,h),\qquad
 J(t,h)=A_*\int_0^t \varphi(A_*\xi)\big((c+\xi/2)_++c_+\big)\,d\xi.
\]
The factor in the integral uses odd-index gaps of both parities and both signs. For a positive gap the width is $b$ times its normalized length, and the number of gaps per unit of $\xi$ is $b/2$. The negative side doubles this count. The sum of the two parity lengths divided by two yields the integrand. The first term is the normal mass beyond the giant reach. The expression for $u\ge U$ uses the same midpoint prefix and full ordinary coverage between $U$ and $u$.

Here is an explicit rounding bound for the survived prefix. Work with the covered part of every complete gap through the safely emitted centers. The endpoints of the irregular gaps move by at most two integer units against their ideals. The radius floor moves the endpoints of ordinary parts by at most one each. The midpoint interval loses at most eight total units to clipping and rounding its endpoints. Losing endpoints of these at most three covered intervals costs at most six more integers. Hence the discrete count per gap is at least its ideal covered length times $b$ minus 40. In a regular complete gap beyond the switch all entries are covered once its two centers are present. Omit gaps crossing the switch or the terminal small margin. The gap length is below $4b$, and within a gap $|x-bd|\le2b$. The density $\varphi(A_*x/b^2)$ varies there from $\varphi(A_*\xi)$ by at most $2A_*/b$, using $|\varphi'|\le1$. Thus a complete gap loses at most $40(2/5)+8A_*<29$ from replacing its weighted count by the ideal length times the density at $bd$. Across both signs through $V$ there are at most $Vb+4$ gaps and the sum is divided by $\widehat\sigma=b^2/A_*$, so this loss is below $130/b$.

For the alternating-gap mesh the covered length in either parity is at most three and is Lipschitz in $\xi$ with constant at most two, since the positive part is one-Lipschitz and the ideal gap endpoints have slopes of absolute value at most one half. Multiplication by $\varphi(A_*\xi)$ gives Lipschitz constant below six by $3A_*+2(2/5)<6$. Group adjacent samples of opposite parities in mesh intervals of length $4/b$. Each pair of weighted samples differs from $(b/2)$ times the integral of their arithmetic mean over that interval by at most $48/b$. The same upper bound works in the tail, where the covered length is constant two and either parity has the same weight. On the positive side there are at most $Vb/4+1$ pairs. After accounting for the two signs, the factor is $2A_*/b$ on the sum of weighted samples, giving error below $106/b$. For the early portion the paired intervals begin at zero and end at least $\min(u,U)-12/b$ since $t\ge b\min(u,U)/2-5$, and dropping one unpaired gap costs another $2/b$. For the regular portion use the complete gaps starting with lower index $t_A+1$ and ending below $\lfloor(ub-8)/2\rfloor$. Their paired mesh starts at most $2/b$ past $U$ and ends at least $u-12/b$. If the regular span is shorter, it is omitted and costs at most the same total width. Thus the omitted normalized lengths sum to at most $26/b$ and their loss is below $A_*(26/b)(3\cdot2/5)<49/b$ after parity averaging and both signs. Boundary duplications at zero cost at most one further sample of mass below $1/b$. The total finite loss is below $290/b$. The local comparison contributes less than $3/20000$, since the compared set has at most $2Vb^2+8b+1$ integer positions and $A_*(2V+8/b+1/b^2)/60000<3/20000$ for $b>2^{24}$. Thus the probability of no hit on the uninterrupted prefix is at most $S(u,h(u))+3/20000+290/b$.

On this path the absolute variation rate of $S(u,h(u))$ is at most six. For $u\le U$, the two terms from differentiating the integration endpoints have sum in absolute value at most $2A_*(2/5)(1+U/4)$, the derivative of $F$ is bounded by $2A_*(2/5)$, and variation in the integrand at fixed $\xi$ is bounded by $1/4+h'(u)$ against total normalized mass at most one. For $u\ge U$ use the same mass bound with derivative $h'(u)$ and $|F'|\le2A_*(2/5)$. All slopes of $h$ are in $[0,2]$. The positive-part functions are Lipschitz, so these bounds hold across their breakpoints as well. Prefix lag of at most two grid time units costs at most $12/b$. Along each linear segment the separate meshes for giant and baby insertions approximate the integral with error at most twelve candidates per mesh per segment: each unit gap in its own index changes the survival by at most six times its width in giant time, and the segment length in giant time is below one. At horizontal segments there are only giant events. Including both meshes, segment endpoints, the main prefix finite allowance below $320/b$, and the two final babies, the total additive error of the charged portion is below 1600, using $V+h(V)=211/50<43/10$.

### Exact normal integral and tail

Write $P_{44}(z)=\sum_{j=0}^{44}(-1)^jz^{2j+1}/(2^jj!(2j+1))$ and $E_{44}(z)=\sum_{j=0}^{44}(-1)^jz^{2j}/(2^jj!)$. Taylor's remainder on $0\le z\le A_*V=35/8$ bounds the exponential error by $10^{45}/45!<10^{-10}$ and the integral error by $5\cdot10^{-10}$. In the integral of $S$, set $L=-2c$ for $c<0$. Subdivide the horizontal part at $21/25$ where $c=0$. For $c\ge0$, $t=u$ and the coefficient of $\varphi(0)$ in $S-1$ is approximated by
\[
 2(c-1)P_{44}(A_*u)+(1-E_{44}(A_*u))/(2A_*).
\]
For $c<0$ use
\[
 -2P_{44}(A_*u)+c(P_{44}(A_*t)-P_{44}(A_*L))
                     +(E_{44}(A_*L)-E_{44}(A_*t))/(2A_*).
\]
Here $0\le L\le t$, and both formulas follow from the positive part in $J$ and $\int z e^{-z^2/2}dz=-e^{-z^2/2}$. The total exponential/integral approximation costs less than $10^{-7}$ after integration, since $V+h(V)<5$, $|c|\le1$ and the absolute sums of the scalar polynomial coefficients in these two displayed combinations are below six.

The upper Machin estimate $\pi<314160/100000$ uses the ninth-degree upper sum for $\arctan(1/5)$ and the cubic lower sum for $\arctan(1/239)$ in $16\arctan(1/5)-4\arctan(1/239)$. Its difference from $314160/100000$ is $24584570819/3359651941406250>0$. The lower estimate $\pi>314159/100000$ was established above. Squaring gives $398941/10^6<\varphi(0)<398943/10^6$ using the two rational endpoints.

For the finite integration, on $[l,r]$ let $h(u)=a u+b_0$. Multiply the displayed integrand by $1+a$. Integrate each power $(\alpha u+\beta)^m$ as
\[
 Q_m=\big((\alpha r+\beta)^{m+1}-(\alpha l+\beta)^{m+1}\big)/(\alpha(m+1))
\]
for $\alpha\ne0$ and $\beta^m(r-l)$ otherwise. For an additional linear multiplier $c_1u+c_0$, replace $Q_m$ by $(c_1/\alpha)Q_{m+1}+(c_0-c_1\beta/\alpha)Q_m$ for $\alpha\ne0$. Otherwise use $\beta^m[c_1(r^2-l^2)/2+c_0(r-l)]$. These finite signed sums rounded up in units of $10^{-10}$ are respectively
\[
\begin{array}{c|c|c|r}
 l&r&a&\text{coefficient upper numerator}\\\hline
 0&11/25&19/22&-1565920699\\
 11/25&7/10&41/26&-7059862021\\
 7/10&21/25&0&-2425664300\\
 21/25&1&0&-3106319131\\
 1&42/25&31/68&-22961042063\\
 42/25&54/25&1/2&-17954220467\\
 54/25&14/5&1/8&-18043416882 .
\end{array}
\]
For each row, the constant term and the 45 Taylor contributions are bounded individually by rounding toward positive infinity after multiplying by $10^{16}$. Their nonnegative and nonpositive contributions and combined upper numerator are displayed below. The last column is the earlier upper numerator times $10^6$ minus this finer numerator, so its positivity gives all seven required rational inequalities.

```text
left right  positive sum       negative sum       upper numerator     gap
0 11/25 2918771173538696 -4484691873009284 -1565920699470588 470588
11/25 7/10 4352143902143502 -11412005923574609 -7059862021431107 431107
7/10 21/25 1642173314049518 -4067837614930054 -2425664300880536 880536
21/25 1 2379635721640985 -5485954853051869 -3106319131410884 410884
1 42/25 77212771108885269 -100173813172237802 -22961042063352533 352533
42/25 54/25 343884908693345479 -361839129161074837 -17954220467729358 729358
54/25 14/5 6359529263262776157 -6377572680145308071 -18043416882531914 531914
```

The following integer-fraction arithmetic gives the entries, including the upward-rounding inequality. In the code `Q` denotes the displayed power integral and `H` the linear-multiplier integral. Each upward rounding uses $-\lfloor-10^{16}v\rfloor$ for the exact signed term $v$.

```python
from fractions import Fraction as F
from math import factorial

path = [(0,0), ('11/25','19/50'), ('7/10','79/100'), ('21/25','79/100'),
        (1,'79/100'), ('42/25','11/10'), ('54/25','67/50'), ('14/5','71/50')]
path = [(F(x),F(y)) for x,y in path]
A,U = F(25,16),F(42,25)
scale = 10**16

def round_up(x):
    return -(-x.numerator // x.denominator)

coarse=iter([-1565920699,-7059862021,-2425664300,-3106319131,
             -22961042063,-17954220467,-18043416882])
for (l,h),(r,k) in zip(path,path[1:]):
    a = (k-h)/(r-l)
    c1 = -a-(F(1,4) if r<=U else 0)
    c0 = 1-h+a*l-(0 if r<=U else U/4)
    T = (A,F(0)) if r<=U else (F(0),A*U)
    L = (-2*A*c1,-2*A*c0)
    def Q(m,z):
        f,g=z
        if not f:
            return g**m*(r-l)
        return ((f*r+g)**(m+1)-(f*l+g)**(m+1))/(f*(m+1))
    def H(m,z,d,e):
        f,g=z
        if not f:
            return g**m*(d*(r*r-l*l)/2+e*(r-l))
        return (d/f)*Q(m+1,z)+(e-d*g/f)*Q(m,z)
    Z = (A,F(0))
    terms = [(1+a)*(r-l)/(2*A) if c1*r+c0>=0 else F(0)]
    for j in range(45):
        m=2*j
        if c1*r+c0>=0:
            v=2*H(m+1,Z,c1,c0-1)/(m+1)-Q(m,Z)/(2*A)
        else:
            v=(-2*Q(m+1,Z)+H(m+1,T,c1,c0)-H(m+1,L,c1,c0))/(m+1)
            v+=(Q(m,L)-Q(m,T))/(2*A)
        terms.append((1+a)*v*F((-1)**j,2**j*factorial(j)))
    bounds=[round_up(scale*v) for v in terms]
    pos=sum(x for x in bounds if x>0)
    neg=sum(x for x in bounds if x<=0)
    old=next(coarse)
    assert pos+neg<=old*10**6
    print(l,r,pos,neg,pos+neg,old*10**6-(pos+neg))
```

For completeness, the enclosure below records every individual evaluated Taylor contribution. Each row lists the constant first and then $j=0,\ldots,44$. Each listed signed integer $w$ encloses its exact scaled contribution in $(w-1,w]$ at scale $10^{16}$. The zero constant is included. The reduced rational sum of the unrounded terms is $n/d$ for the displayed exact numerator $n$ and denominator $d$. The displayed coarse residual is the integer $d v-10^{10}n$ with $v$ the coarse upper numerator from the first table. These are direct positive integer differences, in each case below $d$, so in particular $n/d<v/10^{10}$. This second check uses the exact sum before any termwise rounding.

```text
[0,11/25]
  upper integers = 2624000000000000 -4465583333333333 293751920572917 -19063336658477 1017548581650 -45147280058 1702777100 -55696019 1606049 -41377 963 -20 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0
  exact numerator = -32369905908850454157950634274321466037290664611594954324589651368075958596292489794781119156012679619514013698597164459062620393337111462763597667395025760105702791823623185920601670771413425655153
  exact denominator = 206714847819520693192524874364191959936166118014594910920502706646919623460403565281220616348185544639627118355126619473352008741547842998810570541911778009479155273180553779773345628160000000000000
  coarse residual = 97282071850503249903952005899485403214418588135420181856823262996992948180550072434965260751359536711956038391407814531752405976996271882370957384120600466927803131176247260097232972711530000000000
[11/25,7/10]
  upper integers = 2144000000000000 -11041739583333333 2158936030069987 -364882204644914 48707204456285 -5343651543884 497772387415 -40298513004 2884462550 -184968725 10739412 -569493 27785 -1254 53 -2 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0
  exact numerator = -378943220230051766306683092635072582106780213209461963864769712577981931167684938800925187343659759291226333627903416423940072330570769012666791091186266455275231733867731564475231449452466441013350896429417727582171320682993127
  exact denominator = 536757261090543057596802109980449376448782735306916082575529929925508552895262744364631978680125928380439570877777243262700541362210666451158282860305236144417727972538806056665209525178459557523721762884709620121600000000000000
  coarse residual = 231411688473952179047086215763909047420827008638613509549930119980914348253154791510694843641831970553476971630983045446497001447036698286818479429341128466241267816616827855709814532687320883933248427111891965076331270000000000
[7/10,21/25]
  upper integers = 448000000000000 -3759583333333333 1131523517862956 -297911651493112 61217671107299 -10172019128128 1414291002292 -168949884195 17694519529 -1650409691 138806512 -10632778 747963 -48651 2944 -166 9 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0
  exact numerator = -1794369238192328748734748167962095966853436837691205706587886618409838822004469464370023199868548471342259924679196403775256567894630488686001293634529793490082128645718292194004974933697933583646976547375760201371286053
  exact denominator = 7397434333930466313644988898914091143411394014060106040579238716094219819018979119920701158630114995292109421690956917180550189049393638811837700473492042382372529614092652410145854736910435645323776045875200000000000000
  coarse residual = 6513876667986229233628740015015169703772759789031455509290803768697895970063168367227777864447861350902564210909648431010939800547043808912655191359813292071585598096449991708669799794160419978082967118352860530000000000
[21/25,1]
  upper integers = 0 -4644666666666666 2142561718750000 -786626744915190 226458269546942 -52883100413801 10353905271770 -1743953717058 257751123359 -33946740883 4033195706 -436578856 43409644 -3991961 341490 -27309 2051 -145 10 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0
  exact numerator = -414339167376716875305895605854308745350675594349446440014467316776076962535028079667361463023218490780038226335302102282927061981614716385784633518619195773212350385360379380591273555213451587072806173
  exact denominator = 1333858981799213618876096696494902637157696766608466422076001223496678300726415214978554590931720160400399329903772014509494041946706949020551376947612727437280555352857297334663491721625600000000000000
  coarse residual = 548090687988394171615070747721451013481743166678869831233631104851246017336252749693103458810233204833353625096019696186574885664665880805430157714610312146718715582292221769988788171374461730000000000
[1,42/25]
  upper integers = 0 -44661375000000000 42472351098632813 -36533943193101882 25597889535236190 -15054325670741702 7627616845727027 -3393761537255328 1345238514507269 -480490929963153 156091770347480 -46480279845807 12771298371038 -3256614146310 774514057386 -172554946696 36153038688 -7147948854 1337768847 -237658880 40178694 -6478915 998580 -147390 20871 -2839 372 -46 6 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0
  exact numerator = -456816855003830528131348236227426259522630334591567221080514256835237703761963449340767029537350699181738205719388042054322772819420402834981594494755467555047191513987433389773451224700470091676356951
  exact denominator = 198953015173881194853779099099264893221808134500431373612746970095750454530117865272689422482131099762417839078617544114290872469753215878096854409923591494802239548725502651076036054220800000000000000
  coarse residual = 70141907311161333345795969581163180735705949637991115008047713602229288533681500626116944292056747528177826245236925999231743343314590453312046622288646994985929485559636194736363427253169510000000000
[42/25,54/25]
  upper integers = 0 -45972000000000000 76402481250000000 -110808989617047991 125637583599226816 -116169299251879198 91052030044265054 -62245823982193317 37886328398500245 -20838929167984701 10472600067808274 -4848666805158496 2081583359902673 -833010798420809 312110500014603 -109906522126153 36497288216261 -11463977280599 3415398716750 -967541011029 261227986615 -67361694157 16622578071 -3932425718 893358836 -195194900 41078476 -8337703 1634214 -309677 56797 -10092 1740 -290 48 -7 2 0 1 0 1 0 1 0 1 0
  exact numerator = -174968052142938951577277240249340734340649550584655598631622426870955592173263394655520661769923821484882370644861139055366818070928886179333701745333887330772752833033239823423
  exact denominator = 97452324626080890770922583678970674595530065563403505017616530366507195874720800897909513889293503328969664763324772917823116308225277260615250844602717356582502400000000000000
  coarse residual = 71079864695882742131911900090632655994244890349396363645685414255943775163327645914064025209703917332797041664361076802429108354048987726833728860357826566175777434230000000000
[54/25,14/5]
  upper integers = 0 -56508000000000000 144991668750000000 -338149444158063616 636718227106048948 -997982955443363580 1340453293650009498 -1576758451235517590 1650944648546902892 -1558186418128843765 1339003825184367537 -1056277650395662859 770146822588601775 -522011686851780537 330564503944314878 -196416344144725342 109923940652059624 -58138038630686624 29146447094069769 -13888003122641915 6304957878120463 -2733223905300944 1133697771780587 -450768384910543 172101292266986 -63193542803853 22348675311638 -7622697573901 2510672708713 -799477310106 246396141173 -73573350532 21305217819 -5988600764 1635351539 -434205094 112178410 -28220789 6917885 -1653504 385599 -87784 19522 -4242 902 -187
  exact numerator = -11722486129334738213284981186481867836956565676619766837342136787947149286435360234184455493312619229432277100755402560433016075553247086320646263887338855227121465770243723363
  exact denominator = 6496821641738726051394838911931378306368671037560233667841102024433813058314720059860634259286233555264644317554984861188207753881685150707683389640181157105500160000000000000
  coarse residual = 3455896663938975793605535810904609651178892119232447118318053836325731944651136171893400493065807750457042796712426389820371984318733919128759956615538815704736113630000000000
```

The offset in each row is its left vertex height minus $a l$. The sum is $-73116445563$. Using $\varphi(0)>398941/10^6$ with this negative sum bounds $\int S(du+dh)$ above by
\[
 \frac{211}{50}-\frac{398941}{10^6}\frac{73116445563}{10^{10}}
                              +\frac1{10^7}
 =\frac{13030853090651217}{10^{16}} .
\]

After $V$ only the regular tail giants are needed. The signed ordinal for the nearest center is at most $|x|/b+3$, so the excess beyond $Vb$ is bounded by $(|x|/b-Vb)_++4$. The primary stop-loss calculation above for the unrounded location has error at most $1/24000$ in its true standard deviation, which is at most $\sigma_F\le b^2/A_*$. Rounding changes $x$ by at most $3/2$. Hence the tail contributes at most
\[
 \frac b{A_*}\left(2\varphi(A_*V)+\frac1{24000}\right)+6 ,
\]
by bounding the normal excess above $A_* V$ by the tail absolute first moment $2\varphi(A_*V)$. The exact Taylor bound gives $\varphi(35/8)<1/30000$, verified by $(398943/10^6)E_{44}(35/8)<1/30000$. Combining the integral, the local probability loss and this tail, and using $b\le(5/4)\sqrt{\sigma_F}+1$, gives the anchor coefficient bound
\[
 \frac54\left(\frac{13030853090651217}{10^{16}}
             +\frac3{20000}\frac{211}{50}
             +\frac{1/15000+1/24000}{25/16}\right)
  =\frac{39113629271953651}{24000000000000000}
 <\frac{16299}{10000}.
\]
The finite allowances above, including the rounding of $b$, fit 2000 candidates. Thus the expected primary anchor count is at most $(16299/10000)\sqrt{\sigma_F}+2000$.

### The increments and rare paths

The two primary increments are each uniform on $G$ consecutive integers in $[-A,A]$, $A=G/2$, by independent tag draws and selection using only the first-group tests. Let
\[
 U=13/15,\quad b=\lfloor\sqrt{A/U}\rfloor>2^{24},\quad
 T=\lceil Ub/2\rceil+4,\quad h_0=3U/4=13/20 .
\]
Then $Ub^2\le A<U(b+1)^2$. Use babies $iP$ up to integer radius $b+\lceil T/2\rceil+3$. Giant centers are the two signs of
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

For the secondary branch use the original equally spaced shifted grids, with $r_s=1,b=\lceil\sqrt{G/2}\rceil$ for both increments and $r_s=61/50,b=\lceil\sqrt{(61/50)\sigma_F}\rceil$ for its anchor. Any of these three shifted traversals uses fewer than $16B$ entries, so the secondary branch contributes less than one entry in expectation by $B<2^{169}$, $q>2^{253}$ and event probability at most $3/q$. The primary midpoint width satisfies $b^2\le G/(2U)<8g$. For the secondary widths $b^2<190g$ follows from $(\sqrt{183g}+1)^2<190g$, $\sigma_F/g<150$, $A_*=61/50$ and $g\ge2^{55}$. Thus one always has $2\le b\le B$. Counting the 2000 anchor allowance, two allowances of 512 and the secondary contribution gives an additive bound 3100. The expected primary candidates, summed over both ordinary branches, are at most $C_A\sqrt{\sigma_F}+(12593/5000)\sqrt{G/2}+3100$. The fixed-work accounting below keeps the larger allowance 4353. Early exact termination only discards candidates.

**Proposition 5.7(d).** The independent adaptive traversal below gives $O(\sqrt{\|T\|_\infty}+1)$ pointwise work for the actual log record. Its expected cost is included along with the concurrent projected streams. This gives $O(\sqrt g N_o^{1/4})$ expected group work. Prepare widths, shifts and fixed strides from the known bases before entering [full-search]. In the evaluation-point mode the prescription in n1 has at most $16\sqrt{j+1}$ group operations and a worst-case cost below $16\sqrt q+600$ target operations including final normalization. Its pointwise guarantee is the same since $j=\|T\|_\infty$ in that mode.

### Six-product candidate streams

In multiplicative notation let a stream consist of $X_j=X_0Z^j$ for a fixed stride $Z\ne1$. Form $C(T)=\prod_{r=0}^{11}(T-Z^{p^r})$, with $p$ the BN254 base prime. Its coefficients are in $\mathbb F_p$. Inversion permutes the roots because $p^6\equiv-1\bmod q$, so $C$ is reciprocal with leading and constant coefficients one. Both $Z$ and $Z^{-1}$ satisfy $C$, so the traces $X_j+X_j^{-1}$ satisfy its recurrence. In the fixed native power basis below, project a trace with coordinates $t_i$ to $\sum_{i=0}^{11}t_i a^i$ for private uniform 192-bit $a$. The scalar recurrence is
\[
 s_{j+12}=-s_j-c_6s_{j+6}-\sum_{i=1}^5c_i(s_{j+i}+s_{j+12-i}).
\]
It uses exactly six products per step. Retain each stream's twelve terms while other streams advance. In additive notation the shifted grids use $P,-2bP,2bP$. The staggered primary anchor and increment centers have even-index part $4bk$ and odd-index part $2b+(4b+2)k$. They use one baby stride $P$ and four giant strides of coefficients $\pm4b,\pm(4b+2)$. Their initial targets are the common center-zero target and the two offsets for the first odd centers. The primary anchor additionally uses the two ordinary tail strides $\pm2bP$ with their own starts. All stride coefficients are nonzero modulo $q$ from the bounded widths and $P\ne0$.

Retain all indices in each scalar bucket. For each baby–giant projected match test both bounded answers $c\pm i$ by actual exponentiation. For the primary anchor compare all distinct-center giant pairs in the staggered prefix. For each primary increment compare all its distinct giant centers through the shared giant table. Test each proposed pair midpoint by actual exponentiation. Their centers have the same parity, are distinct and differ by less than $q$. Thus exact trace agreement of distinct giant entries means they are inverses. Equal traces are equivalent to equality up to inversion because each group element and its inverse are the roots of the quadratic with that trace and constant one. A false projected collision cannot change the returned answer. A valid log is unique in the bounded range. The traversal stops at its first verified match, whether it is a baby–giant or a distinct-center giant match. Interleave the adaptive traversal between individual comparison attempts.

The generic-group experiment uses the same schedule with exact inversion-class names and generic scalar-multiplication checks. The ciphertext retains its original 104-bit seed and 104-bit masked message, 13 bytes each, and its native target slot of 384 bytes. Independently of this ciphertext, at the start of decryption draw a uniform private 192-bit integer $a$ for the projection, by reading 192 independent bits. This does not change the transcript of the generic encryption and extraction games. It adds no ciphertext data or field multiplication and each proposed match is still verified exactly, so the returned integer and failure behavior are independent of this decoder randomness.

Fix the ciphertext coins, witness, shift draws and search draws and list the uninterrupted comparisons for each of at most sixteen traversal choices with branch tests removed. In the increment comparisons the verified anchor is the true log. The compared trace vectors are fixed under this conditioning. For unequal trace vectors their projected difference is a nonzero polynomial in $a$ of degree at most eleven, with at most eleven roots among the $2^{192}$ distinct field values. A schedule uses $b+1$ babies and at most $B/b+3$ giants from the spacing and width of the retained shifted grid. Thus $(b+1)(B/b+3)\le16B$, using $2\le b\le B$ and $B\ge4$. A primary increment has fewer than $2b$ baby candidates and fewer than $2b$ giant candidates, by the explicit terminal radius and ordinal limit. All its baby–giant and giant–giant pairs together number at most $8b^2<64g<B$. A staggered anchor has at most $2b$ baby entries and $B/b+10$ giant entries, with $B/b^2>50$ by $b^2<205g$ and the definition of $B$. Thus its ordinary pairs are below $16B$. Its midpoint comparisons use only the staggered prefix of fewer than $2b$ ordinals, for at most $4b^2<B$ pairs. Thus all traversals have at most $20B$ comparisons. Count each pair only once. Early termination only discards comparisons and a false collision cannot affect the next primary candidate. The expected number of false comparisons is below $16\cdot20B\cdot11/2^{192}<1/4$ since $B=B_{\rm search}<2^{169}$ by I4. The bit draws give distinct elements because $2^{192}<p$. These bounds give the integer uniqueness range also used by exact verification.

### Adaptive pointwise traversal

At adaptive stage $j$ set $w=2^j$, tabulate $iP$ for $0\le i<w$ using full twelve-coordinate keys, and double $P$ in two runs of $j$ steps to form $wP,w^2P$. Cache the inverse of $P$ once by the $p^6$ Frobenius map (144 base products) and double it $j$ times for $-wP$. Test $2w+1$ residuals starting at $xP+w^2P$ with stride $-wP$. A baby $i$ at giant $j'$ gives $x=j'w+i-w^2$, covering $[-w^2,w^2+w-1]$. Accept only in $[-B,B]$, uniquely since $2B+1<q$. Each stage costs $O(w)$ at constant table access, and the widths sum to less than twice the last, giving $O(\sqrt{|x|}+1)$ operations.

Execute one bounded adaptive group update or table action initially and per million primary units, stopping at the first valid return. A primary candidate or verified comparison attempt is one unit with bounded cost. Adaptive work of $T$ operations therefore needs at most $10^6(T+1)$ such units. All ordinary traversals retain $O(\sqrt{|t_i|}+1)$ pointwise work. The three public translations, three shifts and all fixed strides are precomputed before [full-search]. Each of the two in-line subtractions of $t_0\Psi$ uses at most $2\lceil\log_2(|t_0|+1)\rceil$ products and a Frobenius inverse, within $O(\sqrt{|t_0|}+1)$. Thus the ordinary line costs $O(\sqrt{\max_i|t_i|}+1)$, including bounded largest-component selection and key recombination. The expected additional verified comparison units are charged below.

**Charged implementation.** For the auxiliary computations use the native degree-twelve target field with a fixed public power basis. Such a basis is obtained by choosing a generator of the cyclic nonzero group and taking its powers through exponent eleven. The basis-change matrices and Frobenius matrices are fixed, so any one map costs at most 144 base-field products. For a product in this basis compute the ordinary product by 144 coefficient products and reduce its top eleven coefficients in descending order using at most twelve products each. Thus at most 276 products suffice; charge 300. The unchanged pairing and shared final-exponentiation tariff remains the protected amount. We additionally charge this full upper bound for the changed target-side accumulations and operations in the traversal, without obtaining a saving in any protected operation. Set $A=147946756881789318990833708069417712966$, so the native BN254 base prime is $p=q+A$. Direct multiplication gives
\[
 A^4-A^2+1=q\cdot21888242871839275213430563804664787404649310511694458087810267520700626816493.
\]
Multiplication by $A^2+1$ shows $p^6\equiv-1\bmod q$, so target inversion uses the corresponding fixed Frobenius matrix.

There are at most seventeen streams. For each, eleven fixed maps produce the twelve conjugate roots. Appending the monic linear factors uses at most $1+\cdots+12=78$ products. Eleven stride products generate the first twelve elements from the start. Form their traces with twelve inverse maps, then project with twelve base products per trace. With eleven base products for seed powers this is $17[300(78+11)+144(11+12)+144]+11=512663<520000$.

The scalar multiples are three center translations, two in-line multiples by $t_0$, two final key multiples, at most fourteen strides, three shift multiples, and at most eight powers for the odd-center offsets and tail starts. The verification of each of at most three true pairs and fewer than $1/4$ false pairs in expectation uses two multiples, so $32+2(3+1/4)<40$. Each uses at most $2\cdot254=508$ products by binary doubling and multiplication.

Outside multiples, streams and accumulations, use one product for each of the three center, three shift, two in-line and one final subtractions, and each of eight odd-center and tail initializations, after inversion when needed. Each finalized sum may use one extra product when starting from the identity or applying its sign. Reserve up to fourteen finalized sums, covering the four base and four full ordinary sums or the fallback sums. This is $3+3+2+1+8+14<400$. Negate signed source inputs before Miller evaluation. The additional accumulator reserve is one product per included pairing, at most 2420. Shared final exponentiation is charged by the protected pairing tariff.

Use at most one map per pairing output, two per finalized sum for conversion around final exponentiation, and one each for the ciphertext target and the returned key. Charge one inverse map per signed multiple, seventeen more for the subtractions and new initializations, fourteen for opposite strides, three stored adaptive inverses, and one extra map as slack. Each adaptive stage reuses a stored inverse. Stream maps were charged above. Thus $2420+28+2+40+17+14+3+1=2525<2560$ in expectation. Remaining table and equality operations consume no field products. The scalar denominators use their separate ledger. The resulting reserve is
\[
 520000+300(40\cdot508+400+2420)+144\cdot2560=7830640.
\]

The primary total is bounded by $C_A\sqrt{\sigma_F}+(12593/5000)\sqrt{G/2}+3100$, including the boundary and secondary allowances. The implementation retains the larger additive allowance 4353 in I3. Adaptive termination can only decrease the counts.

The rare fallback contributes less than two expected scalar products beyond its two pairing tariffs: $300(9/q^2)(16\sqrt q+600)<1$, and a denominator inversion and field preparations costing at most $1000$ products contribute $1000(9/q^2)<1$. The 14-sum and one extra map allowances also cover its target conversions. The adaptive traversal consumes at most one ordinary field operation or table action before primary traversal and after each million primary scheduling units, counting a candidate or a projected pair check as one unit, including both baby–giant signs or the single distinct-center giant midpoint. Charge up to two full target products per such action, including initialization effects that are also covered by the fixed allowance. Relative to the schedule without those attempts, the extra number of adaptive actions is at most the number of additional comparison attempts. Its expectation is below four. At up to 600 base products per action, this adds less than 2400 products. Initialization is already charged above and does not recur. The portion proportional to primary candidate work has relative charge at most $600/(6\cdot10^6)=1/10000$. Including the prior additive candidate allowance 4353, the total fixed charge is bounded by $1320000$ six-product units, as $6(1320000-(10001/10000)4353)>7833042$. No change to the protected six-product tariff is needed, since the changed primary progression explicitly uses exactly six products per update. Actual searches use integer index checks and exact exponentiation to verify any projected match.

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

## Amendment msis_cols

Use $h_{\rm SIS}=\min(\ell,4000000)$. The full published coefficient row remains sampled at every position, including its independently uniform homogeneous column. The ordered active nonconstant positions are exactly $1$ through $N+10318$, all within $h_{\rm SIS}$ by ell. All remaining witness coefficients are zero, including every position beyond $h_{\rm SIS}$. Uniform input to the amended SIS instance programs the first $h_{\rm SIS}$ columns. Sampling the other coefficient positions independently from the same law yields exactly the full oracle and ciphertext distribution, including under repeated queries as in Targets. Assume a nonzero modular form-kernel vector has a nonzero Euclidean-short integer multiple with norm at most $B_{\rm E}$. Its homogeneous coordinate is zero over the integers because $2B_{\rm E}<q$. Pack the active coordinates in the initial challenge columns and zero every other coordinate. This gives a nonzero vector with unchanged norm and satisfies the SIS equation because the coefficient form's nonconstant part is exactly the challenge inner product on that packing. All unused columns enter only as extra independent oracle coins, so the reduction uses one SIS instance of precisely the rank, width, bound and norm scored by the unchanged M1 rule.

## Targets

Fix any admitted parameter set and external system, any admissible points and the stated group and oracle models. Use the degree-two field of C5, positions of n and ell, and the physically tied cell family with shared right factor in C7 and the QAP arrays in n1. The amended inverse theorem on the equal-width reference box is proved in I3, I4 and I6, and msis_bound proves the separate mixed-sampler statement for all raw stacks. Ncmp proves the charged-mark bound. The extractor projects a tagged completed witness to its external coordinates. Encryption, decryption and extraction use the same witness relation, random oracles, coins and budget.

### Correctness with error $2/q$

Fix a witness. Its completion and all eight tag variants are internal witnesses by Bsearch and D. Conditional on the seed and all other scalar coins, each corner's $y$ value is uniform with homogeneous coefficient one. Two distinct corners have a different Boolean coordinate; paired with the homogeneous coefficient their two-by-two determinant is $1$ or $-1$. The first triple thus fails with probability at most $3/q$, and both disjoint triples fail with probability at most $9/q^2$ by the union bound over nine pairs. The $\Lambda$ factor never vanishes. Both events are independent of the search vector. On ordinary selection, n1 recovers all three centered logs exactly, reconstructs the actual target log by the corner identity, and divides the corrected target by nonzero $\xi_0$. If both triples fail, the exact evaluation-point fallback returns the same key. Hence no admissible honest encryption fails. The actual key weight is $\xi_0=1+5(a\cdot v)^2$, which is nonzero for every witness and all coins since $-5$ is nonsquare. Thus decryption fails exactly when the actual key weight is zero, with both events empty, and satisfies the $2/q$ error target.

### Extraction and the reduction

For $Q<2^\lambda$, for each of three sketch indices $j$ draw independent uniform probes $b_{c,j}$ in the internal coordinate space for each cell $c$. Store a G1 record's $L$ coefficient vector, and for a G2 record store the three scalar dot products of its combined $R_c$ coefficients against the corresponding $b_{c,j}$. At a pairing their products give the plain sketches $\sum_c W_c b_{c,j}$ for its three-cell family. GT addition and scaling operate coordinatewise. Initialize source coefficient records by coordinate index and materialize full vectors on first use. Initially received target records and pure guesses have zero sketches. Formally equal expressions have equal stacks by C7. For each considered trial compute the span of its three sketches, scan the at most four Boolean pivot assignments with homogeneous bit one, and reconstruct the full internal vector for each. Reject the candidate unless its homogeneous coordinate is one and every other internal coordinate is exactly zero or one. Verify each exterior constraint on the ordinary projection. Output only a checked projection, or return $\bot$. This full-coordinate check guarantees soundness on arbitrary transcripts, independently of good marks. An update costs $O(N_\star)$ and a fixed number of checks per update cost $O(N_\star+|S|)$. Initialization costs $O(N_\star+L_{\rm labels})$. The full tolerant extractor therefore takes $O((Q+1)(nN+|S|)+L_{\rm labels})$, reads only the answered generic transcript, and returns either an external witness or $\bot$.

The reduction receives a uniform scalar SIS matrix $A$ with $h_{\rm SIS}=\min(\ell,4000000)$ columns, as defined in msis_cols. At the selected seed program columns $1$ through $h_{\rm SIS}$ with its entries in the public degree-one evaluation basis. The coefficient array used by encryption has all $\ell$ columns. Sample each remaining column and the independent homogeneous column exactly as fresh uniform scalar oracle entries and cache them on repetition. The seed oracle at all other inputs remains lazy independent uniform. This gives exactly the uniform full ciphertext coefficient law since the programmed slice was itself jointly independent uniform and the additional columns are independent. Every active position belongs to that slice. The $O(\ell+1)$ operations for seed initialization are within the fixed reduction setup cost because $\ell+1\le N+10319+6500000<2D$. Run the adversary once and simulate all labels, names and random oracles by the stated lazy tables. Both output procedures use the answered generic-group transcript, independent private sampling, and their programmed uniform seed rows.

The reduction keeps records evaluated at its private test point, using the protected rules for guessed operands and for existing records. It tries the first GT result whose label has an existing record of different private value, using the difference expression, and also the target label's record if present. For each tried expression it computes three independent gradient vectors in the plain sector at private recovery points, tests their span for a kernel vector, and applies Euclidean LIFT with radius $B_{\rm E}$ if there is such a vector, selecting any nonzero vector in the computed kernel intersection. An output from LIFT is a short multiple of that kernel vector. The coefficient of $T^0$ in $z(v)$ is $v_0$. All $kd_R$ remaining row coefficients give the equations of $A$ on the packed input once $v_0=0$. Its inactive positions are zero as in ell. Thus a nonzero kernel vector has $v_0=0$ and satisfies $A\hat v=0$. Its short multiple has $x_0=0$ and $\|x\|_2\le B_{\rm E}$ by that lifting algorithm. Reduction and packing commute, and packing preserves all ordinary and tag coordinates by Amendment ell and adds only zeros. This packs the output into a nonzero Euclidean-norm-at-most-$B_{\rm E}$ solution to $A\hat x=0$, exactly for the challenge whose rank, columns, bound, and norm are costed by M1. If no such output is found the reduction returns $\bot$. Denote its success probability by $s_b$. The cost is $t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT}$ with $Q_H$ the maximum per-oracle query count, $C_R=O((N_\star+n)D+\mu)$ for the fixed simulation setup and postprocessing, and $T_{\rm LIFT}$ the time of the lifting step. The reduction-time argument in C7 proves this reduction-time bound on the revised lists, including the original private record and gradient loop costs and the new fixed setup. The inverse conditions and comparison count do not enter those time calculations. The Euclidean lifting-time proof in Amendment msis_bound applies since $2B_{\rm E}<q$ and $2B_{\rm E}^2<q$ by (I6). In particular the cost is $t+O(Q+d_R Q_H+\mu)+\operatorname{poly}(D,\log q)$ using $n,N_\star\le D$.

Here is how the first-mark bounds apply to these algorithms. The degree and view for the field encoding and the relevant gradient formula are derived in C7. The record invariant uses no inverse premise: setting guesses to zero commutes with additions and pairings, and pre-mark label reuse comes from formally equal expressions. Formally equal target expressions have identical stacks, because their fiber equations hold for every formal field search vector. Thus their records also have equal sketches. A good mark is defined at the lower cutoff $\theta_c$, and passes the cell tests and satisfies the actual ties in all four sectors by C7. Its stack is nonzero by the view, and has rank at most two by Bsearch and $g^{-3}<\mu_{\rm tr}<\theta_c$. The two rank-two alternatives are excluded for the mixed widths by msis_bound. Rank-one usable stacks have a homogeneous Boolean witness and no kernel. Their extra sectors vanish by C7, which leaves the nonzero plain triple.

For the detection statement of Lemma B.14(c), take any first mark carrying an expression. This includes charged guess-free target comparisons and recorded-key hits. At a difference mark the guess-free difference is formally nonzero, and setting all guess variables to zero therefore preserves it. The earlier operand records supply that difference, including the zero record assigned to an old pure guess if it is used as an operand. Clearing denominators gives a polynomial nonzero at some formal search vector and valid coin tuple, hence a nonzero polynomial jointly in the coordinates and coins. The test samples the formal search coordinates uniformly and independently of the valid private coins. The actual law of the emitted vector is used for first-mark probabilities but is unnecessary for this private identity test. Earlier formal equalities still hold at every private point, so a nonzero private evaluation identifies exactly the marked difference. The product-set root bound gives failure probability at most $d_f/(q-D)\le\varepsilon_f$. A recorded-key mark carrying an expression already has its guess-free expression in the table, by the record invariant; that record persists. A collision whose difference contains a guess does not carry an expression. Name negatives are target results and obey the same invariant.

For recovery conditional on recognition of a good first mark, C7 gives the gradient $s\sum_c\lambda_c W_c y$. The rank-one result makes its row-space span failure at the three independent recovery points less than $1/q\le\varepsilon_f$, by the independent scalar-polynomial and $y$ bounds proved there. The transmitted target has zero stack and derivative. A good stack with nonzero form kernel cannot occur, but the Euclidean reduction and lifting are defined for all programmed inputs.

For a good first mark with no kernel the C7 classification of the physically tied rank-one triple gives an extended witness in its row space. Its ordinary projection satisfies the external system. In that sector the linear map from independent cell probes to $\sum_cW_c b_c$ has image the joint row space by symmetry. Uniform independent tuples give three independent uniform vectors in this space, even conditional on the run. In dimension $a\le3$, the chance of failing to span is bounded by $\sum_{j=0}^{a-1}q^{j-3}<2/q$: equivalently the $a$ rows of the random $a$-by-3 coordinate matrix are independent uniform three-dimensional vectors and the next row falls in the span of $j$ independent previous rows with probability $q^{j-3}$. At a difference mark the extractor tests the record difference. If the old entry is a pure guess, a guess-free difference requires the result to contain that same guessed variable with coefficient one. The label has therefore been used in an answered call, possibly the current call, and has a zero record by the test. At a key mark it tests the record of the result that obtained the target label. An initially received record has zero stack and thus is no good mark. These facts from the record invariant show that if the sampled vectors span, the witness is among the assignments tested. So the probability of a good first mark with no kernel vector and with extractor failure is at most $2/q$.

Let $u=2Q+2$. Every target query run has a first mark. The initial and guessed-mark estimates in Amendment E and the charged-mark estimate of Amendment Ncmp bound their three probabilities by
\[
\left(\binom{L_1}{2}+\binom{L_2}{2}+\binom{L_T}{2}\right)\varepsilon_f,\quad
N_{\rm cmp}(u)(\theta_c+\varepsilon_f)
+\left(\binom{L+3u/2}{2}+L+3u/2\right)\varepsilon_f,\quad
2^\lambda/N_{\rm free},
\]
respectively. These estimates concern the same sampler, oracle and record laws and use only the already checked view and degree properties, budget, and label counts. Together with the two good-mark cases they cover the event of a target key query and no witness. Their sum is at most $s_b+E(u)$: the good-mark excess is $2/q\le (8u+8)\varepsilon_f$, using $\varepsilon_f\ge1/q$; the exact guess term is $2^\lambda/N_{\rm free}$ by Amendment E. By (P5) and the generic-ledger implication of Amendment Ncmp $E(2Q+2)\le(Q+1)/2^\lambda$. Hence for each $b$ the target-query and no-witness probability is at most $(Q+1)/2^\lambda+s_b$, with exactly the stated oracle budgets and one MSIS instance. This proves Theorem 5.9 with its extraction time and soundness as above.
