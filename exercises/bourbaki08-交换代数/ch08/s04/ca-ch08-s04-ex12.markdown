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

对标准分次 $k$-代数按通常约定 $A_0=k$；因此 (ii) 的阶梯须非空（否则产生 $H(0)=0$ 的无关退化情形）。

**a)** 若有阶梯 $\Delta$，取有限变量上多项式环并模掉由其补集生成的单项式理想。每个次数的标准单项式正是 $\Delta_\ell$，所以得到 (iii)。反过来把 (iii) 的 $A$ 表示为有限变量标准分次多项式环之商，习题 8(c) 的齐次首项理想给相同 Hilbert 函数的有限型阶梯。

**b)** 对给定 Macaulay 函数，取每层的初始段 $\Delta_\ell$，大小为 $H(\ell)$。第一层下影包含于 $\{1\}=\Delta_0$。对 $\ell\ge1$，$\delta\Delta_\ell$ 初始且大小为 $\partial_\ell H(\ell)$，故由增长条件 $\Delta_{\ell+1}\subset\delta\Delta_\ell$。伴随性等价于各下影都在前一层，故并集是阶梯。其一次层有限，按习题 8(b) 为有限型。

**c)** 对任意非空有限型阶梯，$\Delta_0=\{1\}$ 且 $\Delta_{\ell+1}\subset\delta\Delta_\ell$。由 MC1，$|\,\delta\Delta_\ell\,|\le|\,\delta C\Delta_\ell\,|$；后者由习题 9(c) 为 $\partial_\ell|\Delta_\ell|$。于是 $H(\ell+1)\le\partial_\ell H(\ell)$，恰是 (i)。

---
