# Degree-4,104 form with one live coefficient row

Let $N$ be the external variable count and $N_*=N+3$ the sampled box dimension. The three added Boolean tags preserve the external relation.

## Amendment C5

```text
is_int(unused_cols) and 0 <= unused_cols and unused_cols <= N and ring_mode == dR and dR == 4103 and ring_log == 0 and q%248050969 == 104861550 and lam == 100 and N == 391693 and nu == 2048 and nc == 1692 and pack_digits == dR and short_columns == 0 and form_pad == 1 and k == 1 and n == 4104 and seed_degree == 114 and K1 >= K2+1 and K2 == 18 and J <= 24 and matrix_coeffs >= 55000000 and 2*dR*(ell-unused_cols+1)+2*8202*(ell-unused_cols-2) + 2*D+N+nc+2099+(2*K1+6*K2+7)*(N+4)+4*K2 + (Delta-Delta/nu+2*ceil((D-1)/nu)+16)+(J+3)*(3*n/2)+C_mask + 1054152+60*(n+J+1)+10000+1100000+(N+1)+100+13810000+J+4996248+2*n*(J+1) <= 3*matrix_coeffs and (J-1)*Delta+N+5+2195 <= 2*D-2
```

Put $d=d_R$, $s_0=\mathrm{seed\_degree}$, $A_c=3n/2$, $S_0=\lceil(D-1)/\nu\rceil$, $c_a=\ell-\mathrm{unused\_cols}=99$, and $m=k(\ell+1)d$. Require integer $0\le\mathrm{unused\_cols}\le N$, $\mathrm{ring\_mode}=d=4103$, ring log zero, and $q\bmod248050969=104861550$. Require $\lambda=100$, $N=391693$, $\nu=2048$, $n_c=1692$, $\mathrm{pack\_digits}=d$, $\mathrm{short\_columns}=0$, $\mathrm{form\_pad}=k=1$, $n=4104$, $s_0=114$, $K_1\ge K_2+1$, $K_2=18$, $J\le24$ and $m\ge55000000$. Impose $W+V\le3m$ where $U_d=8202$ and
\[
\begin{split}
 W={}&2d(c_a+1)+2U_d(c_a-2),\\
 V={}&2D+N+n_c+2099+(2K_1+6K_2+7)(N+4)+4K_2\\
    &+(Δ-Δ/ν+2S_0+16)+(J+3)A_c+C_{\rm mask}\\
    &+1054152+60(n+J+1)+10000+1100000+(N+1)+100\\
    &+13810000+J+4996248+2n(J+1).
\end{split}
\]
Require also $(J-1)Δ+N+5+2195\le2D-2$. The priced coefficient-ring instance uses the integral order defined here, with the ordinary Euclidean norm in its stated basis.

Use conductor $p_0=248050969$, whose predecessor is $df=2^3\cdot3\cdot11^2\cdot229\cdot373$ with $f=60456$. For 229 use trial primes $2,3,5,7,11,13$ and for 373 additionally 17 and 19. This reaches both square roots. Their residue lists are 1, 1, 4, 5, 9, 8 and 1, 1, 3, 2, 10, 9, 16, 12, all nonzero. The smaller factors are prime by trial division. The following residues give the successive squares of base 7 and the accumulators at increasing set bits modulo $p_0$.

```text
squares: 7,49,2401,5764801,53946857,177315600,24297198,214011243,66284175,229311730,18861984,144649905,175522963,176414861,191757329,238295914,64560710,10165702,238804807,1111487,109525549,66167018,217412131,168001411,47447239,92503348,223432969,106959161
248050968: 5764801,233051552,21765561,194121163,70405025,241979065,55576971,160371949,173797980,41502506,245407795,155541903,241823999,1
124025484: 2401,198483906,102681544,37394652,225923707,78640116,71247177,222262341,140918323,76415468,16863806,46416706,199432969,248050968
82683656: 5764801,2108745,227224397,162186413,127722371,179119230,175403341,131492434,3952620,43420072,203710239,15057151,6614902
22550088: 5764801,82356554,61306832,12073046,106748957,106018258,25756884,14911351,50583515
1083192: 5764801,233051552,142423266,75982152,79235270,21144090,61377620,122390892
665016: 5764801,233051552,142423266,80421276,191581601,95854694,94848253,153618706,54317579
```

The full predecessor power is one. None of the prime quotient powers is one, so 7 is a unit of order $p_0-1$. A composite modulus has fewer than $p_0-1$ units, proving primality and the generator assertion. For $q\bmod p_0=104861550$ the same trace is

```text
squares: 104861550,244488125,97080730,96039335,94492542,45956485,40477788,7786275,189093304,67689719,27369530,66730048,181581323,177961543,237041224,162096702
60456: 96039335,82738884,98041890,183253162,3671268,180891890,1
```

This gives $q^f=1\bmod p_0$. The cyclic subgroup of order $f$ therefore contains $q$, and contains $-1$ because $f$ is even.

Set $H=\langle 7^d\rangle$ and $g_i=\sum_{u\in 7^iH}\zeta^u$ for a primitive complex $p_0$-th root. A rational dependence gives a degree-at-most-$(p_0-1)$ polynomial with zero constant divisible by $\Phi_{p_0}$ (Eisenstein at $p_0$ after shifting). Hence it is zero and the cosets are disjoint. The periods sum to $-1$. Exponent counts in each product are constant on cosets by multiplication by $H$. Their integer span is an order with basis $1,g_0,\ldots,g_{d-2}$ and its rational span is a field by injective nonzero multiplication in finite dimension.

C5 puts $q$ in $H$ modulo $p_0$. A primitive $p_0$-th root exists over the field of size $q^f$. Its $7^i$-powers give scalar period evaluations by Frobenius invariance and preserve the integral product identities modulo $\Phi_{p_0}$. The simultaneous matrix $F_{uv}=\bar g_{u+v}$ is symmetric with row and column sum $-1$. In its Gram entry sum first over nonzero residues $x$, with second exponent $x7^{v-u}h$ for $h\in H$. The inner sum is $-1$ unless $1+7^{v-u}h=0$, when it is $p_0-1$. Since $-1\in H$, the exception occurs once exactly at $v=u$. Thus $FF^\top=p_0I-fJ$ for all-ones $J$. A kernel vector sums to zero and then is killed by $p_0I$, so $F$ is invertible. The unit-first map $E:R/qR\to\mathbb F_q^d$ is thus an algebra isomorphism.

To fix the tables deterministically, enumerate monic degree-$f$ polynomials over $\mathbb F_q$ in residue order and take the first irreducible, as certified by the Frobenius divisibility criterion. In its degree-$f$ extension take the first nonidentity element of order dividing $p_0$. Such elements exist since the extension multiplicative group is cyclic and $p_0\mid q^f-1$. Its prime order is $p_0$, so it supplies $\omega$. Compute the periods by the stated coset sums, then the scalar kernels by matrix inversion. This is public precomputation in the fixed branch, with no instance-dependent input.

### Ring arithmetic and transpose

Write $F=CR$ with $R$ index reversal and $C$ cyclic convolution; $F^{-1}=RC^{-1}$. The inverse of $C$ commutes with cyclic shifts and thus has shifted unit columns, so is cyclic convolution. Transpose reverses the kernels and composition order. Unit-first changes and their transposes use signed sums by the period sum identity.

For cyclic input $b$ and fixed kernel $h$, fold $b$ modulo $X^e-1$ and take its monic residue modulo $M_e=\Phi_e$ for each $e\mid d$. These steps use integer coefficients and signed doubling. Store the matching residue of $h/d$. To multiply two polynomials of degree below $t_e=\varphi(e)$ with the second fixed, use nodes $2-t_e,\ldots,t_e-1$ (none for $t_e=1$), with node polynomial $P$. At $s$ multiply the input value by the stored kernel value over $P'(s)$ to get $v_s$; also multiply the leading coefficients to get $v_\infty$. The product equals
\[
 v_\infty P+\sum_s v_sP/(X-s)
\]
because the leading coefficient and $2t_e-2$ node values determine it. Horner at integer nodes uses signed doubling. Reconstruct by bisecting the node sets and multiplying each child sum by the other's linear factors using shifts and signed doubling; use the same factors for $v_\infty P$. Reduce by the monic integer polynomial $M_e$ to get $r_e$.

Put $U_e=\sum_{u\mid e}u\mu(e/u)\sum_{0\le j<d/u}X^{uj}$, where $\mu(v)=0$ if $v$ has a squared prime factor and otherwise $\mu(v)=(-1)^r$ for $r$ distinct prime factors. At a root of order $k\mid d$, the inner series is $d/u$ for $k\mid u$ and zero otherwise, so $U_e=d\sum_{k\mid u\mid e}\mu(e/u)$ equals $d$ for $k=e$ and zero otherwise, by the binomial sum. Hence $\sum_e U_e r_e=bh\bmod(X^d-1)$ by the $d$ distinct root values and the stored $1/d$ scaling. Multiplication by each inner series folds modulo $X^u-1$ and repeats the $u$ coefficients; signed doubling applies $u\mu(e/u)$. This adds no kernel products. The $d=11\cdot373$ roots partition by order, giving $\sum_e(2t_e-1)=2d-4=8202$ products. Apply maps only to the aggregate inputs.

For addition bounds, each coefficient of $\Phi_e$ has magnitude at most $2^d$ by its unit-modulus roots. Input and output monic divisions need at most $2d^2$ coefficient updates across the factors, since their degrees sum to $d$. Each signed binary coefficient product uses at most $2d+2$ additions. Horner at integer nodes and its infinity reconstruction take at most $6d^2$ updates. The balanced tree takes at most another $18d^2$, since its child squared sizes sum to at most $5/9$ of the parent squared size and there are at most $2t_e$ nodes per factor. These updates scale by integers below $d$ in magnitude. Folding, repetition and unit-first changes cost at most $4096d^2$ additions including all node updates. Thus the total is below $64d^3$ additions per map plus the stated kernel products. All loops and tables are fixed by the guarded degree; the tuple reads and these bounded aggregate circuits give uniform finite work for every admitted $J$ and $\Delta$.

### Seed-oracle encoding

In the scored branch, the seed oracle's response type is a vector of $d_R$ scalar-field coordinates, in the order of the $d_R$ evaluation maps defining $E$. At each of the existing seed and entry indices it samples this tuple by independent uniform scalar coordinates and records it as the answer. The conceptual coefficient entry of the matrix is the unique element $E^{-1}$ maps that tuple to. Since $E$ is bijective, these conceptual entries are uniform in $R_q$, mutually independent, and have the same law as directly sampling all their coefficients in the stated period basis. Only the live words and column zero contribute because the other inputs are fixed zero. The raw oracle answers are already $E(M_{ij})$. Encryption and decryption read them in these coordinates. They never convert individual matrix entries to split form, and the transformations charged in $W$ are exactly those on the mask functionals and accumulated columns. This changes the representation of the same seed oracle, with one query per entry and the same independent-answer consistency rule. The reduction programs responses in these coordinates using its coefficient challenge as specified in Targets.

### Kernel conversion and scope

Amendment n places all matrix output coefficients at distinct positions. Vanishing of the forms is equivalent to vanishing of the homogeneous coordinate and of the nonconstant matrix product. The uniform challenge programs precisely those nonconstant columns, while column zero is independently uniform. Coordinate packing and its two norm isometries are proved in msis_bound and msis_norm. The inverse and lifting use integer coefficient vectors and the base field, independent of the multiplication algorithm. The view, mask, classification and reduction proofs in n, C6, C7, Ncmp and Targets use the same linear form map, query counts and seed law.

## Amendment I2

```text
(R_tr >= 18 and 1000*exp(-99*R_tr**2*N/(200*(N+3))) <= eps_tr and eps_tr < (theta-4*eps_tr) and g**5*(theta-4*eps_tr) > 1 and (theta-4*eps_tr) < mu_tr) and (Lambda1*gamma1_inv < (theta-4*eps_tr)*q and Lambda2*gamma2_inv < (theta-4*eps_tr)*q and Lambda3*Gamma3 < (theta-4*eps_tr)*q and g**(-4) < (theta-4*eps_tr) and H1*T_tr < q and 4*H2*T_tr**2 < q and 54*g*T_tr**3/32766 < q and 2400000/q + 5/g**5 < (theta-4*eps_tr) and 480000*g**4 < q)
```

Use $R_{\rm tr}\ge18$ and require
\[
1000\exp(-99 R_{\rm tr}^2 N/(200(N+3)))\leε_{\rm tr}.
\]
The remaining requirements are $ε_{\rm tr}<μ$, $g^5μ>1$, and $μ<μ_{\rm tr}$, where $μ=θ-4ε_{\rm tr}$. The actual covariance trimming radius is $\widehat R=R_{\rm tr}\sqrt{N/(N+3)}$, with $N_*=N+3$. I3 proves the upper tail $10^d\exp(-99\widehat R^2/200)$ by Markov's inequality. For counting use the enclosing ellipsoid of radius $R_{\rm tr}\ge\widehat R$, as in I3.

Any projected feature-row deviation from the center is at most $\widehat R(g/\sqrt{12})\sqrt{N_*}$ times that row's coefficient sup norm by Cauchy--Schwarz. A difference doubles this bound, which gives $R_{\rm tr}g\sqrt{N/3}=T_{\rm tr}$ as the factor. The determinant and lifting comparisons in the auxiliary part of I2 and in I6 therefore use the protected definition of $T_{\rm tr}$. The other uses concern the trimming loss and the enclosing ellipsoid.

### Lifting guards and centered sampler

The original I5 check also holds by the numerical gate. The following auxiliary I2 conditions certify the sharper cutoff used by the amended inverse proof.

The auxiliary conditions of I2 require $\Lambda_i\gamma_i<\mu q$ for $1\le i\le3$ and $H_1T_{\rm tr}<q$, $4H_2T_{\rm tr}^2<q$, $54g T_{\rm tr}^3/32766<q$. At the actual cutoff, the height inequality of mu_tr and $g^4\mu\ge32768$ give $h/g\le\xi_{\rm tr}/(32768-\xi_{\rm tr})<1/32766$ using $\xi_{\rm tr}<1+10^{-12}$. The higher cutoff gives the same upper bound on $H_3/g$. Use the density test $g^{-4}<\mu$, and require $2400000/q+5/g^5<\mu$ and $480000g^4<q$ as further restrictions on the admitted numerical domain. Here $\mu=\theta-4\varepsilon_{\rm tr}$. The density $g^4\mu\ge32768$ in I6 implies $g^{-4}<\mu$. This proves that every heavy stack has rank at most three by the pivot bound in Amendment search_spread.

Draw $r_i$ for $1\le i\le N_*$ and $r_\diamond$ independently, uniform on $\{2,\ldots,g+1\}$. Set
\[
 A_0=\lceil N_*(g+1)/2\rceil,\qquad
 r_0=A_0+r_\diamond-\left\lfloor\tfrac12\sum_{i=1}^{N_*}r_i\right\rfloor .
\]
This gives the search vector $r$ modulo $q$. For a Boolean $v$ with $v_0=1$, set $c_v=\lfloor A_0+(g+3)(1+\operatorname{wt}(v)-N_*/2)/2\rfloor$, counting the nonhomogeneous coordinates in $\operatorname{wt}(v)$. The integer $r(v)-c_v$ is a sum of centered box values with coefficients $1$ for the diamond and $v_i-1/2$ for coordinate $i$, plus two rounding terms of total absolute value at most $3/2$. Its absolute value is at most $(N+5)(g-1)/4+3/2<B_{\rm search}/2$ with $B_{\rm search}=(N+1)(g+1)$. Its centered summands have variance in total $(g^2-1)(N+7)/48$. For the selected triple the differences are the two corresponding tag draws, so the search proof uses the same centered-box bounds for the increments. All rows with zero homogeneous coordinate use the exact independent box distribution, which is the domain of I2, I3 and I6. This supplies the inputs for the amended inverse theorem, covariance bounds and search ledger.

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

Rank-three height and regularity are proved in mu_tr.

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
For (b), put $s=d+1-d'$ and let $Y$ be an integral basis matrix of $F^\perp$; $Y_J$ is invertible. The submatrix $B_J$ has row rank $d'$ since the columns $Y_J$ lie in its real column span. The integral kernel of $B_J$ is saturated in $\mathbb Z^d$, of rank $d-d'$. It has a basis that extends to an integral basis of $\mathbb Z^d$: the quotient by a saturated subgroup of $\mathbb Z^d$ is finitely generated and torsion-free, hence free, and lifts of a quotient basis give the extension. Using this basis change, write $B=(B_1,B_2)$ where $(B_2)_J=0$ and $(B_1)_J$ is invertible square. The columns of $B_2$ number $s-1$. Trimming is basis independent since the mean and covariance transform by the same invertible change on the image coordinates.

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

Triangulate the $m$ full-dimensional coset points, starting with a simplex of $s+1$ points. An exterior point cones over visible boundary facets: rays from it into the hull first hit those facets, so the cones fill the new region with disjoint interiors. For a point in the hull, subdivide its smallest face into cones from the point over that face's facets. Joining these cones to the complementary vertices in each incident simplex replaces that simplex by at least two. Thus at least $m-s$ simplices remain. Each volume is at least $δ/s!$ by its nonzero lattice difference determinant. The convex region $p(C)$ contains the triangulation, so its volume is at least both $(m-s)δ/s!$ and $δ/s!$. Hence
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

### Regularization with the new count

The claim of `lem:regularize` is that a saturated lattice $Θ$ on $I\subseteq[N_*]$ of rank $d\in[3]$ with $m(Θ)\geμ+(4-d)ε_{\rm tr}$ is contained in a regular saturated lattice of rank in $[d,3]$ and maximum fiber density at least $m(Θ)-(4-d)ε_{\rm tr}$.

Write $e=ε_{\rm tr}$ and $\gamma_3=\Gamma_3$. Induct downwards on rank for all prefix coordinate sets simultaneously. The rank-four premise is impossible by the pivot mass bound and $\mu>g^{-4}$. At rank three use the whole max fiber and regularity proved in mu_tr. Its full normal equals the input. Keep this max fiber as a certificate for every rank-three return. A recursive call keeps its coordinate set throughout, so passing back its lattice preserves the same certificate.

For $d\le2$, use `lem:prefix` with a largest minor at $J$ and $J$ first in the coordinate order. Denote the prefixes by $Θ_k$, their heights and max densities by $h_k,m_k$, and the step order by $s_k$. The densities are nonincreasing, so each is at least $μ+(4-d)e$. Take a densest fiber of $Θ_k$ to form $F_k$. If the preceding $F_{k-1}^\perp$ strictly contains $Θ_{k-1}$, trim this fiber using the preceding regular lattice $\widetildeΘ_{k-1}$ specified below. Otherwise leave the fiber whole. The density of each $F_k$ is at least $m_k-e$ by `lem:trim`. Its normal lattice contains $Θ_k$. If this inclusion is strict, saturation gives a rank $d_k>d$. Its rank is at most three since a fiber of a rank-$a$ lattice has density at most $g^{-a}$ by fixing coordinates outside an invertible $a$-row minor, and the trimmed fiber has density above $\mu>g^{-4}$. Its max fiber density is at least $\Pr[F_k]\geμ+(3-d)e\geμ+(4-d_k)e$. By induction let $\widetildeΘ_k$ be a regular saturated containing lattice of rank at least $d_k$, with $m(\widetildeΘ_k)\ge m(F_k^\perp)-(4-d_k)e\ge m_k-(4-d)e$. This constructs the trimming lattice for the next step, and if $F_{|I|}^\perp\neΘ$ it gives the desired final lattice.

If $F_{|I|}^\perp=Θ$, let $j<|I|$ be the last strict index, or $j=d-1$ when there is none. For $j<k<|I|$ the step order $s_k$ is below $g$. Otherwise `lem:prefix` (b) would make the new coordinate constant in the fiber of $Θ_{k+1}$ containing $F_{k+1}$; its unit vector would then be in $F_{k+1}^\perp=Θ_{k+1}$ and vanish at $J$, forbidden by `lem:lattice-facts` (a). Iterating the power inequality in `lem:prefix` (b) gives
\[
 μ(m(Θ)h(Θ))^{b-1}
 \le m(Θ)^b h(Θ)^{b-1}
 \le m_{j+1}^{b}h_{j+1}^{b-1}.
\]
When $j=d-1$, $m_d=g^{-d}, h_d=1$. The bound on $γ_d^{b-1}$ in (I4) gives $m_d^{b}h_d^{b-1}\leμ(γ_d/g^d)^{b-1}$.

When $j\ge d$, let $\tilde d$ be the rank of $\widetildeΘ_j$. The set $F_{j+1}$ uses this lattice for trimming. Its normal lattice is exactly $Θ_{j+1}$, of rank $d<\tilde d$, and with largest minor on $J$ by `lem:prefix` (a). Restrictions to the first $j$ coordinates lie in the span of $Θ_j$ by the definition of the prefix lattice, hence in the span of $\widetildeΘ_j$. Apply projected count (b) with $L_{\tilde d,d}=\Lambda_{\tilde d-d}$. Since $\Pr[F_{j+1}]\ge m_{j+1}-e\ge m_{j+1}/A_{\rm inv}$ by (I4) and $m_{j+1}\geμ$, the stronger induction bound gives
\[
 m_{j+1}h_{j+1}\le A_{\rm inv}L_{\tilde d,d}γ_{\tilde d}/g^d .
\]
Also $m_{j+1}\le m_j\le\Pr[F_j]+e\le g^{-d-1}+e\leμ P_d^{b-1}$ by the rank of $F_j^\perp$ and (I4). For $d=1$, (I4) allows $2e$ in the numerator and therefore implies the same inequality. Thus (I4) gives $A_{\rm inv}L_{\tilde d,d}γ_{\tilde d}P_d\leγ_d$. Multiplying yields $m_{j+1}^b h_{j+1}^{b-1}\leμ(γ_d/g^d)^{b-1}$. Now $b>1$ and $μ>0$ give $m(Θ)h(Θ)\leγ_d/g^d$. This proves regularity and finishes the induction.

B.21 also holds verbatim at $μ_{\rm tr}$. Run the same induction with $μ_{\rm tr}$ replacing $μ$ and rank cap three. The rank-three base is B.18(c). For $d\le2$, every trimmed fiber has mass at least $μ_{\rm tr}+(2-d)e$, exceeding $g^{-4}$, so no normal has rank four. For each strict inclusion the input mass is at least $μ_{\rm tr}+(3-d_k)e$ since $d_k\ge d+1$. The recursion loses at most $(3-d)e$ including the current trimming. The base and last-strict-index inequalities use (I4) at $μ_{\rm tr}$, which follows from (I4) at $μ$ because the density denominators increase and $x/(x-e)$ decreases. These inequalities prove the same stronger regularity, which implies regularity with the original $Γ_d$.

## Amendment I4

Write $γ_1=\mathrm{gamma1\_inv}$, $γ_2=\mathrm{gamma2\_inv}$ and $γ_3=Γ_3$. These are the regularity constants at the actual cutoff $μ=θ-4ε_{\rm tr}$. The $Γ_i$ in the protected height definitions still use the intermediate cutoff $μ_{\rm tr}$ in those formulas.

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

I3 uses these inequalities for regularization. For $i=1,2$, $H_i=Γ_i/(g^iμ_{\rm tr})\geγ_i/(g^iμ)$ is exactly the consequence of the checked comparison $γ_iμ_{\rm tr}\le Γ_iμ$. This applies the protected heights to the stronger induction. The auxiliary part of I2 and I6 use these bounds for the minor tests and inverse. 

## Amendment mu_tr

```text
theta+g**(-4)
```

Set $\mu_{\rm tr}=\theta+g^{-4}$. The protected $H_3$ retains its formula, and I6 checks $H_3\le8g$. In the inverse analysis the actual cutoff is $\mu=\theta-4\varepsilon_{\rm tr}$, which is smaller than $\mu_{\rm tr}$ by I2. Both cutoffs exceed $g^{-4}$, since I6 requires $g^4\mu\ge32768$. We prove the rank-three height and regularity result using the smaller cutoff.

For any saturated rank-three lattice with max fiber mass $m\ge\mu$, use a maximal pivot prefix and the step orders $s_i>1$ from I3. Then $h=\prod_i s_i$ and
\[
 m\le g^{-3}\prod_i\frac{\lceil g/s_i\rceil}{g}.
\]
Each order is less than $g$, since any larger order supplies a factor of exactly $1/g$ and contradicts $m>g^{-4}$. Put $A=(1+g^{-1/2})^{56}$. For every order at most $\sqrt g$, $\lceil g/s_i\rceil/g\le(1+g^{-1/2})/s_i$. Suppose $h\ge g$. If every order is small, retain the shortest initial list with product at least $g$. Its length is at most 56 since its preceding product is below $g<2^{55}$ and the factors are at least two. The omitted ceiling factors are at most one, so $g^4m\le A$. If exactly one order $s$ is above $\sqrt g$, the product of the smaller ones is an integer at least $\lceil g/s\rceil$. Retain a shortest initial list of those small orders with product at least $\lceil g/s\rceil$. It has length at most 56 by the same argument. Its product cancels the numerator of the large order's ceiling factor after multiplication by $g$. This again gives $g^4m\le A$. If at least two orders exceed $\sqrt g$, their two factors alone give $g^4m\le(1+g^{-1/2})^2\le A$. In all cases $A\le(1-56/\sqrt g)^{-1}<1000005/1000000$ using $g\ge2^{49}$, a contradiction. Thus $h<g$.

For the density-height bound replace each ceiling factor by $1/s_i+1/g$. Expanding the product gives $1/h$ plus terms bounded by $(1/2+1/g)^a-(1/2)^a$ when there are $a$ nonunit orders. This is zero at $a=0$. Otherwise the mean-value bound is $a(1/2+1/g)^{a-1}/g\le(1+2/g)/g$. The first two values of the numerator are $1$ and $1+2/g$, and the ratio of successive values for $a\ge2$ is at most $(3/2)(1/2+1/g)<1$. Therefore $m\le\xi_{\rm tr}g^{-3}(1/h+1/g)$, because $\xi_{\rm tr}\ge1+2/g$. Multiply by $h$ and use $h<g$ to obtain $mh\le2\xi_{\rm tr}/g^3\le\Gamma_3/g^3$ by I4. This proves rank-three regularity. A whole max fiber has full normal equal to the input: the full normal contains the input, rank four would force density at most $g^{-4}$ by the pivot count, and inclusion of equal-rank saturated lattices forces equality. Thus the rank-three base keeps the fiber without any trimming. These arguments hold also at $\mu_{\rm tr}$ since its admitted fibers have mass above $\mu$. For $m\ge\mu_{\rm tr}$, rearrangement gives $h\le\xi_{\rm tr}/(g^3\mu_{\rm tr}-\xi_{\rm tr}/g)=H_3$.

## Amendment I6

```text
2*beta < q and beta >= beta_sis and R_tr == 18 and b == 54 and g >= 2**54 and g < 2**55 and 10000000*(N+3) <= g and H3 <= 8*g and 6000*eps_tr*g**4 >= 1 and g%4 == 0 and H2**16 < g**39 and 2000*eps_tr <= (theta-4*eps_tr) and 1000000*g**4*(theta-4*eps_tr) >= 441001 and cov3 == 2829/1000 and g**4*(theta-4*eps_tr) >= 32768 and cov2 == 300000 and is_int(beta_sis) and 1 <= beta_sis and 2*beta_sis < q and beta_sis**4 < q**3 and beta_sis*g**2*(theta-4*eps_tr) >= sqrt(N+3)*gamma1_inv and 200*beta_sis**2*g**2*(theta-4*eps_tr) >= 231*cov2*q and 70*beta_sis**3*g**3*(theta-4*eps_tr) >= 99*cov3*q**2 and H1 < g**4 and beta_sis*g*(theta-4*eps_tr) >= 67000*cov2+1480000000+200
```

Write $B_E={\rm beta\_sis}$, $C_3={\rm cov3}$, $C_2={\rm cov2}$, $e=ε_{\rm tr}$. Require $2β<q$, $β\ge B_E$, and
\[
 R_{\rm tr}=18,\quad b=54,\quad 2^{54}\le g<2^{55},\quad
 10^7N_*\le g,\quad H_3\le8g,\quad 4\mid g,\quad 6000eg^4\ge1,\quad H_2^{16}<g^{39},\quad
 2000e\leμ,\quad g^4μ\ge441001/1000000 .
\]
Require $g^4μ\ge32768$, $C_3=2829/1000$, $C_2=300000$, $B_E\in\mathbb Z$, $1\le B_E$, $2B_E<q$, $B_E^4<q^3$, $H_1<g^4$, and
\[
 B_Eg^2μ\ge\sqrt{N_*}γ_1,\quad
 200 B_E^2g^2μ\ge231 C_2q,\quad
 70 B_E^3g^3μ\ge99 C_3q^2,\quad
 B_Egμ\ge67000 C_2+1480000000+200 .
\]
The inverse theorem for the actual sampler is proved next. The exact Euclidean bounds and lift appear in msis_bound. The still stronger protected bound on $β$ in P4 supports the same reduction-time and range hypotheses. Neither the admissibility comparison E nor the inverse argument changes the security target.

### Joint inverse on the box coordinates

Write $e=ε_{\rm tr}$. Let a nonzero modular row family on box coordinates have maximum joint fiber probability $p>θ$. Zero columns can be removed. In each active prefix let $p_i$ be the maximum modular fiber mass. Conditioning the new coordinate proves $p_i\ge p_{i+1}$. Only the current prefix incurs loss: each extension starts from a fresh maximum modular fiber, using the old lattice solely to represent the rows and choose a trimming ellipsoid. We construct a regular saturated lattice of rank $d\le3$ containing the prefix row family modulo $q$ and of mass at least $p_i-4e>μ$. At the first nonzero column, the prefix is contained in $\mathbb Z$ of mass $1/g$; $γ_1\ge1$ by I4.

For an extension write each prefix row as $Bc'$ modulo $q$ in the current basis $B$ and append its last entry to obtain a coefficient vector $c$. Choose a densest longer modular fiber, trimming by the old lattice. Call the resulting set $F$, of mass at least $p_{i+1}-e$. Its image $\Phi=(B^\top r_I,r_{i+1})$ lies in the common affine equations for all the $c$, at least one of which is nonzero and defines an index-$q$ coset since an appended coefficient is nonzero. The projected count (a) of I3 and $Λ_dγ_d<qμ$ exclude affine dimension $d+1$.

Let $Δ$ have columns formed by differences of image points from a fixed point and rank $k'\le d$. Choose a maximal pivot $B_J$ of determinant magnitude $h$ and normalize by $A^{-1}$ for $A={\rm diag}(B_J^\top,1)$. All entries of $A^{-1}Δ$ have magnitude at most $T_{\rm tr}$ by I2. Every minor of $A^{-1}$ multiplied by $h$ is integral by the complementary-minor identity, obtained by appending complementary standard columns and expanding after multiplication by $A$. Cauchy–Binet gives the same property for minors of $A^{-1}Δ$. A nonzero $k'$-minor times $h$ has magnitude below $q$ by the auxiliary guard in I2, using $h d!T_{\rm tr}^d$. Since $q\nmid h$ and all $(k'+1)$ minors vanish, this proves rank $k'$ modulo $q$. The rank-zero case needs no minor. Apply the integer lifting fact of I3 to every $c$ to obtain integer annihilators of the image differences reducing to the chosen coefficients. Their pullbacks $(Bu_{[d]},u_{d+1})$ are normals to $F$ and lift all new prefix rows. This normal lattice has rank in $[1,3]$ by the pivot bound and $g^{-4}<μ$, and mass at least $p_{i+1}-e>μ+3e$. Regularization in I3 loses at most $3e$ and yields the next invariant. All domains are subsets of the same $N_*$ coordinates.

A form with zeroth coefficient zero has the independent-box law just analyzed. This applies to every zeroth-zero row of a heavy stack. The terminal normal lattice admits a short multiple of a tested kernel line by the mass–covolume estimates and the length bounds in Amendment msis_bound. Those estimates use the established lift and the certified independent-box fiber mass. The Euclidean radius $B_E$ is at most $\beta$, so the infinity norm is also at most $\beta$. Restore the zero coordinates, including coordinate zero. This proves the amended inverse theorem for every line heavy under the centered sampler.

## Amendment Ncmp

For the variable $u$ used by the bound $E$, set
\[
N_{{\rm cmp}}(u)=\frac{u(u+10)}8 .
\]
The remaining formula for $E$, the values of $u=2Q+2$ used by the proof, and the two tests in (P5) are as specified in the protected model. The new count applies to the bad events that can pay a $θ$ charge. The other pair and entry terms continue to pay for the full collection of possible coincidences.

### Coupling and bad events

Fix $M,Q$. Use an independent uniform masked string through the first target query and sample the formal-equality transcript independently of coins and $r$. Run this simulation without stopping at the analytical target-hit test. Enter distinct received expressions. In a group with $k$ assigned valid strings and $t$ classified invalid strings, the probability that a newly tested string is valid is $(q-k)/(2^{\ell_{\mathsf{lab}}}-k-t)$ by a uniform permutation of unclassified strings. Conditional on validity its exponent is uniform among the remaining $q-k$ field values. Share the validity bit between the simulations as long as the assigned counts agree. The simulator retains internal validity bits even when a failed multi-input call does not distinguish invalid positions in its public output. The adversary receives only the actual oracle response. Introduce a fresh variable only for a valid guessed operand, add formally new results, and assign each result a uniform remaining label. Each call adds at most three expression entries. Assign independent uniform exponents to valid symbolic guesses, using the same value for the evaluated run if free and redrawing uniformly from unused values otherwise. This yields the exact random injection law up to the first coincidence. The transcripts agree up to the first coincidence of formally distinct entries in one group. A resampled guess is already a bad coincidence. A good later collision cannot introduce a fresh guess and is marked by the result and old entry. Initial collisions receive the initial mark. Before any collision, a charged target query is a known target entry with a bad expression: an unassigned entry would give the guess mark. Thus every charged first mark belongs to the union of bad noninitial collisions and bad target-value events.

For a guess-dependent expression $D$ (a collision difference or a key entry), a nonzero guess coefficient is constant or a formally nonzero source expression, since only pairings multiply sources. The latter is nonzero after clearing at fixed $r$ by the source view and $\epsilon_f<1$. The event polynomial has degree at most $d_f+1$, including pure guess products of cleared degree at most eight. Independent coin supports of size at least $q-D_{\rm QAP}$ bound its root probability by $\epsilon_f$. Here $D_{\rm QAP}=D$ of Amendment D. Guess-free source differences cost $\epsilon_f$ by the source view. For guess-free target events the view bounds coincidence by $\epsilon_f$ unless there is a formal identity $D=\chi\kappa$ at the given $r$, where $\chi=0$ for a collision and 1 for a key. Such an identity for a formally distinct pair or a nonformal key has a nonzero fixed stack. A bad stack is light, so its fiber costs at most $\theta$.

### Counting the light-stack charges

Only guess-free target events incur $θ$. At call $j$ the later entry of such a collision is the result; a fresh operand introduces its own variable. The earlier entries include at most two received, $j-1$ results, and pure guessed variables. At most one of the latter can have a guess-free difference with the result, since the difference of two distinct guess variables is nonzero. Thus at most $j+2$ comparisons can cost $θ$. Target entries that are guess-free must be received or results, at most $Q+2$. Their total with comparisons is $\sum_{j=1}^Q(j+2)+Q+2=u(u+10)/8-1$.

The full count for all other bad events is bounded by the number of pairs plus the number of entries in a table of at most $L+3Q$ entries, and hence by $\binom{L+3u}{2}+L+3u$. The pair count may overcount comparisons between different groups, which only increases the bound. Combining the union bounds establishes the amended charged-mark estimate
\[
 \Pr[\text{charged first mark}]
 \le N_{{\rm cmp}}(u)(θ+ε_f)
       +(\binom{L+3u}{2}+L+3u)ε_f .
\]
This bound holds for each $M$.

### Generic ledger and scope of the amendment

The amended $E$ has nonnegative coefficients and degree two: $N_{\rm free}>0$ and $L\ge1$ give this also for the expanded binomial term. Thus $E(2Q+2)-(Q+1)/2^\lambda$ is convex. By P5 it is nonpositive at $Q=0$ and at $Q=2^\lambda-1$, so it is nonpositive throughout. At $U=2^{\lambda+1}$ the change in $N_{\rm cmp}$ is $U^2/8+5U/4-3>2^{2\lambda-1}$, and all other terms in $E(U)-E(2)$ are nonnegative. P5 therefore gives $\theta<2^{1-2\lambda}$. Also $E(2)\ge24\epsilon_f$ gives $\epsilon_f<1$.

Only the charged-mark union bound uses this count. The factor-one-half lemma uses uniform-mask coupling, initial and guessed marks use received comparisons and unassigned-label uniformity, and the reduction uses the degree, gradients, rank and short-vector bounds. None depends on the count. For $f_i=\Pr[\mathsf{Tgt}\wedge\mathsf{Fail}\mid b=i]$, Targets bounds $f_i\le(Q+1)/2^\lambda+s_i$. The factor-one-half lemma bounds successful guessing with failed extraction by $1/2+(f_0+f_1)/4$. For the common running time $t_R=t+O(Q+d_RQ_H+\mu)+\operatorname{poly}(D,\log q)$, each $s_i\le\operatorname{Adv}^{\rm MSIS}(t_R)$. Thus the error corollary gives $(Q+1)/2^{\lambda+1}+\operatorname{Adv}^{\rm MSIS}(t_R)$ at that extractor time. Outside the budgets probability at most one gives the corollary's trivial error $1/2$.

## Amendment D

The external system $S$ and its number $N$ of Boolean unknowns are fixed. Internally extend an assignment with three auxiliary Boolean coordinates $\mathsf b_1,\mathsf b_2,\mathsf b_3$, all unconstrained except for their Booleanity. Put $N_*=N+3$. The extended assignment vector has $N_*+1=N+4$ coordinates including the homogeneous coordinate zero. Every witness of the external system has all eight extended tags, and projecting any extended witness onto coordinates zero through $N$ gives an external witness. The encoding uses no tag as an extra condition on the external system.

Use $N_*+1$ distinct Booleanity points $d_0,\ldots,d_{N_*}$, a distinct key point $\rho$, and the same $n_{\mathsf c}$ cosets of size $\nu$ for the external constraints. Hence $D=N+5+\nu n_{\mathsf c}$. The finite setup selects $n_{\mathsf c}$ distinct order-$\nu$ cosets and $N+5$ unused singleton points inside $\mathcal H_M$ of order $M=2^{22}$, available by C3. There are $M/\nu=2048$ small cosets to choose from and $M-\nu n_{\mathsf c}=729088$ unused singleton positions. Any such arrangement has the same finite counts; there is no larger-block condition. The public constraint and term labels fix which raw point-value records are used in each position. For an externally supplied labelled record, setup can use any arrangement inside the stated subgroup, keep the raw vectors and apply the corresponding $Z_0$ factors. Every constraint sum divides out precisely those factors, so its predicate is unchanged. If the evaluation points are externally prescribed in the field, the same scheme uses them directly with general interpolation instead of the subgroup FFT; the polynomial identities and correction arrays do not require subgroup membership beyond the constraint coset definition.

 At $d_0$ set $A=0,B=e_0$. At $d_i$, $i>0$, set $A=e_i-e_0,B=e_i$, including the three new Booleanity points. Fix a public primitive eighth root $\omega_8$ in the scalar field, which exists because $8\mid q-1$. Set $c_*=(\omega_8+\omega_8^{-1})^{-1}$; indeed $(\omega_8+\omega_8^{-1})^2=2$ since $\omega_8^2+\omega_8^{-2}=0$. At $\rho$ set $A=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$ and $B=c_*(e_{\mathsf b_1}+e_{\mathsf b_2}-e_0)$. On the constraint cosets keep the protected evaluations, extending those linear forms by zero in the tag entries. The coordinate polynomials are the unique interpolants of degree below $D$. Store their sparse point-value descriptions rather than a dense coordinate-by-degree table. Define $Z_0$ to vanish at all $d_i$ and $\rho$, $Z$ at every evaluation point except $\rho$, $Z_*=(X-\rho)Z$, and $L_\rho=Z/Z(\rho)$. Thus $Z_*=Z_0Z_{\mathcal K}$, where $Z_{\mathcal K}=\prod_t(X^\nu-\delta_t^\nu)$ is the monic coset vanishing polynomial.

Here is the QAP criterion under this setup. For a symmetric $W$, $P_W=A^\top W B$ takes values $0$ at $d_0$, $W_{ii}-W_{0i}$ at $d_i$ with $i>0$, and $c_*^2(W_{\mathsf b_1,\mathsf b_1}+W_{\mathsf b_2,\mathsf b_2}+2W_{\mathsf b_1,\mathsf b_2}-W_{0,\mathsf b_1}-W_{0,\mathsf b_2})$ at $\rho$. Once the Booleanity tests hold, this last expression equals $W_{\mathsf b_1,\mathsf b_2}$, using symmetry and $2c_*^2=1$. On each constraint coset $P_W/Z_0$ is the list of terms in that constraint's quadratic test. Let $R_W$ be the polynomial of degree below $\nu n_{\mathsf c}$ interpolating these coset values. The sum of $X^a$ on $\delta_t\mathcal G$ is zero unless $\nu\mid a$, in which case it is $\nu\delta_t^a$. Among degrees below $\nu n_{\mathsf c}$, the multiples of $\nu$ give an invertible Vandermonde matrix in the distinct $\delta_t^\nu$. Consequently all coset sums vanish if and only if $R_W$ omits all divisible powers. Under the Booleanity and constraint tests, $P_W-W_{\mathsf b_1,\mathsf b_2} L_\rho-Z_0 R_W$ vanishes at every evaluation point. It is therefore divisible by $Z_*$, with quotient degree below $D-1$ from $\deg P_W\le2D-2$. Equivalently $P_W-Z_0R_W$ is divisible by $Z$ with quotient degree below $D$. Conversely, either such identity with an allowed $R$ implies the Booleanity values and the coset sum tests by evaluation, and $R$ is the unique interpolated remainder. In the key identity, evaluation at $\rho$ gives exactly the specified corner $W_{\mathsf b_1,\mathsf b_2}$. For a witness vector $v$, these identities apply to $vv^\top$, with $P_v=A_v B_v$ and key corner $\mathsf b_1\mathsf b_2$.

The new key evaluation has $A(\rho)=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$, which together with $A(d_i)=e_i-e_0$ for $i>0$ spans all form coordinates: the differences span the hyperplane of coordinate sum zero and $A(\rho)$ has coordinate sum $2c_*\ne0$. The vectors $B(d_i)=e_i$ are still a basis. These properties, the QAP criterion and the updated $D$ are the only changes in the generic comparison and coincidence arguments, explicitly used in C7. The point descriptions consist of the nonzero input terms and $O(D)$ point data. For evaluation of all coordinate polynomials at a scalar off the point set, tabulate the $D$ Lagrange weights there and accumulate the listed nonzero coordinate entries times their weights. For a witness, accumulate the point values of the two scalar witness polynomials and interpolate only those two polynomials, not the coordinate table. The same subgroup interpolation and vanishing-polynomial algorithms therefore give $O(|S|+D\log D+\log q)$ setup and the claimed scalar polynomial work with these point sets. The three extra Booleanity evaluations and the key evaluation add only a constant number of nonzero coefficients. The score still uses the fixed original nonzero-coefficient charge.

## Amendment ell

Set $\ell=\lceil N/\mathrm{pack\_digits}\rceil+3+\mathrm{unused\_cols}$. Here the pack width is $d=4103$. Pack every exterior coordinate once into the first 96 live words, padding the last with zeros. Put each of the three tags in the unit slot of its own live word. Reserved inactive positions receive zero. The homogeneous column is independent. The nonhomogeneous coefficient map is injective, preserves the maximum and Euclidean norms, and commutes with field reduction and linear combinations. A form-kernel vector has $v_0=0$, and its live vector is annihilated by the programmed challenge matrix. Conversely the same equations force all form coordinates to vanish. The full seed has the padded width used in C5; the SIS kernel tests and the extracted solution use exactly the active challenge of msis_cols.

## Amendment C6

The complete replacement predicate in the protected evaluator’s expression language is

```text
n >= 18 and n%2 == 0 and seed_mode == 1 and n <= 4800 and is_int(seed_degree) and 2 <= seed_degree and seed_degree <= 128 and n%(2*seed_degree) == 0 and (((((q%(n/seed_degree))**seed_degree)%(n/seed_degree))-1)**28)%(n/seed_degree) == 0 and 2*n <= D and Delta >= n+3 and (2*(19/100+(2*(N+3)+2)/2**49)<39/100 and (1+39/100)/4<441001/1000000 and (1310745917-547199683)/1857945600+2*(23/10)**10/3628800+10/2**49<441001/1000000 and (904843-385397)/1290240+(13/10)**7/5040+10/2**49<441001/1000000 and 5/12+10/2**49<441001/1000000 and max(7/10,3/4,5/6,259723/322560+2*(13/10)**7/5040)+(4*(N+3)+28)/2**49<441001/500000 and 336*(1+2/10**7)**6<(55/3)**2 and (7/2)*(55/3)<65 and 4*(55/3)<74)
```

Require $18\le n\le4800$, $n$ even, ${\rm seed\_mode}=1$, $s_0={\rm seed\_degree}$ integral with $2\le s_0\le128$, $2s_0\mid n$, $2n\le D$, and $Δ\ge n+3$. Put $r_H=n/s_0$, an even integer. Require $r_H\mid(q^{s_0}-1)^{28}$. This is the C6 residue test. It ensures that every prime divisor of $r_H$ divides $q^{s_0}-1$. The one-variable field below has degree $n=kd_R+{\rm form\_pad}$, with coefficient positions supplied by Amendment n. The even degree supplies the half-turn and the needed rank of the key-weight quadratic. Set $e=1$, $F_0=\mathbb F_q$, and $Q=q^{s_0}$.

The fixed shape is $s_0=114$, $r_H=36$. The fixed prime has remainder $1$ modulo 36. Thus $Q=q^{114}\equiv1\pmod{36}$, which in particular gives $v_2(Q-1)\ge2$ for the lifting calculation below. Choose the first monic degree-$s_0$ polynomial $F$ in residue order passing $X^{q^{s_0}}=X\bmod F$ and $\gcd(X^{q^{s_0/l}}-X,F)=1$ for primes $l\mid s_0$. These ensure simple factors of degree dividing $s_0$ with none of proper degree. Such a polynomial exists because the proper subfields of $\mathbb F_{q^{s_0}}$ have union of size at most $s_0q^{s_0/2}<q^{s_0}$. In $K=\mathbb F_q[X]/(F)$ select the first $c_H\ne0$ passing $c_H^{q^{s_0/l}}\ne c_H$ for primes $l\mid s_0$ and $c_H^{(Q-1)/p}\ne1$ for primes $p\mid r_H$. Cyclicity gives proportion $\prod_{p\mid r_H}(1-1/p)>1/4$ for the order tests, and the subfield exclusions cost at most $s_0q^{s_0/2}<(Q-1)/16$. The selections are fixed public precomputation.

Write $o=\operatorname{ord}(c_H)$ and let $t^{r_H}=c_H$. The relation $m/\gcd(m,r_H)=o$ for $m=\operatorname{ord}(t)$ gives $m=r_Ho$, since $v_p(o)=v_p(Q-1)>0$ at primes $p\mid r_H$. For such primes, $v_p(Q^j-1)=v_p(Q-1)+v_p(j)$. For a prime-power step expand $(1+u)^p$; $pu$ has unique minimal valuation since $v_p(u)\ge1$, and $v_2(u)\ge2$ at two. For exponents prime to $p$ the geometric factor is a unit. This proves the formula by iteration. Thus $m\mid Q^j-1$ exactly for $r_H\mid j$, and the degree over $K$ is $r_H$. Since $t$ generates $c_H$ and hence $K$, the total degree is $n$. Its monic polynomial $P_T(T)=P_c(T^{r_H})$ uses the conjugate product $P_c$ of $c_H$. At $j=r_H/2$ the valuations give $m/2\mid Q^j-1$ and $m\nmid Q^j-1$, so the half-turn maps $t$ to $-t$. The reduced $V$ therefore has even powers only.

For $b_j=q^j\bmod r_H(Q-1)$, the reduced $j$th Frobenius of $T^a$ is $c_H^{\lfloor ab_j/r_H\rfloor}T^{ab_j\bmod r_H}$, expanding the coefficient in the base powers of $c_H=T^{r_H}$. This formula follows from $t^{r_H}=c_H$ and $c_H^{Q-1}=1$. It yields at most $s_0$ monomials in one residue. Consecutive quotients increment by $\lfloor b_j/r_H\rfloor$ or one more, so two powers for these steps cost $O(\log q)$, then generating all representatives and evaluating them takes $O(n)$ for bounded $s_0$ with the powers of the evaluation point available. These coefficients feed the same ring transpose circuit. The coefficient kernel and all three field projections remain those of this monomial form.

The rational comparisons in the predicate are additional guards. The dense height and covariance estimates use the indicated I6 bounds.

## Amendment C7

```text
base_degree == 1 and base_left == 1 and base_right == 1 and scalar_rel == 1 and K1 == 114 and K2 == 18 and 2*K1*K2 == n and mask_stride == 18 and q%36 == 1 and C_mask == 49241
```

Require $\mathrm{base\_degree}=\mathrm{base\_left}=\mathrm{base\_right}=\mathrm{scalar\_rel}=1$, $K_1=114$, $K_2=18$, $2K_1K_2=n$, $\mathrm{mask\_stride}=18$, $q\equiv1\bmod36$ and $C_{\rm mask}=49241$. Put $e=A_H=B_H=1$ and $h=n$. In C6's degree-114 base field write $U_0=T^{36}=c_H$ and let $H$ be the subspace of elements of degree at most 57 in $U_0$. It has dimension 58. Put $\tau_F=σ^{n/2+1}$. For each $0\le j<36$, $\tau_F(T^j)=T^j a_j$ with $a_j\ne0$ by $q\equiv1\bmod36$. The dimension formula for $H\cap(a_j\tau_F|_K)^{-1}H$ gives at least $116-114=2$. Fix its first nonzero echelon vector $r_j$ in the base power basis, using $r_0=1$. Set $R_j=T^j r_j$ and $L_a=T^{36a}$ for $0\le a<114$. A superscript plus is the reduced representative of $\tau_F$.

For each residue modulo 36 the 114 products $L_a R_j$ in it are a basis because they are the base power basis multiplied by $r_j\ne0$. E/O use the even/odd $j$, respectively, and V reuses the even $j$. Expand $U=zσ^{n/2-1}(z)$ and $V=zσ^{n/2}(z)$ in these product bases to obtain the weights. Each scale has independent right digits and cell products modulo $P_T$. The key basis element is one. To extract weights multiply the component in each residue by $r_j^{-1}$ with three fixed polynomial products of length at most 227. First multiply by its fixed inverse representative. Then reverse the high coefficients and multiply by the precomputed reciprocal of the reversed monic modulus, truncating to 113 to recover the reversed quotient. Subtract the quotient times the low $s_0$ coefficients of the fixed modulus and keep only powers below $s_0$. Each fixed product and its transpose are charged as below. The V list uses only the 18 even residues. Both left degrees are at most 4068, both right degrees at most 2087, and the V degree at most 2086. Cache all C7 tables.

Each of the three fixed polynomial products uses ordinary coefficient convolution. Both inputs are supported in at most 121 coefficients. Multiply every coefficient pair under the standard scalar multiplication tariff, and add it at the corresponding degree. This needs at most $121^2$ products per convolution, including the product by the fixed reciprocal and the product by the low-modulus part. The reverse, padding and truncations are coefficient manipulations. Each multiplication by a fixed field constant is charged fully. The transpose of this fixed linear circuit reverses each linear operation, including every scalar multiplication, and has the same product bound. Thus one coordinate conversion or its transpose uses at most $K_{\rm conv}=3\cdot121^2=43923$ products per residue.

### Factor masks and publication

Use the centered sampler in I2 in the internal dimension and the following independent scalar coins. The evaluation coin $υ$ is uniform nonzero, the scalars $π,s_{\mathrm U},s_{\mathrm V},ζ_0,ζ_1,ζ'',η,Ω_{22},α$ are independent uniform nonzero, $Ω_{12}$ and the coordinates $y_i$ are independent uniform scalars, and $τ$ is uniform off the evaluation points. Sample $ε$ uniformly from the field excluding $0,-1$. The three derived scales are $(η_1,η_2,η_3)=η(1,ε^2,ε^4)$. The primitive coins just listed have independent ranges. Use the ordinary and conjugate digits just defined. Write $z_-,z_\circ,z_+$ for the reduced vectors of linear form coefficients at Frobenius powers $n/2-1,n/2,n/2+1$, respectively, evaluating at $υ$ when used as scalars. Set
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
and on V use $R_{\rm leg}(υ)(η_3 z_+-η_1 z_-)$. For every input coordinate $i$ including tags, use the left row $π_a(y_i,A_i(τ))$ and the right column $(s_{\rm leg}(r_i+A_i(τ))+\vartheta_{{\rm leg},i}, s_{\rm leg}(B_i(τ)-y_i))^\top$. Multiply each left row on the right by the hidden-basis matrix with rows $(1,Ω_{12})$ and $(0,Ω_{22})$, and each right column on the left by its inverse. Use the resulting raw coordinate exponents for G1 and G2 and the raw Y exponent vector $(ζ'' y_i)_i$. Publish these coordinate exponents and the G2 search bases $[s_{\rm leg}]_2$. There is one right sector and there are no alpha-scaled source-group inputs. Keep the public target-group element $[α\kappa]_T$, with independent $α$, and the seed and masked message. This slot preserves the protected overhead count. The decryption algorithm does not require this target-group input.

### Published factor coordinates

Publish all $N+4$ coordinates of each raw factor and of Y, one source element per coordinate. The common-direction array of n1 uses the $N+1$ ordinary and homogeneous coordinates. The witness sums are their ordinary inner products with the chosen tag variant. In the generic view each received record has exactly the raw exponent just defined, so the coefficient comparisons and recoveries below apply directly on the $N+4$ input positions. In particular the number of initial labels is the published count, and each initial extraction sketch is the sketch of that very coordinate.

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

The product degrees are at most $4068+2087=6155$, also when either or both legs are conjugated. Thus the even quotients have length at most 6155 and the odd lists at 1 and 3 have length at most $6155+n=10259$. At 5 the V degree discount leaves 10258 slots.

Publish G2 lists with exponents $(πη/ζ'')ε^iυ^a$ for consecutive $a$ starting at zero, multiplied by $P_T(υ)$ only for even $i$. Lengths are $6155,10259,6155,10259,6155,10258$, summing to $C_{\rm mask}=49241$. Take the coefficients of $M_i/P_T$ for even grades and $M_i$ for odd grades. Their signed MSM paired with the witness-summed Y removes the exact mask. The $υ$ degree is at most $3n-3$. In the formal view the even lists affect the three separate ties only by multiples of $P_T$. Monic divisions and digit sums use $O(s_0n)$ operations and the polynomial products $O(n\log n)$ at fixed $s_0$.

### Scored encryption arithmetic

This accounts for all arithmetic of the admitted finite mode. Write $S_{\rm nz}$ for the number of nonzero point coefficients traversed in preparing the QAP exponents, to which the benchmark assigns $2^{30}$. We show at most $S_{\rm nz}+3m$ variable scalar multiplications in that cost convention.

At $υ$, C6 gives 36 blocks of side $s_0\le121$ per non-half-turn map, since Frobenius permutes the relative residues. The two maps use ordinary matrix-vector products, with one product for each of the entries of each block, for at most $2\cdot36\cdot121^2=1054152$ scalar products. The half-turn uses signs. Form the two table values for the scaled forms
\[
 A'=η_3(η_1 z_\circ+η_2 z_+),\qquad
 B'=η_1(η_2 z_-+η_3 z_\circ).
\]
Precompute the three products of the two distinct $η$ scales that occur on the right. Thus evaluating the combined tables still uses at most four products per form coordinate. Their packed coefficient outputs have the same scales. Their difference $C'=A'-B'$ equals $η_2(η_3 z_+-η_1 z_-)$.

There is one native row. Pulling both linear functionals back through $E^{-1}$ costs at most $2U_d$ products in total. Each native coordinate is then multiplied by its corresponding seed answer for each of the $c_a+1$ contributing columns and each functional, costing $2d(c_a+1)$. Each ordinary word is converted to its basis dual by $E^\top$, costing $2U_d(c_a-3)$ products. For each of the three unit-only tag words, applying $E^\top$ and selecting its unit coordinate is simply a sum since $E(1)$ is all ones. The homogeneous column is also unit-only, with the additional slot-zero value $f(1)$ from the separate coefficient-zero position. Thus the operand layout takes at most $W=2d(c_a+1)+2U_d(c_a-2)$ products. Inactive positions have no contribution. This computes the two packed functionals.

For each input bit the resulting two scalar rows are $A',B'$, since $E$ preserves products and hence the pullback on the digit $b_t$ is the value of the functional on the matrix column multiplied by that digit. The fixed scale allowance covers the additional homogeneous values.

Partition the QAP roots into the $N+5$ Booleanity and key singleton factors and $n_c$ constraint cosets. Their vanishing factors at $τ$ are respectively $τ-p$ and $τ^ν-a^ν$ for a coset represented by $a$. Compute $τ^{2^j}$ for $1\le j\le11$ by successive squaring. On the list of $b=N+5+n_c$ factor values, ordered with singletons first, use prefix and suffix products to get their product and their outer complements. Prefix values through the singleton group and the whole list give $Z_0(τ)$ and $Z_*(τ)$. A first value and an end complement can be copied without multiplying by one. The full prefix uses $b-1$ products, the suffix excluding its unused first product uses $b-2$, and the $b-2$ interior complement products supply the rest. At a coset node of size $2^j$, split it into its two child cosets of size $2^{j-1}$. Each child's vanishing evaluation is the precomputed power $τ^{2^{j-1}}$ minus the corresponding public power of a representative. The two child complements are the outer complement at the parent times the sibling vanishing evaluation. With two multiplications per internal node of a $ν$-leaf tree, this provides all $Z_*(τ)/(τ-p)$ using $2(ν-1)n_c$ products after the outer pass. At $ρ$ the complement is $Z(τ)$. The sum of all products is at most $3b-5+11+2(ν-1)n_c=2D+N+n_c+11$, which fits the $2D+N+n_c+16$ term. The public QAP coefficients at $p$ are encoded with the fixed multiplier $1/Z_*'(p)$. Multiplying an encoded point coefficient by its cofactor now makes the exact Lagrange contribution with one multiplication. At each ordinary $d_i$ charge every coefficient product in its input, including all three signed contributions. Thus the original point coefficients take at most $S_{\rm nz}$ multiplications. The 14 new nonzero tag and key coefficients and the fixed overhead are covered by 2099. The total is at most $S_{\rm nz}+W+V\le S_{\rm nz}+3m$. All scalars here are over $\mathbb F_q$.

The source factors use the $N+4$ homogeneous, ordinary and tag coordinates directly. Their forms are scalar linear combinations of coordinate vectors. The QAP, sequence and common-direction work use their separate counts.

G1 uses at most $(2K_1+2)(N+4)$ products. Share $A_i+(Ω_{12}/Ω_{22})y_i$ per coordinate and multiply by the precomputed $Ω_{22}π_a$ for the second left factor. The first factor and Y use one product per entry. For G2 set $U_i=B_i-y_i$ and use three shared products per coordinate for $V_i=r_i+A_i-(Ω_{12}/Ω_{22})U_i$, $V'_{{\rm U},i}=η_3s_{\rm U}V_i+A'_i$ and $V'_{{\rm V},i}=η_2s_{\rm V}V_i+C'_i$. The E/O first factor is $aV'_{{\rm U},i}+bB'_i$ with $a=R_{\rm leg}(υ)/η_3$ and $b=-ε^{-1}R_{\rm leg}^+(υ)/η_1$. Compute it by
\[
 (a+B'_i)(b+V'_{{\rm U},i})-ab-B'_iV'_{{\rm U},i}.
\]
Share $ab$ per leg and $B'_iV'_{{\rm U},i}$ per coordinate across all $2K_2$ E/O legs. The remaining product costs $2K_2$ per coordinate, V first factors use $(R_{\rm leg}(υ)/η_2)V^\prime_{{\rm V},i}$ at $K_2$ products per coordinate. All legs use $(s_{\rm leg}/Ω_{22})U_i$ as their second factor at $3K_2$ products per coordinate. Including four shared per-coordinate products, G2 costs $6K_2+4$ per coordinate. Retain the original $2K_2$ scale products and add $2K_2$ for the leg products $ab$. The reserved combined per-coordinate budget is $2K_1+6K_2+7$. All emitted exponent formulas are preserved.

### Reused scale factors for the published source exponents

For n1, obtain the tag Lagrange values from the third tag and by subtracting $c_*L_ρ$ from the first two tags. Reuse $L_ρ$ from key formation. Multiply the corrected ordinary $A+B$ sums by $ζ_0/U(τ)$, for $N+1$ products. Each fixed quotient needs at most two numerator products, one scale and one shifted product. The shared inverse scale, two products for $U$, two new right scales, their shared scale and $c_*L_ρ$ fit the remaining 100. Charge the two right lists' per-entry products in their correction slots.

The fixed Frobenius and power work uses $1054152+4n+3n$ products. With both digit evaluations ready, each left leg uses three products for the conjugate digit scale, $π$ and $Ω_{22}π$. Each right leg uses at most four for $s_{\rm leg}$, its ratio with $Ω_{22}$ and the remaining scales. The E/O vector scales are charged in the right-factor bound. The remaining common scale ratios require at most twelve products, outside inversions. Each $γ_c$ costs one. These scale tables cost at most $10(2K_1+3K_2+A_c)<35n$. The compiled short digit evaluations use at most $36\cdot61<n$ products and the left evaluations already use the compiled Frobenius table.

Power $(τ^ν)^{Δ/ν}$ using at most 508 products. The regular constants use this step, one initial scale and $J-1$ updates. The two sparse constants use their cached inverse and two products. Together these cost at most $J+510<2J+600$. Horner for the form modulus costs $n$. The extra $\varepsilon$ powers, mask scales, key factor and combination of grade constants need at most $4+2+3+16$ more products. The fixed bound is $1054152+54n+12J+700\le1054152+60(n+J+1)$. Up to ten inversions, including $Z_*(τ)$ and $U(τ)$, fit 10000 products.

### Fixed target arithmetic for encryption

Use the native BN254 target routine for the two target exponentiations, including the key and the independently masked target. For its inversion identity put $A=147946756881789318990833708069417712966$ and $p=q+A$. Direct multiplication gives $A^4-A^2+1$ divisible by $q$; multiplication by $A^2+1$ gives $p^6\equiv-1\pmod q$. Thus the ordinary target inversion identifies the same inverse as the native $p^6$ Frobenius. Neither a new field representation nor a different target multiplication circuit is used. For an upper ledger bound, the ordinary degree-two, degree-three, degree-two tower product uses at most 5, 11 and 5 lower-field products respectively, counting every reduction by a fixed tower factor as a lower-field multiplication. These counts come from all coefficient pairs and at most 1, 2, and 1 degree reductions respectively. Thus 1024 base-field products per full target multiplication is a conservative upper bound. Binary scalar multiplication of an exponent below the group order uses at most 508 full target multiplications. The two exponentiations therefore fit $2\cdot508\cdot1024<1100000$. The separately protected target-search and pairing tariffs retain their given values.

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
 \mathsf E=\sum_{a,b}D_{ab} a b+D_Kα\kappa .
\]
The coefficients are fixed scalars. Source exponents omit $α$. The factor $ϖ=Ω_{22}ζ_0ζ_1ζ''ε$ clears all denominators in every paired product. For degree accounting put $e_*=1$, since C6 admits the bounded seed branch. The degree of $π_a$ is at most $n+e_*$: the ordinary and conjugated left degrees are each at most $n-1$ and the two independent scalar factors are $π,ε$. The QAP factors have degree below $D$, and the hidden-basis matrix supplies at most one further factor. The sparse and shifted G1 powers have degree at most $D$ including scale, and the Y exponent has degree two. The fixed degree bound for G1 is therefore $d_1=D+n+2+e_*$. The degree of $γ_c$ is at most $n+2195+2$ by the right degree. The key scale still has degree three.

Sparse multipliers have degree at most $D+2$, giving cleared degree at most $D+n+2195+8\le2D+n+6$ since $2195<n$ and $2n\le D$. Amendment D uses $N+4$ points $d_i$ and one additional point $ρ$, so $Z_0$ has degree $N+5$. Thus the regular multiplier $Z_0(τ)τ^{j∆}$ has degree at most $(J-1)∆+N+5$. C5 bounds that degree plus $2195$ by $2D-2$. Add the cell scale and the four remaining clearing factors to get at most $2D+n+4$. Raw right factors before masks have cleared degree at most $D+2195+6$. Each right-mask term has degree at most $2n-2$ in $υ$ and scalar factor $ηε^i$ for $0\le i\le4$, so its degree after clearing is at most $2n+8$. A cancellation basis has $υ$-degree at most $3n-3$ and scalar factor $πηε^i/ζ''$ for $0\le i\le5$. Cancelling the denominator with the clearing factor leaves degree at most $3n+8$ in total. Search bases have cleared degree at most $n+5$. Since $2n\le D$, all G2 exponents after clearing fit $d_2=2D+n+6+2e_*K_2$. The cleared key terms fit $D+8$. The product degree before a guessed-operand factor is at most $d_1+d_2=3D+2n+8+e_*(2K_2+1)$. By C5, $K_1\ge K_2+1$. Thus this bound is at most $d_f=3D+2n+2K_1+7$. The extra guess factor of degree one and all listed separate bounds fit $(q-D)ε_f$ by its protected formula. The search coordinates enter only linearly, within the same degree bounds.

For any fixed $r$, the valid scalar coin sets are independent with sizes at least $q-D$, including the two exclusions on $ε$ and the $D$ exclusions on $τ$. The clearing factor is nonzero there. The product-set bound proved in Targets shows that an identity holding on all valid coins is a polynomial identity after clearing, because $d_f<q-D$ by P5 and $ε_f=(d_f+60)/(q-D)$. A nonidentity has coincidence probability at most $d_f/(q-D)\leε_f$. At an identity $\mathsf E=χ\kappa$ the coefficient of $α$ gives $D_K=0$, since $\kappa$ is a nonzero polynomial. All stack comparisons henceforth use only the plain factor sector.

Write the two transformed left exponents as $F_1^{a,i}=π_a y_i$ and $F_2^{a,i}=π_a(Ω_{12}y_i+Ω_{22}A_i)$. The right exponents are
\[
 H_1^{{\rm leg},j}=ℓ_{{\rm leg},j}
       -(Ω_{12}/Ω_{22})s_{\rm leg}(B_j-y_j),\qquad
 H_2^{{\rm leg},j}=s_{\rm leg}(B_j-y_j)/Ω_{22},
\]
where $ℓ_{{\rm leg},j}=s_{\rm leg}(r_j+A_j)+\vartheta_{{\rm leg},j}$ is independent of the hidden basis. No other G2 input contains a hidden-basis variable. For any G1 input $a$ denote its evaluation at $Ω_{22}=0$ by $\widetilde a$; for $F_2^{a,i}$ this is $Ω_{12}F_1^{a,i}$. Take the part of the Laurent identity with $Ω_{22}^{-1}$ and positive degree in $Ω_{12}$. Cancel its common factor $-Ω_{12}/Ω_{22}$. The resulting identity is
\[
 \sum_{a,{\rm leg},j}δ_{a,{\rm leg},j} \widetilde a s_{\rm leg}(B_j-y_j)=0,
\]
where $δ_{a,{\rm leg},j}$ is the coefficient of the pair with $H_1^{{\rm leg},j}$, subtracting the matched coefficient of $F_2^{a,i},H_2^{{\rm leg},j}$ if its G1 input is $F_1^{a,i}$. This follows because only a second left coordinate produces a positive $Ω_{12}$-degree when paired with $H_2$. Substitute $y_i=B_i(τ)+z_i$ with independent indeterminates $z_i$. Then $B_j-y_j=-z_j$, so the coefficient of $z_{j_0}$ is $-\sum_{a,{\rm leg}}δ_{a,{\rm leg},j_0}s_{\rm leg}\widetilde a(B)$ and is zero. Any $z_i$ term of $\widetilde a(B+z)$ contributes degree two, hence cannot enter. The fixed index is $j_0$; no factor $B_{j_0}$ remains.

Separate the left types $1,ζ_0p(τ),ζ_1τ^v,ζ''B_i,π_a B_i,Ω_{12}π_a B_i$ by the indicated scalar degrees. In the first four types the right basis distinguishes legs by scale and digit. Distinct $τ^v$ and the $B_i(d_j)=\mathbf1_{i=j}$ separate their coefficients. In the $ζ_0$ type this instead gives the zero weighted polynomial in $τ$ for each leg and coordinate; these left inputs themselves are independent of $y$ and the hidden basis, so their aggregate first-right pairing is identically zero. In the last two types take the constant in $ε$: independence of $πs_{\mathrm X}L_aR_{\rm leg}$ separates the cells and $B_i(d_j)$ separates coordinates. Thus matched coefficients agree and every unmatched first-right sum vanishes for all coins and $r$.

After this cancellation, the matched pair $F_1H_1+F_2H_2$ is independent of the hidden basis: it is $F_1\ell+\pi_a A_i s_{\rm leg}(B_j-y_j)$. Other pairs with $H_2$ have $\Omega_{22}^{-1}$ and no positive hidden-basis power. An unmatched $H_1$ contributes zero as just proved. Thus the remaining positive hidden-basis terms come only from $F_2$ paired with hidden-basis-free right inputs. In degree one in $\pi$ and degree zero in $\zeta_0,\zeta_1,\zeta''$, these inputs are exactly the generator and the search bases: corrections have an inverse $\zeta_0$ or $\zeta_1$, and cancellation bases have $\pi/\zeta''$.

Write $K_{ai}=D_{F_2^{a,i},1}+\sum_{\rm leg}D_{F_2^{a,i},s_{\rm leg}}s_{\rm leg}$. The coefficients of $\Omega_{12}$ and $\Omega_{22}$ in that class must both vanish, giving $\sum_{a,i}\pi_a y_iK_{ai}=0$ and $\sum_{a,i}\pi_a A_i K_{ai}=0$. In the first relation take each $y_i$ coefficient and the constant term in $\varepsilon$. The generator part has degree zero in the independent $s_{\mathrm X}$ scales, and the search part has degree one. Independence of $L_aR_{\rm leg}$ gives every search coefficient zero. Independence of $L_a$ follows by multiplying a relation by any fixed nonzero $R_{\rm leg}$, so every generator coefficient is zero as well. Thus $K_{ai}=0$, which also explicitly eliminates their $\Omega_{22}$ terms.

In the class with those same scalar degrees and no hidden-basis factors, the pairs are now the matched factors, first-left/search or generator pairs, both inverse-scale correction classes, and Y/cancellation pairs. A left-generator pair supplies none of these since every degree-one-in-$\pi$ right input carries an inverse scale. Define $W_c$ by the matched coefficients and $u_c$ by minus the first-left/search coefficients. The class identity is
\[
 \sum_cγ_c b_c+\Phi_*=χ\kappa,\qquad
 b_c=y^\top(W_cr-u_c)+y^\top(W_c-W_c^\top)A(τ)
              +(P_{W_c}+Z_c h_c+Z_0 R_c)(τ).
\]
Here the two correction types produce $Z_c h_c+Z_0R_c$ with allowed $R_c$, by the residue-preserving monic division proved in n1. The term $\Phi_*$ collects the masks from the factor products, the Y cancellation products and the first-left generator pairs. It is free of all $s_{\mathrm X}$. Taking the constant term in $ε$ and the coordinates in the independent lists $π s_{\mathrm X}L_a(υ)R_{\rm leg}(υ)$ gives $b_c=0$ except at the key cell, where $b_c=χ L_ρ$. The original identity then also gives $\Phi_*=0$.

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

Require $Δ\le D$, $J=\lceil((D-1)+νn_c)/Δ\rceil$, $J'=1$, $ν\midΔ$ and $n\le D$. This covers the non-sparse merged interval of n1. Since $(J-1)Δ<U_*=(D-1)+νn_c$ and the shifts preserve residues modulo $ν$, the degree bound for each multiplier $Z_0X^{jΔ}$ is below $2D-1$. The monic division and view proof of n1 handle the actual remainder.

## Amendment n1

There are
\[
 n_1=(2K_1+1)(N+4)+2\lceil(D-1)/ν\rceil+Δ-Δ/ν+(N+1)+10
\]
transmitted G1 elements. Use the single factor sector, field mask bases and Y column of C7. Let $S_0=\lceil(D-1)/ν\rceil$ and
\[
 I_0=\{0\le a<D-1:ν\mid a\},\qquad
 I_0^*=I_0\cup\{a+1:a\in I_0\},\qquad
 I_1=\{0\le a<Δ:ν\nmid a\}.
\]
Send $P_a^0=[ζ_0τ^a]_1$ for $a\in I_0^*$, and $P_a^1=[ζ_1τ^a]_1$ for $a\in I_1$. There are $2S_0$ sparse entries because $ν\ge2$, and $Δ-Δ/ν$ non-sparse ones by alignment. Use $Z_c=Z_*$ in the key cell and $Z_c=Z$ elsewhere. Send one $B_c^0=[γ_c Z_c(τ)/ζ_0]_2$ per cell and $J$ bases $B_{c,j}^1=[γ_c Z_0(τ)τ^{jΔ}/ζ_1]_2$, $0\le j<J$. The factor arrays, search bases and cancellation arrays are those of C7, each once. Add the mixed and polar quotient bases and the mixed cancellation bases, then pad with the generator if needed. Send the seed, the one element $[α\kappa]_T$, and the masked message. There is exactly one fixed-base generator multiplication per transmitted group slot and one more in GT for the key. All scalar exponents use the displayed fixed factors and tabulated powers, with constant work per exponent.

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

Convert both tag columns in at most $2U_d$ products. The half-turn uses signs and two other conjugates cost $2s_0n$. Use $B=9216>2n-2$ dividing $q-1$. Use the ordinary three-point transform, with two nonunit root products in each of its two nonconstant output rows. An index pair $3j+u,k+mv$ at length $3m$ contributes $r^{3jk}r^{uk}r^{umv}$, giving $T(3m)=3T(m)+2(m-1)+4m$ for the $r^{uk}$ twiddles and combines. At radix two share one twiddle per index, with the first free, so $T(2m)=2T(m)+m-1$, $T(1)=0$. Thus $T(m)=(m/2)\log_2m-m+1$ for powers of two. Radix-three recursion twice gives $1793,8449,34561$ at $512,1536,4608$, and $4097,18433,73729$ at $1024,3072,9216$. Inverse transforms have the same counts before scaling.

Let $H=B/2$. Since $r^H=-1$ at length $B$, the half-turn on coefficients shifts spectra by $H$. Transform both tag values and both non-half-turn conjugates. Compute the U polar by two pointwise multiplications and one inverse with scaling. The V polar is even since the half-turn exchanges its two products. Its spectrum repeats after $H$: compute those $H$ entries using the shifted tag spectra and use a scaled length-$H$ inverse with root $r^2$ to recover the even coefficients. The monic form modulus is even, so the U and V reductions cost at most $s_0n$ and $s_0n/2$. With the tag conjugations the cost is $5T(B)+T(H)+9B/2+7s_0n/2$ beyond the tag conversion. Add $A_c$ dot products, $J+1$ scales and $54\cdot43923$ products for the two coordinate lists. At the admitted form degree and row count the quotient compiler satisfies
\[
 2U_d+5T(B)+T(H)+9B/2+7s_0n/2+A_c+J+1+54\cdot43923=4476577+J<5251391+J .
\]
Compute all $A_c$ products $δ_cγ_c$ and sum the non-key terms. Multiply the sum by each list factor to obtain the $J+1$ mixed exponents. This is within the displayed mixed-compiler bound.

For the two derivative vectors take the scalar cell weights $γ_c$ with the key position zero. Transpose the fixed product-basis conversion in C7 to obtain the dual weights on the reduced U and V products, in at most $54\cdot43923$ products. Transpose the map
\[
 z\longmapsto (zσ^{n/2-1}(u_i)+u_iσ^{n/2-1}(z),                 zσ^{n/2}(u_i)+u_iσ^{n/2}(z))
\]
with those output weights. The spectra of the tags and their U conjugates are already available. The V half-turn spectra are shifts of the ordinary spectra. Since $P_T$ is even and the V output weights ignore odd powers, its weighted value is invariant under the half-turn, so its two products have equal weighted values and one suffices with a doubling.

For each of U and V share one reduction transpose and one scaled inverse transpose across the two tags, costing at most $s_0n+T(B)+B$ apiece. Reduction has at most $n$ eliminations of at most $s_0$ products. For each tag multiply the U spectral weights by each cached tag spectrum and the V weights by its half-turn spectrum, costing $3B$. Sum the two paths acting on $z$ before the forward transpose and use one further forward transpose for the path acting on $σ^{n/2-1}(z)$, followed by the conjugation transpose of cost at most $s_0n$ from C6. Doubling and accumulating take additions. The total for both vectors, with the field-coordinate transposes, is at most $54\cdot43923+4s_0n+6T(B)+8B=4759368<4996248$. Multiply each entry of both common derivative vectors by each list's scalar factor, using $2n(J+1)$ products as in C5.

Conditional on the seed, all mixed and derivative labels are fixed scalar linear combinations of the corresponding original right list. Expand them in the C7 degree and view comparisons. They contain no first-right factor and have zero projected G2 records. Only their actual number in n2 enters the initial comparison count.

### Reusing the cancellation operands

Let $Z$ denote a form value (a length-$n$ coefficient vector, unrelated to the QAP vanishing polynomials in this paragraph). Let $Q_c(Z)=ξ_c(Z)$, and let $B_c(X,Y)=Q_c(X+Y)-Q_c(X)-Q_c(Y)$ be its bilinear polarization. For cell $c=(a,\mathrm{leg})$ define the linear functional $L_c(Z)=π_a\vartheta_{\rm leg}(Z)/ζ''$, where the three forms in $\vartheta$ are the evaluations of the three C6 conjugates of $Z$. Its cancellation MSM exponent is $F(Z)=\sum_c Q_c(Z)L_c(Z)$: C7's quotient bases multiply the quotients at degrees 0, 2 and 4 by $P_T(υ)$ while the other bases evaluate their full coefficients, so their signed sum is precisely the raw mask scalar after dividing out $ζ''$. The three product identities apply to every form value.

For $u_1,u_2$ as above, define the linear functional
\[
 \mathcal L(Z)=\sum_c\big(δ_cL_c(Z)+B_c(Z,u_1)L_c(u_2)+B_c(Z,u_2)L_c(u_1)\big).
\]
Expansion of each quadratic times linear summand shows the mixed finite difference of $F$ at $Z$ is $\mathcal L(Z+(u_1+u_2)/2)$. Indeed its linear part is $\mathcal L(Z)$, and its constant part per cell is $δ_c(L_c(u_1)+L_c(u_2))+Q_c(u_1)L_c(u_2)+Q_c(u_2)L_c(u_1)$, which equals that cell's functional at $(u_1+u_2)/2$ by bilinearity. Publish $[\mathcal L(E_i)]_2$ for the $n$ coefficient basis vectors $E_i$. In an ordinary triple recover the target cancellation operand from the first two ordinary operands minus the baseline operand plus an $n$-point MSM at the shifted baseline form value. Pair with the target's Y sum. Direct normalization uses the original MSM.

Compute the three dual evaluations by conjugation transpose on $(υ^i)_i$, then evaluate both tags. For $\sum_cδ_c L_c$ weight the three evaluations and take their dual combination. For each tag $u_i$ transpose the U/V coordinate map on the weights $(L_c(u_{3-i}))_c$, costing $2\cdot54\cdot43923$ for both tags. Transpose the polar operations $Zσ^s(u_i)+u_iσ^s(Z)$ using the cached tag spectra. Reverse a linear circuit by distributing weights at additions and applying its same scalar at multiplications.

For each U list share the reduction and scaled inverse transposes between both products. Multiply by the two cached spectra, accumulating both tags' direct paths and both conjugated paths separately. For V the two terms coincide on even coordinates after even-modulus reduction. The twice-weighted direct transpose uses the even reduction transpose and length-$H$ scaled inverse transpose repeated at both halves (its $1/H$ is $2/B$), then multiplies by the shifted tag spectrum. Add both V spectra to the direct U sum. Two forward transposes finish the spectral portion. The two U inverse and two forward transposes, two V inverses, $3B$ inverse scaling, $5B$ spectral products and the $B$ spare scale, and two full and two half reductions fit $4T(B)+2T(H)+9B+3s_0n$. The two non-half-turn duals and U conjugation transpose cost $3s_0n$ more. The half-turn uses signs. Ten products per right leg, one per left digit, twelve per cell and $9n$ for tag evaluations and the dual sum fit $20A_c+16n+2000$. Together with the quotient compiler this gives
\[
2U_d+19s_0n/2+9T(B)+3T(H)+27B/2+21A_c+16n+2001+3\cdot54\cdot43923+J=12665163+J<13810000+J.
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

Send the $N+1$ ordinary exponent entries of $(ζ_0G_j(τ))_j$ and for each of the five $F$ send $[ζ_0F(τ)]_1,[ζ_0(τ-ρ)F(τ)]_1$. Send $B_c^{(i)}=[γ_cU(τ)A_i(τ)/ζ_0]_2$ for $i=1,2$ in each cell, with the scalar schedule of C7.

For fixed $t$, let $v_0=(w,0,0,t)$ and $v=(w,b_1,b_2,t)$. Set $G_w=\sum_{j=0}^{N} w_jG_j$ and
\[
 F_v=b_1F_1+b_2F_2+b_1b_2F_{12}+tb_1F_{13}+tb_2F_{23}.
\]
Both variants use the same remainder $R_w$. Expanding the A and B products, the terms linear in each bit after $b_i^2=b_i$ contribute $b_i A_i(S_w+A_i)=b_i(UA_iG_w-A_iL_{3-i})$, with $S_w=\sum_{j=0}^{N}w_jS_j$ and $w_0=1$. The mixed terms give the remaining quotients, so $P_v-P_{v_0}-d_v L_ρ=U(b_1A_1+b_2A_2)G_w+Z_*F_v$, $d_v=b_1b_2$.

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

For the finite matrix evaluation, apply $E$ to each of the 96 packed ordinary words, multiply each by its native seed tuple and sum with the homogeneous tuple. Convert this accumulator and the three unit-only tag seed tuples by four applications of $E^{-1}$. This uses at most $100U_d+96d=1214088$ products. Reading the other seed columns has no effect on the form. The maps use the additions in C5 per application. All these additions occur in the fixed scored branch outside the target search. The addition count is bounded by 100 times C5’s bound per map and the linear accumulation work.

At most eight form values use three conjugations and two sparse monic reductions each, at most $40s_0n\le24576000$ products. Their sixteen polynomial products fit length-16384 FFTs and use $16(3T(16384)+2\cdot16384)=6029312$ products including pointwise products and inverse scaling. Adding at most $8\cdot54\cdot43923$ coordinate conversion products fits 50 million using $s_0\le121,n\le4356$.

For each of at most four full mask combinations, form the six weighted leg polynomials. A cell's products $L R,L^+R,L R^+,L^+R^+$ have respectively at most $61,181,61,181$ terms in their single residue, since a left ordinary digit is a monomial and each conjugate left digit has at most 121 terms. Precompute these products. V uses just the first two. The resulting weighted sums need at most $484 A_c$ multiplications per full combination. Nine length-16384 forward and eight inverse transforms compute the twelve polynomial products after selecting the six weighted legs and three conjugate forms. All polynomial degrees are below $3n\le14400$, so this covers the entire output support. Add or subtract the two pairs of odd-grade coefficient vectors after transforming them back, using only additions. Together the FFTs, pointwise products and the eight inverse scalings take less than 2.1 million multiplications per variant. Exact monic division of grades zero, two and four takes at most $6ns_0$ more multiplications per variant, by the degree and support bounds of the sparse monic modulus. The complete mask preparation therefore costs below 43 million across four full combinations.

The merged correction divides only in residue zero. The quotient is a reversed convolution with the fixed reciprocal truncated at $S_0=1884$; length 4096 costs $2T(4096)+8192=49154$. Thus the baseline and division cost at most $2D+6T(M)+4M+2L+T(L)+U_*+49154<390000000$. The common direction uses precomputed group arrays. Ordinary MSM weights use copies or signs. The mixed mask shift and the two derivative arguments $z+u_i/2$ cost at most $3n$ products. Pad, tag and center selections use additions and integer operations. Charge one key-weight inverse, and up to one fallback denominator inverse and two products. Each inverse uses at most 508 products by binary powering, so both branches cost at most 1018. Search group work is in search_spread. The scalar total is below $390000000+50000000+43000000+1214088+3n+1020<632000000+m$.

### Tag choice and key recovery

For any external witness $w$ and $t\in\{0,1\}$. Set $a_t=(w,1,0,t)$, $b_t=(w,0,1,t)$, $c_t=(w,0,0,t)$, and $v^{(t)}=(w,1,1,t)$, all with homogeneous coordinate one. The three ordinary corners have zero key corner and $a_t+b_t-c_t=v^{(t)}$ as integer vectors. The target has key corner one.

Return $\bot$ if $ξ_{\rm key}(v^{(0)})=0$. Test the three primary ordinary bases and select their triple if all are nonzero. If it fails and $ξ_{\rm key}(v^{(1)})\ne0$, test the three secondary ordinary bases and select their triple if all are nonzero. With a selected triple, compute only its target base. If that base is zero, directly normalize its one full combination with the nonzero key weight. Otherwise use the ordinary searches below. With no selected triple, compute the primary target base. If it is zero, directly normalize its one full combination with the nonzero primary key weight. Otherwise take the evaluation-point fallback. There are at most seven base tests and four full combinations. All full combinations have the same third tag and share one baseline. Let $v_*$ denote the selected target in the ordinary branch. Branch selection uses only bases and form weights, independently of the search coins.

For the selected triple, use $v_0'=c,v_1'=a,v_2'=b$ and set $c_0=c_{c_t}$ using the floor formula in the centered sampler in I2. Set $c_1=c_2=\lfloor(g+3)/2\rfloor$ for the two positive tag draws. Before starting line [full-search], form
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
 n_2=\left\lceil\frac{6K_2(N+4)+3K_2+(3n/2)(J+3)+C_{\rm mask}+J+1+n+2n(J+1)}2\right\rceil .
\]
The terms count factor and search arrays, the sparse, common and regular right lists, the ordinary cancellation slots, $J+1$ mixed quotient entries and $n$ mixed mask entries, plus the $2n(J+1)$ derivative entries. Pad to $2n_2$ slots with the generator if necessary. Together with n1, one GT element, the seed and the masked message, this gives the protected size and fixed-base multiplication count.

## Amendment dec_sum_g1

Initialize each coordinate sum with the homogeneous coordinate and add the selected ordinary entries.

Compute witness sums of the two coordinates of each left leg and the Y column once with tags omitted, using at most $(N+1)/2$ additions per array in the witness-weight convention. The at most seven variants add at most three tag entries per array. The one common-direction witness sum uses at most $(N+1)/2$ additional additions. For each full combination add at most five fixed entries to each of its two sparse operands and add at most one further fixed multiple to the non-key operand. The up to four full variants each need at most ten additions for the fixed entries and one for the non-key term. One further addition can subtract the fixed multiple in forming the shifted baseline sparse operand. The total 45 fits 64; other weighted operands are charged as MSMs. The total bound is $(2K_1+1)((N+1)/2+21)+(N+1)/2+64$.

## Amendment dec_sum_g2

For the single right factor sector, compute each of the $6K_2$ witness coordinate sums once, using at most $(N+1)/2$ additions each. Only the at most four full combinations need these sums with tags added; each adds at most three entries. Only the target has two bits and needs $A_c$ additions to combine the direction bases. For each regular list form the four non-key operands with at most four additions, reusing $S_f+T_1$ in the fourth, then add at most four key multiples. The sparse non-key list costs at most four additions and the mixed mask costs three. All these costs also bound the direct branch. Thus the total is $6K_2((N+1)/2+12)+A_c+8J+7$. The fixed search bases need no sums.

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

### Guessing probability for the centered sampler

For a stack let $W$ be its vertical concatenation and let $d$ be its row rank. The stack passes if all its matrices satisfy the symmetry, Booleanity and constraint tests of D. Define $\operatorname{gp}(W)=\max_y\Pr[Wr=y]$ for the centered sampler in I2. Heavy means above $\theta$. Choose $d$ independent pivot columns of $W$. If column zero vanishes, fix the ordinary nonpivots to see that a fiber specifies at most one tuple of the independent ordinary pivots. Each such tuple has mass at most $g^{-d}$. If column zero is nonzero, extend it to a pivot basis. After fixing ordinary nonpivots, a fiber specifies at most one tuple of the $d-1$ independent ordinary pivots and the homogeneous value. The ordinary part has probability at most $g^{-(d-1)}$. Given all ordinary values, the independent diamond gives $r_0$ uniformly on $g$ distinct residues since $g<q$. Thus the conditional bound is at most $g^{-1}$ and the joint bound is $g^{-d}$. The rank-zero case has guessing probability one.

If the row space is spanned by ordinary unit vectors on a subset $I$, each fiber is exactly a fiber of the independent tuple $r_I$. This gives guessing probability $g^{-|I|}$. For any row combination $v^\top=b^\top W$, each joint fiber $Wr=y$ lies in the scalar fiber $v^\top r=b^\top y$, so $\operatorname{gp}(v^\top)\ge\operatorname{gp}(W)$. These are the guessing statements of Lemma 4.5 for this sampler. The checked threshold excludes every heavy rank-four stack, and the row-space marginal bound supplies the scalar input for I6.

Let $\sigma^+=g\sqrt{(N+7)/48}$, $R_0=\sigma^++3/2$, $M_0=(7979/10000)\sigma^++3/2$ and $M_1=g/4+1/2$.
The amended spread is
\[
 \max\left\{ R_0,\ R_T,\ 
   \left(\frac{20}{37}\big((25001/25000)((33027/20000)\sqrt{\sigma^+}+(47/18+1/5000000)\sqrt{g/2})+1472000\big)\right)^2\right\},
 \quad R_T=g\sqrt{(N+23)/48}+14 .
\]
Here $M_0$ bounds the expected absolute centered anchor, and $M_1$ bounds an increment in the first-listed triple. The amended arithmetic cost uses the sharper concurrent-anchor bound proved below. The branch selection is independent of the search vector, so the anchor bound applies on any chosen triple. The two additional quantities $R_0$ and $R_T$ cover the RMS of the recombined centered integer and the full search record respectively.

For the ordinary search record, the exactly centered variables have second moments bounded by $(g^2-1)(N+7)/48$ for the anchor and $2(g^2-1)/12$ for each increment, since each increment involves at most two independent uniform box samples with opposite coefficients. The square of the Euclidean norm is a sum of squares regardless of their correlations. The vector of rounding errors has Euclidean norm below $2$, since the anchor error is at most $3/2$ and each increment error at most $1/2$. The triangle inequality in square mean bounds the ordinary part of the record by $g\sqrt{(N+23)/48}+2$. The fourth component is zero except on the direct-key fallback whose probability is at most $135/q^2$ by Targets. Since $0\le j<q$, its root mean square is at most $\sqrt{135}<12$, even with arbitrary dependence between the branch and $j$. Summing these square-mean bounds gives $(\mathbb E\|T\|_2^2)^{1/2}\le R_T$, which also bounds the RMS of the signed greatest component. The first three coordinates meet the protected $B_{\rm search}$ bound established in I5 and the stated width of any two box samples, and the evaluation-point coordinate meets its stated range.

### Expected absolute anchor

Before the rounding error of at most $3/2$ in the centered sampler in I2, the center removes the mean, leaving the sum of independent symmetric variables
\[
 S=X_\diamond+\sum_{i=1}^{N+3}(v_i-1/2)X_i ,
 \quad X_i=r_i-(g+3)/2 .
\]
Its standard deviation is $\sigma_S=\sqrt{(g^2-1)(N+7)/48}>0$. Let $Y_i$ be its summands divided by $\sigma_S$, using one more index for the independent diamond term. Set $v_i'=\mathbb E Y_i^2$ and $v_{\max}=\max_i v_i'$. The ordinary summands have $v_i'=1/(N+7)$, the diamond summand has $v_i'=4/(N+7)$, and $\sum_i v_i'=1$. Each $|Y_i|^2\le3v_i'$ because the square of the largest deviation of an integer uniform sample of width $g$ is $(g-1)^2/4$ before scaling, and the variance is $(g^2-1)/12$. It follows that $\mathbb E Y_i^4\le3(v_i')^2$.

Write $\phi_i(t)=\mathbb E\cos(tY_i)$, $\psi_i(t)=\exp(-v_i't^2/2)$. For $0\le t\le300$ and $N\ge359994$, put $w_i=v_i't^2\le1$. Both $\phi_i(t)$ and $\psi_i(t)$ belong to $[1-w_i/2,1-w_i/2+w_i^2/8]$. For cosine the lower bound follows from $1-\cos x\le x^2/2$, and the upper bound follows from Taylor's theorem to degree three with fourth derivative at most one and the fourth-moment estimate above. For the exponential use Taylor's theorem with its second derivative at most one on the nonnegative half-axis for $\exp(-x)$. Both functions are nonnegative on this interval and at most $1-3w_i/8\le \exp(-w_i/3)$. Symmetry and independence make $\phi=\prod_i\phi_i$ the characteristic function of $S/\sigma_S$. The product $\psi=\prod_i\psi_i$ is the characteristic function of a standard normal. Telescoping the products, using one difference $|\phi_i-\psi_i|\le w_i^2/8$ and bounding each other factor by its exponential, yields
\[
 |\phi(t)-\psi(t)|
 \le \frac{t^4}{8}\sum_i(v_i')^2
          \exp\big(-(1-v_{\max})t^2/3\big)
 \le \frac{t^4}{720000}\exp(-t^2/4).
\]
The last inequality uses $v_{\max}\le1/90000$, $\sum_i(v_i')^2\le v_{\max}$, and $1-v_{\max}\ge3/4$.

For real $x$,
\[
 |x|=\frac2\pi\int_0^\infty\frac{1-\cos(tx)}{t^2} dt .
\]
To verify the constant, scale by $|x|$ when $x\ne0$, then integrate by parts to obtain $\int_0^\infty\sin(t)/t dt=\pi/2$. In the integral with a factor $\exp(-at)$, $a>0$, differentiating in $a$ gives $-1/(1+a^2)$ and the integral tends to zero as $a$ tends to infinity. It therefore equals $\arctan(1/a)$. Ordinary integration by parts bounds the damped tail uniformly in $a$ by $2/T$ after $T>0$, since $\exp(-at)/t$ is positive decreasing. This justifies the limit as $a$ decreases to zero. The case $x=0$ is immediate. The integrand of the absolute-value identity is nonnegative, so expectation can be taken inside. The normal absolute moment is $\sqrt{2/\pi}$ by integrating its density on the two half axes. Its characteristic function $\exp(-t^2/2)$ follows from differentiating the integral of its density times $\exp(itx)$, integrating by parts to obtain $\psi'(t)=-t\psi(t)$, and using $\psi(0)=1$.

Here $N=391693$ and $g\ge2^{49}$, so the cosine bound can be continued beyond frequency 300. Each of the $N+3$ ordinary summands has spacing $1/(2\sigma_S)$ after normalization, up to sign, with distribution symmetric about zero. The finite geometric sum yields its characteristic function
\[
 \frac{\sin(gu)}{g\sin u},\quad u=\frac{t}{4\sigma_S}.
\]
Here $\sigma_S/g\le100$ by $N+7\le480000$. Also $\sigma_S\ge g$ since $g\ge2$ and $N+7\ge360000$. Thus $300\le t\le10^6$ gives $gu\ge3/4$ and $0<u<1/100$. The function $\sin v/v$ decreases from 1 on $[0,\pi]$: the derivative numerator $v\cos v-\sin v$ is zero at zero and has derivative $-v\sin v\le0$ there. For $v\ge\pi$, its absolute value is at most $1/\pi$. Taylor's bound on $\sin(3/4)/(3/4)$ and the lower bound $\sin u\ge u-u^3/6$ therefore give
\[
 \left|\frac{\sin(gu)}{g\sin u}\right|
 \le \frac{1-(3/4)^2/6+(3/4)^4/120}{1-(1/100)^2/6}<\frac{91}{100}.
\]
Both Taylor bounds follow from the alternating power series on the given fixed intervals. Since $(91/100)^8<1/2$ and $N+3\ge320$, the product of the ordinary factors is bounded in absolute value by $2^{-40}$ on this frequency interval. The diamond factor has absolute value at most one and the normal factor is also at most $2^{-40}$ for $t\ge300$. Thus the middle integral contributes less than $2^{-40}$ after its $2/\pi$ normalization. The tail above $10^6$ contributes at most $4/(\pi10^6)$.

The normal first absolute moment is less than $797886/10^6$. For an exact bound, $\pi>314159/100000$ follows by the tangent addition formula from $\pi/4=4\arctan(1/5)-\arctan(1/239)$ and the alternating bounds through the $-x^7/7$ term for the first arctangent and $x$ for the second. Indeed the tangent of $4\arctan(1/5)$ is $120/119$, and the indicated difference has tangent one and lies between zero and $\pi/2$. These rational bounds give
\[
 16\left(\frac15-\frac1{3\cdot5^3}+\frac1{5\cdot5^5}-\frac1{7\cdot5^7}\right)
 -\frac4{239}>\frac{314159}{100000},\qquad
 \frac{314159}{100000}\left(\frac{797886}{10^6}\right)^2>2 .
\]
The low-frequency error is at most $1/(180000\sqrt\pi)<1/300000$, since $\int_0^\infty t^2e^{-t^2/4}dt=2\sqrt\pi$ by substitution and integration by parts. Summing the errors gives
\[
 \frac{\mathbb E|S|}{\sigma_S}
 < \frac{797886}{10^6}+\frac1{300000}+2^{-40}+\frac2{10^6}
 < \frac{7979}{10000}.
\]
Rounding gives $M_0$.

### Relative searches and fallback work

A centered single box sample has absolute mean at most $g/4$. For $g=2m$, the sum of the $2m$ distances from the midpoint is $2\sum_{i=1}^m(i-1/2)=m^2$. For $g=2m+1$, the sum is $2\sum_{i=1}^m i=m(m+1)$, giving absolute mean $(g^2-1)/(4g)$. Rounding a public center adds at most $1/2$. Both increments of the first-listed triple are single box samples, so each uses $M_1$. Any other triple uses increments with RMS at most $M_\Delta=g/\sqrt6+1/2$ by the second-moment and rounding bounds just proved. Use this as the expected absolute bound on those triples. The probability of needing either later triple is at most $9/q$, as follows by the union bound over the three zero bases in the first. The increase in expected primary candidates is at most $(9/q)(4\sqrt{M_\Delta}+28)<1$ by the per-log bound below, $g+1<q$, and $q>2^{253}$. All ordinary search integers remain within $B$.

**Amended Proposition 5.7(c).** Decryption uses at most the source-group sums, MSM lengths and pairing counts proved in their respective amendments. In addition it takes at most 1100 target-field accumulator products at the scored shape for the signed pairing sums and at most 400 further target products for fixed combinations, initialization, and search setup. In this bound, shared final exponentiation remains part of the protected pairing charge. The ordinary path uses thirteen target-group scalar multiples outside the candidate iterations: three center translations, two in-line anchor translations, two final operations to subtract the search term and apply the inverse key weight, and six initial strides for the three logarithms. The branch with zero distinguished target base uses at most one scalar multiplication, and the direct-key recovery branch uses only one scalar multiplication after recovering its evaluation-point index. The admissible upper bounds therefore hold pointwise on all branches for the stated work outside the candidate iterations. The arithmetic price for these products, including basis conversions, is proved below.

**Amended Proposition 5.7(d).** Line [full-search] in n1 takes $O(\sqrt{\|T\|_\infty}+1)$ target-group operations on its actual result $T$. Equivalently its cost is $O(\sqrt{|t|}+1)$ for the signed largest emitted logarithm. On the ordinary mode of that line this follows from the three component bounds below. On the direct-key mode it follows from the adaptive evaluation-point search and the equality $\|T\|_\infty=j$. The same output and pointwise bound therefore cover both traversals. All auxiliary arithmetic during decryption besides these traversals is covered by (c). The expected group work in the line is $O(\sqrt g N^{1/4})$ on an honest ciphertext.

The direct-key mode of the search line has probability at most $135/q^2$, by Targets. In this mode stage width $w=2^h$ takes fewer than $w$ baby updates, fewer than $w$ giant updates, at most $h$ doublings and bounded setup. With one inverse of $E_0$ via the fixed $p^6$ Frobenius, at most four target operations per unit width including setup suffice. The stage search cost is therefore $O(w)$, and the sum of widths through the first width with $w^2>j$ is less than twice that width, while the final width is at most $2\sqrt{j+1}$. This gives the claimed bound for the fourth component. In particular there are at most $16\sqrt q+600$ operations of cost at most a target product, including the final scalar multiple outside the line. Its two pairings are included in dec_pairings. Its scalar-field denominator formation and inversion cost less than one multiplication in expectation at the protected prime and fit the protected scalar allowance.

The primary fixed-width traversal gives the expected-cost bound, and the interleaved traversal below supplies the pointwise guarantee of Proposition 5.7(d). For any centered target $x$ known to have $|x|\le B$ and $\mathbb E|x|\le M$, use the sign-class baby and giant search with integer width $b=\lceil\sqrt M\rceil+1$. Tabulate $iP$ for $0\le i<b$, where $P\ne0$ is the base. The signed intervals centered at $j(2b-1)$ with radius $b-1$ partition the integers. Progress outward in the order $j=0,1,-1,2,-2,\ldots$, testing the sign class of the corresponding residual against the table. Verify the sign and the resulting integer against the bound; $2B+1<q$ makes the bounded solution unique. A match for the true integer occurs by $|j|\le |x|/(2b-1)+1$. The baby construction has at most $b$ counted steps. Its stride follows from the last baby point by a doubling and one addition. Maintain separate accumulators for positive and negative giant indices, so alternating the direction advances the selected accumulator with one update. Including a constant for initialization and verification, the total is at most $b+2|x|/(2b-1)+12$ steps on a true target. This bound includes names and the constant work to derive their signs according to the protected step convention. A run with no valid solution can stop upon exploring all intervals intersecting $[-B,B]$. Since $2b-1\ge2\sqrt M$, its expected bound on a valid sampled target is at most $2\sqrt M+14$. A nonzero base is always used for these searches.

### Concurrent tables for the finite signed logs

For the first triple put $xP=Q$, $A=g/2$, $a=\sqrt A$, and $b=\lfloor a\rfloor$. The single centered tag gives a uniform interval of $g$ integers in $[-A,A]$ with second moment at most $g^2/12+1/4$. This is conditional on the first-triple choice, which is independent of the sampler, without conditioning on the recovered anchor.

The baby entries are $iP$, $0\le i\le b+1$. The positive and negative giant centers are $2bi$ and $-(2b+2)j$ for positive $i,j$, with zero used once. The giant entry at center $c$ is $Q-cP$. Visit zero, then alternate the positive and negative centers in outward order. Stop a direction when its next nearest-integer cell misses $[-g,g]$. Prepare the two distinct strides $(2b)P,-(2b+2)P$ using the two setup allowances. Each new entry needs only one group update. Alternate one baby and one giant until the baby list is complete and retain both tables during this part. Finish the longer list after the shorter one exhausts; discard the giant table once the baby list is full.

Use the same sign classes and recovery of the signed indices as in the fixed-width traversal. A baby and giant match gives $x=c\pm i$. Additionally, before discarding the giant table, check each new giant against the stored giants. When two giant values are opposites, at their centers $c,c'$ the equality is $2Q=(c+c')P$, giving the integer $(c+c')/2$ since both centers are even. One can tell whether the signs are opposite from the sign-class names, allowing either sign at the identity. Keep answers only in $[-B,B]$, where $2B+1<q$ ensures uniqueness. The centers span at most $2g+2b+2<2B+1<q$, so a giant sign class has at most two entries. The baby names are distinct. The added lookups use constant work and no field product. Every integer in $[-g,g]$ is within $b+1$ of a center, so the ordinary matches give correctness.

First bound the expected count if giant-to-giant matches are ignored. For $x\ge0$ select the nearest nonnegative center and for $x<0$ the nearest nonpositive one. Break midpoint ties consistently, so a complete cell has $2m$ integers with residuals $-m,\ldots,m-1$, where $m=b$ or $b+1$. Its giant ordinal $G$, starting at zero, satisfies $G\le |x|/b+2$. Let $I$ be the absolute residual. Put $D_b=b+2$. Before the baby list completes the ordinary hit uses at most $2\max(I,G)+2$ primary entries. If $G\ge D_b$, it uses at most $D_b+G+2$. On a complete cell with $G\le m$, averaging gives
\[
 2\mathbb E\max(I,G)=2G+2\sum_{v=G+1}^m\frac{2(m-v)+1}{2m}=m+G^2/m.
\]
For $G\le m\le D_b$ this is at most $D_b+G^2/D_b$ by monotonicity in the denominator variable. For $m<G<D_b$ use $2G\le D_b+G^2/D_b$, and for $G\ge D_b$ use $G\le G^2/D_b$. Thus the conditional bound is $D_b+G^2/D_b+2$. At most four cells are incomplete, at zero and the interval ends. On each the same bound overestimates the required conditional mean up to an added $2D_b$, by the pointwise counts. The expected addition is at most $2D_b\cdot4(2b+2)/g<16$.

For each $x$, use $D_b\ge a$, $D_b\le a+2$, $b\ge a-1$, $|x|\le a^2$ and $a\ge1000$. Then $G^2/D_b\le x^2/a^3+11$, by expanding $(|x|/b+2)^2/D_b$. The extra quadratic part is at most $a((a/(a-1))^2-1)<4$, the linear part is at most $4a/(a-1)<6$, and the constant part is below one. Combining with the incomplete cells, fixed entries and second moment gives at most $(4/3)a+64$ expected ordinary primary candidates. By I6, $g^4\mu\ge1000005/1000000>1$, with $\mu=\theta-4\varepsilon_{\rm tr}$. The bound $\theta<2^{-199}$ from Ncmp gives $g^{-4}<\mu<\theta<2^{-199}$, hence $g>2^{199/4}>2^{49}$. Therefore $a=\sqrt{g/2}>2^{24}>1000$.

For a positive odd integer $d$ and $j\ge1$, take giant indices $i=d+j$ and $j$ in the positive and negative directions. Their opposite-sign match occurs at $x=db-j$. Interchange the indices for the second sample $x=-d(b+1)-j$. In both cases the two entries appear within $4(d+j)+4$ primary operations. Let
\[
 S(d,j)=\max(0,2b-4d-6j-6).
\]
When this is positive, $d<b/2$, $j<b/3$, and $d+j<b/2$. These samples lie strictly between $-A+1$ and $A-1$, hence in the actual rounded interval. All are distinct, since different positive odd $d$'s move the positive centers by $2b$ and the negative centers by $2b+2$, more than the range of the offsets. The positive sample is at distance at least $b-j$ from every ordinary giant center: it is $j$ to the left of the midpoint of adjacent positive centers, and nonpositive centers are no nearer. The negative sample is $j$ to the left of the corresponding midpoint on the negative side, with nearest distance $b+1-j$. Both giant lists are active through these early indices and until at least $b+1$ babies are made, since the retained cells extend to $g=2a^2$. An ordinary hit requires making baby index at least $b-j$, so it uses at least $2(b-j)-2$ primary operations. Taking the minimum with the new hit thus saves at least $S(d,j)$ operations on each of the two samples. Other inputs cost at most the ordinary count.

For each odd $d\ge1$, $j\ge1$, integrate $\max(0,2b-16-4u-6v)$ over $[d-1,d+1)\times[j-1,j)$. Its value at each point is at most $S(d,j)$, since $d\le u+1$, $j\le v+1$. These rectangles partition the nonnegative quadrant, so the total saving over the two samples per pair is at least $(2b-16)^3/144$, by integrating the affine positive part on its triangle. Dividing by $g=2a^2$ gives at least $(a/36)(1-9/a)^3$, since $b-8\ge a-9$. Bernoulli gives $(1-9/a)^3\ge1-27/a$, and $a>2^{24}$ gives expected savings at least $a(1/36-1/10^7)$. Thus a first-triple increment uses at most $(47/36+1/10^7)\sqrt{g/2}+128$ expected primary steps. The adaptive search below proves the pointwise bound.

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

For this anchor fix the uninterrupted deterministic insertion order of both lists, through every allowed entry even after a successful comparison. For each admissible $X$, let $C_0(X)$ be the number of primary insertions through the first time at which both the selected nearest same-sign giant and its absolute-residual baby have appeared. Endpoint ties follow the specified convention. This is the same integer random variable in the ordinary-hit and incomplete-cell averages below. For each distinct eligible signed midpoint sample $X$, let $C_{\mathrm{pair}}(X)$ count the insertions through arrival of both indicated giants in that same order. At the designated midpoint they verify before the table is discarded whenever a positive saving is used. If $C_{\mathrm{act}}$ is the actual primary count and $S$ denotes the set with those verified paired arrivals, then pointwise $C_{\mathrm{act}}(X)\le C_0(X)-\mathbf 1_{X\in S}(C_0(X)-C_{\mathrm{pair}}(X))_+$. Interleaving adaptive checks changes no primary insertion order. Thus the saving lower bound is subtracted from an upper bound on the expectation of this very $C_0$, with neither term conditioned on survival to a probe. For a fixed anchor $X$ and its selected nearest same-sign center, let $I$ be the absolute residual and $J$ the giant ordinal. Put $x=\min(I/b,1)$, $u=J/b$, $v=\max(u,x/r_s)$ and $H(x,u)=h(v)+v$. Both planned entries are available by time $v$, giving $C_0(X)\le bH(x,u)+18$, including floors and the extra babies. The function $H$ is increasing and 2-Lipschitz in its first argument, since on the nonconstant part it equals $(1+1/r_s)x$. Conditional on the selector coins and ordinary draws, the independent diamond gives a uniform interval of $g$ integers. On a complete selected-center cell its residual is uniform on $-m,\ldots,m-1$ for $m=b$ or $b+1$. Its absolute value is bounded in stochastic order by $mU+1$ for a uniform $U$ on $[0,1]$: the discrete absolute-value distribution at $y\in[0,m)$ is $(2\lfloor y\rfloor+1)/(2m)\ge\max(0,(y-1)/m)$. Thus $x$ is bounded in stochastic order by $\min(1,U+2/b)$, and the conditional complete-cell mean of $C_0$ is at most $bf(u)+22$, where $f(u)=\int_0^1H(x,u)dx$.

For the complete-cell averaging, fix the selector coins and the ordinary draws, so the conditional anchor is uniform on a length-$g$ interval of integers. The selected-center cells on each sign have an integer residual interval of length $2b$ or $2b+2$, cut at the two ends of the conditional interval and possibly where the sign changes through zero. A truncation by the public cap cannot cut further interior cells because the whole anchor interval is within that cap. There are at most four partial cells, two from endpoints and at most two adjacent to zero, each with at most $2b+2$ integers. In a complete cell the nominal giant ordinal is constant. The derived bound $bf(u)+22$ therefore applies to the conditional average in that cell. In a partial cell, an ordinary hit after the baby table fills still obeys the pointwise bound $bf(u)+22$ since $f(u)=1+u$ there. Before fill the count is below $3b$, since by time $U_s<1$ there are at most $b+2$ babies and $b+1$ giants, and $b>2^{24}$. The probability of all partial cells is at most $4(2b+2)/g$, so the additional cost for them is at most $24b(b+1)/g<3000$, using $a^2/g<121$, $b\le a+2$ and $g\ge2^{49}$. Averaging over the selector and ordinary draws maintains these bounds. Both counts refer to the uninterrupted planned traversal, without conditioning on which probe stops it.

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

Consider $X_+=db-j$ and $X_-=-d(b+1)-j$ for odd positive $d=2i+1$ and positive $j$. Put $v=(d+j)/b$, $w=j/b$, $A'=1+1/r_s=83/43$ and $C'=2(1+r_s)=83/20$. For
\[
 F_*(v,w)=(A'-C'v-A'w)_+>0
\]
one has $2v<U_s$ and $w<20/63<1/3$ because $w\le v$. The first $b+1$ nominal giant ordinals in both directions are present through all these planned hits: their centers have magnitude at most $(b+1)^2<3b^2<396g<B/2$. This also keeps the list live through the ordinary cutoff time below. For $X_+$ the uniquely nearest nonnegative center is $2ib$ with residual $b-j$. For $X_-$ the uniquely nearest nonpositive center is $-2(i+1)(b+1)$ with residual $b+1-j$. These follow by subtraction and the strict offset $0<j<b/3$. The needed baby appears at or later than $t_0=(1-w)/r_s<U_s$. Strictly before $t_0$ there have been at least the $b-j$ babies with indices $0,\ldots,b-j-1$ and exactly $\lceil bt_0\rceil$ giants with indices $0,\ldots,\lceil bt_0\rceil-1$. Thus $C_0(X)\ge b-j+\lceil bt_0\rceil\ge bA'(1-w)$, regardless of ties at $t_0$.

For $X_+$ use paired direction indices $(d+j,j)$, with ordinals $2(d+j)-1,2j$. For $X_-$ use $(j,d+j)$, with ordinals $2j-1,2(d+j)$. The centers' arithmetic means are precisely $X_+,X_-$, respectively, by the strides $2b$ and $-(2b+2)$. Both required giants arrive by ordinal $K=2(d+j)<bU_s$ while the pair table is active. At time $K/b$ there are at most $K+1$ giants and $\lfloor r_sK\rfloor+1$ babies, including all ties. Exact verification therefore gives $C_{\rm pair}(X)\le b C'v+2$. The saving on the two events is at least $(bF_*(v,w)-9)_+$, using the weaker finite allowance nine below. Each sign's samples are distinct because consecutive odd $d$ are separated by at least $2b$ and offsets lie strictly below $b/3$. The signs themselves are opposite.

For those target integers $|X|\le db+b$, the local bound on the adjacent $K$ values gives standard displacement at most $(4/3)(d/b)+1/100$. This uses $s_K>(99/50)\sigma^+$, $b^2<(1311/1000)\sigma^+$, and $2b+g+3<\sigma^+/60$, all valid at the checked $N$ and $g\ge2^{49}$ (in particular $\sigma^+/g>90$). Therefore each signed target has mass at least $\ell(d/b)/\sigma^+$ after averaging over the diamond, with
\[
 \ell(t)=\frac{199}{500}\left(1-\frac12((4/3)t+1/100)^2\right)-\frac1{10000}.
\]
On $0\le t\le20/43+2/b$ one has $(4/3)t+1/100<16/25$ since $b>2^{24}$. The expression for $\ell$ is therefore positive and below $2/5$, and its derivative has absolute value below $(2/5)(4/3)(16/25)<1/2$.

For the sum-to-integral step, partition the nonnegative quadrant of the unscaled variables $(x,y)$ into rectangles $[d-1,d+1)\times[j-1,j)$ for odd positive $d$ and positive $j$. At each $(x,y)$ put $v=(x+y)/b,w=y/b$. Relative to the indexed sample the changes in $v,w$ have magnitudes at most $2/b,1/b$. For a rectangle meeting the positive support, its sample satisfies $j<(20/63)b+1<b/3$ and $d+j<(20/43)b+2$, so these sample centers are within the retained index caps and the samples remain distinct. If $bF_*(v,w)>20$, then $2C'+A'+9<20$ shows the sample has positive $F_*$, so its paired arrivals occur before fill and the sample saving is at least $bF_*(v,w)-20$. Otherwise the zero lower bound suffices without any before-fill test. The lower density factor of that same sample is at least $\ell(v-w)-1/(2b)$, by the derivative bound and the one-unit displacement in $x$. This factor is positive on the support by the displayed polynomial and $b>2^{24}$. The product is at least $bF_*(v,w)\ell(v-w)-10$: if $bF_*\le20$ the latter is nonpositive; otherwise expand the product and use $20\ell+F_*/2<10$.

For each rectangle the two distinct signed samples have total expected saving at least twice their common discrete lower bound divided by $\sigma^+$. The integral of $bF_*(v,w)\ell(v-w)-10$ over its intersection with the positive support cannot exceed twice that discrete bound because the rectangle's area is two and the bound is pointwise there. Thus summing these inequalities charges each sample once and gives an expected saving at least the integral divided by $\sigma^+$. The change of variables gives $dx\,dy=b^2dv\,dw$. The support in $(v,w)$ lies in $0\le w\le v\le20/43$, of area below $1/2$. Thus the claimed lower bound is $b^3(I_\ell-5/b)/\sigma^+$ with
\[
 I_\ell=\int_0^{20/43}\int_0^{\min(v,(A'-C'v)/A')}(A'-C'v-A'w)\ell(v-w)\,dw\,dv .
\]
For explicit arithmetic write the coefficients of $\ell$ as $(3978801/10000000,-199/37500,-398/1125)$ and $c_2$ for its quadratic coefficient. The inner integral at upper endpoint $L$ and $F=A'-C'v$ is
\[
 F(\ell(v)L-\ell'(v)L^2/2+c_2 L^3/3)
 -A'(\ell(v)L^2/2-\ell'(v)L^3/3+c_2 L^4/4).
\]
Use $L=v$ on $[0,20/63]$ and $L=F/A'$ on $[20/63,20/43]$. For direct verification, the coefficients of the integrated-in-$w$ polynomial in ascending powers of $v$ are
\[
\begin{array}{c|rr}
 i& L=v & L=F/A'\\
 0&0&7634773841/23220000000\\
 1&330240483/430000000&-24518210707/25800000000\\
 2&-52640372797/25800000000&-1617315262399/1032000000000\\
 3&-124752901/580500000&36970215821/5400000000\\
 4&132136/241875&-1820322053/360000000
\end{array}
\]
Apply each column on its stated interval $[l,h]$ through $\sum_{i=0}^4 a_i(h^{i+1}-l^{i+1})/(i+1)$. This gives respectively
\[
 \frac{321607618727723}{19203647107050000},\qquad
 \frac{6717702514080769}{3817060926350560875},
 \qquad I_\ell=\frac{5381300305603}{290769025050000}.
\]
Since $b\ge a>2^{24}$ and $\sqrt{A_*}>1144552/10^6$ by squaring, the saving coefficient on $\sqrt{\sigma^+}$ is at least $A_* (1144552/10^6)(I_\ell-5/2^{24})$. The exact slack using that saving lower bound is
\[
 \frac{33027}{20000}-U_*'+\frac{131}{100}\frac{1144552}{10^6}
                         \left(I_\ell-\frac{5}{2^{24}}\right)
 =\frac{534519299391863774333696557}{65403450017487912960000000000000}>0.
\] Thus this schedule gives at most $(33027/20000)\sqrt{\sigma^+}+4096$ expected primary anchor candidates.

### Six-product candidate streams

Here is the execution order for the ordinary branch. Compute and cache the base tests, choose the triple, and construct its four full combinations with the shared source operands and the pairing schedules charged in the five decryption amendments. Prepare the three centered targets of n1. Run the anchor search to completion. Apply its two signed translations, then run one increment search to completion and then the other. Each is a separate invocation, with fresh tables and no cross-log comparisons. Add the public centers and the three integers and perform the subtraction and normalization of n1. If the selector gives direct normalization or the evaluation-point fallback, execute the corresponding branch of n1 after the base tests and do not initialize these ordinary streams.

Within an ordinary invocation retain a baby table, a live giant table when the schedule calls for it, and the current index and recurrence window for each stream. Each append first visits all eligible entries of its fingerprint bucket, testing the full group relation; an exact and bounded result immediately terminates the invocation. Compare an arriving baby only with previously appended giants and an arriving giant only with previously appended babies and eligible previous giants. Keep each table entry with its stream and index so a false or terminal pair can be reconstructed without affecting any window. Pending bucket scans have a cursor, so the primary action counter increments once per append and once per replay even for a large bucket. The auxiliary exact search has separate state and advances before the first primary action and after each \(10^7\) primary actions. Treat a bounded result from either traversal as the same return. Without the auxiliary truncation or early exact relation the emitted names are exactly the scheduled prefixes used in the moment bounds; every actual ordinary invocation is a prefix of this execution. Therefore the concurrency counts, collision count, adaptive tariff and fixed charges below apply simultaneously to the same decryption. All scalar preparation, accumulator products and branch-dependent work are accounted for once by the indicated allowances.

This is the fixed Sec. 5.2 native candidate operation, including its 64-bit names. For each stream store its start $X_0$, stride $Z$, index and twelve scalar states. Choose a uniform linear form $L$ on the six shared native coordinates, independent of the ciphertext and common to compared streams. At $X_i=X_0Z^i$ use $u_i=L((X_i+X_i^{-1})/2)$. The summand is the shared subfield part by the native inverse identity, and it determines the sign class by $T^2-2((X_i+X_i^{-1})/2)T+1$. The table fingerprint is the low 64 bits of the canonical representative of $u_i$. The polynomial $C(T)=\prod_{a=0}^{11}(T-Z^{p^a})=\sum c_iT^i$ has base-field coefficients by Frobenius invariance. Its reciprocal pairs give $c_0=c_{12}=1$ and $c_i=c_{12-i}$. Both $Z$ and $Z^{-1}$ are roots, so both exponential sequences, their sum and its scalar projection satisfy $C$. Update each scalar state with six products and eleven additions
\[
u_{j+12}=-u_j-c_6u_{j+6}-\sum_{i=1}^5 c_i(u_{j+i}+u_{j+12-i}).
\]
Use the same low-bit map after each update. Save each window independently when interleaving and charge six for each initial output too.

Replay each eligible equal-fingerprint pair once, checking the full element and required sign. Stop at the first exact valid hit. The opposite centers are distinct and their midpoint integral, with no wrap since $4B+4<q$. For fixed ciphertext and witness the true bounded integers determine all progressions. Their prefixes through the planned ordinary hits are independent of the projection, and other stopping tests can only shorten them. There are no comparisons across logs. Distinct centers cannot give the same signed element. A same-class eligible match yields the bounded log: its signed offset or midpoint differs from the true integer by less than $q$, and the exact relation makes the difference a multiple of $q$. Thus each false replay compares distinct sign classes.

Let $u,v\in[0,p-1]$ be the canonical representatives of the two projections. Equal low bits imply $u-v=2^{64}j$ as integers, with $|j|\le\lfloor(p-1)/2^{64}\rfloor$. Reduction modulo $p$ sends that integer to the field difference. These $2\lfloor(p-1)/2^{64}\rfloor+1$ integers give distinct residues: two differ by a multiple of $2^{64}$ and have span below $2p$, while a nonzero multiple of $p$ in that range is $\pm p$, odd. Even without injectivity, this cardinality upper-bounds the number of admissible residues. Conditional on the two distinct fixed sign classes, their shared parts differ in a nonzero six-dimensional vector. A uniform linear form on this vector gives an exactly uniform field element by fixing five coefficients and solving for the sixth. The actual canonical collision is contained in the residue event above, so its probability is at most $(2\lfloor(p-1)/2^{64}\rfloor+1)/p\le2^{-63}+1/p$.

Let $C_a,C_1,C_2$ be the planned prefix lengths. At the anchor's ordinary hit there are at most $b+3$ babies and at most $Ub+5+|X|/b$ giants by the ordinal bound, with $U=40/43$. Hence
\[
\|C_a\|_2\le (1+U)b+8+(\sigma^++3/2)/b<88\cdot2^{26}.
\]
Here $a<2^{31}$ since $(131/100)91g<2^{62}$ on the checked width domain. Thus the anchor length is below $(27/10)2^{31}+13<88\cdot2^{26}$. For the first-triple increment $b<2^{27}+3$ and $2b+12<2^{29}$. For the later increment $b<2^{27}$ and $\sqrt g<\sqrt2\cdot2^{27}$ give $b+2\sqrt g+14<2^{29}$. The three prefixes have at most $((88\cdot2^{26})^2+2(2^{29})^2)/2=3936\cdot2^{52}$ unordered pairs. The full pair rate $2^{-63}+1/p$ gives expectation below two. At less than $305\cdot1024$ products per false replay its expected cost is below 624640.

Replay represents each stream element as $X_0Z^i$ with nonnegative stored $i<2^{75}$ and a stored direction-specific $Z$. For both powers use binary doubling and addition, at most 300 native target multiplications. Multiply the two results by their respective starts. Each of these 302 multiplications is covered by 1024 base-field products in C7. For inverse comparison, apply the fixed $p^6$ matrix to one native target element, at most $12^2=144$ further base-field products; direct comparison needs no map. Both exact tests compare all canonical coordinates and take no multiplications for equality. A false pair thus uses at most $302\cdot1024+144=309392<305\cdot1024$ base-field products.

After the exact relation form the integer $c\pm i$ or $(c+c')/2$; both giant centers are even. In the midpoint case $2Q=(c+c')P$, and cancelling two in the odd-prime-order group gives the exact representative. Range comparisons take no field products. At a terminal candidate also compute the scalar power at the resulting integer's magnitude, using at most 150 ordinary native target multiplications, and apply the $p^6$ matrix when the integer is negative. Compare with the stored exact target. Thus one terminal replay costs at most $309392+150\cdot1024+144=463136<460\cdot1024$ base-field products. This succeeds by the direct sign relation and happens at most once per log.

In the abstract experiment advance each stream with one $\mathsf{add}(T,a,b)$ per appended element after its prepared start. For each received target label $a$ use the protected $\mathsf{name}(a)$, the unordered pair of element and inverse labels. This satisfies the name-query condition and makes table keys exact. On a hit the stored original labels distinguish the signs except at identity; an optional verification uses one $\mathsf{smul}$ for each of at most two candidate integers. It occurs only on the terminal true hit of each log. For setup, three center translations, two anchor translations, one raw-log subtraction and six strides take at most two $\mathsf{smul}$ or $\mathsf{add}$ calls each. Allow nine further start calls, six terminal verification calls and six calls for the three initial adaptive actions. This is below the reserve of 1000 search calls. Source sums and pairings have their own ledgers. There are at most two oracle calls per primary candidate. The exact adaptive traversal uses $\mathsf{smul}(T,-1,a)$ for inversion and advances after every $10^7$ primary candidates, with at most two calls per adaptive action; thus for the $C$ emitted candidates of the ordinary branch the generic work is at most $2C+2C/10^7+1000$. The same coverage bounds $\mathbb E C$ and the same adaptive proof bounds pointwise work. The rare branch retains its separately bounded generic work. No native coordinates enter the oracle experiment. The protected sampler-search contract specifies the search by its bounded result.

In the scored BN254 realization the displayed recurrence is the native six-product candidate update. The fixed 64-bit fingerprints select buckets, and exact replay implements the same sign test. False matches cannot change the unique bounded integer or create an earlier true hit. The following ledgers retain the concrete tariff at both rates.

### Adaptive pointwise traversal

An ordinary search also runs a native exact-key traversal. At stage $j$, set $w=2^j$ and tabulate $iP$ for $0\le i<w$. Doubling gives $wP$ and $w^2P$. Use the fixed $p^6$ native inverse of $P$ for the negative stride $-wP$. Starting at $xP+w^2P$, test $2w+1$ residuals spaced by $-wP$. A hit at index $r$ and baby $i$ gives $x=rw+i-w^2$. This covers $[-w^2,w^2+w-1]$. Accept only an integer in $[-B,B]$; such a solution is unique by $2B+1<q$. One stage costs $O(w)$ ordinary operations; the final width is at most $2\sqrt{|x|+1}$ and the sum of widths is below $4\sqrt{|x|+1}$. Interleave one bounded group or table action before the primary sequence and after every $10^7$ primary actions, counting each emitted name and each bucket-pair replay as one action. If this auxiliary traversal requires $T$ such actions, it finishes within $10^7(T+1)$ primary actions absent an earlier primary return. Thus even with interleaving the work is $O(\sqrt{|x|}+1)$. Signed in-line translations by $t_0$ use $O(\log(|t_0|+1)+1)$ binary operations and the same inverse. Selecting the signed largest component and recombining the recovered integers take bounded work. This gives the pointwise bound on the returned ordinary record.

**Auxiliary costs.** One charged unit always denotes 1024 base-field products. Each full native target multiplication fits one such unit by C7. A fixed Frobenius map independently costs at most 144 base-field products and also fits one charged unit whenever rounded up. Up to nine initializations use this uniform tariff.

Initialize each progression with eleven products to reach $X_{11}$ and project the twelve shared half-sums in at most 144 base-field products. Build $C$ by successive monic linear factors in $1+\cdots+12=78$ products. The inverse of the stride, the twelve seed inverses and the eleven stride conjugations are 24 fixed Frobenius maps, each costing at most 144 products. Charge each map and the twelve projections as one full product apiece. Initialization uses $11+78+24+1=114$ of 200 units.

The three center translations, two in-line anchor translations, final subtraction by the raw log, and up to six stride multiples have magnitude below $2^{75}$: the center, raw log and recovered component magnitudes are bounded by $B=(N+1)(g+1)<2^{74}-2$, since $N+1<2^{19}-1$ and $g+1<2^{55}$, and the stride magnitudes are below $2^{71}$. Charge each of these twelve multiples 150 full products. A genuine replay uses indices at most $2B+3<2^{75}$, so its two multiples, two start products and sign map fit 305 before terminal validation. There are at most three genuine replays, each charged up to 460. The only full-width multiple is the normalization at 508 products. Charge 1100 whole products for signed pairing accumulations and 400 for other fixed preparation. The sum is
\[
1024(9\cdot200+12\cdot150+3\cdot460+508+1100+400)=7155712.
\]
Allow $10^6$ more products for fixed maps and 10000 for initial adaptive actions and other checks. The rare branch contributes below one in expectation by $(135/q^2)(16\sqrt q+600)\cdot1024<1$. At two products per $10^7$ primary or replay actions, the relative adaptive charge per primary candidate is at most $2048/(6\cdot10^7)<1/25000$. The at most three true replays and expected fewer than two false replays add expected adaptive work below $(3+2)2048/10^7<1$. False replays contribute below 624640 products. The fixed allowances total less than $7155712+10^6+10000+624640+2=8790354$. Primary additive counts are at most $4353=4096+2\cdot128+1$. The counted comparison $6(1472000-(25001/25000)4353)-8790354=194086941/12500>0$ after exact multiplication ensures the additive and fixed charges fit. Thus every replay and adaptive update is included in the stated search work.

## Amendment n

Use $n=kd_R+\mathrm{form\_pad}$. Put $v_0$ in slot zero, put zeros in the following $\mathrm{form\_pad}-1$ positions, and use the remaining $kd_R$ positions for the output coefficients of the matrix product, ordered by row and coefficient position in the basis of C5. The finite guard bounds the number of padding positions for each admitted degree. This preserves the exact kernel identity $(v_0,A\hat v)=(0,0)$. The slot arrangement preserves the number of input coordinates and the coefficient norm. The actual Module-SIS dimensions are $kd_R$ and $c_a d_R$ with the Euclidean coefficient radius of Amendments msis_bound and msis_norm, while the exponent calculation uses the field of the full degree $n$.

## Amendment msis_cols

Set $\mathrm{msis\_cols}=c_a d_R=406197$. The actual uniform challenge has one row with precisely the $c_a$ live nonconstant columns. Inactive entries are independently sampled random-oracle answers and their always-zero packed inputs make them irrelevant to the kernel. The independent homogeneous seed column is outside the challenge and is sampled in the same tuple format. Thus the estimator uses the actual challenge width, while the scalar allowance uses the full matrix dimension priced by the model.

## Amendment msis_bound

Set ${\rm msis\_bound}={\rm beta\_sis}=B_E$. An infinity-short multiple of $v\ne0$ is an integer $x\equiv a v\bmod q$, $a\ne0$, with $0<\|x\|_\infty\leβ$. For the amended Euclidean problem, a short multiple instead means such a congruence with $0<\|x\|_2\le B_E$. Preserve the original infinity theorem as a separate assertion.

For every heavy stack the rank is at most three by the auxiliary guard in I2. Each kernel vector's marginal guessing probability is at least the stack's, as a joint fiber is included in a fiber of the linear combination. A nonzero kernel vector has zeroth coordinate zero, so the inverse theorem of I6 yields an infinity-short multiple. For any kernel vector, every such short multiple packs to an infinity-SIS solution at $β$ by the kernel identity of n and injective coordinate packing of ell.

The costed Euclidean instance has the same rank bound. The proof below gives every heavy-stack kernel direction a Euclidean-short multiple and recovers one deterministically. Every Euclidean-short multiple of a form-kernel vector packs to a solution at $B_E$ by the kernel identity and the isometry in msis_norm.

### Joint fibers

Amendment I6 lifts box-coordinate rows into a regular saturated normal of rank at most three and mass at least $μ$. The sampler itself has heavy-stack rank at most three by the auxiliary guard in I2.

### Mass times Euclidean covolume

For a rank-$d$ lattice $Λ$ with integer basis $B$, write $c(Λ)=\sqrt{\det(B^\top B)}$ for its covolume in its real span. We will prove that each rank-three output of regularization of maximum fiber mass $m\geμ$ satisfies $m c(Λ)\le C_3/g^3$. Every regular rank-two output of the regularization procedure of I3 satisfies $m c(Λ)\le C_2/g^2$, provided its input has the required density and its output density is at least $μ$. Use I3 at every joint-fiber extension. For rank three choose its certified whole densest fiber. Prefix masses bound prefix values.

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

For rank three use the exact pivot prefix $j=3$, all widths $\ell_i=s_i$, height $h=\prod_i s_i<g$, and $m_3c(\Lambda_3)=g^{-3}$. Expanding $h=\prod_i(1+(s_i-1))$ gives $\sum_i(s_i-1)\le h-1$. For the padded interval product, each nonconstant expansion term of $\prod_i(1+(s_i-1)/g)$ has a denominator at least $g$, so this product is at most $1+(h-1)/g$. At the exact pivot prefix, the per-axis shift is at most $\sum_i s_i/2$ including unit-width cells. The sum is at most $h-1+N_*$ by the count of suffix coordinates. Use the enclosing pivot cube with side $w=g+\sum_i s_i$ in the rectangle estimate, so $w/g\le1+(h+N_*)/g$. Thus
\[
 mc(\Lambda)g^3\le 2^{3/2}\big(1+(h+N_*)/g\big)^4 .
\]
The ceiling expansion of mu_tr, used at this lattice's own maximum mass, gives $h/g\le\xi_{\rm tr}/(g^4m-\xi_{\rm tr})\le\xi_{\rm tr}/(g^4\mu-\xi_{\rm tr})$. The denominator is positive because $g^4\mu\ge1000005/1000000$ and $\xi_{\rm tr}=(1+2/g)^{254}<(1-508/g)^{-1}<1000005/1000000$ at $g\ge2^{50}$. Since $2^{3/2}<99/35$ by squaring, $N_*/g<10^{-9}$ and $\xi_{\rm tr}<1+10^{-12}$, I6 gives $mc(\Lambda)g^3< C_3=2829/1000<21729/1000$. Explicitly, with $v=1+10^{-12}$ the rational comparison is $(99/35)(1+10^{-9}+v/(32768-v))^4<2829/1000$ by cross multiplication.

We will also use a stronger estimate for a rank-three regularization output used as a precursor of high density $m_{\rm old}$ such that $g^4m_{\rm old}\ge .20g^{4/5}$. Its height bound from the product expansion of mu_tr gives $h/g\leξ_{\rm tr}/(g^4m_{\rm old}-ξ_{\rm tr})<10^{-6}$, since $g\ge2^{49}$ and $ξ_{\rm tr}<2$. Use all suffix widths in the cube estimate. The sum of nontrivial orders is at most $h$ (the sum of two integers at least two is at most their product, and iterating proves the claim). Hence $m_{\rm old}c_{\rm old}g^3\le(99/35)(1+10^{-6}+10^{-7})^3/(1-10^{-6})<3$.

### Ranks of Euclidean predecessors

Every regular lattice used as a predecessor or terminal output has a certified box fiber of mass at least $μ$. The max-fiber pivot bound $m\le g^{-d}$ and the strengthened guard $μ>g^{-4}$ exclude rank four. The calculations below only require preceding ranks two and three.

Use the coordinate order and lattice restrictions of the specific call of I3 that returns the rank-two regular lattice. Put \(\Lambda_i=\Theta_i\) in that call. Here \(m_i\) always denotes the maximum mass of a full \(\Lambda_i\)-fiber, and the constructed set \(F_i\) is that call's chosen maximum fiber with its prescribed trim, so \(\Pr(F_i)\ge m_i-e\). A terminal strict increase is handled by the rank-three case. Otherwise, if a strict index occurs, let \(j-1\) be its largest value. The recurrence of I3 first regularizes \(F_{j-1}^\perp\), then uses that very return to trim the chosen full \(\Lambda_j\)-fiber. In this situation \(F_j^\perp=\Lambda_j\). If there is no strict index then take \(j=2\), use the untrimmed pivot prefix, and its rank and mass-covolume are exactly two and \(g^{-2}\). In either situation the widths in the ensuing rectangle estimate start with the extension from \(\Lambda_j\) to \(\Lambda_{j+1}\), so their product is \(h/h_j\), not an independent height. The estimate for the starting prefix will refer to its actual \(m_j\) and \(c(\Lambda_j)\).

Take full widths $ℓ_i=s_i$ on this rank-two extension and write $A_{\rm box}=\prod_i (g-1+s_i)/g$. The suffix steps have order below $g$. As in I3, an order at least $g$ would put a new unit-vector normal vanishing on $J$ into the next selected fiber's normal, contradicting the choice of the last strict prefix. To see the contradiction, the fixed coordinate gives an integer unit normal of $F_{i+1}$ with zero entries on the chosen two pivot coordinates. Projection onto those coordinates is injective on the rank-two prefix span, so that unit normal is outside $\Lambda_{i+1}$. This is a strict normal after the last strict prefix. The product of the suffix orders is at most $h\le H_2<g^{39/16}$ by regularity and the guarded sixteenth power. Call an order large if $s_i\ge g^{13/16}$. There are at most two large orders since three would have product at least $g^{39/16}$. Let $a\in\{0,1,2\}$ be the number of large orders. The product of the other nontrivial orders is below $g^{(13/16)(3-a)}$, since each large order is at least $g^{13/16}$. For a real $u>1$, the ratio $(u-1)/\log u$ is increasing, because its derivative has numerator $\log u-1+1/u\ge0$. For each small nontrivial order $s_i$, apply this bound with upper endpoint $g^{13/16}$ to get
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
This uses the actual saturated prefix lattice, so it does not require any additional regularity of that prefix. Its normalized pivots are obtained from a largest minor as before.

In the final suffix with two large orders, $S/g<2+1/570$, and the product $A_{\rm box}$ is below $4(570/569)<402/100$. Its full-width pivot side ratio is below $4$, and the trimmed side ratio is below $14$, using $18/\sqrt3<52/5$, $\sqrt2<99/70$ and $N_*/g\le1/1024$. Hence the general rectangle bound and $m/(m-e')\le1000/999$ give
\[
 m c(Λ)<(1000/999)\cdot2\cdot(402/100)\cdot14^2\cdot3/g^2<5000/g^2<C_2/g^2 .
\]
This proves the two-large case, regardless of the position of the selected prefix.

For zero and one large orders, the trimmed side ratios are below $21/2,12$, respectively: substitute $S/g<a+(3-a)/570$ into $18/\sqrt3+\sqrt2(S/g+N_*/g)$ with the preceding rational bounds. The pivot side ratio is below four. A pivot prefix therefore gives $m c(Λ)<2(201/100)4^2/g^2<C_2/g^2$. It remains to treat $j>d$ in the zero- and one-large cases.

For $j>d$ let $j-1$ be the last index where the chosen normal strictly contains its rank-two prefix. The regularization proof denotes this index by its last strict index and denotes the first next trimmed fiber by $F_j$ here. The strict normal at $j-1$ is saturated, contains the rank-two prefix, and has rank exactly three by the pivot mass bound. Its recursive regularization is the rank-three base case and returns a regular rank-three containing lattice on the same coordinates. This is the particular lattice used to trim $F_j$, by the construction in I3, not an independently selected lattice. Let its basis, covolume and maximum integer fiber density be $B_{\rm old},c_{\rm old},m_{\rm old}$. The certificate of that base case gives $m_{\rm old}\ge m_{j-1}-2e\ge m_j-2e$, using the nonincreasing prefix masses. Its rank-three estimate is $m_{\rm old}c_{\rm old}\le(21729/1000)/g^3$.

Since $j$ follows the last strict index, the actual integer normal lattice of $F_j$ is precisely $\Lambda_j$, the saturated rank-two prefix. Restrictions of vectors in it to the first $j-1$ coordinates lie in the preceding prefix and hence in the span of $B_{\rm old}$. Set $C={\rm diag}(B_{\rm old},1)$ and $G=C^\top C$. Both summands are saturated, so $C$ spans the complete integer lattice in its real column space. Thus a real normal whose image under $C$ is integral has integer coordinates in that basis. The map $C$ carries the image annihilator of differences of $C^\top F_j$ isomorphically to the real normal space of $F_j$. Consequently its saturated integer basis $V$ gives $CV$ as a basis of that same $\Lambda_j$, and the affine image dimension is $4-2=2$. The suffix bound above uses this actual rank-two prefix, with its maximum density $m_j$ and not $m_{\rm old}$.

Whitening the image coordinates by $G^{-1/2}$ maps the difference lattice $\ker V^\top\cap\mathbb Z^4$ to the orthogonal complement of $G^{1/2}V$ with planar covolume
\[
 δ=\sqrt{\det(V^\top G V)}/\sqrt{\det G}=c(Λ_j)/c_{\rm old}.
\]
To see the identity, extend a basis of the kernel lattice with two integer columns $L$ such that $V^\top L=I_2$. They exist by saturation of $V$, which gives $V^\top\mathbb Z^4=\mathbb Z^2$. The full extended basis is unimodular by decomposing an integer vector via $V^\top$. After whitening it has full volume $1/\sqrt{\det G}$. Its last two columns project onto the normal plane as $G^{1/2}V(V^\top G V)^{-1}$, whose area is $1/\sqrt{\det(V^\top G V)}$. Multiplying by the planar covolume gives the full volume and proves the identity.

Write the full image as \(u=C^\top r=(u_{\rm old},r_j)\) and its box mean as \(\bar u\). Since \(G\) is block diagonal with blocks \(B_{\rm old}^\top B_{\rm old}\) and one, the squared whitened centered length is the sum of the two squared lengths. On the old block the trimming inequality gives at most \(R_{\rm tr}^2g^2/12\), since that trim uses covariance \((g^2/12)B_{\rm old}^\top B_{\rm old}\). The new coordinate lies in an interval of \(g\) integers with squared centered deviation below \(g^2/4\). The distribution of the untrimmed image factors into these two blocks, by independence of the new coordinate and the older ones. After trimming, each image point still has probability at most \(m_{\rm old}/g\) under the box law.

The whitened trimmed region lies in the ball of radius $g\sqrt{324/12+1/4}$ because the old coordinates are trimmed and the final interval has length $g-1$. Therefore its planar slice has area at most $A=π g^2(324/12+1/4)$. The image point count $M$ satisfies $M\le 2A/δ+2$ by the simplex count in I3. Each image point has mass at most $m_{\rm old}/g$ by independence. Moreover $\Pr[F_j]\ge m_j-e\ge999μ/1000$ by the prefix density premise and the Euclidean guard. The image has affine dimension two, so $M\ge3$. With no large suffix order this suffices for $M/(M-2)\le3$. If there is a large order $s_i$, the prefix probability bound at that step gives $m_{i+1}\le m_i\lceil g/s_i\rceil/g\le 2m_i/s_i$. The prefix masses are nonincreasing, so the earlier $m_j\ge m_i\ge (s_i/2)m_{i+1}\ge(g^{4/5}/2)m$. Each image point has mass at most $m_{\rm old}/g\le g^{-4}$, and the trimmed fiber has mass at least $m_j-e\ge(999/1000)m_j$. Hence
\[
 M\ge (999/2000)g^{4/5}(m g^4)>2^{37}>2^{36}.
\]
Here $m g^4\ge\mu g^4\ge1000005/1000000>1$ by I6 and $g^{4/5}\ge2^{196/5}>2^{39}$ by $g\ge2^{49}$. Also $999/2000>1/4$. In particular $M>2002$ gives $M/(M-2)<1001/1000$. For the predecessor density, $m_{\rm old}\ge m_j-3e$, while $m_j\ge(g^{4/5}/2)m$ and $e\le m/1000$. Since $g^{4/5}>2^{39}$, this yields
\[
 g^4 m_{\rm old}\ge(g^{4/5}/2-3/1000)g^4m>g^{4/5}/5 .
\]
The stronger rank-three estimate therefore gives coefficient three for this predecessor.

The planar count gives $(M-2)δ\le 2A$, so in both remaining cases
\[
 (m_j-e)c(Λ_j)\le M(m_{\rm old}/g)δ c_{\rm old}
 \le 2π(324/12+1/4) (M/(M-2)) g m_{\rm old}c_{\rm old}.
\]
To improve the planar factor for zero large suffix orders, use the convex hull of the very same $M$ whitened image points. It lies in a disk of radius $R_0=g\sqrt{324/12+1/4}$. If $3\le M\le6$, the determinant area formula on its $h\le M$ extreme vertices gives the upper bound $hR_0^2/2$. For the lower bound start with a triangulation into $h-2$ triangles and insert each other lattice image point. An interior insertion makes three triangles from one. An edge insertion splits each incident triangle in two. Thus all $M$ points become vertices and there are at least $M-2$ triangles. Each triangle is nondegenerate and its lattice difference determinant has magnitude at least $δ$, so area is at least $δ/2$. Combining bounds gives $Mδ\le M^2R_0^2/(M-2)\le9R_0^2$. For $M\ge7$, use the full disk area and the same lower bound to get $Mδ\le(14π/5)R_0^2<9R_0^2$. The resulting multiplier is $9(324/12+1/4)<246$. For one large suffix order the preceding density argument gives $M/(M-2)<1001/1000$ on this same set of points, so the full disk area gives multiplier below $172$.

The multiplication of estimates uses $\Pr[F_j]\ge m_j-e$ and independently $\Pr[F_j]\le M m_{\rm old}/g$ from the coordinate image distribution. The determinant gives $c(\Lambda_j)=δc_{\rm old}$. Thus $m_jc(\Lambda_j)\le[m_j/(m_j-e)](Mδ/g)m_{\rm old}c_{\rm old}$. In the one-large case the large suffix order makes the actual earlier $m_j$ large by monotonicity along the same prefix sequence, hence makes this same $m_{\rm old}$ large and qualifies this same rank-three lattice for the stronger coefficient three. This is the density and covolume quantity to be inserted in the suffix rectangle formula.

Apply the rectangle estimate to the final suffix. Its factors have already been bounded by $A_{\rm box}<101/100$ and $w/g<21/2$ with no large order, or by $A_{\rm box}<201/100$ and $w/g<12$ with one large order. In both cases $m/(m-e)$ and $m_j/(m_j-e)$ are at most $1000/999$. The general rank-three precursor bound is $C_3/g^3$. The resulting coefficients on its constant are less than
\[
 (1000/999)^2\cdot 2(101/100)(21/2)^2\cdot 246
 \quad\hbox{or}\quad
 (1000/999)^2\cdot 2(201/100)12^2\cdot172 .
\]
The first is below $55000$, with $55000C_3<300000$, and the second is below $100000$ with precursor coefficient three. This proves $mc(Λ)\le C_2/g^2$.

If regularization starts in rank one and returns a rank-two lattice from a recursive call, apply this calculation to the rank-two call and its selected sequence. This proves the needed rank-two mass-covolume estimate.

### Rank-one Euclidean covolume

Let $C_1=67000 C_2+1480000000+200$. For a rank-one regular output of I3 of mass $m\geμ$, choose the pivot prefix $j=1$ or the first prefix after the last strict normal, as for rank two. The suffix orders satisfy $s_i<g$ by the unit-vector argument, and their product is at most $h\le H_1<g^4$. Use widths $s_i$. Call $s_i\ge g^{4/5}$ large and write $L$ for their number, so $L\le4$. The earlier logarithmic bound gives small-order sum divided by $g$ below $1016/g+(5-L)g^{-1/5}<1/150$, since $g<q<2^{254}$ and $g\ge2^{49}$. Hence the padding is below $16e^{1/150}<17$, or $2e^{1/150}<203/100$ for $L\le1$. With $R_{\rm tr}\le20$ and $N_*/g\le1/1024$, the ratio $w/g$ is below six for a pivot prefix, below sixteen for a trimmed prefix and below thirteen for a trimmed prefix with $L\le1$.

For $j=1$, $m_j c(Λ_j)=1/g$, so the rectangle estimate gives $m c(Λ)<200/g$. For a nonpivot prefix the preceding strict normal is contained in the regular trimming lattice of rank $r=2$ or $3$, with mass $m_{\rm old}$ and covolume $c_{\rm old}$. Use the earlier diagonal basis $C$ and whitening. The current image normal has one primitive integer column $V$. A basis of $\ker V^\top$ extended by an integer column $L_0$ with $V^\top L_0=1$ is unimodular. The last whitened column has normal projection of length $1/\sqrt{V^\top C^\top C V}$, so the difference lattice has covolume $δ=c(Λ_j)/c_{\rm old}$. The section lies in a ball of radius $g\sqrt{R_{\rm tr}^2/12+1/4}<6g$. Its $M\ge r+1$ image points have mass at most $m_{\rm old}/g$ each, and I3 gives $(M-r)δ\le r!$ times the section volume.

For $r=3$ the ball gives $Mδ<22000g^3$ using $M/(M-3)\le4$, so $(m_j-e)c(Λ_j)\le22000(21729/1000)/g$, using the proved rank-three bound for $m_{\rm old}c_{\rm old}$. For $r=2$, the disk and $M/(M-2)\le3$ give $Mδ<680g^2$. If $L\ge2$, the suffix inequalities give $m_j\ge(g^{4/5}/2)^2m$. The previous rank-two mass is at most $g^{-2}$ by its pivots, so each image point has mass at most $g^{-3}$. The trimmed fiber has mass at least $m_j-e\ge(999/1000)m_j$, by I3 and $e\le m_j/1000$. Thus
\[
 M\ge(999/1000)m_j g^3\ge(999/4000)g^{3/5}(m g^4)>2^{26}.
\]
For the last comparison $m g^4\ge1000005/1000000>1$, $g^{3/5}\ge2^{147/5}>2^{29}$ and $999/4000>1/8$. Thus $M>2002$ and $M/(M-2)<1001/1000$. The squared radius is at most $(324/12+1/4)g^2$, so $Mδ<172g^2$ by $2(22/7)(324/12+1/4)(1001/1000)<172$. The two rank-two bounds give $(m_j-e)c(Λ_j)\le680 C_2/g$ or $172 C_2/g$.

In the rectangle estimate each trimming ratio is at most $1000/999$ and the density factor below $99/70$. The coefficients on $C_2/g$ are at most $(1000/999)^2(99/70)(203/100)13\cdot680$ and $(1000/999)^2(99/70)17\cdot16\cdot172$, both below 67000. The coefficient on $(21729/1000)/g$ is at most $(1000/999)^2(99/70)17\cdot16\cdot22000<20000000$. The $1480000000$ term of $C_1$ covers it since $20000000(21729/1000)<1480000000$. Hence $m c(Λ)\le C_1/g$ throughout, without imposing any passing test.

### Euclidean multiples in every heavy stack

Let $\mathcal V$ be the row space of a heavy stack with nonzero kernel vector $v$, with $v_0=0$. The stack fiber is that of any row-space basis. If some $w\in\mathcal V$ has $w_0\ne0$, then conditional on the independent box coordinates $w^\top r$ is uniform on $g$ distinct values through $r_\diamond$ since $g<q$ and $v^\top r$ is fixed. The guessing probability of $v^\top r$ is above $gθ$, so applying joint fibers to it on the box gives a normal lattice of density above $gμ$ since $gθ-4e>gμ$. If all of $\mathcal V$ has zeroth coordinate zero, apply joint fibers to its basis on the box. This gives a normal lattice of density above $μ$ containing $\mathcal V$ modulo $q$. Either lattice has rank at most three and contains the line modulo $q$.

At terminal rank three the dense covariance estimate above holds for every certified normal, for this sampler. It gives $c(Λ)\le C_3/(g^3μ)$. Rank four is impossible because its box fiber mass would be at most $g^{-4}<μ$.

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

Set ${\rm msis\_norm}=2$ in the concatenated integer coefficient basis of C5. For any kernel vector $v$ and any Euclidean-short multiple $x\equiv a v\bmod q$, $a\ne0$, the bound $2B_E<q$ forces $x_0=0$. Packing copies all other coordinates once, inserts zeros and commutes with reduction. Thus $A\hat x=aA\hat v=0\bmod q$ and $0<\|\hat x\|_2=\|x\|_2\le B_E$, which proves the universal Euclidean packing clause. The original infinity clause remains true at its own norm and radius, as shown in msis_bound. There the heavy-stack selection and lifting prove existence and recovery for the amended reduction. Neither the public seed law, ring matrix, ciphertext nor decryption operation counts use the solution norm. Targets proves extraction and the reduction cost.

## Targets

Fix any admitted parameters, system and evaluation points. Use C6–C7 for the fields and masks, n and n1 for the form and QAP arrays, and I2–I6 with mu_tr for admissibility and inversion. Ncmp proves the charged-mark bound. The statements below use the prescribed oracle budgets and recover only the external witness coordinates.

### Correctness with error $2/q$

Fix an external witness $w$, the statement, message and admissible evaluation points. Every tag extension used in n1 is an internal witness. If the prescribed weight of $v^{(0)}$ is zero decryption returns $\bot$. Otherwise the chosen target has nonzero weight, whenever the ordinary or direct-normalization branch is selected. The identities of n1 recover the exact key in these branches. They give the settled target value after the three exact integer logarithms and the equality $a_t+b_t-c_t=v^{(t)}$ in the ordinary branch, and directly in the branch where the chosen target base is zero. The evaluation-point branch recovers the exact key on every realization where it is called. Therefore failure is exactly the event of zero prescribed weight, which we bound next.

First consider the key weight for either fixed target. Let $L:F\to\mathbb F_q$ be the coefficient functional at one in the U product basis, nonzero because $L(1)=1$, and let $s=n/2-1$. Then the weight of a form value $x$ is $Q(x)=L(xσ^s(x))$, with $x$ uniform on the affine space with constant slot one and prescribed padding zero. The trace map is nonzero: the polynomial $\sum_{j=0}^{n-1}X^{q^j}$ has degree $q^{n-1}<q^n$ and cannot vanish at all $q^n$ field elements. The pairing $(a,b)\mapsto{\rm Tr}(ab)$ is therefore nondegenerate, since multiplication by a nonzero $a$ is invertible. Thus $L(x)={\rm Tr}(λ x)$ for a unique nonzero $λ$, by equality of the dimensions of the field and its scalar dual.

The polar form $Q(x+y)-Q(x)-Q(y)$ is
\[
 {\rm Tr}\!((σ^{-s}(λ x)+λσ^s(x)) y).
\]
Trace invariance under Frobenius gives this expression. By nondegeneracy, the radical solves $λ x+σ^s(λ)σ^{2s}(x)=0$. If there is one nonzero solution $x_0$, every other solution is $x_0$ times an element fixed by $σ^{2s}$, by dividing the two equations. Since $\gcd(2s,n)=2$, such a ratio is fixed by $σ^2$: use the integer Bezout identity for $2s,n$ and $σ^n=1$. There are at most $q^2$ of these ratios because they are roots of $X^{q^2}-X$. Hence the radical dimension is at most two and the polar rank at least $n-2$. The affine form domain has codimension ${\rm form\_pad}$. Restricting the polar form in either argument to its parallel linear space loses at most ${\rm form\_pad}$ ranks, by the rank of the omitted rows or columns. Therefore its rank is at least $n-2-2{\rm form\_pad}$, at least six in the scored shape.

For an affine quadratic of rank $d$ over the fixed odd prime field, the proportion of zeros is at most $1/q+q^{-d/2}$. Indeed, use the character sum $q^{-1}\sum_{a\in\mathbb F_q}\exp(2π i a Q/q)$ for its zero indicator. A linear change of variables diagonalizes the quadratic part in odd characteristic, by choosing a vector with a nonzero square coefficient, completing its square to isolate it, and iterating. With $a\ne0$ a one-variable sum for a nonzero square coefficient has magnitude $\sqrt q$, even with a linear term: by completing the square the linear term is a unit-magnitude factor, and the squared magnitude of $\sum_x\exp(2π i c x^2/q)$ is the sum over $x,y$ of $\exp(2π i c(x-y)(x+y)/q)$. The map to $x-y,x+y$ is invertible, and summing first over one new coordinate gives $q$, since only the other coordinate zero has a nonzero inner sum. Every other coordinate has character sum bounded by $q$. After normalization the contribution of all nonzero $a$ to the zero probability is at most $q^{-d/2}$, and the zero character contributes $1/q$. Here $n=4104$ and the single padding position give $d\ge4100>6$, so the key weight vanishes with probability at most $1/q+1/q^3$, and in particular at most $1/q+1/q^2$.

For the search probabilities condition on all scalar coins except $y$ and the seed matrix. Set $S(z)=\sum_cγ_cξ_c(z)$ on the affine form domain, a polynomial of total degree at most two. If it is identically zero, all ordinary bases vanish and the primary target base is zero, so a nonzero primary weight leads to direct normalization. Otherwise it vanishes with probability at most $2/q$ by the polynomial root bound. Independently the first factor $y(v)$ in any prescribed base is uniform and vanishes with probability $1/q$, so the base vanishes with probability at most $3/q$. For two distinct tag variants their two form values are jointly uniform on two copies of the domain: after fixing all other columns, the homogeneous column and a differing tag column give a two-by-two evaluation matrix of determinant $1$ or $-1$ in each free coefficient position. Likewise their two $y$ values are independent uniform, by the same determinant on the corresponding two coordinates and independently of the forms. Hence each pair of base-zero events for distinct tags has probability at most $9/q^2$. The event of one specified primary zero-corner base zero and a zero key weight of $v^{(1)}$ has probability at most $6/q^2$, by joint uniformity of their distinct tags and the key-weight bound.

The fallback requires at least one base zero among $a_0,b_0,c_0$, and either a zero secondary target weight or at least one base zero among $a_1,b_1,c_1$. Otherwise the selector gives an ordinary or direct normalization branch. The three events of the first kind paired with the secondary weight contribute at most $18/q^2$ and the nine pairs of base events contribute at most $81/q^2$. Thus fallback probability is at most $99/q^2\le135/q^2$. An ordinary secondary triple also requires a zero among the three primary ordinary bases, so its probability is at most $9/q$. All bounds hold conditional on the fixed scalar coins and therefore also unconditionally, and all selection events are independent of the integer sampler.

### Extraction and the reduction

Let $\mathcal A$ have the budget $Q<2^λ$ of generic group calls and at most $2^λ$ queries to each oracle. Fix one bit $b$ and messages $m_0,m_1$, and run the extraction experiment with $m_b$. The extractor reads the answered generic transcript without any oracle calls. It uses the protected extractor sketches for the plain sector. The empty alpha sector can be represented by zero records. It samples three independent probe vectors for each cell, uses the linear combinations of source-group records and pairings to form sketches, tests the sketches of the result and the difference when there is an old record, reconstructs each complete vector from its pivot assignment, rejects unless its first coordinate is one and every other coordinate is zero or one, tests $S$ on coordinates $1,\ldots,N$, and returns those $N$ external witness bits only after both checks. In rank at most three, there are at most four assignments with first coordinate 1 to test: row echelon pivot coordinates determine the vector, pivot 0 must be present, and at most two remaining pivot choices are bits. Output is therefore always $\bot$ or a witness. A record creation, result, or difference touches $O(K_1N_*+n)$ field elements, since a source-group record uses at most $K_1$ length-$(N_*+1)$ vectors or $6A_c$ values, and the pairings compute six such combined sketch vectors. For a pairing, forming the inner products in the G2 record or summing per left leg and combining the G1 vectors uses $O(K_1N_*+n)$ operations. A test uses $O(N_*)$ for elimination with at most three rows and $O(N_*+|S|)$ to generate and check the constant number of candidates. Initialization samples $6A_c(N_*+1)$ field values, enters the $L$ labels as records whose vectors are materialized on first use, and uses $O(nN+L)$ time. There are at most four tests per result. Thus the extractor uses $O((Q+1)(nN+|S|)+L)$ time because $K_1\le n$ and $N_*\ge1$.

The reduction on input uniform $A\in R_q^{k\times c_a}$ samples the seed and programs precisely the live nonconstant entries as $E(A_{ij})$. It samples all other answers lazily and independently, including column zero and the inactive columns. The invertible scalar split gives the exact required law. Precomputed dense $E$ gives a private programming bound of $c_a d^2$ products and additions each, below $(N_\star+n)D$ here. The kernel relation and norm check refer to this very same live challenge. Sample encryption coins, encrypt $m_b$, and simulate $\mathcal A$ once using the C7 group and oracle tables. Extract from the answered generic transcript without the adversary's output. The private test and recovery points are independent of the run.

The reduction attempts recovery for the first target result with private value differing from its reused record, using their difference, and for the target-label record if present. For each attempt compute three gradients at independent recovery points, test their span for a kernel vector, and run the selection and LIFT of msis_bound. By n, a kernel vector has $v_0=0$ and $A\hat v=0$. The lift and norm-preserving packing of ell return a nonzero solution with $\|\hat x\|_2\le B_E$, for the precise uniform instance costed by M1. Otherwise return $\bot$. Let $s_b$ be this reduction's success probability. The proved C7 implementation costs $t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT}$ for the maximal per-oracle query count $Q_H$, with $C_R=O((N_*+n)D+μ)$. I6 gives the premises $2B_E<q$ and $B_E^4<q^3$ of the polynomial-time lift. Thus the cost is $t+O(Q+d_RQ_H+μ)+{\rm poly}(D,\log q)$.

Here is how the first-mark bounds apply to these algorithms. The degree and view for the new field encoding and the needed gradient formula are derived above. The record invariant uses no inverse premise: setting all guesses to zero commutes with additions and pairings, and before the first mark every reused label comes from formally equal expressions. Formally equal target expressions have identical stacks by the fiber equations applied to their difference for every field search vector. Thus their records also have equal sketches. A good mark's stack is usable with the three field ties of Amendment C7 by the revised view. Its rank is at most three by the box pivot bound in I5. The full classification applies to every actual tied stack of dimension at most three, including zero-corner marks, because the three ties just derived are the original field identities. A kernel vector in its row space has coordinate 0 equal to zero, and its one-dimensional guessing probability is at least the stack's, by the replacement rank lemma in search_spread. The selection in Amendment msis_bound gives a short multiple at Euclidean radius $B_E$. The amended LIFT therefore succeeds on that selected kernel vector.

At a first good difference mark its difference is formally nonzero, so the cleared polynomial is nonzero in the coins at some fixed search vector. This makes it a nonzero joint polynomial in coins and search coordinates. The private test uses independent uniform search coordinates and valid coins; the product-set bound gives failure probability at most $d_f/(q-D)$. Earlier formal equalities are equalities at every private point by the record invariant, so outside this failure the reduction picks exactly this difference. The degree bound and the uniform valid coin ranges give probability at most $ε_f$ for this failure. For a first good key mark the target record already has its expression by the record invariant and persists. Name negatives are target-group results and receive the same private and sketch tests. For a recognized good mark, the coefficient-vanishing and derivative calculation of the algebraic view subsection place each sector gradient in that sector row space. There is no nonzero alpha stack. For any proper subspace of the mark row space choose a linear form zero on the subspace and nonzero on the row space. Its value on one gradient, divided by $π$, is a polynomial of degree at most $n+2+R_{\rm leg}$, using the seed-mode bound in the C7 degree ledger. This polynomial is nonzero by isolating the constant term in $ε$ and the independent products $s_X L_a(υ)R_j(υ)y_i$. The valid values for the independent coin coordinates have sizes at least $q-D$, by the independent coin support argument. The polynomial root bound, with $q-D$ in place of $q$ in its proof, bounds the chance of failing to increase the span while it is proper. Three independent points and rank at most three give failure at most $3(n+2+R_{\rm leg})/(q-D)\leε_f$, by $2n\le D$ and $R_{\rm leg}<n$ and the formula for $ε_f$. Thus on a good first mark with a kernel vector, except for the two exceptional events just bounded, the reduction finds a kernel vector in the appropriate span, and produces the MSIS output. The unconditional probability of such a mark is at most $s_b+2ε_f$.

For a good first mark with no kernel vector, the classification proved in Amendment C7 gives an extended witness in its row space. Its ordinary projection satisfies the external system. In that sector the linear map from a tuple of probes to $\sum_c W_cv_c$ has image the row space, as each matrix is symmetric and the sum of its images is the row space of the stack. Uniform independent probe tuples give three independent uniform vectors in this space, even conditional on the run. In dimension $a\le3$, the chance of failing to span is bounded by $\sum_{j=0}^{a-1}q^{j-3}<2/q$: equivalently the $a$ rows of the random $a$-by-3 coordinate matrix are independent uniform three-dimensional vectors and the next row falls in the span of $j$ independent previous rows with probability $q^{j-3}$. At a difference mark the extractor tests the record difference. If the old entry is a pure guess, a guess-free difference requires the result to contain that same guessed variable with coefficient one. The label has therefore been used in an answered call, possibly the current call, and has a zero record by the test. At a key mark it tests the record of the result that obtained the target label. An initially received record has zero stack and thus is no good mark. These facts from the record invariant show that if the sampled vectors span, the witness is among the assignments tested. So the probability of a good first mark with no kernel vector and with extractor failure is at most $2/q$.

Let $u=2Q+2$. Every target query run has a first mark. The protected initial and guessed-mark estimates and the charged-mark estimate of Amendment Ncmp bound their three probabilities by
\[
(\binom{L_1}{2}+\binom{L_2}{2}+\binom{L_T}{2})ε_f,\quad
N_{\rm cmp}(u)(θ+ε_f)
+(\binom{L+3u}{2}+L+3u)ε_f,\quad
2^λ/N_{\rm free},
\]
respectively. These estimates concern the same sampler, oracle and record laws and use only the already checked view and degree properties, budget, and label counts. Together with the two good-mark cases they cover the event of a target key query and no witness. Their sum is at most $s_b+E(u)$: the good-mark excess is $2ε_f+2/q\le (8u+8)ε_f$, using $ε_f\ge1/q$; the remaining terms of $E$ are nonnegative and its guess term contains $2^λ/N_{\rm free}$. By (P5) and the generic-ledger implication of Amendment Ncmp $E(2Q+2)\le(Q+1)/2^λ$. Hence for each $b$ the target-query and no-witness probability is at most $(Q+1)/2^λ+s_b$, with exactly the stated oracle budgets and one MSIS instance. This proves Theorem 5.9 with its extraction time and soundness as above.
