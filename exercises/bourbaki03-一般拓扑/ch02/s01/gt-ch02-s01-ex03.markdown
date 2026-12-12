## 题面

\* 设 V 是 R 上加法一致结构中由所有对 $(x, y)$（满足 $|x - y| \leqslant 1$ 或 $xy \geqslant 1$ 的）组成的一致邻域。证明 V 在 $R \times R$ 中是闭的，但若 A 表示由所有整数 $n \geqslant 2$ 组成的 R 的（闭）子集，则 $V(A)$ 在 $R$ 中不是闭的。*

## 解答

$V$ 是两个闭集 $\{|x-y|\le1\}$、$\{xy\ge1\}$ 的并，故在乘积中闭，且含通常的一致邻近集。$A=\{2,3,\ldots\}$ 闭。对 $a\in A$，若 $|a-y|\le1$ 则 $y\ge1$，若 $ay\ge1$ 则 $y>0$，所以 $V(A)\subseteq(0,\infty)$。反之任给 $y>0$，取整数 $a\ge\max(2,1/y)$ 即有 $ay\ge1$。因此 $V(A)=(0,\infty)$ 不闭。

---
