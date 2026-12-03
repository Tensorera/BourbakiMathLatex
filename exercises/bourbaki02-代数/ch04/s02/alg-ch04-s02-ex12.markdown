## 题面

设 $\mathbf{M}$ 为一个 A-模，且 $\alpha_0, \ldots, \alpha_n \in \mathbf{A}$ 使得：对 $i \neq j$ ，关于 $\alpha_i - \alpha_j$ 的倍乘同态在 $\mathbf{M}$ 上是双射。对任意 $m_0, \ldots, m_n \in M$ ，存在且仅存在一个 $f \in \mathbf{M}[\mathbf{X}]$ ，使得 $f(\alpha_i) = m_i$ （对 $0 \leqslant i \leqslant n$ ）且 $\deg f \leqslant n$ 。

## 解答

对每个 $i$，令 $P_i(X)=\prod_{j\ne i}(X-\alpha_j)\in A[X]$。倍乘 $P_i(\alpha_i)$ 在 $M$ 上是各双射倍乘 $\alpha_i-\alpha_j$ 的复合，因此也是双射。唯一取 $v_i\in M$ 使 $P_i(\alpha_i)v_i=m_i$，则

$$
f(X)=\sum_{i=0}^nP_i(X)v_i
$$

次数至多为 $n$，并且 $f(\alpha_i)=m_i$，因为 $P_j(\alpha_i)=0$ 对 $j\ne i$ 成立。

为证唯一性，设 $g\in M[X]$ 次数至多 $n$，且在所有 $\alpha_i$ 处为零。模系数的因式公式成立：将 $g(X)-g(\alpha_0)$ 的每个项用 $X^k-\alpha_0^k$ 分解，即有 $g=(X-\alpha_0)g_1$。在 $\alpha_j$（$j>0$）求值，倍乘 $\alpha_j-\alpha_0$ 单射，故 $g_1(\alpha_j)=0$。依次重复，$g$ 可被 $\prod_{i=0}^n(X-\alpha_i)$ 整除。首一因式每次使非零多项式增加一次，故在次数界下只能 $g=0$。

---
