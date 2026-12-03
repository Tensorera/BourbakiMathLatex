## 题面

**第 1 题**

设 $p$ 是域 $K$ 的剩余特征，且 $>0$。记 $\mathfrak{o}_{K}$ 为赋值 $v$ 在域 $K$ 上的环。

**(a)** 若元素 $\pi$ 属于 $K$ 且满足 $v(\pi) = \theta$ 以及 $\pi^{p-1} / p \equiv -1 \pmod{\pi o_K}$，则称其为可容许元素。

（注意 $\pi^{p-1}/p\in\mathfrak{o}_{K}$，因为 $v(\pi)=\theta.$）

证明存在满足本段条件且含有可容许元素的域 K（向 $Q_{p}$ 添加一个 $(p - 1)$ 次根 $-p$）。

**(b)** 令 $\pi$ 是 K 中的可容许元素。考虑下列系数属于 K 的形式幂级数：

$$
e _ {\pi} (\mathrm{U}) = \frac {1}{\pi} e (\pi \mathrm{U}) = \sum_ {n = 1} ^ {\infty} \pi^ {n - 1} \mathrm{U} ^ {n} / n!,
$$

$$
l _ {\pi} (\mathrm{U}) = \frac {1}{\pi} l (\pi \mathrm{U}) = \sum_ {n = 1} ^ {\infty} (- \pi) ^ {n - 1} \mathrm{U} ^ {n} / n.
$$

证明这些级数互为逆级数，且其系数属于 $\mathfrak{o}_{K}$（使用引理 2）。

**(c)** 令 $\{\mathrm{U},\mathrm{V}\}$ 是含两个元素的集合，令 $\mathrm{H}(\mathrm{U},\mathrm{V})$ 为 Hausdorff 级数。记

$$
\mathrm{H} _ {\pi} (\mathrm{U}, \mathrm{V}) = \frac {1}{\pi} \mathrm{H} (\pi \mathrm{U}, \pi \mathrm{V}).
$$

于是 $H_{\pi}(U, V) \in \hat{L}_{K}(\{U, V\})$。

证明

$$
\mathrm{H} _ {\pi} (\mathrm{U}, \mathrm{V}) = l _ {\pi} (e _ {\pi} (\mathrm{U}) + e _ {\pi} (\mathrm{V}) + \pi e _ {\pi} (\mathrm{U}). e _ {\pi} (\mathrm{V})).
$$

推出 $H_{\pi} \in \hat{L}_{\mathfrak{o}_{K}}(\{\mathrm{U}, \mathrm{V}\})$，即 $H_{\pi}$ 的系数属于 $o_{K}$；从而得到命题 1 的另一种证明。

**(d)** 令 $\tilde{e}_{\pi}, \tilde{l}_{\pi}$ 和 $\tilde{\mathbf{H}}_{\pi}$ 表示将 $e_{\pi}, l_{\pi}$ 和 $\mathbf{H}_{\pi}$ 模 $\pi \mathfrak{o}_{K}$ 化简所得的级数；它们的系数属于环 $\mathfrak{o}_{K} / \pi \mathfrak{o}_{K}$。

证明 $\tilde{l}_{\pi}(\mathrm{U}) = \mathrm{U} - \mathrm{U}^{p}$（注意 $v_{p}(n) < (n - 1)\theta$ 对 $n \neq 1, p$ 成立）。推出

$$
\tilde {e} _ {\pi} (\mathrm{U}) = \mathrm{U} + \mathrm{U} ^ {p} + \dots + \mathrm{U} ^ {p ^ {n}} + \dots
$$

并且

$$
\tilde {\mathrm{H}} _ {\pi} (\mathrm{U}, \mathrm{V}) = \tilde {e} _ {\pi} (\mathrm{U}) + \tilde {e} _ {\pi} (\mathrm{V}) - (\tilde {e} _ {\pi} (\mathrm{U}) + \tilde {e} _ {\pi} (\mathrm{V})) ^ {p},
$$

或者也可写为

$$
\tilde {\mathrm{H}} _ {\pi} (\mathrm{U}, \mathrm{V}) = \mathrm{U} + \mathrm{V} - \Lambda_ {p} \left(\sum_ {n = 0} ^ {\infty} \mathrm{U} ^ {p ^ {n}}, \sum_ {n = 0} ^ {\infty} \mathrm{V} ^ {p ^ {n}}\right),
$$

其中 $\Lambda_{p}$ 由下式定义：

$$
\Lambda_ {p} (\mathrm{U}, \mathrm{V}) = (\mathrm{U} + \mathrm{V}) ^ {p} - \mathrm{U} ^ {p} - \mathrm{V} ^ {p}, \quad \text { cf.   Chapter   I,   } \S 1, \text {   Exercise   19. }
$$

特别地，$\tilde{\mathrm{H}}_{\pi}(\mathrm{U},\mathrm{V})$ 属于 $\hat{\mathrm{L}}_{\mathbf{F}_{p}}(\{\mathrm{U},\mathrm{V}\})$，且其 $p$ 次齐次分量为 $-\Lambda_p(\mathrm{U},\mathrm{V})$。于是

$$
\begin{array}{c} \tilde {\mathrm{H}} _ {\pi} (\mathrm{U}, \mathrm{V}) = \tilde {\mathrm{H}} _ {\pi} (\mathrm{V}, \mathrm{U}) \\ \tilde {\mathrm{H}} _ {\pi} (\mathrm{U}, \tilde {\mathrm{H}} _ {\pi} (\mathrm{V}, \mathrm{W})) = \tilde {\mathrm{H}} _ {\pi} (\tilde {\mathrm{H}} _ {\pi} (\mathrm{U}, \mathrm{V}), \mathrm{W}) \quad \text { in } \hat {\mathrm{L}} _ {\mathbf {F} _ {p}} (\{\mathrm{U}, \mathrm{V}, \mathrm{W} \}), \end{array}
$$

其中 W 是第三个不定元。

**(e)** 令 C(U, V) = H(-U, H(-V, H(U, V)))（“Hausdorff 交换子”）。于是 exp(C(U, V)) = exp(-U) exp(-V) exp(U) exp(V)。记

$$
\mathrm{C} _ {\pi} (\mathrm{U}, \mathrm{V}) = \frac {1}{\pi} \mathrm{C} (\pi \mathrm{U}, \pi \mathrm{V}).
$$

证明 $C_{\pi}(U,V)$ 的系数属于 $\pi o_{K}$（使用 $\tilde{H}_{\pi}(U,V)=\tilde{H}_{\pi}(V,U)$ 这一事实）。†

## 解答

---
