## 题面

**第 22 题**

令 $G$ 为群，$B$ 为 $G$ 的子群。

**a)** 证明下列条件等价：

**(i)** $B \cap gBg^{-1}$ 在 $B$ 中对所有 $g \in G$ 具有有限指数；

**(ii)** 关于 B 的每个双陪集 BgB 都是关于 B 的左陪集的有限并。

更精确地，证明对所有 $g \in G$，指数 $q_{g}$（$B \cap gBg^{-1}$ 在 B 中的指数）等于双陪集 BgB 中所包含的关于 B 的左陪集数。证明 $q_{gh} \leqslant q_{g}q_{h}$ 对所有 $g, h \in G$ 成立。

从现在起假设条件 (i) 和 (ii) 均已满足，并记 k 为可交换环。对 $t \in G/B$（分别对 $t \in B \backslash G/B$），记 $a_{t}$ 为从 G 到 k 的映射，其定义为 $a_{t}(g) = 0$（若 $g \notin t$）且 $a_{t}(g) = 1$（若 $g \in t$）。令 L（分别为 H）为由 $a_{t}$（其中 $t \in G/B$，分别 $t \in B \backslash G/B$）生成的 k-模。

**b)** 证明存在唯一的线性形式 $\mu$，定义在 $\mathbf{L}$ 上，使得 $\mu(a_t) = 1$ 对所有 $t \in \mathbf{G} / \mathbf{B}$ 成立。

**c)** 令 $\varphi \in \mathbf{L}$ 且 $\psi \in \mathbf{H}$。证明对所有 $x \in \mathbf{G}$，映射

$$
\theta_ {x}: y \mapsto \varphi (y) \psi (y ^ {- 1} x)
$$

属于 L，且映射 $\varphi * \psi : x \mapsto \mu(\theta_x)$ 属于 L。此外，若 $\varphi \in H$，则 $\varphi * \psi \in H$。证明映射 $(\varphi, \psi) \mapsto \varphi * \psi$ 使 H 成为 $k$ 上的代数，单位元为 $a_B$，并使 L 成为右 H-模。

代数 $\mathbf{H}$ 称为 $\mathbf{G}$ 关于 $\mathbf{H}$ 的 Hecke 代数，记作 $\mathrm{H}_k(\mathbf{G},\mathbf{B})$。

**d)** 证明对 $t, t' \in B \backslash G / B$，

$$
a _ {t} * a _ {t ^ {\prime}} = \sum_ {t ^ {\prime \prime}} m (t, t ^ {\prime}; t ^ {\prime \prime}) a _ {t ^ {\prime \prime}},
$$

其中，$m(t, t'; t'')$ 是包含于 $t \cap gt'^{-1}$ 的关于 B 的陪集数（对所有 $g \in t''$ 均如此）。

**e)** 令 G 通过左平移作用于 L。证明 H 在 L 上的作用定义了从 H 到由此得到的 G 在 L 上的线性表示的交换子的同构。

$^{*}f$ ) 假设 G 有限，且 k 的特征不整除 G 的阶。证明 $H_{k}(G,B)$ 在 k 上绝对半单（《代数》第 VIII 章，§7，第 5 项）（使用 Maschke 定理（第 V 章，附录）以及《代数》第 VIII 章 §5 第 1 项的命题 3）。

**g)** 假设 G 是拓扑群且 B 是 G 的紧开子群。证明条件 (i) 和 (ii) 得到满足，并且当 k = R 或 C 时，乘积 $\varphi * \psi$ 正是相对于 G 上右 Haar 测度的卷积乘积，其归一化条件为 $\mu(B) = 1$（参见《积分》第 VIII 章，§4，第 5 项）。

## 解答

---
