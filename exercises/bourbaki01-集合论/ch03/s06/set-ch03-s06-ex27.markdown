## 题面

设 L 是一个无限集，且令 $(\mathbf{E}_{\lambda})_{\lambda \in \mathbf{L}}$ 为一个由L索引的集合族。假设对每个整数n > 0 ，集合 $\lambda \in L$ （满足 $\operatorname{Card}(\mathbf{E}_{\lambda}) > n$ ）与 L 等势。证明存在一个子集 F ——乘积 $E = \prod_{\lambda \in L} E_{\lambda}$ 的子集——使得 $\operatorname{Card}(F) = 2^{\operatorname{Card}(L)}$ ，并且使得 F 具有以下性质：对于每个有限序列 $(f_k)_{1 \leqslant k \leqslant n}$ ，其中元素属于 F 且互不相同，存在 $\lambda \in L$ 使得元素

$$
f _ {k} (\lambda) \in \mathrm{E} _ {\lambda} (1 \leqslant k \leqslant n)
$$

都是互不相同的。（首先证明存在一个划分 $(\mathbf{L}_j)_{j \in \mathbb{N}}$ —— $\mathbf{L}$ 的划分——使得 $\operatorname{Card}(\mathbf{L}_j) = \operatorname{Card}(\mathbf{L})$ 对于所有 $j$ ，并且使得 $\operatorname{Card}(\mathbf{E}_{\lambda}) \geqslant 2^j$ 对于每一个 $\lambda \in \mathbf{L}_j$ 。因此化归到如下情形： $\mathbf{L}$ 是集合 $\mathbf{X}^j (j \geqslant 1)$ 的可数族之和，其中 $\mathbf{X}$ 是一个无限集，并且 $\mathbf{E}_{\lambda} = 2^j$ 对于每一个 $\lambda \in \mathbf{X}^j$ 。对于每个映射 $g \in 2^{\mathbf{X}}$ （从 $\mathbf{X}$ 到2中），关联元素 $f \in \mathbf{E}$ 使得 $f(\lambda) = (g(x_1), \ldots, g(x_j))$ 每当 $\lambda = (x_k)_{1 \leqslant k \leqslant j} \in \mathbf{X}^j$ ；证明该集合 $\mathbf{F}$ ——其元素 $f \in \mathbf{E}$ 如此定义——即具有所需性质。）

## 解答

---
