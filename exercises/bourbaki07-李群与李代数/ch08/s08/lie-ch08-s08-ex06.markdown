## 题面

**第 6 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 $\mathfrak{a}$ 为李代数，$f$ 为 $\mathfrak{a}$ 上的多项式函数，$x, y$ 为 $\mathfrak{a}$ 的两个元素。置 $f_y = \theta^*(y)f$（参见~第3节），并以 $\mathrm{D}_x f$ 表示 $f$ 在 $x$ 处的切线性映射（第VII章附录I第2节）。证明 $f_y(x) = (\mathrm{D}_xf)([x,y])$。推出，当 $\mathrm{D}_xf$ 不变时，$\operatorname{Im}(\operatorname{ad}x)$ 在 $f$ 上为零。

## 解答

对偶表示对 $y$ 的无穷小作用在多项式上是把 $f$ 与 $\exp(-t\,\operatorname{ad}y)$ 复合后取一次项。它在 $x$ 处给 $D_xf(-[y,x])=D_xf([x,y])$。若 $f$ 不变，一次项为零；让 $y$ 变化即消掉 $\operatorname{Im}\operatorname{ad}x$。

---
