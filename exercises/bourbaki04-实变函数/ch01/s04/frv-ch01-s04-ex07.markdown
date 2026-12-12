## 题面

设 $f$ 是区间 $]a, b[$ 上的凸函数，其中 $a \geqslant 0$；证明在此区间上函数 $x \mapsto f(x) - xf'(x)$（即在点 $x$ 处与 $f$ 的图像相切的右半切线的“原点纵坐标”）是递减的（若 $f$ 严格凸则严格递减）。

由此推出：

$a)$ 若 $f$ 在点 $a$ 处具有有限的右极限，则 $(x - a)f_d'(x)$ 在该点处有等于 0 的右极限。

b) 在 ]a, b[ 上，或者 $f(x)/x$ 递增，或者 $f(x)/x$ 递减，或者存在 $c \in ]a$ , b[，使得 $f(x)/x$ 在 ]a, c[ 上递减而在 ]c, b[ 上递增。

c) 假设 $b = +\infty$：证明若

$$
\beta = \lim _ {x \rightarrow + \infty} \left(f (x) - x f _ {d} ^ {\prime} (x)\right)
$$

有限，则 $\alpha = \lim_{x \to +\infty} f(x) / x$ 也有限，并且直线 $y = \alpha x + \beta$ 渐近 $^{5}$ 于 f 的图像，且位于该图像之下（若 f 严格凸则严格位于其下）。

## 解答

记 $p(x)=f'_d(x)$，题面首句的导数应理解为这一右导数。令 $H(x)=f(x)-xp(x)$。对 $a<x<y$，有 $f(y)-f(x)\le(y-x)p(y)$，故
$$
H(y)-H(x)\le x(p(x)-p(y))\le0.
$$
若 $f$ 严格凸，则同一割线斜率严格小于 $p(y)$，否则支承线会使 $f$ 在该段上仿射，故 $H$ 严格递减。

**a)** 当 $x\downarrow a$，取 $y=a+(x-a)/2$、$z=a+2(x-a)$。割线比较给 $(f(x)-f(y))/(x-y)\le p(x)\le(f(z)-f(x))/(z-x)$。乘 $x-a$ 后，两端都趋零，得所求。

**b)** 连续函数 $F=f/x$ 有右导数 $-H(x)/x^2$。$H$ 不增，故符号至多由正变为负（允许中间为零），由右导数的单调性判据得 $F$ 整体增、整体减或先减后增。若有一段零值，可在该段内任选分点。

**c)** 若 $H\to\beta$ 有限，则尾部 $|H|\le M$。对 $F$ 的右导数应用比较，得尾部 $x<y$ 时 $|F(y)-F(x)|\le M(1/x-1/y)$，故 $F$ 有有限极限 $\alpha$。$H\ge\beta$ 使 $F(x)-\beta/x$ 递减且趋于 $\alpha$，于是 $f(x)\ge\alpha x+\beta$。对每个 $\varepsilon>0$，尾部 $H\le\beta+\varepsilon$，所以 $F(x)-(\beta+\varepsilon)/x$ 在该尾部递增且趋于 $\alpha$，从而 $f(x)\le\alpha x+\beta+\varepsilon$。上下夹证渐近性。严格凸时 $H(x)>\beta$ 在每点成立，故 $F-\beta/x$ 严格递减到 $\alpha$，给出严格下方。

---
