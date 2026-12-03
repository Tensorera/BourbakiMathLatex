## 题面

设 X 为无限集。设 G 为 $S_{X}$ 的由具有以下性质的置换 $\sigma$ 组成的子群：存在 X 的一个有限子集 $Y_{\sigma}$，使得 $\sigma x = x$ 对 $x \in X - Y_{\sigma}$ 成立，且 $\sigma$ 在 $Y_{\sigma}$ 上的限制是偶的。

(a) 证明 G 是一个非交换单群。证明 G 的每个生成 G 的子集都与 X 等势。

(b) 证明每个有限群都同构于 G 的一个子群（利用以下事实：$S_{n}$ 同构于 $A_{n+2}$ 的一个子群）。

## 解答

**(a)** 对有限子集 $Y\subset X$，把 $\mathfrak A_Y$ 中的置换延拓为在 $X\setminus Y$ 上的恒等置换。偶性不随增添不动点而变，故 $G$ 是这些 $\mathfrak A_Y$ 的并。它含有如 $(abc)$、$(abd)$ 这样不交换的三轮换，其中 $a,b,c,d$ 互异，因而非交换。

设 $N\lhd G$ 非平凡，取 $g\in N\setminus\{e\}$。给定任意 $h\in G$，取有限 $Y\subset X$，使其含有 $g,h$ 的支集且 $|Y|\geqslant5$。则 $N\cap\mathfrak A_Y$ 是 $\mathfrak A_Y$ 的正规子群，且包含 $g$。由第 16 题，$\mathfrak A_Y$ 单，所以 $N\cap\mathfrak A_Y=\mathfrak A_Y$，从而 $h\in N$。因此 $N=G$。

设 $S$ 生成 $G$。若点 $x$ 不在任何 $s\in S$ 的支集中，则所有由 $S$ 生成的置换都固定 $x$，但 $G$ 中有移动 $x$ 的三轮换。所以 $X$ 是 $S$ 中元素的有限支集之并。由于 $X$ 无限，$S$ 必无限，且 $|X|\leqslant |S|\cdot\aleph_0=|S|$。另一方面，无限集合 $X$ 的有限子集数为 $|X|$，每个有限子集上只可能有有限个置换，所以 $|G|\leqslant|X|$。于是 $|S|=|X|$。

**(b)** 阶为 $n$ 的任一有限群通过左正则作用嵌入 $\mathfrak S_n$。取两个额外的点及交换这两点的对换 $\tau$。把 $\pi\in\mathfrak S_n$ 送到 $\pi\tau^{\epsilon(\pi)}$，其中 $\epsilon(\pi)=0$ 或 $1$ 表示 $\pi$ 的奇偶性。两因子的支集不交，且 $\epsilon$ 模 $2$ 可加，所以这是到 $\mathfrak A_{n+2}$ 的同态。限制到前 $n$ 个点可恢复 $\pi$，故它单射。在 $X$ 中任选 $n+2$ 个点，就可把 $\mathfrak A_{n+2}$ 嵌入 $G$，从而得到所求。

---
