## 题面

\* 设 $\pi$ 是 G 的一个次数 $>1$ 的不可约复表示。证明存在 G 的一个元素 $x$，使得 $\chi_{\pi}(x)=0$。（设 $\{\lambda_1,\ldots,\lambda_s\}$ 是 $\pi$ 在 $\widehat{G}$ 中的轨道（群 $\operatorname{Gal}(\mathbf{C}/\mathbf{Q})$ 作用下的轨道），$\chi_1,\ldots,\chi_s$ 是相应的特征标。设 $g\in G$；若 $\chi(g)\neq 0$，则仿照习题 17, $c$ ) 的方式证明 $|\chi_1(g)\ldots\chi_s(g)|\geqslant 1$，从而 $\sum_i|\chi_i(g)|^2\geqslant s$（FRV, III, §1, No. 1, 第 93 页，命题 2）。若这对每个 $g\in G$ 都成立，则由特征标的正交关系推出我们取等号，而取 $g=1$ 就导出矛盾。）\*

## 解答

若 $\chi$ 处处非零，所有 Galois 共轭特征标也处处非零。对每个 $g$，不同轨道成员 $\chi_i(g)$ 的乘积是 Galois 不变量，又是代数整数，故为非零整数。算术—几何平均给 $\sum_i|\chi_i(g)|^2\ge s$。而对 $g$ 取平均，正交关系给左侧平均值恰为 $s$，故每处都必须等号。$g=1$ 时左侧为 $s\chi(1)^2>s$，矛盾。

---
