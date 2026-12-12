## 题面

**a)** 设 E 是一个桶型空间，$(C_n)$ 是凸的、均衡的集的递增序列，使得 $E = \bigcup_{n} C_n$ 。设 U 是一个凸的、均衡的且吸收的集，使得对每个 n，

$U \cap C_{n}$ 在 $C_{n}$ 中闭。证明 U 是 E 中 0 的一个邻域。（证明 $\overline{U} \subset 2U$ ，为此考虑 U 上的一个滤子 $\mathfrak{F}$ （收敛于一点 $x \in E$ ）并应用习题 12, c)。）

**b)** 设 $\mathrm{E}$ 是一个桶型空间，$(\mathrm{E}_n)$ 是 $\mathbf{E}$ 的子空间的递增序列，使得 $\mathrm{E} = \bigcup_{n} \mathrm{E}_n$ 。

证明：若 $\mathbf{U}$ 是 $\mathbf{E}$ 的一个子集，使得 $\mathbf{U} \cap \mathbf{E}_n$ 是 $\mathbf{E}_n$ 中的一个桶（对每个 $n$ ），则 $\mathbf{U}$ 是 $\mathbf{E}$ 中 0 的一个邻域。特别地，$\mathbf{E}$ 是序列 $(\mathbf{E}_n)$ 的严格归纳极限（II, 第 33 页）。

## 解答

**a)** 设 $x\in\overline U$，取 $U$ 中收敛到 $x$ 的滤子，在 $E$ 上看成含集合 $U$ 的 Cauchy 滤子。令 $A_n=U\cap C_n$。这些集凸、均衡、递增，并集为吸收集 $U$。用练习 12 c) 证明中的一般形式，存在 $N$，使该滤子的每个成员 $M$ 加任意零邻域 $W$ 均遇到 $2A_N$。因滤子收敛到 $x$，这蕴含 $x\in\overline{2A_N}$，即 $x/2\in\overline{A_N}$。取 $k\ge N$ 使 $x/2\in C_k$。由 $A_N\subset U\cap C_k$ 且后者在 $C_k$ 中闭，得 $x/2\in U$。因此 $\overline U\subset2U$。$\overline U$ 是桶，故为邻域，继而 $U$ 是邻域。

**b)** 给定的 $U$ 是其各截取的递增并，故凸、均衡且吸收。取 $C_n=E_n$ 应用 a)，得 $U$ 是零邻域。接着给 $E$ 赋使各 $E_n$ 的典范入射连续的最终局部凸拓扑。它细于给定拓扑。最终拓扑的闭凸均衡零邻域与每个 $E_n$ 的交都是原 $E_n$ 中的桶，故由上文它们是给定拓扑的零邻域。于是两拓扑相同，且每个 $E_n$ 本来就赋诱导拓扑，因此这是严格归纳极限。

---
