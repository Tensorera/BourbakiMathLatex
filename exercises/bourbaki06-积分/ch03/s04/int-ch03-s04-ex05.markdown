## 题面

设 $(\mathrm{X}_{\lambda})_{\lambda \in L}$ 是紧空间的一个无穷族；对每个 $\lambda \in L$ ，设 $a_{\lambda}$ 是 $\mathrm{X}_{\lambda}$ 的一个点，$\mu_{\lambda}$ 是 $\mathrm{X}_{\lambda}$ 上总质量为 1 的正测度。对每个有限子集 $J$ ⊂ $L$ ，设 $\nu(J)$ 是 $X = \prod_{\lambda \in L} X_{\lambda}$ 上的这样的测度，它是诸

测度 $\mu_{\lambda}$ （对 $\lambda \in J$ ）与诸测度 $\varepsilon_{a_{\lambda}}$ （对 $\lambda \in L - J$ ）的乘积。试证：关于 $L$ 的有限子集组成的有向集，测度 $\nu(J)$ 淡收敛于 $\mu = \bigotimes_{\lambda \in L} \mu_{\lambda}$

但不强收敛于 $\mu$ 。

## 解答

有限坐标柱函数 $f_J\circ\operatorname{pr}_J$ 在所取有限集包含 $J$ 后的积分与在 $\mu$ 下完全相同。柱函数一致稠密，而两边测度均为概率，故得淡收敛。

原题的“不强收敛”在所给假设下有例外。可精确计算：置 $c_\lambda=\mu_\lambda(\{a_\lambda\})$，以及
$A_J=\{x:x_\lambda=a_\lambda\text{ 对所有 }\lambda\notin J\}$。
$\nu(J)$ 集中在 $A_J$。由正则性，$A_J$ 的 $\mu$ 质量是有限坐标条件质量的下确界，即 $p_J=\prod_{\lambda\notin J}c_\lambda$（乘积按有限子集网取）。这是因为任一含这些闭约束总交的开集，已含某个有限交，由紧性。对 $J$ 坐标的测试函数用同样的逼近和有限乘积公式，得到 $\mu|_{A_J}=p_J\nu(J)$。故差的变差范数为
$$
\|\nu(J)-\mu\|=(1-p_J)+\mu(X\setminus A_J)=2(1-p_J).
$$
紧空间上的强拓扑是变差范数拓扑，故恰在 $p_J\to1$ 时强收敛。由 $1-\prod c_\lambda\le\sum(1-c_\lambda)$（有限族后过极限）及 $\prod c_\lambda\le \exp(-\sum(1-c_\lambda))$，这等价于 $\sum_\lambda(1-c_\lambda)<\infty$。例如全部 $\mu_\lambda=\delta_{a_\lambda}$ 时始终相等；若无限多个坐标的 $c_\lambda=0$，则距离恒为 $2$，得到原题所指的非强情形。

---
