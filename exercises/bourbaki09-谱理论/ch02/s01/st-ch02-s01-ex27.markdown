## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

设 $f$ 是 $\mathcal{S}(\mathbf{R})$ 中的一个函数，其 $\mathrm{L}^2$ 范数等于 1。我们有（不确定性原理）不等式

$$
\left(\int_ {\mathbf {R}} x ^ {2} | f (x) | ^ {2} d x\right) \left(\int_ {\mathbf {R}} t ^ {2} | \widehat {f} (t) | ^ {2} d t\right) \geqslant \frac {1}{(4 \pi) ^ {2}}
$$

（注意到

$$
- \frac {1}{2} = \mathcal {R} \Bigl (\int_ {\mathbf {R}} x f (x) \overline {{f ^ {\prime} (x)}} d x \Bigr),
$$

并应用 Cauchy–Schwarz 不等式。）确定等号成立的情形。

## 解答

分部积分给
$$
2\Re\int x f(x)\overline{f'(x)}\,dx
=\int x(|f|^2)'\,dx=-\|f\|_2^2=-1.
$$
用 Cauchy–Schwarz 及 $\|f'\|_2=2\pi\|t\widehat f(t)\|_2$ 得题式。等号要求 $f'$ 与 $xf$ 线性相关且上式的内积为负实数，故 $f'=-a xf$，$a>0$。解得 $f(x)=Ce^{-ax^2/2}$，归一化要求 $|C|=(a/\pi)^{1/4}$；这些函数确实取等。

---
