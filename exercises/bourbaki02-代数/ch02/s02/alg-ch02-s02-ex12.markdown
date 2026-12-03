## 题面

(a) A-模的一个乘积 $\prod_{\lambda \in L} E_{\lambda}$ （习题 11）为内射的充要条件是每个 $E_{\lambda}$ 都是内射的。

(b) 设 K 是一个交换域，L 是一个无限集，A 是乘积环 $K^{L}$ 。证明 A 是一个内射 A-模（利用 (a)），但 A 的理想 $\mathfrak{a}$ —— $K^{L}$ 的因子的直和（典范地等同于 A 的理想）——不是内射 A-模。

## 解答

**(a)** 若各因子内射，则向积模的同态可逐坐标延拓，再取积。反过来，每个因子是积模的直因子，若积模内射，先延拓到积模后再投影，就得到向该因子的延拓。

**(b)** 令 $e_\lambda$ 为坐标幂等元，$K_\lambda$ 为以第 $\lambda$ 坐标定义作用的 $A$-模。对左理想 $\mathfrak b$ 上的线性 $f:\mathfrak b\to K_\lambda$，若 $e_\lambda\notin\mathfrak b$，则 $\mathfrak b$ 在该坐标上为零，故 $f(x)=f(e_\lambda x)=0$。否则 $f(x)=x_\lambda f(e_\lambda)$。两种情形都可延拓到 $A$，故由习题 11 的左理想判据，$K_\lambda$ 内射。由 (a) 得 $A=\prod_\lambda K_\lambda$ 内射。

若 $K^{(L)}$ 内射，则存在收缩 $r:A\to K^{(L)}$。由 $e_\lambda r(1)=r(e_\lambda)=e_\lambda$ 知 $r(1)$ 每个坐标都为 $1$，与有限支撑矛盾。

---
