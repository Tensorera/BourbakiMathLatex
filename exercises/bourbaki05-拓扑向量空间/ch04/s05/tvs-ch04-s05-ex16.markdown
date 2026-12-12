## 题面

**a)** 设 $\mathbf{E}$ 为 Banach 空间。对点的无穷序列 $(x_{n})$ （$\mathbf{E}$ 中的），下列性质等价：

$\alpha)$ 通项为 $x_{n}$ 的级数交换收敛（GT, III, § 5, No. 7）。

$\beta)$ 对 $\mathbf{N}$ 的每个子集 I ，由序列 $(x_{n})_{n\in \mathrm{I}}$ 定义的级数收敛（GT, III, § 5, No. 3, 命题 2 与 § 5, 练习 4）。

$\gamma)$ 对每个数的序列 $(\varepsilon_{n})$ （每项等于 1 或 $-1$ ），通项为 $\varepsilon_{n}x_{n}$ 的级数收敛。

$\delta)$ 对每个 $\varepsilon > 0$ ，存在有限子集 $J$ （$N$ 的），使对每个有限子集 $H$ （$N$ 的，与 $J$ 不相交的），有 $\| \sum x_n \| \leqslant \varepsilon$ 。

**b)** 设 $(e_n)$ 为 E 的 Banach 基。下列性质等价：

$\alpha)$ 对每个置换 $\pi$ （$\mathbf{N}$ 的），序列 $(e_{\pi(n)})$ 是 E 的 Banach 基。

$\beta)$ 对每项等于 1 或 -1 的数的序列 $(\varepsilon_{n})$ ，序列 $(\varepsilon_{n}e_{n})$ 是 E 的 Banach 基。

$\gamma)$ 对 E 中每个 $x = \sum_{n=0}^{\infty} \xi_n e_n$ 以及每个序列 $(\eta_n)_{n \in \mathbb{N}}$ （满足 $|\eta_n| \leqslant |\xi_n|$ 对所有 $n$ 成立），通项为 $\eta_n e_n$ 的级数在 E 中收敛。

δ) 对 E 中每个 $x = \sum_{n=0}^{\infty} \xi_n e_n$ 以及每个严格递增序列 $(n_k)_{k \in \mathbf{N}}$ （由整数 $\geqslant 0$ 组成的），通项为 $\xi_{n_k} e_{n_k}$ 的级数在 E 中收敛。

ε) 存在实数 M > 0 ，使对 N 的每个有限子集 J 以及 E 中每个 $x = \sum_{n=0}^{\infty} \xi_{n} e_{n}$ ，有 $\left\|\sum_{n \in J} \xi_{n} e_{n}\right\| \leqslant M \|x\|$ 。

（为证明 $\alpha$ ) 蕴含 $\varepsilon$ )，按 IV, p. 69, 练习 14 的方式论证。为证明 $\beta$ 蕴含 $\gamma$ )，归结到 $\xi_{n}$ 与 $\eta_{n}$ 为实数的情形，并考虑和 $\sum_{n=p}^{q} \langle \eta_{n} e_{n}, x' \rangle$ （对 $x' \in E'$ ）。）

当这些条件满足时，称 $(e_n)$ 为 E 的无条件 Banach 基。c) 假设 $(e_n)$ 是无条件基。证明存在实数 $K > 0$ ，使对每项等于 1 或 -1 的每个序列 $(\varepsilon_n)$ 以及 E 中所有 $x = \sum_{n=0}^{\infty} \xi_n e_n$ ，有 $\| \sum_{n=0}^{\infty} \varepsilon_n \xi_n e_n \| \leqslant M \| x\|$ （方法同 IV, p. 69, 练习 14）。由此推出，对每个

有界的标量序列 $(\lambda_{n})$ 以及 X 中所有 $x = \sum_{n=0}^{\infty} \xi_{n} e_{n}$ ，有

$$
\left\| \sum_ {n = 0} ^ {\infty} \lambda_ {n} \xi_ {n} e _ {n} \right\| \leqslant 2 K \sup _ {n} | \lambda_ {n} |. \left\| \sum_ {n = 0} ^ {\infty} \xi_ {n} e _ {n} \right\|
$$

（论证方式同 $b$ ) 中证明 $\beta$ 蕴含 $\gamma$ 的做法）。

## 解答

**a)** 条件 $\delta)$ 正是有限部分和网的 Cauchy 判据，故由完备性给出交换收敛，也同时给出每个子级数的收敛。若 $\delta)$ 不成立，可以递归选取前后分离的有限指标块 $H_k$，使各 $H_k$ 上的向量和范数大于同一个 $\varepsilon>0$。并集上的子级数之部分和在连续两个块边界处相差大于 $\varepsilon$，不能收敛，故 $\beta)\Rightarrow\delta)$。若 $\alpha)$ 理解为所有重排收敛到同一和，同样可以把这些 $H_k$ 在一个排列中逐块连续排入，并将未列出的指标逐个插入。这种排列不能收敛，所以也有 $\alpha)\Rightarrow\delta)$。最后，符号乘子为两个子集示性函数的差，子集示性函数又为常数 $1$ 与符号乘子的半和。用全级数与子级数收敛便得 $\beta)\Leftrightarrow\gamma)$。

**b)** 印本 IV.70 页的 $\beta)$ 按字面自动满足。若 $(e_n)$ 是基，则 $(\varepsilon_ne_n)$ 总是基，因为只需把每个基坐标同样乘 $\varepsilon_n$。正确条件应为：对于每个 $x=\sum_n\xi_ne_n$ 及每列符号 $\varepsilon_n$，保留原坐标的级数 $\sum_n\varepsilon_n\xi_ne_n$ 也收敛。按原字面，全组条件不等价。例如 $c_0$ 中的求和基 $s_n=\sum_{k=0}^n e_k$ 是基，系数为 $x_n-x_{n+1}$，其截断的误差由 $\sup_{k>n}|x_k|$ 控制。对 $x_n=(-1)^n/(n+1)$，选择所有偶数指标的系数，所得子级数的第一坐标发散，故该基非无条件。

依修正后的条件，a) 立即给出 $\beta)$ 与 $\delta)$ 的等价。各基坐标泛函连续，故在任何重排的收敛展开中，系数必须是原坐标。因此 $\alpha)$ 等价于每个 $x$ 的展开交换收敛，也由 a) 等价于 $\delta)$。

若 $\delta)$ 成立，由 a) 的 Cauchy 判据，对每个 $x$，各有限部分投影 $P_Jx=\sum_{n\in J}\xi_ne_n$ 一致有界。各 $P_J$ 连续，Banach–Steinhaus 得 $\sup_J\|P_J\|<\infty$，即 $\varepsilon)$。由 $\varepsilon)$ 可得到 $\gamma)$。令 $\lambda_n=\eta_n/\xi_n$（$\xi_n=0$ 时取零），则 $|\lambda_n|\le1$。对任意有限块 $H$，实数乘子的和 $\sum_{n\in H}\lambda_n\xi_ne_n$ 是该块上符号乘子和的凸组合。符号和是两个不交的子集部分和的差，每个部分和的范数至多 $M\|x\|$。复数乘子分别对实部和虚部作相同估计。因此这些乘子的有限块和以一个统一常数乘 $\|x\|$ 控制。将此作用于 $x$ 的截断尾部，尾部范数趋零，所以乘后的部分和是 Cauchy 序列，给出 $\gamma)$。最后 $\gamma)\Rightarrow\delta)$ 取 $0,1$ 乘子即可。

**c)** 取 $\varepsilon)$ 的常数 $M$。任意有限符号和是两个有限子集和的差，故范数至多 $2M\|x\|$。已知无条件收敛，取极限得到全符号和有统一界 $K\|x\|$，例如 $K=2M$。对有限块上的实乘子，当 $\sup|\lambda_n|\le1$ 时，它们是符号向量的凸组合，故仍受 $K$ 界控制。复乘子分别取实、虚部，得到 $2K$ 界。先应用于有限截断，再用 b) 的收敛性取极限，最后按 $\sup_n|\lambda_n|$ 缩放，就得到题给不等式。

---
