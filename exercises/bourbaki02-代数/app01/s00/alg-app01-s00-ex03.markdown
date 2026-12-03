## 题面

设 $\mathbf{A}$ 是一个 $k$-代数，$\mathfrak{a}$ 是 $\mathbf{A}$ 的一个正则左理想，$u$ 与 $v$ 是模 $\mathfrak{a}$ 的右单位元。$a)$ 给出一个 $u - v$ 不属于 $\mathfrak{a}$ 的例子（参见 III, §9, 第 644 页，习题 1）。由此推出一个使映射 $\widetilde{\mathfrak{a}} \mapsto \widetilde{\mathfrak{a}} \cap \mathbf{A}$（VIII, 第 437 页，命题 3）不是单射的例子。

b) 假设理想 $\mathfrak{a}$ 是双边理想，且 $k$-代数 $B = A / \mathfrak{a}$ 不包含任何非零双边理想 $\mathfrak{b}$ 使得 $B\mathfrak{b} = 0$。证明 $u - v$ 属于 $\mathfrak{a}$。特别地，当 $A$ 交换时就是这种情形。

## 解答

a) 取 $A=\{\left(\begin{smallmatrix}a&0\\b&0\end{smallmatrix}\right):a,b\in k\}$（例如 $k$ 为域）、$\mathfrak a=0$。任取 $b$，矩阵 $u_b=\left(\begin{smallmatrix}1&0\\b&0\end{smallmatrix}\right)$ 是右单位元，但彼此不同。在添幺环 $\widetilde A$，$k(1-u_b)$ 是左理想，因为 $A(1-u_b)=0$。这些理想都与 $A$ 交为零，而不同 $b$ 给不同直线（比较附加单位元的系数），故收缩不单射。

b) 在 $B$ 中右单位元之差被整个 $B$ 从左消去。右零化子 $\{z:Bz=0\}$ 是双边理想，按假设为零，故两像相同。若 $B$ 交换且有右单位元，则它也是左单位元，直接得其右零化子为零。

---
