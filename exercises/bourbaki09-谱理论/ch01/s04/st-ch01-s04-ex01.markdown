## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 $n \geqslant 1$ 为整数，且 $A = \mathcal{L}(\mathbf{C}^{n})$。设 $\alpha \in C$，并设 $x \in A$ 为一个元素，它相对于 $C^{n}$ 的典范基的矩阵是 n 阶、以 $\alpha$ 为特征值的 Jordan 矩阵。x 的谱化为 $\alpha$。

**a)** 对 $f \in \mathcal{O}(\{\alpha\})$，计算相对于 $\mathbf{C}^n$ 的典范基、表示 $f(x)$ 的矩阵。

设 $m \geqslant 1$ 为整数。设 $B_{m}$ 为 $C^{m}$ 类函数在 $\alpha$ 的一个邻域中的芽所成的幺 Banach 代数，赋以 $C^{m}$ 一致收敛拓扑（VAR，R2，§12）。

**b)** 存在一个从 $B_{m-1}$ 到 A 的连续幺代数态射 $\varphi(z)=x$，其中 $z\in B_{m-1}$ 是 C 的恒等函数在 $\alpha$ 处的 m−1 阶芽。

**c)** 不存在连续幺代数态射 $\varphi$，从 $B_m$ 到 A，使 $\varphi(z) = x$，其中 $z \in B_m$ 是 $\mathbf{C}$ 的恒等函数的芽。

## 解答

写 $N=x-\alpha 1$，则 $N^n=0$，而 $N^{n-1}\ne0$。

**a)** Taylor 展开及全纯演算给出
$$
f(x)=\sum_{k=0}^{n-1}\frac{f^{(k)}(\alpha)}{k!}N^k.
$$
即通常取 Jordan 块的超对角线为 $1$ 时，第 $k$ 条超对角线恒为 $f^{(k)}(\alpha)/k!$，下三角为零。

**b)、c)** 法文印本也将 $n$ 与 $m$ 各自任意给定；依其所说 $B_r$ 为 $r$ 阶 jet 代数，存在所求态射的正确充要条件是 $n\le r+1$。因为在 $B_r$ 中 $(z-\alpha)^{r+1}=0$，其像必须满足 $N^{r+1}=0$。反过来，若 $n\le r+1$，取实可微函数的 Taylor jet 中纯 $z-\alpha$ 各项，把 $\bar z-\bar\alpha$ 送到 $0$，把 $z-\alpha$ 送到 $N$。具体地，
$$
[f]\longmapsto\sum_{k=0}^{n-1}\frac{\partial_z^k f(\alpha)}{k!}N^k ,
\qquad \partial_z=(\partial_{\operatorname{Re}z}-i\partial_{\operatorname{Im}z})/2.
$$
它是连续幺代数态射，由 Leibniz 公式及 $N^n=0$ 即可验证，并将 $z$ 送到 $x$。因此 b) 当且仅当 $n\le m$ 成立，c) 的不存在断言当且仅当 $n>m+1$ 成立，两者按题面不能同时成立。

---
