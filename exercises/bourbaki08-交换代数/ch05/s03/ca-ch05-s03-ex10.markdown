## 题面

**第 10 题** ¶

设 k 是域，L 是无限集，A 是多项式环 $k[X_{\lambda}]_{\lambda \in L}$。若 $k_{0}$ 是 k 中所含的素域，用 b 表示 k 在 $k_{0}$ 上的一个超越基的基数，并记 $c = \text{Card}(L)$。

**(a)** 对 A 的每个理想 a，证明存在 a 的一个生成系 S，使 $\operatorname{Card}(S) \leqslant c$。（对 L 的有限子集 J，考虑 a 与子环 $k[X_{\lambda}]_{\lambda \in J}$ 的交。）

**(b)** 设 $c < b$。证明：若 $m$ 是 $A$ 的一个极大理想，则 $A / m$ 是 $k$ 的代数扩张。（设 $K$ 是 $k$ 的在 $k_0$ 上由 $m$ 的一个基数 $\leqslant c$ 的生成系中诸多项式的系数生成的子域；设 $m_0 = m \cap K[X_\lambda]_{\lambda \in L}$，于是 $m = m_0 \otimes_k k$，且

$$
\mathrm{A} / \mathfrak {m} = (\mathrm{K} [ \mathrm{X} _ {\lambda} ] _ {\lambda \in \mathrm{L}} / \mathfrak {m} _ {0}) \otimes_ {\mathrm{K}} k.
$$

最后注意，存在从 $K[X_{\lambda}]_{\lambda \in L}/m_{0}$ 的分式域到 k 的一个代数闭包上的 K-同构。）由此推出，此时 A 是 Jacobson 环（利用习题 8）。

**(c)** 设 $b < c$；则 $\operatorname{Card}(k) \leqslant c$，从而存在双射 $\lambda \mapsto \xi_{\lambda}$，把一个子集 $L'$（$L$ 的）映到 $k$ 上，且 $L'$ 在 $L$ 中的余集非空。设 $\lambda_0 \in L - L'$；证明存在一个 $k$ -同态 $u$，它把 $A$ 映到有理函数域 $k(Y)$ 的一个子域上，使得 $u(X_{\lambda_0}) = Y$，

$$
u (\mathbf {X} _ {\lambda}) = 1 / (\mathbf {Y} - \xi_ {\lambda})
$$

（$\lambda \in \mathbf{L}'$），且 $u(\mathbf{X}_{\lambda}) = 0$（对 $\lambda \in \mathbf{L} - (\mathbf{L}' \cup \{\lambda_0\})$）；若 $\mathfrak{m}$ 是 $u$ 的核，则 $\mathbf{A} / \mathfrak{m}$ 因此不是 $k$ 的代数扩张。

**(d)** 在与 (c) 相同的假设下，证明 A 不是 Jacobson 环。（注意存在不是 Jacobson 环的 k-代数 B（例如局部环），使 $\operatorname{Card}(B) = b$。）

## 解答

---
