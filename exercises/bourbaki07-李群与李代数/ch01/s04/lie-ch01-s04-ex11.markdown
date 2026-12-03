## 题面

**第 11 题** ¶

第 4 节的约定除非另有说明均有效。

令 L 为交换环，A 为 L 上的左阿廷代数，γ 为从 A × A 到 L 的映射。在 A 上定义内部复合律$(a, b) \mapsto a * b = ab + \gamma(a, b)ba$。对于 A 的每个子集 E，令$\tilde{E}$表示由 E 生成的 A 的子环（无单位元）。证明若 E 由幂零元组成且关于运算 * 稳定，则$\tilde{E}$是幂零的（即存在 n>0，使得$\tilde{E}^{n} = \{0\}$）。按以下步骤进行：

**1.** 首先设 A 是单环，因此同构于$\mathcal{L}_{\mathrm{D}}(\mathrm{T})$，其中 T 是域 D 上维数为$m$的左向量空间。对$m$作归纳。令$\Phi$为由满足以下条件的子集组成的集合：$\mathrm{F} \subset \mathrm{E}$关于$*$稳定，且$\tilde{\mathrm{F}}$是幂零的。证明$\tilde{\Phi}$具有极大元 M（注意，$\tilde{\mathrm{F}}^m = \{0\}$对所有$\mathrm{F} \in \Phi$都成立）。假设$\tilde{\mathbf{M}} \neq \tilde{\mathbf{E}}$。证明存在$a \in \mathrm{E}$，使得$a \notin \tilde{\mathbf{M}}$，且$t * a \in \tilde{\mathbf{M}}$对所有$t \in \mathbf{M}$都成立（注意，不存在无限序列$(a_n)$，使得$a_n \in \mathrm{E}$、$a_n \notin \mathbf{M}$、$a_n = t_{n-1} * a_{n-1}$，且$t_{n-1} \in \mathbf{M}$）。令 S 为 T 的子空间，它是各个$u(\mathrm{T})$的直和，其中$u \in \tilde{\mathbf{M}}$；证明$S \neq \{0\}$且$S \neq T$，并且$a(S) \subset S$。令 N 为所有$v \in E$中满足$v(S) \subset S$者的集合。利用归纳假设，并把 N 的元素视为在 S 及 T/S 上的作用，证明$N \in \Phi$，从而矛盾。

**2.** 一般情形下，利用 A 的 Jacobson 根基是幂零的这一事实。由此结果得到 Engel 定理的一个新证明。

## 解答

---
