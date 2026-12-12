## 题面

**第 4 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

设 $S$ 为 $n$ 阶方阵

$$
(\delta_ {i, n + 1 - i}) = \left( \begin{array}{c c c c c} 0 & 0 & \dots & 0 & 1 \\ 0 & 0 & \dots & 1 & 0 \\ \vdots & \vdots & \ddots & \vdots & \vdots \\ 0 & 1 & \dots & 0 & 0 \\ 1 & 0 & \dots & 0 & 0 \end{array} \right).
$$

$\mathfrak{o}_{S}(n,k)$ 的元素是关于副对角线反对称的矩阵 $(a_{ij})$：

$$
a _ {i, j} = - a _ {n + 1 - j, n + 1 - i} \quad \text {   for   every   pair   } (i, j).
$$

李代数 $\mathfrak{o}_S(n,k)$ 是 $\mathrm{D}_{n/2}$ 型的可分裂单李代数（若 $n$ 为偶数且 $\geq 6$），而是 $\mathrm{B}_{(n-1)/2}$ 型（若 $n$ 为奇数且 $\geq 5$）。$\mathfrak{o}_S(n,k)$ 的对角（分别地，上三角）元素构成分裂嘉当（分别地，Borel）子代数。

## 解答

正交条件是 $A^tS+SA=0$。用 $S^{-1}=S$ 逐项展开就是 $a_{ij}=-a_{n+1-j,n+1-i}$。置 $l=\lfloor n/2\rfloor$，对角元素为 $(t_1,\dots,t_l,[0],-t_l,\dots,-t_1)$，方括号中的零只在奇维出现。相应权为 $\pm\varepsilon_i\pm\varepsilon_j$，并在奇维另有 $\pm\varepsilon_i$；每个根空间一维，零权正好是这些对角元。故它们形成分裂嘉当，相应根系是 $D_l$ 或 $B_l$，在题述秩范围不可约，代数简单。按该矩阵顺序，上三角根矩阵相应于 $\varepsilon_i-\varepsilon_j,\varepsilon_i+\varepsilon_j$（$i<j$），以及奇维的 $\varepsilon_i$，恰是标准正根，故上三角部分为 Borel。

---
