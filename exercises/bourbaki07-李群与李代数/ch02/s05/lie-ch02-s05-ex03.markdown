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

---
