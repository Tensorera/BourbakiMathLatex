## 题面

设 $n \in N$ 。我们给 $R^{n}$ 赋予勒贝格测度 $\mu$ ，并把 $R^{n}$ 与其对偶通过映射 $(x, y) \mapsto \exp(2i\pi x \cdot y)$ 等同。

**a)** 对任何函数 $f \in \mathcal{S}(\mathbf{R}^n)$ ，映射 $g \mapsto f * g$ 是局部凸空间 $\mathcal{S}(\mathbf{R}^n)$ 的自同构。

**b)** 设 $f \in \mathcal{S}'(\mathbf{R}^{n})$ 且 $g \in \mathcal{S}(\mathbf{R}^{n})$ 。映射 $\varphi \mapsto \langle f, \check{g} * \varphi \rangle$ 是一个缓增广义函数，称为 f 与 g 的卷积。若 $f \in \mathcal{S}(\mathbf{R}^{n})$ ，它与同 $f * g$ 相伴的广义函数一致。我们仍用 $f * g$ 表示这样定义的缓增广义函数。

在下面的问题中，我们固定 $f \in \mathcal{S}'(\mathbf{R}^n)$ 与 $g \in \mathcal{S}(\mathbf{R}^n)$ 。$c)$ 我们有 $f * g \in \mathcal{C}^\infty(\mathbf{R})$ 并且

$$
\partial^ {\alpha} (f * g) = \partial^ {\alpha} (f) * g = f * \partial^ {\alpha} (g)
$$

对所有 $\alpha\in\mathbf{N}^{n}$ 成立。

$d)$ 对每个 $y \in \mathbf{R}^n$，用 $g_y$ 表示函数 $x \mapsto g(y - x)$ （$\mathbf{R}^n$ 上的）。函数 $f * g$ 满足

$$
(f * g) (y) = \langle f, g _ {y} \rangle
$$

对所有 $y \in R^{n}$ 成立。

**e)** 设 $h \in \mathcal{S}(\mathbf{R}^n)$ 。我们有 $(f*g)*h = f*(g*h)$ 。

**f)** 函数 $f*g$ 具有多项式增长，其所有导数亦然。（利用习题 25。）

**g)** 我们有 $\mathcal{F}(f*g) = \mathcal{F}(f)\mathcal{F}(g)$ 。

**h)** fg 的傅里叶变换是 $R^{n}$ 上的无穷可微函数，并且连同其所有导数都具有多项式增长。此外，对每个 $y \in R^{n}$ ，我们有

$$
\mathcal {F} (f g) (y) = \langle f, g e _ {- y} \rangle
$$

其中 $e_y$ 表示特征标 $x \mapsto \exp(2i\pi x \cdot y)$ （$\mathbf{R}^n$ 的）。

## 解答

记 $\check g(x)=g(-x)$、$\widehat g(y)=\int g(x)e^{-2\pi i x\cdot y}\,dx$。

**(a)** 卷积给出 $\mathcal S$ 的连续线性自映射。具体地，对权重 $\rho(x)=1+|x|$，有 $\rho(x)^N\lesssim_N\rho(x-y)^N\rho(y)^N$；在 $\partial^\alpha(f*g)=f*(\partial^\alpha g)$ 上用这一估计，即得每个 Schwartz 半范数由 $g$ 的相应半范数乘 $\|\rho^N f\|_1$ 控制。若“自同构”要求可逆，原断言不成立。例如取非零 $f$ 的傅里叶变换平滑且紧支撑，再取非零 $g$ 的傅里叶变换支撑与之不交，则 $f*g=0$。

**(b)** 由 (a)，$\varphi\mapsto\check g*\varphi$ 连续，故与 $f$ 配对定义缓增分布。当 $f\in\mathcal S$ 时，Fubini 定理直接给出普通卷积的配对。

**(c, d, f)** 写 $g_y(x)=g(y-x)$。映射 $y\mapsto g_y$ 在 Schwartz 空间内可任意次微分，各导数为相应的平移导数。对任一 Schwartz 半范数，平移后至多按 $\rho(y)^N$ 增长，依据仍是 (a) 用的权重估计。因此 $F(y)=\langle f,g_y\rangle$ 光滑，且它及各阶导数具有多项式增长。对任意测试函数 $\varphi$，
$$
(\check g*\varphi)(x)=\int g_y(x)\varphi(y)\,dy .
$$
右端的积分可在 Schwartz 拓扑中取，因为其各半范数被一个可积函数控制。这就证明 $F$ 表示 $f*g$，并可交换 $y$ 微分与配对。又 $\partial_y g_y(x)=-\partial_x g_y(x)$，所以也可把微分送到 $f$，即得 (c) 的全式。空间应为 $C^\infty(\mathbb R^n)$。

**(e)** 对测试函数应用 (b) 两次。由 Schwartz 函数卷积的结合律，$\check g*(\check h*\varphi)=(g*h)^{\check{}}\!*\varphi$，于是配对一致。

**(g)** 分布傅里叶变换按 $\langle\widehat T,\varphi\rangle=\langle T,\widehat\varphi\rangle$ 定义。Schwartz 函数的直接计算给出 $\check g*\widehat\varphi=\widehat{\widehat g\,\varphi}$。于是
$\langle\widehat{f*g},\varphi\rangle=\langle f,\check g*\widehat\varphi\rangle=\langle\widehat f,\widehat g\,\varphi\rangle$。

**(h)** 映射 $y\mapsto g e_{-y}$ 在 Schwartz 空间中光滑，任意 $y$ 导数和任意固定 Schwartz 半范数均至多多项式增长（Leibniz 公式只产生 $x$ 和 $y$ 的幂）。所以相应配对是所述光滑函数。把 $\widehat\varphi(x)=\int e_{-y}(x)\varphi(y)\,dy$ 乘以 $g$ 送入分布配对，与上面一样交换积分，即验证它确实表示 $\widehat{fg}$。

---
