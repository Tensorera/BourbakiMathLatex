## 题面

除非另有说明，以下巴拿赫空间与希尔伯特空间均假定为复空间。

设 E 为复巴拿赫空间。E 上的连续半群是指一个映射 $s\colon\mathbf{R}_{+}\to\mathcal{L}(\mathrm{E})$ ，它满足

**(i)** $s(0) = 1_{\mathrm{E}}$ ；

**(ii)** 从 $R_{+} \times E \to E$ 、由 $(t, x) \mapsto s(t)x$ 定义的映射是连续的；

**(iii)** 对 $t_1$ 与 $t_2$ （均属于 $\mathbf{R}_{+}$ ） ，有 $s(t_1 + t_2) = s(t_1)s(t_2)$ 。

我们考虑 E 上的一个连续半群 s。

**a)** 存在实数 C ≥ 0 与 M ≥ 0，使得

$$
\| s (t) \| \leqslant \mathrm{Ce} ^ {\mathrm{Mt}}
$$

对所有 $t \in R_{+}$ 成立。（设 a > 0；证明 $\|s(t)\|$ 在 $t \in [0, a]$ 上有界。）在本习题的其余部分，我们固定这样的数。

**b)** 设 D 为 $x \in E$ 中使得映射 $\psi_{x}$ （从 $R_{+}$ 到 E 、由 $t \mapsto s(t)x$ 定义）在 0 处可微的那些 x 组成的集合。空间 D 在 E 中稠密；由 $u(x) = -\psi_{x}'(0)$ 定义的从 D 到 E 的映射 u 是 E 上的一个闭部分算子，称为半群 s 的无穷小生成元。

**c)** 设 $\lambda$ 为使 $\mathcal{R}(\lambda) < -\mathrm{M}$ 的复数。公式

$$
v _ {\lambda} = - \int_ {\mathbf {R} _ {+}} e ^ {\lambda t} s (t) d t
$$

定义 E 的一个自同态。

$d)$ $v_{\lambda}$ 的像包含于 $\operatorname{dom}(u)$ ，并且我们有 $u \circ v_{\lambda} = -1_{\mathrm{E}} - \lambda v_{\lambda}$ 。

**e)** 我们有 $u \circ v_{\lambda} = v_{\lambda} \circ u$ 。

$f)$ 复数 $\lambda$ 属于 $u$ 的预解集，并且我们有 $v_{\lambda} = -\mathrm{R}(u,\lambda)$ 。

**g)** 我们有

$$
\| v _ {\lambda} ^ {n} \| \leqslant \frac {\mathrm{C}}{| \mathcal {R} (\lambda) + \mathrm{M} | ^ {n}}
$$

对所有 $n \in N$ 成立。

## 解答

**(a)** 对每个 $x$，$t\mapsto s(t)x$ 连续，所以在任意 $[0,a]$ 上有界。一致有界原理给出 $K=\sup_{t\in[0,1]}\|s(t)\|<\infty$。取 $K$ 至少为 $1$，对 $t=n+r$（$n$ 非负整数，$0\le r<1$），半群律给出 $\|s(t)\|\le K^{n+1}\le K e^{t\log K}$。

**(b)** 对 $x\in E$、$a>0$，令 $x_a=a^{-1}\int_0^a s(r)x\,dr$。由半群律换元可得
$$
\lim_{h\downarrow0}\frac{s(h)x_a-x_a}{h}
=a^{-1}(s(a)x-x).
$$
故 $x_a\in D$，而 $x_a\to x$ 当 $a\downarrow0$，所以 $D$ 稠密。设 $x\in D$，差商与 $s(t)$ 交换，故 $s(t)x\in D$，且轨道在 $t>0$（及 $0$ 处右侧）的导数为 $-s(t)ux$。对左差商可将其写成 $s(t-h)$ 乘以 $0$ 处的差商，使用局部一致有界性即可。于是
$$
s(t)x-x=-\int_0^t s(r)u x\,dr.
$$
若 $x_n\to x$、$u x_n\to z$，在此式取极限得到 $s(t)x-x=-\int_0^t s(r)z\,dr$。除以 $t$ 并令 $t\downarrow0$，得 $x\in D$ 且 $ux=z$。故 $u$ 闭。

**(c)** 逐向量作 Bochner 积分。被积函数强连续，范数至多 $C e^{(\operatorname{Re}\lambda+M)t}\|x\|$，可积，因此 $v_\lambda\in\mathcal L(E)$。

**(d)** 保留题中 $v_\lambda$ 的定义，半群律给出
$$
s(h)v_\lambda x=e^{-\lambda h}v_\lambda x+
e^{-\lambda h}\int_0^h e^{\lambda r}s(r)x\,dr.
$$
所以像包含于 $D$，且 $u v_\lambda=\lambda v_\lambda-I$。这里题面与法文原版的 $\lambda v_\lambda$ 项符号应为正号。

**(e)** $v_\lambda$ 与各 $s(h)$ 交换，故对 $x\in D$，在差商中取极限得 $u v_\lambda x=v_\lambda u x$。这个等式在 $D$ 上成立；左边单独作为复合算子的定义域为整个 $E$。

**(f)** (d) 给出 $(\lambda I-u)v_\lambda=I$，而 (e) 给出 $v_\lambda(\lambda I-u)x=x$ 对 $x\in D$ 成立。因此 $\lambda$ 在预解集内，且按正文 $R(u,\lambda)=(\lambda I-u)^{-1}$ 的约定，有 $v_\lambda=R(u,\lambda)$。题面与法文原版在此多写了负号。取 $u=0$、$s(t)=I$ 时，$v_\lambda=\lambda^{-1}I$，已经同时反驳 (d)、(f) 的字面符号。

**(g)** 对 $n\ge1$，反复积分并用半群律得到
$$
v_\lambda^n x=\frac{(-1)^n}{(n-1)!}\int_0^\infty t^{n-1}e^{\lambda t}s(t)x\,dt.
$$
这里 Fubini 由指数上界保证，权重 $t^{n-1}/(n-1)!$ 是总时间为 $t$ 的 $n$ 个非负变量的卷积密度。由 $\int_0^\infty t^{n-1}e^{-bt}\,dt=(n-1)!/b^n$，取 $b=-\operatorname{Re}\lambda-M>0$，即得估计。$n=0$ 时由 $s(0)=I$ 得 $C\ge\|I\|$。

---
