## 题面

**第 8 题**

令 E 为集合。置 $\mathcal{M}(\mathrm{E}) = \mathbf{N}^{(\mathrm{E})}$，并将 $\mathcal{M}(\mathrm{E})$ 中的运算记为乘法。一个 $\mathcal{M}(\mathrm{E})$ 的理想是 $I$ 的子集 $\mathcal{M}(\mathrm{E})$，满足 $I\cdot\mathcal{M}(\mathrm{E}) \subset I$。$\mathcal{M}(\mathrm{E})$ 的阶梯是一个理想的补集。记 $d: \mathcal{M}(\mathrm{E}) \to \mathbf{N}$ 为满足 $d(x) = 1$ 对所有 $x \in \mathrm{E}$ 都成立的唯一幺半群同态。令 $\mathrm{A} \subset \mathcal{M}(\mathrm{E})$。对每个 $l \in \mathbf{N}$，记 $\mathrm{A}_l$ 为集合 $\mathrm{A} \cap d^{-1}(l)$。还记 $\delta \mathrm{A}$ 为由 $m \in \mathcal{M}(\mathrm{E})$ 组成的集合：对 E 中每个元素 $x$，若其整除 $m$，则 $m / x \in \mathrm{A}$；并记 $d\mathrm{A}$ 为如下 $m$ 的集合：存在 $x \in \mathrm{E}$ 使得 $mx \in \mathrm{A}$。

**a)** 证明对于 $\mathcal{M}(E)$ 的每个子集 A，都有 $d\delta A \subset A$ 且 $A \subset \delta dA$；若 A 和 B 是 $\mathcal{M}(E)$ 的两个子集，则关系 $dA \subset B$ 与 $A \subset \delta B$ 等价。证明对于子集 $\Delta$（属于 $\mathcal{M}(E)$），以下三个性质等价：

**(i)** $\Delta$ 是阶梯；

**(ii)** $\Delta \supset d\Delta$；

**(iii)** $\delta \Delta \supset \Delta$。

**b)** 令 F 为 E 的子集，并将 $\mathcal{M}(\mathbf{F})$ 识别为 $\mathcal{M}(\mathbf{E})$ 中的典范像。证明 $\mathcal{M}(\mathbf{F})$ 的子集是 $\mathcal{M}(\mathbf{F})$ 的阶梯，当且仅当它是 $\mathcal{M}(\mathbf{E})$ 的阶梯。证明对于阶梯 $\Delta$（在 $\mathcal{M}(\mathbf{E})$ 中），以下条件等价：

**(i)** $\Delta_l$ 对每个 $l \in \mathbf{N}$ 都是有限集；

**(ii)** $\Delta_{1}$ 是有限集；

**(iii)** 存在 E 的有限子集 F，使得 $\Delta\subset\mathcal{M}(F)$。

称这样的阶梯为有限型的。

**c)** 从现在起，假设 E = N，并置 $\mathcal{M}(E) = \mathcal{M}$。令 k 为域。记 R 为分次代数 $\mathrm{K}^{(\mathcal{M})} = \mathrm{K}[(\mathrm{X}_i)_{i \in \mathbb{N}}]$。将 M 识别为 $\mathrm{K}[(\mathrm{X}_i)_{i \in \mathbb{N}}]$ 中的单项式集合；对于 M 的每个子集 A，记 $k(A)$ 为由 A 生成的 R 的向量子空间。令 I 为 M 的理想，$\Delta$ 为其补阶梯。则 $k(I)$ 是 R 的理想，而 $k(\Delta)$ 是 $k(I)$ 的补空间。令 $J \subset R$ 为 $R$ 的分次理想。证明存在阶梯 $\Delta \subset M$，使得 $k(\Delta)$ 是 $J$ 的补空间。（在 $M$ 上置逆字典序，规定关系 $X_1^{a_1} \ldots X_n^{a_n} \prec X_1^{b_1} \ldots X_n^{b_n}$ 成立的条件是存在 $0 \leqslant p \leqslant n$，使得 $a_j = b_j$ 对 $j \textgreater{} p$ 成立，且 $a_p < b_p$。按归纳定义 $m_1, \ldots, m_p, \ldots$，它们属于 $M$，如下：对每个 $p$，$m_p$ 是 $M$ 中与 $m_1, \ldots, m_{p-1}$ 模 $J$ 线性无关的最小单项式。令 $\Delta$ 为 $m_i$ 的集合。证明 $\Delta$ 是阶梯。）这样的阶梯是有限型的，当且仅当代数 $R/J$ 在 $k$ 上是有限型的。

## 解答

**a)** 单项式 $m$ 的一次因子删去后所得的全部单项式组成它的下影。由定义 $dA\subset B$ 恰说 $A$ 中每个单项式下影都包含于 $B$，即 $A\subset\delta B$。令 $A=\delta B$ 或 $B=dA$ 即得两包含。补集为理想等价于 $\Delta$ 对任何除子封闭，而删一次因子反复施行便能取任意除子，故等价于 $d\Delta\subset\Delta$。由伴随又等价于 $\Delta\subset\delta\Delta$。

**b)** $\mathcal M(F)$ 中任一单项式的所有除子都只用 $F$，故两种阶梯条件相同。(i) 给 (ii)。若 (ii)，取 $F=\Delta_1$，对每个单项式的变量因子用除子封闭性，得 $\Delta\subset\mathcal M(F)$。反之有限 $F$ 上任意固定次数的单项式只有有限多个，故 (iii) 给 (i)。

**c)** 单项式是线性基，所以 $k(I)$ 为理想且补空间如题。对一般齐次理想 $J$，用题给的反字典单项式序：它是乘法相容的良序（先固定最小可能的最高变量指标，再在该有限变量组内用字典良序）。令 $I$ 为 $J$ 中非零多项式的首项单项式所成集合，向上乘单项式保持首项，故是单项式理想。其补集 $\Delta$ 线性无关模 $J$，否则一条关系的首项在 $I$ 中。对任意单项式，若在 $I$，用相应齐次关系把它改写成较小单项式的组合，良序归纳给 $k(\Delta)$ 张成商。故 $R=J\oplus k(\Delta)$。也可依提示在每个固定次数逐个选最小独立元，得到同一阶梯；若跨全部次数只用自然数步，在无限变量时未必能遍历此良序。

最后，$R/J$ 由一次元生成，故当且仅当一次分量有限维才是有限型：任意有限代数生成组的一次部分只能张成有限维的一次分量；反向取该空间的基即可。一次分量维数为 $|\Delta_1|$，由 b) 等价于所求。

---
