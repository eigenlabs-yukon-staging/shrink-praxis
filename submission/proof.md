# Praxis with a Euclidean coefficient-norm SIS reduction

Write $N_\star=N+475$ for the internal box dimension.

## Amendment C5

Write $d=d_R$, $h_R=\mathrm{ring\_log}$, $p=\mathrm{pack\_digits}$, $p_f=\mathrm{form\_pad}$, $A_c=3n/2$, $S_0=\lceil(D-1)/\nu\rceil$, and $m=k(\ell+1)d$. Put $J_Q=\lceil(D-1)/\Delta\rceil$, $J_R=\lceil\nu n_{\mathsf c}/\Delta\rceil$, and $J=J_Q+J_R$.

Require $\mathrm{ring\_mode}=d_R=1$, $h_R=0$, $\lambda=100$, $N=391693$, $\nu=2048$, $n_{\mathsf c}=1692$, $p,p_f\in\mathbb Z$, $1\le p\le d_R\le4p$, $p_f=3$, $n=3296$, $K_1=103$, $K_2=16$, $J\le28$ and $m\ge60000000$. The scalar arithmetic guard is $W+V\le 3m$, where $W$ and $V$ are the following integers:
\[
 W=d\big((\ell+1)(3\lfloor k/2\rfloor+2(k\bmod 2))+2\lfloor k/2\rfloor\big)
\]
\[
 \begin{split}
 V={}&2D+N+472+n_{\mathsf c}+32+(2K_1+6K_2+9)(N+476)+2K_2\\
    &+(\Delta-\Delta/\nu+2S_0+16)+(J+1)A_c+C_{\rm mask}\\
    &+4(N+476)+70(n+J+1)+10000+189336+100+(N+476)+3\cdot472+16976400 .
 \end{split}
\]

The degree-one ring is $\mathbb Z$ with unit basis $(1)$ and reduction $\mathbb F_q$. Take evaluation, its inverse and transposes to be identities. Each seed-oracle entry is a uniform independent scalar, reused on repeated queries. The MSIS challenge programs the nonconstant columns by their scalars, and column zero is independent. No split-basis conversions are needed. The two mask products use the scalar row pairs in $W$. The extra terms in $V$ cover the four fixed-form products per coordinate, the C6 coefficient support, the $N+476$ scalar products for the shifted sampler and the $3\cdot472$ new nonzero Booleanity entries.

## Amendment I3

The full predicate is

```text
Lambda1 >= 2*sqrt(3)*R_tr*sqrt((N+475)) and Lambda2 >= sqrt(2)*pi*R_tr**2*(N+475) and Lambda3 >= 20*pi*R_tr**3*(N+475)*sqrt((N+475))/(9*sqrt(2)) and (333137/10**6 < 166667/500000 and 19589/10**6 < 49/2500 and 333113/10**6 < 166667/500000 and 15461/10**6 < 49/2500 and 4*(408516339517/125000000000)**2 < 171/4 and (315501/100000)**2*(1+1/2**29)**4*(171/4) < (20629/1000)**2 and 39**2*(1+1/2**29)**4*(171/4) < 256**2)
```


The geometric clauses of (I3) are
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
Amendment H3 sharpens this to $h\le H_3$.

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

### Dependence of the inverse results

This map applies to I3, I4, H3, T_tr and I6, all in the inverse-conditions block.

| Background result | Use of the amended conditions |
| --- | --- |
| Admissibility | P3 means the conjunction with these five replacements. The construction, label, norm-order and generic budget clauses use their own proofs and contain none of the changed inverse inequalities. |
| Lattice definitions | Use index sets inside $[N_\star]$. Saturation, fibers, height and index are the same exact algebraic definitions. Regularity still uses $mh\le\Gamma_d/g^d$ with the checked constants and the proved height. It contains no inverse output radius. |
| Trimming definition | The ellipsoid uses its basis Gram matrix and $R_{\rm tr}$. The change of basis acts by congruence on that Gram matrix. Neither $H_3$ nor $T_{\rm tr}$ enters its shape. The new dimension bound is $N_\star$. |
| The inverse theorem | I6 proves each lifted prefix and terminal vector using the sparse count, regularization, adjusted height, difference bound and final radius. Euclidean output uses the additional guards in msis_bound. |
| Prefix index and regularity | The index and ceiling arguments below use the basis and the box, not the new covariance or final radius. H3 proves the rank-three conclusion from the checked mass and $\Gamma_3$. |
| Trimming tail | The moment bound below uses only the independent box law and $R_{\rm tr}$ via I2. None of the changed height, growth, sparse-count and output-norm tests enter that tail calculation. |
| Sparse projection | The count below uses the regular ellipsoid and the three new $\Lambda_d$ bounds. The final radius and difference factor are absent. The latter factor enters only the subsequent lifting of modular normals in I6. |
| Regularization | The downward construction below uses the sparse count, the height proof of H3, the trimming tail and the I4 growth inequalities. $T_{\rm tr}$ and the terminal norm bound enter only the subsequent inverse. |

## Amendment I4

The result-by-result inverse dependency map in I3 applies. The proof of each use of this entry follows.

Require $g^2\le2^{40}\cdot2^\lambda$ and the conjunction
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
I3 and I6 use the amended height. The range gives $\sqrt g\le2^{10}2^{\lambda/4}$ for expected group work.

## Amendment H3

The result-by-result inverse dependency map in I3 applies. The proof of each use of this entry follows.

Let
\[
 H_*=\frac{\xi_{\rm tr}}{g^3\mu_{\rm tr}-\xi_{\rm tr}/g},\quad
 A_g=(1+1/\sqrt g)^{255},\quad B_g=(1+1/\sqrt g)^{256},\quad M=g^4\mu_{\rm tr},
\]
and set $j=\max\{1,\lceil M/A_g\rceil-1\}$ and $s=\lceil\max\{0,B_g-M\}\rceil$. The amended definition is
\[
 H_3=\min\{H_*,\lceil g/j\rceil-1+s H_*\}.
\]
The protected (I2) ensures that the denominator of $H_*$ is positive. If $M\le A_g$, then $B_g>A_g$ gives $s\ge1$ and the amended expression equals $H_*$. If $M>A_g$, then $j$ is the largest integer strictly below $M/A_g$, so $M>jA_g$, including at integral ratios.

Let $\Theta$ be a saturated rank-three lattice with maximum fiber density $m(\Theta)\ge\mu_{\rm tr}$. The prefix count in Amendment I3 gives $h=\prod_i s_i$, $m(\Theta)\le g^{-3}F$, and $F=\prod_i \lceil g/s_i\rceil/g$ on the list of nontrivial step orders $s_i\ge2$. The expansion bound there already gives $h\le H_*$. We now show $h<g/j$ whenever $M>A_g$.

Assume $h\ge g/j$. An order $s_i\le\sqrt g$ has $\lceil g/s_i\rceil/g\le(1+g^{-1/2})/s_i$. If all orders have this property, keep only the shortest initial list of orders with product at least $g/j$, taking the empty list when $g/j\le1$. Its length is at most 255 because each order is at least two and the product preceding the last order is less than $g/j\le g<2^{254}$ by (I1). The discarded factors in $F$ are at most one. The resulting bound is $g F\le jA_g$.

If at least two orders exceed $\sqrt g$, their two factors in $F$ are at most $g^{-1/2}+g^{-1}$ each. Keeping just those factors gives $gF\le(1+g^{-1/2})^2\le jA_g$. In the remaining case let $s_*$ be the unique order exceeding $\sqrt g$, $a=\lceil g/s_*\rceil$, and $P$ the product of the other orders. The assumption implies $jP\ge g/s_*$, hence $jP\ge a$ because $jP$ is integral. From the other orders retain the shortest initial list of product at least $a/j$, taking it empty when $a/j\le1$. Its length is at most 255 by the same preceding-product bound, since $a\le g$. Its factors have product at most $A_gj/a$. Multiplying by the $a/g$ factor for $s_*$ and discarding the rest gives $gF\le jA_g$ also in this case.

All three cases contradict $M\le g^4m(\Theta)\le gF\le jA_g<M$. Hence $h\le\lceil g/j\rceil-1$ for $M>A_g$. Combining with the old continuous bound and the nonnegative term $sH_*$ gives $h\le H_3$ on the whole amended domain.

The prefix expansion gives $m(\Theta)h\le g^{-3}\xi_{\rm tr}(1+h/g)\le g^{-3}\Gamma_3$ by I4. This gives regularity at the amended height.

## Amendment I6

The full predicate is

```text
(2*beta < q and H1 <= beta and 4*H2*q <= 3*beta**2 and 2509*floor(H3)*q**2 <= 1000*beta**3) and R_tr == 20 and g >= 2**55 and (N+475)*16777216 <= g and H3*16777216 <= g and H2**10 < g**19 and 1000*eps_tr <= mu_tr and g**4*mu_tr >= 10000 and is_int(beta_sis) and 1 <= beta_sis and 2*beta_sis < q and 24*beta_sis**4 < q**3 and beta_sis*g**2*mu_tr >= sqrt(N+475)*Gamma1 and beta_sis**2*g**2*mu_tr >= (1191015871983/50000000000)*q and g**3*mu_tr >= 5/12+2**(-40) and g >= 2**64 and H1 < g**4 and beta_sis*g*mu_tr >= 27368000 and g%5342931457063200 == 0 and 3200000000000000000000*g**2*mu_tr <= 20629/1000 and eps_tr*g**3 <= 1/2**42 and 4096*(N+475)*2**29 <= g
```

The result-by-result inverse dependency map in I3 applies. The proof of each use of this entry follows.


The infinity-norm clauses of the new (I6) are
\[
 2\beta<q,\quad H_1\le\beta,\quad
 4H_2q\le3\beta^2,\quad 2509\lfloor H_3\rfloor q^2\le1000\beta^3.
\]
The inverse proof uses amended (I3), (I4) and H3. The height definitions H1 and H2 and conditions (I1), (I2) and (I5) retain their meanings.

The dependency map in I3 applies to the final lift below.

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
In rank three, $h(\Theta)\le\lfloor H_3\rfloor$ by Amendment H3 and integrality. Hence
\[
 \operatorname{vol}_3(\beta K_B)\ge (8/(2509/1000))\,\beta^3
 \ge (8/(2509/1000))\,(2509/1000)\lfloor H_3\rfloor q^2
 \ge 8\det L .
\]
The volume implication gives a nonzero $u=B_J z$ in $L\cap\beta K_B$ in each rank. Put $x'=Bz$. It is nonzero because its coordinates in $J$ are $u$, and its norm is at most $\beta$ by the definition of $K_B$. Modulo $q$, $x'$ is a multiple of $v_{[N_0]}$ since $z\in Z$. If that multiple were zero, each integer entry of $x'$ would be divisible by $q$. As $\|x'\|_\infty\le\beta<q/2$ this would force $x'=0$. Extend $x'$ by zeros in the deleted positions, including coordinate 0, to obtain the required short multiple.

### Conditions for the Euclidean reduction

The gate uses $g^3\mu_{\rm tr}\ge 5/12+2^{-40}$ for the actual sampler. This implies the weaker inverse density condition below.

Write $B_{\rm E}=\mathrm{beta\_sis}$, $N_\star=N+475$, $\mu=\mu_{\rm tr}$, $e=\varepsilon_{\rm tr}$ and $\alpha_*=166667/500000+2^{-24}\le g^3\mu$. The Euclidean constants are $C_2=20629/1000$, $C_{2,\rm all}=256$ and $C_1=27368000$. Amendment msis_bound proves the short-multiple conclusion.

## Amendment Ncmp

For the variable $u$ used by the bound $E$, set
\[
N_{\mathrm{cmp}}(u)=\frac{u(u+10)}8 .
\]
The remaining formula for $E$, the values of $u=2Q+2$ used by the proof, and the two tests in (P5) are as specified in the protected model. The new count applies to the bad events that can pay a $\theta$ charge. The other pair and entry terms continue to pay for the full collection of possible coincidences.

### Coupling and bad events

Fix the matrix and the symbolic run with independent uniform labels and an independent mask. Couple it to the evaluated run up to the first collision of formally distinct expressions or the first target key query. For a new value both runs assign the same fresh label. A guessed operand has an independently sampled variable, which is the real exponent when it is unused. If it collides, the real run redraws uniformly from unused exponents and the symbolic collision is already a bad event even if the real monitor has not yet marked. The true and uniform masks agree in law before the first target query by replacing that unseen oracle answer with the chosen mask XOR message. A first non-initial collision of guess-free target difference is good if its identity holds formally at the sampled search vector and has a heavy stack. Its later expression is a call result, since fresh operands contain distinct new guess variables. A guess-free entry equal to the target with a heavy stack is good in the same way. Both good cases are handled in Targets.

For each remaining collision compare the difference to zero, and for each remaining key-value event compare its expression to $\kappa$. A guess-free source difference and a target polynomial nonidentity at fixed search vector cost at most $\varepsilon_f$ by C7. For a genuinely guess-dependent expression a nonzero guess-monomial coefficient is either a nonzero scalar or a formally nonzero source expression, since only pairings can produce products of positive guess degree. For each fixed $r$ such a source coefficient cannot vanish identically on the valid coins by C7 and $\varepsilon_f<1$. After clearing denominators the terms with one guess have degree at most $d_f+1$, and those with two have degree at most eight. The polynomial root bound on independent coordinate supports of size at least $q-D$ is $(d_f+1)/(q-D)\le\varepsilon_f$. The label comparison at an unassigned target itself uses the separate guessed-mark bound. In a guess-free target event formally identical at fixed $r$, the stack is nonzero: a zero stack is globally equal by the view, impossible for a symbolically distinct pair, and cannot equal $\kappa$. If the stack is light, the identity implies its fixed joint fiber equations, a cost of at most $\theta$ when revealing $r$. These events are the only ones that may need $\theta+\varepsilon_f$. Symbolic labels, the independent mask and the adversary's coins determine the run before the revealed value of $r$, so the union bound applies even to adaptive calls.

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

### Ledger and extractability error

Every coefficient of $E$ in $u$ is nonnegative by $L\ge1$, $N_{\rm free}>0$, and the comparison formulas. Hence $E(2Q+2)-(Q+1)/2^\lambda$ is convex and is nonpositive at both endpoints by P5. At $U=2^{\lambda+1}$ we also have $N_{\rm cmp}(U)-N_{\rm cmp}(2)>2^{2\lambda-1}$, yielding $\theta<2^{1-2\lambda}$. Since $E(2)\ge24\varepsilon_f$, P5 gives $\varepsilon_f<1$.

For each bit $b$, let $f_b$ be the probability of a target query and extraction failure. Couple the bits with the same uniform public mask, all other answers, and the target answer programmed to the mask XOR message. They share the target-query probability $p_T$ since the transcripts agree before that query. Without it the successful bit guess with extraction failure contributes at most $(1-p_T)/2$; with it the contribution is at most $(f_0+f_1)/2$. Using $p_T\ge(f_0+f_1)/2$ gives $1/2+(f_0+f_1)/4$. Targets bounds each $f_b$ by $(Q+1)/2^\lambda+s_b$, with $s_b$ the success of its MSIS reduction. This gives the extractability error $(Q+1)/2^{\lambda+1}+\operatorname{Adv}^{\rm MSIS}(t_R)$ in the same oracle and runtime budgets; outside those budgets the trivial error bound is $1/2$.

## Amendment D

The external constraint system and its $N$ external Boolean variables are fixed. Internally add the 472 ordinary Boolean padding coordinates of Bsearch, followed by three Boolean tags $\mathsf b_1,\mathsf b_2,\mathsf b_3$. The dimension of the nonhomogeneous vector is $N_\star=N+475$. The added coordinates have only Booleanity constraints. Every external witness has the explicit padded completions in Bsearch for all eight tags. Any internal witness projects to an external witness because the old constraints have their original evaluations. Throughout the decryption description the notation $(w,b_1,b_2,t)$ means the canonical completion of the external assignment, with the sixteen dedicated ordinary pad bits set to $t$. For fixed $t$ the ordinary pad bits are identical in the four corners. For expressions indexed by ordinary coordinates use $w$ with the canonical padding at $t=0$ and then combine the sixteen dedicated pad directions with the third-tag direction.

Use $N_\star+1$ distinct Booleanity points $d_0,\ldots,d_{N_\star}$, a distinct key point $\rho$, and the same $n_{\mathsf c}$ cosets of size $\nu$ for the external constraints. Hence $D=N+477+\nu n_{\mathsf c}$. The finite setup selects $n_{\mathsf c}$ distinct order-$\nu$ cosets and $N+477$ unused singleton points inside $\mathcal H_M$ of order $M=2^{22}$, available by C3. There are $M/\nu=2048$ small cosets to choose from and $M-\nu n_{\mathsf c}=729088$ unused singleton positions. Any such arrangement has the same finite counts; there is no larger-block condition. The public constraint and term labels fix which raw point-value records are used in each position. For an externally supplied labelled record, setup can use any arrangement inside the stated subgroup, keep the raw vectors and apply the corresponding $Z_0$ factors. Every constraint sum divides out precisely those factors, so its predicate is unchanged. If the evaluation points are externally prescribed in the field, the same scheme uses them directly with general interpolation instead of the subgroup FFT; the polynomial identities and correction arrays do not require subgroup membership beyond the constraint coset definition.

 At $d_0$ set $A=0,B=e_0$. At $d_i$, $i>0$, set $A=e_i-e_0,B=e_i$, including the 475 new Booleanity points. Fix a public primitive eighth root $\omega_8$ in the scalar field, which exists because $8\mid q-1$. Set $c_*=(\omega_8+\omega_8^{-1})^{-1}$; indeed $(\omega_8+\omega_8^{-1})^2=2$ since $\omega_8^2+\omega_8^{-2}=0$. At $\rho$ set $A=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$ and $B=c_*(e_{\mathsf b_1}+e_{\mathsf b_2}-e_0)$. On the constraint cosets keep the protected evaluations, extending those linear forms by zero in the padding and tag entries. The coordinate polynomials are the unique interpolants of degree below $D$. Store their sparse point-value descriptions rather than a dense coordinate-by-degree table. Define $Z_0$ to vanish at all $d_i$ and $\rho$, $Z$ at every evaluation point except $\rho$, $Z_*=(X-\rho)Z$, and $L_\rho=Z/Z(\rho)$. Thus $Z_*=Z_0Z_{\mathcal K}$, where $Z_{\mathcal K}=\prod_t(X^\nu-\delta_t^\nu)$ is the monic coset vanishing polynomial.

Here is the QAP criterion under this setup. For a symmetric $W$, $P_W=A^\top W B$ takes values $0$ at $d_0$, $W_{ii}-W_{0i}$ at $d_i$ with $i>0$, and $c_*^2(W_{\mathsf b_1,\mathsf b_1}+W_{\mathsf b_2,\mathsf b_2}+2W_{\mathsf b_1,\mathsf b_2}-W_{0,\mathsf b_1}-W_{0,\mathsf b_2})$ at $\rho$. Once the Booleanity tests hold, this last expression equals $W_{\mathsf b_1,\mathsf b_2}$, using symmetry and $2c_*^2=1$. On each constraint coset $P_W/Z_0$ is the list of terms in that constraint's quadratic test. Let $R_W$ be the polynomial of degree below $\nu n_{\mathsf c}$ interpolating these coset values. The sum of $X^a$ on $\delta_t\mathcal G$ is zero unless $\nu\mid a$, in which case it is $\nu\delta_t^a$. Among degrees below $\nu n_{\mathsf c}$, the multiples of $\nu$ give an invertible Vandermonde matrix in the distinct $\delta_t^\nu$. Consequently all coset sums vanish if and only if $R_W$ omits all divisible powers. Under the Booleanity and constraint tests, $P_W-W_{\mathsf b_1,\mathsf b_2} L_\rho-Z_0 R_W$ vanishes at every evaluation point. It is therefore divisible by $Z_*$, with quotient degree below $D-1$ from $\deg P_W\le2D-2$. Equivalently $P_W-Z_0R_W$ is divisible by $Z$ with quotient degree below $D$. Conversely, either such identity with an allowed $R$ implies the Booleanity values and the coset sum tests by evaluation, and $R$ is the unique interpolated remainder. In the key identity, evaluation at $\rho$ gives exactly the specified corner $W_{\mathsf b_1,\mathsf b_2}$. For a witness vector $v$, these identities apply to $vv^\top$, with $P_v=A_v B_v$ and key corner $\mathsf b_1\mathsf b_2$.

The Booleanity evaluations $A(d_i)=e_i-e_0$ span the sum-zero hyperplane and $B(d_i)=e_i$ give a basis. At the key point $A$ has coordinate sum $2c_*\ne0$, completing its span. Store the sparse point records and $O(D)$ interpolation data. Scalar evaluation sums the records with tabulated Lagrange weights. Setup uses $O(|S|+D\log D+\log q)$ work including the padded Booleanity points charged in C5.

## Amendment ell

Set $p=\mathrm{pack\_digits}$ and $\ell=\lceil(N+472)/p\rceil+3$. Divide the $N+472$ ordinary coordinates into successive blocks of $p$, padding the final block with zeros. Place each block in positions zero through $p-1$ of its ring column and zero-fill other positions. The range $1\le p\le d_R$ from C5 provides these distinct positions. Put each of the three tag coordinates in the constant position of its own separate following column. Column zero takes the independent homogeneous entry. All matrix columns have uniform independent entries in the ring.

Packing is injective, preserves the coefficient Euclidean norm and commutes with reduction and scaling. The first three form slots are $v_0$ and the two fixed forms of n. A kernel vector has $v_0=0$, vanishes on both fixed forms and satisfies $A\hat v=0$, so every short multiple packs to a nonzero SIS solution of the same norm. For a tagged witness, the independent homogeneous column contributes a uniform vector in the last 3,293 slots, even after conditioning on the other columns. Slot zero is one and slots one and two are the prescribed $(H^{(j)})^\top v$, $j=1,2$. This is the affine law used in Targets.

## Amendment Bsearch

### Padded witness and fixed sampler direction

Let $h$ be the public sampler direction, separate from both fixed form rows in Amendment n. For a prime $P$ and digit base $B=5(P-1)+1$, define
\[
 M_{P,B}(i)=i+\sum_{j=2}^5 B^{j-1}(i^j\bmod P),
\]
with all residues in $[0,P-1]$. For indices between 1 and $P-1$ the sums of five such codes distinguish multisets, also with repetition and with zero indices used as padding. Indeed, mixed-radix expansion recovers the sums of all five digits, as each is at most $5(P-1)<B$. Newton identities over the prime field, with divisions by $1,\ldots,5$ valid, recover the elementary symmetric coefficients and hence the same five roots. Use the same argument for equal shorter lists after zero padding.

Give each external coordinate $1\le i\le N$ weight $h_i=m[1+16M_{524287,2621431}(i)]$, where $m$ is the fixed public prime specified below. For primality of 524287, the factors of $P-1$ are $2,3,7,19,73$ with multiplicities $1,3,1,1,1$. The corresponding complementary powers of 3 are $524286,69492,255704,256,117005$, and the full power is one, so the order is $P-1$ and $P$ is prime. For all external weights,
\[
 \sum_i h_i\le E=21325429304391763935701323561166878816680728854528<2^{164}.
\]
This follows by bounding $m$ by $2^{37}$, $i$ by $N$ and each reduced higher power by $P-1$. A zero sum of these weights with nonzero integer coefficients of total absolute mass at most eleven forces equal positive and negative multiplicities modulo 16, hence exactly equal counts at most five. The moment property rules out all such nontrivial sums.

Use 164 pairs with differences $2^j$ for $0\le j<164$, 128 fixed-one singletons and 16 dedicated third-tag singletons, making 472 ordinary pad bits. Give the 308 pairs and singletons distinct group numbers $a=1,\ldots,308$ in that order. Define $J_a=2^{62}+1+64M_{311,1551}(a)$. The prime 311 has nonzero residues at each of the primes $2,3,5,7,11,13,17$ up to its square root. Its digits again distinguish five-sums. Every $J_a$ is $1\bmod64$ and lies strictly between $2^{62}$ and $(33/32)2^{62}$ by the digit bound $1+64[308+310\sum_{j=1}^4 1551^j]<2^{57}$. Use high part $2^{168}J_a$ in group $a$, adding its assigned low difference only to the larger member of a pair. An ordinary weight is then strictly below $h^{\max}=(33/32)2^{230}+2^{163}$.

The first two tag weights are zero and the third is minus the sum of its 16 dedicated weights. The homogeneous weight $h_0$ is minus the sum of all 128 fixed-one weights and all 164 larger pair weights. Start an honest completion with precisely these ordinary pads on. Switch pair choices at the nonzero bits of the external weighted sum, thereby subtracting it exactly. Toggle all 16 dedicated pads exactly when the third tag is one. This gives the explicit honest completion with $h^\top v=0$ for every external witness and every choice of the three tags. All operations needed to choose the bits are integer sums and binary digits. The pads have Booleanity tests but no original constraints.

For use in dense pivot rows, consider a signed coefficient vector on ordinary coordinates and the tags, with total absolute mass at most eleven, support at most ten, magnitudes at most two, and with at most three total positions if two magnitudes two occur. Suppose its dot product with $h$ is zero modulo $q$. Each ordinary weight has absolute value less than $h^{\max}$, the third tag weight is less than $16h^{\max}$ in magnitude, and $176h^{\max}<q$. Hence it is an integer zero. The low part of the dot product has absolute value strictly less than $2^{168}$ since each low coordinate is at most $\max(E,2^{164})$ and there are at most eleven signed units. Thus high and low parts vanish separately. A nonzero third-tag coefficient contributes $\pm16$ or $\pm32$ modulo 64 in the high group codes, which cannot cancel the other coefficients' signed sum of magnitude at most ten. Without this tag, the zero high part forces equal positive and negative multiplicities modulo 64 and hence exactly. The five-moment property of the group codes implies balance within each group. Therefore every nonzero padded group contribution is an opposing full pair. If any pair contributes a doubled difference, it is the sole pair, because two coefficients of magnitude two leave at most one other active position. That nonzero low difference is not divisible by odd $m$. Otherwise all full pairs contribute with unit signs. If there is no external term the distinct powers of two cannot cancel, by the largest active power exceeding the sum of all smaller powers. If there is an external term, at most four pairs can occur by the support bound. Their low sum cannot be a multiple of $m$. 

### A modulus avoiding short signed powers

Let $x=2^{36}$ and choose $m$ to be the least prime in $(x,2x]$ that divides no nonzero sum of at most four distinct signed powers $2^j$ with $0\le j\le163$. The following count proves such a prime exists. The product $P(t)$ of the primes at most an integer $t$ satisfies $P(t)\le4^t$. For $t=1,2$ this holds directly, and for even $t>2$ use $P(t)=P(t-1)$. For odd $t=2z+1$, each prime in $(z+1,2z+1]$ divides $\binom{2z+1}{z}$. The two central coefficients are equal, so this coefficient is at most $2^{2z}$. Induction gives $P(t)\le4^{z+1}2^{2z}=4^t$.

For $\binom{2x}{x}$ the central coefficient lower bound is $4^x/(2x+1)$. For each prime power $p^a\le2x$, counting divisible factors in the factorials gives an exponent contribution $\lfloor2x/p^a\rfloor-2\lfloor x/p^a\rfloor\in\{0,1\}$. Each prime at most $\sqrt{2x}$ thus contributes a power at most $2x$. Larger primes contribute at most once, and those in $(2x/3,x]$ contribute zero. If $T$ primes lie in $(x,2x]$, the product estimate bounds the central coefficient by $(2x)^{\sqrt{2x}+T}4^{2x/3}$. Compare binary logarithms, using $2x+1<2^{38}$ and $\sqrt{2x}<2^{19}$. This gives
\[
 T>(2x/3-38-37\cdot2^{19})/37>12\cdot10^8.
\]
Every signed sum considered is nonzero by its largest active power, and its magnitude is below $2^{164}$. At most four primes exceeding $2^{36}$ divide it because five have product above $2^{180}$. Choose the sign of the largest active power positive, since negation leaves prime divisors unchanged. There are $\sum_{k=1}^4 2^{k-1}\binom{164}{k}=235321960<250000000$ such choices. At most $10^9$ primes are excluded, fewer than $T$. This proves the required property without relying on the outcome of an enumeration. The least prime specification is a fixed public constant independent of the system and encryption coins. It can be obtained once by testing the stated finite divisibility conditions.

This choice prevents a unit-pair sum from canceling any sum of external multiples of $m$. With no pairs the preceding exterior moment proof applies. The ordinary reduced rows in the sampler annihilator are therefore supported only on the first two tags.

### Sampler and search representatives

Use independent length-$g$ integer boxes $u_i$ for $1\le i\le N_\star$ and $u_\diamond$, uniform on $\{2,\ldots,g+1\}$. Set
\[
 u_0=A_0+u_\diamond-\left\lfloor{\tfrac12\sum_i u_i}\right\rfloor,\qquad
 A_0=\left\lceil N_\star(g+1)/2\right\rceil .
\]
Draw a uniform independent scalar $Z_{\rm sh}\in\mathbb F_q$ and use $r=u+Z_{\rm sh}h$ modulo $q$ in every right coordinate. For an honestly completed witness the field value $v^\top r$ equals the integer $v^\top u$ reduced modulo $q$. Use the integer to define search representatives and public centers. The center for $v$ is
\[
 c_v=\left\lfloor A_0+\frac{g+3}{2}
         (1+\operatorname{wt}(v)-N_\star/2)\right\rfloor ,
\]
where the weight counts the nonhomogeneous entries. Put $X_i=u_i-(g+3)/2$ and $X_\diamond=u_\diamond-(g+3)/2$. The centered difference is $X_\diamond+\sum_i(v_i-1/2)X_i+E_v$ with $|E_v|\le3/2$ from the two roundings. Its independent part has variance $(g^2-1)(N_\star+4)/48$. Its magnitude including the remainder is at most $(N_\star+2)(g-1)/4+(g-1)/2+3/2<B/2$ for $B=(N+476)(g+1)$. The two within-branch increments are single unshifted tag coordinates, and their centered magnitudes also lie below $B/2$. For the ordinary searches the protected bound $2B+1<q$ gives distinct representatives for the full checked interval. The direct evaluation-point search in n1 uses its own field-wide range.

### Uniform public shift and pivot model

If a stack does not annihilate $h$, condition on $u$. The uniform shift then gives $q$ distinct images, so its guessing probability is at most $1/q<\mu_{\rm tr}$ by I5. Otherwise its fiber law is that of $u$. For a pivot set including the zeroth column if nonzero, first fix all nonpivot ordinary coordinates. Their fixed values require unique values for the ordinary pivots. If the zeroth column is a pivot, one final value of $u_\diamond$ is required. A rank-$d$ fiber therefore has mass at most $g^{-d}$, so I5 excludes rank four and higher.

### Dense modular box rows

Write $\rho=5/12+2^{-40}$. I6 requires $g^3\mu_{\rm tr}\ge\rho$, so $\theta g^3>\rho$. The box width is divisible by four, $g\ge2^{64}$ by I6, and $g^2\le2^{140}$ by I4. In particular all the $O(g^2)$ intervals below fit into less than $q/4$. The following argument uses at most 48 coordinates at a time and the interval enlargements below, so $2g^2+400g<q/4$ is more than enough.

For a rank-$d$ ordinary box matrix with a fiber of mass above $\rho g^{-d}$, put a pivot minor into identity form. The suffix choices admit the unique required pivots with probability above $\rho$, hence each reduced row's suffix sum must hit a prescribed length-$g$ residue interval with probability above $\rho$. Consider any one nonzero slope $a$. With other inputs fixed suitably more than $g/3$ choices hit this interval. Two hits have distance one or two, because a subset of index gaps at least three has size at most $\lceil g/3\rceil<\rho g$. Their difference shows $da=b$ in the field with $d=1$ or 2 and integer $0<|b|\le g-1$. If $a$ is thereby a signed integer of magnitude less than $g$, its progression has diameter below $g^2$ and meets at most one lift of the target interval. Step at least three would give at most $1+g/3<\rho g$ choices, so it is $\pm1$ or $\pm2$. Otherwise $d=2$ and $b$ is odd. The two input parities contribute progressions separated by $q/2$ up to less than $g^2+2g$, by writing $a$ as $(q+b)/2$. Hence only one parity can hit, and it must capture more than $2\rho$ of its $g/2$ choices. Its integer step is $b$, so $|b|\ge3$ would give at most $1+g/3<\rho g$ successes. Thus $a=\pm1/2$ as a field element.

To bound several terms, fix all inputs except a designated subset of slopes. If the subset contains a half slope, its XOR input parity across the half terms is uniform. Only one such parity can hit the target, because the two phases differ by $q/2$ and the small lifted sums vary by less than $100g$. In the favorable phase, condition on the individual half-input parities. Add independent centered jitter of width two to each half input and width one to each full input, so each becomes a continuous uniform of width $g$ before applying its slope. These continuous terms cover every original success in an interval enlarged by at most the sum of the slope magnitudes times the jitter widths. If there is no half slope, use ordinary width-one jitter and no parity penalty. In either case use the most favorable conditional translation. For widths scaled by $g$, adding any symmetric uniform preserves symmetry and decrease of the density from its center, as follows by differentiating its moving-window integral. A wider summand can only lower maximum centered capture, by conditioning on that summand and averaging the centered-window probability for the other terms, which decreases with the absolute shift. The density is at most one when a retained term has width at least one, and otherwise at most two. Therefore broadening the scaled target by $\lambda/g$ adds at most $2\lambda/g$.

If all slopes are integral, ten nonzero suffix terms are impossible. Their worst central mass is at most that of ten unit intervals, namely $381773117/928972800$, plus at most $20/g$. To compute the central mass of $m$ unit intervals in a width-$w$ window, use the two equal endpoint tails at $x=(m-w)/2$ and the lower-tail formula
\[
 F_m(x)=\frac{1}{m!}\sum_{j=0}^{\lfloor x\rfloor}(-1)^j\binom mj(x-j)^m ,
\]
by inclusion-exclusion on the unit cube. Also two magnitude-two terms with any additional suffix term are impossible. The widest capture among such choices comes from widths $(2,2,1)$, with central mass $1/2-\mathbb E|U-V|/4=5/12$ for independent width-one centered uniforms $U,V$, by integration of the triangular sum of the two width-two uniforms. Indeed $\mathbb E|U-V|=1/3$ from integrating over the two halves of the unit square. The jitter allowance is at most $6/g<2^{-40}$. Therefore there are at most nine nonzero suffix coefficients. Either at most one is doubled or exactly two are doubled and there are no other suffix coefficients.

With a half slope, the required conditional mass is above $2\rho>5/6$. A doubled slope together with a half term has capture at most $1/2+8/g$ by its density. Two full unit slopes together with a half term have capture at most $3/4+8/g$ by the two-box triangle. One full slope and two half slopes have mass at most $5/6+8/g$: if $Y$ is the sum of two width-$1/2$ uniforms, the width-one interval captures $1-|Y|$ of an independent unit box at that shift, and $\mathbb E|Y|=1/6$ by integration of its triangle. The jitter corrections are below $2^{-40}$. Finally seven half slopes have capture at most $259723/322560+14/g$, using the width-two, seven-unit interval computation above. Thus there are at most six half terms if there are no full terms, or one full term and one half term. Double the pivot row in the half case. In all cases the resulting row is integral, has at most ten nonzero positions and total absolute coefficient mass at most eleven. Coefficients are $\pm1,\pm2$. Whenever two coefficients of magnitude two occur, the whole row has exactly three terms. These properties hold after removing coefficients on tag positions, with inequalities in place of exact sizes.

### Homogeneous column

The ordinary row assertion and the short-relation property of $h$ limit any such ordinary system to the first two tag positions. Thus no rank-three heavy stack with zero homogeneous column remains. If there is a homogeneous column, its zero-homogeneous subspace has rank two and guessing probability greater than $\rho/g^2$: conditional on all boxes, the independent diamond is necessary for the last equation. Its two-dimensional reduced ordinary system therefore fixes exactly the first two tag box values, with probability $g^{-2}$. Subtract the first two tag coefficients from the remaining row after normalizing its zeroth coefficient to one. Fix all the other ordinary parities and write $u_i=2x_i+\pi_i$. The fixed parities and two fixed tag values contribute only a constant after expanding the floor in $u_0$. For a favorable pattern the remaining condition is
\[
 u_\diamond+\sum_i c_i x_i=a\pmod q,\qquad c_i=2v_i-1
\]
with success greater than $\rho/g$, where $v_i$ are the normalized ordinary coefficients off the first two tags. Equivalently this sum over the independent length-$g/2$ half boxes must hit a length-$g$ interval with probability above $\rho$.

Apply the nearby-pair argument to each $c_i$. In the integral case the longest allowed step is four: step at least five admits at most $1+g/5<\rho g/2$ successes. In the odd-half case one parity class contributes, has $g/4$ points and takes signed step $b_i=2c_i$ of odd magnitude. The same upper bound $1+g/5$ applies when $|b_i|\ge5$. Thus $|b_i|\le8$ in either case and odd cases have magnitude at most three. Progressions for parity branches remain separated by $q/2$ up to $g^2+2g$ as earlier.

If all slopes are integral and $\sum c_i^2\ge48$, keep a subset reaching that sum using at most 48 nonzero terms. Jitter those inputs by width one, giving width $|c_i|g/2$ terms and at most 192 added interval width. The scalar density bound in msis_bound gives probability at most $\sqrt2(g+192)/((g/2)\sqrt{48})<\rho$. If any half slope is present and $\sum b_i^2\ge48$, keep such a subset containing a half term and using at most 48 terms. Separate its two XOR phases as above and then condition each contributing half slope's input parity. Jitter each half input by width two and each integral input by width one. The widths of the resulting continuous terms are $|b_i|g/4$, including conditioned half inputs since their steps are two. The enlargement is at most 384. The XOR penalty and the density bound give at most $\sqrt2(g+384)/((g/2)\sqrt{48})<\rho$. The small selected sums in both cases again meet at most one interval lift. Consequently $\sum_i|b_i|\le94$ in the integral case and $\sum_i|b_i|\le47$ in the half case. The first bound follows from $\sum c_i^2\le47$ and integrality, and the second from $\sum b_i^2\le47$.

The annihilating normalized homogeneous row must satisfy
\[
 4h_0+2\sum_{i\notin\{\mathsf b_1,\mathsf b_2,0\}}h_i
       +\sum_{i\notin\{\mathsf b_1,\mathsf b_2,0\}} b_i h_i=0\pmod q .
\]
The first two terms are at most $-256\cdot2^{230}+2E$: the two high parts in each pair cancel against the chosen baseline, the low pair corrections are nonpositive, the 16 dedicated singleton weights cancel tag three, and the 128 fixed-one terms remain with coefficient $-2$. The absolute last sum is bounded by $(94+15\cdot8)h^{\max}$, because tag three can contribute the magnitude of 16 ordinary weights. Using $h^{\max}=(33/32)2^{230}+2^{163}$, this is less than the magnitude of the negative term after the external allowance. The full expression has absolute value below $2^{242}<q$ by the same bounds on each of its three simplified contributions. Therefore it cannot vanish modulo $q$. This proves that every heavy stack has rank at most two.

The actual heavy stack and the regular integral lattice used in the inverse are separate. The latter may still have rank three, where the fixed forms of n are used. A kernel row in a heavy stack has zeroth coefficient zero and annihilates $h$, hence its value on $r$ has the independent ordinary box law required by the Euclidean inverse.

## Amendment T_tr

The result-by-result inverse dependency map in I3 applies. The proof of each use of this entry follows.

Use $T_{\rm tr}=R_{\rm tr}g\sqrt{(N+475)/3}$. The trimming radius and covariance proof in I3 is used on the independent box of dimension at most $N_\star$. Each projected feature-row deviation from its center is at most $R_{\rm tr}(g/\sqrt{12})\sqrt{N_\star}$ times the corresponding basis-vector infinity norm, by the Euclidean Cauchy--Schwarz bound on that row's coefficient norm. Taking differences doubles the bound and gives precisely this new $T_{\rm tr}$. The minor and prefix-lift argument of I6 uses the checked inequalities in I5 with this value. The projected counting constants in I3 use $N_\star$ for the same reason. The definitions of regularity, fiber densities and their trimming loss use only the width, coefficient lattice and the radius and have the same arguments. Thus the amended radius supplies the lattice-facts hypothesis and norm proof in the new sampler dimension.


## Amendment C6


Require $n=3296$, $\mathrm{seed\_mode}=1$, $s_0=\mathrm{seed\_degree}=103$, $n/s_0=r_H=32$, $r_H\mid q-1$, $2n\le D$ and $\Delta\ge n+3$. Put $Q=q^{s_0}$.

For fixed tables, test monic $F$ of degree $s_0$ by $X^{q^{s_0}}=X\bmod F$ and $\gcd(F,X^{q^{s_0/l}}-X)=1$ for primes $l\mid s_0$. These force simple factors of degrees dividing $s_0$ and exclude proper divisors. Take the first passing monic polynomial in residue order. Irreducibles exist because proper subfields of $\mathbb F_{q^{s_0}}$ contain at most $s_0 q^{s_0/2}<q^{s_0}$ elements in total.

In $K=\mathbb F_q[X]/(F)$, $Q=q^{s_0}$, take the first passing nonzero representative for $c_H$. Require $c_H^{q^{s_0/l}}\nec_H$ for primes $l\mid s_0$ and $c_H^{(Q-1)/p}\ne1$ for primes $p\mid r_H$. By cyclicity the order tests pass for proportion $\prod_{p\mid r_H}(1-1/p)>1/4$ in this mode. Proper subfields exclude at most $s_0 q^{s_0/2}<(Q-1)/16$. Hence the selection terminates. Define $P_c$ by the conjugate linear factors of $c_H$ and $P_T(T)=P_c(T^{r_H})$. Both selections are public precomputation before Setup, and the proof uses only the tested properties.

Let $t$ be a root of $T^{r_H}-c_H$ in the algebraic closure. If $o$ is the order of $c_H$ and $m$ the order of $t$, then $m/\gcd(m,r_H)=o$. The order tests give $v_p(o)=v_p(Q-1)>0$ at each prime of $r_H$. Thus $m=r_Ho$. For each prime $p\mid r_H$, the binomial expansion gives $v_p(Q^j-1)=v_p(Q-1)+v_p(j)$: raising $1+u$ with $p\mid u$ to $p$ increases $v_p(u)$ by exactly one, since $pu$ is the unique term of lowest valuation. At two this uses $4\mid Q-1$. Raising to an exponent prime to $p$ preserves the valuation by the factorization as $u$ times a geometric sum congruent to that exponent. Iterating proves the identity for every positive $j$. For a positive $j$, the condition $m\mid Q^j-1$ is therefore equivalent to $r_H\mid j$. Thus $t$ has degree $r_H$ over $K$. As it generates $c_H=t^{r_H}$, it also generates $K=\mathbb F_q(c_H)$ over $\mathbb F_q$. Its degree over $\mathbb F_q$ is $s_0r_H=n$. The monic polynomial $P_T(T)=P_c(T^{r_H})$ of degree $n$ vanishes at $t$, proving irreducibility.

At $j=r_H/2$, the same valuations show $m/2\mid Q^j-1$ and $m\nmid Q^j-1$. Consequently $t^{q^{n/2}}=-t$, since $Q^{r_H/2}=q^{n/2}$ and $-1$ is the unique element of order two. Use the monomial basis through degree $n-1$ in the same form slots as above. The $V$ weights have even powers only. All three consecutive Frobenius projections have their original field identities and the same coefficient-kernel relation.

For each Frobenius exponent $j$, put $b_j=q^j\bmod r_H(Q-1)$. The image of $T^a$ is
\[
 c_H^{\lfloor ab_j/r_H\rfloor}T^{ab_j\bmod r_H}.
\]
Indeed $T^{r_H(Q-1)}=1$ and $T^{r_H}=c_H$. Expand the coefficient in the basis $1,c_H,\ldots,c_H^{s_0-1}$ and replace $c_H$ by $T^{r_H}$. The representative has at most $s_0$ monomials of degree below $n$, all in the residue class $a\bmod r_H$ since $q\equiv1\bmod r_H$. Thus each conjugate map or its transpose uses at most $n s_0$ products, and the half-turn is just a sign on odd powers. C7 uses these representatives as fixed public tables. They have exactly the same field relation as their monomials and preserve the kernel defined by the coefficient placement.
 They also check the pairing cap 1100, $300000+300(20\cdot508+400+1100)+144\cdot1300=3985200$ and $6[800000-(10001/10000)4353]>3995201$ for the target search inventory.

## Amendment C7


Require $\mathrm{base\_degree}=\mathrm{base\_left}=\mathrm{base\_right}=\mathrm{scalar\_rel}=1$, $K_1,K_2\ge1$, and $2K_1K_2=n$. Require $\mathrm{mask\_stride}=1$ and $C_{\rm mask}=3295=n-1$. This is the one-variable grid. Write $e=A_H=B_H=1$ and $h=n$ when using field-degree notation. There are $A_c=3K_1K_2=3n/2$ cells, indexed by a left leg $a$ with $0\le a<K_1$ and a right leg $(b,\mathrm X)$, $0\le b<K_2$, $\mathrm X\in\{\mathrm E,\mathrm O,\mathrm V\}$. Write $p_X=\mathbf1_{\mathrm X=\mathrm O}$. Set $\lambda_a=2K_2a$, $k_{\mathrm{leg}}=2b+p_X$. Put $k_c=\lambda_a+k_{\mathrm{leg}}$. For E and O the cell weight is the coefficient of $T^{k_c}$ in $U=z(w)\sigma^{n/2-1}(z(w))$; for V use $V=z(w)\sigma^{n/2}(z(w))$. The half-turn fixes $V$ so only even powers occur there. For the appropriate parity $p_X$, divide $(k_c-p_X)/2$ by $K_2$. Its quotient $a$ and remainder $b$ recover the two digits and cover each slot exactly once. The key cell is $a=b=0,\mathrm X=\mathrm E$, with weight the constant coefficient of $U$.

### Factor masks and publication

Use the shifted sampler of Bsearch in the internal dimension. Draw its uniform shift independently of all evaluation, seed and masking coins. Form the right coordinates using its shifted vector $r$. The $N+476$ products for that shift are included in C5. Sample the evaluation coin $\upsilon$, and the primitive scales $\pi,s_{\rm U},s_{\rm V},\zeta_0,\zeta_1,\eta,\Omega_{22},\alpha$, independently and uniformly from $\mathbb F_q^*$. Sample $\Omega_{12}$ and the entries of $y$ uniformly from $\mathbb F_q$ and $\tau$ uniformly off the evaluation points, all independently. Write $L_a=T^{\lambda_a}$ and $R_{\rm leg}=T^{k_{\rm leg}}$. Let $z_-,z_\circ$ be the reduced coefficient vectors at Frobenius powers $n/2-1,n/2$. Compute $\pi_a=\pi L_a(\upsilon)$, $s_{\rm leg}=s_{\rm X}R_{\rm leg}(\upsilon)$ with X=U on E and O and X=V on V, $\gamma_c=\pi_as_{\rm leg}$, and $\kappa=\gamma_{\rm key}L_\rho(\tau)$. The key left and right digits are one, so $\gamma_{\rm key}=\pi s_{\rm U}$ and $\kappa\ne0$. For the E and O legs put $\vartheta_{\rm leg}=\eta R_{\rm leg}(\upsilon)z_\circ(\upsilon)$, and for the V legs put $\vartheta_{\rm leg}=-\eta R_{\rm leg}(\upsilon)z_-(\upsilon)$.

For every input coordinate including tags, take the left row $\pi_a(y_i,A_i(\tau))$ and the right column $(s_{\rm leg}(r_i+A_i(\tau))+\vartheta_{{\rm leg},i},\,s_{\rm leg}(B_i(\tau)-y_i))^\top$. Multiply each left row on the right by the hidden-basis matrix with rows $(1,\Omega_{12})$, $(0,\Omega_{22})$, and each right column on the left by its inverse. Publish those G1 and G2 arrays and the G2 search bases $[s_{\rm leg}]_2$. The first coordinate of the left factor at $a=0$ is $[\pi y_i]_1$, and also serves as the left cancellation basis. There is one right sector and no alpha-scaled source-group inputs. Keep the target slot $[\alpha\kappa]_T$, seed and masked message. The honest decryption does not need the target input. The other transmitted elements are specified in n1.

### One cancellation list

For a symmetric stack use the polynomial matrices $W_{\rm X}=\sum_{c\in C_{\rm X}}W_cL_aR_{\rm leg}$. The total matched mask term is $\pi\eta\,y^\top (W_U z_\circ-W_V z_-)(\upsilon)$. Here $z_\circ,z_-$ are the reduced polynomials, and each product before evaluation is in $\mathbb F_q[T]$. For honest coefficients at a witness $v$, the contracted polynomial is
\[
 M_v(T)=\left(\sum_{c\in C_U}\xi_c(v)L_aR_{\rm leg}\right)v^\top z_\circ(T)
       -\left(\sum_{c\in C_V}\xi_c(v)L_aR_{\rm leg}\right)v^\top z_-(T).
\]
In the form field these two terms are both $z(v)\sigma^{n/2-1}(z(v))\sigma^{n/2}(z(v))$, by the definitions of the weights. Hence $P_T\mid M_v$. Its degree is at most $2n-2=6590$ because each ordinary cell product is a monomial of degree at most $n-1$. The quotient by the monic degree-$n$ form modulus has degree at most $n-2=3294$. Publish $[\eta P_T(\upsilon)\upsilon^b]_2$ for $0\le b<3295$, exactly $C_{\rm mask}=3295$ bases. Compute one signed MSM with the coefficients of $M_v/P_T$ and pair its result with the witness sum of first coordinates of the $a=0$ left factor. The pair exponent is exactly $\pi\eta y(v)M_v(\upsilon)$, the mask exponent to subtract from the matched pairs. Arbitrary formal pairings of these cancellation bases with first-left coordinates can therefore contribute only multiples of $P_T$ in the coefficient linear in $\eta$ and $y$. No additional left array is used.

### Scored encryption arithmetic

This accounts for all arithmetic of the admitted finite mode. Write $S_{\rm nz}$ for the number of nonzero point coefficients traversed in preparing the QAP exponents, to which the benchmark assigns $2^{30}$. We show at most $S_{\rm nz}+3m$ variable scalar multiplications in that cost convention.

By C6 the representatives of $\sigma^{n/2-1}$ have at most $s_0$ coefficients per basis monomial, and the half-turn acts by signs. Thus the two mask-form evaluations and multiplication by the common $\eta$ use at most $2ns_0+4n$ products outside the matrix products. At each evaluation, the two row weight arrays for these forms are combined with the common random ring column. The consecutive-index identity below computes both outputs at the same cost bound as the two-form case of C5.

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
 =d\big((\ell+1)(3\lfloor k/2\rfloor+2(k\bmod2))+2\lfloor k/2\rfloor\big)=W.
\]
The two matrix products supply the random parts of $\eta z_\circ,\eta z_-$ at $\upsilon$. Add the known slot-zero homogeneous term and two fixed-row terms for the two other initial slots. If $a_j,b_j$ are the two weights for slot $j=1,2$, add $\sum_j a_j H_i^{(j)}$ and $\sum_j b_j H_i^{(j)}$ in coordinate $i$. This costs at most $4(N+476)$ products. The two fixed row vectors come from n and the independent challenge still has all 3,293 uniform rows.

Partition the QAP roots into the $N+477$ Booleanity and key singleton factors and $n_{\mathsf c}$ constraint cosets. Their vanishing factors at $\tau$ are respectively $\tau-p$ and $\tau^\nu-a^\nu$ for a coset represented by $a$. Compute $\tau^{2^j}$ for $1\le j\le11$ by successive squaring. On the list of $b=N+477+n_{\mathsf c}$ factor values, ordered with singletons first, use prefix and suffix products to get their product and their outer complements. Prefix values through the singleton group and the whole list give $Z_0(\tau)$ and $Z_*(\tau)$. A first value and an end complement can be copied without multiplying by one. The full prefix uses $b-1$ products, the suffix excluding its unused first product uses $b-2$, and the $b-2$ interior complement products supply the rest. At a coset node of size $2^j$, split it into its two child cosets of size $2^{j-1}$. Each child's vanishing evaluation is the precomputed power $\tau^{2^{j-1}}$ minus the corresponding public power of a representative. The two child complements are the outer complement at the parent times the sibling vanishing evaluation. With two multiplications per internal node of a $\nu$-leaf tree, this provides all $Z_*(\tau)/(\tau-p)$ using $2(\nu-1)n_{\mathsf c}$ products after the outer pass. At $\rho$ the complement is $Z(\tau)$. The sum of all products is at most $3b-5+11+2(\nu-1)n_{\mathsf c}=2D+N+472+n_{\mathsf c}+11$, which fits the $2D+N+472+n_{\mathsf c}+16$ term. The public QAP coefficients at $p$ are encoded with the fixed multiplier $1/Z_*'(p)$. Multiplying an encoded point coefficient by its cofactor now makes the exact Lagrange contribution with one multiplication. The nine new Booleanity coefficients and the five entries at $\rho$ are covered by the sixteen-multiplication allowance below. All these scalars are over $\mathbb F_q$.

For the G1 factors, compute $\Omega_{12}y_i+\Omega_{22}A_i$ with two products and scale both coordinates for each left leg, for $(2K_1+2)(N+476)$ products. For the right factors put $U_i=B_i(\tau)-y_i$, $V_i=r_i+A_i(\tau)-(\Omega_{12}/\Omega_{22})U_i$. Compute the two shared vectors $s_{\rm U}V+\eta z_\circ$ and $s_{\rm V}V-\eta z_-$ from the two weighted form products. This takes three products per coordinate including the formation of $V$. Multiply the appropriate vector by $R_{\rm leg}(\upsilon)$ for the first right coordinate and use $(s_{\rm leg}/\Omega_{22})U$ for the second. Those are two per-leg products per coordinate. Thus $(6K_2+3)(N+476)$ bounds the right work apart from the shared cached scale factors. The sum of the two coordinate bounds fits the grouped C5 envelope $(2K_1+6K_2+9)(N+476)+2K_2$, so the retained guard is conservative.

### Reused scale factors for the published source exponents

For the sparse powers of Amendment n1, start at the already sampled exponent $\zeta_0$. Compute $\tau^\nu$ by eleven squarings, including $\tau^2$. Advance the sparse base exponent by repeated multiplication by $\tau^\nu$. For each sparse entry also obtain the shifted entry with one multiplication by $\tau$. Together these use at most $2S_0-1$ further products. For the non-sparse list start at $\zeta_1\tau$. The gap between consecutive allowed exponents is one, except at a skipped multiple of $\nu$ where it is two. Multiply the current exponent by the already available $\tau$ or $\tau^2$ accordingly. At most $\Delta-\Delta/\nu$ further products therefore produce that list including its initial exponent. The total for both lists is at most $\Delta-\Delta/\nu+2S_0+16$. This produces the same scalar exponents with the scale factors retained throughout; each transmitted element still takes its own fixed-base generator multiplication. These recurrences also hold at $\tau=0$.

The key and non-key sparse right constants and the $J_Q+J_R$ quotient and remainder right constants are prepared once. Each associated right exponent multiplies its $\gamma_c$ by the corresponding constant, at one multiplication per slot. The search exponents are the precomputed leg scales. The mask power list scales each tabulated power of $\upsilon$ by the single cached constant $\eta P_T(\upsilon)$, at one multiplication per slot. The optional generator repeat adds no exponent work.





For the tag data of n1, obtain $L_1,L_2,L_3,L_\rho$ from the coordinate and key evaluation. The five fixed quotient numerators cost at most two products each. Their scaled first entries take at most two products each and their shifted copies one each. Including the fixed key factor, this fits 100 products. There is no direction-specific transmitted right list, and the other direction data are public system polynomials.

The fixed scalar tables and tower representatives use at most $70(n+J+1)+16976400$ multiplications. In particular the preceding Frobenius-table evaluations and the two mask-form weight arrays use at most $2n s_0+4n$ multiplications outside the coefficient-ring transformations already counted, and the $\upsilon$ power list uses at most $3n$. Each ordinary digit evaluation reads an already computed power of $\upsilon$. The left, right and cell scale tables use at most $10(2K_1+3K_2+A_c)<35n$. Reuse the already computed $\tau^\nu$ and obtain $h=(\tau^\nu)^{\Delta/\nu}$ by binary powering. Here $1\le\Delta/\nu\le D<q<2^{254}$, so at most 508 scalar products suffice. Start the two lists with $Z_*(\tau)/\zeta_1$ and $Z_0(\tau)/\zeta_1$ using the cached inverse, and multiply the preceding value by $h$ in the next $J_Q-1$ or $J_R-1$ slots. The two sparse right constants use two more multiplications with the cached inverse of $\zeta_0$. This totals at most $J+510\le2J+600$, including at $\tau=0$ by starting with the specified constants. Evaluate the monic form modulus by Horner's rule with $n$ products. Use one product to combine $P_T(\upsilon)$ with $\eta$ as the common scale of the entire cancellation list. The final powers of $\upsilon$ are charged per slot as above. The cofactor at $\rho$ times the public inverse derivative gives $L_\rho(\tau)$ in one product, then multiply by $\gamma_{\rm key}$ and finally by $\alpha$ for two more. The tag constants and shifts are covered by the preceding shared direction count. Thus the modulus and key calculations take at most $n+35<10(n+J+10)$ multiplications. The remaining per-n coefficient is at most 52 besides $3n s_0$, with at most $12J+700$ further multiplications. This fits $70(n+J+1)+16976400$ since $n\ge3072$. Invert the bounded list of scale denominators, including $\Omega_{22},\zeta_0,\zeta_1$ and the common $Z_*(\tau)$ used in n1. At most ten inversions and the additional fixed products are covered by 10,000 multiplications at the protected prime. All other operations for these arrays are additions, subtraction, or selection of entries.

The remaining finite scalar encryption terms sum to at most $V$ of C5. They include the cofactor products, shared mask forms, left and right factor multiplications, scaled power recurrences, the $(J+1)A_c+C_{\rm mask}$ correction slots, the fixed table and inversion allowances including the tower representatives, the bound $100$ for the fixed tag data, and the target exponentiations. Both target-group exponentiations use the same generator. Compute its multiples $2,\ldots,7$ with six successive products, and share that table. In each exponentiation scan 85 groups of three bits of its canonical 254-bit scalar, padding on the left. For every group use three squarings and at most one table product. Hence the two exponents and table use at most $6+2(85)(4)=686$ target-field products. At $276$ base-field multiplications per product, proved in Amendment search_spread, this costs at most $189336$ multiplications. The matrix bound includes both transforms, so there is no second conversion charge. The guard $W+V\le3m$ bounds the combined work throughout the admitted domain. Therefore the finite encryption uses at most $S_{\rm nz}+3m$ field multiplications, and the independently charged fixed-base source-group operations are exactly the ones on the published exponents.

The operation inventories apply on the fixed admitted instance. Their ratios to the original positive efficiency scales are bounded constants. Setup uses the public tables of D, and the tag variants reuse the seed matrix.

### Algebraic and reduction interfaces

For the Moore property, let $A$ be a field automorphism with fixed field $\mathbb F_q$. For any $d$ elements $x_i$ independent over $\mathbb F_q$, the $d$ rows of values $A^j(x_i)$, $0\le j<d$, are independent over the extension. Induct on $d$, with $x_1\ne0$ for $d=1$. If the square matrix had a nonzero kernel on the $i$ index, permute indices and normalize a nonzero coefficient to $c_d=1$. Apply $A$ to the equations for $j=0,\ldots,d-2$ and subtract the equations for $j=1,\ldots,d-1$. This gives a kernel relation with coefficients $A(c_i)-c_i$ on the $d-1$ independent elements $A(x_i)$, $i<d$, across $d-1$ successive powers of $A$. By induction all these differences vanish. The coefficients then belong to the fixed field, contradicting the equation at $j=0$ and the original independence. This gives the needed consecutive statement with $A=\sigma$, whose fixed field is $\mathbb F_q$.

### Classification for the amended view

For extraction through the amended expression view, call a stack usable when it passes the stated cell tests and satisfies the first tie. The two-dimensional witness implication below is the interface used by Targets. The complete dimension-three classification under the original three ties is proved separately below, with its scalar-field representation. Amendment Bsearch proves that every heavy stack has rank at most two for the shifted sampler. That argument uses the sampler direction and its box law and is independent of the matrix used in the form map.

Let a symmetric stack pass the Booleanity tests and the first tie and have row space $\mathcal V$ of dimension $d\le2$ with no kernel vector. Write $E_*$ for a matrix over $\mathbb F_q$ with columns a basis of $\mathcal V$, rows $u_i^\top$, and a left inverse $L_*$. Set $h_j=E_*^\top\sigma^j(z)$, $s=n/2-1$, $t=n/2$, and $X_s=L_*W_UL_*^\top$, $X_t=L_*W_VL_*^\top$. Then $W_U=E_*X_sE_*^\top$ and $W_V=E_*X_tE_*^\top$ by symmetry and the row space condition. These matrices determine every cell by the product bases. If $d=0$ all cells vanish. Otherwise the entries of $h_0$ are independent over $\mathbb F_q$ by absence of kernel vectors. The two consecutive vectors $h_s,h_t$ span by the Moore result, and the tie is $X_sh_t=X_th_s$.

Use the following linear argument for any spanning list $(h_j)$ and symmetric matrices $X_j$ with $X_jh_k=X_kh_j$ for all pairs. If $\sum_j a_jh_j=0$, then $(\sum_j a_jX_j)h_k=X_k\sum_j a_jh_j=0$ for each $k$, so $\sum_j a_jX_j=0$. Thus $X(h_j)=X_j$ defines a linear map. The form $C(h,u,v)=u^\top X(h)v$ is symmetric in the last two slots; it is also symmetric in the first and last by the pair identities on the spanning list. For our matrices, the Boolean tests pass on each cell and thus on both field combinations, giving $C(h,u_i,u_i-u_0)=0$ for every $h$.

If $u_0=0$, choose a basis from the rows. The tests and symmetry eliminate every repeated-index tensor coefficient. In dimension at most two this leaves none, giving zero stack. Otherwise choose a basis $l_0=u_0,l_1,\ldots,l_{d-1}$ from the rows. For $\delta\in\{0,1\}^{d-1}$ define $p_\delta$ by $l_0^\top p_\delta=1$ and $l_j^\top p_\delta=\delta_j$ for $j>0$, and let $w_\delta=E_*p_\delta$. The tests replace a repeated positive tensor index by a zero. Values then depend only on the set of positive indices. The products of $\delta_j$ on those sets form the subset-incidence matrix, triangular with diagonal one when sets are ordered by inclusion. Thus
\[
 X(h)=\sum_\delta c_\delta(h^\top p_\delta)p_\delta p_\delta^\top.
\]
The $p_\delta$ are independent in dimensions one and two by their coordinates in the dual row basis. Any scalar-linear test $f$ that vanishes on the cells vanishes on both field combinations. It gives $(\sum_\delta c_\delta f(w_\delta w_\delta^\top)p_\delta)^\top h_j=0$ for $j=s,t$. The spanning and independence imply $c_\delta f(w_\delta w_\delta^\top)=0$ for each $\delta$. With the Booleanity tests this forces every supported $w_\delta$ to be Boolean with coordinate zero one. The constraint tests then force each supported assignment to be a witness. Any Boolean assignment in $\mathcal V$ with coordinate zero one is among the $w_\delta$ by the row-basis coordinates, so the test argument works for any representation by such distinct assignments.

For the coefficient field, put $z_\delta=h_0^\top p_\delta\ne0$. The squares $p_\delta p_\delta^\top$ are independent by the subset-incidence argument on pairs. Since the half-turn fixes $W_V$, coefficient comparison gives $c_\delta\sigma^t(z_\delta)=\sigma^t(c_\delta)z_\delta$. Therefore $\chi_\delta=c_\delta/z_\delta$ is in $\mathbb F_{q^{n/2}}$. The precise representation for singly tied stacks is
\[
 W_U=\sum_\delta \chi_\delta z_\delta\sigma^s(z_\delta)w_\delta w_\delta^\top,\qquad
 W_V=\sum_\delta \chi_\delta z_\delta\sigma^t(z_\delta)w_\delta w_\delta^\top .
\]
If the stack is nonzero and passes all tests, some supported assignment is a witness in its row space.

### Original three-tie classification through dimension three

Here assume all original ties on a symmetric stack with row space of dimension $d\le3$ and no kernel vector. In addition to $X_s,X_t$, set $X_{t+1}=L_*\sigma^{t+1}(W_U)L_*^\top$. The three ties are $X_jh_k=X_kh_j$ for $j,k\in\{s,t,t+1\}$. Their consecutive $h_j$ span by the Moore argument. The linear argument above therefore gives the symmetric trilinear form $C$ on all of the $d$-dimensional space, with $C(h,u_i,u_i-u_0)=0$. Also $X_j=\sigma^j(X_{n-j})$ for $j=s,t$, by the two conjugate U matrices and the half-turn-fixed V matrix.

If $u_0=0$, take a basis from the other rows. Booleanity kills all repeated-index coefficients of $C$. For $d<3$ this gives zero; for $d=3$ there remains only its shared value $c$ at distinct indices. Evaluating the two conjugation identities on distinct basis pairs gives $c h_j=\sigma^j(c)h_0$ in this basis for $j=s,t$. If $c\ne0$ these two consecutive vectors would be proportional, contrary to Moore independence. Thus the stack is zero.

If $u_0\ne0$, choose $l_0=u_0,l_1,\ldots,l_{d-1}$ as before. Booleanity reduces repeated positive basis indices to one occurrence and a zero index. Hence $C$ is determined by its values on the sets of positive indices. All subsets occur both in triples and in pairs because $d-1\le2$. The subset-incidence matrix on the Boolean choices $\delta$ is triangular with diagonal one. It yields $C=\sum_\delta c_\delta p_\delta^{\otimes3}$ and independence of the squares $p_\delta p_\delta^\top$. Comparing squares in the two conjugation identities gives $c_\delta\sigma^j(z_\delta)=\sigma^j(c_\delta)z_\delta$ for both $j=s,t$. Thus $\chi_\delta=c_\delta/z_\delta$ is fixed by the quotient automorphism $\sigma^t(\sigma^s)^{-1}=\sigma$, so it lies in $\mathbb F_q$. Restoring the U and V polynomial representatives gives exactly the $\mathbb F_q$ combination $\sum_\delta\chi_\delta\mathbf H(w_\delta)$ of the honest stacks.

For every scalar cell test $f$ the vanishing test on the U, V and conjugate U matrices gives $h_0^\top Qh_j=0$ for the three spanning $h_j$, where $Q=\sum_\delta\chi_\delta f(w_\delta w_\delta^\top)p_\delta p_\delta^\top$ has scalar-field entries. This gives $h_0^\top Q=0$, and independence of the entries of $h_0$ over $\mathbb F_q$ gives $Q=0$. Independence of the squares restricts every supported assignment to satisfy that test. Apply the argument first to Booleanity and then to the constraint tests. Every Boolean vector of the row space has one of the listed basis coordinate vectors $p_\delta$, so the same implication holds for any honest-stack representation on that row space. This proves the full original classification under its three ties.

The rank and inverse clauses of $\mathrm{lem:heavy}$ are proved in Amendment msis_bound. For the packing clause, write $x\bmod q=a v$, $a\ne0$, for the kernel vector $v$. In either shortness convention $x_0=0$ since $v_0=0$ and $|x_0|<q$. Packing copies each of the $N_\star$ coordinates once and inserts zeros. It commutes with reduction, so $A\hat x=aA\hat v=0\bmod q$. For every infinity-short $x$ this gives $0<\|\hat x\|_\infty=\|x\|_\infty\le\beta$. For every Euclidean-short $x$ it gives $0<\|\hat x\|_2=\|x\|_2\le B_{\rm E}$. Only the second problem is costed.

### Degree, view and recovery gradients

In the revised view, the passing-stack clause is as follows. If a guess-free target expression has exponent $\chi\kappa$ identically at fixed $r$, then its stack is symmetric, passes the Booleanity and constraint tests, satisfies the first field tie, has $W_cr=u_c$ in every cell, and has $(W_{c_{\rm key}})_{\mathsf b_1,\mathsf b_2}=\chi$. The locus clause retains that identity at every $r'$ with $W_cr'=u_c$ in every cell. A zero stack in such an identity forces $\chi=0$ and makes the identity formal at every $r'$. The probability of a nonidentity evaluating to $\chi\kappa$ at fixed $r$ is at most $\varepsilon_f$, and distinct source expressions that are not formally equal likewise coincide with probability at most $\varepsilon_f$. No nonzero key scalar is a formal target identity. These bounds refer to the revised independent scalar coin ranges above.

Fix the seeded matrix and hence the form coefficients. For source exponents $a$ in G1 and $b$ in G2 include their generators. A guess-free target expression is
\[
 \mathsf E=\sum_{a,b}D_{ab}\,a b+D_K\alpha\kappa .
\]
The coefficients are fixed scalars. Source exponents do not use $\alpha$. Multiply by $\varpi=\Omega_{22}\zeta_0\zeta_1$ to clear every denominator in a pair. The ordinary left scale has degree at most $n$, each right scale at most $n$, and a cell scale $\pi s_{\rm X}\upsilon^{k_c}$ at most $n+1$. The key cell scale has degree two. The QAP coordinate polynomials have degree below $D$, and the hidden-basis matrix adds at most one. The sparse and shifted G1 powers including scale have degree at most $D$, so every G1 exponent has degree at most $D+n$.

By P1 the polynomial part of each right correction has degree at most $2D-2$. Multiplying by the cell scale and the other two clearing factors gives degree at most $2D+n+1$. The right QAP and search coordinates after clearing have degree at most $D+n+5$: the largest product uses one right scale, one QAP coordinate, one hidden-basis entry and at most three clearing factors. This also covers each search-coordinate variable if it is treated as a polynomial coordinate. The right mask has degree at most $2n-1$ before clearing (right digit, form and $\eta$), so it has degree at most $2n+2$ after clearing. The single cancellation list has degree at most $n+(n-2)+1+3=2n+2$ after clearing. The right search bases have degree at most $n+3$ after clearing. As $2n\le D$, the right bound $2D+n+1$ covers every case. The cleared target key terms have degree at most $D+5$. A paired product has degree at most $3D+2n+1\le d_f=3D+2n+2K_1+7$. This leaves room for even a further independent guessed factor of degree one within the protected $(q-D)\varepsilon_f$ allowance.

For any fixed $r$, the valid scalar coin sets are independent with sizes at least $q-D$, including the $D$ exclusions on $\tau$. The clearing factor is nonzero there. The product-set bound proved in Targets shows that an identity holding on all valid coins is a polynomial identity after clearing, because $d_f<q-D$ by P5 and $\varepsilon_f=(d_f+60)/(q-D)$. A nonidentity has coincidence probability at most $d_f/(q-D)\le\varepsilon_f$. At an identity $\mathsf E=\chi\kappa$ the coefficient of $\alpha$ gives $D_K=0$, since $\kappa$ is a nonzero polynomial. All stack comparisons henceforth use only the plain factor sector.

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

The left-input types in the sum are $1,\zeta_0 p(\tau),\zeta_1\tau^v,\pi_a B_i,\Omega_{12}\pi_a B_i$, separated by degrees in $\zeta_0,\zeta_1,\pi,\Omega_{12}$. The polynomials $p$ include the sparse powers and the fixed quotient difference polynomials. In the first three types the independent polynomials $R_{\rm leg}(\upsilon)$ distinguish the legs within each independent scale class. The $\zeta_1$ powers are distinct. The $B_i$ are independent by their $d_j$ values in the two types carrying $\pi$. The polynomials in the $\zeta_0$ type need not be independent: the identity says for each leg and right coordinate $j_0$ their coefficient-weighted sum is the zero polynomial in $\tau$. In this type each $\widetilde a$ is the full first input independent of $y$ and the hidden basis, so its aggregate ordinary pairing with that $H_1^{\mathrm{leg},j_0}$ vanishes at every coin and every $r$. For the last two types use the independent cell products $\pi s_{\mathrm X} L_a(\upsilon)R_{\rm leg}(\upsilon)$. For each expansion coefficient and each $j_0$, the relation is linear in $B_i(\tau)$; evaluating the polynomial relation at $d_i$ isolates its $i$-th coefficient by Amendment D. Thus the matched factor coefficients agree individually and all unmatched first-right terms cancel identically as sums, which is sufficient both for the class comparison and the derivative. Formal projection onto first-left factors continues to respect formal equality and receives no contribution from the $\zeta_0$ type.

In the multidegree with one $\pi$ and zero degrees in $\zeta_0,\zeta_1$ and net hidden-basis degree, the pairs are the matched factor products, first-left pairs with the search bases and generator, the correction lists in two matching inverse-scale classes, and first-left coordinates with cancellation bases. This enumeration follows by checking the degrees of the published exponents: the left first factors have one $\pi$, the left second also has one hidden-basis degree, and the two other nonconstant left types carry only one of the two auxiliary scales. The right factor scales, the correction types above and the cancellation lists are the complementary types. The left-generator pair with any published right exponent of degree one in $\pi$ has an inverse scale and cannot enter this class. Define $W_c$ by matched factor coefficients, and $u_c$ by minus the first-left search-pair coefficients. The class identity is
\[
 \sum_c\gamma_c b_c+\Phi_*=\chi\kappa,\qquad
 b_c=y^\top(W_cr-u_c)+y^\top(W_c-W_c^\top)A(\tau)
              +(P_{W_c}+Z_c h_c+Z_0 R_c)(\tau).
\]
Here the two correction types produce $Z_c h_c+Z_0R_c$ with allowed $R_c$, by the residue-preserving monic division proved in n1. The term $\Phi_*$ collects the masks from the factor products, the first-left cancellation products and the first-left generator pairs. It is free of all $s_{\mathrm X}$. Taking the coefficients of the distinct $\pi s_{\mathrm X}\upsilon^{k_c}$ gives $b_c=0$ except at the key cell, where $b_c=\chi L_\rho$. The original identity then also gives $\Phi_*=0$.

For each $c$, the linear coefficient in $y$ at $d_0$ gives $W_c r=u_c$. The same comparison at $\rho,d_i$ shows $W_c-W_c^\top$ vanishes on the spanning vectors in Amendment D, hence $W_c$ is symmetric. The constant coefficient gives $\deg Z_c h_c\le2D-2$ since the $P_{W_c},Z_0R_c,L_\rho$ terms have that bound. Thus $\deg h_c<D$ for a non-key cell or $<D-1$ in the key cell. The QAP identities in Amendment D give all Booleanity and constraint tests, with the ordinary or keyed vanishing factor as applicable. In particular the Booleanity tests follow first by checking the $d_i$, where the key polynomial is zero. In the key cell evaluate then at $\rho$ where the two vanishing factors are zero. The Booleanity equalities reduce $P_{W_c}(\rho)$ to $(W_c)_{\mathsf b_1,\mathsf b_2}$ in the new key evaluation. Therefore $(W_c)_{\mathsf b_1,\mathsf b_2}=\chi$. In the part of $\Phi_*$ linear in $\eta$, the matched masks give $\pi y^\top(W_Uz_\circ-W_Vz_-)(\upsilon)$. The coefficient of $\eta$ from each first-left pairing with a cancellation basis is $\pi P_T(\upsilon)L_a(\upsilon)y_i\upsilon^b$. First-left generator pairs have no $\eta$. This accounts for the full degree class including every left leg in the cancellation pairing. Divide the coefficient of $\eta$ by $\pi$, compare each $y_i$ coefficient, and reduce the resulting polynomial identities modulo $P_T$. This gives $W_Uz_\circ=W_Vz_-$, the asserted first tie. The rank-two classification applies to heavy passing stacks without a kernel vector.

If $r'$ replaces $r$, the coefficient-matching result shows the difference in the target value is $\sum_c\gamma_c y^\top W_c(r'-r)$, because no other exponents depend on $r$. Thus the identity remains valid throughout its prescribed locus. If all stacks are zero, it holds formally at every $r'$ and the key corner forces $\chi=0$. If an identity is formal for all $r$, its equations $W_c r=u_c$ for every $r$ force all $W_c=0$ and again $\chi=0$. A difference of source expressions pairs with the other source generator to an expression of zero stack. If it vanishes identically at any fixed $r$, this argument says it is formally zero, so formally different source expressions have the stated coincidence bound. This proves the view clauses with the new corner and one actual sector.

The formal derivative of the target expression with respect to the search coordinates, for a marked identity, is the vector $\sum_c\gamma_c W_c^\top y$. To compute it use the private evaluation and reverse accumulation of the reduction. At each recovery point project the G1 input polynomials by setting $\Omega_{12}=\Omega_{22}=0$ and taking the part linear in $\pi$; these are exactly the first left coordinates. This is a linear projection and therefore respects formal equality of G1 expressions. The derivative of a G2 leaf is nonzero only for a first right coordinate and is $s_{\rm leg}$ times the corresponding coordinate vector. The matched $F_1,H_1$ coefficients are precisely the coefficients of the projected product in the derivative. Since unmatched first-right coefficients vanish for a marked identity, this is its full stack gradient. Formally equal targets have zero difference stack and the same gradients; formally equal G2 inputs also have equal derivative records by pairing their difference with a first-left input and applying the zero-stack result. The projected gradients always lie in the marked row space. For a nonzero linear functional on it that vanishes on a given proper subspace, the derivative polynomial after dividing by $\pi$ is nonzero: use the independent products $s_{\mathrm X}L_a(\upsilon)R_{\rm leg}(\upsilon)y_i$. Its degree is at most $2n+1$, establishing the recovery comparison used in Targets. The optional empty alpha sector has identically zero stack and gradients.

The running time with the revised exponent lists has the bound
\[
 t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT},\qquad
 C_R=8I+3L+2C_{\rm post}+C_{\rm set}+C_{\rm desc},
\]
with $I$ for computing the initial exponents at one point, $C_{\rm post}$ for processing one tried expression, $C_{\rm set}$ for fixed transcript initialization, and $C_{\rm desc}$ for the description. Here $I,C_{\rm post},C_{\rm set},C_{\rm desc}$ are the costs for the revised exponent lists, and $C_R=O((N_\star+n)D+\mu)$. We give the dependence on the form indices explicitly.

Use tables indexed by label and by exponent, with counters of unused exponents and unclassified strings. Excluded strings are recorded as used labels. A fresh operand in a generic call samples a uniform remaining string's membership by comparison of those counters, then chooses a uniform unused exponent if valid. The law is that of the original uniform injection conditional on previous records. At most eight operations suffice per fresh operand for lookup, two samples and a comparison, forward and reverse insertions, and two counter writes. Rejection costs less. Missing expression references take at most two writes total and use zero. The result uses at most 24 operations: two operand lookups; three arithmetic operations at each of two points; four for lookup, unused-label allocation and two table insertions; two counter writes; six expression-node writes; and four for private comparison, first collision, log index and name eligibility. Name output costs at most two more label writes. Repeated values retain the first expression and private value.

For each of at most six recovery points and two candidate expressions, evaluate the projected gates forward at at most three operations per gate and reverse the straight-line log. Each of two predecessors uses at most three operations: multiply the adjoint by the gate derivative, multiply by the prepared leaf derivative if needed, and accumulate. The only nonzero leaf derivative is a first-right scalar times a coordinate vector, and a pairing's G1 derivative in the search vector is zero. Direct indexed registers need no label lookups. One initial adjoint write per node and pass gives $3+2(6+1)=17$ field operations per gate per point. Thus $24+2\cdot8+2+2+6\cdot17=146\le148$. Key and seed oracles use lookup and insertion with respectively one and $d_R$ samples, yielding $(d_R+5)Q_H$.

There are at most eight fixed evaluation points. Direct evaluation of the coordinate polynomials, mask products, form applications to at most three probes per sector, factor arrays, and $O(nD)$ split arrays take $O((N_\star+n)D)$ operations. The public forms, polynomial tables and digit spectra fit that description bound. Initialization using lazy seed entries and the real sampler and private-test coins uses $O((N_\star+n)D+\mu)$ operations. Fixed tables and masking fit the same bound. The two expression trials each call LIFT at most once. The view, degree, sampler and counts therefore furnish the record and extraction interfaces used in Targets.

The search comparisons in this predicate are derived in search_spread. Its range checks are $N+476<2^{19}$, $g+1<2^{71}$ and $16\cdot20\cdot2^{90}\cdot11/2^{104}<1/4$.

## Amendment P1


Require $\Delta\le D$, $J=\lceil(D-1)/\Delta\rceil+\lceil\nu n_{\mathsf c}/\Delta\rceil$, $J'=1$, $\nu\mid\Delta$, and $n\le D$. These are $J_Q$ quotient chunks of length $\Delta$ spanning $[0,D-1)$, and $J_R$ remainder chunks spanning $[0,\nu n_{\mathsf c})$. The quotient right multiplier has degree $D$; the remainder right multiplier has degree $D-\nu n_{\mathsf c}$. A complete allowed interval therefore produces terms of degrees at most $2D-2$ and $D-1$, respectively, when truncated at the supported coefficient lengths. The formal comparison permits every padded position. The ceiling definition gives $(J_Q-1)\Delta<D-1$. This bound on the integer highest quotient shift is at most $D-2$, so its right source polynomial part has degree at most $2D-2$. Likewise the highest remainder shift satisfies $(J_R-1)\Delta<\nu n_{\mathsf c}$, so its right source polynomial part has degree below $D$. The bounds in C7 apply before imposing any honest coefficient restrictions. All shifts are multiples of $\nu$.

Also check the two Taylor density bounds and the giant-saving integral formed from its three interval contributions, with rounding included, as derived in search_spread.



The additional P1 tests require even integer $g$, $36/q<10^{-6}$ and $1/356+10^{-6}<1/350$ for the bound on the actual signed result below.

## Amendment n1

There are
\[
 n_1=2K_1(N+476)+2\lceil(D-1)/\nu\rceil+\Delta-\Delta/\nu+10
\]
transmitted G1 elements. Use the single factor sector and field mask bases of C7. Decryption reuses the first coordinate of its key left factor for the cancellation pairing. Let $S_0=\lceil(D-1)/\nu\rceil$ and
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

Write $d_1',d_2',d_3'$ for the tag Booleanity points and $L_1,L_2$ for the first two QAP Lagrange polynomials. Let $L_3$ be the sum of the seventeen Lagrange polynomials of the third tag and its sixteen dedicated pads. Use $A_3,B_3$ for their summed coordinate polynomials, and $A_i,B_i$ for the actual tag coordinate polynomials when $i=1,2$. The new key evaluation gives
\[
 A_i=B_i=L_i+c_*L_\rho \quad(i=1,2),\qquad A_3=B_3=L_3 .
\]
For an ordinary coordinate $j=0,\ldots,N+472$ let $S_j=A_j^{\rm o}+B_j^{\rm o}$. Define the three-root factor and common direction polynomials by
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
Each numerator vanishes at all QAP points: $A_i$ has nonzero point values only at its own tag point and $\rho$, and $L_{3-i}$ only at the other tag point; the three tag directions have disjoint Booleanity support, and their coordinate polynomials overlap only for tags one and two at $\rho$, where the product with factor two is $2c_*^2=1$. The degrees of these quotients are at most $D-2$. Send $[\zeta_0 F(\tau)]_1$ and $[\zeta_0(\tau-\rho)F(\tau)]_1$ for each of these five fixed polynomials. These are the ten additional left slots. All remaining tag correction operands use the ordinary sparse and non-sparse powers and already counted right bases.

As before all full combinations use the same third tag $t$. Let $v_0=(w,0,0,t)$ and $v=(w,b_1,b_2,t)$, and let $d_v=b_1b_2$. They have the same allowed remainder $R_w$. Put $G_w=\sum_{j=0}^{N+472}w_jG_j$ and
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

Put $U_*=(D-1)+\nu n_{\mathsf c}$. For $v_0=(w,0,0,t)$ the key corner is zero. By D the exact quotient $G_{\rm base}=P_{v_0}/Z_0$ is $Z_{\mathcal K} h+R_w$. Use ordinary monic division in each residue modulo $\nu$: since $Z_{\mathcal K}$ is in $\mathbb F_q[X^\nu]$, both the quotient and remainder operations preserve each residue. Write $h=h^0+h^1$ for its parts with zero and nonzero residue. The witness condition makes $R_w$ have only nonzero residues. The two sparse left operands are evaluations of $\zeta_0 h^0$ and $\zeta_0(X-\rho)h^0$ with the corresponding powers and the fixed $-\rho$ shift. For each full variant, apply the sparse adjustments above and pair against the weighted key and non-key lists $B_c^0$. Independently compute chunk MSMs of the coefficients of $h^1$ and $R_w$ into the existing non-sparse left powers. Add the selected direction operand $D^1_{i,j}$ to each quotient chunk and pair against the weighted $B^Q_{c,j}$ list. Pair the remainder chunks against the weighted $B^R_{c,j}$ list. Their sum evaluates $Z_* (h^1+\sum_i b_iQ_i^1)+Z_0R_w$, with cell weights and scales. Together with the sparse terms it provides exactly the polynomial subtractions required in each cell.

For formal comparisons, arbitrary polynomials with the available nonzero-residue support multiplied by $Z_*$ may be absorbed into $Z_c h_c$: for a non-key cell use $Z_*=(X-\rho)Z$. For the family multiplied by $Z_0$, divide its nonzero-residue polynomial part by $Z_{\mathcal K}$ and absorb the quotient by the same identity. Its remainder has degree below $\nu n_{\mathsf c}$ and nonzero residues. These facts give the extraction view with the same allowed remainders; the degree of the actual $h_c$ in an identity follows after comparison with $P_{W_c}$ and $L_\rho$ as in C7. They hold at every admissible prescribed point choice. For points outside the finite subgroup one computes the same $G_{\rm base}$ and direction polynomials by general polynomial interpolation and exact division. Products, interpolation and monic divisions can use power-of-two FFTs with block splitting and doubling-precision inversion. There are no additional ciphertext inputs for this implementation.

For each right leg, form the two weighted left operands by summing $\xi_c(v)$ times the witness-summed G1 factor of its left leg over the cells at this right leg. Pair them with the two witness-summed right coordinates. In the resulting sum the hidden basis cancels, the two antisymmetric terms $y(v)A_v-A_v y(v)$ cancel, and the masks are subtracted with the cancellation MSM of C7 paired against the witness-summed first coordinate of the key left factor. The earlier polynomial subtractions remove all $P_v$ terms except the stated key corner. The first weighted left operand alone is the sum of the left first coordinates; pairing it separately with the search base $s_{\rm leg}$ at each right leg and summing gives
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
Indeed the partial fraction identity for $F/Z_*$ holds by evaluation at all QAP points, and multiplying each term by $X^M-1$ gives the geometric sum because $p^M=1$. Encode each public point coefficient with its fixed factor $1/Z_*'(p)$. After additions selected by the witness bits, multiply the aggregate value for each point by its fixed $1/p$ to obtain the exact transform input weight from the displayed identity. Both arrays take at most $2D<8$ million multiplications for this normalization. Encryption uses the same encoding and the cofactor product proved in C7.

For each polynomial use one length-$M$ transform for the coefficient array and one on each of the two cosets of $\mathcal H_M$ in $c\mathcal H_L$. Coefficient scaling costs at most $4M$ multiplications across both polynomials. Before adding the third tag, compute $G_w(x)$ on $c\mathcal H_M$: multiply the sum of the two numerators by $Z_*(x)/((x^M-1)U(x))$ and add the public correction $(L_1(x)+L_2(x)+c_*L_\rho(x))/U(x)$. Apply an inverse transform to the $M$ values and undo the shift. This takes $T(M)+3M$ products including inverse normalization. Each fixed quadratic $UA_i/Z_*$ has at most three coefficients, and $\deg G_w\le D-4$, so multiplying by both quadratics takes at most $6(D-3)$ products. The complete direction budget is $77\,670\,251$.

When $t=1$, add the precomputed numerator entries of the combined third-tag direction at each shifted point. Their values come from $F_{\rm tag,3}(x)(x^M-1)/Z_*(x)$ for $F=A,B$; no decryption multiplication is needed for adding a bit-selected fixed entry. At each shifted point multiply the two numerators and the fixed factor $Z_*^2/(LZ_0(X^M-1)^2)$. Apply the unnormalized inverse transform of length $L$ and undo the coset shift on the first $U_*$ coefficients. The degree is below $U_*<L$, so the recovered coefficients of $G_{\rm base}$ are exact. With $T(B)=B\log_2(B)/2-(B-1)$ nonunit radix-two twiddles at length $B$, this costs at most $2D+6T(M)+4M+2L+T(L)+U_*=388\,330\,436$, including input normalization.

In each residue modulo $\nu$, reverse the coefficient list of $G_{\rm base}$ at its padded upper degree, and convolve with the precomputed inverse of the reversed monic $Z_{\mathcal K}(X)$ viewed in the variable $X^\nu$. The first at most $S_0=1884$ coefficients, reversed back, give the quotient; this follows by comparing the highest terms in the division identity. Compute the remainder by subtracting the quotient times the fixed monic divisor. Reciprocal and divisor spectra both fit length 4096: the first product has length at most $2\cdot1884-1$ after truncating the reversed dividend, and the second at most $1884+1692$. Each fixed-kernel product needs a forward transform, an inverse transform, at most 4096 pointwise multiplications and at most 4096 inverse scalings. The total division charge is $2\nu(2T(4096)+8192)=201\,334\,784$. Public scalar tables depend on the setup points, have length $O(D)$ for the QAP transforms and add no ciphertext slots.

For the scalar matrix sum the ordinary and homogeneous columns selected by the witness bits, then read the three separate tag columns and add the sixteen dedicated pad columns to the third direction. These operations use additions; keep the conservative allowance $5k$ products. Place the four vectors in the form basis, summing fixed weights of slots one and two selected by the Boolean bits and adding both fixed row weights for the tags and the corresponding combined third direction. This uses additions only. C6 bounds each of their three Frobenius maps by $n s_0$ products, even charging the half-turn signs in that allowance. The eight variant vectors and their conjugates are assembled by sums.

For each variant compute the two products by ordinary convolutions of length 8192, which covers degrees below $2n$. At length $u$ each product costs at most $3T(u)+2u$ including normalization. Reduce each product by descending degree against $P_T=P_c(T^{r_H})$. There are at most $n$ leading terms to eliminate, each with at most $s_0$ fixed-coefficient products. Thus all weights cost at most
\[
12n s_0+16(3T(u)+2u+n s_0)=11930544 .
\]

For a full combination, the ordinary field-coordinate weights already give the two weighted digit polynomials $\sum_{c\in C_{\rm X}}\xi_c T^{k_c}$ by placing each coefficient at its unique exponent. No multiplication forms these arrays. The two products by the form projections use at most $2(3T(b)+2b)$ products at length $b=16384$, exceeding the full degree. Exact monic division by $P_T$ uses at most $(n-1)s_0$, since there are at most $n-1$ leading terms to eliminate and at most $s_0$ coefficients below the leading term. For the admitted $n=3296$ and $s_0=103$, this is below the previous conservative budget $10095475$ products per combination: $2(3T(16384)+32768)+3295\cdot103<10095475$.

The remaining arithmetic uses at most 1018 products for normalization and the fallback, since each inversion takes at most 508 by binary powering. The QAP costs sum to $388330436+77670251+201334784=667335471$. With the retained budget for the four single-mask quotients, the scalar bound is
\[
 667335471+11930544+4\cdot10095475+16465+1018=719665398 .
\]
This is below $632000000+m$ since $m=k(\ell+1)$ and $\ell=N+475$ by the unit packing. Search and group work are charged separately. Every transform length, fixed spectrum and form table is public and independent of the encryption coins.

### Tag choice and key recovery

For any external witness $w$ and $t\in\{0,1\}$, set $a_t=(w,1,0,t)$, $b_t=(w,0,1,t)$, $c_t=(w,0,0,t)$, and $v^{(t)}=(w,1,1,t)$, all with homogeneous coordinate one. The three ordinary corners have zero key corner and $a_t+b_t-c_t=v^{(t)}$ as integer vectors. The target has key corner one.

Return $\bot$ if $\xi_{\rm key}(v^{(0)})=0$. Otherwise if $\Psi_{v^{(0)}}=0$, compute its one full combination and normalize directly with its nonzero key weight. If the primary target base is nonzero and $\Psi_{a_0},\Psi_{b_0},\Psi_{c_0}$ are all nonzero, choose the ordinary triple with $t=0$. Otherwise test $\xi_{\rm key}(v^{(1)})$. If it is zero, take the evaluation-point fallback. With nonzero secondary weight, compute $\Psi_{v^{(1)}}$. If that base is zero, use its direct normalization. If it is nonzero and $\Psi_{a_1},\Psi_{b_1},\Psi_{c_1}$ are all nonzero, select the ordinary triple with $t=1$. Otherwise take the fallback. This uses at most eight plain base tests and four full combinations. All full combinations in the chosen path have common third tag $t$, so they need one baseline. Let $v_*$ denote the selected target in an ordinary branch. Branch selection depends only on the bases and form weights, independently of the search coins.

For the selected triple, use $v_0'=c,v_1'=a,v_2'=b$ and let $c_0,c_1,c_2$ denote the rounded centers of the anchor and differences. Before starting line [full-search], form
\[
 Q_0=\Lambda_c-c_0\Psi_c,\qquad
 Q_1=\Lambda_a-(c_0+c_1)\Psi_a,\qquad
 Q_2=\Lambda_b-(c_0+c_2)\Psi_b .
\]
The line solves $Q_0=t_0\Psi_c$, then solves $Q_1-t_0\Psi_a=t_1\Psi_a$ and $Q_2-t_0\Psi_b=t_2\Psi_b$. The two multiplications by the already recovered $t_0$ use signed binary arithmetic on $|t_0|$, with sign handled by the fixed Frobenius inversion. These are the only group products that translate targets within the search. The output is the three centered logarithms in the record below. The later key computation forms $r(v_*)=c_0+c_1+c_2+t_0+t_1+t_2$, subtracts $r(v_*)\Psi_{v_*}$, and multiplies by the inverse key weight. This gives $[\kappa]_T$. One key-oracle query unmasks the message. At most eight $\Psi$ values and four full $\Lambda$ values are needed, and the triple choice is independent of the search vector.

### Exact fallback when no ordinary triple is available

When neither ordinary triple nor direct normalization applies, the sparse G1 bases for exponents zero and one are present by n1. Paired with $B^0_{\rm key}$ they give $E_0=[\gamma_{\rm key}Z_*(\tau)]_T\ne0$ and $E_1=[\gamma_{\rm key}Z_*(\tau)\tau/c_{\rm q}]_T$ with $c_{\rm q}=1$. In field-wide search stage $h$, tabulate the $w=2^h$ multiples $iE_0$ and check the $w$ successive residuals $E_1-jwE_0$. Accept a matching index $jw+i<q$. The stages cover every bounded index by $w^2$, and the full order of $E_0$ makes the answer unique. Each stride uses $h$ doublings of the cached inverse. The returned index $x$ is $\tau/c_{\rm q}$, including if it is zero. Because $Z_*=(X-\rho)Z$ and $L_\rho=Z/Z(\rho)$, dividing $E_0$ by $(c_{\rm q}x-\rho)Z(\rho)$ recovers $[\kappa]_T$ and one key-oracle query unmasks the message. The denominator is nonzero by the evaluation exclusions. This is the evaluation-point mode of the same search line and uses its fourth returned coordinate.

The two fallback pairings use existing operands and the same C7 formal expressions. Targets treats all adversarial calls within the budget.

**One search line and its actual result.** The revised line [full-search] receives the selected mode and the corresponding group operands. On the ordinary mode for the chosen triple, the public centers $c_0,c_1,c_2$ are the rounded centers of the anchor and the two increments. The line returns
\[
 T=(r(c)-c_0,\ r(a)-r(c)-c_1,\ r(b)-r(c)-c_2,\ 0).
\]
On the direct-key mode, the same line instead traverses the evaluation-point logarithm search above and returns $T=(0,0,0,j)$. The index $j$ is the nonnegative solution in $[0,q-1]$ to the displayed group equation, and the other three coordinates are zero. The divisor for key normalization is applied afterward using this fourth returned component. On a bypass branch no logarithm is computed and $T=0$. The line also returns the signed component $t$ of largest magnitude with the smallest index breaking ties. This designated scalar result is an actual recovered logarithm, with $|t|=\|T\|_\infty$. The witness-sampler range $[-B,B]$ is used for the first three coordinates. The separate input-domain range $[0,q-1]$ for the fourth comes from the order of its nonzero base. The RMS and pointwise bounds below cover this entire record, including its fourth component. Reconstruction and group normalization follow the line on either path.

### View of the correction polynomials

The single cancellation list contributes only multiples of $P_T$ in the part linear in $\eta$. This gives the amended first tie of the view in C7. Its quotient computation implements the exact honest cancellation.

The sparse right class uses inverse scale $\zeta_0^{-1}$ and the two non-sparse families use $\zeta_1^{-1}$. Thus their contributions to the scale-neutral part of the Laurent comparison are exactly the products analyzed above. Every shifted exponent still has nonzero residue modulo $\nu$. Division of the remainder-family polynomial by $Z_{\mathcal K}$ preserves those residues, and the extra quotient-family polynomial joins the cell quotient. The resulting form is $Z_c h_c+Z_0 R_c$ with allowed $R_c$ at every cell.

## Amendment n2

The exact half-count is
\[
 n_2=\left\lceil\frac{6K_2(N+476)+3K_2+(3n/2)(J+1)+C_{\rm mask}}2\right\rceil .
\]
The $6K_2(N+476)$ factor slots, $3K_2$ search bases, $(J+1)A_c$ sparse and regular bases, and $C_{mask}$ cancellation slots give the displayed count. Generator padding gives $2n_2$ slots. Together with n1 and the fixed overhead, this is the protected size.


## Amendment dec_sum_g1

Sum the ordinary witness entries in each of the $2K_1$ left arrays at cost at most $(N+1)/2 +472$ each. Combine the sixteen dedicated pad columns into the third-tag column with sixteen additions per array. The at most eight variants add at most three tags per array. The fixed sparse adjustments in n1 use at most one baseline shifted-sum addition. Per full variant add at most five fixed $F_v$ terms to each of its two sparse operands and add at most one corner term. Fixed multiples are charged in the MSM ledger, so these take at most $1+4(5+5+1)=45<64$ additions. The two new sparse sums have at most four present bits across the four variants, each adding one term in each sparse operand, and two more additions form the two $D_i^{0,+}$. Across the four variants each of the two direction bits can be set in at most two variants, so at most $4J_Q$ additions combine their entries with the baseline chunks. Thus the bound is $2K_1((N+1)/2+488+24)+76+4J_Q$.

## Amendment dec_sum_g2

The $6K_2$ ordinary right-coordinate sums each use at most $(N+1)/2 +472$ additions. Combining the sixteen dedicated pad columns into the third-tag column uses sixteen more additions per array. Only the at most four full variants need right coordinates with tags added, at most three per array. The direction uses the baseline weighted quotient right lists and adds its bit contributions in G1. Hence $6K_2((N+1)/2+488+12)$ suffices.

## Amendment dec_msm_g1

The at most eight first and four second weighted left factor operands cost $12A_c$ points. Baseline sparse key and non-key MSMs take $S_0$ and $S_0+1$ points and one more fixed multiple; baseline non-sparse ones take $U_*-(S_0+n_{\mathsf c})$. Each direction's first sparse MSM and its non-sparse chunk MSMs together take at most $D-1$ points. Its one-step sparse MSM and fixed multiple cost at most $S_0+1$ more. The baseline non-sparse length counts both non-sparse quotient and remainder coefficients, totaling $(D-1-S_0)+(\nu-1)n_{\mathsf c}$. Thus the full bound is
\[
 12 A_c+D-1+S_0+2+(\nu-1)n_{\mathsf c}+2(D+S_0).
\]

## Amendment dec_msm_g2

Each full variant uses $A_c$ points for the two sparse right operands together, $JA_c$ for the quotient and remainder lists and $C_{\rm mask}$ for cancellation. In total the bound is $4((J+1)A_c+C_{\rm mask})$. The at most eight search-base computations use fixed right bases and no additional G2 MSM.

## Amendment dec_pairings

The at most eight search-base sums use $3K_2$ pairings each. Each of at most four full sums uses $6K_2$ factor pairs, $J$ regular pairs across the quotient and remainder chunks, two sparse pairs and one cancellation pair. This gives $24K_2+4(6K_2+J+3)$. Under $J\le28$ and $K_2=16$ this is at most $384+4(96+28+3)=892$, within the 1100-accumulation ledger of search_spread. The direct fallback uses at most $24K_2+2$ pairings and no full sum.

## Amendment search_spread

Let $\sigma^+=g\sqrt{(N+479)/48}$, $R_0=\sigma^++3/2$, and $R_T=g\sqrt{(N+479)/48+1/350}+14$. Require the spread
\[
 \max\{R_0,R_T,[(20/37)((10001/10000)((206443/125000)\sqrt{\sigma^+}
 +(47/18+1/5000000)\sqrt{g/2})+800000)]^2\}.
\]
Line [full-search] returns a signed greatest component $t$ of $T$. On an ordinary branch write $X$ for the rounded anchor, with $\mathbb E X^2\le(\sigma^++3/2)^2$ by Bsearch and independence of the branch and sampler. The primary increments have magnitude at most $g/2$, so the maximum square can exceed $X^2$ by at most $(g^2/4)1_{|X|\le g/2}$. The local inversion bound below gives each atom of $K$ probability below $1/s_K$. Given the diamond value there are at most two adjacent preimages per anchor atom, so each anchor atom is below $2/s_K<1/(90g)$. The central segment contains $g+1$ integers, giving probability below $1/89$ since $g\ge2^{64}$. The secondary triple has probability at most $9/q$ and increments bounded by $g+1$, giving at most $36g^2/q$ more. The direct-key branch contributes at most $135$ to the squared maximum expectation by its probability $135/q^2$ and index below $q$. The bypass contributes zero. By the exact rational checks in P1 the resulting bound is
\[
 \mathbb E|t|^2\le(\sigma^++3/2)^2+ g^2/350+135.
\]
The Euclidean triangle inequality on these three nonnegative components gives RMS at most $g\sqrt{(N+479)/48+1/350}+3/2+\sqrt{135}<R_T$. The ordinary range bounds and full field range of the fourth output still apply.

### Characteristic function of the anchor

Write $S=X_\diamond+\sum_{i=1}^{N+475}(v_i-1/2)X_i$ with independent $X_i=u_i-(g+3)/2$. Its standard deviation is $\sigma_S=\sqrt{(g^2-1)(N+479)/48}$. The anchored integer differs from $S$ by at most $3/2$. In $Y=S/\sigma_S$, the summand variances $v_i'$ are $1/(N+479)$ and $4/(N+479)$ for the diamond. They sum to one and $\max v_i'\le1/90000$. Each centered uniform summand has $|Y_i|^2\le3v_i'$ by the exact variance $(g^2-1)/12$ and maximum deviation $(g-1)/2$, hence $\mathbb E Y_i^4\le3(v_i')^2$.

For $|t|\le300$ put $w_i=v_i't^2\le1$. Taylor's bounds put both $\mathbb E\cos(tY_i)$ and $e^{-w_i/2}$ in $[1-w_i/2,1-w_i/2+w_i^2/8]$. Their difference is at most $w_i^2/8$ and each is in $[0,e^{-w_i/3}]$. Symmetry, independence and telescoping give
\[
 |\phi_Y(t)-e^{-t^2/2}|\le (t^4/8)\sum_i(v_i')^2 e^{-(1-\max v_i')t^2/3}
 \le(t^4/720000)e^{-t^2/4}.
\]
For $300\le t\le10^6$ the ordinary box factors are $\sin(gu)/(g\sin u)$ at $u=t/(4\sigma_S)$. Since $g\le\sigma_S\le100g$ and $g\ge10^{12}$, here $gu\ge3/4$ and $0<u<1/100$. The sinc on $[0,\pi]$ decreases by differentiating, and beyond $\pi$ its absolute value is at most $1/\pi$. Thus these ratios are bounded by $[1-(3/4)^2/6+(3/4)^4/120]/[1-(1/100)^2/6]<91/100$, by the sine series. Since $(91/100)^8<1/2$ and $N+475\ge320$, both characteristic functions on this frequency range are at most $2^{-40}$ in magnitude.

Use $|x|=(2/\pi)\int_0^\infty(1-\cos(tx))t^{-2}dt$. Scaling and integration by parts reduce this identity to the sine integral $\pi/2$, obtained by damping with $e^{-at}$, integrating the derivative $-1/(1+a^2)$ in $a$, and letting $a\downarrow0$. The damped tails are bounded by $2/T$ after $T$ by integration by parts. The normal characteristic function follows from integration by parts in its density, giving derivative $-t e^{-t^2/2}$ with value one at zero. Thus the normalized low-frequency integral of the absolute characteristic-function difference with weight $t^{-2}$ is at most $1/(180000\sqrt\pi)<1/300000$, using $\int_0^\infty t^2e^{-t^2/4}dt=2\sqrt\pi$. The middle part is below $2^{-40}$ and the tail, by magnitude at most one, below $2/10^6$.

For the numerical bounds on $\pi$, the tangent addition formula gives $\pi/4=4\arctan(1/5)-\arctan(1/239)$ on the first quadrant, since the first tangent is $120/119$ and the difference has tangent one. The lower bound follows by taking terms through $-x^7/7$ in the first series and through $x$ in the second. For the upper bound take terms through $x^9/9$ and through $-x^3/3$, respectively. Substitution gives $314159/100000<\pi<314160/100000$.

### Relative searches and fallback work

The first triple's two increments are single centered boxes. A signed single box of $g$ integers has mean absolute distance at most $g/4$ by summing its two arithmetic half-progressions. Rounding adds at most $1/2$. In the later triple either increment has RMS at most $M_\Delta=g/\sqrt6+1/2$, by the variance of two independent boxes and rounding. The later triple is used with probability at most $9/q$, by the three primary zero-base tests in Targets, independently of the sampler.

For a bounded integer of mean absolute value at most $M$ use $b=\lceil\sqrt M\rceil+1$ babies $iP$, $0\le i<b$, and residuals about $j(2b-1)P$ in order $j=0,1,-1,2,-2,\ldots$. The radius-$b-1$ signed cells partition the integers, so an ordinary hit uses at most $b+2|x|/(2b-1)+12$ entries including setup. The six-product streams below implement each update. Giant strides use the fixed scalar-multiple allowance. Hence the two fixed-width increments on the later triple contribute below one expected primary entry, since $(9/q)8\sqrt{M_\Delta}<1$ using $g+1<q$ and $M_\Delta>225$. Accept bounded exact representatives only, unique by $2B+1<q$.

The source sums, MSM lengths and pairings in Proposition 5.7(c) are in their respective amendments. The remaining target work is in the fixed inventory below. For Proposition 5.7(d), the adaptive schedule below bounds the work of each ordinary logarithm by $O(\sqrt{|t_i|}+1)$ operations, including index and table operations. This gives $O(\sqrt{\|T\|_\infty}+1)$ for the signed largest emitted component. Expected work is $O(\sqrt g\,N^{1/4})$ from the primary counts. The fourth component $j$ is emitted only in direct-key mode of probability at most $135/q^2$. The stage width $w=2^h$ then uses fewer than $w$ babies and $w$ giants, at most $h$ doublings and fixed setup, with one cached Frobenius inverse. Sum the widths through the first $w^2>j$ to bound the pointwise work by $O(\sqrt{j+1})$ and by $16\sqrt q+600$ operations including fixed normalization. Its two pairings are counted in dec_pairings and its scalar inverse fits the separate scalar ledger.

### Concurrent tables for the finite signed logs

For an increment of the first triple put $xP=Q$, $A=g/2$, $a=\sqrt A$, $b=\lfloor a\rfloor$. The rounded box is uniform on $g$ consecutive integers in $[-A,A]$ with second moment at most $g^2/12+1/4$. The choice of triple is independent of the box variables. Use baby entries $iP$, $0\le i\le b+1$. The giant residuals $Q-cP$ have centers $0,2bi,-(2b+2)j$ for $i,j\ge1$. Alternate directions from zero while their next cell meets $[-g,g]$. Prepare the two strides in the fixed allowance. Alternate one baby and one giant, then finish the longer list and discard the giant table when the babies are complete. Each update advances its own constant-stride stream.

The ordinary baby-to-giant sign-class hit yields $x=c\pm i$. With exact group names, also look up each arriving giant in the retained giant table. A repeated inversion class at distinct centers cannot repeat its sign since the centers have span less than $q$ (they have magnitude at most $B+2b+2$, with $4B+4<q$ and $2b+2<B$). The midpoint relation $2Q=(c+c')P$ follows, and the midpoint is integral since every center is even. Unique bounded verification ensures the correct answer. The scalar projections below implement these probes with candidate verification.

The expected increment count follows by considering the ordinary baby-to-giant hits. For $x\ge0$ select the nearest nonnegative center and for $x<0$ the nearest nonpositive one. Break midpoint ties consistently, so a complete cell has $2m$ integers with residuals $-m,\ldots,m-1$, where $m=b$ or $b+1$. Its giant ordinal $G$, starting at zero, satisfies $G\le |x|/b+2$. Let $I$ be the absolute residual. Put $D_b=b+2$. Before the baby list completes the ordinary hit uses at most $2\max(I,G)+2$ primary entries. If $G\ge D_b$, it uses at most $D_b+G+2$. On a complete cell with $G\le m$, averaging gives
\[
 2\mathbb E\max(I,G)=2G+2\sum_{v=G+1}^m\frac{2(m-v)+1}{2m}=m+G^2/m.
\]
For $G\le m\le D_b$ this is at most $D_b+G^2/D_b$ by monotonicity in the denominator variable. For $m<G<D_b$ use $2G\le D_b+G^2/D_b$, and for $G\ge D_b$ use $G\le G^2/D_b$. Thus the conditional bound is $D_b+G^2/D_b+2$. At most four cells are incomplete, at zero and the interval ends. On each the same bound overestimates the required conditional mean up to an added $2D_b$, by the pointwise counts. The expected addition is at most $2D_b\cdot4(2b+2)/g\le8(1+2/a)(1+1/a)<9$ since $g=2a^2$, $b\le a$ and $a\ge1000$.

For each $x$, use $D_b\ge a$, $D_b\le a+2$, $b\ge a-1$, $|x|\le a^2$ and $a\ge1000$. Then $G^2/D_b\le x^2/a^3+11$, by expanding $(|x|/b+2)^2/D_b$. The extra quadratic part is at most $a((a/(a-1))^2-1)<4$, the linear part is at most $4a/(a-1)<6$, and the constant part is below one. Combining with the incomplete cells, fixed entries and second moment gives at most $(4/3)a+64$ expected ordinary primary candidates. Here $a>2^{24}>1000$ follows from $g^{-4}<\mu_{\rm tr}<\theta<2^{-199}$.

For a positive odd integer $d$ and $j\ge1$, take giant indices $i=d+j$ and $j$ in the positive and negative directions. Their opposite-sign match occurs at $x=db-j$. Interchange the indices for the second sample $x=-d(b+1)-j$. In both cases the two entries appear within $4(d+j)+4$ primary operations. Let
\[
 S(d,j)=\max(0,2b-4d-6j-6).
\]
When this is positive, $d<b/2$, $j<b/3$, and $d+j<b/2$. These samples lie strictly between $-A+1$ and $A-1$, hence in the actual rounded interval. All are distinct, since different positive odd $d$'s move the positive centers by $2b$ and the negative centers by $2b+2$, more than the range of the offsets. The positive sample is at distance at least $b-j$ from every ordinary giant center: it is $j$ to the left of the midpoint of adjacent positive centers, and nonpositive centers are no nearer. The negative sample is $j$ to the left of the corresponding midpoint on the negative side, with nearest distance $b+1-j$. Both giant lists are active through these early indices and until at least $b+1$ babies are made, since the retained cells extend to $g=2a^2$. An ordinary hit requires making baby index at least $b-j$, so it uses at least $2(b-j)-2$ primary operations. Taking the minimum with the new hit thus saves at least $S(d,j)$ operations on each of the two samples. Other inputs cost at most the ordinary count.

For each odd $d\ge1$, $j\ge1$, integrate $\max(0,2b-16-4u-6v)$ over $[d-1,d+1)\times[j-1,j)$. Its value at each point is at most $S(d,j)$, since $d\le u+1$, $j\le v+1$. These rectangles partition the nonnegative quadrant, so the total saving over the two samples per pair is at least $(2b-16)^3/144$. Explicitly integrate in $v$ up to $(2b-16-4u)/6$, giving $(2b-16-4u)^2/12$, and integrate in $u$ up to $(2b-16)/4$. Dividing by $g=2a^2$ gives at least $(a/36)(1-9/a)^3$, since $b-8\ge a-9$. Bernoulli gives $(1-9/a)^3\ge1-27/a$, and $a>2^{24}$ gives expected savings at least $a(1/36-1/10^7)$. Thus a first-triple increment uses at most $(47/36+1/10^7)\sqrt{g/2}+128$ expected primary steps. The adaptive search below proves the pointwise bound.

### A local bound for anchor probabilities

Let $K=\sum_i(2v_i-1)u_i$ have mean $\mu_K$ and variance $s_K^2=(N+475)(g^2-1)/12$. Its centered summands are independent signed boxes. Thus $180<s_K/g<182$ and $(99/50)\sigma^+<s_K<2\sigma^+$. The anchor is $X=A_0-c_v+u_\diamond+\lceil K/2\rceil$. Given $r_\diamond$, both adjacent $K$ integers producing $X=x$ are within $2|x|+g+3$ of $\mu_K$ by the center formula.

Write $\phi_K$ for the characteristic function of $(K-\mu_K)/s_K$. Integrating each integer frequency over a full period gives
\[
 s_K\Pr(K=k)=\frac{1}{2\pi}\int_{-\pi s_K}^{\pi s_K}
 e^{-it(k-\mu_K)/s_K}\phi_K(t)\,dt .
\]
The normalized Gaussian density is the same integral over the real line with $e^{-t^2/2}$ in place of $\phi_K(t)$, by the Gaussian integral. Up to frequency 300 the same moment telescoping as above gives $|\phi_K(t)-e^{-t^2/2}|\le t^4 e^{-t^2/4}/(8(N+475))$, now with equal summand variances $1/(N+475)$. The integral of $t^4 e^{-t^2/4}$ on the positive axis is $12\sqrt\pi$ by integration by parts. For $300\le t\le1000$, put $u=t/(2s_K)$. Here $gu>4/5$ and $u<3/g$. The sine ratio has magnitude at most $99/100$: $|\sin(gu)/(gu)|<9/10$ by the decreasing sinc on $[4/5,\pi]$ and the bound $1/\pi$ thereafter, and $u/\sin u<11/10$ by Taylor's bound. For $1000\le t\le\pi s_K$, the ratio is at most $600/t$ by $\sin u\ge2u/\pi$ and $\pi s_K/g<600$.

There are $N+475$ factors of the sine ratio in $\phi_K$. Thus the absolute inversion error is at most
\[
 \frac1\pi(\frac{12\sqrt\pi}{8(N+475)}+
 700(99/100)^{N+475}+\frac{1000(3/5)^{N+475}}{N+474}+
 \frac{e^{-45000}}{300})<1/10000 .
\]
Consequently each adjacent integer has mass at least $(199/500)(1-z^2/2)/s_K-1/(10000s_K)$ at standard displacement $z$, since $1/\sqrt{2\pi}>199/500$ and $e^{-z^2/2}\ge1-z^2/2$. Apply this conditionally and average over the diamond as below.

### Two-phase concurrent traversal for the anchor

Keep the two different giant strides, baby indices from zero through $b+1$, and the same opposite-sign queries used for increments. Here take $A_*=31/25$, $a=\sqrt{A_*\sigma^+}$ and $b=\lceil a\rceil+1$. Retain cells meeting $[-\lceil B/2\rceil,\lceil B/2\rceil]$, which contains the anchor by the sampler's deterministic bound $(N+477)(g-1)/4+3/2$. The center span is below $2B+1<q$ since $2b+2<B$, so the table and answer bounds above apply. Use the cumulative baby schedule
\[
 r_1=9/10,\ r_2=6/5,\ t_0=8/25,\ h_0=r_1t_0,\ t_1=137/150,
 \qquad
 h(u)=\begin{cases}
 r_1 u&0\le u\le t_0,\\ h_0+r_2(u-t_0)&t_0\le u\le t_1,\\ 1&u\ge t_1 .
 \end{cases}
\]
Use the inverse of $h$ on $[0,t_1]$. Schedule baby $i$ at time $h^{-1}(\min(i/b,1))$ and giant $j$ at time $j/b$. Include both extra baby indices at $t_1$ and prefer babies on ties. These are rational comparisons of the next indices. As before, retain both tables until the baby list ends.

For the ordinary hit use the nearest center on the sign of $X$, with residual magnitude $I$ and ordinal $J$. Put $x=\min(I/b,1)$, $u=J/b$, $v=\max(u,h^{-1}(x))$, and $H(x,u)=h(v)+v$. The two entries are present by $v$, so the primary count is at most $bH(x,u)+18$, including the extra baby entries. As a function of $x$, $H$ is constant up to $h(u)$ and then equals $x+h^{-1}(x)$, so it is increasing and 19/9-Lipschitz. For $u\ge t_1$ it equals $1+u$.

Conditional on the other box variables, the diamond gives a uniform interval of $g$ integers. In a full cell the residual is uniform on $-m,\ldots,m-1$ with $m=b$ or $b+1$. Its absolute value is dominated by $mU+1$ for $U$ uniform on $[0,1]$: for $0\le y<m$ its distribution is $(2\lfloor y\rfloor+1)/(2m)\ge\max(0,(y-1)/m)$. Coupling the cumulative probabilities gives $x\le\min(1,U+2/b)$. Thus the full-cell bound is $bf(u)+23$, where
\[
 f(u)=\int_0^1 H(x,u)dx=h(u)(h(u)+u)+\int_{h(u)}^1(x+h^{-1}(x))dx.
\]
On the linear pieces $f'(u)=h(u)(1+h'(u))$. Hence $f$ is continuous, increasing and $13/5$-Lipschitz, below $2$ before $t_1$ and equal to $1+u$ thereafter. There are at most four incomplete cells, at zero and the two interval ends. Their probability is at most $4(2b+2)/g$. Before fill the pointwise count is at most $3b$ and after fill the whole-cell bound holds pointwise. The excess is at most $24b(b+1)/g<3000$, since $a^2/g<121$, $b\le a+2$ and $g>10^{12}$.

The ordinary ordinal satisfies $J\le |X|/b+2$. Thus $bf(J/b)\le bf(|X|/a^2)+26/5$. Also $\mathbb E f(|X|/a^2)\le2+\mathbb E|X|/a^2<3$ from the RMS bound. Changing the exterior $b$ to $a$ costs at most six steps and replacing $X$ by the centered sum $S$ costs less than one since $|S-X|\le3/2$. The complete comparison overhead is below 4096. 

Put $Y=S/\sigma_S$ as above and let $G$ be standard normal. The established characteristic-function bound through frequency $10^6$ and the trivial bound beyond it give
\[
 \frac{2}{\pi}\int_0^\infty
    \frac{|\phi_Y(t)-e^{-t^2/2}|}{t^2} dt
 <\frac1{300000}+2^{-40}+\frac2{10^6}<\frac1{150000}.
\]
In particular, for every $v\ge0$ the expectations of $(|Y|-v)_+$ and $(|G|-v)_+$ differ by less than $1/150000$: use
$(|y|-v)_+=(|y-v|+|y+v|)/2-v$ and the absolute-value integral above, in which the average of the shifts multiplies the characteristic function by $\cos(tv)$. Monotonicity gives $f(|S|/a^2)\le f(|Y|/A_*)$. To compare this last expectation to the normal one, write $f(u)=f(0)+\int_0^{t_1}(u-v)_+ d\mu(v)$, including any atoms at the endpoints. Here $d\mu$ is the measure of increments of $f'$. This identity follows by integrating the derivative, which starts at zero. Its derivative grows on the two pieces and jumps upward at $t_0$ to reach $1+r_2$ just before $t_1$, where it drops to one. The total variation of $\mu$ is $1+2r_2=17/5$. Therefore
\[
 \left|\mathbb E f(|Y|/A_*)-\mathbb E f(|G|/A_*)\right|
 <\frac{17/5}{150000 A_*}.
\]

It remains to bound the normal expression at the two rational cutoffs $R_0=A_*t_0=248/625$ and $R_1=A_*t_1=4247/3750$. Let $F(v)=\Pr(|G|\le v)$ and $\varphi$ be the normal density. Direct integration of $f'$ gives
\[
 f(x/A_*)=
 \begin{cases}
 (36943/37500)+(171/200)(x/A_*)^2,& 0\le x\le R_0,\\
 (188459/187500)-(132/775)x+(825/961)x^2,&R_0\le x\le R_1,\\
 1+x/A_*,&x\ge R_1.
 \end{cases}
\]
In computing $f(0)$, the integral of $h^{-1}$ equals $r_1t_0^2/2+(1-h_0)t_0+(1-h_0)^2/(2r_2)$. For the normal integrals use
$\mathbb E[|G|\mathbf1_{|G|\le v}]=2(\varphi(0)-\varphi(v))$ and
$\mathbb E[G^2\mathbf1_{|G|\le v}]=F(v)-2v\varphi(v)$, by $\varphi'=-x\varphi$ and integration by parts. Substituting in the three pieces gives
\[
 \mathbb E f(|G|/A_*)=1
  -\frac{1249251}{3875000}F(R_0)
  +\frac{155609099}{180187500}F(R_1)
  -\frac{78}{775}\varphi(R_0)+\frac{7}{775}\varphi(R_1).
\]
Use $398940/10^6<1/\sqrt{2\pi}<398943/10^6$ by the earlier lower bound and $\pi<314160/100000$. The upper bound on $\pi$ follows from the same Machin identity, using the alternating sums through the positive ninth-power term for the first arctangent and the negative cubic term as a lower bound for the subtracted arctangent. Squaring the two normalization inequalities with the respective rational bounds on $\pi$ verifies them.

At $v=R_0,R_1$ use $z=v^2/2$. In $F(v)$ the alternating terms are $z^j/(j!(2j+1))$ times $2v\varphi(0)$, and in $\varphi(v)$ they are $z^j/j!$ times $\varphi(0)$. Use degree 7 below and degree 6 above. C7 and P1 verify the exact polynomial inequalities. The checked outward endpoints in order are 308483285, 742591559, 368737832 and 210086265 in units of $10^{-9}$, lower, upper, lower and upper. Substitute by coefficient sign, multiply by $1113553/10^6>\sqrt{A_*}$ and add $(1113553/10^6)(17/5)/(150000A_*)$. This gives 201538100904441026245877/120125000000000000000000, below $83887/50000$. Thus the ordinary anchor needs at most $(83887/50000)\sqrt{\sigma^+}+4096$ expected candidates.

The extra giant matches improve the ordinary count. For positive odd $d$ and $j\ge1$, use the distinct samples $db-j$ and $-d(b+1)-j$ from the two opposite-sign pairs described for the increments. Both are at distance at least $b-j$ from every ordinary giant center. For the positive savings region below $j<b/3$, so this required baby ordinal lies on the second segment with time $(5/6)(b-j)/b+2/25$. Any ordinary hit therefore requires at least $(11/6)(b-j)+(2/25)b-3$ primary operations, counting the earlier giants.

The paired entries are present by giant ordinal $2(d+j)$, so put $u=2(d+j)/b$. In the positive savings region $u<t_1$, before the baby table fills. Its primary count is at most $b(u+h(u))+6$. On these two segments $h(u)=(6/5)u-\min((3/10)u,12/125)$. Define $A'=287/150$, $C'=22/5$, $R'=11/6$, and
\[
 f_*(v,w)=(A'-C'v-R'w+\min((3/5)v,12/125))_+ .
\]
The saved count at each sample is at least $(b f_*((d+j)/b,j/b)-9)_+$. Indeed the support obeys $v\le (A'+12/125)/C'=137/300$, so $u=2v\le t_1$ with strict inequality when the bound is positive. Also $w\le v$ and $f_*(v,w)>0$ imply $w<(A'+12/125)/(C'+R')=137/425<1/3$. In the retained legal range both giant lists are available at these times. The two samples satisfy $|x|\le db+b$. Each adjacent $K$ integer has $|z|\le (63/50)(d/b)+1/100$, since $b^2/\sigma^+<1241/1000$, $2b+g+3<\sigma^+/60$ and $s_K>(99/50)\sigma^+$. For each sample the two adjacent preimages have aggregate probability after averaging over the diamond at least $\ell(d/b)/\sigma^+$ where
\[
 \ell(t)=(199/500)(1-\tfrac12((63/50)t+1/100)^2)-1/10000 .
\]
Here $s_K<2\sigma^+$, and $\ell$ is positive, below $2/5$, and $3/10$-Lipschitz on $0\le t\le137/300+2/b$.

On an area-two rectangle $[d-1,d+1)\times[j-1,j)$ put $v=(x+y)/b$, $w=y/b$. The discrete saving is at least $(bf_*(v,w)-22)_+$ because the two argument slopes in $x,y$ have magnitude at most $C'$ and $C'+R'$ and $2C'+R'+9<22$. The probability factor is at least $\ell(v-w)-3/(10b)$. Their product is at least $bf_*(v,w)\ell(v-w)-10$, since $f_*\le A'<2$ and $22\ell+3f_*/10<10$. This also holds when the discrete saving is zero. Each area-two rectangle represents two distinct targets. Integrating over $0\le w\le v\le137/300$, of area below $1/2$, gives expected savings at least $b^3(I_\ell-5/b)/\sigma^+$.

For the exact integral $I_\ell$, let $A''=A'+12/125$ and let $c_2$ be the quadratic coefficient of $\ell$. The successive $v$ intervals have endpoints $0,4/25,137/425,137/300$. On them set $(F,L)$ to $(A'-(19/5)v,v)$, $(A''-C'v,v)$, and $(A''-C'v,(A''-C'v)/R')$. Integrating $(F-R'w)\ell(v-w)$ over $0\le w\le L$ gives
\[
 F(\ell(v)L-\ell'(v)L^2/2+c_2 L^3/3)
 -R'(\ell(v)L^2/2-\ell'(v)L^3/3+c_2 L^4/4).
\]
To display the three evaluations, write $v=x+(y-x)t$ on each interval $[x,y]$. Expand the preceding inner integral including its derivative factor $y-x$ as $\sum_{j=0}^4 a_jt^j/M$. The coefficients of $\ell$ in order are $(3978801/10000000,-12537/2500000,-789831/2500000)$. Substitution of the three $(F,L)$ pairs gives the following rows. The last column is $60a_0+30a_1+20a_2+15a_3+12a_4$, so the outer integral is that column divided by $60M$.

| interval | $M$ | $(a_0,a_1,a_2,a_3,a_4)$ | numerator |
| --- | ---: | --- | ---: |
| $[0,4/25]$ | 61035156250000 | $(0,1189495715625,-470366324250,-7617369760,2870070336)$ | 26197725281382 |
| $[4/25,137/425]$ | 2773158203125000000000 | $(32935580499415387992,8335252725948863946,-25365187734180401349,247401944587620900,160042626464934906)$ | 1724520197746174703292 |
| $[137/425,137/300]$ | 5324463750000000000000 | $(25911806823494349868,-53894016469505920004,28670460047724522445,693902019091315650,-1382152420804267959)$ | 505119817515692360102 |

After division the three contributions are $4366287546897/610351562500000$, $143710016478847891941/13865791015625000000000$, and $252559908757846180051/159733912500000000000000$. Their sum is $I_\ell=10743306770856079/562500000000000000$. Since $b\ge a>2^{24}$, the saving is at least $(31/25)a(I_\ell-5/2^{24})$, and its coefficient exceeds $59/2500$ by $1190208631369824901/14400000000000000000000$. With $a>(111/100)\sqrt{\sigma^+}$, the anchor count is at most $(206443/125000)\sqrt{\sigma^+}+4096$ in expectation.

### Six-product candidate streams

In multiplicative notation let a stream consist of $X_j=X_0Z^j$ for a fixed stride $Z\ne1$. Form $C(T)=\prod_{r=0}^{11}(T-Z^{p^r})$, with $p$ the BN254 base prime. Its coefficients are in $\mathbb F_p$. Inversion permutes the roots because $p^6\equiv-1\bmod q$, so $C$ is reciprocal with leading and constant coefficients one. Both $Z$ and $Z^{-1}$ satisfy $C$, so the traces $X_j+X_j^{-1}$ satisfy its recurrence. In the fixed native power basis below, project a trace with coordinates $t_i$ to $\sum_{i=0}^{11}t_i a^i$ for uniform 104-bit $a$. The scalar recurrence is
\[
 s_{j+12}=-s_j-c_6s_{j+6}-\sum_{i=1}^5c_i(s_{j+i}+s_{j+12-i}).
\]
It uses exactly six products per step. Retain each stream's twelve terms while other streams advance. In additive notation the strides are $P,-2bP,(2b+2)P$ for the concurrent traversals and $P,\pm(2b-1)P$ for fixed width. All stride coefficients are nonzero modulo $q$ from the bounded widths and $P\ne0$.

Retain all indices in each scalar bucket. For each baby–giant projected match test both bounded answers $c\pm i$ by actual exponentiation. When appending a giant before the baby table fills, test $(c+c')/2$ for each earlier distinct-center giant in its bucket, when the midpoint is integral and bounded. Equal traces are equivalent to equality up to inversion because each group element and its inverse are the roots of the quadratic with that trace and constant one. Two equal group elements from different centers would contradict their span below $q$. Thus a true trace match at distinct centers represents inversion and yields the midpoint. A false collision cannot change the returned answer. Interleave the adaptive traversal between individual comparison attempts.

The generic-group experiment uses the same signed schedule with exact inversion-class names and generic scalar-multiplication checks. It returns the same unique bounded output. The 104-bit seed and masked 104-bit message occupy 13 bytes each, and the native target element occupies 384. Fix the witness and the unshifted search draws. For each of at most sixteen possible traversal choices, list the comparisons in its uninterrupted schedule with branch tests removed. For an increment use the true anchor log, determined by the fixed draws and the tags. Baby and giant offsets then depend only on these draws, the public schedule and the chosen tags. Confirmed log values are unique and false projection matches cannot change the schedule. Adaptive termination only discards comparisons from this list. Thus at a listed comparison the two traces are the traces of fixed powers $P^i,P^j$ of a single base $P$; only $P$ and the projection parameter may depend on the seed.

For each fixed seed $a$ and fixed coins other than $y$ (with the search draws held fixed), the exponent of that choice's base is $y(v)A$, where $v_0=1$ and $A$ is the value of the scalar form-weight sum without $y(v)$. If $A=0$ that choice contributes no false pair, since its base is zero and the ordinary branch requires a nonzero base. If $A\ne0$, $y(v)A$ is uniform on $\mathbb F_q$ before branch tests because $y_0$ is uniform independent of all these coins. Removing the tests can only increase the count. Consequently the joint probability of examining this pair and having unequal traces with equal projected values is bounded by averaging over an independent uniform seed $a$ and a uniform hypothetical $P\in\mathbb G_T$: for each $a$ the conditional probability is bounded by the uniform-$P$ probability, even after averaging the other coins or allowing $A=0$. This is a domination of the joint law needed for the bound, including the seed-dependent matrix. For each fixed hypothetical $P$, the two unequal trace vectors give a nonzero polynomial in $a$ of degree at most eleven, with at most eleven of the $2^{104}$ possible roots. Reversing the finite averages bounds the probability by $11/2^{104}$. The complete baby and giant lists have at most $b+2$ and $2B/b+5$ entries, giving at most $16B$ ordinary pairs. The concurrent giant comparisons stop before the baby table completes, giving at most $(b+2)^2<4B$ additional pairs since the concurrent giant ordinal is at most $b+2$ before fill. Use $20B$ per choice. Thus the expected false-pair count is at most $16\cdot20B\cdot11/2^{104}<1/4$ by the C7 range guard. Each pair is processed only once.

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

Outside multiples, streams and accumulations, use one product for each of the three center, two in-line and one final subtractions, after inversion. Each finalized sum may use one extra product when starting from the identity or applying its sign. There are at most eight base, four full and two fallback sums. This is $3+2+1+14<400$. Negate signed source inputs before Miller evaluation. The additional accumulator reserve is one product per included pairing, at most 1100. Shared final exponentiation is charged by the protected pairing tariff.

Use at most one map per pairing output, two per finalized sum for conversion around final exponentiation, and one each for the ciphertext target and the returned key. Charge one inverse map per signed multiple, six more for the subtractions, six for opposite strides, three stored adaptive inverses, and one for the fallback. Each adaptive stage reuses a stored inverse. Stream maps were charged above. Thus $1100+28+2+20+6+6+3+1=1166<1300$ in expectation. Remaining table and equality operations consume no field products. The scalar denominators use their separate ledger. The resulting reserve is
\[
 300000+300(20\cdot508+400+1100)+144\cdot1300=3985200.
\]

The primary total is at most $(206443/125000)\sqrt{\sigma^+}+(47/18+1/5000000)\sqrt{g/2}+4353$: the fixed contributions are 4096 for the anchor, 128 per ordinary increment and one for the rare later triple. The first-triple increments use the signed giant comparisons; later increments use the fixed-width rule. Adaptive termination can only decrease these counts.

The direct fallback adds below one expected product by its probability and the displayed pointwise bound. The adaptive traversal consumes at most one ordinary field operation or table action before primary traversal and after each million primary scheduling units, counting a candidate or verified comparison attempt as one unit. Charge up to two full target products per such action, including initialization effects that are also covered by the fixed allowance. The additional actions due to verified comparisons contribute less than 10000 products because their expected number is below four. The portion proportional to primary candidate work has relative charge at most $600/(6\cdot10^6)=1/10000$. Including the prior additive candidate allowance 4353, the total fixed charge is bounded by $800000$ six-product units, as $6(800000-(10001/10000)4353)>3995201$. No change to the protected six-product tariff is needed, since the changed primary progression explicitly uses exactly six products per update. Actual searches use integer index checks and exact exponentiation to verify any projected match.

## Amendment n

Use $n=kd_R+\mathrm{form\_pad}=3296$, $d_R=1$, $k=3293$, $\mathrm{form\_pad}=3$. Slot zero is $v_0$. For the other fixed rows put $P=396919$.

We verify primality by multiplicative order. The integer $22051-1=2\cdot3^2\cdot5^2\cdot7^2$. The full power of 3 is one modulo 22051 and the complementary powers at $2,3,5,7$ are $22050,20486,14316,15933$. Thus its order is 22050 in the unit group, forcing 22051 prime. Similarly $396919-1=2\cdot3^2\cdot22051$. The full power of 6 is one and the complementary powers at $2,3,22051$ are $396918,72599,6032$. This proves $P=396919$ prime, with $P>N_\star$.

Take $a$ primitive in $\mathbb F_P^\times$ and $\theta^6=a$. Any root has order $o$ with $o/\gcd(o,6)=P-1$. Since $6\mid P-1$ this forces $o=6(P-1)$. A field of degree $d$ containing it must have $6\mid (P^d-1)/(P-1)$, so $6\mid d$ by $P\equiv1\pmod6$. Thus $X^6-a$ is irreducible. Write $M=P^6-1$, and choose a primitive $\gamma$ in this extension. For each index $1\le i\le N_\star$ take the centered residue $t_i$ satisfying $\gamma^{t_i}=\theta+i$. Write $J_i=1+64t_i=H^{(1)}_i+2^{59}H^{(2)}_i$ using a centered low digit. Both digits have magnitude at most $2^{58}$ since $32M+1<2^{117}$. The fixed rows have zero homogeneous coefficient.

For public table preparation the exact product for $M$ has pairwise coprime factors $5,13,16,27,31,49,79,1471,1993,9923,22051,25657,70507$. For each $m$ in this list tabulate $(\gamma^{M/m})^j$ for $0\le j<m$. Reading the index of $(\theta+i)^{M/m}$ gives $t_i\bmod m$, and CRT yields the centered residue. This uses a fixed number of logarithmic-length field powers per input index, after building finite tables of the stated sizes. Primitive choices can be fixed in public initialization by sampling uniformly from nonzero field elements and testing the full-order criterion $x^{J/p}\ne1$ for every prime $p\mid J$, where $J=P-1$ or $M$. Trial division of the listed coprime factors (or of $P-1$) finds these divisors. Cyclicity gives success probability $\prod_{p\mid J}(1-1/p)>0$, a fixed constant in this branch. The tested public choices and tables precede the encryption coins and seed. The table preparation fits the finite $O(D\log D)$ setup bound. 

Slots 3 through 3295 contain $M_0v_0+A\hat v$ in scalar order. Each kernel vector has $v_0=0$, vanishes on both fixed rows, and has $A\hat v=0$. The independent $M_0$ makes the 3293 matrix slots uniform for each tagged witness with fixed first three slots. Encryption charges the four fixed-row products per input coordinate and decryption combines the selected known row entries by additions.

## Amendment msis_bound

Set $\mathrm{msis\_bound}=\mathrm{beta\_sis}=B_{\rm E}$. For $v\ne0$, an infinity-short multiple is an integer $x\equiv a v\bmod q$, $a\ne0$, with $0<\|x\|_\infty\le\beta$. For the amended Euclidean problem, a short multiple instead means such a congruence with $0<\|x\|_2\le B_{\rm E}$.

Precisely, for every heavy stack, (a) its rank is at most three, (b) every nonzero kernel vector in its row space has an infinity-short multiple, and (c) every infinity-short multiple of any kernel vector packs to an infinity-SIS solution at $\beta$ in the stipulated coefficient ring. The shifted sampler in Bsearch proves (a) with rank at most two. For (b), a linear combination of stack rows is constant on every joint fiber, so $\operatorname{gp}(v^\top)\ge\operatorname{gp}(W)>\theta$. The kernel has $v_0=0$ and annihilates the shift. Thus its scalar law is that of the independent box and I6 applies. For (c), the identity in C7 and coordinate packing in ell give $A\hat x=0\bmod q$ and $0<\|\hat x\|_\infty=\|x\|_\infty\le\beta$.

The Euclidean rank bound is the same. The lift below deterministically gives a short multiple for every heavy-stack kernel line, and every Euclidean-short kernel multiple packs at $B_E$ by the kernel identity and msis_norm isometry.

### Joint fibers

For a matrix of forms on the independent box with maximal fiber probability $p>\theta$, remove zero columns. The prefix maxima $p_i$ decrease by conditioning and start at $1/g$ with lattice $\mathbb Z$. Given the current integral regular basis $B$, express each prefix row as $Bc_j$ modulo $q$ and append its next coefficient to obtain $c_j'$. In the densest longer joint fiber trim by $B$, losing at most $e$. The trimmed set has mass above $\mu$ and all $c_j'$ are constant on its features $(B^\top r,r_{i+1})$. A nonzero last coefficient places these features in an index-$q$ coset, excluding full affine dimension by the I6 projected count $\Lambda_d\Gamma_d<q\mu$. The difference minors satisfy the same I6 bounds, which use the basis and the box only. Lifting each annihilator $c_j'$ by the small-minor argument gives integer normals reducing to every joint row. Their full normal has rank at most three by $g^{-4}<\mu$. I3 regularization loses at most another $2e$ while containing this row space. This induction gives the claimed regular lattice at density at least $p-3e$. Restore zero columns by zero coordinates.

### Mass times Euclidean covolume

Write $c(\Lambda)=\sqrt{\det(B^\top B)}$ for basis $B$. General regular rank-two outputs satisfy $mc(\Lambda)\le C_{2,\rm all}/g^2$. For a heavy-stack kernel vector the smaller bound is obtained either directly or by the fixed-form intersection below.

Choose a largest minor of $B$ on $J$ and order these rows first. Set $h=|\det B_J|$ and $P=BB_J^{-1}$, so each entry of $P$ has absolute value at most one. For a prefix length $j\ge d$, write $G_j=P_{[j]}^\top P_{[j]}\succeq I_d$. The inequality follows because the rows on $J$ are unit axes. Let $\Lambda_j$ be the saturation of the prefix and $h_j$ its height. Its covolume is $h_j\sqrt{\det G_j}$. Indeed $B_{[j]}=YC$ with $Y$ a basis of $\Lambda_j$, and $|\det C|=h/h_j$ by the prefix proof of I3. Gram determinants then give the formula. The prefix image $B_{[j]}^\top\mathbb Z^j$ has index $h/h_j$ in $\mathbb Z^d$ by the same proof.

Fix the target of a densest fiber of $B^\top r$. Assume that all nontrivial step orders $s_i$ on the suffix after $j$ are below $g$. Their product is $h/h_j$. Put $S=\sum_i s_i$ over these nontrivial steps. Pad each corresponding box coordinate to width $g_i=s_i\lceil g/s_i\rceil$, keeping its left endpoint $2$. The probability of a subset of the original box is at most its probability under the padded law times $A_{\rm box}=\prod_i g_i/g\le\exp(S/g)$, since every original atom changes by the same reciprocal factor. Write the padded variable as $2+s_i V_i+U_i$, with independent uniforms over the $g_i/s_i$ block indices and residues $0,\ldots,s_i-1$.

Condition on the $V_i$ and the untouched suffix coordinates. There is at most one choice of the $U_i$ giving the fixed target's residue modulo the prefix image. Solve in reverse order of the adjoining steps. At each step the newly adjoined row has order $s_i$ in its quotient, so the residue of its multiplier is unique, and subtracting the selected row multiple reduces the equation to the previous image. This costs a probability factor $h_j/h$ when such a choice exists. After it is fixed, the prefix value is determined, and its probability is at most the maximum prefix fiber mass $m_j$.

For $j>d$ use the actual prefix trim by the prior regular container in I3, losing at most $e$. Bound the radius of its normalized feature values in the $G_j^{-1}$ metric by $R_j\ge g/2$, as done in each application below. For $j=d$ use the entire exact pivot box of side $g-1$, with $G_j=I_d$ and zero trimming loss. Every suffix row has norm at most $\sqrt d$ in this metric by $G_j\succeq I_d$ and the bound on its entries.

In a padded suffix coordinate replace its residue $U_i$ by $(s_i-1)/2+J_i$, where $J_i$ is independent continuous uniform on $[-s_i/2,s_i/2]$. For other suffix coordinates add independent width-one continuous jitter. The smoothed variables are independent continuous uniforms of widths $g_i$ or $g$, because their consecutive component intervals meet only at endpoints. The displacement in a padded coordinate is at most $s_i-1/2$; each other displacement is at most $1/2$. When $j>d$ the normalized suffix rows have length at most $\sqrt d$ in the $G_j^{-1}$ metric. When $j=d$, $G_j=I_d$ and their maximum coordinates are all at most one. Hence the compatible coarse values put the smoothed suffix in a fixed translated cube of shape $G_j^{1/2}[-w/2,w/2]^d$ for every jitter choice, where
\[
 w=\begin{cases}
 g+2S+N_\star, & j=d,\\
 2R_j+\sqrt d(2S+N_\star), & j>d .
 \end{cases}
\]
The second cube contains the enlarged prefix metric ball after applying $G_j^{-1/2}$. Both values satisfy $w\ge g$.

We use the following cube-section bound of Keith Ball, *Volumes of sections of cubes and related problems*, Lecture Notes in Mathematics 1376 (1989), p. 252 and section 3. For the centered unit cube $Q_n$ the stated bound is “if $H$ is a $k$-codimensional subspace of $\mathbb R^n$, then” $|H\cap Q_n|\le 2^{k/2}$. [Ball's original chapter](https://link.springer.com/chapter/10.1007/BFb0090058).

Let $A$ have full row rank $d$ and let $X$ be independent unit uniform coordinates. Whiten by writing $B=(AA^\top)^{-1/2}A$ so that $BB^\top=I_d$. For $B$, the density of $BX$ at $y$ is the section volume of the unit cube along the affine fiber, by orthogonal coordinates and Fubini. In the kernel coordinates the translated sections at $y$ and $-y$ are negatives of one another. Their midpoint Minkowski sum lies in the central section by convexity, and Brunn–Minkowski bounds its volume below by their common volume. Therefore the central bound controls every affine fiber. In zero-dimensional fibers the density for the whitened map is at most one by its orthogonal change of variables. Unwhitening multiplies the density by $1/\sqrt{\det(AA^\top)}$, proving the bound $2^{d/2}/\sqrt{\det(AA^\top)}$ used here.

The probability of the smoothed suffix lying in that translated cube is at most the peak density of its convolution with an independent centered cube of the same shape times $w^d\sqrt{\det G_j}$. Convolution with the constant cube density gives the identity. For each $\delta>0$ enlarge the side by $\delta$, then choose a center arbitrarily close to the required center where the density bound holds, so the enlarged cube contains the original closed cube. Pass to $\delta\downarrow0$ to include boundary values. The linear map from the independent unit-width uniforms to the sum has Gram matrix at least $g^2G_{\rm full}$ in positive semidefinite order, since the added cube supplies $w^2G_j\succeq g^2G_j$ and the suffix widths are at least $g$. Thus it is at least $g^{2d}\det G_{\rm full}$, by conjugating with the inverse square root of the smaller positive matrix. Hence the probability is at most $2^{d/2}(w/g)^d\sqrt{\det G_j/\det G_{\rm full}}$. The compatible coarse probability is at most this, since compatible choices give membership for every jitter. Multiply by the conditional factor $m_j h_j/h$ and the padding factor $A_{\rm box}$, then by the final covolume, to obtain
\[
 (m-e')c(\Lambda)\le A_{\rm box}\,2^{d/2}(w/g)^d\,m_j c(\Lambda_j),
 \qquad e'=e\text{ if trimmed and }e'=0\text{ otherwise}.
\]

For rank three take $j=d=3$. The step orders are below $g$ since their product is $h\le H_3\le g/16777216$. Also $S\le h$, since the sum of integers at least two is at most their product for two or more, by induction, and the other cases hold directly. The multiplier is bounded by
\[
 \frac{16777216}{16777215}(707107/250000)(1+3/16777216)^3<2828431/1000000 .
\]
Also $\exp(x)\le 1/(1-x)$ for $0\le x<1$ follows term by term, and $N_\star/g\le1/16777216$. The initial product of mass and covolume is $g^{-3}$.

### Dense rank-three normals and the fixed form

At normalized mass at least $m_0=1/39+2^{-30}$, $h\le38$: a suffix order at least 39 or a first crossing list of at most six smaller orders gives mass at most $\max(1/39+1/g,(1+38/g)^6/39)<m_0$. The rectangle bound gives $m'cg^3<2.829$, so $c<111$. All $h\le38$ divide $5342931457063200$ and hence $g$. Eligible residual patterns occupy fraction $1/h$ by quotient surjectivity. Choose one with conditional extension at least $m_0h$. Width-$h$ jitter and recentering give independent width-$g$ inputs, each pivot equation constraining their sum to width $w=g+2hN_\star$. Convolve the reflected interval and apply the scalar density bound, giving $(m_0h)^2(g^2\sum p_{ij}^2+w^2)\le2w^2$. Thus $\sum_i(hp_{ij})^2<3042$ and support at most $3(3041+1)=9126$.

For a rank-three integer lattice of covolume $c$ and shortest length $\lambda$, start with a basis and its negative sum, so any three of $u_0,\ldots,u_3$ form a basis. If $u_i^\top u_j>0$, negate $u_i$, leave $u_j$ and add the old $u_i$ to the other two. The sum remains zero and the triple omitting $j$ changes unimodularly, so all triples remain bases. The sum of squared lengths decreases by $2u_i^\top u_j\ge2$. At termination put $p_{ij}=-u_i^\top u_j/\lambda^2\ge0$. Each nontrivial cut has weight $\|\sum_{i\in I}u_i\|^2/\lambda^2\ge1$.

The Gram determinant $c^2/\lambda^6$ is the spanning-tree weight sum. The Gram is the graph Laplacian with one row and column deleted. Cauchy–Binet on the weighted incidence matrix gives zero minors away from trees and squared minors one on trees, by successive leaf removal. The log determinant is concave on lines because its second derivative is $-\operatorname{tr}[(M^{-1/2}M'M^{-1/2})^2]$. At a nonvertex, move along a direction preserving the tight equalities. Mixed signs give two finite endpoints by nonnegativity, with some endpoint no larger by concavity. For one sign choose decreasing weights, decreasing the positive definite Gram in semidefinite order. The first new tight equality is independent. This reduces to vertices.

The positive support is connected. For three edges it is a unit tree by its bridge cuts. Four edges form a cycle or triangle plus bridge. In the cycle or triangle, every pair of cyclic edge weights sums to at least one. All other constraints duplicate or weaken these plus the bridge lower bound one. At a positive vertex the cyclic weights are all $1/2$: a weight below $1/2$ can move with tight neighbors inversely, and any weight above $1/2$ with no smaller weights can move freely. Their tree sums are $1/2$ for the cycle and $3/4$ for the triangle plus bridge.

With five edges and missing $cd$, put $z=p_{ab}>0$. The partition $ab|cd$ is slack by the two singleton cuts of $c,d$. At least five tight cuts are needed. If only one of $c,d$ is tight, both singleton cuts at $a,b$ must be tight, but their sum is $2z$ plus the singleton sum at $c,d$, strictly above two. If both $c,d$ are tight, the other four constraints are $z\ge|p_{ac}+p_{ad}-1|$ and $z\ge|p_{ac}-p_{ad}|$, each two inequalities. At most two can be tight as $z>0$. If neither is tight there are at most four tight cuts. Six edges need six tight cuts. The sum of singleton cuts equals the sum of pair cuts by double counting. Three tight singles and all three pairs force the remaining single to vanish. Four tight singles and two pairs force two incident edge weights $1/2$ at every vertex by subtracting twice each within-part edge from the sum of its two endpoint degrees. The remaining edges would vanish. Hence $c^2\ge\lambda^6/2$.

At normalized mass at least $.08$ the sharp Hermite bound and $c<2.829/.08<\sqrt{14^3/2}$ give a shortest normal $b$ of squared norm and thus absolute coefficient sum at most thirteen. Otherwise the selected special equation below has normal $b$ with nonzero coefficient sum of magnitude below 64, or $\|b\|_1\le13$.

If both rows annihilate $b$, then $\sum_i b_iJ_i=0$. Reduction modulo 64 gives $\sum b_i=0$, so the two signed multisets each have at most six entries. Division by 64 gives $\sum_i b_it_i=0$. Exponentiating yields equality of their products of $\theta+i$ in the extension field. The monic polynomials $\prod(X+i)$ from the two lists have equal degree at most six, so their difference has degree at most five. Its zero at $\theta$ forces the difference to vanish by irreducibility. Distinct indices give distinct factors, contradicting $b\ne0$.

At least one row $H$ restricts nontrivially. Its gcd $a$ on a pivot Hermite basis is at most $114\cdot9126\cdot2^{58}<q$ since entries of the basis are at most $3h$. The primitive restriction after division by $a$ extends unimodularly. Its integer kernel reduces onto the modular kernel, and is saturated of rank two and covolume $c\|\operatorname{proj}H\|/a$ by projecting the basis extension to the line mapped to $a$. The covolume is below $111\cdot96\cdot2^{58}<3.2\cdot10^{21}\le C_2/(g^2\mu)$. Every form-kernel vector annihilates both rows, so the intersection retains the given modular line for every seed.

### Absolute orders and finite circular comparisons

This cutoff includes rank-one predecessors from I3. In any chain of recursive strict replacements, ranks increase. The call returning a rank-two lattice $\Lambda$ directly has final selected subset $F$ with $F^\perp=\Lambda$, since another strict replacement would have returned rank at least three. Its containing full densest fiber $F_0$ is a $\Lambda$ fiber with $F\subseteq F_0$, so $\Lambda\subseteq F_0^\perp\subseteq F^\perp=\Lambda$. Thus the full fiber used here has exact normal rank two.

For a regular plane of mass $m\ge\mu$, let $y$ have largest absolute suffix order $s$ in the pivot quotient $G$. Without suffix variables $mcg^2=1$. For $s\ge g$, adjoining $y$ costs $1/g$. If the product of the remaining adjoining orders is at least three, keep one order at least three or two orders at least two. The normalized mass is at most $\max(1/3+1/g,(1/2+1/g)^2)<166667/500000$. Hence $|G|=\eta s$ with $\eta\le2$. Smaller orders use the padded-box argument below.

Put $T_0=315501/100000$ and suppose $a=s/g\ge T_0$. After fixing suffix inputs except $x_i,y$, pivot uniqueness gives a section with at least $mg^4$ successful pairs by averaging over the other suffixes. These pairs lie in one coset of $\ker[(x,y)\mapsto xu_i+yu_y]$, of index $I\ge s$. At most $(\sqrt g/8+1)^2<mg^4$ cells of side $8\sqrt g$ cover the square, so two successes share a cell. A shortest lattice vector has sup norm $d\le8\sqrt g$ and is primitive. Extend it to a basis $v,w$. Orient its longer component horizontally as $v=(d,e)$. In the affine coset the transverse ordinate $y-ex/d$ advances by $\det(v,w)/d$ per $w$ step and is unchanged by $v$. Thus the transverse values are spaced by $I/d$ over a range of length at most $2g$. On one chord the points advance horizontally by $d$, so a projected length $\ell$ contains at most $\ell/d+1$ points. At any horizontal position the half-open vertical interval of width $g$ meets at most $\lceil gd/s\rceil$ chords. Integrating gives total projected length at most $g\lceil gd/s\rceil$. There are at most $2gd/s+1$ chords, with normalized endpoint allowance at most $16/(T_0\sqrt g)+1/g<2^{-24}$ by $g\ge2^{64}$. The normalized count is therefore at most $\lceil d/a\rceil/d+2^{-24}$. Use $\rho=166667/500000$ and $t=631/200<T_0$. For any positive integer $d\ge62$, $\lceil d/t\rceil/d\le 200/631+1/62=13031/39122<\rho$. For $d\le61$ write $k=\lceil d/t\rceil\le20$. Since $3k-1\le k/\rho<3k$, the test $\lceil d/t\rceil/d\ge\rho$ takes exactly the integers
\[
 \lfloor(k-1)t\rfloor+1\le d\le\min(\lfloor kt\rfloor,3k-1,61).
\]
For $k=1,\ldots,13$ the ranges in order are $1$–$2$, $4$–$5$, $7$–$8$, $10$–$11$, $13$–$14$, $16$–$17$, $19$–$20$, $23$, $26$, $29$, $32$, $35$, $38$. For $14\le k\le20$, $\lfloor(k-1)t\rfloor+1=3k>3k-1$. Denote the allowed set excluding $1,2$ by $\mathcal D$. The shorter ratio bound plus the endpoint allowance $<2^{-24}$ excludes every other lattice direction since $mg^3\ge\alpha_*$.

In the original axes $d_x\ne0$ since $u_y$ has order $s>38$. Set $\lambda_i=-d_y/d_x$. In the quotient of $G\oplus((1/5342931457063200)\mathbb Z/s\mathbb Z)$ by $(u_y,-1)$ both summands inject with common integer residue subgroup, because the identified elements each have order $s$. The differences $v_i=u_i-\lambda_i$ have order $d_i$ dividing $|d_x|$, hence dividing 5342931457063200. Let $V$ be the subgroup they generate, $\nu_0=|V|$ and $r=|V\cap((1/5342931457063200)\mathbb Z/s\mathbb Z)|$, Hence $r\mid\nu_0$. The lcm kills $V$, so $r$ divides it by cyclicity. For a fixed target class $t$ from the original fiber, the congruence is $z+\sum_i v_i x_i=t$ in the enlarged group. A given real $z$ requires the single phase $t-z\in V$. If two values of $z$ are attainable their difference belongs to $V$ and to the embedded circle group, whose intersection has order $r$. Conversely the allowed phase and real-lift pairs can be bounded by using the entire corresponding center grid, including unattained positions. The real lift values $z=y+\sum\lambda_i x_i$ are in a coset of $(s/r)\mathbb Z$. Also $a_i=\nu_0\lambda_i$ is integral from the common integer residue subgroup.

Translate to $[0,g-1]$. Since $d_i\mid g$, the residues are uniform; after centered width-$d_i$ jitter and subtracting the residue class midpoint, every smoothed coordinate divided by $g$ is an independent unit uniform of the same law in every pattern. The scaled weighted sum $S$ uses integer widths $|a_i|$. Each phase has probability $1/\nu_0$ by surjectivity of the residue-sum map onto $V$. In that phase a successful lift forces $S$ in a window of width $\nu_0 L$, where $L=1+2888N_\star/g\le1+2^{-29}$ covers the midpoint and jitter error at most $1444N_\star/g$. Center $I_z$ at $\nu_0(z-(1+\sum\lambda_i)(g-1)/2)/g$. Use half-open windows by slack. Each lift has mass at most $\Pr[S\in I_z]/\nu_0$. The scaled center spacing is $T=\nu_0 a/r\ge T_0$.

Sum grid-window probabilities under the common law of $S$ with weights $1/\nu_0$. Overlap requires $rL/a\ge1$, hence $r\ge4$ since $a/L>t$. The half-open windows have pointwise multiplicity at most $\lceil r L/a\rceil$, so $\alpha_*\le\lceil r L/a\rceil/\nu_0$. As $r\mid\nu_0$, if $\nu_0\ne r$ this is at most $(1/t+1/4)/2<\rho$, impossible. With $\nu_0=r$ we need $\lceil r/t\rceil/r\ge\rho$, so $r\in\mathcal D$ by the exact range calculation above. For disjoint windows the sum is at most $1/\nu_0$, hence $\nu_0\le2$. A positive width $w$ folds at period $T$ to density at most $\lceil w/T\rceil/w$, and convolution preserves this bound. Integrating over the interval of width $\nu_0L$ in one period and dividing by $\nu_0$ gives $\alpha_*\le L\lceil w/T\rceil/w$. Since $\alpha_*/L>\rho$, every such $w$ is in $\{1,2\}\cup\mathcal D$ by the same range calculation.

Use $x=r$ in overlap and $x=w$ for a wide disjoint summand. Put $k=\lfloor x/t\rfloor$ and $\delta=x-kt$. Fewer than $k$ full periods give normalized mass at most $kL/x<\rho$, since even the excess contributes at most one period. There cannot be more than $k$, since the overlap interval has width $xL$ and period $T\ge T_0$ with $T_0/L>t$, and the disjoint width is $x$. The excess arc is at most $\delta$ in disjoint and also in overlap by $x(L-1)<k(T_0-t)$. Its required capture exceeds $\rho_x=\rho x-k$ by $\alpha_*/L>\rho$.

For width $w>0$, the folded peak on any arc of width $a\le t$ is at most
\[
 W(w,a)=\frac{j a+\min(a,w-jt)}w,\qquad j=\lfloor w/t\rfloor .
\]
These are the baseline and excess at $t$. If $a>t$ the same formula is at least one. For any larger period the same expression with its actual period is continuous and nonincreasing: it decreases while the integer quotient stays fixed, and is equal on both sides of a wrap. The pure phases $x=16,19,29,32,35,38$ allow no positive width since $\delta<\rho_x$, and the disjoint capacity excludes those pure phases. Otherwise the following rows give the widths kept and the disjoint phase cap, found by $(kL+\delta/\nu_0)/x\ge166667/500000$. Give outward thousandths for the maximal unkept width in each of the eight blocks $[1,3],[4,6],[7,9],[10,12],[13,15],[16,18],[19,22],[23,24]$, then the bound for $w\ge25$.

```text
4: 1,2,4,5,7; 2; 282,282,317,308,302,299,296,294,302
5: 1,2,4,5,8; 2; 615,615,626,643,626,615,615,615,659
7: 1,2,4; 2; 230,276,296,261,247,244,242,240,247
8: 1,2,5; 2; 564,634,634,601,582,570,564,564,604
10: 1; 1; 268,268,230,214,194,189,188,187,191
11: 1,2; 2; 512,614,576,559,538,524,514,512,548
13: 1; 1; 190,190,163,152,147,135,133,133,136
14: 1,2; 2; 460,557,518,502,493,478,468,460,493
17: 1; 1; 613,518,460,446,438,433,421,413,438
20: 1; 1; 535,479,405,390,383,378,375,366,382
23: 1; 1; 458,440,360,333,327,323,321,319,327
26: 1; 1; 380,380,316,282,272,269,266,265,272
```

The block index is $j=0,\ldots,7$. Set $D=200x-631k$. At width $w$ the tick is $\lceil5(jD+\min(D,200w-631j))/w\rceil$. For example the unkept width 8 at $x=4$ gives $\lceil5(2\cdot169+169)/8\rceil=317$. The ninth tick uses $\delta(1/t+1/25)$, by the same fold formula. Every displayed tick divided by 1000 is below $\rho_x$. 

In disjoint, swap the wide integral with the query to obtain $(L/x)(k+\Pr[Z+Q\text{ in the arc}])$, where $Z$ is the partner sum and $Q$ is uniform of width $\nu_0L$. For two remaining widths $w,v\ge4$, swapping $w$ similarly bounds arc capture by $\delta(i+W(v,w-it))/w$ for $1\le i\le\lfloor w/t\rfloor$ (the zero-period bound is $\delta/w$). Maximize these outward expressions over $i$, include the zero-period bound, and take the smaller of this and the result swapping $v$. Using the width sets above, the ticks for all unordered pairs in increasing lexicographic order, including repeats, are

```text
4: 300504,282653,283075,293722,274746,277126
5: 656129,617153,607409,641322,617153,607409
7: 245382
8: 587444
```

At $(x,w,v)=(4,4,4)$ the bound is $(169/800)(1+169/400)=300503125/10^9$, giving 300504. All pair ticks are strictly below $10^6\rho_x$.

For a remaining width $w\ge4$, the number of full periods must be $i=\lfloor w/t\rfloor$, since less gives $i\delta/w<\rho_x$. Swapping this width with the arc uniform of width $\delta$ requires capture exceeding $\rho_x w/\delta-i$ in width $w-it$, with the independent width $\delta$ added to the sum. For $w=0$ use threshold $\rho_x$ and interval width $\delta$ with no added width. All remaining widths lie below a period. Each has symmetric decreasing circular density, preserved by convolution with a centered interval: the derivative of its moving integral has the sign of $f(x+b)-f(x-b)$ by circular distance. Centering therefore maximizes capture and reducing the query width from $\nu_0L$ to $\nu_0$ increases it. Additional summands average translates. Taking period $t$ increases noncentral wraps by line unimodality.

For interval width $h$, compute centered capture as $F(h/2)-F(-h/2)+2\sum_{j=1}^{J}[F(jt+h/2)-F(jt-h/2)]$, where $J=\lceil(h+\sum w_i)/(2t)\rceil$. For $m>0$ use $u_i=200000w_i$ and CDF
\[
 \frac{\sum_I(-1)^{|I|}\big[200000 z+\tfrac12\sum_i u_i-\sum_{i\in I}u_i\big]_+^m}{m!\prod_i u_i}.
\]
This is simplex inclusion-exclusion. Omit zero widths, and $F(z)=1_{z\ge0}$ for an empty sum. Repeated widths have factor $\binom{a}{v}(-1)^v$ for selecting $v$ of $a$.

Each row below lists maximal allowed count tuples $(a_i,b_i)$ in increasing unit count, then the completed outward ticks for the minimal excluded tuples. For both widths available these are $(0,b_1+1),(a_i+1,b_{i+1}+1),(a_m+1,0)$ in order. If only units are available use $(a_m+1,0)$. An empty allowed set gives $(0,0)$. This boundary partitions all excluded tuples by coordinatewise dominance. Ticks round $10^6$ times the capture up, prepending width $\delta$ if $w>0$.

```text
4,0: (2,2),(6,1),(11,0); 311388,328587,333261,328776
4,4: (2,0); 422500,537383
4,5: (1,0); 852072,950691
4,7: (0,0); 345000,605319
5,0: (2,2),(7,1),(11,0); 645292,661454,656471,663598
5,4: (1,0); 390244,435412
5,5: (2,0); 728998,779870
5,8: (0,0); 685365,819238
7,0: (2,1),(7,0); 315244,323782,322049
7,4: (0,0); 422500,741296
8,0: (4,1),(9,0); 666494,659189,649951
8,5: (0,0); 748224,894375
10,0: (4,0); 312605
11,0: (2,1),(7,0); 620236,660605,648419
13,0: (2,0); 280428
14,0: (1,1),(5,0); 570975,635249,662205
17,0: (4,0); 646599
20,0: (3,0); 631728
23,0: (2,0); 622412
26,0: (1,0); 615600
```

All boundary ticks are below threshold. The exact lift satisfies
\[
 \nu_0 y+\sum_i a_i x_i=\nu_0 z .
\]
In overlap $x=r=\nu_0$ is the coefficient of $y$ and the residual widths are $|a_i|$. In wide disjoint $x$ is one $|a_i|$, and the inserted query of width $\nu_0$ represents the coefficient of $y$. Thus the total absolute weight is $x+w+a+2b$ on each maximal count tuple $(a,b)$, including the query count when present. In order $x=4,5,7,8,10,11,13,14,17,20,23,26$, the maximal sums over the rows are $15,16,14,17,14,18,15,19,21,23,25,27$. The pure overlap phases have only coefficient $x\le38$. Hence all lift spans are below 38 in units of $g$ and at most thirteen centers of spacing at least $T_0$ fit.

For $x\ge10$ each displayed maximal sum is below $2x$, so the largest distinguished coefficient has magnitude greater than all others combined. Its signed coefficient sum is nonzero with magnitude below 64. For $x\le8$ the same test applies if the others sum to less than $x$, and an absolute weight at most thirteen also suffices by the signed multiset argument. These cases retain a lift of mass at least $\rho/13>1/39+2^{-30}=m_0$. For the other cases the absolute weight exceeds thirteen and the other magnitudes sum to at least $x$, exactly the increasing tests below.

For the remaining cases $x\le8$ retain the four nearest attained lifts. An omitted center has absolute value at least $2T$. In overlap, its interval falls past $z=2T_0-.501x$ and its multiplicity is at most $\lceil xL/T_0\rceil$. The normalized loss bound is $2[1-F(z)]\lceil xL/T_0\rceil/x$. In disjoint, swap the integral over width $x$ with the query of width $\nu_0L$. Omissions need $|Z|\ge z=2T_0-.501\nu_0-x/2$ in the partner sum, and the width-$x$ intervals have multiplicity at most $\lceil x/T_0\rceil$. The bound is $2[1-F(z)]L\lceil x/T_0\rceil/x$. Test maxima only, by monotonicity of line tails as widths are added. The increasing tests are span above 13 and residual widths plus query count at least $x$. All maximal cases have $w=0$. Use tuple $(a,b)$ for unit and double counts before deleting one query width in disjoint. The phase $\nu_0=0$ in the table denotes overlap. Each tick is the ceiling in millionths of the corresponding tail bound above.
\[
\begin{array}{r|r|r|r|r|r}
x&\nu_0&a&b&200000z&\mathrm{tick}\\
4&0&11&0&861204&1\\
4&1&11&0&761804&2\\
5&0&7&1&761004&1\\
5&0&11&0&761004&7\\
5&1&7&1&661804&6\\
5&1&11&0&661804&43\\
5&2&7&1&561604&13\\
7&0&7&0&560604&14\\
7&1&7&0&461804&130\\
8&0&9&0&460404&2381\\
8&1&9&0&361804&9276
\end{array}
\]
Disjoint $x=8$ uses eight units after deletion. Its upper tail is
$[438196^8-8(238196)^8+28(38196)^8]/(8!200000^8)$.
Scaling by $2L\lceil8/T_0\rceil/8$ gives tick 9276. The loss is below .00928, leaving a lift above $(.333334-.00928)/4>.08$.

For generic disjoint widths one and two, use period $t$, interval width $1001\nu_0/1000$ and divide the centered capture by $\nu_0$. The minimal excluded tuples and completed upper ticks are
\[
\begin{array}{c|l|l}
1&(21,0),(16,1),(12,2),(7,3),(3,4),(0,5)&331987,333137,331689,332808,331431,328019\\
2&(17,0),(13,1),(8,2),(4,3),(0,4)&333113,331667,332784,331409,329960
\end{array}
\]
The largest excluded ticks 333137 and 333113 are both below the cutoff by I3. The maximal tuples are $(20,0),(15,1),(11,2),(6,3),(2,4)$ and $(16,0),(12,1),(7,2),(3,3)$. With zero widths there is one lift. Otherwise, outside the two nearest full-grid centers, the first omitted distances are $T+u,2T-u$ with $0\le u\le T/2$. Their disjoint intervals yield $U(T+u-b)+U(2T-u-b)$ for positive tail $U$ and $b=.501\nu_0$, decreasing in $u$ by monotonicity of the positive-side density. Use $u=0,T=t$, with negative arguments of $F$ by symmetry. The following are the two arguments in units of $1/200000$ and the completed comparison ticks, computed as the ceiling of $10^6[F(-z_1)+F(-z_2)]/\nu_0$ on the maxima in order:
\[
\begin{array}{c|rr|l}
\nu_0&200000z_1&200000z_2&\text{ticks}\\
1&530800&1161800&19589,16817,16536,13720,13439\\
2&430600&1061600&15461,15330,13043,12954
\end{array}
\]
Both rows bound loss by .0196, so the largest retained lift has normalized mass above $(.333334-.0196)/2>.08$.

The lift equation adds a nonzero $y$ coefficient with no pivots, yielding the saturated rank-three fiber for the fixed-form cut. The overlap and wide spans are at most $38L<39$, the others below 22. Order $s\ge39g$ would give one exact lift, contradicting exact rank two.

### The cyclic rank-two covolume bound

For $s\ge g$ use the quotient of order $\eta=|G|/s\le2$. Since $\eta\mid g$, the residues of suffix coordinates other than $y$ modulo $\eta$ are independent uniform. Their images generate $G/\langle u_y\rangle$, so the eligible residue fraction is $1/\eta$. Use $p=P_y^\top$ and $p_i=P_i^\top$ for the remaining normalized rows. Smooth each of those coordinates with a width-$\eta$ jitter and center at its residue plus $(g-\eta)/2$. On every residue pattern the resulting centered variables are independent uniforms of width $g$ with common joint law. If a tuple extends to the fiber, the equation $x_J+py+\sum p_i x_i=t_0$ requires the smoothed projection in a fixed translate of $[-w/2,w/2]^2+p[-w/2,w/2]$ with $w=g+8N_\star$. Indeed use the common midpoint $(g-1)/2$ on the pivot and $y$ boxes. The suffix error from residue centers and jitter is at most $\eta N_\star$ per coordinate. Write $P_*$ for the common capture. Thus $P_*\ge\eta mg^3$, since each suffix tuple fixes at most one $y$ and pivot pair and an eligible phase is required. Normalize the region by $(I+pp^\top)^{-1/2}/w$ and let $M=(g/w)^2(I+pp^\top)^{-1/2}(\sum p_i p_i^\top)(I+pp^\top)^{-1/2}$.

Put $u=1+\|p\|^2=\det(I+pp^\top)\le3$. Write $a_i$ for the three columns of the orthonormal row map $(I+pp^\top)^{-1/2}[I,p]$ defining the image $K$ of the unit three-cube. Its kernel has unit normal $n=(1,|p_1|,|p_2|)/\sqrt u$ after reflections. Write $S=1+|p_1|+|p_2|\le3$. The image is tiled, up to boundaries, by images of the upper faces with $n_i>0$. Indeed each fiber of the row map intersects the cube in an interval in direction $n$. Its upper endpoint lies on at least one such face, and endpoints on two faces project to a set of area zero. The tile at index $i$ has area $n_i$ by the complementary minor identity, and its uniform law is a translate of the sum of two independent uniform segments along the columns $a_j$ for $j\ne i$. Its covariance multiplied by twelve is $I-a_i a_i^\top$, since $\sum_i a_i a_i^\top=I$.

Convolution with a reflected uniform tile gives density at least its captured mass divided by $n_i$, using enlargement as above. The independent-uniform density bound therefore bounds the mass by $2n_i/\sqrt{\det(M+I-a_i a_i^\top)}$. The tile Gram is positive definite. Sum and apply the rank-one determinant formula:
\[
 \sqrt{ut\det(I+M)}\le2\sum_i (\sqrt u\,n_i)(1-d_i)^{-1/2},
 \qquad d_i=a_i^\top(I+M)^{-1}a_i.
\]
Zero-area tiles can be omitted from the sum.

Let $\lambda_1\ge\lambda_2\ge0$ be the eigenvalues of $M$ and set $t=P_*^2$. Set $L=171/4$ and suppose $ut\det(I+M)>L$. Write $x=(1+\lambda_1)^{-1}$ and $y=(1+\lambda_2)^{-1}$, so $0<x\le y$ and $xy<tu/L$.

For each nonzero cube column $a_i$, choose a unit vector $v_i$ perpendicular to it in the plane. The corresponding unit vector in the cube coordinates has coordinate $i$ zero and therefore projects the cube to an interval of width at most $\sqrt2$. Uniform convolution with that width and the scalar density bound give $t(v_i^\top Mv_i+2)\le4$. The weighted vectors $\|a_i\|v_i$ are a common orthogonal rotation, up to signs, of the $a_i$, so their outer products sum to the identity. Summing the three inequalities weighted by $\|a_i\|^2$ gives $t\operatorname{tr}M\le8-4t$. As $x+y=xy(2+\operatorname{tr}M)$, it follows that $x+y<(24-6t)/L$.

For the leading eigendirection one may also use squared width $C_\ell=3$ if $u\le2$, or $C_\ell=2+2/u$ otherwise. Indeed the squared width in any cube-coordinate unit direction perpendicular to $n$ is at most $3-\min_{\epsilon\in\{\pm1\}^3}(\epsilon^\top n)^2$ by projecting the sign vectors. With $a=|p_1|$, $b=|p_2|$ in $[0,1]$, the smallest sign magnitude numerator is $|a+b-1|$, and $(a+b-1)^2\ge u-2$ by $2(1-a)(1-b)\ge0$. The scalar density comparison then yields $tu(1+\lambda_1)\le u(2C_\ell-(C_\ell-1)t)\le16-5t=J$. Thus $y<J/L$. For $y\le\sqrt{tu/L}$ use $x\le y$. Above this cutoff use $x<tu/(Ly)$ and the convexity of $y+tu/(Ly)$ up to $J/L$. These cases give $x+y\le\max(F,G)$ with $F=2\sqrt{3t/L}$ and $G=J/L+3t/J$.

Let $W_i=\sqrt u n_i$, so $0\le W_i\le1$ and $\sum_i d_i=x+y$. The preceding bounds give
\[
 x+y\le \min((24-6t)/L,\max(F(t),G(t))),\qquad y\le(16-5t)/L .
\]
Here $F$ increases and $G'=-5/L+48/(16-5t)^2>0$. On each interval $[l,r]$ below bound their maximum at $r$, the decreasing bounds at $l$. Denote the resulting outward bounds on $x+y,y$ by $R,Y$.

If $u\le297/100$, then $\sum W_i\le1+\sqrt{2(u-1)}<597/200$. The weaker direction width three yields $t(1+\lambda_1)\le6-2t$. Since $\|a_i\|^2\le2/u$, the assumed product bound implies $d_i\le(12-4t)/L$. Put $b_s^2\le1-(12-4l)/L$ with $b_s>0$. For $d\le1-b_s^2$, the identity $(1-d)^{-1/2}-1=d/[\sqrt{1-d}(1+\sqrt{1-d})]$ bounds this excess by $C d$ for $C\ge1/[b_s(1+b_s)]$. Thus the tile sum is at most $597/200+CR$.

For $u>297/100$, each $\|a_i\|^2=1-W_i^2/u$ lies in $[663/1000,674/1000]$. The lower bound uses $W_i^2\le1$ and the upper uses $W_i^2\ge u-2$. Write $a=663/1000$, $b=674/1000$. Then $ax\le d_i\le by$, so by $(d_i-ax)(by-d_i)\ge0$,
\[
 \sum_i d_i^2\le (ax+by)(x+y)-3abxy
 \le b(x^2+y^2),
\]
since $a+b-3ab<0$. With $Y\le R\le2Y$ one has $x^2+y^2\le Y^2+(R-Y)^2$: for $y\le R/2$ use $x\le y$, and above that use $x\le R-y$ and monotonicity of $(R-y)^2+y^2$. Put $b_b^2\le1-bY$. For $z=\sqrt{1-d}\ge b_b>0$,
\[
 (1-d)^{-1/2}=1+d/2+\frac{2+z}{2z(1+z)^2}d^2 .
\]
The fraction decreases in $z$ as $(1+2/z)/(2(1+z)^2)$. Thus the tile sum is at most $3+R/2+K b[Y^2+(R-Y)^2]$ for $K\ge(2+b_b)/(2b_b(1+b_b)^2)$.

The table uses $R,Y,C,K$ in thousandths and $b_s,b_b$ in hundred-thousandths.
\[
\begin{array}{c|rrrrrr}
[l,r]&R&Y&b_s&C&b_b&K\\
[0,21/50]&416&375&84811&639&86443&477\\
[21/50,13/20]&452&326&87097&614&88333&461\\
[13/20,18/25]&465&299&88324&602&89357&452\\
[18/25,1]&461&291&88694&598&89658&450
\end{array}
\]
For the first three rows compare $R^2$ with $12r/L$ and $R$ with $(16-5r)/L+3r/(16-5r)$. For the last compare $R$ with $(24-6l)/L$. Each $Y$ exceeds $(16-5l)/L$. Squaring the two displayed roots and cross multiplying $C,K$ gives the stated bounds. The small and large tile sums are at most
\[
\begin{array}{c|ll}
1&406353/125000&813437773597/250000000000\\
2&50977/15625&203997146033/62500000000\\
3&326493/100000&408516339517/125000000000\\
4&1630339/500000&32649491173/10000000000
\end{array}
\]
All are bounded by the third large value, whose square times four is below $171/4$. This contradicts the assumed value above $L$.

The full Gram $G_P=I+pp^\top+\sum p_i p_i^\top$ satisfies $\det G_P\le u(w/g)^4\det(I+M)$ by factoring out the first two terms. The pivot index is $\eta s$, so the covolume is $\eta s\sqrt{\det G_P}$. Combining with $P_*\ge\eta mg^3$ gives
\[
 mc(\Lambda)g^2\le (s/g)(w/g)^2\sqrt{171/4}.
\]
Here $w/g\le1+2^{-29}$ by I6. I3 gives $C_2=20629/1000$ for $s<(315501/100000)g$ and $C_{2,\rm all}=256$ for $s<39g$. Larger terminal orders use the dense lift and fixed-form cut.

### Rank-two orders below the box width

Let $s<g$ be the largest absolute order of a suffix row modulo the pivot subgroup, and put that row first. Its coordinate is $y$. Each subsequent adjoining order is at most its absolute order, hence is below $g$. Since $m g^3\ge\alpha_*$, two orders at least $g^{2/3}$ are impossible: the prefix counting bound would give $mg^2\le4g^{-4/3}<\alpha_*/g$. The number of nonunit orders is below 484 because $h\le H_2<g^{19/10}$ and $g<2^{254}$. Thus the sum of the other nonunit orders divided by $g$ is at most $e_0=484/2^{21}$, including when none are large. Their padding product is at most $K=(1-e_0)^{-1}$ by $\prod(1+(s_i-1)/g)\le e^{e_0}\le K$. Unit-order perturbations together cost at most $2^{-40}g$, so write $L=1+e_0+2^{-40}$.

If $s<g/2$, attach centered boxes with sides the respective adjoining orders to the valid entire suffix tuples. The interiors are disjoint, since the last differing coordinate of tuples in the same pivot residue is a nonzero multiple of that step order. Their total volume is $h$ per tuple. They are inside a product box with side lengths $g+s_i-1$, so its volume is at most $K(1+s/g)$ times $g$ to the suffix dimension. The projection of the cells lies inside a translated pivot square of width at most $g(L+s/g)$. Smearing independently over this square and using the cube density estimate gives capture times $\sqrt{\det G}$ at most $2(L+s/g)^2$, since the augmented Gram dominates $g^2G$ for $G=P^\top P$. Hence $mc(\Lambda)g^2\le2K(1+s/g)(L+s/g)^2<7$. This includes the case of no nonunit orders. If there are no suffix coordinates at all, the pivot mass is $g^{-2}$ and the covolume is one.

Now take $g/2\le s<g$. Fix every suffix input except $y$. Its residue modulo $s$ is determined whenever the tuple is compatible in the quotient by the pivots and $y$. There can be at most two values of $y$ in its length-$g$ interval, and each gives at most one pivot tuple. Let $X_1$ be the set of other suffix tuples for which at least one $y$ succeeds, and $X_2$ those for which two succeed. With $r$ other suffix positions,
\[
 m=(|X_1|+|X_2|)/g^{r+3}.
\]
Within each set the tuples share a quotient residue modulo the pivots and $y$. Attach their centered cells of widths the other adjoining orders. Disjointness in each set is proved by the last differing step as above. The product of these orders is $h/s$. Let $P_1,P_2$ be the probabilities of the two cell unions in their common product box, whose sides are $g+s_i-1$ for the other coordinates. Its padding factor $A_{\rm sm}$ is at most $K$. The exact volume calculation therefore gives
\[
 mc(\Lambda)g^2=(s/g)A_{\rm sm}(P_1+P_2)\sqrt{\det G}.
\]

For $X_1$ the projected cells lie in a pivot square plus a full $y$ segment, both with width at most $gL$ after enlargement. Whiten it by $(I+pp^\top)^{-1/2}/(gL)$, where $p=P_y^\top$. The normalized zonotope is an orthonormal-row image of a unit three-cube. Its area is at most $\sqrt3$ by Cauchy--Binet on its three two-column minors and the segment-area expansion. Both projected intervals fit in a side-$\sqrt3$ box since the cube lies in a radius-$\sqrt3/2$ ball. Apply the one- and two-dimensional cube density bounds to the whitened law of the other coordinates. Their actual widths are at least $g$, so their Gram dominates the Gram with widths $g$ used in the cyclic estimate. With capture $P_*$ at least $P_1$, put $t=P_*^2$. The area inequality and containing-box convolution give $t\lambda_1\le6-3t$ and $t\lambda_1\lambda_2\le\min(12,(6-3\sqrt t)^2)$. As before for fixed product the eigenvalue sum is largest at the upper leading eigenvalue. Therefore $t\det(I+M)\le(6-2t)(1+\min(12,(6-3\sqrt t)^2)/(6-3t))\le1881/100$. For $t\le18/25$ use 12 and differentiate to see that the bound increases to $1881/100$. For larger $t$ the other bound is decreasing, and at $18/25$ the lower square root $106/125$ gives $292866/15625<1881/100$. Consequently $P_1\sqrt{\det G}\le L^2\sqrt{5643/100}$.

For $X_2$, the two values of $y$ differ by $s$. Their normalized pivot tuples therefore differ by $s p$. The intersection of their two pivot windows has width at most $g-s|p_i|$ in coordinate $i$. The smaller allowed $y$ varies over an interval of length at most $g-s$, so its translations enlarge the projected widths by at most $(g-s)|p_i|$. The attached cells enlarge them by at most $g(L-1)$. Thus the resulting event lies in a rectangle with normalized widths $W_i=L+(1-2s/g)|p_i|\in[L-1,L]$. These widths are positive since $L>1$. Convolve with this rectangle. Put $\Sigma=\sum_{i\ne y,\,i\notin J}p_i p_i^\top$, $A=L^2I+pp^\top$ and $B=\operatorname{diag}(W_1^2,W_2^2)$. The augmented Gram divided by $g^2$ dominates $\Sigma+B$, and $G\preceq\Sigma+A$. Since $A\succeq B$, the function $\log\det(A+t\Sigma)-\log\det(B+t\Sigma)$ is nonincreasing for $t\ge0$: differentiate and use the reversed order of the inverses and $\Sigma\succeq0$ in the trace. The density bound then gives
\[
 P_2\sqrt{\det G}
 \le2W_1W_2\sqrt{\det(\Sigma+A)/\det(\Sigma+B)}
 \le2\sqrt{\det A}\le2\sqrt3 L^2.
\]
The volume identity above yields $mc(\Lambda)g^2\le K L^2(\sqrt{5643/100}+2\sqrt3)<111/10<C_2$. The numerical inequalities follow by squaring, with $e_0=484/2^{21}$.

### Rank-one Euclidean covolume

Use $C_1=\lceil103000C_{2,\rm all}+1000000\rceil$ from I6. For a rank-one regular output of I3 of mass $m\ge\mu$, choose the pivot prefix $j=1$ or the first prefix after the last strict normal, as for rank two. The suffix orders satisfy $s_i<g$ by the unit-vector argument, and their product is at most $h\le H_1<g^4$. Use widths $s_i$. Call $s_i\ge g^{4/5}$ large and write $L$ for their number, so $L\le4$. For $s>1$, the ratio $(s-1)/\log s$ is increasing, as differentiation gives a derivative of the sign of $\log s-1+1/s\ge0$. The $L$ large orders contribute a factor at least $g^{4L/5}$ to a product below $g^4$, so the product of the remaining nonunit orders is below $g^{4-4L/5}$. With $u=g^{4/5}$, the increasing ratio just proved gives $(s_i-1)\le(u-1)\log s_i/\log u$ for each small nonunit order. Therefore
\[
 \frac1g\sum_{1<s_i<u}(s_i-1)
 \le\frac{u-1}{g}\frac{(4-4L/5)\log g}{(4/5)\log g}
 <(5-L)g^{-1/5}.
\]
The number of nonunit orders is below $4\log_2g<1016$ since each contributes at least two to the product and $g<q<2^{254}$. Adding one per nonunit order shows $g^{-1}\sum_{1<s_i<u}s_i<1016/g+(5-L)g^{-1/5}$. This is below $1/150$: $g^{1/5}\ge2^{49/5}>768$ by $(3/2)^5<16$, and $1016/2^{49}<1/6400=1/150-5/768$. If $S=\sum_{s_i>1}s_i$, then $S/g<L+1/150$ since each large order is below $g$. In the padding product unit orders contribute one, large ones contribute below two, and the small factors give at most $e^{1/150}\le150/149$ by the geometric series. Thus the padding is below $16\cdot150/149<17$, or $2\cdot150/149<203/100$ for $L\le1$. At a trimmed prefix the I3 span assertion gives $P_{[j]}=Ca$, $C=\operatorname{diag}(B_{\rm old},1)$, $G=C^\top C$. For $F=C^\top r_{[j]}$, the centered scalar normalized by $\sqrt{a^\top Ga}$ is the inner product of $G^{-1/2}(F-\bar F)$ with the unit vector $G^{1/2}a/\sqrt{a^\top Ga}$. Its first block has radius $R_{\rm tr}g/\sqrt{12}$ and the new coordinate radius $g/2$. Thus its radius is $R_j=g\sqrt{R_{\rm tr}^2/12+1/4}<(29/5)g$, with $R_j\ge g/2$. By the rectangle estimate $w=2R_j+2S+N_\star$. Since $N_\star/g\le1/1024$, the pivot prefix $R_j=g/2$ gives $w/g<1+8+2/150+1/1024<10$. The trimmed prefix gives $w/g<58/5+8+2/150+1/1024<20$, or $w/g<58/5+2+2/150+1/1024<14$ when $L\le1$.

For $j=1$, $m_j c(\Lambda_j)=1/g$, so the rectangle estimate gives $m c(\Lambda)<250/g$. Otherwise consider the preceding strict prefix and its regular trimming lattice. If it has rank three, it is sparse as proved above. Adjoin the new coordinate to its integral basis to get $C$ with disjoint new unit column. The matrix $C$ is saturated. Write the current primitive rank-one normal as $CV$ for integral $V$. The whitened image $G^{-1/2}C^\top(r-\bar r)$ of the selected prefix lies in a ball of radius $(29/5)g$: the rank-three trimmed block has radius $20g/\sqrt{12}$ and the new coordinate is within $g/2$ of its mean. The image has affine dimension three by exact rank one. Its difference lattice has covolume $c(\Lambda_j)/c_{\rm old}$ by unimodular completion of the kernel of $V^\top$, as in the next precursor argument. Each image point has mass at most $m_{\rm old}/g$ because it specifies the old normal features and the independent new coordinate. The simplex count and at least four points give
\[
 (m_j-e)c(\Lambda_j)
 \le4\cdot6\cdot(4\pi/3)(29/5)^3\,g^2m_{\rm old}c_{\rm old}
 <19700\cdot(2828431/1000000)/g .
\]
The last bound uses $\pi<22/7$ and the rank-three mass-covolume inequality proved above. Write $m_{\rm old}^{\rm pre}$ for the untrimmed predecessor density. The two losses in I3 and the three independent pivots of its regular lattice give $m_{\rm old}^{\rm pre}\le g^{-3}+2e$. Put $M=2$. If the later order product exceeds $M$, retain one order at least $M+1$ or a shortest crossing sublist of at most seven nonunit orders, each at most $M$. The successive ceiling factors of I3 then have product at most $1/(M+1)+8/g$: the single factor uses $1/(M+1)+1/g$, and for the sublist expand $(1+M/g)^7/(M+1)$ using $M\le127$ and $128M^2/g<1$. Consequently $mg^3\le m_{\rm old}^{\rm pre} g^3(1/(M+1)+8/g)$, which is below $1/(M+1)+2^{-41}+16/g<166667/500000+2^{-24}\le\mu g^3$, a contradiction. Thus the nonunit orders sum to at most $M$ because their sum is at most their product for integers at least two. Hence their padding factor is at most $\exp(M/g)<1001/1000$. With the radius $(29/5)g$ and the extra $2S+N_\star$, the rectangle estimate has $w/g<117/10$. Using the padding factor, the two ratios $1000/999$ and $\sqrt2<99/70$ gives $mc(\Lambda)<330000\cdot(2828431/1000000)/g<1000000/g<C_1/g$. It remains to handle a preceding strict prefix of rank $r=2$. Write its basis $B_{\rm old}$, mass $m_{\rm old}$ and covolume $c_{\rm old}$. Put $C=\operatorname{diag}(B_{\rm old},1)$ and $G=C^\top C$. It is saturated as a direct sum, and I3 puts the restrictions of the new normals in the preceding real span. Thus their integer basis is $CV$ for integral primitive $V$. Whiten the features $C^\top x$ by $G^{-1/2}$. The current image normal has one primitive integer column $V$. A basis of $\ker V^\top$ extended by an integer column $L_0$ with $V^\top L_0=1$ is unimodular. The last whitened column has normal projection of length $1/\sqrt{V^\top C^\top C V}$, so the difference lattice has covolume $\delta=c(\Lambda_j)/c_{\rm old}$. The section lies in a ball of radius $g\sqrt{R_{\rm tr}^2/12+1/4}<6g$. Its $M\ge r+1$ image points have mass at most $m_{\rm old}/g$ each, and I3 gives $(M-r)\delta\le r!$ times the section volume.

For this rank-two predecessor the disk and $M/(M-2)\le3$ give $M\delta<680g^2$. If $L\ge2$, the suffix inequalities give $m_j\ge(g^{4/5}/2)^2m$. The previous rank-two mass is at most $g^{-2}$ by its pivots. Thus $M\ge(999/1000)m_j g^3>2^{27}$ since $m>g^{-4}$. Now $M/(M-2)<1001/1000$ and squared radius at most $(400/12+1/4)g^2$ imply $M\delta<213g^2$. The two rank-two bounds give $(m_j-e)c(\Lambda_j)\le680 C_{2,\rm all}/g$ or $213 C_{2,\rm all}/g$.

In the rectangle estimate each trimming ratio is at most $1000/999$ and the density factor below $99/70$. The coefficients on $C_{2,\rm all}/g$ are at most $(1000/999)^2(99/70)(203/100)14\cdot680$ and $(1000/999)^2(99/70)17\cdot20\cdot213$, with upper integer ceilings 27387 and 102628, both below 103000. Hence $m c(\Lambda)\le C_1/g$ throughout, without imposing any passing test.

### Euclidean multiples in every heavy stack

Let $\mathcal V$ be the row space of a heavy stack with nonzero kernel vector $v$, with $v_0=0$. The stack fiber is that of any row-space basis. If some $w\in\mathcal V$ has $w_0\ne0$, then conditional on the independent box coordinates $w^\top r$ is uniform on $g$ distinct values through $r_\diamond$ since $g<q$ and $v^\top r$ is fixed. The guessing probability of $v^\top r$ is above $g\theta$, so applying joint fibers to it on the box gives a normal lattice of density above $g\mu$ since $g\theta-3e>g\mu$. If all of $\mathcal V$ has zeroth coordinate zero, apply joint fibers to its basis on the box. This gives a normal lattice of density above $\mu$ containing $\mathcal V$ modulo $q$. Either selected regular lattice has mass at least $\mu$ and contains the line of $v$ modulo $q$. In rank three use the proved fixed-form intersection. In rank two at large order use the dense lift and that same intersection. Each new rank-two lattice has the needed modular line and volume at most $C_2/(g^2\mu)$. For lower orders the direct bound suffices.

In rank one its primitive generator has norm $c(\Lambda)\le C_1/(g\mu)\le B_{\rm E}$ and nonzero residue on the line. In rank two use $c(\Lambda)\le C_2/(g^2\mu)$. The coefficient preimage of the line has index $q$ since the saturated basis has full rank modulo $q$, and its covolume is $q c(\Lambda)$. The rank-two shortest-vector bound below gives a nonzero multiple of norm at most $B_{\rm E}$ by the squared guard, using $2/\sqrt3<57735027/50000000$. Its residue is nonzero since $2B_{\rm E}<q$. Appending the zero homogeneous coordinate is isometric. Recovery selects a kernel vector by the form equations on the recovered basis and uses the polynomial lift below.

For the Euclidean lift we use a length bound in rank two. If $L$ has rank two, take a shortest nonzero $u$ of length $\lambda_1(L)$. It is primitive, so integer coordinate operations extend it to a basis $u,v$. Subtract a nearest integral multiple of $u$ from $v$. Then $|u^\top v|\le\|u\|^2/2$ and $\|v\|\ge\|u\|$, so $c(L)\ge(\sqrt3/2)\lambda_1(L)^2$.

The rational inequality $2/\sqrt3<57735027/50000000$ follows by squaring. The following short-span algorithm finds a multiple without knowing the normal lattice used in this existence argument.

### Polynomial-time Euclidean lifting

For input $v\ne0$ with zero zeroth coordinate, discard that coordinate and order the others with $v_1\ne0$. Define $L_i=\{x\in\mathbb Z^i:\bar x\in\mathbb F_q v_{[i]}\}$ and let $S_i$ be the real span of vectors of $L_i$ of length at most $B_{\rm E}$. There cannot be four independent such vectors. They would have a nonzero $4$-by-$4$ minor. Its rows modulo $q$ have rank at most one. If all reduce to zero, the determinant is a multiple of $q^4$. Otherwise subtract from each other row an integer multiple of a row with nonzero residue, making three rows divisible by $q$. The determinant is then divisible by $q^3$, although Hadamard bounds its absolute value by $B_{\rm E}^4<q^3$. Therefore $\dim S_i\le3$.

Maintain an actual list of short vectors spanning $S_i$, initialized in length one with the vector $1$. This belongs to $L_1$ because $v_1\ne0$, and $1\le B_{\rm E}$. Projection of a short vector at the next prefix is short at the preceding prefix. Thus search only in $S_i\times\mathbb R$, of dimension at most four. Let $U$ be the matrix whose columns are the current basis vectors extended by a zero last coordinate, and the final unit vector. Choose an invertible minor on rows $J$. The matrix $C=UU_J^{-1}$ parametrizes possible vectors by their $J$-coordinates $y$. Write $C=A/c$ for $c=|\det U_J|$, with integer entries of $A$. Both $A$ and $c$ have $O(\log q)$-bit entries by fixed-size determinants and the bound $B_{\rm E}<q$ on the columns of $U$. Integer vectors therein must have integer coordinates $y$. Require for each row $j$
\[
 A_j y\equiv0\bmod c,\qquad (v_1 A_j-v_j A_1)y\equiv0\bmod cq ,
\]
with integer representatives of the $v_j$. These impose exactly integrality and membership in $L_{i+1}$, including if $q\mid c$, because after integrality the second test is equivalent to the congruence on the integral vector.

Compute the lattice of permitted $y$ by processing each congruence in the current basis. Extended-gcd unimodular column operations put its coefficient row in the form $(h,0,\ldots,0)$, with $h$ its gcd. For a modulus $b$, scale the first basis column by $b/\gcd(b,h)$ to impose the congruence. Ignore a zero row. After each update triangularize the basis by successive rows. In each row use extended-gcd operations on the columns not yet assigned pivots, obtaining a positive pivot and zeros in that row to its right. The earlier rows have zeros in those columns and are preserved. Then reduce the entries in each row left of its pivot to residues between zero and that pivot minus one, by subtracting multiples of that column, in row order. Later pivot columns have zeros in the preceding rows, so each preceding reduction stays valid. Its pivots multiply to the index, which is at most the product of the $O(i+1)$ moduli, each at most $cq$. The reduced entries and pivots therefore have bit length $O((i+1)\log q)$. There are at most four gcd reductions and at most sixteen residue updates for each basis normalization. Intermediate integer bit lengths and running time are polynomial because the number of columns is bounded and each gcd or exact quotient acts on polynomial-size integers. Applying $C$ gives an integer basis $D_i$ of $L_{i+1}\cap(S_i\times\mathbb R)$.

We give the fixed-dimensional search for a new short vector explicitly. The input is an integer lattice $L$ of rank $r\le4$, with a given basis of polynomial bit length in a Euclidean coordinate space, and a list of independent short vectors of $L$ spanning $W$. In the prefix application the list has at most three vectors, each of length at most $B_{\rm E}$.

We first describe a rational basis reduction routine used twice below. Multiply a rational basis by a common denominator, run the routine on the integer basis, and divide by the same scalar at the end. Write $b_i^*$ for the Gram–Schmidt vectors, and $\eta_{ij}$ for the coefficient of $b_j^*$ in $b_i$, $j<i$. Fully size-reduce by subtracting nearest integer multiples of $b_j$, with descending $j<i$ for each $i$. Since $b_j$ only has Gram–Schmidt coordinates through $j$, this establishes $|\eta_{ij}|\le1/2$ without undoing a larger-index reduction. If some adjacent pair violates
\[
 \|b_{i+1}^*\|_2^2+\eta_{i+1,i}^2\|b_i^*\|_2^2
 \ \ge\ (3/4)\|b_i^*\|_2^2 ,
\]
swap $b_i,b_{i+1}$ and repeat the full size reduction. All operations are integral unimodular basis changes. For a basis of integers put $H_j=\det(B_{[j]}^\top B_{[j]})$, the squared volume of its first $j$ columns, and $H_0=1$. These are positive integers. Size reduction leaves all $H_j$ unchanged. A swap changes only $H_i$, by the ratio of the left to the unscaled $\|b_i^*\|_2^2$ on the right of the displayed inequality. This follows by projecting the new column $b_{i+1}$ orthogonally off the first $i-1$ columns and comparing its squared length to that of $b_i^*$. Thus every swap shrinks $\prod_j H_j$ by a factor below $3/4$. Its initial logarithm is polynomial by the input bit length and Hadamard, and it stays at least one. At each fully reduced stage $\|b_i^*\|_2^2=H_i/H_{i-1}\le\prod_j H_j$, and size reduction then gives $\|b_i\|_2^2\le r\prod_j H_j$. The next swap preserves these length bounds on the columns. Each subsequent pass computes rational Gram–Schmidt data and at most $r(r-1)/2$ integer updates before the same bound is restored. With $r\le4$ the intermediate bit lengths are polynomial by exact rational operations on these bounded integer coordinate arrays. This proves polynomial bit time and the final estimates
\[
 \|b_{i+1}^*\|_2^2\ge \tfrac12\|b_i^*\|_2^2,\qquad |\eta_{ij}|\le\tfrac12.
\]
Track original basis coordinates by exact solving with rational minors, so a reduced-basis expression always has a known lift in that basis.

For a reduced basis of rank at most four we can also solve the exact closest-vector problem in polynomial time. Work in its real span by orthogonally projecting the target $x$, since the perpendicular component adds a constant squared distance. Nearest-plane rounding, from last column to first, subtracts the nearest integer multiple in each last Gram–Schmidt coordinate of the residual. Later subtractions from earlier columns leave the already reduced higher Gram–Schmidt coordinates unchanged. The residual's norm is at most $\tfrac12\sqrt{\sum_i\|b_i^*\|_2^2}$. By the final estimates this is at most $\tfrac12\sqrt{2^r-1}\,\|b_r^*\|_2<2\|b_r^*\|_2$ for $r\le4$. A closest vector therefore has last basis coefficient within two of the last Gram–Schmidt coordinate of $x$, expressed in units of $b_r^*$. Enumerate all integers in that interval. For each candidate subtract that multiple of $b_r$, project the result to the span of the first $r-1$ columns, and recursively find the closest vector in the lattice of those columns. Its squared distance plus the residual orthogonal squared distance is the exact best value for that last coefficient. The prefix basis is still reduced, so the argument applies at each recursion, with rank zero solved by returning the zero vector. At most five recursive choices per level and fixed depth give polynomial bit time. Coordinate centers, squared distances and nearest integers are evaluated with exact rational arithmetic. At fixed depth their bit lengths remain polynomial by the basis bounds and the rational formulas for projections and centers.

Now compute a basis of $L\cap W$ and extend it to a basis of $L$. In the given basis coordinates of $L$, $W$ is a rational subspace of $\mathbb R^r$, specified by at most $r$ normal rows after clearing denominators in a nullspace basis. Starting from the identity basis on $\mathbb Z^r$, restrict each normal successively to the current kernel columns. For a nonzero row there, extended-gcd unimodular column operations make the row $(h,0,\ldots,0)$ with $h\ne0$. The kernel is exactly the last columns. Retain the first transformed column as a complement, and apply the next restriction only to the kernel columns. Induction gives a unimodular full basis with the final kernel columns spanning all integer points of $W$ in these coordinates. This uses at most four operations of this row-reduction type, each of polynomial bit time by the extended Euclidean algorithm in fixed dimension. Apply the original basis map to get the two sets of columns in $L$.

Project the complementary columns orthogonally off $W$. They form a rational basis of the projected lattice $L'$ because the other columns project to zero and the complements are independent modulo $W$. Each projected lattice point has a lift by the recorded complementary basis coordinates. If $L'$ has rank zero, there is no vector outside $W$. Otherwise reduce its basis by the routine above. If its first vector has norm at most $B_{\rm E}/2$, lift that vector to $L$ and reduce its $W$ component by nearest-plane rounding in the **stored short-vector basis** of $W$. The short-vector basis spans $W$ and consists of actual integer lattice vectors. It need not be the full basis of $L\cap W$ for this rounding step. Every one of its Gram–Schmidt lengths is at most $B_{\rm E}$. After rounding the squared length of the $W$ component is at most $3B_{\rm E}^2/4$; the perpendicular component has squared length at most $B_{\rm E}^2/4$. This returns a short vector outside $W$.

If the first projected reduced basis vector has norm greater than $B_{\rm E}/2$, the final reduction estimates imply that every projected Gram–Schmidt length is greater than $2^{-(r+1)/2}B_{\rm E}$, with $r\le4$. Enumerate every nonzero projected point of length at most $B_{\rm E}$ by descending basis coordinates. Given later integer coordinates, the coefficient of $b_i^*$ is the current coordinate plus a fixed rational shift. Its permitted interval has radius at most $B_{\rm E}/\|b_i^*\|_2<6$ in these units. Enumerating within six of each center and checking the exact squared norm therefore lists every candidate, in a number of branches bounded independently of the input. For each projected point choose a lift $x\in L$. The other lifts are $x+L\cap W$. Use the exact closest-vector routine just proved in $L\cap W$ with target the negative of the $W$ component of $x$. Its output minimizes the total squared length among these lifts by orthogonality. If that minimum is at most $B_{\rm E}^2$, return the lift. If no candidate works, no short vector outside $W$ exists. The orthogonal projections come from rational linear solves in dimension at most four; integer-coordinate conversions and all comparisons have polynomial bit length. This completes the fixed-dimensional search.

Apply this search repeatedly at a prefix, starting with $W=0$ in the located lattice with basis $D_i$. Each success adds an actual short vector and raises the dimension of $W$. When the search certifies there is no short vector outside, the list spans $S_{i+1}$. At most four searches are needed, since its dimension is at most three. Together with the $O(N_\star)$ congruence updates per prefix, the total bit work $T_{\rm LIFT}$ is polynomial in $N_\star,\log q$. At the final prefix return a stored nonzero short vector if the span is nonzero and $\bot$ otherwise. Restore coordinate order and the zero homogeneous coordinate. Its residue is nonzero by the length bound and belongs to the prescribed line by the defining congruences. This is an exact algorithm for the Euclidean lift used in the reduction.

## Amendment msis_norm

Set $\mathrm{msis\_norm}=2$ in the concatenated integer coefficient basis of C5. For any kernel vector $v$ and any Euclidean-short multiple $x\equiv a v\bmod q$, $a\ne0$, the bound $2B_{\rm E}<q$ forces $x_0=0$. Packing copies all other coordinates once, inserts zeros and commutes with reduction. Thus $A\hat x=aA\hat v=0\bmod q$ and $0<\|\hat x\|_2=\|x\|_2\le B_{\rm E}$, which proves the universal Euclidean packing clause. The original infinity clause remains true at its own norm and radius, as shown in msis_bound. There the heavy-stack selection and lifting prove existence and recovery for the amended reduction. Neither the public seed law, ring matrix, ciphertext nor decryption operation counts use the solution norm. Targets proves extraction and the reduction cost.

## Targets

Fix an admissible parameter set and placement. Use the field, packing and algorithms of C5–C7 and n1. The external relation and adversary game are as stipulated. The charged-mark and inverse bounds are Ncmp and I6.

### Correctness with error $2/q$

Fix any external witness and complete its pads as in Bsearch. All eight tag variants have zero sampler syndrome and satisfy the extended constraints. The n1 polynomial identities and $a_t+b_t-c_t=v^{(t)}$ recover the key in the ordinary case. A zero target base gives direct normalization. The evaluation-point fallback recovers the same key. These hold for every admissible placement. Decryption fails precisely when the primary key weight is zero.

For a fixed tag vector the form value is uniform on the affine space whose slot zero is one and whose next two slots are the prescribed $(H^{(j)})^\top v$, $j=1,2$. All other slots are uniform from the independent homogeneous column. For fixed scalar coins, any aggregate of the U and V weights is a homogeneous quadratic
\[
 Q(x)=\operatorname{Tr}(a x\sigma^{s}(x)+b x\sigma^{n/2}(x)),\qquad s=n/2-1.
\]
Indeed each coordinate functional of the products is linear and represented by trace pairing, extending the V functional linearly from the half-turn-fixed subfield. The trace polynomial $\sum_{j=0}^{n-1}X^{q^j}$ is nonzero of degree $q^{n-1}<q^n$, so multiplication by any nonzero element proves nondegeneracy of that pairing. By trace invariance the polar radical solves
\[
 a\sigma^s(x)+(b+\sigma^{n/2}(b))\sigma^{n/2}(x)
     +\sigma^{-s}(a)\sigma^{-s}(x)=0 .
\]
As $-s\equiv s+2\pmod n$, this is an ordinary polynomial of degree at most $q^2$ in $\sigma^s(x)$. If its coefficients all vanish then the quadratic vanishes, since doubling is invertible. Otherwise the radical has dimension at most two by the root bound, so the full polar rank is at least $n-2$. Restriction to the codimension-three free slot space reduces rank by at most six by restricting both domain and dual codomain by three dimensions. Hence every nonzero such quadratic has rank at least $n-8=3288$ on every tag affine space, including the key weight. The latter is nonzero globally since the coefficient-of-one functional gives the value one at $x=1$.

For an affine quadratic of rank $d$ over the fixed odd prime field, the proportion of zeros is at most $1/q+q^{-d/2}$. Indeed, use the character sum $q^{-1}\sum_{a\in\mathbb F_q}\exp(2\pi i a Q/q)$ for its zero indicator. A linear change of variables diagonalizes the quadratic part in odd characteristic, by choosing a vector with a nonzero square coefficient, completing its square to isolate it, and iterating. With $a\ne0$ a one-variable sum for a nonzero square coefficient has magnitude $\sqrt q$, even with a linear term: by completing the square the linear term is a unit-magnitude factor, and the squared magnitude of $\sum_x\exp(2\pi i c x^2/q)$ is the sum over $x,y$ of $\exp(2\pi i c(x-y)(x+y)/q)$. The map to $x-y,x+y$ is invertible, and summing first over one new coordinate gives $q$, since only the other coordinate zero has a nonzero inner sum. Every other coordinate has character sum bounded by $q$. After normalization the contribution of all nonzero $a$ to the zero probability is at most $q^{-d/2}$, and the zero character contributes $1/q$. Here C5, C6 and n give $n=3296$, $\mathrm{form\_pad}=3$ and polar rank $d\ge3288$, so the key weight vanishes with probability at most $1/q+1/q^3$, and in particular at most $1/q+1/q^2$.

For the search probabilities condition on all scalar coins except $y$ and the seed matrix. Set $S(z)=\sum_c\gamma_c\xi_c(z)$ on the affine form domain, a quadratic with the just-proved rank property. If it is identically zero globally, a nonzero prescribed weight always leads to primary direct normalization. Otherwise its restriction to every prescribed affine domain is nonzero, so it vanishes there with probability at most $2/q$ by the polynomial root bound. Independently the first factor $y(v)$ in any prescribed base is uniform and vanishes with probability $1/q$, so the base vanishes with probability at most $3/q$. For two distinct tag variants their two form values are jointly uniform on their respective affine domains: after fixing all other columns, the homogeneous column and a differing tag column give a two-by-two evaluation matrix of determinant $1$ or $-1$ in each free coefficient position. Likewise their two $y$ values are independent uniform, by the same determinant on the corresponding two coordinates and independently of the forms. Hence each pair of base-zero events for distinct tags has probability at most $9/q^2$. The event of one specified primary zero-corner base zero and a zero key weight of $v^{(1)}$ has probability at most $6/q^2$, by joint uniformity of their distinct tags and the key-weight bound.

The fallback requires at least one base zero among $a_0,b_0,c_0$, and either a zero secondary target weight or at least one base zero among $a_1,b_1,c_1$. Otherwise the selector gives an ordinary or direct normalization branch. The three events of the first kind paired with the secondary weight contribute at most $18/q^2$ and the nine pairs of base events contribute at most $81/q^2$. Thus fallback probability is at most $99/q^2\le135/q^2$. An ordinary secondary triple also requires a zero among the three primary ordinary bases, so its probability is at most $9/q$. All bounds hold conditional on the fixed scalar coins and therefore also unconditionally, and all selection events are independent of the integer sampler.

### Extraction and the reduction

Let $\mathcal A$ have the budget $Q<2^\lambda$ of generic group calls and at most $2^\lambda$ queries to each oracle. Fix one bit $b$ and messages $m_0,m_1$, and run the extraction experiment with $m_b$. The extractor reads the answered generic transcript without any oracle calls. It uses the protected extractor sketches for the plain sector. The empty alpha sector can be represented by zero records. It samples three independent probe vectors for each cell, uses the linear combinations of source-group records and pairings to form sketches, tests the sketches of the result and the difference when there is an old record, and directly checks its ordinary assignment against $S$, checks the three tag bits, and returns the ordinary witness only. In rank at most three, there are at most four assignments with first coordinate 1 to test: row echelon pivot coordinates determine the vector, pivot 0 must be present, and at most two remaining pivot choices are bits. Output is therefore always $\bot$ or a witness. A record creation, result, or difference touches $O(K_1N_\star+n)$ field elements, since a source-group record uses at most $K_1$ length-$(N_\star+1)$ vectors or $6A_c$ values, and the pairings compute six such combined sketch vectors. For a pairing, forming the inner products in the G2 record or summing per left leg and combining the G1 vectors uses $O(K_1N_\star+n)$ operations. A test uses $O(N_\star)$ for elimination with at most three rows and $O(N_\star+|S|)$ to generate and check the constant number of candidates. Initialization samples $6A_c(N_\star+1)$ field values, enters the $L$ labels as records whose vectors are materialized on first use, and uses $O(nN+L)$ time. There are at most four tests per result. Thus the extractor uses $O((Q+1)(nN+|S|)+L)$ time because $K_1\le n$ and $N_\star\ge1$.

The reduction on input a uniform $A\in R_q^{k\times\ell}$ samples the seed and programs the raw seed-oracle answers on columns $1,\ldots,\ell$ as $E(A_{ij})$. It samples every other answer lazily as an independent uniform tuple, including column zero, and returns the same tuple on repeated queries. Thus each programmed conceptual coefficient entry is exactly $A_{ij}$, and the raw tuple law is the same as in encryption by invertibility of $E$. If the challenge is supplied in the coefficient representation, the reduction performs these forward transforms once during its initialization. This costs $O(k(\ell+1)d_R^2)$ field operations, within $O(nD)$ for the fixed-degree scored branch because $kd_R\le n$, $\ell+1\le N+476\le D$, and $d_R$ is guarded by C5. This term belongs to $C_R$. It samples encryption coins as specified, produces the ciphertext for $m_b$, and simulates all generic labels and names and random oracles by the protected lazy tables. It runs $\mathcal A$ once. The extraction steps use the answered generic transcript without its output or the random-oracle query transcript, while the lazy tables implement exactly the direct oracle law. Because the programmed entries are jointly independent uniform ring elements for uniform $A$, all oracle answers including entries at the selected seed have exactly the joint law of the experiment. Private evaluation points are sampled independently of the run.

The reduction keeps records evaluated at its private test point, using the protected rules for guessed operands and for existing records. It tries the first GT result whose label has an existing record of different private value, using the difference expression, and also the target label's record if present. For each tried expression it computes three independent gradient vectors in the plain sector at private recovery points, tests their span for a kernel vector, and applies Euclidean LIFT with radius $B_{\rm E}$ if there is such a vector, making the selection specified in Amendment msis_bound. An output from LIFT is a short multiple of that kernel vector. The coefficient of $T^0$ in $z(v)$ is $v_0$. Slots 2 through 3295 give the uniform $A$ equations on the packed input when $v_0=0$. Slot one gives $H^\top v=0$. Thus a nonzero kernel vector has $v_0=0$ and satisfies $A\hat v=0$. Its short multiple has $x_0=0$ and $\|x\|_2\le B_{\rm E}$ by that lifting algorithm. Reduction and packing commute, and packing preserves all ordinary and tag coordinates by Amendment ell and adds only zeros. This packs the output into a nonzero Euclidean-norm-at-most-$B_{\rm E}$ solution to $A\hat x=0$, exactly for the challenge whose rank, columns, bound, and norm are costed by M1. If no such output is found the reduction returns $\bot$. Denote its success probability by $s_b$. The cost is $t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT}$ with $Q_H$ the maximum per-oracle query count, $C_R=O((N_\star+n)D+\mu)$ for the fixed simulation setup and postprocessing, and $T_{\rm LIFT}$ the time of the lifting step. The reduction-time argument in C7 proves this reduction-time bound on the revised lists, including the original private record and gradient loop costs and the new fixed setup. The inverse conditions and comparison count do not enter those time calculations. The Euclidean lifting-time proof in Amendment msis_bound applies since $2B_{\rm E}<q$ and $B_{\rm E}^4<q^3$ by (I6). In particular the cost is $t+O(Q+d_R Q_H+\mu)+\operatorname{poly}(D,\log q)$ using $n,N_\star\le D$.

Here is how the first-mark bounds apply to these algorithms. The degree and view for the new field encoding and the needed gradient formula are derived above. The record invariant uses no inverse premise: setting all guesses to zero commutes with additions and pairings, and before the first mark every reused label comes from formally equal expressions. Formally equal target expressions have identical stacks by the fiber equations applied to their difference for every field search vector. Thus their records also have equal sketches. A good mark's stack is usable with the first tie of Amendment C7 by the revised view. The mark is heavy by definition, so its rank is at most two by the shifted-sampler proof in Bsearch. The amended classification applies to every usable stack of dimension at most two with no kernel vector, including zero-corner marks. A kernel vector in its row space has coordinate 0 equal to zero, and its one-dimensional guessing probability is at least the stack's, by the protected guessing-probability lemma. The selection in Amendment msis_bound gives a short multiple at Euclidean radius $B_{\rm E}$. The amended LIFT therefore succeeds on that selected kernel vector.

At a first good difference mark its difference is formally nonzero, so the cleared polynomial is nonzero in the coins at some fixed search vector. This makes it a nonzero joint polynomial in coins and search coordinates. The private test uses independent uniform search coordinates and valid coins; the product-set bound gives failure probability at most $d_f/(q-D)$. Earlier formal equalities are equalities at every private point by the record invariant, so outside this failure the reduction picks exactly this difference. The degree bound and the uniform valid coin ranges give probability at most $\varepsilon_f$ for this failure. For a first good key mark the target record already has its expression by the record invariant and persists. Name negatives are target-group results and receive the same private and sketch tests. For a recognized good mark, the coefficient-vanishing and derivative calculation of the algebraic view subsection place each sector gradient in that sector row space. There is no nonzero alpha stack. For any proper subspace of the mark row space choose a linear form zero on the subspace and nonzero on the row space. Its value on one gradient, divided by $\pi$, is a polynomial of degree at most $2n+1$, using the seed-mode bound in the C7 degree ledger. This polynomial is nonzero because the products $s_{\rm X}L_a(\upsilon)R_{\rm leg}(\upsilon)y_i$ are independent across the two scales, the cells of each class, and the coordinates $i$. At least one coefficient is nonzero since the functional does not annihilate the row space spanned by the symmetric cell matrices. The valid values for the independent coin coordinates have sizes at least $q-D$, by the independent coin support argument. The polynomial root bound, with $q-D$ in place of $q$ in its proof, bounds the chance of failing to increase the span while it is proper. Three independent points and rank at most two give failure at most $3(2n+1)/(q-D)\le\varepsilon_f$, by $2n\le D$ and the formula for $\varepsilon_f$. Thus on a good first mark with a kernel vector, except for the two exceptional events just bounded, the reduction finds a kernel vector in the appropriate span, and produces the MSIS output. The unconditional probability of such a mark is at most $s_b+2\varepsilon_f$.

For a good first mark with no kernel vector, the first-tie classification proved in Amendment C7 gives an extended witness in its row space. Its ordinary projection satisfies the external system. In that sector the linear map from a tuple of probes to $\sum_c W_cv_c$ has image the row space, as each matrix is symmetric and the sum of its images is the row space of the stack. Uniform independent probe tuples give three independent uniform vectors in this space, even conditional on the run. In dimension $a\le2$, the chance of failing to span is bounded by $\sum_{j=0}^{a-1}q^{j-3}<2/q$: equivalently the $a$ rows of the random $a$-by-3 coordinate matrix are independent uniform three-dimensional vectors and the next row falls in the span of $j$ independent previous rows with probability $q^{j-3}$. At a difference mark the extractor tests the record difference. If the old entry is a pure guess, a guess-free difference requires the result to contain that same guessed variable with coefficient one. The label has therefore been used in an answered call, possibly the current call, and has a zero record by the test. At a key mark it tests the record of the result that obtained the target label. An initially received record has zero stack and thus is no good mark. These facts from the record invariant show that if the sampled vectors span, the witness is among the assignments tested. So the probability of a good first mark with no kernel vector and with extractor failure is at most $2/q$.

Let $u=2Q+2$. Every target query run has a first mark. The protected initial and guessed-mark estimates and the charged-mark estimate of Amendment Ncmp bound their three probabilities by
\[
\left(\binom{L_1}{2}+\binom{L_2}{2}+\binom{L_T}{2}\right)\varepsilon_f,\quad
N_{\rm cmp}(u)(\theta+\varepsilon_f)
+\left(\binom{L+3u}{2}+L+3u\right)\varepsilon_f,\quad
2^\lambda/N_{\rm free},
\]
respectively. These estimates concern the same sampler, oracle and record laws and use only the already checked view and degree properties, budget, and label counts. Together with the two good-mark cases they cover the event of a target key query and no witness. Their sum is at most $s_b+E(u)$: the good-mark excess is $2\varepsilon_f+2/q\le (8u+8)\varepsilon_f$, using $\varepsilon_f\ge1/q$; the remaining terms of $E$ are nonnegative and its guess term contains $2^\lambda/N_{\rm free}$. By (P5) and the generic-ledger implication of Amendment Ncmp $E(2Q+2)\le(Q+1)/2^\lambda$. Hence for each $b$ the target-query and no-witness probability is at most $(Q+1)/2^\lambda+s_b$, with exactly the stated oracle budgets and one MSIS instance. This proves Theorem 5.9 with its extraction time and soundness as above.
