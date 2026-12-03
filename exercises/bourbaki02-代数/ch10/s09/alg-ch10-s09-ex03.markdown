## 题面

设 $n$ 为整数， $k$ 为环， $A = k[X_1, \ldots, X_n]$ 。证明对于每个 A-模 M，存在一个分次 A-模的同构

$$
\delta_ {\mathbf {M}}: \operatorname{Tor} ^ {\mathbf {A}} (k, \mathbf {M}) \rightarrow \operatorname{Ext} _ {\mathbf {A}} (k, \mathbf {M}) (- n)
$$

使得对每个 A-模同态 $u: M \to N$ ，有 Ext $(1_k, u) \circ \delta_M = \delta_N \circ \text{Tor } (1_k, u)$ 。

## 解答

令 $F=A^n$，基为 $e_1,\ldots,e_n$。序列 $X_1,\ldots,X_n$ 正则，故其 Koszul 复形 $K_i=\Lambda^i F$ 是 $k=A/(X_1,\ldots,X_n)$ 的自由分解。令 $\omega(e_1\wedge\cdots\wedge e_n)=1$。外积的完美配对给出同构
$$
K_i\otimes_A M\longrightarrow\operatorname{Hom}_A(K_{n-i},M),\qquad
u\otimes m\longmapsto [v\mapsto (-1)^{i(i+3)/2}\omega(u\wedge v)m].
$$
若 $v\in K_{n-i+1}$，则 $0=d(u\wedge v)=du\wedge v+(-1)^i u\wedge dv$。给出的符号恰使左边的链微分对应右边的上链微分（把上链次数 $n-i$ 重标为链次数 $i$）。取同调得 $\operatorname{Tor}_i^A(k,M)\simeq\operatorname{Ext}_A^{n-i}(k,M)$，即题设移位的同构。该配对只线性作用于系数 $m$，故与 $M\to N$ 交换。

---
