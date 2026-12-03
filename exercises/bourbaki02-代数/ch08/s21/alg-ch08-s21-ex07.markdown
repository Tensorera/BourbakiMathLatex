## 题面

对 G 的每个有限维表示 V，用 $\varphi(\mathrm{V})$ 表示 V 中被 G 固定的子空间的维数；我们把 $\varphi$ 线性延拓为 $\mathrm{R}_{\mathrm{K}}(\mathrm{G})$ 上的一个 Z-线性型。设 $(\mathrm{V}_{\lambda})_{\lambda\in\widehat{\mathrm{G}}}$ 是 G 的不可约表示族，$\omega$ 是元素 $\sum_{\lambda\in\widehat{\mathrm{G}}}\left[\mathrm{V}_{\lambda}\right]\left[\mathrm{V}_{\lambda}^{*}\right]$（$\mathrm{R}_{\mathrm{K}}(\mathrm{G})$ 的元素）。证明公式 $\varphi(\omega^{n})=\sum_{\mathrm{C}}d(\mathrm{C})^{n-1}$ 对每个整数 $n\geqslant0$ 成立（应用 VIII, 第 415 页的命题 8 以及特征标的第二正交关系）。

## 解答

写 $d(C)=|C_G(g)|=|G|/|C|$（$g\in C$）。第二正交关系给 $\chi_\omega(g)=\sum_\lambda \chi_\lambda(g)\chi_\lambda(g^{-1})=d(C)$。因此群平均给
$$
\varphi(\omega^n)=|G|^{-1}\sum_g \chi_\omega(g)^n
=\sum_C d(C)^{\,n-1}.
$$
此式作为有理整数等式可在普通特征标环中计算。在特征不整除 $|G|$ 时，用非模特征标的提升（单位根 lift）计算同样的表示环重数；若只在 $K$ 中做迹计算，等式先得到的是整数在 $K$ 中的像。对 $n=0$，右边是 $\sum_C |C|/|G|=1$，与空张量幂一致。

---
