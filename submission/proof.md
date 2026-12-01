# Original cyclotomic Module-SIS with aligned corrections

## Amendment C5

Put $N_o=N+586$, $N_*=N_o+3$, $d=d_R=64$, $k=71$, $n=4608$, $s_0=64$, $A_c=3n/2$, $N_{\rm pub}=N+252$, $S_0=\lceil(D-1)/ν\rceil$, $c_a=ℓ-\mathrm{unused\_cols}$ and $m=kd(ℓ+1)$. Require $W+V\le 3m$:
\[
W=2kd(c_a+1)+2·256(c_a-2)+2k·256,
\]
\[
\begin{split}
V={}&2D+N_o+n_c+2099+(2K_1+6K_2+6)(N_{\rm pub}+4)+4K_2\\
&+(Δ-Δ/ν+2S_0+16)+(J+3)A_c+C_{\rm mask}\\
&+297216+60(n+J+1)+10000+521216+(N_o+1)+100\\
&+2107000+J+895000+2n(J+1).
\end{split}
\]
Require also $(J-1)Δ+N_o+5+35\le2D-2$.

### The original coefficient ring and its exact split coordinates

Use the coefficient ring $R=\mathbb Z[Y]/(Y^{64}+1)$ with the original polynomial basis $1,Y,\ldots,Y^{63}$. The challenge matrix is uniform over $R_q^{71\times c_a}$, where $R_q=R/qR$. The polynomial $Y^{64}+1$ is irreducible over the rationals by Eisenstein at 2 after translating by 1: the intermediate binomial coefficients are even by repeated squaring modulo two, and the constant is 2. The power basis is also the basis in which the solution's integer norms are measured. The split coordinates below evaluate scalar operations and encode uniform oracle responses; solutions are always represented and checked in the coefficient basis.

Take $\omega=10359452186428527605436343203440067497552205259388878191021578220384701716497$. The guard checks $\omega^{64}=-1\bmod q$, so $\omega$ has order 128, because its order divides 128 and does not divide 64. Put $\zeta=\omega^2$, of order 64. The distinct roots of $Y^{64}+1$ are $\omega\zeta^j$ for $0\le j<64$. Evaluation at these roots is a unital ring map $E:R_q\to\mathbb F_q^{64}$ with coordinatewise multiplication. A polynomial of degree less than 64 vanishing at all of them is zero, so $E$ is a bijection.

With $F_{jt}=\zeta^{jt}$ and $D_{tt}=\omega^t$, the evaluation matrix is $E=FD$. For $F^{-1}$ use the matrix $(\zeta^{-jt})$ followed by scaling by $1/64$; the geometric-series sum gives the inverse. Both Fourier matrices are symmetric. Therefore
\[
 E^{-1}=D^{-1}F^{-1},\quad E^\top=DF,\quad (E^{-1})^\top=F^{-1}D^{-1}.
\]
Each of these four maps uses at most $64\log_2(64)/2=192$ twiddle products and 64 diagonal products, hence at most 256 scalar field products. For the inverse, combine its uniform scale with the diagonal before or after the unnormalized inverse, using linearity. The butterfly bound follows by splitting a length-$2m$ transform into even and odd input indices, doing two length-$m$ transforms at the squared root, and combining paired outputs with one twiddle per $m$ positions. This recurrence has 6 stages of 32 products each; the additions, bit permutation and index lookups have no products. All twists and twiddles are fixed public scalar constants. They take a finite setup of $O(d^2+\log q)$ operations and no per-ciphertext data. In any split tuple $E(1)$ is the all-one vector, so a coefficient functional at $1$ can use the sum of a dual tuple without a transform.

The seed oracle returns a uniform tuple of 64 scalar values for each entry indexed by its row, column and seed. Entries use separate indices even when they share a column. They are independent except for repeated reads of the same index. The inverse splits these as the uniform matrix entries of the original $R_q$. In the reduction, applying $E$ to a genuinely uniform input matrix entry provides exactly the same distribution. The reduction returns its padded integer solution in the power basis of $R$.

### Fixed polynomial products for the form field

For use in C7, suppose two polynomials have degree below $t\le65$, with the second fixed. For $t\ge2$, use the distinct integer nodes $2-t,\ldots,t-1$ and the leading coefficient. With monic node polynomial $P$, prestore the fixed operand value divided by $P'(s)$ at each node $s$. Let $v_s$ be the variable value times that stored scalar, and $v_\infty$ the product of the top coefficients. The product equals $v_\infty P+\sum_s v_sP/(X-s)$: both sides have degree at most $2t-2$, agree in the top coefficient and agree at all $2t-2$ finite nodes. Thus the product uses at most $2t-1\le129$ field products for these residues and the top coefficient. The degree-zero case is one product. Evaluations at these integer nodes use Horner with fixed integer scaling by signed doubling and additions. The inverse interpolation may use a balanced node tree, multiplying child sums only by products of fixed linear factors $X-s$; multiplication by a single such factor uses shifts in the coefficient vector and signed doubling of a fixed bounded integer times each coefficient. The term $v_\infty P$ can use the same sequence of linear factors. All operations omitted from the product count here are copies or additions in the fixed form-field shape. The count $129$ is exactly the bound used by the displayed C7 circuits.

The remaining finite guard requires integral $0\le\mathrm{unused\_cols}\le N$, $\mathrm{ring\_mode}=d_R=64$, $\mathrm{ring\_log}=6$, $(q-1)\bmod(2d_R)=0$, $\lambda=100$, $N=391693$, $\nu=2048$, $n_c=1692$, $\mathrm{pack\_digits}=64$, $\mathrm{short\_columns}=0$, $\mathrm{form\_pad}=64$, $k=71$, $n=4608$, $s_0=64$, $K_1\ge K_2+1$, $K_2=18$ and $J\le24$. The construction uses these fixed sizes. The coefficient ledger in C7 evaluates both retained rows within $W+V\le3m$, and the guard also enforces the final shift bound displayed at the beginning of C5.

## Amendment InverseScope

Put $N_*=N+589$ and $T_*=R_{\rm tr}g\sqrt{N_*/3}$. Require $2^{49}\le g\le2^{54}$ and $20\mid g$. Also require
\[
 \Lambda_1\ge2\sqrt3 R_{\rm tr}\sqrt{N_*},\qquad
 \Lambda_2\ge27\sqrt2\pi R_{\rm tr}^2 N_*,\qquad
 \Lambda_3\ge144\sqrt2\pi R_{\rm tr}^3 N_*^{3/2},
\]
and $H_1T_*<q$, $4H_2T_*^2<q$, $54H_3T_*^3<q$. These are the checked guards for applying the unchanged inverse conditions on the complete internal box. The expression expands $T_*^2$ and $T_*^3$ with positive $R_{\rm tr}$ and $g$. All remaining inequalities of the original (I1)–(I6) are independent of the dimension and are already checked in the protected rules. In particular $g^{-4}<\mu_{\rm tr}<\theta$. The dimension-specific guards supply the original statements at the actual dimension $N_*$.

The original inverse lemma \(\texttt{lem:inverse}\) applies to a nonzero row with homogeneous coordinate zero and guessing probability above $\theta$. For that row, under the sampler in search_spread its linear form uses just the $N_*$ independent uniform box coordinates. This is precisely the point distribution the lemma uses, since the centered homogeneous coordinate is multiplied by zero. The lemma supplies a nonzero modular multiple with integer infinity norm at most $\beta$ and zero homogeneous coordinate. This application uses all the original inequalities at $N_*$. The changed ciphertext, form field, and coefficient ring implementation make no change to this independent box or the inverse conclusion.

For a stack with guessing probability above $\theta$, the pivot argument in search_spread gives rank at most three since rank four gives at most $g^{-4}$. Any nonzero row-space vector gives an image of the full stack output. If that vector is a form-kernel vector, its homogeneous coordinate is zero by Amendment n, and its largest fiber mass is at least the stack's. The inverse conclusion therefore holds for every such vector. This gives both heavy-stack assertions for the altered dimensions and view. For the packing assertion, every integer short multiple reduces to a scalar times the kernel vector, and slot-zero reduction and $2\beta<q$ force its homogeneous coordinate to vanish. Packing as in ell commutes with reduction and preserves its infinity norm and nonzeroness, so the output solves the uniform matrix challenge of C5 and msis_cols. The original deterministic \(\texttt{lem:lift}\) applies with $2\beta<q$ and $24\beta^4<q^3$, and at $N_*$ uses the same bounded-dimensional integer programs. It costs polynomial time in $N_*,\log q$. Targets constructs the reduction that uses it without altering the generic or random-oracle model.

## Amendment Ncmp

For the variable $u$ used by the bound $E$, set
\[
N_{\rm cmp}(u)=u(u+10)/8 .
\]
A good mark is a guess-free fixed-$r$ identity with nonzero stack and largest fiber probability above $\theta$. Rank and short-multiple existence follow from InverseScope. Any other nonformal fixed-$r$ identity uses a stack fiber of mass at most $\theta$. The count below bounds the corresponding pair and target events. The other terms of $E$ retain their protected expressions.

### Coupling and bad events

Fix $M,Q$. Use an independent uniform masked string through the first target query and sample the formal-equality transcript independently of coins and $r$. Run this simulation without stopping at the analytical target-hit test. Enter distinct received expressions. In a group with $k$ assigned valid strings and $t$ classified invalid strings, the probability that a newly tested string is valid is $(q-k)/(2^{ℓ_{\mathsf{lab}}}-k-t)$ by a uniform permutation of unclassified strings. Conditional on validity its exponent is uniform among the remaining $q-k$ field values. Share the validity bit between the simulations as long as the assigned counts agree. The simulator retains internal validity bits even when a failed multi-input call does not distinguish invalid positions in its public output. The adversary receives only the actual oracle response. Introduce a fresh variable only for a valid guessed operand, add formally new results, and assign each result a uniform remaining label. Each call adds at most three expression entries. Assign independent uniform exponents to valid symbolic guesses, using the same value for the evaluated run if free and redrawing uniformly from unused values otherwise. This yields the exact random injection law up to the first coincidence. The transcripts agree up to the first coincidence of formally distinct entries in one group. A resampled guess is already a bad coincidence. A good later collision cannot introduce a fresh guess and is marked by the result and old entry. Initial collisions receive the initial mark. Before any collision, a charged target query is a known target entry with a bad expression: an unassigned entry would give the guess mark. Thus every charged first mark belongs to the union of bad noninitial collisions and bad target-value events.

For a guess-dependent expression $D$ (a collision difference or a key entry), a nonzero guess coefficient is constant or a formally nonzero source expression, since only pairings multiply sources. The latter is nonzero after clearing at fixed $r$ by the source view and $\epsilon_f<1$. The event polynomial has degree at most $d_f+1$, including pure guess products of cleared degree at most eight. Independent coin supports of size at least $q-D_{\rm QAP}$ bound its root probability by $\epsilon_f$. Here $D_{\rm QAP}=D$ of Amendment D. Guess-free source differences cost $\epsilon_f$ by the source view. For guess-free target events the view bounds coincidence by $\epsilon_f$ unless there is a formal identity $D=\chi\kappa$ at the given $r$, where $\chi=0$ for a collision and 1 for a key. Such an identity for a formally distinct pair or a nonformal key has a nonzero fixed stack. A bad stack is light, so its fiber costs at most $θ$.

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

The bound $E$ with this comparison count has nonnegative coefficients and degree two: $N_{\rm free}>0$ and $L\ge1$ give this also for the expanded binomial term. Thus $E(2Q+2)-(Q+1)/2^λ$ is convex. By P5 it is nonpositive at $Q=0$ and at $Q=2^λ-1$, so it is nonpositive throughout. At $U=2^{λ+1}$ the change in $u(u+10)/8$ is $U^2/8+5U/4-3>2^{2λ-1}$, and all other terms in $E(U)-E(2)$ are nonnegative. P5 therefore gives $θ<2^{1-2λ}$. Also $E(2)\ge24\epsilon_f$ gives $\epsilon_f<1$.

Only the charged-mark union bound uses this count. The factor-one-half lemma uses uniform-mask coupling, initial and guessed marks use received comparisons and unassigned-label uniformity, and the reduction uses the degree, gradients, rank and short-vector bounds. None depends on the count. For $f_i=\Pr[\mathsf{Tgt}\wedge\mathsf{Fail}\mid b=i]$, Targets bounds $f_i\le(Q+1)/2^λ+s_i$. The factor-one-half lemma bounds successful guessing with failed extraction by $1/2+(f_0+f_1)/4$. For the common running time $t_R=t+O(Q+d_RQ_H+\mu)+\operatorname{poly}(D,\log q)$, each $s_i\le\operatorname{Adv}^{\rm MSIS}(t_R)$. Thus the error corollary gives $(Q+1)/2^{λ+1}+\operatorname{Adv}^{\rm MSIS}(t_R)$ at that extractor time. Outside the budgets probability at most one gives the corollary's trivial error $1/2$.

## Amendment D

Keep the external system $S$ on $N$ bits. Extend it internally by 586 unconstrained Boolean padding bits and three Boolean tags. Its $N_*+1$ positions include the homogeneous coordinate. The prescribed completion gives all eight tag variants of every external witness, and any satisfying internal assignment projects to an external witness.

Use $N_*+1$ distinct Booleanity points $d_0,\ldots,d_{N_*}$, a distinct key point $ρ$, and the same $n_c$ cosets of size $ν$ for the external constraints. Hence $D=N_o+5+ν n_c$. Use the protected subgroup placement in the finite scored algorithm with this $D$. The algebraic identities apply to every admissible set of points. At $d_0$ set $A=0,B=e_0$. At $d_i$, $i>0$, set $A=e_i-e_0,B=e_i$, including all pad and tag Booleanity points. Fix a public primitive eighth root $\omega_8$ in the scalar field, which exists because $8\mid q-1$. Set $c_*=(\omega_8+\omega_8^{-1})^{-1}$; indeed $(\omega_8+\omega_8^{-1})^2=2$ since $\omega_8^2+\omega_8^{-2}=0$. At $ρ$ set $A=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$ and $B=c_*(e_{\mathsf b_1}+e_{\mathsf b_2}-e_0)$. On the constraint cosets keep the protected evaluations, extending those linear forms by zero in all pad and tag entries. The coordinate polynomials are the unique interpolants of degree below $D$. Store their sparse point-value descriptions rather than a dense coordinate-by-degree table. Define $Z_0$ to vanish at all $d_i$ and $ρ$, $Z$ at every evaluation point except $ρ$, $Z_*=(X-ρ)Z$, and $L_ρ=Z/Z(ρ)$. Thus $Z_*=Z_0Z_{\mathcal K}$, where $Z_{\mathcal K}=\prod_t(X^ν-δ_t^ν)$ is the monic coset vanishing polynomial.

Here is the QAP criterion under this setup. For a symmetric $W$, $P_W=A^\top W B$ takes values $0$ at $d_0$, $W_{ii}-W_{0i}$ at $d_i$ with $i>0$, and $c_*^2(W_{\mathsf b_1,\mathsf b_1}+W_{\mathsf b_2,\mathsf b_2}+2W_{\mathsf b_1,\mathsf b_2}-W_{0,\mathsf b_1}-W_{0,\mathsf b_2})$ at $ρ$. Once the Booleanity tests hold, this last expression equals $W_{\mathsf b_1,\mathsf b_2}$, using symmetry and $2c_*^2=1$. On each constraint coset $P_W/Z_0$ is the list of terms in that constraint's quadratic test. Let $R_W$ be the polynomial of degree below $ν n_c$ interpolating these coset values. The sum of $X^a$ on $δ_t\mathcal G$ is zero unless $ν\mid a$, in which case it is $νδ_t^a$. Among degrees below $ν n_c$, the multiples of $ν$ give an invertible Vandermonde matrix in the distinct $δ_t^ν$. Consequently all coset sums vanish if and only if $R_W$ omits all divisible powers. Under the Booleanity and constraint tests, $P_W-W_{\mathsf b_1,\mathsf b_2} L_ρ-Z_0 R_W$ vanishes at every evaluation point. It is therefore divisible by $Z_*$, with quotient degree below $D-1$ from $\deg P_W\le2D-2$. Equivalently $P_W-Z_0R_W$ is divisible by $Z$ with quotient degree below $D$. Conversely, either such identity with an allowed $R$ implies the Booleanity values and the coset sum tests by evaluation, and $R$ is the unique interpolated remainder. In the key identity, evaluation at $ρ$ gives exactly the specified corner $W_{\mathsf b_1,\mathsf b_2}$. For a witness vector $v$, these identities apply to $vv^\top$, with $P_v=A_v B_v$ and key corner $\mathsf b_1\mathsf b_2$.

The new key evaluation has $A(ρ)=c_*(e_{\mathsf b_1}+e_{\mathsf b_2})$, which together with $A(d_i)=e_i-e_0$ for $i>0$ spans all form coordinates: the differences span the hyperplane of coordinate sum zero and $A(ρ)$ has coordinate sum $2c_*\ne0$. The vectors $B(d_i)=e_i$ are still a basis. These properties, the QAP criterion and the updated $D$ are the only changes in the generic comparison and coincidence arguments, explicitly used in C7. The point descriptions consist of the nonzero input terms and $O(D)$ point data. For evaluation of all coordinate polynomials at a scalar off the point set, tabulate the $D$ Lagrange weights there and accumulate the listed nonzero coordinate entries times their weights. For a witness, accumulate the point values of the two scalar witness polynomials and interpolate only those two polynomials, not the coordinate table. The same subgroup interpolation and vanishing-polynomial algorithms therefore give $O(|S|+D\log D+\log q)$ setup and the claimed scalar polynomial work with these point sets. The extra Booleanity evaluations and the key evaluation add only a constant number of nonzero coefficients. The score still uses the fixed original nonzero-coefficient charge.

### Six public rows and prescribed completions

Set $P=2097257$, $L=2^{42}$, and use the public nonnegative coordinate weights
\[
 w(j)=(16j+1,(j+1)^2\bmod P,(j+1)^3\bmod P,
       (j+1)^4\bmod P,C(j),(j+1)^5\bmod P),
 \qquad C(j)=\sum_{a=1}^4 w_a(j).
\]
Residues are the least nonnegative ones. The low singleton pad positions use $j=0,\ldots,14$. For each $i=4,\ldots,23$, choose a low pair at $a_i,a_i+2^{i-4}$ with $0\le a_i<256$ and both indices unused. At most $2(15+2(i-4))<256$ choices are forbidden, so the first available $a_i$ works. Use the first $N$ unused indices from 256 onward for the exterior coordinates.

The remaining ordinary high pairs introduce a binary difference $2^i$ in one specified direction. Use the directions and ranges $(1,24\le i\le40)$ and $(a,0\le i\le39)$ for $a=2,3,4,6$, giving $177$ pairs. In direction five their difference is the sum of the differences in directions one through four plus 1. The checksum has one choice for each $j=0,\ldots,39$. For odd $j$ use one high pair with difference $-2^j$ in direction five. For even $j=2i$ use two high pairs with differences $(0,-3^i)$ and $(-2^j,3^i)$ in directions five and six, and select the same member in both pairs. Start each high pair at the fixed weight $(L+1,0,0,0,2^{40},2^{31})$, and obtain its second member by adding its stated difference vector. Use another 57 pads fixed to one, each at this same weight. The shifted positive representations fit in $[0,2^{43})$ since $3^{19}<2^{31}$ and the largest binary differences are at most $2^{40}$. The total pad count is $15+2(20+177+60)+57=586$.

The six public linear forms have these weights on the exterior, their negatives on the pad coordinates, and zero on the three tags. Write $E_a$ for the exterior sum in direction $a$ on the given witness, and $B_a$ for the positive weight sum of the first pair members and the fixed-one pads. Take exactly $E_1\bmod16$ low singleton pads. Their sum in the first row is at most 1695 and equals that residue modulo sixteen. If $E_1\ne0$, the least exterior first weight exceeds 1695; if it is zero take no singles. The remaining first residual is nonnegative, divisible by sixteen, and below $2^{41}$ since the exterior sum of the indices is at most $N(N+551)/2$. Its bits at indices 4 through 40 choose the low and high first-direction pair differences. Choose exactly one member of every pair.

For $a=2,3,4,6$ let $L_a$ be the contribution of the chosen low singles and the chosen low second-minus-first differences. Then $|L_a|\le35(P-1)<2^{28}$ and
\[
 0\le X_a=E_a+2^{28}-L_a<2^{40},
\]
from $N(P-1)+2^{28}+35(P-1)<2^{40}$. Choose the corresponding high coefficients by the binary expansion of $X_a$. The even checksum halves always cancel in direction six. Set the homogeneous weights to $B_1$ in direction one and $B_a+2^{28}$ in directions $2,3,4,6$. This cancels those five directions as exact integers. Use homogeneous fifth weight $B_5+3\cdot2^{28}$. The fifth row minus the first four has zero residual from the low changes, while each selected ordinary high difference adds 1 to this residual from the pad weights. If $C$ counts these choices, select checksum bits for the integer $C<2^{40}$. These introduce $-C$ in the pad residual and cancel it. This cancels the fifth row as well. The first two rows supply $H^{(1)},H^{(2)}$ and all six supply the right perturbations. The construction takes fixed deterministic finite arithmetic and integer digit copies, separate from the sampled coins, and does not depend on the selected three tags.

## Amendment ell

Set $ℓ=\lceil N_o/d\rceil+3+\mathrm{unused\_cols}$. Pack the ordinary and prescribed pad coordinates consecutively in the $d$ basis slots of every ordinary column, padding its final partial word with zeros. Put each tag in the constant position of its separate next column. Append the stated number of inactive columns to the encoded witness with zero bits in every slot. The homogeneous coefficient has a separate column zero. All underlying columns are sampled uniformly and independently.

This injective placement preserves the coefficient infinity norm and commutes with reduction and scaling. The form begins with $v_0,(H^{(1)})^\top v,(H^{(2)})^\top v$; n supplies the matrix and zero slots. Thus a kernel vector has $v_0=0$, $A\hat v=0$, and its short multiple packs to a nonzero solution of the same norm in dimensions $kd_R,c_a d_R$. For each fixed honest tagged variant, condition on all other seed columns. Since $v_0=1$, column zero makes the matrix slots uniform; the constant stays one and padding zero. This affine law is used for the key weight and fallback below.

## Amendment C6

Require $18\le n\le4800$, $n$ even, ${\rm seed\_mode}=1$, $s_0={\rm seed\_degree}$ integral with $2\le s_0\le128$, $2s_0\mid n$, $2n\le D$, and $Δ\ge n+3$. Put $r_H=n/s_0$, an even integer. Require $r_H\mid(q^{s_0}-1)^{28}$. This is the C6 residue test. It ensures that every prime divisor of $r_H$ divides $q^{s_0}-1$. Amendment n gives the slots of the even field of degree $n=kd_R+{\rm form\_pad}$ for the half-turn and key-weight rank. Set $e=1$, $F_0=F_q$, and $Q=q^{s_0}$.

Use the explicit scalar $a$ of BinomialOrder and the monic polynomial $P_T(T)=T^n-a$. BinomialOrder proves its irreducibility over $F_q$ and that $U_0=T^{72}$ generates the degree-64 subfield $K$ with polynomial $X^{64}-a$. The ambient field has the successive power bases for $U_0$ and $T$ over $K$. With $\chi=a^{(q-1)/n}$, the reduced $j$th Frobenius of $T^b$ is $\chi^{jb}T^b$, since $q\equiv1\bmod n$ and $\chi\in F_q$. Its constants can be generated from consecutive powers for each fixed $j$ with $O(n)$ scalar operations. They are public and independent of instance data. The half-turn sends $T$ to $-T$ by the order calculation in BinomialOrder, so the reduced $V=zσ^{n/2}(z)$ has even powers only. The coefficient kernel and all three field projections use this monomial form.


## Amendment C7

Require $\mathrm{base\_degree}=\mathrm{base\_left}=\mathrm{base\_right}=\mathrm{scalar\_rel}=1$, $K_1=128$, $K_2=18$, $2K_1K_2=n$, $\mathrm{mask\_stride}=18$, $q\equiv1\bmod72$ and $C_{\rm mask}=41465$, with $\mathrm{independent\_masks}=1$ and $\mathrm{mask\_directions}=6$. Put $e=A_H=B_H=1$ and $h=n$. Put $\tau_F=σ^{n/2+1}$, $R_j=T^j$ for $0\le j<36$ and $L_b=T^{72(b\bmod64)+36\lfloor b/64\rfloor}$ for $0\le b<128$. A superscript plus is the reduced representative of $\tau_F$. Frobenius preserves each monomial exponent and scales its coefficient by a nonzero scalar.

For each residue modulo 72 the 64 applicable products $L_bR_j$ give exactly its monomial basis. The E/O lists use even/odd $j$ and V uses even $j$. These bases expand $U=zσ^{n/2-1}(z)$ and $V=zσ^{n/2}(z)$ with independent right digits and cells in each scale, with key basis element one. Extract a residue's weights by reading its coordinates. The following upper bounds also allow the generic representative multiplication by one and monic reductions.

For any two polynomials of degree below 65 with one fixed, use the integer-node rule of C5 at $-63,\ldots,64$ and infinity. The values and leading coefficient determine the product. This uses up to 129 products; the node evaluations and reconstruction use signed doubling and additions as in C5. For an input of degree at most 127, monic reduction uses two such products. Reverse through degree 127, take the lowest 64 coefficients times the fixed inverse of the reversed modulus truncated to 64, reduce modulo $X^{64}$ and reverse through degree 63 to obtain the quotient. This matches the 64 highest terms. Multiply the quotient by the fixed modulus and subtract. Thus one residue extraction with the initial inverse representative uses at most $3·129=387$ products. Transpose each linear circuit by reversing its additions and applying the same constants, preserving the product count. The full sparse form modulus separates these same base reductions by residue, so its degree-below-$2n$ inputs cost $R_e=72·258=18576$ for U, $R_e/2$ for the even V, and the same for their transposes. Both left degrees are at most 4572, both right degrees at most 35 and V at most 34. All tables are fixed.

### Factor masks and publication

For each right leg $ℓ$ independently sample $T_ℓ=\sum_{b=1}^6\omega_{ℓ,b}H^{(b)}$ with fresh uniform field coefficients, independent of all other coins. Add $T_{ℓ,i}$ to the first raw right coordinate only; it remains there after the hidden transform and vanishes on completed witnesses. The independent masks are uniform on the direction span even at fixed scales, unlike the former shared translate. Six directions and 54 legs take $O(N_*)$ additions by signed binary doubling, with no extra products or slots.


Use the bounded centered sampler specified in search_spread in the internal dimension and the following independent scalar coins. The evaluation coin $υ$ is uniform nonzero, the scalars $π,s_{\mathrm U},s_{\mathrm V},ζ_0,ζ_1,ζ'',η,Ω_{22}$ are independent uniform nonzero, $Ω_{12}$ and the coordinates $y_i$ are independent uniform scalars, and $τ$ is uniform off the evaluation points. Sample $ε$ uniformly from the field excluding $0,-1$. The three derived scales are $(η_1,η_2,η_3)=η(1,ε^2,ε^4)$. The primitive coins just listed have independent ranges. Use the ordinary and conjugate digits just defined. Write $z_-,z_\circ,z_+$ for the reduced vectors of linear form coefficients at Frobenius powers $n/2-1,n/2,n/2+1$, respectively, evaluating at $υ$ when used as scalars. Set
\[
 π_a=π(L_a(υ)+ε L_a^+(υ)),\quad
 s_{\rm leg}=s_{\mathrm X}R_{\rm leg}(υ),\quad
 γ_c=π_a s_{\rm leg},\quad
 \kappa=γ_{\rm key}L_ρ(τ).
\]
Set $s_{\mathrm X}=s_{\mathrm U}$ on E and O and $s_{\mathrm X}=s_{\mathrm V}$ on V. The right and product bases distinguish each leg and cell separately in each scale. Here $π_0=π(1+ε)\ne0$, hence $\kappa\ne0$ on valid coins. On E/O use the right mask
\[
 \vartheta_{\rm leg}
=R_{\rm leg}(υ)(η_1 z_\circ+η_2 z_+)
-ε^{-1}R_{\rm leg}^+(υ)(η_2 z_-+η_3 z_\circ),
\]
and on V use $R_{\rm leg}(υ)(η_3 z_+-η_1 z_-)$. For every input coordinate $i$ including tags, use the left row $π_a(y_i,A_i(τ))$ and the right column $(s_{\rm leg}(r_i+A_i(τ))+\vartheta_{{\rm leg},i}+T_{{\rm leg},i}, s_{\rm leg}(B_i(τ)-y_i))^\top$. Multiply each left row on the right by the hidden-basis matrix with rows $(1,Ω_{12})$ and $(0,Ω_{22})$, and each right column on the left by its inverse. These raw formulas specify the linear maps for G1, G2 and the Y exponent vector $(ζ'' y_i)_i$. Publish their contractions below and the G2 search bases $[s_{\rm leg}]_2$. There is one right sector. Put the fixed generator $G_T=e(G_1,G_2)=[1]_T$ in the target slot. The seed and masked message retain their layout. Decryption uses no target-slot input.

### Transmitted coordinates for the prescribed pads

Keep the full internal dimension $N_o+4$ for the sampler, QAP, forms and ring instance. For transmission let $N_{\rm pub}=N+252$. Retain homogeneous, exterior, 15 low-single and three tag slots, and one bit per ordinary pair or jointly selected checksum pair-of-pairs. Define $\mathcal T$ by retained columns. The homogeneous column adds all fixed-one and all first-pair units to $e_0$. An ordinary pair $(A,B)$ retains $B$ with column $e_B-e_A$. A doubled checksum choice has pairs $(A,B),(C,D)$ and retains $D$ with column $e_B-e_A+e_D-e_C$. Other columns are retained units. The retained rows are an identity and the actual completions are exactly these encodings. The 237 retained choice slots comprise low pairs, ordinary high pairs and the 40 checksum bits. All internal Boolean constraints and uniform draws remain.

Form the retained factor and Y exponents by pulling back the inputs with $\mathcal T^\top$ before per-leg products. Apply the same contraction on the common-direction ordinary array. For each such array $X$, append exponent $X_0^*=X_0+\sum_{i\in P}X_i$ on the 252 retained pad-choice positions $P$. Use 252 scalar additions and one generator multiplication for each extra point. The ordinary contraction gives $(v')^\top\mathcal T^\top X=v^\top X$. Starting from $X_0^*$ and subtracting unselected pads gives the same selected sum as starting from $X_0$ and adding selected pads. Exterior bits and tags are unchanged, so every full-witness identity uses the same operands.

For each extra exponent substitute its fixed sum before the usual formal comparison, degree test or sketch. Both substitutions use constant coefficients and add no queries. Initialize its source sketch by the same sum of the 253 old sketches, by linearity, within $O(nN+L)$ initialization since pad count is fixed. At each private recovery point prepare the appended leaf data by the same sum once in $C_R$, so replay reads one record per leaf. Then expand retained products into the raw exponent polynomials. The compared stack is $W_c=\mathcal T W'_c\mathcal T^\top$, $u_c=\mathcal T u'_c$, with $\mathcal T^\top$ onto and $\mathcal T$ injective. Rank and joint fiber law are preserved by $W_cr=\mathcal T W'_c(\mathcal T^\top r)$. Thus the full symmetry, passing tests, ties and recovery apply on the original sampler. Only the actual published names enter $L_1,L_2$; the formal expansion introduces no names. The ordinary retained sketches use the same linear substitutions.

### Honest cancellation with shared scalar degrees

Use the ordinary and conjugate digits above. In each of the sums below use the cells with the indicated right-leg type:
\[
 W_{\mathrm X}=\sum_{c\in C_{\mathrm X}}W_c L_a R_j,\quad
 W_{\mathrm X}^{+}=\sum_{c\in C_{\mathrm X}}W_c L_a^+R_j,\quad
 U^{-}=\sum_{c\in C_{\mathrm U}}W_c L_a R_j^+,\quad
 U^{\pm}=\sum_{c\in C_{\mathrm U}}W_c L_a^+R_j^+.
\]
The multiplication is of polynomial matrix coefficients and the displayed digit polynomials. Modulo $P_T$, $U^{\pm}=σ^{n/2+1}(W_U)$ because Frobenius acts on the coefficients from the scalar field and multiplies in the form field.

Factor $πη$ from the matched left-right mask products. Expanding $π_a/π=L_a(υ)+ε L_a^+(υ)$ and $(η_1,η_2,η_3)/η=(1,ε^2,ε^4)$ yields the following six coefficient polynomials, evaluated at $υ$:
\[
\begin{array}{c|l}
i & M_i \\
0 & W_U z_\circ-W_V z_-\\
1 & W_U^+z_\circ-W_V^+z_--U^-z_-\\
2 & W_U z_+-U^{\pm} z_-\\
3 & W_U^+z_+-U^-z_\circ \\
4 & W_V z_+-U^{\pm} z_\circ \\
5 & W_V^+z_+
\end{array}
\]
The paired contributions at degrees 1 and 3 use common lists. The three even degrees contain the separate field ties.

For honest coefficients and a witness, contract each matrix and the form vectors with its witness coordinates as in the matched factor expression. The two weight polynomials are $U=zσ^{n/2-1}(z)$ and $V=zσ^{n/2}(z)$ reduced in the form field, with the latter half-turn invariant. Evaluation of the three even-degree expressions in the form field gives zero by
$U z_\circ=V z_-$, $U z_+=σ^{n/2+1}(U) z_-$ and
$V z_+=σ^{n/2+1}(U) z_\circ$. Each follows by substituting the two products and commuting the factors. Thus the three even-degree polynomials are exactly divisible by $P_T$. These identities for honest masks leave the QAP and key-weight calculations unchanged.

### Six transmitted cancellation lists

The product degrees are at most $4572+35=4607$, also when either or both legs are conjugated. Thus the even quotients have length at most 4607 and the odd lists at 1 and 3 have length at most $4607+n=9215$. At 5 the V degree discount leaves 9214 slots.

Publish G2 lists with exponents $(πη/ζ'')ε^iυ^a$ for consecutive $a$ starting at zero, multiplied by $P_T(υ)$ only for even $i$. Lengths are $4607,9215,4607,9215,4607,9214$, summing to $C_{\rm mask}=41465$. Take the coefficients of $M_i/P_T$ for even grades and $M_i$ for odd grades. Their signed MSM paired with the witness-summed Y removes the exact mask. The $υ$ degree is at most $3n-3$. In the formal view the even lists affect the three separate ties only by multiples of $P_T$. Monic divisions and digit sums use $O(s_0n)$ operations and the polynomial products $O(n\log n)$ at fixed $s_0$.

### Scored encryption arithmetic

The benchmark charges $2^{30}$ for the $S_{\rm nz}$ nonzero QAP coefficients. The ledger below bounds the other scalar work by $3m$.

At $υ$, the two non-half-turn C6 maps use the same input powers in 72 blocks of side 64. For fixed row $c$ and input $x$, pair all 64 terms using $(c_i+x_{i+1})(c_{i+1}+x_i)-c_ic_{i+1}-x_ix_{i+1}$. The fixed products are in the row table; the 32 input terms are shared between all rows of both maps in the block. Each row uses 32 paired products. Thus two maps together cost $72(2·64·32+32)=297216$. A single map or transpose on any input costs $U_1=72(64·32+32)=149760$ by the same fixed-row algorithm applied to its matrix. The half-turn uses signs. Form the two scaled mask tables
\[
 A'=η_3(η_1 z_\circ+η_2 z_+),\quad
 B'=η_1(η_2 z_-+η_3 z_\circ).
\]
Precompute the three products of the two distinct $η$ scales that occur on the right. Thus evaluating the combined tables still uses at most four products per form coordinate. Their packed coefficient outputs have the same scales. Their difference $C'=A'-B'$ equals $η_2(η_3 z_+-η_1 z_-)$.

For each of the two mask functionals, view its live form coordinates as $k$ coefficient rows of length $d$. Apply $(E^{-1})^\top$ to each of these $2k$ rows. For a fixed input column, multiply each resulting row tuple coordinatewise by that row's seeded split entry, then add all $k$ products at each of the $d$ coordinates. This takes $2kd(c_a+1)$ products for both functionals and all live columns including zero. Apply $E^\top$ once to each summed tuple at the $c_a-3$ ordinary packed inputs for each functional. The equality $f(M_jb)=\sum_i \langle (E^{-1})^\top f_i,E(M_{ij})\odot E(b)\rangle$ proves the operation. At the four unit-only columns, use the sum of the coordinates instead, since $E(1)=\mathbf1$. At most $2(c_a-2)$ final transforms are budgeted, along with the $2k$ dual transforms, giving the displayed $W$. Recover the fixed first three form slots from their separate tables, and the next 61 form slots have zero contribution. For every dynamic scalar $x$, use successive finite differences for $16j+1$ and $(j+1)^a\bmod P$, $a=2,3,4,5$, initialized at the first index. The fifth differences are constant before reduction. Update lower differences in increasing order by adding the next higher one and reduce by one subtraction on wraparound. Track $x$ times each residue by the same additions, subtracting $Px$ at each corresponding wrap. Initialize with binary additions for the fixed integers, and skip the prescribed indices in the output. The fifth weight sums the four entries and the remaining pad weights are fixed integers, scaled by binary additions. Tags contribute zero. Thus all six row evaluations and first-two-row mask terms use only additions beyond the two charged products; $C'=A'-B'$ as above.

Partition the QAP roots into the $N_o+5$ Booleanity and key singleton factors and $n_c$ constraint cosets. Their vanishing factors at $τ$ are respectively $τ-p$ and $τ^ν-a^ν$ for a coset represented by $a$. Compute $τ^{2^j}$ for $1\le j\le11$ by successive squaring. On the list of $b=N_o+5+n_c$ factor values, ordered with singletons first, use prefix and suffix products to get their product and their outer complements. Prefix values through the singleton group and the whole list give $Z_0(τ)$ and $Z_*(τ)$. A first value and an end complement can be copied without multiplying by one. The full prefix uses $b-1$ products, the suffix excluding its unused first product uses $b-2$, and the $b-2$ interior complement products supply the rest. At a coset node of size $2^j$, split it into its two child cosets of size $2^{j-1}$. Each child's vanishing evaluation is the precomputed power $τ^{2^{j-1}}$ minus the corresponding public power of a representative. The two child complements are the outer complement at the parent times the sibling vanishing evaluation. With two multiplications per internal node of a $ν$-leaf tree, this provides all $Z_*(τ)/(τ-p)$ using $2(ν-1)n_c$ products after the outer pass. At $ρ$ the complement is $Z(τ)$. The sum of all products is at most $3b-5+11+2(ν-1)n_c=2D+N_o+n_c+11$, which fits the $2D+N_o+n_c+16$ term. The public QAP coefficients at $p$ are encoded with the fixed multiplier $1/Z_*'(p)$. Multiplying an encoded point coefficient by its cofactor now makes the exact Lagrange contribution with one multiplication. The 589 new Booleanity points use at most 1767 coefficient products. Together with the five entries at the key point these use at most 1772 of the 2083 products reserved in the constant 2099 of the first line of $V$. All these scalars are over $F_q$.

Pull back $y,A(τ),B(τ),r,A',B'$ and every integer mask direction by $\mathcal T^\top$ first. All per-leg scalar coefficients and the hidden basis are independent of the coordinate. Thus the linear exponent maps commute with this pullback, including the E/O identity after expanding it to $aV'_{\rm U}+bB'$. No raw per-leg exponent is computed. For the retained inputs G1 uses at most $(2K_1+2)(N_{\rm pub}+4)$ products. Share $A_i+(Ω_{12}/Ω_{22})y_i$ per coordinate and multiply by the precomputed $Ω_{22}π_a$ for the second left factor. The first factor and Y use one product per entry. For G2 set $U_i=B_i-y_i$ and use three shared products per coordinate for $V_i=r_i+A_i-(Ω_{12}/Ω_{22})U_i$, $V'_{{\rm U},i}=η_3s_{\rm U}V_i+A'_i$ and $V'_{{\rm V},i}=η_2s_{\rm V}V_i+C'_i$. The E/O first factor is $aV'_{{\rm U},i}+bB'_i$ with $a=R_{\rm leg}(υ)/η_3$ and $b=-ε^{-1}R_{\rm leg}^+(υ)/η_1$. Compute it by
\[
 (a+B'_i)(b+V'_{{\rm U},i})-ab-B'_iV'_{{\rm U},i}.
\]
Share $ab$ per leg and $B'_iV'_{{\rm U},i}$ per coordinate across all $2K_2$ E/O legs. The remaining product costs $2K_2$ per coordinate, V first factors cost $K_2$, and all three second-factor lists cost $3K_2$. Including four shared per-coordinate products, G2 costs $6K_2+4$ per coordinate. Retain the original $2K_2$ scale products and add $2K_2$ for the leg products $ab$. The combined coordinate cost is $2K_1+6K_2+6$.

For n1, obtain the tag Lagrange values from the third tag and by subtracting $c_*L_ρ$ from the first two tags. Reuse $L_ρ$ from key formation. Multiply the corrected ordinary $A+B$ sums by $ζ_0/U(τ)$, for $N_o+1$ products. Each fixed quotient needs at most two numerator products, one scale and one shifted product. The shared inverse scale, two products for $U$, two new right scales, their shared scale and $c_*L_ρ$ fit the remaining 100. Charge the two right lists' per-entry products in their correction slots.

Frobenius and power work costs $297216+7n$. Each left leg uses three products for the conjugate digit scale, $π$ and $Ω_{22}π$. Each right leg uses at most four for $s_{\rm leg}$, its ratio with $Ω_{22}$ and the remaining scales. The vector scales are charged in the right-factor bound. The remaining common scale ratios require at most twelve products, outside inversions. Each $γ_c$ costs one. These scale tables cost at most $10(2K_1+3K_2+A_c)<35n$. The compiled short digit evaluations use at most $72·31<n$ products and the left evaluations already use the compiled Frobenius table.

Power $(τ^ν)^{Δ/ν}$ using at most 508 products. The regular constants use this step, one initial scale and $J-1$ updates. The two sparse constants use their cached inverse and two products. Together these cost at most $J+510<2J+600$. Horner for the form modulus costs $n$. The extra $ε$ powers, mask scales, key factor and combination of grade constants need at most $4+2+3+16$ more products. The fixed bound is $297216+54n+12J+700\le297216+60(n+J+1)$. Up to ten inversions, including $Z_*(τ)$ and $U(τ)$, fit 10000 products.

### Fixed target arithmetic for encryption

Encrypt the key-oracle element by the same binary power. The $2,3,2$ tower gives bounds $5,11,5$ per lower-field product and hence at most 1024 base products per target product. Charge $508·1024$ for the key power and up to 1024 for the generator slot $[1]_T$, totaling 521216. For inversion, $p=q+A$, $A=147946756881789318990833708069417712966$, and
\[
 A^4-A^2+1=q·21888242871839275213430563804664787404649310511694458087810267520700626816493 .
\]
Multiplying by $A^2+1$ gives $p^6\equiv-1\bmod q$, so this Frobenius acts as inversion.

### Efficiency, setup and Corollary 5.8

With the fixed ring tables, Setup encodes the input by D and n1 in $O(|S|+D\log D+\log q)$. Each algorithm uses a seed query per entry and at most one key query. Tuple reads and products are linear in the stated matrix size. The bounded aggregate additions above and the C5 and n1 multiplication ledgers give uniform finite costs on this domain.

Define the family with a public branch on the instance shape and public parameters. For $λ=100$, the C5 shape $(N,ν,n_c)=(391693,2048,1692)$, the fixed scalar field of the gate, use the fixed admitted parameter tuple of this submission and the amended algorithms here, on the promise of an admissible system and evaluation-point tuple. At every other instance and security parameter use the original construction and the original parameter selection of the protected Corollary 5.8, including its original admissibility requirements. This branch makes no amendment to any step or assumption of that original family. Its bounds are precisely the untouched Corollary 5.8 bounds in the protected contract. The amendment concerns only the first branch. With the actual tuple of submitted parameters specialized for that branch, the selector and all algorithms are explicitly defined even for different systems of the same shape. On the amended branch, $g\le2^{54}$, $J\le24$, $\ell\le\lceil (N+586)/64\rceil+3+N$, and all polynomial degrees and ledgers are bounded by C5, D, and the displayed count proofs. For systems of linear size these give four uniform finite constants by dividing each upper bound by $λ N$, $λ^2 N/\log λ$, $λ N\log λ$, and $2^{λ/4}N^{1/4}$ respectively. In the fourth case the signed search gives $O(\sqrt{g}N^{1/4})$ and $\sqrt g\le4\cdot 2^{λ/4}$. The maximum of the two branches' constants for each of the four quantities proves the family bounds uniformly. The selector compares the public shape and security parameter. The amended admissibility calculations certify the fixed tuple once and are not repeated during routine setup or decryption. Setup reads the system once.

### Algebraic and reduction interfaces

In `lem:moore`, the field has degree $n$ and $z$ plays no role in the statement. To derive the property at the amended degree, if a combination of $d$ successive Frobenius columns is zero then a polynomial $\sum_{j=0}^{d-1}a_j X^{q^j}$ vanishes at the entries of $σ^s(h)$. Its roots are closed under $F_q$-linear combinations, and the independent entries give $q^d$ distinct roots. If any coefficient is nonzero, its degree is at most $q^{d-1}$, a contradiction. This proof uses only the field and its Frobenius.

Here is the full classification argument for the actual field ties of Amendment C7 with the specified $z$. Let $W_c$ be symmetric, pass the Booleanity tests, and satisfy the original three ties, with row space $\mathcal V$ of dimension $d\le3$ containing no kernel vector. The zero-dimensional case has zero stack. Let the columns of $U_*$ over $F_q$ be a basis of $\mathcal V$, with rows $u_i^\top$. These rows span $F_q^d$. For $s$ in $\mathcal I_*=\{n/2-1,n/2,n/2+1\}$, put $h_s=U_*^\topσ^s(z)$, and put $h_0=U_*^\top z$. Injectivity of $z$ on $\mathcal V$ means the entries of $h_0$ are independent over $F_q$. In particular $d\le n$, and the Moore property proved above gives that the three $h_s$ span over $\mathbb F_{q^n}$. Write $W_s$ for $W_U,W_V,σ^{n/2+1}(W_U)$ in the indicated order. Each $W_s$ has its rows and columns in the extension of $\mathcal V$, so $W_s=U_* X_s U_*^\top$ for a unique symmetric $X_s$. Indeed a left inverse $L_*$ of $U_*$ exists, and $X_s=L_*W_sL_*^\top$; projections back to $\mathcal V$ act identically on the columns and rows. The ties give $X_s h_{s'}=X_{s'}h_s$. If $\sum_s a_sh_s=0$, then $(\sum_s a_sX_s)h_{s'}=0$ for every $s'$, and spanning gives $\sum_s a_sX_s=0$. Thus there is a linear map $X$ with $X(h_s)=X_s$. The trilinear form $C(h,u,v)=u^\top X(h)v$ is symmetric in the last two slots and in the first and last slots by the ties, initially on spanning $h_s$ and then on all vectors by linearity. It is therefore fully symmetric. Each Booleanity test gives $C(h,u_i,u_i-u_0)=0$ on the spanning $h_s$, hence on all $h$. The identities $X_s=σ^s(X_{n-s})$ for $s=n/2-1,n/2$ follow from the relation between the first and third matrices and because $W_V$ has even $T$-degrees and $σ^{n/2}$ fixes the scalar coefficients, as $U_*$ and $L_*$ have field entries fixed by $σ$.

First suppose $u_0\ne0$. Extend $l_0=u_0$ to a basis $l_0,\ldots,l_{d-1}$ chosen from the rows. For each $δ\in\{0,1\}^{d-1}$, let $p_δ$ satisfy $l_0^\top p_δ=1$, $l_j^\top p_δ=δ_j$ for $j>0$, and set $w_δ=U_*p_δ$. Symmetry lets any repeated positive index in $C(l_i,l_j,l_k)$ be reduced via the test replacing one occurrence by $0$. Hence those values depend only on the set of positive indices present. Conversely the cube of the linear functional $p_δ$ takes the value $\prod_{i\in A}δ_i$ for this set $A$, and all sets occur since $d-1\le2$. The matrix of these values indexed by $A,δ$ is invertible: indexing $δ$ by its support gives the subset-incidence matrix, triangular with diagonal 1 in any inclusion-compatible ordering. Therefore
\[
 X(h)=\sum_δ c_δ(h^\top p_δ)p_δ p_δ^\top
\]
for coefficients in the extension field. The squares $p_δ p_δ^\top$ are independent by the same evaluation matrix, now on pairs of basis vectors since $d-1\le2$. Write $z_δ=z(w_δ)=h_0^\top p_δ\ne0$. Comparing coefficients of the squares in $X_s=σ^s(X_{n-s})$ gives $c_δσ^s(z_δ)=σ^s(c_δ)z_δ$ for the two consecutive $s$. Hence $c_δ/z_δ$ is fixed by $σ$ and belongs to $F_q$, as the fixed points of $x\mapsto x^q$ are exactly this field. Write it as $χ_δ$. Returning from the matrix restriction gives $W_s=\sum_δχ_δ z_δσ^s(z_δ)w_δ w_δ^\top$. In particular the first two polynomial representatives give the stack $\sum_δχ_δ\mathbf H(w_δ)$.

Let $f$ be any field-linear test that vanishes on the cells. It vanishes on the $W_s$. Put $Q_*=\sum_δχ_δ f(w_δ w_δ^\top)p_δ p_δ^\top$, a matrix over $F_q$. The vanishing gives $h_0^\top Q_* h_s=0$ for all three $s$, hence $h_0^\top Q_*=0$. Independence of the entries of $h_0$ over $F_q$ implies $Q_*=0$, so independence of the squares implies $χ_δ f(w_δ w_δ^\top)=0$ for every $δ$. Apply this to all Booleanity tests to deduce that any nonzero coefficient is on a Boolean assignment. If every external constraint test passes, apply the same argument to them to see that each supported assignment is a witness. In any representation by honest stacks of Boolean assignments in $\mathcal V$, the assignments equal some $w_δ$ because their evaluations on the chosen basis fix their $p_δ$. Hence the same test argument applies to any such representation.

If $u_0=0$, take any basis $l_1,\ldots,l_d$ from the other rows. Booleanity implies $C(h,l_i,l_i)=0$, so by symmetry every coordinate of the trilinear form with a repeated index vanishes. This gives zero if $d<3$. For $d=3$ its only possible value on distinct indices is a shared scalar $c$. Evaluating $X_s=σ^s(X_{n-s})$ on pairs of different basis vectors gives $c  h_s=σ^s(c)h_0$ in the basis $l_1,l_2,l_3$, since $h_s$ is obtained from $h_0$ by Frobenius and the basis is over $F_q$. If $c\ne0$, the first two consecutive vectors $h_s$ would both be proportional to $h_0$, impossible by the Moore independence of the three vectors in dimension three. So again $X=0$, and the stack vanishes. This proves the classification clauses, including that a nonzero usable stack in the stated case has a witness in its row space.

The heavy-stack rank and inverse clauses hold by InverseScope under the actual bounded sampler, with the same threshold $\theta$ used in Ncmp. For the packing clause, the zero homogeneous coordinate and the remaining kernel equations are exactly those of n. If $x\equiv av\bmod q$ with $a\ne0$ and $\|x\|_\infty\le\beta$, then $x_0=0$. Copying the other coordinates and inserting zeros preserves nonzeroness and the infinity norm and gives $A\hat x=aA\hat v=0\bmod q$. This is a solution to the original uniform Module-SIS instance programmed in Targets.

### Degree, view and recovery gradients

Fix the seeded matrix and hence the form coefficients. For source exponents $a$ in G1 and $b$ in G2 include their generators. A guess-free target expression is
\[
 \mathsf E=\sum_{a,b}D_{ab} a b .
\]
The coefficients are fixed. Absorb the initial target generator into $D_{1,1}$ since its exponent is $1·1$. This represents every target expression by induction over source operations, pairings and target linear combinations. The label ledger already includes one ciphertext target slot: a duplicate generator adds no distinct label. The coefficient expansion adds no oracle query. The factor $ϖ=Ω_{22}ζ_0ζ_1ζ''ε$ clears all denominators in every paired product. For degree accounting put $e_*=1$, since C6 admits the bounded seed branch. The degree of $π_a$ is at most $n+e_*$: the ordinary and conjugated left degrees are each at most $n-1$ and the two independent scalar factors are $π,ε$. The QAP factors have degree below $D$, and the hidden-basis matrix supplies at most one further factor. The sparse and shifted G1 powers have degree at most $D$ including scale, and the Y exponent has degree two. The fixed degree bound for G1 is therefore $d_1=D+n+2+e_*$. The degree of $γ_c$ is at most $n+35+2$ by the right degree. The key scale still has degree three.

Sparse multipliers have degree at most $D+2$, giving cleared degree at most $D+n+35+8\le2D+n+6$ since $35<n$ and $2n\le D$. Amendment D uses $N_o+4$ points $d_i$ and one additional point $ρ$, so $Z_0$ has degree $N_o+5$. Thus the regular multiplier $Z_0(τ)τ^{j∆}$ has degree at most $(J-1)∆+N_o+5$. C5 bounds that degree plus $35$ by $2D-2$. Add the cell scale and the four remaining clearing factors to get at most $2D+n+4$. Raw right factors before masks have cleared degree at most $D+35+6$. Each right-mask term has degree at most $2n-2$ in $υ$ and scalar factor $ηε^i$ for $0\le i\le4$, so its degree after clearing is at most $2n+8$. A cancellation basis has $υ$-degree at most $3n-3$ and scalar factor $πηε^i/ζ''$ for $0\le i\le5$. Cancelling the denominator with the clearing factor leaves degree at most $3n+8$ in total. Search bases have cleared degree at most $n+5$. Since $2n\le D$, all G2 exponents after clearing fit $d_2=2D+n+6+2e_*K_2$. The cleared key term and the constant generator fit $D+8$. The product degree before a guessed-operand factor is at most $d_1+d_2=3D+2n+8+e_*(2K_2+1)$. By C5, $K_1\ge K_2+1$. Thus this bound is at most $d_f=3D+2n+2K_1+7$. The extra guess factor of degree one and all listed separate bounds fit $(q-D)ε_f$ by its protected formula. The search coordinates enter only linearly, within the same degree bounds.

For any fixed $r$, the valid scalar coin sets are independent with sizes at least $q-D$, including the two exclusions on $ε$ and the $D$ exclusions on $τ$. The clearing factor is nonzero there. The product-set bound proved in Targets shows that an identity holding on all valid coins is a polynomial identity after clearing, because $d_f<q-D$ by P5 and $ε_f=(d_f+60)/(q-D)$. A nonidentity has coincidence probability at most $d_f/(q-D)\leε_f$. At $\mathsf E=χ\kappa$ the expanded form already uses only the plain sector, including its constant generator pair.

Write the two transformed left exponents as $F_1^{a,i}=π_a y_i$ and $F_2^{a,i}=π_a(Ω_{12}y_i+Ω_{22}A_i)$. The right exponents are
\[
 H_1^{{\rm leg},j}=ℓ_{{\rm leg},j}
-(Ω_{12}/Ω_{22})s_{\rm leg}(B_j-y_j),\quad
 H_2^{{\rm leg},j}=s_{\rm leg}(B_j-y_j)/Ω_{22},
\]
where $ℓ_{{\rm leg},j}=s_{\rm leg}(r_j+A_j)+\vartheta_{{\rm leg},j}+T_{{\rm leg},j}$ is independent of the hidden basis. No other G2 input contains a hidden-basis variable. Each $T_ℓ$ is linear in independent coins, with lower cleared degree than the existing right masks. For any G1 input $a$ denote its evaluation at $Ω_{22}=0$ by $\widetilde a$; for $F_2^{a,i}$ this is $Ω_{12}F_1^{a,i}$. Take the part of the Laurent identity with $Ω_{22}^{-1}$ and positive degree in $Ω_{12}$. Cancel its common factor $-Ω_{12}/Ω_{22}$. The resulting identity is
\[
 \sum_{a,{\rm leg},j}δ_{a,{\rm leg},j} \widetilde a s_{\rm leg}(B_j-y_j)=0,
\]
where $δ_{a,{\rm leg},j}$ is the coefficient of the pair with $H_1^{{\rm leg},j}$, subtracting the matched coefficient of $F_2^{a,i},H_2^{{\rm leg},j}$ if its G1 input is $F_1^{a,i}$. This follows because only a second left coordinate produces a positive $Ω_{12}$-degree when paired with $H_2$. Substitute $y_i=B_i(τ)+z_i$ with independent indeterminates $z_i$. Then $B_j-y_j=-z_j$, so the coefficient of $z_{j_0}$ is $-\sum_{a,{\rm leg}}δ_{a,{\rm leg},j_0}s_{\rm leg}\widetilde a(B)$ and is zero. Any $z_i$ term of $\widetilde a(B+z)$ contributes degree two, hence cannot enter. The fixed index is $j_0$; no factor $B_{j_0}$ remains.

The left-input types in the sum are $1,ζ_0 p(τ),ζ_1τ^v,ζ''B_i,π_a B_i,Ω_{12}π_a B_i$, separated by degrees in $ζ_0,ζ_1,ζ'',π,Ω_{12}$. The polynomials $p$ include the sparse powers and the new quotient difference polynomials. In the first four types the right basis polynomials distinguish the legs in each scale family. The $ζ_1$ powers are distinct and the $B_i$ are independent by their $d_j$ values. The polynomials in the $ζ_0$ type need not be independent: the identity says for each leg and right coordinate $j_0$ their coefficient-weighted sum is the zero polynomial in $τ$. In this type each $\widetilde a$ is the full first input independent of $y$ and the hidden basis, so its aggregate ordinary pairing with that $H_1^{{\rm leg},j_0}$ vanishes at every coin and every $r$. For the last two types use the constant term in $ε$, giving the independent products $π s_{\mathrm X}L_a(υ)R_{\rm leg}(υ)$. For each coordinate and $j_0$, the relation is linear in $B_i(τ)$; evaluating the polynomial relation at $d_i$ isolates its $i$-th coefficient by Amendment D. Thus the matched factor coefficients agree individually and all unmatched first-right terms cancel identically as sums, which is sufficient both for the class comparison and the derivative. Formal projection onto first-left factors continues to respect formal equality and receives no contribution from the $ζ_0$ type.

In the multidegree with one $π$ and zero degrees in $ζ_0,ζ_1,ζ''$ and net hidden-basis degree, the pairs are the matched factor products, first-left pairs with the search bases and generator, the correction lists in two matching inverse-scale classes, and the Y column with cancellation bases. This enumeration follows by checking the degrees of the published exponents: the left first factors have one $π$, the left second also has one hidden-basis degree, and the three other nonconstant left types carry only one of the three scales. The right factor scales and correction types above are their only complementary types. The left-generator pair with any published right exponent of degree one in $π$ has an inverse scale and cannot enter this class. Define $W_c$ by matched factor coefficients, and $u_c$ by minus the first-left search-pair coefficients. The class identity is
\[
 \sum_cγ_c b_c+\Phi_*=χ\kappa,\quad
 b_c=y^\top(W_cr-u_c)+y^\top(W_c-W_c^\top)A(τ)
+(P_{W_c}+Z_c h_c+Z_0 R_c)(τ).
\]
Here the two correction types produce $Z_c h_c+Z_0R_c$ with allowed $R_c$, by the residue-preserving monic division proved in n1. The term $\Phi_*$ collects the masks from the factor products, the Y cancellation products and the first-left generator pairs. It is free of all $s_{\mathrm X}$, including the newly added mask contributions. Taking the constant term in $ε$ and the coordinates in the independent lists $π s_{\mathrm X}L_a(υ)R_{\rm leg}(υ)$ gives $b_c=0$ except at the key cell, where $b_c=χ L_ρ$. The original identity then also gives $\Phi_*=0$. For each $b,ℓ$, the coefficient of $\omega_{ℓ,b}$ in the class of one $\pi$ and neutral hidden basis degrees is exactly $\sum_a\pi_a y^\top W_{(a,ℓ)}H^{(b)}$. This follows because only $H_1^ℓ$ contains that mask variable and only the first transformed left factors have one $\pi$ without another basis degree. Taking the constant term in $ε$ and using independence of the $L_a(\upsilon)$, then comparing $y$ coefficients, gives $W_{(a,ℓ)}H^{(b)}=0$ in every cell. The old cancellation equations follow on setting all the new variables to zero. Thus the masking introduces a formal orthogonality test, preserving the old tie analysis and all fiber equations.

For each $c$, the linear coefficient in $y$ at $d_0$ gives $W_c r=u_c$. The same comparison at $ρ,d_i$ shows $W_c-W_c^\top$ vanishes on the spanning vectors in Amendment D, hence $W_c$ is symmetric. The constant coefficient gives $\deg Z_c h_c\le2D-2$ since the $P_{W_c},Z_0R_c,L_ρ$ terms have that bound. Thus $\deg h_c<D$ for a non-key cell or $<D-1$ in the key cell. The QAP identities in Amendment D give all Booleanity and constraint tests, with the ordinary or keyed vanishing factor as applicable. In particular the Booleanity tests follow first by checking the $d_i$, where the key polynomial is zero. In the key cell evaluate then at $ρ$ where the two vanishing factors are zero. The Booleanity equalities reduce $P_{W_c}(ρ)$ to $(W_c)_{\mathsf b_1,\mathsf b_2}$ in the new key evaluation. Therefore $(W_c)_{\mathsf b_1,\mathsf b_2}=χ$. In $Φ_*$ take the part linear in $η$ and compare the separate coefficients of $ε^0,ε^2,ε^4$. The table of matched factors gives $πy^\top M_i(υ)$ at these degrees. Y pairs from the even lists add only multiples of $P_T(υ)$. Odd lists have disjoint $ε$ degrees, and generator terms have degree zero in $η$. The primitive coin independence and degree bound above justify coefficient comparison. Comparing the $y$ coefficients modulo $P_T$ gives all three original field ties, so the full classification through rank three applies.

If $r'$ replaces $r$, the coefficient-matching result shows the difference in the target value is $\sum_cγ_c y^\top W_c(r'-r)$, because no other exponents depend on $r$. Thus the identity remains valid throughout its prescribed locus. If all stacks are zero, it holds formally at every $r'$ and the key corner forces $χ=0$. If an identity is formal for all $r$, its equations $W_c r=u_c$ for every $r$ force all $W_c=0$ and again $χ=0$. A difference of source expressions pairs with the other source generator to an expression of zero stack. If it vanishes identically at any fixed $r$, this argument says it is formally zero, so formally different source expressions have the stated coincidence bound. This proves the view clauses with the new corner and one actual sector.

The formal derivative of the target expression with respect to the search coordinates, for a marked identity, is the vector $\sum_cγ_c W_c^\top y$. To compute it use the private evaluation and reverse accumulation of the reduction. At each recovery point project the G1 input polynomials by setting $Ω_{12}=Ω_{22}=0$ and taking the part linear in $π$; these are exactly the first left coordinates. This is a linear projection and therefore respects formal equality of G1 expressions. Ordinary first-right derivatives are $s_{\rm leg}b_j$ on the independent retained columns $b_j$. An appended first-right leaf has derivative $s_{\rm leg}b_*$ with $b_*=b_0+\sum_{i\in P}b_i$ common to all legs. Record its coefficient in one temporary slot; all remaining G2 derivatives vanish. The matched $F_1,H_1$ coefficients are precisely the coefficients of the projected product in the derivative. Since unmatched first-right coefficients vanish for a marked identity, this is its full stack gradient. Formally equal targets have zero difference stack and the same gradients; formally equal G2 inputs also have equal expanded derivatives by pairing their difference with a first-left input and applying the zero-stack result. The projected gradients always lie in the marked row space. For a nonzero linear functional on it that vanishes on a given proper subspace, the derivative polynomial after dividing by $π$ is nonzero: take its degree-zero coefficient in $ε$ and the independent products $s_{\mathrm X}L_a(υ)R_{\rm leg}(υ)y_i$. Its degree is at most $n+2+R_{\rm leg}$, establishing the recovery comparison used in Targets. 

The running time with the revised exponent lists has the bound
\[
 t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT},\quad
 C_R=8I+3L+2C_{\rm post}+C_{\rm set}+C_{\rm desc},
\]
Here $I$ is one initial exponent computation, $C_{\rm post}$ one trial's postprocessing, $C_{\rm set}$ transcript initialization, and $C_{\rm desc}$ the description.

Store assignments per group keyed by both label and exponent, marking excluded strings in the same label table. Each record keeps its private test value and first expression reference or zero. For an unclassified operand, one status lookup, integer sample and comparison against the remaining exponent count out of unclassified strings, unused-exponent sample if accepted, two insertions and two counter updates cost at most eight. Rejections only record exclusion and update the denominator count. This is the conditional uniform-injection law. At most two writes attach zero records to record-less operands. For each result budget 24: two lookups, up to six arithmetic operations at the true and test points, lookup and unused-label allocation and two insertions (four), two counter updates, six log writes, four for test comparison, first-difference recording, log advancement and name eligibility. Repeated assignments keep the old record. On a first eligible name request, the same routine evaluates the negative as an output recipe, records its difference against the first recipe at the opposite if necessary, and allocates at most one new opposite label. An already named request reuses the name and has no new output recipe. Ineligible requests are rejected.

At each of the six recovery points perform a forward pass for a projected scalar $a^\flat$ at every G1 node. At leaves substitute $Ω_{12}=Ω_{22}=0$ and retain only the part linear in $π$: ordinary first-left leaves keep their prepared values, and an appended first-left uses the prepared sum of its projected leaves. The rest have zero projection. This is the formal projection, evaluated at the recovery coins after applying it. Each G1 linear operation computes the same linear combination of the projected predecessor values, taking at most two products and one addition. These are the only G1 operations. Do not evaluate unprojected group values in this forward pass. The two actual values used to detect a mark belong to the real run and the separate private test point already counted in the simulation. At a pairing node the scalar needed for recovery is its stored $a^\flat$, not its actual first operand.

For a trial place adjoints $+1,-1$ on the result and old root for a difference, or $+1$ on the target record for a key. Traverse target and G2 nodes in reverse. Propagate through a linear operation by multiplying by the known coefficients and accumulating. Propagate a name output adjoint by its negative to its operand. For a pairing with first operand $a$ and second operand $b$, accumulate the incoming adjoint times $a^\flat$ into the adjoint for $b$. An ordinary first-right leaf adds its adjoint times $s_{\rm leg}$ to coordinate $j$; an appended first-right adds the same product to the temporary starred slot. Other leaves add zero. No forward G2 or target values are needed for these linear adjoint operations. This is the chain rule for the formal expression formed by replacing the first operand of every pairing by its projected expression and then setting guessed leaves to zero. The preceding coefficient comparison identifies its derivative with the marked stack gradient. All operands use their stored first recipe, and the mark's new recipe remains a distinct root even when its output label is old.

Each forward pass costs at most three operations per call. In a reverse pass, at most two predecessor edges or leaf accesses per call cost at most three operations each, including a product and an accumulation for each projected pairing edge or nonzero derivative leaf. An additional operation per call covers zero initialization. The two trials thereby cost at most $3+2(6+1)=17$ per recovery point per call. Thus $24+2·8+2+2+6·17=146\le148$. The key oracle needs lookup, sample and insertion, and the seed oracle uses $d_R$ coordinate samples instead of one, giving $(d_R+5)Q_H$.

For each of at most eight points, evaluate $O(N_*)$ degree-below-$D$ polynomials, advance $O(D+n)$ powers, and form $O(nD)$ QAP scalars and $O(nN_*)$ factors. Naive ring masks take $O(nd_R+nN_*)$. For each of at most three gradients add the starred coefficient to coordinate zero and all 252 pad positions before sparse expansion. The 253 additions and embedding fit $O(N_*)$ per gradient. Apply the form map and its fixed-width solve. These and the fixed mask, oracle table, label and advice costs give $C_R=O((N_*+n)D+μ)$, since $d_R,n,N_*\le D$. Each trial uses at most one LIFT. This proves the displayed bound and $t+O(Q+d_RQ_H+μ)+{\rm poly}(D,\log q)$. Extractor sketches use the same coefficient arrays regardless of form packing.

## Amendment P1

Require $Δ\le D$, $J=\lceil((D-1)+νn_c)/Δ\rceil$, $J'=1$, $ν\midΔ$ and $n\le D$. This covers the non-sparse merged interval of n1. Since $(J-1)Δ<U_*=(D-1)+νn_c$ and the shifts preserve residues modulo $ν$, the degree bound for each multiplier $Z_0X^{jΔ}$ is below $2D-1$. The monic division and view proof of n1 handle the actual remainder.

## Amendment n1

There are
\[
 n_1=(2K_1+1)(N_{\rm pub}+4)+2\lceil(D-1)/ν\rceil+Δ-Δ/ν+(N_{\rm pub}+1)+10+(2K_1+2)
\]
transmitted G1 elements. The final term counts one extra pad sum for each left factor, Y and the common direction. Let $S_0=\lceil(D-1)/ν\rceil$ and
\[
 I_0=\{0\le a<D-1:ν\mid a\},\quad
 I_0^*=I_0\cup\{a+1:a\in I_0\},\quad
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

Convert both tag columns by $2k$ inverse ring transforms, at most $2k\cdot256=36352$ products. The half-turn uses signs and two other conjugates cost $2U_1$. Use $B=9216>2n-2$ dividing $q-1$. Use the ordinary three-point transform, with two nonunit root products in each of its two nonconstant output rows. An index pair $3j+u,k+mv$ at length $3m$ contributes $r^{3jk}r^{uk}r^{umv}$, giving $T(3m)=3T(m)+2(m-1)+4m$ for the $r^{uk}$ twiddles and combines. At radix two share one twiddle per index, with the first free, so $T(2m)=2T(m)+m-1$, $T(1)=0$. Thus $T(m)=(m/2)\log_2m-m+1$ for powers of two. Radix-three recursion twice gives $1793,8449,34561$ at $512,1536,4608$, and $4097,18433,73729$ at $1024,3072,9216$. Inverse transforms have the same counts before scaling.

Let $H=B/2$. Since $r^H=-1$ at length $B$, the half-turn on coefficients shifts spectra by $H$. Transform both tag values and both non-half-turn conjugates. Compute the U polar by two pointwise multiplications and one inverse with scaling. The V polar is even since the half-turn exchanges its two products. Its spectrum repeats after $H$: compute those $H$ entries using the shifted tag spectra and use a scaled length-$H$ inverse with root $r^2$ to recover the even coefficients. The U and even V reductions cost $R_e$ and $R_e/2$ by C7. Including the tag conjugations, the cost beyond conversion is $5T(B)+T(H)+9B/2+2U_1+3R_e/2$. Add $A_c$ products for the single $δ_cγ_c$ dot product, $J+1$ scales and $108·387$ products for the two coordinate lists. The quotient compiler costs
\[
 36352+5T(B)+T(H)+9B/2+2U_1+3R_e/2+A_c+J+1+108·387=857123+J .
\]
The stated dot product sums the non-key terms, and the stated scales multiply the result by each list factor to obtain the $J+1$ mixed exponents.

For the two derivative vectors take the scalar cell weights $γ_c$ with the key position zero. Transpose the fixed product-basis conversion in C7 to obtain the dual weights on the reduced U and V products, in at most $108·387$ products. Transpose the map
\[
 z\longmapsto (zσ^{n/2-1}(u_i)+u_iσ^{n/2-1}(z),                 zσ^{n/2}(u_i)+u_iσ^{n/2}(z))
\]
with those output weights. The spectra of the tags and their U conjugates are already available. The V half-turn spectra are shifts of the ordinary spectra. Since $P_T$ is even and the V output weights ignore odd powers, its weighted value is invariant under the half-turn, so its two products have equal weighted values and one suffices with a doubling.

For each of U and V share one reduction transpose and one scaled inverse transpose across the two tags, costing at most $R_e+T(B)+B$ apiece, using the transpose of C7 residue reduction. For each tag multiply the U spectral weights by each cached tag spectrum and the V weights by its half-turn spectrum, costing $3B$. Sum the two paths acting on $z$ before the forward transpose and use one further forward transpose for the path acting on $σ^{n/2-1}(z)$, followed by the conjugation transpose of cost at most $U_1$. Doubling and accumulating take additions. The total for both vectors, with the field-coordinate transposes, is at most $108·387+2R_e+2U_1+6T(B)+8B=894570<895000$. Multiply each entry of both common derivative vectors by each list's scalar factor, using $2n(J+1)$ products as in C5.

At fixed seed, expand mixed and derivative labels as linear combinations of their original right list in C7. Their first-right factor and projected G2 records vanish. Count the actual labels as in n2.

### Reusing the cancellation operands

Let $Z$ denote a form value (a length-$n$ coefficient vector, unrelated to the QAP vanishing polynomials in this paragraph). Let $Q_c(Z)=ξ_c(Z)$, and let $B_c(X,Y)=Q_c(X+Y)-Q_c(X)-Q_c(Y)$ be its bilinear polarization. For cell $c=(a,\mathrm{leg})$ define the linear functional $L_c(Z)=π_a\vartheta_{\rm leg}(Z)/ζ''$, where the three forms in $\vartheta$ are the evaluations of the three C6 conjugates of $Z$. Its cancellation MSM exponent is $F(Z)=\sum_c Q_c(Z)L_c(Z)$: C7's quotient bases multiply the quotients at degrees 0, 2 and 4 by $P_T(υ)$ while the other bases evaluate their full coefficients, so their signed sum is precisely the raw mask scalar after dividing out $ζ''$. The three product identities apply to every form value.

For $u_1,u_2$ as above, define the linear functional
\[
 \mathcal L(Z)=\sum_c\big(δ_cL_c(Z)+B_c(Z,u_1)L_c(u_2)+B_c(Z,u_2)L_c(u_1)\big).
\]
Expansion of each quadratic times linear summand shows the mixed finite difference of $F$ at $Z$ is $\mathcal L(Z+(u_1+u_2)/2)$. Indeed its linear part is $\mathcal L(Z)$, and its constant part per cell is $δ_c(L_c(u_1)+L_c(u_2))+Q_c(u_1)L_c(u_2)+Q_c(u_2)L_c(u_1)$, which equals that cell's functional at $(u_1+u_2)/2$ by bilinearity. Publish $[\mathcal L(E_i)]_2$ for the $n$ coefficient basis vectors $E_i$. In an ordinary triple recover the target cancellation operand from the first two ordinary operands minus the baseline operand plus an $n$-point MSM at the shifted baseline form value. Pair with the target's Y sum. Direct normalization uses the original MSM.

Compute the three dual evaluations by conjugation transpose on $(υ^i)_i$, then evaluate both tags. For $\sum_cδ_c L_c$ weight the three evaluations and take their dual combination. For each tag $u_i$ transpose the U/V coordinate map on the weights $(L_c(u_{3-i}))_c$, costing $2·108·387$ for both tags. Transpose the polar operations $Zσ^s(u_i)+u_iσ^s(Z)$ using the cached tag spectra. Reverse a linear circuit by distributing weights at additions and applying its same scalar at multiplications.

For each U list share the reduction and scaled inverse transposes between both products. Multiply by the two cached spectra, accumulating both tags' direct paths and both conjugated paths separately. For V the two terms coincide on even coordinates after even-modulus reduction. The twice-weighted direct transpose uses the even reduction transpose and length-$H$ scaled inverse transpose repeated at both halves (its $1/H$ is $2/B$), then multiplies by the shifted tag spectrum. Add both V spectra to the direct U sum. Two forward transposes finish the spectral portion. The two U inverse and two forward transposes, two V inverses, $3B$ inverse scaling, $5B$ spectral products and the $B$ spare scale, and two full and two half reductions fit $4T(B)+2T(H)+9B+3R_e$. The two non-half-turn duals and U conjugation transpose cost at most $3U_1$ more. The half-turn uses signs. Ten products per right leg, one per left digit, twelve per cell and $9n$ for tag evaluations and the dual sum fit $20A_c+16n+2000$. Together with the quotient compiler this gives
\[
36352+5U_1+9R_e/2+9T(B)+3T(H)+27B/2+21A_c+16n+2001+3·108·387+J=2106673+J<2107000+J.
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

For fixed $t$, let $v_0=(w,0,0,t)$ and $v=(w,b_1,b_2,t)$. Set $G_w=\sum_{j=0}^{N+586} w_jG_j$ and
\[
 F_v=b_1F_1+b_2F_2+b_1b_2F_{12}+tb_1F_{13}+tb_2F_{23}.
\]
Both variants use the same remainder $R_w$. Expanding the A and B products, the terms linear in each bit after $b_i^2=b_i$ contribute $b_i A_i(S_w+A_i)=b_i(UA_iG_w-A_iL_{3-i})$, with $S_w=\sum_{j=0}^{N+586}w_jS_j$ and $w_0=1$. The mixed terms give the remaining quotients, so $P_v-P_{v_0}-d_v L_ρ=U(b_1A_1+b_2A_2)G_w+Z_*F_v$, $d_v=b_1b_2$.

Compute $[ζ_0G_w(τ)]_1$ once. For both bits sum the two bases per cell before weighting. Each nonempty bit set needs one $A_c$-point MSM, paired with the shared left sum. Add the fixed sums for $F_v$ and $(τ-ρ)F_v$ to the sparse key and non-key left operands respectively. Their pairs supply $γ_cZ_*F_v$ because $Z_*=(X-ρ)Z$. The separate $d_vP_0^0/Z(ρ)$ on the non-key side restores $d_vL_ρ$ there. Thus the full corrections subtract $P_v-d_vL_ρ$ in the key cell and $P_v$ elsewhere.

The added left inputs are of the existing $ζ_0$ type and have degrees at most $D$. The right inputs of scale $ζ_0^{-1}$ carry $γ_c$ times multiples of $Z_*$, with their degree bounded in C7. Their pairs with $ζ_0$ inputs contribute only multiples of $Z_*$, while old sparse right inputs paired with new left inputs contribute multiples of $Z_c$. C7 absorbs these into $Z_c h_c$ and bounds the degree by its constant comparison. This leaves the other residue classes and the coin laws unchanged.

### A single combination at any tag

At $v_0=(w,0,0,t)$ the key corner is zero. By D the exact quotient $G_{\rm base}=P_{v_0}/Z_0$ is $Z_{\mathcal K}h_{\rm key}^{v_0}+R_w$. Divide its multiples-of-$ν$ part by $Z_{\mathcal K}$ in $X^ν$ to obtain $h^0$. Its complementary part $T_0=G_{\rm base}-Z_{\mathcal K}h^0$ has degree below $U_*$ and only nonzero residues modulo $ν$. For monic division reverse the divisor to constant one and double inverse precision with $u\leftarrow u(2-fu)$, whose error is $(1-fu)^2$. C3 subgroup products use a bounded number of blocks of half the subgroup order per precision, summing to $O(D\log D)$. Interpolate only witness polynomials; the sparse division has length $O(D/ν)$.

Once compute
\[
 H^0=\sum_{a\in I_0}[X^a]h^0 P_a^0,\quad
 H_{\rm oth}^0=\sum_{a\in I_0}[X^a]h^0 P_{a+1}^0-ρ H^0,\quad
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

For the scored subgroup placement put $M=2^{22}$, $L=2M$, and choose a public scalar $c$ of order $2L$. Then $c\mathcal H_L$ and $\mathcal H_M$ are disjoint. The public system representation can include the fixed interpolation scalars and tables used below. They add no group element or field value to the ciphertext.

For each of $F=A_{(w,0,0,0)},B_{(w,0,0,0)}$, partial fractions at the QAP points $p\in\mathcal P\subset\mathcal H_M$ give
\[
 F(X)=\frac{Z_*(X)}{X^M-1}\sum_{j=0}^{M-1}X^j\sum_{p\in\mathcal P}F(p)p^{-1-j}/Z_*'(p).
\]
Indeed $F/Z_*$ has residues $F(p)/Z_*'(p)$ and $(X^M-1)/(X-p)$ supplies the geometric sum. Encode public point coefficients with $1/Z_*'(p)$ and add selected coordinates, then multiply each accumulated entry by $p^{-1}$ for the transform weights. Both arrays need at most $2D$ products. The encryption cofactor computation uses the same encoding.

For each array use one length-$M$ transform for these coefficients and two more for evaluation on the cosets of $\mathcal H_M$ in $c\mathcal H_L$, scaling by the fixed coset powers. This is six transforms and at most $4M$ scalings total. For tag three set to one, add the public tables $F_{\rm tag,3}(x)(x^M-1)/Z_*(x)$ on those shifted points. They can be prepared at setup with the same transforms in $O(D\log D)$ work. Multiply the two evaluated numerators and the fixed quotient factor $Z_*^2/(LZ_0(X^M-1)^2)$ there. All denominators are nonzero on this disjoint domain. One unnormalized length-$L$ inverse and at most $U_*$ scalings by powers of $c^{-1}$ recover the exact quotient coefficients, since its degree is below $U_*<L$. For a transform of length $B$, the butterfly count is $T(B)=B\log_2B/2-(B-1)$ non-unit twiddles, subtracting one unit twiddle per block. At other point placements use direct interpolation and exact division as above.

Use $E$ once on each of the $\lceil(N+586)/d_R\rceil=6130$ ordinary and prescribed-pad column inputs. For each of the $k$ rows, multiply these tuples by the matching seeded tuples coordinatewise and sum them, including the homogeneous tuple directly. One inverse transform per row produces the common coefficient form. For the three tag columns, convert each row tuple by one inverse transform per tag to obtain the three tag increments. The unit coefficient in each tag position means these transfers use no coordinatewise products. The total number of coordinatewise products is $kd_R\cdot6130=27854720\le m$. The forward and inverse maps use at most $256(6130+4k)=1641984<23000000$ products. These costs fit the separate $m$ and matrix-map allowances in the scalar ledger below. Every variant reuses the ordinary coefficient form and adds its selected tag vectors. Inactive input words contribute zero.

At most eight form values use three conjugations and two sparse monic reductions each, at most $40s_0n\le24576000$ products. Their sixteen polynomial products fit length-16384 FFTs and use $16(3T(16384)+2·16384)<6$ million products including pointwise products and inverse scaling. Adding at most $8·108·387$ coordinate conversion products fits 36 million at $s_0=64,n=4608$.

For each mask variant form six arrays with its cell weights $\xi_c$:
\[
\begin{array}{c|l}
\text{array}&\text{coefficient polynomial}\\
U&\sum_{c=(a,j)\in C_U}\xi_c L_aR_j\\
U^+&\sum_{c=(a,j)\in C_U}\xi_c L_a^+R_j\\
U^-&\sum_{c=(a,j)\in C_U}\xi_c L_aR_j^+\\
U^{\pm}&\sum_{c=(a,j)\in C_U}\xi_c L_a^+R_j^+\\
V&\sum_{c=(a,j)\in C_V}\xi_c L_aR_j\\
V^+&\sum_{c=(a,j)\in C_V}\xi_c L_a^+R_j .
\end{array}
\]
A left ordinary digit is a monomial. The conjugate left digit has at most 64 terms supported in one residue with stride 72. A right digit and its conjugate each have at most 33 terms supported in one such residue. Their dense index intervals have lengths at most 64 and 33, respectively, so the sum interval of indices has length at most 96. Thus the coefficient lists per cell contain at most $33,96,33,96$ entries for the four U arrays, and at most $33,96$ for the two V arrays. Weighting and summing these fixed coefficients costs at most $258A_c$ products.

Combine those arrays with the three conjugate forms by the C7 grade table: grade zero uses $(U,z_\circ)$ and $(V,z_-)$, grade one uses $(U^+,z_\circ)$ and the two terms $(V^+,z_-),(U^-,z_-)$, grade two uses $(U,z_+),(U^{\pm},z_-)$, grade three uses $(U^+,z_+),(U^-,z_\circ)$, grade four uses $(V,z_+),(U^{\pm},z_\circ)$, and grade five uses $(V^+,z_+)$. Use the table signs. Twelve pointwise products, nine forward transforms, eight inverse transforms and eight scalings cost at most
\[
17T(16384)+20·16384=1998865.
\]
Degrees are below $3n<16384$. For each of three even grades, monic division takes at most $2n$ eliminations with at most $s_0$ nonleading coefficients, hence $6ns_0$. The odd grades only need signed sums. Four combinations cost at most $4(258·6912+1998865+6·4608·64)=22206532<43000000$.

The merged correction divides only in residue zero. The quotient is a reversed convolution with the fixed reciprocal truncated at $S_0=1884$; length 4096 costs $2T(4096)+8192=49154$. Thus the baseline and division cost at most $2D+6T(M)+4M+2L+T(L)+U_*+49154<390000000$. The common direction uses precomputed group arrays. Ordinary MSM weights use copies or signs. The mixed mask shift and the two derivative arguments $z+u_i/2$ cost at most $3n$ products. Pad, tag and center selections use additions and integer operations. Charge one key-weight inverse, and up to one fallback denominator inverse and two products. Each inverse uses at most 508 products by binary powering, so both branches cost at most 1018. Search group work is in search_spread. The scalar total is below $390000000+36000000+43000000+23000000+1100000+m+3n+1018<632000000+m$.

### Tag choice and key recovery

For any external witness, let $w$ be its prescribed padded completion and $t\in\{0,1\}$. Set $a_t=(w,1,0,t)$, $b_t=(w,0,1,t)$, $c_t=(w,0,0,t)$, and $v^{(t)}=(w,1,1,t)$, all with homogeneous coordinate one. The three ordinary corners have zero key corner and $a_t+b_t-c_t=v^{(t)}$ as integer vectors. The target has key corner one.

Return $\bot$ if $ξ_{\rm key}(v^{(0)})=0$. Test the three primary ordinary bases and select their triple if all are nonzero. If it fails and $ξ_{\rm key}(v^{(1)})\ne0$, test the three secondary ordinary bases and select their triple if all are nonzero. With a selected triple, compute only its target base. If that base is zero, directly normalize its one full combination with the nonzero key weight. Otherwise use the ordinary searches below. With no selected triple, compute the primary target base. If it is zero, directly normalize its one full combination with the nonzero primary key weight. Otherwise take the evaluation-point fallback. There are at most seven base tests and four full combinations. All full combinations have the same third tag and share one baseline. Let $v_*$ denote the selected target in the ordinary branch. Branch selection uses only bases and form weights, independently of the search coins.

For the selected triple, use $v_0'=c,v_1'=a,v_2'=b$ and set $c_0=c_{c_t}$ using the floor formula in search_spread. Set $c_1=c_2=\lfloor(g+3)/2\rfloor$ for the two positive tag draws. Before starting line [full-search], form
\[
 Q_0=Λ_c-c_0\Psi_c,\quad
 Q_1=Λ_a-(c_0+c_1)\Psi_a,\quad
 Q_2=Λ_b-(c_0+c_2)\Psi_b .
\]
The line solves $Q_0=t_0\Psi_c$, then solves $Q_1-t_0\Psi_a=t_1\Psi_a$ and $Q_2-t_0\Psi_b=t_2\Psi_b$. The two multiplications by the already recovered $t_0$ use signed binary arithmetic on $|t_0|$, with sign handled by the fixed Frobenius inversion in the scored native implementation and by group inversion in the generic implementation. The latter can compute inversion as multiplication by $q-1$ through the oracle. These are the only group products that translate targets within the search. The output is the three centered logarithms in the record below. The later key computation forms $r(v_*)=c_0+c_1+c_2+t_0+t_1+t_2$, subtracts $r(v_*)\Psi_{v_*}$, and multiplies by the inverse key weight. This gives $[\kappa]_T$. One key-oracle query unmasks the message. At most seven $\Psi$ values and four full $Λ$ values are needed, and the triple choice is independent of the search vector.

### Exact fallback when no ordinary triple is available

This fallback runs only after the nonzero key-weight test has passed and the target base is nonzero, when the selector supplies neither a triple with nonzero target weight nor a direct normalization. The sparse G1 list contains $P_0^0$ and $P_1^0$ because $0\in I_0$ and $1\in I_0^*$. Before entering the unified search line, pair each one with the published key-cell operand $B^0_{\rm key}$. The results are
\[
 E_0=[γ_{\rm key} Z_*(τ)]_T,\quad
 E_1=[γ_{\rm key} Z_*(τ)τ/c_{\rm q}]_T ,
\]
where $c_{\rm q}=1$ for unscaled powers. The exponent of $E_0$ is nonzero because the key scale is nonzero and $τ$ is outside the QAP points. The public polynomials satisfy $Z_*=(X-ρ)Z$ and $L_ρ=Z/Z(ρ)$. The fallback computes the unique discrete logarithm $j\in\{0,\ldots,q-1\}$ with $jE_0=E_1$, by the following direct-key procedure. At stage $h\ge0$, let $w=2^h$. Tabulate $iE_0$ for $0\le i<w$, starting at the identity. Beginning at $E_1$, check the $w$ giant residuals obtained by successive steps of $-wE_0$. A match at giant index $k$ and baby index $i$ gives $j=kw+i$. Accept only $j<q$. Each stage thus covers all nonnegative integers below $w^2$ that lie in the index range, and distinct accepted indices cannot have equal group value. The first stage with $w^2>j$ is sufficient. For the stride, invert $E_0$ once, then double $h$ times per stage. In the generic interface use oracle inversion or $(q-1)E_0$ by binary powering and compare exact labels. In the native implementation use the fixed Frobenius map of Amendment search_spread and compare polynomial-basis target elements. After finding $j$, compute
\[
 K=\frac{1}{(c_{\rm q}j-ρ)Z(ρ)} E_0
\]
and use its key-oracle value to recover the message. Because $E_0\ne0$, its order is $q$ and $j$ is exactly $τ/c_{\rm q}$ in the field. The denominator is nonzero and $K=[\kappa]_T$, including when $j=0$. The traversal is the evaluation-point mode of line [full-search]. It returns the index as the fourth component, and the arithmetic after the line computes the displayed key group element.

The fallback uses two pairings of operands already present in the ciphertext. It publishes no new value. In the generic experiment these are ordinary C7 pairing expressions. Extraction quantifies over all adversarial calls in budget, independently of honest fallback cost.

**One search line and its actual result.** The revised line [full-search] receives the selected mode and the corresponding group operands. On the ordinary mode for the chosen triple, the line uses the public centers $c_0,c_1,c_2$ just specified. The line returns
\[
 T=(r(c)-c_0,\ r(a)-r(c)-c_1,\ r(b)-r(c)-c_2,\ 0).
\]
On the direct-key mode, the same line instead traverses the evaluation-point logarithm search above and returns $T=(0,0,0,j)$. The index $j$ is the nonnegative solution in $[0,q-1]$ to the displayed group equation, and the other three coordinates are zero. The divisor for key normalization is applied afterward using this fourth returned component. On a bypass branch no logarithm is computed and $T=0$. The line also returns the signed component $t$ of largest magnitude with the smallest index breaking ties. This designated scalar result is an actual recovered logarithm, with $|t|=\|T\|_∞$. The witness-sampler range $[-B,B]$ is used for the first three coordinates. The separate input-domain range $[0,q-1]$ for the fourth comes from the order of its nonzero base. The RMS and pointwise bounds below cover this entire record, including its fourth component. Reconstruction and group normalization follow the line on either path.

### View of the correction polynomials

The inverse-$ζ_0$ class has the sparse and common-direction lists. Only the combined lists use inverse $ζ_1$. The key-scalar comparison in C7 collects $Z_c h_c^0+Z_0T_c$, with $T_c$ supported on nonzero residues modulo $ν$. Division by $Z_{\mathcal K}$ preserves residues. Its remainder $R_c$ has degree below $ν n_c$ and the multiple part times $Z_0$ is divisible by $Z_*$. Absorb it into $Z_c h_c$. C7 gives the quotient-degree bound, the corner $W_{t_1,t_2}$ and all other Laurent comparisons.

## Amendment n2

The exact half-count is
\[
 n_2=\left\lceil\frac{6K_2(N_{\rm pub}+4)+3K_2+(3n/2)(J+3)+C_{\rm mask}+J+1+n+2n(J+1)+6K_2}2\right\rceil .
\]
The terms count factor and search arrays, the sparse, common and regular right lists, the ordinary cancellation slots, $J+1$ mixed quotient entries and $n$ mixed mask entries, the $2n(J+1)$ derivative entries and one extra pad sum per factor array. Pad to $2n_2$ slots with the generator if necessary. Together with n1, one GT element, the seed and the masked message, this gives the protected size and fixed-base multiplication count.

## Amendment dec_sum_g1

Use the original homogeneous point if at most 126 of the 252 pad positions are selected, adding those selected. Otherwise use its appended point and subtract the unselected pads. This takes at most 126 signed additions. Group negation changes only the sign of the affine ordinate and costs no field multiplication. Add all selected exterior bits normally.

Compute padded witness sums of the two coordinates of each left leg and the Y column once with tags omitted, using at most $\lfloor N/2\rfloor+126$ additions per array in the witness-weight convention. The at most seven variants add at most three tag entries per array. The one common-direction witness sum uses at most $\lfloor N/2\rfloor+126$ additional additions. For each full combination add at most five fixed entries to each of its two sparse operands and add at most one further fixed multiple to the non-key operand. The up to four full variants each need at most ten additions for the fixed entries and one for the non-key term. Subtracting the fixed baseline multiple adds one. The total 45 fits 64; other weights are MSMs. The total bound is $(2K_1+1)(\lfloor N/2\rfloor+126+21)+\lfloor N/2\rfloor+126+64$.

## Amendment dec_sum_g2

For the single right factor sector, compute each of the $6K_2$ padded witness coordinate sums once, using at most $\lfloor N/2\rfloor+126$ additions each. Only the at most four full combinations need these sums with tags added; each adds at most three entries. Only the target has two bits and needs $A_c$ additions to combine the direction bases. For each regular list form the four non-key operands with at most four additions, reusing $S_f+T_1$ in the fourth, then add at most four key multiples. The sparse non-key list costs at most four additions and the mixed mask costs three. All these costs also bound the direct branch. Thus the total is $6K_2(\lfloor N/2\rfloor+126+12)+A_c+8J+7$. The fixed search bases need no sums.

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

## Amendment Bsearch

Put $N_*=N+589$ and $B_{\rm search}=(N_*+1)(g+1)$. Draw independent uniforms $u_1,\ldots,u_{N_*},u_\diamond$ on $\{2,\ldots,g+1\}$. Use
\[
 A_0=\left\lceil N_*(g+1)/2\right\rceil,\quad r_i=u_i\ (i>0),
 \quad r_0=A_0+u_\diamond-\left\lfloor\tfrac12\sum_{i>0}u_i\right\rfloor.
\]
The sampler uses all internal coordinates, including the six-direction pads and three tags. It is independent of the seed and all the auxiliary field coins of C7. Positivity follows from $A_0\ge\lfloor\sum u_i/2\rfloor$. For any Boolean $v$ with $v_0=1$, the uncentered value is at most $A_0+(g+1)+\lceil\sum u_i/2\rceil$, attained in that last bound by using all coordinates. Since $N_*$ is even, $N_*(g+1)/2$ is integral and this upper bound is at most $B_{\rm search}$. The original C4 inequality therefore gives a unique signed representative in $[-B_{\rm search},B_{\rm search}]$ for every signed search below. The independent-coordinate variant, when used in the background sampler statement, also has uncentered range at most $B_{\rm search}$.

The guessing-probability bound for an arbitrary rank-$d$ stack follows by taking $d$ independent column pivots. If its homogeneous column is nonzero, include it. Condition on all nonpivot independent draws and first solve for the ordinary pivot coordinates as a linear system over $F_q$. Each coordinate has probability at most $1/g$, since its box length is less than $q$. If the homogeneous pivot is present, its determined $r_0$ fixes the unique possible $u_\diamond$ after the ordinary draws are fixed, costing another factor $1/g$. Consequently $\operatorname{gp}\le g^{-d}$, and equality holds for stacks spanned by ordinary coordinate units because the output is then an injective image of just those coordinates. Every linear combination of rows is a fixed function of the stack output, so that row's maximum fiber probability is at least the stack's. These are the rank, equality and image clauses of the sampler statement. InverseScope gives their use at the original heavy cutoff, and C7 proves the same mark classification and reduction for this sampler.

## Amendment search_spread

Set $\sigma=g\sqrt{(N+593)/48}+2$ and
\[
 \mathrm{search\_spread}=
 \max\left\{\sigma,\left[\frac{20}{37}
 \left(\frac{201}{100}\sqrt{\sigma}+\frac{202}{100}\sqrt g+20000000\right)\right]^2\right\}.
\]
For any internal Boolean vector with homogeneous coordinate one use
\[
 c_v=\left\lfloor A_0+\tfrac12(g+3)(1+\mathrm{wt}(v)-N_*/2)\right\rfloor,
\]
with the weight counting the nonhomogeneous ones. Expand $r(v)-c_v$ into the centered diamond plus the centered ordinary draws with coefficients $v_i-1/2$, and the two floor differences. The floor of $\sum_i u_i/2$ changes that quantity by at most $1/2$ and the public center floor changes its real value by less than one. Thus the unrounded variance is $(g^2-1)(N_*+4)/48$, and the RMS with these floors is at most $\sigma$. Its magnitude is at most $(N_*+2)(g-1)/4+3/2<B_{\rm search}/2$. The independent-coordinate variant has variance $(1+\mathrm{wt}(v))(g^2-1)/12$ and at most half-unit center rounding. The displayed estimates are valid with or without a witness. In the actual group computations, all six masks vanish on the prescribed completion by D, so C7 gives the exact integer masks entering the search.

Let $X$ be the ordinary anchor and $X_1,X_2$ the increments of n1. Each increment is its corresponding centered uniform tag draw. There is no conditioning on the search draws from the choice of the tag triple: the selector depends only on source data, the field form and the public witness. These are independent of all $u_i,u_\diamond$. Each increment, from either selected triple, has mean absolute value at most $g/4+1/2$ (sum the two arithmetic progressions toward either endpoint and include the center rounding), and magnitude at most $g$ for $g\ge2$. The returned signed component of largest magnitude has RMS at most $\sigma+2g+12$, by taking the $L^2$ triangle inequality and adding the direct-key fallback only on that branch. Its value $j<q$ and probability at most $135/q^2$ give the additional RMS at most $\sqrt{135}<12$. Since $\sigma>90g$ and $g\ge2^{49}$, this is below $1.03\sigma$. The squared search term in the displayed spread is above $(201/185)^2\sigma>1.03\sigma$.

### Direct signed search by outward centers

Write the ordinary target in additive notation as $Q=xP$ with $P\ne0$ and $|x|<B_{\rm search}/2$, for each of the three logs. Given a positive scale $M$, take $b=\lceil\sqrt M\rceil$, form babies $iP$ for $0\le i\le b$, and then insert the signed names of residuals $Q-cP$ for $c=0,2b,-2b,4b,-4b,\ldots$. Match only against the baby table. The closed intervals $[2bj-b,2bj+b]$ cover the integers. With a nearest center, $2b|j|\le |x|+b$ so its ordinal is at most $|x|/b+2$. The baby table and the giant sweep therefore have at most $b+|x|/b+4$ candidate insertions up to the guaranteed match. Adjacent cells may share an endpoint and either match gives the same integer after verification. Keep the prefix only until the first verified match. Use $M=\sigma$ for the anchor and $M=g/4$ for each increment. The expected ordinary candidate bounds are $2\sqrt{\sigma}+5$ and $\sqrt g+6$, respectively, by $b\in[\sqrt M,\sqrt M+1]$, the RMS bound for the anchor and the absolute mean bound for the increment.

Stop the sweep at the centers that can meet the interval $[-B_{\rm search}/2,B_{\rm search}/2]$. Then their displacements by a baby have absolute value below $B_{\rm search}$: $2b+2<B_{\rm search}/2$ follows from the two choices of scale, $\sigma<91g+2$ and the admitted $g$ interval. Each signed match is checked by replaying the actual elements and verifying the indicated integer with a group power. By C4 at most one integer in the whole bounded interval represents the target. Exponent comparisons and table indices carry no field multiplications.

### Realization with generic group labels

The generic-group version performs all operations on labels through the group oracle. For example, maintain a dictionary of both labels $iP$ and $-iP$ for $0\le i\le b$, using two progressions of public steps $P$ and $-P$. The key space is the set of oracle labels and comparisons are exact string comparisons. Generate the residuals with two progressions of steps $2bP$ and $-2bP$ starting at $Q$. A match recovers the signed residual exponent from the dictionary. Oracle inverses and scalar powers can be implemented with repeated doubling and additions, so this version has no native-coordinate queries. This method proves exact generic correctness for all three returned integers, including negative or zero exponents. It gives the same record used by the subsequent key derivation. The width-doubling fallback below likewise uses only exact label equality and group operations. Interleave its steps on a fixed schedule also in the ideal algorithm to obtain worst-case $O(\sqrt{1+\max_j|X_j|})$ group work. For that pointwise bound, carry out fixed preparation of a step only as needed and implement its scalar power by repeated doubling. Its $O(\log q)$ bounded preparation uses the fixed protected group and ranges. The ordinary primary loop uses $O(b+|x|/b+1)$ generic group operations before any earlier fallback termination, hence $O(\sqrt g N^{1/4})$ in expectation using the moment bounds above. The generic oracle imposes no field multiplication implementation of random labels. The generic version uses no random linear filter, so its expected group operation bound is over encryption coins alone. The native replay expectation below holds conditionally for each encryption output, over independent implementation randomness. Taking the expectation over encryption outputs then gives the scored native field total. The exact output and the RMS bound are independent of this implementation randomness. In the rare direct-key branch, search for the unique exponent $j\in[0,q)$ using the same exact width-doubling table of label keys, beginning at width one and testing the residual labels across successive nonnegative giant indices. Values outside $[0,q)$ are discarded. A nonzero base has order $q$, so this terminates with exact $j$ and permits the same scalar normalization as in the concrete implementation. A bypass uses no search and returns the already-computed group label. These arguments cover all decryption branches using only the generic oracle and scalar arithmetic outside it.

The cost gate measures a concrete BN254 realization of the same signed match algorithm, and the six-product candidate count below bounds work in that realization rather than postulating operations on the native coordinates of a generic label. Both realizations traverse the same cells and test the identical group equation. The oracle-only version proves correctness, the search range, and the generic group operation bound. The native arithmetic version proves the numeric multiplier budget with its physical operations. The security simulator gives the adversary only the protected generic interface and has no requirement that arbitrary generic labels encode native group coordinates. The native acceleration uses decryption's own intermediate target elements in the concrete implementation. It does not enter the generic-group adversary or add a new public query. This is also why correlation tests in Targets use only labels and formal group operations.

### Native signed representation and fully charged count

Use the native scalar prime $p$ of the target extension and the native subgroup of order $q$. With $v=4965661367192848881$,
\[
 p=36v^4+36v^3+24v^2+6v+1,\qquad q=36v^4+36v^3+18v^2+6v+1 .
\]
Hence $p\bmod q=6v^2$, and
\[
 1296v^8-36v^4+1
 =q(36v^4-36v^3+18v^2-6v+1).
\]
This gives $q\mid p^4-p^2+1$ and consequently $q\mid p^6+1$. Thus the $p^6$ Frobenius gives inversion on the target subgroup, using a fixed linear map of the native degree-twelve representation with at most 144 base products. The sign class of $Y$ is determined by $(Y+Y^{-1})/2$: these two group elements are exactly the roots of the monic quadratic with constant one and that twice-midpoint sum.

Use one independent uniform linear form $\mathcal L$ on the twelve native coordinates for each log and store the full canonical base-field residue of $\mathcal L((Y+Y^{-1})/2)$, preserving all indices in a collision bucket. For a stride $Z$ and start $Y_0$, the sequence $u_i=\mathcal L((Y_0Z^i+(Y_0Z^i)^{-1})/2)$ is killed by the characteristic polynomial $\prod_{j=0}^{11}(T-Z^{p^j})$. Its coefficients are in the base field by the Frobenius action. Its roots include $Z,Z^{-1}$, and their multiset is stable under inversion by the $p^6$ identity. Pairing roots indexed $j,j+6$ gives product one. Thus the coefficients satisfy $c_0=c_{12}=1$ and $c_j=c_{12-j}$. Apply the recurrence on each direction:
\[
 u_{i+12}=-u_i-c_6u_{i+6}-\sum_{j=1}^{5}c_j(u_{i+j}+u_{i+12-j}).
\]
Charge all six field products per ordinary candidate, including initial stored positions. Baby progression and each giant sign use their own fixed start and stride. Compute each stride by binary powering, its conjugates by the fixed Frobenius maps, and the coefficients by multiplying twelve linear factors.

For fixed input and true log, the ordinary planned prefix through its nearest cell does not depend on $\mathcal L$. Both lists have fewer than $2^{65}$ positions, since $g\le2^{54}$, $B_{\rm search}<2^{74}$, $2^{23}<b<2^{32}$, and the ordinal bound above. For distinct true sign classes, equality of the projection of their nonzero difference has probability exactly $1/p$, by uniformity of one scalar functional value. The expected number of unequal-class equal projection pairs is at most $2^{130}/p$. Replay every proposed pair by recomputing each element from its stored exponent and stride, then checking the two full coordinate tuples up to inversion and testing the resulting exponent against $Q$. One replay takes fewer than $2^{22}$ base-field products by the $1024$-product native bound in C7 and at most three 508-step powers, a fixed number of group products and a Frobenius map. Since $p>2^{253}$, all false replays cost less than one base product in expectation per log. The first genuine replay passes and ends the main search, including at a cell boundary. Each terminal replay and initialization fits in 10000 native products: one ordinary stream requires at most 508 operations for its stride, 12 for initial exact values, 78 full products for the characteristic polynomial and 36 fixed linear maps or scalar projections; three streams then use under 2000 such allowances. The verification uses at most three 508-product powers, plus a bounded number of additional multiplications and inversions by the Frobenius.

To meet the pointwise bound, run a second ordinary search with exact full native elements. At widths $w=1,2,4,\ldots$ tabulate $iP$ for $0\le i<w$, and test the residuals $Q-jwP$ for $-w\le j\le w$. The cells of width $w$ cover $|x|\le w^2$ and exact tests are restricted to $[-B_{\rm search},B_{\rm search}]$. The first covering width is at most $2\sqrt{|x|+1}$ and the sum of earlier widths is smaller than that width. At most $8w+4\log_2w+12$ actions per stage suffice, by one sequence of $w$ baby entries, two signed sequences of $w$ giants, their exact lookups, and the ordinary stride doubling. Take two auxiliary actions initially and after each ten million primary insert, lookup or replay arithmetic actions, counting each replay multiplication separately. A lookup may be coalesced with the corresponding primary insertion: if separately counted, bound by two actions per insertion and use that upper bound in the ledger. The auxiliary search ends both when it verifies the true answer. The primary process therefore uses $O(\sqrt{|x|+1})$ actions, including arithmetic for any projection collisions, apart from the fixed initialization. Three such searches use $O(\sqrt{1+\max_j |X_j|})$ at the fixed dimension of the log record.

Let $T$ be the planned primary insertions and $F$ the false replay full products. The auxiliary search uses at most $2+2(2T+F)/10^7$ native products. Fewer native multiplications occur when the auxiliary actions are exact key lookups or copies. Counting all false replay products by the bound already given and allowing $1024$ for each auxiliary product gives expected variable field cost at most
\[
 6(1+2048/(3\cdot10^7))\,\mathbb E T+2050
\]
per log. Genuine replays and fixed setup are accounted for separately. The additive bound uses $\mathbb EF<1$; missed false pairs from an earlier stop lower the cost. Inserting the two bounds on $\mathbb ET$ gives upper costs $6(201/100)\sqrt{\sigma}$ for the anchor and $6(101/100)\sqrt{g}$ for each increment. For instance subtract the slope on the left from its displayed rate, use $\sqrt{\sigma}\ge\sqrt{g}\ge2^{24}$, and the positive slack already exceeds $6(1+2048/(3\cdot10^7))6+2050$ at $2^{24}$.

There are at most 30000 full target products for initialization and terminal verification in the three logs. For the other fixed target work, the proved pairing count is at most $21K_2+4(6K_2+J+4)\le922$, as $K_2=18$ and $J\le24$. Use at most one target accumulation and two fixed basis maps per executed pairing. Allow twenty 508-step powers in total: three center translations, two shifts by the recovered anchor, one final raw-mask subtraction, the key normalization, and thirteen further powers for fixed preparation, inversion and target arithmetic. A power uses at most 508 native products. Allow another 2000 native-product equivalents for copies, single target operations, fixed non-pairing maps and the fixed Frobenius conversions. Charging a whole native product even for each basis map gives $20\cdot508+3\cdot922+2000=14926<20000$. These 50000 allowances cost at most $51200000$ base products, below the reserve $6\cdot20000000$ in the spread. The scalar $F_q$ normalization and the source-group sums and pairings are covered by n1 and the operation amendments.

In the direct-key branch n1 supplies a nonzero base and the bounded index $j\in[0,q)$. Its separate width-doubling traversal needs fewer than $16\sqrt{j+1}+600$ ordinary target products: each stage uses fewer than $4w$ for table entries, progression and stride, and the widths sum to less than twice the first covering width, at most $2\sqrt{j+1}$. Using $1024$ per product and the branch probability at most $135/q^2$, its contribution is below one expected base product. Its scalar denominator costs below one expected product as well. A bypass uses no log. The native reserve covers these allowances. Thus the total expected search work is bounded by $6(37/20)\sqrt{\mathrm{search\_spread}}$ with all ordinary candidates priced at six. The record, exact output and pointwise cost are those of the amended search statement. The displayed bounds give the required RMS and the polynomial-in-shape search asymptotics, with $g\le2^{54}$ in this fixed branch.

## Amendment n

Use $n=kd_R+\mathrm{form\_pad}=4608$, $kd_R=4544$, and form padding 64. Put $v_0,(H^{(1)})^\top v,(H^{(2)})^\top v$ in slots $0,1,2$, and zeros in slots $3,\ldots,63$. Let $M_0\in R_q^{71}$ be the independent seeded column zero and $A$ be the 71-row matrix of live columns $1,\ldots,c_a$. Write $\hat v$ for the packed ordinary, padding and tag coordinates excluding $v_0$. Put the row-major polynomial-basis coefficients of $M_0v_0+A\hat v$ in slots $64,\ldots,4607$. The kernel condition is precisely $v_0=0$, both public linear forms zero and $A\hat v=0$. On honest variants the independent column zero provides a uniform matrix part, the two public forms vanish on the prescribed completion, and the first three slots are $(1,0,0)$. The 61 following slots are zero by construction. Thus the affine space of honest forms has codimension 64. The trace-rank argument in Targets gives lower rank $4608-2-128=4478$, and the independent tag columns still give joint uniformity of any two distinct tagged form values.

## Amendment msis_cols

Use $\mathrm{msis\_cols}=d_Rc_a$ with $c_a=\lceil(N+586)/64\rceil+3=6133$; the unrolled rank is 4544 and width is 392512. An integer short multiple of a form-kernel vector has zero homogeneous coordinate, by $2\beta<q$. Deleting the inactive zero columns preserves nonzeroness, the coefficient infinity norm and the matrix equation $A\hat x=0$. The shape used at M1 is the unrolling of the uniform original ring challenge $A\in R_q^{71\times6133}$. Targets provides its exact programming in the seed oracle.

## Amendment CompilerCaps

Require $2n-2<9216$, $3n<16384$, $9216\mid q-1$ and $16384\mid q-1$. The polynomial products of two degree-below-$n$ forms need the first transform length. The larger length covers the cancellation polynomials of degree below $3n$. The divisibilities give the scalar roots of unity used in the ordinary radix-two and radix-three product circuits.

The two conjugate left lists retain the same residue classes modulo 72 as the left list, so all of their degrees are at most $n-36$. The largest right degree is $35$, and the V list has degree at most one less. Consequently the three even cancellation lengths are bounded by $S=n-1$ and the three odd lengths by $S+n,S+n,S+n-1$. The rule requires $C_{\rm mask}=9n-7$, as in C7. This proof applies to every form input and every public digit basis constructed in C7.

Put $T_d=256$ for the split ring transform, $U_1=149760$, $R_e=18576$, $B=9216$, $H=B/2$, $T(B)=73729$, $T(H)=34561$ and $A_c=3n/2$. Require
\[
 2kT_d+5U_1+9R_e/2+9T(B)+3T(H)+27B/2+21A_c+16n+2001+3\cdot108\cdot387\le 2107000
\]
and
\[
 108\cdot387+2R_e+2U_1+6T(B)+8B\le 895000.
\]
The first is the count of the quotient and mixed-mask compiler in n1 apart from $J$ scalar products, and the second bounds the two derivative vectors. Their decomposition into the fixed transforms, sparse divisions, dot products and tag inverses is proved in n1 and C7. The encryption scalar budget in C5 includes both caps, the additional $J$ operations, and the two scaled degree-$n$ arrays per retained list. Each coefficient is composed only from the listed public outputs of the relevant circuit.

Let $b_0=\lceil(N+586)/d_R\rceil$. The decryption scalar guard finally requires $kd_R b_0\le m$ and $T_d(b_0+4k)<23000000$. These count all the coordinatewise products for the ordinary witness input and the four sets of ring inverse evaluations needed by the three tags and the common form. Their algebra is the group branch in n1: each forward evaluation is shared across the $k$ rows, and the unit-only tag words are evaluated by directly taking the corresponding seed tuples. This gives the separate matrix and transform budgets used by that decoder, including reuse of the shared result for all the prescribed tag choices.

## Amendment BinomialOrder

Require $n=4608$, $m=2^{28}3^2\mid q-1$, $2m\nmid q-1$, $3m\nmid q-1$. The rule uses the fixed scalar
\[
 a=8001236115608269688640730372558895144313937963023562728862538587154079436142.
\]
Check $a^m=1$, $a^{m/2}\ne1$, and $a^{m/3}\ne1$ in $F_q$ by successive modular powers. The first three powers have exponent 256. The next power uses exponent 16 or 8, and the last uses 9 or 3. Thus the three exponents are exactly $m,m/2,m/3$ and the scalar order is $m$.

For $h\in\{64,n\}$ and a root $u$ of $X^h-a$ in the algebraic closure, write $o$ for its multiplicative order. The equality $o/\gcd(o,h)=m$ implies $o=hm$. Indeed, at every prime dividing $h$ the valuation of $m$ is positive, forcing $v_p(o)=v_p(h)+v_p(m)$, and at other primes $v_p(o)=v_p(m)$. At $p=2,3$, $v_p(q^j-1)=v_p(q-1)+v_p(j)$. For each prime-power step, expand $(1+w)^p$ with $v_p(w)\ge1$ and $v_2(w)\ge2$ at two. The term $pw$ has unique minimum valuation. For a factor of the exponent prime to $p$, the geometric sum is a unit modulo $p$. Induction gives the valuation formula. Consequently $hm\mid q^j-1$ exactly when $h\mid j$. Since this is the condition for $u$ to belong to $F_{q^j}$, each binomial is irreducible of degree $h$. The case $h=n$ also gives $nm/2\mid q^{n/2}-1$ and $nm\nmid q^{n/2}-1$, so $T^{q^{n/2}-1}=-1$. Both constants and the binomial are public. The displayed gate confines the degree and order conditions used by C6 and C7 to exactly the case just proved.

## Targets

Fix admitted parameters, system and placement.

### Correctness with error $2/q$

Fix a witness, statement, message and evaluation points. Every prescribed padding and tag extension used in n1 is an internal witness with $(H^{(1)})^\top v=(H^{(2)})^\top v=0$. Decryption returns $\bot$ at zero prescribed weight. Otherwise n1 gives the exact key from the three logs and $a_t+b_t-c_t=v^{(t)}$, directly at zero target base, or by the evaluation-point fallback. It remains to bound the zero-weight event.

First consider the key weight for either fixed target. Let $L:F\toF_q$ be the coefficient functional at one in the U product basis, nonzero because $L(1)=1$, and let $s=n/2-1$. Then the weight of a form value $x$ is $Q(x)=L(xσ^s(x))$, with $x$ uniform on the affine space with constant slot one and prescribed padding zero. The trace map is nonzero: the polynomial $\sum_{j=0}^{n-1}X^{q^j}$ has degree $q^{n-1}<q^n$ and cannot vanish at all $q^n$ field elements. The pairing $(a,b)\mapsto{\rm Tr}(ab)$ is therefore nondegenerate, since multiplication by a nonzero $a$ is invertible. Thus $L(x)={\rm Tr}(λ x)$ for a unique nonzero $λ$, by equality of the dimensions of the field and its scalar dual.

The polar form $Q(x+y)-Q(x)-Q(y)$ is
\[
 {\rm Tr}\!((σ^{-s}(λ x)+λσ^s(x)) y).
\]
Trace invariance under Frobenius gives this expression. By nondegeneracy, the radical solves $λ x+σ^s(λ)σ^{2s}(x)=0$. If there is one nonzero solution $x_0$, every other solution is $x_0$ times an element fixed by $σ^{2s}$, by dividing the two equations. Since $\gcd(2s,n)=2$, such a ratio is fixed by $σ^2$: use the integer Bezout identity for $2s,n$ and $σ^n=1$. There are at most $q^2$ of these ratios because they are roots of $X^{q^2}-X$. Hence the radical dimension is at most two and the polar rank at least $n-2$. The affine form domain has codimension ${\rm form\_pad}$. Restricting the polar form in either argument to its parallel linear space loses at most ${\rm form\_pad}$ ranks, by the rank of the omitted rows or columns. Therefore its rank is at least $n-2-2{\rm form\_pad}$, at least six in the scored shape.

An affine quadratic of rank $d$ has zero proportion at most $1/q+q^{-d/2}$. Expand its zero indicator in the $q$ additive characters. Diagonalize its quadratic part by isolating one nonzero square via completing the square and repeating in odd characteristic. At each nonzero character the one-variable sum for a nonzero square coefficient has magnitude $\sqrt q$: completing the square removes linear terms up to phase, and the squared magnitude sums the character on $c(x-y)(x+y)$, giving $q$ by summing in the invertible coordinates $(x-y,x+y)$. The unpaired coordinates each cost at most $q$. After normalization the zero character contributes $1/q$ and the rest at most $q^{-d/2}$. Here $d\ge6$, giving key-weight zero probability below $1/q+1/q^2$.

Fix the other scalar coins. The total weight $S(z)=\sum_cγ_c\xi_c(z)$ on the affine form domain has degree at most two. If it is identically zero, a nonzero primary key weight gives direct normalization. Otherwise its zero probability is at most $2/q$, and the independent uniform $y(v)$ makes each base-zero probability at most $3/q$. At two distinct tags, both form values are jointly uniform: fix all columns except the homogeneous and one differing tag column, whose two-by-two matrix has determinant $\pm1$ on each free coordinate. The two $y$ values are also jointly uniform by the same argument on coordinates and independent of the forms. Thus two base zeros have probability at most $9/q^2$, and a primary base zero with secondary key-weight zero at most $6/q^2$.

Fallback requires one of three primary zero-base events and either secondary weight zero or one of three secondary zero-base events. Hence it has probability at most $3(6/q^2)+9(9/q^2)=99/q^2<135/q^2$. A secondary ordinary triple likewise requires one of the three primary zeros and has probability at most $9/q$. The bounds hold after averaging and are independent of the integer sampler.

### Extraction and the reduction

Fix $Q<2^λ$, at most $2^λ$ queries to each oracle, messages $m_0,m_1$ and the run for bit $b$. The extractor reads only the answered generic transcript. Use the plain-sector sketches with three independent probes per cell. Initialize the fixed generator sketch to zero since its stack and search derivative vanish. Form sketches by source-group linear updates and pairings, testing each result and its difference from the older record when present. In rank at most three, normalized candidates with first coordinate one use at most two Boolean pivot choices. Reconstruct each complete vector, reject unless every nonhomogeneous coordinate is zero or one, and verify $S$ on its exterior projection before returning that witness. Otherwise return $\bot$. This enforces soundness on arbitrary transcripts.

Each record operation uses $O(K_1N_*+n)$ operations: G1 uses at most $K_1$ vectors of length $N_*+1$, G2 at most $6A_c$ values, and pairing uses the resulting six combined sketches. Testing uses elimination on at most three rows and verification of at most four candidates in $O(N_*+|S|)$ time. There are at most four tests per result. Sampling $6A_c(N_*+1)$ probe coordinates and initializing all $L$ entries with on-demand records costs $O(nN+L)$. Thus total extractor time is $O((Q+1)(nN+|S|)+L)$.

On input uniform $A\in(\mathbb F_q[Y]/(Y^{64}+1))^{71\times6133}$, program the live nonhomogeneous entries as $E(A_{ij})$ at the sampled seed. The row, column and seed indices identify independent ring entries. At every other index, including the homogeneous and inactive columns, draw an independent uniform split tuple. Cache answers for repeated queries. Entrywise bijectivity of $E$ makes the programmed live tuples jointly independent uniform tuples. The whole random-oracle distribution is therefore the one used by the construction. The challenge can be converted using $256kc_a=111473408$ field products or fewer, and $O(kc_a d_R\log d_R)=O(nD)$ operations with the guarded dimensions. This one-time conversion belongs to $C_{\rm set}$. A later fresh seed query reads and writes at most one 64-coordinate tuple, exactly as counted in C7. Sample the remaining coins, encrypt the selected message and run the adversary once with the C7 tables; the test and recovery points are independent of this run. The extractor uses the answered generic transcript.

The reduction attempts recovery for the first target result with private value differing from its reused record, using their difference, and for the target-label record if present. For each attempt compute three gradients at independent recovery points, test their span for a kernel vector, and run the lifting algorithm of InverseScope. By n, a kernel vector has $v_0=0$ and $A\hat v=0$. The lift and norm-preserving packing of ell return a nonzero solution with $\|\hat x\|_\infty\le\beta$, for the precise uniform instance costed by M1. Otherwise return $\bot$. Let $s_b$ be this reduction's success probability. The proved C7 implementation costs $t+148Q+(d_R+5)Q_H+C_R+2T_{\rm LIFT}$ for the maximal per-oracle query count $Q_H$, with $C_R=O((N_*+n)D+μ)$. I6 and P4 give the premises $2\beta<q$ and $24\beta^4<q^3$ for the polynomial-time lift. Thus the cost is $t+O(Q+d_RQ_H+μ)+{\rm poly}(D,\log q)$.

The record invariant uses the view: setting all guesses to zero commutes with additions and pairings, and before the first mark every reused label comes from formally equal expressions. Formally equal target expressions have identical stacks by the fiber equations applied to their difference for every field search vector. Thus their records also have equal sketches. A good mark's stack is usable with the three field ties of Amendment C7 by the revised view. Its rank is at most three by the pivot and threshold argument of InverseScope. The full classification applies to every actual tied stack of dimension at most three, including zero-corner marks, because the three ties just derived are the original field identities. A kernel vector in its row space has coordinate 0 equal to zero, and its one-dimensional guessing probability is at least the stack's, by the replacement rank lemma in search_spread. The original inverse conclusion in InverseScope supplies a short multiple at infinity radius $\beta$. The original lifting algorithm therefore succeeds on that selected kernel vector.

At the first good difference mark the cleared difference is a nonzero joint polynomial because it is nonzero in the coins at some search vector. At private independent valid points, the product-set bound gives false equality probability at most $d_f/(q-D)\le ε_f$. Earlier equalities hold at every private point by the invariant, so the reduction selects this difference outside that event. A first good key mark instead keeps its target record by the invariant. Target-group negatives receive the same private and sketch tests. The view places each sector gradient in its sector row space. A form vanishing on a proper subspace but nonzero on that row space evaluates the gradient divided by $π$ to a polynomial of degree at most $n+2+R_{\rm leg}$ by C7. Isolating the constant in $ε$ and the independent products $s_X L_a(υ)R_j(υ)y_i$ shows it is nonzero. Each independent coordinate has at least $q-D$ valid values. Thus the chance three independent gradients fail to span the rank-at-most-three space is at most $3(n+2+R_{\rm leg})/(q-D)\le ε_f$ using $2n\le D$, $R_{\rm leg}<n$. With a kernel vector, spanning suffices for the reduction's MSIS output. A good first mark with kernel therefore has probability at most $s_b+2ε_f$.

Without a kernel vector, C7 gives an extended witness projecting to an external witness. The map $(v_c)_c\mapsto\sum_cW_cv_c$ has image the stacked row space by symmetry, so the three independent probes give independent uniform vectors there even conditional on the run. In dimension $a\le3$, viewing the coordinate matrix by rows gives spanning failure at most $\sum_{j=0}^{a-1}q^{j-3}<2/q$. For a difference mark the extractor tests the record difference. An old pure guess in a guess-free difference must occur in the new result with coefficient one, so its label has already been used in an answered call, possibly the current one, and has a zero record. For a key mark the extractor tests the result record carrying the target label. Initial records have zero stacks and are no good marks. The spanning samples therefore expose a tested witness, and extractor failure at a good first mark with no kernel has probability at most $2/q$.

Let $u=2Q+2$. Every target query run has a first mark. The protected initial and guessed-mark estimates and the charged-mark estimate of Amendment Ncmp bound their three probabilities by
\[
(\binom{L_1}{2}+\binom{L_2}{2}+\binom{L_T}{2})ε_f,\quad
N_{\rm cmp}(u)(θ+ε_f)
+(\binom{L+3u}{2}+L+3u)ε_f,\quad
2^λ/N_{\rm free},
\]
respectively. Together with the two good-mark cases they cover the event of a target key query and no witness. They sum to at most $s_b+E(u)$: the good-mark excess is $2ε_f+2/q\le (8u+8)ε_f$, using $ε_f\ge1/q$; the remaining terms of $E$ are nonnegative and its guess term contains $2^λ/N_{\rm free}$. By (P5) and the generic-ledger implication of Amendment Ncmp $E(2Q+2)\le(Q+1)/2^λ$. Hence for each $b$ the target-query and no-witness probability is at most $(Q+1)/2^λ+s_b$, with exactly the stated oracle budgets and one MSIS instance. This proves Theorem 5.9 with its extraction time and soundness as above.
