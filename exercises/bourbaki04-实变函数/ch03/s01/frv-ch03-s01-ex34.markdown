## 题面

a) 试证：对 $\alpha > 0$ ，下列函数的导数

$$
\mathrm{I} (\alpha) = \int_ {0} ^ {+ \infty} e ^ {- \alpha x} \frac {\sin x}{x} d x
$$

等于 $-\int_{0}^{+\infty}e^{-\alpha x}\sin x dx$ 。

b) 由此推出 $\int_0^{+\infty}\frac{\sin x}{x} dx = \frac{\pi}{2}.$

## 解答

a) 对 $\alpha$ 在 $(0,\infty)$ 的任一紧区间内，参数导数 $-e^{-\alpha x}\sin x$ 受可积函数 $e^{-\alpha_0 x}$ 控制，其中 $\alpha_0>0$ 是区间左端。于是可逐项求导。取复指数的虚部，直接积分得 $I'(\alpha)=-1/(1+\alpha^2)$。且 $|\sin x/x|\le1$ 给出 $|I(\alpha)|\le1/\alpha$，故 $I(\alpha)=\pi/2-\arctan\alpha$。

b) 函数 $g_\alpha(x)=e^{-\alpha x}/x$ 对 $\alpha\ge0$ 在 $x>0$ 上递减趋零。分部积分（$\sin x$ 有有界原函数）给出从 $R$ 到任意上限的尾积分的绝对值不超过 $2/R$，对所有 $\alpha\ge0$ 一致。有限区间上可令 $\alpha\downarrow0$ 取极限，所以 $I(0)=\lim_{\alpha\downarrow0}I(\alpha)=\pi/2$，此处左侧是题中的通常反常积分。

---
