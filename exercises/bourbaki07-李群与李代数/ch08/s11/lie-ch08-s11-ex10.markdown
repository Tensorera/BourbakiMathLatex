## 题面

**第 10 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

假设 $\mathfrak{g}$ 是可分裂半单的。令 $(x,h,y)$ 为一个 $\mathfrak{sl}_2$ 三元组，位于 $\mathfrak{g}$ 中。

**a)** 证明存在一个分裂嘉当子代数 $\mathfrak{h}$，它含于 $\mathfrak{g}$ 且包含 $h$。（使用§3的习题10 b)。）

**b)** 取 $\mathfrak{h}$ 如 $a$ )。证明 $h \in \mathfrak{h}_{\mathbf{Q}}$，且存在 $\mathrm{R}(\mathfrak{g}, \mathfrak{h})$ 的基 B，使得 $\alpha(h) \in \{0, 1, 2\}$ 对所有 $\alpha \in \mathrm{B}$ 成立（参见命题5）。元素 $x$ 属于 $\mathfrak{g}$ 的由诸 $\mathfrak{g}^{\alpha}$（$\alpha \in \mathrm{B}$）生成的子代数。

**c)** 由 a)、b) 以及 Jacobson–Morozov 定理，给出“g 的每个幂零元素都含于某个 Borel 子代数”的一个新证明（参见§10定理1的推论2）。

## 解答

**(a)** 将 $\mathfrak g$ 限制为三元组生成的 $\mathfrak{sl}_2$-模。每个简单模的 $h$-作用在 $k$ 上可对角化且本征值为整数，故 $kh$ 是由可对角化元素组成的交换子代数。由 §3 第 10 题（b），它包含于一个分裂 Cartan 子代数 $\mathfrak h$。

**(b)** 对所有根 $\alpha$，$\alpha(h)\in\mathbb Z$，而根基对偶基由既约 Cartan 矩阵在 $\mathbb Q$ 上求逆得到，所以 $h\in\mathfrak h_\mathbb Q$。取正室使 $h$ 在其闭包中。按命题 5，各简单根的值属于 $\{0,1,2\}$。由于 $[h,x]=2x$，$x$ 只能有值为 $2$ 的根分量。这些根均为正，故 $x$ 在正根幂零代数内，而该代数由简单根空间生成。

**(c)** 对非零幂零元先由 Jacobson–Morozov 定理扩成三元组，再用（a）、（b）把它放入某一正根幂零代数，因而放入相应的 Borel。零当然也在任一 Borel 内。

---
