## 题面

设 $\mathbf{E}$ 是希尔伯特空间，$(x_{n})$ 是 $\mathbf{E}$ 中弱收敛于一点 $a$ 的点序列。对每个 $y \in \mathbf{E}$，我们置

$$
d (y) = \lim _ {n \rightarrow \infty} \inf \| x _ {n} - y \| \quad \text { and } \quad D (y) = \lim _ {n \rightarrow \infty} \sup \| x _ {n} - y \|.
$$

证明 $d(y)^2 = d(a)^2 + \| y - a\|^2$ 与 $\mathrm{D}(y)^2 = \mathrm{D}(a)^2 + \| y - a\|^2$。若 $\alpha$ 与 $\beta$ 是满足 $0 \leqslant \alpha \leqslant \beta$ 的两个实数，给出使 $d(a) = \alpha$ 且 $\mathrm{D}(a) = \beta$ 的例子。

## 解答

展开
$$
\|x_n-y\|^2=\|x_n-a\|^2+\|y-a\|^2-2\Re\langle x_n-a,y-a\rangle.
$$
最后一项因弱收敛趋零；对平方范数取上下极限，分别给出两式。例取 $a=0$ 及 Hilbert 空间中的正交单位列 $(e_n)$，并令 $x_{2j}=\alpha e_{2j}$，$x_{2j+1}=\beta e_{2j+1}$。它弱趋零，范数的下上极限正是指定的 $\alpha,\beta$。

---
