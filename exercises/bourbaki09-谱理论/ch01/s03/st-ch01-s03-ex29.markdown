## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

\* 设 X 为紧实流形。给 $\mathcal{C}^{\infty}(\mathrm{X})$ 赋以函数及其各阶导数一致收敛的拓扑；它是一个 Fréchet 空间。设 A 为 $\mathcal{C}(\mathrm{X})$ 的一个子代数。假设 A 赋有一个使它成为 Banach 代数的范数 $f \mapsto \| f\|_{\mathrm{A}}$，且 A 到 $\mathcal{C}(\mathrm{X})$ 中的典范单射连续。再假设 $\mathcal{C}^{\infty}(\mathrm{X})$ 含于 A 中且在 A 中稠密。

**a)** 存在常数 $C \geqslant 0$ 与整数 $k \in N$，使得对一切 $f \in \mathcal{C}^{\infty}(X)$，有

$$
\| f \| _ {\mathrm{A}} \leqslant \operatorname * {C} \sup _ {x \in \mathrm{X}} | f ^ {(k)} (x) |.
$$

**b)** 子代数 A 在 $\mathcal{C}(\mathrm{X})$ 中是全的。（设 $f \in \mathrm{A}$ 在 X 上不取零值，并设 $\delta = \inf_{x \in \mathrm{X}} |f(x)|$；选取 $g \in \mathcal{C}^{\infty}(\mathrm{X})$ 使 $\|f - g\|_{\mathrm{A}} < \delta/3$，然后在 $f^{-1} = g^{-1} \sum_{n \in \mathbf{N}} ((g - f)/g)^{n}$ 中写出 $\mathcal{C}(\mathrm{X})$，并验证该级数在 A 中收敛。）

**c)** 由此给出 Wiener 定理（I，第 38 页的例）的一个新证明。

## 解答

a) $C^\infty(X)\to A$ 图像闭：Fréchet 收敛与 A 范数收敛分别都给一致收敛，故若两种极限皆存在，二者相同。闭图像定理给连续性，亦即存在 $k,C$ 使 $\|f\|_A\le C p_k(f)$，其中 $p_k$ 为经有限图册取直到 $k$ 阶的各导数一致范数（或固定联络以此定义）。题中单独写第 $k$ 阶最高导数若按字面读，须补上低阶项，否则常数可被消去。

b) 任取 A 的字符 $\chi$，限制到 $C^\infty(X)$ 是含幺字符。其核必有共同零点。否则有限个核内元素 $g_j$ 的 $\sum |g_j|^2$ 处处正而在核中，但它的倒数光滑，矛盾。在共同零点 $x$，对每个 $g$ 用 $g-\chi(g)1$ 即得 $\chi(g)=g(x)$。由密度及连续性，$\chi(f)=f(x)$ 对全 A 成立。因而 $f$ 在 X 上无零点时谱中无零点，即在 A 中可逆。也可校验提示的级数：选光滑 $g$ 使 $\|f-g\|_\infty<\delta/3$，则 $g^{-1}$ 光滑，而 $h=(g-f)g^{-1}$ 的 A 中谱半径等于其一致范数（字符均为评价），小于 $1$，故 $\sum h^n$ 在 A 中收敛。

c) 对 $X=\mathbb T$，取 A 为绝对可和 Fourier 系数的函数所成的 Wiener 代数，范数为系数的 $\ell^1$ 和。卷积给 Banach 代数且一致范数被它支配。光滑函数的 Fourier 系数快速下降，故属 A；三角多项式由截断在该范数中稠密。用 b)，处处非零的 Wiener 代数元素的倒数仍有绝对可和 Fourier 系数，即 Wiener 定理。

---
