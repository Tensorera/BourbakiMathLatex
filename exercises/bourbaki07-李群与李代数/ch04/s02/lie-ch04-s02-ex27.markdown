## 题面

**第 27 题** \*

设 $(\mathrm{G},\mathrm{B},\mathrm{N},\mathrm{S})$ 是一个 Tits 系统，且 $k$ 是交换域。假设 G 是有限群，且 $k$ 的特征既不整除 G 的阶，也不整除 Weyl 群 $\mathrm{W} = \mathrm{N} / (\mathrm{B}\cap \mathrm{N})$ 的阶。证明代数 $\mathrm{H}_k(\mathrm{G},\mathrm{B})$（习题 22）和 $k[\mathrm{W}]$ 都是绝对半单的并具有相同的数值不变量，因而当 $k$ 代数闭时二者同构（令 $q_{s}$ 为 $\mathrm{B}\cap g\mathrm{Bg}^{-1}$、$g\in \mathrm{BsB}$ 时 $s\in S$ 在 B 中的指数）。考虑按照习题 23 从 Coxeter 系统 (W,S) 和多项式环 $\mathrm{E}_{k[\mathrm{X}]}((\mathrm{X}(q_s - 1)),(1 + \mathrm{X}(q_s - 1)))$ 构造的代数 $k[\mathrm{X}]$，并使用习题 26 a) 和 b)，注意根据 Maschke 定理（第 V 章，附录），双线性型 $\mathrm{Tr}_{k[\mathrm{W}] / k}(xy)$ 是非退化的）。*

## 解答

$H_k(G,B)$ 由习题 22(f) 绝对半单，$k[W]$ 由 Maschke 定理也是。令
$$
\mathcal E=E_{k[X]}((X(q_s-1)),(1+X(q_s-1))).
$$
参数在简单元共轭类上恒定（习题 24），故习题 23 给 $k[X]$ 上自由基 $(e_w)$。在 $X=0$ 的纤维是 $k[W]$，在 $X=1$ 是 $H_k(G,B)$。群代数的左正则迹满足 $\operatorname{Tr}(L_{ab})=|W|[1](ab)$，其中 $[1]$ 取单位元系数。在群基中其配对是逆元置换矩阵乘 $|W|$，故非退化。由习题 26(a)，一般纤维 $\mathcal E\otimes k(X)$ 绝对半单。再分别在两特殊点应用习题 26(b)，它们的数值不变量均等于一般纤维的，故相同。在 $k$ 代数闭时，大小相同的全矩阵块给所求代数同构。

---
