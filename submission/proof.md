# Degree-231 periods with nested fixed polynomial products

## Amendment C5

Put $N_o=N+689$, $N_*=N_o+3$, $d=d_R=231$, $k=19$, $n=4392$, $s_0=61$, $A_c=3n/2$, $S_0=\lceil(D-1)/ν\rceil$, $c_a=\ell-\mathrm{unused\_cols}$ and $m=kd(\ell+1)$. Require $W+V\le 3m$:
\[
W=d[(c_a+1)(3\lfloor k/2\rfloor+2(k\bmod2))+2\lfloor k/2\rfloor]+2(462k+461(c_a+1)),
\]
\[
\begin{split}
V={}&2D+N_o+n_c+2099+(2K_1+6K_2+7)(N_o+4)+4K_2\\
&+(Δ-Δ/ν+2S_0+16)+(J+3)A_c+C_{\rm mask}\\
&+535824+60(n+J+1)+10000+521216+(N_o+1)+100\\
&+7765000+J+2794000+2n(J+1).
\end{split}
\]
Require also $(J-1)Δ+N_o+5+2195\le2D-2$.

Use $p_0=346501$, $a_0=17$ and $f=1500$, with $p_0-1=2^2\,3^2\,5^3\,7\,11=df$. Successive squaring gives $17^e\bmod p_0=(346500,92439,189259,236447,308451,1)$ for $e=(173250,115500,69300,49500,31500,346500)$. Each of the first five residues minus one is coprime to $p_0$, so modulo every prime divisor of $p_0$ the order of 17 is $p_0-1$. This forces primality and makes 17 primitive. Since $q\equiv-1\bmod p_0$, the even-order subgroup $H=\langle17^d\rangle$ contains its residue. Let $g_i=\sum_{u\in a_0^iH}\zeta^u$ for a primitive complex $p_0$-th root, with $i$ modulo $d$. These periods are independent over $\mathbb Q$: a relation of degree at most $p_0-1$ must be a multiple of $1+X+\cdots+X^{p_0-1}$, irreducible by Eisenstein after $X=1+T$, and its zero constant coefficient makes it zero. Period products have integer coefficients in periods and $1$, by invariance of exponent-pair counts under $H$. The relation $\sum_i g_i=-1$ makes their span over $\mathbb Z$ a unital order with basis $b_0=1$, $b_j=g_{j-1}$ for $1\le j<d$. Both changes of basis use additions and negations.

Replace $\zeta$ by $\omega^{a_0^i}$ for a primitive $p_0$-th root $\omega$. Since $q\bmod p_0\in H$, each period value is Frobenius-fixed. Every integral polynomial relation is divisible by the monic conductor polynomial in $\mathbb Z[X]$, whose reduction vanishes at $\omega$. Thus the evaluations are ring maps and their period matrix $F_{ij}=\bar g_{i+j}$ has Gram $p_0P-fJ_d$, where $P$ shifts by the coset of $-1$ and $J_d$ is all ones. Entry $(i,k)$ sums $\omega^{x(1+a_0^{k-i}h)}$ over $h\in H,x\ne0$. Each inner sum is $-1$ except the unique zero-exponent case for the indicated shift, when it is $p_0-1$. The rows and columns of $F$ sum to $-1$. A vector in the Gram kernel has sum zero since Gram column sums are one, and then $p_0P$ kills it. Thus evaluation gives a bijective ring map onto $\mathbb F_q^d$ and preserves uniformity.

Use $\mathbb F_q(\sqrt5)$ since $(5/q)=(q/5)=-1$. As $q\equiv-1\bmod p_0$, raising uniform nonzero inputs to $(q^2-1)/p_0$ is uniform on the order-$p_0$ subgroup by cyclicity. Repeat only on identity, with success $(p_0-1)/p_0$. Every accepted root has order $p_0$. Form the coset sums to fix the public table. This field is contained in $\mathbb F_{q^f}$ since $2\mid f$.

### Ring arithmetic and transpose

Reverse the input phase to turn the Hankel matrix into cyclic convolution by its fixed 231 period values in the base field. The node evaluations and scaled fixed kernels are prepared upon establishing the public period table, independently of encryption seeds, sampled matrices and witnesses.

Compute this fixed convolution as an ordinary polynomial product \(H(X)=A(X)B(X)\), with both coefficient lists padded to length 231. Let \(L=\{-229,-228,\ldots,230\}\) and \(P(X)=\prod_{t\in L}(X-t)\). Put \(P_t(X)=P(X)/(X-t)\) and let \(c=A_{230}B_{230}\) be the coefficient at the prescribed degree cap 460, even when it vanishes. The identity
\[
H(X)=cP(X)+\sum_{t\in L}\frac{H(t)}{P_t(t)}P_t(X)
\]
follows because subtracting the right side gives a polynomial of degree at most 459 that vanishes at all 460 distinct nodes. In particular the field has characteristic greater than 459 and, writing \(t=-229+j\), \(P_t(t)=(-1)^{459-j}j!(459-j)!\ne0\).

For a public scale \(s\), prepare the 460 fixed constants \(s B(t)/P_t(t)\) and the last fixed constant \(s B_{230}\). Evaluate \(A(t)\) by Horner iteration. Multiplication by an input node \(t\) in \([-229,230]\) uses doubling, additions and negation. Multiply the evaluations and \(A_{230}\) by their respective fixed constants using one field multiplication each. The finite outputs are \(v_t=s H(t)/P_t(t)\) and the last output is \(sc\). These are all 461 field multiplications of the forward map.

For reconstruction precompute a balanced product tree on the fixed integers of \(L\), storing \(P_M(X)=\prod_{t\in M}(X-t)\) at a node whose leaves are \(M\). At a singleton use the constant \(T_{\{t\}}=v_t\). At a parent with disjoint child sets \(M_1,M_2\) compute
\[
T_{M_1\cup M_2}=T_{M_1}P_{M_2}+T_{M_2}P_{M_1}.
\]
Induction gives \(T_M=\sum_{t\in M}v_t P_M/(X-t)\). Each \(P_M\) has integer coefficients with absolute values summing to at most \(230!231!<2^{2965}\), by multiplying \(1+|t|\) over all nodes. Their exact signed multiples use binary doubling, additions and negation. Form \(T_L+(sc)P_L\) in the same way. The procedure has quadratically many integer scalings in the degree and a fixed bound on additions per scaling. Fold the 461 output coefficients into the 231 residues by additions. The transpose uses the same circuit because the period matrix is symmetric. The integral-unit-basis conversions use additions.

The Gram inverse is \(P/p_0+(f/p_0)J_d\) by \(P^2=I\) and \(p_0=1+fd\). Since \(F^\top J_d=-J_d\), the inverse map is \(F^\top P/p_0-(f/p_0)J_d\). The first term permutes the input and scales the fixed kernels by \(1/p_0\); the second term computes a coordinate sum and scales it once. Transposition reverses the permutation and matrix. Either inverse costs 462 products. Inverse evaluation sends uniform seed tuples to uniform coefficient vectors. Inactive witness entries are zero. All \(\ell\) columns enter SIS with a priced homogeneous column. Targets programs the seed via \(E\).

The domain also requires integer $0\le\mathrm{unused\_cols}\le N$, $\mathrm{ring\_mode}=d_R$, $\mathrm{ring\_log}=0$, $(q\bmod346501)^{1500}\equiv1\bmod346501$, $\lambda=100$, $N=391693$, $\nu=2048$, $n_c=1692$, $\mathrm{pack\_digits}=231$, $\mathrm{short\_columns}=0$, $\mathrm{form\_pad}=3$, $K_1\ge K_2+1$, $K_2=18$, $J\le24$ and $m\ge55000000$.

## Amendment I2

Use $R_{\rm tr}\ge18$ and require
\[
1000\exp(-99 R_{\rm tr}^2 N/(200(N+692)))\leε_{\rm tr}.
\]
The remaining requirements are $ε_{\rm tr}<μ$, $g^5μ>1$, and $μ<μ_{\rm tr}$, where $μ=θ_c-4ε_{\rm tr}$. The actual covariance trimming radius is $\widehat R=R_{\rm tr}\sqrt{N/(N+692)}$, with $N_*=N_o+3$. I3 proves the upper tail $10^d\exp(-99\widehat R^2/200)$ by Markov's inequality. For counting use the enclosing ellipsoid of radius $R_{\rm tr}\ge\widehat R$, as in I3.

Any projected feature-row deviation from the center is at most $\widehat R(g/\sqrt{12})\sqrt{N_*}$ times that row's coefficient sup norm by Cauchy--Schwarz. A difference doubles this bound, which gives $R_{\rm tr}g\sqrt{N/3}=T_{\rm tr}$ as the factor. The determinant and lifting comparisons in I5 and I6 therefore use the protected definition of $T_{\rm tr}$. The other uses concern the trimming loss and the enclosing ellipsoid.

## Amendment I3

The amended (I3) is
\[
Λ_1\ge 2\sqrt3 R_{\rm tr}\sqrt N_*,\qquad
Λ_2\ge \sqrt2 π R_{\rm tr}^2 N_*,\qquad
Λ_3\ge \frac{20 π R_{\rm tr}^3 N_*\sqrt N_*}{9\sqrt2} .
\]
The rank-two and rank-three geometric lower bounds change. All three inequalities here are checked by the parameter model.

### Which inverse-theorem steps use the change

P3 includes I3. Other admissibility tests are independent of $Λ_i$. The unchanged lattice operations define all prefixes and fibers. The strong regularity bound $mh\leγ_d/g^d$ implies the original one. I2 gives the trimming loss, and mu_tr proves B.18(c) and the actual rank-three rule. The projected counts below feed I3 regularization and I6 inversion.

### Integer-lattice facts used below

For an integral basis $B$ with a largest row minor on $J$, each component of $y\in{\rm span}_{\mathbb R}B$ is $B_iB_J^{-1}y_J$, with entries of the row $B_iB_J^{-1}$ bounded by one in absolute value by Cramer's rule and maximality of the minor. The component is therefore at most $\|y_J\|_1$ in absolute value. When the columns of $B$ generate a saturated integer lattice, their quotient in the ambient free integer group is torsion-free and finitely generated, hence free. Extending these columns by lifts of a quotient basis gives a unimodular basis of the ambient group. Taking its transpose shows $B^\top\mathbb Z^I=\mathbb Z^d$.

For the lifting fact, let $Δ$ be an integer matrix of rank $k'>0$ with a nonzero minor $M$ of order $k'$ on rows $I_0$ and columns $J_0$. Put $δ=\det M$. Assume $δ\ne0\bmod q$, so $M$ is invertible modulo the prime $q$. Given $c^\topΔ=0\bmod q$, write $I_1$ for the remaining rows and choose an integer vector $w\equivδ^{-1}c_{I_1}\bmod q$. Set $u_{I_1}=δ w$ and $u_{I_0}^\top=-w^\topΔ_{I_1,J_0}{\rm adj}M$. Then $u^\topΔ_{J_0}=0$ by the adjugate identity. Those columns span the column space over $\mathbb Q$, so $u^\topΔ=0$. The inside rows also agree with $c$ modulo $q$, by uniqueness of the solution for them using $M$ invertible modulo $q$. For rank zero take $u=c$. These facts use no inverse-parameter condition other than the nonzero modular minor at the lifting step.

### Prefix estimates

Here are the unchanged parts of the prefix lemma on the amended parameter domain. Let $Θ$ be a saturated lattice of rank $d$, with integral basis matrix $B$ and a largest minor on $J$. Order its coordinates with $J$ first, let $I_k$ be the first $k$ coordinates, and let $Θ_k={\rm span}_{\mathbb R}(B_{I_k})\cap\mathbb Z^{I_k}$, $k\ge d$. Let $h_k,m_k$ be its height and largest fiber density. Its rank is $d$ because the selected minor remains invertible. If $Y$ is a basis of $Θ_k$, then $B_{I_k}=Y C$ for an integral nonsingular $d$-square matrix $C$. The fibers of the prefix are thus the level sets of $B_{I_k}^{\top}r$. The group $G_k=B_{I_k}^{\top}\mathbb Z^{I_k}=C^\top\mathbb Z^d$, by saturation and the integer-lattice lemma (b), has index $|\det C|$ in $\mathbb Z^d$. The $d$-row determinants of $B_{I_k}$ are multiplied from those of $Y$ by $\det C$. As their largest absolute value is the original $h(Θ)$, this gives $h_k [\mathbb Z^d:G_k]=h(Θ)$ and shows that $J$ is still a largest minor for $Θ_k$. At $k=d$, the column span is all of $\mathbb R^J$, so $Θ_d=\mathbb Z^J$, $h_d=1$ and $m_d=g^{-d}$. At the full set of coordinates the saturated lattice is $Θ$.

On adding the next row to $B_{I_k}$, let $s_k$ be the order of that row as a column in the quotient $\mathbb Z^d/G_k$. Adjoining it multiplies the size of the subgroup modulo $G_k$ by $s_k$, so $h_{k+1}=s_k h_k$ by the index identity. For a fixed value of $B_{I_{k+1}}^\top r$, the new coordinate is in at most one residue class modulo $s_k$; its allowed values in an interval of $g$ integers number at most $\lceil g/s_k\rceil$. For each such value the remaining prefix has fiber density at most $m_k$. Consequently $m_{k+1}\le m_k\lceil g/s_k\rceil/g$. If $s_k\ge g$ this also makes the new coordinate constant on the fiber. If $s_k=1$, the power inequality $m_{k+1}^b h_{k+1}^{b-1}\le m_k^b h_k^{b-1}$ is immediate. For $2\le s=s_k<g$, use $\lceil g/s\rceil/g\le 1/s+1/g\le s^{-1+1/b}$. To verify the second inequality, if $s\ge2^b$ then $1/s+1/g<2/s\le s^{-1+1/b}$. Otherwise $g\ge2^b$ and the concave function $x^{1/b}-1-x/2^b$ is nonnegative on $[2,2^b]$: it is zero at $2^b$, and at $2$ it is at least $(\log 2)/b-2^{1-b}>0$ for $b\ge7$. The last strict inequality follows from $\log 2>1/2$ and $2^{b-2}>b$ for integers $b\ge7$. This proves the power inequality in all its cases.

Rank-three regularity and the sparse rank-four case are proved in mu_tr.

### Trimming estimate

For the trimming lemma, a centered uniform box entry can be added to a uniform independent variable on $[-1/2,1/2]$ to get the continuous uniform variable on $[-g/2,g/2]$. The added variable's moment generating function is at least one by convexity, so the centered box entry has moment generating function bounded by $\sinh(x)/x$ with $x=tg/2$ at argument $t$. Its series is bounded by $e^{x^2/6}$ because $(2j+1)!\ge6^j j!$ for $j\ge0$, by induction on $j$. Let $Y=B^\top r-\mathbb E[B^\top r]$ and $\Sigma=(g^2/12)B^\top B$. Independence of the box entries gives $\mathbb E e^{u^\top Y}\le e^{u^\top\Sigma u/2}$. With $Z$ an independent standard $d$-dimensional Gaussian, the Gaussian moment generating function gives
\[
 \mathbb E e^{(99/200)\|\Sigma^{-1/2}Y\|_2^2}
 =\mathbb E e^{\sqrt{99/100} Z^\top\Sigma^{-1/2}Y}
 \le \mathbb E e^{(99/200)\|Z\|_2^2}=10^d .
\]
The inequality conditions on $Z$; the last equality follows by scaling each normal density in the integral. By Markov's inequality the probability of being outside the trimming ellipsoid is at most $10^d e^{-99\widehat R^2/200}\leε_{\rm tr}$ by (I2) and $d\le3$. Trimming any subset removes at most that absolute density. This establishes the trimming conclusion without a norm assumption.

### Projected fiber counts

The claim of `lem:sparse` is as follows. Let $B$ be a basis of an integral lattice $Θ$ on $I\subseteq[N_*]$, of rank $d\in[3]$. Take $i'\in[N_*]\setminus I$. Let $F\ne\varnothing$ be a set in the box on $I\cup\{i'\}$ trimmed by $Θ$, and $\Phi(r)=(B^\top r_I,r_{i'})$. If (a) $\Phi(F)$ has affine dimension $d+1$ and lies in a coset of an index-$q$ subgroup of $\mathbb Z^{d+1}$, then
$\Pr[F]\leΛ_d g^d h(Θ)m(Θ)/q$.
If (b) $F^\perp$ has rank $d'$ with $1\le d'<d$, a largest minor on $J\subseteq I$, and every vector of $F^\perp$ restricts to a vector in ${\rm span}_{\mathbb R}Θ$ on $I$, then
$\Pr[F]h(F^\perp)\leΛ_{d-d'} g^{d-d'}h(Θ)m(Θ)$.
Here $F^\perp$ is the lattice of integer vectors normal to the differences in $F$.

For each possible image $(y,x)$, the probability of $B^\top r_I=y,r_{i'}=x$ is at most $m(Θ)/g$ by independence, so $\Pr[F]\le|\Phi(F)|m(Θ)/g$. We count images in $C=\mathcal{T}_Θ\times[2,g+1]$.

For (a), put $s=d+1$, $δ=q$, $J=\varnothing$, and let $p$ be the identity. Write $B=(B_1,B_2)$ with $B_1$ empty, and use $|\det(B_1)_J|=1$.
For (b) put $s=d+1-d'$ and let $Y$ be the normal basis with $Y_J$ invertible. The restriction premise gives $B_J$ row rank $d'$. Extend an integral kernel basis of $B_J$ to a unimodular basis by saturation and write $B=(B_1,B_2)$ in that basis, with $(B_1)_J$ invertible and $(B_2)_J=0$. The latter block has $s-1$ columns. Trimming is invariant under this change of feature basis.

In case (b), the injective map $a=(a_{[d]},a_{d+1})\mapsto(Ba_{[d]},a_{d+1})$ maps the real annihilator of the differences of $\Phi(F)$ isomorphically onto the real annihilator of the differences of $F$, by the restriction assumption. The first annihilator has dimension $d'$ and its integer points form a saturated lattice with basis matrix $V$. The real annihilator of differences of $F$ is spanned by its integer points because those differences are integer vectors, so the restriction premise on integer normals suffices for this isomorphism. Split its rows into $V_1,V_2,V_3$ of lengths $d',s-1,1$. The image of its basis is $Y A$ for an integral nonsingular $d'$-square matrix $A$, as its columns are integral independent normals. At rows $J$, this gives
\[
(B_1)_J V_1=Y_J A .
\]
Consequently $V_1$ is invertible and $|\det(B_1)_J| δ\ge h(F^\perp)$, where $δ=|\det V_1|$. Write $y=(y_1,y_2)$ according to the basis split. Projection $p:(y,x)\mapsto(y_2,x)$ is injective on any affine translate of the kernel of $V^\top$, because there the first block of a difference is determined by $V_1^\top$. It therefore preserves the affine dimension of $\Phi(F)$, which is $s$. The projections of differences of image points lie in the kernel of
\[
 (y_2,x)\longmapsto V_2^\top y_2 + x V_3^\top
          \pmod{V_1^\top\mathbb Z^{d'}} .
\]
The map is onto because $V^\top \mathbb Z^{d+1}=\mathbb Z^{d'}$ by saturation and `lem:lattice-facts` (b), while the $y_1$ contribution vanishes in the quotient. The kernel has index $δ$ in $\mathbb Z^s$. Thus in both cases $p(\Phi(F))$ has full affine dimension $s$, cardinality $|\Phi(F)|$, and lies in $p(C)$ and in a coset of an index-$δ$ lattice.

Triangulate $m$ full-dimensional points in the lattice coset. Begin with an independent simplex. Cone visible boundary faces for an exterior insertion, or subdivide the smallest containing face and its incident simplices for an insertion in the hull. Each adds at least one full simplex. The resulting at least $m-s$ simplices have volumes at least $\delta/s!$ by the lattice determinant. Applying both bounds to $p(C)$ gives
\[
 |\Phi(F)|\le s!{\rm vol}_s p(C)/δ+s
             \le (s+1)!{\rm vol}_s p(C)/δ .
\]

The projection of the ellipsoid $\mathcal{T}_Θ$ to the last $s-1$ coordinates has volume at most $v_{s-1}R_{\rm tr}^{s-1}(g/\sqrt{12})^{s-1}\sqrt{\det(B_2^\top B_2)}$, where $v_j$ is the volume of the Euclidean unit $j$-ball. Indeed, write its enclosing ellipsoid as the image of a unit ball by $R_{\rm tr}\Sigma_Θ^{1/2}$ plus the center. The projected map has a Gram matrix on its range equal to the bottom-right block $R_{\rm tr}^2(g^2/12)B_2^\top B_2$, which gives the product of its nonzero singular values. The interval in $p(C)$ has length $g-1$. In either case $(B_2)_J=0$. By expansion of $\det(B_2^\top B_2)$ into squared row minors, and because $|\det(B_1)_J\det(B_2)_{J'}|=|\det B_{J\cup J'}|\le h(Θ)$ for each $J'\subseteq I\setminus J$ of size $s-1$,
\[
 |\det(B_1)_J| \sqrt{\det(B_2^\top B_2)}
 \le h(Θ)\sqrt{\binom{N_*}{s-1}} .
\]
Combining with the counting bound and $\Pr[F]\le |\Phi(F)|m(Θ)/g$ gives
\[
 \Pr[F]|\det(B_1)_J|δ
 \le g^{j}h(Θ)m(Θ)
      (j+2)!v_j R_{\rm tr}^{j}\sqrt{\binom{N_*}{j}/12^j},
 \ j=s-1 .
\]
Use $\binom{N_*}{j}\le N_*^j/j!$ and $v_1=2,v_2=π,v_3=4π/3$. The three upper bounds on the geometric factor are $2\sqrt3 R_{\rm tr}\sqrt N_*$, $\sqrt2π R_{\rm tr}^2N_*$, and $20π R_{\rm tr}^3N_*^{3/2}/(9\sqrt2)$. They are at most the three allowed $Λ_j$. In case (a), divide by $q$ to obtain the claim. In (b), replace $|\det(B_1)_J|δ$ by $h(F^\perp)$ on the left to obtain the claim.

Under (b)'s restriction premise the same count applies when $d=4$ and $d'=1,2,3$. Whitening projects at most 44 physical box coordinates, giving squared radius at most 132 in units $g^2/12$. Use radius 12 without trimming. The factors $(j+2)!v_j12^j\sqrt{\binom{44}{j}/12^j}$ are below 280, 28000, 2500000 for $j=1,2,3$ by squaring and $\pi<22/7$.

### Regularization with the new count

The claim of `lem:regularize` is that a saturated lattice $Θ$ on $I\subseteq[N_*]$ of rank $d\in[4]$ with $m(Θ)\geμ+(4-d)ε_{\rm tr}$ is contained in a regular saturated lattice of rank in $[d,4]$ and maximum fiber density at least $m(Θ)-(4-d)ε_{\rm tr}$.

Put $e=ε_{\rm tr}$ and induct downward on rank over all prefix sets. Use the sparse rule at rank four. At rank three take the full normal of the maximum input fiber. Containment and saturation give equality if its rank stays three. The rule in mu_tr retains the lattice and its whole fiber or promotes to rank four. A copied child output retains its proof data on the same coordinates. For a final rank one or two, follow copies to the call returning its own input and use that call's prefix trace below. At rank three the certificate is the returned lattice's whole maximum fiber. For $d\le2$, use `lem:prefix` with a largest minor at $J$ and $J$ first in the coordinate order. Denote the prefixes by $Θ_k$, their heights and max densities by $h_k,m_k$, and the step order by $s_k$. The densities are nonincreasing, so each is at least $μ+(4-d)e$. Take a densest fiber of $Θ_k$ to form $F_k$. If the preceding $F_{k-1}^\perp$ strictly contains $Θ_{k-1}$, trim this fiber if the preceding regular lattice has rank at most three, using the lattice $\widetildeΘ_{k-1}$ specified below. Otherwise leave the fiber whole. The density of each $F_k$ is at least $m_k-e$ by `lem:trim`. Its normal lattice contains $Θ_k$. If this inclusion is strict, saturation gives a rank $d_k>d$. Its rank is at most four since a fiber of a rank-$a$ lattice has density at most $g^{-a}$ by fixing coordinates outside an invertible $a$-row minor, and $g^{-5}<μ\le m_k-(4-d)e$ by (I5). Its max fiber density is at least $\Pr[F_k]\geμ+(3-d)e\geμ+(4-d_k)e$. By induction let $\widetildeΘ_k$ be a regular saturated containing lattice of rank at least $d_k$, with $m(\widetildeΘ_k)\ge m(F_k^\perp)-(4-d_k)e\ge m_k-(4-d)e$. This constructs the trimming lattice for the next step, and if $F_{|I|}^\perp\neΘ$ it gives the desired final lattice.

If $F_{|I|}^\perp=Θ$, let $j<|I|$ be the last strict index, or $j=d-1$ when there is none. For $j<k<|I|$ the step order $s_k$ is below $g$. Otherwise `lem:prefix` (b) would make the new coordinate constant in the fiber of $Θ_{k+1}$ containing $F_{k+1}$; its unit vector would then be in $F_{k+1}^\perp=Θ_{k+1}$ and vanish at $J$, forbidden by `lem:lattice-facts` (a). Iterating the power inequality in `lem:prefix` (b) gives
\[
 μ(m(Θ)h(Θ))^{b-1}
 \le m(Θ)^b h(Θ)^{b-1}
 \le m_{j+1}^{b}h_{j+1}^{b-1}.
\]
When $j=d-1$, $m_d=g^{-d}, h_d=1$. The bound on $γ_d^{b-1}$ in (I4) gives $m_d^{b}h_d^{b-1}\leμ(γ_d/g^d)^{b-1}$.

When $j\ge d$, let $\tilde d$ be the rank of $\widetildeΘ_j$. The set $F_{j+1}$ uses this lattice for trimming in ranks at most three and is whole in rank four. Its normal lattice is exactly $Θ_{j+1}$, of rank $d<\tilde d$, and with largest minor on $J$ by `lem:prefix` (a). Let $B_{[j+1]}$ be the restriction of the input basis to this prefix. Any vector of $F_{j+1}^\perp=Θ_{j+1}$ equals $B_{[j+1]}x$ for a real coefficient vector $x$. Its restriction to the first $j$ coordinates is $B_{[j]}x\in\operatorname{span}Θ_j$. Since $Θ_j\subseteq F_j^\perp\subseteq\widetildeΘ_j$, the restriction lies in $\widetildeΘ_j$ by saturation. This is the only use of projected count (b) with a regularized predecessor. It supplies the required restriction even for $\tilde d=4$, where the smaller support constants apply. Since $\Pr[F_{j+1}]\ge m_{j+1}-e\ge m_{j+1}/A_{\rm inv}$ by (I4) and $m_{j+1}\geμ$, the stronger induction bound gives
\[
 m_{j+1}h_{j+1}\le A_{\rm inv}L_{\tilde d,d}γ_{\tilde d}/g^d .
\]
Also $m_{j+1}\le m_j\le\Pr[F_j]+e\le g^{-d-1}+e\leμ P_d^{b-1}$ by the rank of $F_j^\perp$ and (I4). For $d=1$, (I4) allows $2e$ in the numerator and therefore implies the same inequality. Set $L_{\tilde d,d}=Λ_{\tilde d-d}$ for $\tilde d\le3$. In rank four $Γ_4=2$ and $2L_{4,2}\le56000<Λ_1Γ_3$, $2L_{4,1}\le5000000<Λ_2Γ_3$ by I3 and $Γ_3\ge9$. Thus (I4) gives $A_{\rm inv}L_{\tilde d,d}γ_{\tilde d}P_d\leγ_d$. Multiplying yields $m_{j+1}^b h_{j+1}^{b-1}\leμ(γ_d/g^d)^{b-1}$. Now $b>1$ and $μ>0$ give $m(Θ)h(Θ)\leγ_d/g^d$. This proves regularity and finishes the induction.

B.21 also holds verbatim at $μ_{\rm tr}$. Run the same induction with $μ_{\rm tr}$ replacing $μ$ and rank cap three. The rank-three base is B.18(c). For $d\le2$, every trimmed fiber has mass at least $μ_{\rm tr}+(2-d)e$, exceeding $g^{-4}$, so no normal has rank four. For each strict inclusion the input mass is at least $μ_{\rm tr}+(3-d_k)e$ since $d_k\ge d+1$. The recursion loses at most $(3-d)e$ including the current trimming. The base and last-strict-index inequalities use (I4) at $μ_{\rm tr}$, which follows from (I4) at $μ$ because the density denominators increase and $x/(x-e)$ decreases. These inequalities prove the same stronger regularity, which implies regularity with the original $Γ_d$.

## Amendment I4

Require $g^2\le2^{40}\cdot2^λ$ and $γ_i μ_{\rm tr}\le Γ_i μ$ for $i=1,2$, together with
\[
\begin{gathered}
 Γ_3\ge9ξ_{\rm tr},\qquad
 A_{\rm inv}\geμ/(μ-ε_{\rm tr}),\\
 P_2^{b-1}\ge(g^{-3}+ε_{\rm tr})/μ,\qquad
 P_1^{b-1}\ge(g^{-2}+2ε_{\rm tr})/μ,\\
 γ_2^{b-1}\ge g^{-2}/μ,\qquad
 γ_1^{b-1}\ge g^{-1}/μ,\\
 γ_2\ge A_{\rm inv}Λ_1Γ_3P_2,\qquad
 γ_1\ge A_{\rm inv}\max\{Λ_1γ_2,Λ_2Γ_3\}P_1 .
\end{gathered}
\]
The upper range gives $\sqrt g\le 2^{10}2^{λ/4}$, so the expected $O(\sqrt g N_*^{1/4})$ group work is $O(2^{λ/4}N_*^{1/4})$ for the common efficiency derivation.

I3 uses these inequalities for regularization. The unchanged $H_2\geγ_2/(g^2μ)$ bounds the height by the stronger induction inequality. I5–I6 use these bounds for the minor tests and inverse. Trimming and sparse counting depend on the basis, covariance and fiber density, as shown in I3.

## Amendment mu_tr

Set $μ_{\rm tr}=9ξ_{\rm tr}/(8g^4)$, the cutoff for B.18(c), giving $H_3=8g$. Write $e=ε_{\rm tr}$. For the actual inverse use $μ=θ_c-4ε_{\rm tr}<μ_{\rm tr}$, inverse parameters $γ_i$ (gamma1_inv, gamma2_inv) for $i=1,2$, and $γ_i=Γ_i$ for $i=3,4$ with $Γ_4=2$. The I4 guards give $H_i=Γ_i/(g^iμ_{\rm tr})\geγ_i/(g^iμ)$ for $i=1,2$. The I3 induction proves $mh\leγ_d/g^d$ and hence original regularity. I2 proves the trimming loss, I3–I4 the sparse count and regularization, and I5–I6 admissibility and inversion. Other lattice and fiber definitions have no cutoff.

B.18(a),(b) are proved in I3. At the actual cutoff, for saturated rank three of mass $m\geμ+e$, start with the full normal of an untrimmed densest fiber $F$. It contains the input and has mass $m$, since $F$ is a fiber for both and other fibers only shrink. If it has rank four it is already sparse and regular. At rank three it equals the input, and the bounds below give the desired regularity and height or promote to rank four after a deletion of mass at most $e$. At the higher cutoff $μ_{\rm tr}>g^{-4}$ the full normal remains rank three, and every suffix order is below $g$ by B.18(b). The all-small height estimate below applies directly, giving $h\le H_3$ and regularity as in B.18(c).

### Large moduli and sparse normal rows

Write $ρ_0=394100/1000000$. A rank-$d$ box fiber has mass at most $g^{-d}$ by fixing nonpivots. If $d=4$ with mass at least $μ$, or $d=3$ with mass at least $gμ$, each reduced pivot equation succeeds on its independent nonpivots with probability at least $g^4μ\ge394100/1000000$.

For $y+ax=c\bmod s$, $s\ge4g$, freeze the other inputs where success is at least $\rho_0$. Since $s>g$, each $x$ gives at most one $y$, so there are at least $\rho_0g$ successful pairs. They lie in a square $[0,g)^2$ after translation. Their difference lattice has basis $(1,-a),(0,s)$. Dividing the square into $\lceil\sqrt g/4\rceil^2<\rho_0g$ boxes of side at most $4\sqrt g$ gives a nonzero difference. A shortest lattice vector $v$ has sup norm $m_0\le4\sqrt g$. Its two basis coordinates are coprime, since a common divisor would give a shorter lattice vector. Bézout extends $v$ to a lattice basis $(v,w)$ with $|\det(v,w)|=s$. Swap and orient axes so $v=(m_0,m_0\lambda)$, $|\lambda|\le1$; reflections may reverse a half-open endpoint convention. In the ordinate $y-\lambda x$, the coset lines have values $t_0+j\det(v,w)/m_0$, $j\in\mathbb Z$. The square's ordinate range has length at most $2g$, so at most $2gm_0/s+1\le3\sqrt g+1$ lines meet it. For each fixed horizontal coordinate the allowable ordinate interval has length $g$ with exactly one endpoint included, so at most $\lceil gm_0/s\rceil$ lines meet the vertical slice. Integrating gives a total horizontal chord length at most $g\lceil gm_0/s\rceil$. On each line the coset points progress in horizontal steps $m_0$ and hence number at most its horizontal length divided by $m_0$ plus one, even for a singleton boundary intersection. For $m_0\ge3$ other than five, $\lceil m_0/4\rceil/m_0\le3/8$ (check 3 and 4, then use $1/4+3/(4m_0)$). This gives at most $(3/8)g+3\sqrt g+1<\rho_0g$ pairs. For $m_0=5$, there are at most three lines with ordinate gap $p=s/5\ge.8g$. When $|\lambda|\ge2/5$, adjacent horizontal domains overlap by at most $.2g/|\lambda|$, and nonadjacent ones are disjoint. With two lines their lengths sum to at most $1.5g$; three lines require $|\lambda|\ge3/5$ by their ordinate span, giving sum at most $5g/3$. Either count, dividing by five and adding at most three, is too small. Thus $|\lambda|$ is zero or $1/5$. If zero, the direction is horizontal in the original axes, since an original vertical vector has size at least $s$. It gives a slope of exact order five by shortestness. Otherwise the original direction has coordinate magnitudes $(5,1)$ or $(1,5)$. The first gives $5a=us+k$ with $k=\pm1$, so $5\nmid s$ and $u\not\equiv0\pmod 5$. The second gives $a=\pm5\bmod s$. If $m_0\le2$, use $da+e=0\bmod s$ with $d\ne0$, giving ordinary $0,\pm1,\pm2$ or $s/2+k/2$, $|k|\le2$.

Translate every box to $0,\ldots,g-1$. For a half-period slope write $x=2z+\pi$: its phase is $s\pi/2$, residual $kz$, and offset $k\pi/2$. For a slope of order five use $x=5z+\pi$, phase $up\pi$, and residual zero. For $5a=us+k$ the same split gives phase $up\pi$, residual $kz$ and offset $k\pi/5$. Quotients and residues are independent uniform since $20\mid g$. Ordinary slopes contribute directly to the residual sum $S$. The sum of the offsets has magnitude at most $N_*$, so widen the interval to length $g+2N_*$ before any conditioning.

Independent width-one jitter replaces a consecutive integer input of length $m$ and step $b$ with a uniform interval of width $w=m|b|$. The event survives if the target expands by total length $\sum |b|$. At period $L$ each interval has folded density at most $\lceil w/L\rceil/w$ by counting lifts. Further independent terms average its translates. This bounds the extra probability by the width excess times that density.

Any five-phase input makes its phase uniform on the five $p$-spaced points, independently of all residuals and other phases. The widened target hits at most two; the second can hit only in a strip of length $(g+2N_*-p)_+$ modulo $p$. Thus success is at most $(1+\Pr[\mathrm{strip}])/5$. An ordinary nonzero or nonzero half-period residual has smoothed width $g/2,g,2g$ or $5g$, so its folded density at period $p\ge.8g$ is at most $2/g$, giving strip probability below $.41$ including jitter. Any half-period bit shifts the strip by $p/2$ and gives strip probability at most $1/2$. Two nonzero five-phase residuals have smoothed widths $g/5$ each. Their triangular convolution has at most $3/4$ mass in a centered interval of length $g/5$, also modulo $p\ge.8g$ since the support width is $2g/5$. The width and jitter excess at most $2N_*+2$ adds at most $5(2N_*+2)/g<.001$. These cases all fall below $\rho_0$. Hence all nonzero slopes are exact order five, or there is just one slope satisfying $5a=us\pm1$ and the others vanish. The two kinds cannot mix by divisibility of $s$. In the latter case $s\ge5g$ gives strip width at most $2N_*$ and folded density at most $5/g$, again impossible.

An even density decreasing in circular distance has maximal interval mass at the center. Convolution by a centered interval of half-width $b$ preserves this property: its derivative has sign $f(x+b)-f(x-b)\le0$ for $x,b\in[0,L/2]$ by comparison of circular distances. Thus convolution of the selected uniform widths at period $L$ is even and decreasing there, and centered interval averages decrease with width. The same proof applies on the line.

Suppose a slope $\pm5$ remains. A half-phase would project to period $s/2$ with target length $g+2N_*$, but the width-$5g$ interval has density at most $3/(5g)$ there, plus the jitter allowance in the interval width. Half the projected mass is too small. With no phases, for $s\ge5g$ this single width has density $1/(5g)$ at most. For $4g\le s<5g$ it folds to base density $1/(5g)$ and an extra strip of width at most $g$ at the same density. Its overlap with a width-$g$ target is bounded by a periodic tent of height $g$, support radius $g$, centered at maximal overlap. A second width $g$ or $2g$ averages that tent to at most $3g/4$ (by the centered-interval property). A second width $5g$ has density at most $2/(5g)$, hence mass at most $2/5$ within distance $g/2$ of the peak. Its average is at most $7g/10$. In each case the overlap contribution plus the base term and jitter of at most $10$ is below $\rho_0$. Thus $\pm5$ is the only nonzero slope and $s<5g$.

If there are no half-period slopes, keep period $s$ and the original target. Fix inputs outside a forbidden subset. The subsets are eleven unit widths, three double widths, two doubles and three units, or one double and seven units, in units of $g$. The complement is at most ten units, one double and at most six units, or two doubles and at most two units. Smoothing increases the target length by at most eleven and every selected folded density is at most $1/g$. The centered mass for eleven unit widths is $f_{12}(6)=655177/1663200$ by convolution with a unit interval. For one double and seven units the centered mass is $15619/40320$. At period $s/g\ge4$, only the first two translates of the central unit target can contribute. Both begin at distance at least $7/2$. With eleven widths the support is $[-11/2,11/2]$, so each tail contributes at most $2^{11}/11!$ by the endpoint simplex bound. With the mixed list the support radius is $9/2$, so each translate contributes at most $1/(2\cdot8!)$ by the simplex bound, including the double width. The central values follow from simplex inclusion-exclusion
\[
 F(x)=\frac{\sum_{S\subseteq[m]}(-1)^{|S|}(x-\sum_{i\in S}w_i)_+^m}{m!\prod_{i=1}^m w_i}.
\]
At $6$ the twelve-unit density is $655177/1663200$. For the double and seven units evaluate $F$ at $4,5$, giving difference $15619/40320$. For three doubles the maximum density is $3/8$ by scaling three units. For two doubles and three units, adding the target width gives the density of two doubles and four units at four, yielding $23/60$ by the same inclusion-exclusion differentiated. The three-double support radius is three; two doubles and three units have radius $7/2$, so translated targets of either have zero mass. Adding $11/g$ leaves all bounds below $\rho_0$ by C6.

A half-period bit gives weight one half to each of the two phases. The phase union projects to a target of length $g+2N_*$ at period $s/2$, requiring residual success at least $2\rho_0$. The forbidden residual lists are one double, two full widths, one full with four halves, or eight halves. Their centered unit-target masses are at most $65/100,3/4,23/30,15619/20160+2/8!$. The first two follow by splitting one period and by the triangular density. For one full and four halves, add the target length and scale widths by two. The mass at the center is $2$ times the density of widths $(2,2,1,1,1,1)$ at four, giving $23/30$ by the differentiated sum. Its unscaled support before the target has radius $3/2$, so no translates contribute. For eight halves the scaled endpoints are $3,5$, giving the difference $15619/20160$ by the same inclusion-exclusion formula with eight unit widths. At period $s/2\ge2g$, each shifted target begins at distance at least $3/2$ in units of $g$. The eight-half support radius is two, so after doubling the coordinates the endpoint simplex has edge at most one. Thus its two tails add at most $2/8!$. The sum of steps is at most fourteen and folded density at most $2/g$. Adding $(4N_*+28)/g$ leaves each below $2\rho_0$ by C6. The doubled residual has at most seven units or one double and at most three units.

For a modular pivot $s=q>5g$ is coprime to ten, excluding the exceptional slopes and nonzero slopes with zero doubled residual. For a rational pivot equation $y+\sum_j a_jx_j=c$, fix all other $x$ at a choice with at least $ρ_0g$ successful values of the selected $x_j$. A slope with reduced denominator $d$ restricts those values to one residue modulo $d$. Since $g/3+1<ρ_0g$, every $2a_j$ is integral. If all slopes are integral, the interval also bounds each magnitude by two, since a step of magnitude three or more has at most $g/3+1$ hits. Use the ordinary forbidden widths above on the line, where the wrap tails are zero.

Otherwise $2c$ is integral by any success. Integrality of $y$ imposes one nontrivial parity equation on the $x_j$, of probability $1/2$. Fix a legal parity pattern achieving success at least $2ρ_0$ and write $x_j=2z_j+π_j$. The $z_j$ are independent length-$g/2$ boxes. Any $|2a_j|\ge3$ allows at most $g/3+1$ hits in that box after fixing the others, below $2ρ_0(g/2)$. The nonzero smoothed widths are therefore $g/2,g$. The earlier half-period forbidden-width bounds apply on the line, with the same enlargement bound. This leaves at most seven half widths or one full and at most three half widths. Clear the denominator two, including the pivot coefficient. In both pivot settings the resulting row has at most eleven signed units, one double and at most seven units, or two doubles and at most three units.

For a saturated rank-four integer normal choose a largest minor and normalize on its pivots. The normalized entries have magnitude at most one, so the nonintegral rows of the equation system have squared length at most $11/4$. The suffix parity map into $(\tfrac12\mathbb Z/\mathbb Z)^4$ has image dimension $k$. A fiber must meet one parity class of this map, so its mass is at most $2^{-k}g^{-4}$ since the even boxes give uniform parities and pivots are determined. Thus $k\le1$. The suffix image index above the pivot image is $h=2^k$ by B.18(b). The support has at most 44 coordinates. Covolume is at most $11^2=121$ for $k=0$ by Hadamard, and at most $2\sqrt{11/4}\,11^{3/2}=121$ for $k=1$ using one fractional row. This gives regularity with $Γ_4=2$.

### Heights of selected rank-three normals

For the full normal of an untrimmed densest fiber, write $h=\prod s_i$ using B.18(b). If all $s_i<g$, put $a=\lceil g/s_i\rceil$ for $s_i>1$. On $[2,g/2]$, $a^{49}/(a-1)^{48}$ decreases until 49 then increases. Its endpoints are $2^{49}\le g$ and at most $(g/2)/(1-48/(g/2-1))\le g$ by the binomial bound. Since $s_i<g/(a-1)$, each factor is at most $s_i^{-48/49}$, also for $s_i=1$. Their product gives $h\le(g/ρ_0)^{49/48}<5.33g$ using $2^{50}(1000000/394100)^{49}<(533/100)^{48}$.

For the suffix classes $P_i$ in the finite quotient $G$ by the pivot image, let $G_i$ be generated by the first $i$ classes. The order $s_i=[G_i:G_{i-1}]$ gives a unique permitted residue for coordinate $i$ after fixing later coordinates: take the target residual in $G_i/G_{i-1}$, where $P_i$ generates. If that residual lies outside $G_i$ there is no solution. Counting backwards proves the mass bound $g^{-3}\prod_i\lceil g/s_i\rceil/g$, with at most one pivot triple. This holds in any order, and $\prod_i s_i=|G|=h$. Move any coordinate whose earlier order was at least $g$ to the first suffix position. Its order $s$ in $G$ is at least its earlier quotient order. Its factor is $1/g$. A remaining order at least three contributes at most $1/3+1/g<\rho_0$; two remaining orders two contribute $1/4$ since $g$ is even. The lower bound $m\ge\rho_0 g^{-4}$ therefore implies $h/s\in\{1,2\}$.

### Counting all lifts at period at least four box widths

Consider a classified suffix congruence $c_y y+\sum c_i x_i=L\pmod s$ with no pivot variable. In the cyclic ordinary case $c_y=1$ and the suffix has at most ten units, one double with at most six units, or two doubles and at most two units. In a doubled equation $c_y=2$ and the suffix has at most seven units or one double with at most three units, including the index-two case proved below. Removing zeros and reflecting negative coordinates translates the target and makes every coefficient positive on $\{0,\ldots,g-1\}$. The sum of weights $W$ is at most eleven, and $W=10,11$ require unit coefficients, and the mixed $W=9$ is treated separately. If $s\ge4g$, at most three lifts fit in $[0,W(g-1)]$. For a pair the bottom distance and the distance of the top from the other end satisfy $d_1+d_2\le(W-4)g$. With $u$ active suffix inputs besides $y$, each lift count $T$ bounds its original mass by $Tg^{-u-4}$: the other suffix inputs are averaged and the selected $y$ and three pivots are unique. Thus a pair count below $\rho_0 g^u$ excludes a heavy fiber.

**All coefficients one.** Here $W=u+1\le11$. With $W\le4$ only one lift fits. At either end the number at distance $d$ is
\[
 C_W(d)=\sum_{j=0}^{\lfloor d/g\rfloor}(-1)^j\binom Wj\binom{d-jg+W-1}{W-1}.
\]
Reflection gives symmetry. Centered interval convolution preserves unimodality: a neighbor difference subtracts the farther old value on the increasing side. The bound $C_W(d)\le(d+W-1)^{W-1}/(W-1)!$ drops the coordinate ceilings. For $W=5,6$, convexity with $d_1+d_2\le (W-4)g$ bounds the two counts together by $((W-4)g+2W-2)^{W-1}/(W-1)!<.27g^{W-1}$.

For $W=7,8,9,10,11$ put
\[
 f_W(t)=\sum_{0\le j\le\lfloor t\rfloor}(-1)^j\binom Wj(t-j)^{W-1}/(W-1)! .
\]
The density increases to $W/2$ by centered convolution. For $d/g\le W/2$, compare each product in the composition formula with $(d/g-j)^{W-1}$ by telescoping. Each factor is at most six, and the sum of the increments $i/g$ for $1\le i\le W-1$ is below $81/g$. Thus the normalized error is at most $81\cdot6^{W-2}2^W/((W-1)!g)<2^{28}/g$. Summing the two errors gives less than $10^{-6}$.

For $W=7$ the near-end distances sum to at most $3g$. If the larger is at most $2g$, the density sum is at most $2f_7(2)=19/120$. If it lies between $2g$ and $13g/5$, use $f_7(13/5)+f_7(1)=604547/2250000$. Both plus $10^{-6}$ fall below $\rho_0$, so the smaller distance of a heavy pair is below $2g/5$.

For $W=8$ the sum is at most $4g$. Up to larger distance $14g/5$ use $2f_8(14/5)=939007/2734375$. From there to $33g/10$ use $f_8(33/10)+f_8(6/5)=17172506189/50400000000$. Again both plus $10^{-6}$ fall below the cutoff, so the smaller distance is below $7g/10$. The fractions evaluate the finite sum above at arguments below $W/2$.

In these two cases delete the smaller end. The composition bound and $(W-1)/g<10^{-3}$ reduce the loss test to
\[
 51000\cdot401^6<720\cdot1000^6,\qquad
 51000\cdot701^7<5040\cdot1000^7,
\]
respectively. They give loss below $g^{-4}/51000$ on the original boxes. Three lifts cannot fit for $W\le8$ since $W(g-1)<8g$.

For $W=9,10,11$ let $D$ be the greatest nearer-end distance. With $D/g$ in $[L,R]$, at most one other lift is on its half, with distance at most $D-4g$, and opposite lifts have distance at most $\min(D,(W-4)g-D)\le (W-4)g/2<4g$, so there is at most one. Thus use the three arguments $R,(R-4)_+,\min(R,W-4-L)$, starting at $L=0$ and then the preceding endpoint. At a central tie choose either half for the largest lift. Put $N_W(a)=\sum_{j=0}^W(-1)^j\binom Wj(a-1000j)_+^{W-1}$. Each row sums three $N_W$ values over $(W-1)!1000^{W-1}$. 

| $W$ | Arguments in thousandths | Sum of numerators |
|---|---|---|
| 9 | 3354, 0, 3354 | 15870004879176665347403501568 |
| 9 | 4022, 22, 1646 | 15884831841261061546553319168 |
| 9 | 4027, 27, 978 | 15879332045112323430465019687 |
| 10 | 3832, 0, 3832 | 142858162072257727303222374170624 |
| 10 | 4589, 589, 2168 | 142972174472178228614242225383891 |
| 10 | 4604, 604, 1411 | 142953874048287501130812933032469 |
| 11 | 4314, 314, 4314 | 1429058880058974093728908077857616896 |
| 11 | 5176, 1176, 2686 | 1430075145261326342613359002151441408 |
| 11 | 5214, 1214, 1824 | 1430010790908822517835357879586326528 |

Reducing the maximum row for each $W$ gives the I5 fractions in order. The three errors are below $2/10^6$, so for a heavy fiber $D/g$ exceeds the last endpoint. Keep that lift. The sum of the other two $(W-1)$-st powers with $.001$ added decreases up to $D/g=W/2$, since the opposite base is larger. At the three endpoints the numerator sums are $28^8+974^8$, $605^9+1397^9$, $1215^{10}+1787^{10}$. Each over $(W-1)!1000^{W-1}$ is below $1/10000$.

**Coefficients two and one.** With two doubles and at most two units, $W\le6$ and only $W=5,6$ can have two lifts. For $W=5$ there are two active suffix inputs and $d_1+d_2\le g$. For $W=6$ there are three and $d_1+d_2\le2g$. When $y$ is unit, attach unit cubes to the suffix of weight product four. When $y$ is doubled, attach width two at a unit input with its parity fixed by the lift and the other inputs, and width one elsewhere, as in the original-box argument below. Its weight product is two and its rectangle volume two. Reflect at the upper end. Each lift count is at most $(d_i+9)^u/(4u!)$ by the containing simplex, since the shift in weighted sum is at most nine. Convexity with $d_1+d_2\le(W-4)g$ gives total at most $(((W-4)g+9)^u+9^u)/(4u!)<.34g^u$ in each case by $g\ge2^{49}$. Thus two lifts cannot be heavy.

For two doubles and three units, $W=7$, and a pair has $d_1+d_2\le3g$. Unit cells when $y$ is unit, and width-two parity cells when $y$ is doubled, give the common ideal band bound $b_7(d_i/g)$, the density of widths $(2,2,1,1,1)$ including the pivot width. As in the mixed width-nine case the enlargement costs at most $10/g$ per lift. The function increases to $7/2$. Differentiated inclusion-exclusion gives $b_7(1)=1/96$, $b_7(2)=13/96$, $b_7(3)=17/48$. If both distances are at most $2g$ their sum bound is $2b_7(2)=13/48$; otherwise use $b_7(3)+b_7(1)=35/96$. Adding $20/g$ excludes a heavy pair.

With exactly one coefficient two and $u\le4$, a lift pair fits only for $u=3,4$ and then $d_1+d_2\le (u-2)g$. If $y$ is unit, attach unit cubes at suffix tuples, with one doubled weight. If $y$ is doubled, the suffix sum has prescribed parity at each lift; attach width two at the first suffix coordinate and width one elsewhere, as above. The two total volumes give the same count bound $((u-2)g+2u+2)^u/(2u!)<.34 g^u$. The factor two is respectively the weight or the rectangle volume.

For one doubled coefficient and $u=5$ we have $W=7$. Both end distances are at most $3g$ and their sum at most $3g$. If $y$ is unit, attach unit cubes and compare their total volume with the normalized sum of independent interval widths $(2,1,1,1,1)$. At end $d_i$ the band is $[d_i/g-1,d_i/g]$ enlarged at its upper endpoint by at most $6/g$ from attachment. Its density is at most one. If both distances are at most $2g$, the two bands cost at most $2F(2)=7/30$ before enlargement. Otherwise the smaller costs at most $F(1)=1/240$ and the larger at most $F(3)-F(2)=23/60$, because centered interval mass increases up to center. Here $F$ is the sum's cumulative distribution. If $y$ is doubled, the same comparison uses the width-two parity rectangles and the law $F_5$ of five unit widths. The band $[d_i/g-2,d_i/g]$ expands by at most $1/g$ at the lower end and $6/g$ at the upper end. Divide the volume by two. If both distances are at most $2g$ the bound is $F_5(2)=27/120$ before enlargement. Otherwise the bounds are $F_5(1)/2=1/240$ and $(F_5(3)-F_5(1))/2=23/60$. For both laws the values follow by simplex inclusion-exclusion, $F(t)=\sum_{S}(-1)^{|S|}(t-\sum_{i\in S}w_i)_+^5/(5!\prod_i w_i)$ for the respective width list. The listed bounds plus $16/g$ are below $ρ_0$. For the last case $W=8$ with one doubled coefficient and six active suffix inputs, there are at most two lifts, with combined distance at most $4g$. Use the same bands as for $W=7$, now with widths $(2,1,1,1,1,1)$ and length one for $y$ unit, or six unit widths and length two with the factor one half for $y$ doubled. Each of the total band bounds incurs less than $20/g$ for rectangles, since the density is at most one and expansion per end at most $9/g$. If both distances are at most $2.75g$, their coupled sum bound implies the smaller is at most $2g$. Use the tails at 2.75 and 2, including the applicable parity factor. If the larger distance is in $(2.75g,3.5g]$, the smaller is at most $1.25g$. The larger band's mass is at most its value at 3.5 by unimodality and symmetry, and the smaller band is bounded by the tail at 1.25. The sum is below $.373$ before expansion. The respective bounds for both distance regimes are $1431541/5898240,549361/1474560$ for widths $(2,1,1,1,1,1)$ and $131417/589824,732481/1966080$ for six units after the parity factor. Insert $t=11/4,2,5/4,7/2,5/2,3/2$ as applicable in the width-list inclusion-exclusion with exponent six. For the doubled width the numerator summands use $(t-j)_+^6-(t-j-2)_+^6$ with $(-1)^j\binom5j$ over $2\cdot6!$. For unit widths use $(-1)^j\binom6j(t-j)_+^6$ over $6!$. All four exact bounds plus $20/g$ are below $\rho_0$. Thus if the fiber is heavy the larger end distance exceeds $3.5g$ and the smaller is at most $.5g$. The orthant simplex bound on the smaller count is $(.5g+8)^6/(2\cdot6!)$. In the two cases the denominator two again comes from the doubled suffix weight or the parity rectangle volume, respectively. Since $(.5+8/g)^6<(501/1000)^6$, the exact inequality $51000\cdot501^6<2\cdot720\cdot1000^6$ bounds the removed mass by $g^{-4}/51000$.



**The new mixed width nine.** There is exactly one doubled coefficient and seven unit coefficients including the pivot variable $y$. There are seven active suffix inputs. If $y$ is unit, attach unit cells and use the sum of widths $(2,1,1,1,1,1,1)$ in the band $[d/g-1,d/g]$. If $y$ is doubled, attach the width-two parity cells and use seven unit widths in $[d/g-2,d/g]$, with a factor one half. For either case the ideal normalized bound is the same function $b(d/g)$, the density at that point of the sum of one double and seven unit widths. This follows by adding respectively a unit or doubled uniform. The attachments at each lift expand the band by at most $10/g$ in total and the density is at most one. The function $b$ increases to $9/2$ by symmetric unimodality.

Use the same panels with endpoints $3.292,4.239,4.286$ and $W=9$. The three exact caps before attachment are
\[
 30277723690546242973/76904296875000000000,\quad 3972491692830007631068567/10080000000000000000000000,\quad 3972250599010803416987017/10080000000000000000000000.
\]
For direct computation, put $F_D(t)=\sum_{i=0}^6(-1)^i\binom6i[(t-i)_+^7-(t-i-2)_+^7]/(2\cdot7!)$ and $b(t)=F_D(t)-F_D(t-1)$. Each cap plus $30/2^{49}$ is below $3941/10000$, so a heavy fiber has $D/g>4.286$. Keep this lift. For each discarded lift the original-box count is bounded by $(d+10)^7/(2\cdot7!)$ by the endpoint simplex, with the factor two from the doubled width or cell volume. The two distances are at most $D-4g$ and $5g-D$, and the sum of those seventh powers decreases until $D=9g/2$ because the second base is greater. Since $10/g<.001$, the total normalized loss is at most $(287^7+715^7)/(2\cdot7!\cdot1000^7)<1/10000$. This covers two or three lifts, including the doubled-pivot index-two case.


### Pulling the lift count back to the fiber

Every actual tuple has $yP_y+\sum_i x_iP_i=C_0$. Doubling for $h=s$ clears half-period phases. For $h=2s$ it gives $2y+\sum_i k_i x_i=L'\pmod s$ with $k_iP_y=2P_i$, $L'P_y=2C_0$. For each active tuple of a lift $l$, and each inactive tuple, there is at most one original tuple: the lift fixes $y$, and the original equations fix the pivots. Thus if $E_l$ is the set of allowed active suffix tuples on that lift, deleting a set of lifts $L$ costs at most $\sum_{l\in L}|E_l|/g^{u+4}$ on the unconditioned original boxes.

If $c_y=2$ and $c_j=1$, the parity of $x_j$ is forced by $l-\sum_{i\ne j}c_i x_i$. Attach $[2\lfloor x_j/2\rfloor,2\lfloor x_j/2\rfloor+2)$ to $x_j$ and ordinary unit intervals at the other coordinates. For fixed other entries these boxes are disjoint by the forced parity; across other entries their unit intervals are disjoint. This yields the divisor two in the mixed-case counts, with that coordinate shifted by at most one at the lower and two at the upper end. Reflect first at the upper endpoint when applicable. If all coefficients are even, the classified diameter is below $4g$. Consequently the unit and mixed estimates give $\sum_{l\in L}|E_l|<g^u/10000$ for all but one lift. The remaining exact equality gives an independent normal (nonzero $y$ coefficient, zero pivots).

All-small orders give $h<5.33g$. Otherwise move $y$ of order $s\ge g$ first. Then $h=s$ or $2s$, and $s<4g$ gives $h<8g$. For $s\ge4g$ start with a maximum fiber.

In the cyclic case $h=s$, each other suffix tuple admits at most one boxed $y$ and one pivot triple. The cyclic equation succeeds with probability at least $g^4m\ge\rho_0$. Freeze the other coordinates for each slope test. For pure order five, feasible $y$ have one residue modulo $s/5$; if $s\ge5g$ this fixes $y$, contradicting fullness. There are then at most two boxed $y$ values. For the other exceptional slopes the preceding bounds give $s<5g$ as well. These three exceptional cases keep the rank-three fiber and its height $h<5g$. In the remaining cases retain one lift at loss below $g^{-4}/10000\le e$. Its equality adds an independent normal by its nonzero $y$ entry and zero pivots. With no loss this contradicts fullness. Otherwise the retained full normal contains the input, has mass at least $\mu$, and rank exactly four by $g^{-5}<\mu$. It is sparse and regular by the rank-four argument.

If $h=2s$, the order-two quotient by $\langle P_y\rangle$ imposes one nonzero parity equation on the other suffix coordinates, hence exactly half the parity patterns are legal. Every full parity pattern has the same probability. For any fixed other suffix, the feasible $y$ and three pivots are unique as above. Consequently some legal pattern has conditional chance at least $2g^4m\ge2\rho_0$ that a boxed $y$ exists. Inside that pattern the quotients $z_i=(x_i-\pi_i)/2$ are independent length-$g/2$ boxes; the equation is $y+\sum k_i z_i=L_\pi\bmod s$, with $k_iP_y=2P_i$ independent of the pattern.

For each $i$ freeze the others at success at least $2\rho_0$. Its good set has size at least $\rho_0 g$, so two successes attain every difference $j=1,\ldots,\lfloor .287g\rfloor$, since $2\rho_0g>g/2+j$. Their $y$ differences represent $jk_i$ in $[-g+1,g-1]$. Starting with zero, successive representatives differ by the representative of $k_i$: the difference minus that representative has absolute value below $3g<s$. As $4\lfloor .287g\rfloor>g$, this forces $|k_i|\le3$. At magnitude three the progression and target spans sum to less than $s$, and one target lift allows at most $g/3+1<\rho_0g$ successes. Hence $|k_i|\le2$. Apply the forbidden lists of half and full widths to the chosen pattern: each tested total width is at most $4g\le s$, and the periodized centered interval convolutions obey the earlier bounds. At most seven units or one double and at most three units remain.

On the original boxes use $2y+\sum k_i x_i=L'\bmod s$ with the doubled-pivot lift lists. Keep one lift at loss below $g^{-4}/10000\le e$. Its equality adds an independent normal by its nonzero $y$ coefficient and zero pivots. With zero loss this contradicts fullness. Otherwise the retained full normal contains the input, has mass at least $\mu$, and rank exactly four by $g^{-5}<\mu$. The rank-four argument gives regularity.

Expanding the nonunit prefix factors $1/s_i+1/g$ gives $m\le g^{-3}ξ_{\rm tr}(1/h+1/g)$. The leading term is $1/h$, and the other terms total at most $a(1/2+1/g)^{a-1}/g\le(1+2/g)/g$ for $a$ nonunit factors by the mean value theorem, checking $a=1,2$ and the decreasing ratio. Thus $mh<9ξ_{\rm tr}/g^3\leΓ_3/g^3$.

## Amendment I5

Keep $Λ_iγ_i<μq$ for $1\le i\le3$ and $H_1T_{\rm tr}<q$, $4H_2T_{\rm tr}^2<q$, $54H_3T_{\rm tr}^3<q$. Replace the density test by $g^{-5}<μ$ and require $3600000/q+5/g^5<μ$ and $710000g^4<q$. I6 uses the last two tests. Heavy stacks exclude rank four as proved below, preserving the three-gradient view and extraction. Require also

```text
Lambda1*gamma1_inv < (theta_charged-4*eps_tr)*q and Lambda2*gamma2_inv < (theta_charged-4*eps_tr)*q and Lambda3*Gamma3 < (theta_charged-4*eps_tr)*q and g**(-5) < (theta_charged-4*eps_tr) and H1*T_tr < q and 4*H2*T_tr**2 < q and 54*H3*T_tr**3 < q and 3600000/q + 5/g**5 < (theta_charged-4*eps_tr) and 710000*g**4 < q and max(20683374793308673888741301/52500000000000000000000000,47657391490726076204747408461297/120960000000000000000000000000000,1396557759044264006458358400538517/3543750000000000000000000000000000)+2/1000000<3941/10000 and 8*(1+10*(N+692)/2**49)**2 < 52*(3941/10000)**2
```

### Six public rows and prescribed completions

Put $N_o=N+689$ and $N_*=N_o+3$. Exterior and low weights have the entries
\[
 w(j)=(16j+1,(j+1)^2\bmod P,(j+1)^3\bmod P,(j+1)^4\bmod P,C(j),(j+1)^5\bmod P),
 \quad C(j)=\sum_{a=1}^4 w_a(j).
\]
Use $P=2097257$, $P-1=2^3\cdot7\cdot17\cdot2203$. The residues of $2203$ at primes $2,3,5,7,11,13,17,19,23,29,31,37,41,43$ are $(1,1,3,5,3,6,10,18,18,28,2,20,30,10)$, so it is prime. The successive squares of $3$ modulo $P$ are `3,9,81,6561,1101581,1507590,835602,1415679,1950070,1445416,810109,834184,1462284,1441507,1168019,608604,172789,1585126,1492512,1033879,1005965,1328099`. Multiplying at set bits in increasing order gives the residue chains:
2097256: 6561,633978,847355,1; 1048628: 81,1143267,1759762,2097256; 299608: 6561,325319,1240983,1008739,1231323,426366,360681; 123368: 6561,633978,847355,2009213,2078482,807660,1346141,614455,1623884; 952: 6561,325319,2024503,2078561,206968,22951.
For each complementary residue $x$, the Bézout pair $(a,b)$ with $a(x-1)+bP=1$ is $(1048628,-1048627),(722928,-124327),(127424,-98663),(2056774,-22507)$ respectively. Thus $3$ has order $P-1$ modulo each prime divisor of $P$, forcing that divisor to be $P$.


Use low single coordinates $j=0,\ldots,14$. For each $i=4,\ldots,23$, choose a pair at $a_i,a_i+2^{i-4}$ with $0\le a_i<256$, avoiding all earlier indices. At most $2(15+2(i-4))<256$ choices are forbidden. Exterior coordinates are the first $N$ unused indices starting at 256, hence at most $255+N+20$. In particular every used index is below $P-1$, and $16j+1\le 2^{23}+4081$. Equal sums of equally many exterior-type weights with at most five terms on each side give matching first five power sums of $j+1$ modulo $P$. Newton's formula $r e_r=\sum_{i=1}^r(-1)^{i-1}e_{r-i}s_i$, with $e_0=1$, follows by differentiating the product $\prod_j(1+x_jX)$ and multiplying out its logarithmic derivative. It determines the monic polynomial of the multiset, so equality identifies the indices with repetitions.

Use 177 ordinary high pairs with binary increments in directions one ($i=24,\ldots,40$) or two, three, four and six ($i=0,\ldots,39$). Their fifth differences are their first four sums plus $c_i\in[1,2^{32}]$. The 40 checksum bits contribute $-2^j$ in direction five. For an odd $j$ a single pair gives that difference. For even $j=2i$, split it into two pairs with differences $(0,-3^i)$ and $(-2^j,3^i)$ in directions five and six, selecting both second members or both first members. Use 160 fixed-one highs. The nonzero defects $w_5-\sum_{a=1}^4w_a$ are still $-2^j$ and $c_i$. Distinct signed powers of two never sum to zero. Choose the $c_i$ greedily so no signed sum of up to five distinct nonzero defects vanishes, and no new defect doubles an old one or vice versa. The forbidden number is below $\sum_{a=0}^4 2^a\binom{216}{a}+4\cdot216<2^{32}$. For the zero-defect halves, the sixth differences are distinct negative powers of three, with no nonempty signed cancellation or factor-two relation.

A high baseline has first weight $L+16a+1$, $L=2^{42}$, $0\le a<2^{33}$, and other entries in $[0,2^{41})$, with offsets $2^{40}$ and $2^{31}$ on entries five and six. A pair is $x,x+\delta$ with its prescribed $\delta$. All weights lie in $[0,2^{43})$. Order the 397 stages and name the 634 actual high positions. Use two lists of $l$ names each, $1\le l\le5$, for positive and negative occurrences, with repetition. At a pair with net coefficients $a,b$ the contribution is $(a+b)x+b\delta$; at a singleton it is its net coefficient times $x$. Thus all stages after the last nonzero aggregate coefficient contribute known vectors, even when their baselines are unset.

For a word whose last nonzero aggregate occurs now, its sum is $cx+v$ with $c\ne0$ and $v$ fixed. Reverse the word if necessary and put a positive occurrence from the new stage first. There are at most two first names and fewer than 1024 choices in each other slot, including repeats. A future pair difference is represented by its actual two names with their signed multiplicities. For $l\le4$ the forbidden inequalities $|c x_i+v_i|\le2^{26}$ give one box containing at most $(2^{23}+1)(2^{27}+1)^5<2^{160}$ grid points; for $l=5$ equality forbids at most one. The respective word counts are $2\sum_{l=1}^4 1024^{2l-1}<2^{72}$ and $2\cdot1024^9<2^{92}$. Fewer than $2^{233}$ of the $2^{238}$ choices are forbidden. Splitting each allowed integer coordinate grid at clipped interval starts and just after clipped ends makes rectangular cells with constant box membership. In fixed dimension six and word length ten their number is polynomial. Select the lexicographically first legal cell corner.

The first row is odd at all nonhomogeneous nontags and zero on tags, so an odd number of signed unit entries away from the tags is impossible in an integer relation. In the enlarged two-double pattern this leaves at most two units after discarding tags.
 
For an allowed sparse relation, signed multiplicities agree by the first weight modulo sixteen. High multiplicities agree since each side's first residual after subtracting $L$ per high occurrence is in $[0,5(2^{37}+1)+(2^{41}-2^{24})+2^{40}+5(2^{23}+4081))\subset[0,L)$. There is at most one repeated high first-bit increment per side: in the two-double pattern each sign must carry a double. If a high aggregate is nonzero, greedy exclusion applies. Each low side has at most four occurrences and its difference in each coordinate is below $4(2^{23}+4081+3(P-1))<2^{26}$.
 
With balanced high stages and at most one double, each nonzero stage gives one signed difference. The nonzero fifth defects cannot cancel. If only zero-defect halves occur, their sixth powers cannot cancel. If no virtual terms remain, apply the low Newton identities. With two doubles they have opposite signs, and any units must be two of opposite signs. Distinct low weights and nonzero high differences exclude a doubled pair alone. If the doubled pair and unit pair are on opposite sides of the high/low split, a nonzero fifth defect excludes equality, or a zero first difference of a pure-sixth half cannot match the difference of distinct low first weights. With both pairs high, compare twice one difference with another. The $c_i$ avoid equality on nonzero defect; zero defects use distinct powers of three. Doubling the defect of a checksum can reach another checksum defect only at an adjacent index. Exactly one of those nonzero-defect halves has nonzero sixth difference. If both pairs are low use Newton. Thus no nontrivial allowed relation remains.

Give the six rows positive exterior weights, negative pad weights and zero tag entries. Use the low singles to subtract the exterior first-weight residue modulo sixteen. For the empty exterior the residue is zero. A nonempty exterior first weight exceeds 1695. The residual is divisible by sixteen and below $2^{41}$ using $\sum j\le N(N+551)/2$. Encode it with the first-direction pairs. In directions two, three, four and six encode the exterior sum plus $2^{28}$ less the chosen low contributions. At most 35 low pads have weights below $P$, leaving values in $[0,2^{40})$. Each pair uses exactly one member. Set each homogeneous baseline to its fixed and first-pair sums, with the $2^{28}$ offsets in those four directions. Set the homogeneous defect to the fixed and first-pair defects. Use the 40 checksum bits encoding $C=\sum c_i b_i<2^{40}$ from the ordinary choices. Selecting both halves together at each even bit cancels their sixth differences and gives exactly the required fifth correction. All six rows vanish. The first two are public form slots and all six are right-mask directions. The 15 low singles, 257 physical pairs and 160 fixed pads total 689 coordinates.

### Actual bounded sampler

Draw independent uniforms \(u_i\) for \(i=1,\ldots,N_*\) and \(u_\diamond\) on \(\{2,\ldots,g+1\}\). Put \(A_0=\lceil N_*(g+1)/2\rceil\), \(r_i=u_i\) for \(i>0\), and \(r_0=A_0+u_\diamond-\lfloor\sum_{i>0}u_i/2\rfloor\). For any Boolean \(v\) with \(v_0=1\) the public center is \(c_v=\lfloor A_0+(g+3)(1+\mathrm{wt}(v)-N_*/2)/2\rfloor\). The six directions are used only in the independent right masks of C7. Every prescribed padded and tagged witness has all six evaluations zero.

### Rank for stacks from formal identities

The pivot bound in search_spread applies to the actual sampler. In this argument take any stack that annihilates the six public rows and has mass above \(\theta_c\). Every good formal identity has this orthogonality by C7. Its fiber law is the actual bounded law. Rank five or above is light by I5. For a zero-homogeneous rank-four heavy stack, the reduced rows have the sparse coefficient patterns above. The weight evaluation has magnitude below $11\cdot2^{43}<q$ per row. Thus annihilation modulo $q$ is an integer equality and the six-row weight exclusion forces each reduced row to be supported only on tags, impossible at rank four.

If the homogeneous column is nonzero at rank four, the zero-homogeneous rank-three subspace has mass at least $g$ times the stack's mass: conditional on the ordinary boxes, the remaining equation costs probability at most $1/g$ over the diamond. Its reduced rows obey the same support bound at density $gμ$, hence it is the space of the three tags. Fix their values, normalize the last row's zeroth coefficient to one and subtract its tag entries. The remaining equation has conditional probability at least $ρ_0/g$. Condition on the parities $u_i=2x_i+π_i$ of the nontag variables. Then $\lfloor\sum_i u_i/2\rfloor=\sum_i x_i+$ a parity-dependent constant after the fixed tags are absorbed. The diamond fixes the remaining value with probability $1/g$ when it lies in its allowed interval. Thus in some parity class the sum $\sum_i(2v_i-1)x_i$ must fit a length-$g$ interval modulo $q$ with probability at least $ρ_0$, by conditioning away the independent diamond. The $x_i$ are independent intervals of length $g/2$.

For each $α_i=2v_i-1$, fix the other inputs attaining success $ρ_0$ on the length-$g/2$ interval. Two successes have gap one or two, giving a signed integer or half-integer coefficient. The progression plus target spans less than $g^2+g$ in its ordinary part. For an odd doubled coefficient, the two input parities place their progressions near opposite points modulo $q$, so at most one hits. An integer magnitude at least six or an odd doubled magnitude at least seven therefore costs at most $g/6+1<ρ_0 g/2$ successes. All signed magnitudes are at most five.

For integral coefficients keep the independent intervals of length $g/2$ and steps $\alpha_i$. Otherwise fix an input parity pattern maximizing success, at least $\rho_0$. The conditioned variables then have independent intervals of length $g/4$ and integer steps $2\alpha_i$. The fixed offsets absorb the parities. In both cases the span of the integer-step sum plus the target length is below $q$, since the sum's span is at most $5N_*g<q/4$. Thus the target has one effective real lift.

Add independent width-one jitters to the inputs, enlarging the target by at most the sum of absolute steps, bounded by $10N_*$. In either case each nonzero smoothed width is $g|\alpha_i|/2$. If any coefficient is nonzero, the one-dimensional cube density bound of msis_bound gives
\[
 \rho_0\le (g+10N_*)\frac{2\sqrt2}{g\sqrt{\sum_i \alpha_i^2}},
 \qquad
 \sum_i\alpha_i^2\le\frac{8(1+10N_*/g)^2 }{\rho_0^2}<52 .
\]
The strict inequality is the new I5 comparison $8(1+10(N+692)/2^{49})^2<52(3941/10000)^2$. Each nonzero coefficient has magnitude at least a half, so $|\alpha_i|\le2\alpha_i^2$. Thus $\sum_i|\alpha_i|<104$, also when all coefficients vanish, and the following integer comparison uses the weaker bound $150$.

Annihilation of the first public row requires
\[
 2H^{(1)}_0+\sum_i H^{(1)}_i+\sum_iα_i H^{(1)}_i=0\bmod q
\]
where the indices exclude the tags. The signed rational expression is nonzero for every permitted deviation pattern. On a high pair the two first-row weights are $-B,-(B+\delta)$, and its contribution $2B$ from the homogeneous baseline cancels their two copies of $-B$. Each first-bit increment $2^i$ is on one second member only. For low pairs the increments are $2^4,\ldots,2^{23}$; for high pairs they are $2^{24},\ldots,2^{40}$. Thus their total is $S=2^{41}-16$. The 160 fixed high pads contribute at least $160L$ after the homogeneous correction, exterior terms are nonnegative, and the low singles subtract at most 1695. Hence the first two terms are at least $160L-S-1695$.

Write each weight as a base bounded by $L+2^{37}+1$ plus its possible first-bit increment. The deviations contribute at most $150(L+2^{37}+1)+5S$. The whole sum is positive by $10L-150(2^{37}+1)-6S-1695>0$. Its absolute magnitude doubled is below $2^{55}$ by the reference upper bound $160(L+2^{37}+1)+N(2^{23}+4081)+S+1695$ and the same deviation bound. Clearing the possible denominator two cannot give zero modulo $q$. This excludes the nonzero homogeneous case and leaves all orthogonal charged-heavy stacks of rank at most three.

## Amendment I6

Write $B_E={\rm beta\_sis}$, $C_3={\rm cov3}$, $C_2={\rm cov2}$, $e=ε_{\rm tr}$. Require \(2g\theta=1\), \(\theta>\theta_c\), $2β<q$, $β\ge B_E$, and
\[
 R_{\rm tr}=18,\quad b=49,\quad 2^{49}\le g<2^{50},\quad
 10^7N_*\le g,\quad H_3=8g,\quad 20\mid g,\quad 10000eg^4\ge1,\quad H_2^{16}<g^{39},\quad
 3900e\leμ,\quad g^4μ\ge394100/1000000 .
\]
Require $C_3\ge67$, $C_2\ge5100000$, $B_E\in\mathbb Z$, $3\le B_E$, $2B_E<q$, $B_E^4<q^3$, $H_1<g^4$, and
\[
 B_Eg^2μ\ge\sqrt{N_*}γ_1,\quad
 200 B_E^2g^2μ\ge231 C_2q,\quad
 70 B_E^3g^3μ\ge99 C_3q^2,\quad
 B_Egμ\ge67000 C_2+1480000000+200 .
\]
The inverse theorem for the actual sampler is proved next. The exact Euclidean bounds and lift appear in msis_bound. The still stronger protected bound on $β$ in P4 supports the same reduction-time and range hypotheses.

### Joint inverse on the box coordinates

Write $e=ε_{\rm tr}$. Let a nonzero modular row family on box coordinates have maximum joint fiber probability $p>θ_c$. Zero columns can be removed. In each active prefix let $p_i$ be the maximum modular fiber mass. Conditioning the new coordinate proves $p_i\ge p_{i+1}$. Only the current prefix incurs loss: each extension starts from a fresh maximum modular fiber, using the old lattice solely to represent the rows and choose a trimming ellipsoid. We construct a regular saturated lattice of rank $d\le4$ containing the prefix row family modulo $q$ and of mass at least $p_i-4e>μ$. At the first nonzero column, the prefix is contained in $\mathbb Z$ of mass $1/g$; $γ_1\ge1$ by I4.

For an extension write each prefix row as $Bc'$ modulo $q$ in the current basis $B$ and append its last entry to obtain a coefficient vector $c$. Choose a densest longer modular fiber, trimming by the old lattice if $d\le3$. Call the resulting set $F$, of mass at least $p_{i+1}-e$. Rank four uses the whole fiber. Its image $\Phi=(B^\top r_I,r_{i+1})$ lies in the common affine equations for all the $c$, at least one of which is nonzero and defines an index-$q$ coset since an appended coefficient is nonzero. If $d\le3$, the projected count (a) of I3 and $Λ_dγ_d<qμ$ exclude affine dimension $d+1$. If $d=4$, normalize the first four features by $B_J^{-\top}$ at a largest pivot minor, of height $h\le2$. By the sparse-row classification each feature has at most eleven nonzero coefficients, including its pivot, of magnitude at most one. Their widths are therefore at most $11(g-1)<11g$ and the extra width is $g$. Normalization divides the index-$q$ coset's covolume by $h$. The simplex count then bounds a full-dimensional image by $5!h\cdot14641g^5/q+5$ points. Each image point has mass at most $g^{-5}$ by the four pivots and the independent new coordinate. The last condition of I5 on the mass therefore excludes full dimension five.

Let $Δ$ have columns formed by differences of image points from a fixed point and rank $k'\le d$. Choose a maximal pivot $B_J$ of determinant magnitude $h$ and normalize by $A^{-1}$ for $A={\rm diag}(B_J^\top,1)$. All entries of $A^{-1}Δ$ have magnitude at most $T_{\rm tr}$ if $d\le3$ by I2, or $11g$ if $d=4$ by the sparse row bound. Every minor of $A^{-1}$ multiplied by $h$ is integral by the complementary-minor identity, obtained by appending complementary standard columns and expanding after multiplication by $A$. Cauchy–Binet gives the same property for minors of $A^{-1}Δ$. A nonzero $k'$-minor times $h$ has magnitude below $q$ by I5, using $h d!T_{\rm tr}^d$ or $2\cdot24(11g)^4$. Since $q\nmid h$ and all $(k'+1)$ minors vanish, this proves rank $k'$ modulo $q$. The rank-zero case needs no minor. Apply the integer lifting fact of I3 to every $c$ to obtain integer annihilators of the image differences reducing to the chosen coefficients. Their pullbacks $(Bu_{[d]},u_{d+1})$ are normals to $F$ and lift all new prefix rows. This normal lattice has rank in $[1,4]$ by $g^{-5}<μ$, and mass at least $p_{i+1}-e>μ+3e$. Regularization in I3 loses at most $3e$ and yields the next invariant. All domains are subsets of the same $N_*$ coordinates.

For the charged-cutoff inverse, let the zeroth-zero row annihilate all six directions and have mass above \(θ_c\). In particular these properties hold for the zeroth-zero row of a good stack by C7 and the linear-image inequality. The terminal normal lattice admits a short multiple of that line by the lattice mass and rank-four intersection estimates and the rank-one to rank-three length bounds in msis_bound. Those estimates use only the just-proved lift, the density and the six public equations, without assuming the conclusion here. Its Euclidean radius $B_E$ is at most $β$, and the infinity norm is bounded by the Euclidean norm. Restore zero coordinates, including coordinate 0. This proves the charged-cutoff inverse for every such orthogonal line. The unconditional raw-heavy inverse is proved in msis_bound at the separate \(\theta\).

## Amendment Ncmp

For the variable $u$ used by the bound $E$, set
\[
N_{{\rm cmp}}(u)=\frac{u(u+10)}8\,\frac{\theta_c+\varepsilon_f}{\theta+\varepsilon_f}.
\]
The raw cutoff is \(\theta=1/(2g)\) and \(\theta_c=\mathrm{theta\_charged}<\theta\) is the cutoff for the formal monitor. The protected term \(N_{\rm cmp}(u)(\theta+\varepsilon_f)\) is exactly \(u(u+10)(\theta_c+\varepsilon_f)/8\); the count is normalized to the raw multiplier. A good mark has a guess-free fixed-\(r\) identity with nonzero stack and \(\operatorname{gp}>\theta_c\). Other \(E\) terms stay as in (P5).

### Coupling and bad events

Fix $M,Q$. Use an independent uniform masked string through the first target query and sample the formal-equality transcript independently of coins and $r$. Run this simulation without stopping at the analytical target-hit test. Enter distinct received expressions. In a group with $k$ assigned valid strings and $t$ classified invalid strings, the probability that a newly tested string is valid is $(q-k)/(2^{\ell_{\mathsf{lab}}}-k-t)$ by a uniform permutation of unclassified strings. Conditional on validity its exponent is uniform among the remaining $q-k$ field values. Share the validity bit between the simulations as long as the assigned counts agree. The simulator retains internal validity bits even when a failed multi-input call does not distinguish invalid positions in its public output. The adversary receives only the actual oracle response. Introduce a fresh variable only for a valid guessed operand, add formally new results, and assign each result a uniform remaining label. Each call adds at most three expression entries. Assign independent uniform exponents to valid symbolic guesses, using the same value for the evaluated run if free and redrawing uniformly from unused values otherwise. This yields the exact random injection law up to the first coincidence. The transcripts agree up to the first coincidence of formally distinct entries in one group. A resampled guess is already a bad coincidence. A good later collision cannot introduce a fresh guess and is marked by the result and old entry. Initial collisions receive the initial mark. Before any collision, a charged target query is a known target entry with a bad expression: an unassigned entry would give the guess mark. Thus every charged first mark belongs to the union of bad noninitial collisions and bad target-value events.

For a guess-dependent expression $D$ (a collision difference or a key entry), a nonzero guess coefficient is constant or a formally nonzero source expression, since only pairings multiply sources. The latter is nonzero after clearing at fixed $r$ by the source view and $\epsilon_f<1$. The event polynomial has degree at most $d_f+1$, including pure guess products of cleared degree at most eight. Independent coin supports of size at least $q-D_{\rm QAP}$ bound its root probability by $\epsilon_f$. Here $D_{\rm QAP}=D$ of Amendment D. Guess-free source differences cost $\epsilon_f$ by the source view. For guess-free target events the view bounds coincidence by $\epsilon_f$ unless there is a formal identity $D=\chi\kappa$ at the given $r$, where $\chi=0$ for a collision and 1 for a key. Such an identity for a formally distinct pair or a nonformal key has a nonzero fixed stack. A bad stack is light, so its fiber costs at most $\theta_c$.

### Counting the light-stack charges

Only guess-free target events incur $θ_c$. At call $j$ the later entry of such a collision is the result; a fresh operand introduces its own variable. The earlier entries include at most two received, $j-1$ results, and pure guessed variables. At most one of the latter can have a guess-free difference with the result, since the difference of two distinct guess variables is nonzero. Thus at most $j+2$ comparisons can cost $θ_c$. Target entries that are guess-free must be received or results, at most $Q+2$. Their total with comparisons is $\sum_{j=1}^Q(j+2)+Q+2=u(u+10)/8-1$.

The full count for all other bad events is bounded by the number of pairs plus the number of entries in a table of at most $L+3Q$ entries, and hence by $\binom{L+3u}{2}+L+3u$. The pair count may overcount comparisons between different groups, which only increases the bound. Combining the union bounds establishes the amended charged-mark estimate
\[
 \Pr[\text{charged first mark}]
 \le N_{{\rm cmp}}(u)(θ+ε_f)
       +(\binom{L+3u}{2}+L+3u)ε_f .
\]
This bound holds for each $M$.

### Generic ledger and scope of the amendment

The bound $E$ with this normalization has nonnegative coefficients and degree two: $N_{\rm free}>0$ and $L\ge1$ give this also for the expanded binomial term. Thus $E(2Q+2)-(Q+1)/2^\lambda$ is convex. By P5 it is nonpositive at $Q=0$ and at $Q=2^\lambda-1$, so it is nonpositive throughout. At $U=2^{\lambda+1}$ the change in $u(u+10)/8$ is $U^2/8+5U/4-3>2^{2\lambda-1}$, and all other terms in $E(U)-E(2)$ are nonnegative. P5 therefore gives $\theta_c<2^{1-2\lambda}$. Also $E(2)\ge24\epsilon_f$ gives $\epsilon_f<1$.

Only the charged-mark union bound uses this count. The factor-one-half lemma uses uniform-mask coupling, initial and guessed marks use received comparisons and unassigned-label uniformity, and the reduction uses the degree, gradients, rank and short-vector bounds. None depends on the count. For $f_i=\Pr[\mathsf{Tgt}\wedge\mathsf{Fail}\mid b=i]$, Targets bounds $f_i\le(Q+1)/2^\lambda+s_i$. The factor-one-half lemma bounds successful guessing with failed extraction by $1/2+(f_0+f_1)/4$. For the common running time $t_R=t+O(Q+d_RQ_H+\mu)+\operatorname{poly}(D,\log q)$, each $s_i\le\operatorname{Adv}^{\rm MSIS}(t_R)$. Thus the error corollary gives $(Q+1)/2^{\lambda+1}+\operatorname{Adv}^{\rm MSIS}(t_R)$ at that extractor time. Outside the budgets probability at most one gives the corollary's trivial error $1/2$.

## Amendment D

Keep the external system $S$ on $N$ bits. As in I5 extend it internally by 689 unconstrained Boolean padding bits and three Boolean tags. Its $N_*+1$ positions include the homogeneous coordinate. The prescribed completion gives all eight tag variants of every external witness, and any satisfying internal assignment projects to an external witness.

Use $N_*+1$ distinct Booleanity points $d_0,\ldots,d_{N_*}$, a distinct key point $ρ$, and the same $n_c$ cosets of size $ν$ for the external constraints. Hence $D=N_o+5+ν n_c$. Use the protected subgroup placement in the finite scored algorithm with this $D$. The algebraic identities apply to every admissible set of points. At $d_0$ set $A=0,B=e_0$. At $d_i$, $i>0$, set $A=e_i-e_0,B=e_i$, including all pad and tag Booleanity points. Fix a public primitive eighth root $\omega_8$ in the scalar field, which exists because $8\mid q-1$. Set $c_*=(\omega_8+\omega_8^{-1})^{-1}$; indeed $(\omega_8+\omega_8^{-1})^2=2$ since $\omega_8^2+\omega_8^{-2}=0$. At $ρ$ set $A=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$ and $B=c_*(e_{\mathsf b_1}+e_{\mathsf b_2}-e_0)$. On the constraint cosets keep the protected evaluations, extending those linear forms by zero in all pad and tag entries. The coordinate polynomials are the unique interpolants of degree below $D$. Store their sparse point-value descriptions rather than a dense coordinate-by-degree table. Define $Z_0$ to vanish at all $d_i$ and $ρ$, $Z$ at every evaluation point except $ρ$, $Z_*=(X-ρ)Z$, and $L_ρ=Z/Z(ρ)$. Thus $Z_*=Z_0Z_{\mathcal K}$, where $Z_{\mathcal K}=\prod_t(X^ν-δ_t^ν)$ is the monic coset vanishing polynomial.

Here is the QAP criterion under this setup. For a symmetric $W$, $P_W=A^\top W B$ takes values $0$ at $d_0$, $W_{ii}-W_{0i}$ at $d_i$ with $i>0$, and $c_*^2(W_{\mathsf b_1,\mathsf b_1}+W_{\mathsf b_2,\mathsf b_2}+2W_{\mathsf b_1,\mathsf b_2}-W_{0,\mathsf b_1}-W_{0,\mathsf b_2})$ at $ρ$. Once the Booleanity tests hold, this last expression equals $W_{\mathsf b_1,\mathsf b_2}$, using symmetry and $2c_*^2=1$. On each constraint coset $P_W/Z_0$ is the list of terms in that constraint's quadratic test. Let $R_W$ be the polynomial of degree below $ν n_c$ interpolating these coset values. The sum of $X^a$ on $δ_t\mathcal G$ is zero unless $ν\mid a$, in which case it is $νδ_t^a$. Among degrees below $ν n_c$, the multiples of $ν$ give an invertible Vandermonde matrix in the distinct $δ_t^ν$. Consequently all coset sums vanish if and only if $R_W$ omits all divisible powers. Under the Booleanity and constraint tests, $P_W-W_{\mathsf b_1,\mathsf b_2} L_ρ-Z_0 R_W$ vanishes at every evaluation point. It is therefore divisible by $Z_*$, with quotient degree below $D-1$ from $\deg P_W\le2D-2$. Equivalently $P_W-Z_0R_W$ is divisible by $Z$ with quotient degree below $D$. Conversely, either such identity with an allowed $R$ implies the Booleanity values and the coset sum tests by evaluation, and $R$ is the unique interpolated remainder. In the key identity, evaluation at $ρ$ gives exactly the specified corner $W_{\mathsf b_1,\mathsf b_2}$. For a witness vector $v$, these identities apply to $vv^\top$, with $P_v=A_v B_v$ and key corner $\mathsf b_1\mathsf b_2$.

The new key evaluation has $A(ρ)=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$, which together with $A(d_i)=e_i-e_0$ for $i>0$ spans all form coordinates: the differences span the hyperplane of coordinate sum zero and $A(ρ)$ has coordinate sum $2c_*\ne0$. The vectors $B(d_i)=e_i$ are still a basis. These properties, the QAP criterion and the updated $D$ are the only changes in the generic comparison and coincidence arguments, explicitly used in C7. The point descriptions consist of the nonzero input terms and $O(D)$ point data. For evaluation of all coordinate polynomials at a scalar off the point set, tabulate the $D$ Lagrange weights there and accumulate the listed nonzero coordinate entries times their weights. For a witness, accumulate the point values of the two scalar witness polynomials and interpolate only those two polynomials, not the coordinate table. The same subgroup interpolation and vanishing-polynomial algorithms therefore give $O(|S|+D\log D+\log q)$ setup and the claimed scalar polynomial work with these point sets. The extra Booleanity evaluations and the key evaluation add only a constant number of nonzero coefficients. The score still uses the fixed original nonzero-coefficient charge.

## Amendment ell

Set $\ell=\lceil N_o/d\rceil+3+\mathrm{unused\_cols}$. Pack the ordinary and prescribed pad coordinates consecutively in the $d$ basis slots of every ordinary column, padding its final partial word with zeros. Put each tag in the constant position of its separate next column. Append the stated number of inactive columns to the encoded witness with zero bits in every slot. The homogeneous coefficient has a separate column zero. All underlying columns are sampled uniformly and independently.

This injective placement preserves Euclidean norm and commutes with reduction and scaling. The form begins with $v_0,(H^{(1)})^\top v,(H^{(2)})^\top v$; n supplies the matrix and zero slots. Thus a kernel vector has $v_0=0$, $A\hat v=0$, and its short multiple packs to a nonzero solution of the same norm in dimensions $kd_R,\ell d_R$. For each fixed honest tagged variant, condition on all other seed columns. Since $v_0=1$, column zero makes the matrix slots uniform; the constant stays one and padding zero. This affine law is used for the key weight and fallback below.

## Amendment C6

The fixed numerical comparisons in C6 are

```text
n >= 18 and n%2 == 0 and seed_mode == 1 and n <= 4800 and is_int(seed_degree) and 2 <= seed_degree and seed_degree <= 128 and n%(2*seed_degree) == 0 and (((((q%(n/seed_degree))**seed_degree)%(n/seed_degree))-1)**28)%(n/seed_degree) == 0 and 2*n <= D and Delta >= n+3 and (655177/1663200+2*2**11/39916800+11/2**49<394100/1000000 and 15619/40320+1/40320+11/2**49<394100/1000000 and max(3/8,23/60)+11/2**49<394100/1000000 and max(65/100,3/4,23/30,15619/20160+2/40320)+(4*(N+692)+28)/2**49<394100/500000 and (28031/100)*(1+2/10**7)**6<(16743/1000)**2  and 4*(16743/1000)<=67)
```

Require $18\le n\le4800$, $n$ even, ${\rm seed\_mode}=1$, $s_0={\rm seed\_degree}$ integral with $2\le s_0\le128$, $2s_0\mid n$, $2n\le D$, and $Δ\ge n+3$. Put $r_H=n/s_0$, an even integer. Require $r_H\mid(q^{s_0}-1)^{28}$. This is the C6 residue test. It ensures that every prime divisor of $r_H$ divides $q^{s_0}-1$. Amendment n gives the slots of the even field of degree $n=kd_R+{\rm form\_pad}$ for the half-turn and key-weight rank. Set $e=1$, $F_0=\mathbb F_q$, and $Q=q^{s_0}$.

The fixed shape is $s_0=61$, $r_H=72$. The fixed group order has remainder one modulo 72, so $Q\equiv1\bmod72$ and in particular $v_2(Q-1)\ge3$. Choose the first monic degree-$s_0$ polynomial $F$ in residue order passing $X^{q^{s_0}}=X\bmod F$ and $\gcd(X^{q^{s_0/l}}-X,F)=1$ for primes $l\mid s_0$. These ensure simple factors of degree dividing $s_0$ with none of proper degree. Such a polynomial exists because the proper subfields of $\mathbb F_{q^{s_0}}$ have union of size at most $s_0q^{s_0/2}<q^{s_0}$. In $K=\mathbb F_q[X]/(F)$ select the first $c_H\ne0$ passing $c_H^{q^{s_0/l}}\ne c_H$ for primes $l\mid s_0$ and $c_H^{(Q-1)/p}\ne1$ for primes $p\mid r_H$. Cyclicity gives proportion $\prod_{p\mid r_H}(1-1/p)>1/4$ for the order tests, and the subfield exclusions cost at most $s_0q^{s_0/2}<(Q-1)/16$. The selections are fixed public precomputation.

Write $o=\operatorname{ord}(c_H)$ and let $t^{r_H}=c_H$. The relation $m/\gcd(m,r_H)=o$ for $m=\operatorname{ord}(t)$ gives $m=r_Ho$, since $v_p(o)=v_p(Q-1)>0$ at primes $p\mid r_H$. For such primes, $v_p(Q^j-1)=v_p(Q-1)+v_p(j)$. For a prime-power step expand $(1+u)^p$; $pu$ has unique minimal valuation since $v_p(u)\ge1$, and $v_2(u)\ge2$ at two. For exponents prime to $p$ the geometric factor is a unit. This proves the formula by iteration. Thus $m\mid Q^j-1$ exactly for $r_H\mid j$, and the degree over $K$ is $r_H$. Since $t$ generates $c_H$ and hence $K$, the total degree is $n$. Its monic polynomial $P_T(T)=P_c(T^{r_H})$ uses the conjugate product $P_c$ of $c_H$. At $j=r_H/2$ the valuations give $m/2\mid Q^j-1$ and $m\nmid Q^j-1$, so the half-turn maps $t$ to $-t$. The reduced $V$ therefore has even powers only.

For $b_j=q^j\bmod r_H(Q-1)$, the reduced $j$th Frobenius of $T^a$ is $c_H^{\lfloor ab_j/r_H\rfloor}T^{ab_j\bmod r_H}$, expanding the coefficient in the base powers of $c_H=T^{r_H}$. This formula follows from $t^{r_H}=c_H$ and $c_H^{Q-1}=1$. It yields at most $s_0$ monomials in one residue. Consecutive quotients increment by $\lfloor b_j/r_H\rfloor$ or one more, so two powers for these steps cost $O(\log q)$, then generating all representatives and evaluating them takes $O(n)$ for bounded $s_0$ with the powers of the evaluation point available. These coefficients feed the same ring transpose circuit. The coefficient kernel and all three field projections remain those of this monomial form.

The rational guards bound the phase overlap and forbidden subset densities in mu_tr and the two covolume constants in msis_bound.

## Amendment C7

Require $\mathrm{base\_degree}=\mathrm{base\_left}=\mathrm{base\_right}=\mathrm{scalar\_rel}=1$, $K_1=122$, $K_2=18$, $2K_1K_2=n$, $\mathrm{mask\_stride}=18$, $q\equiv1\bmod72$ and $C_{\rm mask}=52481$, with \(\mathrm{independent\_masks}=1\) and \(\mathrm{mask\_directions}=6\). Put $e=A_H=B_H=1$ and $h=n$. In C6's degree-61 base field write $U_0=T^{72}=c_H$ and let $H$ be the subspace of elements of degree at most 30 in $U_0$. It has dimension 31. Put $\tau_F=σ^{n/2+1}$. For each $0\le j<36$, $\tau_F(T^j)=T^j a_j$ with $a_j\ne0$ by $q\equiv1\bmod72$. The dimension formula for $H\cap(a_j\tau_F|_K)^{-1}H$ gives at least $62-61=1$. Fix its first nonzero echelon vector $r_j$ in the base power basis, using $r_0=1$. Set $R_j=T^j r_j$ and $L_a=T^{72(a\bmod61)+36\lfloor a/61\rfloor}$ for $0\le a<122$. A superscript plus is the reduced representative of $\tau_F$.

For each residue modulo 72 the 61 products $L_a R_j$ in it are a basis because they are the base power basis multiplied by $r_j\ne0$. E/O use the even/odd $j$, respectively, and V reuses the even $j$. Expand $U=zσ^{n/2-1}(z)$ and $V=zσ^{n/2}(z)$ in these product bases to obtain the weights. Each scale has independent right digits and cell products modulo $P_T$. The key basis element is one. To extract weights multiply the component in each residue by $r_j^{-1}$ with three fixed polynomial products of length at most 121. First multiply by its fixed inverse representative. Then reverse the high coefficients and multiply by the precomputed reciprocal of the reversed monic modulus, truncating to 60 to recover the reversed quotient. Subtract the quotient times the fixed modulus. Each fixed product uses ordinary coefficient convolution of at most 61 coefficients by at most 61, hence at most $61^2$ products. In the quotient step truncate the reversed reciprocal and the high input to 60 coefficients, since only 60 quotient coefficients are needed. The transposed circuit uses the same bound, so each coordinate extraction or transpose costs at most 11163 products per residue. The V list uses only the 36 even residues. Both left degrees are at most 4356, both right degrees at most 2195, and the V degree at most 2194. Cache all C7 tables.

### Factor masks and publication

For each right leg \(\ell\) independently sample \(T_\ell=\sum_{b=1}^6\omega_{\ell,b}H^{(b)}\) with fresh uniform field coefficients, independent of all other coins. Add \(T_{\ell,i}\) to the first raw right coordinate only; it remains there after the hidden transform and vanishes on completed witnesses. The independent masks are uniform on the direction span even at fixed scales, unlike the former shared translate. Six directions and 54 legs take \(O(N_*)\) additions by signed binary doubling, with no extra products or slots.


Use the bounded centered sampler of I5 in the internal dimension and the following independent scalar coins. The evaluation coin $υ$ is uniform nonzero, the scalars $π,s_{\mathrm U},s_{\mathrm V},ζ_0,ζ_1,ζ'',η,Ω_{22}$ are independent uniform nonzero, $Ω_{12}$ and the coordinates $y_i$ are independent uniform scalars, and $τ$ is uniform off the evaluation points. Sample $ε$ uniformly from the field excluding $0,-1$. The three derived scales are $(η_1,η_2,η_3)=η(1,ε^2,ε^4)$. The primitive coins just listed have independent ranges. Use the ordinary and conjugate digits just defined. Write $z_-,z_\circ,z_+$ for the reduced vectors of linear form coefficients at Frobenius powers $n/2-1,n/2,n/2+1$, respectively, evaluating at $υ$ when used as scalars. Set
\[
 π_a=π(L_a(υ)+ε L_a^+(υ)),\qquad
 s_{\rm leg}=s_{\mathrm X}R_{\rm leg}(υ),\qquad
 γ_c=π_a s_{\rm leg},\qquad
 \kappa=γ_{\rm key}L_ρ(τ).
\]
Set $s_{\mathrm X}=s_{\mathrm U}$ on E and O and $s_{\mathrm X}=s_{\mathrm V}$ on V. The right and product bases distinguish each leg and cell separately in each scale. Here $π_0=π(1+ε)\ne0$, hence $\kappa\ne0$ on valid coins. On E/O use the right mask
\[
 \vartheta_{\rm leg}
 =R_{\rm leg}(υ)(η_1 z_\circ+η_2 z_+)
   -ε^{-1}R_{\rm leg}^+(υ)(η_2 z_-+η_3 z_\circ),
\]
and on V use $R_{\rm leg}(υ)(η_3 z_+-η_1 z_-)$. For every input coordinate $i$ including tags, use the left row $π_a(y_i,A_i(τ))$ and the right column $(s_{\rm leg}(r_i+A_i(τ))+\vartheta_{{\rm leg},i}+T_{{\rm leg},i}, s_{\rm leg}(B_i(τ)-y_i))^\top$. Multiply each left row on the right by the hidden-basis matrix with rows $(1,Ω_{12})$ and $(0,Ω_{22})$, and each right column on the left by its inverse. Use the resulting raw coordinate exponents for G1 and G2 and the raw Y exponent vector $(ζ'' y_i)_i$. Publish their contractions below and the G2 search bases $[s_{\rm leg}]_2$. There is one right sector. Put the fixed generator $G_T=e(G_1,G_2)=[1]_T$ in the target slot. The seed and masked message retain their layout. Decryption uses no target-slot input.

### Transmitted coordinates for the prescribed pads

Keep the full internal dimension $N_o+4$ for the sampler, QAP, forms and ring instance. For transmission let $N_{\rm pub}=N+252$. Retain homogeneous, exterior, 15 low-single and three tag slots, and one bit per ordinary pair or jointly selected checksum pair-of-pairs. Define $\mathcal T$ by retained columns. The homogeneous column adds all fixed-one and all first-pair units to $e_0$. An ordinary pair $(A,B)$ retains $B$ with column $e_B-e_A$. A doubled checksum choice has pairs $(A,B),(C,D)$ and retains $D$ with column $e_B-e_A+e_D-e_C$. Other columns are retained units. The retained rows are an identity and the actual completions are exactly these encodings. The 237 retained choice slots comprise low pairs, ordinary high pairs and the 40 checksum bits. All internal Boolean constraints and uniform draws remain.

For each of the raw left and right factor coordinate vectors and the raw Y vector, compute its contracted exponents $\mathcal T^\top X$ by sums and differences before multiplying the group generator. Thus each array has $N_{\rm pub}+4$ transmitted entries. The same contraction on the ordinary subspace applies to the common-direction left array of n1. The scalar guards already pay for computing the full raw exponents, and contraction takes additions only. Every transmitted slot still uses one generator multiplication. For an honest completion the contracted coordinate sum is $(v')^\top\mathcal T^\top X=v^\top X$, so all full-witness polynomial identities and search variables below are exact for the transmitted arrays. Decryption initializes each source sum from its retained homogeneous entry. It adds only the chosen nonzero retained coordinates thereafter.

For the generic view expand each transmitted exponent as the indicated fixed signed combination of raw exponents, distributing products in the target expression. The raw symbols in the view proof below describe these polynomials and are not additional delivered labels. All coefficients of the expansion are independent of the coins and of $r$, so every degree bound and coefficient comparison in the proof applies to the resulting expanded expression. A matrix of matched coefficients on the retained coordinates expands to $W_c=\mathcal T W'_c\mathcal T^\top$ and a search vector to $u_c=\mathcal T u'_c$. The rank of the stack is preserved: $\mathcal T^\top$ is onto on input tuples, and applying $\mathcal T$ to each output is injective. Likewise $W_c r=\mathcal T W'_c(\mathcal T^\top r)$ gives the same joint fiber mass. The stack and its fiber are on the full coordinates used by I5 and I6. The full view gives symmetry, all passing tests and the same field ties on this expanded stack. In particular its fiber conditions and row-space recovery use the original sampler. The expansion of an expression is only an analysis of its coefficients; it introduces no oracle call or extra initial label. The number of compared initialized labels is the actual published count. Linear combination of raw entries also initializes each extractor sketch at the corresponding published entry, because the sketch map on each source group is linear. This is fixed initialization; subsequent transcript operations and the external witness test use the same algorithms.

### Honest cancellation with shared scalar degrees

Use the ordinary and conjugate digits above. In each of the sums below use the cells with the indicated right-leg type:
\[
 W_{\mathrm X}=\sum_{c\in C_{\mathrm X}}W_c L_a R_j,\qquad
 W_{\mathrm X}^{+}=\sum_{c\in C_{\mathrm X}}W_c L_a^+R_j,\qquad
 U^{-}=\sum_{c\in C_{\mathrm U}}W_c L_a R_j^+,\qquad
 U^{\pm}=\sum_{c\in C_{\mathrm U}}W_c L_a^+R_j^+.
\]
The multiplication is of polynomial matrix coefficients and the displayed digit polynomials. Modulo $P_T$, $U^{\pm}=σ^{n/2+1}(W_U)$ because Frobenius acts on the coefficients from the scalar field and multiplies in the form field.

Factor $πη$ from the matched left-right mask products. Expanding $π_a/π=L_a(υ)+ε L_a^+(υ)$ and $(η_1,η_2,η_3)/η=(1,ε^2,ε^4)$ yields the following six coefficient polynomials, evaluated at $υ$:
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
The paired contributions at degrees 1 and 3 use common lists. The three even degrees contain the separate field ties.

For honest coefficients and a witness, contract each matrix and the form vectors with its witness coordinates as in the matched factor expression. The two weight polynomials are $U=zσ^{n/2-1}(z)$ and $V=zσ^{n/2}(z)$ reduced in the form field, with the latter half-turn invariant. Evaluation of the three even-degree expressions in the form field gives zero by
$U z_\circ=V z_-$, $U z_+=σ^{n/2+1}(U) z_-$ and
$V z_+=σ^{n/2+1}(U) z_\circ$. Each follows by substituting the two products and commuting the factors. Thus the three even-degree polynomials are exactly divisible by $P_T$. These identities for honest masks leave the QAP and key-weight calculations unchanged.

### Six transmitted cancellation lists

The product degrees are at most $4356+2195=6551$, also when either or both legs are conjugated. Thus the even quotients have length at most 6551 and the odd lists at 1 and 3 have length at most $6551+n=10943$. At 5 the V degree discount leaves 10942 slots.

Publish G2 lists with exponents $(πη/ζ'')ε^iυ^a$ for consecutive $a$ starting at zero, multiplied by $P_T(υ)$ only for even $i$. Lengths are $6551,10943,6551,10943,6551,10942$, summing to $C_{\rm mask}=52481$. Take the coefficients of $M_i/P_T$ for even grades and $M_i$ for odd grades. Their signed MSM paired with the witness-summed Y removes the exact mask. The $υ$ degree is at most $3n-3$. In the formal view the even lists affect the three separate ties only by multiples of $P_T$. Monic divisions and digit sums use $O(s_0n)$ operations and the polynomial products $O(n\log n)$ at fixed $s_0$.

### Scored encryption arithmetic

This accounts for all arithmetic of the admitted finite mode. Write $S_{\rm nz}$ for the number of nonzero point coefficients traversed in preparing the QAP exponents, to which the benchmark assigns $2^{30}$. We show at most $S_{\rm nz}+3m$ variable scalar multiplications in that cost convention.

At $υ$, C6 gives 72 blocks of side 61 per non-half-turn map. The two maps use ordinary matrix-vector multiplication with one product per entry per block, for $144\cdot61^2=535824$ products. The half-turn uses signs. Form the two table values for the scaled forms
\[
 A'=η_3(η_1 z_\circ+η_2 z_+),\qquad
 B'=η_1(η_2 z_-+η_3 z_\circ).
\]
Precompute the three products of the two distinct $η$ scales that occur on the right. Thus evaluating the combined tables still uses at most four products per form coordinate. Their packed coefficient outputs have the same scales. Their difference $C'=A'-B'$ equals $η_2(η_3 z_+-η_1 z_-)$.

Apply $(E^{-1})^\top$ to each mask row and $E^\top$ to each accumulated column. C5 charges $2(462k+461(c_a+1))$.

At each evaluation root let $A_i^s$ be transformed row coefficients of mask $s=1,2$, and let $B_i$ be one column's entries. Partition the rows into pairs $(i,j)$ and a possible singleton. For each pair use
\[
(A_i^s+B_j)(A_j^s+B_i)-A_i^sA_j^s-B_iB_j=A_i^sB_i+A_j^sB_j.
\]
Compute the two $A_i^s A_j^s$ once across columns, the shared $B_i B_j$ once per column, and one remaining product per mask per column. The singleton uses two products per column. Add these contributions separately for the two masks before the column pullback. Across $d$ roots this gives precisely the first term of $W$ in C5. The two coefficient outputs are $A',B'$, with the first three slots from the fixed table. For every dynamic scalar $x$, use successive finite differences for $16j+1$ and $(j+1)^a\bmod P$, $a=2,3,4,5$, initialized at the first index. The fifth differences are constant before reduction. Update lower differences in increasing order by adding the next higher one and reduce by one subtraction on wraparound. Track $x$ times each residue by the same additions, subtracting $Px$ at each corresponding wrap. Initialize with binary additions for the fixed integers, and skip the prescribed indices in the output. The fifth weight sums the four entries and the remaining pad weights are fixed integers, scaled by binary additions. Tags contribute zero. Thus all six row evaluations and first-two-row mask terms use only additions beyond the two charged products; $C'=A'-B'$ as above.

Partition the QAP roots into the $N_o+5$ Booleanity and key singleton factors and $n_c$ constraint cosets. Their vanishing factors at $τ$ are respectively $τ-p$ and $τ^ν-a^ν$ for a coset represented by $a$. Compute $τ^{2^j}$ for $1\le j\le11$ by successive squaring. On the list of $b=N_o+5+n_c$ factor values, ordered with singletons first, use prefix and suffix products to get their product and their outer complements. Prefix values through the singleton group and the whole list give $Z_0(τ)$ and $Z_*(τ)$. A first value and an end complement can be copied without multiplying by one. The full prefix uses $b-1$ products, the suffix excluding its unused first product uses $b-2$, and the $b-2$ interior complement products supply the rest. At a coset node of size $2^j$, split it into its two child cosets of size $2^{j-1}$. Each child's vanishing evaluation is the precomputed power $τ^{2^{j-1}}$ minus the corresponding public power of a representative. The two child complements are the outer complement at the parent times the sibling vanishing evaluation. With two multiplications per internal node of a $ν$-leaf tree, this provides all $Z_*(τ)/(τ-p)$ using $2(ν-1)n_c$ products after the outer pass. At $ρ$ the complement is $Z(τ)$. The sum of all products is at most $3b-5+11+2(ν-1)n_c=2D+N_o+n_c+11$, which fits the $2D+N_o+n_c+16$ term. The public QAP coefficients at $p$ are encoded with the fixed multiplier $1/Z_*'(p)$. Multiplying an encoded point coefficient by its cofactor now makes the exact Lagrange contribution with one multiplication. The 692 new Booleanity points use at most 2076 coefficient products. Together with the five entries at the key point these use at most 2081 of the 2083 products reserved in the constant 2099 of the first line of $V$. All these scalars are over $\mathbb F_q$.

G1 uses at most $(2K_1+2)(N_o+4)$ products. Share $A_i+(Ω_{12}/Ω_{22})y_i$ per coordinate and multiply by the precomputed $Ω_{22}π_a$ for the second left factor. The first factor and Y use one product per entry. For G2 set $U_i=B_i-y_i$ and use three shared products per coordinate for $V_i=r_i+A_i-(Ω_{12}/Ω_{22})U_i$, $V'_{{\rm U},i}=η_3s_{\rm U}V_i+A'_i$ and $V'_{{\rm V},i}=η_2s_{\rm V}V_i+C'_i$. The E/O first factor is $aV'_{{\rm U},i}+bB'_i$ with $a=R_{\rm leg}(υ)/η_3$ and $b=-ε^{-1}R_{\rm leg}^+(υ)/η_1$. Compute it by
\[
 (a+B'_i)(b+V'_{{\rm U},i})-ab-B'_iV'_{{\rm U},i}.
\]
Share $ab$ per leg and $B'_iV'_{{\rm U},i}$ per coordinate across all $2K_2$ E/O legs. The remaining product costs $2K_2$ per coordinate, V first factors cost $K_2$, and all three second-factor lists cost $3K_2$. Including four shared per-coordinate products, G2 costs $6K_2+4$ per coordinate. Retain the original $2K_2$ scale products and add $2K_2$ for the leg products $ab$. The reserved combined per-coordinate budget is $2K_1+6K_2+7$. All emitted exponent formulas are preserved.

For n1, obtain the tag Lagrange values from the third tag and by subtracting $c_*L_ρ$ from the first two tags. Reuse $L_ρ$ from key formation. Multiply the corrected ordinary $A+B$ sums by $ζ_0/U(τ)$, for $N_o+1$ products. Each fixed quotient needs at most two numerator products, one scale and one shifted product. The shared inverse scale, two products for $U$, two new right scales, their shared scale and $c_*L_ρ$ fit the remaining 100. Charge the two right lists' per-entry products in their correction slots.

Frobenius and power work costs $535824+7n$. Each left leg uses three products for the conjugate digit scale, $π$ and $Ω_{22}π$. Each right leg uses at most four for $s_{\rm leg}$, its ratio with $Ω_{22}$ and the remaining scales. The vector scales are charged in the right-factor bound. The remaining common scale ratios require at most twelve products, outside inversions. Each $γ_c$ costs one. These scale tables cost at most $10(2K_1+3K_2+A_c)<35n$. The compiled short digit evaluations use at most $72\cdot31<n$ products and the left evaluations already use the compiled Frobenius table.

Power $(τ^ν)^{Δ/ν}$ using at most 508 products. The regular constants use this step, one initial scale and $J-1$ updates. The two sparse constants use their cached inverse and two products. Together these cost at most $J+510<2J+600$. Horner for the form modulus costs $n$. The extra $\varepsilon$ powers, mask scales, key factor and combination of grade constants need at most $4+2+3+16$ more products. The fixed bound is $535824+54n+12J+700\le535824+60(n+J+1)$. Up to ten inversions, including $Z_*(τ)$ and $U(τ)$, fit 10000 products.

### Fixed target arithmetic for encryption

Encrypt the key-oracle element by the same binary power. The $2,3,2$ tower gives bounds $5,11,5$ per lower-field product and hence at most 1024 base products per target product. Charge $508\cdot1024$ for the key power and up to 1024 for the generator slot $[1]_T$, totaling 521216. For inversion, $p=q+A$, $A=147946756881789318990833708069417712966$, and
\[
 A^4-A^2+1=q\cdot21888242871839275213430563804664787404649310511694458087810267520700626816493 .
\]
Multiplying by $A^2+1$ gives $p^6\equiv-1\bmod q$, so this Frobenius acts as inversion. The protected search and pairing tariffs are unchanged.

### Efficiency, setup and Corollary 5.8

With fixed C5–C7 data, Setup encodes the system by D and n1 in $O(|S|+D\log D+\log q)$. Use one seed query per entry and at most one key query per algorithm. Form, mask and QAP work use the stated C5 and n1 bounds. At the scored shape take these uniform bounds and divide by the four Corollary 5.8 scales $\lambda N$, $\lambda^2N/\log\lambda$, $\lambda N\log\lambda$ and $2^{\lambda/4}N^{1/4}$. Use the protected branch elsewhere and take maxima with its constants.

### Algebraic and reduction interfaces

In `lem:moore`, the field has degree $n$ and $z$ plays no role in the statement. To derive the property at the amended degree, if a combination of $d$ successive Frobenius columns is zero then a polynomial $\sum_{j=0}^{d-1}a_j X^{q^j}$ vanishes at the entries of $σ^s(h)$. Its roots are closed under $\mathbb F_q$-linear combinations, and the independent entries give $q^d$ distinct roots. If any coefficient is nonzero, its degree is at most $q^{d-1}$, a contradiction. This proof uses only the field and its Frobenius.

Here is the full classification argument for the actual field ties of Amendment C7 with the specified $z$. Let $W_c$ be symmetric, pass the Booleanity tests, and satisfy the original three ties, with row space $\mathcal V$ of dimension $d\le3$ containing no kernel vector. The zero-dimensional case has zero stack. Let the columns of $U_*$ over $\mathbb F_q$ be a basis of $\mathcal V$, with rows $u_i^\top$. These rows span $\mathbb F_q^d$. For $s$ in $\mathcal I_*=\{n/2-1,n/2,n/2+1\}$, put $h_s=U_*^\topσ^s(z)$, and put $h_0=U_*^\top z$. Injectivity of $z$ on $\mathcal V$ means the entries of $h_0$ are independent over $\mathbb F_q$. In particular $d\le n$, and the Moore property proved above gives that the three $h_s$ span over $\mathbb F_{q^n}$. Write $W_s$ for $W_U,W_V,σ^{n/2+1}(W_U)$ in the indicated order. Each $W_s$ has its rows and columns in the extension of $\mathcal V$, so $W_s=U_* X_s U_*^\top$ for a unique symmetric $X_s$. Indeed a left inverse $L_*$ of $U_*$ exists, and $X_s=L_*W_sL_*^\top$; projections back to $\mathcal V$ act identically on the columns and rows. The ties give $X_s h_{s'}=X_{s'}h_s$. If $\sum_s a_sh_s=0$, then $(\sum_s a_sX_s)h_{s'}=0$ for every $s'$, and spanning gives $\sum_s a_sX_s=0$. Thus there is a linear map $X$ with $X(h_s)=X_s$. The trilinear form $C(h,u,v)=u^\top X(h)v$ is symmetric in the last two slots and in the first and last slots by the ties, initially on spanning $h_s$ and then on all vectors by linearity. It is therefore fully symmetric. Each Booleanity test gives $C(h,u_i,u_i-u_0)=0$ on the spanning $h_s$, hence on all $h$. The identities $X_s=σ^s(X_{n-s})$ for $s=n/2-1,n/2$ follow from the relation between the first and third matrices and because $W_V$ has even $T$-degrees and $σ^{n/2}$ fixes the scalar coefficients, as $U_*$ and $L_*$ have field entries fixed by $σ$.

First suppose $u_0\ne0$. Extend $l_0=u_0$ to a basis $l_0,\ldots,l_{d-1}$ chosen from the rows. For each $δ\in\{0,1\}^{d-1}$, let $p_δ$ satisfy $l_0^\top p_δ=1$, $l_j^\top p_δ=δ_j$ for $j>0$, and set $w_δ=U_*p_δ$. Symmetry lets any repeated positive index in $C(l_i,l_j,l_k)$ be reduced via the test replacing one occurrence by $0$. Hence those values depend only on the set of positive indices present. Conversely the cube of the linear functional $p_δ$ takes the value $\prod_{i\in A}δ_i$ for this set $A$, and all sets occur since $d-1\le2$. The matrix of these values indexed by $A,δ$ is invertible: indexing $δ$ by its support gives the subset-incidence matrix, triangular with diagonal 1 in any inclusion-compatible ordering. Therefore
\[
 X(h)=\sum_δ c_δ(h^\top p_δ)p_δ p_δ^\top
\]
for coefficients in the extension field. The squares $p_δ p_δ^\top$ are independent by the same evaluation matrix, now on pairs of basis vectors since $d-1\le2$. Write $z_δ=z(w_δ)=h_0^\top p_δ\ne0$. Comparing coefficients of the squares in $X_s=σ^s(X_{n-s})$ gives $c_δσ^s(z_δ)=σ^s(c_δ)z_δ$ for the two consecutive $s$. Hence $c_δ/z_δ$ is fixed by $σ$ and belongs to $\mathbb F_q$, as the fixed points of $x\mapsto x^q$ are exactly this field. Write it as $χ_δ$. Returning from the matrix restriction gives $W_s=\sum_δχ_δ z_δσ^s(z_δ)w_δ w_δ^\top$. In particular the first two polynomial representatives give the stack $\sum_δχ_δ\mathbf H(w_δ)$.

Let $f$ be any field-linear test that vanishes on the cells. It vanishes on the $W_s$. Put $Q_*=\sum_δχ_δ f(w_δ w_δ^\top)p_δ p_δ^\top$, a matrix over $\mathbb F_q$. The vanishing gives $h_0^\top Q_* h_s=0$ for all three $s$, hence $h_0^\top Q_*=0$. Independence of the entries of $h_0$ over $\mathbb F_q$ implies $Q_*=0$, so independence of the squares implies $χ_δ f(w_δ w_δ^\top)=0$ for every $δ$. Apply this to all Booleanity tests to deduce that any nonzero coefficient is on a Boolean assignment. If every external constraint test passes, apply the same argument to them to see that each supported assignment is a witness. In any representation by honest stacks of Boolean assignments in $\mathcal V$, the assignments equal some $w_δ$ because their evaluations on the chosen basis fix their $p_δ$. Hence the same test argument applies to any such representation.

If $u_0=0$, take any basis $l_1,\ldots,l_d$ from the other rows. Booleanity implies $C(h,l_i,l_i)=0$, so by symmetry every coordinate of the trilinear form with a repeated index vanishes. This gives zero if $d<3$. For $d=3$ its only possible value on distinct indices is a shared scalar $c$. Evaluating $X_s=σ^s(X_{n-s})$ on pairs of different basis vectors gives $c  h_s=σ^s(c)h_0$ in the basis $l_1,l_2,l_3$, since $h_s$ is obtained from $h_0$ by Frobenius and the basis is over $\mathbb F_q$. If $c\ne0$, the first two consecutive vectors $h_s$ would both be proportional to $h_0$, impossible by the Moore independence of the three vectors in dimension three. So again $X=0$, and the stack vanishes. This proves the classification clauses, including that a nonzero usable stack in the stated case has a witness in its row space.

The rank and inverse clauses of ${\rm lem:heavy}$ are proved in Amendment msis_bound. For the packing clause, write $x\bmod q=a v$, $a\ne0$, for the kernel vector $v$. In either shortness convention $x_0=0$ since $v_0=0$ and $|x_0|<q$. Packing copies each of the $N_*$ coordinates once and inserts zeros. It commutes with reduction, so $A\hat x=aA\hat v=0\bmod q$. For every infinity-short $x$ this gives $0<\|\hat x\|_\infty=\|x\|_\infty\leβ$. For every Euclidean-short $x$ it gives $0<\|\hat x\|_2=\|x\|_2\le B_E$. Only the second problem is costed.

### Degree, view and recovery gradients

Fix the seeded matrix and hence the form coefficients. For source exponents $a$ in G1 and $b$ in G2 include their generators. A guess-free target expression is
\[
 \mathsf E=\sum_{a,b}D_{ab} a b .
\]
The coefficients are fixed. Absorb the initial target generator into $D_{1,1}$ since its exponent is $1\cdot1$. This represents every target expression by induction over source operations, pairings and target linear combinations. The label ledger already includes one ciphertext target slot: a duplicate generator adds no distinct label. The coefficient expansion adds no oracle query. The factor $ϖ=Ω_{22}ζ_0ζ_1ζ''ε$ clears all denominators in every paired product. For degree accounting put $e_*=1$, since C6 admits the bounded seed branch. The degree of $π_a$ is at most $n+e_*$: the ordinary and conjugated left degrees are each at most $n-1$ and the two independent scalar factors are $π,ε$. The QAP factors have degree below $D$, and the hidden-basis matrix supplies at most one further factor. The sparse and shifted G1 powers have degree at most $D$ including scale, and the Y exponent has degree two. The fixed degree bound for G1 is therefore $d_1=D+n+2+e_*$. The degree of $γ_c$ is at most $n+2195+2$ by the right degree. The key scale still has degree three.

Sparse multipliers have degree at most $D+2$, giving cleared degree at most $D+n+2195+8\le2D+n+6$ since $2195<n$ and $2n\le D$. Amendment D uses $N_o+4$ points $d_i$ and one additional point $ρ$, so $Z_0$ has degree $N_o+5$. Thus the regular multiplier $Z_0(τ)τ^{j∆}$ has degree at most $(J-1)∆+N_o+5$. C5 bounds that degree plus $2195$ by $2D-2$. Add the cell scale and the four remaining clearing factors to get at most $2D+n+4$. Raw right factors before masks have cleared degree at most $D+2195+6$. Each right-mask term has degree at most $2n-2$ in $υ$ and scalar factor $ηε^i$ for $0\le i\le4$, so its degree after clearing is at most $2n+8$. A cancellation basis has $υ$-degree at most $3n-3$ and scalar factor $πηε^i/ζ''$ for $0\le i\le5$. Cancelling the denominator with the clearing factor leaves degree at most $3n+8$ in total. Search bases have cleared degree at most $n+5$. Since $2n\le D$, all G2 exponents after clearing fit $d_2=2D+n+6+2e_*K_2$. The cleared key term and the constant generator fit $D+8$. The product degree before a guessed-operand factor is at most $d_1+d_2=3D+2n+8+e_*(2K_2+1)$. By C5, $K_1\ge K_2+1$. Thus this bound is at most $d_f=3D+2n+2K_1+7$. The extra guess factor of degree one and all listed separate bounds fit $(q-D)ε_f$ by its protected formula. The search coordinates enter only linearly, within the same degree bounds.

For any fixed $r$, the valid scalar coin sets are independent with sizes at least $q-D$, including the two exclusions on $ε$ and the $D$ exclusions on $τ$. The clearing factor is nonzero there. The product-set bound proved in Targets shows that an identity holding on all valid coins is a polynomial identity after clearing, because $d_f<q-D$ by P5 and $ε_f=(d_f+60)/(q-D)$. A nonidentity has coincidence probability at most $d_f/(q-D)\leε_f$. At $\mathsf E=χ\kappa$ the expanded form already uses only the plain sector, including its constant generator pair.

Write the two transformed left exponents as $F_1^{a,i}=π_a y_i$ and $F_2^{a,i}=π_a(Ω_{12}y_i+Ω_{22}A_i)$. The right exponents are
\[
 H_1^{{\rm leg},j}=ℓ_{{\rm leg},j}
       -(Ω_{12}/Ω_{22})s_{\rm leg}(B_j-y_j),\qquad
 H_2^{{\rm leg},j}=s_{\rm leg}(B_j-y_j)/Ω_{22},
\]
where $ℓ_{{\rm leg},j}=s_{\rm leg}(r_j+A_j)+\vartheta_{{\rm leg},j}+T_{{\rm leg},j}$ is independent of the hidden basis. No other G2 input contains a hidden-basis variable. Each \(T_\ell\) is linear in independent coins, with lower cleared degree than the existing right masks. For any G1 input $a$ denote its evaluation at $Ω_{22}=0$ by $\widetilde a$; for $F_2^{a,i}$ this is $Ω_{12}F_1^{a,i}$. Take the part of the Laurent identity with $Ω_{22}^{-1}$ and positive degree in $Ω_{12}$. Cancel its common factor $-Ω_{12}/Ω_{22}$. The resulting identity is
\[
 \sum_{a,{\rm leg},j}δ_{a,{\rm leg},j} \widetilde a s_{\rm leg}(B_j-y_j)=0,
\]
where $δ_{a,{\rm leg},j}$ is the coefficient of the pair with $H_1^{{\rm leg},j}$, subtracting the matched coefficient of $F_2^{a,i},H_2^{{\rm leg},j}$ if its G1 input is $F_1^{a,i}$. This follows because only a second left coordinate produces a positive $Ω_{12}$-degree when paired with $H_2$. Substitute $y_i=B_i(τ)+z_i$ with independent indeterminates $z_i$. Then $B_j-y_j=-z_j$, so the coefficient of $z_{j_0}$ is $-\sum_{a,{\rm leg}}δ_{a,{\rm leg},j_0}s_{\rm leg}\widetilde a(B)$ and is zero. Any $z_i$ term of $\widetilde a(B+z)$ contributes degree two, hence cannot enter. The fixed index is $j_0$; no factor $B_{j_0}$ remains.

The left-input types in the sum are $1,ζ_0 p(τ),ζ_1τ^v,ζ''B_i,π_a B_i,Ω_{12}π_a B_i$, separated by degrees in $ζ_0,ζ_1,ζ'',π,Ω_{12}$. The polynomials $p$ include the sparse powers and the new quotient difference polynomials. In the first four types the right basis polynomials distinguish the legs in each scale family. The $ζ_1$ powers are distinct and the $B_i$ are independent by their $d_j$ values. The polynomials in the $ζ_0$ type need not be independent: the identity says for each leg and right coordinate $j_0$ their coefficient-weighted sum is the zero polynomial in $τ$. In this type each $\widetilde a$ is the full first input independent of $y$ and the hidden basis, so its aggregate ordinary pairing with that $H_1^{{\rm leg},j_0}$ vanishes at every coin and every $r$. For the last two types use the constant term in $ε$, giving the independent products $π s_{\mathrm X}L_a(υ)R_{\rm leg}(υ)$. For each coordinate and $j_0$, the relation is linear in $B_i(τ)$; evaluating the polynomial relation at $d_i$ isolates its $i$-th coefficient by Amendment D. Thus the matched factor coefficients agree individually and all unmatched first-right terms cancel identically as sums, which is sufficient both for the class comparison and the derivative. Formal projection onto first-left factors continues to respect formal equality and receives no contribution from the $ζ_0$ type.

In the multidegree with one $π$ and zero degrees in $ζ_0,ζ_1,ζ''$ and net hidden-basis degree, the pairs are the matched factor products, first-left pairs with the search bases and generator, the correction lists in two matching inverse-scale classes, and the Y column with cancellation bases. This enumeration follows by checking the degrees of the published exponents: the left first factors have one $π$, the left second also has one hidden-basis degree, and the three other nonconstant left types carry only one of the three scales. The right factor scales and correction types above are their only complementary types. The left-generator pair with any published right exponent of degree one in $π$ has an inverse scale and cannot enter this class. Define $W_c$ by matched factor coefficients, and $u_c$ by minus the first-left search-pair coefficients. The class identity is
\[
 \sum_cγ_c b_c+\Phi_*=χ\kappa,\qquad
 b_c=y^\top(W_cr-u_c)+y^\top(W_c-W_c^\top)A(τ)
              +(P_{W_c}+Z_c h_c+Z_0 R_c)(τ).
\]
Here the two correction types produce $Z_c h_c+Z_0R_c$ with allowed $R_c$, by the residue-preserving monic division proved in n1. The term $\Phi_*$ collects the masks from the factor products, the Y cancellation products and the first-left generator pairs. It is free of all $s_{\mathrm X}$, including the newly added mask contributions. Taking the constant term in $ε$ and the coordinates in the independent lists $π s_{\mathrm X}L_a(υ)R_{\rm leg}(υ)$ gives $b_c=0$ except at the key cell, where $b_c=χ L_ρ$. The original identity then also gives $\Phi_*=0$. For each \(b,\ell\), the coefficient of \(\omega_{\ell,b}\) in the class of one \(\pi\) and neutral hidden basis degrees is exactly \(\sum_a\pi_a y^\top W_{(a,\ell)}H^{(b)}\). This follows because only \(H_1^\ell\) contains that mask variable and only the first transformed left factors have one \(\pi\) without another basis degree. Taking the constant term in \(\varepsilon\) and using independence of the \(L_a(\upsilon)\), then comparing \(y\) coefficients, gives \(W_{(a,\ell)}H^{(b)}=0\) in every cell. The old cancellation equations follow on setting all the new variables to zero. Thus the masking introduces a formal orthogonality test, preserving the old tie analysis and all fiber equations.

For each $c$, the linear coefficient in $y$ at $d_0$ gives $W_c r=u_c$. The same comparison at $ρ,d_i$ shows $W_c-W_c^\top$ vanishes on the spanning vectors in Amendment D, hence $W_c$ is symmetric. The constant coefficient gives $\deg Z_c h_c\le2D-2$ since the $P_{W_c},Z_0R_c,L_ρ$ terms have that bound. Thus $\deg h_c<D$ for a non-key cell or $<D-1$ in the key cell. The QAP identities in Amendment D give all Booleanity and constraint tests, with the ordinary or keyed vanishing factor as applicable. In particular the Booleanity tests follow first by checking the $d_i$, where the key polynomial is zero. In the key cell evaluate then at $ρ$ where the two vanishing factors are zero. The Booleanity equalities reduce $P_{W_c}(ρ)$ to $(W_c)_{\mathsf b_1,\mathsf b_2}$ in the new key evaluation. Therefore $(W_c)_{\mathsf b_1,\mathsf b_2}=χ$. In $Φ_*$ take the part linear in $η$ and compare the separate coefficients of $ε^0,ε^2,ε^4$. The table of matched factors gives $πy^\top M_i(υ)$ at these degrees. Y pairs from the even lists add only multiples of $P_T(υ)$. Odd lists have disjoint $ε$ degrees, and generator terms have degree zero in $η$. The primitive coin independence and degree bound above justify coefficient comparison. Comparing the $y$ coefficients modulo $P_T$ gives all three original field ties, so the full classification through rank three applies.

If $r'$ replaces $r$, the coefficient-matching result shows the difference in the target value is $\sum_cγ_c y^\top W_c(r'-r)$, because no other exponents depend on $r$. Thus the identity remains valid throughout its prescribed locus. If all stacks are zero, it holds formally at every $r'$ and the key corner forces $χ=0$. If an identity is formal for all $r$, its equations $W_c r=u_c$ for every $r$ force all $W_c=0$ and again $χ=0$. A difference of source expressions pairs with the other source generator to an expression of zero stack. If it vanishes identically at any fixed $r$, this argument says it is formally zero, so formally different source expressions have the stated coincidence bound. This proves the view clauses with the new corner and one actual sector.

The formal derivative of the target expression with respect to the search coordinates, for a marked identity, is the vector $\sum_cγ_c W_c^\top y$. To compute it use the private evaluation and reverse accumulation of the reduction. At each recovery point project the G1 input polynomials by setting $Ω_{12}=Ω_{22}=0$ and taking the part linear in $π$; these are exactly the first left coordinates. This is a linear projection and therefore respects formal equality of G1 expressions. The derivative of a first right leaf at retained index $j$ is $s_{\rm leg}b_j$, and the other G2 derivatives vanish. Since the columns $b_j$ are independent, record gradient coordinates in this basis and expand each completed vector once at postprocessing. The matched $F_1,H_1$ coefficients are precisely the coefficients of the projected product in the derivative. Since unmatched first-right coefficients vanish for a marked identity, this is its full stack gradient. Formally equal targets have zero difference stack and the same gradients; formally equal G2 inputs also have equal derivative records by pairing their difference with a first-left input and applying the zero-stack result. The projected gradients always lie in the marked row space. For a nonzero linear functional on it that vanishes on a given proper subspace, the derivative polynomial after dividing by $π$ is nonzero: take its degree-zero coefficient in $ε$ and the independent products $s_{\mathrm X}L_a(υ)R_{\rm leg}(υ)y_i$. Its degree is at most $n+2+R_{\rm leg}$, establishing the recovery comparison used in Targets. The optional empty alpha sector has identically zero stack and gradients.

The running time with the revised exponent lists has the bound
\[
 t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT},\qquad
 C_R=8I+3L+2C_{\rm post}+C_{\rm set}+C_{\rm desc},
\]
Here $I$ is one initial exponent computation, $C_{\rm post}$ one trial's postprocessing, $C_{\rm set}$ transcript initialization, and $C_{\rm desc}$ the description.

Store assignments per group keyed by both label and exponent, marking excluded strings in the same label table. Each record keeps its private test value and first expression reference or zero. For an unclassified operand, one status lookup, integer sample and comparison against the remaining exponent count out of unclassified strings, unused-exponent sample if accepted, two insertions and two counter updates cost at most eight. Rejections only record exclusion and update the denominator count. This is the conditional uniform-injection law. At most two writes attach zero records to record-less operands. For each result budget 24: two lookups, up to six arithmetic operations at the true and test points, lookup and unused-label allocation and two insertions (four), two counter updates, six log writes, four for test comparison, first-difference recording, log advancement and name eligibility. Repeated assignments keep the old record. On a first eligible name request, the same routine evaluates the negative as an output recipe, records its difference against the first recipe at the opposite if necessary, and allocates at most one new opposite label. An already named request reuses the name and has no new output recipe. Ineligible requests are rejected.

At each of the six recovery points perform a forward pass for a projected scalar $a^\flat$ at every G1 node. At leaves substitute $Ω_{12}=Ω_{22}=0$ and retain only the part linear in $π$: the first left-coordinate leaves retain their prepared values and every other G1 leaf, including a guessed leaf, has projected value zero. This is the formal projection, evaluated at the recovery coins after applying it. Each G1 linear operation computes the same linear combination of the projected predecessor values, taking at most two products and one addition. These are the only G1 operations. Do not evaluate unprojected group values in this forward pass. The two actual values used to detect a mark belong to the real run and the separate private test point already counted in the simulation. At a pairing node the scalar needed for recovery is its stored $a^\flat$, not its actual first operand.

For a trial place adjoints $+1,-1$ on the result and old root for a difference, or $+1$ on the target record for a key. Traverse target and G2 nodes in reverse. Propagate through a linear operation by multiplying by the known coefficients and accumulating. Propagate a name output adjoint by its negative to its operand. For a pairing with first operand $a$ and second operand $b$, accumulate the incoming adjoint times $a^\flat$ into the adjoint for $b$. The G2 first-coordinate leaf at retained coordinate $j$ contributes its adjoint times the prepared $s_{\rm leg}$ to coordinate $j$; other leaves, including guesses, contribute zero. No forward G2 or target values are needed for these linear adjoint operations. This is the chain rule for the formal expression formed by replacing the first operand of every pairing by its projected expression and then setting guessed leaves to zero. The preceding coefficient comparison identifies its derivative with the marked stack gradient. All operands use their stored first recipe, and the mark's new recipe remains a distinct root even when its output label is old.

Each forward pass costs at most three operations per call. In a reverse pass, at most two predecessor edges or leaf accesses per call cost at most three operations each, including a product and an accumulation for each projected pairing edge or nonzero derivative leaf. An additional operation per call covers zero initialization. The two trials thereby cost at most $3+2(6+1)=17$ per recovery point per call. Thus $24+2\cdot8+2+2+6\cdot17=146\le148$. The key oracle needs lookup, sample and insertion, and the seed oracle uses $d_R$ coordinate samples instead of one, giving $(d_R+5)Q_H$.

For each of at most eight points, evaluate $O(N_*)$ degree-below-$D$ polynomials, advance $O(D+n)$ powers, and form $O(nD)$ QAP scalars and $O(nN_*)$ factors. Naive ring masks take $O(nd_R+nN_*)$. On a trial expand at most three gradients by the sparse embedding in $O(N_*)$ each, apply the form map and solve its fixed-width system. These and the fixed mask, oracle table, label and advice costs give $C_R=O((N_*+n)D+μ)$, since $d_R,n,N_*\le D$. Each trial uses at most one LIFT. This proves the displayed bound and $t+O(Q+d_RQ_H+μ)+{\rm poly}(D,\log q)$. Extractor sketches use the same coefficient arrays regardless of form packing.

## Amendment P1

Require \(2R T_{10}(R^2/2)/\sqrt{2\pi}<777008/10^6\), \(e^{-R^2/2}/\sqrt{2\pi}>189865/10^6\), and \(1144552/10^6<\sqrt{131/100}<1144553/10^6\), where \(R=262/215\) and \(T_{10}\) is defined in the anchor calculation.

Require $Δ\le D$, $J=\lceil((D-1)+νn_c)/Δ\rceil$, $J'=1$, $ν\midΔ$ and $n\le D$. This covers the non-sparse merged interval of n1. Since $(J-1)Δ<U_*=(D-1)+νn_c$ and the shifts preserve residues modulo $ν$, the degree bound for each multiplier $Z_0X^{jΔ}$ is below $2D-1$. The monic division and view proof of n1 handle the actual remainder.

## Amendment n1

There are
\[
 n_1=(2K_1+1)(N_{\rm pub}+4)+2\lceil(D-1)/ν\rceil+Δ-Δ/ν+(N_{\rm pub}+1)+10
\]
transmitted G1 elements. Use the single factor sector, field mask bases and Y column of C7. Let $S_0=\lceil(D-1)/ν\rceil$ and
\[
 I_0=\{0\le a<D-1:ν\mid a\},\qquad
 I_0^*=I_0\cup\{a+1:a\in I_0\},\qquad
 I_1=\{0\le a<Δ:ν\nmid a\}.
\]
Send $P_a^0=[ζ_0τ^a]_1$ for $a\in I_0^*$, and $P_a^1=[ζ_1τ^a]_1$ for $a\in I_1$. There are $2S_0$ sparse entries because $ν\ge2$, and $Δ-Δ/ν$ non-sparse ones by alignment. Use $Z_c=Z_*$ in the key cell and $Z_c=Z$ elsewhere. Send one $B_c^0=[γ_c Z_c(τ)/ζ_0]_2$ per cell and $J$ bases $B_{c,j}^1=[γ_c Z_0(τ)τ^{jΔ}/ζ_1]_2$, $0\le j<J$. The factor arrays, search bases and cancellation arrays are those of C7, each once. Add the mixed and polar quotient bases and the mixed cancellation bases, then pad with the generator if needed. Send the seed, the one element $[1]_T$, and the masked message. Each transmitted slot uses a generator multiplication, with scalar one giving the target generator. The key uses its separate binary power. The remaining exponents use the displayed tables.

### Reusing right corrections across the four corners

Let $u_i=z(e_i)$ for the first two tag unit vectors. Write $δ_c$ for the product-basis coordinate in cell $c$ of the polar product $u_1σ^j(u_2)+u_2σ^j(u_1)$, with $j=n/2-1$ for U and $j=n/2$ for V. The latter is half-turn invariant, so its exponents are even. For every common base $c_t$ and its corners $a_t,b_t,v^{(t)}$ from the selector below, linearity of $z$ and expansion of its quadratic weights give
\[
 ξ_c(v^{(t)})=ξ_c(a_t)+ξ_c(b_t)-ξ_c(c_t)+δ_c .
\]
Let one list $L_c$ denote the sparse $B_c^0$ or a regular $B^1_{c,j}$. Its non-key entries share the scalar factor $f$ with exponent $fγ_c$. For field value $z$, write $Q_c(z)$ for the quadratic weight, $P_c(z,u)=Q_c(z+u)-Q_c(z)-Q_c(u)$ for its scalar bilinear polarization, and $E_l$ for the monomial coefficient basis. For each list send
\[
 M_f=\sum_{c\ne c_{\rm key}}δ_c L_c,qquad
 D_{f,i,l}=\sum_{c\ne c_{\rm key}}P_c(E_l,u_i)L_c
 \quad(i=1,2,\ 0\le l<n).
\]
These denote individual transmitted exponents, computed by the scalar circuit below, with one generator multiplication each. The first is the preceding mixed entry with the key excluded in every list. The only additional publication is the $2n(J+1)$ derivative entries.

At the common zero-tag corner with form value $z$, compute $S_f=\sum_{c\ne c_{\rm key}}Q_c(z)L_c$. For each $i$ take one $n$-point MSM in $D_{f,i,l}$ at the coefficients of $z+u_i/2$. By bilinearity its result $T_i$ equals the sum of $P_c(z,u_i)+Q_c(u_i)$ times $L_c$ over the non-key cells. Thus the non-key weighted operands are $S_f,S_f+T_1,S_f+T_2,S_f+T_1+T_2+M_f$. For a regular list add the separate key term $Q_{c_{\rm key}}(z(v))L_{c_{\rm key}}$ for each requested variant $v$. For the sparse list its key term is already paired separately with the dedicated left operand. These are the exact right operands used below. For direct normalization use the ordinary single weighted sum of the underlying $L_c$ instead.

Convert both tag columns in $8660k$ products. The half-turn uses signs and two other conjugates cost $2s_0n$. Use $B=9216>2n-2$ dividing $q-1$. Use the ordinary three-point transform, with two nonunit root products in each of its two nonconstant output rows. An index pair $3j+u,k+mv$ at length $3m$ contributes $r^{3jk}r^{uk}r^{umv}$, giving $T(3m)=3T(m)+2(m-1)+4m$ for the $r^{uk}$ twiddles and combines. At radix two share one twiddle per index, with the first free, so $T(2m)=2T(m)+m-1$, $T(1)=0$. Thus $T(m)=(m/2)\log_2m-m+1$ for powers of two. Radix-three recursion twice gives $1793,8449,34561$ at $512,1536,4608$, and $4097,18433,73729$ at $1024,3072,9216$. Inverse transforms have the same counts before scaling.

Let $H=B/2$. Since $r^H=-1$ at length $B$, the half-turn on coefficients shifts spectra by $H$. Transform both tag values and both non-half-turn conjugates. Compute the U polar by two pointwise multiplications and one inverse with scaling. The V polar is even since the half-turn exchanges its two products. Its spectrum repeats after $H$: compute those $H$ entries using the shifted tag spectra and use a scaled length-$H$ inverse with root $r^2$ to recover the even coefficients. The monic form modulus is even, so the U and V reductions cost at most $s_0n$ and $s_0n/2$. With the tag conjugations the cost is $5T(B)+T(H)+9B/2+7s_0n/2$ beyond the tag conversion. Add $A_c$ products for the single $δ_cγ_c$ dot product, $J+1$ scales and $108\cdot11163$ products for the two coordinate lists. The quotient compiler costs
\[
 8660k+5T(B)+T(H)+9B/2+7s_0n/2+A_c+J+1+108\cdot11163\le3094909+J .
\]
The stated dot product sums the non-key terms, and the stated scales multiply the result by each list factor to obtain the $J+1$ mixed exponents.

For the two derivative vectors take the scalar cell weights $γ_c$ with the key position zero. Transpose the fixed product-basis conversion in C7 to obtain the dual weights on the reduced U and V products, in at most $108\cdot11163$ products. Transpose the map
\[
 z\longmapsto (zσ^{n/2-1}(u_i)+u_iσ^{n/2-1}(z),                 zσ^{n/2}(u_i)+u_iσ^{n/2}(z))
\]
with those output weights. The spectra of the tags and their U conjugates are already available. The V half-turn spectra are shifts of the ordinary spectra. Since $P_T$ is even and the V output weights ignore odd powers, its weighted value is invariant under the half-turn, so its two products have equal weighted values and one suffices with a doubling.

For each of U and V share one reduction transpose and one scaled inverse transpose across the two tags, costing at most $s_0n+T(B)+B$ apiece. Reduction has at most $n$ eliminations of at most $s_0$ products. For each tag multiply the U spectral weights by each cached tag spectrum and the V weights by its half-turn spectrum, costing $3B$. Sum the two paths acting on $z$ before the forward transpose and use one further forward transpose for the path acting on $σ^{n/2-1}(z)$, followed by the conjugation transpose of cost at most $s_0n$ from C6. Doubling and accumulating take additions. The total for both vectors, with the field-coordinate transposes, is at most $108\cdot11163+4s_0n+6T(B)+8B=2793354<2794000$. Multiply each entry of both common derivative vectors by each list's scalar factor, using $2n(J+1)$ products as in C5.

Conditional on the seed, all mixed and derivative labels are fixed scalar linear combinations of the corresponding original right list. Expand them in the C7 degree and view comparisons. They contain no first-right factor and have zero projected G2 records. Only their actual number in n2 enters the initial comparison count.

### Reusing the cancellation operands

Let $Z$ denote a form value (a length-$n$ coefficient vector, unrelated to the QAP vanishing polynomials in this paragraph). Let $Q_c(Z)=ξ_c(Z)$, and let $B_c(X,Y)=Q_c(X+Y)-Q_c(X)-Q_c(Y)$ be its bilinear polarization. For cell $c=(a,\mathrm{leg})$ define the linear functional $L_c(Z)=π_a\vartheta_{\rm leg}(Z)/ζ''$, where the three forms in $\vartheta$ are the evaluations of the three C6 conjugates of $Z$. Its cancellation MSM exponent is $F(Z)=\sum_c Q_c(Z)L_c(Z)$: C7's quotient bases multiply the quotients at degrees 0, 2 and 4 by $P_T(υ)$ while the other bases evaluate their full coefficients, so their signed sum is precisely the raw mask scalar after dividing out $ζ''$. The three product identities apply to every form value.

For $u_1,u_2$ as above, define the linear functional
\[
 \mathcal L(Z)=\sum_c\big(δ_cL_c(Z)+B_c(Z,u_1)L_c(u_2)+B_c(Z,u_2)L_c(u_1)\big).
\]
Expansion of each quadratic times linear summand shows the mixed finite difference of $F$ at $Z$ is $\mathcal L(Z+(u_1+u_2)/2)$. Indeed its linear part is $\mathcal L(Z)$, and its constant part per cell is $δ_c(L_c(u_1)+L_c(u_2))+Q_c(u_1)L_c(u_2)+Q_c(u_2)L_c(u_1)$, which equals that cell's functional at $(u_1+u_2)/2$ by bilinearity. Publish $[\mathcal L(E_i)]_2$ for the $n$ coefficient basis vectors $E_i$. In an ordinary triple recover the target cancellation operand from the first two ordinary operands minus the baseline operand plus an $n$-point MSM at the shifted baseline form value. Pair with the target's Y sum. Direct normalization uses the original MSM.

Compute the three dual evaluations by conjugation transpose on $(υ^i)_i$, then evaluate both tags. For $\sum_cδ_c L_c$ weight the three evaluations and take their dual combination. For each tag $u_i$ transpose the U/V coordinate map on the weights $(L_c(u_{3-i}))_c$, costing $2\cdot108\cdot11163$ for both tags. Transpose the polar operations $Zσ^s(u_i)+u_iσ^s(Z)$ using the cached tag spectra. Reverse a linear circuit by distributing weights at additions and applying its same scalar at multiplications.

For each U list share the reduction and scaled inverse transposes between both products. Multiply by the two cached spectra, accumulating both tags' direct paths and both conjugated paths separately. For V the two terms coincide on even coordinates after even-modulus reduction. The twice-weighted direct transpose uses the even reduction transpose and length-$H$ scaled inverse transpose repeated at both halves (its $1/H$ is $2/B$), then multiplies by the shifted tag spectrum. Add both V spectra to the direct U sum. Two forward transposes finish the spectral portion. The two U inverse and two forward transposes, two V inverses, $3B$ inverse scaling, $5B$ spectral products and the $B$ spare scale, and two full and two half reductions fit $4T(B)+2T(H)+9B+3s_0n$. The two non-half-turn duals and U conjugation transpose cost $3s_0n$ more. The half-turn uses signs. Ten products per right leg, one per left digit, twelve per cell and $9n$ for tag evaluations and the dual sum fit $20A_c+16n+2000$. Together with the quotient compiler this gives
\[
8660k+19s_0n/2+9T(B)+3T(H)+27B/2+21A_c+16n+2001+3\cdot108\cdot11163+J<7765000+J.
\]

For the view take the linear part of the mixed difference in C7's cubic cancellation coefficient vectors before combination with the bases. These functions use the fixed modulus. Their displayed polarization gives exactly the $\mathcal L(E_i)$ exponents after combination. The new labels therefore expand as fixed public linear combinations of existing cancellation types, with their actual count in n2. Their G2 records vanish as on the original $r$-independent mask slots.

### One common left array for the internal tag directions

Let $d'_i,L_i$ be the three tag points and their Lagrange polynomials. The tag coordinate polynomials are $A_i=B_i=L_i+c_*L_ρ$ for $i=1,2$ and $A_3=B_3=L_3$. Put $S_j=A_j^{\rm o}+B_j^{\rm o}$ on ordinary coordinates, and
\[
 U=(X-d'_1)(X-d'_2)(X-ρ),\quad G_j=(S_j+\mathbf1_{j=0}(L_1+L_2+c_*L_ρ))/U .
\]
The values of $S$ at these roots are $-e_0,-e_0,-c_*e_0$, so $G_j$ is polynomial of degree at most $D-4$. Also $U A_i$ has degree at most $D+2$ and vanishes at all QAP points for $i=1,2$. Define
\[
 F_i=-A_i L_{3-i}/Z_*\ (i=1,2),\quad
 F_{ii'}=(2A_i A_{i'}-\mathbf1_{\{i,i'\}=\{1,2\}}L_ρ)/Z_*\ (i<i').
\]
The first numerator vanishes since its factors have disjoint evaluation supports. Of the mixed products only the first two tags overlap at $ρ$, where $2c_*^2=1$. Thus these five quotients are exact and have degree at most $D-2$.

Send the $N_{\rm pub}+1$ ordinary contracted exponent entries of $(ζ_0G_j(τ))_j$ and for each of the five $F$ send $[ζ_0F(τ)]_1,[ζ_0(τ-ρ)F(τ)]_1$. Send $B_c^{(i)}=[γ_cU(τ)A_i(τ)/ζ_0]_2$ for $i=1,2$ in each cell, with the scalar schedule of C7.

For fixed $t$, let $v_0=(w,0,0,t)$ and $v=(w,b_1,b_2,t)$. Set $G_w=\sum_{j=0}^{N+689} w_jG_j$ and
\[
 F_v=b_1F_1+b_2F_2+b_1b_2F_{12}+tb_1F_{13}+tb_2F_{23}.
\]
Both variants use the same remainder $R_w$. Expanding the A and B products, the terms linear in each bit after $b_i^2=b_i$ contribute $b_i A_i(S_w+A_i)=b_i(UA_iG_w-A_iL_{3-i})$, with $S_w=\sum_{j=0}^{N+689}w_jS_j$ and $w_0=1$. The mixed terms give the remaining quotients, so $P_v-P_{v_0}-d_v L_ρ=U(b_1A_1+b_2A_2)G_w+Z_*F_v$, $d_v=b_1b_2$.

Compute $[ζ_0G_w(τ)]_1$ once. For both bits sum the two bases per cell before weighting. Each nonempty bit set needs one $A_c$-point MSM, paired with the shared left sum. Add the fixed sums for $F_v$ and $(τ-ρ)F_v$ to the sparse key and non-key left operands respectively. Their pairs supply $γ_cZ_*F_v$ because $Z_*=(X-ρ)Z$. The separate $d_vP_0^0/Z(ρ)$ on the non-key side restores $d_vL_ρ$ there. Thus the full corrections subtract $P_v-d_vL_ρ$ in the key cell and $P_v$ elsewhere.

The added left inputs are of the existing $ζ_0$ type and have degrees at most $D$. The right inputs of scale $ζ_0^{-1}$ carry $γ_c$ times multiples of $Z_*$, with their degree bounded in C7. Their pairs with $ζ_0$ inputs contribute only multiples of $Z_*$, while old sparse right inputs paired with new left inputs contribute multiples of $Z_c$. C7 absorbs these into $Z_c h_c$ and bounds the degree by its constant comparison. This leaves the other residue classes and the coin laws unchanged.

### A single combination at any tag

At $v_0=(w,0,0,t)$ the key corner is zero. By D the exact quotient $G_{\rm base}=P_{v_0}/Z_0$ is $Z_{\mathcal K}h_{\rm key}^{v_0}+R_w$. Divide its multiples-of-$ν$ part by $Z_{\mathcal K}$ in $X^ν$ to obtain $h^0$. Its complementary part $T_0=G_{\rm base}-Z_{\mathcal K}h^0$ has degree below $U_*$ and only nonzero residues modulo $ν$. For monic division reverse the divisor to constant one and double inverse precision with $u\leftarrow u(2-fu)$, whose error is $(1-fu)^2$. C3 subgroup products use a bounded number of blocks of half the subgroup order per precision, summing to $O(D\log D)$. Interpolate only witness polynomials; the sparse division has length $O(D/ν)$.

Once compute
\[
 H^0=\sum_{a\in I_0}[X^a]h^0 P_a^0,\qquad
 H_{\rm oth}^0=\sum_{a\in I_0}[X^a]h^0 P_{a+1}^0-ρ H^0,\qquad
 H_j^1=\sum_{\substack{a\in I_1\\jΔ+a<U_*}}[X^{jΔ+a}]T_0 P_a^1 .
\]
For each full combination adjust the first operand by the fixed key-tag terms and pair with $ξ_{\rm key}(v)B^0_{\rm key}$. Adjust the second by the shifted fixed tag terms and $d_vP_0^0/Z(ρ)$ before pairing with the weighted non-key $B^0_c$, and pair each $H_j^1$ with the $v$-weighted $B^1_{c,j}$ sum. Also subtract the shared direction pairing when a first or second tag bit is present, as above. The polynomial argument in the preceding subsection shows these subtractions remove exactly the $P_v-d_vL_ρ$ and $P_v$ terms for the key and other cells, respectively.

For each right leg, form the two weighted left operands by summing $ξ_c(v)$ times the witness-summed G1 factor of its left leg over the cells at this right leg. Pair them with the two witness-summed right coordinates. In the resulting sum the hidden basis cancels, the two antisymmetric terms $y(v)A_v-A_v y(v)$ cancel, and the masks are subtracted with the C7 cancellation operand reconstructed as above and paired against the witness-summed Y. The earlier polynomial subtractions remove all $P_v$ terms except the stated key corner. The first weighted left operand alone is the sum of the left first coordinates; pairing it separately with the search base $s_{\rm leg}$ at each right leg and summing gives
\[
 \Psi_v=[\psi_v]_T,\ \psi_v=y(v)\sum_cγ_cξ_c(v).
\]
The full corrected sum is
\[
 Λ_v=[d_vξ_{\rm key}(v)\kappa+r(v)\psi_v]_T .
\]
To evaluate just $\Psi_v$ there is no use of the second factor coordinate, QAP correction or cancellation.

### Finite work of the scalar baseline

For the scored subgroup placement put $M=2^{22}$, $L=2M$, and choose a public scalar $c$ of order $2L$. Then $c\mathcal H_L$ and $\mathcal H_M$ are disjoint. The public system representation can include the fixed interpolation scalars and tables used below. They depend only on the selected points and field and are determined when the system is encoded. They add no group element or field value to the ciphertext.

For each of $F=A_{(w,0,0,0)},B_{(w,0,0,0)}$, partial fractions at the QAP points $p\in\mathcal P\subset\mathcal H_M$ give
\[
 F(X)=\frac{Z_*(X)}{X^M-1}\sum_{j=0}^{M-1}X^j\sum_{p\in\mathcal P}F(p)p^{-1-j}/Z_*'(p).
\]
Indeed $F/Z_*$ has residues $F(p)/Z_*'(p)$ and $(X^M-1)/(X-p)$ supplies the geometric sum. Encode public point coefficients with $1/Z_*'(p)$ and add selected coordinates, then multiply each accumulated entry by $p^{-1}$ for the transform weights. Both arrays need at most $2D$ products. The encryption cofactor computation uses the same encoding.

For each array use one length-$M$ transform for these coefficients and two more for evaluation on the cosets of $\mathcal H_M$ in $c\mathcal H_L$, scaling by the fixed coset powers. This is six transforms and at most $4M$ scalings total. For tag three set to one, add the public tables $F_{\rm tag,3}(x)(x^M-1)/Z_*(x)$ on those shifted points. They can be prepared at setup with the same transforms in $O(D\log D)$ work. Multiply the two evaluated numerators and the fixed quotient factor $Z_*^2/(LZ_0(X^M-1)^2)$ there. All denominators are nonzero on this disjoint domain. One unnormalized length-$L$ inverse and at most $U_*$ scalings by powers of $c^{-1}$ recover the exact quotient coefficients, since its degree is below $U_*<L$. For a transform of length $B$, the butterfly count is $T(B)=B\log_2B/2-(B-1)$ non-unit twiddles, subtracting one unit twiddle per block. At other point placements use direct interpolation and exact division as above.

Apply the 461-product basis map to each of at most $c_a+1=1703$ live and homogeneous packed words. This is below the retained $23000000$ allowance. Compute the tag-zero split product once at cost at most $m$. The three tag directions are their split seed columns since $E(1)=\mathbf 1$. Convert the baseline and the three directions back to the integral basis at at most $4k\cdot3495<1100000$ products.

At most eight form values use three conjugations and two sparse monic reductions each, at most $40s_0n\le24576000$ products. Their sixteen polynomial products fit length-16384 FFTs and use $16(3T(16384)+2\cdot16384)<6$ million products including pointwise products and inverse scaling. Adding at most $8\cdot108\cdot11163$ coordinate conversion products fits 36 million at $s_0=61,n=4392$.

For each of at most four full mask combinations, form the six weighted leg polynomials. A cell's products $L R,L^+R,L R^+,L^+R^+$ have respectively at most $31,91,31,91$ terms in their single residue, since a left ordinary digit is a monomial and each conjugate left digit has at most 61 terms. Precompute these products. V uses just the first two. The resulting weighted sums need at most $244 A_c$ multiplications per full combination. Nine length-16384 forward and eight inverse transforms compute the twelve polynomial products after selecting the six weighted legs and three conjugate forms. All polynomial degrees are below $3n\le14400$, so this covers the entire output support. Add or subtract the two pairs of odd-grade coefficient vectors after transforming them back, using only additions. Together the FFTs, pointwise products and the eight inverse scalings take less than 2.1 million multiplications per variant. Exact monic division of grades zero, two and four takes at most $6ns_0$ more multiplications per variant, by the degree and support bounds of the sparse monic modulus. The complete mask preparation therefore costs below 43 million across four full combinations.

The merged correction divides only in residue zero. The quotient is a reversed convolution with the fixed reciprocal truncated at $S_0=1884$; length 4096 costs $2T(4096)+8192=49154$. Thus the baseline and division cost at most $2D+6T(M)+4M+2L+T(L)+U_*+49154<390000000$. The common direction uses precomputed group arrays. Ordinary MSM weights use copies or signs. The mixed mask shift and the two derivative arguments $z+u_i/2$ cost at most $3n$ products. Pad, tag and center selections use additions and integer operations. Charge one key-weight inverse, and up to one fallback denominator inverse and two products. Each inverse uses at most 508 products by binary powering, so both branches cost at most 1018. Search group work is in search_spread. The scalar total is below $390000000+36000000+43000000+23000000+1100000+m+3n+1018<632000000+m$.

### Tag choice and key recovery

For any external witness, let $w$ be its prescribed padded completion and $t\in\{0,1\}$. Set $a_t=(w,1,0,t)$, $b_t=(w,0,1,t)$, $c_t=(w,0,0,t)$, and $v^{(t)}=(w,1,1,t)$, all with homogeneous coordinate one. The three ordinary corners have zero key corner and $a_t+b_t-c_t=v^{(t)}$ as integer vectors. The target has key corner one.

Return $\bot$ if $ξ_{\rm key}(v^{(0)})=0$. Test the three primary ordinary bases and select their triple if all are nonzero. If it fails and $ξ_{\rm key}(v^{(1)})\ne0$, test the three secondary ordinary bases and select their triple if all are nonzero. With a selected triple, compute only its target base. If that base is zero, directly normalize its one full combination with the nonzero key weight. Otherwise use the ordinary searches below. With no selected triple, compute the primary target base. If it is zero, directly normalize its one full combination with the nonzero primary key weight. Otherwise take the evaluation-point fallback. There are at most seven base tests and four full combinations. All full combinations have the same third tag and share one baseline. Let $v_*$ denote the selected target in the ordinary branch. Branch selection uses only bases and form weights, independently of the search coins.

For the selected triple, use $v_0'=c,v_1'=a,v_2'=b$ and set $c_0=c_{c_t}$ using the floor formula in Amendment I5. Set $c_1=c_2=\lfloor(g+3)/2\rfloor$ for the two positive tag draws. Before starting line [full-search], form
\[
 Q_0=Λ_c-c_0\Psi_c,\qquad
 Q_1=Λ_a-(c_0+c_1)\Psi_a,\qquad
 Q_2=Λ_b-(c_0+c_2)\Psi_b .
\]
The line solves $Q_0=t_0\Psi_c$, then solves $Q_1-t_0\Psi_a=t_1\Psi_a$ and $Q_2-t_0\Psi_b=t_2\Psi_b$. The two multiplications by the already recovered $t_0$ use signed binary arithmetic on $|t_0|$, with sign handled by the fixed Frobenius inversion. These are the only group products that translate targets within the search. The output is the three centered logarithms in the record below. The later key computation forms $r(v_*)=c_0+c_1+c_2+t_0+t_1+t_2$, subtracts $r(v_*)\Psi_{v_*}$, and multiplies by the inverse key weight. This gives $[\kappa]_T$. One key-oracle query unmasks the message. At most seven $\Psi$ values and four full $Λ$ values are needed, and the triple choice is independent of the search vector.

### Exact fallback when no ordinary triple is available

This fallback runs only after the nonzero key-weight test has passed and the target base is nonzero, when the selector supplies neither a triple with nonzero target weight nor a direct normalization. The sparse G1 list contains $P_0^0$ and $P_1^0$ because $0\in I_0$ and $1\in I_0^*$. Before entering the unified search line, pair each one with the published key-cell operand $B^0_{\rm key}$. The results are
\[
 E_0=[γ_{\rm key} Z_*(τ)]_T,\qquad
 E_1=[γ_{\rm key} Z_*(τ)τ/c_{\rm q}]_T ,
\]
where $c_{\rm q}=1$ for unscaled powers. The exponent of $E_0$ is nonzero because the key scale is nonzero and $τ$ is outside the QAP points. The public polynomials satisfy $Z_*=(X-ρ)Z$ and $L_ρ=Z/Z(ρ)$. The fallback computes the unique discrete logarithm $j\in\{0,\ldots,q-1\}$ with $jE_0=E_1$, by the following direct-key procedure. At stage $h\ge0$, let $w=2^h$. Tabulate $iE_0$ for $0\le i<w$, starting at the identity. Beginning at $E_1$, check the $w$ giant residuals obtained by successive steps of $-wE_0$. A match at giant index $k$ and baby index $i$ gives $j=kw+i$. Accept only $j<q$. Each stage thus covers all nonnegative integers below $w^2$ that lie in the index range, and distinct accepted indices cannot have equal group value. The first stage with $w^2>j$ is sufficient. For the stride, invert $E_0$ by the fixed Frobenius map of Amendment search_spread once, then double $h$ times per stage. Equality of polynomial-basis target elements suffices for lookups. After finding $j$, compute
\[
 K=\frac{1}{(c_{\rm q}j-ρ)Z(ρ)} E_0
\]
and use its key-oracle value to recover the message. Because $E_0\ne0$, its order is $q$ and $j$ is exactly $τ/c_{\rm q}$ in the field. The denominator is nonzero and $K=[\kappa]_T$, including when $j=0$. The traversal is the evaluation-point mode of line [full-search]. It returns the index as the fourth component, and the arithmetic after the line computes the displayed key group element.

The fallback uses two pairings of operands already present in the ciphertext. It publishes no new value. In the generic security experiment these pairings remain ordinary formal expressions of the same exponents analyzed in C7. The proof of extraction treats every adversarial sequence of calls within the stipulated adversary budget. That quantifier is independent of the cost of the honest evaluation-point traversal.

**One search line and its actual result.** The revised line [full-search] receives the selected mode and the corresponding group operands. On the ordinary mode for the chosen triple, the line uses the public centers $c_0,c_1,c_2$ just specified. The line returns
\[
 T=(r(c)-c_0,\ r(a)-r(c)-c_1,\ r(b)-r(c)-c_2,\ 0).
\]
On the direct-key mode, the same line instead traverses the evaluation-point logarithm search above and returns $T=(0,0,0,j)$. The index $j$ is the nonnegative solution in $[0,q-1]$ to the displayed group equation, and the other three coordinates are zero. The divisor for key normalization is applied afterward using this fourth returned component. On a bypass branch no logarithm is computed and $T=0$. The line also returns the signed component $t$ of largest magnitude with the smallest index breaking ties. This designated scalar result is an actual recovered logarithm, with $|t|=\|T\|_\infty$. The witness-sampler range $[-B,B]$ is used for the first three coordinates. The separate input-domain range $[0,q-1]$ for the fourth comes from the order of its nonzero base. The RMS and pointwise bounds below cover this entire record, including its fourth component. Reconstruction and group normalization follow the line on either path.

### View of the correction polynomials

The inverse-$ζ_0$ class has the sparse and common-direction lists. Only the combined lists use inverse $ζ_1$. The key-scalar comparison in C7 collects $Z_c h_c^0+Z_0T_c$, with $T_c$ supported on nonzero residues modulo $ν$. Division by $Z_{\mathcal K}$ preserves residues. Its remainder $R_c$ has degree below $ν n_c$ and the multiple part times $Z_0$ is divisible by $Z_*$. Absorb it into $Z_c h_c$. C7 gives the quotient-degree bound, the corner $W_{t_1,t_2}$ and all other Laurent comparisons.

## Amendment n2

The exact half-count is
\[
 n_2=\left\lceil\frac{6K_2(N_{\rm pub}+4)+3K_2+(3n/2)(J+3)+C_{\rm mask}+J+1+n+2n(J+1)}2\right\rceil .
\]
The terms count factor and search arrays, the sparse, common and regular right lists, the ordinary cancellation slots, $J+1$ mixed quotient entries and $n$ mixed mask entries, plus the $2n(J+1)$ derivative entries. Pad to $2n_2$ slots with the generator if necessary. Together with n1, one GT element, the seed and the masked message, this gives the protected size and fixed-base multiplication count.

## Amendment dec_sum_g1

The retained homogeneous entry includes all fixed-pad and first-pair contributions. There are at most 252 additional selected pads: 15 low singles and 237 retained choices. Initialize the sum with the retained homogeneous entry and add each selected other coordinate.

Compute padded witness sums of the two coordinates of each left leg and the Y column once with tags omitted, using at most $(N+1)/2+252$ additions per array in the witness-weight convention. The at most seven variants add at most three tag entries per array. The one common-direction witness sum uses at most $(N+1)/2+252$ additional additions. For each full combination add at most five fixed entries to each of its two sparse operands and add at most one further fixed multiple to the non-key operand. The up to four full variants each need at most ten additions for the fixed entries and one for the non-key term. One further addition can subtract the fixed multiple in forming the shifted baseline sparse operand. The total 45 fits 64; other weighted operands are charged as MSMs. The total bound is $(2K_1+1)((N+1)/2+252+21)+(N+1)/2+252+64$.

## Amendment dec_sum_g2

For the single right factor sector, compute each of the $6K_2$ padded witness coordinate sums once, using at most $(N+1)/2+252$ additions each. Only the at most four full combinations need these sums with tags added; each adds at most three entries. Only the target has two bits and needs $A_c$ additions to combine the direction bases. For each regular list form the four non-key operands with at most four additions, reusing $S_f+T_1$ in the fourth, then add at most four key multiples. The sparse non-key list costs at most four additions and the mixed mask costs three. All these costs also bound the direct branch. Thus the total is $6K_2((N+1)/2+252+12)+A_c+8J+7$. The fixed search bases need no sums.

## Amendment dec_msm_g1

The at most seven first-coordinate weighted left operands and four second-coordinate ones each use $A_c$ points. The baseline sparse key and non-key MSMs use $S_0$ and at most $S_0+1$ points respectively. Charge one more point for the fixed multiple $P_0^0/Z(ρ)$, computed and reused. The baseline non-sparse correction uses $U_*-(S_0+n_c)$ points. These QAP operands are each computed once and shared, and the common-direction witness sum and fixed-entry adjustments were counted as additions. The bound is therefore
\[
 11(3n/2)+D-1+S_0+2+(ν-1)n_c.
\]

## Amendment dec_msm_g2

A regular list uses $A_c-1$ non-key baseline points, $2n$ derivative points and up to four separate key points, or at most $A_c+2n+3$ points. The sparse non-key list uses $A_c-1+2n$ points, with up to four dedicated sparse key points. Direct normalization needs only the original weighted sums and fits both bounds. The regular and sparse costs together are at most $(J+1)A_c+2n(J+1)+3J+3$. The at most three direction-bearing variants use $3A_c$ points. The ordinary cancellation and mixed mask lists cost $3C_{\rm mask}+n$, also bounding direct normalization. Since $2A_c=3n$, the total is
\[
 (3J+6)A_c+3C_{\rm mask}+n+1-n(J+1)+3J+2 .
\]
The separate base tests still pair with the fixed search bases.

## Amendment dec_pairings

Each of the at most seven $\Psi$ sums uses $3K_2$ pairings. Each of at most four $Λ$ sums uses $6K_2$ factor pairs, $J$ combined correction pairs, two sparse pairs, at most one common-direction pair and one cancellation pair. Thus the total is at most $21K_2+4(6K_2+J+4)$. Accumulate each signed sum starting with its first term, updating by the indicated group addition or subtraction. This needs at most one fewer accumulation operation per nonempty sum than its pairing count. The remaining bounded number of GT translations, final normalizations and searches are accounted for in search_spread.
The exceptional fallback follows the search-base computations and performs two additional pairings with the already transmitted sparse bases. It uses no full combination. Its pairing count is at most $21K_2+2$, within the same bound.

## Amendment search_spread

### Guessing probability and range for the actual sampler

For every stack of rank \(d\), choose pivot columns of a row-space basis. If its homogeneous column is zero, fixing the complement leaves at most one value for each of \(d\) independent width-\(g\) draws. Otherwise include the homogeneous column in the pivot choice: first solve the \(d-1\) ordinary pivots and then the independent diamond. Thus \(\operatorname{gp}(W)\le g^{-d}\). If the row space is spanned by nonhomogeneous coordinate units, the output is an injective image of the corresponding independent uniform draws, giving exact equality unconditionally. Any row-space vector is a fixed linear image of the stack output, so its maximal atom is at least that of the stack.

For every Boolean \(v\) with \(v_0=1\), the actual centered \(r(v)-c_v\) is a sum of independent centered terms with one diamond coefficient one and \(N_*=N_o+3\) coefficients of magnitude one half, plus floor errors of total magnitude at most \(3/2\). Its unrounded variance is \((g^2-1)(N_o+7)/48\); its deterministic magnitude is at most \((N_o+5)(g-1)/4+3/2<B_{\rm search}/2\). In the independent-coordinate convention, each selected draw instead has coefficient one, giving variance \((g^2-1)(1+\mathrm{wt}(v))/12\) and half-unit rounding at the nearest center. Its absolute support is below \(B_{\rm search}\) since \(N_*+1<2(N+1)\). These bounds apply for every Boolean vector, regardless of masks or tests. For the actual group combinations in the search, C7 removes each mask separately on every tagged completion.

Let $σ^+=g\sqrt{(N_o+7)/48}$, $R_0=σ^++3/2$, and $M_1=g/4+1/2$.
The amended spread is
\[
 \max\left\{ R_0,\ R_T,\
   (\frac{20}{37}((25001/25000)((33027/20000)\sqrt{σ^+}+(12987/5000)\sqrt{g/2})+1352000))^2\right\},
 \ R_T=g\sqrt{(N_o+23)/48}+14 .
\]
The cost uses the concurrent-anchor bound below and $M_1$ bounds an increment in the first triple. Branch choice is independent of the search vector. The terms $R_0,R_T$ bound the RMS of the recombined centered integer and the search record.

For the ordinary search record, the exactly centered variables have second moments bounded by $(g^2-1)(N_o+7)/48$ for the anchor and $2(g^2-1)/12$ for each increment, since each increment involves at most two independent uniform box samples with opposite coefficients. The square of the Euclidean norm is a sum of squares regardless of their correlations. The vector of rounding errors has Euclidean norm below $2$, since the anchor error is at most $3/2$ and each increment error at most $1/2$. The triangle inequality in square mean bounds the ordinary part of the record by $g\sqrt{(N_o+23)/48}+2$. The fourth component is zero except on the direct-key fallback whose probability is at most $135/q^2$ by Targets. Since $0\le j<q$, its root mean square is at most $\sqrt{135}<12$, even with arbitrary dependence between the branch and $j$. Summing these square-mean bounds gives $(\mathbb E\|T\|_2^2)^{1/2}\le R_T$, which also bounds the RMS of the signed greatest component. The first three coordinates meet the range bound from Bsearch and the stated width of any two box samples, and the evaluation-point coordinate meets its stated range.

### Normal comparison for the anchor

The unrounded centered anchor is $S=X_\diamond+\sum_{i=1}^{N_o+3}(v_i-1/2)X_i$, where $X_i=r_i-(g+3)/2$. Its standard deviation is $\sigma_S=\sqrt{(g^2-1)(N_o+7)/48}$. Let $Y_i$ be its independent symmetric summands normalized by $\sigma_S$. Their variances $v_i'$ are $1/(N_o+7)$ for the ordinary summands and $4/(N_o+7)$ for the diamond. The centered uniform support and variance give $|Y_i|^2\le3v_i'$, hence $\mathbb E Y_i^4\le3(v_i')^2$.

For $0\le t\le300$, write $w_i=v_i't^2\le1$. By fourth-order cosine and second-order exponential bounds, both $\phi_i(t)=\mathbb E\cos(tY_i)$ and $\psi_i(t)=e^{-w_i/2}$ belong to $[1-w_i/2,1-w_i/2+w_i^2/8]\subset[0,e^{-w_i/3}]$. Telescoping the products (the characteristic functions of $S/\sigma_S$ and the standard normal) bounds their difference by $t^4 e^{-t^2/4}/720000$. Indeed $\sum(v_i')^2\le v_{\max}\le1/90000$ and $(1-v_{\max})/3\ge1/4$.

For $300\le t\le10^6$, put $u=t/(4\sigma_S)$, so $gu\ge3/4$ and $0<u<1/100$ since $g\le\sigma_S\le100g$. Summing the centered geometric series gives each ordinary factor $\sin(gu)/(g\sin u)$. The function $\sin x/x$ decreases on $[0,\pi]$ by $x\cos x-\sin x$ decreasing there, and outside that range its absolute value is at most $1/\pi$. The alternating Taylor bounds give
\[
 \left|\frac{\sin(gu)}{g\sin u}\right|
 \le\frac{1-(3/4)^2/6+(3/4)^4/120}{1-1/(6\cdot100^2)}<91/100.
\]
Since $(91/100)^8<1/2$ and $N_o+3\ge320$, the diamond factor is at most one and the normal factor at most $2^{-40}$, the normalized middle integral of the difference divided by $t^2$ is below $2^{-40}$. The tail is bounded by $4/(\pi10^6)$.

For real $x$, $|x|=(2/\pi)\int_0^\infty(1-\cos(tx))dt/t^2$. Scale and integrate by parts. The sine integral equals $\pi/2$, by damping with $e^{-at}$ to obtain $\arctan(1/a)$ through differentiation, then sending $a$ to zero using the uniform integration-by-parts tail bound $2/T$. The integrated error above applies to expectations by Tonelli. We use $\pi>314159/100000$ from $\pi/4=4\arctan(1/5)-\arctan(1/239)$, truncating at $-x^7/7$ and $x$, respectively.

### Relative searches and fallback work

For a centered box of width $g$, summing the two arithmetic half-progressions bounds its absolute mean by $g/4$. Rounding gives $M_1=g/4+1/2$ for each first-triple increment. Each later increment is also a single centered tag draw, whose RMS is at most $g/\sqrt{12}+1/2\le M_Δ=g/\sqrt6+1/2$. They occur with probability at most $9/q$ by Targets. For absolute mean bound $M$ use babies $iP$ for $0\le i<b=\lceil\sqrt M\rceil+1$ and test residuals about centers $j(2b-1)P$, alternating signs of $j$ in outward order. The radius-$b-1$ signed cells partition the integers. The two progression states advance with one update each and the stride needs one doubling and one addition after the babies. The count is at most $b+2|x|/(2b-1)+12$, including initialization and validation. Bounded representatives are unique since $2B+1<q$. Thus the two later increments contribute below $(9/q)8\sqrt{M_Δ}<1$ expected extra primary steps since $g+1<q$ and $M_Δ$ is above $15^2$ on the admitted shape.

The count amendments charge source sums, MSMs and pairings.

**Proposition 5.7(d).** The adaptive traversals below take $O(\sqrt{\|T\|_\infty}+1)$ on their actual log record, with $O(\sqrt g N_o^{1/4})$ expected group work. In direct-key fallback, for width $w=2^h$ two tables and the stride take at most $4w$ operations including setup. The geometric sum through $w^2>j=\|T\|_\infty$ is less than twice the last width, which is at most $2\sqrt{j+1}$. The cap including normalization is $16\sqrt q+600$ products. By Targets its probability is at most $135/q^2$, so $1024(135/q^2)(16\sqrt q+600)<1$ expected multiplication beyond its two counted pairings. Its scalar denominator adds below one.

### Concurrent tables for the finite signed logs

For a first-triple difference, the bounded $x$ is uniform on $g$ consecutive integers in $[-A,A]$ with $A=g/2$, conditional on branch selection alone. Put $U=21/25$ and $b=\lfloor\sqrt{A/U}\rfloor>2^{24}$, so $Ub^2\le A<U(b+1)^2$. Use babies $iP$ for $0\le i\le b+1$. From giant ordinal zero alternate centers $2bi$ and $-2(b+1)i$, positive first at each $i$. Giant $c$ stores the sign class of $Q-cP$. Check new insertions across lists and compare giants only at distinct centers. A baby match gives $c\pm i$ and opposite giant values give $(c+c')/2$. The indices recover the sign exactly by the comparisons below. The valid bounded log is unique by $2B+1<q$.

At normalized giant time $u\le U$ use baby radius $h(u)=7u/8$ through $8/11$, then $h(u)=1/5+3u/5$. Insert giant $j$ at $j/b$ and baby $i$ at the first time $i/b\le h(u)$, with babies first at ties. At $U$ finish the giants through ordinal $\lceil Ub\rceil+8$, then insert the remaining babies. The nearest same-sign center has ordinal at most $|x|/b+2<Ub+4$, and residual at most $b+1$. Thus the terminal sweep covers the support. At most 12 terminal entries exceed the two axes. This schedule is for first-triple increments.

At a prefix containing indices through $bu,bh$, where $0\le u\le U$, $0\le h\le1$, the ordinary signed cells cover probability at least $uh/U-16/b$. Take $\max(0,\lfloor(bu-7)/2\rfloor)$ centers on each side and the half-open integer intervals of radius $\lfloor bh\rfloor$ there. These intervals are disjoint. Their farthest endpoint has absolute value at most $(bu-7)(b+1)+b\le Ub^2-5b$, so they lie strictly inside the support. If $bu\ge9$ and $bh\ge1$ they contain at least $2(bu-9)(bh-1)$ integers. After division by $g$ the deficit from $uh/U$ is at most $(9+U)/(Ub)+2/b<16/b$, using $b^2/g\ge(1-2/b)/(2U)$. For smaller axes the asserted lower bound is nonpositive.

For positive odd $d$ and $j\ge1$, pair positive giant index $d+j$ with negative index $j$, then interchange those indices. Their midpoint targets are $db-j$ and $-d(b+1)-j$. If $2(d+j)+2\le bu$ and $j<b(1-h)-2$, the pairs have arrived. Here $j<b/2$. The targets have nearest same-sign center distance at least $b-j$, hence are outside all radius-$bh$ ordinary cells. The opposite sign centers are no closer. Both magnitudes are at most $(d+j)(b+2)\le Ub^2/2+Ub<A-1$. Offsets $0<j<b/2$ give distinct integers within each sign and never cross zero.

Define $G(z,v)=z^2/2$ for $v\ge z$, and $zv-v^2/2$ for $0\le v<z$, the area of $t,w\ge0$ with $t+w\le z,w\le v$. The rectangles $[d-1,d+1)\times[j-1,j)$ tile the quadrant. In scaled coordinates each has area $2/b^2$, which accounts for two targets. The region $t+w\le(u/2-4/b)_+$ and $w\le(1-h-3/b)_+$ lies in qualifying rectangles up to zero-area boundaries, since the sample indices satisfy $d/b\le t+1/b,j/b\le w+1/b$. Both partial slopes of $G$ are at most $1/2$ here, so this erosion loses at most $7/(2b)$. Together with $b^2/g\ge(1-2/b)/(2U)$ and $G\le U^2/8$, the additional probability is at least $G(u/2,1-h)/(2U)-4/b$.

Write $S(u,h)=1-uh/U-G(u/2,1-h)/(2U)$. Before a regular event $(u,h(u))$, all $j<bu$ and $i<bh(u)$ precede it despite ties. Apply disjoint coverage at $((u-1/b)_+,(h-1/b)_+)$, vacuous if either axis erodes to zero, since then $u\le8/(7b)$ on the regular schedule. For terminal baby $i\le b$, use $(U,i/b)$: all giants and babies $0,\ldots,i-1$ precede it. Thus each event in the uninterrupted order is needed with probability at most $S+24/b$ by the $20/b$ coverage error and the two slope bounds of two.

Sum giants on the $1/b$ mesh in $u$, babies through $b$ on the mesh in $h$ with $u=U$ after $h(U)$. Composed slopes are below 4 and 6 by the forward and inverse slopes $7/8,5/3$. Full cells cost at most slope$/b$ each, plus two units for the giant zero endpoint and partial cell. Mesh error is below 12. Charge up to 12 extras in full, including giants past $\lfloor Ub\rfloor$ and baby $b+1$. The expected count is at most $b\int S(du+dh)+24(2b+12)/b+24<b\int S(du+dh)+256$.

For the first segment the integrand in $u$ is $(15/8)(1-15u^2/(16U))$. On $[8/11,U]$ it is $(8/5)(1+(4-16u-9u^2)/(25U))$. For the final segment from $h(U)$ to 1 it is $1+1/(4U)-1/4-(3/4+1/(2U))h+h^2/(4U)$ in $h$. Primitives are $(15/8)(u-5u^3/(16U))$, $(8/5)(u+(4u-8u^2-3u^3)/(25U))$ and $(3/4+1/(4U))h-(3/8+1/(4U))h^2+h^3/(12U)$. At the given limits $0,8/11,U$ and $h(U)=88/125,1$, the differences are $10205/9317$, $129888016/2183671875$, $1395011/39375000$. Their sum is $I=20620561/17325000$. The squared comparison
\[
 U(12987/10000)^2-I^2=166454182817/1200622500000000>0
\]
gives the expected primary count $(12987/10000)\sqrt{g/2}+256$ for each first-triple increment. Each increment remains uniform marginally after the anchor. The anchor uses the same midpoint indices with its own schedule.

### A local bound for anchor probabilities

Let $K=\sum_i(2v_i-1)r_i$ have mean $\mu_K$ and variance $s_K^2=(N_o+3)(g^2-1)/12$. Its centered summands are independent signed boxes. Thus $180<s_K/g<182$ and $(99/50)\sigma^+<s_K<2\sigma^+$. The searched anchor is $X=u^\top c_t-c_0=A_0-c_{c_t}+r_\diamond+\lceil K/2\rceil$. Given $r_\diamond$, both adjacent $K$ integers producing $X=x$ are within $2|x|+g+3$ of $\mu_K$ by the center formula.

Write $\phi_K$ for the characteristic function of $(K-\mu_K)/s_K$. Integrating each integer frequency over a full period gives
\[
 s_K\Pr(K=k)=\frac{1}{2\pi}\int_{-\pi s_K}^{\pi s_K}
 e^{-it(k-\mu_K)/s_K}\phi_K(t)\,dt .
\]
The normalized Gaussian density is the same integral over the real line with $e^{-t^2/2}$ in place of $\phi_K(t)$, by the Gaussian integral. Up to frequency 300 the same moment telescoping as above gives $|\phi_K(t)-e^{-t^2/2}|\le t^4 e^{-t^2/4}/(8(N_o+3))$, now with equal summand variances $1/(N_o+3)$. The integral of $t^4 e^{-t^2/4}$ on the positive axis is $12\sqrt\pi$ by integration by parts. For $300\le t\le1000$, put $u=t/(2s_K)$. Here $gu>4/5$ and $u<3/g$. The sine ratio has magnitude at most $99/100$: $|\sin(gu)/(gu)|<9/10$ by the decreasing sinc on $[4/5,\pi]$ and the bound $1/\pi$ thereafter, and $u/\sin u<11/10$ by Taylor's bound. For $1000\le t\le\pi s_K$, the ratio is at most $600/t$ by $\sin u\ge2u/\pi$ and $\pi s_K/g<600$.

There are $N_o+3$ factors of the sine ratio in $\phi_K$. Thus the absolute inversion error is at most
\[
 \frac1\pi\left(\frac{12\sqrt\pi}{8(N_o+3)}+
 700(99/100)^{N_o+3}+\frac{1000(3/5)^{N_o+3}}{N_o+2}+
 \frac{e^{-45000}}{300}\right)<1/10000 .
\]
Consequently each adjacent integer has mass at least $(199/500)(1-z^2/2)/s_K-1/(10000s_K)$ at standard displacement $z$, since $1/\sqrt{2\pi}>199/500$ and $e^{-z^2/2}\ge1-z^2/2$. Apply this conditionally and average over the diamond as below.

### One-phase concurrent traversal for the anchor

Put $A_*=131/100$, $a=\sqrt{A_*\sigma^+}$, and $b=\lceil a\rceil+1$. Use the same signed strides and baby indices $0,\ldots,b+1$ as for the increments. Retain the giant cells meeting $[-\lceil B/2\rceil,\lceil B/2\rceil]$, which contains the anchor by the deterministic sampler bound $(N_o+5)(g-1)/4+3/2$. The two lists fit the same uniqueness range as above. Write $r_s=43/40$, $U_s=1/r_s=40/43$, and $h(u)=\min(r_su,1)$ for $u\ge0$. Schedule baby $i$ at time $\min(i/b,1)/r_s$ and giant $j$ at time $j/b$, preferring babies on ties. Both extra baby indices are placed at $U_s$. Keep the giant table until the baby list ends, with both comparison types active before that point.

Count only primary insertions here. Fix the full scheduled prefix and outward tail with no stopping. Let $C_0(X)$ be the position by which both entries of the nearest ordinary cell match for target $X$ have been inserted. The actual primary traversal is a prefix of this list, and finishes by $C_0(X)$, because it verifies that match on arrival. A verified earlier match makes its prefix shorter. Comparisons and adaptive work are charged independently below.

For the selected ordinary center let \(I\) be the absolute residual, \(J\) the ordinal, \(x=\min(I/b,1)\), \(u=J/b\), \(v=\max(u,x/r_s)\), and \(H(x,u)=h(v)+v\). Both entries arrive by \(v\), giving \(C_0\le bH+18\) including floors and the extra babies. \(H\) is increasing and 2-Lipschitz in \(x\), with nonconstant slope \(1+1/r_s\). Condition on selector and ordinary draws: the independent diamond gives a uniform interval of \(g\) integers. In a full center cell the signed residual is uniform on \(-m,\ldots,m-1\) with \(m=b\) or \(b+1\). Its absolute value is dominated by \(mU+1\) for uniform \(U\in[0,1]\), since the discrete CDF at \(y\in[0,m)\) is \((2\lfloor y\rfloor+1)/(2m)\ge\max(0,(y-1)/m)\). Then \(x\) is dominated by \(\min(1,U+2/b)\); the full-cell conditional mean of this same \(C_0\) is at most \(bf(u)+22\), \(f(u)=\int_0^1 H(x,u)\,dx\).

At most four cells are incomplete, at zero or the uniform interval ends, with probability at most $4(2b+2)/g$. If the planned hit is at or before baby table fill, $C_0$ is at most $3b$ including endpoint indices (as $U_s<1$ and $b>2^{24}$). After fill the bound with $f(u)=1+u$ holds pointwise. The excess at the incomplete cells is therefore at most $24b(b+1)/g<3000$ since $a^2/g<121$, $b\le a+2$ and $g\ge2^{49}$.

For a complete cell define \(f(u)=\int_0^1 H(x,u)\,dx\). For \(u\le U_s\), split at \(x=r_su\). Below this split \(H=(1+r_s)u\); above it \(H=(1+1/r_s)x\). Hence
\[
 f(u)=(1+r_s)r_su^2+(1+1/r_s)(1-r_s^2u^2)/2
      =(1+1/r_s)/2+r_s(1+r_s)u^2/2.
\]
For \(u\ge U_s\), \(v=u\) for all \(x\) and \(f(u)=1+u\). Both pieces give \(1+1/r_s\) at the join. It is increasing and $(1+r_s)$-Lipschitz. The nearest-center bound $J\le |X|/b+2$ gives $bf(J/b)\le bf(|X|/a^2)+2(1+r_s)$ since $b\ge a$. The bound $f(u)\le2+u$ and $\mathbb E|X|\le\sigma^++3/2$ give $\mathbb E f(|X|/a^2)<3$. Replacing the exterior $b$ by $a$ costs at most six, and replacing $X$ by the centered sum $S$ costs less than one by $|X-S|\le3/2$ and the Lipschitz bound. All the additive allowances so far are below 4096.

Let \(Y=S/\sigma_S\). The preceding normal comparison bounds the normalized Fourier difference integral with weight \((2/\pi)t^{-2}\) by \(4/(720000\sqrt\pi)+2^{-40}+4/(\pi10^6)<1/150000\). The identity \((|x|-v)_+=(|x-v|+|x+v|)/2-v\) therefore bounds its expectation difference for \(Y\) and standard normal \(G\) by \(1/150000\), uniformly in \(v\). Since \(\sigma_S\le\sigma^+\), \(f(|S|/a^2)\le f(|Y|/A_*)\). Integrating the explicitly piecewise derivative of \(f\) gives
\[
 f(u)-f(0)=\int (u-v)_+\left[r_s(1+r_s){\bf 1}_{[0,U_s]}(v)\,dv-r_s\,\delta_{U_s}(dv)\right].
\]
The total variation is \(1+2r_s\); taking \(u=|Y|/A_*\) or \(|G|/A_*\) shows that the Gaussian replacement adds at most \((1+2r_s)/(150000 A_*)\).

Write \(\alpha=(1+1/r_s)/2\), \(\beta=r_s(1+r_s)/2\), and \(R=A_*U_s=262/215\). With \(F=\Pr(|G|\le R)\) and \(\varphi\) the normal density, its centered derivative \(\varphi'(x)=-x\varphi(x)\) gives the respective truncated moments \(F-2R\varphi(R)\) and \(2\varphi(R)\) by integration by parts. Applying the two pieces yields
\[
\begin{aligned}
\mathbb E f(|G|/A_*)&=\alpha F+\frac{\beta}{A_*^2}(F-2R\varphi(R))+(1-F)+\frac{2}{A_*}\varphi(R)\\
 &=1+\left(\frac{83}{86}-1+\frac{3569}{3200}\frac{10000}{17161}\right)F
      +\frac{1-r_s}{A_*}\varphi(R)\\
 &=1+\frac{3630743}{5903384}F-\frac{15}{262}\varphi(R).
\end{aligned}
\]
For \(y=R^2/2\), put \(T_{10}(y)=\sum_{i=0}^{10}(-y)^i/((2i+1)i!)\). The recursion \(z_{10}=1,\ z_j=1-y(2j+1)z_{j+1}/((j+1)(2j+3))\) has \(z_0=T_{10}\) by expansion. This is the polynomial checked in P1 with exact rational ratios. The signed even Taylor remainder, integrated from zero to \(R\), gives \(F\le 2R T_{10}(y)/\sqrt{2\pi}<777008/10^6\). P1 checks the lower bound \(189865/10^6<\varphi(R)\) and the two square-root bounds on \(A_*\). Using these inequalities, the coefficient of $\sqrt{\sigma^+}$ before additional giant matches is at most
\[
 U_*'=\frac{1144553}{10^6}
 \left(1+\frac{3630743}{5903384}\frac{777008}{10^6}
 -\frac{15}{262}\frac{189865}{10^6}+\frac{1+2r_s}{150000 A_*}\right)
 =\frac{2478078687408061533}{1475846000000000000}.
\]

Take $X=db-j$ or $X=-d(b+1)-j$ for odd $d>0$ and $j>0$, with positive and negative giant indices $(d+j,j)$ and $(j,d+j)$, respectively. Put $v=(d+j)/b$, $w=j/b$, $A'=83/43$, $C'=83/20$ and $F_*=(A'-C'v-A'w)_+$. For $v<20/43+2/b$, $w<1/3$, the saving from $C_0$ is at least $(bF_*-9)_+$. If $bF_*>9$, then $2v<U_s-4/b$. Both giant ordinals are at most $2(d+j)+1$ and precede table fill. Their centers are retained since the first $b+1$ ordinals have magnitude below $3b^2<B/2$. Their midpoint is $X$. Through the later giant the two floor counts give at most $bC'v+6$ insertions, so traversal stops by then. The ordinary hit waits for a baby of index at least $b-j$. Adjacent same-sign centers around $db$ or $-d(b+1)$ are spaced by $2b$ or $2(b+1)$, and opposite-sign centers are no closer. Baby $b-j$ arrives at $(1-w)/r_s<U_s$, through at least $bA'(1-w)-3$ insertions with babies first at ties. Thus both counts use the order defining $C_0$. The targets are distinct, since $0<j<b/3$ and consecutive odd $d$ shift the midpoints by at least $2b$ within each sign.

For those target integers $|X|\le db+b$, the local bound on the adjacent $K$ values gives standard displacement at most $(4/3)(d/b)+1/100$. This uses $s_K>(99/50)\sigma^+$, $b^2<(1311/1000)\sigma^+$, and $2b+g+3<\sigma^+/60$, all valid at the checked $N$ and $g\ge2^{49}$ (in particular $\sigma^+/g>90$). Therefore each signed target has mass at least $\ell(d/b)/\sigma^+$ after averaging over the diamond, with
\[
 \ell(t)=\frac{199}{500}\left(1-\frac12((4/3)t+1/100)^2\right)-\frac1{10000}.
\]
On $0\le t\le20/43+2/b$ one has $(4/3)t+1/100<16/25$ since $b>2^{24}$. The expression for $\ell$ is therefore positive and below $2/5$, and its derivative has absolute value below $(2/5)(4/3)(16/25)<1/2$.

Use the area-two rectangles $[d-1,d+1)\times[j-1,j)$ indexed by positive odd $d$ and positive $j$. They partition the nonnegative quadrant. At $(x,y)$ in one of them write $v=(x+y)/b$, $w=y/b$. The discrete saving lower bound is at least $(bF_*(v,w)-20)_+$, since $2C'+A'+9<20$. The density factor is at least $\ell(v-w)-1/(2b)$. A rectangle meeting the positive support has $j<(20/63)b+1<b/3$ and $d+j<(20/43)b+2$, so the distinctness and bounded-center statements apply to its indexed samples. Multiplying the lower bounds gives at least $bF_*(v,w)\ell(v-w)-10$, from $F_*<2$ and $20\ell+F_*/2<10$, also when the lower bound is zero. The two signs cancel the area-two factor. With $dx\,dy=b^2dv\,dw$ and support area below $1/2$, the expected saving is at least $b^3(I_\ell-5/b)/\sigma^+$, where
\[
 I_\ell=\int_0^{20/43}\int_0^{\min(v,(A'-C'v)/A')}(A'-C'v-A'w)\ell(v-w)\,dw\,dv .
\]
Substitute $u=v-w$ on the saving triangle, with Jacobian one. The positive range in $w$ is $[0,(A'-C'u)/(A'+C')]$ and $0\le u\le L=A'/C'=20/43$. Integrating the saving first in $w$ gives
\[
 I_\ell=\int_0^L\frac{(A'-C'u)^2\ell(u)}{2(A'+C')}\,du
 = \frac{A'^2}{A'+C'}\sum_{i=0}^2\frac{c_i L^{i+1}}{(i+1)(i+2)(i+3)}
 =\frac{5381300305603}{290769025050000},
\]
Here $(c_0,c_1,c_2)=(3978801/10000000,-199/37500,-398/1125)$ are the coefficients of $\ell$. Expanding $(1-u/L)^2$ gives $L^{i+1}(1/(i+1)-2/(i+2)+1/(i+3))$. Including the prefactor and the $c_i$, the three signed numerators over $290769025050000$ are $5495531877603$, $-8522772000$, and $-105708800000$.
Since $b\ge a>2^{24}$ and $\sqrt{A_*}>1144552/10^6$ by squaring, the saving coefficient on $\sqrt{\sigma^+}$ is at least $A_* (1144552/10^6)(I_\ell-5/2^{24})$. The exact slack using that saving lower bound is
\[
 \frac{33027}{20000}-U_*'+\frac{131}{100}\frac{1144552}{10^6}
                         \left(I_\ell-\frac{5}{2^{24}}\right)
 =\frac{534519299391863774333696557}{65403450017487912960000000000000}>0.
\]
Over the displayed denominator the signed numerators are $108003987186378665066496000000000$, $-109818297824634281939926034350080$, and $1814845157555008737204368046637$. Thus this schedule gives at most $(33027/20000)\sqrt{\sigma^+}+4096$ expected primary anchor candidates.

### Six-product candidate streams

This is the fixed Sec. 5.2 native candidate operation, including its 64-bit names. For each stream store its start $X_0$, stride $Z$, index and twelve scalar states. Choose a uniform linear form $L$ on the six shared native coordinates, independent of the ciphertext and common to compared streams. At $X_i=X_0Z^i$ use $u_i=L((X_i+X_i^{-1})/2)$. The summand is the shared subfield part by the native inverse identity, and it determines the sign class by $T^2-2((X_i+X_i^{-1})/2)T+1$. The table fingerprint is the low 64 bits of the canonical representative of $u_i$. The polynomial $C(T)=\prod_{a=0}^{11}(T-Z^{p^a})=\sum c_iT^i$ has base-field coefficients by Frobenius invariance. Its reciprocal pairs give $c_0=c_{12}=1$ and $c_i=c_{12-i}$. Both $Z$ and $Z^{-1}$ are roots, so both exponential sequences, their sum and its scalar projection satisfy $C$. Update each scalar state with six products and eleven additions
\[
u_{j+12}=-u_j-c_6u_{j+6}-\sum_{i=1}^5 c_i(u_{j+i}+u_{j+12-i}).
\]
Use the same low-bit map after each update. Save each window independently when interleaving and charge six for each initial output too.

For all three searches exclude equal-center giant pairs. Replay each eligible equal-fingerprint pair once, checking the full element and required sign. Stop at the first exact valid hit. The opposite centers are distinct and their midpoint integral, with no wrap since $4B+4<q$. For fixed ciphertext and witness the true bounded integers determine all progressions. Their prefixes through the planned ordinary hits are independent of the projection, and other stopping tests can only shorten them. There are no comparisons across logs. Distinct centers cannot give the same signed element. A same-class eligible match yields the bounded log: its signed offset or midpoint differs from the true integer by less than $q$, and the exact relation makes the difference a multiple of $q$. Thus each false replay compares distinct sign classes.

Let $u,v\in[0,p-1]$ be the canonical representatives of the two projections. Equal low bits imply $u-v=2^{64}j$ as integers, with $|j|\le\lfloor(p-1)/2^{64}\rfloor$. Reduction modulo $p$ sends that integer to the field difference. These $2\lfloor(p-1)/2^{64}\rfloor+1$ integers give distinct residues: two differ by a multiple of $2^{64}$ and have span below $2p$, while a nonzero multiple of $p$ in that range is $\pm p$, odd. Even without injectivity, this cardinality upper-bounds the number of admissible residues. Conditional on the two distinct fixed sign classes, their shared parts differ in a nonzero six-dimensional vector. A uniform linear form on this vector gives an exactly uniform field element by fixing five coefficients and solving for the sixth. The actual canonical collision is contained in the residue event above, so its probability is at most $(2\lfloor(p-1)/2^{64}\rfloor+1)/p\le2^{-63}+1/p$.

Let $C_a,C_1,C_2$ be the planned prefix lengths. At the anchor's ordinary hit there are at most $b+3$ babies and at most $Ub+5+|X|/b$ giants by the ordinal bound, with $U=40/43$. Hence
\[
\|C_a\|_2\le (1+U)b+8+(\sigma^++3/2)/b<2^{30}.
\]
For the last inequality, $a<11\cdot2^{25}$ by $A_*=131/100$, $\sigma^+/g<91$ and $g<2^{50}$, while $b\in[a,a+2]$ gives the upper bound $(27/10)11\cdot2^{25}+13<2^{30}$. For a first-triple increment $b<2^{25}$ from $g<2^{50}$ and $U=21/25$, so the terminal prefix is at most $(1+21/25)b+13<2^{26}$. For a later increment the fixed width is at least $\sqrt{g/3}$ and below $3\cdot2^{23}+3$ by the bounds on $M_\Delta$. The planned length is at most $b+2\sqrt g+14<2^{27}$. Sum at most $C_i^2/2$ comparisons per log. The expected number of false replays is thus at most $(2^{60}+2\cdot2^{54})(2^{-64}+1/(2p))<1/15$, using $p>2^{253}$. Each replay has indices below $2B+3<2^{72}$ and takes at most 300 full products, so the false-replay expectation is below 20480 base-field products.

Replay represents each stream element as $X_0Z^i$ with nonnegative stored $i<2^{72}$ and a stored direction-specific $Z$. For both powers use binary doubling and addition, at most 288 native target multiplications. Multiply the two results by their respective starts. Each of these 290 multiplications is covered by 1024 base-field products in C7. For inverse comparison, apply the fixed $p^6$ matrix to one native target element, at most $12^2=144$ further base-field products; direct comparison needs no map. Both exact tests compare all canonical coordinates and take no multiplications for equality. A false pair thus uses at most $290\cdot1024+144=297104<300\cdot1024$ base-field products.

After the exact relation form the integer $c\pm i$ or $(c+c')/2$; both giant centers are even. In the midpoint case $2Q=(c+c')P$, and cancelling two in the odd-prime-order group gives the exact representative. Range comparisons take no field products. At a terminal candidate also compute the scalar power at the resulting integer's magnitude, using at most 144 ordinary native target multiplications, and apply the $p^6$ matrix when the integer is negative. Compare with the stored exact target. Thus one terminal replay costs at most $297104+144\cdot1024+144=444704<450\cdot1024$ base-field products. This succeeds by the direct sign relation and happens at most once per log.

Each abstract append uses add and name on its valid result. Names and labels recover the sign. Twelve translations and strides need at most 24 calls, and nine starts plus six verification and six initial adaptive calls fit the 1000-call reserve. Use $\mathsf{smul}(T,-1,a)$ for the inverse in the adaptive action, called every $10^7$ primary entries at cost at most two calls. The abstract work is at most $2C+2C/10^7+1000$ for $C$ primary entries, with the same expected and pointwise argument and separate rare branch. Concrete BN254 realizes those comparisons with the fixed six-product recurrence and separately charged replay.

### Adaptive pointwise traversal

For $Q=xP$ cache $-P$ by the fixed $p^6$ map, once per log. At stage $j$ with $w=2^j$, use one action to set $w$, open a fresh generation, and initialize the baby to the identity and its index to zero. Record $w$ full keys and advance $w-1$ times by $P$. Use three register-copy actions and $3j$ doublings to obtain $wP,w^2P,-wP$. Form $Y=Q+w^2P$ and initialize $r$ in one action. Perform $2w+1$ full-key lookups at $r=0,\ldots,2w$ and $2w$ advances by $-wP$. On equality test $x=rw+i-w^2\in[-B,B]$ in the lookup, with uniqueness by $2B+1<q$. On exit use at most two actions to invalidate and advance the stage, or store the result and move to the next log. Register and trie actions take no products; forming $Y$, each doubling and each advance takes one. All actions retain their state across suspension.

This totals $6w+3j+7\le8w+3j+8$. Quotient and remainder hit every $|x|\le w^2$. Since $3j+8\le8\cdot2^j$, the sum through that stage is below $32w\le64\sqrt{|x|+1}$. Across all three logs give one initial slot and one per $10^7$ candidates or comparison attempts; terminate earlier at a verified primary hit. Therefore $T$ adaptive actions need at most $10^7(T+1)$ primary units. Translations, signed in-line powers and recombination preserve the pointwise bound.

**Auxiliary costs.** One charged unit always denotes 1024 base-field products. Each full native target multiplication fits one such unit by C7. A fixed Frobenius map independently costs at most 144 base-field products and also fits one charged unit whenever the ledger rounds it up. Up to nine initializations use this uniform tariff.

Initialize each progression with eleven products to reach $X_{11}$ and project the twelve shared parts in at most 144 base-field products. Build $C$ by successive monic linear factors in $1+\cdots+12=78$ products. The inverse of the stride, the twelve seed inverses and the eleven stride conjugations are 24 fixed Frobenius maps, each costing at most 144 products. Charge one full product per map and one for the twelve projections together. Initialization uses $11+78+24+1=114$ of 200 units.

The three center translations, two in-line anchor translations, final subtraction by the raw log, and up to six stride multiples have magnitude below $2^{72}$: the center and raw-log bounds are $2^{71}$ from $g<2^{50}$ and $N_o+3<2^{19}$, the recovered components are bounded by $B<2^{70}$, and the stride magnitudes are below $2^{71}$. Charge each of these twelve multiples 144 full products. A genuine replay uses indices at most $2B+3<2^{72}$, so its two multiples, two start products and sign map fit 300 before the terminal group validation. There are at most three genuine replays, each charged up to 450. The only full-width multiple is the normalization at 508 products. Charge 1100 whole products for signed pairing accumulations and 400 for other fixed preparation. The sum is
\[
1024(9\cdot200+12\cdot144+3\cdot450+508+1100+400)=7051264.
\]
Allow $10^6$ products for fixed maps. Outside charged progressions and replays, allow $1100+28+2+13+12+3+2<1300$ maps at 144 products each for pairing outputs, finalized sums, endpoints, signed powers, shifts and differences, cached inverses, and fallback. If $C$ names and $F$ replays occur, at most $1+\lfloor(C+F)/10^7\rfloor$ adaptive slots are used. Charge 2048 products per slot. The 10000 allowance covers the initial 2048; setup and transitions are scheduled. Since $\mathbb EF\le3+1/15$, the replay-linear extra costs less than one. The name-linear overhead is below $1/25000$ of tariff six, since $2048/(6\cdot10^7)<1/25000$. The rare branch contributes below one by $(135/q^2)(16\sqrt q+600)\cdot1024<1$ and false replays contribute below 20480. The additive primary counts total at most $4609=4096+2\cdot256+1$. Charge less than one each for rare traversal, its scalar denominator and adaptive replay extras. The fixed bound is $7051264+10^6+10000+20480+3=8081747$. The reserve has remaining slack $6(1352000-(25001/25000)4609)-8081747=32473673/12500>0$. In particular, put $A=(33027/20000)\sqrt{\sigma^+}+(12987/5000)\sqrt{g/2}$. The anchor, two increments and the rare ordinary traversal give $\mathbb EC\le A+4609$. The complete expected product count is at most
\[
 6(25001/25000)\mathbb EC+8081747
 \le 6((25001/25000)A+1352000)
 \le 6(37/20)\sqrt{\mathrm{search\_spread}}.
\]
The leading bound includes the adaptive slots and all replays. The last uses the squared term in the declared maximum.

## Amendment n

Use $n=kd_R+{\rm form\_pad}=4392$, $kd_R=19\cdot231=4389$ and form padding three. The coefficients of $T^0,T^1,T^2$ are $v_0,(H^{(1)})^\top v,(H^{(2)})^\top v$. Let $M_0$ be the independent seeded column zero and let $A$ contain columns $1,\ldots,\ell$. Write $\hat v$ for the packed ordinary, padding and tag coordinates excluding $v_0$. Put the row-major integral-basis coefficients of $M_0v_0+A\hat v$ in positions 3 through 4391. The kernel is precisely $v_0=0$, both public form values zero, and $A\hat v=0$. On honest variants, the independent column zero supplies the uniform matrix slots and I5 makes the public form slots zero. The constant is one and the two public-form slots are zero. The field and correctness arguments apply to this affine subspace.

## Amendment msis_bound

Set ${\rm msis\_bound}={\rm beta\_sis}=B_E$. An infinity-short multiple of $v\ne0$ is an integer $x\equiv a v\bmod q$, $a\ne0$, with $0<\|x\|_\infty\leβ$. For the amended Euclidean problem, a short multiple instead means such a congruence with $0<\|x\|_2\le B_E$. Preserve the original infinity theorem as a separate assertion.

A raw-heavy stack at \(\theta=1/(2g)\) has rank at most one by the pivot bound. Any form-kernel row in it has zero homogeneous coordinate and mass above \(\theta\). For each pair of its nonzero coordinates, some fiber contains more than \(g/2\) points because convolution cannot raise a maximum atom. Determinants of displacements vanish modulo \(q\) and have magnitude below \(2g^2<q\). Thus the points lie on an integer line. Its primitive step also gives the modular ratio, as its gcd is nonzero modulo \(q\). Both step components are nonzero and must have unit magnitude: even \(g\) gives \(g/2+1\) points, so a step of magnitude two exceeds the coordinate span \(g-1\). Hence the primitive representative has entries \(0,\pm1\), also for a singleton.

Eight unit entries have normalized atom at most \(F_8+7/g<1/2\): reflect signs and condition on seven entries, then jitter these seven independently over intervals of length one. This turns them into continuous uniforms on intervals of length \(g\), expanding the pivot hit interval by at most seven. The extra probability is at most \(7/g\) by one uniform density, and the central length-\(g\) probability is \(F_8=(4^7-8\cdot3^7+28\cdot2^7-56)/7!=151/315\) by differentiating the unit-cube simplex volume via inclusion-exclusion. The estimate uses \(g\ge2^{49}\) and \(N_*g<q\). Adding coordinates cannot increase the atom. Thus the representative's Euclidean norm is at most \(\sqrt7<3\le B_E\), with infinity norm one. This proves raw shortness for arbitrary stacks. Packing every eligible short multiple follows separately from n and msis_norm.

For a stack arising in a good formal identity, C7 supplies orthogonality to all six masks. The following charged-cutoff analysis proves its rank and Euclidean kernel claims at \(\theta_c\), which can be below the raw cutoff. It also gives the actual polynomial-time lift.

### Joint fibers

Amendment I6 lifts box-coordinate rows into a regular saturated normal of rank at most four and mass at least $μ$. Every orthogonal stack with mass above \(\theta_c\) has rank at most three by I5.

### Mass times Euclidean covolume

For a rank-$d$ lattice $Λ$ with integer basis $B$, write $c(Λ)=\sqrt{\det(B^\top B)}$ for its covolume in its real span. We will prove that each rank-three output of regularization of maximum fiber mass $m\geμ$ satisfies $m c(Λ)\le67/g^3$. Every regular rank-two output of the regularization procedure of I3 satisfies $m c(Λ)\le C_2/g^2$, provided its input has the required density and its output density is at least $μ$. Use I3 at every joint-fiber extension. Use the certified densest rank-three fiber.

Choose a largest minor of $B$ on $J$ and order these rows first. Set $h=|\det B_J|$ and $P=BB_J^{-1}$, so each entry of $P$ has absolute value at most one. For a prefix length $j\ge d$, write $G_j=P_{[j]}^\top P_{[j]}\succeq I_d$. The inequality follows because the rows on $J$ are unit axes. Let $Λ_j$ be the saturation of the prefix and $h_j$ its height. Its covolume is $h_j\sqrt{\det G_j}$. Indeed $B_{[j]}=YC$ with $Y$ a basis of $Λ_j$, and $|\det C|=h/h_j$ by the prefix proof of I3. Gram determinants then give the formula. The prefix image $B_{[j]}^\top\mathbb Z^j$ has index $h/h_j$ in $\mathbb Z^d$ by the same proof.

Fix the target of a densest fiber of $B^\top r$. Let $s_i$ be the successive index multipliers after the prefix $j$, so $\prod_i s_i=h/h_j$, including factors one. The prefix before step $i$ has image $G^{\rm int}_{i-1}=B_{[i-1]}^\top\mathbb Z^{i-1}$, and $s_i$ is the order of the next row in the quotient by this image. Call a suffix integer tuple feasible if its projection subtracted from the target leaves a point in the prefix image and in the prefix region described below. If $j=d$, use the exact pivot box of side $g-1$, with $G_j=I_d$ and no trimming. If $j>d$, discard at most $e$ absolute probability using the prefix trimming event of I3. The normalized prefix value lies within $R_{\rm tr} g/\sqrt{12}$ of its mean in the norm $\|G_j^{-1/2}\cdot\|_2$, by changing from the saturated prefix basis to the normalized row matrix $P_{[j]}$. Write $e'=0$ in the first case and $e'=e$ in the second. For each feasible suffix, the conditional probability of the remaining required prefix value is at most $m_j$. All suffix points in the original box have the same probability. Thus if there are $M$ feasible suffix tuples, $m-e'\le m_j M/g^{N_*-j}$.

For each feasible suffix tuple $y$, attach the axis-aligned rectangle centered at $y$ with widths $ℓ_i$ satisfying $1\leℓ_i\le s_i$. The interiors of these rectangles are disjoint. Indeed if two different feasible tuples have last differing index $k$, subtract their two congruences modulo the prefix image and then cancel all terms at indices below $k$ in the larger image $G^{\rm int}_{k-1}$. Their coordinate difference at $k$ is a nonzero multiple of $s_k$. The two intervals at that coordinate have disjoint interiors. Every rectangle has volume $\prod_iℓ_i$. It lies within the product of the enlarged suffix intervals of widths $w_i=g-1+ℓ_i$. The disjointness argument works with width equal to $s_i$; shared boundaries have zero Lebesgue measure.

Write $S_ℓ=\sum_{i:s_i>1}ℓ_i$. Rows of $P$ have entries bounded by one, and their length in the normalized prefix metric is at most $\sqrt d$, because $G_j\succeq I_d$. From a rectangle center to any point in it, the change of the matched prefix value is therefore at most $(S_ℓ+N_*)/2$ in each pivot coordinate if $j=d$, and at most $\sqrt d(S_ℓ+N_*)/2$ in the metric norm otherwise. Here each step of order one uses width one. All attached rectangles thus map under the suffix projection into a fixed translate of $G_j^{1/2}[-w/2,w/2]^d$, where
\[
 w=\begin{cases}
 g+S_ℓ+N_*,&j=d,\\
 2R_{\rm tr}g/\sqrt{12}+\sqrt d(S_ℓ+N_*),&j>d.
 \end{cases}
\]
The metric ball and its enlargement fit the displayed cube in the second case. In both cases $w\ge g$.

We use the following density inequality. If $A$ has row rank $d$ and $X$ has independent side-one uniform coordinates, then $AX$ has density at most $2^{d/2}/\sqrt{\det(AA^\top)}$. It suffices to prove it for $AA^\top=I_d$ by applying the invertible whitening map. Write the columns of this normalized $A$ as $\sqrt{c_i}u_i$, with $u_i$ unit, $0<c_i\le1$, and discard zero columns. Then $\sum_i c_i u_i u_i^\top=I_d$.

If some $c_i>1/2$, project orthogonally off $u_i$. The other projected columns still sum to the identity as outer products on the orthogonal space. Condition on all other input coordinates and integrate the uniform $i$-th input along $u_i$. Its density there is at most $1/\sqrt{c_i}<\sqrt2$: for a test set, the conditional probability is bounded by this constant times the length of its section at the projected point. Fubini and the lower-dimensional density bound prove the claim in this case by induction, with counting mass one in dimension zero.

If all $c_i\le1/2$, the characteristic function at frequency $2z$ is $\prod_i {\rm sinc}(\sqrt{c_i}u_i^\top z)$ up to phase, where ${\rm sinc}(x)=\sin(x)/x$ with value one at zero. For any nonnegative integrable continuous functions $f_i$, the tight-frame inequality is
\[
 \int_{\mathbb R^d}\prod_i f_i(u_i^\top z)^{c_i} dz
 \ \le\ \prod_i(\int_{\mathbb R} f_i)^{c_i}.
\]
To prove it first take nonzero compactly supported $f_i$, smooth by the one-dimensional heat kernel $f_i(t,s)$, and put $F(t,z)=\prod_i f_i(t,u_i^\top z)^{c_i}$. With $v_i=\partial_s\log f_i(t,u_i^\top z)$, the heat equation and chain rule give
\[
 \partial_t F-Δ F
   =F(\sum_i c_i v_i^2-\left\|\sum_i c_i v_i u_i\right\|_2^2)\ge0,
\]
because the matrix with columns $\sqrt{c_i}u_i$ has orthonormal rows. On compact positive time intervals the kernel and its derivatives have Gaussian decay times a polynomial: its first logarithmic derivative is $(-s+\mathbb E U)/(2t)$, the second is $-1/(2t)+{\rm Var}(U)/(4t^2)$, with the source $U$ supported where $f_i$ is supported. The tight-frame identity gives the Gaussian decay in $z$, so the integral of the Laplacian vanishes and the integral of $F$ is nondecreasing. Fatou as $t\downarrow0$ bounds the left side. As $t\to\infty$, rescale $z=\sqrt t z'$; the product and Jacobian give the standard Gaussian heat kernel on $\mathbb R^d$ times the right side. The limit is dominated by a constant times $\exp(-\|z'\|_2^2/8)$, using bounded source support and $(v-w)^2\ge v^2/2-w^2$. Continuous cutoffs increasing to one and monotone convergence give the asserted inequality for the unbounded supports.

We need the univariate bound $I(p)=π^{-1}\int_{\mathbb R}|{\rm sinc}(x)|^pdx\le\sqrt{2/p}$ for $p\ge2$. Let $U$ be the uniform density on $[-1/2,1/2]$. Fourier inversion at zero, with frequency $2x$, gives $I(2)=1$, $I(4)=2/3$, and $π^{-1}\int{\rm sinc}(x)^3dx=3/4$. Indeed, $U*U$ is the tent $(1-|t|)_+$; convolving it with $U$ at zero gives $3/4$, and convolving it with itself at zero gives $2/3$. All these Fourier integrals converge absolutely, and inversion follows by first adding Gaussian smoothing and taking its variance to zero, using continuity of the convolutions.

To bound the absolute cubic integral, write $S_-=(2/π)\int_{\{x>0:\sin x<0\}}|\sin x/x|^3dx$. Then $I(3)=3/4+2S_-$. For the first negative interval $[π,2π]$, split it into four equal parts. The integrals of $|\sin x|^3$ on them are $A,B,B,A$, where $A=2/3-5\sqrt2/12<78/1000$ and $B=5\sqrt2/12<590/1000$, from the antiderivative $-\cos x+\cos^3x/3$ on $[0,π]$. Use the left endpoint to bound $x^{-3}$ on each part. On later negative intervals the integrals of $|\sin x|^3$ are $4/3$, and their left endpoints are $(2j+1)π$ for $j\ge1$. The decreasing reciprocal cubes sum to at most $1/27+\int_1^\infty(2t+1)^{-3}dt=1/27+1/36$. It follows that
\[
 S_-\le\frac{2}{π^4}\left\{\frac{78}{1000}(1+(4/7)^3)
           +\frac{590}{1000}((4/5)^3+(2/3)^3)
           +\frac43(1/27+1/36)\right\}.
\]
Substituting $π>314159/100000$ gives $I(3)<777/1000<\exp(-1/4)$; the latter inequality follows from the alternating cubic lower bound. Hölder interpolation gives $I(p)\le\exp(-(p-2)/4)$ for $2\le p\le3$, and $\log(p/2)\le(p-2)/2$ proves $I(p)\le\sqrt{2/p}$ there. Between three and four the scaled endpoint values $I(p)\sqrt p$ are below $34/25$. The concavity gap of $\log p$ above its endpoint chord is at most $1/72$, by the second derivative bound $1/9$ on this unit interval. Hölder thus gives $I(p)\sqrt p\le(34/25)\exp(1/144)<7/5<\sqrt2$.

For $0<x<π$, the difference $(1-x^2/3)\sin x-x\cos x$ has derivative $(x/3)(\sin x-x\cos x)\ge0$, since the parentheses have derivative $x\sin x\ge0$. Integrating $\cot x-1/x\le -x/3$ yields ${\rm sinc}(x)\le\exp(-x^2/6)$. For $x\geπ$, write $\sin^2x=(1-\cos 2x)/2$ and integrate the cosine term by parts to get $\int_π^\infty\sin^2x/x^2 dx\le1/(2π)+1/(4π^2)$. Thus for $p\ge4$,
\[
 I(p)\sqrt p\le\sqrt{6/π}
       +\frac{2\sqrt p}{π}π^{2-p}(\frac1{2π}+\frac1{4π^2})<\sqrt2 .
\]
The tail factor decreases on this interval, and at four the upper bound is below $1407/1000$ by $π>314159/100000$. This completes the bound on all $p\ge2$.

Apply the tight-frame inequality with $f_i(s)=|{\rm sinc}(\sqrt{c_i}s)|^{1/c_i}$. Each integral is at most $π\sqrt2$ by the preceding estimate after rescaling. Fourier inversion with frequency $2z$ bounds the density by $π^{-d}(π\sqrt2)^{\sum_i c_i}=2^{d/2}$. Equivalently, this inversion bound first holds after convolution with a small centered Gaussian by its Fourier integral, and the uniform bound on the smoothed laws passes to the limiting law when integrated against continuous compactly supported tests. The same Gaussian limit justifies the interval convolution inversion at $p=2$, since its transform is integrable and the convolution is continuous. This proves the density inequality, including its determinant factor before normalization.

Take the independent uniform law on the enlarged suffix intervals of widths $w_i$. The union of attached rectangles has volume $M\prod_iℓ_i$, so its probability under this law is $M\prod_iℓ_i/\prod_iw_i$. It is bounded by the probability of the enlarged prefix cube for the projected suffix. As before that probability is the convolution density with the independent uniform on a centered cube of shape $G_j^{1/2}[-w/2,w/2]^d$, multiplied by $w^d\sqrt{\det G_j}$. For a pointwise bound at the translated center, enlarge the cube by an arbitrarily small positive width and move to a nearby center in the full-measure set satisfying the density bound. Then pass to the original width, as the original translated cube is contained in each of these enlarged cubes. The augmented Gram matrix dominates $g^2G_{\rm full}$ since $w_i\ge g$ and $w\ge g$. Thus the cube probability is at most
\[
 2^{d/2}(w/g)^d\sqrt{\det G_j/\det G_{\rm full}} .
\]
Multiplying by the conditional prefix bound and the final covolume gives
\[
 (m-e')c(Λ)
 \ \le\
 2^{d/2}(w/g)^d m_j c(Λ_j)
 \prod_i(w_i/g)\prod_i(s_i/ℓ_i).
\]
All the products are over suffix coordinates. Choosing full widths $ℓ_i=s_i$ incurs no final ratio and satisfies $\prod_i(w_i/g)\le\prod_{s_i>1}(1+s_i/g)$.

For a rank-three regularization output put $j=d=3$. If all suffix orders are below $g$, use $h<5.33g$ from the height proof. At most one order exceeds $\sqrt{5.33g}$. Put $u=\sqrt{5.33g}$. After removing a largest order, every remaining order is at most $u$ and their product is below $u^2$. There are at most 52 nonunit orders since $h<5.33g<2^{53}$. For each remaining $s>1$, $(s-1)/\log s$ increases since its derivative has numerator $\log s-1+1/s=\int_1^s(x-1)/x^2\,dx>0$. Thus $\sum(s-1)\le(u-1)\sum\log s/\log u\le2(u-1)$, including the empty list. Their sum is at most $52+2u$. Dividing by $g$ gives at most $52/2^{49}+2\sqrt{5.33/2^{49}}<2/10^7$ by squaring. Cap the large width at $g/3$ and keep all others. The inverse width ratio is at most three, the interval product at most $(4/3)(5000000/4999999)$, and the pivot side ratio at most $4/3+3/10^7$. Since $m_3c(Λ_3)=g^{-3}$, use $2^{3/2}<99/35$ because $99^2-8\cdot35^2=1$. The difference $27-(99/35)3(4/3)(5000000/4999999)(4/3+3/10^7)^3=678483292841868570283/3749999250000000000000>0$ gives $mc(Λ)g^3<27$.

Use the returned lattice's own largest pivot \(B_J\) and \(P=B B_J^{-1}\). Saturation makes the Smith factors of \(B\) one, so its rows span \(\mathbb Z^3\). The normalized rows modulo \(\mathbb Z^3\) thus generate a group \(G\) of order \(h=|\det B_J|\). The large-order height case supplies \(p=P_y^\top\) of order \(s\ge g\) with \(h=cs\), \(c=1,2\).

In the returned lattice's own maximum fiber, let $\mathcal T$ contain the tuples of the $r$ nonpivot coordinates other than $y$. Each tuple fixes $y\bmod s$, unique in its length-$g$ interval, and then fixes the three pivots, so $m=|\mathcal T|/g^{r+4}$. Translate the box to $[0,g-1]^r$. For $c=1$ attach unit cells. For $c=2$ some remaining row $j$ is nonzero in $G/\langle p\rangle$ because the rows generate $G$. Fixing all other coordinates forces $x_j\bmod2$. Attach $[2\lfloor x_j/2\rfloor,2\lfloor x_j/2\rfloor+2)$ on coordinate $j$, unit cells on the others. Distinct tuples yield disjoint boxes by the forced parity or a differing ordinary coordinate. The boxes are inside $[0,g)^r$ since $g$ is even, with total volume $c|\mathcal T|$.

The projected sum of each eligible tuple is in the fiber's translate of the pivot cube plus the $y$-segment along $p$. Each attached box point shifts that sum by at most $r+1\le N_*$ on any axis since $|P_{ij}|\le1$. Enlarge the cube by $N_*$ on each side and the segment to length $w=g+2N_*$ containing the original one. Its probability $P_*$ under independent continuous uniforms on $[0,g)^r$ therefore satisfies $P_*\ge c|\mathcal T|/g^r=cg^4m>0$. The following bounds apply to this single translated zonotope.

Write $G_0=I+pp^\top$, $u=1+\|p\|^2\le4$, and
\[
 M=(g/w)^2G_0^{-1/2}\Big(\sum_{i\ne y,\ i\notin J}P_i^\top P_i\Big)G_0^{-1/2}.
\]
Under $G_0^{-1/2}/w$ the zonotope becomes the unit four-cube image under $G_0^{-1/2}[I,p]$, whose rows are orthonormal. Its volume is $(1+\sum |p_i|)/\sqrt u\le2$: extrusion by $p$ adds $\sum|p_i|$ to the original unit cube volume before the map, by projecting its entrance faces. Its width in each line is at most two by Cauchy–Schwarz.

Write $t=P_*^2$ and let $\lambda_1\ge\lambda_2\ge\lambda_3\ge0$ be the eigenvalues of $M$. The volume bound and the three-dimensional cube density inequality for the smoothed suffix give $t\lambda_1\lambda_2\lambda_3\le32$ (trivial in the singular case). The width of the projected zonotope on the top eigenline is at most two. Convolving there with a uniform of width two and applying the same density inequality gives $t(\lambda_1+4)\le8$. The captured probability satisfies $P_*\ge cg^4m\ge\rho_0$. Thus $t\ge\tau=1553/10000$ by $(3941/10000)^2>\tau$.

To enclose the whole zonotope in a rectangular box, use its four-coordinate representation in the complement of $n_0=(-p,1)$. Partition the four coordinates into two pairs, and take one supported unit vector in each pair orthogonal to that pair's part of $n_0$. They are orthogonal. Extend them to an orthonormal basis of the complement. The first two axes have width at most $\sqrt2$ and the last at most two by Cauchy--Schwarz. Enlarge to exactly these widths, with squared-width matrix $C=2I+2vv^\top$ for its last unit axis $v$. Its determinant is sixteen. Adding independent uniform variables over this box gives density at its center at least $P_*/4$. The cube density bound hence gives $t\det(M+C)\le8\cdot16=128$. By the rank-one determinant identity,
\[
 \det(M+C)=\det(M+2I)(1+2v^\top(M+2I)^{-1}v)
 \ge(\lambda_1+4)(\lambda_2+2)(\lambda_3+2).
\]

Put $A=t(\lambda_1+4)$, $R=\lambda_2\lambda_3$, and $Z=(\lambda_2+2)(\lambda_3+2)$. Then $4\tau\le A\le\min(8,128/Z)$, $Z<207$, and $Z\ge(\sqrt R+2)^2$. Also $(A-4t)R\le32$. Since $u\le4$ and $(1+\lambda_2)(1+\lambda_3)=(R+Z-2)/2$, the desired quantity is bounded by $2(R+Z-2)(A-3t)$. If $Z\le16$, then $R\le4$ and this is at most $36(8-3\tau)<28031/100$. If $Z\ge16$ and $R\le2$, use $A\le128/Z$ to get at most $256$.

In the remaining case $R>2$, we have $A-3t\le A-3\tau$ and $A-3t\le A/4+24/R$. Inserting $A\le128/Z$, bound by the minimum of
\[
 U_1(Z)=2(R+Z-2)(128/Z-3\tau),\qquad
 U_2(Z)=2(R+Z-2)(32/Z+24/R).
\]
For fixed $R>2$, $U_1$ decreases with $Z$ by differentiation. $U_2$ increases on $Z\ge(\sqrt R+2)^2$, since its derivative is $2(24/R-32(R-2)/Z^2)>0$: $R<207<225$ gives $Z\ge19R/15$ and $(19/15)^2>4/3$. The crossing is $Z_c=32R/(8+\tau R)$. For $Z$ above it use the decreasing bound, and for $Z$ below it use the increasing bound. Thus the minimum never exceeds the common value
\[
 2(R+Z_c-2)(32/R+\tau)<28031/100 .
\]
Multiplying by $10000R(80000+1553R)$ against $28031/100$ gives $102400000000-29267200000R+2126541536R^2-4823618R^3$. For $y=R-7\in[-5,200]$ this is $75634290-204690342y+(2025245558-4823618y)y^2$. At negative $y$ it is positive term by term. For $y\ge0$ completing the square gives at least $75634290-204690342^2/(4\cdot1060521958)>0$. This proves $ut\det(I+M)<28031/100$.
 Since $P^\top P=G_0^{1/2}[I+(w/g)^2M]G_0^{1/2}$ and $w\ge g$,
\[
 P_*\sqrt{\det(P^\top P)}\le (w/g)^3\sqrt{ut\det(I+M)}
 \le(1+2/10^7)^3\sqrt{28031/100}<16743/1000.
\]
Since $B=P B_J$, $\sqrt{\det(B^\top B)}=|\det B_J|\sqrt{\det(P^\top P)}=h\sqrt{\det(P^\top P)}$. As $h=cs$, the bound $c g^4 m\le P_*$ cancels the index factor. Thus $m c(\Lambda)g^3<(s/g)(16743/1000)$. For all nonexceptional large-order rank-three outputs $s<4g$, giving the bound $67$ by C6.

In an exceptional fiber $c=1$ and $s<5g$. For pure order five split into at most two fixed $y$ values and choose a nonzero order-five suffix $x$. For the single slanted slope split by the integer lifts of $5y\pm x=L'\bmod s$; for ordinary $\pm5$ use the lifts of $y\pm5x=L'\bmod s$. Each has span below $6g$, so at most two lifts fit. After substitution for $y$, the normalized coefficient of $x$ has entries bounded by $1$, $6/5$ or $6$, respectively. For the first two cases, $x$ has a forced residue modulo five after fixing its companions in each part. Attach aligned width-five cells in $x$ and unit cells elsewhere, disjoint as before. These have probability at least $5g^4m_l$ under the full smoothed box law, where $m_l$ is the part's original mass. For ordinary $\pm5$, use unit cells and condition the continuous input box to the consecutive allowed integer positions of $x$ widened by its unit cells. Their count is at most $(g+4)/5$ by the equation for $y$. The normalized cell probability is then at least $5g^4m_l/(1+4/g)$. In all three cases the displacement bound puts the cells in the translated pivot cube of width $w'=g+2(N_*+5)$, since the enlarged $x$ contribution moves an axis by at most six.

Put $G'=I+\sum_{i\ne x,y,\ i\notin J}P_i^\top P_i$. Convolving with a reflected width-$w'$ cube gives cell probability times $\sqrt{\det G'}$ at most $2^{3/2}(w'/g)^3$, because the unchanged coordinates have width $g$ and we can discard the positive $x$ Gram contribution. Each of the two omitted normalized rows increases the determinant by at most four using $G'\succeq I$ and squared row length at most three. Hence $m_lc(\Lambda)g^3\le(s/(5g))4\cdot2^{3/2}(1+4/g)(w'/g)^3<12$. Summing the at most two parts gives below $24<67$. The all-small bound is $27$. These bounds apply to the maximum fiber of each returned rank-three normal.

### Rank-four predecessors of rank one or two

Let the returned predecessor have rank four, mass $m_o$, covolume $c_o$, height $h\le2$ and normalized pivot $P$. On its maximum fiber each suffix fixes the four pivots. Attach unit suffix cells. For $h=2$ choose a nonpivot row with nonzero class modulo the pivot index, since all rows generate the two-element quotient. Fixing the other suffix coordinates fixes the parity of this coordinate. Replace its unit cell at $x$ with $[2\lfloor x/2\rfloor,2\lfloor x/2\rfloor+2)$. As in the rank-three parity argument the resulting cells are disjoint in the even-width box. The images of the attached feasible suffix cells fit the pivot cube enlarged to width $w=g+90$, since there are at most 44 supported coordinates of coefficient magnitude at most one. The unconditional smoothed suffix probability of this enlarged cube is $P_*\ge hg^4m_o$. Convolve with an independent width-$w$ pivot cube. The density at the center is $P_*/w^4$ and column Gram matrix $g^2(P^\top P-I)+w^2I\succeq g^2P^\top P$. The cube density inequality gives $m_oc_og^4\le4(w/g)^4<5$.

For a rank-$d$ return, $d=1,2$, take its own rank-$d$ call identified in I3. The rank-four predecessor estimate is used only when $j$ is the first index after that call's last strict index. Then $F_j^\perp=Θ_j=\Lambda_j$. The predecessor $\widetildeΘ_{j-1}$ contains $Θ_{j-1}$. Every $v\in F_j^\perp$ is $B_{[j]}x$ for the original basis restriction and some real $x$, so $v_{[j-1]}=B_{[j-1]}x$ belongs to $\widetildeΘ_{j-1}$ by containment and saturation. With $C=\operatorname{diag}(B_o,1)$ for the predecessor basis $B_o$, it follows that $F_j^\perp\subseteq C\mathbb Z^5$. Conversely an integer vector $z$ is normal to differences in $C^\top F_j$ exactly when $Cz\in F_j^\perp$. Hence the saturated image normal lattice has rank $d$ and basis $V$, and $CV$ is a basis of $\Lambda_j$.

Set $G=C^\top C$. Whiten by $G^{-1/2}$. Complete a kernel basis of $V^\top$ with integer columns $L$ satisfying $V^\top L=I_d$, which exist by saturation. This is unimodular. The whitened volume is $1/c_o$. The added columns project onto the normal span as $G^{1/2}V(V^\top G V)^{-1}$, of volume $1/c(\Lambda_j)$. The difference-lattice covolume is therefore $\delta=c(\Lambda_j)/c_o$. The affine dimension is $a=5-d$. Each image atom has mass at most $m_o/g\le g^{-5}$ by independence and four pivots. The map $G^{-1/2}C^\top$ has orthonormal rows, supported on at most 45 physical coordinates. The projected box has volume at most $g^a\sqrt{\binom{45}a}$ by successive segment extrusion and Cauchy--Binet on the resulting minors. The count is $L_0\ge(m_j-e)g^5\ge(3899/3900)\rho_0g>.39g$ by I6, hence $L_0/(L_0-a)<1+10^{-8}$. Thus $(L_0-a)\delta\le a!g^a\sqrt{\binom{45}a}$ and $(m_j-e)c(\Lambda_j)\le5g^{a-5}(L_0/(L_0-a))a!\sqrt{\binom{45}a}$.

The mass guarantee in I3 gives $m_{j-1}\le m_o+(4-d)e\le g^{-4}+3e$, also if the predecessor rose from a rank-three strict normal. A suffix order at least three or two orders two would put the mass below $\mu$ by factors $1/3+1/g$ or $1/4$. Full widths have box factor at most $1+1/g$. The cube side ratio $Q$ is at most $\sqrt{45}+\sqrt d(N_*+2)/g$ from the projected radius. Applying the suffix cube estimate with these full widths gives
\[
 mc(\Lambda)g^d\le (3900/3899)^2(1+1/g)
 2^{d/2}Q^d\,5a!\sqrt{\binom{45}a}\,L_0/(L_0-a).
\]
The finite ratios combine below $1.001$ and $Q^2<46$, $Q<7$. The result is below $1.001\cdot2\cdot46\cdot30\cdot130<5100000$ for $d=2$ or $1.001\cdot2\cdot7\cdot120\cdot400<7100000$ for $d=1$. 

For rank two use its own return sequence as in I3. Choose $j=d$ if no prefix was strict, and the first index after the last strict prefix otherwise. Take full widths $ℓ_i=s_i$ on this rank-two extension and write $A_{\rm box}=\prod_i (g-1+s_i)/g$. The suffix steps have order below $g$. As in I3, an order at least $g$ would put a new unit-vector normal vanishing on $J$ into the next selected fiber's normal, contradicting the choice of the last strict prefix. The product of the suffix orders is at most $h\le H_2<g^{39/16}$ by regularity and the guarded sixteenth power. Call an order large if $s_i\ge g^{13/16}$. There are at most two large orders since three would have product at least $g^{39/16}$. Let $a\in\{0,1,2\}$ be the number of large orders. The product of the other nontrivial orders is below $g^{(13/16)(3-a)}$, since each large order is at least $g^{13/16}$. For a real $u>1$, the ratio $(u-1)/\log u$ is increasing, because its derivative has numerator $\log u-1+1/u\ge0$. For each small nontrivial order $s_i$, apply this bound with upper endpoint $g^{13/16}$ to get
\[
 \frac{s_i}{g}
 \le \frac1g+\frac{g^{13/16}-1}{g}\frac{\log s_i}{(13/16)\log g}.
\]
The number of nontrivial orders is below $(39/16)\log_2 g<610$ by (I1). Summing over the small orders thus gives
\[
 \sum_{{\rm small}}\frac{s_i}{g}
 <\frac{610}{g}+(3-a)g^{-3/16}
 <\frac{3-a}{570},
\]
using $g\ge2^{49}$, $580^{16}<2^{147}$, and $610/2^{49}+1/580<1/570$. For zero or one large order, use $S/g<a+(3-a)/570$. The small padding factors have product at most $\exp((3-a)/570)$ and the large factors are at most two each. Using $\exp(x)\le1/(1-x)$ for $0\le x<1$, the total padding factors are below $101/100$ and $201/100$, respectively.

If two large suffix orders occur, they have product at least $g^{26/16}$. Since the regular final lattice has height $h\le H_2<g^{39/16}$, their occurrence forces $h_j<g^{13/16}$. The prefix lattice can then be bounded directly without the preceding rank-three planar count. Apply the rectangle bound to $Λ_j$ itself with its pivot prefix of length two. Its pivot height is one and pivot probability $g^{-2}$. The suffix orders of this nested application have product $h_j$, so their nontrivial sum is at most $h_j$, using that a sum of two or more integers at least two is at most their product. In particular the sum divided by $g$ is below $g^{-3/16}<1/570$. Using their full widths, the product of the enlarged suffix interval ratios is at most $570/569$, and the pivot box ratio is at most $1+1/570+1/1024$. Thus
\[
 m_j c(Λ_j)\le (2/g^2)(570/569)(1+1/570+1/1024)^2<3/g^2.
\]
This calculation uses the saturated prefix and its own largest pivot minor.

In the final suffix with two large orders, $S/g<2+1/570$, and the product $A_{\rm box}$ is below $4(570/569)<402/100$. Its full-width pivot side ratio is below $4$, and the trimmed side ratio is below $14$, using $18/\sqrt3<52/5$, $\sqrt2<99/70$ and $N_*/g\le1/1024$. Hence the general rectangle bound and $m/(m-e')\le1000/999$ give
\[
 m c(Λ)<(1000/999)\cdot2\cdot(402/100)\cdot14^2\cdot3/g^2<5000/g^2<C_2/g^2 .
\]
This proves the two-large case, regardless of the position of the selected prefix.

For zero and one large orders, the trimmed side ratios are below $21/2,12$, respectively: substitute $S/g<a+(3-a)/570$ into $18/\sqrt3+\sqrt2(S/g+N_*/g)$ with the preceding rational bounds. The pivot side ratio is below four. A pivot prefix therefore gives $m c(Λ)<2(201/100)4^2/g^2<C_2/g^2$. It remains to treat $j>d$ in the zero- and one-large cases.

For $j>d$ with preceding rank four use the earlier small-support estimate. Otherwise the preceding rank-three regular containing lattice used to trim $F_j$ in I3 has basis $B_{\rm old}$, covolume $c_{\rm old}$ and mass $m_{\rm old}$. It obeys $m_{\rm old}c_{\rm old}\le(74)/g^3$. Let $C={\rm diag}(B_{\rm old},1)$ on the previous prefix plus its new coordinate, and $G=C^\top C$. This is an integer basis of a saturated rank-four lattice, as both summands are saturated. The restriction proof for the same first-after-last-strict fiber applies in rank three as well. Thus $C$ carries the real annihilator of differences in the image $C^\top F_j$ isomorphically to the real normal space, and its saturation implies that the image coefficient normals have a saturated basis $V$ in $\mathbb Z^4$ with $CV$ a basis of the integer normal lattice $Λ_j$. Its rank here is two. Hence the affine image space has dimension two.

Whitening the image coordinates by $G^{-1/2}$ maps the difference lattice $\ker V^\top\cap\mathbb Z^4$ to the orthogonal complement of $G^{1/2}V$ with planar covolume
\[
 δ=\sqrt{\det(V^\top G V)}/\sqrt{\det G}=c(Λ_j)/c_{\rm old}.
\]
To see the identity, extend a basis of the kernel lattice with two integer columns $L$ such that $V^\top L=I_2$. They exist by saturation of $V$, which gives $V^\top\mathbb Z^4=\mathbb Z^2$. The full extended basis is unimodular by decomposing an integer vector via $V^\top$. After whitening it has full volume $1/\sqrt{\det G}$. Its last two columns project onto the normal plane as $G^{1/2}V(V^\top G V)^{-1}$, whose area is $1/\sqrt{\det(V^\top G V)}$. Multiplying by the planar covolume gives the full volume and proves the identity.

The whitened trimmed region lies in the ball of radius $g\sqrt{324/12+1/4}$ because the old coordinates are trimmed and the final interval has length $g-1$. Therefore its planar slice has area at most $A=π g^2(324/12+1/4)$. The image point count $M$ satisfies $M\le 2A/δ+2$ by the simplex count in I3. Each image point has mass at most $m_{\rm old}/g$ by independence. Moreover $\Pr[F_j]\ge m_j-e\ge999μ/1000$ by the prefix density premise and the Euclidean guard. The image has affine dimension two, so $M\ge3$. With no large suffix order this suffices for $M/(M-2)\le3$. If there is a large order $s_i$, the prefix probability bound at that step gives $m_{i+1}\le m_i\lceil g/s_i\rceil/g\le 2m_i/s_i$. The prefix masses are nonincreasing, so the earlier $m_j\ge m_i\ge (s_i/2)m_{i+1}\ge(g^{4/5}/2)m$. Each image point has mass at most $m_{\rm old}/g\le g^{-4}$, and the trimmed fiber has mass at least $m_j-e\ge(999/1000)m_j$. Hence
\[
 M\ge (999/2000)g^{4/5} m g^4 \ge (999/2000)ρ_0 g^{4/5} > 2^{36},
\]
using $m\geμ\geρ_0 g^{-4}$ and $g^{4/5}>(147/128)2^{39}$. Thus $M/(M-2)<1001/1000$. Also $m_{\rm old}\ge m_j-3e\ge(.4999999)g^{4/5}m\ge .19g^{4/5}g^{-4}$, since $3e\le3m/1000$ and $g^{4/5}>2^{39}$. Every suffix order of this predecessor is below $g$, since one larger order would force $m_{\rm old}\le g^{-4}$. Its height $h$ therefore obeys $h^{48/49}\le1/(m_{\rm old}g^3)\le(100/19)g^{1/5}<2^{13}$ by the height argument. Thus $h<2^{14}$. Nonunit orders have sum at most their product $h$, so the pivot-prefix rectangle estimate with full widths has $w/g<1+2/10^7$ and interval product below $10^7/(10^7-1)$. Its pivot term is $g^{-3}$. Consequently $m_{\rm old}c_{\rm old}g^3<(99/35)(1+2/10^7)^3\,10^7/(10^7-1)<3$.

The planar count gives $(M-2)δ\le 2A$, so in both remaining cases
\[
 (m_j-e)c(Λ_j)\le M(m_{\rm old}/g)δ c_{\rm old}
 \le 2π(324/12+1/4) (M/(M-2)) g m_{\rm old}c_{\rm old}.
\]
In the no-large case set $R_0=g\sqrt{324/12+1/4}$. The image lies in a disk of radius at most $R_0$. For $3\le M\le6$, the hull of all $M$ points has $h\le M$ extreme vertices. The determinant area formula on the cyclic boundary vertices centered at the disk center gives area at most $hR_0^2/2\le MR_0^2/2$. For the lower bound the I3 triangulation uses all points: start with $h-2$ hull triangles, split a triangle into three for an interior point, or split each incident triangle into two for a point on an edge. Each new point increases the count by at least one, so there are at least $M-2$ triangles, each of area at least $δ/2$ by the lattice determinant. Thus $Mδ\le M^2R_0^2/(M-2)\le9R_0^2$. For $M\ge7$, disk area gives $Mδ\le (14π/5)R_0^2<9R_0^2$. The no-large multiplier is therefore at most $9(324/12+1/4)<246$. For one large order, $M/(M-2)<1001/1000$ still gives a multiplier below $172$.

Apply the rectangle estimate to the final suffix. Its factors have already been bounded by $A_{\rm box}<101/100$ and $w/g<21/2$ with no large order, or by $A_{\rm box}<201/100$ and $w/g<12$ with one large order. In both cases $m/(m-e)$ and $m_j/(m_j-e)$ are at most $1000/999$. The general rank-three precursor bound uses $(74)/g^3$. The resulting coefficients on its constant are less than
\[
 (1000/999)^2\cdot 2(101/100)(21/2)^2\cdot 246
 \quad\hbox{or}\quad
 (1000/999)^2\cdot 2(201/100)12^2\cdot172 .
\]
The first is below $55000$, with $55000\cdot74<5100000$ and the second below $100000$. The second uses precursor coefficient three, with $300000<5100000$. This proves $mc(Λ)\le C_2/g^2$.

If regularization starts in rank one and returns a rank-two lattice from a recursive call, apply this calculation to the rank-two call and its selected sequence. This proves the needed rank-two mass-covolume estimate.

### Rank-one Euclidean covolume

Let $C_1=67000 C_2+1480000000+200$. For a rank-one regular output of I3 of mass $m\geμ$, choose the pivot prefix $j=1$ or the first prefix after the last strict normal, as for rank two. The suffix orders satisfy $s_i<g$ by the unit-vector argument, and their product is at most $h\le H_1<g^4$. Use widths $s_i$. Call $s_i\ge g^{4/5}$ large and write $L$ for their number, so $L\le4$. The earlier logarithmic bound gives small-order sum divided by $g$ below $1016/g+(5-L)g^{-1/5}<1/150$, since $g<q<2^{254}$ and $g\ge2^{49}$. Hence the padding is below $16e^{1/150}<17$, or $2e^{1/150}<203/100$ for $L\le1$. With $R_{\rm tr}\le20$ and $N_*/g\le1/1024$, the ratio $w/g$ is below six for a pivot prefix, below sixteen for a trimmed prefix and below thirteen for a trimmed prefix with $L\le1$.

For $j=1$, $m_j c(Λ_j)=1/g$, so the rectangle estimate gives $m c(Λ)<200/g$. For preceding rank four use the small-support estimate. Otherwise the preceding strict normal is contained in the regular trimming lattice of rank $r=2$ or $3$, with mass $m_{\rm old}$ and covolume $c_{\rm old}$. Use the earlier diagonal basis $C$ and whitening. The current image normal has one primitive integer column $V$. A basis of $\ker V^\top$ extended by an integer column $L_0$ with $V^\top L_0=1$ is unimodular. The last whitened column has normal projection of length $1/\sqrt{V^\top C^\top C V}$, so the difference lattice has covolume $δ=c(Λ_j)/c_{\rm old}$. The section lies in a ball of radius $g\sqrt{R_{\rm tr}^2/12+1/4}<6g$. Its $M\ge r+1$ image points have mass at most $m_{\rm old}/g$ each, and I3 gives $(M-r)δ\le r!$ times the section volume.

For $r=3$ the ball gives $Mδ<22000g^3$ using $M/(M-3)\le4$, so $(m_j-e)c(Λ_j)\le22000\cdot(74)/g$. For $r=2$, the disk and $M/(M-2)\le3$ give $Mδ<680g^2$. If $L\ge2$, the suffix inequalities give $m_j\ge(g^{4/5}/2)^2m$. The previous rank-two mass is at most $g^{-2}$ by its pivots. Thus $M\ge(999/1000)m_j g^3>2^{26}$ since $m\geρ_0 g^{-4}$. Now $M/(M-2)<1001/1000$ and squared radius at most $(324/12+1/4)g^2$ imply $Mδ<172g^2$. The two rank-two bounds give $(m_j-e)c(Λ_j)\le680 C_2/g$ or $172 C_2/g$.

In the rectangle estimate each trimming ratio is at most $1000/999$ and the density factor below $99/70$. The coefficients on $C_2/g$ are at most $(1000/999)^2(99/70)(203/100)13\cdot680$ and $(1000/999)^2(99/70)17\cdot16\cdot172$, both below 67000. The coefficient on $(74)/g$ is at most $(1000/999)^2(99/70)17\cdot16\cdot22000<20000000$. Hence $m c(Λ)\le C_1/g$ throughout, without imposing any passing test.

### Euclidean multiples for orthogonal stacks

Let $\mathcal V$ be the row space of an orthogonal stack of mass above \(\theta_c\) with nonzero kernel vector $v$, with $v_0=0$. The stack fiber is that of any row-space basis. If some $w\in\mathcal V$ has $w_0\ne0$, then conditional on the independent box coordinates $w^\top r$ is uniform on $g$ distinct values through $r_\diamond$ since $g<q$ and $v^\top r$ is fixed. The guessing probability of $v^\top r$ is above $gθ_c$, so applying joint fibers to it on the box gives a normal lattice of density above $gμ$ since $gθ_c-4e>gμ$. If all of $\mathcal V$ has zeroth coordinate zero, apply joint fibers to its basis on the box. This gives a normal lattice of density above $μ$ containing $\mathcal V$ modulo $q$. Either lattice has rank at most four and contains the line modulo $q$. By the stated orthogonality of $\mathcal V$, $v$ annihilates all six directions.

At terminal rank three, the uniform bound just proved gives $c(Λ)\le C_3/(g^3μ)$.

If the terminal normal has rank four, its support has at most 44 coordinates, covolume at most 121 and height at most two. By the reduced-row weight exclusion in I5, if all its vectors annihilated all six public rows, its four independent normalized equations would be supported only on the three tags. Choose a public row $H$ with nonzero restriction. Use an integer basis $B$ with the maximal pivot rows in column Hermite form. This bounds pivot entries by $h$ (positive diagonal pivots have product $h$ and reduced off-diagonal entries are smaller than a pivot). All basis entries are at most $4h$ in magnitude by the maximum-minor coefficient bound. Thus the nonzero gcd $a$ of $B^\top H$ has $a<q$. The primitive restriction $(B^\top H)/a$ has an integral kernel basis extending to a unimodular basis by a column mapped to one. This proves that the integer kernel reduces onto the modular kernel, so its ambient lattice contains the needed modular line and is saturated. The volume of the original lattice is the kernel covolume times the perpendicular component of a vector mapped to $a$ under $H$. This component has length $a/\|\mathrm{proj}_{\mathrm{span}Λ}H\|_2$. Thus kernel covolume is at most $121\sqrt{44}2^{43}<2^{53}$ since $121^2\cdot44<2^{20}$. As shown in Ncmp, the normalized term in $E(2^{101})-E(2)$ exceeds $2^{199}(\theta_c+\varepsilon_f)$. Thus P5 gives $\theta_c<2^{-199}$, so $g^3μ<2^{-49}$ by $g<2^{50}$. Thus $C_3/(g^3μ)>67\cdot2^{49}>2^{53}$ since $67>16$.

In rank one its primitive generator has norm $c(Λ)\le C_1/(gμ)\le B_E$, and saturation gives a nonzero residue on the line. In ranks two and three the covolume bounds are $C_2/(g^2μ)$ and $C_3/(g^3μ)$. The coefficient preimage of the line of $v$ has index $q^{d-1}$ in rank $d$, since a saturated basis has full rank modulo $q$. Its covolume is multiplied by that index. The shortest-vector inequalities below and the squared or cubic I6 guard give a nonzero vector of norm at most $B_E$. Its residue is nonzero since $2B_E<q$. Appending the zero homogeneous coordinate preserves norm. This proves a short multiple for every kernel vector of every heavy stack. Recovery selects a kernel vector by the form equations on the recovered basis, without constructing the normal lattice.

For the Euclidean lift we use a sharper length bound in ranks two and three. If $L$ has rank two, take a shortest nonzero $u$ of length $λ_1(L)$. It is primitive, so integer coordinate operations extend it to a basis $u,v$. Subtract a nearest integral multiple of $u$ from $v$. Then $|u^\top v|\le\|u\|^2/2$ and $\|v\|\ge\|u\|$, so $c(L)\ge(\sqrt3/2)λ_1(L)^2$.

For rank three, scale so that a shortest nonzero vector $u$ has length one. Project along this primitive vector; the image is a rank-two lattice, since a basis beginning with $u$ projects its other two elements to an independent basis. Take a shortest nonzero projected vector $\bar b$, and complete it with $\bar c$ to a projected basis. Change $\bar c$ by a nearest multiple and a sign to write $\bar c=β\bar b+c_\perp$ with $c_\perp\perp\bar b$, $0\leβ\le1/2$. Let $B=\|\bar b\|^2$ and $C=\|c_\perp\|^2$. Lift to $b,c\in L$ with $u$-coordinates reduced into $[-1/2,1/2]$. Then $c(L)^2=BC$, $B\ge3/4$ by $\|b\|\ge1$, and $C\ge(1-β^2)B\ge3B/4$ by the minimality of $\bar b$.

Suppose $BC<1/2$. Then $B<\sqrt{2/3}$ and $a=\sqrt{1-B}$ lies in $(1/3,1/2]$. Also $C<1/(2B)<B$, so $β\geβ_0=\sqrt{1-C/B}$. For $t\in[β_0,1/2]$ define $p(t)=\sqrt{1-C-Bt^2}$. Its argument is positive: $B(1+a)=(1-a)(1+a)^2=1+a(1-a-a^2)\ge1$, so $C<(1+a)/2$ and $1-C-B/4>(1-a)^2/4$. The $u$-coordinates of $b,c$ have absolute values at least $a,p(β)$, respectively, because both vectors have length at least one. In particular both lower bounds are at most $1/2$. The distance of the difference of the two coordinates from an integer is at most $1-a-p(β)$. For coordinates with the same sign this follows from $|b_u-c_u|\le1/2-\min(a,p(β))$. For opposite signs the absolute difference lies in $[a+p(β),1]$, so subtracting a signed unit gives the bound.

The function $p(t)+(1+a)t$ is concave. At $1/2$ its value is above one by $p(1/2)>(1-a)/2$. At $β_0$ we have $p(β_0)=a$. For $1/3\le a\le1/2$, $4a(1-a)^2\ge1/2$, since this polynomial is decreasing on that interval and equals $1/2$ at its right endpoint. Using $B=1-a^2$ gives
\[
 C<1/(2B)\ \le\ 4aB/(1+a)^2 .
\]
Hence $β_0>(1-a)/(1+a)$, so the other endpoint value is also above one. Concavity proves $p(β)+(1+a)β>1$. Now $c-b$, reduced along $u$, is a nonzero lattice vector with squared length at most $C+B(1-β)^2+(1-a-p(β))^2$. Subtracting one from this expression gives $2(1-a)(1-p(β)-(1+a)β)<0$, a contradiction. Thus $c(L)^2\ge1/2$ at shortest length one. Undoing the scaling gives $λ_1(L)^3\le\sqrt2 c(L)$.

The rational overestimates $2/\sqrt3<231/200$ and $\sqrt2<99/70$ follow by squaring. These are existence bounds; the short-span algorithm below supplies a polynomial-time lift without needing the basis of the lattice used in the existence proof.

### Polynomial-time Euclidean lifting

Discard the zero homogeneous coordinate of $v\ne0$ and order the rest with $v_1\ne0$. Let $L_i=\{x\in\mathbb Z^i:\bar x\in\mathbb F_q v_{[i]}\}$ and let $S_i$ span its vectors of length at most $B_E$. Four independent short vectors would give a nonzero four-row minor divisible by $q^3$: the residues lie on a line, so three rows can be made divisible by $q$ by subtracting multiples of a row with nonzero residue, or all four already are. Its absolute value is at most $B_E^4<q^3$ by Hadamard. Hence $\dim S_i\le3$.

Store a basis of actual short vectors, starting with $1\in L_1$. Every short next-prefix vector projects into $S_i$. Form $U$ from the stored vectors extended by zero and the final unit vector. Choose invertible rows $J$ and write $UU_J^{-1}=A/c$ with integer $A$, $c=|\det U_J|$. These have $O(\log q)$ bits by fixed-size minors. The integer $J$-coordinates $y$ give exactly the allowed vectors $Ay/c$ through the congruences
\[
 A_jy=0\pmod c,\quad (v_1A_j-v_jA_1)y=0\pmod{cq}
\]
for each row $j$, using integer representatives. The first ensures integrality and allows division by $c$ in the second even if $q\mid c$.

Starting from the identity basis for $y$, impose each congruence of modulus $b$ by column gcd operations reducing its row in the current basis to $(h,0,\ldots,0)$, then scale the first column by $b/\gcd(b,h)$ (skip zero rows). Normalize after each update by column gcd operations row by row on columns without pivots, then subtract multiples of pivot columns in row order to put entries left of each pivot in $[0,\text{pivot})$. Already reduced earlier rows are preserved by later columns. Pivot product equals index, at most the product of the processed moduli, so all normalized entries have $O(i\log q)$ bits. At most four gcd reductions and sixteen residue updates per normalization give polynomial bit time, including intermediate entries. Applying $A/c$ gives a basis of $L_{i+1}\cap(S_i\times\mathbb R)$ of rank at most four.

Use the following basis reduction for rational lattices in rank $r\le4$, clearing denominators before reduction and restoring scale afterwards. With Gram–Schmidt vectors $b_i^*$ and coefficients $η_{ij}$, round off $η_{ij}$ by subtracting integer multiples of $b_j$ in descending $j<i$, leaving larger-index coefficients fixed. Swap neighboring columns if
\[
 \|b_{i+1}^*\|^2+η_{i+1,i}^2\|b_i^*\|^2<(3/4)\|b_i^*\|^2,
\]
then fully size reduce again. For the integer basis, the squared prefix volumes $H_j=\det(B_{[j]}^\top B_{[j]})$ are positive integers, with $H_0=1$. Size reduction preserves them, while a swap changes just $H_i$, by the ratio of the new to old squared length after projection off the first $i-1$ columns. The product decreases by a factor below $3/4$ on each swap, so Hadamard gives polynomially many swaps. At size-reduced stages, $\|b_i^*\|^2=H_i/H_{i-1}\le\prod_j H_j$ and $\|b_i\|^2\le r\prod_j H_j$. A swap preserves column norms and the ensuing at most six rational rounding updates therefore have polynomial-size intermediate data. The output satisfies $|η_{ij}|\le1/2$ and $\|b_{i+1}^*\|^2\ge\|b_i^*\|^2/2$. Recover original coordinates by exact rational solves.

For exact closest vector, project the target into the span. Nearest-plane rounding descends from $r$ to $1$, subtracting the nearest multiple in the current Gram–Schmidt coordinate and preserving all later ones. Its distance bound is $\sqrt{\sum_i\|b_i^*\|^2}/2\le\sqrt{2^r-1}\|b_r^*\|/2<2\|b_r^*\|$. A closest vector has last coefficient within two of the target's last normalized coordinate. Try those at most five integers, subtract the candidate multiple of $b_r$, and solve in the reduced prefix after projection. Add the squared orthogonal residual to each squared distance and minimize. The depth is at most four, with exact rational comparisons and rank-zero output zero.

In the prefix lattice $L$ find a new short vector outside the span $W$ of the already stored short vectors. In basis coordinates express $W$ as a kernel of at most four integer rows by clearing denominators. Apply successive column gcd operations to each row restricted to the current kernel columns, retaining the first transformed column as complement whenever the row is nonzero. The remaining columns are its exact integral kernel, and the whole basis stays unimodular. This gives $L\cap W$ and complementary columns, whose projections off $W$ form a rational lattice basis. If its rank is zero, report no new vector. Otherwise reduce the projected basis. If its first vector has length at most $B_E/2$, lift it via the complementary columns and round its $W$ part by nearest plane in the stored short basis. The latter has at most three Gram–Schmidt lengths at most $B_E$, so the resulting squared length is at most $3B_E^2/4+B_E^2/4$.

Otherwise every projected Gram–Schmidt length is greater than $2^{-(r+1)/2}B_E$. Enumerate nonzero projected vectors of length at most $B_E$ by descending coordinates: for fixed later coordinates each new coordinate lies within six of its rational center by this length bound. For each exact norm-qualified projection, lift it and solve closest vector in $L\cap W$ to the negative of its $W$ component. Orthogonality makes the adjusted lift shortest for that projection. Return any within $B_E$, or certify none exists outside $W$. Branching and dimension are bounded, and all projection, basis and distance calculations use polynomial-bit rational arithmetic.

At each prefix start $W=0$ and add each returned vector. With dimension at most three, at most four searches yield a spanning short list. The congruence updates and searches over all prefixes cost polynomial bit time $T_{\rm LIFT}$ in $N_*,\log q$. At the last prefix return a stored vector with coordinate order and the homogeneous zero restored, or $\bot$ for an empty list. The returned nonzero vector has nonzero residue because $B_E<q$, and the congruences put it on the prescribed line.

## Amendment msis_norm

Set ${\rm msis\_norm}=2$ in the concatenated integer coefficient basis of C5. For any kernel vector $v$ and any Euclidean-short multiple $x\equiv a v\bmod q$, $a\ne0$, the bound $2B_E<q$ forces $x_0=0$. Packing copies all other coordinates once, inserts zeros and commutes with reduction. Thus $A\hat x=aA\hat v=0\bmod q$ and $0<\|\hat x\|_2=\|x\|_2\le B_E$, which proves the universal Euclidean packing clause. The original infinity clause remains true at its own norm and radius, as shown in msis_bound. There the heavy-stack selection and lifting prove existence and recovery for the amended reduction. Targets proves extraction and its cost.

## Targets

Fix admitted parameters, system and placement.

### Correctness with error $2/q$

Fix an external witness $w$, the statement, message and admissible evaluation points. Every prescribed padding and tag extension used in n1 is an internal witness with $(H^{(1)})^\top v=(H^{(2)})^\top v=0$. Decryption returns $\bot$ at zero prescribed weight. Otherwise n1 gives the exact key from the three logs and $a_t+b_t-c_t=v^{(t)}$, directly at zero target base, or by the evaluation-point fallback. It remains to bound the zero-weight event.

First consider the key weight for either fixed target. Let $L:F\to\mathbb F_q$ be the coefficient functional at one in the U product basis, nonzero because $L(1)=1$, and let $s=n/2-1$. Then the weight of a form value $x$ is $Q(x)=L(xσ^s(x))$, with $x$ uniform on the affine space with constant slot one and prescribed padding zero. The trace map is nonzero: the polynomial $\sum_{j=0}^{n-1}X^{q^j}$ has degree $q^{n-1}<q^n$ and cannot vanish at all $q^n$ field elements. The pairing $(a,b)\mapsto{\rm Tr}(ab)$ is therefore nondegenerate, since multiplication by a nonzero $a$ is invertible. Thus $L(x)={\rm Tr}(λ x)$ for a unique nonzero $λ$, by equality of the dimensions of the field and its scalar dual.

The polar form $Q(x+y)-Q(x)-Q(y)$ is
\[
 {\rm Tr}\!((σ^{-s}(λ x)+λσ^s(x)) y).
\]
Trace invariance under Frobenius gives this expression. By nondegeneracy, the radical solves $λ x+σ^s(λ)σ^{2s}(x)=0$. If there is one nonzero solution $x_0$, every other solution is $x_0$ times an element fixed by $σ^{2s}$, by dividing the two equations. Since $\gcd(2s,n)=2$, such a ratio is fixed by $σ^2$: use the integer Bezout identity for $2s,n$ and $σ^n=1$. There are at most $q^2$ of these ratios because they are roots of $X^{q^2}-X$. Hence the radical dimension is at most two and the polar rank at least $n-2$. The affine form domain has codimension ${\rm form\_pad}$. Restricting the polar form in either argument to its parallel linear space loses at most ${\rm form\_pad}$ ranks, by the rank of the omitted rows or columns. Therefore its rank is at least $n-2-2{\rm form\_pad}$, at least six in the scored shape.

For an affine quadratic of rank $d$ over the fixed odd prime field, the proportion of zeros is at most $1/q+q^{-d/2}$. Indeed, use the character sum $q^{-1}\sum_{a\in\mathbb F_q}\exp(2π i a Q/q)$ for its zero indicator. A linear change of variables diagonalizes the quadratic part in odd characteristic, by choosing a vector with a nonzero square coefficient, completing its square to isolate it, and iterating. With $a\ne0$ a one-variable sum for a nonzero square coefficient has magnitude $\sqrt q$, even with a linear term: by completing the square the linear term is a unit-magnitude factor, and the squared magnitude of $\sum_x\exp(2π i c x^2/q)$ is the sum over $x,y$ of $\exp(2π i c(x-y)(x+y)/q)$. The map to $x-y,x+y$ is invertible, and summing first over one new coordinate gives $q$, since only the other coordinate zero has a nonzero inner sum. Every other coordinate has character sum bounded by $q$. After normalization the contribution of all nonzero $a$ to the zero probability is at most $q^{-d/2}$, and the zero character contributes $1/q$. Here $n\ge4000$ and ${\rm form\_pad}=3$ give $d\ge6$, so the key weight vanishes with probability at most $1/q+1/q^3$, and in particular at most $1/q+1/q^2$.

For the search probabilities condition on all scalar coins except $y$ and the seed matrix. Set $S(z)=\sum_cγ_cξ_c(z)$ on the affine form domain, a polynomial of total degree at most two. If it is identically zero, all ordinary bases vanish and the primary target base is zero, so a nonzero primary weight leads to direct normalization. Otherwise it vanishes with probability at most $2/q$ by the polynomial root bound. Independently the first factor $y(v)$ in any prescribed base is uniform and vanishes with probability $1/q$, so the base vanishes with probability at most $3/q$. For two distinct tag variants their two form values are jointly uniform on two copies of the domain: after fixing all other columns, the homogeneous column and a differing tag column give a two-by-two evaluation matrix of determinant $1$ or $-1$ in each free coefficient position. Likewise their two $y$ values are independent uniform, by the same determinant on the corresponding two coordinates and independently of the forms. Hence each pair of base-zero events for distinct tags has probability at most $9/q^2$. The event of one specified primary zero-corner base zero and a zero key weight of $v^{(1)}$ has probability at most $6/q^2$, by joint uniformity of their distinct tags and the key-weight bound.

The fallback requires at least one base zero among $a_0,b_0,c_0$, and either a zero secondary target weight or at least one base zero among $a_1,b_1,c_1$. Otherwise the selector gives an ordinary or direct normalization branch. The three events of the first kind paired with the secondary weight contribute at most $18/q^2$ and the nine pairs of base events contribute at most $81/q^2$. Thus fallback probability is at most $99/q^2\le135/q^2$. An ordinary secondary triple also requires a zero among the three primary ordinary bases, so its probability is at most $9/q$. All bounds hold conditional on the fixed scalar coins and therefore also unconditionally, and all selection events are independent of the integer sampler.

### Extraction and the reduction

Fix $Q<2^λ$, at most $2^λ$ queries to each oracle, messages $m_0,m_1$ and the run for bit $b$. The extractor reads only the answered generic transcript. Use the plain-sector sketches with three independent probes per cell. Initialize the fixed generator sketch to zero since its stack and search derivative vanish. Form sketches by source-group linear updates and pairings, testing each result and its difference from the older record when present. In rank at most three, normalized candidates with first coordinate one use at most two Boolean pivot choices. Reconstruct each complete vector, reject unless every nonhomogeneous coordinate is zero or one, and verify $S$ on its exterior projection before returning that witness. Otherwise return $\bot$. This enforces soundness on arbitrary transcripts.

Each record operation uses $O(K_1N_*+n)$ operations: G1 uses at most $K_1$ vectors of length $N_*+1$, G2 at most $6A_c$ values, and pairing uses the resulting six combined sketches. Testing uses elimination on at most three rows and verification of at most four candidates in $O(N_*+|S|)$ time. There are at most four tests per result. Sampling $6A_c(N_*+1)$ probe coordinates and initializing all $L$ entries with on-demand records costs $O(nN+L)$. Thus total extractor time is $O((Q+1)(nN+|S|)+L)$.

On input uniform $A\in R_q^{k\timesℓ}$, sample the seed and program each nonconstant seed-oracle entry as $E(A_{ij})$. Sample the other entries, including column zero, lazily and independently, caching repeated queries. Invertibility of $E$ gives the experiment's exact uniform law. Forming the programmed tuples costs $O(k(ℓ+1)d_R^2)=O(nD)$ at the guarded ring degree. Sample encryption coins, encrypt $m_b$, and simulate $\mathcal A$ once using the C7 group and oracle tables. Extract from the answered generic transcript without the adversary's output. The private test and recovery points are independent of the run.

The reduction attempts recovery for the first target result with private value differing from its reused record, using their difference, and for the target-label record if present. For each attempt compute three gradients at independent recovery points, test their span for a kernel vector, and run the selection and LIFT of msis_bound. By n, a kernel vector has $v_0=0$ and $A\hat v=0$. The lift and norm-preserving packing of ell return a nonzero solution with $\|\hat x\|_2\le B_E$, for the precise uniform instance costed by M1. Otherwise return $\bot$. Let $s_b$ be this reduction's success probability. The proved C7 implementation costs $t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT}$ for the maximal per-oracle query count $Q_H$, with $C_R=O((N_*+n)D+μ)$. I6 gives the premises $2B_E<q$ and $B_E^4<q^3$ of the polynomial-time lift. Thus the cost is $t+O(Q+d_RQ_H+μ)+{\rm poly}(D,\log q)$.

The record invariant uses the view: setting all guesses to zero commutes with additions and pairings, and before the first mark every reused label comes from formally equal expressions. Formally equal target expressions have identical stacks by the fiber equations applied to their difference for every field search vector. Thus their records also have equal sketches. A good mark's stack is usable with the three field ties of Amendment C7 by the revised view. Its rank is at most three by C7 orthogonality and I5 in I5. The full classification applies to every actual tied stack of dimension at most three, including zero-corner marks, because the three ties just derived are the original field identities. A kernel vector in its row space has coordinate 0 equal to zero, and its one-dimensional guessing probability is at least the stack's, by the replacement rank lemma in search_spread. The selection in Amendment msis_bound gives a short multiple at Euclidean radius $B_E$. The amended LIFT therefore succeeds on that selected kernel vector.

At a first good difference mark its difference is formally nonzero, so the cleared polynomial is nonzero in the coins at some fixed search vector. This makes it a nonzero joint polynomial in coins and search coordinates. The private test uses independent uniform search coordinates and valid coins; the product-set bound gives failure probability at most $d_f/(q-D)$. Earlier formal equalities are equalities at every private point by the record invariant, so outside this failure the reduction picks exactly this difference. The degree bound and the uniform valid coin ranges give probability at most $ε_f$ for this failure. For a first good key mark the target record already has its expression by the record invariant and persists. Name negatives are target-group results and receive the same private and sketch tests. For a recognized good mark, the coefficient-vanishing and derivative calculation of the algebraic view subsection place each sector gradient in that sector row space. There is no nonzero alpha stack. For any proper subspace of the mark row space choose a linear form zero on the subspace and nonzero on the row space. Its value on one gradient, divided by $π$, is a polynomial of degree at most $n+2+R_{\rm leg}$, using the seed-mode bound in the C7 degree ledger. This polynomial is nonzero by isolating the constant term in $ε$ and the independent products $s_X L_a(υ)R_j(υ)y_i$. The valid values for the independent coin coordinates have sizes at least $q-D$, by the independent coin support argument. The polynomial root bound, with $q-D$ in place of $q$ in its proof, bounds the chance of failing to increase the span while it is proper. Three independent points and rank at most three give failure at most $3(n+2+R_{\rm leg})/(q-D)\leε_f$, by $2n\le D$ and $R_{\rm leg}<n$ and the formula for $ε_f$. Thus on a good first mark with a kernel vector, except for the two exceptional events just bounded, the reduction finds a kernel vector in the appropriate span, and produces the MSIS output. The unconditional probability of such a mark is at most $s_b+2ε_f$.

For a good first mark with no kernel vector, the classification proved in Amendment C7 gives an extended witness in its row space. Its ordinary projection satisfies the external system. In that sector the linear map from a tuple of probes to $\sum_c W_cv_c$ has image the row space, as each matrix is symmetric and the sum of its images is the row space of the stack. Uniform independent probe tuples give three independent uniform vectors in this space, even conditional on the run. In dimension $a\le3$, the chance of failing to span is bounded by $\sum_{j=0}^{a-1}q^{j-3}<2/q$: equivalently the $a$ rows of the random $a$-by-3 coordinate matrix are independent uniform three-dimensional vectors and the next row falls in the span of $j$ independent previous rows with probability $q^{j-3}$. At a difference mark the extractor tests the record difference. If the old entry is a pure guess, a guess-free difference requires the result to contain that same guessed variable with coefficient one. The label has therefore been used in an answered call, possibly the current call, and has a zero record by the test. At a key mark it tests the record of the result that obtained the target label. An initially received record has zero stack and thus is no good mark. These facts from the record invariant show that if the sampled vectors span, the witness is among the assignments tested. So the probability of a good first mark with no kernel vector and with extractor failure is at most $2/q$.

Let $u=2Q+2$. Every target query run has a first mark. The protected initial and guessed-mark estimates and the charged-mark estimate of Amendment Ncmp bound their three probabilities by
\[
(\binom{L_1}{2}+\binom{L_2}{2}+\binom{L_T}{2})ε_f,\quad
N_{\rm cmp}(u)(θ+ε_f)
+(\binom{L+3u}{2}+L+3u)ε_f,\quad
2^λ/N_{\rm free},
\]
respectively. Together with the two good-mark cases they cover the event of a target key query and no witness. They sum to at most $s_b+E(u)$: the good-mark excess is $2ε_f+2/q\le (8u+8)ε_f$, using $ε_f\ge1/q$; the remaining terms of $E$ are nonnegative and its guess term contains $2^λ/N_{\rm free}$. By (P5) and the generic-ledger implication of Amendment Ncmp $E(2Q+2)\le(Q+1)/2^λ$. Hence for each $b$ the target-query and no-witness probability is at most $(Q+1)/2^λ+s_b$, with exactly the stated oracle budgets and one MSIS instance. This proves Theorem 5.9 with its extraction time and soundness as above.
