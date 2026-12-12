## 题面

**第 3 题**

设 A 为诺特局部环。我们拟证明，A 为正则环当且仅当 dh(A) 有限。

**a)** 假设 dh(A) 有限。为证明 A 为正则环，使用 A, X, p.208, 习题 13。

**b)** 假设 A 为正则环。设 x 是生成 m\_A 的完全相交族。则与 x 相关的 Koszul 复形是由自由 A-模构成的 A/m\_A 的有限解。然后应用 A, X, p.203, 习题 16。

## 解答

记剩余域为 $\kappa$。

**(a)** 若 $\operatorname{dh}(A)$ 有限，则 $\operatorname{pd}_A\kappa$ 有限。《代数》第 X 章 §9 的有限同调维数判据（习题 12–13）说明十分截且生成 $\mathfrak m$ 的序列存在，且其长度为 $\operatorname{dh}(A)$。它是正则序列，而生成极大理想的正则序列长度正好为 $\dim A$，故 $\dim_\kappa\mathfrak m/\mathfrak m^2=\dim A$，即 $A$ 正则。

**(b)** 若 $A$ 正则，取 $\mathfrak m$ 的一组正则坐标 $x_1,\ldots,x_d$。它们组成正则序列，故 Koszul 复形是 $\kappa$ 的有限自由分解，从而 $\operatorname{pd}_A\kappa\le d$。任一有限生成模 $M$ 有极小自由分解；和 $\kappa$ 张量后微分为零。又 $\operatorname{Tor}^A_i(M,\kappa)=0$ 对 $i>d$ 成立（用 $\kappa$ 的分解计算），所以极小分解在次数 $d$ 后停止。由循环模的 Baer 判据论证（习题 2），所有 $A$-模的投射维数都至多 $d$，故 $\operatorname{dh}(A)$ 有限。

---
