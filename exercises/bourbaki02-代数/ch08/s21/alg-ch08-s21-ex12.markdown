## 题面

¶ 设 H 是 G 的一个子群；假设对每个 $g \in G - H$，我们有等式 $H \cap gHg^{-1} = \{1\}$。

a) 设 u 是 H 上的一个中心函数。证明函数 $\operatorname{Ind}_{\mathrm{H}}^{\mathrm{G}}(u)$ 在 $H - \{1\}$ 上与 u 一致。若 v 是 H 上另一个满足 $v(1) = 0$ 的中心函数，则我们有 $\langle \operatorname{Ind}_{\mathrm{H}}^{\mathrm{G}}(u), \operatorname{Ind}_{\mathrm{H}}^{\mathrm{G}}(v) \rangle_{\mathrm{G}} = \langle u, v \rangle_{\mathrm{H}}$。

b) 设 $\lambda \in \widehat{\mathrm{H}}$；用 $\chi_{\lambda}^{\prime}$ 表示 H 上的函数 $\chi_{\lambda} - d_{\lambda}$，用 $\theta_{\lambda}$ 表示 G 上的函数 $d_{\lambda} + \mathrm{Ind}_{\mathrm{H}}^{\mathrm{G}}(\chi_{\lambda}^{\prime})$。证明 $\theta_{\lambda}$ 是 G 的一个次数为 $d_{\lambda}$、在 H 上的限制同构于 $\lambda$ 的不可约表示的特征标（利用 a) 计算 $\langle\theta_{\lambda},\theta_{\lambda}\rangle$、$\langle\theta_{\lambda},1\rangle$ 与 $\langle\mathrm{Res}_{\mathrm{H}}^{\mathrm{G}}(\theta_{\lambda}),\chi_{\lambda}\rangle$）。

c) 令 $\theta = \sum_{\lambda} d_{\lambda} \theta_{\lambda}$。证明：$\theta(h) = 0$（若 $h \in \mathrm{H} - \{1\}$），且 $\theta(g) = \theta(1) = \mathrm{Card}(\mathrm{H})$（若 $g$ 不属于 $\mathrm{H}$ 的任何共轭）。

d) 设 $L'$ 是 G 中不属于 H 的任何共轭的元素所成的集合，并令 $L = L' \cup \{1\}$。证明 L 是 G 的一个正规子群（由 c) 推出 L 是一个以 $\theta$ 为特征标的表示的核）。

e) 证明 G 是 H 与 L 的半直积（计算 L 的阶）。f) 设 $h \in H - \{1\}$。证明自同构 $\operatorname{int}(h)$ 在 L 上的限制除 1 外没有不动点。由此推出 H 的阶整除 $\operatorname{Card}(L) - 1$。

$g$ ) 证明：若子群 H 的阶为偶数，则 L 是交换的（应用 I, §6, 第 145 页的习题 23, $d$ )）。

## 解答

a) 若 $h\in H\setminus\{1\}$ 且 $g^{-1}hg\in H$，则 $g\in H$，故诱导公式在此处等于原中心函数。若 $v(1)=0$，$\operatorname{Res}\operatorname{Ind}v=v$（在 $1$ 也成立），由互反得内积等式。

b) 先在复数域证明。设 $\epsilon_\lambda$ 为 $\lambda$ 平凡时的 $1$、否则为 $0$。由 a)、互反及正交性，$w=\chi_\lambda-d_\lambda$ 有
$$
\langle\operatorname{Ind}w,\operatorname{Ind}w\rangle
=1-2d_\lambda\epsilon_\lambda+d_\lambda^2,\qquad
\langle\operatorname{Ind}w,1\rangle=\epsilon_\lambda-d_\lambda.
$$
故 $\theta_\lambda=d_\lambda+\operatorname{Ind}w$ 是范数平方 $1$ 的虚特征标；在 $1$ 的值为正的 $d_\lambda$，所以是不可约特征标。其在 $H$ 上逐点等于 $\chi_\lambda$，故限制如述。

c) 在 $H$ 上 $\theta$ 是 $H$ 的正则特征标；在不与 $H$ 相交的类上各诱导项为零，剩下 $\sum d_\lambda^2=|H|$。

d) 在复数域有限阶矩阵的迹等于维数恰当矩阵为恒等（单位根取平均的等号）。故由 c) 所得表示的核恰为 $L$，它正规。此群论结论也使 b) 在题设任意非模特征下成立：用下面的半直积投影把 $\lambda$ 膨胀到 $G$，直接比较遗留的特征标公式。

e) 若 $H=1$ 则 $L=G$。否则假设使 $N_G(H)=H$，且各不同共轭仅交于 $1$。故 $|L|=|G|-[G:H](|H|-1)=[G:H]$，$L\cap H=1$ 且 $LH=G$，得到半直积。

f) 若 $h\ne1$ 在 $H$，且 $l\in L$ 与之交换，则 $h\in H\cap lHl^{-1}$，迫使 $l\in H$，所以 $l=1$。因此 $H$ 在 $L\setminus\{1\}$ 上自由作用，其阶整除点数。

g) 若 $H$ 偶阶，它含一个阶二元素，诱导 $L$ 上无非平凡固定点的对合 $\tau$。映射 $x\mapsto x^{-1}\tau(x)$ 单射（同像则 $yx^{-1}$ 固定），有限性使满射。它的每个值都被 $\tau$ 送到逆，故 $\tau$ 是求逆，求逆是自同构迫使 $L$ 交换。

---
