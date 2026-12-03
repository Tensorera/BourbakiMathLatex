## 题面

设 $f$ 是 $\mathbf{K}[\mathbf{X}_1, \ldots, \mathbf{X}_n]$ 中的一个对称多项式，$\varphi$ 是 $\mathbf{K}[\mathbf{Y}_1, \ldots, \mathbf{Y}_n]$ 中使得 $f(\mathbf{X}_1, \ldots, \mathbf{X}_n) = \varphi(s_1, \ldots, s_n)$ 的唯一多项式。证明 $\varphi$ 的总次数等于 $f$ 关于任意一个 $\mathbf{X}_i$ 的次数。

## 解答

取字典序 $X_1>\cdots>X_n$。$s_j$ 的首项是 $X_1\cdots X_j$，系数为 $1$。因此 $s_1^{m_1}\cdots s_n^{m_n}$ 的首指数为

$$
(m_1+\cdots+m_n,\ m_2+\cdots+m_n,\ \ldots,\ m_n).
$$

不同的 $(m_j)$ 给出不同的首指数。若 $\deg\varphi=d$，取 $\varphi$ 中这些首指数最大的非零项。它的第一个指数为 $d$，因为字典序先比较第一坐标。其首单项式不会被任何其他项抵消，所以 $f$ 的 $X_1$ 次数至少为 $d$。反过来，各 $s_j$ 关于 $X_1$ 次数至多为 $1$，因此代入后次数至多为 $d$。$f$ 对称，故关于所有 $X_i$ 的次数相同。零多项式可用一致的次数约定处理。

---
