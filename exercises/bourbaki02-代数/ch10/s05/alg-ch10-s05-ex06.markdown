## 题面

设 A、B 为两个 k-代数（结合的且含单位元），M 为左 A-模，P 为左 B-模，N 为 (B, A)-双模。

a) 证明存在（X，第 175–177 页，习题 14 至 17）两个 $k$ -模的谱序列 ${}^{1}\mathrm{E}$ 和 ${}^{2}\mathrm{E}$ ，收敛到相同的 $k$ -分次模，使得

$$
{ } ^ { 1 } \mathrm{E} _ { 2 } ^ { p q } = \operatorname{Ext} _ { \mathbf { A } } ^ { p } ( \mathbf { M } , \operatorname{Ext} _ { \mathbf { B } } ^ { q } ( \mathbf { N } , \mathbf { P } ) ) ; \quad { } ^ { 2 } \mathrm{E} _ { 2 } ^ { p q } = \operatorname{Ext} _ { \mathbf { B } } ^ { p } ( \operatorname{Tor} _ { q } ^ { \mathbf { A } } ( \mathbf { N } , \mathbf { M } ) , \mathbf { P } ) .
$$

b) 通过复合同态 $\gamma$ 和 $\delta$ （习题 15，第 176 页），定义一个 $k$ -同态

$$
\mu : \operatorname{Ext} _ {\mathbf {A}} (\mathbf {M}, \operatorname{Hom} _ {\mathbf {B}} (\mathbf {N}, \mathbf {P})) \rightarrow \operatorname{Hom} _ {\mathbf {B}} \left(\operatorname{Tor} ^ {\mathbf {A}} (\mathbf {N}, \mathbf {M}), \mathbf {P}\right).
$$

若P是内射的，证明μ是同构。

c) 若N是平坦A-模，证明该序列 ${}^{1}E$ 收敛到Ext $_{B}(N \otimes_{A} M, P)$ ；若 N 是投射 B-模，则序列 ${}^{2}E$ 收敛到Ext $_{A}(M, Hom_{B}(N, P))$ .

d) 设 $\rho: A \to B$ 一个 $k$ -代数。证明存在一个谱序列 E，使得 $\mathbf{E}_2^{pq} = \operatorname{Ext}_{\mathbf{B}}^p (\operatorname{Tor}_q^A(B, M), P)$ ，收敛到 $\operatorname{Ext}_{\mathbf{A}}(M, P)$ 以及一个谱序列 'E，使得

$$
{ } ^ { \prime } \mathrm{E} _ { 2 } ^ { p q } = \operatorname{Ext} _ { \mathbf { B } } ^ { p } ( \mathbf { P } , \operatorname{Ext} _ { \mathbf { A } } ^ { q } ( \mathbf { B } , \mathbf { M } ) ) ,
$$

收敛到 $\operatorname{Ext}_{\mathbf{A}}(\mathbf{P}, \mathbf{M})$ 。

## 解答

**(a)** 取 $M$ 的投射分解 $L$ 和 $P$ 的内射余分解 $I$，用逐项伴随同构将双复形写成
$$
\operatorname{Hom}_A\big(L_i,\operatorname{Hom}_B(N,I^j)\big)
\simeq
\operatorname{Hom}_B(N\otimes_A L_i,I^j).
$$
先沿 $j$ 取上同调，由 $L_i$ 的投射性得 $\operatorname{Hom}_A(L_i,\operatorname{Ext}_B^j(N,P))$，再沿 $i$ 取上同调给出第一个第二页。先沿 $i$ 取上同调，由 $I^j$ 的内射性得 $\operatorname{Hom}_B(\operatorname{Tor}_i^A(N,M),I^j)$，再沿 $j$ 取上同调给出第二个第二页。两者都在第一象限，收敛到公共全上同调。

**(b)** 第一个谱序列的底行边缘同态将 $\operatorname{Ext}_A(M,\operatorname{Hom}_B(N,P))$ 映到公共全上同调，第二个谱序列的左列边缘同态再映到 $\operatorname{Hom}_B(\operatorname{Tor}^A(N,M),P)$。这两个映射的复合即 $\mu$。若 $P$ 内射，可取 $I=P[0]$。前一个边缘同态就是计算 Ext 的 Hom 复形，后一个便是将同调与正合函子 $\operatorname{Hom}_B(-,P)$ 交换的自然同构，所以 $\mu$ 是同构。

**(c)** 若 $N_A$ 平坦，第二种计算在 $i=0$ 之外消失，公共极限为 $\operatorname{Ext}_B(N\otimes_A M,P)$。若左 $B$-模 $N$ 投射，第一种计算在 $j=0$ 之外消失，公共极限为 $\operatorname{Ext}_A(M,\operatorname{Hom}_B(N,P))$。

**(d)** 先取 $N={}_B B_A$，它是自由左 $B$-模。由 (c)，第二种谱序列的极限是 $\operatorname{Ext}_A(M,\operatorname{Hom}_B(B,P))=\operatorname{Ext}_A(M,P)$，其第二页即所求。再交换两环及相应的两个模，以 $B$ 为左 $A$、右 $B$ 的双模。它是自由右 $B$-模。由 (c)，第一种谱序列的极限是 $\operatorname{Ext}_A(B\otimes_B P,M)=\operatorname{Ext}_A(P,M)$，其第二页为 $\operatorname{Ext}_B^p(P,\operatorname{Ext}_A^q(B,M))$。

---
