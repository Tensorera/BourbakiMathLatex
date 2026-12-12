## 题面

**a)** 设 X 是 R 的区间 [0,1] ；试证：若 $(a_k)_{1 \leqslant k \leqslant n}$ 是 X 中两两不同元素的任意有限序列，则 $n$ 个函数 $|x - a_k|$ （ $1 \leqslant k \leqslant n$ ）线性无关。由此推出：连续函数 $|x - y|$ （定义在 $X \times X$ 上）不是 $\sum_{i=1}^{n} u_i(x)v_i(y)$ 的形式，其中诸 $u_i$ 与 $v_i$ 连续。

**b)** 对每个测度 $\mu \in \mathcal{M}(\mathrm{X};\mathbf{C})$ ，令 $\mathbf{f}_{\mu}(y) = \int |x - y| d\mu(x)$ 。试证：线性映射 $\mu \mapsto \mathbf{f}_{\mu}$ （从 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 到 $\mathcal{C}(\mathrm{X};\mathbf{C})$ 中）是单射，其像是 $\mathcal{C}(\mathrm{X};\mathbf{C})$ 的一个稠密线性子空间 L ，且对于 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 与 L 上的赋范空间拓扑连续但非双连续。（注意 L 包含常函数与分段线性函数。）

**c)** 设 $u_{i}$ ( $1 \leqslant i \leqslant m$ ) 是任意的 $m$ 个函数（属于 $\mathcal{C}(\mathrm{X};\mathbf{C})$ ），设 $V$ 是 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 中与诸 $u_{i}$ 正交的线性子空间，因而其余维数 $\leqslant m$ （在 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 中）。试证：若 $B$ 是测度 $\mu$ （在 $X$ 上）所成的满足 $\| \mu \| \leqslant 1$ 的集，则存在测度 $\mu \in B$ 与 $\nu \in V$ 使 $\int \mathfrak{f}_{\mu}(y)d\nu(y)$ 可任意大（利用 $b$ ）。由此推出：若 $B$ 、$\mathcal{M}(X; \mathbf{C})$ 及 $\mathcal{M}(X \times X; \mathbf{C})$ 均赋以淡拓扑，则映射 $(\mu, \nu) \mapsto \mu \otimes \nu$ （从 $B \times \mathcal{M}(X; \mathbf{C})$ 到 $\mathcal{M}(X \times X; \mathbf{C})$ 中）不连续。

## 解答

**(a)** 假若有限线性组合恒为零，在每个内部折点 $a_k$ 处比较左右斜率，跳跃是该项系数的两倍，故所有内部折点的系数为零。余下只可能是 $|x-0|=x$、$|x-1|=1-x$，二者线性无关。若核 $|x-y|$ 有所给有限张量分解，所有 $y=a_k$ 的切片都在同一个有限维张成中；取超出其维数的互异点，违反上述独立性。

**(b)** 若 $f_\mu=0$，则 $\mu$ 消去所有 $|x-a|$ 的张成。该张成含 $1,x$ 及各折点的折线函数，故含所有分段线性函数，一致稠密，于是 $\mu=0$。像包含这同一张成，因为点测度的像就是这些函数；故稠密。由 $|x-y|\le1$，$\|f_\mu\|_\infty\le\|\mu\|$；反向不连续，因为 $\mu_n=\delta_0-\delta_{1/n}$ 范数恒为 $2$，而由绝对值的 Lipschitz 性 $\|f_{\mu_n}\|_\infty\le1/n$。

**(c)** 像 $L$ 无限维，故可取 $\mu$ 使 $f_\mu$ 不在有限维闭子空间 $\operatorname{span}(u_i)$，再缩放使 $\mu\in B$。Hahn–Banach 在连续函数空间上给一个消去该子空间但不消去 $f_\mu$ 的线性形式，亦即 $\nu\in V$。把 $\nu$ 放大即得任意大的积分。进一步，任何 $B$ 在零处的淡邻域仍允许把该非零 $\mu$ 再缩放入内；任一第二因子的淡零邻域包含某个这样的 $V$（取其有限测试）。故对目标测试函数 $|x-y|$ 的作用不可能在这两个邻域的积中一致小，乘积映射在零点不联合淡连续。

---
