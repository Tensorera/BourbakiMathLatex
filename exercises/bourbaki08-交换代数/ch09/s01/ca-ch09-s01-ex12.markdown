## 题面

**第 12 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

设 A 是特征 $p$ 的环。对每个元素 $\boldsymbol{a} = (a_n)_{n \in \mathbb{N}}$（属于 $\mathrm{W(A)}$）与每个整数 $n \in \mathbb{N}$，令 $\boldsymbol{a}_+ = (a_{n+1})_{n \in \mathbb{N}}$。

**a)** 我们有 $a = \tau(a_{0}) + V a_{+}$。

**b)** 以 $\alpha : \mathrm{W}(\mathbf{A}) \to \mathrm{W}(\mathrm{A})$ 表示把 $a = (a_n)_{n \in \mathbb{N}}$ 映为

$$
\alpha (\boldsymbol {a}) = \boldsymbol {a} _ {+} - \sum_ {i = 1} ^ {p - 1} \frac {1}{p} \binom {p} {i} \tau (a _ {0}) ^ {p - i} (\mathrm{V} \boldsymbol {a} _ {+}) ^ {i} - (p - 1)! \gamma_ {p} (\mathrm{V} \boldsymbol {a} _ {+}),
$$

的映射，其中（参见上一习题）已令 $\gamma_{p}(\mathrm{V}\boldsymbol{a}_{+}) = (p^{p-1}/p!)\mathrm{V}(\boldsymbol{a}_{+}^{p})$。证明在 $\mathbf{W}(\mathbf{A})$ 中有等式 $\mathbf{F}\boldsymbol{a} = \boldsymbol{a}^{p} + p\alpha(\boldsymbol{a})$。

**c)** 证明对每个整数 $n \geqslant 1$，$\alpha$ 通过过渡到商定义了一个映射 $\alpha_{n}$，它从 $\mathbf{W}_{n+1}(\mathbf{A})$ 映到 $\mathbf{W}_{n}(\mathbf{A})$ 中。

## 解答

**a)** 在无 $p$-挠的泛环逐项计算鬼分量。$\tau(a_0)$ 给 $a_0^{p^n}$，$Va_+$ 给 $\sum_{1\le i\le n}p^i a_i^{p^{n-i}}$，和恰为 $\boldsymbol a$ 的鬼分量。特化给一般结论。

**b)** 由 $F\tau(a_0)=\tau(a_0)^p$ 与 $FV=p$ 得 $F\boldsymbol a=\tau(a_0)^p+p\boldsymbol a_+$。另一方面二项式展开 $(\tau(a_0)+V\boldsymbol a_+)^p$，中间各项有因子 $p$；最后一项 $(V\boldsymbol a_+)^p$ 等于 $p!\gamma_p(V\boldsymbol a_+)$（习题 11）。相减后即为 $p\alpha(\boldsymbol a)$，无需在原环中约去 $p$。

**c)** 模 $V^n$ 时，$\boldsymbol a_+$ 只用 $a_1,\ldots,a_n$。Witt 运算与截断相容，$\gamma_p(V\boldsymbol a_+)$ 从公式 $(p^{p-1}/p!)V(\boldsymbol a_+^p)$ 也与截断相容。因此公式模 $V^n$ 仅用 $a_0,\ldots,a_n$，定义 $\alpha_n$；这里所需的是映射，无须为环同态。

---
