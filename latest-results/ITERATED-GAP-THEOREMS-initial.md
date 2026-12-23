# Iterated gaps of circle rotations

## 1. Notation and conventions

Write $\mathbb T=\mathbb R/\mathbb Z$, $\{t\}=t-\lfloor t\rfloor$ and $\|t\|=\min_{m\in\mathbb Z}|t-m|$. Let $[A]$ be $1$ when $A$ holds and $0$ otherwise.

- $U(V)=|\operatorname{Alph}(V)|$ counts **distinct values** in a word $V$.
- For a binary mask $X$ with ones at $p_1<\cdots<p_s$, let $D(X)=(p_2-p_1,\ldots,p_s-p_{s-1})$. Fewer than two ones give the empty word.
- The ordinary repeat-gap operator is $T(V)=D(([V_i=V_{i+1}])_i)$, with $T^0(V)=V$.

For a coloring $C:\mathbb T\to\mathcal C$, take $W_i=C(\{x+i\alpha\})$, $1\le i\le N$. Given $f:\mathcal C^w\to\{0,1\}$ and $g_j:\mathbb Z_{>0}^{\ell_j}\to\{0,1\}$, set

$$
\begin{aligned}
X_i&=f(W_i,\ldots,W_{i+w-1}), & Y_0&=D(X),\\
X^{(j+1)}_i&=g_j(Y_j(i),\ldots,Y_j(i+\ell_j-1)), & Y_{j+1}&=D(X^{(j+1)}).
\end{aligned}
$$

Use only complete windows, with no closing gap. Each distance counts positions in the current row. A test is fixed across its row and may change between rows. For pair comparisons write $g_j(a,b)=[a\,R_j\,b]$. With equality throughout, $Y_j=T^{j+1}(W)$.

All numerical bounds hold for every real step $\alpha$, phase $x$, finite length $N\ge1$ and depth $j\ge0$ unless specified otherwise. A **best bound** is the supremum over all permitted choices and depths.

## 2. Original single-arc theorems

Let $W_i=\mathbf{1}_E(\{x+i\alpha\})$ for one circle arc $E$, possibly wrapping around $0$.

### Sharp universal five-gap theorem

$$
\boxed{\displaystyle \max_{\alpha,x,E,\,N\ge1,\,k\ge0} U(T^kW)=5.}
$$

The first iterate satisfies $U(TW)\le3$. The bound of five includes rational and irrational steps. For $x=0$, $\alpha=0.90799308$, $E=[0.1141,1)\cup[0,0.0224)$ and $N=1975$, one has $T^9W=(3,5,4,2,1)$.

### Boolean pair tests and comparison relations

Choose any of the 16 functions $f:\{0,1\}^2\to\{0,1\}$. Each $R_j$ is a relation on the positive integers.

| Assumptions at every later step | Bound for every $Y_j$ |
|---|---:|
| **Original.** $R_j$ is symmetric and reflexive, with $1\,R_j\,b$ exactly when $b=1$. Transitivity is optional. | $U(Y_j)\le6$ |
| **Relaxed.** Accept $(1,1)$ and reject $(1,b),(b,1)$ for every $b>1$. All decisions on pairs of larger numbers are arbitrary, including directed decisions. | $U(Y_j)\le8$ |
| **Further relaxation.** Reject $(1,b),(b,1)$ for $b>1$. All other decisions, including $(1,1)$, are arbitrary. | $U(Y_j)\le11$ |

The original best bound is either **5 or 6**. With $f(a,b)=a$ or $f(a,b)=[a=b]$ and equality at every later step, $U(Y_j)\le5$. For the visit test $f(a,b)=a$, the first row has at most three values. If three occur, the largest is the sum of the other two.

### Original palindrome theorem

Assume $1,\alpha,|E|$ are rationally independent and the two-sided orbit avoids the coding and return cuts. Each fixed nonempty positive iterate $T^kW$ has, up to a shift, the form

$$
\boxed{\cdots P Q_{z_{-1}}\,P Q_{z_0}\,P Q_{z_1}\cdots .}
$$

$P$ is empty or a single letter. The three words $Q_1,Q_2,Q_3$ are palindromes, possibly empty. The sequence $z$ is an itinerary of a **reversing three-interval exchange**, which translates three intervals into the opposite order. The decompositions can be chosen nested across depths, with each finer branch described by a palindrome of earlier branch names.

**Equality masks.** At every nonconstant stage of the generic two-sided equality iteration, the binary mask has at most four distinct zero-run lengths. It admits a two-switch presentation with four palindromic terminal words and a connecting word $M$ read as $M$ in one direction and $M^{\rm rev}$ in the other.

## 3. Distance to the nearest integer

Let $W_i=\mathbf{1}_I(\|x+i\alpha\|)$ for an interval $I\subseteq[0,1/2]$.

**One threshold.** For $\|t\|<b$ or its complement the single-arc theorems apply, including the bounds of five for ordinary equality and six for the original comparison relations.

**Two thresholds.** For $0<a<b<1/2$, the band $a\le\|t\|<b$ selects $[a,b)\cup(1-b,1-a]$ in fractional-part coordinates. The following bounds hold for interval targets in the distance coordinate.

| Tests | Result |
|---|---:|
| Ordinary equality throughout | $7\le C_{\rm eq}\le11$ |
| Symmetric initial pair test and original comparison relations | $U(Y_j)\le11$ |
| Arbitrary initial pair test and original comparison relations | $9\le C_{\rm pair}\le14$ |
| Arbitrary initial pair test and relaxed comparisons accepting $(1,1)$ | $U(Y_j)\le14$ |

$C_{\rm eq}$ and $C_{\rm pair}$ are the respective best bounds. The exact constants remain open. With arbitrary initial pair tests and equality at every later step, eight distinct values are attainable.

## 4. Colored partitions and unions of arcs

Partition $\mathbb T$ into $d$ half-open arcs $I_s$ and give each a color $c_s\in\mathcal C$. Set $C(t)=c_s$ on $I_s$. Colors may repeat. Adjacent arcs with the same color may be merged, including across $0$.

Let $f:\mathcal C^2\to\{0,1\}$ be arbitrary. Equivalently, choose any set of ordered color pairs. For $|\mathcal C|=k$ there are $2^{k^2}$ such tests. Use the relaxed pair comparisons accepting $(1,1)$ and rejecting mixed pairs containing exactly one $1$.

**Colored arcs.** For $d\ge2$,

$$
U(Y_0)\le2d+1,\qquad
\boxed{U(Y_j)\le2d+1+\min\{d+1,6\}\le2d+7.}
$$

The best bound $C_d$ satisfies $2d\le C_d\le2d+7$ and $C_d/d\to2$. The change test $f(a,b)=[a\ne b]$ can realize all $2d$ values $2,\ldots,2d+1$ in $Y_0$. For $d=1$ every row has at most one value.

**Binary union of $m$ disjoint arcs.** For $W_i=\mathbf{1}_A(\{x+i\alpha\})$ with $A$ a union of $m$ arcs separated by complementary arcs, take $d=2m$. The best bound satisfies

$$
4m\le C_m^{\rm union}\le4m+1+\min\{2m+1,6\}\le4m+7.
$$

For odd $m$, ordinary equality alone can give $2m$ distinct values in $TW$. No bound depending only on the number of colors holds, even with two colors and equality throughout.

## 5. Arbitrary initial windows and higher-arity relations

On the colored partition choose any $f:\mathcal C^w\to\{0,1\}$, $w\ge1$. There are $2^{k^w}$ choices. A later relation is any $R_j\subseteq\mathbb Z_{>0}^{\ell_j}$ with indicator $g_j$. Write

$$
\tau(u)=\left\lfloor\frac{\sqrt{1+8u}-1}{2}\right\rfloor .
$$

### Arbitrary initial width, binary comparisons

Under the relaxed pair assumptions accepting $(1,1)$,

$$
U(Y_j)\le1+\min\{d(w+3),\,2d+\tau(d(w+5))\}.
$$

For a single binary arc with $w=2$, the general window bound is $9$ and the sharper pair bound is $8$. For arbitrary $w$ on a single binary arc, the best bound over all depths is $2\sqrt w+O(1)$. For $d\ge2$ the worst case at a prescribed depth $j$ is $\Theta(d+\sqrt{dw/(j+1)})$.

### Bounded arities at every step

**Mixed-tuple restriction.** Every later test must reject a tuple containing both $1$ and a larger number. Equivalently,

$$
\min_i a_i=1<\max_i a_i\quad\Longrightarrow\quad g_j(a_1,\ldots,a_{\ell_j})=0.
$$

All other decisions are arbitrary. The all-ones tuple may pass or fail. No symmetry or reflexivity is required.

**Common bound $n\ge2$.** If $1\le w,\ell_j\le n$, then

$$
\boxed{\displaystyle U(Y_j)\le1+cd+
\min\left\{6n,\left\lfloor\frac{\sqrt{1+48dn}-1}{2}\right\rfloor\right\}.}
$$

Take $c=3$ in general. Take $c=2$ for $Y_0$ and for any row produced by a test accepting the all-ones tuple. For $d\ge2$ the best bound is

$$
\boxed{C(d,n)=\Theta(d+\sqrt{dn})}
$$

even when every width is exactly $n$. For fixed $n$, with all-ones tuples always accepted, the best bound is $2d+O_n(1)$.

**Separate widths.** For initial width $w$ and $1\le\ell_j\le L$, $L\ge2$,

$$
U(Y_j)\le1+3d+\tau(d(w+6L-1)).
$$

Replace $3d$ by $2d$ if all-ones tuples always pass. The best bound for $d\ge2$ is $\Theta(d+\sqrt{d(w+L)})$.

### Unbounded later arities

Keep $w$ fixed and $\ell_j\ge2$. In addition to the mixed-tuple restriction, require that **whenever two successful windows overlap, every intervening start also succeeds**. Then

$$
U(Y_j)\le1+\min\{d(w+3),\,5d+\tau(dw)\}
$$

with no upper bound on the later widths. Equality of all entries in a window satisfies both conditions.

**Failure without restrictions.** Even for a single binary arc, three unrestricted later tests of width at most four, chosen according to the row, can produce arbitrarily many distinct values. The same failure holds with all widths exactly four.

## 6. Palindromes for the generalized tests

Use a two-sided irrational rotation avoiding all partition boundary orbits. Ignore endpoints when comparing phase regions. Let $X$ be nonconstant and define

$$
S=\{t\in\mathbb T:f(C(t),C(t+\alpha),\ldots,C(t+(w-1)\alpha))=1\}.
$$

### Exact reflection criterion

The following are equivalent.

1. Every finite block of $Y_0$ also occurs in reverse.
2. Every finite block of $X$ also occurs in reverse.
3. $S=c-S$ on the circle for some $c$.

Sufficient conditions are $C(b-t)=C(t)$ and $f(u)=f(u^{\rm rev})$, with $c=b-(w-1)\alpha$. More generally, a color permutation $\pi$ is allowed if $C(b-t)=\pi(C(t))$ and $f(u)=f(\pi(u^{\rm rev}))$. Distance-to-nearest-integer colorings satisfy $C(-t)=C(t)$.

**Later tests.** The symmetry condition on each later test is

$$
g_j(a_1,\ldots,a_{\ell_j})=g_j(a_{\ell_j},\ldots,a_1).
$$

All finite arities are allowed with no common upper bound. Neither full permutation symmetry nor the mixed-tuple restriction is required. Every nonempty row then has reversal-closed language whenever $S$ is reflected.

### Single arc and arbitrary finite windows

Under the original generic single-arc assumptions, reflection of $S$ is equivalent to the compatible three-palindrome decomposition of $Y_0$ and all nonempty descendants under reversal-symmetric tests. All 16 two-bit initial tests satisfy the reflection criterion. Among initial tests of widths three and four, respectively, 112 of 256 and 1,628 of 65,536 satisfy it for every generic single-arc input.

For directed tests the three-interval order and nested palindromic lists of branch names still exist. The words labeling those branches need not be palindromes.

### Colored partitions and reversed pairs

Assume $S=c-S$ and the later tests respect reversal. Let $r$ count the distinct rotation orbits of the actual boundary points of $S$. Two points are in the same orbit if they differ by an integer multiple of $\alpha$ modulo one. Then $r\le d$.

Each nonempty row has, up to shift, the form

$$
\cdots P Q_{z_{-1}}\,P Q_{z_0}\,P Q_{z_1}\cdots,
\qquad \boxed{Q_{\bar i}=Q_i^{\rm rev}}.
$$

$P$ is empty or a single letter. The labels $z_i$ come from subdividing the branches of a reversing three-interval exchange. The map $i\mapsto\bar i$ is an involution. Fixed labels carry palindromes. Other labels occur in reversed pairs.

| Action of the reflection on the $r$ boundary orbits | Return pieces | Fixed labels | Additional reversed pairs |
|---|---:|---:|---:|
| No orbit fixed | At most $r+1$ | One per nonempty original branch, at most 3 | At most $(r-2)/2$ |
| Arbitrary | At most $r+2$ | At most 3 | All remaining labels pair off |

**Nearest-integer band.** With four boundary orbits exchanged in distinct pairs, three palindromes and one reversed pair suffice. For equality on $a<\|t\|<b$ with $1,a,b,\alpha$ rationally independent and $(a,b,\alpha)$ sufficiently close to $(0.18,0.41,0.14)$, the first gap row admits the palindromes $(1),(2,3,2),(3,3)$ and the pair $(2,4),(4,2)$ with empty separator. No concatenation of three fixed words in any order represents this row.

**Compatibility across depths.** The return sections can be chosen nested. If a finer branch $i$ comprises older branches $\rho(i)=a_1\cdots a_k$, then

$$
\rho(\bar i)=\bar a_k\cdots\bar a_1,\qquad
Q_i^{\rm new}=Q_{a_1}^{\rm old}P Q_{a_2}^{\rm old}\cdots P Q_{a_k}^{\rm old}
$$

for any previously recorded row. When every label is fixed, each refinement list is a palindrome.

**Limits.** An asymmetric partition can destroy reversal closure at $Y_0$ even under ordinary equality. A directed later relation can destroy it at $Y_1$ even when the initial test respects reversal and the relation accepts $(1,1)$ and rejects both mixed pairs. A finite sample need not contain the reversals of all its own blocks.
