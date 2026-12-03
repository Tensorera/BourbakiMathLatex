## 题面

设 M 为一个 $\pi$ -准素模，设N是M的一个子模，其非零元素在M中的高均为 $\leqslant h$ 。

a) 设 P 是 M 的一个纯子模，使得 $P(\pi) \subset N(\pi)$ 且 $P(\pi) \neq N(\pi)$ 。设 a 是 $N(\pi)$ 中不属于 $P(\pi)$ 的一个元素，并设 $x_{0}$ 为 $a + P(\pi)$ 中的一个元素，其在 M 中的高度 k 尽可能大；设 $x_{0} = \pi^{k} y_{0}$ 。证明和 $P + Ay_{0}$ 是直和，并且是 M 的一个纯子模。

b) 设 B 是 M 的一个拟自由子集，使得若 P 是由 B 生成的纯子模，则 $\mathrm{P}(\pi) \subset \mathrm{N}(\pi)$ 。证明存在 M 的一个拟自由子集 $C \supset B$ ，使得若 Q 是由 C 生成的 M 的纯子模，则 $\mathrm{Q}(\pi) = \mathrm{N}(\pi)$ （应用 Zorn 引理，利用 a)）。

## 解答

a) 写 $S[\pi]=\ker(\pi:S\to S)$。陪集 $a+P[\pi]$ 完全位于 $N[\pi]$，且不含零，因高度有界，可选所述最大高度 $k$。$y_0$ 恰有阶 $\pi^{k+1}$。若 $Ay_0\cap P$ 非零，则含其唯一极小非零子模 $Ax_0$，与 $x_0\notin P$ 矛盾。

对 $0\le j\le k$，假如 $\pi^j y_0+p\in\pi^{j+1}M$，$p\in P$，乘以 $\pi^{k-j}$ 得 $x_0+\pi^{k-j}p\in\pi^{k+1}M$，从而 $\pi^{k-j+1}p\in P\cap\pi^{k+2}M=\pi^{k+2}P$。取 $q\in P$ 使 $\pi^{k-j+1}p=\pi^{k+2}q$，则 $\pi^{k-j}p-\pi^{k+1}q\in P[\pi]$。所以 $a+P[\pi]$ 中出现了 $\pi^{k+1}M$ 的元素，与 $k$ 的定义矛盾。乘与 $\pi$ 互素的单位算子得同一结论适用于任意单位倍的 $\pi^jy_0$。因此 $p+y\in (P+Ay_0)\cap\pi^rM$ 蕴含 $y\in\pi^rAy_0$，再由 $P$ 纯得 $p\in\pi^rP$。

b) 在包含 $B$ 且生成子模 $Q$ 满足 $Q[\pi]\subseteq N[\pi]$ 的拟自由集合间用 Zorn 引理；链的并仍满足条件。若极大元的 $Q[\pi]$ 未覆盖 $N[\pi]$，a) 添加一个循环直因子，其被 $\pi$ 消去部分生成于 $x_0\in N[\pi]$；纯直和保证添加后仍拟自由，矛盾。

---
