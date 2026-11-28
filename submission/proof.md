# Praxis with a Euclidean coefficient-norm SIS reduction

Throughout the proof $N$ is the protected external variable count and $N_\star=N+3$ is the number of internally sampled box coordinates. The three internal Boolean coordinates do not change which external witness relation is encrypted. The construction, coefficient placement and probabilities for the amended model follow.

## Amendment C5

The complete replacement predicate in the protected evaluator’s expression language is

```text
ring_mode == dR and dR == 1 and ring_log == 0 and lam == 100 and N == 391693 and nu == 2048 and nc == 1692 and is_int(pack_digits) and 1 <= pack_digits and pack_digits <= dR and dR <= 4*pack_digits and is_int(form_pad) and form_pad == 2 and n == 3296 and K1 == 103 and K2 == 16 and J <= 28 and matrix_coeffs >= 60000000 and dR*((ell+1)*(3*floor(k/2)+2*(k%2))+2*floor(k/2)) + 2*D+N+nc+32+(2*K1+6*K2+9)*(N+4)+2*K2 + (Delta-Delta/nu+2*ceil((D-1)/nu)+16)+(J+1)*(3*n/2)+C_mask + 2*(N+4) + 70*(n+J+1)+10000+189336+100+16976400 <= 3*matrix_coeffs
```

Write $d=d_R$, $h_R=\mathrm{ring\_log}$, $p=\mathrm{pack\_digits}$, $p_f=\mathrm{form\_pad}$, $A_c=3n/2$, $S_0=\lceil(D-1)/\nu\rceil$, and $m=k(\ell+1)d$. Put $J_Q=\lceil(D-1)/\Delta\rceil$, $J_R=\lceil\nu n_{\mathsf c}/\Delta\rceil$, and $J=J_Q+J_R$.

Require $\mathrm{ring\_mode}=d_R=1$, $h_R=0$, $\lambda=100$, $N=391693$, $\nu=2048$, $n_{\mathsf c}=1692$, $p,p_f\in\mathbb Z$, $1\le p\le d_R\le4p$, $p_f=2$, $n=3296$, $K_1=103$, $K_2=16$, $J\le28$ and $m\ge60000000$. The scalar arithmetic guard is $W+V\le 3m$, where $W$ and $V$ are the following integers:
\[
 W=d\big((\ell+1)(3\lfloor k/2\rfloor+2(k\bmod 2))+2\lfloor k/2\rfloor\big)
\]
\[
 \begin{split}
 V={}&2D+N+n_{\mathsf c}+32+(2K_1+6K_2+9)(N+4)+2K_2\\
    &+(\Delta-\Delta/\nu+2S_0+16)+(J+1)A_c+C_{\rm mask}\\
    &+2(N+4)+70(n+J+1)+10000+189336+100+16976400 .
 \end{split}
\]

The degree-one ring is $\mathbb Z$ with unit basis $(1)$ and reduction $\mathbb F_q$. Take evaluation, its inverse and transposes to be identities. Each seed-oracle entry is a uniform independent scalar, reused on repeated queries. The MSIS challenge programs the nonconstant columns by their scalars, and column zero is independent. No split-basis conversions are needed. The two mask products use the scalar row pairs in $W$. The extra terms in $V$ cover two fixed-row products per coordinate and the C6 coefficient support.

## Amendment I3

The complete replacement predicate in the protected evaluator’s expression language is

```text
Lambda1 >= 2*sqrt(3)*R_tr*sqrt((N+3)) and Lambda2 >= sqrt(2)*pi*R_tr**2*(N+3) and Lambda3 >= 20*pi*R_tr**3*(N+3)*sqrt((N+3))/(9*sqrt(2)) and ((268795533652957395290994903752611686312386306685973/728739348480000000000000000000000000000000000000000) < 3/8 and (193178138124879233384662258120225049999/530841600000000000000000000000000000000) < 3/8 and (4273360850532528128749/11520000000000000000000) < 3/8 and (23355331333/64000000000) < 3/8 and (62868110800857233285505570018728339/172800000000000000000000000000000000) < 3/8 and (534037487830056252991/1440000000000000000000) < 3/8 and (2918665667/8000000000) < 3/8 and (8068872751/24000000000) < 3/8 and (1537110278021778707583773262616958039809/760320000000000000000000000000000000000000) < 21/10000 and (25311816235351250399992797301/18144000000000000000000000000000) < 21/10000 and (10521250834167/80000000000000000) < 21/10000 and (61946188111132350903435533/44296875000000000000000000000) < 21/10000 and (996250626251/7500000000000000) < 21/10000 and 20631745501/24000000000 < 87/100 and 4*(3+(299/500)*(461/1000))**2 < 43 and (7/2)**2*(1+1/2**29)**4*43 < (2869/125)**2 and 14**2*(1+1/2**29)**4*43 < 92**2)
```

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

### Checked finite circular comparisons

At period $7/2$ and window width $1001\nu_0/1000$, the CDF endpoint formula gives the first eight I3 fractions. In order, phase one excludes $(13,0),(9,1),(4,2),(0,3)$ and phase two excludes $(10,0),(5,1),(1,2),(0,3)$, counting units then doubles. The next five fractions check the nonzero discarded tails in the order of maximal tuples in msis_bound. The next comparison is the three-unit extra arc test. The last three check the tile secant and squared covolume factors.

## Amendment I4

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
The I3 growth proof uses these unchanged inequalities and amended $H_3$. The upper range gives $\sqrt g\le2^{10}2^{\lambda/4}$ for expected group work $O(2^{\lambda/4}N_\star^{1/4})$.

## Amendment H3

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

The prefix expansion gives $m(\Theta)h\le g^{-3}\xi_{\rm tr}(1+h/g)\le g^{-3}\Gamma_3$ by I4. This establishes rank-three regularity at the amended height used by I6 and msis_bound.

## Amendment I6

The complete replacement predicate in the protected evaluator’s expression language is

```text
(2*beta < q and H1 <= beta and 4*H2*q <= 3*beta**2 and 2509*floor(H3)*q**2 <= 1000*beta**3) and R_tr == 20 and g >= 2**55 and (N+3)*16777216 <= g and H3*16777216 <= g and H2**10 < g**19 and 1000*eps_tr <= mu_tr and g**4*mu_tr >= 10000 and is_int(beta_sis) and 1 <= beta_sis and 2*beta_sis < q and 24*beta_sis**4 < q**3 and beta_sis*g**2*mu_tr >= sqrt(N+3)*Gamma1 and beta_sis**2*g**2*mu_tr >= (165641792463/6250000000)*q and g**3*mu_tr >= 6291457/16777216 and g >= 2**64 and H1 < g**4 and beta_sis*g*mu_tr >= 10476000 and g%2520 == 0 and 1000000000000000000000*g**2*mu_tr <= 2869/125 and eps_tr*g**3 <= 1/2**42 and 64*(N+3)*2**29 <= g
```

Replace (I6) by the conjunction
\[
 2\beta<q,\quad H_1\le\beta,\quad
 4H_2q\le3\beta^2,\quad 2509\lfloor H_3\rfloor q^2\le1000\beta^3.
\]
The inverse proof uses amended (I3), (I4) and H3. The height definitions H1 and H2 and conditions (I1), (I2) and (I5) retain their meanings.

### Dependence on the inverse conditions

In `blob:admissibility`, (P3) now requires the inverse-theorem conditions with the displayed (I6). The other admissibility conditions are identical, including (P4). The boxes, fibers, densities, saturation, height, and regularity in `blob:lattices` depend on the box, the basis, the field and the $\Gamma_d$, with no dependence on $\beta$. The ellipsoid of `blob:trimming` uses only $g,R_{\mathrm{tr}}$ and the basis. The following lemmas retain their contracts and arguments.

- In `lem:prefix`, the prefix saturation, indices, and fiber count use the integral basis and $g$. The estimate for a step of index below $g$ uses (I1), and the rank-three height and regularity use (I2) and (I4). They involve no short-vector bound.
- In `lem:trim`, the moment-generating-function bound for the independent uniform entries is applied to a linear image of the box and then Markov's inequality is applied with the threshold $R_{\mathrm{tr}}^2$. The loss condition used is precisely the exponential inequality in (I2).
- In `lem:sparse`, a trimming ellipsoid is projected along the normal constraints and lattice points in the projection are bounded by its volume and the lattice index. The conversion of the volume estimate to the constants uses (I3). The new (I6) is absent from both estimates and their proofs. The sharper geometric constant from the separate (I3) amendment is proved in that section.
- In `lem:regularize`, the downward induction uses the trimming loss, the prefix lattice inequalities, and the projected density–height bound. Promotion can only reach rank three by the inequality $g^{-4}<\mu_{\mathrm{tr}}$ from (I5). The growth bounds in (I4) suffice for the final prefix. Neither a bound on a short multiple nor (I6) enters the induction.

The prefix estimates, trimming, sparse projection, and regularization used below are proved in I3, and the rank-three height bound is proved in H3. A saturated lattice of rank one or two with density at least the threshold has the respective unchanged height bound from regularity, as explained in I4.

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

Write $B_{\rm E}=\mathrm{beta\_sis}$, $N_\star=N+3$, $\mu=\mu_{\rm tr}$ and $e=\varepsilon_{\rm tr}$. The full I6 predicate is displayed above. Its Euclidean constants are $C_2=2869/125$, $C_{2,\rm all}=92$ and $C_1=10476000$. Amendment msis_bound proves the short-multiple conclusion.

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

Set $p=\mathrm{pack\_digits}$ and $\ell=\lceil N/p\rceil+3$. Divide the ordinary coordinates into successive blocks of $p$, padding the final block with zeros. Place each block in positions zero through $p-1$ of its ring column and zero-fill other positions. The range $1\le p\le d_R$ from C5 provides these distinct positions. Put each of the three tag coordinates in the constant position of its own separate following column. Column zero takes the independent homogeneous entry. All matrix columns have uniform independent entries in the ring.

The placement is injective, preserves coefficient Euclidean norm, and commutes with reduction and field scaling. The first two slots are $v_0$ and the fixed form of n. The remaining slots contain the matrix coefficient list. A form-kernel vector has $v_0=0$, vanishes on the fixed form and has $A\hat v=0$. Thus the short multiple used by the reduction packs to a nonzero solution of the same norm to the uniform Module-SIS problem with dimensions $kd_R,\ell d_R$. For any fixed tag variant of an external witness, condition on all columns except column zero. Since its homogeneous coordinate is one, the independent uniform column zero adds a uniform coefficient vector to the remaining fixed vector. Consequently each form value is uniform on the affine space where slot zero is one, slot one is the prescribed $H(v)$ for that tag variant, and the last 3294 slots are free. 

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
n == 3296 and seed_mode == 1 and seed_degree == 103 and n/seed_degree == 32 and (q-1)%32 == 0 and 2*n <= D and Delta >= n+3 and dec_pairings <= 1100 and 300000+300*(20*508+400+1100)+144*1300 == 3985200 and 6*(800000-(10001/10000)*4353)>3995201
```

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

The complete replacement predicate in the protected evaluator’s expression language is

```text
base_degree == 1 and base_left == 1 and base_right == 1 and scalar_rel == 1 and K1 >= 1 and K2 >= 1 and 2*K1*K2 == n and mask_stride == 1 and C_mask == 42713 and ((618357/1953125)*(1-(30752/1171875)*(1-(46128/1953125)*(1-(30752/1640625)*(1-(53816/3515625)*(1-(276768/21484375)*(1-(169136/15234375)*(1-(399776/41015625)*(1))))))))>308483285/10**9 and (564770307/625000000)*(1-(18037009/84375000)*(1-(18037009/93750000)*(1-(18037009/118125000)*(1-(126259063/1012500000)*(1-(18037009/171875000)*(1-(198407099/2193750000)*(1)))))))<742591559/10**9 and 1-(1249251/3875000)*(308483285/10**9)+(155609099/180187500)*(742591559/10**9)-(78/775)*(368737832/10**9)+(7/775)*(210086265/10**9) == (542953022606858927/360375000000000000) and (1113553/10**6)**2 > 31/25 and (1113553/10**6)*((542953022606858927/360375000000000000)+(17/5)/(150000*(31/25))) < 83887/50000) and (N+4 < 2**19 and g+1 < 2**71 and 16*20*2**90*11/2**104 < 1/4)
```

Require $\mathrm{base\_degree}=\mathrm{base\_left}=\mathrm{base\_right}=\mathrm{scalar\_rel}=1$, $K_1,K_2\ge1$, and $2K_1K_2=n$. Require $\mathrm{mask\_stride}=1$ and $C_{\rm mask}=42713$. This is the one-variable grid. Write $e=A_H=B_H=1$ and $h=n$ when using field-degree notation. There are $A_c=3K_1K_2=3n/2$ cells, indexed by a left leg $a$ with $0\le a<K_1$ and a right leg $(b,\mathrm X)$, $0\le b<K_2$, $\mathrm X\in\{\mathrm E,\mathrm O,\mathrm V\}$. Write $p_X=\mathbf1_{\mathrm X=\mathrm O}$. Set $\lambda_a=2K_2a$, $k_{\mathrm{leg}}=2b+p_X$. Put $k_c=\lambda_a+k_{\mathrm{leg}}$. For E and O the cell weight is the coefficient of $T^{k_c}$ in $U=z(w)\sigma^{n/2-1}(z(w))$; for V use $V=z(w)\sigma^{n/2}(z(w))$. The half-turn fixes $V$ so only even powers occur there. For the appropriate parity $p_X$, divide $(k_c-p_X)/2$ by $K_2$. Its quotient $a$ and remainder $b$ recover the two digits and cover each slot exactly once. The key cell is $a=b=0,\mathrm X=\mathrm E$, with weight the constant coefficient of $U$.

### Factor masks and publication

Use the centered sampler in the internal dimension and the following independent primitive scalar coins. The evaluation coin $\upsilon$ is uniform nonzero, the scalars $\pi,s_{\mathrm U},s_{\mathrm V},\zeta_0,\zeta_1,\zeta'',\eta,\Omega_{22},\alpha$ are independent uniform nonzero, $\Omega_{12}$ and the coordinates $y_i$ are independent uniform scalars, and $\tau$ is uniform off the evaluation points. Sample $\varepsilon$ uniformly from the field excluding $0,-1$. Define the derived nonzero scales $(\eta_1,\eta_2,\eta_3)=\eta(1,\varepsilon^2,\varepsilon^4)$. All primitive scalar coin ranges, including that of $\eta$, are independently sampled. Let $F_x(T)$ be the reduced representative of $\sigma^{n/2+1}(T^x)$, computed by C6. Write $z_-,z_\circ,z_+$ for the reduced vectors of linear form coefficients at Frobenius powers $n/2-1,n/2,n/2+1$, respectively, evaluating at $\upsilon$ when used as scalars. Set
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

The ordinary left digit has degree at most $n-2K_2$. The conjugated left digit degree is at most $L_\sigma=3264$. Indeed the residue of $2K_2a$ modulo $r_H$ runs through multiples of $d_0=\gcd(2K_2,r_H)$ since $K_1\ge r_H/d_0$. Every conjugate representative in this residue has degree at most $n-r_H$ plus the residue. Similarly the conjugated right digit degree is at most $R_\sigma=3295$ by its initial contiguous exponents and the same support bound. The ordinary right digit degree is at most $2K_2-1$ on U, or $2K_2-2$ on V.

At degrees 0, 2 and 4 the ordinary product degree is at most $2n-2$, and the conjugate product at 2 and 4 at most $L_\sigma+R_\sigma+n-1$. After exact monic division, the three coefficient-list lengths are $n-1,P,P$ where $P=\max(n-1,L_\sigma+R_\sigma)$. At 1 and 3 the lists are the sums or differences of products of lengths at most $L_\sigma+2K_2-1+n$ and $2n-2K_2+R_\sigma$. Their common length can therefore be taken as their maximum $H$. At 5 the length is $L_\sigma+2K_2-2+n$ since only the ordinary V right digits are used.

For each $i=0,1,\ldots,5$, publish one G2 list indexed by consecutive $a\ge0$ up to its length minus one. Its exponents are $(\pi\eta/\zeta'')\varepsilon^i\upsilon^a$ times $P_T(\upsilon)$ at the three even indices and times one at the three odd indices. Decryption sums or subtracts the scalar polynomial coefficients in each merged odd list, divides the even polynomials exactly, uses the resulting six coefficient lists in one signed MSM, and pairs its result with the witness-summed Y column. The result is exactly the total mask exponent; subtract it from the matched factor pairs. Padding of a coefficient list with zeros or unused high positions does not affect equality. The signed scalar coefficient operations take only additions. The six lengths in order are $3295,9855,6559,9855,6559,6590$ and their sum is $42713=C_{\rm mask}$. The exponents have degree in $\upsilon$ at most $3n-3$, including the modulus factor. In formal comparisons, degree 0, 2 or 4 in the part linear in $\eta$ is now affected only by the corresponding modulus-multiple list and the corresponding actual tie. The coefficient comparison below applies to every stack in the view, with no change of rank or density hypotheses.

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
 =d\big((\ell+1)(3\lfloor k/2\rfloor+2(k\bmod2))+2\lfloor k/2\rfloor\big)=W.
\]
The two output products use the same uniform ring entries as the programmed instance. The resulting two form coefficient vectors are exactly $A_\eta,B_\eta$, with the known homogeneous and fixed form contributions. Their transposed scalar weights at slot one multiply the known $H_i$ from n, costing at most $2(N+4)$ products for the two output vectors. Form $C_\eta$ by its linear combination using the two precomputed ratios $\eta_3/\eta_2,\eta_1/\eta_2$, at two multiplications per input coordinate.

Partition the QAP roots into the $N+5$ Booleanity and key singleton factors and $n_{\mathsf c}$ constraint cosets. Their vanishing factors at $\tau$ are respectively $\tau-p$ and $\tau^\nu-a^\nu$ for a coset represented by $a$. Compute $\tau^{2^j}$ for $1\le j\le11$ by successive squaring. On the list of $b=N+5+n_{\mathsf c}$ factor values, ordered with singletons first, use prefix and suffix products to get their product and their outer complements. Prefix values through the singleton group and the whole list give $Z_0(\tau)$ and $Z_*(\tau)$. A first value and an end complement can be copied without multiplying by one. The full prefix uses $b-1$ products, the suffix excluding its unused first product uses $b-2$, and the $b-2$ interior complement products supply the rest. At a coset node of size $2^j$, split it into its two child cosets of size $2^{j-1}$. Each child's vanishing evaluation is the precomputed power $\tau^{2^{j-1}}$ minus the corresponding public power of a representative. The two child complements are the outer complement at the parent times the sibling vanishing evaluation. With two multiplications per internal node of a $\nu$-leaf tree, this provides all $Z_*(\tau)/(\tau-p)$ using $2(\nu-1)n_{\mathsf c}$ products after the outer pass. At $\rho$ the complement is $Z(\tau)$. The sum of all products is at most $3b-5+11+2(\nu-1)n_{\mathsf c}=2D+N+n_{\mathsf c}+11$, which fits the $2D+N+n_{\mathsf c}+16$ term. The public QAP coefficients at $p$ are encoded with the fixed multiplier $1/Z_*'(p)$. Multiplying an encoded point coefficient by its cofactor now makes the exact Lagrange contribution with one multiplication. The nine new Booleanity coefficients and the five entries at $\rho$ are covered by the sixteen-multiplication allowance below. All these scalars are over $\mathbb F_q$.

The G1 factor computations use at most $(2K_1+3)(N+4)$ multiplications, including the shared hidden-basis scalar $\Omega_{12}y_i+\Omega_{22}A_i$, the two per-left-scale exponents and the extra Y-column scaling. In G2 put $U_i=B_i(\tau)-y_i$ and $V_i=r_i+A_i(\tau)-(\Omega_{12}/\Omega_{22})U_i$. Prepare $V_{\rm U}=s_{\rm U}V+A_\eta$ and $V_{\rm V}=s_{\rm V}V+C_\eta$. Computing $V$ and these vectors takes three multiplications per coordinate. With the two for $C_\eta$ this is five per coordinate. Precompute $V_{\rm U}B_\eta$ once per coordinate and the product $ab$ for each E/O leg, where $a=\upsilon^{k_{\rm leg}}$ and $b=-\varepsilon^{-1}F_{k_{\rm leg}}(\upsilon)$. The identity
\[
 aV_{\rm U}+bB_\eta=(V_{\rm U}+b)(B_\eta+a)-V_{\rm U}B_\eta-ab
\]
then gives one product per first U coordinate. The V first coordinate uses $\upsilon^{k_{\rm leg}}V_{\rm V}$, and the second coordinate for each leg uses $(s_{\rm leg}/\Omega_{22})U$. The right products thus cost at most $(6K_2+6)(N+4)+2K_2$, including the five shared products and one shared cross product per coordinate. The left bound is $(2K_1+3)(N+4)$, giving the grouped term of C5.

### Reused scale factors for the published source exponents

For the sparse powers of Amendment n1, start at the already sampled exponent $\zeta_0$. Compute $\tau^\nu$ by eleven squarings, including $\tau^2$. Advance the sparse base exponent by repeated multiplication by $\tau^\nu$. For each sparse entry also obtain the shifted entry with one multiplication by $\tau$. Together these use at most $2S_0-1$ further products. For the non-sparse list start at $\zeta_1\tau$. The gap between consecutive allowed exponents is one, except at a skipped multiple of $\nu$ where it is two. Multiply the current exponent by the already available $\tau$ or $\tau^2$ accordingly. At most $\Delta-\Delta/\nu$ further products therefore produce that list including its initial exponent. The total for both lists is at most $\Delta-\Delta/\nu+2S_0+16$. This produces the same scalar exponents with the scale factors retained throughout; each transmitted element still takes its own fixed-base generator multiplication. These recurrences also hold at $\tau=0$.

The key and non-key sparse right constants and the $J_Q+J_R$ quotient and remainder right constants are prepared once. Each associated right exponent multiplies its $\gamma_c$ by the corresponding constant, at one multiplication per slot. The search exponents are the precomputed leg scales. The mask power list uses the tabulated powers of $\upsilon$ multiplied by the constant for each of the six scalar degrees, including the monic-modulus factor exactly at degrees zero, two and four, with one multiplication per slot after combining these constants. The optional generator repeat adds no exponent work.





For the tag data of n1, obtain $L_1,L_2,L_3,L_\rho$ from the coordinate and key evaluation. The five fixed quotient numerators cost at most two products each. Their scaled first entries take at most two products each and their shifted copies one each. Including the fixed key factor, this fits 100 products. There is no direction-specific transmitted right list, and the other direction data are public system polynomials.

The fixed scalar tables and tower representatives use at most $70(n+J+1)+16976400$ multiplications. In particular the preceding Frobenius-table evaluations and the two combined weight arrays use at most $2n s_0+4n$ multiplications outside the coefficient-ring transformations already counted, and the $\upsilon$ power list uses at most $3n$. The conjugate digit evaluations use at most $s_0$ products each and at most $n s_0$ in total. The left, right and cell scale tables use at most $10(2K_1+3K_2+A_c)<35n$. Reuse the already computed $\tau^\nu$ and obtain $h=(\tau^\nu)^{\Delta/\nu}$ by binary powering. Here $1\le\Delta/\nu\le D<q<2^{254}$, so at most 508 scalar products suffice. Start the two lists with $Z_*(\tau)/\zeta_1$ and $Z_0(\tau)/\zeta_1$ using the cached inverse, and multiply the preceding value by $h$ in the next $J_Q-1$ or $J_R-1$ slots. The two sparse right constants use two more multiplications with the cached inverse of $\zeta_0$. This totals at most $J+510\le2J+600$, including at $\tau=0$ by starting with the specified constants. Evaluate the monic form modulus by Horner's rule with $n$ products. Compute the powers of $\varepsilon$ from degree zero through degree five in four products after copying one and $\varepsilon$. Combine $\pi\eta/\zeta''$ with that power and, for the three even degrees, the evaluated modulus. Form $\eta_2$ and $\eta_3$ using two more products. The common scale and the six list constants, including those powers and the two derived mask scales, use at most 32 products including their reuse in the weights. The final powers of $\upsilon$ are charged per slot as above. The cofactor at $\rho$ times the public inverse derivative gives $L_\rho(\tau)$ in one product, then multiply by $\gamma_{\rm key}$ and finally by $\alpha$ for two more. The tag constants and shifts are covered by the preceding shared direction count. Thus the modulus, grade and key calculations take at most $n+35<10(n+J+10)$ multiplications. The remaining per-n coefficient is at most 52 besides $3n s_0$, with at most $12J+700$ further multiplications. This fits $70(n+J+1)+16976400$ since $n\ge3072$. Invert the bounded list of scale denominators, including $\varepsilon,\Omega_{22},\zeta_0,\zeta_1,\zeta'',\eta_2$ and the common $Z_*(\tau)$ used in n1. At most ten inversions and the additional fixed products are covered by 10,000 multiplications at the protected prime. All other operations for these arrays are additions, subtraction, or selection of entries.

The remaining finite scalar encryption terms sum to at most $V$ of C5. They include the cofactor products, shared mask forms, left and right factor multiplications, scaled power recurrences, the $(J+1)A_c+C_{\rm mask}$ correction slots, the fixed table and inversion allowances including the tower representatives, the bound $100$ for the fixed tag data, and the target exponentiations. Both target-group exponentiations use the same generator. Compute its multiples $2,\ldots,7$ with six successive products, and share that table. In each exponentiation scan 85 groups of three bits of its canonical 254-bit scalar, padding on the left. For every group use three squarings and at most one table product. Hence the two exponents and table use at most $6+2(85)(4)=686$ target-field products. At $276$ base-field multiplications per product, proved in Amendment search_spread, this costs at most $189336$ multiplications. The matrix bound includes both transforms, so there is no second conversion charge. The guard $W+V\le3m$ bounds the combined work throughout the admitted domain. Therefore the finite encryption uses at most $S_{\rm nz}+3m$ field multiplications, and the independently charged fixed-base source-group operations are exactly the ones on the published exponents.

### Efficiency, setup and Corollary 5.8

The count amendments price every output of setup D. Each algorithm queries the seed once per entry and the key at most once. All tag variants reuse the matrix. C5 uses $O(k(\ell+1)d_R)$ ring work, C6 and C7 use $O(n^2+n\log n)=O(n\log n)$ at the guarded dimensions, and n1 uses the stated interpolation and quotient algorithms. Setup references the fixed tables and scans the system for the D and n1 encodings in $O(|S|+D\log D+\log q)$ time.

Use the new branch on the scored domain at $(\lambda,N)$ and the original selector elsewhere. For linear-size systems in the designated subgroup with $N\ge\lambda^2$, the original four scales are $\lambda N$, $\lambda^2 N/\log\lambda$, $\lambda N\log\lambda$ and $2^{\lambda/4}N^{1/4}$. Divide the uniform finite bounds of this branch by those positive quantities at its fixed $(\lambda,N)$ and take maxima with the original constants. Targets covers every admissible prescribed placement.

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

The rank and inverse clauses of $\mathrm{lem:heavy}$ are proved in Amendment msis_bound. For the packing clause, write $x\bmod q=a v$, $a\ne0$, for the kernel vector $v$. In either shortness convention $x_0=0$ since $v_0=0$ and $|x_0|<q$. Packing copies each of the $N_\star$ coordinates once and inserts zeros. It commutes with reduction, so $A\hat x=aA\hat v=0\bmod q$. For every infinity-short $x$ this gives $0<\|\hat x\|_\infty=\|x\|_\infty\le\beta$. For every Euclidean-short $x$ it gives $0<\|\hat x\|_2=\|x\|_2\le B_{\rm E}$. Only the second problem is costed.

### Degree, view and recovery gradients

Fix the seeded matrix and hence the form coefficients. For source exponents $a$ in G1 and $b$ in G2 include their generators. A guess-free target expression is
\[
 \mathsf E=\sum_{a,b}D_{ab}\,a b+D_K\alpha\kappa .
\]
The coefficients are fixed scalars. No source exponent uses $\alpha$. The factor $\varpi=\Omega_{22}\zeta_0\zeta_1\zeta''\varepsilon$ clears all denominators in every paired product. For degree accounting put $e_*=1$, since C6 uses one-variable representatives of degree below the form dimension. The degree of $\pi_a$ is at most $n+e_*$: the ordinary and conjugated left degrees are each at most $n-1$ and the two independent scalar factors are $\pi,\varepsilon$. The QAP factors have degree below $D$, and the hidden-basis matrix supplies at most one further factor. The sparse and shifted G1 powers have degree at most $D$ including scale, and the Y exponent has degree two. The fixed degree bound for G1 is therefore $d_1=D+n+2+e_*$. The degree of $\gamma_c$ is at most $n+2+2K_2$, since the right scale has ordinary degree at most $2K_2-1$ plus its one independent scalar. The key scale still has degree three.

The cleared sparse correction bases, of polynomial degree at most $D$, have degree at most $D+n+8+2e_*K_2$, which is at most the combined-list bound below since $D\ge4$. For the non-sparse list the polynomial part has degree at most $2D-2$ by P1 and the chunk domain. The cell scale and remaining clearing factors give at most $2D+n+4+2e_*K_2$. The first and second right coordinates before the masks have degree at most $D+n+6+2e_*K_2$ after clearing, by $k_{\rm leg}\le n-1$, the degree below $D$ of the QAP polynomials and the linear hidden-basis inverse. Each right-mask term is a leg polynomial of degree at most $n-1$ in $\upsilon$ times a form of degree at most $n-1$, multiplied by $\eta\varepsilon^i$ with $0\le i\le4$. Its cleared degree is at most $2n+8$ including the five clearing factors. A cancellation basis has degree at most $3n-3$ in $\upsilon$, with scalar factors $\pi\eta\varepsilon^i/\zeta''$, $0\le i\le5$. After clearing $\zeta''$ and including the other four clearing factors its degree is at most $3n+8$. Search bases have cleared degree at most $n+5$. Since $2n\le D$, all G2 exponents after clearing fit $d_2=2D+n+6+2e_*K_2$. The cleared key terms fit $D+8$. The product degree before a guessed-operand factor is at most $d_1+d_2=3D+2n+8+e_*(2K_2+1)$. By C5, $K_1\ge K_2+1$. Thus this bound is at most $d_f=3D+2n+2K_1+7$. The extra guess factor of degree one and all listed separate bounds fit $(q-D)\varepsilon_f$ by its protected formula. The search coordinates enter only linearly, within the same degree bounds.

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


For search_spread C7 also checks its two directed distribution Taylor tests and the subsequent signed expectation, square-root and ordinary-anchor comparisons.

## Amendment P1

The complete replacement predicate in the protected evaluator’s expression language is

```text
Delta <= D and J == ceil((D-1)/Delta)+ceil(nu*nc/Delta) and Jp == 1 and Delta%nu == 0 and n <= D and ((19947/50000)*(1-(30752/390625)*(1-(15376/390625)*(1-(30752/1171875)*(1-(7688/390625)*(1-(30752/1953125)*(1-(15376/1171875)*(1-(30752/2734375)*(1))))))))>368737832/10**9 and (398943/1000000)*(1-(18037009/28125000)*(1-(18037009/56250000)*(1-(18037009/84375000)*(1-(18037009/112500000)*(1-(18037009/140625000)*(1-(18037009/168750000)*(1)))))))<210086265/10**9 and 4366287546897/610351562500000+143710016478847891941/13865791015625000000000+252559908757846180051/159733912500000000000000==10743306770856079/562500000000000000 and (31/25)*(10743306770856079/562500000000000000-5/2**24)>59/2500) and is_int(g) and g%2 == 0 and 36/q < 1/10**6 and 1/356+1/10**6 < 1/350
```

Require $\Delta\le D$, $J=\lceil(D-1)/\Delta\rceil+\lceil\nu n_{\mathsf c}/\Delta\rceil$, $J'=1$, $\nu\mid\Delta$, and $n\le D$. These are $J_Q$ quotient chunks of length $\Delta$ spanning $[0,D-1)$, and $J_R$ remainder chunks spanning $[0,\nu n_{\mathsf c})$. The quotient right multiplier has degree $D$; the remainder right multiplier has degree $D-\nu n_{\mathsf c}$. A complete allowed interval therefore produces terms of degrees at most $2D-2$ and $D-1$, respectively, when truncated at the supported coefficient lengths. The formal comparison permits every padded position. The ceiling definition gives $(J_Q-1)\Delta<D-1$. This bound on the integer highest quotient shift is at most $D-2$, so its right source polynomial part has degree at most $2D-2$. Likewise the highest remainder shift satisfies $(J_R-1)\Delta<\nu n_{\mathsf c}$, so its right source polynomial part has degree below $D$. The bounds in C7 apply before imposing any honest coefficient restrictions. All shifts are multiples of $\nu$.

P1 also checks the two directed density Taylor inequalities, the three summed contributions for the giant-saving integral and its rounded lower bound as derived in search_spread. Require even integer $g$ and $36/q<10^{-6}$, $1/356+10^{-6}<1/350$ for that section's returned-logarithm bound.

## Amendment n1

There are
\[
 n_1=(2K_1+1)(N+4)+2\lceil(D-1)/\nu\rceil+\Delta-\Delta/\nu+10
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

Put $U_*=(D-1)+\nu n_{\mathsf c}$. For $v_0=(w,0,0,t)$ the key corner is zero. By D the exact quotient $G_{\rm base}=P_{v_0}/Z_0$ is $Z_{\mathcal K} h+R_w$. Use ordinary monic division in each residue modulo $\nu$: since $Z_{\mathcal K}$ is in $\mathbb F_q[X^\nu]$, both the quotient and remainder operations preserve each residue. Write $h=h^0+h^1$ for its parts with zero and nonzero residue. The witness condition makes $R_w$ have only nonzero residues. The two sparse left operands are evaluations of $\zeta_0 h^0$ and $\zeta_0(X-\rho)h^0$ with the corresponding powers and the fixed $-\rho$ shift. For each full variant, apply the sparse adjustments above and pair against the weighted key and non-key lists $B_c^0$. Independently compute chunk MSMs of the coefficients of $h^1$ and $R_w$ into the existing non-sparse left powers. Add the selected direction operand $D^1_{i,j}$ to each quotient chunk and pair against the weighted $B^Q_{c,j}$ list. Pair the remainder chunks against the weighted $B^R_{c,j}$ list. Their sum evaluates $Z_* (h^1+\sum_i b_iQ_i^1)+Z_0R_w$, with cell weights and scales. Together with the sparse terms it provides exactly the polynomial subtractions required in each cell.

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
Indeed the partial fraction identity for $F/Z_*$ holds by evaluation at all QAP points, and multiplying each term by $X^M-1$ gives the geometric sum because $p^M=1$. Encode each public point coefficient with its fixed factor $1/Z_*'(p)$. After additions selected by the witness bits, multiply the aggregate value for each point by its fixed $1/p$ to obtain the exact transform input weight from the displayed identity. Both arrays take at most $2D<8$ million multiplications for this normalization. Encryption uses the same encoding and the cofactor product proved in C7.

For each polynomial use one length-$M$ transform for the coefficient array and one on each of the two cosets of $\mathcal H_M$ in $c\mathcal H_L$. Coefficient scaling costs at most $4M$ multiplications across both polynomials. Before adding the third tag, compute $G_w(x)$ on $c\mathcal H_M$: multiply the sum of the two numerators by $Z_*(x)/((x^M-1)U(x))$ and add the public correction $(L_1(x)+L_2(x)+c_*L_\rho(x))/U(x)$. Apply an inverse transform to the $M$ values and undo the shift. This takes $T(M)+3M$ products including inverse normalization. Each fixed quadratic $UA_i/Z_*$ has at most three coefficients, and $\deg G_w\le D-4$, so multiplying by both quadratics takes at most $6(D-3)$ products. The complete direction budget is $77\,667\,419$.

When $t=1$, add the precomputed numerator entries for tag three at each shifted point. Their values come from $F_{\rm tag,3}(x)(x^M-1)/Z_*(x)$ for $F=A,B$; no decryption multiplication is needed for adding a bit-selected fixed entry. At each shifted point multiply the two numerators and the fixed factor $Z_*^2/(LZ_0(X^M-1)^2)$. Apply the unnormalized inverse transform of length $L$ and undo the coset shift on the first $U_*$ coefficients. The degree is below $U_*<L$, so the recovered coefficients of $G_{\rm base}$ are exact. With $T(B)=B\log_2(B)/2-(B-1)$ nonunit radix-two twiddles at length $B$, this costs at most $2D+6T(M)+4M+2L+T(L)+U_*=388\,329\,020$, including input normalization.

In each residue modulo $\nu$, reverse the coefficient list of $G_{\rm base}$ at its padded upper degree, and convolve with the precomputed inverse of the reversed monic $Z_{\mathcal K}(X)$ viewed in the variable $X^\nu$. The first at most $S_0=1884$ coefficients, reversed back, give the quotient; this follows by comparing the highest terms in the division identity. Compute the remainder by subtracting the quotient times the fixed monic divisor. Reciprocal and divisor spectra both fit length 4096: the first product has length at most $2\cdot1884-1$ after truncating the reversed dividend, and the second at most $1884+1692$. Each fixed-kernel product needs a forward transform, an inverse transform, at most 4096 pointwise multiplications and at most 4096 inverse scalings. The total division charge is $2\nu(2T(4096)+8192)=201\,334\,784$. Public scalar tables depend on the setup points, have length $O(D)$ for the QAP transforms and add no ciphertext slots.

For the scalar matrix sum the ordinary and homogeneous columns selected by the witness bits, then read the three separate tag columns. These operations use additions; keep the conservative allowance $5k$ products. Place the four vectors in the form basis, summing the known slot-one coefficients selected by the Boolean witness and adding the fixed tag coefficients. C6 bounds each of their three Frobenius maps by $n s_0$ products, even charging the half-turn signs in that allowance. The eight variant vectors and their conjugates are assembled by sums.

For each variant compute the two products by ordinary convolutions of length 8192, which covers degrees below $2n$. At length $u$ each product costs at most $3T(u)+2u$ including normalization. Reduce each product by descending degree against $P_T=P_c(T^{r_H})$. There are at most $n$ leading terms to eliminate, each with at most $s_0$ fixed-coefficient products. Thus all weights cost at most
\[
12n s_0+16(3T(u)+2u+n s_0)=11930544 .
\]

For a full combination form $D_{\rm leg}=\sum_a\xi_{a,\rm leg}T^{\lambda_a}$ and $C_{\rm leg}=\sum_a\xi_{a,\rm leg}F_{\lambda_a}$ for each right leg. There are at most $K_1$ left digits per leg and at most $s_0$ monomials per conjugate digit. Their total is at most $7K_1K_2s_0$ products. Four of the six weighted aggregate leg polynomials use shifts and sums. The other two sum at most $2K_2$ products each with fixed conjugated right polynomials. For these sums transform each dynamic operand at length $b=16384$, multiply pointwise by the fixed public right spectrum and add the resulting spectra within each sum. Two inverse transforms recover the aggregate polynomials. Including their normalizations this takes at most $(4K_2+2)T(b)+(4K_2+2)b$. The nine forward transforms, twelve pointwise products and eight inverse transforms for the eight masks then cost at most $17T(b)+20b$. These transforms still compute the eight original coefficient contributions before merging. Add the two relevant pairs of coefficients at scalar degrees one and three to form the six lists. Those additions take no field multiplications. The selected length covers all the product supports below $3n$. The three exact quotient divisions by $P_T$ use at most $2n$ leading eliminations each, at most $s_0$ products per elimination. The full mask work is at most
\[
7K_1K_2s_0+(4K_2+19)T(b)+(4K_2+22)b+6n s_0=12793475 .
\]
The remaining arithmetic uses at most 1018 products for normalization and the fallback, since each inversion takes at most 508 by binary powering. The QAP costs sum to $388329020+77667419+201334784=667331223$. Including four masks the scalar bound is
\[
 667331223+11930544+4\cdot12793475+16475+1018=730453160 .
\]
This is below $632000000+m$ since $m=k(\ell+1)$ and $\ell=N+3$ by the unit packing. Search and group work are charged separately. Every transform length, fixed spectrum and form table is public and independent of the encryption coins.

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

**One search line and its actual result.** The revised line [full-search] receives the selected mode and the corresponding group operands. On the ordinary mode for the chosen triple, the public centers $c_0,c_1,c_2$ are the rounded centers of the anchor and the two increments. The line returns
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
 n_2=\left\lceil\frac{6K_2(N+4)+3K_2+(3n/2)(J+1)+C_{\rm mask}}2\right\rceil .
\]
The first two terms count the single right factor arrays and search bases. There is one sparse list of $A_c$ bases and $J_Q+J_R=J$ lists of $A_c$ non-sparse bases, and the cancellation count is $C_{\rm mask}$. The optional generator padding gives $2n_2$ actual slots. The G1 count is proved in n1. Together with the fixed one GT element, seed and masked message, these give exactly the protected size formula and the one-generator-multiplication count from the published scalars.


## Amendment dec_sum_g1

Sum the ordinary witness entries in each of the $2K_1+1$ left arrays at cost at most $(N+1)/2$ each. The at most eight variants add at most three tags per array. The original fixed sparse adjustments need at most 64 additions total. The two new sparse sums have at most four present bits across the four variants, each adding one term in each sparse operand, and two more additions form the two $D_i^{0,+}$. Across the four variants each of the two direction bits can be set in at most two variants, so at most $4J_Q$ additions combine their entries with the baseline chunks. Thus the bound is $(2K_1+1)((N+1)/2+24)+76+4J_Q$.

## Amendment dec_sum_g2

The $6K_2$ ordinary right-coordinate sums each use at most $(N+1)/2$ additions. Only the at most four full variants need right coordinates with tags added, at most three per array. The direction uses the baseline weighted quotient right lists and adds its bit contributions in G1. Hence $6K_2((N+1)/2+12)$ suffices.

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

Let $\sigma^+=g\sqrt{(N+7)/48}$, $R_0=\sigma^++3/2$, and $R_T=g\sqrt{(N+7)/48+1/350}+14$. Require the spread
\[
 \max\{R_0,R_T,[(20/37)((10001/10000)((206443/125000)\sqrt{\sigma^+}
 +(47/18+1/5000000)\sqrt{g/2})+800000)]^2\}.
\]
Line [full-search] returns a signed greatest component $t$ of $T$. On an ordinary branch write $X$ for the rounded anchor, with $\mathbb E X^2\le(\sigma^++3/2)^2$ by Bsearch and independence of the branch and sampler. The primary increments have magnitude at most $g/2$, so the maximum square can exceed $X^2$ by at most $(g^2/4)1_{|X|\le g/2}$. The local inversion bound below gives each atom of $K$ probability below $1/s_K$. Given the diamond value there are at most two adjacent preimages per anchor atom, so each anchor atom is below $2/s_K<1/(90g)$. The central segment contains $g+1$ integers, giving probability below $1/89$ since $g\ge2^{64}$. The secondary triple has probability at most $9/q$ and increments bounded by $g+1$, giving at most $36g^2/q$ more. The direct-key branch contributes at most $135$ to the squared maximum expectation by its probability $135/q^2$ and index below $q$. The bypass contributes zero. By the exact rational checks in P1 the resulting bound is
\[
 \mathbb E|t|^2\le(\sigma^++3/2)^2+ g^2/350+135.
\]
The Euclidean triangle inequality on these three nonnegative components gives RMS at most $g\sqrt{(N+7)/48+1/350}+3/2+\sqrt{135}<R_T$. The ordinary range bounds and full field range of the fourth output still apply.

### Characteristic function of the anchor

Write $S=X_\diamond+\sum_{i=1}^{N+3}(v_i-1/2)X_i$ with independent $X_i=r_i-(g+3)/2$. Its standard deviation is $\sigma_S=\sqrt{(g^2-1)(N+7)/48}$. The anchored integer differs from $S$ by at most $3/2$. In $Y=S/\sigma_S$, the summand variances $v_i'$ are $1/(N+7)$ and $4/(N+7)$ for the diamond. They sum to one and $\max v_i'\le1/90000$. Each centered uniform summand has $|Y_i|^2\le3v_i'$ by the exact variance $(g^2-1)/12$ and maximum deviation $(g-1)/2$, hence $\mathbb E Y_i^4\le3(v_i')^2$.

For $|t|\le300$ put $w_i=v_i't^2\le1$. Taylor's bounds put both $\mathbb E\cos(tY_i)$ and $e^{-w_i/2}$ in $[1-w_i/2,1-w_i/2+w_i^2/8]$. Their difference is at most $w_i^2/8$ and each is in $[0,e^{-w_i/3}]$. Symmetry, independence and telescoping give
\[
 |\phi_Y(t)-e^{-t^2/2}|\le (t^4/8)\sum_i(v_i')^2 e^{-(1-\max v_i')t^2/3}
 \le(t^4/720000)e^{-t^2/4}.
\]
For $300\le t\le10^6$ the ordinary box factors are $\sin(gu)/(g\sin u)$ at $u=t/(4\sigma_S)$. Since $g\le\sigma_S\le100g$ and $g\ge10^{12}$, here $gu\ge3/4$ and $0<u<1/100$. The sinc on $[0,\pi]$ decreases by differentiating, and beyond $\pi$ its absolute value is at most $1/\pi$. Thus these ratios are bounded by $[1-(3/4)^2/6+(3/4)^4/120]/[1-(1/100)^2/6]<91/100$, by the sine series. Since $(91/100)^8<1/2$ and $N+3\ge320$, both characteristic functions on this frequency range are at most $2^{-40}$ in magnitude.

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

Let $K=\sum_i(2v_i-1)r_i$ have mean $\mu_K$ and variance $s_K^2=(N+3)(g^2-1)/12$. Its centered summands are independent signed boxes. Thus $180<s_K/g<182$ and $(99/50)\sigma^+<s_K<2\sigma^+$. The anchor is $X=A_0-c_v+r_\diamond+\lceil K/2\rceil$. Given $r_\diamond$, both adjacent $K$ integers producing $X=x$ are within $2|x|+g+3$ of $\mu_K$ by the center formula.

Write $\phi_K$ for the characteristic function of $(K-\mu_K)/s_K$. Integrating each integer frequency over a full period gives
\[
 s_K\Pr(K=k)=\frac{1}{2\pi}\int_{-\pi s_K}^{\pi s_K}
 e^{-it(k-\mu_K)/s_K}\phi_K(t)\,dt .
\]
The normalized Gaussian density is the same integral over the real line with $e^{-t^2/2}$ in place of $\phi_K(t)$, by the Gaussian integral. Up to frequency 300 the same moment telescoping as above gives $|\phi_K(t)-e^{-t^2/2}|\le t^4 e^{-t^2/4}/(8(N+3))$, now with equal summand variances $1/(N+3)$. The integral of $t^4 e^{-t^2/4}$ on the positive axis is $12\sqrt\pi$ by integration by parts. For $300\le t\le1000$, put $u=t/(2s_K)$. Here $gu>4/5$ and $u<3/g$. The sine ratio has magnitude at most $99/100$: $|\sin(gu)/(gu)|<9/10$ by the decreasing sinc on $[4/5,\pi]$ and the bound $1/\pi$ thereafter, and $u/\sin u<11/10$ by Taylor's bound. For $1000\le t\le\pi s_K$, the ratio is at most $600/t$ by $\sin u\ge2u/\pi$ and $\pi s_K/g<600$.

There are $N+3$ factors of the sine ratio in $\phi_K$. Thus the absolute inversion error is at most
\[
 \frac1\pi(\frac{12\sqrt\pi}{8(N+3)}+
 700(99/100)^{N+3}+\frac{1000(3/5)^{N+3}}{N+2}+
 \frac{e^{-45000}}{300})<1/10000 .
\]
Consequently each adjacent integer has mass at least $(199/500)(1-z^2/2)/s_K-1/(10000s_K)$ at standard displacement $z$, since $1/\sqrt{2\pi}>199/500$ and $e^{-z^2/2}\ge1-z^2/2$. Apply this conditionally and average over the diamond as below.

### Two-phase concurrent traversal for the anchor

Keep the two different giant strides, baby indices from zero through $b+1$, and the same opposite-sign queries used for increments. Here take $A_*=31/25$, $a=\sqrt{A_*\sigma^+}$ and $b=\lceil a\rceil+1$. Retain cells meeting $[-\lceil B/2\rceil,\lceil B/2\rceil]$, which contains the anchor by the sampler's deterministic bound $(N+5)(g-1)/4+3/2$. The center span is below $2B+1<q$ since $2b+2<B$, so the table and answer bounds above apply. Use the cumulative baby schedule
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
Here $s_K<2\sigma^+$, and $\ell$ is positive, below $3/8$, and $3/10$-Lipschitz on $0\le t\le137/300+2/b$.

On an area-two rectangle $[d-1,d+1)\times[j-1,j)$ put $v=(x+y)/b$, $w=y/b$. The discrete saving is at least $(bf_*(v,w)-22)_+$ because the two argument slopes in $x,y$ have magnitude at most $C'$ and $C'+R'$ and $2C'+R'+9<22$. The probability factor is at least $\ell(v-w)-3/(10b)$. Their product is at least $bf_*(v,w)\ell(v-w)-10$, since $f_*\le A'<2$ and $22\ell+3f_*/10<10$. This also holds when the discrete saving is zero. Each area-two rectangle represents two distinct targets. Integrating over $0\le w\le v\le137/300$, of area below $1/2$, gives expected savings at least $b^3(I_\ell-5/b)/\sigma^+$.

For the exact integral $I_\ell$, let $A''=A'+12/125$ and let $c_2$ be the quadratic coefficient of $\ell$. The successive $v$ intervals have endpoints $0,4/25,137/425,137/300$. On them set $(F,L)$ to $(A'-(19/5)v,v)$, $(A''-C'v,v)$, and $(A''-C'v,(A''-C'v)/R')$. Integrating $(F-R'w)\ell(v-w)$ over $0\le w\le L$ gives
\[
 F(\ell(v)L-\ell'(v)L^2/2+c_2 L^3/3)
 -R'(\ell(v)L^2/2-\ell'(v)L^3/3+c_2 L^4/4).
\]
For $\sum_i a_i v^i$ the interval integral is $\sum_i a_i(y^{i+1}-x^{i+1})/(i+1)$ at endpoints $x,y$. With $\ell$ coefficients $(3978801/10000000,-12537/2500000,-789831/2500000)$, the three contributions are $4366287546897/610351562500000$, $143710016478847891941/13865791015625000000000$, and $252559908757846180051/159733912500000000000000$. Their sum is $I_\ell=10743306770856079/562500000000000000$. Since $b\ge a>2^{24}$, the saving is at least $(31/25)a(I_\ell-5/2^{24})$, and its coefficient exceeds $59/2500$ by $1190208631369824901/14400000000000000000000$. With $a>(111/100)\sqrt{\sigma^+}$, the anchor count is at most $(206443/125000)\sqrt{\sigma^+}+4096$ in expectation.

### Six-product candidate streams

In multiplicative notation let a stream consist of $X_j=X_0Z^j$ for a fixed stride $Z\ne1$. Form $C(T)=\prod_{r=0}^{11}(T-Z^{p^r})$, with $p$ the BN254 base prime. Its coefficients are in $\mathbb F_p$. Inversion permutes the roots because $p^6\equiv-1\bmod q$, so $C$ is reciprocal with leading and constant coefficients one. Both $Z$ and $Z^{-1}$ satisfy $C$, so the traces $X_j+X_j^{-1}$ satisfy its recurrence. In the fixed native power basis below, project a trace with coordinates $t_i$ to $\sum_{i=0}^{11}t_i a^i$ for uniform 104-bit $a$. The scalar recurrence is
\[
 s_{j+12}=-s_j-c_6s_{j+6}-\sum_{i=1}^5c_i(s_{j+i}+s_{j+12-i}).
\]
It uses exactly six products per step. Retain each stream's twelve terms while other streams advance. In additive notation the strides are $P,-2bP,(2b+2)P$ for the concurrent traversals and $P,\pm(2b-1)P$ for fixed width. All stride coefficients are nonzero modulo $q$ from the bounded widths and $P\ne0$.

Retain all indices in each scalar bucket. For each baby–giant projected match test both bounded answers $c\pm i$ by actual exponentiation. When appending a giant before the baby table fills, test $(c+c')/2$ for each earlier distinct-center giant in its bucket, when the midpoint is integral and bounded. Equal traces are equivalent to equality up to inversion because each group element and its inverse are the roots of the quadratic with that trace and constant one. Two equal group elements from different centers would contradict their span below $q$. Thus a true trace match at distinct centers represents inversion and yields the midpoint. A false collision cannot change the returned answer. Interleave the adaptive traversal between individual comparison attempts.

The generic-group experiment uses the same signed schedule with exact inversion-class names and generic scalar-multiplication checks. It returns the same unique bounded output. The 104-bit seed and masked 104-bit message occupy 13 bytes each, and the native target element occupies 384. Each unequal trace pair collides on at most eleven seed values because its projection difference is a nonzero degree-at-most-eleven polynomial. For fixed encryption coins other than $y,r$ and the seed, each of the at most sixteen potential traversal choices uses a base that is zero or uniform by the linear $y(v)$ with $v_0=1$. The centered integer is determined by $r$ and the chosen tags even for increments after anchor recovery. Drop branch tests and count false pairs separately for each choice using its uniform base and all $r$. The complete baby and giant lists have at most $b+2$ and $2B/b+5$ entries, giving at most $16B$ ordinary pairs. The concurrent giant comparisons stop before the baby table completes, giving at most $(b+2)^2<4B$ additional pairs since the concurrent giant ordinal is at most $b+2$ before fill. Use $20B$ per choice. Thus the expected false-pair count is at most $16\cdot20B\cdot11/2^{104}<1/4$ by the C7 range guard. Each pair is processed only once.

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

Use $n=kd_R+\mathrm{form\_pad}=3296$ with $d_R=1$, $k=3294$ and two fixed slots. Slot zero is $v_0$. Slot one is the fixed linear form $H$ with homogeneous coefficient zero. Put $P=391711$, let $t_j(i)$ be the centered representative of $i^j\bmod P$ for $1\le i\le N_\star$, and put $B=3(P-1)+1$. Define
\[
 H_i=1+16(t_1(i)+Bt_2(i)+B^2t_3(i)).
\]
The magnitudes are below $2^{62}$ since $|t_j(i)|\le(P-1)/2$. Here $P-1=2\cdot3\cdot5\cdot11\cdot1187$. Trial division by primes through 31 proves that 1187 is prime ($34^2<1187<35^2$). Modular squaring gives $11^{P-1}=1$ and the complementary exponent residues $(391710,376755,67913,45092,139671)$ at those five divisors. Each residue minus one is coprime to $P$. Hence the order is $P-1$ modulo each prime divisor of $P$, forcing that divisor to be at least $P$. Thus $P$ is prime.

The last 3294 coefficients are the ordered coefficients of $M_0v_0+A\hat v$, with $M_0$ independent of the independently uniform scalar rows of $A$. A kernel vector has $v_0=0$, $Hv=0$ and $A\hat v=0$. Both algorithms use this coefficient order and its C6 conjugates. C5 charges the two fixed-row products per input coordinate. For each tagged witness, the two prescribed slots stay fixed while the uniform homogeneous column supplies the remaining free coordinates.

## Amendment msis_bound

Set $\mathrm{msis\_bound}=\mathrm{beta\_sis}=B_{\rm E}$. An infinity-short multiple of $v\ne0$ is an integer $x\equiv a v\bmod q$, $a\ne0$, with $0<\|x\|_\infty\le\beta$. For the amended Euclidean problem, a short multiple instead means such a congruence with $0<\|x\|_2\le B_{\rm E}$. Preserve the original infinity theorem as a separate assertion.

Precisely, for every heavy stack, (a) its rank is at most three, (b) every nonzero kernel vector in its row space has an infinity-short multiple, and (c) every infinity-short multiple of any kernel vector packs to an infinity-SIS solution at $\beta$ in the stipulated coefficient ring. For (a), fixing all but pivot coordinates gives $\operatorname{gp}(W)\le g^{-\operatorname{rank}W}$, as in Bsearch, and $g^{-4}<\theta$. For (b), a linear combination of stack rows is constant on every joint fiber, so $\operatorname{gp}(v^\top)\ge\operatorname{gp}(W)>\theta$. The kernel gives $v_0=0$; apply the proved infinity inverse theorem of I6. For (c), the identity in C7 and coordinate packing in ell give $A\hat x=0\bmod q$ and $0<\|\hat x\|_\infty=\|x\|_\infty\le\beta$.

For the costed Euclidean instance the rank statement is identical, and every kernel vector of every heavy stack has a Euclidean-short multiple. The procedure for lifting any given line is deterministic for every seed. The Euclidean version of (c) is universal: every Euclidean-short multiple of any kernel vector packs to a solution at $B_{\rm E}$, by the same kernel identity and the Euclidean isometry in msis_norm. An infinity-short vector need not be Euclidean-short. No conversion between those two radius predicates is used.

### Joint fibers

For a nonzero matrix $A$ of linear forms on independent box coordinates in $\{1,\ldots,N_\star\}$, suppose the maximum probability of $Ar_I$ is $p>\theta$. The prefix construction of I6 extends to this joint fiber and gives a regular saturated lattice of rank at most three containing the row space modulo $q$, with maximum fiber density at least $p-3\varepsilon_{\rm tr}$. To see this, remove zero columns. The joint prefix probabilities $p_i$ are nonincreasing by conditioning on the last coordinate. The first nonzero column gives $p_1=1/g$ and lattice $\mathbb Z$. At a subsequent step, express each current prefix row as $B c_j$ modulo $q$ in the current basis $B$. Append the next coefficient to get $c'_j$. In the trimmed densest joint fiber $F$ of the longer prefix, these vectors define constant modular forms in $\Phi(r)=(B^\top r_{[i]},r_{i+1})$. At least one last coefficient is nonzero, so one such form puts $\Phi(F)$ in an index-$q$ coset. Since $\Pr[F]\ge p_{i+1}-\varepsilon_{\rm tr}>\mu_{\rm tr}$ and $\Lambda_d\Gamma_d<q\mu_{\rm tr}$, the I6 sparse count excludes full affine dimension. The same minors of its difference matrix satisfy the I6 bound because it depends only on the current basis, trimming and the box. The small-minor lift of the protected lattice-facts lemma gives an integer annihilator of those differences for **each** $c'_j$. Consequently $F^\perp$ contains integer lifts of all new rows. Its rank is at most three by the density bound and $g^{-4}<\mu_{\rm tr}$; the regularization lemma enlarges it to a regular saturated lattice losing at most $2\varepsilon_{\rm tr}$. This proves the claimed induction, including the rank and density. Restoring zero coordinates preserves the claims.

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

We use the following density inequality. If $A$ has row rank $d$ and $X$ has independent side-one uniform coordinates, then $AX$ has density at most $2^{d/2}/\sqrt{\det(AA^\top)}$. It suffices to prove it for $AA^\top=I_d$ by applying the invertible whitening map. Write the columns of this normalized $A$ as $\sqrt{c_i}u_i$, with $u_i$ unit, $0<c_i\le1$, and discard zero columns. Then $\sum_i c_i u_i u_i^\top=I_d$.

If some $c_i>1/2$, project orthogonally off $u_i$. The other projected columns still sum to the identity as outer products on the orthogonal space. Condition on all other input coordinates and integrate the uniform $i$-th input along $u_i$. Its density there is at most $1/\sqrt{c_i}<\sqrt2$: for a test set, the conditional probability is bounded by this constant times the length of its section at the projected point. Fubini and the lower-dimensional density bound prove the claim in this case by induction, with counting mass one in dimension zero.

If all $c_i\le1/2$, the characteristic function at frequency $2z$ is $\prod_i \operatorname{sinc}(\sqrt{c_i}u_i^\top z)$ up to phase, where $\operatorname{sinc}(x)=\sin(x)/x$ with value one at zero. For any nonnegative integrable continuous functions $f_i$, the tight-frame inequality is
\[
 \int_{\mathbb R^d}\prod_i f_i(u_i^\top z)^{c_i}\,dz
 \ \le\ \prod_i\left(\int_{\mathbb R} f_i\right)^{c_i}.
\]
To prove it first take nonzero compactly supported $f_i$, smooth by the one-dimensional heat kernel $f_i(t,s)$, and put $F(t,z)=\prod_i f_i(t,u_i^\top z)^{c_i}$. With $v_i=\partial_s\log f_i(t,u_i^\top z)$, the heat equation and chain rule give
\[
 \partial_t F-\Delta F
   =F\left(\sum_i c_i v_i^2-\left\|\sum_i c_i v_i u_i\right\|_2^2\right)\ge0,
\]
because the matrix with columns $\sqrt{c_i}u_i$ has orthonormal rows. On compact positive time intervals the kernel and its derivatives have Gaussian decay times a polynomial: its first logarithmic derivative is $(-s+\mathbb E U)/(2t)$, the second is $-1/(2t)+\operatorname{Var}(U)/(4t^2)$, with the source $U$ supported where $f_i$ is supported. The tight-frame identity gives the Gaussian decay in $z$, so the integral of the Laplacian vanishes and the integral of $F$ is nondecreasing. Fatou as $t\downarrow0$ bounds the left side. As $t\to\infty$, rescale $z=\sqrt t\,z'$; the product and Jacobian give the standard Gaussian heat kernel on $\mathbb R^d$ times the right side. The limit is dominated by a constant times $\exp(-\|z'\|_2^2/8)$, using bounded source support and $(v-w)^2\ge v^2/2-w^2$. Continuous cutoffs increasing to one and monotone convergence give the asserted inequality for the unbounded supports.

We need the univariate bound $I(p)=\pi^{-1}\int_{\mathbb R}|\operatorname{sinc}(x)|^pdx\le\sqrt{2/p}$ for $p\ge2$. Let $U$ be the uniform density on $[-1/2,1/2]$. Fourier inversion at zero, with frequency $2x$, gives $I(2)=1$, $I(4)=2/3$, and $\pi^{-1}\int\operatorname{sinc}(x)^3dx=3/4$. Indeed, $U*U$ is the tent $(1-|t|)_+$; convolving it with $U$ at zero gives $3/4$, and convolving it with itself at zero gives $2/3$. All these Fourier integrals converge absolutely, and inversion follows by first adding Gaussian smoothing and taking its variance to zero, using continuity of the convolutions.

To bound the absolute cubic integral, write $S_-=(2/\pi)\int_{\{x>0:\sin x<0\}}|\sin x/x|^3dx$. Then $I(3)=3/4+2S_-$. For the first negative interval $[\pi,2\pi]$, split it into four equal parts. The integrals of $|\sin x|^3$ on them are $A,B,B,A$, where $A=2/3-5\sqrt2/12<78/1000$ and $B=5\sqrt2/12<590/1000$, from the antiderivative $-\cos x+\cos^3x/3$ on $[0,\pi]$. Use the left endpoint to bound $x^{-3}$ on each part. On later negative intervals the integrals of $|\sin x|^3$ are $4/3$, and their left endpoints are $(2j+1)\pi$ for $j\ge1$. The decreasing reciprocal cubes sum to at most $1/27+\int_1^\infty(2t+1)^{-3}dt=1/27+1/36$. It follows that
\[
 S_-\le\frac{2}{\pi^4}\left\{\frac{78}{1000}\bigl(1+(4/7)^3\bigr)
           +\frac{590}{1000}\bigl((4/5)^3+(2/3)^3\bigr)
           +\frac43(1/27+1/36)\right\}.
\]
Substituting $\pi>314159/100000$ gives $I(3)<777/1000<\exp(-1/4)$; the latter inequality follows from the alternating cubic lower bound. Hölder interpolation gives $I(p)\le\exp(-(p-2)/4)$ for $2\le p\le3$, and $\log(p/2)\le(p-2)/2$ proves $I(p)\le\sqrt{2/p}$ there. Between three and four the scaled endpoint values $I(p)\sqrt p$ are below $34/25$. The concavity gap of $\log p$ above its endpoint chord is at most $1/72$, by the second derivative bound $1/9$ on this unit interval. Hölder thus gives $I(p)\sqrt p\le(34/25)\exp(1/144)<7/5<\sqrt2$.

For $0<x<\pi$, the difference $(1-x^2/3)\sin x-x\cos x$ has derivative $(x/3)(\sin x-x\cos x)\ge0$, since the parentheses have derivative $x\sin x\ge0$. Integrating $\cot x-1/x\le -x/3$ yields $\operatorname{sinc}(x)\le\exp(-x^2/6)$. For $x\ge\pi$, write $\sin^2x=(1-\cos 2x)/2$ and integrate the cosine term by parts to get $\int_\pi^\infty\sin^2x/x^2\,dx\le1/(2\pi)+1/(4\pi^2)$. Thus for $p\ge4$,
\[
 I(p)\sqrt p\le\sqrt{6/\pi}
       +\frac{2\sqrt p}{\pi}\pi^{2-p}\left(\frac1{2\pi}+\frac1{4\pi^2}\right)<\sqrt2 .
\]
The tail factor decreases on this interval, and at four the upper bound is below $1407/1000$ by $\pi>314159/100000$. This completes the bound on all $p\ge2$.

Apply the tight-frame inequality with $f_i(s)=|\operatorname{sinc}(\sqrt{c_i}s)|^{1/c_i}$. Each integral is at most $\pi\sqrt2$ by the preceding estimate after rescaling. Fourier inversion with frequency $2z$ bounds the density by $\pi^{-d}(\pi\sqrt2)^{\sum_i c_i}=2^{d/2}$. Equivalently, this inversion bound first holds after convolution with a small centered Gaussian by its Fourier integral, and the uniform bound on the smoothed laws passes to the limiting law when integrated against continuous compactly supported tests. The same Gaussian limit justifies the interval convolution inversion at $p=2$, since its transform is integrable and the convolution is continuous. This proves the density inequality, including its determinant factor before normalization.

The probability of the smoothed suffix lying in that translated cube is at most the peak density of its convolution with an independent centered cube of the same shape times $w^d\sqrt{\det G_j}$. Convolution with the constant cube density gives the identity. For each $\delta>0$ enlarge the side by $\delta$, then choose a center arbitrarily close to the required center where the density bound holds, so the enlarged cube contains the original closed cube. Pass to $\delta\downarrow0$ to include boundary values. The linear map from the independent unit-width uniforms to the sum has Gram matrix at least $g^2G_{\rm full}$ in positive semidefinite order, since the added cube supplies $w^2G_j\succeq g^2G_j$ and the suffix widths are at least $g$. The determinant is then at least $g^{2d}\det G_{\rm full}$, by conjugating with the inverse square root of the smaller positive matrix. Hence the probability is at most $2^{d/2}(w/g)^d\sqrt{\det G_j/\det G_{\rm full}}$. The compatible coarse probability is at most this, since compatible choices give membership for every jitter. Multiply by the conditional factor $m_j h_j/h$ and the padding factor $A_{\rm box}$, then by the final covolume, to obtain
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

A saturated rank-three lattice with a box fiber of normalized mass at least .18645 has pivot index $h\le5$. If it reached six, one adjoining order is at least six or the first crossing sublist has at most three orders at most five. The ceiling factors give $mg^3\le\max(1/6+1/g,(1+5/g)^3/6)<.18645$. The rectangle bound at the three pivots with $S\le5$ and $w/g\le1+(10+N_\star)/g$ gives $mcg^3<2.83$ and thus $c<15.2$.

The pivot quotient of size $h$ is generated by the suffix rows, and $h\mid2520$ gives uniform residues. One eligible pattern attains conditional extension probability at least $.18645h$. Width-$h$ jitter makes each suffix coordinate uniform of width $g$ about its class midpoint. The pivot equation confines the smoothed sum to an interval of width $w=g+2hN_\star$. Convolving the reflected interval gives $(.18645h)^2(g^2\sum_i p_{ij}^2+w^2)\le2w^2$ by the scalar density bound. Thus $\sum_i(hp_{ij})^2\le2(1+10N_\star/g)^2/(.18645)^2<58$. Each of the three columns has at most 57 nonzero suffix entries, giving support at most 174 including the pivots.

For a rank-three integer lattice of covolume $c$ and shortest length $\lambda$, start with a basis and its negative sum, so any three of $u_0,\ldots,u_3$ form a basis. If $u_i^\top u_j>0$, negate $u_i$, leave $u_j$ and add the old $u_i$ to the other two. The sum remains zero and the triple omitting $j$ changes unimodularly, so all triples remain bases. The sum of squared lengths decreases by $2u_i^\top u_j\ge2$. At termination put $p_{ij}=-u_i^\top u_j/\lambda^2\ge0$. Each nontrivial cut has weight $\|\sum_{i\in I}u_i\|^2/\lambda^2\ge1$.

The Gram determinant $c^2/\lambda^6$ is the spanning-tree weight sum. The Gram is the graph Laplacian with one row and column deleted. Cauchy–Binet on the weighted incidence matrix gives zero minors away from trees and squared minors one on trees, by successive leaf removal. The log determinant is concave on lines because its second derivative is $-\operatorname{tr}[(M^{-1/2}M'M^{-1/2})^2]$. At a nonvertex, move along a direction preserving the tight equalities. Mixed signs give two finite endpoints by nonnegativity, with some endpoint no larger by concavity. For one sign choose decreasing weights, decreasing the positive definite Gram in semidefinite order. The first new tight equality is independent. This reduces to vertices.

The positive support is connected. For three edges it is a unit tree by its bridge cuts. Four edges form a cycle or triangle plus bridge. In the cycle or triangle, every pair of cyclic edge weights sums to at least one. All other constraints duplicate or weaken these plus the bridge lower bound one. At a positive vertex the cyclic weights are all $1/2$: a weight below $1/2$ can move with tight neighbors inversely, and any weight above $1/2$ with no smaller weights can move freely. Their tree sums are $1/2$ for the cycle and $3/4$ for the triangle plus bridge.

With five edges and missing $cd$, put $z=p_{ab}>0$. The partition $ab|cd$ is slack by the two singleton cuts of $c,d$. At least five tight cuts are needed. If only one of $c,d$ is tight, both singleton cuts at $a,b$ must be tight, but their sum is $2z$ plus the singleton sum at $c,d$, strictly above two. If both $c,d$ are tight, the other four constraints are $z\ge|p_{ac}+p_{ad}-1|$ and $z\ge|p_{ac}-p_{ad}|$, each two inequalities. At most two can be tight as $z>0$. If neither is tight there are at most four tight cuts. Six edges need six tight cuts. The sum of singleton cuts equals the sum of pair cuts by double counting. Three tight singles and all three pairs force the remaining single to vanish. Four tight singles and two pairs force two incident edge weights $1/2$ at every vertex by subtracting twice each within-part edge from the sum of its two endpoint degrees. The remaining edges would vanish. Hence $c^2\ge\lambda^6/2$.

Since $c<15.2$, the sharp bound implies $\lambda^2\le7$, as squared length at least eight forces $c\ge16$.

Take a shortest nonzero normal $b$. Write $D_0=\sum_i b_i$ and $D_j=\sum_i b_i t_j(i)$. If $Hb=0$, its exact equation is $D_0+16(D_1+BD_2+B^2D_3)=0$. Reduction modulo 16 gives $D_0=0$ as $|D_0|\le\|b\|_1\le\|b\|_2^2\le7$. Both signed multisets have the same size $u\le3$. Then $|D_j|\le u(P-1)<B$ since each of the two lists of $u$ centered values lies in $[-(P-1)/2,(P-1)/2]$. Divide by 16 and reduce modulo $B$: $B\mid D_1$, hence $D_1=0$. Divide the remaining equation by $B$ to get $D_2+BD_3=0$. Then $B\mid D_2$, $D_2=0$ and $D_3=0$. The first three power sums therefore agree modulo $P$. For lists padded to size three by zeros the recurrence $je_j=\sum_{\ell=1}^j(-1)^{\ell-1}p_\ell e_{j-\ell}$, $e_0=1$, follows from the logarithmic derivative of $\prod_i(1+x_iX)$. Since $1,2,3$ are invertible at $P$, both lists give the same polynomial and the same roots. Distinct indices give distinct nonzero residues, contradicting $b\ne0$.

The row $H$ is therefore nonzero on the rank-three lattice. In pivot Hermite form its basis entries are at most $3h$ by the normalized row formula. The nonzero restriction gcd $a$ is at most $15\cdot174\cdot2^{62}<q$. The primitive row obtained by division by $a$ extends unimodularly to integer coordinates, so the integral kernel reduces onto the modular kernel. The rank-two intersection is saturated with covolume $c\|\operatorname{proj}H\|/a$ by projecting a basis extension to the line mapped to $a$. Since $\sqrt{174}<14$, this is below $(76/5)\cdot14\cdot2^{62}<10^{21}\le C_2/(g^2\mu)$. It contains the given modular line because form-kernel vectors annihilate $H$. All these arguments hold for every seed.

### Absolute orders and finite circular comparisons

The cutoff below applies to outputs of the I3 regularization procedure, including predecessor lattices used to trim rank-one stages. In any chain of recursive strict replacements, ranks increase. The call returning a rank-two lattice $\Lambda$ directly has final selected subset $F$ with $F^\perp=\Lambda$, since another strict replacement would have returned rank at least three. Its containing full densest fiber $F_0$ is a $\Lambda$ fiber with $F\subseteq F_0$, so $\Lambda\subseteq F_0^\perp\subseteq F^\perp=\Lambda$. Thus the full fiber used here has exact normal rank two.

For a regular plane of mass $m\ge\mu$, let $y$ have largest absolute suffix order $s$ in the pivot quotient $G$. Without suffix variables $mcg^2=1$. For $s\ge g$, adjoining $y$ costs $1/g$. If the product of the remaining adjoining orders is at least three, keep one order at least three or two orders at least two. The normalized mass is at most $\max(1/3+1/g,(1/2+1/g)^2)<3/8$. Hence $|G|=\eta s$ with $\eta\le2$. Smaller orders use the padded-box argument below.

Assume $a=s/g\ge7/2$. Fix all other suffix coordinates to give at least $mg^4$ successful pairs $(x_i,y)$, by averaging the unique extension in $y$ and the pivots. The pairs satisfy a coset congruence whose kernel lattice has index at least $s$. A grid of cells of side $8\sqrt g$ has at most $(\sqrt g/8+1)^2<(3/8)g$ cells in the square; some cell has two successes. Choose the shortest nonzero lattice direction in the sup norm, of width $d\le8\sqrt g$, and orient its longer axis horizontally. It is primitive in that lattice and extends to a basis. Chords in the square have ordinate spacing at least $s/d$ in $y'-\lambda x'$ for $|\lambda|\le1$. Their number is at most $2gd/s+1$. The horizontal projections have total length at most $g\lceil gd/s\rceil$ by the vertical overlap bound. Divide the length by $d$ and add one endpoint per chord. The endpoint contribution divided by $g$ is less than $2^{-24}$. For $d=3,6,7$ the length term is at most $1/3$, for $8\le d\le10$ it is at most $3/8$, for $d=11$ it is at most $4/11$, and for $d\ge12$ at most $2/7+1/12$. The endpoint margin leaves only $d=1,2,4,5$.

If $d=4$ is sloped, its slope has magnitude at least $1/4$ and chord spacing is at least $7g/8$. At most three chords occur. Two chords overlap horizontally by at most $(g-7g/8)/(1/4)=g/2$. If three occur the slope has magnitude at least $2(7/8)-1=3/4$, so adjacent overlaps total at most $2(g-7g/8)/(3/4)=g/3$. Nonadjacent chords cannot overlap. The total horizontal extent is at most $3g/2$, giving count at most $3g/8+3$, below the density floor. Thus $d=4$ is horizontal in the original axes, since a vertical vector would require $|d_y|\ge s$.

In the original axes $d_x\ne0$ since $u_y$ has order $s>5$. Set $\lambda_i=-d_y/d_x$. In the quotient of $G\oplus((1/60)\mathbb Z/s\mathbb Z)$ by $(u_y,-1)$ both summands inject with common integer residue subgroup, because the identified elements each have order $s$. The differences $v_i=u_i-\lambda_i$ have order $d_i$ dividing $|d_x|$, hence dividing 60. Let $V$ be the subgroup they generate, $\nu_0=|V|$ and $r=|V\cap((1/60)\mathbb Z/s\mathbb Z)|$, so $r\mid60$ and $r\mid\nu_0$. For a fixed target class $t$ from the original fiber, the congruence is $z+\sum_i v_i x_i=t$ in the enlarged group. A given real $z$ requires the single phase $t-z\in V$. If two values of $z$ are attainable their difference belongs to $V$ and to the embedded circle group, whose intersection has order $r$. Conversely the allowed phase and real-lift pairs can be bounded by using the entire corresponding center grid, including unattained positions. The real lift values $z=y+\sum\lambda_i x_i$ are in a coset of $(s/r)\mathbb Z$. Also $a_i=\nu_0\lambda_i$ is integral from the common integer residue subgroup.

Translate to $[0,g-1]$. Since $d_i\mid g$, the residues are uniform; after centered width-$d_i$ jitter and subtracting the residue class midpoint, every smoothed coordinate divided by $g$ is an independent unit uniform of the same law in every pattern. The scaled weighted sum $S$ uses integer widths $|a_i|$. Each phase has probability $1/\nu_0$ by surjectivity of the residue-sum map onto $V$. In that phase a successful lift forces $S$ in a window of width $\nu_0 L$, where $L=1+50N_\star/g\le1+2^{-29}$ covers the midpoint and jitter error at most $25N_\star/g$. Center $I_z$ at $\nu_0(z-(1+\sum\lambda_i)(g-1)/2)/g$. Use half-open windows by slack. Each lift has mass at most $\Pr[S\in I_z]/\nu_0$. The scaled center spacing is $T=\nu_0 a/r\ge7/2$.

For a width $w>0$, folding modulo period $T$ gives peak at most $\lceil w/T\rceil/w$. Peak cannot increase under convolution. If windows overlap, then $a/r\le L$, so $r\ge4$. The maximum overlap is $\lceil rL/a\rceil$. Its ratio to $r$ is at most $1/3$ for $r=6$, at most $3/10$ for $r=10$, and at most $L/(7/2)+1/12<3/8$ for $r\ge12$. Since $r\mid60$, only $r=4,5$ remain. They have at most two overlaps, so $\nu_0=r$. The width $rL$ covers one period $a$ and an extra arc of length below $.501$ for four and $1.501$ for five.

For $r=4$ any nonzero integer width has folded peak at most one and gives normalized mass below $(1+.501)/4<3/8$. With all widths zero there are at most two lifts. For $r=5$ the extra arc must capture above $5(3/8)-1=.875$. A width at least two has peak at most $\max(1/2,2/T)$, so contributes at most $1.501\max(1/2,2/T)<.87$. Three unit widths are excluded by the exact centered arc test below. Hence there are at most two unit widths, and the original scaled range is strictly less than $5+2=7\le2T$, allowing at most two lifts.

If windows are disjoint, $\nu_0\le2$. Single-width capture is at most $L\lceil w/T\rceil/w$. The same integer ratios as for chords exclude $w=3$ and $w\ge6$, using $L\le1+2^{-29}$ and the strict density margin over $3/8$. Width four is excluded by the bound $(L+.501)/4<3/8$, from its baseline and excess above a period, or $L/4$ if it does not span the period.

For width five, if $T\ge5$ the bound is $L/5$ and fails. Otherwise the folded law is $1/5$ plus $1/5$ over an arc of width at most $1.5$. Thus normalized capture is at most $(L+1.5/\nu_0)/5$, forcing $\nu_0=1$. Integrating first over this wide summand expresses the bound as $(L/5)(1+\Pr[Z+Q\text{ in the excess arc}])$, where $Z$ is the sum of the other widths and $Q$ is independent uniform of width $L$. The excess arc must capture above $(3/8)5/L-1>.87$. A partner of width at least two fails by the same peak bound as in the overlap case. Two unit partners also fail by the three-unit centered arc test, since the maximal centered average is nonincreasing with the query width $L\ge1$. With at most one unit partner the original scaled range is strictly less than $5+1+1=7\le2T$. There are at most two lifts. All remaining nonzero widths are one or two. With no nonzero widths there is only one attained lift in this disjoint case.

Centered sums of widths at most $T$ have even decreasing circular density. Convolution with an interval preserves this property because the derivative of its moving integral has the sign of $f(x+b)-f(x-b)\le0$ for $0\le x\le T/2$, where $b\le T/2$. The centered average of such a density is nonincreasing in the interval width. The three-unit test at period $7/2$ and width $1501/1000$ gives $20631745501/24000000000<.87$ by the CDF endpoint formula below. Therefore the center maximizes capture and adding summands cannot increase it. For a fixed centered, even decreasing line law, the wrapped contributions at centers $\pm jT$ decrease when the period increases. Enlarging the window to $\nu_0(1001/1000)$ and taking period $7/2$ therefore bounds each candidate subset's capture.

For a list of positive widths $w_i$ of length $d'$, the CDF at $x$ is
\[
 \frac{\sum_J(-1)^{|J|}(x+\sum_i w_i/2-\sum_{i\in J}w_i)_+^{d'}}
 {d'!\prod_i w_i}.
\]
Inclusion-exclusion gives the CDF. At period $7/2$, use width $1001\nu_0/1000$ and divide the sum of endpoint CDF differences by $\nu_0$. The excluded tuples in I3 and the monotonicity under adding widths give maximal remaining tuples $(12,0),(8,1),(3,2)$ for phase one and $(9,0),(4,1),(0,2)$ for phase two.

For each phase the windows other than the two nearest attainable centers lie beyond scaled distance $7/2-501\nu_0/1000$. They are disjoint. Adding independent widths cannot decrease the two-sided tail, since convolution by translations cannot increase a centered interval probability for a symmetric decreasing line density. Thus it suffices to check each maximal remaining tuple. The $(0,2)$ case has support radius two and gives zero. For the five others I3 checks $2(1-F(7/2-501\nu_0/1000))/\nu_0<21/10000$ by the CDF formula. Each discarded lift requires its own phase and window, so their actual phase-adjusted probabilities sum to less than $21/10000$. Extension uniqueness makes the total actual probability $mg^3$. The overlap and width-five cases already have at most two lifts. Therefore one retained lift has normalized mass at least $(3/8-21/10000)/2=.18645$. Its exact equation has nonzero $y$ coefficient and no pivot coefficients. The saturated rank-three extension of the original plane contains every original successful point on that lift, so it has box mass at least $.18645g^{-3}$. Apply the fixed-form cut to the terminal modular kernel vector.

The width-five case requires $T<5$. For the general precursor case use $s<14g$. For disjoint windows the allowed widths give original scaled centers in $[-13/2,13/2]$. If $s\ge14g$, their spacing exceeds the span and only one lift is attained. Its independent equation contradicts the full normal rank two. Overlap implies $s/g\le5L<14$.

### The cyclic rank-two covolume bound

For $s\ge g$ use the quotient of order $\eta=|G|/s\le2$. Since $\eta\mid g$, the residues of suffix coordinates other than $y$ modulo $\eta$ are independent uniform. Their images generate $G/\langle u_y\rangle$, so the eligible residue fraction is $1/\eta$. Use $p=P_y^\top$ and $p_i=P_i^\top$ for the remaining normalized rows. Smooth each of those coordinates with a width-$\eta$ jitter and center at its residue plus $(g-\eta)/2$. On every residue pattern the resulting centered variables are independent uniforms of width $g$ with common joint law. If a tuple extends to the fiber, the equation $x_J+py+\sum p_i x_i=t_0$ requires the smoothed projection in a fixed translate of $[-w/2,w/2]^2+p[-w/2,w/2]$ with $w=g+8N_\star$. Indeed use the common midpoint $(g-1)/2$ on the pivot and $y$ boxes. The suffix error from residue centers and jitter is at most $\eta N_\star$ per coordinate. Write $P_*$ for the common capture. Thus $P_*\ge\eta mg^3$, since each suffix tuple fixes at most one $y$ and pivot pair and an eligible phase is required. Normalize the region by $(I+pp^\top)^{-1/2}/w$ and let $M=(g/w)^2(I+pp^\top)^{-1/2}(\sum p_i p_i^\top)(I+pp^\top)^{-1/2}$.

Put $u=1+\|p\|^2=\det(I+pp^\top)\le3$. Write $a_i$ for the three columns of the orthonormal row map $(I+pp^\top)^{-1/2}[I,p]$ defining the image $K$ of the unit three-cube. Its kernel has unit normal $n=(1,|p_1|,|p_2|)/\sqrt u$ after reflections. Write $S=1+|p_1|+|p_2|\le3$. The image is tiled, up to boundaries, by images of the upper faces with $n_i>0$. Indeed each fiber of the row map intersects the cube in an interval in direction $n$. Its upper endpoint lies on at least one such face, and endpoints on two faces project to a set of area zero. The tile at index $i$ has area $n_i$ by the complementary minor identity, and its uniform law is a translate of the sum of two independent uniform segments along the columns $a_j$ for $j\ne i$. Its covariance multiplied by twelve is $I-a_i a_i^\top$, since $\sum_i a_i a_i^\top=I$.

Convolution with a reflected uniform tile gives density at least its captured mass divided by $n_i$, using enlargement as above. The independent-uniform density bound therefore bounds the mass by $2n_i/\sqrt{\det(M+I-a_i a_i^\top)}$. The tile Gram is positive definite. Sum and apply the rank-one determinant formula:
\[
 \sqrt{ut\det(I+M)}\le2\sum_i (\sqrt u\,n_i)(1-d_i)^{-1/2},
 \qquad d_i=a_i^\top(I+M)^{-1}a_i.
\]
Zero-area tiles can be omitted from the sum.

Let $\lambda_1\ge\lambda_2\ge0$ be the eigenvalues of $M$ and set $t=P_*^2$. Set $L=43$ and suppose $ut\det(I+M)>L$. Write $x=(1+\lambda_1)^{-1}$ and $y=(1+\lambda_2)^{-1}$, so $0<x\le y$ and $xy<tu/L$.

For each nonzero cube column $a_i$, choose a unit vector $v_i$ perpendicular to it in the plane. The corresponding unit vector in the cube coordinates has coordinate $i$ zero and therefore projects the cube to an interval of width at most $\sqrt2$. Uniform convolution with that width and the scalar density bound give $t(v_i^\top Mv_i+2)\le4$. The weighted vectors $\|a_i\|v_i$ are a common orthogonal rotation, up to signs, of the $a_i$, so their outer products sum to the identity. Summing the three inequalities weighted by $\|a_i\|^2$ gives $t\operatorname{tr}M\le8-4t$. As $x+y=xy(2+\operatorname{tr}M)$, it follows that $x+y<(24-6t)/L$.

For the leading eigendirection one may also use squared width $C_\ell=3$ if $u\le2$, or $C_\ell=2+2/u$ otherwise. Indeed the squared width in any cube-coordinate unit direction perpendicular to $n$ is at most $3-\min_{\epsilon\in\{\pm1\}^3}(\epsilon^\top n)^2$ by projecting the sign vectors. With $a=|p_1|$, $b=|p_2|$ in $[0,1]$, the smallest sign magnitude numerator is $|a+b-1|$, and $(a+b-1)^2\ge u-2$ by $2(1-a)(1-b)\ge0$. The scalar density comparison then yields $tu(1+\lambda_1)\le u(2C_\ell-(C_\ell-1)t)\le16-5t=J$. Thus $y<J/L$. For $y\le\sqrt{tu/L}$ use $x\le y$. Above this cutoff use $x<tu/(Ly)$ and the convexity of $y+tu/(Ly)$ up to $J/L$. These cases give $x+y\le\max(F,G)$ with $F=2\sqrt{3t/L}$ and $G=J/L+3t/J$.

By the weaker squared width three, $t(1+\lambda_1)\le6-2t$. Also $\|a_i\|^2=1-n_i^2\le2/u$, since all squared coordinates of $\sqrt u n$ are at most one. It follows that $d_i\le D=2(6-2t)/L$. Convexity gives
\[
 (1-d_i)^{-1/2}\le1+C(t)d_i,\qquad C(t)=1/[b_t(1+b_t)],\quad b_t=\sqrt{1-D}.
\]
Since $\sum_i(\sqrt u n_i)d_i\le x+y$ and $\sum_i\sqrt u n_i\le3$, it remains to bound $C(t)(x+y)$.

For $t\ge7/10$ the bound $C(t)(24-6t)/L$ decreases since each factor does. For $t\le7/10$ use $\max(CF,CG)$. Here $C\ge1/2$, $b_t>21/25$, and $C'=-(4/L)(1+2b_t)/(2b_t^3(1+b_t)^2)$ belongs to $[-7/100,0]$. The function $C$ is convex since the secant slope equals $\tfrac12\int_0^1(1-Ds)^{-3/2}ds$. Therefore $CF$ increases, by differentiating $C\sqrt t$ using these bounds. Since $0<G'=-5/L+48/J^2<1/5$ and $G''=480/J^3\ge15/128$, $(CG)''\ge15/256-2(7/100)(1/5)>0$. Its maximum is an endpoint.

At zero, $b_0>849/1000$ by squaring, so $C(0)<319/500$ and $C(0)G(0)<(319/500)(16/L)$. At $t=7/10$, $b_t>1773/2000$ by squaring, so $C(t)<299/500$. Each of $F(t),G(t),(24-6t)/L$ is less than $461/1000$, the first by squaring. Both endpoint product bounds are at most $(299/500)(461/1000)$. The tile comparison gives
\[
 ut\det(I+M)\le4[3+(299/500)(461/1000)]^2<43,
\]
contradicting the assumption. Thus $ut\det(I+M)\le43$.


The full Gram $G_P=I+pp^\top+\sum p_i p_i^\top$ satisfies $\det G_P\le u(w/g)^4\det(I+M)$ by factoring out the first two terms. The pivot index is $\eta s$, so the covolume is $\eta s\sqrt{\det G_P}$. Combining with $P_*\ge\eta mg^3$ gives
\[
 mc(\Lambda)g^2\le (s/g)(w/g)^2\sqrt{43}.
\]
Here $w/g\le1+2^{-29}$ by I6. The I3 comparisons give $C_2=2869/125$ for $s<(7/2)g$ and $C_{2,\rm all}=92$ for $s<14g$. Larger terminal orders use the dense lift and fixed-form cut.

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
The last bound uses $\pi<22/7$ and the rank-three mass-covolume inequality proved above. Write $m_{\rm old}^{\rm pre}$ for the untrimmed predecessor density. The two losses in I3 and the three independent pivots of its regular lattice give $m_{\rm old}^{\rm pre}\le g^{-3}+2e$. Put $M=2$. If the later order product exceeds $M$, retain one order at least $M+1$ or a shortest crossing sublist of at most seven nonunit orders, each at most $M$. The successive ceiling factors of I3 then have product at most $1/(M+1)+8/g$: the single factor uses $1/(M+1)+1/g$, and for the sublist expand $(1+M/g)^7/(M+1)$ using $M\le127$ and $128M^2/g<1$. Consequently $mg^3\le m_{\rm old}^{\rm pre} g^3(1/(M+1)+8/g)$, which is below $1/(M+1)+2^{-41}+16/g<3/8+2^{-24}\le\mu g^3$, a contradiction. Thus the nonunit orders sum to at most $M$ because their sum is at most their product for integers at least two. Hence their padding factor is at most $\exp(M/g)<1001/1000$. With the radius $(29/5)g$ and the extra $2S+N_\star$, the rectangle estimate has $w/g<117/10$. Using the padding factor, the two ratios $1000/999$ and $\sqrt2<99/70$ gives $mc(\Lambda)<330000\cdot(2828431/1000000)/g<1000000/g<C_1/g$. It remains to handle a preceding strict prefix of rank $r=2$. Write its basis $B_{\rm old}$, mass $m_{\rm old}$ and covolume $c_{\rm old}$. Put $C=\operatorname{diag}(B_{\rm old},1)$ and $G=C^\top C$. It is saturated as a direct sum, and I3 puts the restrictions of the new normals in the preceding real span. Thus their integer basis is $CV$ for integral primitive $V$. Whiten the features $C^\top x$ by $G^{-1/2}$. The current image normal has one primitive integer column $V$. A basis of $\ker V^\top$ extended by an integer column $L_0$ with $V^\top L_0=1$ is unimodular. The last whitened column has normal projection of length $1/\sqrt{V^\top C^\top C V}$, so the difference lattice has covolume $\delta=c(\Lambda_j)/c_{\rm old}$. The section lies in a ball of radius $g\sqrt{R_{\rm tr}^2/12+1/4}<6g$. Its $M\ge r+1$ image points have mass at most $m_{\rm old}/g$ each, and I3 gives $(M-r)\delta\le r!$ times the section volume.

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

Fix any parameter set satisfying the amended model, the protected system shape, any admissible evaluation points, and the stated group and oracle models. In the chosen modes use the coefficient positions of Amendment n, the base field of Amendment C6 and the grid and masks of Amendment C7, and the single-sector QAP encryption and decryption of Amendment n1. The amended inverse theorem applies by (P3) with Amendments I3, I4, H3 and I6. The charged-mark bound is proved in Amendment Ncmp. Correctness and extraction use the same external witness relation, oracle model, budgets and probability bounds. Internally the projected witness forgets its Boolean tags.

### Correctness with error $2/q$

Fix an external witness $w$, the statement, message and admissible evaluation points. Every tag extension used in n1 is a witness of the internal system. If the prescribed weight of $v^{(0)}$ is zero decryption returns $\bot$. Otherwise the chosen target has nonzero weight, whenever the ordinary or direct-normalization branch is selected. The quotient and remainder identities of n1 recover the exact key in these branches, both for the designated setup and for a prescribed admissible placement. They give the settled target value after the three exact integer logarithms and the equality $a_t+b_t-c_t=v^{(t)}$ in the ordinary branch, and directly in the branch where the chosen target base is zero. The evaluation-point branch recovers the exact key on every realization where it is called. Therefore failure is exactly the event of zero prescribed weight, which we bound next.

For a fixed tag vector the form value is uniform on the affine space whose slot zero is one and whose slot one is its prescribed $H^\top v$. All other slots are uniform from the independent homogeneous column. For fixed scalar coins, any aggregate of the U and V weights is a homogeneous quadratic
\[
 Q(x)=\operatorname{Tr}(a x\sigma^{s}(x)+b x\sigma^{n/2}(x)),\qquad s=n/2-1.
\]
Indeed each coordinate functional of the products is linear and represented by trace pairing, extending the V functional linearly from the half-turn-fixed subfield. The trace polynomial $\sum_{j=0}^{n-1}X^{q^j}$ is nonzero of degree $q^{n-1}<q^n$, so multiplication by any nonzero element proves nondegeneracy of that pairing. By trace invariance the polar radical solves
\[
 a\sigma^s(x)+(b+\sigma^{n/2}(b))\sigma^{n/2}(x)
     +\sigma^{-s}(a)\sigma^{-s}(x)=0 .
\]
As $-s\equiv s+2\pmod n$, this is an ordinary polynomial of degree at most $q^2$ in $\sigma^s(x)$. If its coefficients all vanish then the quadratic vanishes, since doubling is invertible. Otherwise the radical has dimension at most two by the root bound, so the full polar rank is at least $n-2$. Restriction to the codimension-two free slot space reduces rank by at most four: first restrict the domain by two dimensions, then restrict the dual codomain by two. Hence every nonzero such quadratic has rank at least $n-6=3290$ on every tag affine space, including the key weight. The latter is nonzero globally since the coefficient-of-one functional gives the value one at $x=1$.

For an affine quadratic of rank $d$ over the fixed odd prime field, the proportion of zeros is at most $1/q+q^{-d/2}$. Indeed, use the character sum $q^{-1}\sum_{a\in\mathbb F_q}\exp(2\pi i a Q/q)$ for its zero indicator. A linear change of variables diagonalizes the quadratic part in odd characteristic, by choosing a vector with a nonzero square coefficient, completing its square to isolate it, and iterating. With $a\ne0$ a one-variable sum for a nonzero square coefficient has magnitude $\sqrt q$, even with a linear term: by completing the square the linear term is a unit-magnitude factor, and the squared magnitude of $\sum_x\exp(2\pi i c x^2/q)$ is the sum over $x,y$ of $\exp(2\pi i c(x-y)(x+y)/q)$. The map to $x-y,x+y$ is invertible, and summing first over one new coordinate gives $q$, since only the other coordinate zero has a nonzero inner sum. Every other coordinate has character sum bounded by $q$. After normalization the contribution of all nonzero $a$ to the zero probability is at most $q^{-d/2}$, and the zero character contributes $1/q$. Here C5, C6 and n give $n=3296$, $\mathrm{form\_pad}=2$ and polar rank $d\ge3290$, so the key weight vanishes with probability at most $1/q+1/q^3$, and in particular at most $1/q+1/q^2$.

For the search probabilities condition on all scalar coins except $y$ and the seed matrix. Set $S(z)=\sum_c\gamma_c\xi_c(z)$ on the affine form domain, a quadratic with the proved rank property. If it vanishes globally, a nonzero prescribed weight always leads to primary direct normalization. Otherwise it vanishes with probability at most $2/q$ by the polynomial root bound. Independently the first factor $y(v)$ in any prescribed base is uniform and vanishes with probability $1/q$, so the base vanishes with probability at most $3/q$. For two distinct tag variants their two form values are jointly uniform on their respective affine domains: after fixing all other columns, the homogeneous column and a differing tag column give a two-by-two evaluation matrix of determinant $1$ or $-1$ in each free coefficient position. Likewise their two $y$ values are independent uniform, by the same determinant on the corresponding two coordinates and independently of the forms. Hence each pair of base-zero events for distinct tags has probability at most $9/q^2$. The event of one specified primary zero-corner base zero and a zero key weight of $v^{(1)}$ has probability at most $6/q^2$, by joint uniformity of their distinct tags and the key-weight bound.

The fallback requires at least one base zero among $a_0,b_0,c_0$, and either a zero secondary target weight or at least one base zero among $a_1,b_1,c_1$. Otherwise the selector gives an ordinary or direct normalization branch. The three events of the first kind paired with the secondary weight contribute at most $18/q^2$ and the nine pairs of base events contribute at most $81/q^2$. Thus fallback probability is at most $99/q^2\le135/q^2$. An ordinary secondary triple also requires a zero among the three primary ordinary bases, so its probability is at most $9/q$. All bounds hold conditional on the fixed scalar coins and therefore also unconditionally, and all selection events are independent of the integer sampler.

### Extraction and the reduction

Let $\mathcal A$ have the budget $Q<2^\lambda$ of generic group calls and at most $2^\lambda$ queries to each oracle. Fix one bit $b$ and messages $m_0,m_1$, and run the extraction experiment with $m_b$. The extractor reads the answered generic transcript without any oracle calls. It uses the protected extractor sketches for the plain sector. The empty alpha sector can be represented by zero records. It samples three independent probe vectors for each cell, uses the linear combinations of source-group records and pairings to form sketches, tests the sketches of the result and the difference when there is an old record, and directly checks its ordinary assignment against $S$, checks the three tag bits, and returns the ordinary witness only. In rank at most three, there are at most four assignments with first coordinate 1 to test: row echelon pivot coordinates determine the vector, pivot 0 must be present, and at most two remaining pivot choices are bits. Output is therefore always $\bot$ or a witness. A record creation, result, or difference touches $O(K_1N_\star+n)$ field elements, since a source-group record uses at most $K_1$ length-$(N_\star+1)$ vectors or $6A_c$ values, and the pairings compute six such combined sketch vectors. For a pairing, forming the inner products in the G2 record or summing per left leg and combining the G1 vectors uses $O(K_1N_\star+n)$ operations. A test uses $O(N_\star)$ for elimination with at most three rows and $O(N_\star+|S|)$ to generate and check the constant number of candidates. Initialization samples $6A_c(N_\star+1)$ field values, enters the $L$ labels as records whose vectors are materialized on first use, and uses $O(nN+L)$ time. There are at most four tests per result. Thus the extractor uses $O((Q+1)(nN+|S|)+L)$ time because $K_1\le n$ and $N_\star\ge1$.

The reduction on input a uniform $A\in R_q^{k\times\ell}$ samples the seed and programs the raw seed-oracle answers on columns $1,\ldots,\ell$ as $E(A_{ij})$. It samples every other answer lazily as an independent uniform tuple, including column zero, and returns the same tuple on repeated queries. Thus each programmed conceptual coefficient entry is exactly $A_{ij}$, and the raw tuple law is the same as in encryption by invertibility of $E$. If the challenge is supplied in the coefficient representation, the reduction performs these forward transforms once during its initialization. This costs $O(k(\ell+1)d_R^2)$ field operations, within $O(nD)$ for the fixed-degree scored branch because $kd_R\le n$, $\ell+1\le N+4\le D$, and $d_R$ is guarded by C5. This term belongs to $C_R$. It samples encryption coins as specified, produces the ciphertext for $m_b$, and simulates all generic labels and names and random oracles by the protected lazy tables. It runs $\mathcal A$ once. The extraction steps use the answered generic transcript without its output or the random-oracle query transcript, while the lazy tables implement exactly the direct oracle law. Because the programmed entries are jointly independent uniform ring elements for uniform $A$, all oracle answers including entries at the selected seed have exactly the joint law of the experiment. Private evaluation points are sampled independently of the run.

The reduction keeps records evaluated at its private test point, using the protected rules for guessed operands and for existing records. It tries the first GT result whose label has an existing record of different private value, using the difference expression, and also the target label's record if present. For each tried expression it computes three independent gradient vectors in the plain sector at private recovery points, tests their span for a kernel vector, and applies Euclidean LIFT with radius $B_{\rm E}$ if there is such a vector, making the selection specified in Amendment msis_bound. An output from LIFT is a short multiple of that kernel vector. The coefficient of $T^0$ in $z(v)$ is $v_0$. Slots 2 through 3295 give the uniform $A$ equations on the packed input when $v_0=0$. Slot one gives $H^\top v=0$. Thus a nonzero kernel vector has $v_0=0$ and satisfies $A\hat v=0$. Its short multiple has $x_0=0$ and $\|x\|_2\le B_{\rm E}$ by that lifting algorithm. Reduction and packing commute, and packing preserves all ordinary and tag coordinates by Amendment ell and adds only zeros. This packs the output into a nonzero Euclidean-norm-at-most-$B_{\rm E}$ solution to $A\hat x=0$, exactly for the challenge whose rank, columns, bound, and norm are costed by M1. If no such output is found the reduction returns $\bot$. Denote its success probability by $s_b$. The cost is $t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT}$ with $Q_H$ the maximum per-oracle query count, $C_R=O((N_\star+n)D+\mu)$ for the fixed simulation setup and postprocessing, and $T_{\rm LIFT}$ the time of the lifting step. The reduction-time argument in C7 proves this reduction-time bound on the revised lists, including the original private record and gradient loop costs and the new fixed setup. The inverse conditions and comparison count do not enter those time calculations. The Euclidean lifting-time proof in Amendment msis_bound applies since $2B_{\rm E}<q$ and $B_{\rm E}^4<q^3$ by (I6). In particular the cost is $t+O(Q+d_R Q_H+\mu)+\operatorname{poly}(D,\log q)$ using $n,N_\star\le D$.

Here is how the first-mark bounds apply to these algorithms. The degree and view for the new field encoding and the needed gradient formula are derived above. The record invariant uses no inverse premise: setting all guesses to zero commutes with additions and pairings, and before the first mark every reused label comes from formally equal expressions. Formally equal target expressions have identical stacks by the fiber equations applied to their difference for every field search vector. Thus their records also have equal sketches. A good mark's stack is usable with the three field ties of Amendment C7 by the revised view. Its rank is at most three by $g^{-4}<\mu_{\rm tr}<\theta$ from (I5) and the protected stack rank bound. The full classification applies to every actual tied stack of dimension at most three, including zero-corner marks, because the three ties just derived are the original field identities. A kernel vector in its row space has coordinate 0 equal to zero, and its one-dimensional guessing probability is at least the stack's, by the protected guessing-probability lemma. Amendment msis_bound gives a short multiple at Euclidean radius $B_{\rm E}$ for every such kernel vector. The amended LIFT therefore succeeds on that selected kernel vector.

At a first good difference mark its difference is formally nonzero, so the cleared polynomial is nonzero in the coins at some fixed search vector. This makes it a nonzero joint polynomial in coins and search coordinates. The private test uses independent uniform search coordinates and valid coins; the product-set bound gives failure probability at most $d_f/(q-D)$. Earlier formal equalities are equalities at every private point by the record invariant, so outside this failure the reduction picks exactly this difference. The degree bound and the uniform valid coin ranges give probability at most $\varepsilon_f$ for this failure. For a first good key mark the target record already has its expression by the record invariant and persists. Name negatives are target-group results and receive the same private and sketch tests. For a recognized good mark, the coefficient-vanishing and derivative calculation of the algebraic view subsection place each sector gradient in that sector row space. There is no nonzero alpha stack. For any proper subspace of the mark row space choose a linear form zero on the subspace and nonzero on the row space. Its value on one gradient, divided by $\pi$, is a polynomial of degree at most $n+2+2K_2$, using the seed-mode bound in the C7 degree ledger. This polynomial is nonzero by isolating the constant term in $\varepsilon$ and the distinct monomials $s_X\upsilon^{k_c}y_i$. The valid values for the independent coin coordinates have sizes at least $q-D$, by the independent coin support argument. The polynomial root bound, with $q-D$ in place of $q$ in its proof, bounds the chance of failing to increase the span while it is proper. Three independent points and rank at most three give failure at most $3(n+2+2K_2)/(q-D)$. This recovery probability is at most $\varepsilon_f=(d_f+60)/(q-D)$ since $d_f=3D+2n+2K_1+7$, $2n\le D$, and $2K_2\le n$. Together with the private-test failure bound this gives the same total allowance $2\varepsilon_f$ for the uniform seed. Outside these failures the reduction finds a kernel vector in the appropriate span and produces the MSIS output. The unconditional probability of such a mark is at most $s_b+2\varepsilon_f$.

For a good first mark with no kernel vector, the classification proved in Amendment C7 gives an extended witness in its row space. Its ordinary projection satisfies the external system. In that sector the linear map from a tuple of probes to $\sum_c W_cv_c$ has image the row space, as each matrix is symmetric and the sum of its images is the row space of the stack. Uniform independent probe tuples give three independent uniform vectors in this space, even conditional on the run. In dimension $a\le3$, the chance of failing to span is bounded by $\sum_{j=0}^{a-1}q^{j-3}<2/q$: equivalently the $a$ rows of the random $a$-by-3 coordinate matrix are independent uniform three-dimensional vectors and the next row falls in the span of $j$ independent previous rows with probability $q^{j-3}$. At a difference mark the extractor tests the record difference. If the old entry is a pure guess, a guess-free difference requires the result to contain that same guessed variable with coefficient one. The label has therefore been used in an answered call, possibly the current call, and has a zero record by the test. At a key mark it tests the record of the result that obtained the target label. An initially received record has zero stack and thus is no good mark. These facts from the record invariant show that if the sampled vectors span, the witness is among the assignments tested. So the probability of a good first mark with no kernel vector and with extractor failure is at most $2/q$.

Let $u=2Q+2$. Every target query run has a first mark. The protected initial and guessed-mark estimates and the charged-mark estimate of Amendment Ncmp bound their three probabilities by
\[
\left(\binom{L_1}{2}+\binom{L_2}{2}+\binom{L_T}{2}\right)\varepsilon_f,\quad
N_{\rm cmp}(u)(\theta+\varepsilon_f)
+\left(\binom{L+3u}{2}+L+3u\right)\varepsilon_f,\quad
2^\lambda/N_{\rm free},
\]
respectively. These estimates concern the same sampler, oracle and record laws and use only the already checked view and degree properties, budget, and label counts. Together with the two good-mark cases they cover the event of a target key query and no witness. Their sum is at most $s_b+E(u)$: the good-mark excess is $2\varepsilon_f+2/q\le (8u+8)\varepsilon_f$, using $\varepsilon_f\ge1/q$; the remaining terms of $E$ are nonnegative and its guess term contains $2^\lambda/N_{\rm free}$. By (P5) and the generic-ledger implication of Amendment Ncmp $E(2Q+2)\le(Q+1)/2^\lambda$. Hence for each $b$ the target-query and no-witness probability is at most $(Q+1)/2^\lambda+s_b$, with exactly the stated oracle budgets and one MSIS instance. This proves Theorem 5.9 with its extraction time and soundness as above.
