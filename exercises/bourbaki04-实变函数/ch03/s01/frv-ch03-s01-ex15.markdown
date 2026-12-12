## 题面

设 $u$ 与 $v$ 是 $x$ 的两个多项式（实系数），使得恒有 $\sqrt{1 - u^2} = v\sqrt{1 - x^2}$ ；试证：若 $n$ 是 $u$ 的次数，则 $u' = nv$ ；并推出 $u(x) = \cos(n\operatorname{Arc}\cos x)$ 。

## 解答

原题的归一化结论欠缺条件。例如 $u(x)=-x,\ v(x)=1$ 满足根号恒等式，但 $u'=-1\ne nv$，也有 $u\ne\cos(\operatorname{Arc}\cos x)$。

事实上，平方给出 $u^2-(x^2-1)v^2=1$。令 $X=(z+z^{-1})/2$，考虑 Laurent 多项式
$$
P(z)=u(X)+\frac{z-z^{-1}}2 v(X).
$$
恒有 $P(z)P(z^{-1})=1$。Laurent 多项式可逆当且仅当它是单项式（比较乘积的最高、最低次数），故 $P(z)=\varepsilon z^m$，$\varepsilon=\pm1$。加、减 $P(z^{-1})$，取 $z=e^{i\theta}$、$0<\theta<\pi$，便得
$$
u(\cos\theta)=\varepsilon\cos(m\theta),\qquad
v(\cos\theta)=\varepsilon\frac{\sin(m\theta)}{\sin\theta}.
$$
第二式中的正弦商对 $|m|\ge2$ 在此区间变号，而原根号恒等式要求 $v\ge0$，所以若用通常的非负平方根，只可能有 $m=0$ 或 $|m|=1$。完整解为 $(u,v)=(1,0),(-1,0),(x,1),(-x,1)$。若再规定 $u(1)=1$，则题中两项结论均成立。若原意是允许以带符号的平方根覆盖全部次数，则平方后的恒等式给出相应的全部切比雪夫多项式及符号选择，如上两式所示。

---
