## 题面

设 f 是连续递增的实函数，且 $\geqslant 0$（在区间 [0, 1] 上）。

a) 证明：存在一个凸函数 $g \geqslant 0$（在 [0,1] 上），使得 $g \leqslant f$ 且 $\int_0^1 g(t)dt \geqslant \frac{1}{2}\int_0^1 f(t)dt$（参见 I, p.~48, 习题 23）。

b) 证明：存在一个凸函数 $h$（在 [0, 1] 上），使得 $h \geqslant f$，并且

$$
\int_ {0} ^ {1} h (t) d t \leqslant 2 \int_ {0} ^ {1} f (t) d t.
$$

（对每个 $a$（满足 $0 < a \leqslant 1$），令 $f_a$ 是等于 $f$（当 $0 \leqslant t \leqslant a$）而等于 $f(a)$（当 $a \leqslant t \leqslant 1$）的函数；设 A 是使下列事实成立的 $a \in [0,1]$ 所成的集：存在凸函数 $h_a$（在 $[0,1]$ 上），满足 $h_a \geqslant f_a$ 且 $\int_0^1 h_a(t)dt \leqslant 2\int_0^1 f_a(t)dt$。证明上确界 $b$（A 的）仍属于 A，利用 I, p.~45 的习题 1。然后用反证法证明 $f_{b} = f$。为此，归结为证明下列结果：若 $\varphi$ 在 $[0, 1]$ 上连续且递增、非常数、且满足 $\varphi(0) = 0$，则存在一点 $c \in ]0, 1[$，使得 $\varphi(c) > 0$，并且使得线性函数 $\psi$（满足 $\psi(c) = \varphi(c)$ 及

$$
\psi (2 c - 1) = 0
$$

满足关系式 $\psi(t) \geqslant \varphi(t)$（对 $\max(0, 2c - 1) \leqslant t \leqslant c$）。

## 解答

记 \(\mu=df\) 为 \(f\) 的正 Lebesgue–Stieltjes 测度，即 \(\mu((u,v])=f(v)-f(u)\)。可把它取在 \((0,1)\) 上，因为 \(f\) 连续而无端点原子。于是
\[
f(t)=f(0)+\int_{(0,1)}\mathbf1_{[s,1]}(t)\,d\mu(s),\qquad
\int_0^1 f=f(0)+\int_{(0,1)}(1-s)\,d\mu(s).
\]

a) 对每个 \(0<s<1\)，函数 \(A_s(t)=(t-s)_+/(1-s)\) 凸且介于 \(0\) 和 \(\mathbf1_{[s,1]}(t)\) 之间，其积分是 \((1-s)/2\)。取 \(g=f(0)+\int A_s\,d\mu(s)\)，由逐点凸性得所求 \(g\)，并由交换非负积分得其积分下界。

b) 函数 \(B_s(t)=(t-(2s-1))_+/(1-s)\) 凸、非负、至多为 \(2\)，且对 \(t\ge s\) 至少为 \(1\)。其积分不超过把 \(t\) 从 \(2s-1\) 积到 \(1\) 所得的三角形面积 \(2(1-s)\)。取 \(h=f(0)+\int B_s\,d\mu(s)\)，可得 \(h\ge f\) 及所求积分上界。

题中另给的辅助断言也可直接证。设 \(z\) 是 \(\varphi\) 的最后一个零点，取 \(z<d<(1+z)/2\)。令 \(m=\varphi(d)/(1-d)\)，在 \([z,d]\) 取 \(\varphi(t)-m(t-z)\) 的最大点 \(c\)。该最大值为正，因在 \(d\) 处已为正，故 \(c>z\)。对 \(z\le t\le c\)，有 \(\varphi(t)\le\varphi(c)+m(t-c)\)。又 \(\varphi(c)/(1-c)\le m\)，故把直线斜率减为 \(\varphi(c)/(1-c)\)，它在 \(c\) 左侧仍支配 \(\varphi\)。在 \(\max(0,2c-1)\le t<z\) 这条直线非负，而 \(\varphi(t)=0\)，所求断言亦成立。

---
