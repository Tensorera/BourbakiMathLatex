## 题面

设 $\varphi(t_1, t_2, \ldots, t_n)$ 是满足第一章命题 1 中条件的有限数值函数。证明：若 $f_1, f_2, \ldots, f_n$ 是 $n$ 个有限数值函数，均为正的、可积且非可忽略，则函数 $\varphi(f_1, f_2, \ldots, f_n)$ 可积，且

$$
\int \varphi (f _ {1}, f _ {2}, \dots , f _ {n}) d \mu \leqslant \varphi (\int f _ {1} d \mu , \int f _ {2} d \mu , \dots , \int f _ {n} d \mu).
$$

此外，为使

$$
\int \varphi (f _ {1}, \dots , f _ {n}) d \mu = \varphi (\int f _ {1} d \mu , \dots , \int f _ {n} d \mu),
$$

必要且充分的是：对几乎每个 $x \in X$，$\mathbf{R}^n$ 中坐标为 $\xi_i = f_i(x) / \varphi(f_1(x), \ldots, f_n(x))$ 的点属于坐标为下式的点关于 $K$ 的面

$$
\alpha_ {i} = (\int f _ {i} d \mu) / (\int \varphi (f _ {1}, \dots , f _ {n}) d \mu)
$$

（如习题 2 那样论证）。特别地，设 $p$ 与 $q$ 是两个共轭指数，满足 $1 < p < +\infty$：

$1^{\circ}$ 为使两个正数值函数 $f \in \mathcal{L}^{p}$、$g \in \mathcal{L}^{q}$ 满足 $\int fg d\mu = N_{p}(f)N_{q}(g)$，必要且充分的是存在两个不全为零的数 $\alpha, \beta$，使得 $\alpha(f(x))^{p} = \beta(g(x))^{q}$ 几乎处处成立；

$2^{\circ}$ 为使两个正数值函数 $f \in \mathcal{L}^{p}$、$g \in \mathcal{L}^{p}$ 满足 $\mathrm{N}_{p}(f + g) = \mathrm{N}_{p}(f) + \mathrm{N}_{p}(g)$，必要且充分的是存在两个不全为零的数 $\alpha, \beta$，使得 $\alpha f(x) = \beta g(x)$ 几乎处处成立。

## 解答

令 $\varphi$ 的单位上水平集为 $K=\{t\in\mathbf R_+^n:\varphi(t)\ge1\}$。由连续性与齐次性，$0\le\varphi(t)\le C\sum_i t_i$，其中 $C$ 是 $\varphi$ 在标准单纯形上的最大值，所以 $h=\varphi(f_1,\ldots,f_n)$ 可积。题中的正值取严格正的含义，以使归一化有意义。按第一章命题 1 对正积分使用其结论，即得所求不等式。也可令 $d\nu=h\,d\mu/\int h\,d\mu$，注意 $\xi=(f_i/h)_i$ 属于 $K$，其重心 $\alpha$ 由 $K$ 的闭凸性也属于 $K$，再用齐次性。

在这个记号下，等号即 $\varphi(\alpha)=1$。这是 $\alpha$ 属于 $K$ 边界的充要条件：$\alpha$ 各坐标严格正，而 $\varphi(\alpha)>1$ 时由连续性知在内部，$\varphi(\alpha)=1$ 时沿稍缩短的射线即得到 $K$ 外点。由习题 2 的有限维论证，若等号成立则 $\xi$ 几乎处处属于 $\alpha$ 关于 $K$ 的最小面。反之，若 $\varphi(\alpha)>1$，该最小面是 $K$ 自身，条件“$\xi$ 属于该面”自动成立。这表明题面所写的充分性少了面为真面这一项。例如取两点空间的计数测度，令 $\varphi(t_1,t_2)=\sqrt{t_1t_2}$，两点处的向量分别为 $(1,4)$、$(4,1)$。此时 $\int h=4<5=\varphi(\int f_i)$，而 $\alpha=(5/4,5/4)$ 在 $K$ 内部，$\xi$ 仍处处在其面 $K$ 内。正确的等号判据是这些 $\xi$ 几乎处处在同一个真支撑面中：取相应的支撑泛函，则其积分仍在超平面上，故 $\alpha$ 在边界并有等号。必要性已由习题 2 给出。

**$1^\circ$** 若两范数均非零，置 $F=f/N_p(f)$、$G=g/N_q(g)$。Young 不等式 $FG\le F^p/p+G^q/q$ 的逐点等号条件是 $F^p=G^q$，由严格凸性（或对 $F$ 求极值）可见。积分之差为零当且仅当逐点等号几乎处处成立。还原即所求比例关系。任一范数为零时，取相应系数非零而另一系数为零即可。

**$2^\circ$** 设 $a=N_p(f),\,b=N_p(g)$ 均非零。对 $F=f/a,\ G=g/b$ 用 $u\mapsto u^p$ 的严格凸性，
$$
\left(\frac{f+g}{a+b}\right)^p
\le\frac{a}{a+b}F^p+\frac{b}{a+b}G^p
$$
且仅在 $F=G$ 时等号成立。积分得要求。零范数情形如上。

---
