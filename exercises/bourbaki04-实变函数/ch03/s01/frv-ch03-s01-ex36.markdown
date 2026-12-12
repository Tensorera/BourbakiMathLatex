## 题面

由上面的习题 33 c) 以及 II, p.~88, exerc. 9 推出

$$
\int_ {0} ^ {+ \infty} \sin x ^ {2} d x = \frac {1}{2} \sqrt {\frac {\pi}{2}}.
$$

## 解答

在右半平面上定义 $F(w)=\int_0^\infty e^{-wx^2}\,dx$。紧子集上被积函数及参数导数均由带正衰减的高斯函数乘多项式控制，故 $F$ 全纯。对实 $w>0$，第 33 题经尺度变换给出 $F(w)=\sqrt\pi/(2\sqrt w)$。由恒等定理，此式在右半平面成立，平方根取在正实轴为正的分支。

令 $w=\varepsilon-i$，$\varepsilon>0$。在 $(R,\infty)$ 上，利用 $(e^{ix^2})'=2ix e^{ix^2}$ 分部积分；$e^{-\varepsilon x^2}/x$ 递减趋于零，故尾积分的模不超过 $1/R$，且这一估计对 $\varepsilon\ge0$ 一致。于是令 $\varepsilon\downarrow0$，有限区间上以及尾积分都可取极限，得到
$$
\int_0^\infty e^{ix^2}\,dx=\frac{\sqrt\pi}{2}e^{i\pi/4}.
$$
取虚部即为题式。

---
