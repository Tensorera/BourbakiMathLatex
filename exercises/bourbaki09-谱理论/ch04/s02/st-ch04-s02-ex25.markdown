## 题面

除另有说明外，在本节的各习题中，E 表示一个复希尔伯特空间。

设 U 是 R 的开子集。普遍可测函数 $f: U \to R$ 称为勒夫纳函数，如果对每个复希尔伯特空间 E 以及 E 的满足 $\operatorname{Sp}(u) \subset \operatorname{U}$ 与 $\operatorname{Sp}(v) \subset \operatorname{U}$ 的埃尔米特自同态 u 与 v，条件 $u \leqslant v$ 在 $\mathcal{L}(\operatorname{E})$ 中蕴含 $f(u) \leqslant f(v)$ 。我们用 $\operatorname{Loe}(\operatorname{U})$ 表示 U 上勒夫纳函数所成的集。

**a)** 设 $f \in \text{Loe}(U)$。函数 f 在 U 上递增。常值函数 1 与 U 的恒等函数都属于 $\text{Loe}(U)$ 。

**b)** 设 $f \in \text{Loe}(\mathbf{R}_+^*)$。设 E 是复希尔伯特空间，u 是 E 的正自同态。对 E 的每个正交投影算子 p 以及每个 $\varepsilon > 0$ ，我们有 $f(u)_p \leqslant f((1 + \varepsilon)u_p)$ ，其中用 $v_p$ 表示 $\text{Im}(p)$ 的由 $x \mapsto p(v(x))$ 定义的自同态（对所有 $v \in \mathcal{L}(\text{E})$ ）。（把 E 等同于希尔伯特直和 $\text{Im}(p) \oplus \text{Im}(1_{\text{E}} - p)$ ，并将 u 表示为矩阵 $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$。注意 $u \leqslant \begin{pmatrix} (1 + \varepsilon)a & 0 \\ 0 & (1 + \varepsilon^{-1})d \end{pmatrix}$ 对所有 $\varepsilon > 0$ 成立。）

**c)** 设 $f \in \text{Loe}(\mathbf{R}_{+}^{*})$。函数 f 在 $R_{+}^{*}$ 上是凹的（设 v 是 $C^{2}$ 的在典范基下为对角的自同态，并设 $g \in \text{SO}(\mathbf{R}^{2})$ 视为 $C^{2}$ 的自同态。把上一问题应用于以 $Ce_{1}$ 为像的正交投影算子且取 $u = g^{*}vg$ 。）

**d)** 集合 $\operatorname{Loe}(\mathbf{R})$ 是形如 $f(x)=ax+b$ （其中 $(a,b)\in\mathbf{R}_{+}\times\mathbf{R}$ ）的函数所成的集。（把上一问题既应用于 f，也应用于函数 $x\mapsto-f(-x)$ 。）

**e)** 设 $t \in \mathbf{R}_{+}^{*}$ 。函数 $f: x \mapsto -(t + x)^{-1}$ 属于 $\operatorname{Loe}(\mathbf{R}_{+}^{*})$。

$f)$ 对任何有界正测度 $\nu$ （在 $\mathbf{R}_{+}^{*}$ 上且使函数 $x\mapsto x^{-1}$ 为 $\nu$ -可积），函数 $f\colon\mathbf{R}_{+}^{*}\to\mathbf{R}$ 由

$$
f (x) = \int_ {\mathbf {R} _ {+} ^ {*}} \frac {x}{x + t} d \nu (t)
$$

所给出的函数属于 $\text{Loe}(\mathbf{R}_{+}^{*})$；它在 $R_{+}^{*}$ 上可微，并且还满足下列条件：

**(i)** $\lim_{t\to0}f(t)=0;$

**(ii)** $\lim_{t\to0}f'(t)$ 在 R 中存在；

**(iii)** f 在 $+\infty$ 处有有限极限。

## 解答

a) 对一维空间测试得到标量单调性。常数和恒等函数显然保持算子序。

b) 先假设 $u$ 下有正界，使 $f$ 的自变量都在正半轴内部。对 $u$ 的正分块，正二次型的 Cauchy–Schwarz 给 $|\langle x,by\rangle|\le\langle x,ax\rangle^{1/2}\langle y,dy\rangle^{1/2}$。接着用 $2rs\le\varepsilon r^2+\varepsilon^{-1}s^2$，得到题中对角上界。用算子单调性再压缩第一块即可。允许零谱时须先给出 $f(0+)$ 的有限延拓；若没有有限值，例如 $f(x)=-1/x$，$f(0)$ 本身无定义。

c) 对两个正实数 $x,y$，取适当平面旋转，使 $a=\theta x+(1-\theta)y$，同时 $f(u)$ 的第一对角元为 $\theta f(x)+(1-\theta)f(y)$。b) 令 $\varepsilon\downarrow0$，得到该值 $\le f_+(a)$，其中 $f_+$ 为标量右极限。再让 $x,y$ 从右趋向给定值，得 $f_+$ 凹，故在开区间连续。标量单调性使 $f$ 的值夹在 $f_+$ 的左右极限之间，故 $f=f_+$，于是 $f$ 凹。

d) 把 c) 施于任意平移后限制在正半轴的函数，可知 $f$ 在全实线上凹。算子序反转说明 $x\mapsto-f(-x)$ 同为 Löwner 函数，故 $f$ 又凸，必为仿射；斜率非负。反向显然。

e) 正可逆算子的求逆反转次序，故加负号后为算子单调。

f) 由于 $x/(x+t)=1-t(x+t)^{-1}$，e) 给每个核的算子单调性。正测度积分保持算子序（在给定算子的谱上有一致界）。对 $x>0$ 微分得到 $f'(x)=\int t/(x+t)^2\,d\nu(t)$。该导数被 $t^{-1}$ 支配，所以在 $0+$ 趋于 $\int t^{-1}d\nu$。有界支配收敛另外给 $f(0+)=0$ 与 $f(+\infty)=\nu(\mathbb R_+^*)$。

---
