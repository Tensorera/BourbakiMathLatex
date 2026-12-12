## 题面

**第 10 题** ¶

a) 令 A 为整环，K 为其分式域，m 为正整数。令 $t_1, \ldots, t_m$ 为 K 中元素，并令 $\varphi: \mathrm{A}[\mathrm{X}_1, \ldots, \mathrm{X}_m] \to \mathrm{A}[t_1, \ldots, t_m]$ 为满足 $\varphi(\mathrm{X}_i) = t_i$ 的唯一 A-代数同态。证明 $\varphi$ 的核理想的高度等于 m。b) 推出对于 K 中元素的每个 $m$ -元组（$t_1, \ldots, t_m$），有 $\dim(\mathrm{A}[t_1, \ldots, t_m]) \leqslant \dim(\mathrm{A}[\mathrm{X}_1, \ldots, \mathrm{X}_m]) - m$。

## 解答

**(a)** 记 $R=A[X_1,\ldots,X_m]$、$\mathfrak q=\ker\varphi$。$\mathfrak q\cap A=0$，故所有包含于 $\mathfrak q$ 的素理想都与 $A\setminus\{0\}$ 不交。倒置这些元素保持以 $\mathfrak q$ 为终点的素链。扩张到 $K[X_1,\ldots,X_m]$ 后，$\mathfrak q$ 变为在点 $(t_1,\ldots,t_m)$ 处求值的核 $(X_1-t_1,\ldots,X_m-t_m)$，高度为 $m$。所以原核也有高度 $m$。

**(b)** $R/\mathfrak q\simeq A[t_1,\ldots,t_m]$。将这个商中的任一素链提升到 $\mathfrak q$ 上方，再在其下面接上长度 $m$ 的链，得到
$$
m+\dim A[t_1,\ldots,t_m]\le\dim R.
$$
用加法写法也适用于 $\dim R=\infty$。

---
