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

---
