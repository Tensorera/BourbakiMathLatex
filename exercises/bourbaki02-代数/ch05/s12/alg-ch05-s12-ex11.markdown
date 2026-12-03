## 题面

设 $f$ 是 $\mathbf{Z}[\mathbf{X}]$ 中的首一多项式，在 $\mathbf{Q}[\mathbf{X}]$ 中不可约，并设 $p$ 是一个素数，使得 $\vec{f}$ —— $f$ 在 $\mathbf{F}_p[\mathbf{X}]$ 中的典范像 —— 是一个无重根的多项式。若 $\Gamma$ （相应地 $\vec{\Gamma}$ ）是多项式 $f$ （相应地 $\vec{f}$ ）在 $\mathbf{Q}$ （相应地 $\mathbf{F}_p$ ）上的伽罗瓦群，试给出从 $\Gamma$ 的一个子群到 $\vec{\Gamma}$ 之上的一个同构。由此推出：若 $\vec{f} = g_1g_2\ldots g_r$ ，其中各 $g_j$ 在 $\mathbf{F}_p[\mathbf{X}]$ 中不可约，且 $g_j$ 的次数为 $n_j$ （从而 $f$ 的次数为 $n = n_1 + n_2 + \dots + n_r$ ），则群 $\Gamma$ 作为 $\mathfrak{S}_n$ 的子群，包含一个由支集两两不相交的循环组成的乘积 $\sigma_1\sigma_2\ldots\sigma_r$ ，其中 $\sigma_j$ 的阶为 $n_j$ ，$1\leqslant j\leqslant r$ （参见 I，第 62 页）。

推广到 f 不是首一多项式、但其首项系数不被 p 整除的情形。

## 解答

设 $\bar f$ 的分裂域为 $\mathbf F_{p^h}$。取一个首一多项式 $g\in\mathbf Z_p[X]$，其模 $p$ 像是在 $\mathbf F_p$ 上生成 $\mathbf F_{p^h}$ 的元素的极小多项式。在某个 $\mathbf Q_p$ 的代数闭包中取 $g$ 的根 $\omega$，令 $U=\mathbf Q_p(\omega)$。$\omega$ 整，且剩余域包含 $\mathbf F_{p^h}$，所以比较 $[U:\mathbf Q_p]\le h$ 与剩余次数，得 $[U:\mathbf Q_p]=h$ 且剩余域就是 $\mathbf F_{p^h}$。由 Hensel 引理，$g$ 的 $h$ 个剩余根在 $U$ 内各有唯一的提升为根，故 $U/\mathbf Q_p$ 为伽罗瓦扩张。作用在 $\omega$ 及其剩余元上说明约化同态把其群同构到 $\operatorname{Gal}(\mathbf F_{p^h}/\mathbf F_p)$。

由无重根假设，$\bar f$ 的各根在 $U$ 内也各有唯一的 $f$ 根提升。把 $f$ 在 $\mathbf Q$ 上的分裂域 $L$ 认作这些提升生成的子域。每个 $U/\mathbf Q_p$ 自同构都限制为 $L/\mathbf Q$ 自同构，且限制是单射，因为这些根的剩余元生成 $\mathbf F_{p^h}$。因此所得子群经约化同构到 $\vec\Gamma$。提升剩余域 Frobenius 后，在 $f$ 的根上的置换与 Frobenius 在 $\bar f$ 的根上的置换相合，后者在每个不可约因子的根上是一个 $n_j$ 次循环。

若 $f$ 非首一，令 $a$ 为其首项系数，取 $F(Y)=a^{n-1}f(Y/a)$。$F$ 是首一整系数多项式，通过 $Y=aX$ 的根变换与 $f$ 有相同的分裂域和置换表示。$p\nmid a$ 保证模 $p$ 后该变换仍可逆，保持各因子次数和无重根性质，故应用首一情形。

---
