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

**(a)** 对每个 $t$，可写
\[
f(t)^\alpha=\int_0^\gamma 1_{\{w\le f(t)\}}\alpha w^{\alpha-1}\,dw.
\]
对 $w>0$，超水平集可测且在固定紧支集内，故它的外测度就是测度。由 Tonelli 交换积分即得公式，且同一证明对一切 $\alpha>0$ 有效；端点 $w=0$ 不影响积分。

**(b)** 以下 $\gamma,\delta>0$，因为若某函数恒为零，题式的分母不定义，且按给定的 $h$ 得 $k=0$。另一个须说明的问题是一般的 Lebesgue 可积 $f,g$ 不保证 $k$ 可测。第 24 题的两个零测集可取为有界：否则将它们分别与有界区间相交，所有有限范围的两两和若都可测，总和集也可测。取这样的零测集 $C,D$ 使 $C+D$ 不可测，再令 $f=1_C,g=1_D$，即有紧支有界可积的 $f,g$，但 $k=2\,1_{C+D}$ 不可测。

若 $k$ 可测，则题给证明成立，并且适用于一切 $\alpha>0$。对 $0<w<1$，$U_f(\gamma w)$ 和 $U_g(\delta w)$ 非空，因为水平低于各自上确界。其和包含于 $U_k((\gamma+\delta)w)$。由第 23(d) 题在连通非紧群 $\mathbf R$ 上的结论，后者的外测度至少为
\[
\mu(U_f(\gamma w))+\mu(U_g(\delta w)).
\]
按 (a) 用 $(\gamma+\delta)w$ 作变量代换，积分得
\[
\int k^\alpha\ge
(\gamma+\delta)^\alpha\left(\frac{\int f^\alpha}{\gamma^\alpha}+
\frac{\int g^\alpha}{\delta^\alpha}\right).
\]

即使 $k$ 不可测，同一不等式对 $k^\alpha$ 的下积分成立。证明如下。将 $f$ 的值域以步长趋零的有限网格划分，从每个正阈值的超水平集选一个紧子集，使所有有限近似损失的测度和趋零。用有限个相应阈值乘其紧集示性函数后取最大值，得上半连续简单函数 $0\le f_j\le f$，且 $\int f_j^\alpha\to\int f^\alpha$。还可在接近上确界的某个点加入一条符合 $f_j\le f$ 的单点水平，使 $\sup f_j\to\gamma$（不改变积分）。对 $g$ 同样取 $g_j$。相应 $k_j$ 由 $f_j,g_j$ 得来，且 $k_j\le k$。它可测，因为对 $a\ge0$，
\[
\{k_j>a\}
=\bigcup_{\substack{r,s\in\mathbf Q_{>0}\\r+s>a}}
\left(\{f_j\ge r\}+\{g_j\ge s\}\right),
\]
右边是紧集的可数并。对 $k_j$ 用上面的证明并取极限，即得下积分形式。事实上，用上半连续、紧支的 $f,g$ 时同一个水平集公式直接给 $k$ 可测。

**(c)** 约定 $A,B$ 非空。若某集合为空而另一个有正测度，则字面结论不成立。只需证非空紧集情形，因为可积集由紧子集从内逼近，且紧集之和紧，包含于 $A+B$。紧集若有一方测度为零，和集包含另一方的一个平移，即得结论。余下假设两者的测度为正。

对 $n$ 归纳。$n=1$ 即第 23(d) 题。若 $n\ge2$，令 $A_u,B_v$ 为首坐标分别等于 $u,v$ 的 $(n-1)$ 维截面，定义
\[
f(u)=\mu_{n-1}(A_u)^{1/(n-1)},\qquad
g(v)=\mu_{n-1}(B_v)^{1/(n-1)}.
\]
它们有紧支集、有界且上半连续：任一截面可用略大测度的开集罩住，紧性保证相邻截面仍在这开集中，否则取极限会得到原截面的一个反例点。故 (b) 可用于它们（取 $\alpha=n-1$，$n=2$ 时使用已说明的 $\alpha=1$）。$A_u+B_v\subset(A+B)_{u+v}$，所以当两截面正测时，归纳假设使 $\mu_{n-1}((A+B)_{u+v})^{1/(n-1)}\ge f(u)+g(v)$。取上确界得相应截面的 $(n-1)$ 次方根至少 $k(u+v)$。Fubini 与 (b) 给
\[
\mu_n(A+B)\ge(\gamma+\delta)^{n-1}
\left(\frac{\mu_n(A)}{\gamma^{n-1}}+\frac{\mu_n(B)}{\delta^{n-1}}\right),
\]
其中 $\gamma=\sup f>0$、$\delta=\sup g>0$。最后用 Hölder 不等式于
\[
\mu_n(A)^{1/n}+\mu_n(B)^{1/n}
=\gamma^{(n-1)/n}\!\left(\frac{\mu_n(A)}{\gamma^{n-1}}\right)^{1/n}
+\delta^{(n-1)/n}\!\left(\frac{\mu_n(B)}{\delta^{n-1}}\right)^{1/n}
\]
即可。幂次、逼近及积分均为有限非负量，取紧内逼近即得原集合的内测度结论。

---
