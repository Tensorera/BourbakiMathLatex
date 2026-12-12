## 题面

**第 11 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

所考察的所有 g-模（习题14和15中的模除外）均假定为有限维的。

记号同第7节。对任意整数 $m \geq 1$，以 $\Psi^{m}$ 表示 $\mathbf{Z}[\Delta]$ 的自同态，它将 $e^{\lambda}$ 变为 $e^{m\lambda}$。有 $\Psi^{1} = \mathrm{Id}$ 且 $\Psi^{m} \circ \Psi^{n} = \Psi^{mn}$。

令 E 为有限维的 $\Delta$-分次向量空间。对所有 $n \geq 0$，以 $a_{n}E$（分别地，$s_{n}E$）表示 E 的第 n 个外幂（分别地，对称幂），并赋予其自然分次。

**a)** 证明

$$
n \operatorname{ch} (s _ {n} \mathrm{E}) = \sum_ {m = 1} ^ {n} \Psi^ {m} (\operatorname{ch} (\mathrm{E})) \operatorname{ch} (s _ {n - m} \mathrm{E})
$$

以及

$$
n \operatorname{ch} (a _ {n} \mathrm{E}) = \sum_ {m = 1} ^ {n} (- 1) ^ {m - 1} \varPsi^ {m} (\operatorname{ch} (\mathrm{E})) \operatorname{ch} (a _ {n - m} \mathrm{E}).
$$

推出 $\operatorname{ch}(s_{n}\operatorname{E})$ 和 $\operatorname{ch}(a_{n}\operatorname{E})$ 可以表示为 $\varPsi^{m}(\operatorname{ch}(\operatorname{E}))$（$1 \leq m \leq n$）的有理系数多项式。例如：

$$
\mathrm{ch} (s _ {2} \mathrm{E}) = \frac {1}{2} \mathrm{ch} (\mathrm{E}) ^ {2} + \frac {1}{2} \varPsi^ {2} (\mathrm{ch} (\mathrm{E}))
$$

$$
\mathrm{ch} (a _ {2} \mathrm{E}) = \frac {1}{2} \mathrm{ch} (\mathrm{E}) ^ {2} - \frac {1}{2} \varPsi^ {2} (\mathrm{ch} (\mathrm{E})).
$$

**b)** 证明下列恒等式（在变量 T 的形式幂级数代数中，系数属于 $Q[\Delta]$）：

$$
\sum_ {n = 0} ^ {\infty} \mathrm{ch} (s _ {n} \mathrm{E}) \mathrm{T} ^ {n} = \exp \left\{\sum_ {m = 1} ^ {\infty} \varPsi^ {m} (\mathrm{ch(E)}) \mathrm{T} ^ {m} / m \right\}
$$

以及

$$
\sum_ {n = 0} ^ {\infty} \mathrm{ch} (a _ {n} \mathrm{E}) \mathrm{T} ^ {n} = \exp \left\{\sum_ {m = 1} ^ {\infty} (- 1) ^ {m - 1} \varPsi^ {m} (\mathrm{ch(E)}) \mathrm{T} ^ {m} / m \right\}.
$$

**c)** 假设 $\Delta$ 是一个群，从而 $\varPsi^{m}$ 对所有 $m\in \mathbf{Z}$ 都可以定义。证明若 $\mathrm{E}^*$ 是 $\mathrm{E}$ 的分次对偶，则

$$
\operatorname{ch} \left(\mathrm{E} ^ {*}\right) = \Psi^ {- 1} (\operatorname{ch} (\mathrm{E})).
$$

**d)** 借助 ch 将 $\mathrm{R}(\mathfrak{g})$ 与 Z[P] 的一个子环相识别。证明 $\mathrm{R}(\mathfrak{g})$ 在 $\varPsi^{m}$ 下稳定（$m \in Z$），并且前一习题中定义的子环 $\mathrm{R}_{\varGamma}(\mathfrak{g})$ 也具有此性质。

## 解答

若一组齐次基的次数为 $\lambda_i$，则对称和外幂的生成函数分别是 $\prod_i(1-e^{\lambda_i}T)^{-1}$ 和 $\prod_i(1+e^{\lambda_i}T)$。取形式对数得到 b) 的两个公式，因为 $\sum_i e^{m\lambda_i}=\Psi^m(\mathrm{ch}\,E)$。对原生成函数求导并比较系数，得到 a) 的两个递推，再对次数归纳得多项式及二次公式。对偶把每项次数取负，给 c)。最后 $\Psi^m$ 与 Weyl 作用交换，而且把 $\mathbf Z[\Gamma]$ 送到自身，所以两个不变子环都稳定，包含 $m=0$ 或负数的情形。

---
