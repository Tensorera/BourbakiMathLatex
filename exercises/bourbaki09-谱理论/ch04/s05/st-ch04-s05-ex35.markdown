## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 E 为希尔伯特空间，u 为 E 上的正自伴部分算子。

**a)** 对每个 $t \in \mathbf{R}_{+}^{*}$ ，我们有 $u \circ \mathrm{R}(u, -t) \in \mathcal{L}(\mathrm{E})$ 。

**b)** 映射 $f$ （从 $\mathbf{R}_{+}^{*}$ 到 $\mathcal{L}(\mathrm{E})$ ，由 $f(t) = -t^{-1/2}u \circ \mathrm{R}(u, -t)$ 定义）关于 $\mathbf{R}_{+}^{*}$ 上的勒贝格测度可积。

**c)** 我们有

$$
\sqrt {u} = \frac {1}{\pi} \int_ {\mathbf {R} _ {+} ^ {*}} f (t) d t.
$$

## 解答

用 $\mu_x$ 表示向量 $x$ 关于 $u$ 的谱测度。

**(a)** 正性使 $-t$ 属于预解集，并且 $uR(u,-t)=-u(t+u)^{-1}$，是有界函数 $\lambda\mapsto-\lambda/(t+\lambda)$ 的谱演算，范数不超过一。

**(b, c)** 当 $u$ 有界时，题述算子值积分成立。确实，
$$
\|f(t)\|\le\min(t^{-1/2},\|u\|t^{-3/2})
$$
给出可积控制，且 $f$ 在 $t>0$ 范数连续。对 $\lambda>0$，以 $t=\lambda s$ 换元得
$$
\frac1\pi\int_0^\infty \frac{\lambda t^{-1/2}}{t+\lambda}\,dt=\sqrt{\lambda},
$$
其中 $\int_0^\infty s^{-1/2}/(1+s)\,ds=\pi$；$\lambda=0$ 时两边为零。由谱演算即得公式。

若 $u$ 无界，$\sup_{\lambda\in\operatorname{Sp}u}\lambda/(t+\lambda)=1$，故 $\|f(t)\|=t^{-1/2}$，原题 (b) 的范数可积性错误。例如可取 $u e_n=n e_n$。正确的无界版本是截断积分
$$
\sqrt u\,x=\lim_{\varepsilon\downarrow0,\ R\uparrow\infty}
\frac1\pi\int_{\varepsilon}^{R} f(t)x\,dt,\qquad x\in\operatorname{dom}\sqrt u .
$$
对应的截断标量函数 $g_{\varepsilon,R}(\lambda)$ 递增到 $\sqrt\lambda$ 且介于二者之间。因此在 $\int\lambda\,d\mu_x<\infty$ 时，谱定理和控制收敛给出范数极限。反过来，若共同截断的向量范数有界，则由单调收敛 $\int\lambda\,d\mu_x<\infty$，恰为该定义域条件。

---
