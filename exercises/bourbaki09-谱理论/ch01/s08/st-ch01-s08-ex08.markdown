## 题面

下面所有的 Banach 空间与所有的 Banach 代数都是复的。

设 X 为紧拓扑空间，B 为 $\mathcal{C}(\mathrm{X})$ 的一个分离 X 的点的幺 Banach 子代数（带诱导范数）。把 X 等同于 $\mathrm{X(B)} = \mathrm{X}'$ 的一个闭子集。设 $\mathrm{B}^*$ 为 B 中可逆元所成的集合。若诸函数 $\log(|f|)$（$f \in \mathrm{B}^*$）所成的集合在 $\mathcal{C}_{\mathbf{R}}(\mathrm{X})$ 中稠密，则称 B 为对数模代数（logmodular）。（特别地，当诸函数 $\mathcal{R}(f)$（$f \in \mathrm{B}$）所成的集合在 $\mathcal{C}_{\mathbf{R}}(\mathrm{X})$ 中稠密时即是这种情形，因为 $\log(|e^f|) = \mathcal{R}(f)$。）以下假设 B 是对数模代数。

**a)** 对每个 $\chi \in \mathrm{X}'$，在 X 上存在唯一的测度 $\mu_{\chi} \geqslant 0$ 使得

$$
\log (| \chi (f) |) = \int_ {\mathrm{X}} \log (| f (\omega) |) d \mu_ {\chi} (\omega)
$$

对所有 $f \in \mathrm{B}^*$ 成立，从而 $\chi(f) = \int_{\mathrm{X}} f(\omega) d\mu_{\chi}(\omega)$ 对所有 $f \in \mathrm{B}$ 成立。$b)$ 我们有

$$
\log | \chi (f) | \leqslant \int_ {\mathrm{X}} \log | f (\omega) | d \mu_ {\chi} (\omega)
$$

对所有 $f \in \mathrm{B}$ 成立，并且条件 $\chi(f) = \int_{\mathrm{X}} f(\omega) d\mu_{\chi}(\omega)$（对所有 $f \in \mathrm{B}$）唯一地确定 $\mu_{\chi}$。

**c)** 设 $\chi \in X'$，并设 $\mu$ 为 $X$ 上的一个正测度。把 μ 写成 $\mu = \mu_1 + \mu_2$，其中 $\mu_1$ 关于 $\mu_{\chi}$ 绝对连续，而 $\mu_2$ 与 $\mu_{\chi}$ 互相奇异。设 I 为 $\chi$ 的核。则

$$
\inf _ {f \in \mathrm{I}} \int_ {\mathrm{X}} | 1 - f | ^ {2} d \mu = \inf _ {f \in \mathrm{I}} \int_ {\mathrm{X}} | 1 - f | ^ {2} d \mu_ {1}.
$$

$d)$ 设 $\chi\in\mathrm{X}^{\prime}$，$h$ 为 $\mathcal{L}^{1}(\mu_{\chi})$ 中的一个非负函数。设 I 为 $\chi$ 的核。则

$$
\inf _ {f \in \mathrm{I}} \int_ {\mathrm{X}} | 1 - f | ^ {2} h d \mu_ {\chi} = \exp \Bigl (\int_ {\mathrm{X}} \log (h) d \mu_ {\chi} \Bigr).
$$

**e)** 对 X 上每个正测度 $\mu$ 以及每个 $p \in [1, +\infty[$，设 $\mathrm{H}^p(\mu)$ 为 B 在 $\mathrm{L}^p(\mu)$ 中的典范像的闭包。设 $\chi \in \mathrm{X}'$，I 为 $\chi$ 的核。则 $\mathrm{L}^2(\mu_\chi)$ 是 $\mathrm{H}^2(\mu_\chi)$ 与在 $\mathrm{L}^2(\mu_\chi)$ 中所取的 $\bar{\mathrm{I}}$（属于 I 的函数的共轭所成的集合）的典范像的闭包的 Hilbert 和。

$f)$ 空间 $\mathrm{H}^1 (\mu_\chi)$ 是诸类 $\widetilde{h}$（$h\in \mathcal{L}^1 (\mu_\chi)$）所成的集合，这些类满足 $\int_{\mathrm{X}}fh  d\mu_{\chi} = 0$ 对所有 $f\in \mathrm{I}$ 成立。

$g)$ 设 $h$ 为 $\mathcal{L}^1 (\mu_\chi)$ 中的一个非负函数。则 $\widetilde{h} = |\widetilde{f}|$（其中 $\widetilde{f}\in \mathrm{H}^1 (\mu_\chi)$ 且 $\int_{\mathrm{X}}f  d\mu_{\chi}\neq 0$）成立的充分必要条件是 $\log (h)\in \mathcal{L}^1 (\mu_\chi)$。

## 解答

固定 $\chi$，以 $I=\ker\chi$ 表示其核。先记 $m$ 为即将确定的概率测度。

**a)** 在加法群 $\{\log|b|:b\in B^\times\}$ 上令 $\Lambda(\log|b|)=\log|\chi(b)|$。谱范数估计用于 $b,b^{-1}$，给出
$$
\min_X\log|b|\le\Lambda(\log|b|)\le\max_X\log|b|.
$$
若两个模相同，比值的模为 $1$，由该估计知定义良好。它可加，且对差有一致范数界。由对数模条件，该群在 $C_{\mathbb R}(X)$ 中稠密，故 $\Lambda$ 唯一连续延拓为可加的实线性形式。上、下界传给极限，故延拓正，且 $\Lambda(1)=1$。由 Riesz 定理得到唯一的概率测度 $m=\mu_\chi$。用 $b=e^f$ 得 $\operatorname{Re}\chi(f)=\int\operatorname{Re}f\,dm$；另用 $e^{if}$ 得虚部等式。

**b)** 对 $f\in B$ 和任意实连续 $u$，取 $\log|b_j|\to u$ 一致，其中 $b_j\in B^\times$。由 $\chi$ 已由 $m$ 表示，
$$
|\chi(f)|\,|\chi(b_j)|=|\chi(fb_j)|\le\int |f||b_j|\,dm .
$$
令 $j\to\infty$，并取 $u=-\log(|f|+\delta)$，得到 $\log|\chi(f)|\le\int\log(|f|+\delta)\,dm$。令 $\delta\downarrow0$ 得所称 Jensen 不等式，允许 $-\infty$。

若另一正测度 $\nu$ 也表示 $\chi$，则 $\nu(X)=1$。用 $b_j$ 及 $\nu$ 表示性，取极限得到 $e^{\int u\,dm}\le\int e^u\,d\nu$ 对每个实连续 $u$ 成立。令 $u=t v$，从正、负两侧令 $t\to0$ 并比较一次项，得 $\int v\,dm=\int v\,d\nu$。因此 $\nu=m$。

**c)** 将 $1-f$ 写作 $g$，条件即 $\chi(g)=1$。由于 $\mu\ge\mu_1$，下确界的一方向直接成立。反向给定这样的 $g$ 及小误差，取紧集 $K$，使 $m(K)=0$ 且 $\mu_2(X\setminus K)$ 任意小（用互相奇异及正则性）。先选 $M$ 大，再取 $K$ 的开邻域 $U$，使 $M m(U)$ 任意小。取实连续 $u$，$-M\le u\le0$、在 $K$ 等于 $-M$、在 $U$ 外为零。用对数模逼近并以 $\chi(b)$ 归一化，得到 $b\in B^\times$ 满足 $\chi(b)=1$，且 $\log|b|$ 一致接近 $u-\int u\,dm$；后者与 $u$ 的差任意小。于是 $gb$ 仍可作候选，其 $\mu_1$ 加权平方积分至多原值乘一个任意接近 $1$ 的常数。而 $\mu_2$ 项分为 $K$ 上的 $O(e^{-2M})$ 与 $X\setminus K$ 上的 $O(\mu_2(X\setminus K))$，常数由 $\|g\|_\infty$ 控制。可使其任意小，从而取关于 $g$ 的下确界即得等式。

**d)** 对 $\chi(g)=1$，b) 给 $\int\log|g|\,dm\ge0$。对非负 $|g|^2h$ 用算术平均–几何平均不等式，
$$
\int |g|^2h\,dm\ \ge\ \exp\!\left(\int\log h\,dm\right).
$$
当右端为零时亦成立。为证上界，任一连续实 $u$ 且 $\int u\,dm=0$ 都能由 $\chi(b)=1$ 的可逆元使 $\log|b|$ 一致逼近；这给下确界上界 $\int h e^{2u}\,dm$。实际上也允许有界可测的 $u$：用连续函数在有限测度 $(1+h)m$ 下按 $L^1$ 逼近且保持统一界，再减去均值，指数积分随之收敛。现取 $h_{\delta,N}=\min(N,\max(\delta,h))$，并取
$$
2u=-\log h_{\delta,N}+\int\log h_{\delta,N}\,dm .
$$
所得上界为 $\exp(\int\log h_{\delta,N}\,dm)\int h/h_{\delta,N}\,dm$。后一因子至多 $1+N^{-1}\int_{\{h>N\}} h\,dm$，其上极限至多 $1$。先令 $N\to\infty$，再令 $\delta\downarrow0$，借 $\log^+h\le h$ 及单调收敛处理负部分，得到所需上界及等号。

**e)** 对 $b\in B,i\in I$，有 $\langle\bar i,b\rangle=\int ib\,dm=\chi(ib)=0$，故两个闭子空间正交。若 $w$ 同时与二者正交，因 $1\in B$，有 $\int bw\,dm=\int b\bar w\,dm=0$ 对所有 $b\in B$ 成立。若 $w\ne0$，其某个实或虚部分是非零实函数 $v\in L^2(m)$，仍满足 $\int bv\,dm=0$。对任意实 $t$ 与 $\chi(g)=1$，有 $\int g(1+t v)\,dm=1$，故 $\int |g|^2(1+t v)^2\,dm\ge1$。由 d)，
$$
\int\log|1+t v|\,dm\ge0.
$$
但 $\int v=0$，且对 $|s|\le1/2$ 有 $\log|1+s|\le s-cs^2$（某个 $c>0$），在外面有 $\log|1+s|-s\le4s^2$。应用于 $s=tv$，将积分分成 $|tv|\le1/2$ 及其补集；补集的 $v^2$ 积分趋零。故当 $t\ne0$ 充分小时积分至多 $-ct^2\|v\|_2^2+o(t^2)<0$，矛盾。因此正交补为零，得到 Hilbert 直和。

**f)** 先建立下一项也需要的结论。给定 $w\ge0$、$w\in L^1(m)$、$\log w\in L^1(m)$，令 $k$ 为 $L^2(wm)$ 中 $1$ 到 $\overline I$ 的正交余项，即 $1-k\in\overline I$、$k\perp\overline I$。由 d)，$\|k\|_{L^2(wm)}^2=c_w=\exp(\int\log w\,dm)>0$。对 $i\in I$，$ik\in\overline I$，因为 $k$ 可由 $1-i_j$ 逼近且 $i$ 是有界乘子。故 $\int i|k|^2w\,dm=0$。因此 $|k|^2w\,dm/c_w$ 是表示 $\chi$ 的概率测度，由 b) 唯一性知 $|k|^2w=c_w$ 几乎处处。于是 $r=1/k$ 定义于几乎处处，$|r|^2=w/c_w$，而 $\bar k w=c_w r$。正交性 $\langle k,i\rangle_{L^2(wm)}=0$ 变为 $\int ir\,dm=0$，故由 e) 有 $r\in H^2(m)$；再由 $\langle k,1-k\rangle_{L^2(wm)}=0$ 得 $\int r\,dm=1$。

现在若 $h\in H^1(m)$，用 $B$ 中的范数近似及 $\chi(i)=0$ 知 $\int ih\,dm=0$ 对所有 $i\in I$。反向设 $h\in L^1(m)$ 满足这些等式。选 $w=1+|h|$，在上述构造中有 $hk\in L^2(m)$，因为 $|hk|^2=c_w|h|^2/w\le c_w|h|$。若 $k_j=1-i_j\to k$ 于 $L^2(wm)$，则 $hk_j\to hk$ 于 $L^1(m)$，由 Cauchy–Schwarz 和 $\int|h|^2/w<\infty$。而 $ik_j\in I$，故 $\int i hk\,dm=0$，由 e) 知 $hk\in H^2(m)$。于是 $h=(hk)r\in H^1(m)$，因为两个 $H^2$ 元素分别以 $B$ 作 $L^2$ 近似，其乘积由 Hölder 不等式在 $L^1$ 收敛。这证明等式。

**g)** 若 $\log h\in L^1(m)$，取上一构造的 $w=h$，令 $F=c_h r^2$。它在 $H^1(m)$，且 $|F|=h$。又 $\int r^2\,dm=(\int r\,dm)^2=1$，由 $B$ 中的 $L^2$ 近似及 $\chi$ 的乘法性传到极限。因此 $\int F\,dm=c_h\ne0$。反过来设 $F\in H^1(m)$、$\int F\,dm\ne0$、$|F|=h$，取 $F_j\in B$ 于 $L^1$ 趋于 $F$。有 $\chi(F_j)\to\int F\,dm$。取几乎处处收敛子列，$\log^+|F_j|$ 于 $L^1$ 收敛（$\log^+$ 在 $[0,\infty)$ 是 $1$-Lipschitz），而对 $\log^-|F_j|$ 用 Fatou。于是 $\int\log|F|\,dm\ge\limsup_j\int\log|F_j|\,dm\ge\log|\int F\,dm|>-\infty$，最后用 b)。因正部可积，得到 $\log h\in L^1(m)$。

---
