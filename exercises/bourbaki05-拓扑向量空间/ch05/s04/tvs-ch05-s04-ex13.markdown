## 题面

设 E 是一个希尔伯特空间，G 是 E 的希尔伯特空间结构的全体自同构组成的群的一个子群。令 $E^{G}$ 为 E 中由在 G 下不变的所有向量组成的闭向量子空间，p 为从 E 到 $E^{G}$ 上的正交投影算子。

**a)** 证明 $\mathbf{E}^{\mathrm{G}}$ 在 $\mathbf{E}$ 中的正交补是由向量 $s.x - x$（其中 $s$ 取遍 $\mathbf{G}$ 且 $x \in \mathbf{E}$）生成的闭向量子空间。

**b)** 设 $\mathbf{H}$ 是 $\mathbf{E}$ 的一个在 $\mathbf{G}$ 下稳定的非空闭凸子集。证明 0 到 $\mathbf{H}$ 上的投影属于 $\mathbf{E}^{\mathrm{G}}$。

**c)** 假设 H 是 E 中一点 x 的轨道的闭凸包，令 a 为 0 到 H 上的投影。证明 $a = p(x)$，且 $H \cap E^{G}$ 缩为点 a（「Birkhoff-Alaoglu 定理」）。（注意 x - a 包含在 $E^{G}$ 的正交补中。）

**d)** 假设 G 由 E 的一个自同构 $u$ 生成。证明 $p(x) = \lim_{n\to \infty}\frac{1}{n + 1}\sum_{j = 0}^{n}u^{j}(x)$

对所有 $x \in \mathrm{E}$ 成立（若 $y_{n} = \frac{1}{n + 1} \sum_{j=0}^{n} u^{j}(x)$，注意序列 $(y_{n})$ 有一个弱极限点 $a$，且 $u(a) = a$，然后利用 $c$ )。

**e)** 假设 $G$ 是一个同态 $t \mapsto u_t$（从 $\mathbf{R}$ 到 $E$ 的自同构群上的）的像，使得对所有 $x \in E$，$t \mapsto u_t \cdot x$ 是一个从 $\mathbf{R}$ 到 $E$ 中的连续映射。证明

$p(x) = \lim_{T \to \infty} \frac{1}{T} \int_{0}^{T} u_t \cdot x \, dt$

对所有 $x \in E$ 成立。

**f)** 假设存在一个元素 $x \neq 0$（属于 $\mathbf{E}$）和一个数 $\alpha$，使得 $0 < \alpha < 1$ 且 $\| s.x - x\| \leqslant \alpha \| x\|$ 对所有 $s \in \mathbf{G}$ 成立。证明 $\mathrm{E}^{\mathrm{G}} \neq \{0\}$（利用 $c$）。

## 解答

---
