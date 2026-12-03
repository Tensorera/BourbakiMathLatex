## 题面

设 K 为交换域，L 为 K 的有限伽罗瓦扩张，G 为其伽罗瓦群。a) 证明 G-模的精确序列

$$
0 \rightarrow \mu_ {n} (\mathrm{L}) \rightarrow \mathrm{L} ^ {*} \xrightarrow {x \mapsto x ^ {n}} \mathrm{L} ^ {* n} \rightarrow 0
$$

使得能够定义一个同构 $k_{L}:(L^{n}\cap\mathbf{K}^{*})/\mathbf{K}^{*n}\to\mathbf{H}^{1}(\mathbf{G},\mu_{n}(\mathbf{L}))$ 。当 $\mu_{n}(\mathbf{K})$ 有 $n$ 个元素，并且将 $\mathbf{H}^{1}(\mathbf{G},\mu_{n}(\mathbf{L}))$ 与 Hom $(\mathbf{G},\mu_{n}(\mathbf{K}))$ 等同时，证明 $k_{L}$ 与 V，§ 11，第 8 号中定义的同态一致。

b) 设 $p$ 为一个素数；假设 $K$ 的特征为 $p$ 。证明 G-模的正合序列（V，§ 11，第 9 号）

$$
0 \to \mathbf {F} _ {p} \to \mathrm{L} \stackrel {{\mathfrak {p}}} {{\to}} \mathfrak {p} (\mathrm{L}) \to 0
$$

使得能够定义一个同构

$$
a _ {L}: (\mathfrak {p} (L) \cap K) / \mathfrak {p} (K) \rightarrow H ^ {1} (G, F _ {p})
$$

它与同上引用处中定义的同态一致，若将

$$
\mathbf {H} ^ {1} (\mathbf {G}, \mathbf {F} _ {p})
$$

与 Hom 等同

$$
(\mathbf {G}, \mathbf {F} _ {p})
$$

## 解答

**(a)** 幂映射的核是 $\mu_n(L)$，像为 $L^{*n}$。取不变元及一上同调的正合段：
$$
K^*\xrightarrow{x\mapsto x^n} L^{*n}\cap K^*
\xrightarrow{\partial} H^1(G,\mu_n(L))\longrightarrow H^1(G,L^*).
$$
末项由乘法 Hilbert 90 为零，所以 $\partial$ 诱导所需同构。其公式是：对 $a=b^n\in K^*$，把 $a$ 送到 $\sigma\mapsto\sigma(b)/b$ 的上同调类。如果 $\mu_n(K)$ 已有 $n$ 个元素，则它等于 $\mu_n(L)$，且作用平凡，无非平凡的一余边界。因此该公式在 $\operatorname{Hom}(G,\mu_n(K))$ 的识别下恰是 Kummer 同态。

**(b)** 在特征 $p$ 中，$\mathfrak p(x)=x^p-x$ 的核为 $\mathbb F_p$，与 $G$ 作用交换。不变元与上同调给
$$
K\xrightarrow{\mathfrak p}\mathfrak p(L)\cap K
\xrightarrow{\partial}H^1(G,\mathbb F_p)\longrightarrow H^1(G,L).
$$
末项为零：取迹为 $1$ 的 $t\in L$（有限可分扩张的迹配对非退化）。若 $c$ 是加性交叉同态，令 $z=-\sum_{\sigma\in G}c(\sigma)\sigma(t)$，则重编号并用交叉同态式给出 $\tau(z)-z=c(\tau)$。故 $\partial$ 诱导同构，且在 $a=\mathfrak p(b)$ 时其显式值为 $\sigma\mapsto\sigma(b)-b$。因为 $\mathbb F_p$ 为平凡系数，这正是所引用的 Artin–Schreier 同态。

---
