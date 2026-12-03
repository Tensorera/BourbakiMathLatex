## 题面

设 A 是一个具有非零幂零根的 K-代数。证明同态 $\varphi: A \otimes A^{\circ} \to \operatorname{End}_{K}(A)$（习题 5）不是单射。

## 解答

记 $J=\mathfrak R(A)\ne0$，取最小的 $r\ge2$ 使 $J^r=0$，并取 $0\ne x\in J^{r-1}$。由于 $J$ 是双边理想，对每个 $a\in A$ 有
$$
xax\in J^{2r-2}\subset J^r=0.
$$
而 $x\otimes x^\circ$ 在域 $K$ 上的张量积中非零，可在两个因子上分别用取 $x$ 为 $1$ 的线性泛函检验。它在给定同态下为零，故同态不单射。

---
