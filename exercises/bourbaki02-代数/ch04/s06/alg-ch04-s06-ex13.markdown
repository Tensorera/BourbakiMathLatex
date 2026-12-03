## 题面

设 $n \geqslant 1$ 是一个整数，并将 $\mathbf{N}^n$ 的元素按字典序排列（记作 $\alpha \preccurlyeq \beta$ ）。对每个 $\alpha \in \mathbf{N}^n$ ，令 $T_{\alpha}$ 为 $\mathbf{Z}[X_1, \ldots, X_n]$ 中形如 $X^{\alpha} + \sum_{\beta < \alpha} u_{\alpha\beta} X^{\beta}$ 的元素组成的集合（其中 $u_{\alpha\beta} \in Z$ ).

a) 证明 $\mathbf{T}_{\alpha}$ 的一个元素与 $\mathbf{T}_{\beta}$ 的一个元素的乘积属于 $\mathbf{T}_{\alpha + \beta}$ 。

b) 设 $\varepsilon_{k}$ 为元素 $(1, 1, \ldots, 1, \underbrace{0, \ldots, 0}_{k})$（属于 $\mathbf{N}^{n}$）。证明 $s_{k} \in \mathbf{T}_{\varepsilon_{k}}$ 。由此推出

$S(\alpha) = \prod_{k=1}^{n} s_k^{\alpha_k - \alpha_{k+1}} \text{ 属于 } T_\alpha, \text{ 其中 } \alpha \in \mathbb{N}^n \text{ 满足 } \alpha_1 \geqslant \alpha_2 \geqslant \ldots \geqslant \alpha_n. (\text{ 令 } \alpha_{n+1} = 0.)$ $c) \text{ 沿用 IV 第 66 页的记号，推出 } c_{\alpha\alpha} = d_{\alpha\alpha} = 1 \text{ 对 } \alpha \in D_k \text{ 且 } c_{\alpha\beta} = d_{\alpha\beta} = 0 \text{ 若 } \alpha < \beta.$

## 解答

**a)** 字典序与加同一个指数族相容。若 $\alpha'\le\alpha$、$\beta'\le\beta$ 且至少一个严格，则 $\alpha'+\beta'<\alpha+\beta$。因此题给两个首一多项式相乘，只由其两个首项产生 $X^{\alpha+\beta}$，其余指数全较小。

**b)** $s_k$ 的首单项式为 $X_1\cdots X_k$。故题中的 $\varepsilon_k$ 应当有前 $k$ 项等于 $1$、其余 $n-k$ 项等于 $0$。反之照抄 $k$ 个零一般会给出不同的首指数。按正确的首指数，a) 给出 $S(\alpha)$ 的首指数为 $\sum_k(\alpha_k-\alpha_{k+1})\varepsilon_k=\alpha$，且其系数为 $1$。

**c)** 因 $c_{\alpha\beta}$ 是 $X^\beta$ 在 $S(\alpha)$ 中的系数，b) 给出 $c_{\alpha\alpha}=1$，并且当 $\alpha<\beta$ 时 $c_{\alpha\beta}=0$。以字典序排列有限指标集后，矩阵 $C$ 单位下三角。写成 $I+N$，其中严格下三角矩阵 $N$ 幂零。其逆 $D=I-N+N^2-\cdots$ 也是单位下三角，于是 $d_{\alpha\alpha}=1$，且当 $\alpha<\beta$ 时 $d_{\alpha\beta}=0$。

---
