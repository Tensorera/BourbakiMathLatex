## 题面

给出一个自由 A-模和一个环 B 的例子，使得同态（20）（第 4 号）不是单射（§3，习题 3）。

## 解答

令 $k$ 为域，$A=k[t_1,t_2,\ldots]$，$\mathfrak m=(t_1,t_2,\ldots)$，$B=A/\mathfrak m$，并取自由模 $E=A^{(\mathbf N_{>0})}$。由各基元上的取值，$E^*=A^{\mathbf N_{>0}}$。公式 (20) 给出的同态在这些坐标下就是
$$
A^{\mathbf N_{>0}}/\mathfrak m A^{\mathbf N_{>0}}
\longrightarrow B^{\mathbf N_{>0}}
$$
逐坐标取模 $\mathfrak m$；这里 $E_{(B)}=B^{(\mathbf N_{>0})}$。

序列 $(t_i)_i$ 在靶中为零。若它在源中也为零，则存在有限多个 $r_1,\ldots,r_\ell\in\mathfrak m$，使每个 $t_i$ 属于理想 $(r_1,\ldots,r_\ell)$，因为 $\mathfrak m A^{\mathbf N_{>0}}$ 只允许有限和。诸 $r_j$ 总共只涉及有限多个变量，并都是常数项为零的多项式。把这些变量代为 $0$，它们全变为零，但不涉及的某个 $t_i$ 不变，矛盾。因此该零像有非零原像。

---
