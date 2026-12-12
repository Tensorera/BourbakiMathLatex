## 题面

设 I 是 R 中任意一个区间，A 是一个集合，g 是定义在 $I \times A$ 上的有限实函数，使得对每个 $\alpha \in A$ ，映射 $t \mapsto g(t, \alpha)$ 在 I 上递减且 $\geqslant 0$ ；再假设存在一个与 $\alpha$ 无关的数 M，使得 $g(t, \alpha) \leqslant M$ 在 $I \times A$ 上成立 。

a) 试证：若 $\mathbf{f}$ 是 I 上的规则函数，且积分 $\int_{\mathrm{I}} \mathbf{f}(t) dt$ 收敛，则积分 $\int_{\mathrm{I}} \mathbf{f}(t) g(t, \alpha) dt$ 对 $\alpha \in \mathrm{A}$ 一致收敛（利用第二中值定理；cf.~II, p.~82, exerc. 16）。

b) 设 I = [a, +∞] ，并且当 t 趋于 +∞ 时 $g(t, \alpha)$ （对 $\alpha \in A$ ）一致地趋于 0。试证：若 f 是 I 上的规则函数，且存在数 k > 0 使得对含于 I 的每个紧区间 J 都有 $\left\|\int_{J} \mathbf{f}(t) dt\right\| \leqslant k$ ，则积分 $\int_{I} \mathbf{f}(t) g(t, \alpha) dt$ 对 $\alpha \in A$ 一致收敛（同样的方法）。

c) 设 $I = [a, +\infty[$ 其中 a > 0，$A = [0, +\infty[,$ 并且 $g(t, \alpha) = \varphi(\alpha t)$ ，其中 $\varphi$ 是 A 上的凸递减函数且 $\geqslant 0$ ，当 x 趋于 $+\infty$ 时趋于 0，并且满足 $\varphi(0) = 1$ 。再设 $f = h''$ ，其中 h 是 $[a, +\infty[,$ 上的二次可导函数，且它连同 $h'$ 一起在该区间上有界。于是积分 $\int_{a}^{+\infty} f(t) \varphi(\alpha t) dt$ 对 $\alpha > 0$ 收敛；试证当 $\alpha$ 趋于 0 时，它趋于 $-\mathbf{h}'(a)$ （分部积分并利用第二中值定理）。

\* $d$ ) 取 $\varphi (x) = e^{-cx}$ ，其中 $c > 0$ ；取 $a = 1$ ，并且对 $f$ 取复值函数 $t\mapsto e^{i\log t} / t$ ，它是 I 上某个有界函数的导函数；试证：适当选取 $c$ 后，积分 $\int_{1}^{+\infty}e^{-\alpha ct}\frac{e^{i\log t}}{t} dt$ （它对 $\alpha >0$ 绝对收敛）当 $\alpha$ 趋于 0 时不趋于任何极限（分部积分之后作变量替换 $\alpha t = u$ ；利用拉普拉斯变换理论可以看出，$\int_0^{+\infty}e^{-cu + i\log u}du$ 对某些 $c > 0$ 不为零。）*

## 解答

a) 对任一紧区间 \([u,v]\subset I\)，第二中值定理给出 \(c\) 属于 \(f\) 的某个积分原函数 \(F\) 在 \([u,v]\) 上值域的闭凸包，使
\[
\int_u^v f(t)g(t,\alpha)\,dt
=g(v,\alpha)(F(v)-F(u))+
(g(u,\alpha)-g(v,\alpha))(c-F(u)).
\]
若 \(\sup_{u\le t\le v}\|\int_u^t f\|\le\eta\)，上式范数至多 \(M\eta\)。在每个需取反常极限的端点，原积分的柯西判据正保证这项 \(\eta\) 一致趋零。由此得到一致收敛。

b) 在同一式中可取 \(\eta=k\)，得到界 \(k g(u,\alpha)\)。当 \(u\to\infty\) 这对 \(\alpha\) 一致趋零，故得到一致的柯西判据。

c) 先对每个 \(\alpha>0\) 用 b)，因为 \(h'\) 有界且 \(\int_u^v h''=h'(v)-h'(u)\)。这里沿用 \(f=h''\) 局部规则的设定；等式也可在 \(h'\) 局部绝对连续时按 Lebesgue 积分理解。记 \(L=\varphi(0+)\)。令 \(q_\alpha(t)=-\alpha\varphi'_+(\alpha t)\)，它非负递减，且由凸性
\[
0\le q_\alpha(a)\le(2/a)(\varphi(\alpha a/2)-\varphi(\alpha a))\longrightarrow0.
\]
分部积分并在无穷端用 \(h'\) 有界，得
\[
\int_a^\infty h''(t)\varphi(\alpha t)\,dt
=-h'(a)\varphi(\alpha a)+\int_a^\infty h'(t)q_\alpha(t)\,dt .
\]
对最后一个积分用第二中值定理，其绝对值至多 \(2\|h\|_\infty q_\alpha(a)\)，因为 \(h\) 是 \(h'\) 的有界原函数。故极限为 \(-Lh'(a)\)。若 \(\varphi\) 在 \(0\) 右连续，则 \(L=1\)，即题求结论。若仅按题面要求 \(\varphi(0)=1\)，凸性允许在端点跳跃。例如 \(\varphi(x)=0\) 对 \(x>0\)，令 \(h(t)=e^{-t}\)，便使所有积分为零但 \(-h'(a)\ne0\)。

d) 令 \(q=\alpha c\)。由 \(t^{i-1}=(t^i)'/i\) 分部积分并换元，得到
\[
\int_1^\infty e^{-qt}t^{i-1}\,dt
=i e^{-q}-i q^{-i}\int_q^\infty e^{-s}s^i\,ds .
\]
最后积分趋于 \(\Gamma(1+i)\ne0\)，例如欧拉乘积极限给出其模为 \(\prod_{m=1}^\infty(1+m^{-2})^{-1/2}>0\)。因 \(q^{-i}=e^{-i\log q}\) 在 \(q\downarrow0\) 时可沿子列取 \(1\) 与 \(-1\)，上式有不同子列极限。其实每个 \(c>0\) 都可以。

---
