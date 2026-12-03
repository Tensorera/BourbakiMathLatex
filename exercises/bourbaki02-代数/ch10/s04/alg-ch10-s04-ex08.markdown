## 题面

设A、B为两个k-代数（结合的且含幺），M为右A-模，P为左B-模，N为(A, B)-双模。

a) 证明存在两个 $k$ -模的谱序列 ${}^{1}\mathrm{E}$ 和 ${}^{2}\mathrm{E}$ ，收敛到相同的 $k$ -分次模，使得

$$
{ } ^ { 1 } \mathrm{E} _ { p q } ^ { 2 } = \operatorname{Tor} _ { p } ^ { \mathrm{A} } ( \mathrm{M} , \operatorname{Tor} _ { q } ^ { \mathrm{B} } ( \mathrm{N} , \mathrm{P} ) ) ; \quad { } ^ { 2 } \mathrm{E} _ { p q } ^ { 2 } = \operatorname{Tor} _ { p } ^ { \mathrm{B} } ( \operatorname{Tor} _ { q } ^ { \mathrm{A} } ( \mathrm{M} , \mathrm{N} ) , \mathrm{P} ) .
$$

（考虑双复形 $L(M) \otimes_{A} (N \otimes_{B} L(P))$ .)

b) 如果 N 是平坦的 B-模，证明谱序列 ${}^{2}E$ 收敛到 Tor $^{A}$ (M, N ⊗ $_{B}$ P)。如果 N 是平坦的 A-模，序列 ${}^{1}E$ 收敛到 Tor $^{B}$ (M ⊗ $_{A}$ N, P)。

c) 设 $\rho: \mathbf{A} \to \mathbf{B}$ 为 $k$ -代数的一个同态。由 $b$ ）推出一个谱序列 E，使得

$$
\mathrm{E} _ {p q} ^ {2} = \operatorname{Tor} _ {p} ^ {\mathbf {B}} \left(\operatorname{Tor} _ {q} ^ {\mathbf {A}} (\mathbf {M}, \mathbf {B}), \mathbf {P}\right),
$$

收敛到 Tor $^{A}$ (M, P)。

## 解答

**(a)** 取右 $A$-模 $M$ 的投射分解 $L_A(M)$ 和左 $B$-模 $P$ 的投射分解 $L_B(P)$。双复形的 $(i,j)$ 项为
$$
L_A(M)_i\otimes_A N\otimes_B L_B(P)_j.
$$
先取 $j$ 同调，左边的平坦性给出 $L_A(M)_i\otimes_A\operatorname{Tor}_j^B(N,P)$，再取 $i$ 同调得到 $E^{1}$ 的第二页。相反的次序给出 $E^{2}$ 的第二页。此为第一象限双复形，两序列均收敛到其全同调。

**(b)** 若 $N_B$ 平坦，第一种次序在 $j=0$ 之外为零，增广到 $L_A(M)\otimes_A(N\otimes_B P)$ 诱导同调同构。因为第二个谱序列有相同的极限，它收敛到 $\operatorname{Tor}^A(M,N\otimes_B P)$。若左 $A$-模 $N$ 平坦，第二种次序在 $i=0$ 之外为零，同理公共极限为 $\operatorname{Tor}^B(M\otimes_A N,P)$。

**(c)** 令 $N={}_A B_B$，左作用由 $\rho$ 给出。右 $B$-模 $B_B$ 自由且 $B\otimes_B P=P$，故由 (b) 的第一种情形，第二个谱序列具有所求的第二页和极限。

---
