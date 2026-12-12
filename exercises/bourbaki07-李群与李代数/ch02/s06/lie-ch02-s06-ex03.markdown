## 题面

**第 3 题**

令 $\mathbf{M}(\mathbf{U},\mathbf{V}) = \mathbf{H}(-\mathbf{U},\mathbf{U} + \mathbf{V})$。于是

$$
\exp (\mathrm{M} (\mathrm{U}, \mathrm{V})) = \exp (- \mathrm{U}). \exp (\mathrm{U} + \mathrm{V}).
$$

令 $M_{1}(U, V)$（相应地，$H_{1}(U, V)$）表示级数 M（相应地，H）中关于 V 的次数为 1 的双齐次项之和。

**(a)** 证明

$$
\mathrm{M} _ {1} (\mathrm{U}, \mathrm{V}) = \sum_ {n = 0} ^ {\infty} \frac {(- 1) ^ {n}}{(n + 1) !} (\mathrm{adU}) ^ {n} (\mathrm{V}) = (f (\mathrm{adU})) (\mathrm{V})
$$

其中 $f(\mathrm{T}) = (1 - e^{-\mathrm{T}}) / \mathrm{T}$。

（论证与命题 5 的证明相同。也可以利用恒等式将其归结为命题 5：

$$
\exp (\mathrm{U}). \exp (\mathrm{M} (\mathrm{U}, \mathrm{V})). \exp (- \mathrm{U}) = \exp (\mathrm{H} (\mathrm{U} + \mathrm{V}, - \mathrm{U})),
$$

并结合习题 1。）

**(b)** 证明 $\mathrm{H}(\mathrm{U},\mathrm{M}(\mathrm{U},\mathrm{V})) = \mathrm{U} + \mathrm{V}$。推出

$$
\mathrm{H} _ {1} (\mathrm{U}, \mathrm{M} _ {1} (\mathrm{U}, \mathrm{V})) = \mathrm{V}.
$$

**(c)** 令 $g(\mathrm{T}) = 1 / f(\mathrm{T}) = 1 + \mathrm{T} / 2 + \sum_{n=1}^{\infty} \frac{1}{(2n)!} b_{2n}\mathrm{T}^{2n}$，其中 $b_{2n}$ 是

伯努利数（《实变函数》，第六章，§ 1，第 4 号）。证明

$$
\mathrm{H} _ {1} (\mathrm{U}, \mathrm{V}) = (g (\operatorname{ad} \mathrm{U})) (\mathrm{V}) = \mathrm{V} + \frac {1}{2} [ \mathrm{U}, \mathrm{V} ] + \sum_ {n = 1} ^ {\infty} \frac {1}{(2 n) !} b _ {2 n} (\operatorname{ad} \mathrm{U}) ^ {2 n} (\mathrm{V}).
$$

写出 $H_{1}(U, V)$ 展开的前几项：

$$
\begin{array}{r l} \mathrm{H} _ {1} (\mathrm{U}, \mathrm{V}) & = \mathrm{V} + \frac {1}{2} (\mathrm{adU}) (\mathrm{V}) + \frac {1}{12} (\mathrm{adU}) ^ {2} (\mathrm{V}) - \frac {1}{720} (\mathrm{adU}) ^ {4} (\mathrm{V}) \\ & + \frac {1}{30240} (\mathrm{adU}) ^ {6} (\mathrm{V}) - \dots \end{array}
$$

**(d)** 证明 H(U, V) 中关于 U 的次数为 1 的双齐次项之和为级数：

$$
\mathrm{U} + \frac {1}{2} [ \mathrm{U}, \mathrm{V} ] + \sum_ {n = 1} ^ {\infty} \frac {1}{(2 n) !} b _ {2 n} (\mathrm{adV}) ^ {2 n} (\mathrm{U}).
$$

（将 (c) 应用于 H(V, U)，并使用习题 2 将 H(V, U) 转换为 H(U, V)。）(e) 令 W 为另一个不定元，令 X(U, V, W) 为 H(U, V + W) 中关于 W 的次数为 1 的三齐次项之和。证明

$$
\mathrm{X} (\mathrm{U}, \mathrm{H} _ {1} (\mathrm{V}, \mathrm{W})) = \mathrm{H} _ {1} (\mathrm{H} (\mathrm{U}, \mathrm{V}), \mathrm{W}).
$$

（使用恒等式 $\mathrm{H}(\mathrm{U},\mathrm{H}(\mathrm{V},\mathrm{W})) = \mathrm{H}(\mathrm{H}(\mathrm{U},\mathrm{V}),\mathrm{W}).$）推出

$$
\mathrm{X} (\mathrm{U}, \mathrm{V}, \mathrm{W}) = (g (\operatorname{ad} \mathrm{H} (\mathrm{U}, \mathrm{V})) \circ f (\operatorname{ad} \mathrm{V})) (\mathrm{W}).
$$

## 解答

**(a)** 取 $e^{-U}e^{U+tV}$ 中 $t$ 的一次项。由逐项展开指数，该项为
$$
e^{-U}\int_0^1 e^{(1-s)U}V e^{sU}\,ds
=\int_0^1 e^{-sU}Ve^{sU}\,ds.
$$
这里积分是对形式系数逐项作有理多项式积分；第一式由 $\int_0^1(1-s)^a s^b ds=a!b!/(a+b+1)!$ 可直接核对。因为 $M(U,0)=0$，$e^{M(U,tV)}$ 的 $t$ 一次项就是 $M_1(U,V)$。再应用第 1 题的共轭公式并逐项积分，得到
$M_1=\sum_{n\ge0}(-1)^n(\operatorname{ad}U)^n(V)/(n+1)!=f(\operatorname{ad}U)V$。

**(b)** 乘 $e^U e^{M(U,V)}=e^{U+V}$，取对数给 $H(U,M(U,V))=U+V$。因 $M(U,0)=0$，在此式中比较 $V$ 次数一的项，只能由外部 $H_1$ 和内部 $M_1$ 给出，所以 $H_1(U,M_1(U,V))=V$。

**(c)** $f$ 的常数项为 $1$。将 (b) 中的线性算子取逆，得 $H_1(U,V)=g(\operatorname{ad}U)V$。而 $g(T)=T/(1-e^{-T})=T+T/(e^T-1)$，后者以伯努利数展开，首项为
$$
g(T)=1+\frac T2+\frac{T^2}{12}-\frac{T^4}{720}+\frac{T^6}{30240}+\cdots.
$$
代入 $\operatorname{ad}U$ 便得到题中的全式及所列首项。

**(d)** 第 2 题给出 $H(U,V)=e^{\operatorname{ad}U}H(V,U)$。右端关于 $U$ 一次的总和是 $H_1(V,U)+[U,V]$，因为 $H(V,0)=V$。用 (c)，一次括号合为 $\tfrac12[U,V]$，偶次项正为所列和。

**(e)** 若 $X(U,V,W)$ 表示题给的关于 $W$ 一次项，则第一式的左边应写作 $X(U,V,H_1(V,W))$，保留中间变量 $V$。在结合式 $H(U,H(V,W))=H(H(U,V),W)$ 中取 $W$ 一次项，即得
$$
X(U,V,H_1(V,W))=H_1(H(U,V),W).
$$
由 (c) 将右边写为 $g(\operatorname{ad}H(U,V))W$，左边第三变量里的变换为 $g(\operatorname{ad}V)$。用逆算子 $f(\operatorname{ad}V)$ 代入 $W$，便得到
$X(U,V,W)=g(\operatorname{ad}H(U,V))f(\operatorname{ad}V)W$。

---
