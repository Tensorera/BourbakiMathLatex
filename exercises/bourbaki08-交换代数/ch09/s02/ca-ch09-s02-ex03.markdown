## 题面

**第 3 题**

在 § 2 的习题中，$p$ 是一个固定的素数。若 $a$ 是环 A 的理想，则用 $a^p$ 表示由元素 $a^p$（其中 $a$ 取遍 $a$）所生成的理想。

设 $n$ 是正整数。设 C 是 $p$-Cohen 环，其剩余域为 $k$，长度为 $n+1$。设 $(x_{\lambda})_{\lambda\in\Lambda}$ 是 C 中提升 $p$-基 $(\xi_{\lambda})_{\lambda\in\Lambda}$（$k$ 的）的元素族。用 $\rho_{i}:k\to C$（对每个 $i\in\mathbf{N}$）表示习题 2 中定义的映射 $\rho_{n,i}^{\mathrm{C}}$，其中 $\mathbf{J}_{m}$ 取理想 $p^{m+1}\mathbf{C}$。

**a)** 对 $r \in \mathbf{N}$，用 $\mathbf{M}_r$ 表示由重指标 $m \in \mathbf{N}^{(\Lambda)}$（满足对每个 $\lambda \in \Lambda$ 有 $0 \leqslant m_{\lambda} < p^{r}$）所成的集合。于是，对 C 的每个元素 $\alpha$，存在唯一的有限支撑族 $(a_{i,m})$（$0 \leqslant i \leqslant n$，$m \in \mathbf{M}_{n-i}$），其元素属于 $k$，使得

$$
\alpha = \sum_ {i = 0} ^ {n} \sum_ {m \in \mathbf {M} _ {n - i}} \rho_ {i} (a _ {i, m}) x ^ {m},
$$

其中记号 $x^{m}$ 表示乘积 $\prod x_{\lambda}^{m_{\lambda}}$。

**b)** 考虑由生成元 $[x_{\lambda}]$（$\lambda$ 取遍 $\Lambda$）与 $[\rho_{i}(a)]$（i 取遍 N，a 取遍 k）所生成的环 U，这些生成元只须满足下列关系（其中多项式 $R_{i}$ 是第 42 页习题 3 中引入的那些）。

**(i)** $[\rho_i(a)] = 0$ 对 $a \in k, i > n$ 成立，

**(ii)** $\left[\rho_0(1)\right] = 1$ 且 $\left[\rho_0(0)\right] = 0,$

**(iii)** $[\rho_i(a)][\rho_j(b)] = [\rho_{i + j}(a^{p^j}b^{p^i})]$ 对 $i,j$（属于 $\mathbf{N}$）与 $a,b$（属于 $k$）成立，

**(iv)** $[\rho_i(a)] + [\rho_i(b)] = \sum [\rho_{i+m}(\mathbf{R}_m(a,b))]$（对 $i\in \mathbf{N}$ 与 $a,b$（属于 $k,$）），

**(v)** $[x_{\lambda}]^{p^{n - i}}[\rho_i(a)] = [\rho_i(\xi_{\lambda}a)]$ 对 $0 \leqslant i \leqslant n, \lambda \in \Lambda, a \in k$ 成立。

证明我们有 $[\rho_i(0)] = 0$（对每个 $i \in \mathbf{N}$）。

利用第 42 页习题 3 b) 证明：若 $p$ 为奇数，则有 $[\rho_0(-1)] = -1$；若 $p$ 为偶数，则有 $\sum_{i=0}^{n} [\rho_i(1)] = -1$。

**c)** 存在唯一的从 U 到 C 的映射，它把 U 中与每个有限支撑族 $(a_{i,m})_{0\leqslant i\leqslant n,m\in M_{n - i}}$（其元素属于 $k$）相伴的元素

$$
\left\langle \left(a _ {i, m}\right) \right\rangle = \sum_ {i = 0} ^ {n} \sum_ {m \in \mathbf {M} _ {n - i}} \left[ \rho_ {i} (a _ {i, m}) \right] \prod_ {\lambda \in \Lambda} [ x _ {\lambda} ] ^ {m _ {\lambda}}
$$

映到 C 的元素 $\sum_{i=0}^{n}\sum_{m\in M_{n-i}}\rho_i(a_{i,m})x^m$；它是环同构。

**d)** 由前述结果给出 § 2, n° 3 各结果的另一个证明。

## 解答

---
