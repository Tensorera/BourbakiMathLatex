## 题面

设 L 是一个无限集，且令 $(\mathbf{E}_{\lambda})_{\lambda \in \mathbf{L}}$ 为一个由L索引的集合族。假设对每个整数n > 0 ，集合 $\lambda \in L$ （满足 $\operatorname{Card}(\mathbf{E}_{\lambda}) > n$ ）与 L 等势。证明存在一个子集 F ——乘积 $E = \prod_{\lambda \in L} E_{\lambda}$ 的子集——使得 $\operatorname{Card}(F) = 2^{\operatorname{Card}(L)}$ ，并且使得 F 具有以下性质：对于每个有限序列 $(f_k)_{1 \leqslant k \leqslant n}$ ，其中元素属于 F 且互不相同，存在 $\lambda \in L$ 使得元素

$$
f _ {k} (\lambda) \in \mathrm{E} _ {\lambda} (1 \leqslant k \leqslant n)
$$

都是互不相同的。（首先证明存在一个划分 $(\mathbf{L}_j)_{j \in \mathbb{N}}$ —— $\mathbf{L}$ 的划分——使得 $\operatorname{Card}(\mathbf{L}_j) = \operatorname{Card}(\mathbf{L})$ 对于所有 $j$ ，并且使得 $\operatorname{Card}(\mathbf{E}_{\lambda}) \geqslant 2^j$ 对于每一个 $\lambda \in \mathbf{L}_j$ 。因此化归到如下情形： $\mathbf{L}$ 是集合 $\mathbf{X}^j (j \geqslant 1)$ 的可数族之和，其中 $\mathbf{X}$ 是一个无限集，并且 $\mathbf{E}_{\lambda} = 2^j$ 对于每一个 $\lambda \in \mathbf{X}^j$ 。对于每个映射 $g \in 2^{\mathbf{X}}$ （从 $\mathbf{X}$ 到2中），关联元素 $f \in \mathbf{E}$ 使得 $f(\lambda) = (g(x_1), \ldots, g(x_j))$ 每当 $\lambda = (x_k)_{1 \leqslant k \leqslant j} \in \mathbf{X}^j$ ；证明该集合 $\mathbf{F}$ ——其元素 $f \in \mathbf{E}$ 如此定义——即具有所需性质。）

## 解答

题面还需所有 $E_\lambda$ 非空，否则全积可为空。例如取 $L=\mathbb N$，令 $E_0=\varnothing$、$|E_\lambda|=\lambda+1$ 对 $\lambda\ge1$，原大小假设成立却无所求 $F$。

补上非空条件，记 $\kappa=|L|$。在 $\mathbb N\times\kappa$ 的一份长度为 $\kappa$ 的枚举中，遇到 $(j,\xi)$ 时选一个从未用过的 $\lambda$ 使 $|E_\lambda|\ge2^j$。每个可选坐标集大小为 $\kappa$，而此前用的少于 $\kappa$，故可行。按 $j$ 归类得到两两不交、大小均为 $\kappa$ 的集合 $L_j$，并把未选坐标并入 $L_0$。选 $|X|=\kappa$，将每个 $L_j$（$j\ge1$）与 $X^j$ 识别，且在对应的 $E_\lambda$ 中固定一个 $\{0,1\}^j$ 的副本；在 $L_0$ 取固定默认值。

对每个 $g:X\to\{0,1\}$，在坐标 $\lambda=(x_1,\ldots,x_j)$ 处取 $(g(x_1),\ldots,g(x_j))$ 的副本，得到 $f_g\in E$。仅看 $j=1$ 已知 $g\mapsto f_g$ 单射，所以像大小 $2^\kappa$。给定有限个互异的 $g$，为每一对取一个使它们不同的 $x$，把这些见证排成一个有限元组；该坐标上所有值两两不同。只有一个映射时任取一坐标即可。

---
