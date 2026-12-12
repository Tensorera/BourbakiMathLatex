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

**a)** 在 $\mathbf Q[[T]]$ 对无穷乘积取形式对数，第 $m$ 个系数为
$$
-\frac1m\sum_{\substack{d\mid m\\(d,p)=1}}\mu(d).
$$
该和仅当 $m$ 是 $p$ 的幂时为 $1$，其余为零，故乘积就是所定义的 $\delta(T)$（题中亦记作 $\mathcal E$）。若 $u\in\mathbf Z_{(p)}$，广义二项式系数 $\binom u j$ 属于 $\mathbf Z_{(p)}$：把它视为 $\mathbf Q_p$ 上的连续多项式，在稠密的整数上取整数值，故在 $\mathbf Z_p$ 上取 $p$ 进整数值；其原值为有理数。各 $\mu(d)/d$ 均在 $\mathbf Z_{(p)}$，所以乘积的各系数亦在。

**b)** 左边的对数是 $-\sum_{i,j\ge0}X_i^{p^j}T^{p^{i+j}}/p^j$。固定 $n=i+j$，合并给 $-\Phi_n(X)T^{p^n}/p^n$，取指数即得。

**c)** 取正指数的级数属于 $A[[T]]$ 当且仅当其常数项 $1$ 的倒数属于 $A[[T]]$，故可用负号进行。若 $a$ 是鬼像，b) 及 a) 立刻给系数在 $A$。反过来，设前 $n$ 个坐标 $b_0,\ldots,b_{n-1}$ 已选得前 $n$ 个鬼分量等于 $a_i$。将负指数的级数除以已选的有限积 $\prod_{i<n}\delta(b_iT^{p^i})$；它仍在 $A[[T]]$，且在 $T^{p^n}$ 的系数是
$$
-\frac{a_n-\sum_{i<n}p^i b_i^{p^{n-i}}}{p^n}.
$$
这是由 b) 或直接对数读得，因为所有较低指数在对数中已抵消。取此系数的相反数为 $b_n$ 即可递推，逐项得到 $\Phi(b)=a$。在 $A[1/p]$ 的计算可靠，因为 $A$ 无 $p$-挠。这里 $\Phi_\Lambda$ 指 $p$-典型鬼映射。

**d)** 在 $\mathbf Z_{(p)}$ 的泛无挠环中，$\omega_A$ 的鬼分量仅在指数 $p^n$ 处非零，且该处为典型鬼分量 $\Phi_n(a)$（习题 40）。习题 43 的对数公式把 $E\omega_A(a)$ 变为指数 $-\sum_n\Phi_n(a)(-T)^{p^n}/p^n$。由 b) 这正是所给积。两侧均由整数局部化系数的有限多项式逐次计算，故可特化到有 $p$-挠的 $A$。

**e)** 习题 14 给 $s_\sigma(a)$ 的鬼分量 $\sigma^i(a)$。由 c) 正号指数的系数都在 $A$，由 d) 和 b) 得所示公式，但 $s_\sigma$ 的输入应为加法逆元 $-a$，因为要使鬼分量整体换号。若将 $a^{-1}$ 按乘法逆解释，式子已经在 $A=\mathbf Z_{(p)},\sigma=1,a=1$ 的一次系数失败，且一般 $a$ 未必可逆。正确式为 $E\omega_A s_\sigma(-a)=E_\sigma(a,-T)$。

**f)** 系数环 $W(\mathcal A)$ 无 $p$-挠，且 Witt Frobenius 在模 $pW(\mathcal A)$ 上提升 Frobenius（习题 15(a)）。对它应用 e) 得泛级数积分性及等式，$s_\sigma$ 就是 $s_{\mathcal A}$。各 E、嵌入 $\omega$ 和 $s_A$ 都对系数自然，因此对 $X_n\mapsto a_n$ 特化得所需等式。同样，输入应为 Witt 加法逆元 $-\boldsymbol a$，即 $E\omega_{W(A)}s_A(-\boldsymbol a)=E_F(\boldsymbol a,-T)$。

---
