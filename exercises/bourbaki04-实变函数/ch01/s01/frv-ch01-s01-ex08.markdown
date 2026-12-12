## 题面

设 $f$ 是从 $\mathbf{R}$ 到其自身的映射，使得集 $C$（由 $\mathbf{R}$ 中使 $f$ 连续的点组成）在 $\mathbf{R}$ 中稠密，并且 $A$（$C$ 的余集）也稠密。证明集 $D$（由 $C$ 中使 $f$ 右可导的点组成）是瘦集。（对每个整数 $n$，设 $E_n$ 是由这样的点 $a \in \mathbf{R}$ 组成的集：存在两个点 $x, y$，使得 $0 < x - a < 1/n$、$0 < y - a < 1/n$ 并且

$$
\frac {f (x) - f (a)}{x - a} - \frac {f (y) - f (a)}{y - a} > 1.
$$

证明 $E_{n}$ 的内部在 R 中稠密。为此，注意对 R 中每个非空开区间 I 都存在一点 $b \in I \cap A$；证明当 a < b 且 b - a 充分小时有 $a \in E_{n}$。

## 解答

取任一非空开区间 $I$ 和其中不连续点 $b$。存在 $\varepsilon>0$ 及 $t_j\to b$，沿子列可使 $f(t_j)-f(b)$ 恒 $\ge\varepsilon$ 或恒 $\le-\varepsilon$。固定 $a\in I$，使 $0<b-a<\min(1/(2n),\varepsilon/2)$。对充分大的 $j$，$b,t_j$ 均位于 $(a,a+1/n)$。比较差商
$$
\frac{f(t_j)-f(a)}{t_j-a}-\frac{f(b)-f(a)}{b-a}
=\frac{f(t_j)-f(b)}{t_j-a}+(f(b)-f(a))\left(\frac1{t_j-a}-\frac1{b-a}\right).
$$
第二项趋于零，第一项按所选符号给出模严格大于 $1$ 的差（若为负，交换二点）。故在 $b$ 左边充分靠近 $b$ 的整个区间都属于 $E_n$。由 $I$ 任意，$\operatorname{int}E_n$ 稠密。若在 $a$ 有有限右导数，充分短的右差商两两之差不超过 $1$，因而对某个 $n$ 有 $a\notin E_n$。所以 $D$ 包含于列闭无处稠密集 $\mathbf R\setminus\operatorname{int}E_n$ 的并，故瘦。

---
