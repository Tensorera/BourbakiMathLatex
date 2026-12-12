## 题面

**第 4 题**

设 Y 是只有唯一泛点 y 的不可约空间，X 是一个拓扑空间，$f: X \rightarrow Y$ 是一个连续映射。

**(a)** 设 $\mathbf{Z}$ 是 $\mathbf{X}$ 的一个不可约分支，它与 $f^{-1}(y), f(\mathbf{Z})$ 中的前者相交；则其像在 $\mathbf{Y}$ 中稠密。

**(b)** 给出一个例子，其中 $f(\mathbf{X})$ 在 $\mathbf{Y}$ 中稠密，但 $f^{-1}(y)$ 为空（取 $\mathbf{X}$ 为 $\mathbf{Y}$ 的一个子空间）。

**(c)** 证明：若 $\mathbf{Z}$ 有一个泛点 $z$ 且 $f(\mathbf{Z})$ 在 $\mathbf{Y}$ 中稠密，则 $f(z) = y$ ，且 $z$ 是 $\mathbf{Z} \cap f^{-1}(y)$ 的一个泛点。

## 解答

**(a)** 若 $Z\cap f^{-1}(y)\ne\varnothing$，则 $f(Z)$ 包含泛点 $y$，因而稠密。

**(b)** 取 $Y=\operatorname{Spec}\mathbb Z$，其唯一泛点 $y=(0)$。令 $X$ 是所有 $(p)$（$p$ 为素数）所成的子空间，$f$ 为包含。因 $\bigcap_p (p)=0$，$X$ 在 $Y$ 中稠密，却没有点映到 $(0)$。

**(c)** 限制到 $Z$ 后用第 2 题 (c)，得 $f(z)=y$。而在含有 $z$ 的子空间 $Z\cap f^{-1}(y)$ 中，$\{z\}$ 的闭包等于 $\overline{\{z\}}^{\,Z}$ 与子空间的交，故就是整个子空间。

---
