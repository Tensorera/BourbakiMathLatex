## 题面

设 I 为内射 $k$ -模；对每个 A-模 M，记 D(M) 为右 A-模 $\mathrm{Hom}_{k}(M, I)$ 。设 M 和 N 为两个左 A-模，P 为右 A-模。证明对每个 $p \geqslant 0$ ， $k$ -模 $\mathrm{Ext}_{A}^{p}(P, D(M))$ 与 D( $\mathrm{Tor}_{p}^{A}(P, M)$ ) 同构；若 A 是左诺特的且 M 是有限生成的 A-模，则 $k$ -模 $\mathrm{Tor}_{p}^{A}(D(N), M)$ 与 D( $\mathrm{Ext}_{A}^{p}(M, N)$ ) 同构（利用第 188 页习题 2, b) 和习题 6, b)）。

## 解答

记 $D(V)=\operatorname{Hom}_k(V,I)$。取右 $A$-模 $P$ 的投射分解 $L$，自然伴随
$$
\operatorname{Hom}_{A^{\rm op}}(L,D(M))
\simeq \operatorname{Hom}_k(L\otimes_A M,I)
$$
与微分相容。$D$ 是正合反变函子，故取上同调得 $\operatorname{Ext}_{A^{\rm op}}^p(P,D(M))\simeq D(\operatorname{Tor}_p^A(P,M))$。

若 $A$ 左诺特且 $M$ 有限生成，取 $M$ 的逐项有限自由分解 $K$。逐项的求值给出自然同构
$$
D(N)\otimes_A K\simeq D(\operatorname{Hom}_A(K,N)).
$$
可在 $K_j=A$ 的情形直接验证，再取有限直和。取同调并用 $D$ 的正合性即得第二式。这也是上一题 (b) 取 $B=k$ 的情形。

---
