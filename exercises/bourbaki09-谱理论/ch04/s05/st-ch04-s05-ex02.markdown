## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 E 为复希尔伯特空间，u 为 E 上的一个正规部分算子。我们用 $p_{A}$ 表示 u 在 A 上的谱投影。设 a < b 为实数。我们有

$$
\frac {1}{2} (p _ {[ a, b ]} + p _ {] a, b [}) = \lim _ {\varepsilon \rightarrow 0} \frac {1}{2 i \pi} \int_ {a} ^ {b} \big (\mathrm{R} (u, t - i \varepsilon) - \mathrm{R} (u, t + i \varepsilon) \big) d t,
$$

在赋有逐点收敛拓扑的空间 $\mathcal{L}(\mathrm{E})$ 中成立（“斯通公式”）。

## 解答

一般正规算子时，式子未必有定义。取 $\ell^2(\mathbb N_{\ge1})$ 上 $ue_n=(i/n)e_n$、$a=-1,b=1$。当 $\varepsilon=1/n$ 且 $t=0$ 时，$t+i\varepsilon$ 是 $u$ 的特征值，所需预解式不存在。即使要求两条线一直在预解集内，强收敛也可能失败。例如对角本征值改成 $z_n=b+e^{-n^3}+i/n$，它们全在积分区间右侧。取 $\varepsilon=1/n$，上方预解式在第 $n$ 个坐标上的积分为 $\log(e^{-n^3})-\log(b-a+e^{-n^3})$，绝对值为 $n^3+O(1)$；下方积分绝对值至多 $(b-a)n/2$。故所得算子范数无界，不能强收敛。以下给出标准的自伴情形，$\varepsilon$ 取正侧趋零。

按本书约定 $R(u,z)=(z-u)^{-1}$。当 $u=u^*$，右端对固定 $\varepsilon>0$ 是谱函数
$$
F_\varepsilon(s)=\frac1\pi\int_a^b\frac{\varepsilon}{(t-s)^2+\varepsilon^2}\,dt
=\frac1\pi\left(\arctan\frac{b-s}{\varepsilon}-\arctan\frac{a-s}{\varepsilon}\right)
$$
在 $u$ 上的值。这里先对固定 $\varepsilon$ 作算子范数积分，等于标量谱积分的交换由一致有界性得到。$F_\varepsilon$ 在实轴上介于 $0$ 与 $1$，且逐点趋于 $\tfrac12(\mathbf1_{[a,b]}+\mathbf1_{(a,b)})$：内部为 $1$，两个端点各为 $1/2$，外部为 $0$。对每个向量的谱测度，支配收敛应用于差的绝对值平方，得到所求强极限。如果从负侧趋近，积分变号，故印本的极限也应明写为 $\varepsilon\downarrow0$。

---
