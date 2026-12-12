## 题面

设 $\mathfrak{U}$ 是 $\mathbf{N}$ 上比 Fréchet 滤子更细的一个超滤子，并设 $\mathbf{X} = \mathbf{N} \cup \{\omega\}$ 为与 $\mathfrak{U}$ 相伴随的空间（§ 6，第 5 目）。证明：具有无穷多个不同项的序列 $(x_n)$ 在 $\mathbf{X}$ 中决不收敛。

## 解答

收敛到 $m\in\mathbb N$ 会使序列最终恒等于 $m$，因为 $\{m\}$ 开。若收敛到 $\omega$ 且有无穷多个不同项，可从它的自然数项中取一个两两不同的子列，并将该子列分成两个无穷子列，其值集 $A,B$ 不交。至少一个值集不属于 $\mathfrak U$；若为 $A$，则 $\{\omega\}\cup(\mathbb N\setminus A)$ 是 $\omega$ 的邻域，却漏掉序列的无穷多项。矛盾。

---
