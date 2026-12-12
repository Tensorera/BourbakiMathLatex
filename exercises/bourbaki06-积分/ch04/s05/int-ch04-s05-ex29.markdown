## 题面

设 $\mu$ 是局部紧空间 X 上的测度。对每个定义在 X 上的 $\mu$ -可测数值函数 $f \geqslant 0$，映射 $f_{\mu}' : t \mapsto |\mu|^*(f([t, +\infty]))$（$\mathbf{R}_+$ 到 $\overline{\mathbf{R}}_{+}$ 的）是递减且右连续的。若 $\nu$ 是第二个局部紧空间 Y 上的测度，且 $g$ 是定义在 Y 上的 $\nu$ -可测数值函数 $\geqslant 0$，则称 $f$ 与 $g$ 等可测（分别关于 $\mu$ 与 $\nu$），如果 $f_{\mu}^{\prime} = g_{\nu}^{\prime}$。用 $f^{*}$（或 $f_{\mu}^{*}$）表示定义在 $\mathbf{R}_{+}$ 上的函数，它对每个 $s \in \mathbf{R}_{+}$，在 $\overline{\mathbf{R}}_{+}$ 中等于由数 $a$（满足 $f_{\mu}^{\prime}(a) \geqslant s$ 者）组成之集的上确界（若该集为空，则上确界等于 0）。

**a)** 证明函数 $f^{*}$ 是递减的、在 $\mathbf{R}_{+}$ 中左连续，且与 $f$ 等可测（关于测度 $\mu$ 与 $\mathbf{R}_{+}$ 上的 Lebesgue 测度）；$f^{*}$ 称为 $f$ 的递减重排。

**b)** 若 $0 \leqslant f \leqslant g$ 是两个 $\mu$ -可测函数（$X$ 上的），证明 $f^* \leqslant g^*$。若 $(f_n)$ 是由 $\mu$ -可测函数 $\geqslant 0$（$X$ 上的）组成的递增序列，且 $f = \sup_{n} f_n$，证明

即 $f^{*}(s) = \sup_{n}f_{n}^{*}(s)$ 在 $f^{*}$ 连续的每一点处成立。

**c)** 证明对每个 $\mu$ -可测数值函数 $f \geqslant 0$，有 $|\mu|^{*}(f) = \int^{*} f^{*}(s) ds$。（先考虑阶梯函数的情形，然后利用 $b$ ）。）

**d)** 设 w 是定义在 $R_{+}$ 上的数值函数，它是有限的（除点 s = 0 外）且递减。对每个定义在 X 上的 $\mu$ -可测数值函数 $f \geqslant 0$，令

$$
\lambda (f) = \left(\int^ {*} w (s) \bigl (f ^ {*} (s) \bigr) ^ {p} d s\right) ^ {1 / p} \quad (1 \leqslant p <   + \infty).
$$

证明此函数满足习题 28 的条件。（为证其凸性，先利用 c) 考察 w 为递减阶梯函数的情形，然后取极限处理一般情形。）

**e)** 沿用 $d$ ) 的记号，用 $\mathcal{L}_{\mathrm{F}}^{p,w}$ 代替 $\mathcal{L}_{\mathrm{F}}^{\lambda}$ 来记，并令 $\mathrm{N}_{p,w}(\mathbf{f}) = \lambda (|\mathbf{f}|)$（对 X 到 F 的每个 $\mu$ -可测映射 $\mathbf{f}$）。证明：若 $\mathbf{f} \in \mathcal{L}_{\mathrm{F}}^{p,w}$，且对每个 $n$，用 $\mathbf{f}_n$ 表示等于 $\mathbf{f}$（若 $|\mathbf{f}| \leqslant n$）而等于 $nf / |\mathbf{f}|$（若 $|\mathbf{f}| > n$）的函数，则序列 $(|\mathbf{f}_n|^*)$ 几乎处处趋于 $|\mathbf{f}|^*$，且有 $\lim_{n \to \infty} \mathrm{N}_{p,w}(\mathbf{f} - \mathbf{f}_n) = 0$。若 $\mathbf{f}$ 是 $\mu$ -可忽略的，则 $\mathrm{N}_{p,w}(\mathbf{f}) = 0$。

## 解答

原书的分布函数取严格上水平集，以下记 $D_f(t)=|\mu|^*(\{f>t\})$。题面中的 $[t,+\infty]$ 若照字面取闭端点，右连续性便不成立，例如在质量为 $1$ 的空间上取 $f=1$。由可测集上的上测度的下连续性，$D_f$ 递减且右连续。

**a)** 写 $r=f^*$。当 $s_n\uparrow s>0$ 时，由单调性 $r(s_n)\downarrow L\ge r(s)$。若 $L>r(s)$，取 $r(s)<a<L$，则每个 $n$ 都有 $D_f(a)\ge s_n$，故 $D_f(a)\ge s$，矛盾。这证明左连续性。对 $t\ge0$，$\{s:r(s)>t\}$ 是所有 $\{s:s\le D_f(a)\}$（$a>t$）之并，取有理 $a>t$ 即可。其 Lebesgue 测度为 $\sup_{a>t}D_f(a)=D_f(t)$，因而二者等可测。点 $s=0$ 的取值对积分无影响。

**b)** $f\le g$ 给出 $D_f\le D_g$，从定义即得 $f^*\le g^*$。若 $f_n\uparrow f$，则 $D_{f_n}(a)\uparrow D_f(a)$。设 $s>0$ 是 $r$ 的连续点并取 $0\le t<r(s)$。可取 $s'>s$ 使 $r(s')>t$，继而取 $a>t$ 使 $D_f(a)\ge s'$。充分大的 $n$ 有 $D_{f_n}(a)>s$，故 $f_n^*(s)>t$。结合 $f_n^*\le r$，即得所求等式。扩充实值的单调函数也只有至多可数个不连续点，故等式几乎处处成立。

**c)** 对非负的可测简单函数，按各值所在的互不相交集合求和，得 $|\mu|^*(f)=\int_0^\infty D_f(t)\,dt$。对一般的 $f$，用递增的简单函数列及两边的单调收敛得到同式。对 Lebesgue 测度及 $r$ 应用同式，再用 a) 的等可测性，即得 $|\mu|^*(f)=\int_0^\infty r(s)\,ds$。

**d)** 定义须有 $w\ge0$，否则例如 $w=-1$、$p=2$ 时根式可无实值。以下取非负的递减权，约定 $0\cdot\infty=0$。对 $0<a<\infty$，由 c) 和截尾分布的平移公式有
$$
T_a(f):=\int_0^a f^*(s)\,ds
=\inf_{c\ge0}\bigl(ac+|\mu|^*((f-c)^+)\bigr).
$$
每个括号内的量都不小于 $T_a(f)$，因为其第二项为 $\int_0^\infty(f^*-c)^+\,ds$。若 $f^*(a)<\infty$，取 $c=f^*(a)$ 即得等号；若 $f^*(a)=\infty$，两边都无穷。由 $(f+g-c-d)^+\le(f-c)^++(g-d)^+$ 得 $T_a(f+g)\le T_a(f)+T_a(g)$。记 $u=(f+g)^*$、$v=f^*+g^*$，则 $\int_0^a u\le\int_0^a v$。对每个 $\ell\ge0$，因 $u,v$ 递减，
$$
\int_0^a(u-\ell)^+\,ds=\sup_{0\le b\le a}\left(\int_0^b u\,ds-b\ell\right)
\le\int_0^a(v-\ell)^+\,ds.
$$
当 $p>1$ 时用 $x^p=p(p-1)\int_0^\infty(x-\ell)^+\ell^{p-2}\,d\ell$ 积分即得 $\int_0^a u^p\le\int_0^a v^p$；$p=1$ 已证明。由于 $w$ 的严格上水平集都是初始区间，按 $w$ 的上水平集积分可得 $\int wu^p\le\int wv^p$。对右边使用 $L^p(w\,ds)$ 的 Minkowski 不等式，得到 $\lambda(f+g)\le\lambda(f)+\lambda(g)$。齐次性由分布函数直接给出，故有凸性。单调性由 b) 给出，可忽略的 $f$ 在 $s>0$ 的重排为零。再用 b) 和单调收敛即得 $\lambda$ 对递增序列连续，从而满足习题 28 的所有条件。

**e)** 设 $r=|\mathbf f|^*$。由上水平集的截断及平移，对 $s>0$ 分别有 $|\mathbf f_n|^*(s)=\min(r(s),n)$ 及 $|\mathbf f-\mathbf f_n|^*(s)=(r(s)-n)^+$。前者逐点递增至 $r$。后者的 $p$ 次方乘 $w$ 由可积函数 $wr^p$ 控制，且几乎处处趋于零，因为 $r$ 在 $\{w>0\}$ 上几乎处处有限。故所求范数趋于零。可忽略函数的范数为零已在 d) 中证明。

---
