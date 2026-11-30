# Quartic Praxis with separate cutoffs and finite usable rank-two extraction

Throughout the proof $N$ is the protected external variable count and $N_\star=N+615$ is the number of internally sampled box coordinates. The 615 internal Boolean coordinates do not change which external witness relation is encrypted. The construction, coefficient placement and probabilities for the amended model follow.

## Amendment C5

Write $d=d_R$, $h_R=\mathrm{ring\_log}$, $p=\mathrm{pack\_digits}$, $p_f=\mathrm{form\_pad}$, $A_c=3n/2$, $S_0=\lceil(D-1)/\nu\rceil$, and $m=k(\ell+1)d$ and $c_a=\ell-\mathrm{unused\_cols}$. Put $J_Q=\lceil(D-1)/\Delta\rceil$, $J_R=\lceil\nu n_{\mathsf c}/\Delta\rceil$, and $J=J_Q+J_R$.

Require $\mathrm{ring\_mode}=d_R=1$, $h_R=0$, $\lambda=100$, $N=391693$, $\nu=2048$, $n_{\mathsf c}=1692$, $p,p_f\in\mathbb Z$, $1\le p\le d_R\le4p$, $1\le p_f\le d_R$, $n=4$, $2\le K_1$, $K_2\le16$, $K_1\ge K_2+1$, $J\le716$, and integer $0\le\mathrm{unused\_cols}\le3000000$. The scalar arithmetic guard is $W+V\le 3m$, where $W$ and $V$ are the following integers:
\[
 W=d\big((c_a+1)(3\lfloor k/2\rfloor+2(k\bmod 2))+2\lfloor k/2\rfloor\big)
\]
\[
 \begin{split}
 V={}&2D+N+612+n_{\mathsf c}+32+(2K_1+6K_2+9)(N+616)+2K_2\\
    &+(\Delta-\Delta/\nu+2S_0+16)+(J+1)A_c+C_{\rm mask}\\
    &+70(n+J+1)+10000+189336+100+1000+17N+2465 .
 \end{split}
\]

The degree-one ring is $\mathbb Z$ with unit basis $(1)$ and reduction $\mathbb F_q$. Take evaluation, its inverse and transposes to be identities. Each seed-oracle entry is a uniform independent scalar, reused on repeated queries. The full MSIS challenge programs every nonconstant column by its scalars, including the inactive columns, and column zero is independent. The active and homogeneous columns alone enter the forms because inactive witness coefficients are zero. No split-basis conversions are needed. The two live mask products use the scalar row pairs in $W$. The extra term in $V$ accounts for the coefficient support in C6. Every inactive column is priced in $m$ and has exactly the same independent uniform law as an active column.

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

Require $(N+615)\cdot10^{13}<2^{64}$. This conservative dimension guard holds at the fixed external dimension. Also require
\[
 620929729+33n^2+81936K_2+5k\le 632000000+m.
\]
This is the expanded scalar decryption ledger in Amendment n1. The parameters also obey $2K_1K_2=n$ by C7.

For the concrete search require $\mathrm{dec\_pairings}\le2924$, the equality $300000+300(23\cdot508+400+2924)+144\cdot3024=5237856$, and $6[878998-(10001/10000)4353]>5247857$. Its constant left side is $26239336941/5000>5247858$, which suffices for the fixed-work inventory. The complete operation inventory in search_spread proves these sufficient reserves, counting target products, basis maps and verification work. These checks are independent of the inverse theorem.

## Amendment I4

Require $g^2\le2^{200}\cdot2^\lambda$, $g<2^{150}$, $4B_{\rm search}+4<q$, $B_{\rm search}<2^{170}$ and the conjunction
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

Write $B_{\rm E}=\mathrm{beta\_sis}$, $N_\star=N+615$, $\mu=\mu_{\rm tr}$ and $e=\varepsilon_{\rm tr}$. In addition to the four inequalities on the original inverse bound, require
\[
 R_{\rm tr}=20,\quad g\ge2^{55},\quad g\ge2^{64},\quad 16777216N_\star\le g,\quad
 16777216H_3\le g,\quad H_2^{10}<g^{19},\quad 1000e\le\mu,\quad g^4\mu\ge10000,
\]
\[
 B_{\rm E}\in\mathbb Z,\qquad 23\le B_{\rm E},\qquad 2B_{\rm E}<q,\qquad
 2B_{\rm E}^2<q,\qquad g^3\mu\ge10^{12},\qquad 500000g^2\mu\ge121577,\qquad 2g^2<q,\qquad H_1<g^4,\qquad 2g\theta=1,\qquad \theta>\theta_c,\qquad 1000g e\le1,
\qquad H_1T_*\!<q,\quad 4H_2T_*^2<q,\quad 54H_3T_*^3<q,\qquad T_*=R_{\rm tr}g\sqrt{(N+615)/3}.
\]
Here $\theta$ is the raw-heavy threshold parameter, with the original universal raw-stack definition. The separate comparison parameter is $\theta_c=\mathrm{theta\_charged}$. The four original-radius inequalities and the inverse proof above still give an auxiliary infinity conclusion at the lower, charged cutoff $\theta_c$. For the amended inverse conclusion at the declared Euclidean radius, the relevant hypothesis is $\operatorname{gp}(v^\top)>\theta$. Amendment msis_bound proves this conclusion for every raw homogeneous-zero direction, without symmetry, passing, or tie hypotheses. It proves the universal Lemma B.8 at the declared radius, the exact packing and recovery interface, and a separate statement for the usable rank-two kernel cases at the lower cutoff. The elementary proof uses the two-coordinate determinant bound and finite interval counts. The prefix induction remains in the separate auxiliary infinity argument.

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

For a first good mark with a kernel vector, outside the exceptional matrix event of Amendment msis_bound the recovered row space has a short lift of its nonzero kernel direction. The exceptional event has unconditional probability less than $D/q$. The coefficient test and recovery use at most $d_f/(q-D)$ and $3(n+2+2K_2)/(q-D)$, respectively. Their sum with $D/q$ is less than $2\varepsilon_f$: $d_f\le\varepsilon_f(q-D)$, $3(n+2+2K_2)<D$, and $2D<\varepsilon_f(q-D)$ by the checked field bound. For a formally nonzero difference the independent private point identifies the expression except with probability at most $\varepsilon_f$, and the three independent recovery points span its marked row space except with probability at most $\varepsilon_f$, by the degree and gradient estimates in Targets. The exact short-multiple lifting yields a solution of the declared coefficient challenge whenever these tests succeed in the nonexceptional kernel sector. Thus the unconditional probability of a good kernel mark is at most $s_b+2\varepsilon_f$. A good mark without a kernel has a witness in its row space by the classification from the three actual ties, and the extractor's probe failure probability is less than $2/q$. The sum of these two good-mark contributions to target without witness is at most $s_b+2\varepsilon_f+2/q$, within the fourth term because $\varepsilon_f\ge1/q$. Every target query has one of the first marks. Exact random-oracle coupling incurs no separate error.

It follows for the fixed witness-extraction experiment that $\Pr[\mathsf{Tgt}\wedge\mathsf{Fail}]\le E(2Q+2)+s_b$ for each message bit. The initial, charged and guessed-mark estimates are uniform for each fixed matrix. The private and probe bounds are conditional on the marked run. The exceptional-matrix estimate is unconditional. Average the other bounds over the programmed uniform matrix and then use the unconditional reduction success probability $s_b$. $E$ is still a quadratic polynomial with nonnegative coefficients, since $L\ge1$, $N_{\mathrm{free}}>0$ and the amended $N_{\mathrm{cmp}}$ has these properties. With the two unchanged tests of P5, subtract $(Q+1)/2^\lambda$ from $E(2Q+2)$ and use convexity between $Q=0$ and $Q=2^\lambda-1$. This yields the stipulated bound for every allowed $Q$. The positive slope terms still give $\theta_c<2^{1-2\lambda}$ as in Ncmp, and the fourth term of $E(2)$ remains $24\varepsilon_f$. Hence the inverse, degree, view and charged-mark arguments that depend on these two inferences retain them in full. The correctness and group-count proofs use none of the removed terms. The factor-one-half statement applies to the same two actual failure probabilities and gives the unchanged extractability-error corollary by the displayed bound. This establishes the use of the amended function through the generic ledger and extraction target under the same model and oracle budgets.

## Amendment D

The external system $S$ and its number $N$ of Boolean unknowns are fixed. First append 612 Boolean completion coordinates. These have their own Booleanity tests and zero coefficients in the exterior constraints. Place the three tags after these completion coordinates. Internally extend an assignment with three auxiliary Boolean coordinates $\mathsf b_1,\mathsf b_2,\mathsf b_3$, all unconstrained except for their Booleanity. Put $N_\star=N+615$. The extended assignment vector has $N_\star+1=N+616$ coordinates including the homogeneous coordinate zero. Every completed witness of the external system has all eight extended tags, and projecting any extended witness onto coordinates zero through $N$ gives an external witness. The encoding uses no tag as an extra condition on the external system.

Use $N_\star+1$ distinct Booleanity points $d_0,\ldots,d_{N_\star}$, a distinct key point $\rho$, and the same $n_{\mathsf c}$ cosets of size $\nu$ for the external constraints. Hence $D=N+617+\nu n_{\mathsf c}$. The finite setup selects $n_{\mathsf c}$ distinct order-$\nu$ cosets and $N+617$ unused singleton points inside $\mathcal H_M$ of order $M=2^{22}$, available by C3. There are $M/\nu=2048$ small cosets to choose from and $M-\nu n_{\mathsf c}=729088$ unused singleton positions. Any such arrangement has the same finite counts; there is no larger-block condition. The public constraint and term labels fix which raw point-value records are used in each position. For an externally supplied labelled record, setup can use any arrangement inside the stated subgroup, keep the raw vectors and apply the corresponding $Z_0$ factors. Every constraint sum divides out precisely those factors, so its predicate is unchanged. If the evaluation points are externally prescribed in the field, the same scheme uses them directly with general interpolation instead of the subgroup FFT; the polynomial identities and correction arrays do not require subgroup membership beyond the constraint coset definition.

 At $d_0$ set $A=0,B=e_0$. At $d_i$, $i>0$, set $A=e_i-e_0,B=e_i$, including the 615 new Booleanity points for the completion and tag coordinates. Fix a public primitive eighth root $\omega_8$ in the scalar field, which exists because $8\mid q-1$. Set $c_*=(\omega_8+\omega_8^{-1})^{-1}$; indeed $(\omega_8+\omega_8^{-1})^2=2$ since $\omega_8^2+\omega_8^{-2}=0$. At $\rho$ set $A=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$ and $B=c_*(e_{\mathsf b_1}+e_{\mathsf b_2}-e_0)$. On the constraint cosets keep the protected evaluations, extending those linear forms by zero in every completion and tag entry. The coordinate polynomials are the unique interpolants of degree below $D$. Store their sparse point-value descriptions rather than a dense coordinate-by-degree table. Define $Z_0$ to vanish at all $d_i$ and $\rho$, $Z$ at every evaluation point except $\rho$, $Z_*=(X-\rho)Z$, and $L_\rho=Z/Z(\rho)$. Thus $Z_*=Z_0Z_{\mathcal K}$, where $Z_{\mathcal K}=\prod_t(X^\nu-\delta_t^\nu)$ is the monic coset vanishing polynomial.

Here is the QAP criterion under this setup. For a symmetric $W$, $P_W=A^\top W B$ takes values $0$ at $d_0$, $W_{ii}-W_{0i}$ at $d_i$ with $i>0$, and $c_*^2(W_{\mathsf b_1,\mathsf b_1}+W_{\mathsf b_2,\mathsf b_2}+2W_{\mathsf b_1,\mathsf b_2}-W_{0,\mathsf b_1}-W_{0,\mathsf b_2})$ at $\rho$. Once the Booleanity tests hold, this last expression equals $W_{\mathsf b_1,\mathsf b_2}$, using symmetry and $2c_*^2=1$. On each constraint coset $P_W/Z_0$ is the list of terms in that constraint's quadratic test. Let $R_W$ be the polynomial of degree below $\nu n_{\mathsf c}$ interpolating these coset values. The sum of $X^a$ on $\delta_t\mathcal G$ is zero unless $\nu\mid a$, in which case it is $\nu\delta_t^a$. Among degrees below $\nu n_{\mathsf c}$, the multiples of $\nu$ give an invertible Vandermonde matrix in the distinct $\delta_t^\nu$. Consequently all coset sums vanish if and only if $R_W$ omits all divisible powers. Under the Booleanity and constraint tests, $P_W-W_{\mathsf b_1,\mathsf b_2} L_\rho-Z_0 R_W$ vanishes at every evaluation point. It is therefore divisible by $Z_*$, with quotient degree below $D-1$ from $\deg P_W\le2D-2$. Equivalently $P_W-Z_0R_W$ is divisible by $Z$ with quotient degree below $D$. Conversely, either such identity with an allowed $R$ implies the Booleanity values and the coset sum tests by evaluation, and $R$ is the unique interpolated remainder. In the key identity, evaluation at $\rho$ gives exactly the specified corner $W_{\mathsf b_1,\mathsf b_2}$. For a witness vector $v$, these identities apply to $vv^\top$, with $P_v=A_v B_v$ and key corner $\mathsf b_1\mathsf b_2$.

The new key evaluation has $A(\rho)=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$, which together with $A(d_i)=e_i-e_0$ for $i>0$ spans all form coordinates: the differences span the hyperplane of coordinate sum zero and $A(\rho)$ has coordinate sum $2c_*\ne0$. The vectors $B(d_i)=e_i$ are still a basis. These properties, the QAP criterion and the updated $D$ are the only changes in the generic comparison and coincidence arguments, explicitly used in C7. The point descriptions consist of the nonzero input terms and $O(D)$ point data. For evaluation of all coordinate polynomials at a scalar off the point set, tabulate the $D$ Lagrange weights there and accumulate the listed nonzero coordinate entries times their weights. For a witness, accumulate the point values of the two scalar witness polynomials and interpolate only those two polynomials, not the coordinate table. The same subgroup interpolation and vanishing-polynomial algorithms therefore give $O(|S|+D\log D+\log q)$ setup and the claimed scalar polynomial work with these point sets. The 615 extra Booleanity evaluations and the key evaluation add only a constant number of nonzero coefficients. The score still uses the fixed original nonzero-coefficient charge.

## Amendment ell

Set $p=\mathrm{pack\_digits}$ and $\ell=\lceil(N+612)/p\rceil+3+\mathrm{unused\_cols}$. Divide the ordinary coordinates into successive blocks of $p$, padding the final block with zeros. Place each block in positions zero through $p-1$ of its ring column and zero-fill other positions. The range $1\le p\le d_R$ from C5 provides these distinct positions. Put each of the three tag coordinates in the constant position of its own separate following column. Append $\mathrm{unused\_cols}$ inactive columns whose input coefficients are identically zero. Column zero takes the independent homogeneous entry. All matrix columns have uniform independent entries in the ring.

The placement is injective, preserves coefficient Euclidean norm, and commutes with reduction and field scaling. The slot-zero form is $v_0$, and all subsequent slots contain the matrix coefficient list in the order of Amendment n. A form-kernel vector has $v_0=0$ and $A\hat v=0$. Thus the short multiple used by the reduction packs to a nonzero solution of the same norm to the uniform Module-SIS problem with dimensions $kd_R,\ell d_R$. For any fixed tag variant of an external witness, condition on all columns except column zero. Since its homogeneous coordinate is one, the independent uniform column zero adds a uniform coefficient vector to the remaining fixed vector. Consequently each form value is uniform on the affine space where the constant is one and every padding slot is zero. This distribution is sufficient for both the exact key-weight bound and the expected fallback bound.

## Amendment Bsearch

Use independent box draws on $N_\star=N+615$ coordinates and an extra independent diamond $u_\diamond$, uniform on $\{2,\ldots,g+1\}$. Number the first two tags after the $N+612$ exterior and completion variables and let the final one be the third tag. Put
\[
 u_0=A_0+u_\diamond-\left\lfloor{\tfrac12\sum_{i=1}^{N+614}u_i}\right\rfloor,\qquad
 A_0=\left\lceil (N+614)(g+1)/2\right\rceil .
\]
The zeroth coordinate conditional on all box draws other than the diamond is uniform on a translate of $g$ distinct residues. For a Boolean $v$ with $v_0=1$, define
\[
 c_v=\left\lfloor A_0+\frac{g+3}{2}\bigl(1+\operatorname{wt}(v)-(N+614)/2\bigr)\right\rfloor ,
\]
where $\operatorname{wt}(v)$ counts the nonhomogeneous ones. Write $X_i=u_i-(g+3)/2$ and $X_\diamond=u_\diamond-(g+3)/2$. Then $u(v)-c_v=X_\diamond+\sum_{i=1}^{N+614}(v_i-1/2)X_i+v_{N+615}X_{N+615}+E$ with $|E|\le3/2$ by the two rounding bounds. Its centered independent sum has variance $(g^2-1)(N+618+4v_{N+615})/48$. The RMS for every fixed $v$ is therefore at most $g\sqrt{(N+618+4v_{N+615})/48}+3/2$. This is the search range lemma for the stated sampler, including the unselected third-tag-one vectors. The deterministic bound is $(N+620)(g-1)/4+3/2$ since $|X_i|\le(g-1)/2$. It is below $(N+1)(g+1)$ on the admitted shape, which also bounds the ordinary tag increments. In particular the amended checked range $B_{\rm search}=(N+615)(g+1)$ and $2B_{\rm search}+1<q$ suffice for unique bounded integer representatives.

Use $h=\mathrm{17}$ public directions derived using the auxiliary prime $p_0=524287$ independently of the scalar field modulus $q$. For a direct certificate of this small prime,
\[
 p_0-1=2\cdot 3^3\cdot7\cdot19\cdot73,\qquad 3^{p_0-1}\equiv1\pmod{p_0}.
\]
For the distinct prime factors $(2,3,7,19,73)$ the residues of $3^{(p_0-1)/d}$ in that order are $(524286,69492,255704,256,117005)$. They follow by repeated squaring and all differ from one. Thus the order of $3$ modulo $p_0$ is $p_0-1$: every proper divisor of $p_0-1$ divides one of the indicated quotient exponents. As a composite modulus would have fewer than $p_0-1$ units, this proves primality. The exterior indices $1,\ldots,N$ are nonzero and distinct modulo $p_0$.

For exterior coordinate $i$, let $a_{ij}$ be the centered integer representative of $i^j\bmod p_0$, in $[-262143,262143]$. Define $b_j=\sum_i\max(0,-a_{ij})$ and $c_j=\sum_i\max(0,a_{ij})$. The exact lower and upper magnitude sums are
\[
\begin{array}{r|r|r}
 j&b_j&c_j\\ \hline
 1&25569089175&34359607296\\
 2&25658258588&25699093873\\
 3&25644205215&25638315764\\
 4&25667522925&25699814032\\
 5&25676645255&25657762237\\
 6&25627021543&25612433986\\
 7&25518565233&25591472760\\
 8&25698208977&25661688602\\
 9&25638963360&25575254242\\
 10&25650459278&25680971685\\
 11&25647835126&25670656922\\
 12&25650627343&25606248604\\
 13&25676480350&25671942016\\
 14&25587029565&25547912573\\
 15&25603410838&25626549301\\
 16&25635860054&25661045845\\
 17&25674658698&25665989783
\end{array}
\]
This finite table can be verified without a modular power oracle. Initialize all column totals to zero. For each $i=1,\ldots,N$ start with $t=i$. Visit the columns $j=1,\ldots,h$ in order. If $t\le262143$, add $t$ to $c_j$; otherwise add $p_0-t$ to $b_j$. Then replace $t$ by the least residue of $it$ modulo $p_0$. The induction $t=i^j\bmod p_0$ at column $j$ gives the stated sums by exact integer arithmetic. Each $b_j+c_j<2^{36}$.

In direction $j$ the homogeneous weight is $b_j$, the exterior weights are $a_{ij}$, and the weights of its own 36 completion bits are $-2^e$ for $0\le e<36$. All tags and all other completion blocks have weight zero in that direction. Decryption forms the nonnegative integer $s_j=b_j+\sum_i a_{ij}w_i$ and uses its 36 binary digits. It lies in $[0,b_j+c_j]$, so the block exists for every exterior witness. The external constraints ignore these completion bits, and the internal QAP imposes their Booleanity. Every completed witness has zero integer pairing with every direction, irrespective of its tags. The completion uses integer additions and bit extraction, with no field multiplication.

Independently of the centered sampler $u$ and every other private coin, draw uniform independent $\eta_{H,1},\ldots,\eta_{H,h}$ in $\mathbb F_q$ and emit
\[
 r=u+\sum_{j=1}^h\eta_{H,j}H^{(j)}.
\]
At most $h(N+1)+\mathrm{612}$ nonzero scalar weights each take one field product. All honest logs agree with the bounded integer logs from $u$ because the completed witness annihilates every direction. The weights and their padding offsets are fixed public constants for the scored shape, so they are available to both algorithms.

For a row stack $W$ with $WH^{(j)}\ne0$ for any $j$, condition on $u$ and all other shifts. The stack value is uniform on a line, so every output has mass at most $1/q$. If all these images vanish then its law is the unshifted law. The same statements hold for scalar rows, without a passing or tie hypothesis. The charged cutoff exceeds $1/q$ since $\Lambda_3\Gamma_3<q\mu_{\rm tr}$ and $\Lambda_3\Gamma_3>1$. At scalar cutoff $\gamma/g$ with $\gamma=\mathrm{121577/500000}$, the guards $2g^2<q$ and $g\ge2^{64}$ also imply $\gamma/g>1/q$.

For the next pivot bound we first work with $u$. For the emitted distribution $r$, conditioning on all sampler shifts merely translates its outputs, so the bound also holds after that conditioning is removed.

The guessing probability of a rank-$d$ stack is still at most $g^{-d}$. For any prescribed joint fiber, pick a nonsingular $d$-column pivot minor of a basis of the row space. If the zeroth column is nonzero, it can be extended to a pivot basis by linear independence of the columns. Fix the remaining nonpivot box coordinates; any solution fixes the pivot box coordinates and the zeroth coordinate uniquely by the invertible linear system. The regular pivot box draws therefore have probability at most $g^{-(d-1)}$ of meeting their fixed values, and conditional on all box coordinates $u_0$ has probability at most $1/g$ of the required value. If the zeroth column is zero, no condition involves $u_0$, so fixing the other box coordinates directly bounds the pivot solution by $g^{-d}$. These probabilities hold for every fixed fiber and give the claimed bound. For a homogeneous-zero row which annihilates all public directions, its scalar guessing probability uses precisely the independent box coordinates, now on at most $N_\star$ positions. The inverse and regularization proofs apply in that dimension with the factors of I3 and $T_*$ stated next. All heavy-stack and generic ledger arguments therefore use the same guessing-probability implications. The actual arithmetic of the search is supplied in Amendment search_spread.

## Amendment mu_tr

Set $\mu_{\rm tr}=\theta_c-100\varepsilon_{\rm tr}$ with $\theta_c=\mathrm{theta\_charged}$, the exact comparison cutoff used in the monitor and E. The raw-heavy threshold remains the original named parameter $\theta$. Its universal Euclidean inverse is proved in I6 and msis_bound. The earlier infinite-norm comparison argument is an auxiliary implication for any nonzero homogeneous-zero vector with guessing probability above $\theta_c$.

The internal box has $N+615$ coordinates. The unamended scored $T_{\rm tr}=R_{\rm tr}g\sqrt{N/3}$ still occurs in (I5). For the internal induction use $T_*=R_{\rm tr}g\sqrt{(N+615)/3}$ and check the three at-least-as-strong dimension inequalities in I6 explicitly. Thus all three required feature-minor bounds for the internal inverse construction hold at $T_*$, while the original (I5) with its smaller value remains checked. Trimming, regularization, prefix mass and determinant arguments use $\mu_{\rm tr}$ only as the lower mass level, and their checked inequalities and deductions are restated in I3, I4 and I6. E and the comparisons use $\theta_c$ independently, so the changed trimmed level neither increases the charged probability nor removes any actual good mark.

## Amendment C6

Require $n$ even, $\mathrm{seed\_mode}=1$, $s_0=\mathrm{seed\_degree}=n/2$, $q$ odd, $2n\le D$, and $\Delta\ge n+3$. Amendment C5 fixes $n=4$, so $s_0=2$. Take the fixed form field to have polynomial
\[
 P_T(T)=T^4-2T^2-10=P_c(T^2),\qquad P_c(U)=U^2-2U-10 .
\]
The fixed prime has residues $1,2,1,8$ modulo $4,5,8,11$, respectively. The nonzero square residues modulo 11 are $1,3,4,5,9$. Quadratic reciprocity with $q\equiv1\bmod4$ shows that 11 is a nonsquare modulo $q$. Likewise 5 is a nonsquare from $q\equiv2\bmod5$. The supplements of quadratic reciprocity show that $-1$ and 2 are squares from $q\equiv1\bmod8$, so $-10$ is a nonsquare.

Over $\mathbb F_{q^2}=\mathbb F_q(\sqrt{11})$, the element $u=1+\sqrt{11}$ has minimal polynomial $P_c$ and norm $(1+\sqrt{11})(1-\sqrt{11})=-10$. The norm of a square would be a square, so $u$ is a nonsquare in this quadratic extension. A root $t$ of $T^2-u$ generates a quadratic extension of that field. It generates the full degree-four field over $\mathbb F_q$ since $t^2=u$ generates the quadratic subfield. Thus its degree-four polynomial $P_T$ above is irreducible.

Let $\sigma$ be the $q$-Frobenius in this field. The half-turn $\sigma^2$ fixes the quadratic subfield and sends $t$ to $-t$: it permutes the two distinct roots of $T^2-u$ and cannot fix $t$, which has degree four. Therefore it negates the odd basis monomials and fixes the even ones. The even monomials lie in the fixed subfield, and the odd monomials in the negative eigenspace. Each Frobenius map preserves these spaces since it commutes with $\sigma^2$. Each transformed basis monomial has at most $s_0=2$ terms in the representative of degree below four. The fixed matrices and dual matrices are public, and a map or transpose takes at most $ns_0$ products. All fields, digits, ties and form coefficients of the construction use the basis $1,T,T^2,T^3$ of this explicit field. This proves the claimed basis shape and finite work without any setup search for a modulus.

## Amendment C7

Require $\mathrm{base\_degree}=\mathrm{base\_left}=\mathrm{base\_right}=\mathrm{scalar\_rel}=1$, $K_1,K_2\ge1$, and $2K_1K_2=n$. Require $\mathrm{mask\_stride}=1$ and $C_{\rm mask}=13n-2K_2-13$. This is the one-variable grid. Write $e=A_H=B_H=1$ and $h=n$ when using field-degree notation. There are $A_c=3K_1K_2=3n/2$ cells, indexed by a left leg $a$ with $0\le a<K_1$ and a right leg $(b,\mathrm X)$, $0\le b<K_2$, $\mathrm X\in\{\mathrm E,\mathrm O,\mathrm V\}$. Write $p_X=\mathbf1_{\mathrm X=\mathrm O}$. Set $\lambda_a=2K_2a$, $k_{\mathrm{leg}}=2b+p_X$. Put $k_c=\lambda_a+k_{\mathrm{leg}}$. For E and O the cell weight is the coefficient of $T^{k_c}$ in $U=z(w)\sigma^{n/2-1}(z(w))$; for V use $V=z(w)\sigma^{n/2}(z(w))$. The half-turn fixes $V$ so only even powers occur there. For the appropriate parity $p_X$, divide $(k_c-p_X)/2$ by $K_2$. Its quotient $a$ and remainder $b$ recover the two digits and cover each slot exactly once. The key cell is $a=b=0,\mathrm X=\mathrm E$, with weight the constant coefficient of $U$.

### Factor masks and publication

Use the shifted centered sampler of Bsearch in the internal dimension. The variables in the polynomial view and root tests are the resulting coordinates $r$ and the following independently sampled primitive scalar coins. The auxiliary scalars generating the sampler shifts have no occurrence once $r$ is fixed. The evaluation coin $\upsilon$ is uniform nonzero, the scalars $\pi,s_{\mathrm U},s_{\mathrm V},\zeta_0,\zeta_1,\zeta'',\eta,\Omega_{22},\alpha$ are independent uniform nonzero, $\Omega_{12}$ and the coordinates $y_i$ are independent uniform scalars, and $\tau$ is uniform off the evaluation points. Sample $\varepsilon$ uniformly from the field excluding $0,-1$. Define the derived nonzero scales $(\eta_1,\eta_2,\eta_3)=\eta(1,\varepsilon^2,\varepsilon^4)$. All primitive scalar coin ranges, including that of $\eta$, are independently sampled. Let $F_x(T)$ be the reduced representative of $\sigma^{n/2+1}(T^x)$, computed by C6. Write $z_-,z_\circ,z_+$ for the reduced vectors of linear form coefficients at Frobenius powers $n/2-1,n/2,n/2+1$, respectively, evaluating at $\upsilon$ when used as scalars. Set
\[
 \pi_a=\pi(\upsilon^{\lambda_a}+\varepsilon F_{\lambda_a}(\upsilon)),\qquad
 s_{\rm leg}=s_{\mathrm X}\upsilon^{k_{\rm leg}},\qquad
 \gamma_c=\pi_a s_{\rm leg},\qquad
 \kappa=\gamma_{\rm key}L_\rho(\tau).
\]
Set $s_{\mathrm X}=s_{\mathrm U}$ on E and O, and $s_{\mathrm X}=s_{\mathrm V}$ on V. The U right monomials have distinct even or odd exponents $k_{\rm leg}$, identifying the class and its index. The occupied U cell exponents $k_c$ are all distinct by division by $2K_2$. The V scale is independent, and its even exponents distinguish its own right legs and cells. Thus each use of distinct right or cell monomials in the comparisons below holds with these two scales. Here $\pi_0=\pi(1+\varepsilon)\ne0$, hence $\kappa\ne0$ on valid coins. On E/O use the right mask
\[
 \vartheta_{\rm leg}
 =\upsilon^{k_{\rm leg}}(\eta_1 z_\circ+\eta_2 z_+)
   -\varepsilon^{-1}F_{k_{\rm leg}}(\upsilon)(\eta_2 z_-+\eta_3 z_\circ),
\]
and on V use $\upsilon^{k_{\rm leg}}(\eta_3 z_+-\eta_1 z_-)$. For every input coordinate $i$ including tags, use the left row $\pi_a(y_i,A_i(\tau))$ and the right column $(s_{\rm leg}(r_i+A_i(\tau))+\vartheta_{{\rm leg},i},\,s_{\rm leg}(B_i(\tau)-y_i))^\top$. Multiply each left row on the right by the hidden-basis matrix with rows $(1,\Omega_{12})$ and $(0,\Omega_{22})$, and each right column on the left by its inverse. Publish the resulting coordinate arrays in G1 and G2, respectively, the G2 search bases $[s_{\rm leg}]_2$, and the single G1 column $[\zeta'' y_i]_1$. There is one right sector and there are no alpha-scaled source-group inputs. Keep the public target-group element $[\alpha\kappa]_T$, with independent $\alpha$, and the seed and masked message. This slot preserves the protected overhead count. The decryption algorithm does not require this target-group input.

### Honest cancellation with shared scalar degrees

Write $L_a=T^{\lambda_a}$ and $R_j=T^{k_j}$. In each of the sums below use the cells with the indicated right-leg type:
\[
 W_{\mathrm X}=\sum_{c\in C_{\mathrm X}}W_c L_a R_j,\qquad
 W_{\mathrm X}^{+}=\sum_{c\in C_{\mathrm X}}W_c F_{\lambda_a}R_j,\qquad
 U^{-}=\sum_{c\in C_{\mathrm U}}W_c L_a F_{k_j},\qquad
 U^{\pm}=\sum_{c\in C_{\mathrm U}}W_c F_{\lambda_a}F_{k_j}.
\]
The multiplication is of polynomial matrix coefficients and the displayed digit polynomials. Modulo $P_T$, $U^{\pm}=\sigma^{n/2+1}(W_U)$ because Frobenius acts on the coefficients from the scalar field and multiplies in the form field.

Factor $\pi\eta$ from the matched left-right mask products. Expanding $\pi_a/\pi=L_a(\upsilon)+\varepsilon F_{\lambda_a}(\upsilon)$ and $(\eta_1,\eta_2,\eta_3)/\eta=(1,\varepsilon^2,\varepsilon^4)$ yields the following six coefficient polynomials, evaluated at $\upsilon$:
\[
\begin{array}{c|l}
i & M_i \\
0 & W_U z_\circ-W_V z_- \\
1 & W_U^+ z_\circ-W_V^+ z_- - U^- z_- \\
2 & W_U z_+-U^{\pm} z_- \\
3 & W_U^+ z_+-U^- z_\circ \\
4 & W_V z_+-U^{\pm} z_\circ \\
5 & W_V^+ z_+
\end{array}
\]
The coefficient at scalar degree $i$ is $M_i$. In particular, the two merged terms at degree 1 arise from the first scale times the twisted left digit and the second scale times the inverse-$\varepsilon$ right digit. The two merged terms at degree 3 arise from the second scale times the twisted left digit and the third scale times the inverse-$\varepsilon$ right digit. Neither merge enters degrees 0, 2 or 4. Those three degrees are respectively the original field ties.

For honest coefficients and a witness, contract each matrix and the form vectors with its witness coordinates as in the matched factor expression. The two weight polynomials are $U=z\sigma^{n/2-1}(z)$ and $V=z\sigma^{n/2}(z)$ reduced in the form field, with the latter half-turn invariant. Evaluation of the three even-degree expressions in the form field gives zero by
$U z_\circ=V z_-$, $U z_+=\sigma^{n/2+1}(U) z_-$ and
$V z_+=\sigma^{n/2+1}(U) z_\circ$. Each follows by substituting the two products and commuting the factors. Thus the three even-degree polynomials are exactly divisible by $P_T$. These identities for honest masks leave the QAP and key-weight calculations unchanged.

### Six transmitted cancellation lists

The left ordinary powers are even with maximum $n-2K_2$. The conjugate left representatives remain even and have degree at most $n-2$. The right ordinary exponents have maximum $2K_2-1$ in U and $2K_2-2$ in V. The conjugate right representatives in U have degree at most $n-1$. Thus
\[
 \deg W_U\le n-1,\quad \deg W_V\le n-2,\quad
 \deg W_U^+\le n+2K_2-3,\quad \deg W_V^+\le n+2K_2-4,\quad
 \deg U^-\le2n-2K_2-1,\quad \deg U^{\pm}\le2n-3.
\]
The inequality $n\ge4K_2$ follows from $2K_1K_2=n$ and $K_1\ge2$. Therefore the $U^-$ upper degree is at least both plus-degree upper bounds. Every $z_-,z_\circ,z_+$ has degree at most $n-1$. The six mask degrees are bounded in order by
\[
 (2n-2,\ 3n-2K_2-2,\ 3n-4,\ 3n-2K_2-2,\ 3n-4,\ 2n+2K_2-5).
\]
The three even grades are divisible by the degree-$n$ modulus as established above. Taking consecutive coefficients up to each resulting degree bound yields the list lengths
\[
 (n-1,\ 3n-2K_2-1,\ 2n-3,\ 3n-2K_2-1,\ 2n-3,\ 2n+2K_2-4).
\]
Their sum is $13n-2K_2-13$. These lengths also bound the actual honest MSM lists.

For each $i=0,1,\ldots,5$, publish one G2 list indexed by consecutive $a\ge0$ up to its length minus one. Its exponents are $(\pi\eta/\zeta'')\varepsilon^i\upsilon^a$ times $P_T(\upsilon)$ at the three even indices and times one at the three odd indices. Decryption sums or subtracts the scalar polynomial coefficients in each merged odd list, divides the even polynomials exactly, uses the resulting six coefficient lists in one signed MSM, and pairs its result with the witness-summed Y column. The result is exactly the total mask exponent; subtract it from the matched factor pairs. Padding of a coefficient list with zeros or unused high positions does not affect equality. The signed scalar coefficient operations take only additions. The six lengths have the stated total. The exponents have degree in $\upsilon$ at most $3n-3$, including the modulus factor. In formal comparisons, degree 0, 2 or 4 in the part linear in $\eta$ is now affected only by the corresponding modulus-multiple list and the corresponding actual tie. The coefficient comparison below applies to every stack in the view, with no change of rank or density hypotheses.

### Scored encryption arithmetic

This accounts for all arithmetic of the admitted finite mode. Write $S_{\rm nz}$ for the number of nonzero point coefficients traversed in preparing the QAP exponents, to which the benchmark assigns $2^{30}$. We show at most $S_{\rm nz}+3m$ variable scalar multiplications in that cost convention.

By C6, each of the two selected Frobenius maps sends each basis monomial to a polynomial with at most $s_0$ supported coefficients, and the half-turn applies signs. Evaluating both tables from the powers of $\upsilon$ therefore uses at most $2ns_0$ multiplications. The same support bound applies to the conjugated digit evaluations.

Form the two combined tables for
\[
 A_\eta=\eta_1z_\circ+\eta_2z_+,\qquad B_\eta=\eta_2z_-+\eta_3z_\circ.
\]
The third form used by the masks is $C_\eta=(\eta_3 A_\eta-\eta_1 B_\eta)/\eta_2$, by direct expansion with the existing nonzero $\eta_2$.


The row and accumulated-column maps are identities in the scalar basis. Thus there are no conversion products.

In the scalar representation write the two transformed row-weight sequences as $A^{(1)},A^{(2)}$, and the uniform matrix column as $B$, all of length $k$. For a pair of consecutive indices $u,v$ add
\[
 (A^{(h)}_u+B_v)(A^{(h)}_v+B_u)
 - A^{(h)}_u A^{(h)}_v - B_u B_v
   = A^{(h)}_uB_u+A^{(h)}_vB_v,\qquad h=1,2.
\]
Compute the sum of the row-only terms separately for the two rows and the sum of the column-only terms once per column, shared across the two outputs. The identity verifies both desired matrix products term by term. Every pair uses two main multiplications and one column correction product. A final unpaired row needs two products per column. The two row corrections take $2\lfloor k/2\rfloor$ products per evaluation root. Hence the total cost of the products and both transforms is bounded by
\[
 W_{\mathrm{mat}}
 =d\big((c_a+1)(3\lfloor k/2\rfloor+2(k\bmod2))+2\lfloor k/2\rfloor\big)=W.
\]
The two output products use the active and independent homogeneous entries of the same uniform matrix. The inactive columns have zero input coefficients and contribute zero; their actual uniform entries remain in the programmed instance. The resulting two form coefficient vectors are exactly $A_\eta,B_\eta$, with the known slot-zero homogeneous contribution. Form $C_\eta$ by its linear combination using the two precomputed ratios $\eta_3/\eta_2,\eta_1/\eta_2$, at two multiplications per input coordinate.

Partition the QAP roots into the $N+617$ Booleanity and key singleton factors and $n_{\mathsf c}$ constraint cosets. Their vanishing factors at $\tau$ are respectively $\tau-p$ and $\tau^\nu-a^\nu$ for a coset represented by $a$. Compute $\tau^{2^j}$ for $1\le j\le11$ by successive squaring. On the list of $b=N+617+n_{\mathsf c}$ factor values, ordered with singletons first, use prefix and suffix products to get their product and their outer complements. Prefix values through the singleton group and the whole list give $Z_0(\tau)$ and $Z_*(\tau)$. A first value and an end complement can be copied without multiplying by one. The full prefix uses $b-1$ products, the suffix excluding its unused first product uses $b-2$, and the $b-2$ interior complement products supply the rest. At a coset node of size $2^j$, split it into its two child cosets of size $2^{j-1}$. Each child's vanishing evaluation is the precomputed power $\tau^{2^{j-1}}$ minus the corresponding public power of a representative. The two child complements are the outer complement at the parent times the sibling vanishing evaluation. With two multiplications per internal node of a $\nu$-leaf tree, this provides all $Z_*(\tau)/(\tau-p)$ using $2(\nu-1)n_{\mathsf c}$ products after the outer pass. At $\rho$ the complement is $Z(\tau)$. The sum of all products is at most $3b-5+11+2(\nu-1)n_{\mathsf c}=2D+N+612+n_{\mathsf c}+11$, which fits the $2D+N+612+n_{\mathsf c}+16$ term. The public QAP coefficients at $p$ are encoded with the fixed multiplier $1/Z_*'(p)$. Multiplying an encoded point coefficient by its cofactor now makes the exact Lagrange contribution with one multiplication. The sixteen-multiplication allowance below covers the nine tag Booleanity coefficients and the five entries at the key point. The 612 completion variables each contribute the same three Booleanity coefficient roles as an exterior Boolean variable. Their 1836 additional scalar products are accounted for in the explicit C5 allowance. All these scalars are over $\mathbb F_q$.

The G1 factor computations use at most $(2K_1+3)(N+616)$ multiplications, including the shared hidden-basis scalar $\Omega_{12}y_i+\Omega_{22}A_i$, the two per-left-scale exponents and the extra Y-column scaling. In G2 put $U_i=B_i(\tau)-y_i$ and $V_i=r_i+A_i(\tau)-(\Omega_{12}/\Omega_{22})U_i$. Prepare $V_{\rm U}=s_{\rm U}V+A_\eta$ and $V_{\rm V}=s_{\rm V}V+C_\eta$. Computing $V$ and these vectors takes three multiplications per coordinate. With the two for $C_\eta$ this is five per coordinate. Precompute $V_{\rm U}B_\eta$ once per coordinate and the product $ab$ for each E/O leg, where $a=\upsilon^{k_{\rm leg}}$ and $b=-\varepsilon^{-1}F_{k_{\rm leg}}(\upsilon)$. The identity
\[
 aV_{\rm U}+bB_\eta=(V_{\rm U}+b)(B_\eta+a)-V_{\rm U}B_\eta-ab
\]
then gives one product per first U coordinate. The V first coordinate uses $\upsilon^{k_{\rm leg}}V_{\rm V}$, and the second coordinate for each leg uses $(s_{\rm leg}/\Omega_{22})U$. The right products thus cost at most $(6K_2+6)(N+616)+2K_2$, including the five shared products and one shared cross product per coordinate. The left bound is $(2K_1+3)(N+616)$, giving the grouped term of C5.

### Reused scale factors for the published source exponents

For the sparse powers of Amendment n1, start at the already sampled exponent $\zeta_0$. Compute $\tau^\nu$ by eleven squarings, including $\tau^2$. Advance the sparse base exponent by repeated multiplication by $\tau^\nu$. For each sparse entry also obtain the shifted entry with one multiplication by $\tau$. Together these use at most $2S_0-1$ further products. For the non-sparse list start at $\zeta_1\tau$. The gap between consecutive allowed exponents is one, except at a skipped multiple of $\nu$ where it is two. Multiply the current exponent by the already available $\tau$ or $\tau^2$ accordingly. At most $\Delta-\Delta/\nu$ further products therefore produce that list including its initial exponent. The total for both lists is at most $\Delta-\Delta/\nu+2S_0+16$. This produces the same scalar exponents with the scale factors retained throughout; each transmitted element still takes its own fixed-base generator multiplication. These recurrences also hold at $\tau=0$.

The key and non-key sparse right constants and the $J_Q+J_R$ quotient and remainder right constants are prepared once. Each associated right exponent multiplies its $\gamma_c$ by the corresponding constant, at one multiplication per slot. The search exponents are the precomputed leg scales. The mask power list uses the tabulated powers of $\upsilon$ multiplied by the constant for each of the six scalar degrees, including the monic-modulus factor exactly at degrees zero, two and four, with one multiplication per slot after combining these constants. The optional generator repeat adds no exponent work.





For the tag data of n1, obtain $L_1,L_2,L_3,L_\rho$ from the coordinate and key evaluation. The five fixed quotient numerators cost at most two products each. Their scaled first entries take at most two products each and their shifted copies one each. Including the fixed key factor, this fits 100 products. There is no direction-specific transmitted right list, and the other direction data are public system polynomials.

The fixed scalar tables and tower representatives use at most $70(n+J+1)+1000$ multiplications. In particular the preceding Frobenius-table evaluations and the two combined weight arrays use at most $2n s_0+4n$ multiplications outside the coefficient-ring transformations already counted, and the $\upsilon$ power list uses at most $3n$. The conjugate digit evaluations use at most $s_0$ products each and at most $n s_0$ in total. The left, right and cell scale tables use at most $10(2K_1+3K_2+A_c)<35n$. Reuse the already computed $\tau^\nu$ and obtain $h=(\tau^\nu)^{\Delta/\nu}$ by binary powering. Here $1\le\Delta/\nu\le D<q<2^{254}$, so at most 508 scalar products suffice. Start the two lists with $Z_*(\tau)/\zeta_1$ and $Z_0(\tau)/\zeta_1$ using the cached inverse, and multiply the preceding value by $h$ in the next $J_Q-1$ or $J_R-1$ slots. The two sparse right constants use two more multiplications with the cached inverse of $\zeta_0$. This totals at most $J+510\le2J+600$, including at $\tau=0$ by starting with the specified constants. Evaluate the monic form modulus by Horner's rule with $n$ products. Compute the powers of $\varepsilon$ from degree zero through degree five in four products after copying one and $\varepsilon$. Combine $\pi\eta/\zeta''$ with that power and, for the three even degrees, the evaluated modulus. Form $\eta_2$ and $\eta_3$ using two more products. The common scale and the six list constants, including those powers and the two derived mask scales, use at most 32 products including their reuse in the weights. The final powers of $\upsilon$ are charged per slot as above. The cofactor at $\rho$ times the public inverse derivative gives $L_\rho(\tau)$ in one product, then multiply by $\gamma_{\rm key}$ and finally by $\alpha$ for two more. The tag constants and shifts are covered by the preceding shared direction count. Thus the modulus, grade and key calculations take at most $n+35<10(n+J+10)$ multiplications. The remaining per-n coefficient is at most 52 besides $3n s_0$, with at most $12J+700$ further multiplications. Here $n=4$ and $s_0=2$, so $3ns_0=24$. Since $52n+12J+700\le70(n+J+1)+630$ and $24+630<1000$, this work fits $70(n+J+1)+1000$. Invert the bounded list of scale denominators, including $\varepsilon,\Omega_{22},\zeta_0,\zeta_1,\zeta'',\eta_2$ and the common $Z_*(\tau)$ used in n1. At most ten inversions and the additional fixed products are covered by 10,000 multiplications at the protected prime. All other operations for these arrays are additions, subtraction, or selection of entries.

The remaining finite scalar encryption terms sum to at most $V$ of C5. They include the cofactor products, shared mask forms, left and right factor multiplications, scaled power recurrences, the $(J+1)A_c+C_{\rm mask}$ correction slots, the fixed table and inversion allowances including the tower representatives, the bound $100$ for the fixed tag data, the $17N+629$ products to apply the sampler shifts and the $1836$ completion coefficient products, and the target exponentiations. Both target-group exponentiations use the same generator. Compute its multiples $2,\ldots,7$ with six successive products, and share that table. In each exponentiation scan 85 groups of three bits of its canonical 254-bit scalar, padding on the left. For every group use three squarings and at most one table product. Hence the two exponents and table use at most $6+2(85)(4)=686$ target-field products. At $276$ base-field multiplications per product, proved in Amendment search_spread, this costs at most $189336$ multiplications. The matrix bound includes both transforms, so there is no second conversion charge. The guard $W+V\le3m$ bounds the combined work throughout the admitted domain. Therefore the finite encryption uses at most $S_{\rm nz}+3m$ field multiplications, and the independently charged fixed-base source-group operations are exactly the ones on the published exponents.

### Efficiency and asymptotic choices

Amendments n1, n2 and the count amendments specify the exact finite work on every output of the designated setup of D. Each algorithm uses one seed query per live or homogeneous matrix entry and at most one key query. An inactive entry belongs to the same independent uniform seed-oracle law without being needed in these arithmetic sums. All tag variants reuse the matrix. The fixed-degree ring operations cost $O(k(\ell+1)d_R)$, and the form maps and masks cost $O(n^2+n\log n)=O(n\log n)$ for the admitted $n\le4800$. The QAP algorithms take $O(D\log D+|S|)$ as in n1. Amendment search_spread accounts for the search and fallback.

### Deterministic scored setup

The C5 scalar coefficient layout and C6 modulus and Frobenius tables are fixed public data of this scored branch, computed from the displayed constants before instance setup. Runtime Setup references them without performing field generation or copying the tables. It scans the nonzero system terms and prepares the subgroup point encodings and shifted tables in D and n1, in the stated $O(|S|+D\log D+\log q)$ work. The fixed tables are independent of the input system and encryption coins and add no ciphertext data.

### Parameter selection and Corollary 5.8

Define the amended parameter selector on the public security level, domain, and external system shape. On the protected BN254 domain with security level 100 and the external benchmark shape, use the admitted parameters, the subgroup setup of D on any admissible input, and the changed algorithms. On every other domain, security level or external shape, take the protected original selector and use its original setup, encryption and decryption at that input. This public dispatch precedes parameter calculation. Only the first branch evaluates any entry amended here. In the second branch the original bounds, norm, sampler, field and ring parameters, point and coefficient placement, group counts and search algorithm all come from the original selector. Thus neither the statement nor the proof of the protected cor:asymptotics on the second branch uses an amended entry. Apply that protected result to the second branch with its unchanged hypotheses and original $\lambda$.

The statement of Corollary 5.8 for this selector has the same four bounds and scope: for linear-size systems with $N\ge\lambda^2$ in the designated subgroup placement, size is $O(\lambda N)$ field elements, encryption costs $O(\lambda^2N/\log\lambda)$, and decryption costs $O(\lambda N\log\lambda)$ outside its search with expected $O(2^{\lambda/4}N^{1/4})$ operations in the search. On the first branch $(\lambda,N)=(100,391693)$ is a single point. The explicit ciphertext count and the finite work proofs bound the costs on this branch uniformly over all admissible parameters, systems of that shape, and placements used in the cost statement. All ciphertext arrays and transform lengths are uniformly bounded by the shape and guards. Every allowable system has at most $1692(2\cdot2047+1)(391693+1)$ field coefficients in its ordinary form description, so even counting zero coefficients gives a fixed uniform bound on linear form work. All scalar and group operations outside the search use the fixed number of arrays, transforms and coefficients proved here. The elementary coefficient algorithms and the protected group implementation are over fixed finite fields, with finite worst-case costs per listed operation. The ordinary search has a fixed cap $B_{\mathrm{search}}<q/2$ and the fallback has cap $q$. Each uses the bounded traversals in Amendment search_spread. Uniform bounds also follow directly from the expected search estimate using $g^2\le2^{200}2^\lambda$. Divide the four uniform costs by the corresponding positive scales at $(100,391693)$ and take the maximum with the original branch's constants. This yields uniform constants for the four bounds throughout $N\ge\lambda^2$.

Targets proves correctness and extraction for every admissible prescribed placement.

### Algebraic and reduction interfaces

For the Moore property, let $A$ be a field automorphism with fixed field $\mathbb F_q$. For any $d$ elements $x_i$ independent over $\mathbb F_q$, the $d$ rows of values $A^j(x_i)$, $0\le j<d$, are independent over the extension. Induct on $d$, with $x_1\ne0$ for $d=1$. If the square matrix had a nonzero kernel on the $i$ index, permute indices and normalize a nonzero coefficient to $c_d=1$. Apply $A$ to the equations for $j=0,\ldots,d-2$ and subtract the equations for $j=1,\ldots,d-1$. This gives a kernel relation with coefficients $A(c_i)-c_i$ on the $d-1$ independent elements $A(x_i)$, $i<d$, across $d-1$ successive powers of $A$. By induction all these differences vanish. The coefficients then belong to the fixed field, contradicting the equation at $j=0$ and the original independence. This gives the needed consecutive statement with $A=\sigma$, whose fixed field is $\mathbb F_q$.

Here is the full classification argument for the actual field ties of Amendment C7 with the specified $z$. Let $W_c$ be symmetric, pass the Booleanity tests, and satisfy the original three ties, with row space $\mathcal V$ of dimension $d\le3$ containing no kernel vector. The zero-dimensional case has zero stack. Let the columns of $U_*$ over $\mathbb F_q$ be a basis of $\mathcal V$, with rows $u_i^\top$. These rows span $\mathbb F_q^d$. For $s$ in $\mathcal I_*=\{n/2-1,n/2,n/2+1\}$, put $h_s=U_*^\top\sigma^s(z)$, and put $h_0=U_*^\top z$. Injectivity of $z$ on $\mathcal V$ means the entries of $h_0$ are independent over $\mathbb F_q$. In particular $d\le n$, and the Moore property proved above gives that the three $h_s$ span over $\mathbb F_{q^n}$. Write $W_s$ for $W_U,W_V,\sigma^{n/2+1}(W_U)$ in the indicated order. Each $W_s$ has its rows and columns in the extension of $\mathcal V$, so $W_s=U_* X_s U_*^\top$ for a unique symmetric $X_s$. Indeed a left inverse $L_*$ of $U_*$ exists, and $X_s=L_*W_sL_*^\top$; projections back to $\mathcal V$ act identically on the columns and rows. The ties give $X_s h_{s'}=X_{s'}h_s$. If $\sum_s a_sh_s=0$, then $(\sum_s a_sX_s)h_{s'}=0$ for every $s'$, and spanning gives $\sum_s a_sX_s=0$. Thus there is a linear map $X$ with $X(h_s)=X_s$. The trilinear form $C(h,u,v)=u^\top X(h)v$ is symmetric in the last two slots and in the first and last slots by the ties, initially on spanning $h_s$ and then on all vectors by linearity. It is therefore fully symmetric. Each Booleanity test gives $C(h,u_i,u_i-u_0)=0$ on the spanning $h_s$, hence on all $h$. The identities $X_s=\sigma^s(X_{n-s})$ for $s=n/2-1,n/2$ follow from the relation between the first and third matrices and because $W_V$ has even $T$-degrees and $\sigma^{n/2}$ fixes the scalar coefficients, as $U_*$ and $L_*$ have field entries fixed by $\sigma$.

First suppose $u_0\ne0$. Extend $l_0=u_0$ to a basis $l_0,\ldots,l_{d-1}$ chosen from the rows. For each $\delta\in\{0,1\}^{d-1}$, let $p_\delta$ satisfy $l_0^\top p_\delta=1$, $l_j^\top p_\delta=\delta_j$ for $j>0$, and set $w_\delta=U_*p_\delta$. Symmetry lets any repeated positive index in $C(l_i,l_j,l_k)$ be reduced via the test replacing one occurrence by $0$. Hence those values depend only on the set of positive indices present. Conversely the cube of the linear functional $p_\delta$ takes the value $\prod_{i\in A}\delta_i$ for this set $A$, and all sets occur since $d-1\le2$. The matrix of these values indexed by $A,\delta$ is invertible: indexing $\delta$ by its support gives the subset-incidence matrix, triangular with diagonal 1 in any inclusion-compatible ordering. Therefore
\[
 X(h)=\sum_\delta c_\delta(h^\top p_\delta)p_\delta p_\delta^\top
\]
for coefficients in the extension field. The squares $p_\delta p_\delta^\top$ are independent by the same evaluation matrix, now on pairs of basis vectors since $d-1\le2$. Write $z_\delta=z(w_\delta)=h_0^\top p_\delta\ne0$. Comparing coefficients of the squares in $X_s=\sigma^s(X_{n-s})$ gives $c_\delta\sigma^s(z_\delta)=\sigma^s(c_\delta)z_\delta$ for the two shifts $n/2-1,n/2$ that differ by one. Hence $c_\delta/z_\delta$ is fixed by $\sigma$, by composing one of the two fixing automorphisms with the inverse of the other. The Frobenius fixed field is $\mathbb F_q$. Write it as $\chi_\delta$. Returning from the matrix restriction gives $W_s=\sum_\delta\chi_\delta z_\delta\sigma^s(z_\delta)w_\delta w_\delta^\top$. In particular the first two polynomial representatives give the stack $\sum_\delta\chi_\delta\mathbf H(w_\delta)$.

Let $f$ be any field-linear test that vanishes on the cells. It vanishes on the $W_s$. Put $Q_*=\sum_\delta\chi_\delta f(w_\delta w_\delta^\top)p_\delta p_\delta^\top$, a matrix over $\mathbb F_q$. The vanishing gives $h_0^\top Q_* h_s=0$ for all three $s$, hence $h_0^\top Q_*=0$. Independence of the entries of $h_0$ over $\mathbb F_q$ implies $Q_*=0$, so independence of the squares implies $\chi_\delta f(w_\delta w_\delta^\top)=0$ for every $\delta$. Apply this to all Booleanity tests to deduce that any nonzero coefficient is on a Boolean assignment. If every external constraint test passes, apply the same argument to them to see that each supported assignment is a witness. In any representation by honest stacks of Boolean assignments in $\mathcal V$, the assignments equal some $w_\delta$ because their evaluations on the chosen basis fix their $p_\delta$. Hence the same test argument applies to any such representation.

If $u_0=0$, take any basis $l_1,\ldots,l_d$ from the other rows. Booleanity implies $C(h,l_i,l_i)=0$, so by symmetry every coordinate of the trilinear form with a repeated index vanishes. This gives zero if $d<3$. For $d=3$ its only possible value on distinct indices is a shared scalar $c$. Evaluating $X_s=\sigma^s(X_{n-s})$ on pairs of different basis vectors gives $c\, h_s=\sigma^s(c)h_0$ in the basis $l_1,l_2,l_3$, since $h_s$ is obtained from $h_0$ by Frobenius and the basis is over $\mathbb F_q$. If $c\ne0$, the first two consecutive vectors $h_s$ would both be proportional to $h_0$, impossible by the Moore independence of the three vectors in dimension three. So again $X=0$, and the stack vanishes. This proves the classification clauses, including that a nonzero usable stack in the stated case has a witness in its row space.

The universal rank and inverse clauses of $\mathrm{lem:heavy}$ for the raw-heavy cutoff and actual Euclidean instance are proved in Amendment msis_bound. The good-mark ledger instead uses the charged cutoff and the separate usable-mark lemma. For the packing clause, write $x\bmod q=a v$, $a\ne0$, for the kernel vector $v$. In either shortness convention $x_0=0$ since $v_0=0$ and $|x_0|<q$. Packing copies each of the $N_\star$ coordinates once and inserts zeros. It commutes with reduction, so $A\hat x=aA\hat v=0\bmod q$. For every infinity-short $x$ this gives $0<\|\hat x\|_\infty=\|x\|_\infty\le\beta$. For every Euclidean-short $x$ it gives $0<\|\hat x\|_2=\|x\|_2\le B_{\rm E}$. Only the second problem is costed.

### Degree, view and recovery gradients

Fix the seeded matrix and hence the form coefficients. For source exponents $a$ in G1 and $b$ in G2 include their generators. A guess-free target expression is
\[
 \mathsf E=\sum_{a,b}D_{ab}\,a b+D_K\alpha\kappa .
\]
The coefficients are fixed scalars. No source exponent uses $\alpha$. The factor $\varpi=\Omega_{22}\zeta_0\zeta_1\zeta''\varepsilon$ clears all denominators in every paired product. For degree accounting put $e_*=1$, since C6 uses one-variable representatives of degree below the form dimension. The degree of $\pi_a$ is at most $n+e_*$: the ordinary and conjugated left degrees are each at most $n-1$ and the two independent scalar factors are $\pi,\varepsilon$. The QAP factors have degree below $D$, and the hidden-basis matrix supplies at most one further factor. The sparse and shifted G1 powers have degree at most $D$ including scale, and the Y exponent has degree two. The fixed degree bound for G1 is therefore $d_1=D+n+2+e_*$. The degree of $\gamma_c$ is at most $n+2+2K_2$, since the right scale has ordinary degree at most $2K_2-1$ plus its one independent scalar. The key scale still has degree three.

The cleared sparse correction bases, of polynomial degree at most $D$, have degree at most $D+n+8+2e_*K_2$, which is at most the combined-list bound below since $D\ge4$. For the non-sparse list the polynomial part has degree at most $2D-2$ by P1 and the chunk domain. The cell scale and remaining clearing factors give at most $2D+n+4+2e_*K_2$. The first and second right coordinates before the masks have degree at most $D+n+6+2e_*K_2$ after clearing, by $k_{\rm leg}\le n-1$, the degree below $D$ of the QAP polynomials and the linear hidden-basis inverse. Each right-mask term is a leg polynomial of degree at most $n-1$ in $\upsilon$ times a form of degree at most $n-1$, multiplied by $\eta\varepsilon^i$ with $0\le i\le4$. Its cleared degree is at most $2n+8$ including the five clearing factors. A cancellation basis has degree at most $3n-3$ in $\upsilon$, with scalar factors $\pi\eta\varepsilon^i/\zeta''$, $0\le i\le5$. After clearing $\zeta''$ and including the other four clearing factors its degree is at most $3n+8$. Search bases have cleared degree at most $n+5$. Since $2n\le D$, all G2 exponents after clearing fit $d_2=2D+n+6+2e_*K_2$. The cleared key terms fit $D+8$. The product degree before a guessed-operand factor is at most $d_1+d_2=3D+2n+8+e_*(2K_2+1)$. C5 directly checks $K_1\ge K_2+1$. Thus this bound is at most $d_f=3D+2n+2K_1+7$. The extra guess factor of degree one and all listed separate bounds fit $(q-D)\varepsilon_f$ by its protected formula. The search coordinates enter only linearly, within the same degree bounds.

For any fixed $r$, the valid scalar coin sets are independent with sizes at least $q-D$, including the two exclusions on $\varepsilon$ and the $D$ exclusions on $\tau$. The clearing factor is nonzero there. The product-set bound proved in Targets shows that an identity holding on all valid coins is a polynomial identity after clearing, because $d_f<q-D$ by P5 and $\varepsilon_f=(d_f+60)/(q-D)$. A nonidentity has coincidence probability at most $d_f/(q-D)\le\varepsilon_f$. At an identity $\mathsf E=\chi\kappa$ the coefficient of $\alpha$ gives $D_K=0$, since $\kappa$ is a nonzero polynomial. All stack comparisons henceforth use only the plain factor sector.

Write the two transformed left exponents as $F_1^{a,i}=\pi_a y_i$ and $F_2^{a,i}=\pi_a(\Omega_{12}y_i+\Omega_{22}A_i)$. The right exponents are
\[
 H_1^{\mathrm{leg},j}=\ell_{\mathrm{leg},j}
       -(\Omega_{12}/\Omega_{22})s_{\rm leg}(B_j-y_j),\qquad
 H_2^{\mathrm{leg},j}=s_{\rm leg}(B_j-y_j)/\Omega_{22},
\]
where $\ell_{\mathrm{leg},j}=s_{\rm leg}(r_j+A_j)+\vartheta_{\mathrm{leg},j}$ is independent of the hidden basis. No other G2 input contains a hidden-basis variable. For any G1 input $a$ denote its evaluation at $\Omega_{22}=0$ by $\widetilde a$; for $F_2^{a,i}$ this is $\Omega_{12}F_1^{a,i}$. Take the part of the Laurent identity with $\Omega_{22}^{-1}$ and positive degree in $\Omega_{12}$. Cancel its common factor $-\Omega_{12}/\Omega_{22}$. The resulting identity is
\[
 \sum_{a,\mathrm{leg},j}\delta_{a,\mathrm{leg},j}\,\widetilde a\,s_{\rm leg}(B_j-y_j)=0,
\]
where $\delta_{a,\mathrm{leg},j}$ is the coefficient of the pair with $H_1^{\mathrm{leg},j}$, subtracting the matched coefficient of $F_2^{a,i},H_2^{\mathrm{leg},j}$ if its G1 input is $F_1^{a,i}$. This follows because only a second left coordinate produces a positive $\Omega_{12}$-degree when paired with $H_2$. Substitute $y_i=B_i(\tau)+z_i$ with independent indeterminates $z_i$. Then $B_j-y_j=-z_j$, so the coefficient of $z_{j_0}$ is $-\sum_{a,\mathrm{leg}}\delta_{a,\mathrm{leg},j_0}s_{\rm leg}\widetilde a(B)$ and is zero. Any $z_i$ term of $\widetilde a(B+z)$ contributes degree two, hence cannot enter. The fixed index is $j_0$; no factor $B_{j_0}$ remains.

The left-input types in the sum are $1,\zeta_0 p(\tau),\zeta_1\tau^v,\zeta''B_i,\pi_a B_i,\Omega_{12}\pi_a B_i$, separated by degrees in $\zeta_0,\zeta_1,\zeta'',\pi,\Omega_{12}$. The polynomials $p$ include the sparse powers and the fixed quotient difference polynomials. In the first four types the monomials $s_{\rm leg}=s_{\mathrm X}\upsilon^{k_{\rm leg}}$ distinguish the legs in each kind. The $\zeta_1$ powers are distinct and the $B_i$ are independent by their $d_j$ values. The polynomials in the $\zeta_0$ type need not be independent: the identity says for each leg and right coordinate $j_0$ their coefficient-weighted sum is the zero polynomial in $\tau$. In this type each $\widetilde a$ is the full first input independent of $y$ and the hidden basis, so its aggregate ordinary pairing with that $H_1^{\mathrm{leg},j_0}$ vanishes at every coin and every $r$. For the last two types use the constant term in $\varepsilon$, giving the distinct cell monomials $\pi s_{\mathrm X}\upsilon^{k_c}$. For each of their coefficients and each $j_0$, the relation is linear in $B_i(\tau)$; evaluating the polynomial relation at $d_i$ isolates its $i$-th coefficient by Amendment D. Thus the matched factor coefficients agree individually and all unmatched first-right terms cancel identically as sums, which is sufficient both for the class comparison and the derivative. Formal projection onto first-left factors continues to respect formal equality and receives no contribution from the $\zeta_0$ type.

In the multidegree with one $\pi$ and zero degrees in $\zeta_0,\zeta_1,\zeta''$ and net hidden-basis degree, the pairs are the matched factor products, first-left pairs with the search bases and generator, the correction lists in two matching inverse-scale classes, and the Y column with cancellation bases. This enumeration follows by checking the degrees of the published exponents: the left first factors have one $\pi$, the left second also has one hidden-basis degree, and the three other nonconstant left types carry only one of the three scales. The right factor scales and correction types above are their only complementary types. The left-generator pair with any published right exponent of degree one in $\pi$ has an inverse scale and cannot enter this class. Define $W_c$ by matched factor coefficients, and $u_c$ by minus the first-left search-pair coefficients. The class identity is
\[
 \sum_c\gamma_c b_c+\Phi_*=\chi\kappa,\qquad
 b_c=y^\top(W_cr-u_c)+y^\top(W_c-W_c^\top)A(\tau)
              +(P_{W_c}+Z_c h_c+Z_0 R_c)(\tau).
\]
Here the two correction types produce $Z_c h_c+Z_0R_c$ with allowed $R_c$, by the residue-preserving monic division proved in n1. The term $\Phi_*$ collects the masks from the factor products, the Y cancellation products and the first-left generator pairs. It is free of all $s_{\mathrm X}$. Taking the constant term in $\varepsilon$ and the coefficients of the distinct $\pi s_{\mathrm X}\upsilon^{k_c}$ gives $b_c=0$ except at the key cell, where $b_c=\chi L_\rho$. The original identity then also gives $\Phi_*=0$.

For each $c$, the linear coefficient in $y$ at $d_0$ gives $W_c r=u_c$. The same comparison at $\rho,d_i$ shows $W_c-W_c^\top$ vanishes on the spanning vectors in Amendment D, hence $W_c$ is symmetric. The constant coefficient gives $\deg Z_c h_c\le2D-2$ since the $P_{W_c},Z_0R_c,L_\rho$ terms have that bound. Thus $\deg h_c<D$ for a non-key cell or $<D-1$ in the key cell. The QAP identities in Amendment D give all Booleanity and constraint tests, with the ordinary or keyed vanishing factor as applicable. In particular the Booleanity tests follow first by checking the $d_i$, where the key polynomial is zero. In the key cell evaluate then at $\rho$ where the two vanishing factors are zero. The Booleanity equalities reduce $P_{W_c}(\rho)$ to $(W_c)_{\mathsf b_1,\mathsf b_2}$ in the new key evaluation. Therefore $(W_c)_{\mathsf b_1,\mathsf b_2}=\chi$. In the part of $\Phi_*$ linear in $\eta$, take each coefficient at degrees $0,2,4$ in $\varepsilon$ separately. By the displayed expansion the mask part there is $\pi y^\top M_i(\upsilon)$. The only other terms at those degrees are Y pairs with the corresponding list of multiples of $P_T(\upsilon)$, since the other lists have odd degrees and generator pairs have zero degree in $\eta$. These are polynomial coefficient comparisons on the independently sampled primitive coins, as justified by the clearing and degree bounds. Comparing the $y_j$ coefficients and substituting the form generator for $\upsilon$ gives all three actual ties from the honest cancellation derivation.

If $r'$ replaces $r$, the coefficient-matching result shows the difference in the target value is $\sum_c\gamma_c y^\top W_c(r'-r)$, because no other exponents depend on $r$. Thus the identity remains valid throughout its prescribed locus. If all stacks are zero, it holds formally at every $r'$ and the key corner forces $\chi=0$. If an identity is formal for all $r$, its equations $W_c r=u_c$ for every $r$ force all $W_c=0$ and again $\chi=0$. A difference of source expressions pairs with the other source generator to an expression of zero stack. If it vanishes identically at any fixed $r$, this argument says it is formally zero, so formally different source expressions have the stated coincidence bound. This proves the view clauses with the new corner and one actual sector.

The formal derivative of the target expression with respect to the search coordinates, for a marked identity, is the vector $\sum_c\gamma_c W_c^\top y$. To compute it use the private evaluation and reverse accumulation of the reduction. At each recovery point project the G1 input polynomials by setting $\Omega_{12}=\Omega_{22}=0$ and taking the part linear in $\pi$; these are exactly the first left coordinates. This is a linear projection and therefore respects formal equality of G1 expressions. The derivative of a G2 leaf is nonzero only for a first right coordinate and is $s_{\rm leg}$ times the corresponding coordinate vector. The matched $F_1,H_1$ coefficients are precisely the coefficients of the projected product in the derivative. Since unmatched first-right coefficients vanish for a marked identity, this is its full stack gradient. Formally equal targets have zero difference stack and the same gradients; formally equal G2 inputs also have equal derivative records by pairing their difference with a first-left input and applying the zero-stack result. The projected gradients always lie in the marked row space. For a nonzero linear functional on it that vanishes on a given proper subspace, the derivative polynomial after dividing by $\pi$ is nonzero: take its degree-zero coefficient in $\varepsilon$ and the distinct monomials $s_{\mathrm X}\upsilon^{k_c}y_i$. Its degree is at most $n+2+2K_2$, establishing the recovery comparison used in Targets. The optional empty alpha sector has identically zero stack and gradients.

The running time with the revised exponent lists has the bound
\[
 t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT},\qquad
 C_R=8I+3L+2C_{\rm post}+C_{\rm set}+C_{\rm desc},
\]
with $I$ for computing the initial exponents at one point, $C_{\rm post}$ for processing one tried expression, $C_{\rm set}$ for fixed transcript initialization, and $C_{\rm desc}$ for the description. Here $I,C_{\rm post},C_{\rm set},C_{\rm desc}$ are the costs for the revised exponent lists, and $C_R=O((N_\star+n)D+\mu)$. We give the dependence on the form indices explicitly.

The per-call bound can be checked by the following implementation in the reduction's unit-operation model. Keep per group a table of assigned exponents indexed both by label and by field value, and a label table status for excluded strings. Both allocated and excluded strings are keys of the same label table, so unused-string sampling excludes both. A label record includes its value at the independent test point and a reference to its first expression node, if any. The reference or zero record is kept on repeated assignments. For an unclassified operand in an addition, scalar product or pairing, keep counters of the remaining exponents and unclassified strings in its group. Draw an integer uniformly below the latter count and compare it to the former count to decide membership. If it is a label, sample a uniformly unused exponent. Insert the relevant forward and reverse entries and update the counts. A rejection only writes its status and updates the unclassified-string count. This gives at most eight operations per unclassified operand: one status lookup, one integer sample and comparison, one exponent sample, two insertions and two counter updates. The conditional laws follow from a uniform injection after the already assigned and excluded labels have been fixed. Record-less labels in answered calls use the common zero expression, at most two further record writes per call.

For a result, allow at most 24 main operations. This includes two lookups of operands and up to three arithmetic operations each at the true and private test points. A result-label lookup, a fresh unused string sample when needed, and the two table insertions use at most four more. Updating both counts uses two. Allow six writes for an expression node (operation tag, operand references, scalar operands if needed, and result reference). The remaining four cover the private-value comparison, recording the first differing target pair, advancing the expression-log index, and checking or recording eligibility for name calls. A name call uses the same routine for negation, and then returns the two labels, with at most two label writes. It is rejected if the input's eligibility flag is absent. Repeated name calls return the already assigned opposite exponent label. An insertion at a known exponent leaves the old reverse entry in place and the private comparison uses its stored record.

For the at most six recovery passes, the forward evaluation at each point takes at most three arithmetic operations per logged gate. The private test point above uses the full exponents. At recovery points, the projected first-left values and the single-sector first-right derivative leaves are prepared before the call loop as described above. Only the right operand of a pairing can contribute a derivative in $r$, as every G1 value is independent of $r$. For each of the at most two trial expressions, traverse the resulting straight-line expression log backwards. A sum or scalar multiplication adds the adjoint times the corresponding scalar derivative to the adjoint of each predecessor. A pairing uses the evaluated first operand as its derivative with respect to the second. For a predecessor that is an input leaf, skip it if its derivative is zero in the current sector. Otherwise it is a first right coordinate with derivative equal to one prepared field scalar times the coordinate vector for its index $j$; directly accumulate the adjoint contribution times this scalar in coordinate $j$ of the gradient. This is at most three field operations for each of two precursors: a product by the gate derivative, an additional product for a leaf, and an accumulation. A non-leaf involves just the first product and accumulation. The references in the stored log give direct accesses to indexed registers, and each field operation computes its result in its destination register. Neither uses a label-table lookup. Initialize all node adjoint registers to zero before each reverse pass, using one field write per node and pass, then set the starting adjoints for the trial. These updates compute the derivatives by the chain rule in reverse order. Each recovery point therefore costs at most $3+2(6+1)=17$ operations per call for both expression trials. Initializing the output vectors and the at most two starting adjoints per trial is fixed postprocessing. Including six passes, the call bound is at most $24+2\cdot 8+2+2+6\cdot17=146\le148$. A fresh key-oracle answer takes one lookup, sample and insertion. A fresh seed-oracle answer replaces its one sample by $d_R$ coordinate samples. This gives $(d_R+5)Q_H$ when each oracle has at most $Q_H$ queries.

Only fixed inputs and setup change. The public dense matrices, digit spectra and fixed division data take $O(n^2)$ field elements of description. Applying the dense table maps at each private point takes $O(n^2)$ operations, within $O(nD)$. Computing the initial exponents at each of at most eight points evaluates $O(N_\star)$ degree-below-$D$ QAP polynomials, advances powers through lengths $O(D+n)$, and forms the $O(nD)$ scalars in the split QAP group arrays. For the mask vectors, naive transposed ring multiplication takes $O(nd_R+nN_\star)$ work, bounded by $O(nD+nN_\star)$ since $d_R\le n\le D$. Source factor entries take $O(nN_\star)$ further operations. For postprocessing, apply the full form map to at most three vectors per sector by naive ring multiplication and solve a fixed-width linear system. The same $O(nD+nN_\star)$ bound covers this before LIFT. Initialization queries and stores the same ring entries and creates the group label records with at most $O((N_\star+n)D+\mu)$ operations, including masking. The fixed instance QAP polynomials and form indices fit the same size as advice in the protected cost model. Hence $C_R=O((N_\star+n)D+\mu)$. The lifting step is called at most twice, once per tried expression. This establishes the bound above and the stated $t+O(Q+d_R Q_H+\mu)+\operatorname{poly}(D,\log q)$ specialization.

This accounts for the background list for the forms and weights block. The generic record and mark bounds depend on the degree, view, sampler and label counts. The degree and view properties needed for the repacked construction are proved above. The extractor sketches only use the coefficient arrays of the left and right factors, independently of the internal representation of the form list.


## Amendment P1

Require $\Delta\le D$, $J=\lceil(D-1)/\Delta\rceil+\lceil\nu n_{\mathsf c}/\Delta\rceil$, $J'=1$, $\nu\mid\Delta$, and $n\le D$. These are $J_Q$ quotient chunks of length $\Delta$ spanning $[0,D-1)$, and $J_R$ remainder chunks spanning $[0,\nu n_{\mathsf c})$. The quotient right multiplier has degree $D$; the remainder right multiplier has degree $D-\nu n_{\mathsf c}$. A complete allowed interval therefore produces terms of degrees at most $2D-2$ and $D-1$, respectively, when truncated at the supported coefficient lengths. The formal comparison permits every padded position. The ceiling definition gives $(J_Q-1)\Delta<D-1$. This bound on the integer highest quotient shift is at most $D-2$, so its right source polynomial part has degree at most $2D-2$. Likewise the highest remainder shift satisfies $(J_R-1)\Delta<\nu n_{\mathsf c}$, so its right source polynomial part has degree below $D$. The bounds in C7 apply before imposing any honest coefficient restrictions. All shifts are multiples of $\nu$.

## Amendment n1

There are
\[
 n_1=(2K_1+1)(N+616)+2\lceil(D-1)/\nu\rceil+\Delta-\Delta/\nu+10
\]
transmitted G1 elements. Use the single factor sector, field mask bases and Y column of C7. Let $S_0=\lceil(D-1)/\nu\rceil$ and
\[
 I_0=\{0\le a<D-1:\nu\mid a\},\qquad
 I_0^*=I_0\cup\{a+1:a\in I_0\},\qquad
 I_1=\{0\le a<\Delta:\nu\nmid a\}.
\]
Send $P_a^0=[\zeta_0\tau^a]_1$ for $a\in I_0^*$, and $P_a^1=[\zeta_1\tau^a]_1$ for $a\in I_1$. There are $2S_0$ sparse entries because $\nu\ge2$, and $\Delta-\Delta/\nu$ non-sparse ones since the chunk width is a multiple of the coset size. Use $Z_c=Z_*$ in the key cell and $Z_c=Z$ elsewhere. Send one $B_c^0=[\gamma_c Z_c(\tau)/\zeta_0]_2$ per cell and two families of bases
\[
 B_{c,j}^{Q}=[\gamma_c Z_*(\tau)\tau^{j\Delta}/\zeta_1]_2\quad(0\le j<J_Q),\qquad
 B_{c,j}^{R}=[\gamma_c Z_0(\tau)\tau^{j\Delta}/\zeta_1]_2\quad(0\le j<J_R).
\] The factor arrays, search bases and cancellation arrays are those of C7, each once. Add the tag quotient difference bases below and then apply the same optional existing-generator parity padding, computed as one scalar multiplication by one. Send the seed, the one element $[\alpha\kappa]_T$, and the masked message. There is exactly one fixed-base generator multiplication per transmitted group slot and one more in GT for the key. All scalar exponents use the displayed fixed factors and tabulated powers, with constant work per exponent.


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
Each numerator vanishes at all QAP points: $A_i$ has nonzero point values only at its own tag point and $\rho$, and $L_{3-i}$ only at the other tag point; two distinct tag coordinate polynomials overlap only for tags one and two at $\rho$, where the product with factor two is $2c_*^2=1$. The degrees of these quotients are at most $D-2$. Send $[\zeta_0 F(\tau)]_1$ and $[\zeta_0(\tau-\rho)F(\tau)]_1$ for each of these five fixed polynomials. These are the ten additional left slots. All remaining tag correction operands use the ordinary sparse and non-sparse powers and already counted right bases.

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



For $i=1,2$ compute $Q_i=(UA_i/Z_*)G_w$, of degree at most $D-2$. Write $Q_i^0,Q_i^1$ for its parts on powers divisible and not divisible by $\nu$. From the sparse powers and their one-step shifts obtain
\[
 D_i^0=[\zeta_0 Q_i^0(\tau)]_1,\qquad
 D_i^{0,+}=[\zeta_0(\tau-\rho)Q_i^0(\tau)]_1 .
\]
The shifted MSM is followed by subtraction of $\rho D_i^0$. For each quotient chunk form the precomputed witness-direction operand
\[
 D^1_{i,j}=\sum_{\substack{a\in I_1\\j\Delta+a<D-1}}[X^{j\Delta+a}]Q_i^1\,P_a^1 .
\]
It is added to the baseline quotient operand if $b_i=1$. The quotient family of right bases restores $Z_*Q_i^1$ upon summing the chunk pairings. The remainder operands are reused for each variant.

At the sparse operands add $\sum_i b_i D_i^0$ for the key and $\sum_i b_iD_i^{0,+}$ for the other cells, along with the existing fixed entries for $F_v$ and its shift. The non-key operand still receives $d_v P_0^0/Z(\rho)$. Therefore the added sparse terms give $\gamma_c Z_*\sum_i b_i Q_i^0+\gamma_c Z_*F_v$ at each cell. Along with the non-sparse terms and the baseline, these are exactly the required subtractions $P_v-d_vL_\rho$ and $P_v$ in the key and other cells.

### A single combination at any tag

Put $U_*=(D-1)+\nu n_{\mathsf c}$. For the completed ordinary assignment $w$ and $v_0=(w,0,0,t)$ the key corner is zero. By D the exact quotient $G_{\rm base}=P_{v_0}/Z_0$ is $Z_{\mathcal K} h+R_w$. Use ordinary monic division in each residue modulo $\nu$: since $Z_{\mathcal K}$ is in $\mathbb F_q[X^\nu]$, both the quotient and remainder operations preserve each residue. Write $h=h^0+h^1$ for its parts with zero and nonzero residue. The witness condition makes $R_w$ have only nonzero residues. The two sparse left operands are evaluations of $\zeta_0 h^0$ and $\zeta_0(X-\rho)h^0$ with the corresponding powers and the fixed $-\rho$ shift. For each full variant, apply the sparse adjustments above and pair against the weighted key and non-key lists $B_c^0$. Independently compute chunk MSMs of the coefficients of $h^1$ and $R_w$ into the existing non-sparse left powers. Add the selected direction operand $D^1_{i,j}$ to each quotient chunk and pair against the weighted $B^Q_{c,j}$ list. Pair the remainder chunks against the weighted $B^R_{c,j}$ list. Their sum evaluates $Z_* (h^1+\sum_i b_iQ_i^1)+Z_0R_w$, with cell weights and scales. Together with the sparse terms it provides exactly the polynomial subtractions required in each cell.

For formal comparisons, arbitrary polynomials with the available nonzero-residue support multiplied by $Z_*$ may be absorbed into $Z_c h_c$: for a non-key cell use $Z_*=(X-\rho)Z$. For the family multiplied by $Z_0$, divide its nonzero-residue polynomial part by $Z_{\mathcal K}$ and absorb the quotient by the same identity. Its remainder has degree below $\nu n_{\mathsf c}$ and nonzero residues. These facts give the extraction view with the same allowed remainders; the degree of the actual $h_c$ in an identity follows after comparison with $P_{W_c}$ and $L_\rho$ as in C7. They hold at every admissible prescribed point choice. For points outside the finite subgroup one computes the same $G_{\rm base}$ and direction polynomials by general polynomial interpolation and exact division. Products, interpolation and monic divisions can use power-of-two FFTs with block splitting and doubling-precision inversion. There are no additional ciphertext inputs for this implementation.

For each right leg, form the two weighted left operands by summing $\xi_c(v)$ times the witness-summed G1 factor of its left leg over the cells at this right leg. Pair them with the two witness-summed right coordinates. In the resulting sum the hidden basis cancels, the two antisymmetric terms $y(v)A_v-A_v y(v)$ cancel, and the masks are subtracted with the cancellation MSM of C7 paired against the witness-summed Y. The earlier polynomial subtractions remove all $P_v$ terms except the stated key corner. The first weighted left operand alone is the sum of the left first coordinates; pairing it separately with the search base $s_{\rm leg}$ at each right leg and summing gives
\[
 \Psi_v=[\psi_v]_T,\qquad \psi_v=y(v)\sum_c\gamma_c\xi_c(v).
\]
The full corrected sum is
\[
 \Lambda_v=[d_v\xi_{\rm key}(v)\kappa+r(v)\psi_v]_T .
\]
To evaluate just $\Psi_v$ there is no use of the second factor coordinate, QAP correction or cancellation.

### Finite work of the scalar baseline

For the scored subgroup placement put $M=2^{22}$, $L=2M$, and choose a public scalar $c$ of order $2L$. Then $c\mathcal H_L$ and $\mathcal H_M$ are disjoint. The public system representation can include the fixed interpolation scalars and tables used below. They depend only on the selected points and field and are determined when the system is encoded. They add no group element or field value to the ciphertext.

For the ordinary polynomials $F=A_{(w,0,0,0)},B_{(w,0,0,0)}$, partial fractions give
\[
 F(X)=\frac{Z_*(X)}{X^M-1}
      \sum_{j=0}^{M-1} X^j\sum_{p\in\mathcal P}\frac{F(p)p^{-1-j}}{Z_*'(p)} .
\]
Indeed the partial fraction identity for $F/Z_*$ holds by evaluation at all QAP points, and multiplying each term by $X^M-1$ gives the geometric sum because $p^M=1$. Store each public point coefficient divided by $pZ_*'(p)$ in the public QAP representation. Summing the stored terms selected by the Boolean witness now gives the input weights directly, including the factor $p^{-1}$, with additions only. This keeps the coefficient support and the subsequent arithmetic identity unchanged. Keep the encryption tables of C7 as well. The additional deterministic public table for decryption requires no ciphertext slots, and the encryption schedule and its C7 work bound use the original tables.

For each polynomial use one length-$M$ transform for the coefficient array and one on each of the two cosets of $\mathcal H_M$ in $c\mathcal H_L$. Coefficient scaling costs at most $4M$ multiplications across both polynomials. Before adding the third tag, compute $G_w(x)$ on $c\mathcal H_M$: multiply the sum of the two numerators by $Z_*(x)/((x^M-1)U(x))$ and add the public correction $(L_1(x)+L_2(x)+c_*L_\rho(x))/U(x)$. Apply the unnormalized inverse of length $M$ and multiply coefficient $j$ by the fixed $c^{-j}/M$ to combine undoing the shift with normalization. The pointwise evaluations and coefficient scalings together cost $2M$ beyond $T(M)$. For each of the two fixed quadratics $Q=UA_i/Z_*$, split $G_w$ into two-coefficient blocks $g_0+g_1X$ with their shifts. With $q_0,q_2$ the constant and quadratic coefficients of $Q$, use four products
\[
 v_0=g_0q_0,\quad v_3=g_1q_2,\quad z_+=(g_0+g_1)Q(1)/2,\quad z_-=(g_0-g_1)Q(-1)/2 .
\]
The factors $Q(1)/2,Q(-1)/2$ are public. The block product has coefficients $v_0,z_+-z_--v_3,z_++z_--v_0,v_3$ by evaluation at $0,1,-1$ and its leading coefficient. Shift and add overlapping blocks. Since $\deg G_w\le D-4$, each quadratic takes at most $2(D-3)+1$ products, counting at most three for a final unpaired coefficient. The two take at most $4(D-3)+2$. Increasing $D$ by 612 increases the two quadratic products by at most 2448 products. The direction budget becomes $65\,761\,743$.

When $t=1$, add the precomputed numerator entries for tag three at each shifted point. Their values come from $F_{\rm tag,3}(x)(x^M-1)/Z_*(x)$ for $F=A,B$; no decryption multiplication is needed for adding a bit-selected fixed entry. At each shifted point multiply the two numerators and the fixed factor $Z_*^2/(LZ_0(X^M-1)^2)$. Apply the unnormalized inverse transform of length $L$ and undo the coset shift on the first $U_*$ coefficients. The degree is below $U_*<L$, so the recovered coefficients of $G_{\rm base}$ are exact. With $T(B)=B\log_2(B)/2-(B-1)$ nonunit radix-two twiddles at length $B$, this costs at most $6T(M)+4M+2L+T(L)+U_*=380\,615\,804$, with input weights already under the fixed normalization.

For each residue modulo $ν$, use a variable $Y=X^ν$. The reversed dividend times the fixed reciprocal of the reversed monic $Z_{\mathcal K}$, truncated to $S_0\le1884$ coefficients, gives the reversed quotient by the highest coefficients of the division identity. Reverse it back. The remainder has degree below $n_c=1692$ in $Y$, so subtract only the first $n_c$ coefficients of the quotient times the fixed divisor. Both products are needed only modulo a power of $Y$ at most $2048$; truncate the factors to that length first.

For either truncation length $\ell_0=1884$ or $1692$, write the variable $A=A_0+Y^{1024}A_1$ and the fixed $H=H_0+Y^{1024}H_1$ after truncation. The required answer is the low part of $A_0H_0+Y^{1024}(A_0H_1+A_1H_0)$. Use two length-2048 forward transforms, three pointwise products with fixed spectra, and unnormalized inverses. Each fixed block spectrum stores its factor $1/2048$. Both degree bounds are at most 2046. Thus ordinary multiplication agrees on these outputs with the cyclic transforms. The correction inverse needs only the first $\ell_0-1024$ coefficients. The forward transform of $A_1$ has at most $\ell_0-1024$ contiguous input coefficients starting at zero. The shift and accumulation use additions.

For clarity, let $R(n,i,o)$ bound the nonunit twiddles for a length-$n$ radix-two transform with only its first $i$ input positions potentially nonzero and only its first $o$ outputs requested. This applies with either root. Set it to zero at length at most two, or if $i=0$ or $o=0$. In the even/odd decomposition, the two subtransforms need their first $w=\min(o,n/2)$ outputs, because the top output indices pair modulo $n/2$. Their input prefixes have lengths $\lceil i/2\rceil,\lfloor i/2\rfloor$. If the odd prefix is nonempty then at most $w-1$ nonunit twiddles join the two subtransforms, retaining each shared product for both outputs if needed. When that prefix is empty the join takes no product. The resulting recurrence gives $R(2048,1024,2048)=R(2048,2048,\ell_0)=9217$ for these lengths. At $\ell_0=1884$, the other forward and inverse counts are both 9053; at $\ell_0=1692$ both are 8861. For these counts, when $512\le i\le1024$, the full-output recurrence at levels of length at least eight has all odd prefixes nonempty and contributes $\sum_{\ell=3}^{11}(2048/2^\ell)(2^{\ell-1}-1)=8705$ products above the length-four levels. The 512 length-four transforms have either one or two input entries. Exactly $i-512$ have two entries, and each of these takes one product. To avoid relying on the arithmetic shortcut, the recurrence can be evaluated directly for $i=668,860,1024$. When $512\le o\le1024$ with full input the two length-1024 child transforms request their first $o$ outputs, covering both required length-512 child index sets at the next stage. Each length-1024 transform consequently has the full count 4097; the join at length 2048 uses $o-1$ products, giving $8193+o$. The two specific low product counts, including $3\cdot2048$ pointwise products each, are 42684 and 42300. Summing over the $ν=2048$ residues gives 174047232 products.

For the scalar matrix sum the ordinary and homogeneous columns selected by the witness bits, then read the three separate tag columns. Inactive columns enter with coefficient zero. These operations use additions; keep the conservative allowance $5k$ products. Place the four vectors in the form basis. C6 bounds each of their three Frobenius maps by $n s_0$ products, even charging the half-turn signs in that allowance. The eight variant vectors and their conjugates are assembled by sums.

For each variant compute the two products by ordinary convolutions of length $u=512$, which covers degrees below $2n$ by $n\le256$. At length $u$ each product costs at most $3T(u)+2u$ including normalization. Reduce each product by descending degree against $P_T=P_c(T^2)$. There are at most $n$ leading terms to eliminate, each with at most $s_0$ fixed-coefficient products. All weights therefore cost at most
\[
12n s_0+16(3T(u)+2u+n s_0).
\]

For a full combination form $D_{\rm leg}=\sum_a\xi_{a,\rm leg}T^{\lambda_a}$ and $C_{\rm leg}=\sum_a\xi_{a,\rm leg}F_{\lambda_a}$ for each right leg. There are at most $K_1$ left digits per leg and at most $s_0$ monomials per conjugate digit. Their total is at most $7K_1K_2s_0$ products. Four of the six weighted aggregate leg polynomials use shifts and sums. The other two sum at most $2K_2$ products each with fixed conjugated right polynomials. For these sums transform each dynamic operand at length $b=1024$, multiply pointwise by the fixed public right spectrum and add the resulting spectra within each sum. Two inverse transforms recover the aggregate polynomials. Including normalization this takes at most $(4K_2+2)T(b)+(4K_2+2)b$. The nine forward transforms, twelve pointwise products and eight inverse transforms for the eight masks then cost at most $17T(b)+20b$. These transforms compute the eight original coefficient contributions before merging. Add the two relevant pairs of coefficients at scalar degrees one and three to form the six lists. The additions consume no products. The chosen length covers all product supports below $3n\le768$. The three exact quotient divisions by $P_T$ use at most $2n$ leading eliminations each with at most $s_0$ products per elimination. The full mask work is at most
\[
7K_1K_2s_0+(4K_2+19)T(b)+(4K_2+22)b+6n s_0.
\]
Use $T(512)=1793$, $T(1024)=4097$, $s_0=n/2$, and $K_1K_2=n/2$. The QAP subtotal is $380615804+65761743+174047232=620424779$. The rest consists of the weight expression, four masks, $5k$ for scalar assembly, and at most 1018 for normalization and fallback inversions. Each such inversion needs at most 508 products by binary powering. The total is
\[
 620424779+12n s_0+16(3\cdot1793+1024+n s_0)
 +4[7K_1K_2s_0+(4K_2+19)4097+(4K_2+22)1024+6n s_0]+5k+1018
 =620929729+33n^2+81936K_2+5k.
\]
The checked I3 inequality bounds this by $632000000+m$. Search and group work are charged separately. All transform lengths, fixed spectra and form tables are public and independent of the encryption coins.

### Tag choice and key recovery

For any external witness first compute its shared 612-bit completion in Bsearch by integer additions and bit extraction. Use $w$ for the resulting ordinary vector, and for $t\in\{0,1\}$, set $a_t=(w,1,0,t)$, $b_t=(w,0,1,t)$, $c_t=(w,0,0,t)$, and $v^{(t)}=(w,1,1,t)$, all with homogeneous coordinate one. The three ordinary corners have zero key corner and $a_t+b_t-c_t=v^{(t)}$ as integer vectors. The target has key corner one.

Return $\bot$ if $\xi_{\rm key}(v^{(0)})=0$. Otherwise if $\Psi_{v^{(0)}}=0$, compute its one full combination and normalize directly with its nonzero key weight. If the primary target base is nonzero and $\Psi_{a_0},\Psi_{b_0},\Psi_{c_0}$ are all nonzero, choose the ordinary triple with $t=0$. Otherwise test $\xi_{\rm key}(v^{(1)})$. If it is zero, take the evaluation-point fallback. With nonzero secondary weight, compute $\Psi_{v^{(1)}}$. If that base is zero, use its direct normalization. If it is nonzero and $\Psi_{a_1},\Psi_{b_1},\Psi_{c_1}$ are all nonzero, select the ordinary triple with $t=1$. Otherwise take the fallback. This uses at most eight plain base tests and four full combinations. All full combinations in the chosen path have common third tag $t$, so they need one baseline. Let $v_*$ denote the selected target in an ordinary branch. Branch selection depends only on the bases and form weights, independently of the search coins.

For the selected triple, use $v_0'=c,v_1'=a,v_2'=b$ and set $c_0=c_{c_t}$ using the floor formula in Amendment Bsearch. The two increments are the first and second positive tag draws. Set $c_1=c_2=\lfloor(g+3)/2\rfloor$, each within $1/2$ of its respective mean. Before starting line [full-search], form
\[
 Q_0=\Lambda_c-c_0\Psi_c,\qquad
 Q_1=\Lambda_a-(c_0+c_1)\Psi_a,\qquad
 Q_2=\Lambda_b-(c_0+c_2)\Psi_b .
\]
The line solves $Q_0=t_0\Psi_c$, then solves $Q_1-t_0\Psi_a=t_1\Psi_a$ and $Q_2-t_0\Psi_b=t_2\Psi_b$. The two multiplications by the already recovered $t_0$ use signed binary arithmetic on $|t_0|$, with sign handled by the fixed Frobenius inversion. These are the only group products that translate targets within the search. The output is the three centered logarithms in the record below. The later key computation forms $r(v_*)=c_0+c_1+c_2+t_0+t_1+t_2$, subtracts $r(v_*)\Psi_{v_*}$, and multiplies by the inverse key weight. This gives $[\kappa]_T$. One key-oracle query unmasks the message. At most eight $\Psi$ values and four full $\Lambda$ values are needed, and the triple choice is independent of the search vector.

### Exact fallback when no ordinary triple is available

This fallback runs only after the nonzero key-weight test has passed and the target base is nonzero, when the selector supplies neither a triple with nonzero target weight nor a direct normalization. The sparse G1 list contains $P_0^0$ and $P_1^0$ because $0\in I_0$ and $1\in I_0^*$. Before entering the unified search line, pair each one with the published key-cell operand $B^0_{\rm key}$. The results are
\[
 E_0=[\gamma_{\rm key} Z_*(\tau)]_T,\qquad
 E_1=[\gamma_{\rm key} Z_*(\tau)\tau/c_{\rm q}]_T ,
\]
where $c_{\rm q}=1$ for unscaled powers. The exponent of $E_0$ is nonzero because the key scale is nonzero and $\tau$ is outside the QAP points. The public polynomials satisfy $Z_*=(X-\rho)Z$ and $L_\rho=Z/Z(\rho)$. The fallback computes the unique discrete logarithm $j\in\{0,\ldots,q-1\}$ with $jE_0=E_1$, by the following direct-key procedure. At stage $h\ge0$, let $w=2^h$. Tabulate $iE_0$ for $0\le i<w$, starting at the identity. Beginning at $E_1$, check the $w$ giant residuals obtained by successive steps of $-wE_0$. A match at giant index $k$ and baby index $i$ gives $j=kw+i$. Accept only $j<q$. Each stage thus covers all nonnegative integers below $w^2$ that lie in the index range, and distinct accepted indices cannot have equal group value. The first stage with $w^2>j$ is sufficient. For the stride, invert $E_0$ by the fixed Frobenius map of Amendment search_spread once, then double $h$ times per stage. Equality of polynomial-basis target elements suffices for lookups. After finding $j$, compute
\[
 K=\frac{1}{(c_{\rm q}j-\rho)Z(\rho)} E_0
\]
and use its key-oracle value to recover the message. Because $E_0\ne0$, its order is $q$ and $j$ is exactly $\tau/c_{\rm q}$ in the field. The denominator is nonzero and $K=[\kappa]_T$, including when $j=0$. The traversal is the evaluation-point mode of line [full-search]. It returns the index as the fourth component, and the arithmetic after the line computes the displayed key group element.

The fallback uses two pairings of operands already present in the ciphertext. It publishes no new value. In the generic security experiment these pairings remain ordinary formal expressions of the same exponents analyzed in C7. The proof of extraction treats every adversarial sequence of calls within the stipulated adversary budget. That quantifier is independent of the cost of the honest evaluation-point traversal.

**One search line and its actual result.** The revised line [full-search] receives the selected mode and the corresponding group operands. On the ordinary mode for the chosen triple, the line uses the public centers $c_0,c_1,c_2$ just specified. The line returns
\[
 T=(r(c)-c_0,\ r(a)-r(c)-c_1,\ r(b)-r(c)-c_2,\ 0).
\]
On the direct-key mode, the same line instead traverses the evaluation-point logarithm search above and returns $T=(0,0,0,j)$. The index $j$ is the nonnegative solution in $[0,q-1]$ to the displayed group equation, and the other three coordinates are zero. The divisor for key normalization is applied afterward using this fourth returned component. On a bypass branch no logarithm is computed and $T=0$. The line also returns the signed component $t$ of largest magnitude with the smallest index breaking ties. This designated scalar result is an actual recovered logarithm, with $|t|=\|T\|_\infty$. The witness-sampler range $[-B,B]$ is used for the first three coordinates. The separate input-domain range $[0,q-1]$ for the fourth comes from the order of its nonzero base. The RMS and pointwise bounds below cover this entire record, including its fourth component. Reconstruction and group normalization follow the line on either path.

### View of the correction polynomials

The three even cancellation lists contribute only polynomial multiples of $P_T$ at their three separate scalar degrees. At those degrees the formal view therefore reads exactly the three field ties proved in C7. The two merged odd list pairs contribute only at degrees one and three, outside this comparison.

The sparse right class uses inverse scale $\zeta_0^{-1}$ and the two non-sparse families use $\zeta_1^{-1}$. Thus their contributions to the scale-neutral part of the Laurent comparison are exactly the products analyzed above. Every shifted exponent still has nonzero residue modulo $\nu$. Division of the remainder-family polynomial by $Z_{\mathcal K}$ preserves those residues, and the extra quotient-family polynomial joins the cell quotient. The resulting form is $Z_c h_c+Z_0 R_c$ with allowed $R_c$ at every cell.

## Amendment n2

The exact half-count is
\[
 n_2=\left\lceil\frac{6K_2(N+616)+3K_2+(3n/2)(J+1)+C_{\rm mask}}2\right\rceil .
\]
The first two terms count the single right factor arrays and search bases. There is one sparse list of $A_c$ bases and $J_Q+J_R=J$ lists of $A_c$ non-sparse bases, and the cancellation count is $C_{\rm mask}$. The optional generator padding gives $2n_2$ actual slots. The G1 count is proved in n1. Together with the fixed one GT element, seed and masked message, these give exactly the protected size formula and the one-generator-multiplication count from the published scalars.


## Amendment dec_sum_g1

Sum the ordinary witness entries in each of the $2K_1+1$ left arrays at cost at most $(N+1)/2+612$ each, including the possible one bits of the shared completion. The at most eight variants add at most three tags per array. The fixed sparse adjustments in n1 use at most one baseline shifted-sum addition. Per full variant add at most five fixed $F_v$ terms to each of its two sparse operands and add at most one corner term. Fixed multiples are charged in the MSM ledger, so these take at most $1+4(5+5+1)=45<64$ additions. The two new sparse sums have at most four present bits across the four variants, each adding one term in each sparse operand, and two more additions form the two $D_i^{0,+}$. Across the four variants each of the two direction bits can be set in at most two variants, so at most $4J_Q$ additions combine their entries with the baseline chunks. Thus the bound is $(2K_1+1)((N+1)/2+636)+76+4J_Q$.

## Amendment dec_sum_g2

The $6K_2$ ordinary right-coordinate sums each use at most $(N+1)/2+612$ additions, including the shared completion. Only the at most four full variants need right coordinates with tags added, at most three per array. The direction uses the baseline weighted quotient right lists and adds its bit contributions in G1. Hence $6K_2((N+1)/2+624)$ suffices.

## Amendment dec_msm_g1

The at most eight first and four second weighted left factor operands cost $12A_c$ points. Baseline sparse key and non-key MSMs take $S_0$ and $S_0+1$ points and one more fixed multiple; baseline non-sparse ones take $U_*-(S_0+n_{\mathsf c})$. Each direction's first sparse MSM and its non-sparse chunk MSMs together take at most $D-1$ points. Its one-step sparse MSM and fixed multiple cost at most $S_0+1$ more. The baseline non-sparse length counts both non-sparse quotient and remainder coefficients, totaling $(D-1-S_0)+(\nu-1)n_{\mathsf c}$. Thus the full bound is
\[
 12 A_c+D-1+S_0+2+(\nu-1)n_{\mathsf c}+2(D+S_0).
\]

## Amendment dec_msm_g2

Each full variant uses $A_c$ points for the two sparse right operands together, $JA_c$ for the quotient and remainder lists and $C_{\rm mask}$ for cancellation. In total the bound is $4((J+1)A_c+C_{\rm mask})$. The at most eight search-base computations use fixed right bases and no additional G2 MSM.

## Amendment dec_pairings

The at most eight search-base sums use $3K_2$ pairings each. Each of at most four full sums uses $6K_2$ factor pairs, $J$ regular pairs across the quotient and remainder chunks, two sparse pairs and one cancellation pair. This gives $24K_2+4(6K_2+J+3)$. Here $n=4$ and $2K_1K_2=4$ with $K_1\ge K_2+1$ force $K_1=2,K_2=1$. Thus the total is at most $60+4\cdot716=2924$, within the charged accumulation and map count of search_spread. The direct fallback uses at most $24K_2+2$ pairings and no full sum.

## Amendment search_spread

Put $N_o=N+612$ in this section. Write $u$ for the integer sampler vector of Bsearch before reduction into the field. Its logs agree with those of the emitted vector on the completed witness and all its tags.

### Guessing probability for the centered sampler

This gives the amended stack and cutoff definitions and the corresponding Lemma 4.5. On internal coordinates let $W$ be the vertical concatenation of any finite family of matrices. Its rank $d$ is the dimension of its row space, and $\operatorname{gp}(W)=\max_y\Pr[Wr=y]$ for the emitted shifted sampler. Passing means that each matrix is symmetric and passes the Booleanity and constraint tests in D; usable means passing and satisfying all three original field ties in C7.

Use the original raw threshold and a separate comparison cutoff. A raw stack is heavy when $\operatorname{gp}(W)>\theta=1/(2g)$ and light for this definition otherwise. This definition applies to every raw stack, including matrices that fail Booleanity or the ties. Below we establish Lemma B.8 universally on exactly this heavy domain using the actual costed Euclidean instance. For the generic monitor and P5, a separate designation of a low-fiber expression means $\operatorname{gp}(W)\le\theta_c$, where $\theta_c$ is the new comparison parameter appearing in $E$. A good first mark requires the actual formal identity, usability derived in C7, and $\operatorname{gp}(W)>\theta_c$. In particular good first marks are allowed in the entire interval $(\theta_c,\theta]$. Their extraction proof is given explicitly in Targets. The symbol $\theta_c$ in the auxiliary original infinity argument likewise denotes this smaller cutoff.

For every stack, $\operatorname{gp}(W)\le g^{-d}$. Condition on the shift so the fiber is a translated fiber of $u$. Fix its translated target $y$. Pick $d$ independent pivot columns of $W$. After the nonpivot coordinates of $u$ are fixed, the equation $Wu=y$ specifies at most one full pivot tuple, since the pivot submatrix is injective. If the zero column vanishes, choose $d$ ordinary pivots and fix the other ordinary coordinates. Their specified tuple has probability at most $g^{-d}$ by independence. If the zero column is nonzero, choose a pivot set containing it by extending it to a column-space basis. Fix the ordinary nonpivots. The specified tuple requires $d-1$ independent ordinary box values, with probability at most $g^{-(d-1)}$. After fixing them, $u_0$ is uniform on $g$ distinct residues through the independent diamond, so its specified value has conditional probability at most $1/g$. Rank zero has probability one. Since this bound is uniform in the conditioned shift, this proves the bound.

For a row space spanned by a subset of the three tag unit vectors, the shift vanishes and the fibers are independent tag tuples. The bound is attained at these ranks.

For any $v$ in the row space of $W$, one has $v^\top=b^\top W$ for a row of coefficients $b^\top$. A maximizing joint fiber $Wr=y$ lies in the scalar fiber $v^\top r=b^\top y$. Hence $\operatorname{gp}(v^\top)\ge\operatorname{gp}(W)$.

For search use the independently drawn $u_i,u_\diamond$ of Amendment Bsearch. The completion annihilates the shift for all queried tags.

Let $\sigma^+=g\sqrt{(N_o+6)/48}$. The amended spread is
\[
 \max\left\{\sqrt{(\sigma^++3/2)^2+g^2/2^{236}},\
 \sqrt{(\sigma^++3/2)^2+g^2+g^2/2^{236}+135},\
 \left[\frac{20}{37}\left(\frac{10001}{10000}
            ((167445/100000)\sqrt{\sigma^+}+(8/3)\sqrt{g/2})+878998\right)\right]^2\right\}.
\]
On an ordinary branch the scalar search result is the actual signed largest component of the four-component record of n1. Its first entry is the anchor $X$; the other two nonzero possible entries are the tag increments. The branch selection uses no sampled search coordinate. The primary conditioned anchor second moment is at most $(\sigma^++3/2)^2$ by the centered box estimate of Bsearch. Each centered increment has magnitude at most $(g+1)/2$; the sum of their squared magnitudes is at most $g^2$ because $g\ge2^{55}$. The maximum squared magnitude is no greater than the sum of squares. In the secondary ordinary branch the conditional anchor mean square is at most $(g\sqrt{(N_o+10)/48}+3/2)^2$ by the same range estimate with the additional tag. Including both increments, the conditional largest square is below $10^4g^2$. Its unconditional contribution is below $9\cdot10^4g^2/q<g^2/2^{236}$ using the selector bound in Targets, $q>2^{253}$ and $9\cdot10^4<2^{17}$. The target vector about its own public center has the same primary bound with third tag zero, and its secondary contribution has the same upper bound since its shifted box mean square is below $10^4g^2$. In the direct branch the record is zero. The fallback contributes less than $135$ to the second moment because it occurs with probability at most $135/q^2$ and returns an integer below $q$. This proves the first two terms of the maximum, including the actual returned signed logarithm.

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
At the boundary the two agree. Before it the derivative is $r_s(1+r_s)u$ and after it is one. For $1\le r_s\le61/50$, $f$ is increasing, at most 3-Lipschitz, and $f(u)\le2+u$. Thus the conditional expected count is at most $bf(|x|/b^2)+10$. For the widths below, $2\le b\le B$ and $b<2^{80}$, from $b^2<140g$ and $g<2^{150}$. Each full list computation has at most $b+1$ babies and $B/b+3$ giants since the latter centers are in $[-B-b,B+b]$ with spacing $2b$. The total per triple is below $16B$. Switching to the actual 256-bit shift changes the expectation by at most $16B\,2^{81}/2^{256}<1$ over the triple, using $B<2^{169}$. This comparison can be made one search at a time with its own ideal shift, since the first returned value is exact under every shift, so the targets for the next searches are the same.

### The primary anchor distribution

On the primary branch, before the rounding error of at most $3/2$ in Amendment Bsearch, the center removes the mean, leaving the sum of independent symmetric variables
\[
 S=X_\diamond+\sum_{i=1}^{N_o+2}(v_i-1/2)X_i ,
 \ X_i=r_i-(g+3)/2 .
\]
Its standard deviation is $σ_S=\sqrt{(g^2-1)(N_o+6)/48}>0$. Let $Y_i$ be its summands divided by $σ_S$, using one more index for the independent diamond term. Set $v_i'=\mathbb E Y_i^2$ and $v_{\max}=\max_i v_i'$. The ordinary summands have $v_i'=1/(N_o+6)$, the diamond summand has $v_i'=4/(N_o+6)$, and $\sum_i v_i'=1$. Each $|Y_i|^2\le3v_i'$ because the square of the largest deviation of an integer uniform sample of width $g$ is $(g-1)^2/4$ before scaling, and the variance is $(g^2-1)/12$. It follows that $\mathbb E Y_i^4\le3(v_i')^2$.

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

For the scored range $359994\le N_o\le479993$ and $g\ge10^{12}$, the cosine bound can be continued beyond frequency 300. Each of the $N_o+2$ ordinary summands has spacing $1/(2σ_S)$ after normalization, up to sign, with distribution symmetric about zero. The finite geometric sum yields its characteristic function
\[
 \frac{\sin(gu)}{g\sin u},\ u=\frac{t}{4σ_S}.
\]
Here $σ_S/g\le100$ by $N_o+6\le480000$. Also $σ_S\ge g$ since $g\ge2$ and $N_o+6\ge360000$. Thus $300\le t\le10^6$ gives $gu\ge3/4$ and $0<u<1/100$. The function $\sin v/v$ decreases from 1 on $[0,π]$: the derivative numerator $v\cos v-\sin v$ is zero at zero and has derivative $-v\sin v\le0$ there. For $v\geπ$, its absolute value is at most $1/π$. Taylor's bound on $\sin(3/4)/(3/4)$ and the lower bound $\sin u\ge u-u^3/6$ therefore give
\[
 \left|\frac{\sin(gu)}{g\sin u}\right|
 \le \frac{1-(3/4)^2/6+(3/4)^4/120}{1-(1/100)^2/6}<\frac{91}{100}.
\]
Both Taylor bounds follow from the alternating power series on the given fixed intervals. Since $(91/100)^8<1/2$ and $N_o+2\ge320$, the product of the ordinary factors is bounded in absolute value by $2^{-40}$ on this frequency interval. The diamond factor has absolute value at most one and the normal factor is also at most $2^{-40}$ for $t\ge300$. Thus the middle integral contributes less than $2^{-40}$ after its $2/π$ normalization. The tail above $10^6$ contributes at most $4/(π10^6)$.

For the numerical bounds below we use $π>314159/100000$. It follows from $π/4=4\arctan(1/5)-\arctan(1/239)$ by using the alternating series through $-x^7/7$ for the first arctangent and the upper bound $x$ for the second.

By integrating the bound up to 300, the contribution to $(2/\pi)\int_0^\infty|\phi(t)-\psi(t)|\,dt/t^2$ there is at most $4/(\sqrt\pi\,720000)$, because $\int_0^\infty t^2 e^{-t^2/4}\,dt=2\sqrt\pi$ by integration by parts and the Gaussian integral. With the two remaining bounds just proved, the total is less than $1/150000$. For any $v\ge0$, the identity
\[
 (|x|-v)_+=(|x-v|+|x+v|)/2-v
\]
and the absolute-value integral show that the difference in expectations of $(|S/\sigma_S|-v)_+$ and $(|G|-v)_+$ for a standard normal $G$ has magnitude at most $1/150000$: the factor multiplying the difference of characteristic functions is $\cos(tv)$ of absolute value at most one.

For the anchor set $A_*=61/50$, $a=\sqrt{A_*\sigma^+}$, $b=\lceil a\rceil$, and $r_s=61/50$. Since $b\ge a$, monotonicity gives $f(|X|/b^2)\le f(|X|/a^2)$, and $f(u)\le2+u$ and $\mathbb E|X|\le\sigma^++3/2$ imply $\mathbb E f(|X|/a^2)<4$. Replacing the outside factor $b$ by $a$ therefore costs fewer than four. Replacing $X$ by the centered $S$ costs at most $3(3/2)/a<1$ by Lipschitz continuity and $|X-S|\le3/2$. The finite additive allowance is below 16 under an ideal shift. Because $\sigma_S\le\sigma^+$, monotonicity lets us use $|S/\sigma_S|/A_*$ in this expectation. The function $f(u)-f(0)$ is the integral of $(u-v)_+$ against the finite signed measure of increments of its derivative: integrating the piecewise derivative proves this identity directly, including its jump at $1/r_s$. The total variation of that measure is $(1+r_s)+r_s=1+2r_s$. Thus replacing $S/\sigma_S$ by $G$ adds at most $(1+2r_s)/(150000 A_*)$ to the expectation of $f$.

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
The first bounds $F(R)$ above and the second bounds $\varphi(R)$ below. With $\sqrt{A_*}<1104537/10^6$, the resulting expected coefficient of $\sqrt{\sigma^+}$ is at most
\[
 \frac{1104537}{10^6}
 \left(1+\frac{50}{61}\frac{682691}{10^6}
 -\frac{11}{61}\frac{241969}{10^6}+\frac{1+2r_s}{150000A_*}\right)
 =\frac{102140996142227}{61000000000000}
 <\frac{167445}{100000}.
\]
Thus the anchor expected count is at most $(167445/100000)\sqrt{\sigma^+}+16$ under the ideal shift.

### The increments and rare paths

For each primary increment take $r_s=1$, $a=\sqrt{g/2}$ and $b=\lceil a\rceil$. The same $f$ then satisfies $f(u)\le1+u^2$ everywhere, using $1+u\le1+u^2$ for $u\ge1$. The centered and rounded increment $X$ has second moment at most $g^2/12+1/4$ because its mean before rounding is zero and the shift is at most $1/2$. Hence
\[
 b\,\mathbb E f(|X|/b^2)
 \le b+\frac{g^2/12+1/4}{b^3}
 \le (4/3)\sqrt{g/2}+2
\]
by $a\le b\le a+1$. The ideal additive allowance for each increment is at most 12 including the conditional ten. The two widths satisfy $b^2<140g$ since $\sigma^+/g<91$, $A_*=61/50$ and $g\ge2^{55}$.

The secondary branch uses the same three traversals with a bound of $16B$ entries, so contributes less than one entry in expectation by $B<2^{169}$, $q>2^{253}$ and probability at most $9/q$. Counting the two increment allowances, the anchor allowance, the shift comparison and this rare contribution, the total expected primary candidates are at most $(167445/100000)\sqrt{\sigma^+}+(8/3)\sqrt{g/2}+42$. An early return by the primary or independent adaptive traversal only reduces those counts. The established reserve below dominates the additive 42 with the retained allowance 4353.

**Proposition 5.7(d).** The independent adaptive traversal below gives $O(\sqrt{\|T\|_\infty}+1)$ pointwise work for the actual log record. Its expected cost is included along with the concurrent projected streams. This gives $O(\sqrt g N_o^{1/4})$ expected group work. Prepare widths, shifts and fixed strides from the known bases before entering [full-search]. In direct-key fallback, stage width $w=2^h$ allows at most $4w$ group operations. The sum through the first $w^2>j=\|T\|_\infty$ is less than eight times the final width, at most $16\sqrt{j+1}$. Its cap with normalization is $16\sqrt q+600$ group products. By Targets its probability is at most $135/q^2$, so $276(135/q^2)(16\sqrt q+600)<1$ expected base multiplication beyond its two counted pairings. Its scalar denominator adds below one.

### Six-product candidate streams

In multiplicative notation let a stream consist of $X_j=X_0Z^j$ for a fixed stride $Z\ne1$. Form $C(T)=\prod_{r=0}^{11}(T-Z^{p^r})$, with $p$ the BN254 base prime. Its coefficients are in $\mathbb F_p$. Inversion permutes the roots because $p^6\equiv-1\bmod q$, so $C$ is reciprocal with leading and constant coefficients one. Both $Z$ and $Z^{-1}$ satisfy $C$, so the traces $X_j+X_j^{-1}$ satisfy its recurrence. In the fixed native power basis below, project a trace with coordinates $t_i$ to $\sum_{i=0}^{11}t_i a^i$ for private uniform 192-bit $a$. The scalar recurrence is
\[
 s_{j+12}=-s_j-c_6s_{j+6}-\sum_{i=1}^5c_i(s_{j+i}+s_{j+12-i}).
\]
It uses exactly six products per step. Retain each stream's twelve terms while other streams advance. In additive notation the strides are $P,-2bP,2bP$ for the shifted concurrent traversals. All stride coefficients are nonzero modulo $q$ from the bounded widths and $P\ne0$.

Retain all indices in each scalar bucket. For each baby–giant projected match test both bounded answers $c\pm i$ by actual exponentiation. Equal traces are equivalent to equality up to inversion because each group element and its inverse are the roots of the quadratic with that trace and constant one. A false collision cannot change the returned answer, and there is at most one true compared baby index per giant because $0\le i\le b<q/2$. Stop on the first verified match. Interleave the adaptive traversal between individual comparison attempts.

The generic-group experiment uses the same schedule with exact inversion-class names and generic scalar-multiplication checks. The ciphertext retains its original 104-bit seed and 104-bit masked message, 13 bytes each, and its native target slot of 384 bytes. Independently of this ciphertext, at the start of decryption draw a uniform private 192-bit integer $a$ for the projection, by reading 192 independent bits. This does not change the transcript of the generic encryption and extraction games. It adds no ciphertext data or field multiplication and each proposed match is still verified exactly, so the returned integer and failure behavior are independent of this decoder randomness.

Fix the ciphertext coins, witness, shift draws and search draws and list the uninterrupted comparisons for each of at most sixteen traversal choices with branch tests removed. In the increment comparisons the verified anchor is the true log. The compared trace vectors are fixed under this conditioning. For unequal trace vectors their projected difference is a nonzero polynomial in $a$ of degree at most eleven, with at most eleven roots among the $2^{192}$ distinct field values. A schedule uses $b+1$ babies and at most $B/b+3$ giants from the spacing and width of the retained shifted grid. Thus $(b+1)(B/b+3)\le16B$, using $2\le b\le B$ and $B\ge4$. Count each baby--giant pair once. Early termination only discards comparisons and a false collision cannot affect the next primary candidate. The expected number of false comparisons is below $16\cdot16B\cdot11/2^{192}<1/4$ since $B=(N+615)(g+1)<2^{169}$ by $N+615<2^{19}$ and $g+1\le2^{150}$. The bit draws give distinct elements because $2^{192}<p$. These bounds give the integer uniqueness range also used by exact verification.

### Adaptive pointwise traversal

At adaptive stage $j$ set $w=2^j$, tabulate $iP$ for $0\le i<w$ using full twelve-coordinate keys, and double $P$ in two runs of $j$ steps to form $wP,w^2P$. Cache the inverse of $P$ once by the $p^6$ Frobenius map (144 base products) and double it $j$ times for $-wP$. Test $2w+1$ residuals starting at $xP+w^2P$ with stride $-wP$. A baby $i$ at giant $j'$ gives $x=j'w+i-w^2$, covering $[-w^2,w^2+w-1]$. Accept only in $[-B,B]$, uniquely since $2B+1<q$. Each stage costs $O(w)$ at constant table access, and the widths sum to less than twice the last, giving $O(\sqrt{|x|}+1)$ operations.

Execute one bounded adaptive group update or table action initially and per million primary units, stopping at the first valid return. A primary candidate or verified comparison attempt is one unit with bounded cost. Adaptive work of $T$ operations therefore needs at most $10^6(T+1)$ such units. All ordinary traversals retain $O(\sqrt{|t_i|}+1)$ pointwise work. The three public translations, three shifts and all fixed strides are precomputed before [full-search]. Each of the two in-line subtractions of $t_0\Psi$ uses at most $2\lceil\log_2(|t_0|+1)\rceil$ products and a Frobenius inverse, within $O(\sqrt{|t_0|}+1)$. Thus the ordinary line costs $O(\sqrt{\max_i|t_i|}+1)$, including bounded largest-component selection and key recombination. The expected additional verified comparison units are charged below.

**Charged implementation.** For the auxiliary computations use the native degree-twelve target field with a fixed public power basis. Such a basis is obtained by choosing a generator of the cyclic nonzero group and taking its powers through exponent eleven. The basis-change matrices and Frobenius matrices are fixed, so any one map costs at most 144 base-field products. For a product in this basis compute the ordinary product by 144 coefficient products and reduce its top eleven coefficients in descending order using at most twelve products each. Thus at most 276 products suffice; charge 300. The unchanged pairing and shared final-exponentiation tariff remains the protected amount. We additionally charge this full upper bound for the changed target-side accumulations and operations in the traversal, without obtaining a saving in any protected operation. Set $A=147946756881789318990833708069417712966$, so the native BN254 base prime is $p=q+A$. Direct multiplication gives
\[
 A^4-A^2+1=q\cdot21888242871839275213430563804664787404649310511694458087810267520700626816493.
\]
Multiplication by $A^2+1$ shows $p^6\equiv-1\bmod q$, so target inversion uses the corresponding fixed Frobenius matrix.

There are at most nine streams. For each, eleven fixed maps produce the twelve conjugate roots. Appending the monic linear factors uses at most $1+\cdots+12=78$ products. Eleven stride products generate the first twelve elements from the start. Form their traces with twelve inverse maps, then project with twelve base products per trace. With eleven base products for seed powers this is $9[300(78+11)+144(11+12)+144]+11<300000$.

The scalar multiples are three center translations, two in-line multiples by $t_0$, two final key multiples, at most six strides, and the three shift multiples. A bypass uses just one of the final multiples. The verification of each of at most three true pairs and fewer than $1/4$ false pairs in expectation uses two multiples, so $16+2(3+1/4)<23$. Each uses at most $2\cdot254=508$ products by binary doubling and multiplication.

Outside multiples, streams and accumulations, use one product for each of the three center, three shift, two in-line and one final subtractions, after inversion. Each finalized sum may use one extra product when starting from the identity or applying its sign. There are at most eight base, four full and two fallback sums. This is $3+3+2+1+14<400$. Negate signed source inputs before Miller evaluation. The additional accumulator reserve is one product per included pairing, at most 2924. Shared final exponentiation is charged by the protected pairing tariff.

Use at most one map per pairing output, two per finalized sum for conversion around final exponentiation, and one each for the ciphertext target and the returned key. Charge one inverse map per signed multiple, nine more for the subtractions, six for opposite strides, three stored adaptive inverses, and one for the fallback. Each adaptive stage reuses a stored inverse. Stream maps were charged above. Thus $2924+28+2+23+9+6+3+1=2996<3024$ in expectation. Remaining table and equality operations consume no field products. The scalar denominators use their separate ledger. The resulting reserve is
\[
 300000+300(23\cdot508+400+2924)+144\cdot3024=5237856.
\]

The primary total is bounded by $(167445/100000)\sqrt{\sigma^+}+(8/3)\sqrt{g/2}+42$, including the shift comparison and the secondary contribution. The implementation retains the larger additive allowance 4353 in I3. Adaptive termination can only decrease the counts.

The direct fallback and its denominator add below two expected products by the bounds above. The adaptive traversal consumes at most one ordinary field operation or table action before primary traversal and after each million primary scheduling units, counting a candidate or verified comparison attempt as one unit. Charge up to two full target products per such action, including initialization effects that are also covered by the fixed allowance. The additional actions due to verified comparisons contribute less than 10000 products because their expected number is below four. The portion proportional to primary candidate work has relative charge at most $600/(6\cdot10^6)=1/10000$. Including the prior additive candidate allowance 4353, the total fixed charge is bounded by $878998$ six-product units, as $6(878998-(10001/10000)4353)>5247858$. No change to the protected six-product tariff is needed, since the changed primary progression explicitly uses exactly six products per update. Actual searches use integer index checks and exact exponentiation to verify any projected match.

## Amendment n

Use $n=kd_R+\mathrm{form\_pad}$. With $d_R=1$ the padding guard gives $k=n-1$ and $\mathrm{form\_pad}=1$. Place $v_0$ in slot zero and the matrix coefficients in slots $1$ through $n-1$ in row and coefficient order. Encryption and decryption use this order and the same Frobenius representatives of C6. The kernel is exactly $v_0=0$ and $A\hat v=0$. For any fixed witness variant, the uniform independent column zero makes the coefficient matrix slots uniform, with homogeneous slot one and all $n-1$ coefficient slots uniform. The costed coefficient instance and its Euclidean packing are preserved.

## Amendment msis_bound

Set $\mathrm{msis\_bound}=\mathrm{beta\_sis}=B_{\rm E}$. An infinity-short multiple of $v\ne0$ is an integer $x\equiv a v\bmod q$, $a\ne0$, with $0<\|x\|_\infty\le\beta$. For the amended Euclidean problem, a short multiple instead means such a congruence with $0<\|x\|_2\le B_{\rm E}$. Preserve the original infinity theorem as a separate assertion.

The auxiliary infinity assertion at the charged cutoff is valid for every raw stack of guessing probability above $\theta_c$: its rank is at most three by the pivot bound, and every nonzero form-kernel direction has a short multiple in infinity norm at $\beta$ by the inverse argument in I6. Every such multiple packs at that auxiliary radius by the isometry in ell and the exact form-kernel equation. We now prove the analogous conclusions for the actual Euclidean instance on the amended raw-heavy domain.

### An elementary inverse for the needed concentrated directions

Let $v\ne0$ have $v_0=0$ and $\operatorname{gp}(v^\top)>\gamma/g$ where $\gamma=121577/500000$. The field-shift fiber bound from Bsearch forces $v^\top H^{(j)}=0$ for every $j$ because $\gamma/g>1/q$. We may work on the unshifted sampler. The independent draws on its nonzero coordinates are uniform on an interval of $g$ consecutive integers. Shifting the interval to $\{0,\ldots,g-1\}$ changes the target by a fixed translation and does not affect probabilities. We show that the line admits a nonzero integer representative with at most 31 supported coordinates and squared norm at most 496, using the new guard $2g^2<q$.

First take two arbitrary nonzero coordinates $v_i,v_j$. Conditional on the other draws in a maximizing output event, some fixed realization leaves at least $s>\gamma g$ solutions in the $g$ by $g$ integer square to $v_i x+v_j y=t\bmod q$. Relative to any one of these points, the differences lie in the one-dimensional modular kernel of $(v_i,v_j)$. The determinant of any two such differences is thus divisible by $q$. Its absolute value is at most $2(g-1)^2<q$, so it is zero as an integer. The $s>1$ points lie on one integer line. Both coordinates of a nonzero difference are nonzero, since a zero coordinate would force the other to be zero modulo $q$ and its magnitude is below $q$. Let $w$ be the primitive direction of their line. Every integral difference on that line is an integer multiple of $w$ by its coordinate Bezout identity. The reduction of $w$ is in the modular kernel because the scalar divisor of a chosen nonzero difference to make it primitive is nonzero modulo $q$. If $H=\max(|w_1|,|w_2|)$, the span of the $s$ points in its largest coordinate is at least $(s-1)H$ and at most $g-1$. Since $\gamma>1/5$ and $g\ge2^{64}$, we have $5(\gamma g-1)>g-1$ at the admitted cutoff. The largest coordinate of the primitive direction of that plane line therefore has magnitude at most four. Divide the whole vector by a nonzero pivot, and use the resulting signed rational representatives with numerator and denominator bounded by four. Comparisons of these small ratios in the field give exactly their rational comparisons, since cross products are smaller than $q$. Normalize magnitudes by their smallest positive value. The possible positive values are $1,4/3,3/2,2,3,4$ and every pairwise ratio must have reduced numerator and denominator at most four. The value $4/3$ is incompatible with $3/2$ and $3$, while $3/2$ is incompatible with $4$. The remaining pairs among these values are compatible. Thus the set of magnitudes lies in one of $\{1,2,3,4\}$, $\{1,3/2,2,3\}$, or $\{1,4/3,2,4\}$. Clearing denominators and dividing by the gcd gives a primitive list obtained from a subset of $\{1,2,3,4\}$, $\{2,3,4,6\}$, or $\{3,4,6,12\}$. In the last two cases, a primitive list before any common-divisor reduction contains the coprime pair $2,3$ or $3,4$, or contains the coprime pair $3,4$ in the second set. Indeed subsets without any coprime pair in these two explicit lists have gcd greater than one. Common-divisor reductions give subsets of one of the same three lists, up to ordering. Hence every resulting primitive list with at least two entries has a coprime pair, and either all its magnitudes are at most four, or its largest is at least six. A primitive list supported at one position has magnitude one there.

For finite concentration, select at most 32 positions including a coprime pair of positive widths $a,b$ when the support meets two or more positions. After conditioning on all other coordinates, reflect negative coefficients and translate to $\{0,\ldots,g-1\}$. The selected sum spans less than $384g<q$, so a residue determines at most one integer sum. For the two chosen variables alone, put their integer target equal to $z$. The admissible values of the first variable divided by $g$ lie in
\[
 I(z/g)=[0,1]\cap[(z/g-b)/a,(z/g)/a],
\]
and they are spaced by $b/g$ because the two widths are coprime. Thus the normalized mass of the pair is at most $|I(z/g)|/b+1/g$. The first term is the continuous density $f_{a,b}(z/g)$ of the sum of independent uniforms of widths $a,b$. That density is $1/(ab)$-Lipschitz, since the moving interval has two endpoints of slope $1/a$ before clipping and either one or both can have slope zero after clipping. Conditional on the remaining integer sum, apply this pair bound to its translated target. Add independent jitter uniformly in $[0,1]$ to those remaining draws before division by $g$. The weighted argument changes by at most $384/g$, so the pair bound and the Lipschitz inequality give normalized concentration at most the supremum density of the full continuous sum plus $1000/g$. The same argument applies to any selected subsystem containing a coprime pair. For the possible primitive exceptional widths up to twelve, only a three-position subsystem containing a coprime pair and the largest width is needed. If all selected widths are units, any two of them form such a pair.

A convolution with a probability density cannot increase the supremum of another density. For any exceptional primitive representative with width at least six, select it together with a coprime pair. Its continuous bound is at most $1/6$, and the finite allowance leaves it below $\gamma$. Thus all remaining widths are at most four. The convolution of centered uniform intervals is symmetric and unimodal. Indeed its derivative after convolving with one more interval is the difference of the endpoint evaluations, divided by the interval width, so it is nonnegative left of the center. The density at zero is a centered average of the preceding symmetric unimodal density, decreasing as the new width increases. By symmetry in the widths, this proves monotonicity in every width. Convolving with another interval also cannot increase the maximum.

For a list $c_1,\ldots,c_t$ of positive widths let $f(c_1,\ldots,c_t)$ be the maximum continuous density. For $t\ge2$ set $B=\sum_i c_i$. Translating the centered intervals to positive intervals, inclusion-exclusion in the simplex volume and then differentiation gives
\[
 f(c_1,\ldots,c_t)=
 \frac{\sum_{I\subseteq[1,t]}(-1)^{|I|}(B-2\sum_{i\in I}c_i)_+^{t-1}}
 {2^{t-1}(t-1)!\prod_{i=1}^t c_i}.
\]
Write $F_j=f(1,\ldots,1)$ on $j$ positions. For $j=1$ take $F_1=1$. At the support thresholds the exact densities are
\[
 F_{\mathrm{32}}=\mathrm{\frac{520679973964725199436393399689}{2141364232858834067116032000000}},\qquad
 f(1^{\mathrm{28}},2)=\mathrm{\frac{18497593486903125823791655511}{76222086152928465125376000000}}.
\]
Adding $1000/2^{64}$ to either value leaves it below $\gamma$ by cross multiplication. For the all-unit computation the signed numerator summands before reduction are
\[
\begin{gathered}
 45671926166590716193865151022383844364247891968, -197655486810863040000000000000000000000000000000, 360894819597540490151665479186458474093385613312,\\-362790130309680833747591767979275687314807848960, 219972391355742068315873926180119350623642583040, -83006254111795378274259221810705324839983382528,\\19460325019484160000000000000000000000000000000, -2757675685845943900018627373678201879597678592, 223699501249031690015425820834347973659852800,\\-9503495901935228480993156716224843035443200, 183764132713992740287761121786727623557120, -1290244800000000000000000000000000000000,\\2236143977759660661995631776398049280, -460771460157012847042401769881600, 2174112965108926672954982400,\\-1214880290502082560.
\end{gathered}
\]
For the second computation group by the number of unit widths in the subset. Its signed numerator summands before reduction are
\[
\begin{gathered}
 224606387713389961657901448181041462247424, -915684604580286659913186274361650897223680, 1558428143426869436434187063889300994129920,\\-1440841037585956839945463657709293667352576, 789732521035746689301898346363350941696000, -263308067221543197140668022820764248965120,\\52879823089299552233032517875848236236800, -6145935345639358698052709079878467584000, 383747454211446165581183916136338554880,\\-11385522385732646249299515216494592000, 131231019411739815934635100329738240, -415371048965455495756878603878400,\\186818239517597906898832588800, -2697991965183143848181760, 10768717814169600.
\end{gathered}
\]
A support of size at least 32 has a selected subsystem of that size containing a coprime pair. Width monotonicity bounds its normalized concentration below $\gamma$. At size at least 29, if any nonunit is present, choose a subsystem of size 29 containing that nonunit and a coprime pair. The second density bound again puts it below $\gamma$. Thus a concentrated vector has support of size at most 31, with only unit widths at lengths 29 through 31. Its squared norm is at most $\mathrm{16}\cdot \mathrm{31}=\mathrm{496}<\mathrm{23}^2$, and I6 checks the required Euclidean radius. For a full eligible support the normalized concentration is bounded by $\min(1,f(c_1,\ldots,c_t)+1000/2^{64})$.

### Lemma B.8 for every raw-heavy stack and the actual instance

Let the parameters satisfy the amended (P3), and let $W$ be any raw stack of guessing probability above $\theta$. Its rank is at most one because $g^{-2}<\theta$ and the pivot estimate applies to arbitrary matrices. This implies the required upper bound three. Every nonzero kernel vector $v$ in its row space has $v_0=0$ by Amendment n and $\operatorname{gp}(v^\top)\ge\operatorname{gp}(W)>\theta$: a maximal joint fiber fixes every row-space linear combination. Since $\theta=1/(2g)>\gamma/g$, this direction satisfies the elementary inverse hypothesis. Thus the Euclidean inverse just proved supplies an integer short multiple $x$ at the declared radius $B_{\rm E}$. In particular this holds for every raw-heavy stack whether or not it passes or satisfies any tie. Finally, for any nonzero kernel vector and any such Euclidean short multiple, $x_0=0$ by $2B_{\rm E}<q$ and the congruence. The coefficient packing in ell preserves the Euclidean norm and modular multiplication, so its packed vector is nonzero, of norm at most $B_{\rm E}$, and solves the actual uniform matrix challenge by the kernel identity in Amendment n. This proves all three conclusions of the amended heavy-stack result for the same actual costed instance.

### All good marks in the generic monitor

Every usable good stack has rank at most two under $g^3\mu_{\rm tr}\ge 10^{12}$ and $\mu_{\rm tr}<\theta_c$. A usable nonzero rank-one stack has no kernel and already supplies a witness. For if $v$ spans its row space, symmetry writes each matrix as $a_cvv^\top$: write first $W_c=t v^\top$ and compare entries in a nonzero column of $v$. A nonzero cell gives $v_i^2=v_0v_i$ from Booleanity at every $i>0$, so $v_0=0$ would imply $v=0$. The form $z(v)$ has nonzero constant $v_0$. Normalize by $v_0$ to get bits, and use the constraint evaluations, which differ by the same nonzero factor on that cell, to get a satisfying witness. Thus only usable rank-two stacks can require new short lifting.

### Usable rank-two stacks with a homogeneous direction

Let the row space of a usable good stack have dimension two and contain a vector whose homogeneous coordinate is nonzero. Any nonzero form-kernel vector $v$ has $v_0=0$ by Amendment n. A basis of the row space consists of $v$ and a vector with nonzero homogeneous coordinate. Fix an output fiber of the stack of mass above $\theta_c$. On this fiber the first basis row fixes the box-only scalar $v^\top r$. Work with the unshifted sampler, since the good row space annihilates all public directions. After conditioning on all unshifted ordinary and tag draws, the second row fixes at most one independent diamond draw because its homogeneous coefficient is nonzero and $u_0$ is that uniform diamond plus a fixed shift determined by those draws. Thus the mass of this fiber is at most $\operatorname{gp}(v^\top)/g$. It follows that $\operatorname{gp}(v^\top)>g\theta_c$. Since $g^2\theta_c\ge g^2\mu_{\rm tr}\ge\gamma$, the elementary concentration lemma applies and gives a nonzero Euclidean short lift of every such kernel vector with squared norm at most 496, within $B_{\rm E}\ge23$. A usable stack whose row space has no kernel is handled by the original C7 tied classification.

### Usable rank-two stacks in the homogeneous-zero hyperplane

Suppose instead all rows have homogeneous coordinate zero. Choose a basis $u,v$ of the two-dimensional row space with two coordinate pivots whose row pairs in this basis are $(1,0)$ and $(0,1)$, by inverting a nonsingular two-row minor. Write $U=[u\ v]$. Each cell has the form $U X_c U^\top$ for a symmetric two-by-two matrix, using a left inverse just as in C7. In the homogeneous-zero hyperplane, Booleanity is the zero diagonal condition. At the two pivots it forces both diagonal coefficients of $X_c$ to be zero. Since the stack is nonzero, some off-diagonal coefficient is nonzero. For that cell the remaining diagonal entries are $2(X_c)_{12}u_i v_i=0$. The field has odd characteristic, so $u_i v_i=0$ for every coordinate. The two basis vectors have disjoint nonempty supports.

A good stack annihilates all public directions since its fiber mass exceeds $1/q$. Thus each basis direction annihilates all public directions, and their values are those of the unshifted sampler. The box variables on the two supports are independent. A maximal stack fiber has mass exactly $\operatorname{gp}(u^\top)\operatorname{gp}(v^\top)$: the given stacked output determines the two basis row values, and conversely these values determine the stacked output, since the rows span them. Each of the two factors is at most $1/g$ by conditioning on one nonzero-coordinate pivot. The good-mark cutoff therefore gives each factor above $g\theta_c$. For either factor $p>g\theta_c$ we again have $gp>g^2\mu_{\rm tr}\ge\gamma$. Apply the elementary concentration estimate independently to obtain integer representatives $u',v'$ with supports of length at most 31 and disjoint nonempty supports. Their reductions span the same distinct lines. They remain supported on their original supports because the elementary construction scales the nonzero coordinates and restores their original zero coordinates.

Both primitive disjoint-support representatives annihilate every public direction over the scalar field. Each homogeneous coordinate is zero. Since there are at most 31 nonzero terms of magnitude at most 4 times $2^{35}$, each shifted pairing has absolute integer value below $2^{44}<q$. It is therefore zero as an integer. Reducing this integer equation modulo $p_0$ gives the corresponding auxiliary-prime moment equation. Put $e_0=1000/2^{64}$ and $U(t)=\min(1,F_t+e_0)$, the normalized concentration bound for support size $t$. The product of the normalized bounds of the actual two directions exceeds $\gamma$ because $g^2\theta_c>\gamma$. For length two with any nonunit the corresponding bound is $1/2+e_0$, since the continuous density cannot exceed the reciprocal of its largest width.

A unit-only supported vector of length one or two lies entirely on the tags. Indeed the first two weights of an exterior column are both nonzero, and distinct exterior columns have independent first two weights modulo $p_0$, with determinant $xy(y-x)$ for distinct nonzero indices $x,y$. Thus zero or one exterior column is the only possibility when the other coordinate lies within a completion block or the tags, and such a column cannot cancel with a single nonexterior position. Within a completion block all weights are distinct even up to sign over the integers. Completion coordinates in different blocks are on different axes of the weight matrix. So the indicated short unit directions have exactly the six signed vectors of length one or the twelve signed vectors of length two on the three tags. The same exterior-column argument excludes every exterior position on a length-two nonunit side, since both selected coefficients are nonzero.

Let $P=\mathrm{615}$ be the number of nonexterior, nonhomogeneous coordinates, including tags. For a direction of length $t$ with $j$ exterior positions, fix all $t-j$ nonexterior positions and the first $j-b$ exterior positions in their increasing order, where $b=\min(j,h)$ and $h=\mathrm{17}$. Fix also the signed coefficients at the resulting ordered slots. The unknown exterior indices $x_1,\ldots,x_b$ satisfy the first $b$ moment equations
\[
 \sum_{\ell=1}^b a_\ell x_\ell^v=C_v\quad(1\le v\le b)
\]
with nonzero fixed $a_\ell$. All solutions counted have distinct indices. Work now over the algebraic closure of $\mathbb F_{p_0}$. At any such solution the determinant of the Jacobian equals
\[
 b!\left(\prod_{\ell=1}^b a_\ell\right)
        \prod_{1\le i<j\le b}(x_j-x_i)\ne0 .
\]
Indeed the derivative matrix has entries $v a_\ell x_\ell^{v-1}$, so after extracting the row and column factors the determinant is Vandermonde. The characteristic $p_0$ exceeds $h$, and the indices are distinct modulo $p_0$. Consequently these solutions are simple isolated zeros over the algebraic closure, even if other components have positive dimension. In the local ring at such a zero, the equation linearizations span the cotangent space, so the equations generate the maximal ideal by Nakayama’s lemma. The affine Bézout bound gives at most $b!$ isolated zeros, the product of the degrees $1,\ldots,b$. Here only the usual isolated-zero bound over an algebraically closed field is used, as in [Mondal, Theorem I.2](https://pinakimondal.org/books/p1_to_16.pdf). Equivalently, homogenize and successively intersect with the projective hypersurfaces. The sum of component degrees starts at one. For each hypersurface of degree $v$, each component it contains can be retained with unchanged degree, while any component it cuts gives a sum of new component degrees at most $v$ times its degree by the projective hypersurface degree formula. Removing duplicate or redundant components only decreases the sum. An isolated affine zero contributes at least one to the resulting degree sum. The Jacobian determinant ensures that every counted solution contributes in this way. When $b=0$ there is one empty completion.

The bound $b!$ has a useful symmetry factor. For fixed signed coefficients of the unknown slots, let their multiplicities among distinct coefficient values be $\rho_1,\ldots,\rho_c$, allowing zeros. Permuting the unknown indices inside any class of identical coefficients preserves all moment equations. These permutations act freely on the counted distinct-coordinate solutions, since a tuple of distinct indices has trivial stabilizer. Each orbit contains at most one tuple that is increasing in the order of its exterior slots. Therefore the number of admissible increasing solutions is at most $b!/\prod_i\rho_i!$. For a given class cap $c$, this quotient is largest for counts differing by at most one. Indeed transferring a unit from $\rho_i$ to $\rho_j$ when $\rho_i\ge\rho_j+2$ multiplies the denominator by $(\rho_j+1)/\rho_i<1$. With $b=c v+r$, $0\le r<c$, use the bound
\[
 M(b,c)=\frac{b!}{(v!)^{c-r}((v+1)!)^r}.
\]

For every length $1\le t\le\mathrm{31}$ let $m_t$ be an upper bound on the number of nonunit magnitudes. The values in increasing length order are
\[
 \mathrm{1,2,3,4,5,6,7,7,7,7,6,6,6,5,5,5,4,4,4,3,3,3,2,2,2,1,1,1,0,0,0}.
\]
For each $m_t<t$, it suffices that the density of $t$ widths with $m_t+1$ doubles and all others units, plus $e_0$, is below $\gamma$, by monotonicity in the widths. The exact values for these comparisons, indexed by $(t,m_t+1)$, are
\[
\begin{gathered}
 (8,8):\frac{151}{630}, (9,8):\frac{312139171}{1321205760},\\(10,8):\frac{2164159}{9289728}, (11,7):\frac{11151463}{46448640},\\(12,7):\frac{24760444921}{104639496192}, (13,7):\frac{715241003}{3065610240},\\(14,6):\frac{1198031633}{4981616640}, (15,6):\frac{200606807164411}{846417258086400},\\(16,6):\frac{4888952686987}{20922789888000}, (17,5):\frac{40323760331917}{167382319104000},\\(18,5):\frac{2951342670217180717}{12432176686773043200}, (19,5):\frac{133185574953833}{569099884953600},\\(20,4):\frac{2446436524689811}{10137091700736000}, (21,4):\frac{485302177139079479860123}{2040866124900662771712000},\\(22,4):\frac{47902426157402002139}{204363768686837760000}, (23,3):\frac{543504389751924642599}{2248001455555215360000},\\(24,3):\frac{1147914896604762333633098129}{4819165209598765024935936000}, (25,3):\frac{16185083943213590871979}{68938711303693271040000},\\(26,2):\frac{67091604241788489691921}{276985893630910464000000}, (27,2):\frac{3228962562865086593768462553081019}{13532215908553332190020108288000000},\\(28,2):\frac{1280315560352758424282932493}{5444434725209176080384000000}, (29,1):\frac{18497593486903125823791655511}{76222086152928465125376000000},\\(30,1):\frac{9455732655091391308909740675789818231}{39557373543883100657866780547481600000}, (31,1):\frac{520679973964725199436393399689}{2210440498434925488635904000000}.
\end{gathered}
\]
They follow directly from the finite simplex formula, grouping subsets by numbers of units and doubles. If a direction has more nonunits than the displayed limit, monotonicity bounds its density by the corresponding listed value, regardless of its particular widths. The conditional lattice smoothing bound then excludes it. For each remaining case there are at most $2^t\sum_{j=0}^{m_t}\binom tj(\mathrm{3})^j$ signed ordered coefficient lists. At most $c_t=2+2\min(m_t,\mathrm{3})$ different signed classes can occur in any one list, including the unit classes. Consequently an upper bound on the number of eligible signed directions of length $t$ is
\[
 B_t=2^t\left(\sum_{j=0}^{m_t}\binom tj(\mathrm{3})^j\right)
       \sum_{v=0}^{t}\binom P{t-v}\binom N{v-\min(v,h)}M(\min(v,h),c_t).
\]
The binomial coefficients take value zero outside their range. The coefficient and class bounds may count configurations with a common integer divisor; including them only enlarges the bound.

For the two support sizes at least three, the density calculation restricts the smaller size $i$ and the maximum larger size $m_i$ by this table:
\[
 \begin{array}{c|c}
 \text{successive }i & \text{corresponding }m_i\\ \hline
 \mathrm{3,4,5,6,7} & \mathrm{17,14,11,9,8}
 \end{array}
\]
Indeed for each row $U(i)U(m_i+1)<\gamma$, and the next diagonal product $U(i)^2$ after the listed smaller sizes is below $\gamma$. For a length-two nonunit side, $(1/2+e_0)U(\mathrm{7}+1)<\gamma$. These are rational comparisons using the displayed simplex formula and these values at the required indices:
\[
 \begin{gathered}
 F_{3}=\frac{3}{4}, F_{4}=\frac{2}{3}, F_{5}=\frac{115}{192},\\F_{6}=\frac{11}{20}, F_{7}=\frac{5887}{11520}, F_{8}=\frac{151}{315},\\F_{9}=\frac{259723}{573440}, F_{10}=\frac{15619}{36288}, F_{11}=\frac{381773117}{928972800},\\F_{12}=\frac{655177}{1663200}, F_{14}=\frac{27085381}{74131200}, F_{15}=\frac{467168310097}{1322526965760},\\F_{17}=\frac{75920439315929441}{228532659683328000}, F_{18}=\frac{12157712239}{37638881280}.
 \end{gathered}
\]
Convolving additional intervals can only decrease the displayed continuous maxima. Therefore the listed strict comparisons suffice even when the actual directions use nonunit widths.

Bound the number of ordered signed pairs by $H=H_1+H_2+H_3$, where
\[
\begin{split}
 H_1 &=36\sum_{t=1}^{\mathrm{31}} B_t,\\
 H_2 &=128\binom P2\left(18+\sum_{t=2}^{\mathrm{7}}B_t\right),\\
 H_3 &=\sum_{i\ \mathrm{listed}}\sum_{j=i}^{m_i}
             (2-\mathbf 1_{i=j})B_i B_j .
\end{split}
\]
The first term chooses a short unit side on tags and its order, the second allows any signed magnitudes and order for a nonunit length-two direction on nonexterior coordinates, and the third treats the two sizes at least three. All three counts permit overlap between supports as overcounting, so their sum also bounds the disjoint-support pairs actually used. For integer verification, the binomials in each sum can be generated from $b(n,0)=1$ by $b(n,v+1)=b(n,v)(n-v)/(v+1)$, with exact divisions. The three respective strict rational upper bounds are
\[
 \mathrm{45\cdot10^{81}; 33\cdot10^{28}; 72\cdot10^{52}}.
\]
Adding them gives $H<\mathrm{46}\cdot10^{\mathrm{81}}$. No probability estimate requires approximate arithmetic.

Divide by eight for independent sign flips and order on the set of actual disjoint nonempty pairs, which preserves eligibility and image dependence. In the uniform three-row challenge matrix their images are independent uniform vectors, as the pair is linearly independent. Their dependence probability is at most $(q+1)/q^3$, by conditioning on the first vector being zero or on its line. Thus the fixed matrix exception is at most $H(q+1)/(8q^3)<D/q$. For the last strict inequality use $q+1<(101/100)q$, $q>218\cdot10^{74}$, $D>385\cdot10^4$ and compare $101\cdot\mathrm{46}\cdot10^{\mathrm{81}}<800(218\cdot10^{74})(385\cdot10^4)$. The event is fixed on the initially uniform coefficient matrix and bounds adaptive first marks as well. Off the event, the two images are independent and the rank-two row space has no form kernel.

For every Euclidean short multiple produced by the reduction, the exact kernel test and the isometric packing in msis_norm still prove that it is a solution to the actual costed instance. The lifting procedure below is unchanged.

### Exact polynomial-time lifting

Given a nonzero modular kernel vector $v$, choose any coordinate $j$ with $v_j\ne0$. For every coordinate $i\ne j$ form $a_i=v_i/v_j\bmod q$, using its least nonnegative integer representative. The integer pairs satisfying $u\equiv a_i d\bmod q$ form the rank-two lattice generated by $(q,0)$ and $(a_i,1)$, of determinant $q$. If a primitive short multiple $x$ of $v$ exists, then $x_j\ne0$ and the reduced rational $x_i/x_j=u_i/d_i$ has $d_i>0$ and $|u_i|,d_i\le B_{\rm E}$. This pair is in the stated lattice, is primitive as an integer pair, and has length at most $\sqrt2 B_{\rm E}$.

Find a shortest nonzero vector of each such lattice by two-dimensional reduction. Order a basis $u,v'$ so $\|u\|\le\|v'\|$. Subtract from $v'$ the nearest integer multiple of $u$ in its projection, obtaining $r$ with $|u^\top r|\le\|u\|^2/2$. If $\|r\|<\|u\|$, swap and repeat. Otherwise use the reduced basis $u,r$. For a lattice vector with second coefficient zero, the smallest nonzero length is $\|u\|$. With second coefficient $\pm1$, minimizing the first coefficient gives length at least $\|r\|\ge\|u\|$ since the projection coefficient is at most one half in magnitude. With second coefficient of magnitude at least two, the perpendicular length alone is at least $2\sqrt{\|r\|^2-\|u\|^2/4}\ge\sqrt3\,\|u\|$. Therefore the reported $u$ is shortest. If a swap has $\|r\|^2\ge\|u\|^2/2$, the next projection multiplier has magnitude at most one. When it is zero the next reduction stops. When it is $\pm1$, the squared next remainder is at least $\|u\|^2+\|r\|^2-2|u^\top r|\ge\|r\|^2$, so it also stops. Every swap except possibly the final swap thus reduces the squared shorter length by at least a factor of two. Starting from the displayed lattice basis with coordinates of magnitude at most $q$, the integer arithmetic uses polynomial bit time in $\log q$.

If the pair $(u_i,d_i)$ exists, the selected shortest pair has no greater length. If they were independent, the absolute determinant of their two columns would be a nonzero multiple of $q$ and also at most $2B_{\rm E}^2<q$, a contradiction. They are collinear, and the primitive integer pair must equal the shortest up to sign, since the shortest cannot be a proper nonzero multiple of an available shorter pair. Orient the returned pair with positive second coordinate and check its size and congruence. Return failure if no such pair is found in any coordinate.

Let $l$ be the least common multiple of the resulting positive denominators and set the coordinate $j$ of the candidate equal to $l$, with coordinate $i$ equal to $u_i l/d_i$. This is the primitive integer vector with the ratios computed, since any proper integer divisor would contradict minimality of $l$. If the short generator exists this candidate is that generator up to sign. In every case check the line membership with a nonzero modular scalar and the exact squared Euclidean bound before returning a vector. The least common multiple and coordinate arithmetic have bit length bounded by $O(N_\star\log q)$ and the independent two-dimensional computations are polynomial in $N_\star,\log q$. Denote this total bound by $T_{\rm LIFT}$. It gives the same costed packing and success implication in Targets.

## Amendment msis_norm

Set $\mathrm{msis\_norm}=2$ in the concatenated integer coefficient basis of C5. For any kernel vector $v$ and any Euclidean-short multiple $x\equiv a v\bmod q$, $a\ne0$, the bound $2B_{\rm E}<q$ forces $x_0=0$. Packing copies all other coordinates once, inserts zeros and commutes with reduction. Thus $A\hat x=aA\hat v=0\bmod q$ and $0<\|\hat x\|_2=\|x\|_2\le B_{\rm E}$, which proves the universal Euclidean packing clause. The original infinity clause remains true at its own norm and radius, as shown in msis_bound. There the universal raw-heavy inverse proves existence at the declared Euclidean radius for every kernel direction in that domain; the separate usable-mark lemma supplies kernel lifts or a finite unconditional exception for marks above the charged cutoff. The explicit reduction verifies any vector it lifts. Neither the public seed law, ring matrix, ciphertext nor decryption operation counts use the solution norm. Targets proves extraction and the reduction cost.

## Targets

Fix any parameter set satisfying the amended model, the protected system shape, any admissible evaluation points, and the stated group and oracle models. In the chosen modes use the coefficient positions of Amendment n, the base field of Amendment C6 and the grid and masks of Amendment C7, and the single-sector QAP encryption and decryption of Amendment n1. The amended inverse theorem applies by (P3) with Amendments I3, I4 and I6. The charged-mark bound is proved in Amendment Ncmp. Correctness and extraction use the same external witness relation, oracle model, budgets and probability bounds. Internally the projected witness forgets its Boolean tags.

### Correctness with error $2/q$

Fix an external witness $w$, the statement, message and admissible evaluation points. Decryption first computes its completion by Bsearch. Every tag extension used in n1 is a witness of the internal system. If the prescribed weight of $v^{(0)}$ is zero decryption returns $\bot$. Otherwise the chosen target has nonzero weight, whenever the ordinary or direct-normalization branch is selected. The quotient and remainder identities of n1 recover the exact key in these branches, both for the designated setup and for a prescribed admissible placement. They give the settled target value after the three exact integer logarithms and the equality $a_t+b_t-c_t=v^{(t)}$ in the ordinary branch, and directly in the branch where the chosen target base is zero. The evaluation-point branch recovers the exact key on every realization where it is called. Therefore failure is exactly the event of zero prescribed weight, which we bound next.

First consider the key weight for either fixed target. Let $L:F\to\mathbb F_q$ be the constant-slot coefficient functional in the form basis, nonzero because $L(1)=1$, and let $s=n/2-1$. Then the weight of a form value $x$ is $Q(x)=L(x\sigma^s(x))$, with $x$ uniform on the affine space with constant slot one and all $n-1$ remaining slots uniform. The trace map is nonzero: the polynomial $\sum_{j=0}^{n-1}X^{q^j}$ has degree $q^{n-1}<q^n$ and cannot vanish at all $q^n$ field elements. The pairing $(a,b)\mapsto\operatorname{Tr}(ab)$ is therefore nondegenerate, since multiplication by a nonzero $a$ is invertible. Thus $L(x)=\operatorname{Tr}(\lambda x)$ for a unique nonzero $\lambda$, by equality of the dimensions of the field and its scalar dual.

The polar form $Q(x+y)-Q(x)-Q(y)$ is
\[
 \operatorname{Tr}\!\left((\sigma^{-s}(\lambda x)+\lambda\sigma^s(x))\,y\right).
\]
Trace invariance under Frobenius gives this expression. In degree four $s=1$. The constant-coefficient functional is invariant under $\sigma^2$, since the latter changes only signs of the odd powers of $T$. Its trace-dual coefficient $\lambda$ is therefore fixed by $\sigma^2$, by trace invariance and nondegeneracy. Also $\operatorname{Tr}(\lambda)=L(1)=1$. It follows that $\sigma(\lambda)\ne-\lambda$: if equality held, the trace as the sum of four conjugates would be zero. If $\sigma(\lambda)=\lambda$ then $\lambda$ lies in $\mathbb F_q$, and
\[
 0=L(T^2)=\lambda\operatorname{Tr}(T^2)=4\lambda ,
\]
since $T^2=1+\sqrt{11}$ has conjugates $1+\sqrt{11},1-\sqrt{11}$, each repeated twice in the degree-four trace. This contradicts $\operatorname{Tr}(\lambda)=1$. Thus $\lambda^2-\sigma(\lambda)^2\ne0$.

By nondegeneracy the radical of the polar form solves $\lambda x+\sigma(\lambda)\sigma^2(x)=0$. Applying $\sigma^2$ gives $\lambda\sigma^2(x)+\sigma(\lambda)x=0$, since both coefficients are in the quadratic subfield. The resulting two-by-two system has nonzero determinant $\lambda^2-\sigma(\lambda)^2$, so $x=0$. Hence the polar form has rank four. The affine form domain has the single equation that its constant coefficient is one. Restricting the polar form to the parallel subspace loses at most two in rank, at most one for the deleted row and one for the deleted column. The restricted rank is at least two.

For an affine quadratic of rank $d$ over the fixed odd prime field, the proportion of zeros is at most $1/q+q^{-d/2}$. Indeed, use the character sum $q^{-1}\sum_{a\in\mathbb F_q}\exp(2\pi i a Q/q)$ for its zero indicator. A linear change of variables diagonalizes the quadratic part in odd characteristic, by choosing a vector with a nonzero square coefficient, completing its square to isolate it, and iterating. With $a\ne0$ a one-variable sum for a nonzero square coefficient has magnitude $\sqrt q$, even with a linear term: by completing the square the linear term is a unit-magnitude factor, and the squared magnitude of $\sum_x\exp(2\pi i c x^2/q)$ is the sum over $x,y$ of $\exp(2\pi i c(x-y)(x+y)/q)$. The map to $x-y,x+y$ is invertible, and summing first over one new coordinate gives $q$, since only the other coordinate zero has a nonzero inner sum. Every other coordinate has character sum bounded by $q$. After normalization the contribution of all nonzero $a$ to the zero probability is at most $q^{-d/2}$, and the zero character contributes $1/q$. Here the restricted rank $d$ is at least two, so the key weight vanishes with probability at most $1/q+q^{-1}=2/q$. This is sufficient both for the exact correctness target and the secondary-pair bound below.

For the search probabilities condition on all scalar coins except $y$ and the seed matrix. Set $S(z)=\sum_c\gamma_c\xi_c(z)$ on the affine form domain, a polynomial of total degree at most two. If it is identically zero, a nonzero prescribed weight always leads to primary direct normalization. Otherwise it vanishes with probability at most $2/q$ by the polynomial root bound. Independently the first factor $y(v)$ in any prescribed base is uniform and vanishes with probability $1/q$, so the base vanishes with probability at most $3/q$. For two distinct tag variants their two form values are jointly uniform on two copies of the domain: after fixing all other columns, the homogeneous column and a differing tag column give a two-by-two evaluation matrix of determinant $1$ or $-1$ in each free coefficient position. Likewise their two $y$ values are independent uniform, by the same determinant on the corresponding two coordinates and independently of the forms. Hence each pair of base-zero events for distinct tags has probability at most $9/q^2$. The event of one specified primary zero-corner base zero and a zero key weight of $v^{(1)}$ has probability at most $6/q^2$, by joint uniformity of their distinct tags and the key-weight bound.

The fallback requires at least one base zero among $a_0,b_0,c_0$, and either a zero secondary target weight or at least one base zero among $a_1,b_1,c_1$. Otherwise the selector gives an ordinary or direct normalization branch. The three events of the first kind paired with the secondary weight contribute at most $18/q^2$ and the nine pairs of base events contribute at most $81/q^2$. Thus fallback probability is at most $99/q^2\le135/q^2$. An ordinary secondary triple also requires a zero among the three primary ordinary bases, so its probability is at most $9/q$. All bounds hold conditional on the fixed scalar coins and therefore also unconditionally, and all selection events are independent of the integer sampler.

### Extraction and the reduction

Let $\mathcal A$ have the budget $Q<2^\lambda$ of generic group calls and at most $2^\lambda$ queries to each oracle. Fix one bit $b$ and messages $m_0,m_1$, and run the extraction experiment with $m_b$. The extractor reads the answered generic transcript without any oracle calls. It uses the protected extractor sketches for the plain sector. The empty alpha sector can be represented by zero records. It samples three independent probe vectors for each cell, uses the linear combinations of source-group records and pairings to form sketches, tests the sketches of the result and the difference when there is an old record, and directly checks its ordinary assignment against $S$, checks the three tag bits, and returns the ordinary witness only. In rank at most three, there are at most four assignments with first coordinate 1 to test: row echelon pivot coordinates determine the vector, pivot 0 must be present, and at most two remaining pivot choices are bits. Output is therefore always $\bot$ or a witness. A record creation, result, or difference touches $O(K_1N_\star+n)$ field elements, since a source-group record uses at most $K_1$ length-$(N_\star+1)$ vectors or $6A_c$ values, and the pairings compute six such combined sketch vectors. For a pairing, forming the inner products in the G2 record or summing per left leg and combining the G1 vectors uses $O(K_1N_\star+n)$ operations. A test uses $O(N_\star)$ for elimination with at most three rows and $O(N_\star+|S|)$ to generate and check the constant number of candidates. Initialization samples $6A_c(N_\star+1)$ field values, enters the $L$ labels as records whose vectors are materialized on first use, and uses $O(nN+L)$ time. There are at most four tests per result. Thus the extractor uses $O((Q+1)(nN+|S|)+L)$ time because $K_1\le n$ and $N_\star\ge1$.

The reduction on input a uniform $A\in R_q^{k\times\ell}$ samples the seed and programs the raw seed-oracle answers on columns $1,\ldots,\ell$ as $E(A_{ij})$. It samples every other answer lazily as an independent uniform tuple, including column zero, and returns the same tuple on repeated queries. Thus each programmed conceptual coefficient entry is exactly $A_{ij}$, and the raw tuple law is the same as in encryption by invertibility of $E$. If the challenge is supplied in the coefficient representation, the reduction performs these forward transforms once during its initialization. This costs $O(k(\ell+1)d_R^2)$ field operations, within $O(nD)$ for the fixed-degree scored branch because $kd_R\le n$, $\ell+1\le N+616+3000000\le D$, and $d_R$ is guarded by C5. This term belongs to $C_R$. It samples encryption coins as specified, produces the ciphertext for $m_b$, and simulates all generic labels and names and random oracles by the protected lazy tables. It runs $\mathcal A$ once. The extraction steps use the answered generic transcript without its output or the random-oracle query transcript, while the lazy tables implement exactly the direct oracle law. Because the programmed entries are jointly independent uniform ring elements for uniform $A$, all oracle answers including entries at the selected seed have exactly the joint law of the experiment. Private evaluation points are sampled independently of the run.

The reduction keeps records evaluated at its private test point, using the protected rules for guessed operands and for existing records. It tries the first GT result whose label has an existing record of different private value, using the difference expression, and also the target label's record if present. For each tried expression it computes three independent gradient vectors in the plain sector at private recovery points, tests their span for a kernel vector, and applies Euclidean LIFT with radius $B_{\rm E}$ if there is such a vector, selecting any nonzero vector in the computed kernel intersection. An output from LIFT is a short multiple of that kernel vector. The coefficient of $T^0$ in $z(v)$ is $v_0$. All $kd_R$ remaining row coefficients give the equations of $A$ on the packed input once $v_0=0$. Its inactive positions are zero as in ell. Thus a nonzero kernel vector has $v_0=0$ and satisfies $A\hat v=0$. Its short multiple has $x_0=0$ and $\|x\|_2\le B_{\rm E}$ by that lifting algorithm. Reduction and packing commute, and packing preserves all ordinary and tag coordinates by Amendment ell and adds only zeros. This packs the output into a nonzero Euclidean-norm-at-most-$B_{\rm E}$ solution to $A\hat x=0$, exactly for the challenge whose rank, columns, bound, and norm are costed by M1. If no such output is found the reduction returns $\bot$. Denote its success probability by $s_b$. The cost is $t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT}$ with $Q_H$ the maximum per-oracle query count, $C_R=O((N_\star+n)D+\mu)$ for the fixed simulation setup and postprocessing, and $T_{\rm LIFT}$ the time of the lifting step. The reduction-time argument in C7 proves this reduction-time bound on the revised lists, including the original private record and gradient loop costs and the new fixed setup. The inverse conditions and comparison count do not enter those time calculations. The Euclidean lifting-time proof in Amendment msis_bound applies since $2B_{\rm E}<q$ and $2B_{\rm E}^2<q$ by (I6). In particular the cost is $t+O(Q+d_R Q_H+\mu)+\operatorname{poly}(D,\log q)$ using $n,N_\star\le D$.

Here is how the first-mark bounds apply to these algorithms. The degree and view for the new field encoding and the needed gradient formula are derived above. The record invariant uses no inverse premise: setting all guesses to zero commutes with additions and pairings, and before the first mark every reused label comes from formally equal expressions. Formally equal target expressions have identical stacks by the fiber equations applied to their difference for every field search vector. Thus their records also have equal sketches. A good mark is defined at the lower cutoff $\theta_c$, including the intermediate interval $(\theta_c,\theta]$. Its stack is usable with the three field ties of Amendment C7 by the revised view. Its rank is at most two by the pivot bound and $g^{-3}<\mu_{\rm tr}<\theta_c$. The stack is nonzero, since a zero difference stack would imply formal equality and a zero key stack would imply zero key corner. Amendment msis_bound gives the needed short lift for the rank-two homogeneous sector and bounds the exceptional coefficient matrices with probability less than $D/q$ in the homogeneous-zero sector. Rank-one usable stacks have no kernel by Booleanity. Thus outside the exceptional event, whenever a good mark has a kernel direction it has a Euclidean short representative within the guarded radius.

For the detection statement of Lemma B.14(c), take any first mark carrying an expression. This includes charged guess-free target comparisons and recorded-key hits. At a difference mark the guess-free difference is formally nonzero, and setting all guess variables to zero therefore preserves it. The earlier operand records supply that difference, including the zero record assigned to an old pure guess if it is used as an operand. Clearing denominators gives a polynomial nonzero at some formal search vector and valid coin tuple, hence a nonzero polynomial jointly in the coordinates and coins. The test samples the formal search coordinates uniformly and independently of the valid private coins. The actual law of the emitted vector is used for first-mark probabilities but is unnecessary for this private identity test. Earlier formal equalities still hold at every private point, so a nonzero private evaluation identifies exactly the marked difference. The product-set root bound gives failure probability at most $d_f/(q-D)\le\varepsilon_f$. A recorded-key mark carrying an expression already has its guess-free expression in the table, by the record invariant; that record persists. A collision whose difference contains a guess does not carry an expression. Name negatives are target results and obey the same invariant.

For a recognized good mark, the coefficient-vanishing and derivative calculation of the algebraic view subsection place each sector gradient in that sector row space. There is no nonzero alpha stack. For any proper subspace of the mark row space choose a linear form zero on the subspace and nonzero on the row space. Its value on one gradient, divided by $\pi$, is a polynomial of degree at most $n+2+2K_2$, using the seed-mode bound in the C7 degree ledger. This polynomial is nonzero by isolating the constant term in $\varepsilon$ and the distinct monomials $s_X\upsilon^{k_c}y_i$. The valid values for the independent coin coordinates have sizes at least $q-D$, by the independent coin support argument. The polynomial root bound, with $q-D$ in place of $q$ in its proof, bounds the chance of failing to increase the span while it is proper. Three independent points and rank at most three give failure at most $3(n+2+2K_2)/(q-D)\le\varepsilon_f$, by $2n\le D$ and $2K_2\le n$ and the formula for $\varepsilon_f$. Thus outside the exceptional-matrix event, on a good first mark with a kernel vector the reduction finds a kernel vector in the appropriate span and produces the MSIS output except with the two stated probabilities. The unconditional probability of a good kernel mark is at most $s_b+2\varepsilon_f$ since $d_f/(q-D)+3(n+2+2K_2)/(q-D)+D/q<2\varepsilon_f$ as in Amendment E.

For a good first mark with no kernel the C7 classification of the actual three ties gives an extended witness in its row space. Its ordinary projection satisfies the external system. In that sector the linear map from a tuple of probes to $\sum_c W_cv_c$ has image the row space, as each matrix is symmetric and the sum of its images is the row space of the stack. Uniform independent probe tuples give three independent uniform vectors in this space, even conditional on the run. In dimension $a\le3$, the chance of failing to span is bounded by $\sum_{j=0}^{a-1}q^{j-3}<2/q$: equivalently the $a$ rows of the random $a$-by-3 coordinate matrix are independent uniform three-dimensional vectors and the next row falls in the span of $j$ independent previous rows with probability $q^{j-3}$. At a difference mark the extractor tests the record difference. If the old entry is a pure guess, a guess-free difference requires the result to contain that same guessed variable with coefficient one. The label has therefore been used in an answered call, possibly the current call, and has a zero record by the test. At a key mark it tests the record of the result that obtained the target label. An initially received record has zero stack and thus is no good mark. These facts from the record invariant show that if the sampled vectors span, the witness is among the assignments tested. So the probability of a good first mark with no kernel vector and with extractor failure is at most $2/q$.

Let $u=2Q+2$. Every target query run has a first mark. The initial and guessed-mark estimates in Amendment E and the charged-mark estimate of Amendment Ncmp bound their three probabilities by
\[
\left(\binom{L_1}{2}+\binom{L_2}{2}+\binom{L_T}{2}\right)\varepsilon_f,\quad
N_{\rm cmp}(u)(\theta_c+\varepsilon_f)
+\left(\binom{L+3u/2}{2}+L+3u/2\right)\varepsilon_f,\quad
2^\lambda/N_{\rm free},
\]
respectively. These estimates concern the same sampler, oracle and record laws and use only the already checked view and degree properties, budget, and label counts. Together with the two good-mark cases they cover the event of a target key query and no witness. Their sum is at most $s_b+E(u)$: the good-mark excess is $2\varepsilon_f+2/q\le (8u+8)\varepsilon_f$, using $\varepsilon_f\ge1/q$; the exact guess term is $2^\lambda/N_{\rm free}$ by Amendment E. By (P5) and the generic-ledger implication of Amendment Ncmp $E(2Q+2)\le(Q+1)/2^\lambda$. Hence for each $b$ the target-query and no-witness probability is at most $(Q+1)/2^\lambda+s_b$, with exactly the stated oracle budgets and one MSIS instance. This proves Theorem 5.9 with its extraction time and soundness as above.
