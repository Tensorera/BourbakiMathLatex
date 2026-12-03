## 题面

设 G 是一个群，H 是 G 的一个正规子群，使得 G/H 是有限 n 阶循环群。设 x 是 G 中的一个元素，其像 $\bar{x}$ 在 G/H 中生成 G/H。设 $\phi$ 是 H 的自同构 $h \mapsto xhx^{-1}$，并设 $y = x^{n}$；于是 $y \in H$。证明 $\phi(y) = y$，并且 $\phi^{n}$ 是由 y 定义的 H 的内自同构。设 $\tau$ 是 Z 在 H 上的作用，由 $(m, h) \mapsto \phi^{m}(h)$ 定义，并设 $E = H \times_{\tau} Z$ 为相应的半直积。证明 E 的元素 $(y^{-1}, n)$ 生成 E 的一个中心子群 $C_{y}$，且商 $E/C_{y}$ 与 G 同构。

## 解答

因为 $y=x^n$，有 $xyx^{-1}=y$，所以 $\phi(y)=y$。对 $h\in H$，$\phi^n(h)=x^nhx^{-n}=yhy^{-1}$。

半直积的乘法是 $(h,m)(h',m')=(h\phi^m(h'),m+m')$。由上述两式，

$$
(y^{-1},n)(h,m)=(hy^{-1},n+m)=(h,m)(y^{-1},n).
$$

因此 $C_y=\langle(y^{-1},n)\rangle$ 包含在中心内。映射 $F:E\to G$ 定义为 $F(h,m)=hx^m$，由 $\phi^m(h')=x^mh'x^{-m}$ 可知它是同态。因为 $\bar x$ 生成 $G/H$，$F$ 满射。若 $hx^m=e$，则 $m=kn$ 且 $h=y^{-k}$。反之，这样的元素都在核中。由 $\phi(y)=y$，$(y^{-1},n)^k=(y^{-k},kn)$，故 $\ker F=C_y$，于是 $E/C_y\simeq G$。

---
