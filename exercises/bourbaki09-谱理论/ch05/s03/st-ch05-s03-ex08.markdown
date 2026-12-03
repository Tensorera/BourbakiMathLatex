## 题面

我们把群 $\mathbf{R}$ 与它的对偶群通过映射 $(x,y)\mapsto$ $\exp (i\pi xy)$ 等同起来。设 $\alpha \in \mathbf{R}_{+}$ 。

**a)** $\mathbf{R}$ 上存在其傅里叶变换为函数 $f_{\alpha}(x) = \exp(-|x|^{\alpha})$ 的正测度，当且仅当 $\alpha \in ]0,2]$ 。在这一情形，我们把这一测度记作 $\mu_{\alpha}$ ，它是唯一的；称之为参数 $\alpha$ 的稳定测度。

**b)** 测度 $\mu_{\alpha}$ 的总质量为 1；R 上的恒等函数 f 关于 $\mu_{\alpha}$ 可积，当且仅当 $\alpha = 2$ 。

## 解答

**(a)** 对 $0<\alpha<2$，
$$
|x|^\alpha=c_\alpha\int_0^\infty(1-\cos(tx))\,t^{-1-\alpha}\,dt,\qquad c_\alpha>0.
$$
这由变量代换得到，积分在 $0$ 附近由 $t^{1-\alpha}$、在无穷远由 $t^{-1-\alpha}$ 控制。对固定 $t$，核 $1-\cos(t(x-y))=\tfrac12|e^{itx}-e^{ity}|^2$ 条件负定。将有限二次型积分，知 $|x-y|^\alpha$ 条件负定。$\alpha=2$ 则直接由实直线的平方距离得到。Schoenberg 定理和 Bochner 定理遂给出连续正定函数 $e^{-|x|^\alpha}$ 的唯一有限正测度，质量为在零处的值 $1$。

若 $\alpha>2$ 而存在这样一份测度，利用 $1-e^{-|x|^\alpha}=o(x^2)$ 及 Fatou 引理，
$$
\frac{\pi^2}2\int_{\mathbb R}y^2\,d\mu_\alpha(y)
\le \liminf_{x\to0}\int\frac{1-\cos(\pi xy)}{x^2}\,d\mu_\alpha(y)=0.
$$
则 $\mu_\alpha$ 为单位点质量 $\delta_0$，与变换不恒为 $1$ 矛盾。$\alpha=0$ 在稳定概率的约定 $f(0)=1$ 下不连续，故也排除；若将 $0^0$ 取为 $1$ 且令 $f_0$ 处处等于 $e^{-1}$，则另有平凡的非概率情形 $e^{-1}\delta_0$。

**(b)** 题列的可积范围少了 $1<\alpha<2$。对任一有限正测度 $\nu$，Tonelli 及变量代换给
$$
\int_0^\infty
\frac{\nu(\mathbb R)-\operatorname{Re}\widehat\nu(x)}{x^2}\,dx
=C\int_{\mathbb R}|y|\,d\nu(y),
$$
其中 $C=\pi\int_0^\infty(1-\cos t)t^{-2}dt$ 有限且严格正。取 $\nu=\mu_\alpha$，左边在无穷远总可积，在零附近的被积函数等价于 $x^{\alpha-2}$，故一阶绝对矩有限恰当且仅当 $1<\alpha\le2$。

---
