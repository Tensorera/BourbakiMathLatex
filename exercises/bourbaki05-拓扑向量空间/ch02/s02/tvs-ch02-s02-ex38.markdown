## 题面

设 $\mathbf{X}$ 是仿射空间 $\mathbf{E}$ 的一个凸集，$p$ 是 $\mathbf{E}$ 到第二个仿射线性空间 $\mathbf{E}_1$ 中的一个仿射线性映射。记 $\mathbf{X}_1 = p(\mathbf{X})$。对每个实值函数 $f$（定义在 $\mathbf{X}$ 中）以及每个 $x_1 \in \mathbf{X}_1$，令

$$
f _ {1} (x _ {1}) = \inf _ {p (x) = x _ {1}} f (x).
$$

证明：若 $f$ 是凸的，且 $f_{1}(x_{1}) > -\infty$ 对所有 $x_{1} \in X_{1}$ 成立，则 $f_{1}$ 是凸函数。

## 解答

对 $x_1,y_1\in X_1$ 和 $\varepsilon>0$，选 $x,y\in X$ 使 $p(x)=x_1$、$p(y)=y_1$，且 $f(x)\le f_1(x_1)+\varepsilon$、$f(y)\le f_1(y_1)+\varepsilon$。对 $0\le t\le1$，仿射性给出 $p((1-t)x+ty)=(1-t)x_1+t y_1$，故
$$
f_1((1-t)x_1+ty_1)\le f((1-t)x+ty)
\le (1-t)f_1(x_1)+t f_1(y_1)+\varepsilon.
$$
令 $\varepsilon\downarrow0$。下界假设及原函数实值保证 $f_1$ 为实值。

---
