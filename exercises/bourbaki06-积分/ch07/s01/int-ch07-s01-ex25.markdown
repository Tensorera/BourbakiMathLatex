## 题面

**a)** 令 f 为定义在 R 上的正数值函数，它关于 R 上的 Lebesgue 测度 μ 可积、有界且支集紧。令 γ = sup f(t)。

对每个 $w \in \mathbf{R}$，记 $\mathrm{U}_f(w)$ 为 $t \in \mathbf{R}$ 中满足 $f(t) \geqslant w$ 的点所成的集合；置 $\nu_f(w) = \mu^*(\mathrm{U}_f(w))$。证明，对每个 $\alpha > 1$，

$$
\int_ {- \infty} ^ {+ \infty} f ^ {\alpha} (t) d t = \int_ {0} ^ {\gamma} \nu_ {f} (w) \alpha w ^ {\alpha - 1} d w.
$$

**b)** 令 g 为满足与 f 相同条件的另一个数值函数，并置 $\delta = \sup_{t \in \mathbf{R}} g(t)$。令 h 为定义在 $R^{2}$ 上的函数：$h(u,v) = f(u) + g(v)$ 当 $f(u)g(v) \neq 0$ 时，否则 $h(u,v) = 0$；最后置 $k(t) = \sup_{u+v=t} h(u,v)$，于是 k 是正的、可积的、有界的且支集紧。证明，对每个 $\alpha > 1$，

$$
\int_ {- \infty} ^ {+ \infty} k ^ {\alpha} (t) d t \geqslant (\gamma + \delta) ^ {\alpha} \left(\frac {1}{\gamma^ {\alpha}} \int_ {- \infty} ^ {+ \infty} f ^ {\alpha} (t) d t + \frac {1}{\delta^ {\alpha}} \int_ {- \infty} ^ {+ \infty} g ^ {\alpha} (t) d t\right).
$$

（注意，当 $0 < w < 1$ 时，有 $\mathrm{U}_k(\gamma w + \delta w) \supset \mathrm{U}_f(\gamma w) + \mathrm{U}_g(\delta w)$，并利用 $a$ 和 Exer. 23 d)。）

**c)** c) 令 $\mu_{n}$ 为 $\mathbf{R}^{n}$ 上的 Lebesgue 测度，A、B 为 $\mathbf{R}^{n}$ 的两个可积子集。证明（Brunn-Minkowski 不等式）

$$
\left(\left(\mu_ {n}\right) _ {*} (\mathrm{A} + \mathrm{B})\right) ^ {1 / n} \geqslant \left(\mu_ {n} (\mathrm{A})\right) ^ {1 / n} + \left(\mu_ {n} (\mathrm{B})\right) ^ {1 / n}.
$$

（化归到 A 和 B 都是紧集的情形。然后利用 Exer. 23 d)、Lebesgue--Fubini 定理、b) 中证明的不等式以及 Hölder 不等式，对 n 作归纳论证。）

## 解答

---
