## 题面

**第 13 题**

设 $p$ 为素数，$f$ 为满足 $> 0$ 的整数。置 $L = \mathbf{Q}(\zeta)$，其中 $\zeta$ 是 1 的一个本原 $p^f$ 次根，并令 $B = \mathbf{Z}[\zeta]$ 为 L 中由 $\zeta$ 生成的子环。证明 B 是 Z 在 L 中的整闭包。（通过判别式计算可证明，$B\left[\frac{1}{p}\right]$ 是 $\mathbf{Z}\left[\frac{1}{p}\right]$ 的整闭包（V, § 1, no. 6, 引理 3）；记 $\overline{\mathbf{B}}$ 为 $\mathbf{B}$ 的整闭包，

由此可推出 $\overline{\mathbf{B}}\subset\bigcap_{q}\mathbf{Z}_{q}[\zeta]$，其中 $q$ 遍历素数，从而 $\overline{\mathbf{B}}\subset\mathbf{Z}[\zeta].$

## 解答

记 $\Phi=\Phi_{p^f}$、$d=p^{f-1}(p-1)$。$B$ 是 $\mathbf Z$ 上有限自由的整环，基为 $1,\zeta,\ldots,\zeta^{d-1}$。对 $q\ne p$，$\Phi$ 模 $q$ 是 $X^{p^f}-1$ 模 $q$ 的因子，而后者与其导数互素，所以 $\Phi$ 模 $q$ 无重因子。这说明 $B$ 的幂基判别式在每个 $q\ne p$ 处为单位，因而 $B[1/p]$ 在其分式域中整闭（第 V 章 §1 第 6 段引理 3）。也可直接用有限 étale 的描述得到这一点。

在 $p$ 处，$\Phi(1+T)\bmod p=T^d$，且常数项 $\Phi(1)=p$，所以这是 Eisenstein 多项式。环 $D=\mathbf Z_{(p)}[\zeta]=\mathbf Z_{(p)}[T]/(\Phi(1+T))$ 为局部环：它在 $\mathbf Z_{(p)}$ 上有限整，模 $p$ 后是 $\mathbf F_p[T]/(T^d)$，只有一个极大理想。记 $\pi=\zeta-1$，其极大理想 $(p,\pi)$ 实际等于 $(\pi)$，因为方程常数项为 $p$，其他项均为 $\pi$ 的倍数。$D$ 是一维 Noether 局部整环，故是离散赋值环并整闭。

由此 $B$ 的所有极大理想局部环整闭，故 $B$ 整闭。或者在幂基下逐项计算，$\bigcap_q \mathbf Z_{(q)}[\zeta]=\mathbf Z[\zeta]$，对 $\mathbf Z$ 整的元素属于左端。因为 $B$ 已整于 $\mathbf Z$，可知它恰是所需整闭包。

---
