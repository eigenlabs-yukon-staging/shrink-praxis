# Single-cell Praxis with the native infinity-norm reduction

Throughout the proof $N=N_o$ is the protected external variable count and $N_\star=N_*=N+3$ is the number of internally sampled box coordinates. The three internal Boolean coordinates do not change which external witness relation is encrypted. The construction, coefficient placement and probabilities for the amended model follow.

## Amendment C5

Use the prescribed ring $R=\mathbb Z[Y]/(Y^{32}+1)$ in its ordinary coefficient basis. Substituting $Y=X+1$ gives a monic polynomial with all nonleading coefficients divisible by two and constant term two, hence irreducible by Eisenstein. Indeed the middle binomial coefficients vanish modulo two by repeated squaring. With $64\mid q-1$, simultaneous evaluation at the odd powers of a primitive 64th root also gives the usual scalar splitting by interpolation, although the one-cell protocol can retain the coefficient representation throughout. The seed oracle samples one independent uniform coefficient tuple for each entry and caches it. The reduction programs the genuine uniform matrix from its Module-SIS instance.

Require $\mathrm{ring\_mode}=d_R=32$, $\mathrm{ring\_log}=5$, $64\mid q-1$, $\lambda=100$, $N=391693$, $\nu=2048$, $n_{\mathsf c}=1692$, $\mathrm{pack\_digits}=17$, $n=2432$, $\mathrm{seed\_degree}=76$, $K_1=K_2=1$, $20\le J\le1788$, and $\Delta\ge4096$. Put $m=k(\ell+1)d_R$ and $S_0=\lceil(D-1)/\nu\rceil$. Require $36000000\le m\le60000000$ and
\[
 2D+N+n_{\mathsf c}+32+7(N+4)+\Delta-\Delta/\nu+S_0+16
 +70(n+J+1)+10000+189336+100\le3m.
\]
The C7 ledger proves this upper bound on field work beyond the protected system coefficient and source-group multiplications. Neither the norm nor the hardness instance is amended. The form count $n=(k+1)d_R$ fixes $k=75$. In the first block of 32 form slots place $v_0$ and 31 zeros; place the ordinary coefficient vectors of the 75 matrix outputs in the remaining 2400 slots. These are the protected forms of the matrix on the packed input of ell. The form kernel is exactly $v_0=0$ and the nonconstant columns' matrix product equal to zero.

## Amendment I3

The amended (I3) is
\[
\Lambda_1\ge 2\sqrt3 R_{\rm tr}\sqrt N_\star,\qquad
\Lambda_2\ge \sqrt2\,\pi R_{\rm tr}^2 N_\star,\qquad
\Lambda_3\ge \frac{20\,\pi R_{\rm tr}^3 N_\star\sqrt N_\star}{9\sqrt2} .
\]
The rank-two and rank-three geometric lower bounds change. All three inequalities here are checked by the parameter model.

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
The density lower bound $m(\Theta)\ge\mu_{\rm tr}$ gives $h\le\xi_{\rm tr}/(g^3\mu_{\rm tr}-\xi_{\rm tr}/g)=H_3$ with the protected definition.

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

## Amendment I4

Require $g^2\le2^{100}\cdot2^\lambda$ and the conjunction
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
The displayed conditions keep the rank-one, rank-two and rank-three growth bounds. The additional upper range constraint gives $\sqrt g\le 2^{25}2^{\lambda/4}$, so the expected $O(\sqrt g\,N_\star^{1/4})$ group work is $O(2^{\lambda/4}N_\star^{1/4})$ for the common efficiency derivation.

The admissibility condition (P3) uses these inequalities together. The prefix and trimming proofs in I3 continue to apply: the upper range condition removes parameter choices and is not used in their estimates. The sparse projection count depends on the basis, covariance and fiber density. The regularization proof in I3 uses the displayed lower bounds on $\Gamma_1,\Gamma_2,\Gamma_3,A_{\rm inv},P_1,P_2$, with the rank-three height bound proved in I3 for the protected H3. The inverse theorem in I6 applies these facts to the modular fibers and gives the stated short-multiple conclusion. For the rank-two height it uses the unchanged definition $H_2=\Gamma_2/(g^2\mu_{\rm tr})$: regularity gives $m(\Theta)h(\Theta)\le\Gamma_2/g^2$, and $m(\Theta)\ge\mu_{\rm tr}$ gives the claimed height upper bound. The inverse theorem at the original infinity radius uses these heights. C7 proves witness extraction for passing rank-one stacks and infinity-short packing for every heavy kernel direction.

## Amendment I6

Replace (I6) by the conjunction
\[
 2\beta<q,\quad H_1\le\beta,\quad
 4H_2q\le3\beta^2,\quad 2509\lfloor H_3\rfloor q^2\le1000\beta^3.
\]
The inverse proof uses amended (I3) and (I4) with the protected H3. The height definitions H1 and H2 and conditions (I1), (I2) and (I5) retain their meanings.

### Dependence on the inverse conditions

In `blob:admissibility`, (P3) now requires the inverse-theorem conditions with the displayed (I6). The other admissibility conditions are identical, including (P4). The boxes, fibers, densities, saturation, height, and regularity in `blob:lattices` depend on the box, the basis, the field and the $\Gamma_d$, with no dependence on $\beta$. The ellipsoid of `blob:trimming` uses only $g,R_{\mathrm{tr}}$ and the basis. The following lemmas retain their contracts and arguments.

- In `lem:prefix`, the prefix saturation, indices, and fiber count use the integral basis and $g$. The estimate for a step of index below $g$ uses (I1), and the rank-three height and regularity use (I2) and (I4). They involve no short-vector bound.
- In `lem:trim`, the moment-generating-function bound for the independent uniform entries is applied to a linear image of the box and then Markov's inequality is applied with the threshold $R_{\mathrm{tr}}^2$. The loss condition used is precisely the exponential inequality in (I2).
- In `lem:sparse`, a trimming ellipsoid is projected along the normal constraints and lattice points in the projection are bounded by its volume and the lattice index. The conversion of the volume estimate to the constants uses (I3). The new (I6) is absent from both estimates and their proofs. The sharper geometric constant from the separate (I3) amendment is proved in that section.
- In `lem:regularize`, the downward induction uses the trimming loss, the prefix lattice inequalities, and the projected density–height bound. Promotion can only reach rank three by the inequality $g^{-4}<\mu_{\mathrm{tr}}$ from (I5). The growth bounds in (I4) suffice for the final prefix. Neither a bound on a short multiple nor (I6) enters the induction.

The prefix estimates, trimming, sparse projection, and regularization used below are proved in I3, and the rank-three height bound for protected H3 is proved in I3. A saturated lattice of rank one or two with density at least the threshold has the respective unchanged height bound from regularity, as explained in I4.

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

For prime $q$, with the remaining hypotheses in `lem:inverse` and the (I6) above, every nonzero $v\in\mathbb{F}_q^{N_\star+1}$ with $v_0=0$ and $\operatorname{gp}(v^\top)>\theta$ has an integer short multiple $x$ with $x_0=0$, $0<\|x\|_\infty\le\beta$, and $x\bmod q=a v$ for some $a\in\mathbb{F}_q^*$.

Remove zero coordinates and order the nonzero coordinates as $v_1,\dots,v_{N_0}$. For a prefix of length $i$, let $p_i$ be its maximum modular fiber density for independent box coordinates uniform on $[2,g+1]\cap\mathbb{Z}$. Each fiber of the longer prefix, conditional on the last coordinate, is a fiber of the shorter prefix. Hence $p_i\ge p_{i+1}$. The single-coordinate map is injective on the box since $v_1\neq0$ and $g+1<q$, so
\[
\theta<p_{N_0}\le p_i\le p_1=1/g.
\]
Inductively we construct a saturated regular lattice $\Theta$ on the first $i$ coordinates with rank $d\in\{1,2,3\}$, $v_{[i]}\in\bar\Theta$, and $m(\Theta)\ge p_i-3\varepsilon_{\mathrm{tr}}$. This gives $m(\Theta)>\mu_{\mathrm{tr}}$ and $h(\Theta)\le H_d$, using regularity when $d\le2$ and `lem:prefix` (c) when $d=3$. For $i=1$ use $\mathbb{Z}$. Its height is 1, density is $1/g$ and $\Gamma_1\ge1$ follows from (I4) and $\mu_{\mathrm{tr}}<1/g$.

For the extension step choose any integral basis $B$ of $\Theta$, with a largest minor on row set $J$. Its determinant in those coordinates has absolute value $h=h(\Theta)$. The proof uses normalized features to bound the modular rank of the difference matrix.

Let $v_{[i]}=Bc'\bmod q$, and $c=(c',v_{i+1})$ over $\mathbb{F}_q$. Take a densest modular fiber of $v_{[i+1]}$ and trim it by $\Theta$, obtaining $F$ of density at least $p_{i+1}-\varepsilon_{\mathrm{tr}}$, by `lem:trim`. Write $\Phi(r)=(B^\top r_{[i]},r_{i+1})$. The points $\Phi(F)$ lie in one coset of the subgroup $c^\top y=0\bmod q$ of index $q$ in $\mathbb{Z}^{d+1}$, since the last entry of $c$ is nonzero. If their affine dimension were $d+1$, `lem:sparse` (a) and regularity would give
\[
\Pr[F]\le \Lambda_d\, g^d h(\Theta)m(\Theta)/q \le \Lambda_d\Gamma_d/q<\mu_{\mathrm{tr}},
\]
using (I5). This contradicts $\Pr[F]>\theta-\varepsilon_{\mathrm{tr}}$. Let $k'\le d$ be the actual dimension and $\Delta_*$ the integer matrix whose columns are differences of points of $\Phi(F)$ from any fixed point. Its rank is $k'$.

Put $P=BB_J^{-1}$, with entries bounded by one by the largest-minor argument. The normalized features are $(P^\top r_{[i]},r_{i+1})$. They are obtained from $\Phi$ by $A^{-1}$ where $A=\operatorname{diag}(B_J^\top,1)$ is integral and $|\det A|=h$. The ellipsoid condition is unchanged after the corresponding covariance change. Each normalized feature's deviation from its center is at most $R_{\rm tr}(g/\sqrt{12})\sqrt{N_\star}$, since its row of coefficients has Euclidean norm at most $\sqrt{N_\star}$. Thus every entry of the normalized differences $A^{-1}\Delta_*$ has magnitude at most $T_{\rm tr}$, also for the last row since $g-1<T_{\rm tr}$.

For any square minor $M'$ of $A^{-1}$, $h\det M'$ is an integer: take the chosen columns of $A^{-1}$ and append the standard basis columns indexed by the complementary chosen-row set. Expansion in the standard columns gives $\pm\det M'$. Multiplication by $A$ makes the full square matrix integral, proving the divisibility assertion. Cauchy--Binet then shows that $h$ times each $k'$-minor of $A^{-1}\Delta_*$ is integral. A nonzero such minor exists if $k'>0$, and its multiple by $h$ has magnitude at most $h k'!T_{\rm tr}^{k'}\le h d!T_{\rm tr}^d<q$ by (I5), since $h\le H_d$ and $T_{\rm tr}\ge1$. In particular $q\nmid h$. Reducing that minor modulo $q$ through the invertible denominator $h$ shows the normalized difference matrix has rank at least $k'$ over $\mathbb F_q$. As $A$ is invertible there, the integral $\Delta_*$ also has rank $k'$ (larger integer minors vanish). Its nonzero modular maximal minor is enough for the lifting fact of I3, which gives an integral $u\equiv c\bmod q$ with $u^\top\Delta_*=0$. If $k'=0$, take any integral representative of $c$. Consequently $u^\top\Phi(r)$ is constant on $F$, and $(Bu_{[d]},u_{d+1})$ lies in the saturated normal lattice $F^\perp$, reducing to $v_{[i+1]}$. In particular $F^\perp$ has positive rank. A rank-$s$ lattice fiber has density at most $g^{-s}$, since fixing the coordinates outside an invertible row minor leaves at most one assignment to the remaining $s$ coordinates. Since $\Pr[F]>\theta-\varepsilon_{\mathrm{tr}}>\mu_{\mathrm{tr}}$ and $g^{-4}<\mu_{\mathrm{tr}}$, its normal lattice has rank at most three. Its maximum fiber density is at least $\Pr[F]>\mu_{\mathrm{tr}}+2\varepsilon_{\mathrm{tr}}$. Apply `lem:regularize` to $F^\perp$ to get a regular saturated containing lattice with density at least $m(F^\perp)-2\varepsilon_{\mathrm{tr}}\ge p_{i+1}-3\varepsilon_{\mathrm{tr}}$. It contains the lift of $v_{[i+1]}$. This proves the induction.

For the terminal lattice choose $J$ as above. Let $z_0\in\mathbb{Z}^d$ with $Bz_0\equiv v_{[N_0]}\bmod q$. It is nonzero mod $q$ because $v_{[N_0]}\ne0$. The preimage $Z\subseteq\mathbb{Z}^d$ of the line $\mathbb{F}_q z_0$ has index $q^{d-1}$, since reduction of $\mathbb{Z}^d$ is onto and the line has $q$ elements out of $q^d$. Hence $L=B_J Z$ has determinant $h(\Theta)q^{d-1}$. Consider the body of feasible first coordinates
\[
K_B=\{u\in\mathbb{R}^d:\|B B_J^{-1}u\|_\infty\le1\}.
\]
The rows indexed by $J$ are the unit rows. Each $d$-row determinant has absolute value at most 1 because it is a minor of $B$ divided by its largest minor, up to sign. The body is symmetric, closed, convex and bounded. In rank one the unit interval lies in it by the largest-minor bound and has length 2. Since $h(\Theta)\le H_1\le\beta$, $\operatorname{vol}(\beta K_B)\ge2\det L$. In rank two the planar bound gives
\[
 \operatorname{vol}_2(\beta K_B)\ge3\beta^2\ge4H_2q\ge4h(\Theta)q=4\det L.
\]
In rank three, $h(\Theta)\le\lfloor H_3\rfloor$ by I3 and integrality. Hence
\[
 \operatorname{vol}_3(\beta K_B)\ge (8/(2509/1000))\,\beta^3
 \ge (8/(2509/1000))\,(2509/1000)\lfloor H_3\rfloor q^2
 \ge 8\det L .
\]
The volume implication gives a nonzero $u=B_J z$ in $L\cap\beta K_B$ in each rank. Put $x'=Bz$. It is nonzero because its coordinates in $J$ are $u$, and its norm is at most $\beta$ by the definition of $K_B$. Modulo $q$, $x'$ is a multiple of $v_{[N_0]}$ since $z\in Z$. If that multiple were zero, each integer entry of $x'$ would be divisible by $q$. As $\|x'\|_\infty\le\beta<q/2$ this would force $x'=0$. Extend $x'$ by zeros in the deleted positions, including coordinate 0, to obtain the required short multiple.

### Rank-one admissibility

The four inequalities retain the stated infinity-radius conclusion at the original $\beta$. The added conjunct in (I6) is $g^2\mu_{\rm tr}>1$. In the box used by the inverse theory and in the full search distribution used by the generic game, every rank-$d$ fiber has mass at most $g^{-d}$ by the respective cases of Bsearch. Thus a heavy stack has rank at most one. The fixed $g$ is also in the large-width domain of the search estimate. Indeed, $N_{\rm cmp}(2^{101})-N_{\rm cmp}(2)>2^{199}$, and the other nonconstant terms of $E$ are nondecreasing. By P5, $\theta<2^{-199}$. Since $\mu_{\rm tr}<\theta$ and $g^2\mu_{\rm tr}>1$, it follows that $g>2^{199/2}$. The original infinity-shortness conclusion remains at $\beta$. The rank bound applies to every heavy stack, with no passing hypothesis. The corresponding packing proof in ell and C7 maps every original infinity-short multiple into the actual costed uniform native-ring instance at exactly the same infinity radius.

## Amendment Ncmp

For the variable $u$ used by the bound $E$, set
\[
N_{\mathrm{cmp}}(u)=\frac{u(u+10)}8 .
\]
The remaining formula for $E$, the values of $u=2Q+2$ used by the proof, and the two tests in (P5) are as specified in the protected model. The new count applies to the bad events that can pay a $\theta$ charge. The other pair and entry terms continue to pay for the full collection of possible coincidences.

### Coupling and bad events

Fix the uniform matrix realization $M$ for the expressions, and fix the adversary's call budget $Q$. The run up to the first query at the target label has the same law as the run with a uniform string in place of the masked message up to that query without its answer, by the coupling of the protected symbolic-game block. In the latter run the oracle answers and the uniform string can be chosen independently of the valid encryption coins and the search vector. The symbolic simulation with formal equality, including its label images, can therefore be sampled before evaluating the expressions at those coins. An entry introduced on a guessed operand is a new formal variable of its group. The simulation uses at most three new entries per call, for two operands and one result. Received entries are present at initialization. If a result is already formally equal to an entry, the simulation returns that label rather than inserting a new entry.

Evaluate the symbolic simulation at the independent coins and uniformly independent guess-variable values. Within a group a collision means equality of evaluated values for two formally distinct entries. One can couple the evaluated symbolic and random-mask runs until the first such collision. In the real run conditional on the label images, each unused label in any of the three groups, when guessed, has a uniform exponent among the field values not already assigned in its group, and each evaluated result with a new value receives a uniform unused label. Use the same fresh labels in the symbolic and real simulations for new values. Use the uniform guess-variable value for the real guess if it is new in that group, and redraw from the unused field values if it is already assigned. This has the required uniform unused law and disagrees only at a collision. Inductively, before a collision all assigned labels and their expressions agree between the two simulations, and calls and oracle queries agree because the adversary sees the same transcript. The first call on which a collision occurs is common to both runs, even when the answers at that call differ.

The initial collisions are an $\mathsf{init}$ mark. Suppose a non-initial collision occurs first, before a target-label query has set a mark. If the collision is good in the protected symbolic-game sense, its two entries lie in the target group and their difference has no guess variable. Its later entry cannot be a guessed operand, because that would introduce a new formal variable absent from the earlier entry. It is a result. The real result takes the earlier label, so the monitor sets a good difference mark. Thus a collision that gives a charged first mark must be a bad event. If a target-label query sets a charged first mark before a collision, the queried label has an entry, since otherwise the mark is $\mathsf{guess}$. This entry has the target value and its expression is bad by the monitor definition. If the first evaluated-symbolic collision instead triggers a redraw of a guessed operand in the real simulation, that collision already contains the fresh guess variable and is bad. It covers any later charged mark even if the real monitor made no mark at the redraw. Hence a charged first mark is covered by the bad collisions after initialization and the bad key-value events in the symbolic simulation.

For a fixed simulation a collision uses the difference expression $D$ and $\chi=0$, and a key-value event uses the entry $D$ and $\chi=1$. We bound the probability of a bad event over its evaluation. In either source group, if the difference has no guess variable, the source-group coincidence estimate proved in the algebraic view subsection bounds its probability by $\varepsilon_f$. If the expression contains a guess variable in any group, there is a nonzero formal coefficient of a guess monomial. Such a coefficient is either a nonzero field constant or a formally nonzero expression in one of the source groups, since products of guesses arise only through a pairing of source-group expressions. In the latter case for every fixed $r$ it is nonzero on some valid encryption coins by the source-group coincidence estimate and $\varepsilon_f<1$. Thus after clearing the factor $\varpi$, the event equation is a nonzero polynomial in coins and guess values for each fixed $r$. Its total degree is at most $d_f+1$. The terms without guesses have degree at most $d_f$ by the degree lemma. A term with one guess multiplying a source-group expression adds one degree to the cleared source expression, and terms with two guess variables and no other exponents have degree at most eight after clearing. All independent sampled field coordinates have support size at least $q-D$. The polynomial root bound gives probability at most $(d_f+1)/(q-D)\le\varepsilon_f$.

The remaining case is a guess-free target-group difference or key-value expression. For any $r$ at which $D$ is not identically $\chi\kappa$, the probability of coincidence over coins is at most $\varepsilon_f$ by the view lemma. For an $r$ at which it is identical, the mark stack is nonzero. For a collision this follows since the two entries were formally distinct, and for a key-value expression it follows from the no-formal-key conclusion of the view lemma. The view lemma also places every such $r$ in a single fiber of the fixed stack, specified by the stack's fixed vectors $u_c$. Thus the event in this case is bad only for a light stack, and the probability over $r$ is at most $\theta$. The combined bound on the bad event is $\theta+\varepsilon_f$.

### Counting the light-stack charges

Only the last case uses the $\theta$ summand. At call $j$ a collision in this case must have a result as its later entry, since an operand entering as a fresh guessed entry has its own new guess variable. Among earlier target-group entries, the received ones number at most two and results of earlier calls at most $j-1$. All remaining earlier target-group entries are single guessed variables introduced as operands. For a fixed result expression the part involving guess variables can be exactly one of those variables at most once. Thus the result can have guess-free difference with at most one entry of this last type, even if one or both operands of call $j$ have just been guessed. Indeed if it had guess-free difference with two distinct such entries, their subtraction would be guess-free by linearity, whereas it is the difference of two distinct formal variables. This gives at most $j+2$ candidate target-group comparisons at call $j$. The possible guess-free key-value entries in the target group number at most $Q+2$ since they must be received elements or results; any fresh guessed entry contains its guessed variable. Therefore the total number of events that can incur a $\theta$ charge is at most
\[
 \sum_{j=1}^Q(j+2)+Q+2
 = \frac{Q(Q+1)}2+3Q+2
 = \frac{u(u+10)}8-1 .
\]
The full count for all other bad events is bounded by the number of pairs plus the number of entries in a table of at most $L+3Q$ entries, and hence by $\binom{L+3u}{2}+L+3u$. The pair count may overcount comparisons between different groups, which only increases the bound. Combining the union bounds establishes the amended charged-mark estimate
\[
 \Pr[\text{charged first mark}]
 \le N_{\mathrm{cmp}}(u)(\theta+\varepsilon_f)
       +\left(\binom{L+3u}{2}+L+3u\right)\varepsilon_f .
\]
This argument holds for every realized $M$, independent of the form packing.

### Generic ledger and scope of the amendment

The generic ledger has the same implication from (P5). In the amended $E$, all coefficients as a polynomial in $u$ are nonnegative and its degree is two. Here $L\ge1$, $N_{\mathrm{free}}>0$ by (P2), and $\binom{L+3u}{2}$ expands with nonnegative constant, linear and quadratic coefficients. The new $N_{\mathrm{cmp}}$ has nonnegative coefficients. For real $Q$ on $[0,2^\lambda-1]$, the function $Q\mapsto E(2Q+2)-(Q+1)/2^\lambda$ is convex because its quadratic coefficient is nonnegative. At the first endpoint it is at most zero by the first P5 test. At the second it is $E(2^{\lambda+1})-1$, at most zero by adding the P5 tests. By convexity it is at most zero throughout. The threshold side conclusion of the generic ledger becomes $\theta<2^{1-2\lambda}$ for $\lambda\ge1$. Indeed putting $U=2^{\lambda+1}$, we have $N_{\mathrm{cmp}}(U)-N_{\mathrm{cmp}}(2)=U^2/8+5U/4-3>2^{2\lambda-1}$. Every other term in $E(U)-E(2)$ is nonnegative, so the second P5 bound implies the stated strict threshold limit.

The changed count enters the admissibility block only through the value of $E$ in P5. The expression, monitor and symbolic-game blocks are independent of the count: they specify the same formal polynomial expressions, oracle label sampling and classifications of marks and events. The view lemma uses degree, coin ranges, algebraic identities of the factors and polynomial root bounds, all independent of this count. The implication $\varepsilon_f<1$ used by the comparisons follows as before because $E(2)\ge24\varepsilon_f$ from its fourth term and (P5) remains in force. The factor-one-half lemma concerns the uniform-mask coupling and the two actual failure probabilities, so its argument has no count or bound $E$ as a premise. The initial and guessed-label bounds use only the distinct received-expression comparisons and the uniform as-yet-unassigned target label respectively. The reduction lemma uses the private polynomial degree, gradient distribution, rank and short-vector properties, with no $\theta$-charge count. Its success probability refers to the same run and the same instance. Thus those results in the background list of the bound block apply with the same statements and arguments. The charged-mark and generic-ledger results are proved above, and extraction is derived in Targets.

The extractability-error corollary follows with its original statement from Targets and the factor-one-half lemma. For allowable budgets, in the combined bit experiment with uniform $b$, put $f_i=\Pr[\mathsf{Tgt}\wedge\mathsf{Fail}\mid b=i]$. The probability of both a correct bit and extraction failure is at most $1/2+(f_0+f_1)/4$. The target-query bound in Targets gives $f_i\le (Q+1)/2^\lambda+s_i$ for each $i$. Both reductions run in time bounded by $t_R=t+O(Q+d_R Q_H+\mu)+\operatorname{poly}(D,\log q)$, including fixed description and advice, so each $s_i$ is bounded by $\operatorname{Adv}^{\mathrm{MSIS}}(t_R)$ by its defining maximum. Substitution gives extractability error at most $(Q+1)/2^{\lambda+1}+\operatorname{Adv}^{\mathrm{MSIS}}(t_R)$ at the same extractor time. Outside the stated budgets, the trivial probability upper bound 1 yields error $1/2$ as in the corollary. This accounts for every result in the background list of the bound block.

## Amendment D

The external system $S$ and its number $N$ of Boolean unknowns are fixed. Internally extend an assignment with three auxiliary Boolean coordinates $\mathsf b_1,\mathsf b_2,\mathsf b_3$, all unconstrained except for their Booleanity. Put $N_\star=N+3$. The extended assignment vector has $N_\star+1=N+4$ coordinates including the homogeneous coordinate zero. Every witness of the external system has all eight extended tags, and projecting any extended witness onto coordinates zero through $N$ gives an external witness. The encoding uses no tag as an extra condition on the external system.

Use $N_\star+1$ distinct Booleanity points $d_0,\ldots,d_{N_\star}$, a distinct key point $\rho$, and the same $n_{\mathsf c}$ cosets of size $\nu$ for the external constraints. Hence $D=N+5+\nu n_{\mathsf c}$. The finite setup selects $n_{\mathsf c}$ distinct order-$\nu$ cosets and $N+5$ unused singleton points inside $\mathcal H_M$ of order $M=2^{22}$, available by C3. There are $M/\nu=2048$ small cosets to choose from and $M-\nu n_{\mathsf c}=729088$ unused singleton positions. Any such arrangement has the same finite counts; there is no larger-block condition. The public constraint and term labels fix which raw point-value records are used in each position. For an externally supplied labelled record, setup can use any arrangement inside the stated subgroup, keep the raw vectors and apply the corresponding $Z_0$ factors. Every constraint sum divides out precisely those factors, so its predicate is unchanged. If the evaluation points are externally prescribed in the field, the same scheme uses them directly with general interpolation instead of the subgroup FFT; the polynomial identities and correction arrays do not require subgroup membership beyond the constraint coset definition.

 At $d_0$ set $A=0,B=e_0$. At $d_i$, $i>0$, set $A=e_i-e_0,B=e_i$, including the three new Booleanity points. Fix a public primitive eighth root $\omega_8$ in the scalar field, which exists because $8\mid q-1$. Set $c_*=(\omega_8+\omega_8^{-1})^{-1}$; indeed $(\omega_8+\omega_8^{-1})^2=2$ since $\omega_8^2+\omega_8^{-2}=0$. At $\rho$ set $A=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$ and $B=c_*(e_{\mathsf b_1}+e_{\mathsf b_2}-e_0)$. On the constraint cosets keep the protected evaluations, extending those linear forms by zero in the tag entries. The coordinate polynomials are the unique interpolants of degree below $D$. Store their sparse point-value descriptions rather than a dense coordinate-by-degree table. Define $Z_0$ to vanish at all $d_i$ and $\rho$, $Z$ at every evaluation point except $\rho$, $Z_*=(X-\rho)Z$, and $L_\rho=Z/Z(\rho)$. Thus $Z_*=Z_0Z_{\mathcal K}$, where $Z_{\mathcal K}=\prod_t(X^\nu-\delta_t^\nu)$ is the monic coset vanishing polynomial.

Here is the QAP criterion under this setup. For a symmetric $W$, $P_W=A^\top W B$ takes values $0$ at $d_0$, $W_{ii}-W_{0i}$ at $d_i$ with $i>0$, and $c_*^2(W_{\mathsf b_1,\mathsf b_1}+W_{\mathsf b_2,\mathsf b_2}+2W_{\mathsf b_1,\mathsf b_2}-W_{0,\mathsf b_1}-W_{0,\mathsf b_2})$ at $\rho$. Once the Booleanity tests hold, this last expression equals $W_{\mathsf b_1,\mathsf b_2}$, using symmetry and $2c_*^2=1$. On each constraint coset $P_W/Z_0$ is the list of terms in that constraint's quadratic test. Let $R_W$ be the polynomial of degree below $\nu n_{\mathsf c}$ interpolating these coset values. The sum of $X^a$ on $\delta_t\mathcal G$ is zero unless $\nu\mid a$, in which case it is $\nu\delta_t^a$. Among degrees below $\nu n_{\mathsf c}$, the multiples of $\nu$ give an invertible Vandermonde matrix in the distinct $\delta_t^\nu$. Consequently all coset sums vanish if and only if $R_W$ omits all divisible powers. Under the Booleanity and constraint tests, $P_W-W_{\mathsf b_1,\mathsf b_2} L_\rho-Z_0 R_W$ vanishes at every evaluation point. It is therefore divisible by $Z_*$, with quotient degree below $D-1$ from $\deg P_W\le2D-2$. Equivalently $P_W-Z_0R_W$ is divisible by $Z$ with quotient degree below $D$. Conversely, either such identity with an allowed $R$ implies the Booleanity values and the coset sum tests by evaluation, and $R$ is the unique interpolated remainder. In the key identity, evaluation at $\rho$ gives exactly the specified corner $W_{\mathsf b_1,\mathsf b_2}$. For a witness vector $v$, these identities apply to $vv^\top$, with $P_v=A_v B_v$ and key corner $\mathsf b_1\mathsf b_2$.

The new key evaluation has $A(\rho)=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$, which together with $A(d_i)=e_i-e_0$ for $i>0$ spans all form coordinates: the differences span the hyperplane of coordinate sum zero and $A(\rho)$ has coordinate sum $2c_*\ne0$. The vectors $B(d_i)=e_i$ are still a basis. These properties, the QAP criterion and the updated $D$ are the only changes in the generic comparison and coincidence arguments, explicitly used in C7. The point descriptions consist of the nonzero input terms and $O(D)$ point data. For evaluation of all coordinate polynomials at a scalar off the point set, tabulate the $D$ Lagrange weights there and accumulate the listed nonzero coordinate entries times their weights. For a witness, accumulate the point values of the two scalar witness polynomials and interpolate only those two polynomials, not the coordinate table. The same subgroup interpolation and vanishing-polynomial algorithms therefore give $O(|S|+D\log D+\log q)$ setup and the claimed scalar polynomial work with these point sets. The three extra Booleanity evaluations and the key evaluation add only a constant number of nonzero coefficients. The score still uses the fixed original nonzero-coefficient charge.

## Amendment ell

Use $\ell=\lceil N/17\rceil+3$. Pack the ordinary coordinates sequentially in blocks of seventeen, placing their coefficients in the first seventeen basis positions of each degree-32 column and filling the rest with zeros. Pad the final ordinary block with zeros. Place the three tags in the constant positions of three additional columns, and use column zero only for the homogeneous value. The ring matrix entries in every column are independent uniform, even where the corresponding witness coefficient position is unused. This is an injective placement, preserves the coefficient infinity norm, and commutes with reduction and scalar multiplication. Hence any nonzero kernel vector of the retained form and any of its short multiples obey the packing statement below. The auxiliary form on a fixed witness variant has homogeneous term one and uniform free coefficients, because the independent column zero adds a uniform vector. The actual weight is one and is independent of all these auxiliary values.

The actual single-cell classification for these form data is proved in C7 with its minor ties. The kernel and shortness arguments above use the retained form map independently of the tie test.

## Amendment Bsearch

Use the independent box sampler on $N_\star=N+3$ coordinates and one extra independent box value $r_\diamond$, all uniform on $\{2,\ldots,g+1\}$. Set
\[
 r_0=A_0+r_\diamond-\left\lfloor{\tfrac12\sum_{i=1}^{N_\star}r_i}\right\rfloor,\qquad
 A_0=\left\lceil N_\star(g+1)/2\right\rceil .
\]
Given the box coordinates, the zeroth coordinate is uniform on a translate of $g$ integers, distinct modulo $q$. The public center for a Boolean vector $v$ with $v_0=1$ is
\[
 c_v=\left\lfloor A_0+\frac{g+3}{2}\bigl(1+\operatorname{wt}(v)-N_\star/2\bigr)\right\rfloor .
\]
If $X_i=r_i-(g+3)/2$, and $X_\diamond=r_\diamond-(g+3)/2$, then $r(v)-c_v=X_\diamond+\sum_i(v_i-1/2)X_i+E$, where the two rounding terms in $E$ have absolute sum at most $3/2$. The independent centered sum has variance $(g^2-1)(N_\star+4)/48$. Thus its full RMS is at most $g\sqrt{(N+7)/48}+3/2$ by the triangle inequality in quadratic mean. Each $|X_i|\le(g-1)/2$; the deterministic bound including rounding is at most $B=(N+4)(g+1)$. A centered difference of three tag coordinates or a single centered tag coordinate also lies in this range. This is the definition of $B_{\rm search}$. The protected check $2B+1<q$ gives unique valid bounded representatives for all the searches in the amended correctness algorithm.

The guessing probability of a rank-$d$ stack is still at most $g^{-d}$. For any prescribed joint fiber, pick a nonsingular $d$-column pivot minor of a basis of the row space. If the zeroth column is nonzero, it can be extended to a pivot basis by linear independence of the columns. Fix the remaining nonpivot box coordinates; any solution fixes the pivot box coordinates and the zeroth coordinate uniquely by the invertible linear system. The regular pivot box draws therefore have probability at most $g^{-(d-1)}$ of meeting their fixed values, and conditional on all box coordinates $r_0$ has probability at most $1/g$ of the required value. If the zeroth column is zero, no condition involves $r_0$, so fixing the other box coordinates directly bounds the pivot solution by $g^{-d}$. These probabilities hold for every fixed fiber and give the claimed bound. For a kernel vector the zeroth coefficient is zero, so its scalar guessing probability uses precisely the independent box coordinates, now on at most $N_\star$ positions. The inverse and regularization proofs apply in that dimension with the factors of I3 and $T_{\rm tr}$ stated next. All heavy-stack and generic ledger arguments therefore use the same guessing-probability implications. The actual arithmetic of the search is supplied in Amendment search_spread.

## Amendment T_tr

Use $T_{\rm tr}=R_{\rm tr}g\sqrt{(N+3)/3}$. The trimming radius and covariance proof in I3 is used on the independent box of dimension at most $N_\star$. Each projected feature-row deviation from its center is at most $R_{\rm tr}(g/\sqrt{12})\sqrt{N_\star}$ times the corresponding basis-vector infinity norm, by the Euclidean Cauchy--Schwarz bound on that row's coefficient norm. Taking differences doubles the bound and gives precisely this new $T_{\rm tr}$. The minor and prefix-lift argument of I6 uses the checked inequalities in I5 with this value. The projected counting constants in I3 use $N_\star$ for the same reason. The definitions of regularity, fiber densities and their trimming loss use only the width, coefficient lattice and the radius and have the same arguments. Thus the amended radius supplies the lattice-facts hypothesis and norm proof in the new sampler dimension.


## Amendment C6

The complete replacement predicate in the protected evaluator’s expression language is

```text
n == 2432 and seed_mode == 1 and seed_degree == 76 and q%32 == 1 and 2*n <= D and Delta >= n+3
```

Require $18\le n\le4800$, $n$ even, ${\rm seed\_mode}=1$, $s_0={\rm seed\_degree}$ integral with $2\le s_0\le128$, $2s_0\mid n$, $2n\le D$, and $Δ\ge n+3$. Put $r_H=n/s_0$, an even integer. Require $r_H\mid(q^{s_0}-1)^{28}$. This is the C6 residue test. It ensures that every prime divisor of $r_H$ divides $q^{s_0}-1$. The one-variable field below has degree $n=kd_R+{\rm form\_pad}$, with coefficient positions supplied by Amendment n. The even degree supplies the half-turn and the needed rank of the key-weight quadratic. Set $e=1$, $F_0=\mathbb F_q$, and $Q=q^{s_0}$.

The scored branch fixes $s_0=76$ and $r_H=32$. For fixed tables, test monic $F$ of degree $s_0$ by $X^{q^{s_0}}=X\bmod F$ and $\gcd(F,X^{q^{s_0/l}}-X)=1$ for primes $l\mid s_0$. These force simple factors of degrees dividing $s_0$ and exclude proper divisors. Take the first passing monic polynomial in residue order. Irreducibles exist because proper subfields of $\mathbb F_{q^{s_0}}$ contain at most $s_0 q^{s_0/2}<q^{s_0}$ elements in total.

In $K=\mathbb F_q[X]/(F)$, $Q=q^{s_0}$, take the first passing nonzero representative for $c_H$. Require $c_H^{q^{s_0/l}}\nec_H$ for primes $l\mid s_0$ and $c_H^{(Q-1)/p}\ne1$ for primes $p\mid r_H$. By cyclicity the order tests pass for proportion $\prod_{p\mid r_H}(1-1/p)>1/4$ in this mode. Proper subfields exclude at most $s_0 q^{s_0/2}<(Q-1)/16$. Hence the selection terminates. Define $P_c$ by the conjugate linear factors of $c_H$ and $P_T(T)=P_c(T^{r_H})$. Both selections are public precomputation before Setup, and the proof uses only the tested properties.

Let $t$ be a root of $T^{r_H}-c_H$ in the algebraic closure. If $o$ is the order of $c_H$ and $m$ the order of $t$, then $m/\gcd(m,r_H)=o$. The order tests give $v_p(o)=v_p(Q-1)>0$ at each prime of $r_H$. Thus $m=r_Ho$. For each prime $p\mid r_H$, the binomial expansion gives $v_p(Q^j-1)=v_p(Q-1)+v_p(j)$: raising $1+u$ with $p\mid u$ to $p$ increases $v_p(u)$ by exactly one, since $pu$ is the unique term of lowest valuation. At two this uses $4\mid Q-1$. Raising to an exponent prime to $p$ preserves the valuation by the factorization as $u$ times a geometric sum congruent to that exponent. Iterating proves the identity for every positive $j$. For a positive $j$, the condition $m\mid Q^j-1$ is therefore equivalent to $r_H\mid j$. Thus $t$ has degree $r_H$ over $K$. As it generates $c_H=t^{r_H}$, it also generates $K=\mathbb F_q(c_H)$ over $\mathbb F_q$. Its degree over $\mathbb F_q$ is $s_0r_H=n$. The monic polynomial $P_T(T)=P_c(T^{r_H})$ of degree $n$ vanishes at $t$, proving irreducibility.

At $j=r_H/2$, the same valuations show $m/2\mid Q^j-1$ and $m\nmid Q^j-1$. Consequently $t^{q^{n/2}}=-t$, since $Q^{r_H/2}=q^{n/2}$ and $-1$ is the unique element of order two. Use the monomial basis through degree $n-1$ in the same form slots as above. The auxiliary even coefficient family in C7 uses this half-turn. The actual one-cell protocol needs no form evaluations in encryption or decryption.

For exponent $j$ of Frobenius put $b_j=q^j\bmod r_H(Q-1)$. For each basis monomial $T^a$, its reduced representative is obtained from
\[
 c_H^{\lfloor a b_j/r_H\rfloor}T^{a b_j\bmod r_H}
\]
by expanding the coefficient in the basis $1,c_H,\ldots,c_H^{s_0-1}$ and replacing $c_H$ by $T^{r_H}$. The modulus for $b_j$ suffices because the order of $c_H$ divides $Q-1$. This produces at most $s_0$ powers of degree below $n$, all congruent to $a b_j$ modulo $r_H$. For increasing $a$, the quotient increments by $\lfloor b_j/r_H\rfloor$ or by one more. Compute these two step powers with $O(\log q)$ field operations and tabulate the representatives in $O(n)$ operations using the bounded degree. Evaluate the table in $O(n)$ operations given the evaluation point's powers. The resulting coefficients are used in the same ring transpose circuit and assigned to the same coefficient slots. 

The additional rational guards further restrict the domain of this fixed-shape construction.

The actual single-cell classification for these form data is proved in C7 with its minor ties. The kernel and shortness arguments above use the retained form map independently of the tie test.

## Amendment C7

Require the four base and scalar degree flags and the mask stride to equal one, $K_1=K_2=1$, $C_{\rm mask}=0$, $g^2\mu_{\rm tr}>1$ and $\mathrm{minor\_ties}=1$. Use a single key cell of weight $\xi(v)=1$. The native forms in C5, ell and C6 retain their kernel for the reduction.

The mode $\mathrm{minor\_ties}=1$ selects the following actual single-cell ties. For a stack consisting of $W$ require
\[
 W_{ij}W_{i'j'}-W_{ij'}W_{i'j}=0
 \quad\text{for all }i<i',\ j<j'.
\]
A usable stack passes all tests and satisfies these ties. The tie test is an algebraic predicate in the analysis. The sampler proves the predicate automatically on every good mark, as established below, so the extractor uses its original sketches without forming a matrix or performing any minor computation. Raw coefficient matrices are defined symbolically for the view and charged-mark estimates even when the tie predicate fails. The implementation maintains only their sketches. In the decryption cancellation identity all correction polynomials and inputs associated solely with the old three field ties are empty, giving $0=0$. A symmetric honest outer square satisfies the displayed minors since $(v_iv_j)(v_{i'}v_{j'})=(v_iv_{j'})(v_{i'}v_j)$, independently of this empty cancellation identity. The encoded factors and corrections follow.

### Factor publication and the honest identity

Sample the seed, the uniform native-ring matrix of C5, and the centered $r$ of Bsearch. Independently choose $\tau$ uniformly off the $D$ QAP points, $y_i$ and $\Omega_{12}$ uniformly over $\mathbb F_q$, and $\pi,s,\zeta_0,\zeta_1,\Omega_{22},\alpha$ uniformly nonzero. Put $\gamma=\pi s$ and $\kappa=\gamma L_\rho(\tau)$. All variables within each of the indicated independent families are independently sampled. With
\[
 \Omega=\begin{pmatrix}1&\Omega_{12}\\0&\Omega_{22}\end{pmatrix},
 \qquad F_i=\pi(y_i,A_i(\tau)),\qquad
 H_j=s(r_j+A_j(\tau),B_j(\tau)-y_j)^\top,
\]
publish the two G1 coordinates of $F_i\Omega$ and the two G2 coordinates of $\Omega^{-1}H_j$ for each of the $N+4$ positions, together with the one G2 search base $[s]_2$. Amendment n1 gives the QAP correction lists. The transmitted target element is $[\alpha\kappa]_T$ and the message is masked with the key oracle at $[\kappa]_T$. The matrix entries have the distribution of C5 although the ciphertext factors are now independent of them. All these exponents use the fixed point encoding of D.

Before publishing, multiplication of the row and column cancels $\Omega$, so the single table entry is
\[
 F_iH_j=\gamma(y_i r_j+y_i A_j(\tau)-A_i(\tau)y_j+A_i(\tau)B_j(\tau)).
\]
For any internally valid Boolean extension $v$ with $v_0=1$, the honest stack is the single symmetric matrix $vv^\top$. It passes the Booleanity and external constraint tests by D. The key-corner value is $d_v=v_{\mathsf b_1}v_{\mathsf b_2}$. Contracting the table with $vv^\top$ cancels the two antisymmetric terms and gives $\gamma(y(v)r(v)+P_v(\tau))$. The n1 correction subtracts $\gamma(P_v-d_v L_\rho)(\tau)$, and the first left coordinate paired with $[s]_2$ gives $[\gamma y(v)]_T$. These are the honest identities needed for correctness and the search.

### Finite field arithmetic for encryption

In the designated setup, let $b=N+5+n_{\mathsf c}$ be the number of singleton and coset factors of $Z_*$. Compute $\tau^{2^j}$ for $j=1,\ldots,11$ by eleven squarings. The singleton factor at $p$ is $\tau-p$, and a coset with representative $a$ gives $\tau^\nu-a^\nu$. Prefix and suffix products on the factors, and interior complements, use at most $(b-1)+(b-2)+(b-2)=3b-5$ products. Then descend each dyadic coset tree, passing to each child the current complement times its sibling's vanishing polynomial evaluation, known from the squared powers. This uses two products per internal node, $2(\nu-1)n_{\mathsf c}$ total. It gives $Z_*(\tau)/(\tau-p)$ for every point $p$ and the same outer pass gives $Z_0(\tau)$. The sum is at most $2D+N+n_{\mathsf c}+11$. Each nonzero public point coefficient is stored with the fixed factor $1/Z_*'(p)$ and uses one product with its complement for interpolation. These are the system coefficient products priced separately in the model. The extra fixed coefficients at the tags and key point fit the remaining 21 products of the $2D+N+n_{\mathsf c}+32$ bound: each of the three tag points adds the two $A,B$ coordinates for its tag and at most one ordinary $A$ coordinate, and the key point needs at most the two tag values and the ordinary-coordinate shift in $A,B$ plus its Lagrange value.

For the left coordinates use four products per position to compute $\pi y_i$ and $\pi(\Omega_{12}y_i+\Omega_{22}A_i)$. For the right coordinates put $U_j=B_j-y_j$ and use three products per position to compute $s(r_j+A_j-(\Omega_{12}/\Omega_{22})U_j)$ and $(s/\Omega_{22})U_j$. The two ratios are common. This is the term $7(N+4)$ in C5.

Write $S_0=\lceil(D-1)/\nu\rceil$. The $S_0$ sparse exponents are obtained by repeatedly multiplying by $\tau^\nu$ from $\zeta_0$, plus one product for $\zeta_0\tau$. The regular exponents have gaps of one or two, so the $\Delta-\Delta/\nu$ products after obtaining $\tau$ and $\tau^2$ cover the whole regular list, including the first exponent. The bound is $\Delta-\Delta/\nu+S_0+16$. For both regular right families use a common step $(\tau^\nu)^{\Delta/\nu}$, at most 508 products by binary powering, and one product per further slot. Their starts and the sparse constant use the cached inverses, $\gamma$ and the vanishing values. Including $\kappa$, $\alpha\kappa$, the two ratios, and the step, the fixed common products are below $2J+600\le70(n+J+1)$ for $20\le J\le1788$ and $\Delta\ge4096$ and $n=2432$.

For the five tag quotient exponents of n1 compute their numerators from the already evaluated tag and key basis functions using at most two further products each. Multiply by the common $\zeta_0/Z_*(\tau)$ and allocate at most 100 products including the preparation. At most ten required inversions and their extra scale products fit 10000 products at this prime by binary powering. Both target exponentiations share a table of generator powers two through seven, costing six target products, and each exponent requires at most 85 padded groups of three bits, three squarings and at most one multiplication for each group. The 686 products use at most 189336 base-field multiplications by the field arithmetic in search_spread. A generator padding slot, if needed, uses the scalar one. No other scalar product is necessary for the factor and correction arrays. Thus C5's bound covers the scalar arithmetic in addition to the system coefficient tariff. Encryption makes a fixed-base generator multiplication for each actual group slot.

### Efficiency, setup and the parameter selector

Use the fixed BN254 field and the same subgroup placement algorithm of D. Setup scans the nonzero system terms and prepares the point encodings and public transform data of n1 in $O(|S|+D\log D+\log q)$ time. The auxiliary forms and public modulus are fixed by C5 and C6. Encryption may draw each ring matrix entry by one seed query and decryption may reuse it; neither uses its values to compute a cell weight. All variants share the same seed. The costed scalar ledger includes the full matrix tariff irrespective of whether an unused entry's value is materialized. The two algorithms each use at most one key query. The searches and their exact cost are established in search_spread. The form and matrix operations for the kernel-shortness statement are still performed on the prescribed uniform coefficient matrix.

For Corollary 5.8, use this branch on the public BN254 domain at security 100 and the protected external shape. Outside that domain, use the protected original selector and its unmodified algorithms and entries. This dispatch is determined solely by public parameters. The unchanged branch satisfies the protected cor:asymptotics with its original hypotheses. In the changed branch all finite counts above and in n1 have uniform bounds on the permitted shape and placements. The search estimates have a bound proportional to $\sqrt g N^{1/4}+1$ plus the separately bounded expected fallback; $g^2\le 2^{100}2^\lambda$ gives $\sqrt g\le 2^{25}2^{\lambda/4}$. Therefore the four unchanged asymptotic bounds, $O(\lambda N)$ elements, $O(\lambda^2N/\log\lambda)$ encryption work, $O(\lambda N\log\lambda)$ decryption work outside search, and $O(2^{\lambda/4}N^{1/4})$ expected search work, hold with uniform constants obtained by taking the larger of the constants on the two branches. Correctness and extraction below cover every admissible prescribed placement, with the designated one used for the finite arithmetic bounds.

### Classification of the actual ties

The amended classification applies to every Booleanity-passing symmetric stack satisfying the actual ties, with row space of dimension at most three and containing no kernel vector. It is a linear combination of honest stacks of Boolean assignments in its row space. If the constraint tests also pass, every such representation has nonzero coefficients only on witnesses.

To prove this, the zero matrix has the empty representation. For $W\ne0$ choose $W_{ab}\ne0$. Every minor gives $W_{ij}W_{ab}=W_{ib}W_{aj}$, also when a row or column is repeated. Thus every column is proportional to the nonzero column $w=(W_{ib})_i$ and the rank is one. By symmetry the column-scalar vector is proportional to $w$: comparing the entry $(i,j)$ to $(j,i)$ for any fixed nonzero $w_i$ proves it for each $j$. Hence $W=a_0 ww^\top$ with $a_0\ne0$. Booleanity gives $w_i(w_i-w_0)=0$. If $w_0=0$ all entries vanish, so $w_0\ne0$ and $v=w/w_0$ is Boolean with homogeneous entry one. The representation is $W=a_0 w_0^2 vv^\top$, and the row line has only this one homogeneous assignment. Therefore every representation by such assignments has the same coefficient on $v$. Each external constraint is a homogeneous linear test on the matrix, so when it vanishes on $W$ it vanishes on $vv^\top$ since $a_0w_0^2\ne0$. Thus $v$ is a witness. The retained form with value $v_0$ also excludes a kernel vector in the nonzero row line. This proves both classification clauses for the actual single-cell ties over the entire stated row-space domain. Without the tie hypothesis, passing alone is insufficient and is used below solely as a raw view condition.

The corresponding extractor statement applies to every nonzero usable stack of row dimension at most three with no kernel vector. For an independent uniform probe $p$, the image $Wp$ is uniform on the rank-one row line by symmetry and linearity. Hence three independent probes miss that line with probability $q^{-3}\le2/q$. If a probe is nonzero, normalize its homogeneous coordinate to one. The actual classification gives the unique witness on the line, and the extractor's direct constraint tests accept it. On a good mark the record identity below supplies this same $W$ to the tested sketches. Empty alpha records give zero. This proves the usable-stack clause and its good-mark probability consequence.

### The auxiliary quadratic-tie classification

Keep the abstract three-tie classification for the auxiliary quadratic family, with honest stack $\mathbf H_{\rm quad}(w)$ formed from its field-product coefficients times $ww^\top$. This applies when using the auxiliary form data, separately from the minor-tied cell. For $d$ independent scalar-field coordinates in the extension, the first $d$ successive Frobenius vectors are independent: a relation gives a nonzero polynomial $\sum_{j<d} a_j X^{q^j}$ of degree at most $q^{d-1}$ vanishing on the $q^d$ scalar-linear combinations. Applying a fixed Frobenius shift preserves independence, so this holds starting at any shift.

For the original abstract quadratic-tie classification with this form field, let the auxiliary weights be the coefficients of $z(w)\sigma^{n/2-1}(z(w))$ and of $z(w)\sigma^{n/2}(z(w))$, the latter in even powers by half-turn invariance. Let $W_U,W_V$ be the two analogous auxiliary matrix polynomials. For $z_-=\sigma^{n/2-1}(z)$, $z_\circ=\sigma^{n/2}(z)$ and $z_+=\sigma^{n/2+1}(z)$, assume $W_Uz_\circ=W_Vz_-$, $W_Uz_+=\sigma^{n/2+1}(W_U)z_-$, and $W_Vz_+=\sigma^{n/2+1}(W_U)z_\circ$. Let $W_c$ be symmetric, pass the Booleanity tests, and satisfy the original three ties, with row space $\mathcal V$ of dimension $d\le3$ containing no kernel vector. The zero-dimensional case has zero stack. Let the columns of $U_*$ over $\mathbb F_q$ be a basis of $\mathcal V$, with rows $u_i^\top$. These rows span $\mathbb F_q^d$. For $s$ in $\mathcal I_*=\{n/2-1,n/2,n/2+1\}$, put $h_s=U_*^\topσ^s(z)$, and put $h_0=U_*^\top z$. Injectivity of $z$ on $\mathcal V$ means the entries of $h_0$ are independent over $\mathbb F_q$. In particular $d\le n$, and the Moore property proved above gives that the three $h_s$ span over $\mathbb F_{q^n}$. Write $W_s$ for $W_U,W_V,σ^{n/2+1}(W_U)$ in the indicated order. Each $W_s$ has its rows and columns in the extension of $\mathcal V$, so $W_s=U_* X_s U_*^\top$ for a unique symmetric $X_s$. Indeed a left inverse $L_*$ of $U_*$ exists, and $X_s=L_*W_sL_*^\top$; projections back to $\mathcal V$ act identically on the columns and rows. The ties give $X_s h_{s'}=X_{s'}h_s$. If $\sum_s a_sh_s=0$, then $(\sum_s a_sX_s)h_{s'}=0$ for every $s'$, and spanning gives $\sum_s a_sX_s=0$. Thus there is a linear map $X$ with $X(h_s)=X_s$. The trilinear form $C(h,u,v)=u^\top X(h)v$ is symmetric in the last two slots and in the first and last slots by the ties, initially on spanning $h_s$ and then on all vectors by linearity. It is therefore fully symmetric. Each Booleanity test gives $C(h,u_i,u_i-u_0)=0$ on the spanning $h_s$, hence on all $h$. The identities $X_s=σ^s(X_{n-s})$ for $s=n/2-1,n/2$ follow from the relation between the first and third matrices and because $W_V$ has even $T$-degrees and $σ^{n/2}$ fixes the scalar coefficients, as $U_*$ and $L_*$ have field entries fixed by $σ$.

First suppose $u_0\ne0$. Extend $l_0=u_0$ to a basis $l_0,\ldots,l_{d-1}$ chosen from the rows. For each $δ\in\{0,1\}^{d-1}$, let $p_δ$ satisfy $l_0^\top p_δ=1$, $l_j^\top p_δ=δ_j$ for $j>0$, and set $w_δ=U_*p_δ$. Symmetry lets any repeated positive index in $C(l_i,l_j,l_k)$ be reduced via the test replacing one occurrence by $0$. Hence those values depend only on the set of positive indices present. Conversely the cube of the linear functional $p_δ$ takes the value $\prod_{i\in A}δ_i$ for this set $A$, and all sets occur since $d-1\le2$. The matrix of these values indexed by $A,δ$ is invertible: indexing $δ$ by its support gives the subset-incidence matrix, triangular with diagonal 1 in any inclusion-compatible ordering. Therefore
\[
 X(h)=\sum_δ c_δ(h^\top p_δ)p_δ p_δ^\top
\]
for coefficients in the extension field. The squares $p_δ p_δ^\top$ are independent by the same evaluation matrix, now on pairs of basis vectors since $d-1\le2$. Write $z_δ=z(w_δ)=h_0^\top p_δ\ne0$. Comparing coefficients of the squares in $X_s=σ^s(X_{n-s})$ gives $c_δσ^s(z_δ)=σ^s(c_δ)z_δ$ for the two consecutive $s$. Hence $c_δ/z_δ$ is fixed by $σ$ and belongs to $\mathbb F_q$, as the fixed points of $x\mapsto x^q$ are exactly this field. Write it as $χ_δ$. Returning from the matrix restriction gives $W_s=\sum_δχ_δ z_δσ^s(z_δ)w_δ w_δ^\top$. In particular the first two polynomial representatives give the stack $\sum_δχ_δ\mathbf H_{\rm quad}(w_δ)$.

Let $f$ be any field-linear test that vanishes on the cells. It vanishes on the $W_s$. Put $Q_*=\sum_δχ_δ f(w_δ w_δ^\top)p_δ p_δ^\top$, a matrix over $\mathbb F_q$. The vanishing gives $h_0^\top Q_* h_s=0$ for all three $s$, hence $h_0^\top Q_*=0$. Independence of the entries of $h_0$ over $\mathbb F_q$ implies $Q_*=0$, so independence of the squares implies $χ_δ f(w_δ w_δ^\top)=0$ for every $δ$. Apply this to all Booleanity tests to deduce that any nonzero coefficient is on a Boolean assignment. If every external constraint test passes, apply the same argument to them to see that each supported assignment is a witness. In any representation by auxiliary honest stacks of Boolean assignments in $\mathcal V$, the assignments equal some $w_δ$ because their evaluations on the chosen basis fix their $p_δ$. Hence the same test argument applies to any such representation.

If $u_0=0$, take any basis $l_1,\ldots,l_d$ from the other rows. Booleanity implies $C(h,l_i,l_i)=0$, so by symmetry every coordinate of the trilinear form with a repeated index vanishes. This gives zero if $d<3$. For $d=3$ its only possible value on distinct indices is a shared scalar $c$. Evaluating $X_s=σ^s(X_{n-s})$ on pairs of different basis vectors gives $c  h_s=σ^s(c)h_0$ in the basis $l_1,l_2,l_3$, since $h_s$ is obtained from $h_0$ by Frobenius and the basis is over $\mathbb F_q$. If $c\ne0$, the first two consecutive vectors $h_s$ would both be proportional to $h_0$, impossible by the Moore independence of the three vectors in dimension three. So again $X=0$, and the stack vanishes. This proves the classification clauses, including that a nonzero usable stack in the stated case has a witness in its row space.

### Degree, view and recovery gradients

A guess-free target expression is $\mathsf E=\sum_{a,b}D_{ab}ab+D_K\alpha\kappa$ for G1 and G2 inputs $a,b$ including their generators and fixed scalar coefficients. The nonzero scalar $\varpi=\Omega_{22}\zeta_0\zeta_1$ clears every denominator. The G1 inputs have degree at most $D+1$: the largest factor is $\pi\Omega_{22}A_i$, and the sparse and regular powers have degree at most $D$ including scale. The fixed tag polynomials in n1 have degree at most $D-2$ before scaling. Cleared G2 degrees are at most $2D+4$: the raw right numerators have degree at most $D+1$ before multiplying by $\zeta_0\zeta_1$; the sparse multiplier has degree $D$ and the regular multipliers at most $2D-2$ by P1, plus two degrees for $\gamma$ and two further factors for clearing. The generator and search base each have degree at most four after clearing. The cleared $\alpha\kappa$ has degree at most $D+5$. The product bound is therefore $3D+5\le d_f-1$, since the protected $d_f=3D+2n+2K_1+7$. This leaves one degree for the additional guessed-operand factor and also bounds the separate source degrees. Search coordinates appear linearly. All valid scalar coin sets are independent with sizes at least $q-D$. Thus vanishing on the product of supports at fixed $r$ is precisely the cleared polynomial identity by the product-set root bound of Targets and $d_f<q-D$ from P5. Every nonidentity has coincidence probability at most $d_f/(q-D)\le\varepsilon_f$.

At an identity $\mathsf E=\chi\kappa$ the $\alpha$ coefficient forces $D_K=0$. Set $U_j=B_j-y_j$. The transformed factors are
\[
 F_{1,i}=\pi y_i,\quad F_{2,i}=\pi(\Omega_{12}y_i+\Omega_{22}A_i),\qquad
 H_{1,j}=s(r_j+A_j)-(\Omega_{12}/\Omega_{22})sU_j,\quad H_{2,j}=sU_j/\Omega_{22}.
\]
No other right input contains a hidden basis variable. For a left input $a$ write $\widetilde a=a|_{\Omega_{22}=0}$. Taking degree $-1$ in $\Omega_{22}$ and positive degree in $\Omega_{12}$ and dividing by $-\Omega_{12}/\Omega_{22}$ yields
\[
 0=\sum_{a,j}\delta_{a,j}\widetilde a\,s(B_j-y_j),\quad
 \delta_{a,j}=D_{a,H_{1,j}}-
  \begin{cases}D_{F_{2,i},H_{2,j}}&a=F_{1,i},\\0&\text{otherwise}.\end{cases}
\]
Only $F_{2,i}$ paired with $H_{2,j}$ creates the subtracted positive-degree contribution; the $F_{2,i}$ paired with $H_{1,j}$ terms appear through $\widetilde F_{2,i}=\Omega_{12}F_{1,i}$. Substitute $y_i=B_i+z_i$ and take the $z_j$ coefficient to get $\sum_a\delta_{a,j}\widetilde a(B)=0$ after dividing by the nonzero common $s$. Separate the generator, $\zeta_0$ multiples, $\zeta_1$ multiples, $F_1$ and $\widetilde F_2$ by the independent $\zeta_0,\zeta_1,\pi,\Omega_{12}$ degrees. For the first three types the relation says the aggregate polynomial is zero for each $j$, so the aggregate pairing with $H_{1,j}$ cancels identically at every $r$. This does not require independence of the fixed tag polynomials from the other sparse powers. In the last two types the relation is a linear combination of the $B_i$. Evaluating at the points $d_i$ with $B(d_i)=e_i$ forces each coefficient to vanish. Consequently $D_{F_{1,i},H_{1,j}}=D_{F_{2,i},H_{2,j}}=:W_{ij}$ and $D_{F_{2,i},H_{1,j}}=0$.

In degree one in each of $\pi,s$, degree zero in $\zeta_0,\zeta_1$, and neutral hidden basis degrees, the only contributions are the paired table terms, first-left pairs with the search base, and sparse or regular correction pairs having opposite scale. This follows from the displayed factors and n1: $F_2$ with the search base has a positive hidden basis degree, $F_1$ with $H_2$ has negative $\Omega_{22}$ degree, and using the generator in a correction term retains its negative scale. A first-left factor with the G2 generator is independent of $s$. The remaining correction-pair polynomials have the form $Z_*h+Z_0R$ with $R$ supported on nonmultiples of $\nu$ and degree below $\nu n_{\mathsf c}$, by the residue-preserving division in n1. Divide by $\gamma$ in this degree to obtain
\[
 y^\top(Wr-u)+y^\top(W-W^\top)A(\tau)
  +P_W(\tau)+Z_*(\tau)h(\tau)+Z_0(\tau)R(\tau)=\chi L_\rho(\tau),
\]
where $u$ is minus the vector of coefficients of first-left search pairings and $P_W=A^\top W B$. At $d_0$ the linear coefficient in $y$ gives $Wr=u$. At $\rho,d_i$ it shows that $W-W^\top$ annihilates the spanning vectors from D. Thus $W$ is symmetric. The constant equation bounds $\deg(Z_*h)\le2D-2$, and so $\deg h<D-1$. Evaluation at the Boolean points and external cosets now proves the Booleanity and system tests exactly as in the criterion of D. At $\rho$ the two correction terms vanish and $P_W(\rho)=W_{\mathsf b_1,\mathsf b_2}$ by the Booleanity equalities of D, giving the key corner $\chi$. This proves the passing tests for the rank-one classification.

**Amended view, passing and tie clause.** For each guess-free target expression $\mathsf E$, scalar $\chi$, and field search vector $r$, if $\mathsf E=\chi\kappa$ identically at $r$, its raw plain matrix $W$ is symmetric, passes every test, satisfies $Wr=u$, and its key corner is $\chi$. The empty alpha sector has zero stack and zero records. In addition, whenever $W$ is heavy it satisfies the actual minor ties. The preceding polynomial comparisons prove the raw assertions. For the tie assertion, the independent-pivot estimate in Bsearch bounds the guessing probability of any matrix of rank at least two by $g^{-2}<\mu_{\rm tr}<\theta$. Thus heaviness implies that all two-by-two minors vanish.

The tie assertion in this view concerns heavy identities. Light raw stacks may lack the ties and use the raw affine fibers in the light-charge estimate of Ncmp. The monitor's good-mark test requires an identity and a nonzero heavy stack, so the revised view makes every good mark usable. The classification and sketch guarantees apply there, and the reduction's recovery uses the raw coefficient identities proved here. The remaining view clauses apply to the raw expressions and matrices. The locus part below applies to every raw identity, and the degree argument above bounds coincidence at every nonidentity. These are the only uses of the passing and tie clause in the charged-mark, record, extractor and reduction arguments.

Under replacement $r\mapsto r'$ the dependence in the entire expression changes by $\gamma y^\top W(r'-r)$: unmatched first-right contributions canceled identically above and all other inputs are independent of $r$. Therefore an identity at fixed $r$ holds throughout the fiber $Wr'=Wr$. Conversely at any identity $Wr=u$, for the same fixed coefficients and thus the same $u$. If $W=0$ then $\chi=0$ and the equality holds formally for every $r'$. If equality is formal for all $r$, the relation $Wr=u$ for every $r$ gives $W=0$ and $\chi=0$. Pairing any source expression difference with the other generator gives a stack of zero, so the same reasoning gives the formally distinct source coincidence bound. These are the view clauses used by the mark ledger and extractor.

At an identity the derivative with respect to $r$ is $\gamma W^\top y$. Compute it by projecting the G1 leaves to their first left factors, by setting $\Omega_{12}=\Omega_{22}=0$ and taking degree one in $\pi$. Only first right leaves have derivatives, $s e_j$. This projection is linear and respects formal source equality. Pairing a formally zero G2 difference with a first left entry gives zero stack, which also makes its derivative records equal. Matching proves that this projected derivative is the true stack gradient on a good expression. A linear functional nonzero on the row space yields, after dividing by $\pi$, a nonzero polynomial $s$ times a nonzero linear form in $y$, of degree two. Thus recovery at independent valid points spans the rank-one row space except with at most the protected coincidence allowance. The alpha sector has zero records. The private recovery and generic simulation use the explicit cost bound below.

The running time with the revised exponent lists has the bound
\[
 t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT},\qquad
 C_R=8I+3L+2C_{\rm post}+C_{\rm set}+C_{\rm desc},
\]
with $I$ for computing the initial exponents at one point, $C_{\rm post}$ for processing one tried expression, $C_{\rm set}$ for fixed transcript initialization, and $C_{\rm desc}$ for the description. Here $I,C_{\rm post},C_{\rm set},C_{\rm desc}$ are the costs for the revised exponent lists, and $C_R=O((N_\star+n)D+\mu)$. We give the dependence on the form indices explicitly.

The per-call bound can be checked by the following implementation in the reduction's unit-operation model. Keep per group a table of assigned exponents indexed both by label and by field value, and a label table status for excluded strings. Both allocated and excluded strings are keys of the same label table, so unused-string sampling excludes both. A label record includes its value at the independent test point and a reference to its first expression node, if any. The reference or zero record is kept on repeated assignments. For an unclassified operand in an addition, scalar product or pairing, keep counters of the remaining exponents and unclassified strings in its group. Draw an integer uniformly below the latter count and compare it to the former count to decide membership. If it is a label, sample a uniformly unused exponent. Insert the relevant forward and reverse entries and update the counts. A rejection only writes its status and updates the unclassified-string count. This gives at most eight operations per unclassified operand: one status lookup, one integer sample and comparison, one exponent sample, two insertions and two counter updates. The conditional laws follow from a uniform injection after the already assigned and excluded labels have been fixed. Record-less labels in answered calls use the common zero expression, at most two further record writes per call.

For a result, allow at most 24 main operations. This includes two lookups of operands and up to three arithmetic operations each at the true and private test points. A result-label lookup, a fresh unused string sample when needed, and the two table insertions use at most four more. Updating both counts uses two. Allow six writes for an expression node (operation tag, operand references, scalar operands if needed, and result reference). The remaining four cover the private-value comparison, recording the first differing target pair, advancing the expression-log index, and checking or recording eligibility for name calls. A name call uses the same routine for negation, and then returns the two labels, with at most two label writes. It is rejected if the input's eligibility flag is absent. Repeated name calls return the already assigned opposite exponent label. An insertion at a known exponent leaves the old reverse entry in place and the private comparison uses its stored record.

There are at most six recovery passes. In each pass, the forward evaluation at each point takes at most three arithmetic operations per logged gate. The private test point above uses the full exponents. At recovery points, the projected first-left values and the single-sector first-right derivative leaves are prepared before the call loop as described above. Only the right operand of a pairing can contribute a derivative in $r$, as every G1 value is independent of $r$. For each of the at most two trial expressions, traverse the resulting straight-line expression log backwards. A sum or scalar multiplication adds the adjoint times the corresponding scalar derivative to the adjoint of each predecessor. A pairing uses the evaluated first operand as its derivative with respect to the second. For a predecessor that is an input leaf, skip it if its derivative is zero in the current sector. Otherwise it is a first right coordinate with derivative equal to one prepared field scalar times the coordinate vector for its index $j$; directly accumulate the adjoint contribution times this scalar in coordinate $j$ of the gradient. This is at most three field operations for each of two precursors: a product by the gate derivative, an additional product for a leaf, and an accumulation. A non-leaf involves just the first product and accumulation. The references in the stored log give direct accesses to indexed registers, and each field operation computes its result in its destination register. Neither uses a label-table lookup. Initialize all node adjoint registers to zero before each reverse pass, using one field write per node and pass, then set the starting adjoints for the trial. These updates compute the derivatives by the chain rule in reverse order. Each recovery point therefore costs at most $3+2(6+1)=17$ operations per call for both expression trials. Initializing the output vectors and the at most two starting adjoints per trial is fixed postprocessing. Including six passes, the call bound is at most $24+2\cdot 8+2+2+6\cdot17=146\le148$. A fresh key-oracle answer takes one lookup, sample and insertion. A fresh seed-oracle answer replaces its one sample by $d_R$ coordinate samples. This gives $(d_R+5)Q_H$ when each oracle has at most $Q_H$ queries.

Only fixed inputs and setup change. The public dense matrices and fixed division data take $O(n^2)$ field elements of description. Applying the dense table maps at each private point takes $O(n^2)$ operations, within $O(nD)$. Computing the initial exponents at each of at most eight points evaluates $O(N_\star)$ degree-below-$D$ QAP polynomials, advances powers through lengths $O(D+n)$, and forms the $O(nD)$ scalars in the split QAP group arrays. Source factor entries take $O(nN_\star)$ further operations. For postprocessing, apply the full form map to at most three vectors per sector by naive ring multiplication and solve a fixed-width linear system. The same $O(nD+nN_\star)$ bound covers that optional postprocessing. Initialization queries and stores the same ring entries and creates the group label records with at most $O((N_\star+n)D+\mu)$ operations, including masking. The fixed instance QAP polynomials and form indices fit the same size as advice in the protected cost model. Hence $C_R=O((N_\star+n)D+\mu)$. The reduction executes the described recovery passes and at most one LIFT per trial. With $T_{\rm LIFT}$ as stated in Targets, the bound includes these two possible lifts. This establishes the bound above and the stated $t+O(Q+d_R Q_H+\mu)+\operatorname{poly}(D,\log q)$ specialization.

For the copies-and-ties background list, C7 and n1 give encryption, decryption and the empty mask identity, and Targets gives correctness and the counted algorithms. The honest outer-square calculation proves the actual ties. Usability is passing plus those ties, while the form kernel and short-multiple statement do not involve ties. Generic expressions and the degree bound use the raw factors above. The amended view and classification are proved in this section. The reduction and its time bound use the raw gradients and the usability guarantee for good heavy marks, as in Targets, and do not evaluate a determinant. For the forms and weights background, the same view and classification arguments apply to the repacked form data of C6 and ell.


## Amendment P1

Require $\Delta\le D$, $J=\lceil(D-1)/\Delta\rceil+\lceil\nu n_{\mathsf c}/\Delta\rceil$, $J'=1$, $\nu\mid\Delta$, and $n\le D$. These are $J_Q$ quotient chunks of length $\Delta$ spanning $[0,D-1)$, and $J_R$ remainder chunks spanning $[0,\nu n_{\mathsf c})$. The quotient right multiplier has degree $D$; the remainder right multiplier has degree $D-\nu n_{\mathsf c}$. A complete allowed interval therefore produces terms of degrees at most $2D-2$ and $D-1$, respectively, when truncated at the supported coefficient lengths. The formal comparison permits every padded position. The ceiling definition gives $(J_Q-1)\Delta<D-1$. This bound on the integer highest quotient shift is at most $D-2$, so its right source polynomial part has degree at most $2D-2$. Likewise the highest remainder shift satisfies $(J_R-1)\Delta<\nu n_{\mathsf c}$, so its right source polynomial part has degree below $D$. The bounds in C7 apply before imposing any honest coefficient restrictions. All shifts are multiples of $\nu$.

## Amendment n1

The exact transmitted G1 count is
\[
 n_1=2(N+4)+\lceil(D-1)/\nu\rceil+1+\Delta-\Delta/\nu+5 .
\]
Use the two left factor arrays of C7. Set
\[
 I_0=\{0\le a<D-1:\nu\mid a\},\qquad
 I_1=\{0\le a<\Delta:\nu\nmid a\}.
\]
Publish $P_a^0=[\zeta_0\tau^a]_1$ for $a\in I_0\cup\{1\}$ and $P_a^1=[\zeta_1\tau^a]_1$ for $a\in I_1$. Index one is solely for the fallback. There are $S_0+1$ sparse entries and $\Delta-\Delta/\nu$ non-sparse entries. With $J_Q=\lceil(D-1)/\Delta\rceil$ and $J_R=\lceil\nu n_{\mathsf c}/\Delta\rceil$, send the single sparse base and the two regular families
\[
 B^0=[\gamma Z_*(\tau)/\zeta_0]_2,quad
 B_j^Q=[\gamma Z_*(\tau)\tau^{j\Delta}/\zeta_1]_2\ (0\le j<J_Q),\quad
 B_j^R=[\gamma Z_0(\tau)\tau^{j\Delta}/\zeta_1]_2\ (0\le j<J_R).
\]
The factor arrays and the search base are those of C7. The five extra sparse entries below complete the G1 list. Apply any required G2 parity padding using the generator with scalar one. The transmitted target element, seed and message are as in C7. Each group slot uses one fixed-base generator multiplication. The published polynomials, shared scalar factors and the exact arithmetic guard are proved in C7.

### Common tag direction from the power arrays

Write $d_1',d_2',d_3'$ for the three tag Booleanity points, $L_1,L_2,L_3$ for their QAP Lagrange polynomials, and $A_i,B_i$ for the coordinate polynomials of tag $i$. The new key evaluation gives
\[
 A_i=B_i=L_i+c_*L_\rho \quad(i=1,2),\qquad A_3=B_3=L_3 .
\]
For an ordinary coordinate $j=0,\ldots,N$ let $S_j=A_j^{\rm o}+B_j^{\rm o}$. Define the three-root factor and common direction polynomials by
\[
 U=(X-d_1')(X-d_2')(X-\rho),\qquad
 G_j=\frac{S_j+\mathbf1_{j=0}(L_1+L_2+c_*L_\rho)}{U}.
\]
At both tag points in $U$, the sum of the ordinary A and B vectors is $-e_0$; at $\rho$ this sum is $-c_*e_0$. Thus each $G_j$ is a polynomial of degree at most $D-4$. Also $U A_i$ is a multiple of $Z_*$ for $i=1,2$: outside $U$'s three roots the Lagrange polynomial $A_i$ vanishes at every QAP point. It has degree at most $D+2$.

Define five fixed polynomials
\[
 F_i=-\frac{A_i L_{3-i}}{Z_*}\quad(i=1,2),\qquad
 F_{i,i'}=\frac{2A_i A_{i'}-\mathbf1_{\{i,i'\}=\{1,2\}}L_\rho}{Z_*}\quad(i<i').
\]
The first products vanish on all QAP points because $A_i$ is supported at its tag point and $\rho$ and $L_{3-i}$ is supported at the other tag point. Among distinct tags the two supports intersect only for tags one and two at $\rho$, where $2c_*^2=1$ subtracts the displayed $L_\rho$ value exactly. Thus all five divisions by $Z_*$ are exact. The numerators have degree at most $2D-2$, so the quotients have degree at most $D-2$. Publish their five unshifted scaled evaluations as specified below.

As before all full combinations use the same third tag $t$. Let $v_0=(w,0,0,t)$ and $v=(w,b_1,b_2,t)$, and let $d_v=b_1b_2$. They have the same allowed remainder $R_w$. Put $G_w=\sum_{j=0}^Nw_jG_j$ and
\[
 F_v=b_1F_1+b_2F_2+b_1b_2F_{1,2}+tb_1F_{1,3}+tb_2F_{2,3}.
\]
For either $i=1,2$, the part of $P_v-P_{v_0}$ linear in $b_i$ excluding mixed terms is $A_i(S_w+A_i)$, where $S_w=\sum_jw_jS_j$; this uses $b_i^2=b_i$. By the definition of $G_w$ and $w_0=1$,
\[
 A_i(S_w+A_i)=U A_i G_w-A_i L_{3-i}.
\]
The mixed terms are the three products already handled in the $F_{i,i'}$, including the subtraction of $d_vL_\rho$. Hence the exact polynomial identity is
\[
 P_v-P_{v_0}-d_vL_\rho=U(b_1A_1+b_2A_2)G_w+Z_*F_v.
\]



For each $i=1,2$ compute $Q_i=(UA_i/Z_*)G_w$, of degree at most $D-2$. Write $Q_i^0,Q_i^1$ for its parts on multiples and nonmultiples of $\nu$. Form $D_i^0=[\zeta_0 Q_i^0(\tau)]_1$ by the sparse MSM and, for each quotient chunk, form
\[
 D^1_{i,j}=\sum_{\substack{a\in I_1\\j\Delta+a<D-1}}[X^{j\Delta+a}]Q_i^1\,P_a^1.
\]
Publish the five fixed entries $[\zeta_0 F(\tau)]_1$, one for each $F$ defined above. Pair $D_i^0$ with $B^0$ and each $D^1_{i,j}$ with $B_j^Q$. Their sum is the single target-group element $R_i=[\gamma Z_* Q_i(\tau)]_T$, computed once for each needed direction. For any variant form the left sum of the fixed entries for $F_v$ and pair once with $B^0$, obtaining $[\gamma Z_* F_v(\tau)]_T$. The polynomial identity above and bilinearity show
\[
 [\gamma(P_v-P_{v_0}-d_vL_\rho)(\tau)]_T
   = [\gamma Z_*F_v(\tau)]_T + b_1R_1+b_2 R_2 .
\]
Here each bit selects or omits an already computed target element. The right weights are constant across variants, so there is no need to repeat either direction's pairings.

### A single combination at any tag

Put $U_*=(D-1)+\nu n_{\mathsf c}$. The variant $v_0=(w,0,0,t)$ has key corner zero, so by D its exact quotient by $Z_0$ is $G_{\rm base}=P_{v_0}/Z_0=Z_{\mathcal K}h+R_w$, where $R_w$ has degree below $\nu n_{\mathsf c}$ and only nonzero residues modulo $\nu$. Divide the separate residue lists of $G_{\rm base}$ by $Z_{\mathcal K}$, which is a polynomial in $X^\nu$. Write $h=h^0+h^1$ on the zero and nonzero residues. Use one sparse MSM of $h^0$, quotient chunk MSMs of $h^1$, and remainder chunk MSMs of $R_w$. Pair their operands with $B^0$, the $B_j^Q$, and the $B_j^R$, respectively. Their sum is the shared baseline $[\gamma(Z_* h+Z_0R_w)(\tau)]_T=[\gamma P_{v_0}(\tau)]_T$. Compute it once on the selected path, and reuse it with the two shared directions and the one per-variant pairing for $F_v$. These corrections give $[\gamma(P_v-d_v L_\rho)(\tau)]_T$. Subtract these amounts from the two factor pairings of C7 to get
\[
 \Lambda_v=[d_v\kappa+r(v)\psi_v]_T,\qquad
 \psi_v=\gamma y(v),\quad \Psi_v=[\psi_v]_T.
\]
The first-left witness sum paired with $[s]_2$ obtains $\Psi_v$ without building any correction or the second factor pair. There is no weighting operation on the right operands.

For the formal view, the two $\zeta$ scales cancel only inside their respective matching products in the specified degree class. Sparse products are multiples of $Z_*$, including those using the entry at index one or a fixed tag entry. Non-sparse quotient products are also multiples of $Z_*$. A non-sparse remainder product has the form $Z_0P$ with only nonzero residues in $P$ because the shift is a multiple of $\nu$. Monic division of each such list by $Z_{\mathcal K}$ preserves residues. Absorb the quotient using $Z_0 Z_{\mathcal K}=Z_*$ and keep a remainder below degree $\nu n_{\mathsf c}$. These are exactly the correction polynomial types in the C7 comparison. The degree of the actual combined quotient in an identity follows there from its constant coefficient. This algebra works for every admissible point placement. For a placement outside the designated subgroup one obtains the same polynomials by interpolation and exact division; power-of-two convolution blocks and reciprocal doubling compute these with $O(D\log D)$ field multiplications in the bounded root-support model.

### Finite work of the scalar baseline

For the scored subgroup placement put $M=2^{22}$, $L=2M$, and choose a public scalar $c$ of order $2L$. Then $c\mathcal H_L$ and $\mathcal H_M$ are disjoint. The public system representation can include the fixed interpolation scalars and tables used below. They depend only on the selected points and field and are determined when the system is encoded. They add no group element or field value to the ciphertext.

For the ordinary polynomials $F=A_{(w,0,0,0)},B_{(w,0,0,0)}$, partial fractions give
\[
 F(X)=\frac{Z_*(X)}{X^M-1}
      \sum_{j=0}^{M-1} X^j\sum_{p\in\mathcal P}\frac{F(p)p^{-1-j}}{Z_*'(p)} .
\]
Indeed the partial fraction identity for $F/Z_*$ holds by evaluation at all QAP points, and multiplying each term by $X^M-1$ gives the geometric sum because $p^M=1$. Encode each public point coefficient with its fixed factor $1/Z_*'(p)$. After additions selected by the witness bits, multiply the aggregate value for each point by its fixed $1/p$ to obtain the exact transform input weight from the displayed identity. Both arrays take at most $2D<8$ million multiplications for this normalization. Encryption uses the same encoding and the cofactor product proved in C7.

For each polynomial use one length-$M$ transform for the coefficient array and one on each of the two cosets of $\mathcal H_M$ in $c\mathcal H_L$. Coefficient scaling costs at most $4M$ multiplications across both polynomials. Before adding the third tag, compute $G_w(x)$ on $c\mathcal H_M$: multiply the sum of the two numerators by $Z_*(x)/((x^M-1)U(x))$ and add the public correction $(L_1(x)+L_2(x)+c_*L_\rho(x))/U(x)$. Apply an inverse transform to the $M$ values and undo the shift. This takes $T(M)+3M$ products including inverse normalization. Each fixed quadratic $UA_i/Z_*$ has at most three coefficients, and $\deg G_w\le D-4$, so multiplying by both quadratics takes at most $6(D-3)$ products. The complete direction budget is $77\,667\,419$.

When $t=1$, add the precomputed numerator entries for tag three at each shifted point. Their values come from $F_{\rm tag,3}(x)(x^M-1)/Z_*(x)$ for $F=A,B$; no decryption multiplication is needed for adding a bit-selected fixed entry. At each shifted point multiply the two numerators and the fixed factor $Z_*^2/(LZ_0(X^M-1)^2)$. Apply the unnormalized inverse transform of length $L$ and undo the coset shift on the first $U_*$ coefficients. The degree is below $U_*<L$, so the recovered coefficients of $G_{\rm base}$ are exact. With $T(B)=B\log_2(B)/2-(B-1)$ nonunit radix-two twiddles at length $B$, this costs at most $2D+6T(M)+4M+2L+T(L)+U_*=388\,329\,020$, including input normalization.

In each residue modulo $\nu$, reverse the coefficient list of $G_{\rm base}$ at its padded upper degree, and convolve with the precomputed inverse of the reversed monic $Z_{\mathcal K}(X)$ viewed in the variable $X^\nu$. The first at most $S_0=1884$ coefficients, reversed back, give the quotient; this follows by comparing the highest terms in the division identity. Compute the remainder by subtracting the quotient times the fixed monic divisor. Reciprocal and divisor spectra both fit length 4096: the first product has length at most $2\cdot1884-1$ after truncating the reversed dividend, and the second at most $1884+1692$. Each fixed-kernel product needs a forward transform, an inverse transform, at most 4096 pointwise multiplications and at most 4096 inverse scalings. The total division charge is $2\nu(2T(4096)+8192)=201\,334\,784$. Public scalar tables depend on the setup points, have length $O(D)$ for the QAP transforms and add no ciphertext slots.

The three QAP costs above sum to $388329020+77667419+201334784=667331223$. No form weights and no mask products are needed in this mode. Denominator work for the rare fallback uses at most one field inverse by binary powering and two products, below the 1018-product allowance. All other scalar selections use additions, signs, or copies. Thus the scalar total is below $667331223+1018<632000000+m$ by the checked $m\ge36000000$. Fixed public coefficients and spectra depend only on the selected points and fixed field. The source sums, MSM lengths and pairings are counted in their amendments, and the bounded log work is in search_spread.

### Tag choice and key recovery

For any external witness $w$ and $t\in\{0,1\}$, set $a_t=(w,1,0,t)$, $b_t=(w,0,1,t)$, $c_t=(w,0,0,t)$, and $v^{(t)}=(w,1,1,t)$, all with homogeneous coordinate one. The three ordinary corners have zero key corner and $a_t+b_t-c_t=v^{(t)}$ as integer vectors. The target has key corner one.

First test $\Psi_{v^{(0)}}$ and directly normalize with $\Lambda_{v^{(0)}}$ if it is zero. If all three primary zero-corner bases are nonzero, search on that triple. Otherwise test the secondary target base and normalize directly with its full combination if zero. If it is nonzero and all three secondary zero-corner bases are nonzero, search on that triple, and in the remaining case use the exact evaluation-point fallback. There are at most eight base tests and four full combinations. All full combinations use the same third tag. These tests depend on $y$ and the scalar scales and are independent of the search coordinates. As the key weight is one, direct normalization returns $\Lambda_v=[\kappa]_T$ whenever the target base is zero.

For the selected triple, use $v_0'=c,v_1'=a,v_2'=b$ and let $c_0,c_1,c_2$ denote the rounded centers of the anchor and differences. Before starting line [full-search], form
\[
 Q_0=\Lambda_c-c_0\Psi_c,\qquad
 Q_1=\Lambda_a-(c_0+c_1)\Psi_a,\qquad
 Q_2=\Lambda_b-(c_0+c_2)\Psi_b .
\]
The line solves $Q_0=t_0\Psi_c$, then solves $Q_1-t_0\Psi_a=t_1\Psi_a$ and $Q_2-t_0\Psi_b=t_2\Psi_b$. The two multiplications by the already recovered $t_0$ use signed binary arithmetic on $|t_0|$, with sign handled by the fixed Frobenius inversion. These are the only group products that translate targets within the search. The output is the three centered logarithms in the record below. The later key computation forms $r(v_*)=c_0+c_1+c_2+t_0+t_1+t_2$, subtracts $r(v_*)\Psi_{v_*}$. This gives $[\kappa]_T$. One key-oracle query unmasks the message. At most eight $\Psi$ values and four full $\Lambda$ values are needed, and the triple choice is independent of the search vector.

### Exact fallback when no ordinary triple is available

This fallback runs if neither triple has all nonzero bases and both target bases are nonzero. The sparse G1 list contains $P_0^0$ and $P_1^0$ by n1. Before entering the unified search line, pair each one with the published sparse operand $B^0$. The results are
\[
 E_0=[\gamma Z_*(\tau)]_T,\qquad
 E_1=[\gamma Z_*(\tau)\tau/c_{\rm q}]_T ,
\]
where $c_{\rm q}=1$ for unscaled powers. The exponent of $E_0$ is nonzero because the key scale is nonzero and $\tau$ is outside the QAP points. The public polynomials satisfy $Z_*=(X-\rho)Z$ and $L_\rho=Z/Z(\rho)$. The fallback computes the unique discrete logarithm $j\in\{0,\ldots,q-1\}$ with $jE_0=E_1$, by the following direct-key procedure. At stage $h\ge0$, let $w=2^h$. Tabulate $iE_0$ for $0\le i<w$, starting at the identity. Beginning at $E_1$, check the $w$ giant residuals obtained by successive steps of $-wE_0$. A match at giant index $k$ and baby index $i$ gives $j=kw+i$. Accept only $j<q$. Each stage thus covers all nonnegative integers below $w^2$ that lie in the index range, and distinct accepted indices cannot have equal group value. The first stage with $w^2>j$ is sufficient. For the stride, invert $E_0$ by the fixed Frobenius map of Amendment search_spread once, then double $h$ times per stage. Equality of polynomial-basis target elements suffices for lookups. After finding $j$, compute
\[
 K=\frac{1}{(c_{\rm q}j-\rho)Z(\rho)} E_0
\]
and use its key-oracle value to recover the message. Because $E_0\ne0$, its order is $q$ and $j$ is exactly $\tau/c_{\rm q}$ in the field. The denominator is nonzero and $K=[\kappa]_T$, including when $j=0$. The traversal is the evaluation-point mode of line [full-search]. It returns the index as the fourth component, and the arithmetic after the line computes the displayed key group element.

The fallback uses two pairings of operands already present in the ciphertext. It publishes no new value. In the generic security experiment these pairings remain ordinary formal expressions of the same exponents analyzed in C7. The proof of extraction treats every adversarial sequence of calls within the stipulated adversary budget. That quantifier is independent of the cost of the honest evaluation-point traversal.

**One search line and its actual result.** The revised line [full-search] receives the selected mode and the corresponding group operands. On the ordinary mode for the chosen triple, the public centers $c_0,c_1,c_2$ are the rounded centers of the anchor and the two increments. The line returns
\[
 T=(r(c)-c_0,\ r(a)-r(c)-c_1,\ r(b)-r(c)-c_2,\ 0).
\]
On the direct-key mode, the same line instead traverses the evaluation-point logarithm search above and returns $T=(0,0,0,j)$. The index $j$ is the nonnegative solution in $[0,q-1]$ to the displayed group equation, and the other three coordinates are zero. The divisor for key normalization is applied afterward using this fourth returned component. On a bypass branch no logarithm is computed and $T=0$. The line also returns the signed component $t$ of largest magnitude with the smallest index breaking ties. This designated scalar result is an actual recovered logarithm, with $|t|=\|T\|_\infty$. The witness-sampler range $[-B,B]$ is used for the first three coordinates. The separate input-domain range $[0,q-1]$ for the fourth comes from the order of its nonzero base. The RMS and pointwise bounds below cover this entire record, including its fourth component. Reconstruction and group normalization follow the line on either path.

### Scope of the correction identity

The residue-preserving division in the single-combination proof provides precisely the allowed $Z_*h+Z_0R$ view for the hidden-basis argument. This includes arbitrary linear combinations in which the fixed tag entries are paired with the sparse right list. The sparse evaluation-point fallback and every direct or ordinary branch use only the stated inputs and pairings. The degree, view and correctness claims therefore use the same table, not auxiliary tag tables.

## Amendment n2

There are $2(N+4)$ right coordinates, one search base, one sparse correction base and $J=J_Q+J_R$ regular correction bases. Pad the list by the generator only if odd, giving
\[
 n_2=\left\lceil\frac{2(N+4)+J+2}{2}\right\rceil.
\]
There are exactly $2n_2$ transmitted G2 elements, with one fixed-base generator multiplication per element as in C7. The fixed target and seed overhead and the count in n1 yield the protected size formula.

## Amendment dec_sum_g1

The two left coordinate sums use at most $(N+1)/2$ additions each for the ordinary witness and unit coordinate. Across all base and full combinations the additional tag entries need at most 24 additions per array. At most twenty more source additions sum the fixed tag entries for four full combinations, at most five per variant. The directions and baseline are combined in the target group. Thus $2((N+1)/2+24)+76$ covers all of the left sums and sparse initialization.

## Amendment dec_sum_g2

The two right-coordinate sums use at most $(N+1)/2$ additions each before tags. At most four full combinations insert at most three tag coordinates per array each. This gives $2((N+1)/2+12)$.

## Amendment dec_msm_g1

The baseline sparse and non-sparse operands count all coefficient positions except the multiples of $\nu$ in the remainder. Hence their total length is at most $(D-1)+(\nu-1)n_{\mathsf c}$. Each of the two tag directions uses only a degree-at-most-$(D-2)$ quotient, partitioned between the sparse and regular chunks, for at most $D-1$ further positions per direction. The fixed tag entries and factor pairs use sums directly. Thus the total is at most $3(D-1)+(\nu-1)n_{\mathsf c}$.

## Amendment dec_msm_g2

The only cell weight is one, so every right correction operand is used directly. The two factor operands are ordinary witness sums counted in dec_sum_g2, and the unchanged search base is used directly. Padding is not used in decryption. The G2 MSM point count is zero.

## Amendment dec_pairings

First determine the branch with at most eight base tests of one pairing each. When a full combination is needed, the shared sparse, quotient and remainder baseline uses $J+1$ pairings, and each of the two tag directions uses at most $J_Q+1$. For each of at most four combinations, two factor pairings and one fixed-tag correction pairing suffice. This is at most
\[
 8+(J+1)+2(J_Q+1)+12=J+2\lceil(D-1)/\Delta\rceil+23 .
\]
The fallback adds two pairings to the base tests and does not compute the baseline. The C5 shape and $\Delta\ge4096$ give $J_Q\le942$, so the full bound is at most 3695 and fits the 4000-accumulation reserve of search_spread.

## Amendment search_spread

### Guessing probability for the centered sampler

This gives the amended stack definition and replaces Lemma 4.5 in full. On internal coordinates let $W$ be the vertical concatenation of the matrices of any stack. Its rank $d$ is the dimension of its row space. It passes when each matrix is symmetric and passes the internal Booleanity and constraint tests in D. For the centered sampler define $\operatorname{gp}(W)=\max_y\Pr[Wr=y]$; heavy means above $θ$ and light means at most $θ$.

For every stack, $\operatorname{gp}(W)\le g^{-d}$. To prove it, fix any target $y$. Pick $d$ independent pivot columns of $W$. After the nonpivot coordinates of $u$ are fixed, the equation $Wu=y$ specifies at most one full pivot tuple, since the pivot submatrix is injective. If the zero column vanishes, choose $d$ ordinary pivots and fix the other ordinary coordinates. Their specified tuple has probability at most $g^{-d}$ by independence. If the zero column is nonzero, choose a pivot set containing it by extending it to a column-space basis. Fix the ordinary nonpivots. The specified tuple requires $d-1$ independent ordinary box values, with probability at most $g^{-(d-1)}$. After fixing them, $u_0$ is uniform on $g$ distinct residues through the independent diamond, so its specified value has conditional probability at most $1/g$. Rank zero has probability one. Since $r=u$ in the scalar field, this proves the bound.

For the row space spanned by unit vectors at indices $I\subseteq\{1,\ldots,N_*\}$, a fiber is exactly an independent tuple $u_I$, of mass $g^{-|I|}$. Hence the bound is attained there.

For any $v$ in the row space of $W$, one has $v^\top=b^\top W$ for a row of coefficients $b^\top$. A maximizing joint fiber $Wr=y$ lies in the scalar fiber $v^\top r=b^\top y$. Hence $\operatorname{gp}(v^\top)\ge\operatorname{gp}(W)$.

For search write $r_i,r_\diamond$ for the box samples $u_i,u_\diamond$ of Bsearch.

Let $σ^+=g\sqrt{(N_o+7)/48}$, $R_0=σ^++3/2$, and $M_1=g/4+1/2$.
The amended spread is
\[
 \max\left\{ R_0,\ R_T,\ 
   (\frac{20}{37}((10001/10000)((33027/20000)\sqrt{σ^+}+(47/18+1/5000000)\sqrt{g/2})+900000))^2\right\},
 \ R_T=\sqrt{(\sigma^++3/2)^2+(g+1)^2/3300+9} .
\]
The cost uses the one-phase concurrent-anchor bound below and $M_1$ bounds an increment in the first triple. Branch choice is independent of the search vector. The terms $R_0,R_T$ bound the RMS of the recombined centered integer and the search record.

The scalar search result is the actual signed largest component of the four-component record of n1. On either ordinary branch, the two increment logs each equal a centered tag coordinate up to rounding of size at most $1/2$, since $a_t-c_t$ and $b_t-c_t$ are the first two tag units. Put $L=\max(|t_1|,|t_2|)$ for their actual maximum. The anchor $X$ satisfies $\mathbb E X^2\le(\sigma^++3/2)^2$ by Bsearch and branch independence.

Condition on the selector, all three tags and the diamond. The remaining anchor randomness is a sign-weighted sum of $N$ independent width-$g$ integer boxes, followed by division by two and rounding in the displayed ceiling formula for $X$ in the local bound below. That inversion argument applies with $N$ factors rather than $N+3$. In detail, its standard deviation is $s=\sqrt{N(g^2-1)/12}$. With $N=391693$ and $g\ge2^{49}$, squaring shows $180<s/g<182$ and $s>(99/50)\sigma^+$. The same cosine comparison on $[0,300]$ has equal variances $1/N$, and the two sine ratio bounds on $[300,1000]$ and $[1000,\pi s]$ use only $180<s/g<182$. Integrating gives error in $s$ times the integer atom mass at most
\[
 \frac{1}{\pi}\left(\frac{12\sqrt\pi}{8N}+700(99/100)^N
 +\frac{1000(3/5)^N}{N-1}+\frac{e^{-45000}}{300}\right)<\frac1{10000}.
\]
For the last bound, the first term after division by $\pi$ is below $3/(2N)<1/200000$. For the geometric terms $(99/100)^{100}<1/2$ and $(3/5)^2<1/2$ imply each is below $1/200000$ at this $N$, and the exponential term is smaller still. At most two adjacent integers in the ordinary sum map to any anchor value. Since $1/\sqrt{2\pi}+1/10000<2/5$ by the same rational bounds on $\pi$ below, the conditional anchor atom is below $40/(99\sigma^+)$.

For any fixed realized tags, the excess of the maximum's square over the anchor square is $(L^2-X^2)_+$. The function $(L^2-t^2)_+$ on $t\ge0$ is decreasing, so its values at positive integers are bounded by integrals over the preceding unit intervals. Including the negative integers and zero bounds the sum over all integers by $L^2+2\int_0^L(L^2-t^2)dt=L^2+4L^3/3$. The conditional atom estimate therefore makes the expected excess at most $40/(99\sigma^+)$ times the expectation of $L^2+4L^3/3$.

For tag $i$, add an independent continuous uniform jitter in $[-1/2,1/2]$ to its exactly centered integer box draw. The resulting $U_i$ is uniform on $[-g/2,g/2]$ since the width-one intervals tile it. The $U_i$ are independent since the tags and jitters are independent, also conditional on the selector. The jitter and the at-most-half rounding error give $L\le M+1$, where $M=\max(|U_1|,|U_2|)$. For $0\le x\le g/2$ its distribution function is $(2x/g)^2$, so integration of the density $8x/g^2$ yields $\mathbb E M^j=2(g/2)^j/(j+2)$ for $j=1,2,3$. Expanding gives
\[
 \mathbb E[(M+1)^2+4(M+1)^3/3]
 =g^3/15+5g^2/8+2g+7/3.
\]
Using $\sigma^+>90g$, the excess divided by $g^2$ is bounded by
\[
 \frac{40}{8910}\left(\frac1{15}+\frac5{8g}+\frac2{g^2}+\frac7{3g^3}\right)<\frac1{3300}.
\]
Indeed $g\ge2^{49}>10000$, so the sum of the last three terms is below $1/10000$, and $(40/8910)(1/15+1/10000)<1/3300$ by cross multiplication. The excess is thus below $(g+1)^2/3300$. Only the fallback gives a nonzero fourth component. It occurs with probability at most $9/q^2$ by Targets, and its squared contribution is below $9$ because its index is below $q$. The direct-normalization bypass has record zero. This proves the stated $R_T$ ceiling for the actual scalar result. The recombined centered integer and the deterministic range for ordinary logs retain their bounds from Bsearch.

### Expected absolute anchor

Before the rounding error of at most $3/2$ in I5, the center removes the mean, leaving the sum of independent symmetric variables
\[
 S=X_\diamond+\sum_{i=1}^{N_o+3}(v_i-1/2)X_i ,
 \ X_i=r_i-(g+3)/2 .
\]
Its standard deviation is $σ_S=\sqrt{(g^2-1)(N_o+7)/48}>0$. Let $Y_i$ be its summands divided by $σ_S$, using one more index for the independent diamond term. Set $v_i'=\mathbb E Y_i^2$ and $v_{\max}=\max_i v_i'$. The ordinary summands have $v_i'=1/(N_o+7)$, the diamond summand has $v_i'=4/(N_o+7)$, and $\sum_i v_i'=1$. Each $|Y_i|^2\le3v_i'$ because the square of the largest deviation of an integer uniform sample of width $g$ is $(g-1)^2/4$ before scaling, and the variance is $(g^2-1)/12$. It follows that $\mathbb E Y_i^4\le3(v_i')^2$.

Write $\phi_i(t)=\mathbb E\cos(tY_i)$, $\psi_i(t)=\exp(-v_i't^2/2)$. For $0\le t\le300$ and $N_o\ge359994$, put $w_i=v_i't^2\le1$. Both $\phi_i(t)$ and $\psi_i(t)$ belong to $[1-w_i/2,1-w_i/2+w_i^2/8]$. For cosine the lower bound follows from $1-\cos x\le x^2/2$, and the upper bound follows from Taylor's theorem to degree three with fourth derivative at most one and the fourth-moment estimate above. For the exponential use Taylor's theorem with its second derivative at most one on the nonnegative half-axis for $\exp(-x)$. Both functions are nonnegative on this interval and at most $1-3w_i/8\le \exp(-w_i/3)$. Symmetry and independence make $\phi=\prod_i\phi_i$ the characteristic function of $S/σ_S$. The product $\psi=\prod_i\psi_i$ is the characteristic function of a standard normal. Telescoping the products, using one difference $|\phi_i-\psi_i|\le w_i^2/8$ and bounding each other factor by its exponential, yields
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

For the scored range $359994\le N_o\le479993$ and $g\ge10^{12}$, the cosine bound can be continued beyond frequency 300. Each of the $N_o+3$ ordinary summands has spacing $1/(2σ_S)$ after normalization, up to sign, with distribution symmetric about zero. The finite geometric sum yields its characteristic function
\[
 \frac{\sin(gu)}{g\sin u},\ u=\frac{t}{4σ_S}.
\]
Here $σ_S/g\le100$ by $N_o+7\le480000$. Also $σ_S\ge g$ since $g\ge2$ and $N_o+7\ge360000$. Thus $300\le t\le10^6$ gives $gu\ge3/4$ and $0<u<1/100$. The function $\sin v/v$ decreases from 1 on $[0,π]$: the derivative numerator $v\cos v-\sin v$ is zero at zero and has derivative $-v\sin v\le0$ there. For $v\geπ$, its absolute value is at most $1/π$. Taylor's bound on $\sin(3/4)/(3/4)$ and the lower bound $\sin u\ge u-u^3/6$ therefore give
\[
 \left|\frac{\sin(gu)}{g\sin u}\right|
 \le \frac{1-(3/4)^2/6+(3/4)^4/120}{1-(1/100)^2/6}<\frac{91}{100}.
\]
Both Taylor bounds follow from the alternating power series on the given fixed intervals. Since $(91/100)^8<1/2$ and $N_o+3\ge320$, the product of the ordinary factors is bounded in absolute value by $2^{-40}$ on this frequency interval. The diamond factor has absolute value at most one and the normal factor is also at most $2^{-40}$ for $t\ge300$. Thus the middle integral contributes less than $2^{-40}$ after its $2/π$ normalization. The tail above $10^6$ contributes at most $4/(π10^6)$.

For the numerical bounds below we use $π>314159/100000$. It follows from $π/4=4\arctan(1/5)-\arctan(1/239)$ by using the alternating series through $-x^7/7$ for the first arctangent and the upper bound $x$ for the second.
 
### Relative searches and fallback work

For a centered box of width $g$, summing the two arithmetic half-progressions bounds its absolute mean by $g/4$. Rounding gives $M_1=g/4+1/2$ for each first-triple increment. On the later triple each increment still comes from one centered tag coordinate, so its absolute mean is at most $M_1\le M_Δ=g/\sqrt6+1/2$. They occur with probability at most $9/q$ by Targets. For absolute mean bound $M$ use babies $iP$ for $0\le i<b=\lceil\sqrt M\rceil+1$ and test residuals about centers $j(2b-1)P$, alternating signs of $j$ in outward order. The radius-$b-1$ signed cells partition the integers. The two progression states advance with one update each and the stride needs one doubling and one addition after the babies. The count is at most $b+2|x|/(2b-1)+12$, including initialization and validation. Bounded representatives are unique since $2B+1<q$. Thus the two later increments contribute below $(9/q)8\sqrt{M_Δ}<1$ expected extra primary steps since $g+1<q$ and $M_Δ$ is above $15^2$ on the admitted shape.

The source sums, MSMs and pairings are charged in their count amendments. The complete six-product update, verification reserve and fixed work bound are proved below.

**Proposition 5.7(d).** The adaptive traversals below take $O(\sqrt{\|T\|_\infty}+1)$ on their actual log record, with $O(\sqrt g N_o^{1/4})$ expected group work. In direct-key fallback, for width $w=2^h$ two tables and the stride take at most $4w$ operations including setup. The geometric sum through $w^2>j=\|T\|_\infty$ is less than twice the last width, which is at most $2\sqrt{j+1}$. The cap including normalization is $16\sqrt q+600$ products. By Targets its probability is at most $135/q^2$, so $276(135/q^2)(16\sqrt q+600)<1$ expected multiplication beyond its two counted pairings. Its scalar denominator adds below one.

### Concurrent tables for the finite signed logs

For the first triple put $xP=Q$, $A=g/2$, $a=\sqrt A$, and $b=\lfloor a\rfloor$. The single centered tag gives a uniform interval of $g$ integers in $[-A,A]$ with second moment at most $g^2/12+1/4$. Condition only on the independent branch choice.

The baby entries are $iP$, $0\le i\le b+1$. The signed giant centers are $2bi$ and $-(2b+2)j$ for positive $i,j$, with zero used once. The giant entry at center $c$ is $Q-cP$. Visit zero, then alternate the positive and negative centers in outward order. Stop a direction when its next nearest-integer cell misses $[-g,g]$. Prepare the two distinct strides $(2b)P,-(2b+2)P$ using the two setup allowances. Each append uses one update. Alternate one baby and one giant until the baby list is complete and retain both tables during this part. Finish the longer list after the shorter one exhausts; discard the giant table once the baby list is full.

Use the same sign classes and recovery of the signed indices as in the fixed-width traversal. A baby and giant match gives $x=c\pm i$. The retained cells cover $[-g,g]$.

For either primary schedule, consider its deterministic insertion order continued without stopping on any match, with the same direction caps. Let $C_0(x)$ be the insertion count at which the selected nearest same-sign center and its absolute-residual baby have both arrived. All the ordinary expectations below bound $C_0$, which ignores earlier successful lookups. For a listed midpoint target, let $C_{\rm pair}(x)$ be the count when both specified giant entries have arrived. In the ranges claiming a saving this happens before the giant table is discarded. The actual number of primary insertions is at most $\min(C_0,C_{\rm pair})$ there and at most $C_0$ elsewhere. Interleaved auxiliary operations do not change the order of primary insertions, and auxiliary termination can only reduce their count. Thus the saving subtracted from $\mathbb E C_0$ is a lower bound on $(C_0-C_{\rm pair})_+$ for distinct target integers; it need not lower-bound the difference of two actual stopping rules.

For the ordinary primary triple, condition only on the selection of that branch and the coins used to compute the weights and test the bases. These tests use no search coordinate by n1, so the tag increment is uniform on its original interval of $g$ consecutive integers (the center is public for the fixed variant). The selected center and its ordinal are deterministic functions of the increment. The complete-cell expectation is taken conditional on membership in the cell under this uniform law. In particular it is taken before any table probes, projected matches, or adaptive termination. The insertion schedule continued without stopping is the same prefix schedule used by the actual implementation, so its per-target upper bound applies without conditioning on survival to any probe.

For $x\ge0$ select the nearest nonnegative center and for $x<0$ the nearest nonpositive one. Break midpoint ties consistently, so a complete cell has $2m$ integers with residuals $-m,\ldots,m-1$, where $m=b$ or $b+1$. Its giant ordinal $G$, starting at zero, satisfies $G\le |x|/b+2$. Let $I$ be the absolute residual. Put $D_b=b+2$. Before the baby list completes the ordinary hit uses at most $2\max(I,G)+2$ primary entries. If $G\ge D_b$, it uses at most $D_b+G+2$. On a complete cell with $G\le m$, averaging gives
\[
 2\mathbb E\max(I,G)=2G+2\sum_{v=G+1}^m\frac{2(m-v)+1}{2m}=m+G^2/m.
\]
Here $G$ is an integer ordinal with $0\le G\le m$, and the sum of its last $m-G$ odd integers in reverse order is $(m-G)^2$. An interior selected-center interval is the consecutive set of $2m$ residuals with ties assigned to realize $[-m,m-1]$. Choosing a sign truncates at most one cell on each side of zero, and the endpoints of the uniform interval truncate at most one cell on each side of that interval. The cell law and incomplete-cell mass bound therefore apply to the stopped implementation through the deterministic upper bound above.

For $G\le m\le D_b$ this is at most $D_b+G^2/D_b$ by monotonicity in the denominator variable. For $m<G<D_b$ use $2G\le D_b+G^2/D_b$, and for $G\ge D_b$ use $G\le G^2/D_b$. Thus the conditional bound is $D_b+G^2/D_b+2$. At most four cells are incomplete, at zero and the interval ends. On each the same bound overestimates the required conditional mean up to an added $2D_b$, by the pointwise counts. The expected addition is at most $2D_b\cdot4(2b+2)/g<17$.

For each $x$, use $D_b\ge a$, $D_b\le a+2$, $b\ge a-1$, $|x|\le a^2$ and $a\ge1000$. Then $G^2/D_b\le x^2/a^3+11$, by expanding $(|x|/b+2)^2/D_b$. The extra quadratic part is at most $a((a/(a-1))^2-1)<4$, the linear part is at most $4a/(a-1)<6$, and the constant part is below one. Combining with the incomplete cells, fixed entries and second moment gives at most $(4/3)a+64$ expected ordinary primary candidates. Here $a\ge2^{24}$ by $g\ge2^{49}$.

### Opposite signs in the retained giant table

At each giant append, probe the earlier giants by the same sign-class name used for baby hits. Store the center and sign. Their centers have span at most $2(B+2b+2)<2^{122}<q$, so signed group points cannot repeat at distinct centers. Opposite signs give $2Q=(c+c')P$, hence the integer midpoint of the two even centers. Check the bound $[-B,B]$ as for an ordinary match. At the identity either sign works. Table lookup needs no field products.

For odd $d\ge1$ and $j\ge1$, pair giant indices $(d+j,j)$ with opposite directions, and interchange them for the second target. The implied targets are $db-j$ and $-d(b+1)-j$. Write $d=2u+1$. The positive target lies between $2bu$ and $2b(u+1)$, below their midpoint by $j$, and has residual $b-j$ relative to the nearer one. The negative target lies between $-2(b+1)u$ and $-2(b+1)(u+1)$, below their midpoint by $j$, and has residual magnitude $b+1-j$ relative to the nearer one. Both calculations use $j<b/3$. The targets are distinct for the pairs below, since odd differences change a midpoint by at least $2b$ and offsets are less than $b/3$. When $S=(2b-4d-6j-6)_+>0$, both targets are in $(-g/2+1,g/2-1)$ and both progressions remain active until the late baby appears. Indeed $d+j<b/2$ and the traversals retain centers out to $g$. The uninterrupted alternating order cannot insert the designated baby before at least $2(b-j)-2$ updates, since neither giant direction truncates in this range. The latter of the designated giants occurs by zero-based ordinal $2(d+j)$, hence by $4(d+j)+4$ updates including the initial entries. These bound $C_0$ below and $C_{\rm pair}$ above. Thus it saves at least $S$ at each target. On the rectangle $[d-1,d+1)\times[j-1,j)$ the function $(2b-16-4u-6v)_+$ is at most $S$. The rectangles have area two and partition the nonnegative quadrant. Integrating first in $v$ then in $u$ gives $(2b-16)^3/144$. Divide by $g=2a^2$ to obtain at least $(a/36)(1-9/a)^3\ge(1/36-10^{-7})a$ since $a\ge2^{24}$. The increment bound is consequently $(47/36+10^{-7})a+128$.

### A local bound for anchor probabilities

Let $K=\sum_i(2v_i-1)r_i$ have mean $\mu_K$ and variance $s_K^2=(N+3)(g^2-1)/12$. Its centered summands are independent signed boxes. Thus $180<s_K/g<182$ and $(99/50)\sigma^+<s_K<2\sigma^+$. The anchor is $X=A_0-c_v+r_\diamond+\lceil K/2\rceil$. Given $r_\diamond$, both adjacent $K$ integers producing $X=x$ are within $2|x|+g+3$ of $\mu_K$ by the center formula.

Write $\phi_K$ for the characteristic function of $(K-\mu_K)/s_K$. Integrating each integer frequency over a full period gives
\[
 s_K\Pr(K=k)=\frac{1}{2\pi}\int_{-\pi s_K}^{\pi s_K}
 e^{-it(k-\mu_K)/s_K}\phi_K(t)\,dt .
\]
The normalized Gaussian density is the same integral over the real line with $e^{-t^2/2}$ in place of $\phi_K(t)$, by the Gaussian integral. Up to frequency 300 the same moment telescoping as above gives $|\phi_K(t)-e^{-t^2/2}|\le t^4 e^{-t^2/4}/(8(N+3))$, now with equal summand variances $1/(N+3)$. The integral of $t^4 e^{-t^2/4}$ on the positive axis is $12\sqrt\pi$ by integration by parts. For $300\le t\le1000$, put $u=t/(2s_K)$. Here $gu>4/5$ and $u<3/g$. The sine ratio has magnitude at most $99/100$: $|\sin(gu)/(gu)|<9/10$ by the decreasing sinc on $[4/5,\pi]$ and the bound $1/\pi$ thereafter, and $u/\sin u<11/10$ by Taylor's bound. For $1000\le t\le\pi s_K$, the ratio is at most $600/t$ by $\sin u\ge2u/\pi$ and $\pi s_K/g<600$.

There are $N+3$ factors of the sine ratio in $\phi_K$. Thus the absolute inversion error is at most
\[
 \frac1\pi\left(\frac{12\sqrt\pi}{8(N+3)}+
 700(99/100)^{N+3}+\frac{1000(3/5)^{N+3}}{N+2}+
 \frac{e^{-45000}}{300}\right)<1/10000 .
\]
Consequently each adjacent integer has mass at least $(199/500)(1-z^2/2)/s_K-1/(10000s_K)$ at standard displacement $z$, since $1/\sqrt{2\pi}>199/500$ and $e^{-z^2/2}\ge1-z^2/2$. Apply this conditionally and average over the diamond as below.

### One-phase concurrent traversal for the anchor

Put $A_*=131/100$, $a=\sqrt{A_*\sigma^+}$, and $b=\lceil a\rceil+1$. Use the same signed strides and baby indices $0,\ldots,b+1$ as for the increments. Retain the giant cells meeting $[-\lceil B/2\rceil,\lceil B/2\rceil]$, which contains the anchor by the deterministic sampler bound $(N+5)(g-1)/4+3/2$. The two lists fit the same uniqueness range as above. Write $r_s=43/40$, $U_s=1/r_s=40/43$, and $h(u)=\min(r_su,1)$ for $u\ge0$. Schedule baby $i$ at time $\min(i/b,1)/r_s$ and giant $j$ at time $j/b$, preferring babies on ties. Both extra baby indices are placed at $U_s$. Keep the giant table until the baby list ends, with both comparison types active before that point.

For a fixed anchor $X$ and its selected nearest same-sign center, let $I$ be the absolute residual and $J$ the giant ordinal. Put $x=\min(I/b,1)$, $u=J/b$, $v=\max(u,x/r_s)$ and $H(x,u)=h(v)+v$. Both planned entries are available by time $v$, giving primary count at most $bH(x,u)+18$, including floors and the extra babies. The function $H$ is increasing and 2-Lipschitz in its first argument, since on the nonconstant part it equals $(1+1/r_s)x$. Conditional on the selector coins and ordinary draws, the independent diamond gives a uniform interval of $g$ integers. On a complete selected-center cell its residual is uniform on $-m,\ldots,m-1$ for $m=b$ or $b+1$. Its absolute value is bounded in stochastic order by $mU+1$ for a uniform $U$ on $[0,1]$: the discrete absolute-value distribution at $y\in[0,m)$ is $(2\lfloor y\rfloor+1)/(2m)\ge\max(0,(y-1)/m)$. Thus $x$ is bounded in stochastic order by $\min(1,U+2/b)$, and the complete-cell count is at most $bf(u)+22$, where $f(u)=\int_0^1H(x,u)dx$.

This average is over the uninterrupted insertion schedule, before any stopping tests. The selector conditioning preserves uniformity. There are at most four incomplete cells under the cutoff, at zero and the two ends of the uniform interval, with total probability at most $4(2b+2)/g$. Before the baby table fills the whole count is at most $3b$ including endpoint indices (as $U_s<1$ and $b>2^{24}$). After fill the bound with $f(u)=1+u$ holds pointwise. The excess at the incomplete cells is therefore at most $24b(b+1)/g<3000$ since $a^2/g<121$, $b\le a+2$ and $g\ge2^{49}$.

The complete-cell expected count follows from the derivative of $f$. Up to $U_s$ the derivative of $f$ is $h(u)(1+r_s)$, by differentiating the integral at the boundary $x=h(u)$. The initial value is $\int_0^1(1+1/r_s)x\,dx=(1+1/r_s)/2$. Thus
\[
 f(u)=\begin{cases}
 (1+1/r_s)/2+r_s(1+r_s)u^2/2,&u\le U_s,\\
 1+u,&u\ge U_s .
 \end{cases}
\]
It is increasing and $(1+r_s)$-Lipschitz. The nearest-center bound $J\le |X|/b+2$ gives $bf(J/b)\le bf(|X|/a^2)+2(1+r_s)$ since $b\ge a$. The bound $f(u)\le2+u$ and $\mathbb E|X|\le\sigma^++3/2$ give $\mathbb E f(|X|/a^2)<3$. Replacing the exterior $b$ by $a$ costs at most six, and replacing $X$ by the centered sum $S$ costs less than one by $|X-S|\le3/2$ and the Lipschitz bound. All the additive allowances so far are below 4096.

For $Y=S/\sigma_S$, the cosine comparison in the expected-anchor proof gives
\[
 \frac2\pi\int_0^\infty\frac{|\phi_Y(t)-e^{-t^2/2}|}{t^2}dt<1/150000 .
\]
For any $v\ge0$ this bounds the difference of the expectations of $(|Y|-v)_+$ and $(|G|-v)_+$ for standard normal $G$, by the absolute-value integral applied to $(|x-v|+|x+v|)/2-v$. Monotonicity and $\sigma_S\le\sigma^+$ give $f(|S|/a^2)\le f(|Y|/A_*)$. Represent $f(u)-f(0)$ as $\int (u-v)_+d\mu_f(v)$, where $\mu_f$ is the increments of $f'$ including its jump at $U_s$ (its initial derivative is zero). The derivative rises from zero to $1+r_s$ and falls to one, giving total variation $1+2r_s$. Hence the replacement by $G$ adds at most $(1+2r_s)/(150000 A_*)$ to the expected value of $f$.

At $R=A_*U_s=262/215$, put $F(R)=\Pr(|G|\le R)$ and let $\varphi$ be the normal density. Integrating the polynomial and linear pieces, using $\mathbb E[G^2\mathbf1_{|G|\le R}]=F(R)-2R\varphi(R)$ and $\mathbb E[|G|\mathbf1_{|G|>R}]=2\varphi(R)$, gives
\[
 \mathbb E f(|G|/A_*)=1+\frac{3630743}{5903384}F(R)-\frac{15}{262}\varphi(R).
\]
For the finite bounds use $398941/10^6<\varphi(0)<398943/10^6$, from the rational bounds on $\pi$ in the expected-anchor argument and $\pi<314160/100000$. The latter follows from the Machin identity by using the positive ninth-power partial sum for $\arctan(1/5)$ and the cubic lower sum for $\arctan(1/239)$. The alternating sums at $R^2/2<1$ give
\[
 \frac{2\cdot398943}{10^6}\sum_{j=0}^{10}\frac{(-1)^j R^{2j+1}}{2^j j!(2j+1)}
 <\frac{777008}{10^6},\qquad
 \frac{398941}{10^6}\sum_{j=0}^{9}\frac{(-1)^j(R^2/2)^j}{j!}
 >\frac{189865}{10^6}.
\]
These finite comparisons follow by multiplying the displayed denominators. The first sum bounds $F(R)$ above and the second bounds $\varphi(R)$ below. Using $\sqrt{A_*}<1144553/10^6$ by squaring, the coefficient of $\sqrt{\sigma^+}$ before additional giant matches is at most
\[
 U_*'=\frac{1144553}{10^6}
 \left(1+\frac{3630743}{5903384}\frac{777008}{10^6}
 -\frac{15}{262}\frac{189865}{10^6}+\frac{1+2r_s}{150000 A_*}\right)
 =\frac{2478078687408061533}{1475846000000000000}.
\]

Use the distinct signed midpoint targets $db-j$ and $-d(b+1)-j$ for positive odd $d$ and positive $j$, with the paired giant indices described in the increment analysis. Set $v=(d+j)/b$, $w=j/b$, $A'=1+1/r_s=83/43$ and $C'=2(1+r_s)=83/20$. For the expected saving compare the planned ordinary hit count $C_0$ on the uninterrupted schedule and the paired arrival count $C_{\rm pair}$. The actual search stops by either verified hit. When $j<b/3$ the residual to the selected nearest same-sign center is at least $b-j$, so the ordinary hit has to wait for the baby at time at least $(1-w)/r_s$. By that time at least $b A'(1-w)-3$ primary operations have occurred when both lists stay live that far. The paired hit is present by giant ordinal $2(d+j)$ and hence within $b C'v+6$ primary operations if $2v<U_s$. Thus the saving is at least $(bF_*(v,w)-9)_+$ with
\[
 F_*(v,w)=(A'-C'v-A'w)_+ .
\]
When this lower bound is positive, $v< A'/C'=20/43$, and $w\le v$ gives $w<A'/(A'+C')=20/63<1/3$. The relevant giant entries remain within the retained cells because their centers have absolute value below $3b^2<396g<B/2$. Every giant before the required baby is among the first $b+1$ giant insertions, whose centers have magnitude at most $(2b+2)(b+1)<3b^2<B/2$. Thus both directions remain active that far. If the lower bound is zero it requires no pairing assertion. Different odd $d$ move each sign's midpoint by at least $2b$, and the given offsets less than $b/3$ make the positive sample values distinct and likewise the negative sample values.

For those target integers $|X|\le db+b$, the local bound on the adjacent $K$ values gives standard displacement at most $(4/3)(d/b)+1/100$. This uses $s_K>(99/50)\sigma^+$, $b^2<(1311/1000)\sigma^+$, and $2b+g+3<\sigma^+/60$, all valid at the checked $N$ and $g\ge2^{49}$ (in particular $\sigma^+/g>90$). Therefore each signed target has mass at least $\ell(d/b)/\sigma^+$ after averaging over the diamond, with
\[
 \ell(t)=\frac{199}{500}\left(1-\frac12((4/3)t+1/100)^2\right)-\frac1{10000}.
\]
On $0\le t\le20/43+2/b$ one has $(4/3)t+1/100<16/25$ since $b>2^{24}$. The expression for $\ell$ is therefore positive and below $2/5$, and its derivative has absolute value below $(2/5)(4/3)(16/25)<1/2$.

Use the area-two rectangles $[d-1,d+1)\times[j-1,j)$ indexed by positive odd $d$ and positive $j$. They partition the nonnegative quadrant. At $(x,y)$ in one of them write $v=(x+y)/b$, $w=y/b$. The discrete saving lower bound is at least $(bF_*(v,w)-20)_+$, since $2C'+A'+9<20$. The density factor is at least $\ell(v-w)-1/(2b)$. A rectangle meeting the positive support has $j<(20/63)b+1<b/3$ and $d+j<(20/43)b+2$, so the distinctness and bounded-center statements apply to its indexed samples. Multiplying the lower bounds gives at least $bF_*(v,w)\ell(v-w)-10$, from $F_*<2$ and $20\ell+F_*/2<10$, also when the lower bound is zero. The two signs cancel the area-two factor. With $dx\,dy=b^2dv\,dw$ and support area below $1/2$, the expected saving is at least $b^3(I_\ell-5/b)/\sigma^+$, where
\[
 I_\ell=\int_0^{20/43}\int_0^{\min(v,(A'-C'v)/A')}(A'-C'v-A'w)\ell(v-w)\,dw\,dv .
\]
For explicit arithmetic write the coefficients of $\ell$ as $(3978801/10000000,-199/37500,-398/1125)$ and $c_2$ for its quadratic coefficient. The inner integral at upper endpoint $L$ and $F=A'-C'v$ is
\[
 F(\ell(v)L-\ell'(v)L^2/2+c_2 L^3/3)
 -A'(\ell(v)L^2/2-\ell'(v)L^3/3+c_2 L^4/4).
\]
Use $L=v$ on $[0,20/63]$ and $L=F/A'$ on $[20/63,20/43]$. Integrating each polynomial term $a_i v^i$ by $a_i v^{i+1}/(i+1)$ gives respectively
\[
 \frac{321607618727723}{19203647107050000},\qquad
 \frac{6717702514080769}{3817060926350560875},
 \qquad I_\ell=\frac{5381300305603}{290769025050000}.
\]
Since $b\ge a>2^{24}$ and $\sqrt{A_*}>1144552/10^6$ by squaring, the saving coefficient on $\sqrt{\sigma^+}$ is at least $A_* (1144552/10^6)(I_\ell-5/2^{24})$. Subtracting this from $U_*'$ gives a coefficient strictly below $33027/20000$ by cross multiplication. Thus this schedule gives at most $(33027/20000)\sqrt{\sigma^+}+4096$ expected primary anchor candidates.

### Six-product candidate streams

In multiplicative notation let a stream consist of $X_j=X_0Z^j$ for a fixed stride $Z\ne1$. Form $C(T)=\prod_{r=0}^{11}(T-Z^{p^r})$, with $p$ the BN254 base prime. Its coefficients are in $\mathbb F_p$. Inversion permutes the roots because $p^6\equiv-1\bmod q$, so $C$ is reciprocal with leading and constant coefficients one. Both $Z$ and $Z^{-1}$ satisfy $C$, so the traces $X_j+X_j^{-1}$ satisfy its recurrence. In the fixed native power basis below, project a trace with coordinates $t_i$ to $\sum_{i=0}^{11}t_i a^i$ for private uniform 144-bit $a$. The scalar recurrence is
\[
 s_{j+12}=-s_j-c_6s_{j+6}-\sum_{i=1}^5c_i(s_{j+i}+s_{j+12-i}).
\]
It uses exactly six products per step. Retain each stream's twelve terms while other streams advance. In additive notation the strides are $P,-2bP,(2b+2)P$ for the concurrent traversals and $P,\pm(2b-1)P$ for fixed width. All stride coefficients are nonzero modulo $q$ from the bounded widths and $P\ne0$.

Retain all indices in each scalar bucket. For each baby–giant projected match test both bounded answers $c\pm i$ by actual exponentiation. When appending a giant before the baby table fills, test $(c+c')/2$ for each earlier distinct-center giant in its bucket, when the midpoint is integral and bounded. Equal traces are equivalent to equality up to inversion because each group element and its inverse are the roots of the quadratic with that trace and constant one. Two equal group elements from different centers would contradict their span below $q$. Thus a true trace match at distinct centers represents inversion and yields the midpoint. A false collision cannot change the returned answer. Interleave the adaptive traversal between individual comparison attempts.

The generic-group experiment uses the same schedule with exact inversion-class names and generic scalar-multiplication checks. The ciphertext retains its original 104-bit seed and 104-bit masked message, 13 bytes each, and its native target slot of 384 bytes. Independently of this ciphertext, at the start of decryption draw a uniform private 144-bit integer $a$ for the projection, by reading 144 independent bits. This does not change the transcript of the generic encryption and extraction games. It adds no ciphertext data or field multiplication and each proposed match is still verified exactly, so the returned integer and failure behavior are independent of this decoder randomness.

Fix the ciphertext coins, witness and search draws and list the uninterrupted comparisons for each of at most sixteen traversal choices with branch tests removed. In the increment comparisons the verified anchor is the true log. The compared trace vectors are fixed under this conditioning. For unequal trace vectors their projected difference is a nonzero polynomial in $a$ of degree at most eleven, with at most eleven roots among the $2^{144}$ distinct field values. Each schedule has at most $(b+2)(2B/b+5)\le16B$ baby–giant pairs and fewer than $(b+2)^2<4B$ giant–giant pairs before fill, counting each pair once. Adaptive termination only discards comparisons, and a false collision cannot change the next primary candidate. The expected number of false comparisons is below $16\cdot20B\cdot11/2^{144}<1/4$, since $B=(N+4)(g+1)<2^{120}$ by $N+4<2^{19}$ and $g\le2^{100}$ from I4. These bounds also give the distinct-center span $2(B+2b+2)<2^{122}<q$ used above.

### Adaptive pointwise traversal

At adaptive stage $j$ set $w=2^j$, tabulate $iP$ for $0\le i<w$ using full twelve-coordinate keys, and double $P$ in two runs of $j$ steps to form $wP,w^2P$. Cache the inverse of $P$ once by the $p^6$ Frobenius map (144 base products) and double it $j$ times for $-wP$. Test $2w+1$ residuals starting at $xP+w^2P$ with stride $-wP$. A baby $i$ at giant $j'$ gives $x=j'w+i-w^2$, covering $[-w^2,w^2+w-1]$. Accept only in $[-B,B]$, uniquely since $2B+1<q$. Each stage costs $O(w)$ at constant table access, and the widths sum to less than twice the last, giving $O(\sqrt{|x|}+1)$ operations.

Execute one bounded adaptive group update or table action initially and per million primary units, stopping at the first valid return. A primary candidate or verified comparison attempt is one unit with bounded cost. Adaptive work of $T$ operations therefore needs at most $10^6(T+1)$ such units. All ordinary traversals retain $O(\sqrt{|t_i|}+1)$ pointwise work. The three public translations are precomputed before [full-search]. Each of the two in-line subtractions of $t_0\Psi$ uses at most $2\lceil\log_2(|t_0|+1)\rceil$ products and a Frobenius inverse, within $O(\sqrt{|t_0|}+1)$. Thus the ordinary line costs $O(\sqrt{\max_i|t_i|}+1)$, including bounded largest-component selection and key recombination. The expected additional verified comparison units are charged below.

**Charged implementation.** For the auxiliary computations use the native degree-twelve target field with a fixed public power basis. Such a basis is obtained by choosing a generator of the cyclic nonzero group and taking its powers through exponent eleven. The basis-change matrices and Frobenius matrices are fixed, so any one map costs at most 144 base-field products. For a product in this basis compute the ordinary product by 144 coefficient products and reduce its top eleven coefficients in descending order using at most twelve products each. Thus at most 276 products suffice; charge 300. The unchanged pairing and shared final-exponentiation tariff remains the protected amount. We additionally charge this full upper bound for the changed target-side accumulations and operations in the traversal, without obtaining a saving in any protected operation. Set $A=147946756881789318990833708069417712966$, so the native BN254 base prime is $p=q+A$. Direct multiplication gives
\[
 A^4-A^2+1=q\cdot21888242871839275213430563804664787404649310511694458087810267520700626816493.
\]
Multiplication by $A^2+1$ shows $p^6\equiv-1\bmod q$, so target inversion uses the corresponding fixed Frobenius matrix.

There are at most nine streams. For each, eleven fixed maps produce the twelve conjugate roots. Appending the monic linear factors uses at most $1+\cdots+12=78$ products. Eleven stride products generate the first twelve elements from the start. Form their traces with twelve inverse maps, then project with twelve base products per trace. With eleven base products for seed powers this is $9[300(78+11)+144(11+12)+144]+11<300000$.

The scalar multiples are three center translations, two in-line multiples by $t_0$, two final key multiples, and at most six strides. A bypass uses just one of the final multiples. The verification of each of at most three true pairs and fewer than $1/4$ false pairs in expectation uses two multiples, so $13+2(3+1/4)<20$. Each uses at most $2\cdot254=508$ products by binary doubling and multiplication.

Outside multiples, streams and accumulations, use one product for each of the three center, two in-line and one final subtractions, after inversion. Each finalized sum may use one extra product when starting from the identity or applying its sign. There are at most eight base, four full, one shared baseline, two shared direction and two fallback sums. Combining the shared corrections with the four full sums adds at most 32 target products. Thus $3+2+1+20+32<400$. Negate signed source inputs before Miller evaluation. The additional accumulator reserve is one product per included pairing, at most 4000. Shared final exponentiation is charged by the protected pairing tariff.

Use at most one map per pairing output, two per finalized sum for conversion around final exponentiation, and one each for the ciphertext target and the returned key. Charge one inverse map per signed multiple, six more for the subtractions, six for opposite strides, three stored adaptive inverses, and one for the fallback. Each adaptive stage reuses a stored inverse. Stream maps were charged above. Thus $4000+40+2+20+6+6+3+1+32=4110<4200$ in expectation. Remaining table and equality operations consume no field products. The scalar denominators use their separate ledger. The resulting reserve is
\[
 300000+300(20\cdot508+400+4000)+144\cdot4200=5272800.
\]

For this schedule the primary total is at most $(33027/20000)\sqrt{\sigma^+}+(47/18+1/5000000)\sqrt{g/2}+4353$: the fixed contributions are 4096 for the anchor, 128 per ordinary increment and one for the rare later triple. The first-triple increments use the signed giant comparisons; later increments use the fixed-width rule. Adaptive termination can only decrease these counts.

The direct fallback and its denominator add below two expected products by the bounds above. The adaptive traversal consumes at most one ordinary field operation or table action before primary traversal and after each million primary scheduling units, counting a candidate or verified comparison attempt as one unit. Charge up to two full target products per such action, including initialization effects that are also covered by the fixed allowance. The additional actions due to verified comparisons contribute less than 10000 products because their expected number is below four. The portion proportional to primary candidate work has relative charge at most $600/(6\cdot10^6)=1/10000$. Including the prior additive candidate allowance 4353, the total fixed charge is bounded by $900000$ six-product units, as $6(900000-(10001/10000)4353)>5282801$. No change to the protected six-product tariff is needed, since the changed primary progression explicitly uses exactly six products per update. Actual searches use integer index checks and exact exponentiation to verify any projected match.

## Targets

Fix any parameter set satisfying the amended model, the protected system shape, any admissible evaluation points, and the stated group and oracle models. In the chosen modes use the coefficient positions of C5 and ell, the auxiliary field of C6 and the single cell of Amendment C7, and the single-sector QAP encryption and decryption of Amendment n1. The amended inverse theorem applies by (P3) with Amendments I3, I4 and I6 with the protected H3. The charged-mark bound is proved in Amendment Ncmp. Correctness and extraction use the same external witness relation, oracle model, budgets and probability bounds. Internally the projected witness forgets its Boolean tags.

### Correctness with error $2/q$

For every fixed external witness, all tag variants satisfy the internal tests in D. The key weight is one at every variant and cannot cause failure. If the target base is zero, the single-combination formula gives $\Lambda_v=[\kappa]_T$ directly. In ordinary mode the three exact bounded logarithms and $a_t+b_t-c_t=v^{(t)}$ recover $r(v^{(t)})$ as an integer. Subtracting its target-base multiple gives $[\kappa]_T$. When neither triple is available, the exact nonzero-base evaluation-point search of n1 likewise obtains $[\kappa]_T$. All group denominators used on these paths are nonzero by the choice of coins or verified branch condition. The decoder always returns the original message, so its failure event is empty and coincides with the event of a zero prescribed key weight. In particular its error is at most $2/q$.

Condition on all ciphertext scalar coins except $y$. The search bases are $[\gamma y(v)]_T$ with $\gamma\ne0$ and $v_0=1$. Each $y(v)$ is uniform. For two distinct tag variants, choose a tag position where their bits differ; the $y_0$ and this tag coefficient produce a two-by-two matrix of determinant $1$ or $-1$. Thus the two values are independent uniform, even after fixing all other $y$ coordinates. A fallback needs at least one zero among the three primary zero-corner bases and one among the three secondary ones. The union bound gives probability at most $9/q^2\le135/q^2$. A secondary ordinary branch needs at least one primary zero and occurs with probability at most $3/q\le9/q$. The selector depends only on the scalar coins and never on the sampled box coordinates or the decoder's private projection bits, so the conditional law used by search_spread holds on these branches.

### Extraction and the reduction

Let $\mathcal A$ have the budget $Q<2^\lambda$ of generic group calls and at most $2^\lambda$ queries to each oracle. Fix one bit $b$ and messages $m_0,m_1$, and run the extraction experiment with $m_b$. The extractor reads the answered generic transcript without any oracle calls. For each of three independent uniform vectors $p$ of length $N_\star+1$, maintain the single-cell sketch explicitly. The source records are the coefficients $a_i$ of first left factors and $b_j$ of first right factors, initializing every other received input or unrecorded guess with zero in those records. An addition or scalar multiple performs the same linear update on the records. The implementation stores only the three dot products $b^\top p$ for right records, updating them by the same linear rule. A pairing of conceptual records $a,b$ contributes the matrix $ab^\top$ to the target coefficient record, so it contributes $a(b^\top p)$ to the sketch without materializing the matrix. Target operations update this vector linearly. The target input $[\alpha\kappa]_T$ contributes zero to these sketches, and there are no alpha source copies. The matching comparison in C7 identifies this tracked first-first matrix with $W$ at each marked identity. Formally equal source records have the same projected first-left coefficients by independence of the $pi y_i$, and have the same first-right coefficients by comparing the $r_j$ terms with fixed common $s$. Formally equal target expressions have zero difference stack by C7. Thus the projection defines the recorded sketches independently of the representative before the first mark. It samples three independent probe vectors for each cell, uses the linear combinations of source-group records and pairings to form sketches, tests the sketches of the result and the difference when there is an old record, and directly checks its ordinary assignment against $S$, checks the three tag bits, and returns the ordinary witness only. In rank at most three, there are at most four assignments with first coordinate 1 to test: row echelon pivot coordinates determine the vector, pivot 0 must be present, and at most two remaining pivot choices are bits. Output is therefore always $\bot$ or a witness. A record creation, result, or difference touches $O(K_1N_\star+n)$ field elements, since a source-group record uses at most $K_1$ length-$(N_\star+1)$ vectors or six values, and the pairings compute six such combined sketch vectors. For a pairing, forming the inner products in the G2 record or summing per left leg and combining the G1 vectors uses $O(K_1N_\star+n)$ operations. A test uses $O(N_\star)$ for elimination with at most three rows and $O(N_\star+|S|)$ to generate and check the constant number of candidates. Initialization samples $6(N_\star+1)$ field values, enters the $L$ labels as records whose vectors are materialized on first use, and uses $O(nN+L)$ time. There are at most four tests per result. Thus the extractor uses $O((Q+1)(nN+|S|)+L)$ time because $K_1\le n$ and $N_\star\ge1$.

The reduction takes a uniform $A\in R_q^{k\times\ell}$ at the protected radius $\beta$. At the ciphertext seed program its columns $1,\ldots,\ell$ in the seed oracle with the supplied coefficient tuples and sample column zero independently uniform. At every other seed sample independent uniform tuples lazily. Cache all prompts. The raw tuple law is exactly the matrix law of C5. Present the simulated ciphertext to the adversary and run it once with the protected generic group and random-oracle replies. At an independent private evaluation point choose valid scalar coins and independent uniform field search coordinates. Maintain private records with guessed operands assigned zero, keeping the first target result whose reused label has a different private evaluation and its difference recipe. Also keep the target recipe when present. A name negative is processed as a target result. The private data do not change any simulated answer.

After the run, at three independent recovery points take the projected gradients of each of at most two tried expressions. If their span contains a nonzero kernel vector, find one by applying the native form matrix to a span basis and solving a fixed-width system. Its homogeneous coordinate is zero. On the $N_\star$ remaining coordinates invoke the protected LIFT procedure of Lemma B.9 with inequalities $2\beta<q$ and $24\beta^4<q^3$ checked by I6 and P4. That deterministic statement holds for any number of input coordinates, so here its time bound $T_{\rm LIFT}$ uses $N_\star-1$ extensions and its given polynomial work with $O(N_\star\log q)$-bit inputs. If the returned vector is nonzero and obeys its infinity and residue guarantees, reinsert zero in the homogeneous coordinate and use the packing of ell. This is an actual solution of the uniform challenge at radius $\beta$, by the packing proof in C7. Check these conditions before returning and otherwise return failure. Thus the reduction is sound on any attempted expression, even one outside a usable stack. Its success probability is $s_b\ge0$. The discussed good marks have no kernel vector, so the bound on the good kernel event is zero even without requiring the reduction to succeed elsewhere.

Programming and initialization cost $O(k(\ell+1)d_R)\le O(nD)$ since $\ell+1<D$, and the private passes are accounted for in C7. The time is at most $t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT}$, with $C_R=O((N_\star+n)D+\mu)$ in the reduction-time notation. This is a reduction against the protected instance rather than a costed substitute.

For every first mark with an expression, the private detection conclusion holds. If the expression is a difference, it is formally nonzero by the monitor, so its cleared polynomial on the legal coin and search variables is nonzero. The product-set bound with the independent private point gives error at most $\varepsilon_f$. All earlier equalities are formal and therefore equal at every private point, so the first private disagreement at a target result is the mark's difference whenever this test succeeds. If the expression is the target key entry, it is already recorded or is tested when that label is first produced. Its record has the same formal expression by the invariant. Thus one of the tried expressions equals the marked one except with the stated probability.

For a good mark, the gradient identity in C7 places every plain recovery vector in its marked row space. Whenever the previously sampled vectors span a proper subspace, choose a field-linear functional zero there and nonzero on the marked row space. Applying it to the next gradient, after dividing by $\pi$, gives a nonzero polynomial of degree at most two by the single-cell gradient identity in C7. The product-set bound on the independently sampled point gives error at most $2/(q-D)$ for missing an increase. As the mark rank is one, the three independent recovery points miss the span with probability at most $6/(q-D)\le\varepsilon_f$ by the degree formula. Thus the recovery clauses apply to every good mark in the plain sector, with zero ranks and records in the empty alpha sector. The probability of a good first mark with a kernel vector is zero by the passing rank-one argument, and hence at most $s_b+2\varepsilon_f$.

Here is the first-mark argument. Setting all guesses to zero commutes with additions and pairings. Before the first mark all repeated labels correspond to formally equal expressions, which have equal stacks by the fiber equations applied to their difference for every $r$. Their sketches therefore agree, giving the extractor's record invariant. At a first good difference mark it tests the old-and-new difference. The extractor tests each eligible received or produced target-group record when its generic record is made. The eventual good key must have such a record, since an operand-only guess cannot be a good guess-free key. The extractor has already tested that record when the key query occurs. These are exactly the stack expressions covered by the view. Each is a passing nonzero minor-tied stack of rank one by C7 and Bsearch, so the actual classification in C7 puts the normalized Boolean witness in its row space. Conditional on the whole generic run, independent uniform probe tuples have uniform image on that row space: the map from the tuple to the sum of the cell products is linear and its image is the sum of the symmetric cell images, equal to the common row space. The image of each tuple is nonzero with probability $1-1/q$. Three independent probes span the line unless all vanish, an event of probability $q^{-3}$. The normalized row is then one of the extractor's explicitly tested assignments and passes the original system and unit and tag checks. The conditional failure is at most $q^{-3}\le\varepsilon_f$ on the first good mark.

Let $u=2Q+2$. Every target query run has a first mark. The protected initial and guessed-mark estimates and the charged-mark estimate of Amendment Ncmp bound their three probabilities by
\[
\left(\binom{L_1}{2}+\binom{L_2}{2}+\binom{L_T}{2}\right)\varepsilon_f,\quad
N_{\rm cmp}(u)(\theta+\varepsilon_f)
+\left(\binom{L+3u}{2}+L+3u\right)\varepsilon_f,\quad
2^\lambda/N_{\rm free},
\]
respectively. These estimates concern the same sampler, oracle and record laws and use only the already checked view and degree properties, budget, and label counts. Together with the at-most-$q^{-3}$ good-mark extraction failure, these events cover target key query and no witness. The term $(8u+8)\varepsilon_f$ covers that good-mark failure. The total is at most $E(u)\le E(u)+s_b$ since the remaining terms of $E$ are nonnegative and its guess term contains $2^\lambda/N_{\rm free}$. By (P5) and the generic-ledger implication of Amendment Ncmp $E(2Q+2)\le(Q+1)/2^\lambda$. Hence for each $b$ the target-query and no-witness probability is at most $(Q+1)/2^\lambda+s_b$, with exactly the stated oracle budgets and one MSIS instance. This proves Theorem 5.9 with its extraction time and soundness as above.
