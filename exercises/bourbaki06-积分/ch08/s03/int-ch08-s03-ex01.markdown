## 题面

在 $\mathbf{R}^2$ 中，设 $\lambda$ 与 $\mu$ 为正测度

$$
f \mapsto \int_ {0} ^ {+ \infty} f (x, 0) d x, \quad f \mapsto \int_ {0} ^ {+ \infty} f (- x, x) d x \quad \left(f \in \mathcal {K} (\mathbf {R} ^ {2})\right).
$$

证明 $\lambda$ 与 $\mu$ 是可卷积的。设 $u$ 是同态 $(x,y) \mapsto x$ （$\mathbf{R}^2$ 到 $\mathbf{R}$ 上的）。证明 $u$ 是 $\lambda$ -逆紧的且是 $\mu$ -逆紧的，但 $u(\lambda)$ 与 $u(\mu)$ 不是可卷积的。

## 解答

两个半直线用参数 $u,v\ge0$ 表示时，加法成为 $(u,v)\mapsto(u-v,v)$。这是可逆线性映射在闭象限上的限制，因此是逆紧的，Lebesgue 乘积测度沿它可推前。第一坐标投影在两个半直线上的限制分别是 $u\mapsto u$ 和 $v\mapsto-v$，皆逆紧，推前测度分别是正、负半轴上的 Lebesgue 测度。可是对任意 $0\le f\in\mathcal K(\mathbb R)$ 且 $\int f>0$，
$$
\int_0^\infty\int_0^\infty f(u-v)\,du\,dv=\infty,
$$
因为当 $v$ 充分大时内积分已等于 $\int f$。所以推前的两测度不可卷积。

---
