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

设 $n \geqslant 1$ 是整数。我们把 $R_{+}^{*} \times S_{n}$ 与 $R^{n+1} - \{0\}$ 借助映射 $(t, z) \mapsto tz$ 等同。设 $\omega$ 是球面 $S_{n} \subset R^{n+1}$ 上在 $\mathbf{O}(n + 1, \mathbf{R})$ 下不变的唯一测度，使得测度 $t^{n}dt \otimes \mu$ 与 $R^{n+1} - \{0\}$ 上的 Lebesgue 测度等同（参看 INT，VII，第 116 页，习题 8）。设 $\mu$ 是 $R^{n+1}$ 上测度 $\omega$ 在 $S_{n}$ 到 $R^{n+1}$ 中的单射下的像测度。

**a)** 我们有 $\mu (\mathbf{S}_n) = 2\pi^{(n + 1) / 2}\Gamma (\frac{n + 1}{2})^{-1}$（参看 INT，V，§8，第 7 节）。

**b)** 对每个实数 $k \geqslant 0$，用下式定义函数 $J_{k} \colon R_{+} \to C$：

$$
\mathrm{J} _ {k} (t) = \frac {(t / 2) ^ {k}}{\Gamma (k + \frac {1}{2}) \Gamma (\frac {1}{2})} \int_ {- 1} ^ {1} e ^ {i u t} (1 - u ^ {2}) ^ {k - 1 / 2} d u
$$

对 $t \in R_{+}$（“第一类 Bessel 函数”）。对每个 $x \in R^{n+1}$，有

$$
\mathcal {F} (\mu) (x) = \frac {2 \pi}{\| x \| ^ {(n - 1) / 2}} \mathrm{J} _ {(n - 1) / 2} (2 \pi \| x \|)
$$

其中 $\|x\|$ 是 Euclid 范数。

**c)** 若 $k\in \mathbf{N}$，有

$$
\mathrm{J} _ {k} (t) = \frac {1}{2 \pi} \int_ {0} ^ {2 \pi} \cos (t \sin (u) - k u) d u
$$

对所有 $t \in R_{+}$ 成立。

$d)$ 若 $n$ 为偶数，证明 $\mathcal{F}(\mu)(x)$ 是 $\| x\|^{\pm 1/2}$、$\cos(2\pi \| x\|)$ 与 $\sin(2\pi \| x\|)$ 的多项式；对 $n=2$，有

$$
\mathcal {F} (\mu) (x) = \frac {\sin (2 \pi \| x \|)}{2 \pi \| x \|}.
$$

**e)** 设 g 是 $R_{+}^{*}$ 中具有紧支集的连续函数。置 $f(x) = g(\|x\|^{2}) \|x\|^{1-n/2}$（对所有 $x \in R^{n}$）。则我们有 $\widehat{f}(y) = h(\|y\|^{2}) \|y\|^{1-n/2}$（对 $y \in R^{n}$），其中

$$
h (s) = \pi \int_ {0} ^ {+ \infty} g (t) \mathrm{J} _ {n / 2 - 1} (2 \pi \sqrt {t s}) d t
$$

对所有 $s \in \mathbf{R}_{+}$（“Hankel 变换”）。

## 解答

**a)** 在 $\mathbf R^{n+1}$ 用极坐标积分 $e^{-|x|^2}$，得到 $\pi^{(n+1)/2}=\omega(S_n)\Gamma((n+1)/2)/2$。

**b)** 旋转后设 $x$ 沿第一轴，$r=\|x\|$。球面的第一坐标 $u$ 的分布密度是 $\omega_{n-1}(S_{n-1})(1-u^2)^{(n-2)/2}$，由参数 $(u,\sqrt{1-u^2}\,\eta)$ 的面积元得。代入 $e^{-2\pi iru}$ 后用 $u$ 的对称性，再与 $J_{(n-1)/2}$ 的积分逐项对照，给出题式。原点取连续极限。

**c)** 将定义中的指数展开，奇次项消失，偶次项用 Beta 积分得
$$
J_k(t)=\sum_{m=0}^\infty\frac{(-1)^m(t/2)^{2m+k}}{m!\,\Gamma(m+k+1)}.
$$
另一方面 $e^{it\sin u}=\exp((t/2)e^{iu})\exp(-(t/2)e^{-iu})$。取 $k$ 次 Fourier 系数，由双幂级数得同一个实级数，取实部即得题式。

**d)** 从级数递推 $J_{k+1}(t)=kJ_k(t)/t-J_k'(t)$，而 $J_{1/2}(t)=\sqrt{2/(\pi t)}\sin t$ 直接来自积分，遂得到所有半整数阶所需性质。对 $n=2$，以题给的面积测度，公式是 $4\pi\sin(2\pi r)/(2\pi r)$。题式对应把球面测度改成概率测度。

**e)** 在 $\mathbf R^n$ 用极坐标及 b) 的球面积分（$n=1$ 时直接在球面两点求和，$J_{-1/2}(v)=\sqrt{2/(\pi v)}\cos v$，可用同一幂级数定义）。对 $r=\|y\|>0$ 得
$$
\widehat f(y)=2\pi r^{1-n/2}\int_0^\infty g(\rho^2)J_{n/2-1}(2\pi r\rho)\rho\,d\rho.
$$
取 $t=\rho^2$ 得所求，$y=0$ 以整个乘积的连续极限解释。

---
