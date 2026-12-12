## 题面

设第 1 号的定理 1 之假设成立。设 $h$ 是局部 $\mu$ -可积函数，使得 $p$ 是 $(h \cdot \mu)$ -逆紧的。证明函数 $b \mapsto g(b) = \int h(t) d\lambda_b(t)$ ——它对测度 $\nu = p(\mu)$ 而言在 B 中局部几乎处处有定义——满足 $p(h \cdot \mu) = g \cdot \nu$ 。

## 解答

$p$ 对 $h\mu$ 逆紧意味着对每个 $\varphi\in\mathcal K(B)$，$(\varphi\circ p)h$ 对 $\mu$ 本质可积。对 $B$ 的递增紧覆盖取可数个非负截断，在各紧集上等于 $1$。将分解的非负积分公式应用于 $(\varphi\circ p)|h|$，并用 $\lambda_b$ 由纤维 $p^{-1}(b)$ 承载，得到 $\int|h|d\lambda_b<\infty$ 对 $\nu$ 几乎所有 $b$ 成立。对正负部分分别应用同一公式，得 $g(b)=\lambda_b(h)$ 可测且局部可积，并且
$$
\int_B\varphi g\,d\nu=\int_T(\varphi\circ p)h\,d\mu.
$$
对所有 $\varphi$ 比较即得像测度公式。

---
