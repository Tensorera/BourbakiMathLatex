## 题面

**第 12 题** ¶

令 H : N → N 为映射，令 k 为域。我们拟证明以下性质的等价性：

**(i)** H 是 Macaulay 函数（第~90页，习题 7）。

**(ii)** 存在有限型阶梯（第~92页，习题 8）$\Delta \subset \mathcal{M}$，使得对所有 $l \in \mathbf{N}$，都有 $\mathrm{H}(l) = \mathrm{Card}(\Delta_l)$。

**(iii)** 存在一个分次 $k$-代数 $\mathbf{A}$，其类型为 $\mathbf{N}$，由其有限多个次数为 1 的元素生成，使得对每个 $l$，都有 $\mathrm{H}(l) = \dim_k A_l$。

**a)** 为证明 (ii) $\Leftrightarrow$ (iii)，我们将使用习题 8, c)。

**b)** 我们证明 (i) $\Rightarrow$ (ii)。令 H 为 Macaulay 函数。对每个 $l$，令 $\Delta_l \subset \mathcal{M}_l$ 为满足 $\operatorname{Card}(\Delta_l) = \mathrm{H}(l)$ 的初始部分，并置 $\Delta = \bigcup_{l} \Delta_l$。为证明 $\Delta$ 是阶梯，我们将使用习题 9, c)。

**c)** 我们证明 (ii) $\Rightarrow$ (i)。令 $\Delta$ 为阶梯。为证明 $\mathbf{H}: l \mapsto \operatorname{Card}(\Delta_l)$ 是 Macaulay 函数，我们将使用 Macaulay 定理（MC1）（习题 11）和习题 9, c) $^{1}$。

## 解答

---
