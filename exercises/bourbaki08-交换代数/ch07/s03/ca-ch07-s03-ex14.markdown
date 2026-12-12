## 题面

**第 14 题**

设 A 是一个完备 Noether 局部环，其剩余域的特>征为 。在形式幂级数环 A[{}{}[{}{}T]] 中，对每$\omega_{n} = (1 - T)^{p^{n}}$个整$\gamma_{n} = 1 - \omega_{n}$数 ，考虑元素>  和 。$\gamma_{n}$证明  除了一个符号因子外是一个特异多项式（第 $A_{n} = A[[T]]/(\gamma_{n})$8 节）；推出  可识别为 A 上群

$G_{n} = Z/p^{n}Z$。证明主理想 $(\gamma_{n})$ 的交为 0；推出 A[[T]] 可识别为逆极限 $\lim A_{n}$。

## 解答

设 $\mathfrak m$ 是 $A$ 的极大理想，$N=(\mathfrak m,T)$。$\gamma_n=1-(1-T)^{p^n}$ 的首项系数是 $\pm1$，而模 $\mathfrak m$ 后它等于 $T^{p^n}$，故乘适当符号即为特异多项式。由 Weierstrass 除法，
$$
A_n=A[T]/(\gamma_n)\cong A[U]/(U^{p^n}-1)=A[\mathbf Z/p^n\mathbf Z],
\qquad U=1-T.
$$
这些同构与环商和群的自然投影相容。

有 $\gamma_{n+1}=1-(1-\gamma_n)^p$，故 $(\gamma_{n+1})\subseteq(\gamma_n)$。展开右侧，其线性项为 $p\gamma_n$，其余各项皆为 $\gamma_n^2$ 的倍数。由于 $p\in\mathfrak m$，从 $\gamma_0=T\in N$ 得 $\gamma_n\in N^{n+1}$。$A[[T]]$ 对 $N$-进拓扑分离，故 $\bigcap_n(\gamma_n)=0$。

对逆极限中任一相容族，选取代表 $a_n\in A[[T]]$，则 $a_{n+1}-a_n\in(\gamma_n)\subseteq N^{n+1}$。完备性给出极限 $a$。任意固定 $n$ 后，所有更晚的 $a_j$ 都与 $a_n$ 模 $(\gamma_n)$ 同余，而这个理想在 Noether 完备局部环中闭，故 $a$ 也与 $a_n$ 同余。于是自然同态到逆极限满射，并由交为零知它单射。

---
