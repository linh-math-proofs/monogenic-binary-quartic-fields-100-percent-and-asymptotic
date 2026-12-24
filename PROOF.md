# Binary and Monogenic Quartic Fields Ordered by Discriminant: Density Zero, the X^(5/6) and X^(3/4) Laws, and Integral Points on Elliptic Curves

- **Author:** Linh V. H. Le (`Unaffiliated, USA`, ORCID `0009-0009-4743-5806`)
- **Repository:** <https://github.com/linh-math-proofs/monogenic-binary-quartic-fields-100-percent-and-asymptotic>
- **Source problem:** arXiv:2107.05514
- **Zenodo DOI:** <https://doi.org/10.5281/zenodo.25541027>
- **Canonical files:** [`RESEARCH_NOTE.pdf`](RESEARCH_NOTE.pdf) · [`RESEARCH_NOTE.tex`](RESEARCH_NOTE.tex) · [`CITATION.cff`](CITATION.cff)

---
## Abstract

Alp\"oge, Bhargava and Shnidman conjecture that $100\%$ of quartic fields ordered by discriminant are not binary, and in particular not monogenic. Assuming four results from the 2026 release of Alp\"oge, Anonymous and Claude---rational $abc$, discriminant multiplicity, a uniform bound on integral points of Weierstrass curves, and the difference-height inequality underlying the sharp Mordell bounds---together with the unconditional cusp count of Chan and Koymans, we prove this for each real signature $r$ with explicit asymptotics: binary quartic fields with $\abs{\Disc L} \le X$ number $c_{\bin,4}^{(r)}X^{5/6} + O_\varepsilon(X^{14/17+\varepsilon})$, and monogenic quartic fields number $c_{\mon,4}^{(r)}X^{3/4} + O(X^{3/4-\delta_r})$ with $c_{\mon,4}^{(0)} = c_{\mon,4}^{(4)} = \Gamma(1/4)^4/(12\pi^3)$, $c_{\mon,4}^{(2)} = 2\sqrt{2}\,c_{\mon,4}^{(0)}$, and every $\delta_0 < 1/28$, $\delta_2 = \delta_4 < 1/140$; this confirms the exponent conjectured by Bhargava, Shankar and Wang. Every monogenizer becomes an integral point on the curve $Y_E^2 = X_E^3 - 432IX_E - 1728J$, so a uniform integral-point bound makes all $(I,J)$-fibres bounded. The same model shows (assuming the difference-height inequality) that at most $O(X^{3/4})$ curves $y^2 = x^3 + Ax + B$ with $\abs{A} \le X^{1/3}$, $\abs{B} \le X^{1/2}$ have an integral point, which is sharp; only the lower bound $\gg X^{3/4}$ is unconditional.

## Introduction

A number field $L$ is *monogenic* if $\OL = \Z[\theta]$, and *binary* if $\OL \cong R_F$ for the invariant order $R_F$ of an integral binary form $F$; equivalently, $\Spec\OL$ admits a closed immersion into $\mathbb{A}^1_\Z$, respectively $\mathbb{P}^1_\Z$. Every monogenic field is binary, and every cubic ring is binary.

Alp\"oge, Bhargava and Shnidman \cite[Theorems~1--2, \S1]{ABS} proved that a positive proportion of quartic fields of each signature are not binary although there is no local obstruction, and wrote that for $n \ge 4$ ``it is natural to conjecture that, when ordered by discriminant, $100\%$ of number fields of degree $n$ are not binary''. Bhargava, Shankar and Wang \cite[Corollary~1.3]{BSW} proved that monogenic quartic fields with $\abs{\Disc L} \le X$ number $\gg X^{3/4}$ and conjectured that the exponent $3/4$ is optimal.

We prove both statements in degree $4$, with power-saving asymptotics. For $r \in \{0,2,4\}$ let $N_4^{(r)}(X)$, $N_{\bin,4}^{(r)}(X)$ and $N_{\mon,4}^{(r)}(X)$ count isomorphism classes of quartic, binary quartic, and monogenic quartic fields with $r$ real embeddings and $0 < \abs{\Disc L} \le X$, and let $N_{4,S_4}^{(r)}(X)$ count those with Galois group $S_4$. Put
\[
  V_\pm := \Area\{(u,v) \in \R^2 : 0 < \pm(4u^3 - 27v^2) \le 1\},
\]
so that $V_+ = \frac{2\sqrt{\pi}\,\Gamma(1/6)}{15\sqrt{3}\cdot 2^{2/3}\,\Gamma(2/3)}$ and $V_- = \sqrt{3}\,V_+$.

\begin{mainthm}
Assume (I:abc), (I:CK) and (I:mult). Put $c_{\bin,4}^{(4)} := \frac{3V_+}{4\zeta(3)} \approx 0.2205$, $c_{\bin,4}^{(0)} := \frac{3V_+}{2\zeta(3)} \approx 0.4409$ and $c_{\bin,4}^{(2)} := \frac{3V_-}{2\zeta(3)} \approx 0.7637$. For $r \in \{0,2,4\}$ and every $\varepsilon > 0$,
\begin{equation}
  N_{\bin,4}^{(r)}(X) = c_{\bin,4}^{(r)}\,X^{5/6} + O_\varepsilon\bigl(X^{14/17+\varepsilon}\bigr) \qquad (\tfrac{14}{17} = \tfrac56 - \tfrac{1}{102}).
\end{equation}
Consequently $N_{\bin,4}^{(r)}(X)/N_4^{(r)}(X) \asymp X^{-1/6}$, so $0\%$ of quartic fields of each signature are binary or monogenic. The same holds within the quartic fields having no local obstruction to being binary \textup{(}respectively monogenic\textup{)}, with ratios $O(X^{-1/6})$ \textup{(}respectively $O(X^{-1/4})$\textup{)}.
\end{mainthm}

\begin{mainthm}
Assume (I:abc), (I:CK) and (I:Sint), and for $r \in \{2,4\}$ assume also (I:line). Put $c_{\mon,4}^{(0)} = c_{\mon,4}^{(4)} := \frac{\Gamma(1/4)^4}{12\pi^3} \approx 0.4644$ and $c_{\mon,4}^{(2)} := \frac{\sqrt{2}\,\Gamma(1/4)^4}{6\pi^3} \approx 1.3135$. For $X \ge 2$,
\begin{equation}
\begin{aligned}
  N_{\mon,4}^{(0)}(X) &= c_{\mon,4}^{(0)}X^{3/4} + O\bigl(X^{5/7}\log X\bigr),\\
  N_{\mon,4}^{(r)}(X) &= c_{\mon,4}^{(r)}X^{3/4} + O\bigl(X^{3/4-1/140}(\log X)^3\bigr) \qquad (r = 2,4).
\end{aligned}
\end{equation}
\end{mainthm}

\begin{mainthm}
Assume (I:Sint). Monogenic quartic fields with $\abs{\Disc L} \le X$ and $\abs{\Aut(L/\Q)} > 1$ \textup{(}equivalently, Galois group $D_4$, $C_4$ or $V_4$\textup{)} number $O(X^{1/2}\log X)$.
\end{mainthm}

Theorem~(thm:B) gives a power-saving count, by discriminant, of monogenic quartic fields with closed-form constants; note $5/7 = 3/4 - 1/28$. Since $N_{4,S_4}^{(r)}(X) \sim c_{S_4}^{(r)}X$ \cite{Bha05}, monogenic quartic fields are a proportion $\sim (c_{\mon,4}^{(r)}/c_{S_4}^{(r)})X^{-1/4}$ of $S_4$-quartic fields. The ratio $c_{\mon,4}^{(2)}/c_{\mon,4}^{(0)} = 2\sqrt{2}$ is the ratio of the two integrals of $K(\sqrt m)$ in Theorem~(thm:volumes).

The proof of Theorem~(thm:B) produces, for every monic quartic, an integral point on an integral short Weierstrass curve. Read backwards, an integral point on $y^2 = x^3 + Ax + B$ produces a monic quartic, and the cusp estimates for Theorem~(thm:B) apply. This settles, with an optimal rate (conditionally on (I:line) for the upper bound), the expectation recorded by Silverman in 1986 \cite[p.~269]{Sil86} and recalled by Alp\"oge \cite{Alp14} that $100\%$ of elliptic curves have no integral point.

\begin{mainthm}
Assume (I:line). For $X \ge 2$, the number of $(A,B) \in \Z^2$ with $4A^3 + 27B^2 \ne 0$, $\abs{A} \le X^{1/3}$, $\abs{B} \le X^{1/2}$, such that $y^2 = x^3 + Ax + B$ has a solution $(x,y) \in \Z^2$, is $\asymp X^{3/4}$ \textup{(}only the lower bound $\gg X^{3/4}$ is unconditional\textup{)}. Since there are $4X^{5/6} + O(X^{1/2})$ such curves, the proportion with an integral point is $O(X^{-1/12})$.
\end{mainthm}

### Relation to earlier and contemporaneous work

This note builds directly on our companion paper on monogenic cubic fields \cite{Le26} (Hexagon 2612.06259, Zenodo doi:10.5281/zenodo.25540910). Specifically, the Hall-type inequality Theorem~(thm:hall), the cusp and total invariant counts Corollary~(cor:cusp), the cubic generator-multiplicity bound Theorem~(thm:cubicmult), and the cubic resolvent slicing bound Lemma~(lem:slicing) (together with their proofs) are reused or adapted from \cite{Le26}.

While this note was being prepared, Swaminathan \cite{Swa26} posted a general treatment of binary $n$-ic forms ordered by invariants and by discriminant. His Corollary~1.6 counts binary fields of degree $n \ge 4$ as $cX^{1/2+1/(n-1)} + O(X^{1/2+1/(n-1)-\delta})$ for some $\delta > 0$, and his Theorem~1.8 counts monogenic fields of degree $n \ge 3$ as $cX^{1/2+1/n} + O(X^{1/2+1/n-\delta})$; for $n = 4$ these are the exponents $5/6$ and $3/4$ of Theorems~(thm:A) and~(thm:B). His tail estimate rests on a counting version of a truncated height inequality on configurations of roots, and the monogenic count uses binary forms of degree $5$. Our argument is independent and specific to degree $4$: it uses no counting version of a truncated height inequality and no forms of degree $5$, working instead with the Weierstrass model (eq:weier) of Section~(sec:weier) together with the 2026 inputs (I:abc)--(I:line). It gives explicit savings ($1/102$, $1/28$, $1/140$) and closed-form constants. Theorem~(thm:D) on elliptic curves is not in \cite{Swa26}.

### Architecture

For Theorem~(thm:A), binary quartic forms $F$ have invariants $(I,J)$ with $4I^3 - J^2 = 27\Disc(F)$, so binary quartic fields live on integer points of a region of area $\asymp X^{5/6}$; maximal orbits with $\abs{I} \le X^{6/17}$ are counted by geometry of numbers \cite{BS15}, sieving small moduli $q \le Q$ directly on binary quartic forms, while the large-modulus tail $q > Q$ is transferred to the Ferrari cubic resolvent and closed by the fibre bounds (I:BEG); the cusp $I > X^{6/17}$ is bounded by a rational $abc$ inequality and the Chan--Koymans count.

For Theorem~(thm:B), translating a monic quartic $f$ gives a point $(X_E, Y_E)$ on $Y_E^2 = X_E^3 - 432IX_E - 1728J$, and the uniform bound (I:Sint) on integral points makes every $(I,J)$-fibre bounded. Bounded fibres alone only close $I > X^{1/2+2\eta}$ for a small fixed $\eta > 0$, because shells $I \asymp M$ with $M \le X^{1/2}$ contain $\Theta(XM^{-1/2}) \gg X^{3/4}$ pairs $(I,J)$.

We therefore split the normalized polynomials into four regions (Figure~(fig:regions)), with cutoffs $Z_1 \approx X^{1/3+\alpha} < Z_2 \approx X^{1/2+2\eta}$ and $U_1 \approx X^{1/6+\beta}$ fixed in Sections~(sec:r0)--(sec:cusp): the main body $\abs I \le Z_1$, $\abs{X_E} \le U_1$; the non-cuspidal tail $Z_1 < I \le Z_2$, $\abs{X_E} \le 36\sqrt I$; the high range $I > Z_2$; and the $b_2$-cusp.

On the main body, a three-stage lattice count in $(b_4, b_3, b_2)$ (Theorem~(thm:fubini)) reduces the sieved count to a volume, which is evaluated in the coordinates $(X_E, I, J)$ by Clausen's identity (Theorem~(thm:volumes)); a lattice bound in $\OL/\Z$ controls the large-prime sieve tail, and Hadamard rigidity confines multiple monogenizers to $\abs{Y_E} \in \{27, 216\}$.

The $b_2$-cusp, where $I, J$ stay small but $X_E \to \infty$, is the real difficulty for $r \in \{2,4\}$: for example $t^4 - 22t^2 + 53t - 35$ has $(I, X_E, \Disc) = (64, 528, 9301)$ and $r = 4$, and $t^4 - 24t^2 + 61t - 43$ has $(60, 576, -49675)$ and $r = 2$, both with $X_E > 36\sqrt I$. We close it by a direct count, a second-difference estimate along the discriminant-zero curve, Bhargava--Shankar reduction with a skewed Minkowski shear using the difference-height inequality (I:line), and a level-set count in the last coefficient (Regimes A1 and A2). For $r = 0$ the cusp is empty, which is why the saving is larger.

\begin{figure}[tb]
\centering
\begin{tikzpicture}[xscale=1.6,yscale=1.0]
  \fill[gray!15] (0,3.2) rectangle (4.2,4.0);
  \node[gray!50!black] at (2.6,3.6) {\small high range $I > Z_2$};
  \fill[orange!20] (1.6,0) -- (4.2,0) -- (4.2,1.2) -- (1.6,1.2) -- cycle;
  \fill[orange!20] plot[domain=1.2:3.2,samples=30] ({1.1*sqrt(\x/1.2)},\x) -- (4.2,3.2) -- (4.2,1.2) -- cycle;
  \fill[blue!12] (0,0) rectangle (1.6,1.2);
  \node[blue!50!black] at (0.8,0.6) {\small main body};
  \fill[green!12] (0,1.2) -- plot[domain=1.2:3.2,samples=30] ({1.1*sqrt(\x/1.2)},\x) -- (0,3.2) -- cycle;
  \node[green!40!black,align=center] at (0.6,2.2) {\small non-\\[-1pt]\small cuspidal};
  \node[orange!60!black] at (3.0,1.4) {\small $b_2$-cusp ($r = 2,4$)};
  \draw[thick,red!60!black] plot[domain=1.2:3.2,samples=30] ({1.1*sqrt(\x/1.2)},\x);
  \draw[thick,red!60!black] (1.1,1.2) -- (1.6,1.2) -- (1.6,0);
  \node[red!60!black,anchor=west] at (1.85,2.7) {\small $\abs{X_E} = 36\sqrt{I}$};
  \draw[->] (0,0) -- (4.4,0) node[below] {\small $\abs{X_E}$};
  \draw[->] (0,0) -- (0,4.2) node[left] {\small $\abs{I}$};
  \draw (1.1,0.05) -- (1.1,-0.05) node[below] {\small $U_0$};
  \draw (1.6,0.05) -- (1.6,-0.05) node[below] {\small $U_1$};
  \draw (0.05,1.2) -- (-0.05,1.2) node[left] {\small $Z_1$};
  \draw (0.05,3.2) -- (-0.05,3.2) node[left] {\small $Z_2$};
  \draw[dashed,gray] (0,1.2) -- (1.1,1.2);
\end{tikzpicture}
\caption{The four regions of $\M_1$ used for Theorem~(thm:B), with \mbox{$U_0 = 36\sqrt{Z_1} < U_1$}. For $r = 0$ one has $\abs{X_E} < 24\sqrt{I}$, so the $b_2$-cusp is empty.}

\end{figure}

## Imported results

We write $\tower(0,x) := x$, $\tower(h+1,x) := 2^{\tower(h,x)}$, and $\ack$ for the Ackermann function. Items (I:abc) and (I:mult)--(I:line) are from the 2026 release of Alp\"oge, Anonymous and Claude \cite{Alp26} (in particular, (I:line) belongs to the effective Mordell-type / sharp height-bound theorems announced and formally proved there, with Ackermann-size constants), and (I:CK) is the unconditional theorem of Chan and Koymans \cite{CK26}; we treat all five as established, and state explicitly in Theorems~(thm:A)--(thm:D) which of them each statement assumes.

-  *Rational abc.* For $n \in \mathbb{N}$ and coprime $a,b \ge 1$ with $a + b = c$, we have \mbox{$c \le \tower(3, 12n+90)\,\rad(abc)^{1+1/(n+1)}$}.

-  *Chan--Koymans* \cite[Theorem~1.2]{CK26}. For $X \ge 1$, $Z \ge X^{2/3}$ and $\varepsilon > 0$, the number of $(c_4,c_6) \in \Z^2$ with $0 < \abs{c_4^3 - c_6^2} \le 1728X$, $Z \le c_4 < 2Z$ and $c_6 \ge 0$ is \mbox{$\ll_\varepsilon Z^\varepsilon(X^{2/3} + X^{1/6}Z^{1/4})$}.

-  *Discriminant multiplicity.* For $d, g, D \in \mathbb{N}$ with $D > 0$, the number of fields $K \subset \overline{\Q}$ with $[K:\Q] = d$ and $\abs{\Disc K} = D$ is at most $\tower(5, 2^{7(d+4)^4}(g+1)^6)\,D^{1/(g+1)}$.

-  *Integral points.* If $a,b \in \Z$, $4a^3 + 27b^2 \ne 0$, and no prime $p \ge 5$ has $p^4 \mid a$ and $p^6 \mid b$, then $y^2 = x^3 + ax + b$ has at most $\ack(14,5)$ integral solutions.

-  *Difference height on a pointed line.* For $n \le s$ and monic squarefree $f \in \Z[T]$ of degree $n$ with roots $\alpha_1,\dots,\alpha_n$ in its splitting field $E$, and $S$ the set of primes dividing $\Disc f$,
\[
  \frac{1}{[E:\Q]}\sum_{v} n_v\log\max_{i \ne j}\abs{\alpha_i - \alpha_j}_v \le \Bigl(1 + \frac{1}{s+1}\Bigr)\sum_{p \in S}\log p + \ack(16, s+5).
\]

We also use the following classical results.

-  *Dedekind's criterion* \cite{Ded1878}, \cite[Theorem~6.1.4]{Coh93}.

-  *Quartic densities* \cite{Bha05}. The $S_4$-fields satisfy $N_{4,S_4}^{(r)}(X) \sim c_{S_4}^{(r)}X$ with $(c_{S_4}^{(4)}, c_{S_4}^{(2)}, c_{S_4}^{(0)}) = (\beta_4/48, \beta_4/8, \beta_4/16)$ and $\beta_4 = \prod_p(1 + p^{-2} - p^{-3} - p^{-4})$; all quartic fields satisfy $N_4^{(r)}(X) \asymp X$; and $N_4(Y) := \sum_r N_4^{(r)}(Y) \le C_BY$ for all $Y > 0$.

-  *Binary quartic rings* \cite{Bha04, Woo11, Woo12}. For $F \in \mathrm{Sym}^4(\Z^2)$, $R_F = H^0(\Proj\Z[x,y]/(F), \mathcal{O})$; if $F \not\equiv 0 \bmod p$ then $\Proj\Z_p[x,y]/(F) \cong \Spec(R_F \otimes \Z_p)$. Every maximal quartic order has a unique cubic resolvent $R_L$ with $\Disc R_L = \Disc\OL$, and $\GL_2(\Z)$-classes of binary quartic forms correspond, preserving discriminant, to isomorphism classes of triples $(Q, C, \bar\omega)$ with $Q$ a quartic ring, $C$ a cubic resolvent of $Q$, and $C = \Z[\omega]$.

-  *Reduction theory* \cite[\S\S2.1--2.3]{BS15}. This provides fundamental sets $L^{(i)}$ for $\GL_2(\R)\backslash V_\R^{(i)}$ with $\sum\abs{c_j(f_0)} < 1.95$ for $f_0 \in L^{(i)}$ and real stabilizers of order $2n_i$, where $n_0 = n_{2\pm} = 4$ and $n_1 = 2$. It also provides the Gauss domain $\mathcal{F} = N'(t)A'K\Lambda$ with $t \ge 3^{1/4}/\sqrt{2}$, the bound $O_\varepsilon(H^{2/3+\varepsilon})$ for reducible forms with $a \ne 0$, orbit averaging, Davenport's lemma, and $\Vol(\PGL_2(\Z)\backslash\PGL_2(\R)) = 2\zeta(2)$.

-  *Locally unobstructed fields* \cite[Theorems~1--2]{ABS}. Quartic fields of signature $r$ with no local obstruction to being monogenic number $\gg X$.

-  *Elliptic curves* \cite[\S\S VIII.7, IX.3]{Sil86}. The Nagell--Lutz theorem: a torsion point $(x,y) \ne O$ on $y^2 = x^3 + Ax + B$ with $A, B \in \Z$ has $x, y \in \Z$ and $y = 0$ or $y^2 \mid 4A^3 + 27B^2$. Siegel's theorem: such a curve has finitely many integral points.

-  *Fibres of the discriminant* \cite[Corollary~1.2]{BEG04}. For a quartic field $K$ and $c \ge 1$, irreducible quartic forms $F$ with $\Q(\theta_F) = K$ and $\Disc F = c^2\Disc K$ lie in at most $\beta(c) := 2^{1536(1+\omega(c))}\tau_6(c^2)\sum_{d^6 \mid c} d$ classes.

## The invariants of binary quartic forms

For $F = ax^4 + bx^3y + cx^2y^2 + dxy^3 + ey^4$ put
\[
  I(F) := 12ae - 3bd + c^2, \qquad J(F) := 72ace + 9bcd - 27ad^2 - 27b^2e - 2c^3,
\]
and let $g_F(t) := t^3 - ct^2 + (bd - 4ae)t + (4ace - ad^2 - b^2e)$ be the Ferrari cubic resolvent, whose roots are $a(\alpha_1\alpha_2 + \alpha_3\alpha_4)$ and its conjugates when $a \ne 0$ and $\alpha_j$ are the roots of $F(t,1)$. Direct expansion gives the identities
\begin{equation}
\begin{gathered}
  4I(F)^3 - J(F)^2 = 27\Disc(F), \qquad \Disc(g_F) = \Disc(F),\\
  -27\,g_F\Bigl(\frac{c-u}{3}\Bigr) = u^3 - 3I(F)u - J(F).
\end{gathered}
\end{equation}
If $F$ is irreducible, $R_F$ has $\Z$-basis $1$, $a\theta$, $a\theta^2 + b\theta$, $a\theta^3 + b\theta^2 + c\theta$ \cite{Woo11}, so $\Disc R_F = \Disc F = c(F)^2\Disc K_F$ with $c(F) := [\mathcal{O}_{K_F} : R_F]$; if $R_F$ is maximal then $F$ is primitive.

The first input from $abc$ is a Hall-type inequality valid without coprimality.

**Theorem.** 
\textup{(}\cite{Le26}\textup{)} For $\varepsilon > 0$ there is $C_\varepsilon$ such that $\abs{x} \le C_\varepsilon\abs{x^3 - y^2}^{2+\varepsilon}$ for all $(x,y) \in \Z^2$ with $x^3 \ne y^2$.

**Proof.** 
Let $n := \lceil 4 + 12/\varepsilon\rceil$, $\delta := 1/(n+1)$, $K_n := \tower(3, 12n+90)$, and $D := \abs{x^3 - y^2}$. The claim is trivial unless $x \ge 1$, $y' := \abs{y} \ge 1$ and $D < x^3$, in which case $y' < \sqrt{2}\,x^{3/2}$.

With $g := \gcd(x^3, y'^2)$, apply (I:abc) to the coprime relation among $A := x^3/g$, $B := y'^2/g$, $C := D/g$: this gives $x^3 \le K_n(g\rad(ABC))^{1+\delta}$. At each prime, $v_p(g\rad(ABC)) \le v_p(xy'D)$ (if $p \mid g$ then $p \mid x$, $p \mid y'$ and $v_p(g) \le v_p(D)$), so $g\rad(ABC) \le xy'D < \sqrt{2}\,x^{5/2}D$. Hence $x^{(1-5\delta)/2} < 2K_nD^{1+\delta}$, and since $2(1+\delta)/(1-5\delta) \le 2 + \varepsilon$ we obtain the claim with $C_\varepsilon := (2K_n)^{2(n+1)/(n-4)}$.

**Corollary.** 
\textup{(}\cite{Le26}\textup{)} For $\varepsilon > 0$ and $T \ge 1$, the pairs $(I,J) \in \Z^2$ with $0 < \abs{4I^3 - J^2} \le 27T$ and $I \ge \frac14T^{2/3}$ number $\ll_\varepsilon T^{2/3+\varepsilon}$, and all pairs with $0 < \abs{4I^3 - J^2} \le 27T$ number $O(T^{5/6})$.

**Proof.** 
Put $(c_4,c_6) := (4I,4J)$, so $0 < \abs{c_4^3 - c_6^2} \le 432T$ and $c_4 \ge T^{2/3}$. Theorem~(thm:hall) caps $c_4 \le C_\varepsilon(432T)^{2+\varepsilon}$, and (I:CK) on the $O(\log 2T)$ dyadic shells in $[T^{2/3}, C_\varepsilon(432T)^{2+\varepsilon}]$ gives the first bound. For the second, $I \ge -(27T/4)^{1/3}$; slicing in $J$ gives $O(T^{5/6})$ pairs with $\abs{I} \le (27T)^{1/3}$ and $\sum_{I < T^{2/3}/4}(54TI^{-3/2} + 2) = O(T^{5/6})$ beyond.

Substituting $(I,J) = (3T^{1/3}u, 27T^{1/2}v)$ shows that $\Omega_\pm(T) := \{(I,J) \in \R^2 : 0 < \pm(4I^3 - J^2) \le 27T\}$ has area $81V_\pm T^{5/6}$, and that its part with $\abs{I} > Z$ has area at most $54TZ^{-1/2}$ for $Z \ge 2T^{1/3}$. The closed forms of $V_\pm$ follow by integrating the $v$-length in $u$, substituting $w = \pm4u^3$, and evaluating Beta integrals; $V_- = \sqrt{3}V_+$ uses $\Gamma(\frac13)\Gamma(\frac23) = 2\pi/\sqrt3$ and $\Gamma(\frac16)\Gamma(\frac56) = 2\pi$.

## Binary quartic fields: proof of Theorem~(thm:A
)

Let $V_\Z = \mathrm{Sym}^4(\Z^2)$ with $\GL_2(\Z)$ acting by substitution; $-I_2$ acts trivially. Write $V_\Z^{(i)}$ for forms with $i$ pairs of complex roots ($r = 4 - 2i$), with $V_\Z^{(2)} = V_\Z^{(2+)} \sqcup V_\Z^{(2-)}$ split by definiteness, and $V_\Z^{(i),\max}$ for irreducible forms with $R_F$ maximal. For a cubic order $R$ let $m_{\mathrm{cub}}(R)$ be the number of pairs $\{\pm\bar\omega\} \subset R/\Z$ with $R = \Z[\omega]$.

### From orbits to fields

**Proposition.** 
Let $L$ be a binary quartic field with Galois group $S_4$ or $A_4$. Then $\Aut(L/\Q) = 1$, the classes $[F]$ with $R_F \cong \OL$ number exactly $2m_{\mathrm{cub}}(R_L)$ and come in pairs $\{[F], [-F]\}$ with $[F] \ne [-F]$, and each such $F$ has trivial stabilizer in $\PGL_2(\Q)$.

**Proof.** 
For $G \in \{S_4, A_4\}$ the point stabilizer $H$ is self-normalizing, so $\Aut(L/\Q) \cong N_G(H)/H = 1$. An automorphism of the pair $(\OL, R_L)$ is the identity on $\OL$, hence on the image of the quadratic resolvent map, which generates $R_L \otimes \Q$. So distinct $\bar\omega$ give non-isomorphic triples in (I:Wood), and the count is $2m_{\mathrm{cub}}(R_L)$.

Since $g_F$ is irreducible, (eq:syzygy) forces $J(F) \ne 0$; as $J(-F) = -J(F)$ while $J$ is $\GL_2(\Z)$-invariant, $[F] \ne [-F]$. A $\Q$-rational M\"obius map fixing $F$ permutes its roots and commutes with $G$; since $C_{S_4}(G) = 1$ it is trivial.

For $\abs{\Aut(L/\Q)} > 1$ the Galois group fixes a root $t_0 \in \Z$ of $g_F$. With $u := c - 3t_0$, (eq:syzygy) gives $J = u^3 - 3Iu$ and
\begin{equation}
  27\Disc(F) = (I - u^2)^2(4I - u^2).
\end{equation}
Writing $k := I - u^2 \ne 0$, it suffices to count the pairs
\[
  (u,k) \in \Z^2 \qquad\text{with}\qquad 0 < \abs{k^2(3u^2 + 4k)} \le 27X.
\]
Since $3u^2 + 4k$ is a nonzero integer, $k^2 \le 27X$. For $\abs{k} \le 3X^{1/3}$ one has $u^2 \ll X/k^2$, giving $O(X^{1/2}\log X)$ pairs. For $3X^{1/3} < \abs{k} \le \sqrt{27X}$ one needs $k = -d < 0$ with $\abs{u}$ in an interval of length $\ll Xd^{-5/2}$, and summing $Xd^{-5/2} + 2$ over $d \le \sqrt{27X}$ gives $O(X^{1/2})$. Hence $O(X^{1/2}\log X)$ discriminants occur, and (I:mult) gives $O_\varepsilon(X^{1/2+\varepsilon})$ such binary fields, each with at most $8$ classes $[F]$ (the Delone--Faddeev cubic of $R_L$ is reducible, so its representations of $1$ are at most $4$). $A_4$-fields have square discriminant, so they number $O_\varepsilon(X^{1/2+\varepsilon})$ as well.

The multiplicity $m_{\mathrm{cub}}$ is almost always $1$. For a cubic order $R$ put $\pi(x) := x - \frac13\Tr x$ and $T_2(x) := \norm{\pi(x)}^2$ for the trace form on $R \otimes \R$; then $\pi(R)$ is a lattice of covolume $\sqrt{\abs{\Disc R}/3}$. For $\theta$ with minimal polynomial $t^3 + b_1t^2 + b_2t + b_3$, the invariant $H(\theta) := b_1^2 - 3b_2$ satisfies $\abs{H(\theta)} \le \frac32T_2(\theta)$, with $H = \frac32T_2 - 6\beta^2$ and $2\beta^3 \le \abs{\Disc R}^{1/2}$ when $\Disc R < 0$ and the complex roots are $\alpha \pm i\beta$.

**Theorem.** 
\textup{(Adapted from \cite{Le26}.)} For $\varepsilon > 0$, $\sum_{[R]} \max(m_{\mathrm{cub}}(R) - 1, 0) = O_\varepsilon(X^{2/3+\varepsilon})$, the sum over cubic orders $R$ with $0 < \abs{\Disc R} \le X$.

**Proof.** 
Fix a dyadic range $D_0 \le \abs{\Disc R} < 2D_0$ and call a class $\{\pm\bar\omega\}$ *long* if $T_2(\omega) \ge 4D_0^{2/3}$ and *short* otherwise. A long class, translated so that $b_1 \in \{0,1,2\}$, has $H > D_0^{2/3} > \frac14(2D_0)^{2/3}$ by the bound on $\beta$, so long classes inject (at most $9$-to-$1$) into the cusp of Corollary~(cor:cusp) and number $\ll_\varepsilon D_0^{2/3+\varepsilon}$.

For short classes, fix one short generator $\theta_1$ of $R$, with $F_1(U,Y) := \prod_k(U - \theta_{1,k}Y)$, and write any other short generator as $\theta_2 = k_0 + x\theta_1 + y\theta_1^2$. Then $y \ne 0$, and after a sign $y \ge 1$; Hadamard's inequality in $\pi(R)$ gives $y\sqrt{D_0/3} \le \norm{\pi\theta_1}\norm{\pi\theta_2} < 4D_0^{2/3}$, so $y < 4\sqrt3\,D_0^{1/6}$. With $u := x - b_1y$ the root differences factor as $\theta_{2,i} - \theta_{2,j} = (\theta_{1,i} - \theta_{1,j})(u - \theta_{1,l}y)$, so $F_1(u,y) = \epsilon = \pm1$.

The binary cubic $F_1(uS + W, yS) = \epsilon S^3 + bS^2W + aSW^2 + W^3$ has middle coefficients $a := 3u + b_1y$ and $b := 3u^2 + 2b_1uy + b_2y^2$, and one checks identically
\[
  ub \equiv \epsilon + u^2a - u^3 \pmod{y^3}, \qquad a^2 - 3b = y^2H(\theta_1), \qquad b^2 - 3\epsilon a = y^2H(\theta_2).
\]
Both $H(\theta_i)$ are $< 6D_0^{2/3}$, so $\abs{a}, \abs{b} < 6yD_0^{1/3}$, and the discriminant identity $a^2b^2 - 4\epsilon a^3 - 4b^3 + 18\epsilon ab - 27 = y^6\Disc R$ forces $\abs{ab} < 60y^3D_0^{1/2}$.

The data $(b_1,\epsilon,y,a,b)$ determine $u$, $b_2$, $b_3$, hence $R$, $\theta_1$ and the class of $\theta_2$; for fixed $(b_1,\epsilon,y,a)$, $b$ lies in one class modulo $y^3$. Hence the number of short classes in the range is
\[
  \ll \sum_{1 \le y \ll D_0^{1/6}}\Bigl(yD_0^{1/3} + D_0^{1/2}\bigl(1 + \log^+(D_0^{1/6}/y)\bigr)\Bigr) \ll D_0^{2/3}. \qedhere
\]

Combining Proposition~(prop:orbits), the bound (eq:D4) for fields with nontrivial automorphisms, the $A_4$ bound, Theorem~(thm:cubicmult) and (I:mult) (each $R_L$ is the resolvent of $O_\varepsilon(X^\varepsilon)$ fields), we obtain
\begin{equation}
  N_{\bin,4}^{(r)}(X) = \tfrac12\,\#\mathcal{F}_{\max}^{[r]}(X) + O_\varepsilon(X^{2/3+\varepsilon}),
\end{equation}
where $\mathcal{F}_{\max}^{[r]}(X)$ is the set of classes in $\GL_2(\Z)\backslash V_\Z^{(i),\max}$ with $0 < \abs{\Disc F} \le X$.

### Local maximality

For a prime $p$, a linear lift $L_P$ of each $P \in \mathbb{P}^1(\F_p)$, and a quadratic lift $U$ of each of the $(p^2-p)/2$ classes $\bar U$ of irreducible quadratic forms over $\F_p$, put
\[
\begin{gathered}
  \cB_p^{\bin} := E_0 \cup \bigcup_{P}E_P \cup \bigcup_{\bar U}E_U \subset V_{\Z/p^2},\\
  E_0 := \{F \equiv 0 \bmod p\}, \qquad E_P := (p^2, pL_P, L_P^2)_4, \qquad E_U := (p^2, pU, U^2)_4.
\end{gathered}
\]
Put $d_{\bin}(F) := \prod_{p : F \bmod p^2 \in \cB_p^{\bin}} p$.

**Theorem.** 
For every prime $p$: $R_F \otimes \Z_p$ is non-maximal if and only if $F \bmod p^2 \in \cB_p^{\bin}$; $F \bmod p^2 \in \cB_p^{\bin}$ implies $p^2 \mid \Disc F$; and $\abs{\cB_p^{\bin}} = p^8 + p^7 - p^5$, so the maximal forms have $p$-adic density $(1 - p^{-2})(1 - p^{-3})$.

**Proof.** 
On $E_0$, $R_F$ has index $p^3$ in $R_{F/p}$, so it is not maximal. Off $E_0$, $\Spec(R_F \otimes \Z_p)$ is the subscheme $\Proj\Z_p[x,y]/(F)$ of $\mathbb{P}^1_{\Z_p}$ by (I:Wood). Factor $\bar F = \prod_j\bar g_j^{e_j}$ over $\F_p$ and let $u_j$ be a monic lift of the dehomogenized $\bar g_j$ in a chart containing its closed point $z_j$. The local ring at $z_j$ is regular unless $F$ lies in $\mathfrak{m}_j^2 = (p^2, pu_j, u_j^2)$; this needs $\bar g_j^2 \mid \bar F$, so $\deg\bar g_j \le 2$, which is $E_P$ or $E_U$.

For the discriminant, write $i_0, i_1$ for the exponents of $a, b$ in a monomial of $\Disc F$; every monomial has $2i_0 + i_1 \ge 2$. Moving $P$ to $[1:0]$ (so $p^2 \mid a$, $p \mid b$), or working over the unramified quadratic extension for $U$, gives $p^2 \mid \Disc F$.

For the count, $\abs{E_0} = p^5$, $\abs{E_P \setminus E_0} = p^7 - p^4$, two distinct points meet in $p^4 - p^3$ elements, triple intersections are empty, and $\abs{E_U \setminus E_0} = p^4 - p^3$. Inclusion--exclusion gives
\[
  \abs{\cB_p^{\bin}} = p^5 + (p+1)(p^7 - p^4) - \binom{p+1}{2}(p^4 - p^3) + \frac{p^2-p}{2}(p^4 - p^3) = p^8 + p^7 - p^5. \qedhere
\]

The product of the local densities is $(\zeta(2)\zeta(3))^{-1}$, and its factor $\zeta(2)^{-1}$ cancels against $\Vol(\PGL_2(\Z)\backslash\PGL_2(\R)) = 2\zeta(2)$; this is why $\zeta(3)$ alone appears in $c_{\bin,4}^{(r)}$.

The geometry-of-numbers error $O(2^{\omega(q)}H_1^{3/4})$ per modulus does not shrink with $q$, so summing it past $Q$ is too costly. Large moduli are instead controlled through the cubic resolvent: its reduced translate $\tilde g_F$ depends only on $(I,J)$ (Lemma~(lem:bridge)), so divisibility by $q$ becomes a two-dimensional condition, where Lemma~(lem:slicing) saves $q^{-2}$ with error terms only linear in the length of the $H$-range, in $q$ and in $\Phi/q$. Say $r \in \Z$ is a *$p$-root* of a monic cubic $g$ if $p \mid g'(r)$ and $p^2 \mid g(r)$, and let $d_{\mathrm{cub}}(g)$ be the product of primes $p$ for which $g$ has a $p$-root.

**Lemma.** 
If $F \bmod p^2 \in \cB_p^{\bin}$, then $g_F$ has a $p$-root. Moreover $g_{\gamma F}(t) = g_F(t + k)$ with $k \in \Z$ for $\gamma \in \GL_2(\Z)$, so the translate $\tilde g_F$ of $g_F$ with $t^2$-coefficient in $\{0,1,2\}$ depends only on $(I(F),J(F))$, and $d_{\bin}(F) \mid d_{\mathrm{cub}}(\tilde g_F)$.

**Proof.** 
The translation statement follows from (eq:syzygy) and $J \equiv c \pmod 3$. Having a $p$-root is translation-invariant, so we may move $F$ by $\SL_2(\Z)$. On $E_0$ and on $E_{[1:0]}$ ($p^2 \mid a$, $p \mid b$) one checks that $r = 0$ is a $p$-root.

On $E_U$, let $u(t) = t^2 + u_1t + u_0$ be a monic lift of $\bar U(t,1)$, with constant term $u_0$. Reducing $F(t,1)$ modulo $p^2$ leaves $F_0(t) = u(t)(au(t) + p(\ell_1t + \ell_0))$, whose resolvent has the integer root $2au_0 + p\ell_0$ (pairing the roots of $u$ with those of the second factor). It therefore factors as $(t - 2au_0 - p\ell_0)q(t)$ with $p \mid q(2au_0)$, and then $g_{F_0}(2au_0) \in p^2\Z$ and $g_{F_0}'(2au_0) \in p\Z$.

**Lemma.** 
\textup{(}\cite{Le26}\textup{)} Let $\sigma = \pm1$ and $\varphi(H) := \frac{1}{27}\meas\{G : 0 < \sigma(4H^3 - G^2) \le 27X\}$, with maximum $\Phi := \sup\varphi = \frac{2}{3\sqrt3}X^{1/2}$. For squarefree $q$ and an interval $\mathcal{J}$, the number of monic cubics $g$ with $t^2$-coefficient in $\{0,1,2\}$, $H(g) \in \mathcal{J}$, $0 < \sigma\Disc g \le X$ and $q \mid d_{\mathrm{cub}}(g)$ is at most
\[
  \frac{1}{q^2}\int_{\mathcal{J}}\varphi + 2\abs{\mathcal{J}} + 6q + \frac{3\Phi}{q}.
\]

**Proof.** 
A $p$-root is a multiple root of $\bar g$, hence unique modulo $p$, and $g(r + pk) \equiv g(r) \pmod{p^2}$; by the Chinese remainder theorem there is a unique $r \in [0,q)$ with $q \mid g'(r)$, $q^2 \mid g(r)$. Then $g(t + r) = t^3 + c_1t^2 + qut + q^2v$ with $c_1 \in [0,3q)$, $H = c_1^2 - 3qu$ and $G = -2c_1^3 + 9c_1qu - 27q^2v$. For fixed $(c_1,u)$, $v$ ranges over at most $\varphi(H)/q^2 + 2$ integers; summing over $u$ by unimodality of $\varphi$ and over $c_1$ gives the claim.

Non-maximality at a large prime is detected through the index $c(F)$. The fibre bound (I:BEG) contains the factor $\sum_{d^6 \mid c}d$, which is large only when $c(F)$ has a large sixth-power divisor; peeling off those $F$ with $d^6 \mid c(F)$ for some $d > D_*$ leaves a uniform fibre bound $O_\varepsilon(X^\varepsilon D_*)$ per discriminant.

**Lemma.** 
Put $P_0 := X^{3/17}$ and $D_* := X^{1/51}$. Irreducible classes with $0 < \abs{\Disc F} \le X$ and $c(F) > P_0$ number $\ll_\varepsilon X^{1+\varepsilon}P_0^{-1}$; those with $d^6 \mid c(F)$ for some $d > D_*$ number $\ll_\varepsilon X^{1+\varepsilon}D_*^{-9}$; and for each $D$, those with $\Disc F = D$ and no $d > D_*$ with $d^6 \mid c(F)$ number $\ll_\varepsilon X^\varepsilon D_*$.

**Proof.** 
By (I:BEG), each pair (field, index $c$) carries at most $\beta(c) \ll_\varepsilon X^\varepsilon\sum_{d^6 \mid c}d$ classes. For the first two bounds sum $C_BX/c^2$ fields (I:Bha) against $\beta(c)$; for the third combine $\tau(\abs D)$ choices of $c$ with (I:mult).

**Proof (Proof of Theorem~(thm:A)).** 
Fix $i$ and the sign $\sigma_i$ of $\Disc F$, and put
\[
  Z_0 := X^{6/17}, \qquad H_1 := 2Z_0^3, \qquad Q := X^{1/34}, \qquad P_0 := X^{3/17}, \qquad D_* := X^{1/51}.
\]
These are fixed by the five-way balance $XZ_0^{-1/2} = QZ_0^{9/4} = XP_0^{-1} = XD_*^{-9} = D_*X^{5/6}Q^{-1} = X^{14/17}$ of the error terms below.

*Large $I$.* Forms with $I(F) > Z_0$ have $O(XZ_0^{-1/2} + X^{2/3}) = O(X^{14/17})$ pairs $(I,J)$ below $\frac14X^{2/3}$ and $O_\varepsilon(X^{2/3+\varepsilon})$ above (Corollary~(cor:cusp)); by (I:mult) and (eq:orbit-field) they contribute $O_\varepsilon(X^{14/17+\varepsilon})$ maximal classes.

*Main term.* On $\Omega_1 := \Omega_{\sigma_i}(X) \cap \{\abs I \le Z_0\}$ the height $\max(\abs I^3, J^2/4)$ is below $H_1$. For a $\GL_2(\Z)$-invariant set $S \subset V_\Z^{(i)}$ let
\[
  N(S;\Omega_1) := \sum_{\substack{[F] \in \GL_2(\Z)\backslash S^{\mathrm{irr}}\\ (I(F),J(F)) \in \Omega_1}}\frac{1}{\#\Stab_{\PGL_2(\Z)}(F)},
\]
which (I:BS) expresses as an average of lattice-point counts over translates $n\alpha(t)\lambda G_0\cdot L^{(i)}$ of a fundamental set. For squarefree $q$, the set $\cB_q^{\bin}$ of forms with $F \bmod p^2 \in \cB_p^{\bin}$ for all $p \mid q$ is a union of $k_q = \prod_{p\mid q}(p^8 + p^7 - p^5) \le 2^{\omega(q)}q^8$ translates of $q^2V_\Z$.

Rescaling one translate by $q^{-2}$ divides each of the five box side lengths by $q^2$. Provided $q^2 \le H_1^{1/12}$, the lower-dimensional projections in Davenport's lemma are then dominated by the top one, so each translate contributes $O(H_1^{3/4}q^{-8})$ error; this holds for all $q \le Q = X^{1/34} < H_1^{1/24} = 2^{1/24}X^{3/68}$, and the factor $q^{-8}$ cancels $k_q \le 2^{\omega(q)}q^8$, giving $O(2^{\omega(q)}H_1^{3/4})$ per modulus. Inclusion--exclusion over squarefree $q \le Q$ with Theorem~(thm:localbin) then gives
\[
  \sum_{q \le Q}\mu(q)N(\cB_q^{\bin};\Omega_1) = \frac{6V_{\sigma_i}}{n_i\zeta(3)}X^{5/6} + O_\varepsilon\Bigl(\frac{X^{5/6}\log Q}{Q} + QH_1^{3/4}\log Q + QH_1^{2/3+\varepsilon} + \frac{X}{Z_0^{1/2}}\Bigr),
\]
which is the main term with error $O_\varepsilon(X^{14/17+\varepsilon})$.

*Sieve tail.* Irreducible classes on $\Omega_1$ with $d_{\bin}(F) = \rad c(F) > Q$ either have $c(F) > P_0$, or $d^6 \mid c(F)$ with $d > D_*$, both $O_\varepsilon(X^{14/17+\varepsilon})$ by Lemma~(lem:BEG), or have $q := d_{\bin}(F) \in (Q, P_0]$. In the last case Lemma~(lem:bridge) sends $F$ to a cubic $\tilde g_F$ with $q \mid d_{\mathrm{cub}}(\tilde g_F)$ and $\Disc\tilde g_F = \Disc F$, each cubic arising from $\ll_\varepsilon X^{\varepsilon/2}D_*$ classes. The number $\mathcal{T}_c$ of these classes is then bounded, by Lemma~(lem:slicing) with $\mathcal{J} = [-Z_0, Z_0]$, as
\[
\begin{aligned}
  \mathcal{T}_c &\ll_\varepsilon X^{\varepsilon/2} D_*\sum_{Q < q \le P_0}\Bigl(\frac{X^{5/6}}{q^2} + Z_0 + q + \frac{X^{1/2}}{q}\Bigr)\\
  &\ll X^{\varepsilon/2}\bigl(X^{1/51 + 5/6 - 1/34} + X^{28/51} + X^{19/51} + X^{53/102}\log X\bigr) = O_\varepsilon(X^{14/17+\varepsilon}).
\end{aligned}
\]
Summing over $i$ (both $2\pm$ for $r = 0$) and halving via (eq:orbit-field) gives (eq:thmA). The density statements follow from (I:Bha), (I:ABS) and Theorem~(thm:B).

## Monic quartics and the Weierstrass model

For $f(t) = t^4 + b_1t^3 + b_2t^2 + b_3t + b_4 \in \Z[t]$ the invariants of $y^4f(x/y)$ are $I = 12b_4 - 3b_1b_3 + b_2^2$ and $J = 72b_4b_2 + 9b_1b_2b_3 - 27b_3^2 - 27b_1^2b_4 - 2b_2^3$. The key observation is that the two coordinates
\[
  X_E := 9b_1^2 - 24b_2, \qquad Y_E := 216b_3 - 108b_1b_2 + 27b_1^3
\]
satisfy identically
\begin{equation}
\begin{gathered}
  Y_E^2 = X_E^3 - 432IX_E - 1728J =: g_E(X_E),\\
  f\Bigl(z - \frac{b_1}{4}\Bigr) = z^4 - \frac{X_E}{24}z^2 + \frac{Y_E}{216}z + \frac{I}{12} - \frac{X_E^2}{6912}.
\end{gathered}
\end{equation}
Thus every monic quartic is an integral point on an integral elliptic curve determined by $(I,J)$, and $(b_1, X_E, Y_E, I)$ recovers $f$. Translation $t \mapsto t - k$ shifts $b_1$ by $4k$ and fixes $(X_E, Y_E, I, J)$; $t \mapsto -t$ negates $Y_E$. Let $\M_1$ be the set of monic quartics with $b_1 \in \{0,1,2,3\}$, and $\iota$ the involution $f(t) \mapsto f(-t)$ for $b_1 = 0$ and $f(t) \mapsto f(-t-1)$ otherwise. Every $\Aff_1(\Z)$-orbit meets $\M_1$ in one $\iota$-orbit $\{f, \iota f\}$, of size $2$ unless $Y_E = 0$, in which case $\theta \mapsto -\theta - b_1/2$ is a nontrivial automorphism of $\Q[t]/(f)$.

**Theorem.** 
Let $\M_1^{\max}(X)$ be the irreducible $f \in \M_1$ with $0 < \abs{\Disc f} \le X$ and $\Z[t]/(f)$ maximal. Each $(I,J)$ arises from at most $4\ack(14,5)$ elements of $\M_1^{\max}(X)$, and
\begin{equation}
  N_{\mon,4}^{(r)}(X) = \tfrac12\,\#\M_1^{\max,(r)}(X) - \sum_{[L]}(m(L) - 1) + O(X^{1/2}\log X),
\end{equation}
where $m(L)$ is the number of $\iota$-orbits of monogenizers of an $S_4$ or $A_4$ field $L$.

**Proof.** 
Primes $p \ge 5$ are tamely ramified in a quartic field, so $v_p(\Disc L) \le 3$. If $p^4 \mid 432I$ and $p^6 \mid 1728J$ then $p^{12} \mid 4I^3 - J^2 = 27\Disc L$, which is impossible; so (I:Sint) applies to $(a,b) = (-432I, -1728J)$ and bounds the points $(X_E, Y_E)$. Fields with $\abs{\Aut} > 1$ satisfy (eq:D4), giving $O(X^{1/2}\log X)$ pairs $(I,J)$ and hence $O(X^{1/2}\log X)$ polynomials. For the remaining fields $\Aff_1(\Z)$ acts freely on monogenizers and $Y_E \ne 0$, which gives (eq:orbit-mon).

This proves Theorem~(thm:C).

## Local densities and the main term

### Local bad sets

For a prime $p$ and $b_1 \bmod p^2$, let $\cB_{p,b_1} \subset (\Z/p^2)^3$ be the set of $(b_2,b_3,b_4)$ such that $f$ has a $p$-root $r_0$ ($p \mid f'(r_0)$, $p^2 \mid f(r_0)$) or $f \in (p^2, pu, u^2)$ for a monic irreducible quadratic $\bar u$. Put $d(f) := \prod_{p : f \in \cB_{p,b_1}} p$.

**Theorem.** 
For every prime $p$ and every $b_1$:

- for irreducible monic $f$ with root $\theta$, $p \mid [\mathcal{O}_{\Q(\theta)} : \Z[\theta]]$ if and only if $(b_2,b_3,b_4) \bmod p^2 \in \cB_{p,b_1}$;

- membership in $\cB_{p,b_1}$ implies $p^2 \mid \Disc f$ for every monic $f$;

- $\abs{\cB_{p,b_1}} = p^4$, and the number $N_p(b_1;b_2,b_3)$ of $b_4 \bmod p^2$ with $(b_2,b_3,b_4) \in \cB_{p,b_1}$ satisfies $N_p \le 3$ and $\sum_{b_3 \bmod p^2}N_p(b_1;b_2,b_3) \le 2p^2$.

**Proof.** 

- In Dedekind's criterion (I:Ded), write $\bar f = \prod\bar u_i^{e_i}$ and $f = gh + pR$ with $g = \prod u_i$, $h = \prod u_i^{e_i-1}$. Then $f \in (p^2, pu_i, u_i^2)$ if and only if $e_i \ge 2$ and $\bar u_i \mid \bar R$, and $e_i \ge 2$ forces $\deg\bar u_i \le 2$.

- Write $f = u(uq_2 + pw) + p^2s$; the resultant $\mathrm{Res}(u, uq_2 + pw)$ is divisible by $p^{\deg u}$, and it enters $\Disc f$ squared.

- For $r \in \F_p$ let $E_r \subset \cB_{p,b_1}$ be the triples for which $f$ has a $p$-root congruent to $r$. For fixed $(b_1,b_2)$, each $r$ allows $p$ lifts of $b_3 \bmod p^2$ (the condition $p \mid f'(r)$ fixes $b_3 \bmod p$) and then a unique $b_4 \bmod p^2$, so $\abs{E_r} = p^3$ and the linear part contributes at most $p \cdot p = p^2$ to $\sum_{b_3}N_p$.

The quadratic part is parametrized by $u = t^2 + c_1t + c_0$ and $(a_1,a_0) \in \F_p^2$ via $f \equiv u^2 + pu(a_1t + a_0)$; for fixed $(b_1,b_2)$ it gives at most one pair $(b_3,b_4) \bmod p^2$, and it is disjoint from the linear part since $\bar f = \bar u^2$ has no root in $\F_p$. Hence $\sum_{b_3}N_p \le p^2 + 1 \le 2p^2$. Triple intersections of the $E_r$ vanish and the pairwise intersections have the same size as the quadratic part, so inclusion--exclusion gives $\abs{\cB_{p,b_1}} = p \cdot p^3 = p^4$.

Pointwise, the linear part gives at most the number of roots of $f' \bmod p$, which is $\le 3$. If the quadratic part contributes, then for $p \ge 3$ the congruence $f' \equiv 2uu' \pmod p$ has at most one root in $\F_p$, so $N_p \le 2$, and for $p = 2$ there are at most $2$ roots in $\F_2$, so $N_2 \le 3$. \qedhere

### Signatures and volumes

**Theorem.** 
Let $f$ be real monic of degree $4$ with $\Disc f \ne 0$. When $\Disc f > 0$ let $e_1 < -12\sqrt I < e_2 < 12\sqrt I < e_3$ be the roots of $g_E$. Then $r = 0$ if and only if $\Disc f > 0$ and $X_E \in [e_1,e_2]$ \textup{(}forcing $\abs{X_E} < 24\sqrt I$\textup{)}; $r = 4$ if and only if $\Disc f > 0$ and $X_E \ge e_3$; and $r = 2$ if and only if $\Disc f < 0$. For fixed $b_1$ the Jacobian of $(b_2,b_3,b_4) \mapsto (X_E, I, J)$ is $72\abs{Y_E}$, and
\[
  V_4^{(r)} := \iiint_{0 < \abs{\Disc} \le 1,\ \mathrm{sig} = r}\frac{dI\,dJ\,dX_E}{72\sqrt{g_E(X_E)}}, \qquad V_4^{(0)} = V_4^{(4)} = \frac{\Gamma(1/4)^4}{288\pi}, \qquad V_4^{(2)} = 2\sqrt2\,V_4^{(0)},
\]
with $c_{\mon,4}^{(r)} = \frac{24}{\pi^2}V_4^{(r)}$.

**Proof.** 
With depressed roots $z_j$, the cubic $R(u) := \prod_{j=2}^4(u - (z_1 + z_j)^2)$ satisfies
\[
  36^3R\Bigl(\frac{X_E - w}{36}\Bigr) = -g_E(w),
\]
so the roots of $g_E$ are $X_E - 36(z_1 + z_j)^2$, and the sign pattern of the $(z_1 + z_j)^2$ in each signature locates $X_E$. The Jacobian factors as $12 \cdot 24 \cdot 216 \cdot 2\abs{Y_E}/1728$.

*Positive discriminant.* In each real interval the $X_E$-integral equals $\frac{2}{\sqrt{e_3 - e_1}}K(\sqrt m)$ with $m := \frac{e_2 - e_1}{e_3 - e_1}$, so $V_4^{(0)} = V_4^{(4)}$. Scale $s = \abs{\Disc f}$, $I = s^{1/3}u$, $J = \pm s^{1/2}v$ with $v = \sqrt{4u^3 - 27}$; integrating $s^{-1/4}$ over $s \in (0,1]$ contributes the factor $\frac{1}{72}\cdot\frac{27}{2}\cdot\frac43 = \frac14$. On $\Disc f = 1$ one has $e_3 - e_1 = 36(m(1-m))^{-1/3}$ and $\abs{du}/\abs{v} = \frac13(m(1-m))^{-2/3}\,dm$, so
\[
  V_4^{(0)} = \frac{1}{36}\int_0^1\frac{K(\sqrt m)\,dm}{\sqrt{m(1-m)}} = \frac{\pi^2}{72}\,{}_3F_2\Bigl(\tfrac12,\tfrac12,\tfrac12;1,1;1\Bigr) = \frac{\pi^2}{72}\,{}_2F_1\Bigl(\tfrac14,\tfrac14;1;1\Bigr)^2 = \frac{\Gamma(1/4)^4}{288\pi}
\]
by Clausen's identity and Gauss's summation.

*Negative discriminant.* Here $e_2, e_3$ do not exist. On $\Disc f = -1$ write
\[
\begin{gathered}
  g_E(w) = (w - e_1)\bigl((w + e_1/2)^2 + \beta^2\bigr),\\
  \bigl(\tfrac32e_1, \beta\bigr) = R_c(\cos\theta, \sin\theta), \qquad R_c = 36 \cdot 2^{-1/3}(\sin\theta)^{-1/3},
\end{gathered}
\]
with $\theta \in (0,\pi)$, and put $m := \sin^2(\theta/2)$. The same reduction gives
\[
  V_4^{(2)} = \frac{1}{36}\int_0^1\frac{K(\sqrt m)\,dm}{(m(1-m))^{3/4}} = \frac{\sqrt\pi\,\Gamma(1/4)^2}{72}\,{}_2F_1\Bigl(\tfrac12,\tfrac14;1;1\Bigr) = \frac{\sqrt2\,\Gamma(1/4)^4}{144\pi} = 2\sqrt2\,V_4^{(0)},
\]
by Gauss's summation. Finally $\frac12\cdot\frac{6}{\pi^2}\cdot 8V_4^{(r)} = c_{\mon,4}^{(r)}$, the factor $8$ coming from $b_1 \in \{0,1,2,3\}$ and $\pm Y_E$.

### Lattice points in the main body

For $Z_1 \ge 2X^{1/3}$ and $U_1 \ge 48(\sqrt{Z_1} + X^{1/6})$ let $\M_{1,\mathrm{main}}^{(r)}$ be the $f \in \M_1$ of signature $r$ with $0 < \abs{\Disc f} \le X$, $\abs I \le Z_1$ and $\abs{X_E} \le U_1$, and put
\[
  Y_{\max} := (U_1^3 + 432Z_1U_1 + 5184Z_1^{3/2})^{1/2}, \qquad R_0 := \max(Z_1^{1/4}, U_1^{1/2}).
\]
The depressed roots $z = \theta + b_1/4$ of such $f$ satisfy $\abs{z} < 2R_0$, so $\abs{\theta} < 4R_0$ and $\norm{\pi(\theta)}_{T_2} \le 4R_0$; reducible $f$ there number $O(R_0^6)$.

**Lemma.** 
We have $0 \le 8V_4^{(r)}X^{3/4} - \Vol_3(\M_{1,\mathrm{main}}^{(r)}) \ll XZ_1^{-3/4}\log Z_1 + \mathbf{1}_{r\ne0}X^{5/6}U_1^{-1/2}$.

**Proof.** 
The full volume is $8V_4^{(r)}X^{3/4}$ by Theorem~(thm:volumes). On $I > Z_1$, in the scaling $I = s^{1/3}u$ of that proof one has $u > Z_1s^{-1/3} \ge 2$, and the $m$-integral restricted to such $u$ is $\ll u^{-3/4}\log(2u)$; integrating against $s^{-1/4}\,ds$ over $s \in (0,X]$ gives $O(XZ_1^{-3/4}\log Z_1)$.

On $\abs I \le Z_1$, $\abs{X_E} > U_1$ the region is empty for $r = 0$ because $\abs{X_E} < 24\sqrt{Z_1} < U_1$. For $r \ne 0$, the condition $U_1 \ge 48(\sqrt{Z_1} + X^{1/6})$ rules out $X_E < -U_1$ and gives $g_E(X_E) \ge \frac12X_E^3$ on $X_E > U_1$; integrating $X_E^{-3/2}$ over $X_E > U_1$ and over $\Area(\Omega_\pm(X)) = O(X^{5/6})$ gives $O(X^{5/6}U_1^{-1/2})$.

**Theorem.** 
For squarefree $q$, the number $S^{(r)}(q)$ of $f \in \M_{1,\mathrm{main}}^{(r)}$ with $q \mid d(f)$ equals $q^{-2}\Vol_3(\M_{1,\mathrm{main}}^{(r)}) + O(3^{\omega(q)}U_1Y_{\max} + 2^{\omega(q)}U_1Z_1 + Z_1Y_{\max})$. Consequently the sieved count
\[
  M^{(r)}_{\mathrm{sieve}}(Q) := \sum_{q \le Q}\mu(q)S^{(r)}(q)
\]
satisfies
\begin{equation}
\begin{split}
  \tfrac12M^{(r)}_{\mathrm{sieve}}(Q) = c_{\mon,4}^{(r)}X^{3/4} &+ O\Bigl(\frac{X^{3/4}}{Q} + \frac{X\log Z_1}{Z_1^{3/4}} + \frac{\mathbf{1}_{r\ne0}X^{5/6}}{U_1^{1/2}}\Bigr)\\
  &+ O\bigl(Q(\log Q)^2U_1Y_{\max} + Q\,Z_1Y_{\max} + Q\log Q\,U_1Z_1\bigr).
\end{split}
\end{equation}

**Proof.** 
We integrate one variable at a time, so that the $q^2$ in each modulus is paid for by a full interval of the next variable.

*The variable $b_4$.* For fixed $(b_2,b_3)$ the real $b_4$ in the main body form at most $3$ intervals of total length $L_4$, and the $N_q \le 3^{\omega(q)}$ bad classes modulo $q^2$ give $q^{-2}N_qL_4 + O(3^{\omega(q)})$ integers. Summed over $(b_2,b_3)$ this costs $O(3^{\omega(q)}U_1Y_{\max})$.

*The variable $b_3$.* Write $L_4$ as an integral over $I$. For fixed $(b_2,I)$ the conditions confine $b_3$ to at most $4$ intervals. Grouping $b_3$ by class modulo $q^2$ and using $\sum_{b_3 \bmod q^2}N_q \le 2^{\omega(q)}q^2$ (Theorem~(thm:dedekind)) costs $O(2^{\omega(q)}U_1Z_1)$.

*The variable $b_2$.* In the coordinates $(Y_E, I)$, for each fixed pair the variable $X_E$ enters through the cubic $J = (X_E^3 - 432IX_E - Y_E^2)/1728$, so $b_2$ lies in at most $6$ intervals, and the average of $\sum_{b_3}N_q$ over $b_2 \bmod q^2$ is exactly $q^2$. This costs $O(Z_1Y_{\max})$. Summing against $\mu(q)$ and inserting Lemma~(lem:voltail) gives (eq:sieve).

## Sieve tail and multiple monogenizers

For a quartic field $L$ with discriminant $D := \Disc L$, let $\Lambda_L := \pi(\OL)$ with $\pi(x) := x - \frac14\Tr x$; it is a rank-$3$ lattice of covolume $\frac12\abs{D}^{1/2}$ for the trace form.

Write $Z_1 \asymp X^{1/3+\alpha}$, $U_1 \asymp X^{1/6+\beta}$, $\gamma := \max(\alpha/4, \beta/2)$ and $E_1 := \beta + \max(\frac32\beta, \frac34\alpha)$, so that $R_0 \asymp X^{1/12+\gamma}$ and $Y_{\max} \asymp X^{1/4+\max(3\beta/2,\,3\alpha/4)}$.

Single-modulus counting in $b_4$ costs $O(X^{5/12+E_1})$ per prime, hence an error $P_2X^{5/12+E_1}$ over the primes up to the cutoff $P_2$ of Theorem~(thm:sievetail), so it cannot reach primes above $P_2$. An irreducible $f$ with a prime $p > P_2$ dividing $d(f)$, however, comes from a field with $\abs{\Disc L} \le X/P_2^2$ and has a short generator $\pi(\theta) \in \Lambda_L$ of norm $\le 4R_0$; counting such generators lattice by lattice, with (I:Bha) for the number of fields, closes the large primes without the uniformity estimates of \cite{BSW}.

**Lemma.** 
For $R > 0$, the vectors $v \in \Lambda_L$ with $\Q(v) = L$ and $\norm v \le R$ number $\ll R^3\abs{D}^{-1/2} + R^2\abs{D}^{-1/6} + R\abs{D}^{-1/12}$.

**Proof.** 
Take a Hermite--Korkine--Zolotarev basis $b_1, b_2, b_3$ of $\Lambda_L$, so that $\norm{b_{k+1}^*} \ge \frac{\sqrt3}{2}\norm{b_k^*}$. If $b_1$ generates $L$, then AM--GM on the six root differences gives $\abs D \le (\frac23\norm{b_1}^2)^6$, so all $\norm{b_k^*} \gg \abs D^{1/12}$, and counting coefficient boxes gives the bound.

If $b_1$ lies in a quadratic subfield $K$, then $b_1^2 \in \Q$, the four numbers $1, 2b_1, 4b_2, 8b_1b_2$ lie in $\OL$ and form a $\Q$-basis, and Hadamard's inequality gives $\norm{b_1^*}\norm{b_2^*} \gg \abs D^{1/4}$ and $\norm{b_2^*}, \norm{b_3^*} \gg \abs D^{1/8}$; generators of $L$ have a nonzero $b_2$- or $b_3$-coordinate, and the count over those coordinates gives the bound.

**Theorem.** 
Assume $Z_1Y_{\max} \le X^{3/4}$, $Q \le X^{1/12}$ and $Q < P_2 \le X^{1/2}$. The number of $f \in \M_{1,\mathrm{main}}^{(r)}$ with $d(f) = 1$ differs from $M_{\mathrm{sieve}}^{(r)}(Q)$ by
\[
  \ll_\varepsilon X^\varepsilon\Bigl(\frac{X^{3/4}}{Q} + Q^2X^{5/12+E_1}\Bigr) + P_2X^{5/12+E_1} + \frac{R_0^3X^{1/2}}{P_2} + \frac{R_0^2X^{5/6}}{P_2^{5/3}} + \frac{R_0X^{11/12}}{P_2^{11/6}} + R_0^6.
\]

**Proof.** 
For a single modulus, counting $b_4$ in residue classes over the $O(X^{5/12+E_1})$ triples $(b_1,b_2,b_3)$ gives $S^{(r)}(q) \ll 3^{\omega(q)}(X^{3/4}q^{-2} + X^{5/12+E_1})$. Since $d(f)^2 \mid \Disc f$, $\tau(d(f)) \ll_\varepsilon X^\varepsilon$.

If the $Q$-smooth part of $d(f)$ exceeds $Q$, its least prefix product $q$ lies in $(Q, Q^2]$, which gives the first term. If $d(f)$ has a prime factor $p \in (Q, P_2]$, the single-modulus bound gives $X^{3/4}/Q + P_2X^{5/12+E_1}$. If $d(f)$ has a prime factor $p > P_2$ and $f$ is irreducible, then $\abs{\Disc L} \le X/P_2^2$ and $\pi(\theta)$ is a generator of norm $\le 4R_0$ in $\Lambda_L$; summing Lemma~(lem:HKZ) over fields with (I:Bha) gives the remaining terms, and reducibles cost $R_0^6$.

Two non-collinear short generators $\pi(\theta_1), \pi(\theta_2)$ of $\Lambda_L$ together with $\pi(\theta_1^2)$ cannot span a rank-$3$ sublattice once $\abs{\Disc L}$ is large, by Hadamard's inequality. They are therefore coplanar, and unimodularity of the resulting change of basis forces a rigid determinant identity.

**Theorem.** 
Let $X_0 := 448^2R_0^8$. If a monogenic $S_4$ or $A_4$ field $L$ with $\abs{\Disc L} > X_0$ has two distinct main-body $\iota$-orbits of monogenizers, then $\abs{Y_E} \in \{27, 216\}$ for both, and there are exactly two. Consequently $\sum_{[L]}\max(m_{\mathrm{main}}(L) - 1, 0) \ll X_0^{3/4} + Z_1Y_{\max} + U_1X^{1/3}$.

**Proof.** 
Let $v_i := \pi(\theta_i)$ and $w_i := \pi(\theta_i^2)$, so $\norm{v_i} \le 4R_0$ and, since $w_i = \pi(v_i^2) - \frac{b_1}{2}v_i$ with depressed roots of size $< 2R_0$, $\norm{w_i} \le 8R_0^2 + 6R_0 \le 14R_0^2$. If $\{v_1, v_2, w_i\}$ had rank $3$, Hadamard's inequality would give $\frac12\abs{\Disc L}^{1/2} \le 224R_0^4 = \frac12X_0^{1/2}$, a contradiction. Hence $\theta_2 = c_0 + c_1\theta_1 + c_2\theta_1^2$ with $c_2 \ne 0$ and $\theta_2^2 \in \operatorname{Span}_\Q(1, \theta_1, \theta_1^2)$; the vanishing $\theta_1^3$-coefficient gives $\theta_2 = c_2v_1^2 + \gamma_0$. In the basis $1, v_1, v_1^2, v_1^3$ the vectors $1, v_1^2, v_1^4, v_1^6$ have determinant $-(Y_E/216)^2$ by (eq:weier), so unimodularity forces $\abs{c_2}^3\abs{Y_E} = 216$; as $27 \mid Y_E$, $\abs{Y_E} \in \{27, 216\}$ and $c_2$ is determined.

All three families occur, for example $b_1 = 0$, $b_3 = 1$; $b_1 = 2$, $b_3 = b_2$; and $b_1 = 1$, $b_2 = 2b_3$ \textup{(}such as $t^4 + t^3 - 1$, $\Disc = -283$\textup{)}. Fields with $\abs{\Disc L} \le X_0$ are bounded by the main-body lattice count of Theorem~(thm:fubini) at $q = 1$ with $X_0$ in place of $X$: volume $\le 8V_4^{(r)}X_0^{3/4}$ and error $\ll U_1Y_{\max} + U_1Z_1 + Z_1Y_{\max} \ll Z_1Y_{\max}$. For larger fields, $\abs{Y_E}$ fixes $b_3$ up to $4$ values per $(b_1,b_2)$, giving $O(U_1)$ triples, and $\Disc f$ is a cubic in $b_4$ with leading coefficient $256$, so $\abs{\Disc f} \le X$ leaves $O(X^{1/3})$ values of $b_4$ per triple; this gives $O(U_1X^{1/3})$ polynomials.

## The non-cuspidal tails and the totally complex case

Below $Z_2$ we count directly in $b_4$ on $\abs{X_E} \le 36\sqrt I$, where the critical zone $\abs{X_E}/\sqrt I \in (11,13)$ stays away from the inflection locus $X_E^2 = 192I$.

**Theorem.** 
For $100X^{1/3} \le Z_1 \le Z_2$,
\begin{equation}
\begin{split}
  &\#\{f \in \M_1 : 0 < \abs{\Disc f} \le X,\ Z_1 < I \le Z_2,\ \abs{X_E} \le 36\sqrt I\}\\
  &\qquad\ll XZ_1^{-3/4}\log Z_2 + Z_2^{5/4} + X^{1/2}\log Z_2,
\end{split}
\end{equation}
and for $0 < \eta < \frac1{12}$ and $Z_2 \ge X^{1/2+2\eta}$, $\#\{f \in \M_1^{\max}(X) : I > Z_2\} = O_\eta(X^{3/4-\eta})$.

**Proof.** 
On a shell $M < I \le 2M$ there are $O(M^{1/2})$ values of $b_2$ and $O(M^{3/4})$ of $b_3$. Fix $(b_1,b_2,b_3)$, put $u := -X_E/12$ and $W := Y_E^2$, and regard $P(I) := 4I^3 - J^2$ as a function of $I$ ($dI = 12\,db_4$):
\[
  P(I) = (I - u^2)^2(4I - u^2) + \frac{W}{864}u(3I - u^2) - \frac{W^2}{1728^2}, \qquad P''(I) = 24I - \frac{X_E^2}{8}.
\]
On $\abs{P} \le 27X$ we have $J = 2\sigma I^{3/2} + \delta_J$ with $\sigma := \sgn J$ and $\abs{\delta_J} \le 14XM^{-3/2}$, hence
\[
  P'(I) = I^{3/2}\bigl(12\sqrt I + \sigma X_E\bigr) + \tfrac12X_E\delta_J.
\]

Where $\abs{12\sqrt I + \sigma X_E} \ge \sqrt I$, we have $\abs{P'} \ge \frac12M^2$, so the measure is $\ll XM^{-2}$, summing to $XM^{-3/4}$. Otherwise $\abs{X_E}/\sqrt I \in (11, 13)$, which is separated from the inflection point $X_E^2 = 192I$ of $P$, so $P'' > 2M$ there.

In that critical zone, if $u > 0$, positivity of $J$ gives $27X > \frac{W}{1728}u(3I - u^2)$ and so $\abs{Y_E} \ll X^{1/2}M^{-3/4}$. If $u = -v < 0$, the minimum of $P$ on $[v^2/2,\infty)$ is $\le -v^3W/432$, so $(P')^2 \ge 4M(P + v^3W/432)$; either $\abs{Y_E} \ll X^{1/2}M^{-3/4}$ or $\abs{P'} \gg M^{5/4}\abs{Y_E}$, and summing over $Y_E \ne 0$ gives $XM^{-3/4}\log M$.

For the second bound, Theorem~(thm:fibre) reduces to counting $(I,J)$, which Corollary~(cor:cusp) and slicing in $J$ bound by $O(XZ_2^{-1/2} + X^{2/3+\varepsilon})$.

**Proof (Proof of Theorem~(thm:B) for $r = 0$).** 
By Theorem~(thm:volumes), $r = 0$ forces $\abs{X_E} < 24\sqrt I$ globally, so the $b_2$-cusp is empty. Take
\[
\begin{gathered}
  \alpha = \tfrac1{21}, \quad \beta = \tfrac1{42}, \quad \eta = \tfrac1{28}, \quad Z_1 = 100X^{1/3+\alpha}, \quad U_1 = 600X^{1/6+\beta},\\
  Q = X^{1/24}, \quad P_2 = X^{23/112},
\end{gathered}
\]
and $Z_2 = \max(Z_1, X^{4/7})$. These come from the balance $XZ_2^{-1/2} = Z_2^{5/4} = XZ_1^{-3/4} = X^{5/7}$, which fixes $\eta = \frac1{28}$ and $\alpha = \frac1{21}$; $\beta = \alpha/2$ suffices because for $r = 0$ there is no cusp term $X^{5/6}U_1^{-1/2}$. The cutoff $Q = X^{1/24}$ balances $X^{3/4}/Q = QZ_1Y_{\max} = X^{17/24}$, and $P_2 = X^{23/112}$ balances $P_2X^{5/12+E_1} = R_0^2X^{5/6}P_2^{-5/3} = X^{229/336} \le X^{77/112}$. Then $\gamma = \frac1{84}$, $E_1 = \frac5{84}$, $Y_{\max} \asymp X^{2/7}$ and $Z_1Y_{\max} \asymp X^{2/3} \le X^{3/4}$.

Each $f \in \M_1^{\max,(0)}(X)$ has $I \le Z_1$ (main body), or $Z_1 < I \le Z_2$ (bounded by $O(X^{5/7}\log X)$ in (eq:noncusp)), or $I > Z_2$ ($O(X^{5/7})$). In the main body, reducibles are $O(X^{4/7})$, Theorem~(thm:sievetail) costs $O(X^{17/24+1/1000} + X^{77/112})$, (eq:sieve) gives $c_{\mon,4}^{(0)}X^{3/4} + O(X^{5/7}\log X)$ (its term $QZ_1Y_{\max} = X^{17/24}$ is smaller), and Theorem~(thm:hadamard) costs $O(X^{2/3})$. Inserting into (eq:orbit-mon) gives (eq:thmB) for $r = 0$.

## The \texorpdfstring{$b_2$
{b2}-cusp and the proof of Theorem~(thm:B) for \texorpdfstring{$r = 2, 4$}{r = 2, 4}}

Throughout this section we fix
\[
  \alpha := \tfrac{11}{351}, \quad \beta := \tfrac32\alpha, \quad \eta := \tfrac1{140}, \quad Z_1 := 100X^{1/3+\alpha}, \quad U_1 := 600X^{1/6+\beta}, \quad U_0 := 36\sqrt{Z_1},
\]
and $Z_2 := \max(Z_1, X^{1/2+2\eta})$. Balancing the truncation terms $XZ_1^{-3/4} = X^{5/6}U_1^{-1/2}$ of (eq:sieve) forces $\beta = \frac32\alpha$; balancing them against the two sieve-tail terms $P_2X^{5/12+E_1}$ and $R_0^2X^{5/6}P_2^{-5/3}$ of Theorem~(thm:sievetail) pins $\alpha = \frac{11}{351}$ and $P_2 = X^{5/26}$ at $X^{85/117}$; and $XZ_2^{-1/2} = X^{3/4-\eta}$ equals the Regime A2 base count $X^{17/24+29\eta/6}$ derived in the proof of Theorem~(thm:cuspclose) exactly at $\eta = \frac1{140}$.

The *$b_2$-cusp* $\cB_{\mathrm{cusp}}(X)$ is the set of $f \in \M_1$ with $0 < \abs{\Disc f} \le X$ and either $\abs I \le Z_1$, $\abs{X_E} > U_1$, or $Z_1 < I \le Z_2$, $\abs{X_E} > 36\sqrt I$. On it $X_E > \max(U_0, 36\sqrt{\abs I}) > 0$. Any constant above the bound $24$ of Theorem~(thm:volumes) would make the $r = 0$ cusp empty; the choice $36$ also forces $X_E > 0$ on the cusp, since $X_E = -T < -36\sqrt{\abs I}$ would give $0 \le Y_E^2 \le -\frac{16}{27}T^3 + 1728\sqrt{27X}$, hence $T < 25X^{1/6} < U_0$. Together with the main body, (eq:noncusp) and the high range, it covers $\M_1^{\max,(r)}(X)$ (Figure~(fig:regions)).

Small $X_E$ with $\abs{I} \le 3X^{1/3}$ is handled by a direct count. On $U \le X_E < 2U$, $b_2$ has $O(U)$ values; then $Y_E^2 \ge \frac13X_E^3$ pins $\abs{Y_E}$ to within $O(X^{1/3}U^{-1/2} + X^{1/2}U^{-3/2})$ of $X_E^{3/2}$; then $J$ moves in steps of $3X_E$ inside $[-12X^{1/2}, 12X^{1/2}]$, an interval valid because $\abs I \le 3X^{1/3}$. Hence
\begin{equation}
\begin{split}
  &\#\{f \in \cB_{\mathrm{cusp}} : \abs I \le 3X^{1/3},\ U \le X_E < 2U\}\\
  &\qquad\ll U\Bigl(\frac{X^{1/3}}{U^{1/2}} + \frac{X^{1/2}}{U^{3/2}} + 1\Bigr)\Bigl(\frac{X^{1/2}}{U} + 1\Bigr),
\end{split}
\end{equation}
which sums over $U_1/2 \le U \le X^{3/4-\eta}$ to $O(X^{3/4-\beta/2} + X^{3/4-\eta})$.

### Second differences along an exact curve

Once $I > 3X^{1/3}$, the term $432IX_E$ widens the range of $b_3$ to length $\asymp MU^{-1/2}$, and a direct count no longer suffices. Instead, the points lie close to the discriminant-zero curve, along which we count by second differences.

**Lemma.** 
Let $\Phi \in C^2[a,b]$, $\ell := b - a$, with $0 < \lambda_2 \le \abs{\Phi''} \le C\lambda_2$, and $\kappa \ge 0$. Then
\begin{multline*}
  \#\{(n,k) \in \Z^2 : n \in [a,b],\ \abs{k - \Phi(n)} \le \kappa\}\\
  \ll_C \ell\lambda_2^{1/3} + \ell\kappa^{1/2}\lambda_2^{-1/6} + \ell\kappa + \kappa^{1/2}\lambda_2^{-1/2} + \kappa + 1.
\end{multline*}

**Proof.** 
For $\kappa < \frac12$ list the hit abscissae $n_1 < \dots < n_N$ and put $r := \lfloor2\sqrt{\kappa/\lambda_2}\rfloor + 1$. The second divided difference over $n_i, n_{i+r}, n_{i+2r}$ equals $\frac12\Phi''(\xi)$ up to $O(\kappa/r^2)$ and is a rational with denominator $h_1h_2(h_1 + h_2)$; as $2\kappa/r^2 < \frac12\abs{\Phi''}$ its numerator is nonzero, so $n_{i+2r} - n_i > (4/(C\lambda_2))^{1/3}$ and $N \le 2r(\ell(C\lambda_2/4)^{1/3} + 1)$.

Work on a shell $I \in [M, 2M)$ with $M \ge 3X^{1/3}$ and $U \le X_E < 2U$, with a fixed sign $\sigma = \sgn J$. Write $k := 4b_4 - b_1b_3$, so $I = 3k + b_2^2$, and define $I_0(b_3)$ by
\[
  Y_E^2 = (X_E - 2w)(X_E + w)^2, \qquad w = 12\sigma\sqrt{I_0},
\]
i.e.\ the curve $J = 2\sigma I^{3/2}$ on which $\Disc f = 0$. Differentiating $\abs{Y_E} = (X_E + w)\sqrt{X_E - 2w}$ twice in $Y_E$ gives the exact identity
\begin{equation}
  \Phi(b_3) := \frac{I_0(b_3) - b_2^2}{3}, \qquad \Phi''(b_3) = -\frac{2\sigma}{\sqrt{I_0(b_3)}},
\end{equation}
so this curve has no inflection, and $\abs{k - \Phi(b_3)} < 28XM^{-3/2}U^{-1} =: \kappa$ on an interval of length $\ell \ll MU^{-1/2}$ with $\lambda_2 \asymp M^{-1/2}$. The leading term $U\ell\lambda_2^{1/3} \asymp U^{1/2}M^{5/6}$ is at most $X^{3/4-\eta}$ exactly when $X_E \le X^{3/2-2\eta}M^{-5/3}$. Lemma~(lem:FT) and summation over $b_2$ therefore bound the cusp points with $3X^{1/3} < I \le Z_2$ and $X_E \le \min(X^{3/4-\eta}, X^{3/2-2\eta}M^{-5/3})$ by $O(X^{3/4-1/140}(\log X)^2)$; the term $U\ell\kappa \asymp XM^{-1/2}U^{-1/2}$ is $\ll X^{3/4-\beta/2}$ and $\beta/2 = \frac{11}{468} >~\frac1{140}$.

### Reduction and the skewed shear

Large $X_E$ means that the quartic form $\widetilde F(x,y) = y^4f(x/y)$ is far from reduced. We reduce it to a form $F$ whose coefficients obey the skewed Gauss profile $\abs{a_i} \le C_0H_0s^{2i-4}$, with $s \ge 3^{1/4}/\sqrt2$, and track the image $(x_1,x_2)$ of the point $(1,0)$. For $G = \sum c_kx^{4-k}y^k$ write $\norm{G}_\infty := \max_k\abs{c_k}$.

**Lemma.** 

- Every nonzero $G = c_G\prod_{j=1}^4(\gamma_jx - \delta_jy)$ with $\abs{\gamma_j}^2 + \abs{\delta_j}^2 = 1$ satisfies
\[
  \tfrac14\norm{G}_\infty \le \abs{c_G} \le 4\sqrt5\,\norm{G}_\infty.
\]

- Let $s \ge 3^{1/4}/\sqrt2$, let $(x_1,x_2)$ be primitive with $U_\sk := \max(s^{-1}\abs{x_1}, s\abs{x_2}) > 0$, and let $F, F_0 \in V_\Z$ have $\abs{a_i} \le C_0H_0s^{2i-4}$ and $F(x_1,x_2) = F_0(x_1,x_2) = 1$. Then
\[
  F - F_0 = (x_2x - x_1y)\sum_{j=0}^3q_jx^{3-j}y^j, \qquad q_j \in \Z, \qquad \abs{q_j} \le \frac{8C_0H_0}{U_\sk}s^{2j-3}.
\]
In particular $U_\sk > 12C_0H_0$ forces $q_0 = q_1 = 0$, and for $s = 1$ and $C_0H_0 = B$, $U_\sk > 8B$ forces $F = F_0$.

**Proof.** 
Part (a) is the comparison between coefficient height and Mahler measure. For (b), rescale $(x,y) = (sX_1, s^{-1}X_2)$ and solve for the $\tilde q_j$ from whichever end of the coefficient vector is controlled by the larger of $\abs{u_1}, \abs{u_2}$. The constant $12$ rather than $8$ appears because $s \ge 3^{1/4}/\sqrt2 \approx 0.93$ has $s^{-3} < \frac32$, so $U_\sk > 12C_0H_0$ gives $\abs{q_0}, \abs{q_1} < 1$.

**Proposition.** 
Let $C_0 := 38$, $C_2 := 408C_0^2$, and let $f \in \M_1$ be irreducible with $H_0 := \max(\abs I^{1/2}, \abs{J/2}^{1/3})$. There are $\gamma \in \GL_2(\Z)$, a form $F = \sum a_ix^{4-i}y^i$ with $\widetilde F = F \circ \gamma$, and $s \in [3^{1/4}/\sqrt2, (C_0H_0)^{1/4}]$ with $\abs{a_i} \le C_0H_0s^{2i-4}$. With $(x_1,x_2)^T := \gamma(1,0)^T$,
\[
  F(x_1,x_2) = 1, \qquad X_E(f) \le C_2H_0^2U_\sk^4,
\]
and $(F,(x_1,x_2))$ determines $\{f, \iota f\}$. Moreover, for every $\varepsilon_1 > 0$, $U_\sk \ll_{\varepsilon_1} H_0\abs{\Disc F}^{1/4+\varepsilon_1}$ and $\max_{i \ne j}\abs{\alpha_i - \alpha_j} \ll_{\varepsilon_1} \abs{\Disc F}^{1+2\varepsilon_1}$ for the roots $\alpha_i$ of $f$.

**Proof.** 
Reduction (I:BS) writes $\widetilde F = g\cdot f_0$ with $f_0 \in L^{(i)}$ and $g \in \GL_2(\R)$, and $\gamma_1g = n(u)\alpha(s)k\lambda$ with $\gamma_1 \in \GL_2(\Z)$, $\lambda^4 = H_0$, where $s$ is the Gauss parameter called $t$ in (I:BS). Put $F := \gamma_1\cdot\widetilde F$; the bound $\sum\abs{c_j(f_0)} < 1.95$ gives $\abs{a_i} \le C_0H_0s^{2i-4}$ with $C_0 = 38$. Since $X_E$ is the Hessian of $\widetilde F$ at $(1,0)$, it is the Hessian of $F$ at $(x_1,x_2)$, and the coefficient bounds give $X_E \le 408(C_0H_0)^2U_\sk^4$.

Factor $F(sX_1, s^{-1}X_2) = c_\sk\prod_j\widetilde L_j$ with unit linear forms, and put $\tilde d_{ij} := \abs{\det(\widetilde L_i, \widetilde L_j)}$ and $\tilde r_j := \abs{\widetilde L_j(s^{-1}x_1, sx_2)}$, ordered increasingly; then $\abs{\alpha_i - \alpha_j} = \tilde d_{ij}/(\tilde r_i\tilde r_j)$. Apply (I:line) with $n = 4$ and $s_0 := \max(4, \lceil1/(2\varepsilon_1)\rceil)$.

Its archimedean part equals $\log\max_{i\ne j}\abs{\alpha_i - \alpha_j}$, because the embeddings permute the roots. At a finite place, $\prod_{i \ne j}\abs{\alpha_i - \alpha_j}_v = \abs{\Disc f}_v$ bounds the contribution of $p$ below by $-\frac{e_p}{12}\log p$, where $e_p := v_p(\Disc F)$.

For $e_p \ge 2$ we have $1 + \frac{1}{s_0+1} + \frac{e_p}{12} < (1 + \frac{1}{s_0+1})e_p$, and $(1 + \frac{1}{s_0+1})e_p\log p \le (1+2\varepsilon_1)e_p\log p$. At odd primes with $e_p = 1$ the finite places contribute nothing, since otherwise all root differences would be divisible by a prime above $p$, forcing $p^3 \mid \Disc F$. The prime $2$ with $e_2 = 1$ costs at most $\frac1{12}\log 2$, which is absorbed into the constant. Hence
\[
  \max_{i \ne j}\abs{\alpha_i - \alpha_j} \le C_*(\varepsilon_1)\abs{\Disc F}^{1+2\varepsilon_1}.
\]

Cramer's rule gives $\tilde r_j \ge \frac12\tilde d_{1j}U_\sk$ for $j \ge 2$, whence
\[
  \max_{i \ne j}\abs{\alpha_i - \alpha_j} \ge \frac{\tilde d_{12}}{\tilde r_1\tilde r_2} = \abs{c_\sk}\tilde d_{12}\tilde r_3\tilde r_4 \ge \frac{\abs{c_\sk}U_\sk^2}{4}\tilde d_{12}\tilde d_{13}\tilde d_{14} \ge \frac{\abs{\Disc F}^{1/2}U_\sk^2}{4\abs{c_\sk}^2},
\]
using $\prod_j\tilde r_j = \abs{c_\sk}^{-1}$, $\abs{\Disc F}^{1/2} = \abs{c_\sk}^3\prod_{i<j}\tilde d_{ij}$ and $\tilde d_{ij} \le 1$,
and Lemma~(lem:gauss)(a) gives the bound on $U_\sk$.

**Theorem.** 
Let $Z_2$, $\eta$ be as in Section~(sec:cusp) and $U_\sk$, $C_0$, $H_0$ as in Proposition~(prop:reduce). For $\varepsilon > 0$, the irreducible $f \in \M_1$ with $0 < \abs{\Disc f} \le X$, $\abs I \le Z_2$ and $U_\sk > 12C_0H_0$ number $O_\varepsilon(X^{5/8+\eta/2+\varepsilon})$.

**Proof.** 
Work on a dyadic shell $H_0^2 \in [M,2M)$, $\abs{\Disc F} \in [\Delta_0, 2\Delta_0)$, $s \in [s_0, 2s_0)$, $U_\sk \in [W, 2W)$; there are $O((\log X)^4)$ shells, and $W \ll M^{1/2}\Delta_0^{1/4+\varepsilon_1}$ with $\varepsilon_1 := \varepsilon/4$. Put $S_0 := \max(2s_0, 2)$. By Lemma~(lem:gauss)(b), $q_0 = q_1 = 0$, so $(x_1,x_2)$ determines $(a_0,a_1)$, with $a_0 \ne 0$ and $x_2 \mid a_0x_1^4 - 1$; each $(x_1,x_2)$ still carries $\ll 1 + M^{1/2}s_0^3/W + Ms_0^4/W^2$ pairs $(q_2,q_3)$.

The case $a_0x_1^4 = 1$ has $\abs{x_1} = 1$ and contributes $O(W/s_0)$. Otherwise $1 \le \abs{a_0} \ll M^{1/2}s_0^{-4}$ and $\abs{x_1} \ll s_0W$, and the divisor bound gives $\ll_\varepsilon X^{\varepsilon/2}M^{1/2}Ws_0^{-3}$ pairs $(x_1,x_2)$. Since $W \gg M^{1/2}$ and $s_0 \ll M^{1/8}$, the $(q_2,q_3)$-multiplicity adds at most $X^{\varepsilon/2}M^{9/8}$, so the number $N_{\mathrm{shell}}$ of such $f$ in one shell satisfies
\begin{equation}
  N_{\mathrm{shell}} \ll_\varepsilon X^{\varepsilon/2}\bigl(M^{1/2}Ws_0^{-3} + M^{9/8}\bigr).
\end{equation}

This is too weak when $W$ is large, and we improve it by a change of basis adapted to the root closest to $(x_1,x_2)$. Since $\abs{I(F_\sk)} \le 16\norm{F_\sk}_\infty^2$ and $\abs{J(F_\sk)} \le 137\norm{F_\sk}_\infty^3$ for $F_\sk(X_1,X_2) := F(sX_1, s^{-1}X_2)$, we have $\norm{F_\sk}_\infty \ge H_0/5$, so Lemma~(lem:gauss)(a) gives
\[
  \tfrac1{20}M^{1/2} \le \abs{c_\sk} \le 4\sqrt{10}\,C_0M^{1/2}.
\]
The chain of inequalities in the proof of Proposition~(prop:reduce), with upper bound $K := C_*(2\Delta_0)^{1+2\varepsilon_1}$, then gives the first bound below; the second follows from $\tilde r_1 \le 8\abs{c_\sk}^2/(\abs{\Disc F}^{1/2}U_\sk^3)$, which uses $\prod_j\tilde r_j = \abs{c_\sk}^{-1}$ and $\tilde r_j \ge \frac12\tilde d_{1j}U_\sk$, together with $U_\sk > 12C_0H_0$:
\begin{equation}
  \tilde d_{12}\tilde d_{13}\tilde d_{14} \le \frac{80K}{M^{1/2}W^2} =: \tilde D, \qquad \tilde r_1 < \frac{4.5}{U_\sk}.
\end{equation}
Put $B_{\mathrm{sh}} := 3726\cdot4\sqrt{10}\,C_0M^{1/2}$, $C_u := 3\cdot10^7$ and $Q_* := \min(W/(C_uM^{1/2}), \tilde D^{-1/2})$. The first constraint keeps the new coordinate $u_1$ below larger than $8B_{\mathrm{sh}}$, so that Lemma~(lem:gauss)(b) still gives uniqueness; the second keeps $\tilde d_{12}\tilde d_{13}\tilde d_{14}\norm{w_1}^2 \le 2$, so that the new leading coefficient shrinks by $Q_*^{-2}$. If $Q_* < 3S_0$, then $W \ll M^{1/2}s_0 + M^{-1/4}\Delta_0^{1/2+\varepsilon_1}s_0$ and (eq:firstcount) gives $N_{\mathrm{shell}} \ll_\varepsilon X^\varepsilon(M^{1/4}\Delta_0^{1/2} + M^{9/8})$.

Assume now $Q_* \ge 3S_0$. The lattice $\Lambda_\sk := \{(s^{-1}p, sq)^T : (p,q) \in \Z^2\}$ is unimodular and contains $v_\sk := (s^{-1}x_1, sx_2)^T$, with $U_\sk \le \norm{v_\sk} \le \sqrt2U_\sk$. The rectangle
\[
  \mathcal{K} := \bigl\{w \in \R^2 : \abs{\langle w, v_\sk\rangle} \le Q_*\norm{v_\sk},\ \abs{\det(w, v_\sk)} \le Q_*^{-1}\norm{v_\sk}\bigr\}
\]
has half-length $Q_*$ parallel to $v_\sk$ and half-width $Q_*^{-1}$ perpendicular to it, so its area is $4$. Minkowski's theorem gives a nonzero lattice vector in $\mathcal{K}$; dividing by the gcd, we get a primitive $w_1 = (s^{-1}p, sq)^T$ with
\[
  R := \norm{w_1} \le \sqrt2\,Q_*, \qquad 1 \le \abs{u_2} := \abs{px_2 - qx_1} = \abs{\det(w_1, v_\sk)} \le \frac{\sqrt2\,U_\sk}{Q_*};
\]
here $u_2 \ne 0$ because $\norm{v_\sk} \ge U_\sk > \sqrt2Q_*$. Writing $\tilde A_j := \widetilde L_j(w_1)$, the identity $\tilde A_jv_\sk - \widetilde L_j(v_\sk)w_1 = u_2(\tilde\delta_j, \tilde\gamma_j)^T$ and (eq:pin) give
\[
  \abs{\tilde A_1} \le \frac{1}{Q_*} + \frac{4.5\sqrt2\,Q_*}{U_\sk^2} \le \frac{2}{Q_*}, \qquad \abs{\tilde A_j} \le \frac{2}{Q_*} + \tilde d_{1j}R \quad (j \ge 2),
\]
and $\tilde d_{12}\tilde d_{13}\tilde d_{14} \le \tilde D \le Q_*^{-2}$.

If $R < 3^{1/4}/\sqrt2$, then $q = 0$, $p = \pm1$, $R = s^{-1}$, and since $Q_* \ge 3S_0 \ge 3s$,
\[
  1 \le \abs{a_0} = \abs{c_\sk}\prod_{j=1}^4\abs{\tilde A_j} \le \frac{23\abs{c_\sk}}{s^2Q_*^2} \ll \frac{M^{1/2}}{s_0^2Q_*^2};
\]
repeating the divisor count gives $\ll_\varepsilon X^{\varepsilon/2}(M^{1/2}W/Q_* + W + M^{9/8})$.

If $R \ge 3^{1/4}/\sqrt2$, put $e_2 := w_1^\perp/R$ and $\alpha := \langle v_\sk, w_1\rangle/R^2$. Complete $(p,q)$ to a matrix
\[
  \tau = \begin{pmatrix} p & r \\ q & s' \end{pmatrix} \in \SL_2(\Z), \qquad w_2 := (s^{-1}r, ss')^T = \theta w_1 + R^{-1}e_2.
\]
Changing the second column by a multiple of the first shifts $\theta$ by an integer, so we may take $\abs\theta \le 1$ with the sign condition $(-\theta u_2)\alpha \ge 0$. Then $(u_1,u_2)^T := \tau^{-1}(x_1,x_2)^T$ has $u_1 = \alpha - \theta u_2$, and the sign condition prevents cancellation:
\[
  \frac{\sqrt3}{2}\frac{U_\sk}{R} \le \abs\alpha \le \abs{u_1} \le \frac{4U_\sk}{R}.
\]
The form $G := F \circ \tau = \sum_k c_ku^{4-k}v^k = c_\sk\prod_j(\tilde A_ju + \tilde B_jv)$ has $\abs{\tilde B_j} \le \abs{\tilde A_j} + R^{-1}$, so $\abs\theta \le 1$ gives $\norm{G}_\infty \le 3726\abs{c_\sk} \le B_{\mathrm{sh}}$, and $(\tilde d_{12}\tilde d_{13}\tilde d_{14})R^2 \le 2$ gives the leading coefficient bound $\abs{c_0} \le 27\abs{c_\sk}R^2Q_*^{-2} \ll M^{1/2}R^2Q_*^{-2}$.

Since $\abs{u_1} \ge \frac{\sqrt3}{2\sqrt2}\frac{W}{Q_*} > 8B_{\mathrm{sh}}$, Lemma~(lem:gauss)(b) with $s = 1$ shows that $(u_1,u_2)$ determines $G$, and with Proposition~(prop:reduce) at most two polynomials $\{f, \iota f\}$. If $c_0 = 0$ then $u_2 = \pm1$, giving $O(W/R)$ choices; otherwise $u_2 \mid c_0u_1^4 - 1 \ne 0$. Summing $X^{\varepsilon/2}(W/R)(M^{1/2}R^2Q_*^{-2} + 1)$ over dyadic $R \in [0.93, \sqrt2Q_*]$ gives $\ll_\varepsilon X^{\varepsilon/2}(M^{1/2}W/Q_* + W)$.

Finally, substituting the value of $Q_*$ and $W \ll_\varepsilon M^{1/2}\Delta_0^{1/4+\varepsilon_1}$ and summing over all shells with $M < 2Z_2$ and $\Delta_0 \le X$ gives
\[
  \ll_\varepsilon X^\varepsilon\bigl(Z_2^{1/4}X^{1/2} + Z_2^{9/8} + Z_2^{1/2}X^{1/4}\bigr) \ll X^{5/8+\eta/2+\varepsilon}. \qedhere
\]

**Theorem.** 
The irreducible $f \in \cB_{\mathrm{cusp}}(X)$ number $O(X^{3/4-1/140}(\log X)^3)$.

**Proof.** 
After removing (eq:direct), the range of (eq:noinflection) and Theorem~(thm:shear), the remaining $f$ have $U_\sk \le 12C_0H_0$ and $X_E > \min(X^{3/4-\eta}, X^{3/2-2\eta}M^{-5/3})$, so $X_E \le C_2H_0^2U_\sk^4$ forces $U_\sk \gg X^{1/24-11\eta/6} > 2$. On a shell $H_0^2 \in [M,2M)$, $s \in [s_0,2s_0)$, $U_\sk \in [W,2W)$ there are $\ll W^2$ points $(x_1,x_2)$, and Lemma~(lem:gauss)(b) bounds the forms through each by $\prod_j(16C_0H_0s_0^{2j-3}/W + 1)$; since $W \ge 1$ and $\prod_js_0^{2j-3} = 1$, the shell contributes
\begin{equation}
  \ll W^2\prod_{j=0}^3\Bigl(\frac{16C_0H_0s_0^{2j-3}}{W} + 1\Bigr) \ll H_0^4.
\end{equation}

*Regime A1.* For $M \le X^{3/8-\eta}$, (eq:A1) is $\ll M^2 \le X^{3/4-2\eta}$ per shell. Above this the box count no longer suffices, and we must use the condition $\abs{\Disc} \le X$.

*Regime A2.* For $M \in [X^{3/8-\eta}, 3X^{1/2+2\eta}]$ we have $I \in [M/2, 2M)$ and, from the first paragraph, $W \gg \min(X^{3/16-\eta/4}M^{-1/4}, X^{3/8-\eta/2}M^{-2/3}) \ge X^{1/24-11\eta/6}$; also $\sum\abs{x_2}^{-a} \ll Ws_0(\log X)^{\mathbf{1}_{a=1}}$ for $a \ge 1$, summed over the admissible $x_2$. Freeze $(x_1,x_2,q_0,q_1,q_2)$. With $M \le 3X^{1/2+2\eta}$ their number is
\[
  \ll \frac{M^{3/2}}{Ws_0^3} + M^{9/8} \ll X^{17/24+29\eta/6} + X^{11/16+15\eta/4},
\]
which equals $X^{3/4-1/140}$ at $\eta = \frac1{140}$; this also absorbs the $O(1)$ endpoint values of $q_3$ per $5$-tuple.

Now vary $t = q_3$ over $\mathcal{I} := \{t : I(t) \in [M/2, 2M]\}$. Then $I$ is linear in $t$ with slope $-\nu$, $\nu := 12a_0x_1 + 3a_1x_2$, and $\partial_t^2J = -54a_0x_2^2$. We must count $t$ with $\abs{g_\sigma(t)} \le \varepsilon_0 := 27X/(\sqrt2M^{3/2})$ for $g_\sigma := J - 2\sigma I^{3/2}$, where
\[
  g_\sigma'' = -54a_0x_2^2 - \frac{3\sigma\nu^2}{2I^{1/2}}, \qquad g_\sigma''' = -\frac{3\sigma\nu^3}{4I^{3/2}}.
\]
The two terms of $g_\sigma''$ can cancel only in the *inflection zone*
\[
  \sigma a_0 < 0 \qquad\text{and}\qquad \frac{3\nu^2}{2(M/2)^{1/2}} \in \bigl[27\abs{a_0}x_2^2,\ 216\abs{a_0}x_2^2\bigr].
\]
Outside it, $\abs{g_\sigma''} \gg \abs{a_0}x_2^2$ and the measure is $\ll X^{1/2}\abs{a_0}^{-1/2}\abs{x_2}^{-1}M^{-3/4}$. Using $\sum_{q_0}\abs{a_0}^{-1/2} \ll 1 + M^{1/4}\abs{x_2}^{-1/2}W^{-1/2}s_0^{-3/2}$ and the sums over $x_2$ above, this totals $O(X^{11/16+15\eta/4}\log X)$.

Inside the zone, $\abs{\nu} \asymp \abs{a_0}^{1/2}\abs{x_2}M^{1/4}$, so
\[
  \#\{q_1\} \ll \min\Bigl(\frac{M^{1/2}}{Ws_0},\ \frac{\abs{a_0}^{1/2}M^{1/4}}{\abs{x_2}}\Bigr) + 1.
\]
The inflection point $t_*$ has $I(t_*) \in [M/8, 8M]$, and on $\{t : I(t) \in [M/8, 8M]\}$ we have $c_1\Lambda_3 \le \abs{g_\sigma'''} \le c_2\Lambda_3$ with $\Lambda_3 := \abs{a_0}^{3/2}\abs{x_2}^3M^{-3/4}$. Put $V_{\mathrm{crit}} := \varepsilon_0^{2/3}\Lambda_3^{1/3}$. If $\abs{g_\sigma'(t_*)} \in [V, 2V)$ with $V \ge V_{\mathrm{crit}}$, put $\Delta_* := \frac12\sqrt{2V/(c_2\Lambda_3)}$. Then $\abs{g_\sigma'} \ge \frac34V$ for $\abs{t - t_*} \le \Delta_*$, and $\abs{g_\sigma''} \ge c_1\Lambda_3\Delta_* \asymp \Lambda_3^{1/2}V^{1/2}$ beyond, so the set $\{t : \abs{g_\sigma(t)} \le \varepsilon_0\}$ consists of at most $3$ intervals and
\[
  \meas\{t : \abs{g_\sigma(t)} \le \varepsilon_0\} \ll \varepsilon_0^{1/2}\Lambda_3^{-1/4}V^{-1/4}.
\]
If $\abs{g_\sigma'(t_*)} < V_{\mathrm{crit}}$, the bound $\abs{g_\sigma'''} \asymp \Lambda_3$ alone gives measure $\ll (\varepsilon_0/\Lambda_3)^{1/3} = \varepsilon_0^{1/2}\Lambda_3^{-1/4}V_{\mathrm{crit}}^{-1/4}$, the same bound at $V = V_{\mathrm{crit}}$. Once $V \gg \varepsilon_0^2/\Lambda_3$ the measure is below the $O(1)$ endpoint count already absorbed, so $V$ ranges over $O(\log X)$ dyadic values.

Since $g_\sigma'(t_*)$ is quadratic in $q_2$ with leading coefficient $-54a_0x_2^4/\nu$,
\[
  \#\{q_2 : \abs{g_\sigma'(t_*)} < 2V\} \ll \Bigl(\frac{M^{1/2}s_0}{W}\Bigr)^{1/2}V^{1/4}\Bigl\lvert\frac{\nu}{a_0x_2^4}\Bigr\rvert^{1/4} + 1.
\]
Multiplying by the measure, the factors $V^{\pm1/4}$ cancel in the first term, and the $+1$ term is largest at $V = V_{\mathrm{crit}}$. Summing over $(x_1,x_2,q_0,q_1)$, each dyadic value of $V$ contributes
\[
  O\bigl(X^{17/24+17\eta/6} + X^{11/16+7\eta/4} + X^{2/3}\log X\bigr) = O(X^{3/4-3/140}),
\]
and summing over $V$ and over the $O((\log X)^3)$ shells proves the claim.

**Proof (Proof of Theorem~(thm:B) for $r = 2, 4$).** 
Take $Q := X^{7/216}$, which balances $X^{3/4}/Q = QZ_1Y_{\max} = X^{155/216}$, and $P_2 := X^{5/26}$, so that $\gamma = \frac{11}{468}$, $E_1 = \frac{55}{468}$ and $Y_{\max} \asymp X^{25/78}$. In the main body, reducibles cost $O(X^{25/39})$, Theorem~(thm:sievetail) costs $O(X^{85/117})$, and (eq:sieve) gives $c_{\mon,4}^{(r)}X^{3/4} + O(X^{85/117}\log X)$.

The high range costs $O(X^{3/4-1/140})$, and the non-cuspidal range costs $O(X^{85/117}\log X + X^{9/14})$ (Theorem~(thm:tails)).
The $b_2$-cusp costs $O(X^{3/4-1/140}(\log X)^3)$ (Theorem~(thm:cuspclose)). Since $m(L) - 1$ is at most the main-body excess plus the number of tail monogenizers, Theorem~(thm:hadamard) (which costs $O(X^{37/54})$) and (eq:orbit-mon) complete the proof. All exponents above were checked in exact rational arithmetic.

## Integral points on elliptic curves: proof of Theorem~(thm:D
)

The link with Section~(sec:weier) is the classical $2$-descent quartic. For $P = (x_*,y_*)$ on $E_{A,B} : y^2 = x^3 + Ax + B$ put
\begin{equation}
  f_P(t) := t^4 - 6x_*t^2 + 8y_*t - (4A + 3x_*^2).
\end{equation}
Then $b_1 = 0$, $X_E(f_P) = 144x_*$, $Y_E(f_P) = 1728y_*$, $I(f_P) = -48A$, $J(f_P) = -1728B$ and $\Disc f_P = -4096(4A^3 + 27B^2)$. If $f_P(r) = 0$ with $r \in \Z$, then $r \equiv x_* \pmod 2$ and
\[
  Q := \Bigl(\frac{r^2 - x_*}{2},\ \frac{r^3 - 3rx_* + 2y_*}{2}\Bigr) \in E_{A,B}(\Z) \qquad\text{satisfies}\qquad 2Q = \pm P.
\]
If $f_P$ is a product of two quadratics, its cubic resolvent has a rational root, and by (eq:syzygy) with $u = 12w$ this is a rational root $w$ of $w^3 + Aw + B$. These identities are direct to verify.

**Proof (Proof of Theorem~(thm:D)).** 
Write $\mathcal{E}_{\mathrm{int}}(X)$ for the set of $(A,B)$ in question.

*Small integral points.* An integral point has $x \ge -2X^{1/6}$. Curves with an integral point with $\abs x \le 2X^{1/6}$ number $O(X^{3/4})$: there are $O(X^{1/6})$ values of $x$, $O(X^{1/3})$ of $A$, and $O(X^{1/4})$ of $y$, which fix $B$. For $U \le x < 2U$ with $2X^{1/6} \le U$, $y$ lies within $O((X^{1/3}U + X^{1/2})U^{-3/2})$ of a fixed value, and given $(x,y)$ the coefficient $A$ lies in an interval of length $2X^{1/2}/x$. The curves with an integral point with $x \in [U, 2U)$ therefore number
\[
  \ll U\Bigl(\frac{X^{1/3}}{U^{1/2}} + \frac{X^{1/2}}{U^{3/2}} + 1\Bigr)\Bigl(\frac{X^{1/2}}{U} + 1\Bigr) \ll \frac{X^{5/6}}{U^{1/2}} + X^{1/3}U^{1/2} + \frac{X}{U^{3/2}} + X^{1/2} + U,
\]
and summing over dyadic $U \le X^{3/4}$ gives $O(X^{3/4})$.

*Large integral points.* It remains to count $(A,B) \in \mathcal{E}_{\mathrm{int}}(X)$ all of whose integral points have $x > X^{3/4}$. Such a curve has no rational $2$-torsion, since a rational root of $x^3 + Ax + B$ is an integer of absolute value $\le 2X^{1/6}$. It has no integral torsion point either: by the Nagell--Lutz theorem \cite[\S VIII.7]{Sil86} such a point has $y^2 \mid 4A^3 + 27B^2$, so $y^2 \le 31X$ and $x \le 4X^{1/3}$. As $E_{A,B}(\Z)$ is finite by Siegel's theorem \cite[\S IX.3]{Sil86}, choose $P_* = (x_*,y_*) \in E_{A,B}(\Z)$ of least canonical height, with $y_* > 0$; then $\hat h(P_*) > 0$. The quartic $f := f_{P_*}$ is irreducible: an integer root would produce $Q \in E_{A,B}(\Z)$ with $\hat h(Q) = \frac14\hat h(P_*)$, and a quadratic factorization would produce rational $2$-torsion.

This $f$ lies in $\M_1$, determines $(A,B)$, and satisfies
\[
\begin{gathered}
  \abs{\Disc f} \le 126976X =: X', \qquad \abs{I(f)} \le 48X^{1/3},\\
  H_0(f) \le 10X^{1/6}, \qquad X_E(f) = 144x_* > 144X^{3/4}.
\end{gathered}
\]
We count these $f$ with $X'$ in place of $X$. Those with $U_\sk > 12C_0H_0$ number $O_\varepsilon(X^{5/8+\eta/2+\varepsilon})$ by Theorem~(thm:shear), as $\abs I \le X'^{1/2+2\eta}$. For the others, Proposition~(prop:reduce) gives $U_\sk^4 \ge X_E/(C_2H_0^2) \gg X^{3/4-1/3}$, so $U_\sk \gg X^{5/48} > 2$, and (eq:A1) bounds each of the $O((\log X)^3)$ shells by $O(H_0^4) = O(X^{2/3})$. Hence these curves number $o(X^{3/4})$, which proves the upper bound.

*Lower bound.* Let $\mathcal{T}$ be the set of triples $(x,y,A)$ with $1 \le x \le \frac14X^{1/6}$, $0 \le y \le \frac14X^{1/4}$ and $\abs A \le X^{1/3}$, so $\#\mathcal{T} \asymp X^{3/4}$ and $B := y^2 - x^3 - Ax$ has $\abs B < X^{1/2}$. For each pair $(A,B)$ let $n(A,B)$ be the number of triples in $\mathcal{T}$ above it.

Two distinct triples above the same pair have $x_1 \ne x_2$ (if $x_1 = x_2$ then $y_1 = y_2$), and with $d := x_2 - x_1$ they satisfy
\[
  Ad = y_2^2 - y_1^2 - (x_2^3 - x_1^3), \qquad\text{so}\qquad d \mid y_2^2 - y_1^2.
\]
If $y_2 = y_1$, then $A = -(x_1^2 + x_1x_2 + x_2^2)$ is fixed by $(x_1,x_2)$, giving $O(X^{7/12})$ collisions. If $y_2 \ne y_1$, then $y_2^2 - y_1^2 \ne 0$; there are $O(X^{1/2})$ pairs $(y_1,y_2)$, each with $\ll_\varepsilon X^\varepsilon$ divisors $d$, and $O(X^{1/6})$ choices of $x_1$, after which $x_2$ and $A$ are fixed. Hence
\[
  \sum_{(A,B)}n(A,B)^2 \ll \#\mathcal{T} + X^{7/12} + X^{2/3+\varepsilon} \ll X^{3/4}.
\]
By Cauchy--Schwarz the pairs $(A,B)$ with $n(A,B) \ge 1$ number at least $(\#\mathcal{T})^2/\sum n^2 \gg X^{3/4}$, and the singular pairs among them number $O(X^{1/6})$.

## Verification and Acknowledgments

The language models Gemini 4 Carbon, Gemini 4 Neon, and Claude Opus 5.5 did the heavy lifting on both the proof and the prose; the author claims no mastery of the subject. The polynomial identities (eq:syzygy), (eq:weier) and those around (eq:descent), the local counts, the closed-form volumes, and the exponent comparisons were also checked by computer algebra and exact rational arithmetic; these checks are not load-bearing.

## References

- **[Alp14]** L.~Alp\"oge, *The average number of integral points on elliptic curves is bounded*, [arXiv:1412.1047](https://arxiv.org/abs/1412.1047), 2014.

- **[Alp26]** L.~Alp\"oge, Anonymous, and Claude, *Formal proofs of $41$ statements in arithmetic geometry and number theory*, statements announced 7 December 2026, proofs released 12 December 2026, <https://alpo.ge/>; verification report and mirror by A.~V.~Sutherland at <https://math.mit.edu/~drew/alpoge-anon-claude/>.

- **[ABS]** L.~Alp\"oge, M.~Bhargava, and A.~Shnidman, *A positive proportion of quartic fields are not monogenic yet have no local obstruction to being so*, Math. Ann. **388** (2024), no.~4, 4037--4052; [arXiv:2107.05514](https://arxiv.org/abs/2107.05514).

- **[BEG04]** A.~B\'erczes, J.-H.~Evertse, and K.~Gy\H{o}ry, *On the number of equivalence classes of binary forms of given degree and given discriminant*, Acta Arith. **113** (2004), no.~4, 363--399; [arXiv:math/0312234](https://arxiv.org/abs/math/0312234).

- **[Bha04]** M.~Bhargava, *Higher composition laws~III: The parametrization of quartic rings*, Ann. of Math. (2) **159** (2004), no.~3, 1329--1360.

- **[Bha05]** M.~Bhargava, *The density of discriminants of quartic rings and fields*, Ann. of Math. (2) **162** (2005), no.~2, 1031--1063.

- **[BS15]** M.~Bhargava and A.~Shankar, *Binary quartic forms having bounded invariants, and the boundedness of the average rank of elliptic curves*, Ann. of Math. (2) **181** (2015), no.~1, 191--242; [arXiv:1006.1002](https://arxiv.org/abs/1006.1002).

- **[BSW]** M.~Bhargava, A.~Shankar, and X.~Wang, *Squarefree values of polynomial discriminants~I*, Invent. Math. **228** (2022), no.~3, 1037--1073; [arXiv:1611.09806](https://arxiv.org/abs/1611.09806).

- **[CK26]** S.~Chan and P.~Koymans, *Counting elliptic curves by discriminant*, [arXiv:2611.31390](https://arxiv.org/abs/2611.31390), 2026.

- **[Coh93]** H.~Cohen, *A Course in Computational Algebraic Number Theory*, Graduate Texts in Mathematics **138**, Springer, Berlin, 1993.

- **[Ded1878]** R.~Dedekind, *\"Uber den Zusammenhang zwischen der Theorie der Ideale und der Theorie der h\"oheren Congruenzen*, Abh. K\"on. Ges. Wiss. G\"ottingen **23** (1878), 3--38.

- **[Le26]** L.~V.~H.~Le, *Monogenic cubic fields ordered by discriminant: density zero and the $c^{\pm*X^{5/6}$ law}, Hexagon preprint [2612.06259](https://hexagonmath.org/2612.06259), 2026; <https://doi.org/10.5281/zenodo.25540910>.

- **[Sil86]** J.~H.~Silverman, *The Arithmetic of Elliptic Curves*, Graduate Texts in Mathematics **106**, Springer, New York, 1986.

- **[Swa26]** A.~A.~Swaminathan, *Counting integral binary forms by invariants and by discriminant*, Hexagon preprint [2612.05546v1](https://hexagonmath.org/2612.05546v1), 21 December 2026.

- **[Woo11]** M.~M.~Wood, *Rings and ideals parametrized by binary $n$-ic forms*, J. Lond. Math. Soc. (2) **83** (2011), no.~1, 208--231; [arXiv:1007.5508](https://arxiv.org/abs/1007.5508).

- **[Woo12]** M.~M.~Wood, *Quartic rings associated to binary quartic forms*, Int. Math. Res. Not. IMRN **2012**, no.~6, 1300--1320; [arXiv:1007.5501](https://arxiv.org/abs/1007.5501).
