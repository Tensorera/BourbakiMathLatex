## 题面

设 $K_{0}$ 是特征为 p > 0 的域，$\mathbf{K} = \mathbf{K}_{0}(\mathbf{X}, \mathbf{Y})$ 是 $K_{0}$ 上两个未定元的有理分式域，U 与 V 是两个未定元，$\Omega$ 是 $\mathbf{K}(\mathbf{U}, \mathbf{V})$ 的一个代数闭扩张，$\mathbf{E} = \mathbf{K}(\mathbf{U}, u)$ ，其中 $u^{p} = X + YU^{p}$ ，而 $F = K(V, v)$ ，其中 $v^{p} = X + YV^{p}$ ；E 与 F 在 K 上不是可分的（V，第 178 页，习题 6，c））。

a) 证明 $\mathbf{K}$ 在 $\mathbf{E}$ 中与在 $\mathbf{F}$ 中都是相对代数封闭的（若 $x \in \mathbf{E}$ 在 $\mathbf{K}$ 上是代数的，证明必有 $x^p \in \mathbf{K}$ ；若 $x \notin \mathbf{K}$ ，则 $\mathbf{E} = \mathbf{K}(\mathbf{U}, x)$ ，由此推出 $\mathbf{X}^{1/p}$ 与 $\mathbf{Y}^{1/p}$ 将属于 $\mathbf{K}(x)$ ）。

b) 证明 E 与 F 在 K 上线性不相交，但 K 在 $\mathbf{K}(\mathbf{E} \cup \mathbf{F})$ 中不是相对代数封闭的。（证明 $X^{1/p} \in \mathbf{K}(\mathbf{E} \cup \mathbf{F})$ ；由此推出 v 不能属于 $\mathbf{E}(\mathbf{V})$ ，并由此得出 E 与 F 在 K 上线性不相交。）

## 解答

**a)** 设 $x\in E$ 在 $K$ 上代数，则 $x^p\in E^p\subset K(U^p)$，所以 $x^p\in K$（底域在有理函数域中相对代数封闭）。$u^p=X+YU^p$ 在 $K(U)$ 中的 $X$ 偏导数为 $1$，故它不是 $K(U)$ 中的 $p$ 次幂，$[E:K(U)]=p$。如果 $x\notin K$，则也有 $x\notin K(U)$，于是 $E=K(U,x)$。在 $K^{p^{-1}}(U)$ 中写 $u=X^{1/p}+Y^{1/p}U$。因为 $U$ 在 $K^{p^{-1}}$ 上超越，若这一次多项式属于 $K(x)(U)$，其两个系数都属于 $K(x)$（可对其在 $K(x)[U]$ 中的分子分母做多项式除法）。但 $[K(X^{1/p},Y^{1/p}):K]=p^2$，这是两个独立变量的单项式基所给出的次数，而 $[K(x):K]=p$。矛盾。因此 $x\in K$，即 $K$ 在 $E$ 中相对代数封闭。对 $F$ 将 $U,u$ 换成 $V,v$ 即得相同结论。

**b)** 在 $EF$ 中，
$$
Y^{1/p}=\frac{u-v}{U-V},\qquad X^{1/p}=u-Y^{1/p}U.
$$
所以 $K$ 在 $EF$ 中不相对代数封闭。另一方面，$V$ 在 $E$ 上超越，而 $K$ 在 $E$ 中相对代数封闭，故 $E(V)$ 不含 $X^{1/p}$。于是 $v\notin E(V)$，所以 $T^p-X-YV^p$ 在 $E(V)$ 上不可约。$E$ 与 $K(V)$ 在 $K$ 上线性不相交，且 $F/K(V)$ 的基 $1,v,\ldots,v^{p-1}$ 仍在 $E(V)$ 上无关。将张量按这组基展开，便得到 $E\otimes_K F$ 的乘法映射为单射，即 $E$、$F$ 线性不相交。

---
