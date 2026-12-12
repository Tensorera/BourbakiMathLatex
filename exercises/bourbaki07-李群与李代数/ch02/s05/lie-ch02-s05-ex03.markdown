## 题面

**第 3 题** ¶

在下列习题中，假设 §5 的假设和记号成立。F 表示自由群 $\mathrm{F}(\mathbf{X})$，g 表示从 F 到 Magnus 群 $\Gamma(\mathbf{X})$ 的唯一同态，满足 $g(x)=1+x$ 对所有 $x\in X$ 成立（参见~定理 1）。

沿用习题 2 的记号。

**(a)** 设 $J$ 是 $K[F]$ 的右理想，且包含于 $I$，并设 $u$ 是 $I$ 的一个元素。证明

$$
u \in J. I \Leftrightarrow D _ {x} (u) \in J \quad \text { for   all } x \in X.
$$

特别地，I 的元素属于 $\mathbf{I}^n$（$n \geqslant 1$），当且仅当它的所有偏导数都属于 $\mathbf{I}^{n-1}$。

**(b)** 令 R 是 F 的正规子群，令 G = F/R，令 J 是典范同态 $\gamma: K[F] \to K[G]$ 的核。证明 J 作为左理想（相应地，右理想）由元素 r - 1（其中 $r \in R$）生成。证明下列序列正合：

$$
0 \longrightarrow \mathrm{J} / (\mathrm{J}. \mathrm{I}) \stackrel {\alpha} {\longrightarrow} \mathrm{I} / (\mathrm{J}. \mathrm{I}) \stackrel {\beta} {\longrightarrow} \mathrm{K} [ \mathrm{G} ] \stackrel {\delta} {\longrightarrow} \mathrm{K} \longrightarrow 0,\tag{*}
$$

其中 $\alpha$ 由 J 包含于 I 的包含映射取商得到，$\beta$ 由 $\gamma$ 在 I 上的限制取商得到。

**(c)** 对 $u \in \mathbf{I}$、$x \in \mathbf{X}$，令 $\overline{\mathrm{D}}_x(u)$ 表示 $\mathrm{D}_x(u)$ 在 $\mathrm{K}[\mathrm{G}]$ 中的像（由 $\gamma$ 给出）。利用 (a) 证明，族 $(\overline{\mathrm{D}}_x)_{x \in \mathbf{X}}$ 在取商后定义了从 $\mathrm{I} / (\mathrm{J}. \mathrm{I})$ 到 $\mathrm{K}[\mathrm{G}]^{(\mathbb{X})}$ 的同构。

**(d)** 对 $r \in \mathbb{R}$，令 $\theta(r)$ 表示 $r - 1$ 在 $J/(J.I)$ 中的像。证明

$$
\theta (r r ^ {\prime}) = \theta (r) + \theta (r ^ {\prime}) \quad \text { and } \quad \theta (y r y ^ {- 1}) = y. \theta (r) \quad \text { for   } r, r ^ {\prime} \text {   in   } R, y \in F.
$$

（使用恒等式

$$
\begin{array}{c} {r r ^ {\prime} - 1 = (r - 1) (r ^ {\prime} - 1) + (r - 1) + (r ^ {\prime} - 1)} \\ {y r y ^ {- 1} - 1 = y (r - 1) (y ^ {- 1} - 1) + y (r - 1).)} \end{array}
$$

推出 $\theta$ 定义了一个从 $R/(R, R)$ 到 $J/(J, I)$ 的同态，并且与 $G$ 的作用相容；证明该同态的像生成 K-模 $J/(J, I)$。当 $K = Z$ 时，证明由此得到从 $R/(R, R)$ 到 $J/(J, I)$ 的同构（直接定义逆同态）。（e）令 $(r_{\alpha})_{\alpha \in A}$ 是 $R$ 中的一个族，且它生成 $R$ 作为 $F$ 的正规子群。证明 $\theta(r_{\alpha})$ 生成 K[G]-模 $J/(J, I)$。

**(f)** 矩阵 $(\overline{\mathrm{D}}_x(r_\alpha))_{x\in \mathbf{X},\alpha \in \mathbf{A}}$ 定义了一个同态

$$
\rho \colon \mathrm{K} [ \mathrm{G} ] ^ {(\mathrm{A})} \rightarrow \mathrm{K} [ \mathrm{G} ] ^ {(\mathrm{X})}
$$

它是左 K[G]-模的同态。证明下列序列正合：

$$
\mathrm{K} [ \mathrm{G} ] ^ {(\mathrm{A})} \xrightarrow {\rho} \mathrm{K} [ \mathrm{G} ] ^ {(\mathrm{X})} \xrightarrow {\delta} \mathrm{K} [ \mathrm{G} ] \xrightarrow {\varepsilon} \mathrm{K} \longrightarrow 0\tag{**}
$$

其中 $\delta$ 是同态 $(u_x) \mapsto \sum_{x \in X} u_x(\gamma(x) - 1)$。

（利用上面的 (c)、(d)、(e) 变换正合序列 (*)。）†

## 解答

**(a)** 第 2 题给出 $I=\bigoplus_xK[F](x-1)$。若各 $D_x(u)$ 都在 $J$，此展开立即给 $u\in JI$。反向将每个 $jv$（$j\in J,v\in I$）按 $v$ 的展开，系数形如 $jD_x(v)$，因 $J$ 为右理想仍在 $J$。取 $J=I^{n-1}$ 得特例，$n=1$ 时该理想即全环，结论直接成立。

**(b)** 同一 $G$-陪集内两个群基元之差可写为 $f(r-1)$，也可写为 $(r'-1)f$，因为 $R\lhd F$。这些差张成 $J$（商映射在每个陪集将系数求和），故左右生成性成立。又 $JI\subset J\subset I$，$\gamma(I)$ 恰为 $K[G]$ 的增广理想，且 $\ker(\gamma|_I)=J$。因此题中序列正合，其中最后到 $K$ 的是增广映射。

**(c)** 上一题的系数分解给出 $I\simeq K[F]^{(X)}$；逐坐标施加 $\gamma$ 的核由 (a) 恰为 $JI$，且因每个坐标系数可提升而满射。故诱导所述同构。左作用通过 $K[G]$，因为 $J\,I\subset JI$。

**(d)** 题给两个恒等式的一项分别带右因子 $r'-1$、$y^{-1}-1\in I$，因而模 $JI$ 消失。这给出加法性及共轭相容性，从而 $\theta$ 通过 $R/[R,R]$，其 $F$ 作用通过 $G$。由于 $J$ 作为右理想由 $r-1$ 生成，模 $JI$ 后每个右乘群元都可用 $1$ 替代，故像按 $K$ 线性张成。

当 $K=\mathbb Z$，选 $R\backslash F$ 的代表 $t$，且单位陪集代表取 $1$。对 $u=\sum_g n_g g\in J$，将每个 $g=r_g t_g$ 分解，定义 $\psi(u)=\sum_g n_g[r_g]\in R/[R,R]$。若右乘 $f\in F$，对每个固定 $t$ 写 $tf=r(t,f)t'$；相应 $r_g$ 变为 $r_g r(t,f)$。修正项在该陪集的系数和为零，故 $\psi(uf)=\psi(u)$。所以 $\psi$ 消灭 $JI$，且 $\psi(r-1)=[r]$，给出与 $\theta$ 互逆的映射。

**(e)** $R$ 的元素是各 $r_\alpha^{\pm1}$ 的 $F$-共轭的乘积。由 (d)，它们的 $\theta$ 像是 $G$ 对各 $\theta(r_\alpha)$ 作用所得元素的加减和。再由 $K$ 张成性，所列元素生成该左 $K[G]$-模。

**(f)** 通过 (c) 的同构，(b) 中到 $K[G]$ 的映射是 $(u_x)\mapsto\sum u_x(\gamma(x)-1)$。而 $\theta(r_\alpha)$ 的对应坐标是 $(\overline D_x(r_\alpha))_x$，因为 $D_x(1)=0$。由 (e)，该列向量生成恰为前一映射的核，故题中的序列正合。

---
