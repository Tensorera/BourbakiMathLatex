## 题面

证明：拉格朗日插值公式（IV，第16页，命题6）可以写成

$$
f (\mathbf {X}) = \omega (\mathbf {X}) \sum_ {i = 1} ^ {n} \frac {\beta_ {i}}{\omega^ {\prime} (\alpha_ {i}) (\mathbf {X} - \alpha_ {i})}
$$

其中 $\omega(X) = (X - \alpha_1)(X - \alpha_2) \ldots (X - \alpha_n)$ 。由此推出，如果 $g$ 是 $K[X]$ 中次数 $\leqslant n - 2$ 的多项式，则

$$
\sum_ {i = 1} ^ {n} \frac {g (\alpha_ {i})}{\omega^ {\prime} (\alpha_ {i})} = 0
$$

（考虑多项式 $f(\mathbf{X}) = \mathbf{X}g(\mathbf{X})$ ）。

## 解答

因插值节点 $\alpha_i$ 两两不同，$\omega'(\alpha_i)=\prod_{j\ne i}(\alpha_i-\alpha_j)\ne0$。故第 $i$ 个拉格朗日基多项式可以写为
$$
\prod_{j\ne i}\frac{X-\alpha_j}{\alpha_i-\alpha_j}
=\frac{\omega(X)}{\omega'(\alpha_i)(X-\alpha_i)}.
$$
乘以 $\beta_i=f(\alpha_i)$ 并求和便是所给公式。

若 $n\ge2$ 且 $\deg g\le n-2$，对 $f(X)=Xg(X)$ 使用该公式。因为 $\omega(X)/(X-\alpha_i)$ 首一且次数为 $n-1$，比较 $X^{n-1}$ 系数得
$$
[X^{n-2}]g=\sum_i\frac{\alpha_i g(\alpha_i)}{\omega'(\alpha_i)}.
$$
将每个节点平移 $\lambda$，对 $Yg(Y-\lambda)$ 使用同一结论，便有
$$
[X^{n-2}]g=\sum_i\frac{(\alpha_i+\lambda)g(\alpha_i)}{\omega'(\alpha_i)}.
$$
取 $\lambda=1$ 与前式相减即得所求。也可直接对 $g$ 作插值并比较 $X^{n-1}$ 系数，左侧为零。$n=1$ 时条件只允许 $g=0$。

---
