## 题面

**第 1 题**

令 $\Phi_n$ 为指标为 $n$ 的圆分多项式（《代数》，第五章，§ 11，第 2 号）。利用公式

$$
\mathbf {X} ^ {n} - 1 = \prod_ {d | n} \Phi_ {d} (\mathbf {X}),
$$

证明

$$
\Phi_ {n} (\mathrm{X}) = \prod_ {d | n} \left(\mathrm{X} ^ {n / d} - 1\right) ^ {\mu (d)}.
$$

（将 Möbius 反演公式应用于域 $\mathbf{Q}(\mathbf{X})$ 的乘法群。）

## 解答

记 $F(n)=X^n-1$、$G(n)=\Phi_n(X)$，视为 $\mathbb Q(X)^\times$ 的元素。已知 $F(n)=\prod_{d\mid n}G(d)$。把该式代入待证右端，某个 $G(e)$ 的指数为 $\sum_{d\mid n/e}\mu(d)$，因为 $e\mid n/d$ 恰当 $d\mid n/e$。这个和在 $e=n$ 时为 $1$，其余为 $0$。故只剩 $G(n)$，这就是乘法形式的 Möbius 反演。

---
