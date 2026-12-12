## 题面

**第 4 题**

设 A 为正则诺特局部环。则有 $\dim(A) = \mathrm{dh}(A)$（为证明 $\mathrm{dh}(A) \leqslant \dim(A)$，使用与参数系相关的 Koszul 复形。然后确定群 $\operatorname{Ext}_{A}^{i}(\kappa_{A}, \kappa_{A})$。）

## 解答

设 $d=\dim A$、$\kappa=A/\mathfrak m$，取生成 $\mathfrak m$ 的正则坐标 $x_1,\ldots,x_d$。对 $\kappa$ 的 Koszul 自由分解取 $\operatorname{Hom}_A(-,\kappa)$，原微分所含的所有 $x_i$ 在 $\kappa$ 中都变为零，故
$$
\operatorname{Ext}^i_A(\kappa,\kappa)
\simeq\bigwedge\nolimits^i_\kappa(\mathfrak m/\mathfrak m^2)^*
$$
对 $0\le i\le d$ 成立，其他正次数为零。$i=d$ 的群为一维 $\kappa$ 空间，故 $\operatorname{dh}(A)\ge d$。由习题 3(b) 的 Koszul 分解及极小自由分解论证，$\operatorname{dh}(A)\le d$。因此相等（也包括 $d=0$ 的域）。

---
