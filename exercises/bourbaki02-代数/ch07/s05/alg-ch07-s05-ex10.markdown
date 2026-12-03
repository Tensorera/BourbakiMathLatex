## 题面

本节中的所有域，除非另有明确说明，均为交换域。

a) 证明：在任意域 K 上，矩阵

$$
\left( \begin{array}{c c c c c c} \lambda & \alpha & \beta_ {13} & \beta_ {14} & ... & \beta_ {1n} \\ 0 & \lambda & \alpha & \beta_ {24} & ... & \beta_ {2n} \\ 0 & 0 & \lambda & \alpha & ... & \beta_ {3n} \\ \cdots & \cdots & \cdots & \cdots & \cdots & \cdots \\ 0 & 0 & 0 & 0 & ... & \alpha \\ 0 & 0 & 0 & 0 & ... & \lambda \end{array} \right)
$$

相似于若尔当矩阵 $U_{n,\lambda}$ ，只要 $\alpha \neq 0$ 。

b) 若 $\lambda \neq 0$ 且 $\mathbf{K}$ 的特征为 0，证明 $(U_{n,\lambda})^m$ 相似于若尔当矩阵 $U_{n,\lambda^m}$ ，对每个整数 $m$ （正的或负的）。

c) 证明 $(U_{n,0})^m = 0$ 对 $m \geqslant n$ 。对 $0 < m < n$ ，设 $n - 1 = km + q$ ，其中 $0 \leqslant q < m$ ；证明 $(U_{n,0})^m$ 有 $q + 1$ 个等于 $\mathbf{X}^{k+1}$ 的相似不变量，以及 $m - q - 1$ 个等于 $\mathbf{X}^k$ 的相似不变量（把 $\mathbf{K}^n$ 的典范基按适当的顺序排列）。

d) 类似地，确定 $f(U_{n,\lambda})$ （ $f \in \mathbf{K}[\mathbf{X}]$ ）的相似不变量。

e) 对特征为 $p \neq 0$ 的域 K 讨论同样的问题。

## 解答

a) 减去 $\lambda I$ 后得严格上三角矩阵 $N$，$N^{n-1}$ 的右上元素为 $\alpha^{n-1}\ne0$，而 $N^n=0$。于是其幂零指数为 $n$，只有一个大小为 $n$ 的 Jordan 块。

b) 写 $J=\lambda I+N$。对非零整数 $m$，$J^m-\lambda^m I$ 的首个超对角线为 $m\lambda^{m-1}$，因为可在 $K[T]/(T^n)$ 中将 $(\lambda+T)^m$ 展开，负幂也可用截断逆。特征零时系数非零，应用 a)。若包含 $m=0$，则 $J^0=I$，其块都为大小 $1$，除 $n=1$ 外不是一个 Jordan 块。

c) 幂零移位满足 $N^n=0$。$0<m<n$ 时，按基下标模 $m$ 的余类分组，$N^m$ 在每组是一个移位。$n-1=km+q$ 给出 $q+1$ 条长 $k+1$ 的链、$m-q-1$ 条长 $k$ 的链，得到所列非单位不变因子。

d) 设 $s$ 是 $f(\lambda+T)-f(\lambda)$ 中第一个非零项的次数。若它为零或 $s\ge n$，得到标量算子；否则 $f(J)-f(\lambda)I=N^s g(N)$，其中 $g(N)$ 可逆且与 $N$ 交换。其各幂的核维数与 $N^s$ 的相同，故块大小依 c) 取 $m=s$，每个 $(X)^d$ 换为 $(X-f(\lambda))^d$。标量情形有 $n$ 个一次因子。

e) d) 的公式在任意特征下成立，须按展开式的非零系数定 $s$。特别在特征 $p>0$、$\lambda\ne0$、$m\ne0$ 时，写 $m=p^a m_0$ 且 $p\nmid m_0$，则 $(\lambda+T)^m=(\lambda^{p^a}+T^{p^a})^{m_0}$，首个非常数项次数为 $p^a$，负整数幂同理。照 d) 得所有块。$\lambda=0$ 且 $m>0$ 的结论仍为 c)。

---
