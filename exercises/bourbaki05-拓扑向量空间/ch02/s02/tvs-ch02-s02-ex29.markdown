## 题面

设 E 是一个 Hausdorff 拓扑向量空间，C 是 E 中一个以 0 为顶点的非尖非空开凸锥。用 V 记 0 在 E 中的一个凸邻域。若 f 是在 C ∩ V 中定义且上有界的凸函数，证明：$f(x)$ 当 x 趋于 0（其中 $x \in C \cap V$）时趋于一个有限极限。（设 $\beta = \limsup_{x \to 0, x \in C \cap V} f(x)$；设法得出矛盾，

即假设对某个 $\alpha > 0$ 与每个邻域 $\mathbf{W}$（$0$ 的），存在一点 $y \in \mathbf{C} \cap \mathbf{V} \cap \mathbf{W}$，使 $f(y) < \beta - \alpha$。证明：存在 $a \in \mathbf{C} \cap \mathbf{V}$，使 $f(\rho a) \geqslant \beta - \frac{1}{2}\alpha$ 对 $0 < \rho \leqslant 1$ 成立；由此推出：在连接一点 $\rho a$（$\rho$ 充分小）与一点 $y$（属于 $\mathbf{C} \cap \mathbf{V}$，满足 $f(y) < \beta - \alpha$，且充分接近 $0$）的直线上，存在 $\mathbf{C} \cap \mathbf{V}$ 中的点，在该处 $f$ 任意大。）

## 解答

记统一上界为 $M$，取 $a\in C\cap\operatorname{int}V$。实变量凸函数 $t\mapsto f(ta)$ 在 $(0,1]$ 上有有限的左端极限 $L$：相邻割线斜率单调，保证端点处有广义极限且不能为 $-\infty$（用任意两个固定内点的割线给靠近左端的线性下界），而 $M$ 排除了 $+\infty$。

固定 $0<\delta<1$。当 $y\in C\cap V$ 足够接近零时，$z=a-(1-\delta)y/\delta$ 属于 $C\cap V$。由 $\delta a=(1-\delta)y+\delta z$ 得
$$
f(y)\ge\frac{f(\delta a)-\delta M}{1-\delta}.
$$
再取 $y$ 足够接近零使 $y/\delta\in C\cap\operatorname{int}V$。对每个这样固定的 $y$，若 $t>0$ 充分小，$z_t=y/\delta-(1-\delta)t a/\delta\in C\cap V$。由 $y=(1-\delta)ta+\delta z_t$ 得 $f(y)\le(1-\delta)f(ta)+\delta M$，令 $t\downarrow0$ 得上界 $(1-\delta)L+\delta M$。两个界对充分靠近零的 $y$ 都成立，令 $\delta\downarrow0$ 得到所需极限 $L$。

---
