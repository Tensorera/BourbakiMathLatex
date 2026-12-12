## 题面

¶ 设 X 是一个可度量化空间，βX 是它的斯通–切赫紧化（§ 1，习题 7），d 是与 X 的拓扑相容的一个有界度量。对每个 x ∈ X，令 f\_x(y) 表示把 y → d(x, y) 连续地扩张到 βX 上所得的实值函数。

a) 证明 $f_{x}(z) + f_{y}(z) \geqslant d(x, y)$ 对所有 $x$ 、$y$ ∈ $\mathbf{X}$ 及 $z$ ∈ $\beta \mathbf{X}$ 成立。对每个 $y \in \beta \mathbf{X}$ （异于 $x \in \beta \mathbf{X}$ ），证明 $f_{x}(y) > 0$ 。b) 证明若 $\mathbf{X}$ 关于度量 $d$ 是完备的，则 $\mathbf{X}$ 是 $\beta \mathbf{X}$ 中一个开集序列的交。[考虑集合 $G_{n}$ ，它由所有满足下列条件的 $y \in \beta \mathbf{X}$ 组成：$f_{x}(y) < 1 / n$ 对至少一个点 $x \in \mathbf{X}$ 成立，并利用 a) 证明 $\mathbf{X} = \bigcap_{n=1}^{\infty} G_{n}$ 。]

b) 反之，证明若 X 是一个开集序列 $G_{n}$ （含于 $\beta X$ ）的交，则 X 上存在一个度量 $d'$ ，它与 X 的拓扑相容，且 X 关于它是完备的。[只需考虑 $X \neq \beta X$ 的情形，注意 $\beta X - X$ 是紧集组成的一个族 $F_{n} = \beta X - G_{n}$ 的并；对每个 n，令 $g_{n}(x) = \inf_{y \in F_{n}} f_{x}(y)$ ，并利用 a) 证明 $g_{n}(x) > 0$ 对所有 $x \in X$ 成立，且 $g_{n}$ 在 X 上连续。证明的结尾按 § 1，习题 16 b) 的方式进行。]

## 解答

以下将题面中重复的第二个 b) 记为 **c)**。函数 $f_x$ 的下标始终是 $x\in X$。

**a)** 三角不等式在稠密子集 $X$ 上给出 $d(x,y)\le f_x+f_y$，故延拓至 $\beta X$。又对 $p\ne x$，取 $\beta X$ 中 $x$ 的邻域 $O$，使得 $p\notin\bar O$。某个 $d$-球 $B(x,\epsilon)$ 包含于 $O\cap X$，故 $f_x\ge\epsilon$ 在 $X\setminus O$ 上，也在 $p$ 上（$p$ 位于其闭包内）。所以 $f_x(p)>0$。同样由稠密性得到
\[
|f_x(p)-f_y(p)|\le d(x,y).
\]

**b)** 令 $G_n=\bigcup_{x\in X}\{p:f_x(p)<1/n\}$，为包含 $X$ 的开集。对 $p\in\bigcap_nG_n$，取 $x_n\in X$ 使 $f_{x_n}(p)<1/n$。a) 给出 $d(x_n,x_m)<1/n+1/m$，故 $x_n$ 趋于某点 $x\in X$。上式给出 $f_x(p)=0$，再由 a) 得 $p=x$。因此交恰为 $X$。

**c)** 若 $X=\bigcap_n G_n$，置 $F_n=\beta X\setminus G_n$，忽略空的 $F_n$。对 $x\in X$ 取 $g_n(x)=\min_{p\in F_n}f_x(p)$；紧性和 a) 保证取到严格正的最小值。最后一个不等式还表明 $|g_n(x)-g_n(y)|\le d(x,y)$。定义
\[
d'(x,y)=d(x,y)+\sum_n 2^{-n}\min(1,|g_n(x)^{-1}-g_n(y)^{-1}|).
\]
这是相容度量，因为每项连续且尾项一致可控，并且 $d'\ge d$。若 $(x_k)$ 是 $d'$-柯西列，则它 $d$-柯西，且每列 $(1/g_n(x_k))_k$ 在 $\mathbb R$ 中柯西，从而 $g_n(x_k)$ 有正下界。取 $(x_k)$ 在紧空间 $\beta X$ 中的聚点 $p$。对每个固定 $k$，连续性使 $f_{x_k}(p)$ 不超过 $\sup_{j\ge k}d(x_k,x_j)$，因为 $p$ 属于 $\{x_j:j\ge k\}$ 的闭包。因此 $f_{x_k}(p)\to0$；若 $p\in F_n$ 则 $g_n(x_k)\le f_{x_k}(p)$，矛盾。所以 $p\in X$。由 a) 此时 $d(x_k,p)=f_{x_k}(p)\to0$，再由相容性也关于 $d'$ 收敛。故 $d'$ 完备；若所有 $F_n$ 空，这一证明直接给出原度量完备。

---
