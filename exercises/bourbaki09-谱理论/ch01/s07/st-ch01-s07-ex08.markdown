## 题面

在下面的习题中，所有 Banach 空间都取在 C 上。

设 $u$ 为复 Hilbert 空间 E 的一个自同态。设 $S_u$ 为 E 的形如 $wuw^{-1}$ 的自同态所成的集合，其中 $w$ 取遍 E 的可逆自同态。

**a)** 我们有

$$
\varrho (u) = \inf _ {v \in \mathrm{S} _ {u}} \| v \|.
$$

（可设 $\varrho(u) \leqslant 1$；对自同态 $u_{\varepsilon} = (1 + \varepsilon)^{-1} u$（$\varepsilon > 0$）应用前一个习题。）

**b)** $u$ 的谱的凸包等于诸子集 $\iota(v)$（$v \in S_u$）的交（"Hildebrandt 定理"）。

## 解答

**a)** 相似不改变谱半径，故对所有 $v\in S_u$ 有 $\rho(u)\le\|v\|$。任给 $c>\rho(u)$、$c>0$，对 $u/c$ 应用前题，得出 $w:E\to H$ 的有界同构，使 $w(u/c)w^{-1}$ 是后移算子在 $H$ 上的限制，范数至多 $1$。取 $w$ 的极分解 $w=JP$，其中 $J:E\to H$ 酉，$P$ 在 $E$ 中正且可逆。于是 $\|PuP^{-1}\|\le c$。令 $c\downarrow\rho(u)$ 即得等式。

**b)** 印本的交集须用闭数值域 $\overline{\iota(v)}$。例如上一题中的单边后移（习题 5）的数值域是开盘而谱是闭盘；交集中已经有 $v=u$ 的这一开盘，故原式不成立。

证明修正后的等式。每个有界算子的闭数值域是凸的且包含其谱：若 $\lambda$ 在其外，用一条直线严格分离，旋转后得到 $u-\lambda$ 及其伴随对单位向量的范数都被正数下界控制（由数值的实部及 Cauchy–Schwarz）。因此 $u-\lambda$ 单射、像闭且余核为零，故可逆。相似保持谱，所以 $\operatorname{conv}\operatorname{Sp}(u)$ 包含于所有闭数值域的交。

反之，设 $\lambda$ 不在谱的凸包。旋转坐标后可设 $\operatorname{Re}\lambda>\sup_{z\in\operatorname{Sp}(u)}\operatorname{Re}z$。在该坐标中取 $z_0=-R$，$R$ 足够大，则
$$
|\lambda-z_0|^2-|z-z_0|^2
=2R(\operatorname{Re}\lambda-\operatorname{Re}z)+|\lambda|^2-|z|^2>0
$$
对所有谱点一致成立。故 $\rho(u-z_0)<|\lambda-z_0|$。由 a)，存在相似元 $v$ 使 $\|v-z_0\|<|\lambda-z_0|$，于是其闭数值域位于不含 $\lambda$ 的闭圆盘内。这给出反向包含。

---
