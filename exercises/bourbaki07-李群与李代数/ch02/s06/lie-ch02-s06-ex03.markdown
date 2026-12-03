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

---
