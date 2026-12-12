## 题面

**a)** 设 $G$ 为局部紧群，$f$ 是 $G$ 上的一个下半连续正函数，$\mu$ 是 $G$ 上的一个正测度。证明函数

$$
x \mapsto \int^ {*} f (s ^ {- 1} x) d \mu (s) = g (x)
$$

在 G 上是下半连续的（cf. Ch. IV, §1, No. 1, Th. 1）；为使 $\mu$ 与 $f$ 可卷积，必须且只需 $g$ 对 G 上的某个左 Haar 测度可积。

**b)** 在群 $\mathbf{G} = \mathbf{R} \times \mathbf{R}$ 上，设 $\mu$ 是测度 $\varepsilon_0 \otimes \lambda$ ，其中 $\lambda$ 是 $\mathbf{R}$ 上的 Lebesgue 测度；设 $f(x, y) = (1 - |xy - 2|)^+$ ；证明函数

$$
g (x, y) = \int f (x - s, y - t) d \mu (s, t)
$$

在 G 上处处有限，但既不连续，也不对 G 上的 Lebesgue 测度可积。

## 解答

**a)** 核 $(s,x)\mapsto f(s^{-1}x)$ 是非负下半连续。对任意 $x_0$、$0<a<g(x_0)$，可取非负 $\varphi\in C_c(G)$，$\varphi(s)\le f(s^{-1}x_0)$，有 $\int\varphi\,d\mu>a$，由下半连续积分的内逼近性质。设 $K=\operatorname{supp}\varphi$。对任意小 $\epsilon>0$，紧性和核的下半连续性给 $x_0$ 的一个邻域，其中对所有 $s\in K$ 有 $f(s^{-1}x)>\varphi(s)-\epsilon$。取 $\epsilon$ 使 $\int\varphi-\epsilon\mu(K)>a$，便有 $g(x)>a$，故 $g$ 下半连续。

按本章的可卷积定义，充要条件是 $g$ **局部** Haar 可积。确实，对任意 $h\in C_c(G)$ 非负，
$$
\int h(x)g(x)\,d\beta(x)
=\iint h(st)f(t)\,d\beta(t)d\mu(s).
$$
这是先在 $s$ 限于紧集时应用 Tonelli 和左 Haar 换元，再对紧集取上确界所得。左边的这一步是下半连续非负函数递增族的积分上确界性质（可用紧集内逼近和有限子覆盖证明）。因此可卷积恰指左式对所有这样的 $h$ 有限，即 $g$ 局部可积。若尚未假定 $f$ 局部可积且 $\mu\ne0$，此条件也保证它：用 $\mu(K)>0$ 的紧 $K$，对任意紧 $C$ 取在 $KC$ 上不小于一的 $h$，右端至少为 $\mu(K)\int_C f\,d\beta$。若题面「可积」指全局，则充要条件不成立，例如 $\mu=\varepsilon_e$、$f=1$、$G=\mathbb R$。

**b)** $x=0$ 时被积函数恒零，所以 $g(0,y)=0$。对 $x\ne0$，令 $u=x(y-t)$，得
$$
g(x,y)=|x|^{-1}\int_{\mathbb R}(1-|u-2|)^+\,du=|x|^{-1}.
$$
这里积分是底长二、高一的三角形面积。因此 $g$ 处处有限，在 $x=0$ 不连续，且在靠近这条轴的任意非退化矩形上积分发散，连局部可积性也没有。

---
