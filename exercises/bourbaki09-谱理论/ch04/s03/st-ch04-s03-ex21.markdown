## 题面

**a)** 设 $f \in \mathcal{S}(\mathbf{R})$ 。R 上满足 $g(0) = 2f'(0)$ 且 $g(x) = (f(x) - f(-x))/x$ （对所有 $x \neq 0$ ）的函数 g 在 R 上关于勒贝格测度可积。把 f 映为 g 在 R 上的积分的映射是一个缓增广义函数，记作 vp，称为 1/x 的柯西主值。

**b)** 对每个 $f \in \mathcal{S}(\mathbf{R})$ ，我们有

$$
\langle \mathrm{vp}, f \rangle = \lim _ {\varepsilon \rightarrow 0} \int_ {\mathbf {R} - [ - \varepsilon , \varepsilon ]} \frac {f (x)}{x} d x.
$$

**c)** vp 到 $\mathbf{R} - \{0\}$ 的限制是与局部可积函数 $x \mapsto 1/x$ （$\mathbf{R} - \{0\}$ 上的）相伴的广义函数。

**d)** 广义函数 vp 与下述广义函数的导数重合：该广义函数与 R 上在 0 处取值 0 且对 $x \neq 0$ 由 $x \mapsto \log(|x|)$ 定义的局部可积函数相伴。

**e)** 设 $\varepsilon > 0$ 。我们用 $p_{\varepsilon}$ 表示函数 $x \mapsto 1 / (x + i\varepsilon)$ （$\mathbf{R}$ 上的）。我们有

$$
\lim _ {\varepsilon \to 0} p _ {\varepsilon} = \mathrm{vp} - i \pi \varepsilon_ {0}
$$

在赋有弱拓扑的空间 $\mathcal{S}'(\mathbf{R})$ 中成立，其中 $\varepsilon_0$ 是与 0 处的点质量相伴的缓增广义函数。

## 解答

**(a, b)** $g$ 在零点连续，因为 $(f(x)-f(-x))/x=\int_{-1}^1 f'(tx)\,dt$。这给出 $|x|\le1$ 上的界；在 $|x|\ge1$ 时，$f$ 的迅速衰减使 $g$ 可积，且积分受有限个 Schwartz 半范数控制。须注意归一化：$g$ 是偶函数，而变量替换给出
$$
\int_{\mathbb R\setminus[-\varepsilon,\varepsilon]}\frac{f(x)}x\,dx
=\int_\varepsilon^\infty g(x)\,dx.
$$
所以与后面各问相容的 $\mathrm{vp}$ 是 $\int_0^\infty g(x)\,dx=\frac12\int_\mathbb Rg(x)\,dx$。题面 (a) 若取全轴积分，所得分布是 $2\mathrm{vp}$。令 $\varepsilon\downarrow0$ 即得 (b) 的标准公式。

**(c)** 若测试函数的支撑避开零点，则截断对充分小的 $\varepsilon$ 已无作用，故限制即局部可积函数 $1/x$。

**(d)** 对 $|x|\ge\varepsilon$ 分部积分，得
$$
-\int_{|x|\ge\varepsilon}\log|x|\,f'(x)\,dx
=\int_{|x|\ge\varepsilon}f(x)/x\,dx+\log\varepsilon\,[f(\varepsilon)-f(-\varepsilon)].
$$
最后一项趋于零，且 $\log|x|$ 局部可积，故取极限得所述分布导数。

**(e)** 分解 $(x+i\varepsilon)^{-1}=x/(x^2+\varepsilon^2)-i\,\varepsilon/(x^2+\varepsilon^2)$。第一项和 $f$ 的配对等于 $\int_0^\infty g(x)x^2/(x^2+\varepsilon^2)\,dx$，由控制收敛得 $\mathrm{vp}$。第二项以 $x=\varepsilon y$ 换元，配对为 $\int_\mathbb R f(\varepsilon y)/(1+y^2)\,dy\to\pi f(0)$。逐个测试函数取极限即为所述弱收敛。

---
