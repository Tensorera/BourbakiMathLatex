## 题面

在上一习题的假设下，设 B 为一个局部、交换、诺特环，并设 $\rho: A \to B$ 为一个环同态，使得 B 成为有限生成 A-模。若 I 是 A 的一个对偶化模，证明 B-模 $\mathrm{Hom}_{\mathbf{A}}(\mathbf{B}, I)$ 是 B 的对偶化模。特别地，对 A 的每个理想 $a$ ，I 中由被 $a$ 零化的元素组成的子模是 A/a 的一个对偶化模。

## 解答

令 $J=\operatorname{Hom}_A(B,I)$。共诱导保持内射，因为它是正合限制标量的右伴随。设 $\mathfrak n$ 是 $B$ 的极大理想、$\ell=B/\mathfrak n$。$B/A$ 有限，故 $\mathfrak n\cap A=\mathfrak m$，且 $B/\mathfrak m B$ 是有限维局部代数，根幂零，所以有 $\mathfrak n^r\subseteq\mathfrak m B$。每个 $f:B\to I$ 的像有限生成，故被 $\mathfrak m^n$ 消去，等价于 $f$ 消去 $\mathfrak m^n B$，于是作为 $J$ 元素被 $\mathfrak n^{rn}$ 消去。由伴随
$$
\operatorname{Hom}_B(\ell,J)\simeq\operatorname{Hom}_A(\ell,I)
=\operatorname{Hom}_k(\ell,I[\mathfrak m]).
$$
最后一项因 $I[\mathfrak m]\simeq k$ 是 $\ell$ 的 $k$-线性对偶，在 $\ell$ 上维数一（有限域次数的向量维数比较），即同构于 $\ell$。习题 30 给 $J$ 对偶化。取 $B=A/\mathfrak a$ 时，$f$ 由 $f(1)$ 确定，正对应 $I$ 中被 $\mathfrak a$ 消去的子模。

---
