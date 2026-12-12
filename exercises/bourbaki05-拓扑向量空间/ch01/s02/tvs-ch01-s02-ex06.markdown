## 题面

设 K 是把 $Q^{2}$ 的通常拓扑转移到域 $\mathbf{Q}(\sqrt{2})$ 上（经由映射 $(x, y) \mapsto x + y\sqrt{2}$）而得到的拓扑除环。

**a)** 设 $\mathbf{E}$ 是集合 $\mathbf{Q}(\sqrt{2})$，带其 $\mathbf{K}$ 上的向量空间结构以及由 $\mathbf{R}$ 的拓扑诱导的拓扑。证明 $\mathbf{E}$ 是一个 Hausdorff 拓扑向量空间，在 $\mathbf{K}$ 上的维数为 1，但它不同构于 $\mathbf{K}_s$。

**b)** 设 $\mathbf{F}$ 是拓扑向量空间 $\mathbf{E} \times \mathbf{E}$（在 $\mathbf{K}$ 上）；在 $\mathbf{F}$ 中，超平面 $\mathbf{E} \times \{0\}$ 是闭的，但不存在连续线性型 $f$（在 $\mathbf{E} \times \mathbf{E}$ 上），使该超平面由方程 $f(x) = 0$ 给出。

## 解答

**a)** 第一实嵌入 $K\to\mathbf R$ 连续，且 $\mathbf E$ 带实数子空间拓扑，故标量作用连续。但取有理数 $q_n\to-\sqrt2$，则 $q_n+\sqrt2\to0$ 在 $E$ 中成立，而 $K$ 的第二个有理坐标恒为 $1$。所以恒等映射的逆不连续，其他线性同构只差一个非零标量，亦不可能双连续。

**b)** 第一因子乘 $\{0\}$ 显然闭。若它是连续非零线性型的核，把该线性型限制到第二轴，得到非零连续线性映射 $E\to K$。这必是乘某个非零常量，其连续性与 a) 矛盾。

---
