## 题面

在下面的习题中，所有 Banach 空间都取在 C 上。

C 的非空紧子集所成的集合 X 赋以 TG，IX，第 91 页，习题 6 中定义的距离。设 E 为复 Hilbert 空间。

**a)** 映射 $u \mapsto \overline{\iota(u)}$ 从 $\mathcal{L}(\mathrm{E})$ 到 X 是连续的。若 E 是无穷维的，则当 $\mathcal{L}(\mathrm{E})$ 赋以单收敛拓扑时，它不连续。

**b)** 映射 $u \mapsto \operatorname{Sp}(u)$ 从 $\mathcal{L}(\mathrm{E})$ 到 X 不连续。

## 解答

**a)** 对同一个单位向量 $x$，
$$
|\langle x,ux\rangle-\langle x,vx\rangle|
\le\|u-v\|.
$$
在两个方向上用这条估计并取闭包，得 Hausdorff 距离 $d_H(\overline{\iota(u)},\overline{\iota(v)})\le\|u-v\|$，故范数连续。若 $E$ 无限维，取正交归一列 $e_n$，令 $P_n$ 为到 $\mathbb C e_n$ 的投影。Bessel 不等式给出 $P_n\to0$ 强收敛，但各 $P_n$ 的数值域含 $1$，其闭包不向 $\{0\}$ 收敛。

**b)** 给出无限维反例。在 $\ell^2(\mathbb N)$ 上定义加权前移 $u e_j=w_j e_{j+1}$，其中 $w_j=2^{-\nu_2(j+1)}$，$\nu_2(k)$ 是 $2$ 在正整数 $k$ 中的指数。因 $\sum_{k=1}^n\nu_2(k)=\sum_{r\ge1}\lfloor n/2^r\rfloor\le n$，有 $\|u^n e_0\|\ge2^{-n}$，故 $\rho(u)\ge1/2$。令 $u_m$ 将所有满足 $2^m\mid j+1$ 的权改为零，其他不变。每段长 $2^m$ 的权必含一个零，故 $u_m^{2^m}=0$，谱为 $\{0\}$；而 $\|u_m-u\|\le2^{-m}\to0$。因此谱在 $u$ 处不按 Hausdorff 距离连续。在任意无限维 Hilbert 空间可将此例与正交补上的零算子作直和。有限维时谱由特征多项式的根连续变化，所以“不连续”需按无限维情形理解。

---
