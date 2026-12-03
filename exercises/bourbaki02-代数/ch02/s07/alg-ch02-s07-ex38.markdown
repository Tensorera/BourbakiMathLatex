## 题面

设 K 为特征 0 的交换域，E 为 K 上的有限维向量空间。设 $p_{1}, \ldots, p_{m}$ 为 E 到 E 的向量子空间上的投影算子，使得 $1_{E} = p_{1} + p_{2} + \cdots + p_{m}$ 。证明 E 是这些 $p_i(\mathbf{E})$ 的直和，并且这些 $p_i$ 两两可交换（取两边的迹）。

## 解答

每个投影 $p_i$ 在 $\operatorname{Im}p_i$ 上是恒等，且在其核上为零，两空间之和是直和。因此其迹（在 $K$ 中）是 $\dim\operatorname{Im}p_i$ 对应的整数。由 $\sum_i p_i=1_E$ 取迹，得到
$$
\dim E=\sum_i\dim\operatorname{Im}p_i
$$
作为整数等式，因为 $K$ 的特征为零。

而 $x=\sum_i p_i(x)$ 说明这些像生成 $E$。从它们的外直和到 $E$ 的加法映射是满射，上述维数等式说明它是同构。因此 $E$ 为这些像的内直和。若 $x\in\operatorname{Im}p_j$，其直和分解只在第 $j$ 个坐标为 $x$，由唯一性知 $p_i(x)=0$ 对 $i\ne j$。因此 $p_i p_j=p_jp_i=0$ 对 $i\ne j$，得交换性。

---
