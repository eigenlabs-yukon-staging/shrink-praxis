# Two tied pairing cells with sparse quotient chunks

Here $N$ is the protected external variable count and $N_\star=N+98738$ is the number of internal Boolean box coordinates. The 98738 added internal Boolean coordinates preserve the external witness relation by extension and projection.


## Amendment C5

Require $\mathrm{ring\_mode}=d_R=1$, $\mathrm{ring\_log}=0$, $\lambda=100$, $N=391693$, $\nu=2048$, $n_{\mathsf c}=1692$, $n=2$, and $K_1=K_2=1$. Take $p=\mathrm{pack\_digits}$ and $p_f=\mathrm{form\_pad}$ to be integers with $1\le p\le d_R\le4p$, $1\le p_f\le d_R$, and require an integer $0\le\mathrm{unused\_cols}\le6500000$. In particular $k=1$ follows from Amendment n. Use the degree-one integral ring with unit basis and reduction to the prime field. Evaluation, inverse evaluation, and both transposes are identity maps. Write $L=N+98739$, $S_0=\lceil(D-1)/\nu\rceil$, $c_s=89$, $J_S=\lceil S_0/c_s\rceil=22$, $J_Q=\lceil(D-1)/\Delta\rceil$, $J_R=\lceil\nu n_{\mathsf c}/\Delta\rceil$, $J=J_Q+J_R\le1208$, and $m=\ell+1$.

Every entry of the single coefficient row is an independent uniform scalar, including unused columns. The homogeneous column is independent of this row. Inactive coordinates are zero on witnesses. Charge at most $W=2L$ scalar row operations, including the homogeneous entry and a second complete pass over the supported columns. For the remaining work set
\[
V=2D+N+98735+n_{\mathsf c}+32+13L+\Delta-\Delta/\nu+c_s+16+2(J+J_S)+1000000+3\cdot98735 .
\]
The two length-$D$ power and cofactor trains and the linear products for the QAP evaluations use the first four terms. The six factor arrays use at most 13 field products per coordinate by C7, and the physical correction arrays use the indicated common nonmultiples, multiples, and successive shifts. The fixed allowance includes inversion of the two scales and the interpolation denominator, evaluation of the sparse public factors, and the two exponentiations with at most 304800 base-field products combined. The QAP Booleanity evaluations use at most three extra scalar products per completion coordinate. The guard requires $W+V\le3m$, which pays for this scalar arithmetic. The source-generator multiplications are charged separately in the protected cost formula. All $m$ coefficients are sampled independently; the reduction programs the initial SIS challenge columns and independently samples the remaining inactive ones, as specified in msis_cols.

Partition the QAP roots into the $N+98740$ Booleanity and key singleton factors and $n_{\mathsf c}$ constraint cosets. Their vanishing factors at $\tau$ are respectively $\tau-p$ and $\tau^\nu-a^\nu$ for a coset represented by $a$. Compute $\tau^{2^j}$ for $1\le j\le11$ by successive squaring. On the list of $b=N+98740+n_{\mathsf c}$ factor values, ordered with singletons first, use prefix and suffix products to get their product and their outer complements. Prefix values through the singleton group and the whole list give $Z_0(\tau)$ and $Z_*(\tau)$. A first value and an end complement can be copied without multiplying by one. The full prefix uses $b-1$ products, the suffix excluding its unused first product uses $b-2$, and the $b-2$ interior complement products supply the rest. At a coset node of size $2^j$, split it into its two child cosets of size $2^{j-1}$. Each child's vanishing evaluation is the precomputed power $\tau^{2^{j-1}}$ minus the corresponding public power of a representative. The two child complements are the outer complement at the parent times the sibling vanishing evaluation. With two multiplications per internal node of a $\nu$-leaf tree, this provides all $Z_*(\tau)/(\tau-p)$ using $2(\nu-1)n_{\mathsf c}$ products after the outer pass. At $\rho$ the complement is $Z(\tau)$. The sum of all products is at most $3b-5+11+2(\nu-1)n_{\mathsf c}=2D+N+98735+n_{\mathsf c}+11$, which fits the $2D+N+98735+n_{\mathsf c}+32$ term, with room for the sixteen tag and key products. The public QAP coefficients at $p$ are encoded with the fixed multiplier $1/Z_*'(p)$. Multiplying an encoded point coefficient by its cofactor now makes the exact Lagrange contribution with one multiplication. The sixteen-multiplication allowance below covers the nine tag Booleanity coefficients and the five entries at the key point. The 98735 completion variables each contribute the same three Booleanity coefficient roles as an exterior Boolean variable. Their 296205 additional scalar products are accounted for in the explicit C5 allowance. All these scalars are over $\mathbb F_q$.

For each coordinate use one product for $L_i=s y_i$ and one for the common $S_i=d^{-1}(B_i-y_i)$. Each of two $M_{e,i}$ uses two products in $(s d\alpha_e)A_i+\Omega_e L_i$. Each of two $R_{e,i}$ uses three products, for $\lambda_e(r_i+a_i),\alpha_e A_i,\Omega_e S_i$. The only coordinate-dependent tie scaling is $\omega a_i$, costing one product per coordinate. The other tie term uses the same $\omega$ only at the homogeneous slot. Thus $1+1+4+6+1=13$ products suffice. The common scales take fewer than 100 further products in the fixed allowance. Share the same left sparse/non-sparse power lists across both cells.

Generate the \(c_s\) sparse powers from \(\zeta_0\) by \(\tau^\nu\). Generate the non-sparse powers from \(\zeta_1\tau\) by \(\tau\) or \(\tau^2\) across the excluded multiples. Including initial values, this costs at most \(\Delta-\Delta/\nu+c_s+16\) products. Prepare both jump ratios \((\tau^\nu)^{\Delta/\nu}\) and \((\tau^\nu)^{c_s}\) by at most 508 products each. Initialize the sparse quotient, nonsparse quotient and remainder correction trains for each cell using its existing \(s\alpha_e,Z_*,Z_0,\zeta_0^{-1},\zeta_1^{-1}\), then advance each train with its corresponding ratio. The linear charge is at most \(2(J+J_S)\). At most 1100 fixed products cover the jumps, train initializations, and the single nonkey correction, including when \(\tau=0\) with zero exponents interpreted as the initial power one.

The five tag numerators of n1 use at most 100 products when evaluated with the cached inverse of $Z_*(\tau)$. Fewer than ten inversions each cost at most 508 products by Fermat powering. Computing $\kappa=s\alpha_0L_\rho(\tau)$ and $h\kappa$ takes three field products. Use the original binary powers for the two target exponents, with at most 508 target products per exponent below $q$. The native tower has degrees two, three, and two. Schoolbook multiplication and its binomial reductions require at most five, eleven, and five products in the respective lower fields: four, nine, and four coefficient products plus one, two, and one reductions. Thus each target product uses at most $5\cdot11\cdot5=275$ base products, and the two powers fit the conservative bound $2\cdot508\cdot300=304800$. The 1100, 100, scale, inversion and target allowances sum to below the fixed one million. This yields $S_{\rm nz}+3m$ field products before the fixed-base source-group operations. Both independent masks use only field doublings and additions as specified in C7.

Defining the public selector at other shapes or levels to use the unchanged protected construction gives the original four asymptotic bounds there. At the one amended point $(100,391693)$ the admitted shape, cap on $m$, and finite list, transform and search bounds yield uniform constants over all admissible instances and parameters. In the scored subgroup setup, preparing the point and fixed spectra from D and n1 takes $O(|S|+D\log D+\log q)$, with the published auxiliary logarithm tables independent of the input instance. Sample or read at most one seed-oracle entry per matrix position and use at most one key-oracle query. Outside the search the scalar work is $O(n_1+n_2+k(\ell+1)d_R+D\log D+|S|)$ in this ring. The protected size and group tariffs are replaced only by the counts explicitly proved in n1, n2 and their decoder count amendments.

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

Require $(N+98738)\cdot10^{13}<2^{64}$. This conservative dimension guard holds at the fixed external dimension. Also require
\[
 622000000+33n^2+81936K_2+5k\le 632000000+m.
\]
This is the expanded scalar decryption ledger in Amendment n1. The parameters also obey $2K_1K_2=n$ by C7.

For the concrete search require $\mathrm{dec\_pairings}\le4933$, the equality $520000+300(40\cdot508+400+4933)+144\cdot5065=8945260$, and $6[1497000-(10001/10000)4353]>8955262$. Its constant left side is $44779396941/5000>8955262$, which suffices for the fixed-work inventory. The complete operation inventory in search_spread proves these sufficient reserves, counting target products, basis maps and verification work. These checks are independent of the inverse theorem.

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

Write $B_{\rm E}=\mathrm{beta\_sis}$, $N_\star=N+98738$, $\mu=\mu_{\rm tr}$ and $e=\varepsilon_{\rm tr}$. In addition to the four inequalities on the original inverse bound, require
\[
 R_{\rm tr}=20,\quad g\ge2^{55},\quad g\ge2^{64},\quad 16777216N_\star\le g,\quad
 16777216H_3\le g,\quad H_2^{10}<g^{19},\quad 1000e\le\mu,\quad g^4\mu\ge10000,
\]
\[
 B_{\rm E}\in\mathbb Z,\qquad 3\le B_{\rm E},\qquad 2B_{\rm E}<q,\qquad
 2B_{\rm E}^2<q,\qquad g^3\mu\ge10^{12},\qquad 20000000g^2\mu\ge7399,\quad g/1000000\in\mathbb Z,\quad 2^{85}\le g<2^{110},\qquad 2g^2<q,\qquad H_1<g^4,\qquad 2g\theta=1,\qquad \theta>\theta_c,\qquad 1000g e\le1,
\qquad H_1T_*\!<q,\quad 4H_2T_*^2<q,\quad 54H_3T_*^3<q,\qquad T_*=R_{\rm tr}g\sqrt{(N+98738)/3}.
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

The external system $S$ and its number $N$ of Boolean unknowns are fixed. First append 98735 Boolean completion coordinates. These have their own Booleanity tests and zero coefficients in the exterior constraints. Place the three tags after these completion coordinates. Internally extend an assignment with three auxiliary Boolean coordinates $\mathsf b_1,\mathsf b_2,\mathsf b_3$, all unconstrained except for their Booleanity. Put $N_\star=N+98738$. The extended assignment vector has $N_\star+1=N+98739$ coordinates including the homogeneous coordinate zero. Every completed witness of the external system has all eight extended tags, and projecting any extended witness onto coordinates zero through $N$ gives an external witness. The encoding uses no tag as an extra condition on the external system.

Use $N_\star+1$ distinct Booleanity points $d_0,\ldots,d_{N_\star}$, a distinct key point $\rho$, and the same $n_{\mathsf c}$ cosets of size $\nu$ for the external constraints. Hence $D=N+98740+\nu n_{\mathsf c}$. The finite setup selects $n_{\mathsf c}$ distinct order-$\nu$ cosets and $N+98740$ unused singleton points inside $\mathcal H_M$ of order $M=2^{22}$, available by C3. There are $M/\nu=2048$ small cosets to choose from and $M-\nu n_{\mathsf c}=729088$ unused singleton positions. Any such arrangement has the same finite counts; there is no larger-block condition. The public constraint and term labels fix which raw point-value records are used in each position. For an externally supplied labelled record, setup can use any arrangement inside the stated subgroup, keep the raw vectors and apply the corresponding $Z_0$ factors. Every constraint sum divides out precisely those factors, so its predicate is unchanged. If the evaluation points are externally prescribed in the field, the same scheme uses them directly with general interpolation instead of the subgroup FFT; the polynomial identities and correction arrays do not require subgroup membership beyond the constraint coset definition.

 At $d_0$ set $A=0,B=e_0$. At $d_i$, $i>0$, set $A=e_i-e_0,B=e_i$, including the 98738 new Booleanity points for the completion and tag coordinates. Fix a public primitive eighth root $\omega_8$ in the scalar field, which exists because $8\mid q-1$. Set $c_*=(\omega_8+\omega_8^{-1})^{-1}$; indeed $(\omega_8+\omega_8^{-1})^2=2$ since $\omega_8^2+\omega_8^{-2}=0$. At $\rho$ set $A=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$ and $B=c_*(e_{\mathsf b_1}+e_{\mathsf b_2}-e_0)$. On the constraint cosets keep the protected evaluations, extending those linear forms by zero in every completion and tag entry. The coordinate polynomials are the unique interpolants of degree below $D$. Store their sparse point-value descriptions rather than a dense coordinate-by-degree table. Define $Z_0$ to vanish at all $d_i$ and $\rho$, $Z$ at every evaluation point except $\rho$, $Z_*=(X-\rho)Z$, and $L_\rho=Z/Z(\rho)$. Thus $Z_*=Z_0Z_{\mathcal K}$, where $Z_{\mathcal K}=\prod_t(X^\nu-\delta_t^\nu)$ is the monic coset vanishing polynomial.

Here is the QAP criterion under this setup. For a symmetric $W$, $P_W=A^\top W B$ takes values $0$ at $d_0$, $W_{ii}-W_{0i}$ at $d_i$ with $i>0$, and $c_*^2(W_{\mathsf b_1,\mathsf b_1}+W_{\mathsf b_2,\mathsf b_2}+2W_{\mathsf b_1,\mathsf b_2}-W_{0,\mathsf b_1}-W_{0,\mathsf b_2})$ at $\rho$. Once the Booleanity tests hold, this last expression equals $W_{\mathsf b_1,\mathsf b_2}$, using symmetry and $2c_*^2=1$. On each constraint coset $P_W/Z_0$ is the list of terms in that constraint's quadratic test. Let $R_W$ be the polynomial of degree below $\nu n_{\mathsf c}$ interpolating these coset values. The sum of $X^a$ on $\delta_t\mathcal G$ is zero unless $\nu\mid a$, in which case it is $\nu\delta_t^a$. Among degrees below $\nu n_{\mathsf c}$, the multiples of $\nu$ give an invertible Vandermonde matrix in the distinct $\delta_t^\nu$. Consequently all coset sums vanish if and only if $R_W$ omits all divisible powers. Under the Booleanity and constraint tests, $P_W-W_{\mathsf b_1,\mathsf b_2} L_\rho-Z_0 R_W$ vanishes at every evaluation point. It is therefore divisible by $Z_*$, with quotient degree below $D-1$ from $\deg P_W\le2D-2$. Equivalently $P_W-Z_0R_W$ is divisible by $Z$ with quotient degree below $D$. Conversely, either such identity with an allowed $R$ implies the Booleanity values and the coset sum tests by evaluation, and $R$ is the unique interpolated remainder. In the key identity, evaluation at $\rho$ gives exactly the specified corner $W_{\mathsf b_1,\mathsf b_2}$. For a witness vector $v$, these identities apply to $vv^\top$, with $P_v=A_v B_v$ and key corner $\mathsf b_1\mathsf b_2$.

The new key evaluation has $A(\rho)=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$, which together with $A(d_i)=e_i-e_0$ for $i>0$ spans all form coordinates: the differences span the hyperplane of coordinate sum zero and $A(\rho)$ has coordinate sum $2c_*\ne0$. The vectors $B(d_i)=e_i$ are still a basis. These properties, the QAP criterion and the updated $D$ are the only changes in the generic comparison and coincidence arguments, explicitly used in C7. The point descriptions consist of the nonzero input terms and $O(D)$ point data. For evaluation of all coordinate polynomials at a scalar off the point set, tabulate the $D$ Lagrange weights there and accumulate the listed nonzero coordinate entries times their weights. For a witness, accumulate the point values of the two scalar witness polynomials and interpolate only those two polynomials, not the coordinate table. The same subgroup interpolation and vanishing-polynomial algorithms therefore give $O(|S|+D\log D+\log q)$ setup and the claimed scalar polynomial work with these point sets. The 98738 extra Booleanity evaluations and the key evaluation have three added nonzero coefficients per Booleanity point and five at the key point. The extra coefficients are charged in C5 on top of the protected original nonzero-coefficient allowance.

## Amendment ell

Set $p=\mathrm{pack\_digits}$ and $\ell=\lceil(N+98735)/p\rceil+3+\mathrm{unused\_cols}$. Divide the ordinary coordinates into successive blocks of $p$, padding the final block with zeros. Place each block in positions zero through $p-1$ of its ring column and zero-fill other positions. The range $1\le p\le d_R$ from C5 provides these distinct positions. Put each of the three tag coordinates in the constant position of its own separate following column. Append $\mathrm{unused\_cols}$ inactive columns whose input coefficients are identically zero. Column zero takes the independent homogeneous entry. All matrix columns have uniform independent entries in the ring.

The placement is injective, preserves coefficient Euclidean norm, and commutes with reduction and field scaling. The slot-zero form is $v_0$, and all subsequent slots contain the matrix coefficient list in the order of Amendment n. A form-kernel vector has $v_0=0$ and $A\hat v=0$. Thus the short multiple used by the reduction packs to a nonzero solution of the same norm to the uniform Module-SIS problem with dimensions $kd_R,\ell d_R$. For any fixed tag variant of an external witness, condition on all columns except column zero. Since its homogeneous coordinate is one, the independent uniform column zero adds a uniform coefficient vector to the remaining fixed vector. Consequently each form value is uniform on the affine space where the constant is one and every padding slot is zero.

## Amendment Bsearch

Put $A=98735$, $\kappa=\frac{6499}{125}$ and $\kappa_\diamond=\frac{6499}{125}$. The divisibility guard on $g$ in I6 makes all widths integers, with the widths specified below. Exterior coordinates have width $g$ and each low-order balance position has width $G$ and for each tag coordinate use width $G=\kappa g$. Write $w_i$ for the width of coordinate $i$ in this paragraph. Draw the nonhomogeneous coordinates $u_i$ independently and uniformly from $\{2,\ldots,w_i+1\}$. Independently draw $u_\diamond$ uniformly from $\{2,\ldots,G_\diamond+1\}$, where $G_\diamond=\kappa_\diamond g$. At $L=N_\star$ the final coordinate is the third tag. Define 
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
The first and second tag increments are the actual corresponding wide tag draws, each with mean $(G+3)/2$. All choices of the standard four-corner identity and the third-tag alternatives remain unchanged because the completion bits are shared. All width multipliers are below 53. The deterministic bounds $|X_i|\le(w_i-1)/2$ and $|X_\diamond|\le(G_\diamond-1)/2$ and the number of terms bound every centered log and tag increment by
\[
 B_{\rm search}=(N+\mathrm{98745})(128g+1).
\]
The exact inequality $4B_{\rm search}+4<q$ guarantees uniqueness of bounded field representatives and the separate $B_{\rm search}<2^{169}$ support bound is checked in I4. These centering and sampler operations require only the indicated independent draws and integer additions, floors and shifts.

Use the exterior auxiliary prime \(p_0=394291\). For prime 394291, trial primes (2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 101, 103, 107, 109, 113, 127, 131, 137, 139, 149, 151, 157, 163, 167, 173, 179, 181, 191, 193, 197, 199, 211, 223, 227, 229, 233, 239, 241, 251, 257, 263, 269, 271, 277, 281, 283, 293, 307, 311, 313, 317, 331, 337, 347, 349, 353, 359, 367, 373, 379, 383, 389, 397, 401, 409, 419, 421, 431, 433, 439, 443, 449, 457, 461, 463, 467, 479, 487, 491, 499, 503, 509, 521, 523, 541, 547, 557, 563, 569, 571, 577, 587, 593, 599, 601, 607, 613, 617, 619) through its square root give nonzero remainders (1, 1, 1, 2, 7, 1, 10, 3, 2, 7, 2, 19, 35, 24, 8, 24, 53, 48, 63, 28, 18, 2, 41, 21, 83, 88, 7, 103, 38, 34, 83, 112, 5, 87, 37, 30, 64, 157, 4, 24, 133, 73, 67, 185, 94, 72, 143, 27, 219, 182, 55, 180, 15, 221, 53, 54, 206, 257, 120, 48, 72, 206, 103, 254, 224, 260, 70, 1, 99, 270, 343, 109, 133, 30, 131, 184, 234, 70, 108, 15, 12, 235, 357, 261, 69, 21, 69, 357, 136, 278, 143, 74, 308, 18, 81, 442, 325, 415, 472, 443, 451, 492, 191, 543, 301, 200, 414, 539, 149, 35, 348, 132, 28, 607). Its predecessor has distinct prime factors (2, 3, 5, 13, 337) with exponents (1, 2, 1, 1, 1).  For the base 3, successive squares modulo 394291 are (3, 9, 81, 6561, 69002, 212179, 175952, 165566, 201454, 130068, 234978, 120299, 186828, 90809, 72507, 183146, 121946, 141851, 247889). Multiplying at the set bits of the respective exponents (197145, 131430, 78858, 30330, 1170) gives (394290, 255065, 51701, 236755, 143872). Since none is one and the element order divides 394290 by Fermat, its order is 394290.

For each \(1\le j\le 2581\) use query \(t_j=N+j<p_0\). With input index \(i=1,\ldots,N\), use the centered logarithm of \(t_j-i\) to base 3, with representatives \([-197145,197144]\). Enumerate successive powers of the generator once to construct the inverse log table. Each fixed query has distinct nonzero differences. The complete centered list has absolute sum \(197145+2\sum_{i=1}^{197144}i=197145^2\), so the same expression bounds the sum for any query subset.

Use blocks 8 (322 blocks), 5 (1 blocks) consecutively in radix \(R=1073741824=2^{30}\). In a block of length \(t\), let \(C_i\) be the sum of centered logarithms for input \(i\), with powers \(R^0,\ldots,R^{t-1}\) in evaluation order. The sum of absolute values of the \(C_i\) is at most \(38866151025\sum_{j=0}^{t-1} R^j\). The capacities satisfy
\[
\begin{gathered}
t=8:\qquad 63954428696733966661441868769769733310853666898400521804679202604754560625<2^{246}\\
t=5:\qquad 51661976078948568304768714700854689610665191025<2^{156}
\end{gathered}
\]
For this block put \(d=\sum_i\max(0,-C_i)\). The direction has \(C_i\) on inputs, \(d\) on the homogeneous entry, \(-2^j\) on its designated output bits, and zero elsewhere. Encode \(d+\sum_i C_i v_i\) in those bits. It is between zero and \(\sum_i|C_i|\). The logarithmic blocks supply 79368 bits. A separate direction with ones on inputs and \(-2^j\) on its own 19 bits encodes the input Hamming weight. Its lowest 13 bits use width \(G\), and the remaining 6 bits join the logarithmic bits as the input class of the next level, or as terminal bits when there is no next level. The resulting output class has 79374 bits, each of width \((2069/1000)g\).

### Auxiliary logarithmic level 1

For prime 79979, trial primes (2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 101, 103, 107, 109, 113, 127, 131, 137, 139, 149, 151, 157, 163, 167, 173, 179, 181, 191, 193, 197, 199, 211, 223, 227, 229, 233, 239, 241, 251, 257, 263, 269, 271, 277, 281) through its square root give nonzero remainders (1, 2, 4, 4, 9, 3, 11, 8, 8, 26, 30, 22, 29, 42, 32, 2, 34, 8, 48, 33, 44, 31, 50, 57, 51, 88, 51, 50, 82, 88, 96, 69, 108, 54, 115, 100, 66, 109, 153, 53, 145, 158, 141, 77, 194, 180, 10, 145, 75, 58, 60, 153, 208, 161, 52, 27, 86, 34, 203, 175). Its predecessor has distinct prime factors (2, 39989) with exponents (1, 1). Trial primes for 39989 are (2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 101, 103, 107, 109, 113, 127, 131, 137, 139, 149, 151, 157, 163, 167, 173, 179, 181, 191, 193, 197, 199), with nonzero remainders (1, 2, 4, 5, 4, 1, 5, 13, 15, 27, 30, 29, 14, 42, 39, 27, 46, 34, 57, 16, 58, 15, 66, 28, 25, 94, 25, 78, 95, 100, 111, 34, 122, 96, 57, 125, 111, 54, 76, 26, 72, 169, 70, 38, 195, 189). For the base 2, successive squares modulo 79979 are (2, 4, 16, 256, 65536, 15017, 49488, 25185, 50755, 26414, 42579, 7269, 52221, 68857, 51350, 74828, 59752). Multiplying at the set bits of the respective exponents (39989, 2) gives (79978, 4). Since none is one and the element order divides 79978 by Fermat, its order is 79978.

Index the 79374 output bits of the previous level by \(1,\ldots,79374\). For \(j=1,\ldots,603\) take the centered logarithm to base 2 of \((79374+j)-i\), where \(i\) is the input index. The query and input ranges are disjoint and lie below the prime. Enumerating the generator powers constructs the table. 
Use blocks 9 (67 blocks) consecutively in radix \(R=67108864=2^{26}\). In a block of length \(t\), let \(C_i\) be the sum of centered logarithms for input \(i\), with powers \(R^0,\ldots,R^{t-1}\) in evaluation order. The sum of absolute values of the \(C_i\) is at most \(3174086886\sum_{j=0}^{t-1} R^j\). The capacities satisfy
\[
\begin{gathered}
t=9:\qquad 1305743628518715133423920483532264797137944747758457056397577991295645926<2^{240}
\end{gathered}
\]
For this block put \(d=\sum_i\max(0,-C_i)\). The direction has \(C_i\) on inputs, \(d\) on the homogeneous entry, \(-2^j\) on its designated output bits, and zero elsewhere. Encode \(d+\sum_i C_i v_i\) in those bits. It is between zero and \(\sum_i|C_i|\). The logarithmic blocks supply 16080 bits. A separate direction with ones on inputs and \(-2^j\) on its own 17 bits encodes the input Hamming weight. Its lowest 11 bits use width \(G\), and the remaining 6 bits join the logarithmic bits as the input class of the next level, or as terminal bits when there is no next level. The resulting output class has 16086 bits, each of width \((1123/250)g\).

### Auxiliary logarithmic level 2

For prime 16217, trial primes (2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 101, 103, 107, 109, 113, 127) through its square root give nonzero remainders (1, 2, 2, 5, 3, 6, 16, 10, 2, 6, 4, 11, 22, 6, 2, 52, 51, 52, 3, 29, 11, 22, 32, 19, 18, 57, 46, 60, 85, 58, 88). Its predecessor has distinct prime factors (2, 2027) with exponents (3, 1). Trial primes for 2027 are (2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43), with nonzero remainders (1, 2, 2, 4, 3, 12, 4, 13, 3, 26, 12, 29, 18, 6). For the base 3, successive squares modulo 16217 are (3, 9, 81, 6561, 6803, 13708, 2885, 3904, 13453, 1489, 11609, 5611, 6124, 9672). Multiplying at the set bits of the respective exponents (8108, 8) gives (16216, 6561). Since none is one and the element order divides 16216 by Fermat, its order is 16216.

Index the 16086 output bits of the previous level by \(1,\ldots,16086\). For \(j=1,\ldots,127\) take the centered logarithm to base 3 of \((16086+j)-i\), where \(i\) is the input index. The query and input ranges are disjoint and lie below the prime. Enumerating the generator powers constructs the table. 
Use blocks 11 (11 blocks), 6 (1 blocks) consecutively in radix \(R=2097152=2^{21}\). In a block of length \(t\), let \(C_i\) be the sum of centered logarithms for input \(i\), with powers \(R^0,\ldots,R^{t-1}\) in evaluation order. The sum of absolute values of the \(C_i\) is at most \(130425288\sum_{j=0}^{t-1} R^j\). The capacities satisfy
\[
\begin{gathered}
t=11:\qquad 214615508130579809860746511468933181353957391149875867671998847173140936<2^{237}\\
t=6:\qquad 5290680750573643996961605366777989439944<2^{132}
\end{gathered}
\]
For this block put \(d=\sum_i\max(0,-C_i)\). The direction has \(C_i\) on inputs, \(d\) on the homogeneous entry, \(-2^j\) on its designated output bits, and zero elsewhere. Encode \(d+\sum_i C_i v_i\) in those bits. It is between zero and \(\sum_i|C_i|\). The logarithmic blocks supply 2739 bits. A separate direction with ones on inputs and \(-2^j\) on its own 14 bits encodes the input Hamming weight. Its lowest 8 bits use width \(G\), and the remaining 6 bits join the logarithmic bits as the input class of the next level, or as terminal bits when there is no next level. The resulting output class has 2745 bits, each of width \((2401/250)g\).

### Auxiliary logarithmic level 3

For prime 2777, trial primes (2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47) through its square root give nonzero remainders (1, 2, 2, 5, 5, 8, 6, 3, 17, 22, 18, 2, 30, 25, 4). Its predecessor has distinct prime factors (2, 347) with exponents (3, 1). Trial primes for 347 are (2, 3, 5, 7, 11, 13, 17), with nonzero remainders (1, 2, 2, 4, 6, 9, 7). For the base 3, successive squares modulo 2777 are (3, 9, 81, 1007, 444, 2746, 961, 1557, 2705, 2407, 827, 787). Multiplying at the set bits of the respective exponents (1388, 8) gives (2776, 1007). Since none is one and the element order divides 2776 by Fermat, its order is 2776.

Index the 2745 output bits of the previous level by \(1,\ldots,2745\). For \(j=1,\ldots,28\) take the centered logarithm to base 3 of \((2745+j)-i\), where \(i\) is the input index. The query and input ranges are disjoint and lie below the prime. Enumerating the generator powers constructs the table. 
Use blocks 14 (2 blocks) consecutively in radix \(R=131072=2^{17}\). In a block of length \(t\), let \(C_i\) be the sum of centered logarithms for input \(i\), with powers \(R^0,\ldots,R^{t-1}\) in evaluation order. The sum of absolute values of the \(C_i\) is at most \(3810060\sum_{j=0}^{t-1} R^j\). The capacities satisfy
\[
\begin{gathered}
t=14:\qquad 12839974761063719279573930304339945755380029327864136169672938566305587980<2^{243}
\end{gathered}
\]
For this block put \(d=\sum_i\max(0,-C_i)\). The direction has \(C_i\) on inputs, \(d\) on the homogeneous entry, \(-2^j\) on its designated output bits, and zero elsewhere. Encode \(d+\sum_i C_i v_i\) in those bits. It is between zero and \(\sum_i|C_i|\). The logarithmic blocks supply 486 bits. A separate direction has coefficient one on each of the 2745 input positions and each of the 486 already assigned logarithmic output bits. On its own 12 count bits it has coefficients \(-2^j\). Encode the sum of these two Hamming weights, which lies between zero and 3231, within the stated capacity \(2^{12}\). Its lowest 7 bits have width \(G\); the remaining 5 bits have width \((\kappa/2)g\). The logarithmic outputs have width \((21663029/1000000)g\) and do not depend on these count bits.

This ordered assignment determines 98696 output bits and 39 wide balance bits for every exterior Boolean assignment. It annihilates all 408 directions over the integers. Tags are free and all direction coefficients on them are zero. For each cell the directions specify an independent additive mask as in C7, which leaves the actual search vector equal to the bounded draw $r=u$.

### Full-domain rank and guessing law

For an arbitrary stack of rank \(d>0\), choose a basis of its row space; this injectively re-expresses each possible output as \(d\) scalar equations with prescribed right-hand sides. If all rows have zero homogeneous coefficient, choose \(d\) independent ordinary columns. Conditioning on all other ordinary draws, the square invertible minor fixes the \(d\) pivot draws. Each is independent and has width at least \(g\), so their joint probability is at most \(g^{-d}\).

If the homogeneous coefficient is nonzero on the row space, its evaluation is a nonzero linear functional. Choose a basis \(w_1,\ldots,w_{d-1}\) of its kernel and a vector \(w_d\) extending this basis, normalized to homogeneous coefficient one. The first \(d-1\) equations contain no homogeneous coordinate, including no floor or diamond. Their restriction to ordinary coordinates has rank \(d-1\). Choose an invertible ordinary minor of that size, and condition on all ordinary draws outside it. The fixed fiber value for these rows now fixes the pivots with probability at most \(g^{-(d-1)}\); each ordinary box has fewer than \(q\) integers, so a field residue fixes at most one integer. With all ordinary values thus fixed, the floor in \(r_0\) is fixed. The equation for \(w_d\) consequently fixes one residue of the independent width-\(G_\diamond\) diamond, giving an additional factor at most \(1/G_\diamond\). If \(d=1\), the empty pivot minor contributes factor one. Thus each fiber mass is at most \(g^{-(d-1)}/G_\diamond\le g^{-d}\). Rank zero has mass one. A scalar from the row space is a linear image of the stack output, so its maximum atom is at least the stack's maximum atom.

If the row space is spanned by exterior coordinate unit vectors, say on the index set $I$, the distinct outputs of the stack are in bijection with the possible tuples $r_I$. These coordinates are independent uniform on $\{2,\ldots,g+1\}$. Therefore each of the $g^{|I|}$ atoms has mass exactly $g^{-|I|}$ under the actual unconditional law, as asserted in Lemma 4.5. The independent cell mask coins are additional primitive encryption coins, external to the law of $r$. For a coordinate-unit space on any set of nonhomogeneous indices, its exact atom is $\prod_{i\in I}w_i^{-1}$ by the same bijection; in particular this gives the stated equality for every index set in the original $\{1,\ldots,N\}$.

## Amendment mu_tr

Set $\mu_{\rm tr}=\theta_c-100\varepsilon_{\rm tr}$ with $\theta_c=\mathrm{theta\_charged}$, the exact comparison cutoff used in the monitor and E. The raw-heavy threshold remains the original named parameter $\theta$. Its universal Euclidean inverse is proved in I6 and msis_bound. The raw infinity and Euclidean assertions for the actual bounded sampler follow in msis_bound.

The internal box has $N+98738$ coordinates. The unamended scored $T_{\rm tr}=R_{\rm tr}g\sqrt{N/3}$ still occurs in (I5). For the internal induction use $T_*=R_{\rm tr}g\sqrt{(N+98738)/3}$ and check the three at-least-as-strong dimension inequalities in I6 explicitly. Thus all three required feature-minor bounds for the internal inverse construction hold at $T_*$, while the original (I5) with its smaller value remains checked. For the independent equal-width reference box, trimming, regularization, prefix mass and determinant arguments use $\mu_{\rm tr}$ only as the lower mass level, and their checked inequalities and deductions are restated in I3, I4 and I6. E and the comparisons use $\theta_c$ independently, so the changed trimmed level neither increases the charged probability nor removes any actual good mark.

## Amendment C7

Require $\mathrm{base\_degree}=\mathrm{base\_left}=\mathrm{base\_right}=\mathrm{scalar\_rel}=1$, $K_1=K_2=1$, $n=2$, $\mathrm{mask\_stride}=1$, $C_{\rm mask}=0$, $\mathrm{independent\_masks}=1$, and $\mathrm{mask\_directions}=408$. Use two physical pairing cells, indexed by $e=0,1$, using the degree-two form field, the single actual seed coefficient row $a$ and the tagged QAP of D. Passing means symmetry, every Booleanity equation, and every exterior constraint identity on each constituent matrix. The full tie is $W_0a=W_1e_0$. A stack is usable if it passes and satisfies this tie. The classification below applies to every usable stack of rank at most three whose row space contains no nonzero form-kernel vector, without a guessing threshold or a rank-one premise.

### Actual coins, factors, and target

For a Boolean vector $v$ with $v_0=1$, put $u=a\cdot v$. The two honest weights are $\xi_0(v)=1$ and $\xi_1(v)=u$. The honest stack $(vv^\top,u vv^\top)$ satisfies the tie because $vv^\top a=u v$ and $u vv^\top e_0=u v$. Put $b_0=a$ and $b_1=-e_0$. Thus the tie is exactly $\sum_e W_e b_e=0$.

Draw $s,d,\alpha_0,\alpha_1,\zeta_0,\zeta_1,\lambda_1$ independently uniformly nonzero, and draw $\lambda_0,\Omega_0,\Omega_1,\omega,h,y_i$ independently uniformly in $\mathbb F_q$. Draw $\tau$ uniformly off the $D$ evaluation points and sample the bounded $r$ independently as in Bsearch. In each right cell draw its own fresh $\eta_{e,b}$ independently uniformly in $\mathbb F_q$ for each published direction $H^{(b)}$. All these coins are independent across the two cells and from both $\lambda_e$ and $r$. Put $T_e=\sum_b\eta_{e,b}H^{(b)}$. Conditional on fixed $r,\lambda_0,\lambda_1$, the two masks are independent uniform in the span of the directions. In particular $\lambda_1T_0-\lambda_0T_1$ is uniform in that span, because $\lambda_1$ is nonzero. This combination would vanish for a single shared shift multiplied by the two cell scales. Conditional on the public seed matrix these remain independent primitive coins. The field elements $\lambda_0,\lambda_1$ are independent linear variables in the generic proof. Put $\Lambda(v)=\lambda_0+u\lambda_1$; its potential zeros are accounted for in n1 and Targets.

At $\tau$, write $A_i=A_i(\tau)$ and $B_i=B_i(\tau)$. Publish
\[
 L_i=s y_i,\qquad M_{e,i}=s(d\alpha_e A_i+\Omega_e y_i),\qquad
 S_i=d^{-1}(B_i-y_i),\qquad
 R_{e,i}=\lambda_e(r_i+a_i)+\alpha_e A_i+\omega b_{e,i}-\Omega_e S_i+T_{e,i}.
\]
Place $M_e,R_e$ in the first source group and $L,S$ in the second. Publish their actual arrays, the two elements $[\lambda_e]_1$, and the correction arrays in n1. Keep all correction orientations as in n1. The target key exponent is $\kappa=s\alpha_0L_\rho(\tau)$, nonzero since its factors are nonzero on the admitted coin supports. Publish the single native target element $[h\kappa]_T$, the seed and the masked message. The sole nonkey correction at the key point is $[s\alpha_1L_\rho(\tau)]_2$. The new mask is added to each existing right exponent, so no source slots or group operations are added. To form both $T_e$, integer signed weights on public $H^{(b)}$ are implemented by their fixed base-two expansions. Generate successive powers of two times each $\eta_{e,b}$ by field doubling and sum the indicated signed values. Every weight has at most 253 bits by the displayed capacities of Bsearch. This uses only \(\mathbb F_q\) additions and no products; the number of field additions is \(O(N+A)\) at this explicitly bounded count of mask directions and bit length. Separately the public weights and offsets are computed by the auxiliary integer operations in Bsearch. Thus \(C_{\rm mask}=0\) in the products and element ledger. Both masks are reconstructed independently at each private evaluation point of the generic reduction.

For a tagged completed witness $v$, within cell $e$ add the exponents of the ordered pairings $e([R_e(v)]_1,[L(v)]_2)$ and $e([M_e(v)]_1,[S(v)]_2)$. The two $\Omega_e$ terms cancel. Each additional term is $s y(v)T_e(v)=0$ separately by the exact completion of Bsearch. The QAP part becomes $s\alpha_eP_v(\tau)$ since $y(v)A_v+A_v(B_v-y(v))=P_v$. The weighted sum of the two $\omega$ terms is zero by the actual tie of the honest stack. The correction operands subtract the weighted $s\alpha_e(Z_*Q_v+Z_0R_v)$, and the nonkey correction subtracts $d_v u\,s\alpha_1 L_\rho(\tau)$, where $d_v=v_{\mathsf b_1}v_{\mathsf b_2}$ in the notation of D. Hence the final exponent is exactly
\[
 s y(v)\Lambda(v)(r(v)+u)+d_v\kappa.
\]
Its search base is the actual pairing $e([\lambda_0]_1+u[\lambda_1]_1,[L(v)]_2)$. The decoder can test each source operand for zero and uses the exact path described below for both outcomes.

### Cleared degree and complete view

Fix the seed matrix and public data. Every source expression without guesses is linear in the published values and its generator. A target expression is linear in their products, the target generator and $h\kappa$. With guesses, terms can also have the product of two guesses, a guess times a source expression, or a single target guess. Coefficients are fixed after fixing the symbolic transcript. Clear denominators by the nonzero $d^2\zeta_0\zeta_1$. Before clearing, first-source terms have degree at most $D+2$, allowing the $s d\alpha_c A_i$ terms, $R_e$ with its linear mask coins and search variables, and the sparse and non-sparse powers. Second-source terms have degree at most $2D+2$, including $s\alpha_c$ times the largest quotient power. Here upper total degree ignores negative Laurent powers. The first-source denominators divide $d$ and the second-source denominators divide $d\zeta_0\zeta_1$, with each source expression term having only one simple denominator. Clearing adds at most four to each product. The target term itself has degree at most $D+2$ before clearing. The same conservative bound $d_f=3D+20$ therefore covers all expressions, including guesses. The independent private uniform supports each have size at least $q-D$. The protected bound $\varepsilon_f$ has numerator $3D+2n+2K_1+67>d_f$, and product-set root counting gives the same coincidence bound and formal-identity implication.

For a target expression write \(W_e(i,j)\) for the coefficient of the pair with \(L_i\) in the second source group and \(R_{e,j}\) in the first. The stack is the vertical concatenation of these two matrices. Fix \(r\) and suppose a cleared polynomial identity \(\mathsf D=\chi\kappa\) holds. Set formal guesses to zero for the guess-free part. The \(h\) coefficient excludes the transmitted target slot. We use Laurent coefficients in \(d,\zeta_0,\zeta_1\), which are well-defined because these variables have been cleared by the same common monomial on both sides. Use formal polynomial coefficients in the other independent coins.

First remove all uses of \(R_e\) except with \(L\). If \(T_e'\) is the coefficient matrix for the \(R_e,S\) products, ordered with \(S\) first in the expression, the slice \(\alpha_e d^{-1}\) with no \(s,\Omega,\zeta\) has coefficient linear in \(y\) equal to \(-y^\top T_e' A(\tau)\). This slice cannot arise from any \(M\) or \(L\) product because each has a factor \(s\); a correction also has \(s\). Products with the second-group generator involving \(R_e\) have their \(\alpha_e\) term of \(d\) degree zero. Products of \(S\) with a first-group generator, \(\lambda\) or a power contain no \(\alpha_e\). Hence \(T_e'A(\tau)=0\) identically. By D, the nonhomogeneous Booleanity evaluations \(e_i-e_0\) span the zero-sum hyperplane, and the key evaluation \(c_*(e_{\mathsf b_1}+e_{\mathsf b_2})\) has nonzero coordinate sum. Thus the full set of \(A\) evaluations spans, so \(T_e'=0\).

Every remaining use of \(R_e\) with the second-group generator or correction bases is of the form \(\sum_j R_{e,j} f_{e,j}\), where \(f_{e,j}\) is a linear combination of the generator exponent and the correction polynomials. These polynomials have no \(y,d,\Omega\); the generator has degree zero in \(s\), while every correction has one \(s\) and one \(\alpha_f\). The \(\Omega_e d^{-1}\) coefficient in these terms is \(-\sum_j(B_j-y_j)f_{e,j}\). Test separately the \(s^0\) generator slice and the \(s\alpha_f\) correction slices, all at the actual Laurent powers of \(\zeta_0,\zeta_1\). Neither can include the \(R_e,L\) or \(M_e,S\) products, whose \(\Omega_e d^{-1}\) term has exactly \(s\) and no \(\alpha_f\). The only other \(\Omega_e\) terms are in \(M_e,L\), \(M_e\) with a correction or generator, and the eliminated \(R_e,S\) products. The first two have degree two in \(s\); the third has no \(d^{-1}\). The remaining products have no \(\Omega_e\). Independence of \(y_j\) in each slice gives \(f_{e,j}=0\) identically for every \(e,j\). Thus no such pairing aggregates contribute, even at a different search vector.

Now \(s\Omega_e d^{-1}\) at neutral \(\alpha,\zeta\) can only pair \(R_e\) with \(L\), or \(M_e\) with \(S\). If \(V_e\) is the matrix for \(M_e,S\) in that order, their sum in this slice is \(y^\top(V_e-W_e)(B-y)\). Its linear \(y\) coefficient and the spanning evaluations of \(B\) imply \(V_e=W_e\).

The linear \(y\) coefficient with \(s\) and neutral \(d,\Omega,\zeta\) is
\[
 \sum_e\lambda_e W_e(r+a)-u_*-\sum_e\lambda_e u_e
 +\omega\sum_eW_e b_e+\sum_{e,b}\eta_{e,b}W_e H^{(b)}
 +\sum_e\alpha_e(W_e-W_e^\top)A .
\]
The first-group generator and \(\lambda\) slots paired with \(L\) supply \(u_*,u_e\), with signs assigned in this equality. Pairing \(M_e\) with \(L\) or a correction brings degree two in \(s\), pairing \(M_e\) with the generator has either \(d\alpha_e\) or \(\Omega_e\), and every pairing with \(S\) other than \(M_e,S\) has \(d^{-1}\). Pairing a power with \(L\) brings a \(\zeta\) factor. The generator and correction combinations with \(R_e\) were removed above. The remaining products cannot have a \(y\) coefficient of the indicated scales. Independence of the private variables forces symmetry by the span of \(A\), the tie \(W_0a=W_1e_0\), separate annihilation \(W_e H^{(b)}=0\), and the two fiber equations \(W_e(r+a)=u_e\). The constant vector \(u_*\) is zero.

The constant-in-\(y\) part with \(s\alpha_e\) and neutral \(d,\Omega,\zeta\) equals
\[
 P_{W_e}+Z_*Q_e+Z_0 R_e^{\rm pol}=\chi_e L_\rho,\qquad \chi_0=\chi.
\]
The \(M_e,S\) products give \(P_{W_e}\). Powers or fixed-tag entries paired with their scale-matched correction bases supply the quotient and remainder terms. The right nonkey correction paired with the first-group generator supplies \(\chi_1\). Other first-group factors against the right correction either add a second \(s\), lack the required neutrality, or, for the first-group \(\lambda\) slots, contain a \(\lambda\). Pairing \(M_e\) with the generator has no neutral \(d,\Omega\) term. The other products of first-group powers, generator and \(\lambda\) slots with \(L,S\) give no constant \(s\alpha_e\) term. The non-sparse lists and aligned shifts have no powers divisible by \(\nu\). Reduce the remainder by the divisor \(Z_{\mathcal K}\), monic in \(X^\nu\), transferring its quotient to the \(Z_*\) term. The reduced remainder still has no exponent divisible by \(\nu\). By D the two matrices pass every Booleanity and exterior test and \((W_0)_{\mathsf b_1,\mathsf b_2}=\chi\).

On any fixed-search identity all remaining search dependence is \(s y^\top\sum_e\lambda_e W_e(r+a)\). Thus it persists on precisely the joint fiber of the two displayed equations. If the stack is zero the identity holds for every formal search vector and \(\chi=0\); if it holds for every search vector both matrices vanish by the fiber equations. A source-only comparison paired with the opposite generator has zero stack, so a fixed-search identity of that kind is formal for all search vectors. These tests establish the view used by the coincidence, charge and extraction arguments.

### Gradients at good marks

The good-mark argument in msis_bound applies to the actual tied pair, now the entire stack. It is nonzero of rank one. Any nonzero symmetric constituent is a scalar multiple of \(vv^\top\) on its joint row line, and Booleanity gives \(v_i^2=v_0v_i\) and \(v_0\ne0\). The gradient in the search coordinates is \(s\sum_e\lambda_e W_e y\). Write \(W_e=c_e vv^\top\), with at least one \(c_e\ne0\). If \(c_0\ne0\), the independent uniform \(\lambda_0\) makes \(c_0\lambda_0+c_1\lambda_1=0\) with probability \(1/q\); otherwise this scalar is nonzero. Independently \(v^\top y=0\) with probability \(1/q\). Three independent gradients fail to span the line with probability at most \(8/q^3<1/q\). Formal equality of target expressions implies equality of both constituent matrices by the full-domain fiber test, so the two-cell sketch uses the entire stack.

The running time with the revised exponent lists has the bound
\[
 t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT},\qquad
 C_R=8I+3L+2C_{\rm post}+C_{\rm set}+C_{\rm desc},
\]
with $I$ for computing the initial exponents at one point, $C_{\rm post}$ for processing one tried expression, $C_{\rm set}$ for fixed transcript initialization, and $C_{\rm desc}$ for the description. Here $I,C_{\rm post},C_{\rm set},C_{\rm desc}$ are the costs for the revised exponent lists, and $C_R=O((N_\star+n)D+\mu)$. We give the dependence on the form indices explicitly.

The per-call bound can be checked by the following implementation in the reduction's unit-operation model. Keep per group a table of assigned exponents indexed both by label and by field value, and a label table status for excluded strings. Both allocated and excluded strings are keys of the same label table, so unused-string sampling excludes both. A label record includes its value at the independent test point and a reference to its first expression node, if any. The reference or zero record is kept on repeated assignments. For an unclassified operand in an addition, scalar product or pairing, keep counters of the remaining exponents and unclassified strings in its group. Draw an integer uniformly below the latter count and compare it to the former count to decide membership. If it is a label, sample a uniformly unused exponent. Insert the relevant forward and reverse entries and update the counts. A rejection only writes its status and updates the unclassified-string count. This gives at most eight operations per unclassified operand: one status lookup, one integer sample and comparison, one exponent sample, two insertions and two counter updates. The conditional laws follow from a uniform injection after the already assigned and excluded labels have been fixed. Record-less labels in answered calls use the common zero expression, at most two further record writes per call.

For a result, allow at most 24 main operations. This includes two lookups of operands and up to three arithmetic operations each at the true and private test points. A result-label lookup, a fresh unused string sample when needed, and the two table insertions use at most four more. Updating both counts uses two. Allow six writes for an expression node (operation tag, operand references, scalar operands if needed, and result reference). The remaining four cover the private-value comparison, recording the first differing target pair, advancing the expression-log index, and checking or recording eligibility for name calls. A name call uses the same routine for negation, and then returns the two labels, with at most two label writes. It is rejected if the input's eligibility flag is absent. Repeated name calls return the already assigned opposite exponent label. An insertion at a known exponent leaves the old reverse entry in place and the private comparison uses its stored record.

For the at most six recovery passes, the forward evaluation at each point takes at most three arithmetic operations per logged gate. The private test point above uses the full exponents. At recovery points, the second-source values and the first-source derivative leaves are prepared before the call loop as described above. Only the first operand of a pairing can contribute a derivative in $r$, since every second-group value is independent of $r$. For each of the at most two trial expressions, traverse the resulting straight-line expression log backwards. A sum or scalar multiplication adds the adjoint times the corresponding scalar derivative to the adjoint of each predecessor. A pairing uses the evaluated second operand as its derivative with respect to the first. For a predecessor that is an input leaf, skip it if its derivative is zero in the current sector. Otherwise it is a first-source coordinate of type $R_{c,j}$ with derivative $\lambda_c$ times the coordinate vector for its index $j$; directly accumulate the adjoint contribution times this scalar in coordinate $j$ of the gradient. This is at most three field operations for each of two precursors: a product by the gate derivative, an additional product for a leaf, and an accumulation. A non-leaf involves just the first product and accumulation. The references in the stored log give direct accesses to indexed registers, and each field operation computes its result in its destination register. Neither uses a label-table lookup. Initialize all node adjoint registers to zero before each reverse pass, using one field write per node and pass, then set the starting adjoints for the trial. These updates compute the derivatives by the chain rule in reverse order. Each recovery point therefore costs at most $3+2(6+1)=17$ operations per call for both expression trials. Initializing the output vectors and the at most two starting adjoints per trial is fixed postprocessing. Including six passes, the call bound is at most $24+2\cdot 8+2+2+6\cdot17=146\le148$. A fresh key-oracle answer takes one lookup, sample and insertion. A fresh seed-oracle answer replaces its one sample by $d_R$ coordinate samples. This gives $(d_R+5)Q_H$ when each oracle has at most $Q_H$ queries.

The fixed work uses at most eight evaluated points. At each, evaluating all QAP polynomials and preparing their powers and corrections costs $O((N_\star+n)D)$. The scalar factors and the single public seed row are linear in the internal dimension plus the matrix width $\ell+1$, which is below $2D$ on the scored branch. At postprocessing, normalizing a nonzero recovered gradient and checking its Boolean and exterior constraints takes $O(N_\star D)$ by direct evaluation. Generic label records, public parameters and transcript initialization cost $O((N_\star+n)D+\mu)$. Lifting is needed at most once per tried expression. Thus the displayed $C_R$ also holds for these arrays.

For one independent entry its nonzero Frobenius image is a basis. For two independent entries the degree-two Moore determinant $a,b$ is $ab^q-ba^q\ne0$, since its vanishing would put $a/b$ in $\mathbb F_q$. Frobenius preserves nonvanishing, so the same test applies to the shifted pair of powers.

### Classification on the complete physical tied-stack domain

Let a nonzero symmetric pair $(W_0,W_1)$ pass Booleanity and satisfy $W_0a=W_1e_0$. Suppose its joint row space $\mathcal V$ has dimension at most three and has no nonzero form-kernel vector. Then the pair is a linear combination of honest tied pairs $(ww^\top,(a\cdot w)ww^\top)$ of Boolean vectors with $w_0=1$ in $\mathcal V$. If both matrices also pass every exterior constraint, each summand with nonzero coefficient is a witness. The zero pair has the empty expansion. On an arbitrary Boolean vector the homogeneous version of the pair has weights $w_0$ and $a\cdot w$, so it reduces to the displayed version at $w_0=1$. We prove this statement for all such pairs regardless of how a pair is obtained and regardless of its fiber mass.

Choose a full-column-rank matrix $A$ whose columns form a basis for $\mathcal V$, and denote its row at index $i$ by $b_i^\top$. There are unique symmetric matrices $X_0,X_1$ with $W_e=AX_e A^\top$: symmetry puts both row and column spaces in $\mathcal V$, so apply a left inverse of $A$ on both sides to construct $X_e$. Put $h_0=A^\top e_0$, $h_1=A^\top a$. The actual form $z(v)=v_0+T(a\cdot v)$ is injective on $\mathcal V$, so $\dim\mathcal V\le2$ and $h_0,h_1$ span its coordinate dual. If $h_0=0$, the dimension is at most one, and any nonzero constituent is a scalar multiple of $w w^\top$ with $w_0=0$. Booleanity gives $w_i^2=0$ at every other coordinate, impossible. Thus $h_0=b_0\ne0$.

The tie reads $X_0h_1=X_1h_0$. Define a linear matrix-valued map $X(h)$ by $X(h_0)=X_0$ and $X(h_1)=X_1$. In dimension two this uses the independent spanning pair. In dimension one $h_1=t h_0$ for a scalar $t$, and the tie says $(X_1-tX_0)h_0=0$, forcing $X_1=tX_0$ and giving consistency. The trilinear form $C(h,x,y)=x^\top X(h)y$ is symmetric in the last two positions. The tie gives symmetry of the first and last on the spanning pair, for every middle vector, and hence on all vectors by linearity. So $C$ is fully symmetric. Each Booleanity equation is $C(h,b_i,b_i-b_0)=0$ for all $h$, since it holds on $h_0,h_1$ by the tests on both matrices.

In dimension one select $p$ with $b_0^\top p=1$. A symmetric trilinear form is a scalar multiple of the cube of $h^\top p$. In dimension two choose a row $b_j$ independent of $b_0$ and, for $\delta=0,1$, choose $p_\delta$ with $b_0^\top p_\delta=1$ and $b_j^\top p_\delta=\delta$. The Booleanity equation at $j$, evaluated on first arguments $b_0$ and $b_j$, gives
\[
 C(b_0,b_j,b_j)=C(b_0,b_0,b_j)=C(b_j,b_j,b_j).
\]
Thus only $C(b_0,b_0,b_0)$ and this shared value are free. The cubes of the linear forms $h^\top p_0,h^\top p_1$ have the two respective value pairs $(1,0)$ and $(1,1)$ on these entries. In either dimension there exist scalar coefficients $c_\delta$ such that
\[
 X(h)=\sum_\delta c_\delta(h^\top p_\delta)p_\delta p_\delta^\top.
\]
The $p_\delta$ are independent in dimension two, since their evaluations on $b_0,b_j$ are $(1,0),(1,1)$, and are nonzero in dimension one. Put $w_\delta=Ap_\delta$. Evaluating $X$ at $h_0,h_1$ gives exactly the proposed pair with both honest weights.

For any linear matrix test $f$ on both constituents, vanishing is equivalent to $\sum_\delta c_\delta f(w_\delta w_\delta^\top)p_\delta=0$. Indeed the two test equations are the evaluations of this vector against the spanning $h_0,h_1$. Independence of the $p_\delta$ means $c_\delta\ne0$ implies each such test vanishes on $w_\delta w_\delta^\top$. With $(w_\delta)_0=1$, its Booleanity equations make every coordinate Boolean; D's exterior equations then say its projection is a witness. These are precisely all possible normalized Boolean vectors in $\mathcal V$ because at the independent pivot row their values must be zero or one. If a Boolean vector with homogeneous entry zero is also present, it is zero in dimension one. In dimension two its pivot pair is either $(0,0)$, giving zero, or $(0,1)$. The square at $(0,1)$ is independent of the two squares at $(1,0),(1,1)$. Its first weight is zero because $w_0=0$. Its second weight is nonzero by injectivity of the form on $\mathcal V$. Testing the independent square in the second constituent forces its coefficient to be zero. The zero assignment contributes the zero stack. This proves the full-domain two-cell classification and the full no-kernel consequence used in Targets.

The two matrices satisfy the scalar tie, and the rank bound applies to their entire vertical stack.

## Amendment P1

Require $\Delta\le D$, $J=\lceil(D-1)/\Delta\rceil+\lceil\nu n_{\mathsf c}/\Delta\rceil$, $J'=1$, $\nu\mid\Delta$, and $n\le D$. These are $J_Q$ quotient chunks of length $\Delta$ spanning $[0,D-1)$, and $J_R$ remainder chunks spanning $[0,\nu n_{\mathsf c})$. The quotient right multiplier has degree $D$; the remainder right multiplier has degree $D-\nu n_{\mathsf c}$. A complete allowed interval therefore produces terms of degrees at most $2D-2$ and $D-1$, respectively, when truncated at the supported coefficient lengths. The formal comparison permits every padded position. The ceiling definition gives $(J_Q-1)\Delta<D-1$. This bound on the integer highest quotient shift is at most $D-2$, so its right source polynomial part has degree at most $2D-2$. Likewise the highest remainder shift satisfies $(J_R-1)\Delta<\nu n_{\mathsf c}$, so its right source polynomial part has degree below $D$. The bounds in C7 apply before imposing any honest coefficient restrictions. All shifts are multiples of $\nu$.

The sparse quotient exponents are the multiples of \(\nu\) up to \(D-2\), grouped into blocks of \(c_s\) such indices. The sparse right shifts \(j\nu c_s\) satisfy \(j\nu c_s\le\nu(S_0-1)<D-1\) for \(0\le j<J_S\). This preserves the right degree bound in C7, and the new bases enter exactly the existing inverse-\(\zeta_0\) correction classes. In the neutral constant slice of C7 their products with sparse powers or fixed-tag entries contribute only to \(Q_e\), since each right base still contains \(Z_*\). Remainder shifts are unchanged, and \(R_e^{\rm pol}\) still has no exponent divisible by \(\nu\). After canonical reduction of the remainder, the identity with \(\deg P_{W_e}\le2D-2\) and \(\deg(Z_0R_e^{\rm pol})<D\) forces \(\deg Q_e\le D-2\). This argument allows every padded sparse position in the formal source space.

## Amendment n1

For $L=N+98739$ internal coordinates including zero, put $S_0=\lceil(D-1)/\nu\rceil$ and take
\[
 n_1=4L+c_s+\Delta-\Delta/\nu+7 .
\]
Transmit the two $[R_{c,i}]_1$ arrays, the two $[M_{c,i}]_1$ arrays, and the two $[\lambda_c]_1$ elements. For the sparse quotient powers send $[\zeta_0\tau^{\nu j}]_1$ for $0\le j<c_s$. For non-sparse exponents send $[\zeta_1\tau^a]_1$ for $1\le a<\Delta$ with $\nu\nmid a$. Since $\nu\mid\Delta$ there are $\Delta-\Delta/\nu$ such entries. The five fixed tag entries below are each at scale $\zeta_0$. These exhaust the first-group ciphertext slots.

The second-group factor arrays are $[L_i]_2$ and $[S_i]_2$. For $J_Q=\lceil(D-1)/\Delta\rceil$ and $J_R=\lceil\nu n_c/\Delta\rceil$ send for each $c$
\[
 [s\alpha_c Z_*(\tau)\tau^{j\nu c_s}/\zeta_0]_2\ (0\le j<J_S),\qquad
 [s\alpha_c Z_*(\tau)\tau^{j\Delta}/\zeta_1]_2\ (0\le j<J_Q),\qquad
 [s\alpha_c Z_0(\tau)\tau^{j\Delta}/\zeta_1]_2\ (0\le j<J_R).
\]
Their count is $2(J+J_S)$ with $J=J_Q+J_R$. Send the one second-source nonkey correction slot of C7. An optional generator repeat makes the second-group count even as specified in n2. Each transmitted source slot uses one fixed-base generator multiplication, including the optional padding. There is one target ciphertext element $[h\kappa]_T$, the seed and the masked message. The key itself uses a fixed-base exponentiation at $\kappa$. The source generators come from setup.

### Quotient/remainder and tagged differences on completed witnesses

For any tagged completed witness $v$ use the identity from D
\[
 P_v-d_v L_\rho= Z_*Q_v+Z_0R_v,\qquad d_v=b_1b_2 .
\]
The canonical remainder $R_v$ has degree below $\nu n_c$ and no exponent divisible by $\nu$. This follows from the exterior constraints because the new tag terms and the completion Booleanity coordinates do not change $P_v/Z_0$ on the constraint cosets. The quotient degree is at most $D-2$. The same $Z_*$ appears in every used variant, including the zero-key corners.

Let $w$ be the completed ordinary vector, with the homogeneous coordinate one and all three tags presently outside $w$. Write $v_0=(w,0,0,t)$ and $v=(w,b_1,b_2,t)$. Let $d_1',d_2',d_3'$ be the tag points and $L_1,L_2,L_3$ their Lagrange polynomials. The tag polynomials have $A_i=B_i=L_i+c_*L_\rho$ for $i=1,2$ and $A_3=B_3=L_3$, where $2c_*^2=1$ in D. Over all ordinary indices $0\le j\le N+98735$, including each completion coordinate, put $S_j^{\rm ord}=A_j^{\rm ord}+B_j^{\rm ord}$ and
\[
 U=(X-d_1')(X-d_2')(X-\rho),\qquad
 G_j=\frac{S_j^{\rm ord}+\mathbf1_{j=0}(L_1+L_2+c_*L_\rho)}{U},
 \qquad
 G_w=\sum_{j=0}^{N+98735}w_jG_j .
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

Split the sparse quotient coefficients of the baseline and two tag directions into the blocks \(\nu(jc_s+i)\), \(0\le i<c_s\), using only supported coefficients. For each block evaluate the three varying pieces by MSM on the same \(c_s\) sparse powers and form the actual corner combination. Add the five fixed-tag values only to block zero at their common scale \(\zeta_0\). Their pairing in that block gives \(s\sum_c\xi_c\alpha_c Z_*F_v(\tau)\) independently of the exponents in the fixed polynomials. For other quotient exponents and all remainder exponents use the aligned nonsparse powers as in P1. Pair each combined left value with the two-term weighted sum of its matching right correction bases. This yields \(J+J_S\) correction pairings per full corner. In both groups the factor and selector sums are as in C7; a rejected trial needs only its source zero tests.

For a prescribed admissible placement outside the scored subgroup setup, compute the same $P_{v_0}$ and $G_w$ by ordinary polynomial evaluation, multiplication and division of the setup's Lagrange basis polynomials. Divide by $Z_0$ and then use quotient and remainder by $Z_{\mathcal K}$ as above. Each $Q_i$ uses the same quadratic multiplier. This computes precisely the same scalar polynomials and the same group operands; it establishes correctness at all permitted placements. The finite FFT pricing below applies to the designated subgroup setup of D.

### Bounded finite scalar decryption

Only the baseline interpolation, sparse division and the two direction polynomials require long scalar computation. For the baseline, the degree-$D$ point system lies in the subgroup of order $M=2^{22}$. For either ordinary witness polynomial $F=A_{(w,0,0,0)}$ or $B_{(w,0,0,0)}$, its partial fractions give
\[
 F(X)=\frac{Z_*(X)}{X^M-1}
       \sum_{j=0}^{M-1}X^j\sum_{p\in\mathcal P}
        \frac{F(p)p^{-1-j}}{Z_*'(p)} .
\]
Indeed $F/Z_*$ has this simple pole expansion and multiplication by $X^M-1$ gives the geometric sums because $p^M=1$. Public point coefficients may be stored with multiplier $1/(pZ_*'(p))$, so sums over selected completed Boolean bits are additions. For each polynomial use one length-$M$ transform for the ordinary numerator and one on each of the two cosets in the shifted order-$2M$ subgroup. The shifted subgroup is disjoint from all QAP points. The input scaling costs at most $4M$ for both polynomials. For the primary common direction $G_w$ on the first shifted coset, evaluate the sum of the ordinary numerators with its fixed factor $Z_*/((X^M-1)U)$ and add $(L_1+L_2+c_*L_\rho)/U$. A length-$M$ unnormalized inverse and its fixed point and coefficient factors need at most $T(M)+2M$ products, where $T(B)=B\log_2(B)/2-(B-1)$ counts nonunit radix-two twiddles. Multiplying $G_w$ by each of the two fixed quadratics $UA_i/Z_*$ uses four products per two consecutive coefficients by interpolation at $0,1,-1$ and the leading term. Over the two quadratics this costs at most $4(D-3)+2$. The resulting direction budget is $66,154,235$ products, computed as the unpadded $65,759,295$ plus $4\cdot98735$. These operations include the completion terms through the initial selected input coefficients.

For $t=1$, add the precomputed third-tag numerator entries to the two arrays. The products of the two numerators times the fixed factors, followed by the unnormalized inverse of length $2M$ and undoing its coefficient shift, recover $G_{\rm base}=P_{v_0}/Z_0$. The combined baseline count is $6T(M)+4M+4M+T(2M)+U_*=380,713,927$, where $U_*=(D-1)+\nu n_c$ is the needed coefficient length. This is the original unpadded count $380,615,192$ plus 98735. Both transform lengths suffice on the padded degree. Dividing $G_{\rm base}$ by $Z_{\mathcal K}$ with polynomial variable $Y=X^\nu$ gives $Q_{v_0},R_{v_0}$ in each residue. The reversed quotient is a low product with the fixed reciprocal of the reversed divisor, truncated at $S_0=1932$ coefficients; the remainder is a low product with the fixed divisor truncated at $1692$ coefficients.

For either truncation, split the varying and fixed factors at $Y^{1024}$. The required terms are $A_0H_0+Y^{1024}(A_0H_1+A_1H_0)$, with block degrees at most 1023. Two forward transforms of length 2048, three pointwise products with fixed spectra including normalizations, and the two needed inverse prefixes compute them without wrap. The degree bound is 2046. The nonunit twiddle count $R(B,i,o)$ for input prefix $i$, output prefix $o$ is zero when either length is zero or $B\le2$. Otherwise, split even/odd, take both subtransforms through the prefix $\min(o,B/2)$, and charge that prefix minus one nonunit products when the odd part is nonempty. For the quotient truncation at 1932, a full length-2048 transform bounds each of the four transforms. Its radix-two twiddle count is $R(B,B,B)=2R(B/2,B/2,B/2)+B/2-1$, with value zero at $B=2$, hence $R(2^j,2^j,2^j)=(j-2)2^{j-1}+1$ and $R(2048,2048,2048)=9217$. The three pointwise products bring the bound to $4\cdot9217+3\cdot2048=43012$. Retain the exact remainder truncation counts $(9217,8861,9217,8861)$ at length 1692, including a cost of $42300$ with pointwise products. Thus the residue products cost at most $2048(43012+42300)=174718976$.

Adding gives the complete QAP scalar subtotal
\[
 380713927+66154235+174718976=621587138 .
\]
The one seed coefficient and all witness form sums use only additions. Additional scalar setup for the decoder uses at most $10000$ products, even allowing the previously counted generic two inverse costs of at most 508 products each and binary exponentiation for the public center arithmetic. Integer index checks and sampling use no field multiplications. Thus the scalar decoder workload outside group and search is at most $621597138$, which is below the checked ledger constant $622000000+33n^2+81936K_2+5k$ in I3. The guarded budget is $632000000+m$. No mask polynomial transforms or field product ledgers are required for the two-cell operation; the retained I3 budget safely bounds this exact smaller implementation.

The same baseline, remainder, and two direction polynomials serve both cells. Only the fixed right scalar factors in the pairings differ. All these scalar transforms are performed once.

### Actual tag choice and recovery

For third tag $t'=0$ first try the three zero-key corners $c=(w,0,0,t')$, $a'=(w,1,0,t')$ and $b'=(w,0,1,t')$. At each compute $u_x=a\cdot x$ from the public seed row and form the second-source sum $[L(x)]_2$ and the two-term first-source sum $[\lambda_0]_1+u_x[\lambda_1]_1$. Check that both source elements are nonzero at all three corners. If a check fails, repeat for third tag one. If neither trial succeeds, use the evaluation-point fallback. Tests use only $y$, the public seed and the independent $\lambda$ slots, independent of the integer sampler. For the chosen triple also form the same source base operands for target corner $v=(w,1,1,t')$, whose base may be zero. At most seven first-source selector sums are needed, and dec_msm_g1 allots eight.

For each of the four selected corners $x$, sum both $R_e$ arrays on $x$ and take their two-term first-source MSM with coefficients $1,u_x$. Pair it with $[L(x)]_2$. Sum both $M_e$ arrays on $x$ and take the same two-term left MSM, then pair once with $[S(x)]_2$. On each quotient or remainder position take the two-term weighted MSM of its right correction bases and pair with the corresponding shared left operand. The five fixed tag directions enter those left values as already specified and are independent of the cell. Only on the target corner, use the additional nonkey right element times $u_v$ and pair with the first generator, subtracting its contribution. These steps give exactly the exponent in C7. The separate search base $P_x$ pairs the first-source weighted selector with the already computed second-source $L$ sum.

For the three zero-key corners the exponents are logarithms at the corresponding nonzero bases. Center $c$ using $c_c+a\cdot c$, and for each increment remove the recovered anchor $r(c)$, its own seed offset, and the mean-floor center of its variable tag. These are the exact centered increments from Bsearch. Reconstruct $r(v)=r(a')+r(b')-r(c)$ and subtract $(r(v)+a\cdot v)P_v$ from the target corner. The remainder is exactly $[\kappa]_T$, because the first honest weight equals one. This also holds when $P_v$ is zero. Query the key oracle using that element.

### Exact evaluation-point fallback

If both triples have a zero search-base operand in at least one of their three corners, use the following mode of the same search. The non-sparse list contains $P_1=[\zeta_1\tau]_1$ and $P_2=[\zeta_1\tau^2]_1$ because $\nu=2048$ and $\Delta\ge\nu$. Check whether $P_1$ is zero. When it is, $\tau=0$ since $\zeta_1\ne0$. In that case use $E_*=[s\alpha_0Z_*(\tau)]_T$ obtained by pairing the sparse entry $[\zeta_0]_1$ with its published matching right correction. Return the integer $j=0$ and use the target $K=E_*/((-\rho)Z(\rho))$. Its denominator is nonzero since $\tau=0$ is outside the QAP points on this branch.

When $P_1\ne0$, pair $P_1,P_2$ with the existing unshifted non-sparse quotient right correction $[s\alpha_0 Z_*(\tau)/\zeta_1]_2$. These pairings give $E_0=[s\alpha_0Z_*(\tau)\tau]_T\ne0$ and $E_1=[s\alpha_0Z_*(\tau)\tau^2]_T$. The group has prime order $q$, so $jE_0=E_1$ has a unique solution $j$ in $[0,q-1]$, the representative of $\tau$. At stage $h$ set $w=2^h$, tabulate $iE_0$ for $0\le i<w$, and test $E_1-k wE_0$ for $0\le k<w$. Verify index $kw+i<q$. The first stage with $w^2>j$ suffices. Use one generator inverse across stages and at most $h$ doublings to prepare each inverse stride. The traversal counts at most $4w$ target operations per stage and fewer than $16\sqrt{j+1}$ over all stages. After this mode returns $j$, compute
\[
 K=\frac{E_0}{j(j-\rho)Z(\rho)} .
\]
Here division of a target-group element by a scalar means multiplication by its field inverse. This denominator is nonzero. In both modes $K=[s\alpha_0 L_\rho(\tau)]_T=[\kappa]_T$ because $Z_*=(X-\rho)Z$. Query the key oracle at $K$ and recover the message. These operations use the actual existing transmitted entries, including at any prescribed admissible placement. The fallback adds at most two pairings and no further source MSMs. The selector MSMs are charged in dec_msm_g1. The ordinary mode returns the three centered logarithms $T=(t_0,t_1,t_2,0)$, while the evaluation-point mode returns $T=(0,0,0,j)$. The single signed result is the largest-magnitude component, with a fixed tie convention. The bounded witness logs retain their integer range $B_{\rm search}$. The separate fourth coordinate has the exact index range $[0,q-1]$. The search ledger covers both modes.

## Amendment n2

The two second-source arrays have length \(L=N+98739\). Transmit \(2(J+J_S)\) second-source correction bases and the single nonkey correction. Repeat the second-source generator to obtain the even count \(2n_2\), where \(n_2=\lceil(2L+2(J+J_S)+1)/2\rceil\). Every slot uses a fixed-base multiplication.

## Amendment dec_sum_g1

The four first-source arrays cost at most \((N+1)/2+98735\) additions each on the completed ordinary witness at the tariff weight, and at most 24 tag additions per array for the trials and full corners. Each of the two quotient directions enters at most two corners for each sparse or nonsparse quotient block, costing at most \(4(J_Q+J_S)\) additions. The fixed tags and remaining updates fit in 64 additions. The count is \(4((N+1)/2+98759)+64+4J_Q+4J_S\); other witness weights use the same algorithm.

## Amendment dec_sum_g2

Each of the two second-source arrays needs at most $(N+1)/2+98735$ ordinary additions and 12 tag additions across its trial and full-corner sums. For $L$ on the selector trials, every trial uses the same ordinary sum; there are at most eight corners, with at most twelve tag ones across both triples and the selected target. The shared $S$ is needed only on the four selected corners. Include 50 fixed additions, giving $2((N+1)/2+98747)+50$.

## Amendment dec_msm_g1

The three quotient trains use at most $3(D-1)$ slots, and the remainder uses at most $(\nu-1)n_c$. Four two-term weighted $M$ sums and four two-term weighted $R$ sums add sixteen slots. Eight two-term selector sums add sixteen. Thus the first-source count is $3(D-1)+(\nu-1)n_c+32$.

## Amendment dec_msm_g2

Four full corners each make \(J+J_S\) two-term second-group correction sums. The sole nonkey correction is one additional scalar MSM point, for \(8(J+J_S)+1\) total.

## Amendment dec_pairings

At each of the four full corners use two factor pairings, one search-base pairing and \(J+J_S\) correction pairings. Subtract the nonkey term by one pairing at the target. A rejected selector trial uses no pairing. The mutually exclusive evaluation-point branch uses at most two pairings, and its sparse branch uses the retained \(j=0\) right base. The bound is \(4(J+J_S+3)+1=4933\).

## Amendment search_spread

Put $N_o=N+98735$ in this section. Write $u$ for the integer sampler vector of Bsearch before reduction into the field. Its logs agree with those of the emitted vector on the completed witness and all its tags.

### Guessing probability for the centered sampler

This gives the amended stack and cutoff definitions and the corresponding Lemma 4.5. On internal coordinates let $W$ be the vertical concatenation of any finite family of matrices. Its rank $d$ is the dimension of its row space, and $\operatorname{gp}(W)=\max_y\Pr[Wr=y]$ for the bounded integer sampler. Passing means that each matrix is symmetric and passes the Booleanity and constraint tests in D; usable for a tied sector has its full meaning in C7. Every good mark passes its actual ties and the complete stack has rank one and no kernel by msis_bound.

Use the original raw threshold and a separate comparison cutoff. A raw stack is heavy when $\operatorname{gp}(W)>\theta=1/(2g)$ and light for this definition otherwise. This definition applies to every raw stack, including matrices that fail Booleanity or another passing test. Below we establish Lemma B.8 universally on exactly this heavy domain using the actual costed Euclidean instance. For the generic monitor and P5, a separate designation of a low-fiber expression means $\operatorname{gp}(W)\le\theta_c$, where $\theta_c$ is the new comparison parameter appearing in $E$. A good first mark requires the actual formal identity, usability derived in C7, and $\operatorname{gp}(W)>\theta_c$. In particular good first marks are allowed in the entire interval $(\theta_c,\theta]$. Their extraction proof is given explicitly in Targets. The named heavy assertion uses the higher raw threshold throughout.

The arbitrary-stack pivot bound and its homogeneous improvement are proved in Bsearch for these widths. The raw and usable cases are proved in msis_bound. In the formulas below $G$ is the common width of the tag and diamond draws, so $G_\diamond=G$. Completion draws use the layer-specific widths in Bsearch and width $G$ on the 39 wide balance positions. The honest logs use the literal bounded integer sampler. Cell masks disappear in the combinations for the completed witness by C7.

Put $\sigma_0=g\sqrt{N/48}$ for the exterior-only reference and
$\sigma_F=g\sqrt{(N+\frac{635325220584526363}{500000000000})/48}$ for the primary upper deviation. Let $C_A=8149943/5000000$. Here $\kappa$ and $\kappa_\diamond$ are fixed as in Bsearch. For the primary unrounded variance, the coefficient of $g^2/48$ is bounded by $N+\frac{627215716392526363}{500000000000}+2\kappa^2+4\kappa_\diamond^2=N+\frac{635325220584526363}{500000000000}$.

The amended spread is
\[
 \max\left\{\sqrt{(\sigma_F+3/2)^2+g^2/2^{234}},
 \sqrt{(\sigma_F+3/2)^2+G^2+g^2/2^{234}+135},
 \left[\frac{20}{37}\left(\frac{10001}{10000}
    (C_A\sqrt{\sigma_F}+(12593/5000)\sqrt{G/2})+\mathrm{1497000}\right)\right]^2 \right\}.
\]
For ordinary search its record consists of the anchor and the two centered tag increments (with a zero fourth entry). The selector tries third tag zero first and uses only the independent source base tests and seed, and does not depend on the integer sampler. It does not use sampled search coordinates. On the primary branch the anchor has second moment at most $(\sigma_F+3/2)^2$ by Bsearch. The sum of the two squared increments is at most $G^2$ since each has magnitude at most $(G+1)/2$. In the secondary ordinary case add $4G^2/48$ to the unrounded upper variance of the anchor to account for tag three. For the fixed admitted shape, the exact unrounded variance coefficient including the third tag and allowing the two increment squares is
\[
 (N+\frac{627215716392526363}{500000000000}+6\kappa^2+4\kappa_\diamond^2)/48+\kappa^2=\frac{901454090248526363}{24000000000000}<45000 .
\]
The floor errors fit in the strict gap by $g\ge2^{64}$. Its rare contribution is below $9\cdot45000g^2/q<g^2/2^{234}$ since $q>2^{253}$ and $9\cdot45000<2^{19}$.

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
 M=N+\frac{627215716392526363}{500000000000}+2\kappa^2+4\kappa_\diamond^2,\qquad
 \sigma^2=\operatorname{Var}(S+T)=\frac{g^2M-(N+A+6)}{48},\qquad
 b_0=\frac{\operatorname{Var}(S)}{\sigma^2}>\frac{N-1}{M}>\frac{11}{50} .
\]
Both strict bounds follow from $g^2>N+A+6$ and the exact fixed-shape comparison. With $v_i$ the variances of the independent normalized summands of $T/\sigma$,
\[
 \sum_i v_i^2<
 \frac{\frac{212825175384214150994406871473283}{500000000000000000000000}+2\kappa^4+16\kappa_\diamond^4}{(M-1)^2}
 =\mathrm{\frac{278589233624279723858406871473283}{1381691195855942761710833578084015538}}<\frac1{4500}.
\]
An output draw at layer multiplier $w$ has variance $(w^2g^2-1)/48$ after its half coefficient. The wide balance and two tag variances use $\kappa$. The diamond variance is $(\kappa_\diamond^2g^2-1)/12$. The denominator bound follows from $g^2>N+A+6$. These comparisons use the displayed rational widths and $A=\mathrm{98735}$.

Write $\phi_S,\phi_T$ for the characteristic functions of $S/\sigma$ and $T/\sigma$. The normalized Fourier integral for $\phi_S-e^{-b_0t^2/2}$ is bounded by $1/150000$ using the exterior comparison above, after rescaling the integral by $\sqrt{b_0}\le1$. Multiplication by $\phi_T$ cannot increase its absolute integrand. For each summand of $T/\sigma$, the centered uniform law is symmetric and its fourth moment is at most $3v_i^2$, because its squared maximum absolute value is at most three times its variance. Its characteristic function and its Gaussian factor both lie in $[1-v_i t^2/2,1-v_i t^2/2+v_i^2t^4/8]$ for all real $t$ by the cosine and exponential Taylor inequalities. Telescoping these factors, whose moduli are at most one, gives
\[
 |\phi_T(t)-e^{-(1-b_0)t^2/2}|\le \frac{t^4}{8}\sum_i v_i^2.
\]
Multiplying by $e^{-b_0t^2/2}$ and integrating with weight $(2/\pi)t^{-2}$ gives a normalized error at most
\[
 \frac{\sum_i v_i^2}{16\sqrt{\pi}(b_0/2)^{3/2}}
 < \frac{20163/100000000}{28/25}.
\]
For these exact widths use the sharper ordinary variance share. The displayed formula for \(M\) gives \(N-1-(589/2500)M=\frac{54856575713972193}{1250000000000000}>0\), so \(b_0>589/2500\). Consequently the denominator \(16\sqrt{\pi}(b_0/2)^{3/2}\) exceeds \(28/25\): using \(\pi>3\), the exact square residual is \(256\cdot3((589/2500)/2)^3-(28/25)^2=\frac{509407}{488281250}>0\). The exact variance-square fraction displayed above is less than \(20163/100000000\), with residual \(\frac{58109807700759267425143789852646347}{69084559792797138085541678904200776900000000}>0\). The exterior and remaining Fourier contributions bound the normalized positive-part difference at every threshold by \(1/150000+(20163/100000000)/(28/25)\).

The unrounded standard deviation \(\sigma\) exceeds \(g\), since its exterior component alone has variance \(N(g^2-1)/48>g^2\). The actual centered integer differs from the unrounded expression by at most \(3/2\) from Bsearch. The map \(x\mapsto(|x|-v)_+\) is 1-Lipschitz, so after normalization the rounding error is at most \(3/(2\sigma)<3/2^{86}\) using \(g\ge2^{85}\). The sum is below \(1/5356\), since \(1/5356-1/150000-(20163/100000000)/(28/25)=\frac{5869}{449904000000}>3/2^{86}\). When using a larger comparison scale \(\widehat\sigma\ge\sigma\), multiply the bound by \(\sigma/\widehat\sigma\le1\) and use threshold \(v\widehat\sigma/\sigma\ge v\) in the normalized bound. That normal positive part is bounded by the term at \(v\), and the error term stays bounded.

### Local mass of the primary integer anchor

Let $K=\sum_{i=1}^{L-1}(2v_i-1)r_i$ for the primary tag corner , let \(r_\diamond\) denote the diamond coin \(u_\diamond\), and put $\mu_K=\mathbb E K$, $s_K^2=\operatorname{Var}K$. The integer identity $X=A_0-c_v+r_\diamond+\lceil K/2\rceil$ follows because $\sum v_i r_i$ is an integer and the first floor in Bsearch subtracts half the sum of the ordinary draws. The last tag is zero here. Write $M=N+\frac{635325220584526363}{500000000000}$, so $\sigma_F^2=g^2M/48$. The actual widths give
\[
 s_K^2/g^2 = (M-4\kappa^2-(N+A+2)/g^2)/12 .
\]
The sum of the fourth powers of the width multipliers is \(\frac{220328139466443659090406871473283}{500000000000000000000000}\), using multiplier one on exteriors, the stated layer widths on intermediate and terminal bits, and the common multiplier of the wide balance draws and two tags. Here $g^2>N+A+2$. The exact rational width checks yield
\[
 370<s_K/g<400,\qquad (1993/2000)^2 M<M-4\kappa^2-1,\qquad
 \frac{\frac{220328139466443659090406871473283}{500000000000000000000000}+1}{1760\cdot370^4}<\frac1{74853},
 \qquad 14\kappa<2(370),\qquad \kappa<370/7 .
\]
In the local mass comparisons, the differences certifying these four successive choices are
\[
\begin{split}
 1/74853-(W_4+1)/(1760\cdot370^4)&=\frac{394539091792786105774449610347601}{1234521845330400000000000000000000000000000}>0,\\
 1/58106^2-9/[192\cdot74853^2(49/100)^5]&=\frac{18927839068547}{1781228054929065181236106092}>0,\\
 1/58079-1/58106-2^{-27}&=\frac{124570141}{226474858576347136}>0,\\
 1/48540-L_{\rm loc}&=\frac{1426666715263405046267994001413798911}{2670428931235012187700743982428973327974400000}>0,
\end{split}
\]
where \(W_4\) is the displayed sum of the fourth powers of the width multipliers and \(L_{\rm loc}\) is the final local error bound below with \(g\) replaced by \(2^{85}\). The squared comparison uses \(\pi>3\). These are direct powers and products of the displayed positive rationals. In particular $s_K>(1993/1000)\sigma_F$.

Inverting the characteristic function of the centered integer sum on one period, the atom times $s_K$ differs from the corresponding standard normal density $\varphi((j-\mu_K)/s_K)$ by at most $1/\pi$ times the positive-frequency integral of the absolute characteristic-function difference. This follows from orthogonality of $e^{it(k-j)/s_K}$ on $[-\pi s_K,\pi s_K]$ and the Gaussian Fourier integral. The centered factor for a draw of width $w$ is $\operatorname{sinc}(wt/(2s_K))/\operatorname{sinc}(t/(2s_K))$ by the finite geometric series, unchanged under negation. On $|x|\le1$ the logarithm of $\operatorname{sinc}x$ lies between $-x^2/6-x^4/110$ and $-x^2/6$. The lower Taylor bound gives $\operatorname{sinc}x\ge1-x^2/6+(41/5040)x^4$ by retaining the term $-x^6/5040$ and using $x^2\le1$. For $y=x^2/6-(41/5040)x^4$ in $[0,1/6]$, $\log(1-y)\ge-y-y^2/[2(1-y)]$. Since the quadratic penalty is at most $x^4/60$, the fourth-order loss is at most $(43/5040)x^4<x^4/110$. For the upper bound, the fourth Taylor upper polynomial is at most $e^{-x^2/6}$ by using the alternating exponential lower polynomial through degree three in $x^2/6$.

On $0\le t\le14$, every argument is at most one by the width checks. The quadratic terms of the log product give exactly $-t^2/2$. The remainder in magnitude is below $t^4/74853$ because the width numerator fourth powers are bounded by the displayed sum, plus the denominator contribution $(N+A+2)/g^4<1$. The positive part of the log error is below $t^2/100$: it can only come from the common denominators, and their full log correction is at most $(N+A+2)t^2/(20s_K^2)<t^2/100$ by the same log bound. Thus pointwise the difference is below $(t^4/74853)e^{-49t^2/100}$. Its normalized integral, extended to infinity, is
\[
 \frac3{8\cdot74853(49/100)^{5/2}\sqrt\pi}
 <\frac1{58106}
\]
by $\pi>3$ and squaring.

On $14\le t\le330$ retain only the $N$ exterior factors. Their numerator arguments are below one and their quadratic variance fraction is above $(N-1)/M>11/50$. The denominator correction just bounded is still below $t^2/100$, so their product is below $e^{-t^2/10}$. Its integral is at most $(10/28)e^{-196/10}<2^{-28}$ by $t^2\ge196+28(t-14)$ and $\log2<7/10$ (the exponential series through degree three at $7/10$ exceeds two). On $330\le t\le4000$ the exterior numerator argument is at least $2/5$, while the denominator argument is below $11/g$. The absolute numerator sinc is below $974/1000$ by the Taylor bound at $2/5$, its monotonicity up to $\pi$ and the bound $1/\pi$ beyond. The denominator is above $99/100$ by the quadratic Taylor lower bound. Their ratio is below $99/100$, and the integral of all exterior factors is below $3700(99/100)^N<2^{-100}$. In the remaining interval through $\pi s_K$, concavity of sine on $[0,\pi/2]$ bounds the same ratio by $\pi s_K/(gt)<1400/t$. Integrating its $N$-th power from 4000 gives less than $1400\cdot2^{-(N-1)}/(N-1)$. Finally the standard normal Fourier tail above 14 is at most $e^{-98}/14$. The combined tail is less than $2^{-27}$. This establishes the uniform local comparison error $1/58079$ for $K$.

### Uniform local comparison for the exact anchor

Let $s=s_K/2$ and $D_\diamond=r_\diamond-\mathbb E r_\diamond$. Each value $X=x$ corresponds, conditional on the diamond draw, to two consecutive $K$ values by the ceiling identity. After normalizing by $s_K$ their deviations from the mean differ from $(x-D_\diamond)/s$ by at most $3/s_K$, since the public center rounds down by less than one. With $\widehat\sigma=b^2/A_*$ for the width below, the local bound already established gives
\[
 \left|\widehat\sigma\Pr[X=x]
 -\frac{\widehat\sigma}{s}\,
      \mathbb E\varphi\big((x-D_\diamond)/s\big)\right|
 \le \frac{\widehat\sigma}{s}\left(\frac1{58079}+\frac3{s_K}\right).
\]
Here $|\varphi'|\le1$ by its derivative $-z\varphi(z)$ and $\varphi(0)<2/5$.

Replace $D_\diamond/s$ by an independent centered Gaussian $Z$ of the same variance $v$. Put $a_\diamond=1/7$. Since $s_K>370g$ and $\kappa_\diamond<370(1/7)$, the absolute scaled box endpoints are below $a_\diamond$. The variance is at most $a_\diamond^2/3$. All odd moments vanish. Put $m=G_\diamond$. In unscaled units add a uniform jitter $J$ on $[-1/2,1/2]$. The sum $D_\diamond+J$ is continuous uniform on $[-m/2,m/2]$, so its fourth moment is $m^4/80$. Expanding by independence gives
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
 \le\frac{1004}{1000}\left(\frac1{58079}
           +\frac3{370g}+(1/7)^4/150+(11/1890)(1/7)^6\right)+2^{-21}
 <\frac1{48540}.
\]

### Five-segment staggered anchor schedule and ordinary tail

Use \(A_*=25/16\), \(b=\lceil\sqrt{A_*\sigma_F}\rceil\), and \(U=V=3\). The signed centers through \(t_A=\lfloor Ub/2\rfloor\) are \(C_i=2bi+(i-1)1_{i\ {\rm odd}}\) and \(-C_i\), the same staggered centers as for the increments. Above \(t_A\) use \(C_i=2bi\) and its negative. Emit center zero once and continue in signed ordinal order \(2i,2i+1\). Compare distinct-center midpoints only among the staggered prefix. The search retains centers whose radius-\(7b/4+2\) cells can meet \([-B,B]\); the centers partition the entire actual search interval into covered gaps at the final radius. The exact replay capacity bound below proves \(b^2<300g\) for this width profile. It gives \(2\le b\le B\) and the required cutoff separation.

Through ordinal \(bu\) insert babies through \(bh(u)\), preferring babies at ties. Let \(h\) be the continuous piecewise linear function through \((0,0),(3/10,47/200),(1/2,23/50),(4/5,4/5),(1,4/5),(3,7/4)\). At \(U=3\) add two final baby indices and fix the radius thereafter. Here \(h(U)=7/4=1+U/4\). The largest staggered gap is at most \(2b+t_A+2\), including the transition to the regular tail; the final radius is at least half that gap. The unchanged exact sign-class comparison and integer verification apply to each candidate. There are four staggered giant streams and two regular tail streams.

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

Let \(K(u)\) contain the integers counted in the actual clipped coverage union of the selected half-open gaps and their reflections, with the possible duplicate zero removed. In each selected gap the two ordinary endpoint bands use a baby index within the attained radius and one of the attained giant centers. The midpoint part uses the explicit attained pairs above. Thus every member of \(K(u)\) guarantees a hit by this prefix. Extra comparisons are unnecessary for this bound.

Every positive-side member of \(K(u)\) lies between \(C_0=0\) and \(C_t\). For \(t>0\), \(C_t\le2bt+t\le ub^2+ub/2\le ub^2+(3/2)b\). Reflection gives the negative endpoints, and for \(t=0\) the set is empty. In particular \(|K(u)|\le2ub^2+8b+1\). Apply the local probability comparison only to these finitely many certified integers. The Gaussian sum over \(K(u)\) was bounded below by \(F(u)-J(u,h)-335/b\) in the gap and mesh estimates. Since the per-integer local error is at most \(1/(48540\widehat\sigma)\), with \(\widehat\sigma=b^2/A_*\), their total error is at most \(\Delta_{\rm loc}(u)=A_*(2u+8/b+1/b^2)/48540\). It follows that the probability of no hit is at most \(S(u,h(u))+\Delta_{\rm loc}(u)+335/b\).

The five baby slopes lie between zero and \(17/15\). The endpoint term in the derivative of \(J\) is bounded by \(2A_*(2/5)(1+U/4)\), while \(|F'|\le2A_*(2/5)\) and the integrand variation in \(J\) is bounded by \(1/4+17/15\) against mass at most one. Their sum is below five, including one-sided limits. The positive parts are Lipschitz, so these bounds also give a global Lipschitz bound across all knots. The slope of \(\Delta_{\rm loc}\) is below one. A noninitial candidate at time \(u\) has all prior insertions through \((u-2/b)_+\), apart from the zero-time initialization, so this changes survival by at most \(12/b\). Each full giant or baby mesh interval on any of the five segments contributes at most six times its width in \(u\) to the discrepancy between the sampled count and the density times the integral. This follows by fixing the interval's constant candidate density and using the Lipschitz bound six for \(S+\Delta_{\rm loc}\). The flat segment has zero baby density. There are at most twenty partial endpoints across the two meshes, contributing below twenty-one since \(S+\Delta_{\rm loc}<1+1/2500\). Summing the full interval widths for both meshes bounds the total mesh cost by \(12U+21=57\). The finite loss per candidate including lag is below \(350/b\); with at most \((19/4)b+4\) main candidates plus the two final babies the total allowance is below 1800.

### Reference endpoint integrals and the first-segment change

For the reference calculation use the four-segment path that omits \((3/10,47/200)\) and retains all other knots. Set \(A=A_*=25/16,\ z=Au,\ c=1-u/4-h(u)\). Write \(E(z)=e^{-z^2/2}\), \(P(z)=\int_0^z E(x)\,dx\), \(p_*=\varphi(0)\), \(G_0=zP+E\), and \(G_1=((z^2-1)P+zE)/2\). Differentiation gives \(G'_0=P,\ G'_1=zP\). On the four segments respectively, the intercept and slope of \(c=c_0+c_1u\) are
\[
 (1,-117/100),\quad(83/75,-83/60),\quad(1/5,-1/4),\quad(27/40,-29/40).
\]
Thus \(c\ge0\) on the first two, and \(c\le0\le c+u/2\) on the last two. On the first two the positive parts in \(J\) both contribute throughout. On the last two only \(c+\xi/2\) contributes over \(\xi\ge -2c\). Put \(l=-2Ac\) there, with \(0\le l\le z\). Integration of the Gaussian in \(J\), using \(E'=-zE\), gives
\[
 (S-1)/p_*=
 \begin{cases}
 (-2+2c)P(z)+(1-E(z))/(2A),&c\ge0,\\
 (-2+c)P(z)+(lP(l)+E(l)-E(z))/(2A),&c\le0.
 \end{cases}
\]
An antiderivative for the first line is \((-2+2c_0)G_0(z)/A+2c_1G_1(z)/A^2+u/(2A)-P(z)/(2A^2)\). For the second it is \((-2+c_0)G_0(z)/A+c_1G_1(z)/A^2-(G_1(l)+P(l))/(4A^2c_1)-P(z)/(2A^2)\) since \(l'=-2Ac_1>0\).

Let \(I_i\) be the endpoint difference on segment \(i=0,1,2,3\), with baby slope \(a_i\). The normal main count per \(b\) is \(U+h(U)+p_*\sum_i(1+a_i)I_i\). With the final radius fixed, the tail contributes at most \(b(\mathbb E(|Z|-AU)_++1/5356)/A+6\) for standard normal \(Z\): its nearest signed ordinal is at most \(|x|/b+3\), so use \((|x|/b-Ub)_++4\) and the uniform positive-part comparison including the rounding allowance. Using \(\sigma_F\le b^2/A\) only increases that positive part. Integration by parts makes the combined normal coefficient of \(b\) equal to \(7/4+p_*H\) where \(H=\sum_i(1+a_i)I_i+2G_0(AU)/A\).

For each nonnegative endpoint \(x\) use \(e^{-x^2/2}\) bounded below and above by the Taylor sums of degrees 49 and 50 in \(-x^2/2\), by the signed Taylor remainder. For \(P(x)\) multiply each series term by \(x/(2j+1)\) and sum with the same degrees, by integration. To make the directed evaluations explicit, at each rational \(x\) generate \(w_0=1,\ w_{j+1}=-x^2w_j/(2(j+1))\). The intervals for \(E(x)\) and \(P(x)\) use the sums through 49 and 50 of \(w_j\) and \(xw_j/(2j+1)\), respectively. In the displayed formulas for \(G_0,G_1\) and the antiderivatives multiply each interval by its exact rational coefficient, interchanging endpoints for negative coefficients, and add endpoints separately. Take the upper endpoint at the right knot minus the lower endpoint at the left knot. This yields the upper fractions \(A_i/B_i\) below. For the last row apply the same operations to \(2G_0(75/16)/A\). The target upper numerators \(v_i\) over \(10^8\) are \(-12873264,-37583383,-38543541,-488438830,751988570\), in the order of the rows. Each residual is \(v_i B_i-10^8 A_i\); all denominators and residuals are positive.

```
I_0: upper numerator -4282859901708439746390947692903894418552732157276621712869030594563796413217235144843348048122650636357656652346533649554806727182637452722223169864683731878574313991137496387507493119576585294241683789205235853275641179100236878752750581712250145426137
  denominator 33269416478794056688507689330409063229220229018134965209902780669539001858280033821832983247084105336622354867715794186535757792149822263563682241030793226441210629319680712439739057322899300272994286837024276236238149979122564790543129414389538538651648
  signed residual 8713377681256969518510050342912828693436749976509009149563307312103594053166949847564974145433617222720862869422540617219861955720289454685567339854467946488275359431805904335928842591594640853975785102929544046357184422969508649833623086096376831260928

I_1: upper numerator -33918653167519872377906066979959900458431858084928392904924638038770591710061016978166720911272759543866921919425274883871058853806201655316595141957173878038644830950836333055484858823000923023060031903448360870838642237350894327900754339006854319429
  denominator 90249068139089780513529973227021113360514944168117852674432456243324115283962765358704924172862698938320190070843625723024516580267530011837245662518427806101374319986113043727590758796927355341238842331337554894309217608296887995179930052054954803200
  signed residual 23487478745364673032225109593328535584598849644291694493253467753152775329601332541952618933774111111877214369730023560354575342632785776796198571009306795200680992101838694727174552283339128084529563859207516377932123513559125968841094128526544774400

I_2: upper numerator -496931245582238494844262044371344609948430158233343713709020941372876790044321947373847742925620824003328113556971310739105197031994428714687615186811100690306929016040258138520426479476397871518704435133098386846305011731064358213791977412370361167
  denominator 1289272401986996864478999617528873048007356345258826466777606517761773075485182362267213202469467127690288429583480367471778808289536143026246366607406111515733918856944472053251296554241819362017697747590536498490131680118526971359713286457927925760
  signed residual 872069554371508439039926023985176508228240637836774279438069550236772973464861589267438874916049943968220642607566946862960566671754770611247521706173430455050713420544197115906061498657347467653446343943079672665059106641170262936401146335124483840

I_3: upper numerator -1310489908974589398858379195998445686503774604573804108155279705327075369952579806263502716854488369851605753045951912625268818826765352335091762340980999717787803481046692275863812568636680745109826782617575011324857264733291010336676839413662638814647
  denominator 268301745796726263616997494600073090558227653372056171047603069915637111760322853401878897153904075295341571513837049891417401549595340835190985814764461503558150236449038003546282720345962098975760377717937711582565725638085199923734914632173697892352
  signed residual 93548545854480095224453550383632698570687739934756852758705547422466645688475023357905600515672033664015293802911339228151999982517268296187949669400796609649277750508699074088669151662918081008849935274219875044561762542602513008277462526150823171840

2G0(75/16)/A: upper numerator 272964882781862090769851510154657154176830985135948105292457116471023973571433454332565218831112586692709639974701885922128377527302437351042925612980668424739719859065084211403030100195764331872784187042182712029
  denominator 36299073377184197231445862980698221555333551810832752765577405830026570625121142177611426420803813914348694454044218178378211576869264349617773937010238993709793909688515658195342526259404983983553779898043596800
  signed residual 3047606025687782519805477811255354985654221732104386987328946549245508349652180686729219606726213226393453752513798490117119440116757308177532853764094931234867614088621396962420969769387091759406278952388576000
```
Thus the upper bound on \(H\) using these directed targets is \(-33569038759/30000000000\), below \(-11189/10000\). Use \(p_*>398941/10^6\) from \(\pi<314160/10^5\), using Machin’s formula with the degree-nine upper sum at \(1/5\) and the degree-three lower sum at \(1/239\). For the actual five-segment path, the normal coefficient and the local correction are bounded by applying the first-segment perturbation below to the reference calculation.

The first segment of the reference path is now split at \((3/10,47/200)\). Its old slope was \(a_0=23/25\); the two new slopes are \(a_1=47/60\) and \(a_2=9/8\). The first antiderivative applies on both new pieces since \(c\ge0\) at their endpoints. Let \(h_0(u)=(23/25)u\) and let \(h_1\) be the new piecewise affine radius on \([0,1/2]\). They agree at both ends and \(h_1\le h_0\), as follows by comparing at the new knot. Their total path increments are the same. The remaining reference pieces and the tail are identical.

On this interval put \(z=Au\) and write the first case of the formula for \((S-1)/p_*\) as \(f(u)-k(u)h(u)\), with
\[
 f=-uP(z)/2+(1-E(z))/(2A),\qquad k=2P(z).
\]
Here \(f'=-P(z)/2\) and \(k'=2AE(z)\). Integrate \((f-kh)(1+h')\) by parts. The terms with an \(h'\) factor give \([fh-kh^2/2]_0^{1/2}\) and the integral of \(-f'h+k'h^2/2\). The boundary values cancel when subtracting the two radii. Thus the change in the normalized integral \(H\) is exactly
\[
 \delta H=\int_0^{1/2}(h_1-h_0)\big(A E(z)(h_1+h_0)-3P(z)/2\big)\,du.
\]
Use \(E(z)\ge 1-z^2/2+z^4/8-z^6/48\) by the signed Taylor remainder. Integrating the even degree-four upper Taylor polynomial of \(E\) from zero to \(z\) gives \(P(z)\le z-z^3/6+z^5/40\). Since \(h_1-h_0\le0\) and \(h_1+h_0\ge0\), these replacements yield a polynomial upper bound on the integrand, even where the bracket changes sign.

For explicit integration, on a piece put \(h_1=c+au\). Define \(d=a-23/25\) and \(s=a+23/25\). The upper polynomial is
\[
 (c+du)\left[A(c+su)\left(1-\frac{A^2u^2}{2}
 +\frac{A^4u^4}{8}-\frac{A^6u^6}{48}\right)
 -\frac32\left(Au-\frac{A^3u^3}{6}+\frac{A^5u^5}{40}\right)\right].
\]
In order use \((c,a)=(0,47/60),(-41/400,9/8)\), and replace each monomial \(u^j\) by \((r^{j+1}-l^{j+1})/(j+1)\) for the integration interval \([l,r]\). The respective integrals are
\[
 -\frac{188620219756103}{769658139443200000},\qquad
 -\frac{411087440089943}{2597596220620800000}.
\]
Their sum is \(-335257818165373/831230790598656000<-403/10^6\), since \(10^6\cdot335257818165373-403\cdot831230790598656000=271809554114632000>0\). Thus the new \(H\) is bounded above by the exact reference upper minus \(403/10^6\).

The local correction increases by
\[
 A\big((a_1-a_0)(3/10)^2+(a_2-a_0)((1/2)^2-(3/10)^2)\big)=\frac{41}{1280}
\]
before division by the local-error denominator. The local terms from \(8/b+1/b^2\) retain the same bound because the total path increments are unchanged.

The resulting coefficient, including the positive-part tail error and \(b\le(5/4)\sqrt{\sigma_F}+1\), is at most
\[
 \frac54\left(\frac74+\frac{398941}{10^6}\left(-\frac{33569038759}{30000000000}-\frac{403}{10^6}\right)
  +\frac{421}{20\cdot48540}+\frac{41}{1280\cdot48540}+\frac1{10^8}+\frac{16}{25\cdot5356}\right)
 =\frac{42376481943167536524031}{25998024000000000000000}<\frac{8149943}{5000000}.
\]
The discrete allowance, fixed tail and ceiling allowance sum to less than 2000 candidates. The expected anchor count is at most \((8149943/5000000)\sqrt{\sigma_F}+2000\).

### The increments and rare paths

The two primary increments are each uniform on $G$ consecutive integers in $[-A,A]$, $A=G/2$, by independent tag draws and selection using both source tests and the seed, independently of the box. Let
\[
 U=13/15,\quad b=\lfloor\sqrt{A/U}\rfloor>2^{24},\quad
 T=\lceil Ub/2\rceil+4,\quad h_0=3U/4=13/20 .
\]
Then $Ub^2\le A<U(b+1)^2$ and $b^2\le A/U=(\kappa/(2U))g<32g$, since $\kappa=\frac{6499}{125}$ and $U=13/15$. Use babies $iP$ up to integer radius $b+\lceil T/2\rceil+3$. Giant centers are the two signs of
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


For the secondary mode use the ordinary shifted grid for all three logs, with anchor $r_s=61/50$ and $b=\lceil\sqrt{(61/50)\sigma_F}\rceil$, and two increment ratios one and widths $\lceil\sqrt{G/2}\rceil$. Across three traversals the count is below $48B$ and their probability is at most $9/q$; since $B<2^{169}$ and $q>2^{253}$ their expected contribution is less than one. Their widths satisfy $b^2<240g$ from $\sigma_F/g<193$ and $g\ge2^{64}$. The primary increment width satisfies $b^2\le G/(2U)<32g$. Thus the three primary candidate bounds, shift comparison when applicable and secondary contribution fit $C_A\sqrt{\sigma_F}+(12593/5000)\sqrt{G/2}+3100$. The existing allowance 4353 covers their finite parts.

**Proposition 5.7(d).** The independent adaptive traversal below gives $O(\sqrt{\|T\|_\infty}+1)$ pointwise work for the actual log record. Its expected cost is included along with the concurrent projected streams. This gives $O(\sqrt g N_o^{1/4})$ expected group work. Prepare widths, shifts and fixed strides from the known bases before entering [full-search]. In the evaluation-point mode the prescription in n1 has at most $16\sqrt{j+1}$ group operations and a worst-case cost below $16\sqrt q+600$ target operations including final normalization. Its pointwise guarantee is the same since $j=\|T\|_\infty$ in that mode.

### Six-product candidate streams

In multiplicative notation let a stream consist of $X_j=X_0Z^j$ for a fixed stride $Z\ne1$. Form $C(T)=\prod_{r=0}^{11}(T-Z^{p^r})$, with $p$ the BN254 base prime. Its coefficients are in $\mathbb F_p$. Inversion permutes the roots because $p^6\equiv-1\bmod q$, so $C$ is reciprocal with leading and constant coefficients one. Both $Z$ and $Z^{-1}$ satisfy $C$, so the traces $X_j+X_j^{-1}$ satisfy its recurrence. In the fixed native power basis below, project a trace with coordinates $t_i$ to $\sum_{i=0}^{11}t_i a^i$ for private uniform 192-bit $a$. The scalar recurrence is
\[
 s_{j+12}=-s_j-c_6s_{j+6}-\sum_{i=1}^5c_i(s_{j+i}+s_{j+12-i}).
\]
It uses exactly six products per step. Retain each stream's twelve terms while other streams advance. In additive notation the shifted grids use $P,-2bP,2bP$. The staggered primary anchor and increment centers have even-index part $4bk$ and odd-index part $2b+(4b+2)k$. They use one baby stride $P$ and four giant strides of coefficients $\pm4b,\pm(4b+2)$. Their initial targets are the common center-zero target and the two offsets for the first odd centers. The primary anchor additionally uses the two ordinary tail strides $\pm2bP$ with their own starts. All stride coefficients are nonzero modulo $q$ from the bounded widths and $P\ne0$.

Retain all indices in each scalar bucket. For each baby–giant projected match test both bounded answers $c\pm i$ by actual exponentiation. For the primary anchor compare all distinct-center giant pairs in the staggered prefix. For each primary increment compare all its distinct giant centers through the shared giant table. Test each proposed pair midpoint by actual exponentiation. Their centers have the same parity, are distinct and differ by less than $q$. Thus exact trace agreement of distinct giant entries means they are inverses. Equal traces are equivalent to equality up to inversion because each group element and its inverse are the roots of the quadratic with that trace and constant one. A false projected collision cannot change the returned answer. A valid log is unique in the bounded range. The traversal stops at its first verified match, whether it is a baby–giant or a distinct-center giant match. Interleave the adaptive traversal between individual comparison attempts.

The generic-group experiment uses the same schedule with exact inversion-class names and generic scalar-multiplication checks. The ciphertext retains its original 104-bit seed and 104-bit masked message, 13 bytes each, and its native target slot of 384 bytes. Independently of this ciphertext, at the start of decryption draw a uniform private 192-bit integer $a$ for the projection, by reading 192 independent bits. This does not change the transcript of the generic encryption and extraction games. It adds no ciphertext data or field multiplication and each proposed match is still verified exactly, so the returned integer and failure behavior are independent of this decoder randomness.

Fix the ciphertext coins, witness, shift draws and search draws and list the uninterrupted comparisons for each of at most sixteen traversal choices with branch tests removed. In the increment comparisons the verified anchor is the true log. The compared trace vectors are fixed under this conditioning. For unequal trace vectors their projected difference is a nonzero polynomial in $a$ of degree at most eleven, with at most eleven roots among the $2^{192}$ distinct field values. A schedule uses $b+1$ babies and at most $B/b+3$ giants from the spacing and width of the retained shifted grid. Thus $(b+1)(B/b+3)\le16B$, using $2\le b\le B$ and $B\ge4$. A primary increment has fewer than $2b$ baby candidates and fewer than $2b$ giant candidates, by the explicit terminal radius and ordinal limit. All its baby–giant and giant–giant pairs together number at most $8b^2<256g<B$. For the anchor capacity check, \(187^2-(N+\mathrm{primary})/48=2694759805157879/8000000000000>0\) at the guarded dimensions and widths, where \(\mathrm{primary}\) denotes the explicit primary variance coefficient in the spread. Thus \(\sigma_F/g<187\). Since \(b=\lceil\sqrt{(25/16)\sigma_F}\rceil\) and \(g\ge2^{85}\), the ceiling adds less than one to the bound on \(b^2/g\) beyond \((25/16)187\): its added terms are bounded by \(2\sqrt{300/2^{85}}+2^{-85}<1\). Hence \(b^2<300g\) throughout the guarded box-width range. The staggered anchor has at most $2b$ baby entries and $B/b+10$ giant entries, with $B/b^2>50$ by $b^2<300g$ and the definition of $B$. Thus its ordinary pairs are below $16B$. Its midpoint comparisons use only the staggered prefix of fewer than $3b+2$ ordinals, for at most $10b^2<B$ pairs. The secondary anchor uses only ordinary shifted-grid pairs, below $16B$. Thus all traversals have at most $20B$ comparisons. Count each pair only once. Early termination only discards comparisons and a false collision cannot affect the next primary candidate. The expected number of false comparisons is below $16\cdot20B\cdot11/2^{192}<1/4$ since $B=B_{\rm search}<2^{169}$ by I4. The bit draws give distinct elements because $2^{192}<p$. These bounds give the integer uniqueness range also used by exact verification.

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

Outside multiples, streams and accumulations, use one product for each of the three center, three shift, two in-line and one final subtractions, and each of eight odd-center and tail initializations, after inversion when needed. Each finalized sum may use one extra product when starting from the identity or applying its sign. Reserve up to fourteen finalized sums, covering the four base and four full ordinary sums or the fallback sums. This is $3+3+2+1+8+14<400$. Negate signed source inputs before Miller evaluation. The additional accumulator reserve is one product per included pairing, at most 4933. Shared final exponentiation is charged by the protected pairing tariff.

Use at most one map per pairing output, two per finalized sum for conversion around final exponentiation, and one each for the ciphertext target and the returned key. Charge one inverse map per signed multiple, seventeen more for the subtractions and new initializations, fourteen for opposite strides, three stored adaptive inverses, and one extra map as slack. Each adaptive stage reuses a stored inverse. Stream maps were charged above. Thus $4933+28+2+40+17+14+3+1=5038<5065$ in expectation. Remaining table and equality operations consume no field products. The scalar denominators use their separate ledger. The resulting reserve is
\[
 520000+300(40\cdot508+400+4933)+144\cdot5065=8945260.
\]

The primary total is bounded by $C_A\sqrt{\sigma_F}+(12593/5000)\sqrt{G/2}+3100$, including the boundary and secondary allowances. The implementation retains the larger additive allowance 4353 in I3. Adaptive termination can only decrease the counts.

The rare fallback contributes less than two expected scalar products beyond its two pairing tariffs: $300(36/q^2)(16\sqrt q+600)<1$, and a denominator inversion and field preparations costing at most $1000$ products contribute $1000(36/q^2)<1$. The 14-sum and one extra map allowances also cover its target conversions. The adaptive traversal consumes at most one ordinary field operation or table action before primary traversal and after each million primary scheduling units, counting a candidate or a projected pair check as one unit, including both baby–giant signs or the single distinct-center giant midpoint. Charge up to two full target products per such action, including initialization effects that are also covered by the fixed allowance. Relative to the schedule without those attempts, the extra number of adaptive actions is at most the number of additional comparison attempts. Its expectation is below four. At up to 600 base products per action, this contributes less than 10000 products. Initialization is already charged above and does not recur. The portion proportional to primary candidate work has relative charge at most $600/(6\cdot10^6)=1/10000$. Including the prior additive candidate allowance 4353, the total fixed charge is bounded by $1497000$ six-product units, as $6(1497000-(10001/10000)4353)>8955262$. No change to the protected six-product tariff is needed, since the changed primary progression explicitly uses exactly six products per update. Actual searches use integer index checks and exact exponentiation to verify any projected match.

## Amendment n

Use $n=kd_R+\mathrm{form\_pad}$. With $d_R=1$ the padding guard gives $k=n-1$ and $\mathrm{form\_pad}=1$. Place $v_0$ in slot zero and the matrix coefficients in slots $1$ through $n-1$ in row and coefficient order. Encryption and decryption use this order and the same Frobenius representatives of C6. The kernel is exactly $v_0=0$ and $A\hat v=0$. For any fixed witness variant, the uniform independent column zero makes the coefficient matrix slots uniform, with homogeneous slot one and all $n-1$ coefficient slots uniform. The costed coefficient instance and its Euclidean packing are preserved.

## Amendment msis_bound

Set $\mathrm{msis\_bound}=\mathrm{beta\_sis}=B_{\rm E}$. An infinity-short multiple of $v\ne0$ is an integer $x\equiv a v\bmod q$, $a\ne0$, with $0<\|x\|_\infty\le\beta$. For the amended Euclidean problem, a short multiple instead means such a congruence with $0<\|x\|_2\le B_{\rm E}$. Preserve the original infinity theorem as a separate assertion.

The infinity estimate from I6 at the charged cutoff concerns the equal-width reference box. The two named raw-heavy conclusions for the actual bounded mixed-width sampler and the statements for good marks are established below directly.

### Scalar directions with homogeneous coordinate zero

Set \(c_*=9617/500000\) and \(\gamma=7399/20000000\). Suppose a nonzero homogeneous-zero row annihilates every mask direction and has an atom above \(c_*/g\). The tag and low-order balance positions have width \(G=\kappa g\). Conditioning on all other draws would give atom at most \(1/G<c_*/g\) if any of their coefficients were nonzero, since \(\kappa=6499/125>1/c_*\). Thus these coefficients vanish. Actual formal rows satisfy mask orthogonality by C7.

### Primitive residue bounds

Deleting independent factors cannot decrease the maximum atom. Each two-coordinate rectangle of side lengths \(w_i,w_j\) for supported coordinates has a fiber with more than \(c_*w_iw_j/g\) points. All such widths lie between \(g\) and \(27g\). Differences of fiber points have zero two-by-two determinant modulo \(q\), since both lie in the kernel of the same nonzero field row. The magnitude is below \(2(27g)^2<q\) as \(g<2^{110}\) and \(q>2^{253}\). Thus all fiber points lie on an integer line. Its primitive step has two nonzero components, since both coefficients are nonzero and coordinate differences have magnitude below \(q\). It obeys the modular relation since its dividing gcd is invertible modulo \(q\). A component of magnitude at least \(52\) would span more than \(52(c_*w_iw_j/g-1)>w_i-1\) in the first coordinate, using \(c_*>1/52\) and \(w_i,w_j\ge g\ge2^{85}\). The same argument applies to the second coordinate. All pair ratios have numerator and denominator of magnitude at most \(51\).

Build the primitive representative of the row inductively, starting at one coordinate with entry one. If a new coefficient has ratio \(b/a\) to an earlier one, multiply old entries by \(a\), append \(b\) times that earlier entry, and divide the common gcd. Provisional magnitudes are at most \(2601<q\). The weighted sum has range below \(27g(N+A)2601<q\). For a pivot coefficient of magnitude \(m\), the nonpivot draws must hit a prescribed residue modulo \(m\). Independent uniform residues give a uniform weighted residue because the coefficient list is primitive. Consecutive draws of width at least \(g\) have variation distance at most \(m/g\) from uniform residues by counting multiplicities. Joint variation distance is at most \((N+A)m/g\) by coupling each coordinate. Multiplying the residue bound by the pivot hit probability at most \(1/g\) shows that a largest coefficient of magnitude \(m\ge52\) would give normalized atom at most \(1/52+(N+A)2601/2^{85}<c_*\), since \(N+A<500000\) and \(c_*\) has the stated rational value. This contradicts the premise on the prefix, proving the induction.

Put \(\psi=\frac{21663029}{1000000}\). On every final logarithmic output bit, a primitive coefficient of magnitude at least three gives normalized atom at most \((1/3+500000\cdot 51/2^{85})/\psi<c_*\) by the residue and pivot argument. On each final high count bit, relative width \(\kappa/2\) makes any magnitude at least two give normalized atom at most \((1/2+500000\cdot 51/2^{85})/(\kappa/2)<c_*\). The respective margins are \(\frac{73787005620143768690489389759823}{19181392887568711403251433472000000}\) and \(\frac{16679398417494030498289897}{61381319544339648487620608000000}\). Low count coefficients are already zero. The final count direction enforces
\[
 \sum_{\text{final inputs}}v_i+\sum_{\text{final logarithmic outputs}}v_i\equiv0\pmod{2^{7}} .
\]
In fact its signed equation holds over the integers, since the absolute weight sum with the capped coefficients is at most \(500000\cdot51+51(2^{12}-1)<q\). The variables \(v_i\) here are primitive row coefficients. Every singleton has a nonzero coefficient in an applicable defining direction, so cannot be an orthogonal row.

A row supported only on final outputs has, in each final log block, an integer relation over distinct powers of two with coefficients of magnitude at most two. There is no wrap since \(2(2^{243}-1)<q\). Any occupied log block needs a double because its highest power would exceed the sum of smaller distinct powers otherwise. If none is occupied, the high count bits alone are an impossible signed sum of distinct powers with unit magnitudes. If a single double is present, it begins the only occupied log block at its lowest occupied bit (by parity). It causes a carry \(s=\pm1\) to the next bit. Each following unit coefficient of sign \(s\) continues the carry; the first sign \(-s\) ends it, and no more units may occur because they then cannot sum to zero at distinct powers of two. The signed sum of the log coefficients becomes \(2s+js-s=(j+1)s\), where \(j\ge0\) is the number of continuing unit coefficients. The count congruence requires \(|j+1|\ge2^{7}\ge12\). These give at least twelve unit logarithmic factors.

For at least three doubles, retaining three centered uniforms of width \(2\psi\) gives central density \(3/(8\psi)\): the density of three unit widths at zero is \(((3/2)^2-3(1/2)^2)/2=3/4\) by the simplex formula. With exactly two doubles there is an even number of unit coefficients in the log blocks by the count congruence. There must be some units, as two doubled coefficients alone cannot cancel within their distinct binary positions or in separate blocks. Retain those two doubles and two units. The first two have summed density \((2\psi-|x|)/(4\psi^2)\) for \(|x|\le2\psi\). The two unit factors have summed support \([-\psi,\psi]\) and mean absolute value \(\psi/3\) by integrating their triangular density. The four-factor central density is therefore \(5/(12\psi)\). After the integer-jitter comparison below, both doubled cases have normalized atom at most \(5/(12\psi)+2^{-53}<c_*\), with exact margin \(\frac{13983394352554195049}{9146400874885898305536000000}\). The twelve-factor estimate below handles the lone double. This exhausts rows supported only on final outputs.

### Continuous comparison for the weighted box

Write $a_i=|x_i|$ on its support, $s$ for support size, and $w_i=k_i g$ with $k_i$ the appropriate width multiplier from Bsearch on exterior or any layer output. The maximum atom is preserved by reflecting negative coefficients. Let $D_a$ denote the central density of the sum of independent centered interval uniforms of widths $a_i k_i$. When at least two coordinates occur, the normalized integer atom is below $D_a+2^{-53}$.

To prove this, isolate a pivot of magnitude $M=\max_i a_i$, and write each other draw as $M Y_i+r_i$ with $0\le r_i<M$. The primitive residue argument above bounds the necessary residue probability by $1/M+sM/g$. Conditional on legal residues the independent $Y_i$ are uniform on consecutive intervals of lengths at least $\lfloor k_i g/M\rfloor\ge k_i w$, where $w=\lfloor g/M\rfloor-1$. Indeed $g/M\ge w+1$ and $k_i\ge1$, so flooring loses less than the spare $k_i$. The pivot hits with probability $1/(k_p g)$ when the other weighted quotient sum lies in an interval of $k_p g$ consecutive integers. Jitter every quotient independently by a uniform on $[0,1]$. The interval extends by at most $A_1=\sum_{i\ne p}a_i$, and extra length costs at most $A_1/w$ in probability, since one jittered summand already has density bounded by $1/w$. Convolution preserves even unimodality for centered interval densities: the derivative is proportional to the difference of the two endpoint values and is nonpositive to the right of zero. Thus the remaining interval of length $k_p g$ is bounded by its centered probability. Dividing that probability by $k_p g$ gives the central density after including a uniform of width $k_p g$. Decrease each ordered width to $a_i k_i w$, including the pivot since $g\ge Mw$. This increases the central density by the average-value property of the other even unimodal densities. The resulting central density is $D_a/w$ by scaling. The normalized atom is at most
\[
 \frac{g}{Mw}(1+sM^2/g)\bigl(D_a+A_1/(k_p g)\bigr)< D_a+2^{-53}.
\]
For the exact strict bound use $D_a\le1$, $g/(Mw)\le g/(g-2M)<1+2^{-78}$, $sM^2/g<2^{-54}$ and $A_1/(k_p g)<2^{-60}$ since $s\le N+A=490428$, $M\le51$ and $g\ge2^{85}$. The original sum has range below $q$, as already verified, so each modular atom has at most one integer representative to which this calculation applies.

A centered interval of any positive integer width $w$ has no larger probability in any centered subinterval than the sum of $w$ centered unit uniforms. The latter has the same support and an even unimodal density. Its average on any $[0,v]$ within half its support is at least the average over the full half, which is the constant density of the original interval. Convolution with the remaining even unimodal density preserves this comparison at zero: its superlevel sets are centered intervals, and integrate their probabilities to obtain the comparison of expectations.

### Carries at the first supported input level among the first three

Here the first level with a nonzero input coefficient is among the first three. The last level is treated separately below. Let \(H\) count its evaluations, \(u\) the input absolute-coefficient sum and \(t'\) the supported logarithmic output bits. High-order balance bits are excluded from \(t'\). Suppose \(u+4t'<2H+2\), so \(u\le2H+1\). The applicable balance direction has total integer magnitude below
\[
 500000\cdot 51+51\,(2^{20}-1)<2^{27}<q .
\]
It is therefore zero over the integers. All low balance coefficients vanish. If the direction uses no high bits, the input sum is exactly zero. Otherwise if \(\ell\) is the low width, each remaining balance term is divisible by \(2^\ell\), and \(2^\ell\ge2H+2>u\) by the choice of low width. Reducing the integer equation modulo \(2^\ell\) forces the input sum to be exactly zero. Each signed logarithm digit \(m_j\) obeys \(|m_j|\le(2H+1)\lfloor p/2\rfloor\) for the auxiliary prime \(p\). The tabulated radix check below gives \(|m_j|+52<R\). In a block of length \(t\) the input contribution is below \(R^t\) in magnitude; the bit contribution is at most \(51(2^w-1)\) for bit count \(w\). Their sum is below \(q\) by the displayed comparison, so modular zero is integer zero.

Group the bit positions into radix digits of \(\log_2R\) bits and let \(d_j\) be the signed contribution in each. Then \(|d_j|\le 51(R-1)\). Exact division gives integer carries \(c_{j+1}=(m_j-d_j+c_j)/R\), starting with \(c_0=0\), since higher bits vanish in every lower-prefix congruence. These bounds give \(|c_j|\le 52\) inductively. With no supported bit in digit \(j\), its numerator has magnitude below \(R\), so its outgoing carry is zero. If its incoming carry is also zero, \(m_j=0\). Each supported bit spoils at most its own evaluation and its successor; at least \(H-2t'\) exact evaluations remain.

Make two monic products of \(Z-i\) over the auxiliary field, one for each sign of input coefficient, with multiplicities given by their magnitudes. Their degrees agree at \(u/2\), and their disjoint nonempty root supports make them distinct. Exponentiating each surviving log equation gives a distinct root of their difference. Its degree is at most \(u/2-1\), thus \(u/2-1\ge H-2t'\), a contradiction. Therefore \(u+4t'\ge2H+2\). The logarithmic directions at this level have zero coefficients on balance outputs. As proved above, the balance congruence remains valid even when a high-order output coefficient is nonzero.

### Fourier bounds in the first three layers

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

### Final level with joint balance

For a row whose first occupied input class is the final layer, let \(a\) be that input width, \(H\) the final evaluation count, \(u\) the sum of absolute input coefficients, \(t'\) the number of supported final log outputs, and \(w\) the sum of their absolute coefficients. The high count bits do not contribute to \(t'\) or \(w\). Applying the centered interval splitting argument to a final log coefficient of magnitude two permits retaining two width-\(\psi\) factors for one width-\(2\psi\) factor. Thus \(w\ge12\) suffices, by retaining twelve such factors, discarding all others. Fourier inversion for twelve unit uniforms bounds their central integral by \(\sqrt{6/(12\pi)}+2/(11\pi^{12})\). The first term is below \(409/1000\) by \(\pi>3\) and \(6(409/1000)^2>1\). The tail is below \(1/1000\) by \(11\cdot3^{12}>2000\). Restore the common width \(\psi\). Then the density is below \((41/100)/\psi\), which is below \(c_*-2^{-53}\) because \(41/100<5/12\) and the preceding positive margin. This also covers the one-double terminal-only case.

If \(u\ge2H\), retain \(2H\) split input factors. Otherwise suppose \(u\le2H-1,w\le11\). The joint balance signed sum has magnitude at most \(2H+10\). When there are high count bits, the chosen low width satisfies \(2^\ell>2H+10\), so the congruence forces equality over the integers. When there are no high bits the exact balance equation forces that equality directly. Thus the two signed exterior-input multisets can have degree difference only \(|\sum_{\rm input}v_i|=|\sum_{\rm log\ outputs}v_i|\le w\). The log block equations are exact by the radix and modulus comparisons below, using \(u\le2H-1\); every supported output bit spoils at most its own evaluation and its successor by the same carries as in the earlier layers. The monic products differ because their root supports are disjoint and the input has nonzero support. Their difference has degree at most \((u+w)/2\), even if the degrees differ or one product is empty. At every unspoiled evaluation the vanishing centered log means the products agree. Thus \(H-2t'\le(u+w)/2\), giving \(u+4t'+w\ge2H\). In particular \(u+5w\ge2H\) since \(t'\le w\).

The final-layer bound after interval splitting has \(u\) factors of width \(a\) and \(w\) factors of width \(\psi\); for the large-\(u\) case take just \(2H\) input factors and zero output factors. Put \(\alpha=\psi/a\) and \(n=2H\). In the normalized Fourier integral the central radical is at most \(\sqrt{6/(\pi n\min(a^2,\psi^2/5))}\). The middle bound uses \(\beta^5>1/4\) to give \(2\beta^n/a\) by \(u+5w\ge n\). Beyond two use \(2^{u+w}\alpha^w\ge(2\alpha)^{n/5}\), since \(2\ge(2\alpha)^{1/5}\). Thus the high tail is at most \(2/[a(\lceil m/5\rceil-1)(2\alpha)^{\lfloor m/5\rfloor}]\) for \(5<m\le n\), with the middle denominator \(a\) retained. The following certificates use the factor four in the earlier layers and factor five here, with the appropriate root count in each. Jitter remains below \(2^{-53}\).

Level 0 uses widths \(a=1,b=2069/1000\), root target \(n=5164\), and ratio \(\alpha=2069/1000\). Its low-order balance bit count is 13. The quadratic width sum is at least \(n\min(a^2,b^2/4)=5164\). Its radix check is \((n-1)\lfloor p/2\rfloor+52=1017859687<1073741824\). The total dot product is bounded above in magnitude by \(5768755666501424836089466339925628954176734923298895898267044247220403568589<2^{253}\), using the largest block length and output width.
Here \(x_0=314159/206900\) and \(\beta=71/100\). The Taylor value is \(\frac{145141160596660043752961}{219898976869452000000000}<\beta\), and \(\beta^4=\frac{25411681}{100000000}>1/4\). The radical comparison is
\[
314159\cdot(n\min(a^2,b^2/4))\cdot19232^2=600046131372314624>6\cdot10^{17}.
\]
Use $m=160$ in the tail estimate. Since $(4/5)^{10}<1/8$, $2a^{-1}(4/5)^{160}\le 2/8^{16}$. The power term is at most $2/(39\cdot2^{40})$ because $a\ge1,\alpha\ge1$. With jitter their sum is below $1/10^6$.
The resulting atom is below \((19232+1)/10^6<c_*\).

Level 1 uses widths \(a=2069/1000,b=1123/250\), root target \(n=1208\), and ratio \(\alpha=4492/2069\). Its low-order balance bit count is 11. The quadratic width sum is at least \(n\min(a^2,b^2/4)=\frac{646394911}{125000}\). Its radix check is \((n-1)\lfloor p/2\rfloor+52=48266775<67108864\). The total dot product is bounded above in magnitude by \(90136807289084763063897911561337952409011483176545248410422566362818805709<2^{253}\), using the largest block length and output width.
Here \(x_0=649994971/449200000\) and \(\beta=71/100\). The Taylor value is \(\frac{3359331902688502469585412415238487281}{4885851201457152000000000000000000000}<\beta\), and \(\beta^4=\frac{25411681}{100000000}>1/4\). The radical comparison is
\[
314159\cdot(n\min(a^2,b^2/4))\cdot19218^2=\frac{18750110057658760179969}{31250}>6\cdot10^{17}.
\]
Use $m=160$ in the tail estimate. Since $(4/5)^{10}<1/8$, $2a^{-1}(4/5)^{160}\le 2/8^{16}$. The power term is at most $2/(39\cdot2^{40})$ because $a\ge1,\alpha\ge1$. With jitter their sum is below $1/10^6$.
The resulting atom is below \((19218+1)/10^6<c_*\).

Level 2 uses widths \(a=1123/250,b=2401/250\), root target \(n=256\), and ratio \(\alpha=2401/1123\). Its low-order balance bit count is 8. The quadratic width sum is at least \(n\min(a^2,b^2/4)=\frac{80712256}{15625}\). Its radix check is \((n-1)\lfloor p/2\rfloor+52=2067592<2097152\). The total dot product is bounded above in magnitude by \(11267100911135595382987238945167244051126435397068156051302820795352350669<2^{253}\), using the largest block length and output width.
Here \(x_0=352800557/240100000\) and \(\beta=71/100\). The Taylor value is \(\frac{270780589030389960848130883816042001}{398795166835212000000000000000000000}<\beta\), and \(\beta^4=\frac{25411681}{100000000}>1/4\). The radical comparison is
\[
314159\cdot(n\min(a^2,b^2/4))\cdot19229^2=\frac{9375671691827234838464}{15625}>6\cdot10^{17}.
\]
Use $m=160$ in the tail estimate. Since $(4/5)^{10}<1/8$, $2a^{-1}(4/5)^{160}\le 2/8^{16}$. The power term is at most $2/(39\cdot2^{40})$ because $a\ge1,\alpha\ge1$. With jitter their sum is below $1/10^6$.
The resulting atom is below \((19229+1)/10^6<c_*\).

Level 3 uses widths \(a=2401/250,b=21663029/1000000\), root target \(n=56\), and ratio \(\alpha=21663029/9604000\). Its low-order balance bit count is 7. The quadratic width sum is at least \(n\min(a^2,b^2/5)=\frac{80707214}{15625}\). Its radix check is \((n-1)\lfloor p/2\rfloor+52=76392<131072\). The total dot product is bounded above in magnitude by \(721315314195775402552381204678296484086570300899471439653145731677712023501<2^{253}\), using the largest block length and output width.
Here \(x_0=754295759/541575725\) and \(\beta=19/25\). The Taylor value is \(\frac{7309424775502596552436323823293901061}{10323287088069487628743609466296875000}<\beta\), and \(\beta^5=\frac{2476099}{9765625}>1/4\). The radical comparison is
\[
314159\cdot(n\min(a^2,b^2/5))\cdot19229^2=\frac{9375086004609296178466}{15625}>6\cdot10^{17}.
\]
For \(m=56\) the two terms are bounded by \(2\beta^m/a<44070/10^{12}\) and \(2/[a(\lceil m/5\rceil-1)(2\alpha)^{\lfloor m/5\rfloor}]<1203/10^{12}\), by exponentiation and cross-multiplication of the displayed rationals. Jitter is below \(1/10^{12}\). The sum is below \(1/10^6\) since \(44070+1203+1<1000000\).
The resulting atom is below \((19229+1)/10^6<c_*\).

Every possible earliest level contradicts the assumed atom. This proves the homogeneous-zero scalar bound on the mask-orthogonal domain. For the rank-two arguments the exact margins \(1/2-c_*,\ \gamma-c_*^2,\ \gamma-c_*/\kappa_\diamond\) are \(\frac{240383}{500000},\ \frac{811}{250000000000},\ \frac{1101}{129980000000}\), all positive.

### Usable good stacks and the raw-heavy statement

For a good candidate rank-two stack with a nonzero homogeneous column, its row space contains a nonzero scalar direction $v$ of homogeneous coordinate zero and another direction whose homogeneous coordinate is nonzero. The mask directions are annihilated by every constituent by C7, and therefore by both row directions. At any specified stack output, the first direction fixes its scalar value with probability at most $c_*/g$. Conditional on the nonhomogeneous box coordinates, the second equation fixes at most one diamond draw, which is independent of those coordinates, with chance at most $1/G_\diamond$. Thus the joint fiber is at most $c_*/(g G_\diamond)\le c_*^2/g^2<\gamma/g^2\le\mu_{\rm tr}<\theta_c$. Here $\kappa_\diamond=\kappa$ and $1/\kappa\le c_*$. 

For a passing homogeneous-zero rank-two stack, pick a basis $x,y$ with two pivot rows $(1,0)$ and $(0,1)$. Symmetry writes each nonzero cell as $[x\ y]M_c[x\ y]^\top$ with $M_c$ symmetric. The Booleanity test makes the diagonal at each coordinate zero in the homogeneous-zero sector. At the pivots it forces both diagonal entries of each $M_c$ to vanish. Some off-diagonal entry is nonzero as the stack is nonzero. Then $2(M_c)_{12}x_i y_i=0$ at every coordinate, and the two directions have disjoint nonempty supports. If this stack were good, it would annihilate every mask direction by C7, so its maximal joint fiber in the actual bounded law would be the product of the two scalar maxima by independence of the coordinate supports. Each scalar has guessing probability at most $1/g$ by the pivot bound, hence each would have mass greater than $\gamma/g$. Both have normalized mass at most $c_*$ by the scalar bound for rows annihilating the masks, so their product is at most $c_*^2<\gamma$. This rules out the homogeneous-zero rank-two sector as well.

For the named raw cutoff $\theta=1/(2g)$ arbitrary heavy stacks have rank at most one, because $g^{-2}<\theta$ by the full-domain pivot bound; this assertion requires neither orthogonality to the mask directions nor passing or ties. Take any nonzero kernel vector in the row space. Its homogeneous coordinate is zero, and its own mass is greater than $\theta$ by the linear-image inequality. A nonzero coefficient on a completion or tag coordinate would bound its mass by $1/(wg)$ for its width multiplier $w>2$, which is less than $\theta$. Thus it uses only exterior coordinates.

Consider any pair of its nonzero components. Their two-coordinate maximum atom exceeds $1/(2g)$ by conditioning on the other coordinates, so a fiber in the $g$-by-$g$ integer square has more than $g/2$ points. The determinant argument above applies since $2g^2<q$: they lie on one integer line with both step components nonzero and the primitive step gives the same modular relation. Since $g$ is even by the divisibility guard, this fiber has at least $g/2+1$ points. A step component of magnitude at least two would require length at least $g$ in a coordinate of span $g-1$. Thus both primitive step components have magnitude one. Fixing a nonzero component as a pivot, all nonzero component ratios to it are now $\pm1$. The singleton case needs no pair and gives the same conclusion. The line therefore has a primitive representative with entries in $\{0,\pm1\}$, and its integer range is below $Ng<q$ by $g<2^{110}$.

Let $F_8$ be the density at zero of a sum of eight independent uniforms on $[-1/2,1/2]$. The representative cannot have eight or more nonzero components. For any eight such components their signs are harmless by reflection and their normalized integer atom is at most $F_8+2^{-53}$ by the quotient-jitter comparison above, applied to these exterior coordinates with $M=1$ (their gcd is one and its proof did not use mask orthogonality). The inclusion-exclusion formula follows by differentiating the volume of the part of the unit cube whose coordinate sum is at most $y$: before the upper constraints the simplex has volume $y^8/8!$, and each violated constraint shifts the threshold down by one. At $y=4$ this gives
\[
 F_8=\frac{4^7-8\cdot3^7+28\cdot2^7-56}{7!}=\frac{151}{315},
 \qquad F_8+2^{-53}<\frac12 .
\]
Adding further independent draws cannot increase a maximum atom. Therefore the representative has at most seven nonzero components and norm at most $\sqrt7<3\le B_{\rm E}$. Its infinity norm is one. This proves the actual raw inverse assertion at $\theta$ for every nonzero homogeneous-zero row and the kernel part of B.8 for arbitrary raw-heavy stacks. It also proves the raw rank conclusion just stated. Its coefficient packing into the uniform SIS instance is verified for every eligible short multiple in msis_norm and Targets.

Actual good marks have rank at most two from $g^3\mu_{\rm tr}\ge10^{12}$. By the two rank-two cases above they have rank one, as the formal view excludes a zero stack for a good mark. In a nonzero rank-one usable stack write each symmetric cell as a scalar multiple of $v v^\top$ for a generator $v$. Diagonal Booleanity then gives $v_i^2=v_0 v_i$ at every nonhomogeneous coordinate. If $v_0=0$ all coordinates vanish, contradicting rank one. Normalization by $v_0$ yields a Boolean witness by the constraint evaluation, so the stack has no form kernel. Consequently the good-kernel event has probability zero. The extraction proof separately retains the no-kernel probe and detection obligations. The Euclidean lifting procedure below remains a valid implementation whenever a candidate kernel vector is presented, without changing the zero-probability argument on actual good marks.

### Exact polynomial-time lifting

Given a nonzero modular kernel vector $v$, choose any coordinate $j$ with $v_j\ne0$. For every coordinate $i\ne j$ form $a_i=v_i/v_j\bmod q$, using its least nonnegative integer representative. The integer pairs satisfying $u\equiv a_i d\bmod q$ form the rank-two lattice generated by $(q,0)$ and $(a_i,1)$, of determinant $q$. If a primitive short multiple $x$ of $v$ exists, then $x_j\ne0$ and the reduced rational $x_i/x_j=u_i/d_i$ has $d_i>0$ and $|u_i|,d_i\le B_{\rm E}$. This pair is in the stated lattice, is primitive as an integer pair, and has length at most $\sqrt2 B_{\rm E}$.

Find a shortest nonzero vector of each such lattice by two-dimensional reduction. Order a basis $u,v'$ so $\|u\|\le\|v'\|$. Subtract from $v'$ the nearest integer multiple of $u$ in its projection, obtaining $r$ with $|u^\top r|\le\|u\|^2/2$. If $\|r\|<\|u\|$, swap and repeat. Otherwise use the reduced basis $u,r$. For a lattice vector with second coefficient zero, the smallest nonzero length is $\|u\|$. With second coefficient $\pm1$, minimizing the first coefficient gives length at least $\|r\|\ge\|u\|$ since the projection coefficient is at most one half in magnitude. With second coefficient of magnitude at least two, the perpendicular length alone is at least $2\sqrt{\|r\|^2-\|u\|^2/4}\ge\sqrt3\,\|u\|$. Therefore the reported $u$ is shortest. If a swap has $\|r\|^2\ge\|u\|^2/2$, the next projection multiplier has magnitude at most one. When it is zero the next reduction stops. When it is $\pm1$, the squared next remainder is at least $\|u\|^2+\|r\|^2-2|u^\top r|\ge\|r\|^2$, so it also stops. Every swap except possibly the final swap thus reduces the squared shorter length by at least a factor of two. Starting from the displayed lattice basis with coordinates of magnitude at most $q$, the integer arithmetic uses polynomial bit time in $\log q$.

If the pair $(u_i,d_i)$ exists, the selected shortest pair has no greater length. If they were independent, the absolute determinant of their two columns would be a nonzero multiple of $q$ and also at most $2B_{\rm E}^2<q$, a contradiction. They are collinear, and the primitive integer pair must equal the shortest up to sign, since the shortest cannot be a proper nonzero multiple of an available shorter pair. Orient the returned pair with positive second coordinate and check its size and congruence. Return failure if no such pair is found in any coordinate.

Let $l$ be the least common multiple of the resulting positive denominators and set the coordinate $j$ of the candidate equal to $l$, with coordinate $i$ equal to $u_i l/d_i$. This is the primitive integer vector with the ratios computed, since any proper integer divisor would contradict minimality of $l$. If the short generator exists this candidate is that generator up to sign. In every case check the line membership with a nonzero modular scalar and the exact squared Euclidean bound before returning a vector. The least common multiple and coordinate arithmetic have bit length bounded by $O(N_\star\log q)$ and the independent two-dimensional computations are polynomial in $N_\star,\log q$. Denote this total bound by $T_{\rm LIFT}$. It gives the same costed packing and success implication in Targets.

## Amendment msis_norm

Set $\mathrm{msis\_norm}=2$ in the concatenated integer coefficient basis of C5. For any kernel vector $v$ and any Euclidean-short multiple $x\equiv a v\bmod q$, $a\ne0$, the bound $2B_{\rm E}<q$ forces $x_0=0$. Packing copies all other coordinates once, inserts zeros and commutes with reduction. Thus $A\hat x=aA\hat v=0\bmod q$ and $0<\|\hat x\|_2=\|x\|_2\le B_{\rm E}$, which proves the universal Euclidean packing clause. The original infinity clause remains true at its own norm and radius, as shown in msis_bound. There the universal raw-heavy inverse proves existence at the declared Euclidean radius for every kernel direction in that domain; the separate usable-mark lemma shows there is no good kernel mark above the charged cutoff for this sampler. The explicit reduction verifies any vector it lifts. Neither the public seed law, ring matrix, ciphertext nor decryption operation counts use the solution norm. Targets proves extraction and the reduction cost.

## Amendment msis_cols

Use $h_{\rm SIS}=\min(\ell,4000000)$. The full published coefficient row remains sampled at every position, including its independently uniform homogeneous column. The ordered active nonconstant positions are exactly $1$ through $N+98738$, all within $h_{\rm SIS}$ by ell. All remaining witness coefficients are zero, including every position beyond $h_{\rm SIS}$. Uniform input to the amended SIS instance programs the first $h_{\rm SIS}$ columns. Sampling the other coefficient positions independently from the same law yields exactly the full oracle and ciphertext distribution, including under repeated queries as in Targets. Assume a nonzero modular form-kernel vector has a nonzero Euclidean-short integer multiple with norm at most $B_{\rm E}$. Its homogeneous coordinate is zero over the integers because $2B_{\rm E}<q$. Pack the active coordinates in the initial challenge columns and zero every other coordinate. This gives a nonzero vector with unchanged norm and satisfies the SIS equation because the coefficient form's nonconstant part is exactly the challenge inner product on that packing. All unused columns enter only as extra independent oracle coins, so the reduction uses one SIS instance of precisely the rank, width, bound and norm scored by the unchanged M1 rule.

## Targets

Fix any admitted parameter set and external system, any admissible points and the stated group and oracle models. Use the degree-two field of C5, positions of n and ell, and the physically tied cell family with shared right factor in C7 and the QAP arrays in n1. The amended inverse theorem on the equal-width reference box is proved in I3, I4 and I6, and msis_bound proves the separate mixed-sampler statement for all raw stacks. Ncmp proves the charged-mark bound. The extractor projects a tagged completed witness to its external coordinates. Encryption, decryption and extraction use the same witness relation, random oracles, coins and budget.

### Correctness with error $2/q$

Fix any exterior witness and use the regular and auxiliary completion together with the eight Boolean tag variants. At any corner $x$, $y(x)$ is uniform, and conditional on the nonzero $\lambda_1$ and the seed, $\lambda_0+u_x\lambda_1$ is uniform because $\lambda_0$ is independent uniform. Hence a single base fails with probability at most $2/q$ and a first triple fails with probability at most $6/q$. For a corner $x$ of one trial and a distinct corner $z$ of the other, their Boolean vectors are linearly independent since they share homogeneous entry one and differ in their third tag. Thus $y(x),y(z)$ are independent uniform. Their seed values $u_x,u_z$ are also independent uniform by the same determinant argument and the independently uniform coefficients at all positions including zero. Conditional on $\lambda_0,\lambda_1$, the two right base factors vanish jointly with probability $1/q^2$ because $\lambda_1\ne0$. A left test at one corner and a right test at the other are independent by independence of the seed, $\lambda$ and $y$. The probability both entire trials fail is at most $9(4/q^2)=36/q^2$. Both failure events are independent of the actual search draw.

For a successful trial the three nonzero-base logarithms of n1 yield the fourth actual search value and its subtraction leaves $[\kappa]_T$ even when that target base is zero. When both trials fail the exact evaluation-point procedure gives the same key. The actual key weight is one, so failure exactly when it vanishes holds with both events empty. The original degree-two key coefficient $1+5u^2$ likewise has no zeros, since $q\equiv1\bmod4$ and 5 is nonsquare. This proves the full $2/q$ correctness statement on every admissible placement.

### Extraction and the reduction

For $Q<2^\lambda$, for each of three sketch indices $j$ draw independent uniform probes $b_{c,j}$ in the internal coordinate space for each cell $c$. Store a second-source record's $L$ coefficient vector. For a first-source record store the sum over the two source families of its $R_c$ coefficients dotted against the corresponding $b_{c,j}$ for each probe. At a pairing their products give the plain sketches $\sum_c W_c b_{c,j}$ for its two-cell family. GT addition and scaling operate coordinatewise. Initialize source coefficient records by coordinate index and materialize full vectors on first use. Initially received target records and pure guesses have zero sketches. Formally equal expressions have equal stacks by C7. For each considered trial compute the span of its three sketches, scan the at most four Boolean pivot assignments with homogeneous bit one, and reconstruct the full internal vector for each. Reject the candidate unless its homogeneous coordinate is one and every other internal coordinate is exactly zero or one. Verify each exterior constraint on the ordinary projection. Output only a checked projection, or return $\bot$. This full-coordinate check guarantees soundness on arbitrary transcripts, independently of good marks. An update costs $O(N_\star)$ and a fixed number of checks per update cost $O(N_\star+|S|)$. Initialization costs $O(N_\star+L_{\rm labels})$. The full tolerant extractor therefore takes $O((Q+1)(nN+|S|)+L_{\rm labels})$, reads only the answered generic transcript, and returns either an external witness or $\bot$.

The reduction receives a uniform scalar SIS matrix $A$ with $h_{\rm SIS}=\min(\ell,4000000)$ columns, as defined in msis_cols. At the selected seed program columns $1$ through $h_{\rm SIS}$ with its entries in the public degree-one evaluation basis. The coefficient array used by encryption has all $\ell$ columns. Sample each remaining column and the independent homogeneous column exactly as fresh uniform scalar oracle entries and cache them on repetition. The seed oracle at all other inputs remains lazy independent uniform. This gives exactly the uniform full ciphertext coefficient law since the programmed slice was itself jointly independent uniform and the additional columns are independent. Every active position belongs to that slice. The $O(\ell+1)$ operations for seed initialization are within the fixed reduction setup cost because $\ell+1\le N+98739+6500000<2D$. Run the adversary once and simulate all labels, names and random oracles by the stated lazy tables. Both output procedures use the answered generic-group transcript, independent private sampling, and their programmed uniform seed rows.

The reduction keeps records evaluated at its private test point, using the protected rules for guessed operands and for existing records. It tries the first GT result whose label has an existing record of different private value, using the difference expression, and also the target label's record if present. For each tried expression it computes three independent gradient vectors in the plain sector at private recovery points, tests their span for a kernel vector, and applies Euclidean LIFT with radius $B_{\rm E}$ if there is such a vector, selecting any nonzero vector in the computed kernel intersection. An output from LIFT is a short multiple of that kernel vector. The coefficient of $T^0$ in $z(v)$ is $v_0$. All $kd_R$ remaining row coefficients give the equations of $A$ on the packed input once $v_0=0$. Its inactive positions are zero as in ell. Thus a nonzero kernel vector has $v_0=0$ and satisfies $A\hat v=0$. Its short multiple has $x_0=0$ and $\|x\|_2\le B_{\rm E}$ by that lifting algorithm. Reduction and packing commute, and packing preserves all ordinary and tag coordinates by Amendment ell and adds only zeros. This packs the output into a nonzero Euclidean-norm-at-most-$B_{\rm E}$ solution to $A\hat x=0$, exactly for the challenge whose rank, columns, bound, and norm are costed by M1. If no such output is found the reduction returns $\bot$. Denote its success probability by $s_b$. The cost is $t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT}$ with $Q_H$ the maximum per-oracle query count, $C_R=O((N_\star+n)D+\mu)$ for the fixed simulation setup and postprocessing, and $T_{\rm LIFT}$ the time of the lifting step. The reduction-time argument in C7 proves this reduction-time bound on the revised lists, including the original private record and gradient loop costs and the new fixed setup. The inverse conditions and comparison count do not enter those time calculations. The Euclidean lifting-time proof in Amendment msis_bound applies since $2B_{\rm E}<q$ and $2B_{\rm E}^2<q$ by (I6). In particular the cost is $t+O(Q+d_R Q_H+\mu)+\operatorname{poly}(D,\log q)$ using $n,N_\star\le D$.

Here is how the first-mark bounds apply to these algorithms. The degree and view for the field encoding and the relevant gradient formula are derived in C7. The record invariant uses no inverse premise: setting guesses to zero commutes with additions and pairings, and pre-mark label reuse comes from formally equal expressions. Formally equal target expressions have identical stacks, because their fiber equations hold for every formal field search vector. Thus their records also have equal sketches. A good mark is defined at the lower cutoff $\theta_c$, and passes the cell tests and satisfies the actual tie in its two-cell family by C7. Its stack is nonzero by the view, and has rank at most two by Bsearch and $g^{-3}<\mu_{\rm tr}<\theta_c$. The two rank-two alternatives are excluded for the mixed widths by msis_bound. Rank-one usable stacks have a homogeneous Boolean witness and no kernel. This nonzero pair is the entire stack by C7.

For the detection statement of Lemma B.14(c), take any first mark carrying an expression. This includes charged guess-free target comparisons and recorded-key hits. At a difference mark the guess-free difference is formally nonzero, and setting all guess variables to zero therefore preserves it. The earlier operand records supply that difference, including the zero record assigned to an old pure guess if it is used as an operand. Clearing denominators gives a polynomial nonzero at some formal search vector and valid coin tuple, hence a nonzero polynomial jointly in the coordinates and coins. The test samples the formal search coordinates uniformly and independently of the valid private coins. The actual law of the emitted vector is used for first-mark probabilities but is unnecessary for this private identity test. Earlier formal equalities still hold at every private point, so a nonzero private evaluation identifies exactly the marked difference. The product-set root bound gives failure probability at most $d_f/(q-D)\le\varepsilon_f$. A recorded-key mark carrying an expression already has its guess-free expression in the table, by the record invariant; that record persists. A collision whose difference contains a guess does not carry an expression. Name negatives are target results and obey the same invariant.

For recovery conditional on recognition of a good first mark, C7 gives the gradient $s\sum_c\lambda_c W_c y$. The rank-one result makes its row-space span failure at the three independent recovery points less than $1/q\le\varepsilon_f$, by the independent scalar-polynomial and $y$ bounds proved there. The transmitted target has zero stack and derivative. A good stack with nonzero form kernel cannot occur, but the Euclidean reduction and lifting are defined for all programmed inputs.

For a good first mark with no kernel the C7 classification of the physically tied rank-one pair gives an extended witness in its row space. Its ordinary projection satisfies the external system. In that sector the linear map from independent cell probes to $\sum_cW_c b_c$ has image the joint row space by symmetry. Uniform independent tuples give three independent uniform vectors in this space, even conditional on the run. In dimension $a\le3$, the chance of failing to span is bounded by $\sum_{j=0}^{a-1}q^{j-3}<2/q$: equivalently the $a$ rows of the random $a$-by-3 coordinate matrix are independent uniform three-dimensional vectors and the next row falls in the span of $j$ independent previous rows with probability $q^{j-3}$. At a difference mark the extractor tests the record difference. If the old entry is a pure guess, a guess-free difference requires the result to contain that same guessed variable with coefficient one. The label has therefore been used in an answered call, possibly the current call, and has a zero record by the test. At a key mark it tests the record of the result that obtained the target label. An initially received record has zero stack and thus is no good mark. These facts from the record invariant show that if the sampled vectors span, the witness is among the assignments tested. So the probability of a good first mark with no kernel vector and with extractor failure is at most $2/q$.

Let $u=2Q+2$. Every target query run has a first mark. The initial and guessed-mark estimates in Amendment E and the charged-mark estimate of Amendment Ncmp bound their three probabilities by
\[
\left(\binom{L_1}{2}+\binom{L_2}{2}+\binom{L_T}{2}\right)\varepsilon_f,\quad
N_{\rm cmp}(u)(\theta_c+\varepsilon_f)
+\left(\binom{L+3u/2}{2}+L+3u/2\right)\varepsilon_f,\quad
2^\lambda/N_{\rm free},
\]
respectively. These estimates concern the same sampler, oracle and record laws and use only the already checked view and degree properties, budget, and label counts. Together with the two good-mark cases they cover the event of a target key query and no witness. Their sum is at most $s_b+E(u)$: the good-mark excess is $2/q\le (8u+8)\varepsilon_f$, using $\varepsilon_f\ge1/q$; the exact guess term is $2^\lambda/N_{\rm free}$ by Amendment E. By (P5) and the generic-ledger implication of Amendment Ncmp $E(2Q+2)\le(Q+1)/2^\lambda$. Hence for each $b$ the target-query and no-witness probability is at most $(Q+1)/2^\lambda+s_b$, with exactly the stated oracle budgets and one MSIS instance. This proves Theorem 5.9 with its extraction time and soundness as above.
