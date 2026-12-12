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

**(a)** 在 $\mathbb Q_p$ 上取 $\pi$ 为 $X^{p-1}+p$ 的一根，令 $K=\mathbb Q_p(\pi)$。该有限扩域在扩张的绝对值下完备，剩余特征为 $p$，且因 $\pi^{p-1}=-p$，有 $v(\pi)=1/(p-1)=\theta$、$\pi^{p-1}/p=-1$。故 $\pi$ 为可容许元（$p=2$ 取 $\pi=-2$ 便已在原域）。

**(b)** $e(U)=\exp U-1$ 与 $l(U)=\log(1+U)$ 互为复合逆；共轭变量替换 $U\mapsto\pi U$ 后，其变换恰为 $e_\pi,l_\pi$，故仍互逆。由阶乘赋值公式，
$$
v_p(n!)=\frac{n-S(n)}{p-1}\le(n-1)\theta,
\qquad v_p(n)\le v_p(n!).
$$
从而 $\pi^{n-1}/n!$ 和 $(-\pi)^{n-1}/n$ 都在 $\mathfrak o_K$ 中。

**(c)** 在形式结合代数中，
$$
e^{\pi U}e^{\pi V}-1
=\pi\bigl(e_\pi(U)+e_\pi(V)+\pi e_\pi(U)e_\pi(V)\bigr).
$$
取 $\pi^{-1}\log(1+\ \cdot\ )$ 得到所求式。右边的各结合字系数都在 $\mathfrak o_K$。由于分次 Hall 基可由 PBW 补成自由结合代数的基，$L_K\cap A_{\mathfrak o_K}=L_{\mathfrak o_K}$ 逐次成立。形式 Hausdorff 级数为李级数，因此 $H_\pi$ 的 Hall 系数也都在 $\mathfrak o_K$。$(r,s)$ 分量被缩放 $\pi^{r+s-1}$；其系数原是有理数，$v|_{\mathbb Q}=v_p$，故得到命题 1 的下界 $v_p(\text{系数})\ge-(r+s-1)\theta$。

**(d)** 设 $j=v_p(n)$。$n\ge p^j$，且 $(p^j-1)/(p-1)\ge j$，两式仅在 $n=1,p$ 时可同时取等。因此若 $n\ne1,p$，$(n-1)\theta-v_p(n)>0$，它是 $\theta$ 的整数倍，故相应系数落入 $\pi\mathfrak o_K$。$n=p$ 的系数是 $(-\pi)^{p-1}/p$，模 $\pi$ 为 $-1$（$p=2$ 时符号在特征二中相同）。所以 $\tilde l_\pi(U)=U-U^p$。一变量形式级数 $\sum_{j\ge0}U^{p^j}$ 的值减去其 $p$ 次幂恰为 $U$，故由逆的唯一性，它就是 $\tilde e_\pi$。

将 (c) 化简得 $\tilde H_\pi=\tilde l_\pi(\tilde e_\pi(U)+\tilde e_\pi(V))$；展开就是题中的第一式。将两个 $\tilde e_\pi$ 各自与其 $p$ 次幂相减得到 $U+V$，故改写为第二式，且 $p$ 次项为 $-\Lambda_p(U,V)$。这个结合展开的所有系数都在素域 $\mathbb F_p$，再用 (c) 的 Hall 坐标提取（是整数线性）知它是 $\widehat L_{\mathbb F_p}$ 中的级数。第一式只依赖两个值的和，故对称；结合性也可由 $\tilde e_\pi(\tilde H_\pi(U,V))=\tilde e_\pi(U)+\tilde e_\pi(V)$ 直接推出，再用复合逆。各合成都由零常数项保证有意义。

**(e)** $C_\pi$ 正是 $\tilde H_\pi$ 化简前的群交换子表达式，因缩放前后 $-U$ 都是逆。约化后，(d) 的律交换，因此交换子恒为零。故 $C_\pi$ 的每个 Hall 系数都属于 $\pi\mathfrak o_K$。

---
