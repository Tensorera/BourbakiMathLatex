## 题面

**第 26 题**

设 A 为交换环，m 为 A 的理想，$(a_{\lambda})_{\lambda \in L}$ 为 m 的一个生成系，$\hat{A}$ 为 A 关于 m-进拓扑的 Hausdorff 完备化。

证明若 $\mathbf{A}'$ 表示关于不定元族 $(\mathrm{T}_{\lambda})_{\lambda \in \mathbf{L}}$ 的形式幂级数环，且每个给定次数只有有限项（习题 12），则 $\hat{\mathbf{A}}$ 同构于 $\mathbf{A}'$ 对理想的闭包 $\mathfrak{b}$ 的商，其中该理想是 $\mathbf{A}'$ 中由 $T_{\lambda} - a_{\lambda}$ 生成的理想（使用第 8 节定理 1）。特别地，p-进整数环 $Z_{p}$ 同构于商环 $\mathbf{Z}[[T]]/(T-p)$。

## 解答

定义代入映射 $A'\to\hat A$，将 $T_\lambda$ 代入 $a_\lambda$。每个次数的和有限，从次数 $n$ 起的级数在 $\hat A$ 中落入模 $\mathfrak m^n$ 的投影核，故代入收敛且连续。任给逆极限元素，按次数逐步展开：在模 $\mathfrak m$ 先选常数，在第 $n$ 步用 $\mathfrak m^n/\mathfrak m^{n+1}$ 中的差选次数 $n$ 的齐次有限多项式，因为 $a_\lambda$ 的 $n$ 重乘积生成 $\mathfrak m^n$。这样既给满射，也证明每个次数邻域的像恰为相应投影核。

显然 $T_\lambda-a_\lambda$ 生成的理想的闭包在核中。反之，若 $F$ 代入为零，令 $P$ 为它的次数 $<n$ 截断，则 $P(a)\in\mathfrak m^n$。选次数 $n$ 的有限多项式 $Q$ 代入恰为 $P(a)$。$P-Q$ 是普通多项式，代入为零，故属于普通多项式环中由 $T_\lambda-a_\lambda$ 生成的理想（逐次消去每个变量）。又它与 $F$ 在次数 $<n$ 相同，故 $F$ 在所述闭包中，得到所求拓扑环同构。

对 $A=\mathbb Z$、$a=p$，设 $\sum_n a_nT^n$ 代入 $p$ 为零。则
$$
b_n=-\frac{\sum_{i=0}^n a_i p^i}{p^{n+1}}
$$
是整数。它们满足 $-pb_0=a_0$ 和 $b_{n-1}-pb_n=a_n$，故原级数等于 $(T-p)\sum_nb_nT^n$。所以这里主理想已闭，得到 $Z_p\simeq\mathbb Z[[T]]/(T-p)$。

---
