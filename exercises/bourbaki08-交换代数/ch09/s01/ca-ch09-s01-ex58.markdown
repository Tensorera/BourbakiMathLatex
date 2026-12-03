## 题面

**第 58 题**

在以下各习题中，p 是一个固定的素数，且 Witt 向量环都是相对于这个素数而言的。

**a)** 设 $\delta(T)$ 是形式级数 $\exp\left(-\sum_{n=0}^{\infty}\mathrm{T}^{p^n}/p^n\right)$（$\mathbf{Q}[[T]]$ 中的）。我们有

$$
\mathfrak{E}(\mathrm{T}) = \prod_{\substack{(n,p) = 1\\ n\text{ 为整数}\geqslant 1}}(1 - \mathrm{T}^{n})^{\mu (n) / n}
$$

其中 μ 是 Möbius 函数。δ(T) 的系数都属于 $\mathbf{Z}_{(p)}$。b) 设 $\mathbf{X} = (\mathbf{X}_{n})_{n \in \mathbb{N}}$ 是一族未定元。在代数 $\mathbf{Q}[(\mathbf{X}_{n})_{n \in \mathbb{N}}]$ 中，我们有等式

$$
\prod_ {n = 0} ^ {\infty} \mathcal {E} (\mathrm{X} _ {n} \mathrm{T} ^ {p ^ {n}}) = \exp \left(- \sum_ {n = 0} ^ {\infty} \Phi_ {n} (\mathrm{X}) \mathrm{T} ^ {p ^ {n}} / p ^ {n}\right).
$$

**c)** 设 A 是 $\mathbf{Z}_{(p)}$ -代数。假设 A 中乘以 $p, 1_{\mathbf{A}}$ 的乘法是单射。设 $\boldsymbol{a} = (a_n)_{n \in \mathbb{N}} \in \mathbb{A}^{\mathbf{N}}$。级数 $\exp\left(\sum_{n=0}^{\infty} a_n \mathbf{T}^{p^n} / p^n\right)$（$\mathrm{A}\left[\frac{1}{p}\right]$ [[T]] 中的）的系数都属于 A，当且仅当 $\boldsymbol{a}$ 属于 $\Phi_{\Lambda}(\mathbf{W}(\mathbf{A}))$。

**d)** 设 A 是 $\mathbf{Z}_{(p)}$-代数。映射 $\mathbf{E} \circ \omega_{\Lambda}$（从 W(A) 到 $\Lambda(\mathbf{A})$，参见第 54 页习题 40 及第 57 页习题 43）把 $\boldsymbol{a} = (a_n)_{n \in \mathbb{N}}$ 映为 $\prod_{n=0}^{\infty} \delta(a_n(-\mathbf{T})^{p^n})$（$\Lambda(\mathbf{A})$ 的元素）。

**e)** 设 A 是 $\mathbf{Z}_{(p)}$-代数。假设 A 中乘以 $p,1_{A}$ 的乘法是单射。设 $\sigma$ 是 A 的满足 $\sigma a \equiv a^{p} \mod pA$ 的自同态。设 $s_{\sigma}:A \to W(A)$ 是与 $\sigma$ 相伴的同态（第 44 页习题 14）。于是，对每个 $a \in A$，形式级数

$$
\mathrm{E} _ {\sigma} (a, \mathrm{T}) = \exp (\sum_ {i = 0} ^ {\infty} \sigma^ {i} (a) \mathrm{T} ^ {p ^ {i}} / p ^ {i})
$$

的系数都属于 A，并且我们有

$$
\mathrm{E} \circ \omega_ {\mathrm{A}} \circ s _ {\sigma} (a ^ {- 1}) = \exp \left(\sum_ {i = 0} ^ {\infty} \sigma^ {i} (a) (- \mathrm{T}) ^ {p ^ {i}} / p ^ {i}\right) = \mathrm{E} _ {\sigma} (a, - \mathrm{T}).
$$

**f)** 设 $\mathcal{A}$ 是环 $\mathbf{Z}_{(p)}[(\mathbf{X}_n)_{n\in\mathbb{N}}]$，且 $\mathbf{X} = (\mathbf{X}_n)_{n\in\mathbb{N}} \in \mathrm{W}(\mathcal{A})$。级数 $\mathrm{E}_{\mathrm{F},\mathcal{A}}(\mathbf{X},\mathrm{T})$ 的系数都属于 $\mathrm{W}(\mathcal{A})$。对每个 $\mathbf{Z}_{(p)}$ -代数 A 以及 $a = (a_n)_{n\in\mathbb{N}}$（$\mathrm{W}(\mathrm{A})$ 的元素），我们把 $\mathrm{E}_{\mathrm{F}}(a,\mathrm{T})$ 记为通过 $\mathrm{W}(\varphi)$ 作用于 $\mathrm{E}_{\mathrm{F},\mathcal{A}}(\mathbf{X},\mathrm{T})$ 的系数所得到的级数，其中 $\varphi: \mathcal{A} \to \mathrm{A}$ 是把 $\mathrm{X}_n$ 映到 $a_n$ 的映射。于是 $\mathrm{E}_{\mathrm{F}}(a,\mathrm{T})$ 的系数都属于 $\mathrm{W}(\mathrm{A})$，且若 $s_{\mathrm{A}}$ 表示第 44 页习题 15 中定义的同态 $\mathrm{W}(\mathrm{A}) \to \mathrm{W}(\mathrm{W}(\mathrm{A}))$，我们有

$$
\mathrm{E} \circ \omega_ {\mathrm{W(A)}} \circ s _ {\mathrm{A}} (\boldsymbol {a} ^ {- 1}) = \mathrm{E} _ {\mathrm{F}} (\boldsymbol {a}, - \mathrm{T}) \quad \text { for all } \quad \boldsymbol {a} \in \mathrm{W(A)}.
$$

## 解答

---
