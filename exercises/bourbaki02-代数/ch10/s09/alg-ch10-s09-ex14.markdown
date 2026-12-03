## 题面

设 A 是一个环，a 是 A 的一个理想。考虑分次交错 (A/a)-代数 $\mathrm{Tor}^{\mathbf{A}}(\mathbf{A}/\mathbf{a}, \mathbf{A}/\mathbf{a})$ （参见 X，第 201 页，习题 9）以及分次 (A/a)-代数同态 $\theta: \Lambda_{\mathbf{A}/\mathbf{a}}(\mathbf{a}/\mathbf{a}^{2}) \to \mathrm{Tor}^{\mathbf{A}}(\mathbf{A}/\mathbf{a}, \mathbf{A}/\mathbf{a})$ ——它由同构 $a/a^{2} \to \mathrm{Tor}_{1}^{\mathbf{A}}(\mathbf{A}/\mathbf{a}, \mathbf{A}/\mathbf{a})$ （X，第 73 页）导出。证明若理想 a 由 A 中的一个完全切割序列生成，则 $\theta$ 是一个同构。

## 解答

令 $B=A/\mathfrak a$，取 $\mathfrak a$ 的完全切割生成序列 $x=(x_1,\ldots,x_n)$。$K=K(x,A)$ 是 $B$ 的自由分解，并以外积成为增广微分分次代数。按第 8 节习题 9 的 Tor 乘法定义，可用此代数分解计算乘积。因为 $x_i$ 在 $B$ 中为零，$B\otimes_A K$ 微分为零，底层代数为 $\Lambda_B(B^n)$。

在一次上，标准边界同态将 $e_i$ 的类对应到 $x_i+\mathfrak a^2$。故这些类是 $\mathfrak a/\mathfrak a^2$ 的基，而按乘法定义，高次外积对应到同一批生成元的 Tor 乘积。这给出 $\theta$ 为外代数同构。

---
