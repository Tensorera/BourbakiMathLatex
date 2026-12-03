## 题面

设 L 是 K 的一个扩张。对任何整数 $n \geqslant 1$，用 $\mathcal{A}_{n}(\mathrm{L}/\mathrm{K})$ 表示被 L 分裂的、次数为 $n^{2}$ 的中心单 K-代数的同构类所成之集。

a) 证明核 $\mathrm{Br}(\mathrm{L} / \mathrm{K})$（典范同态 $\mathrm{Br}(\mathrm{K})\to \mathrm{Br}(\mathrm{L})$ 的）同构于集合 $\mathcal{A}_n(\mathrm{L} / \mathrm{K})$ 的正向极限；给出一个映射系。b) 从现在起假设 L 是 K 的一个有限伽罗瓦扩张（伽罗瓦群为 G）。由习题 6 推出一个双射 $\theta_{n}:\mathcal{A}_{n}(\mathrm{L} / \mathrm{K})\to \mathrm{H}^{1}(\mathrm{G},\mathbf{PGL}_{n}(\mathrm{L}))$。

b) 用 $\partial_n: \mathrm{H}^1(\mathrm{G}, \mathbf{PGL}_n(\mathrm{L})) \to \mathrm{H}^2(\mathrm{G}, \mathrm{L}^*)$ 表示由正合列 $1 \to \mathrm{L}^* \to \mathbf{GL}_n(\mathrm{L}) \to \mathbf{PGL}_n(\mathrm{L}) \to 1$（习题 5, c)）诱导的映射，并用 $\delta_n: \mathcal{A}_n(\mathrm{L/K}) \to \mathrm{H}^2(\mathrm{G}, \mathrm{L}^*)$ 表示映射 $\partial_n \circ \theta_n$。若 $\mathrm{A} \in \mathcal{A}_n(\mathrm{L/K})$，则我们有 $\delta_n(\mathrm{A}) = 0$ 当且仅当 $\mathrm{A}$ 是 $\mathrm{K}$ 上的一个矩阵代数；若 $\mathrm{A} \in \mathcal{A}_p(\mathrm{L/K})$ 且 $\mathrm{B} \in \mathcal{A}_q(\mathrm{L/K})$，则我们有 $\delta_{pq}(\mathrm{A} \otimes_{\mathrm{K}} \mathrm{B}) = \delta_p(\mathrm{A}) + \delta_q(\mathrm{B})$。通过取正向极限，推出一个单群同态 $\delta_{\mathrm{L/K}}: \mathrm{Br}(\mathrm{L/K}) \to \mathrm{H}^2(\mathrm{G}, \mathrm{L}^*)$。d) 证明 $\partial_n$ 是满射（对 $n = \operatorname{Card}(\mathrm{G})$）。（设 $c: \mathrm{G} \times \mathrm{G} \to \mathrm{L}^*$ 是 $\mathrm{Z}^2(\mathrm{G}, \mathrm{L}^*)$ 的一个元素。对每个 $\sigma \in \mathrm{G}$，考虑自同态 $u(\sigma)$（$\mathrm{L}^{\mathrm{G}}$ 的），它把 $e_\tau$ 映为 $c(\sigma, \tau)e_{\sigma\tau}$（对每个 $\tau \in \mathrm{G}$），并确定 $u(\sigma)^{\sigma}u(\tau)u(\sigma\tau)^{-1}$。）

c) 比较 $\delta_{\mathrm{L / K}}$ 与 $\Phi_{\mathrm{L / K}}$。

d) 证明群 $\mathrm{Br}(\mathrm{K})$ 可与群 $\left(\mathrm{H}^{2}(\mathrm{Gal}(\mathrm{L}/\mathrm{K}),\mathrm{L}^{*})\right)$ 的正向系统（关于 K 的包含在一个固定代数闭包中的有限伽罗瓦扩张所成的集合（按包含排序）取的）的极限等同起来，其中这些群之间的同态是（单的）膨胀同态。g) 设 F 是包含在 L 中的 K 的一个扩张，并设 $\Gamma$ 是 G 中保持 F 不变的子群。证明下面的图是交换的：

$$
\begin{array}{c} \operatorname{Br} (\mathrm{L} / \mathrm{K}) \xrightarrow {r _ {\mathrm{F} / \mathrm{K}}} \operatorname{Br} (\mathrm{F} / \mathrm{L}) \\ \Biggl \downarrow_ {\delta_ {\mathrm{L} / \mathrm{K}}} \qquad \qquad \qquad \qquad \Biggl \downarrow_ {\delta_ {\mathrm{F} / \mathrm{L}}} \\ \operatorname{H} ^ {2} (\operatorname{G}, \operatorname{L} ^ {*}) \xrightarrow {\operatorname{Res} ^ {2}} \operatorname{H} ^ {2} (\Gamma , \operatorname{L} ^ {*}). \end{array}
$$

由此推出一个从 $\mathrm{Br}(\mathrm{F}/\mathrm{K})$ 到同态 $\mathrm{Res}^{2}:\mathrm{H}^{2}(\mathrm{G},\mathrm{L}^{*})\to\mathrm{H}^{2}(\Gamma,\mathrm{L}^{*})$ 的核的典范同构。

## 解答

按群上同调的通常约定，边界由提升矩阵 $U_\sigma$ 的标量因子 $U_\sigma\sigma(U_\tau)U_{\sigma\tau}^{-1}$ 给出。

**正向极限和下降。** 以正整数的整除为有向序。若 $n\mid m$，把 $A\in\mathcal A_n$ 送到 $\mathbf M_{m/n}(A)$。同一 Brauer 类的两个代表有相同的中心除代数；在共同倍数阶上两者成为同阶矩阵代数，故极限恰是相对 Brauer 群的底层集合。对有限 Galois 扩张，$L$ 上分裂的 $A$ 正是 $\mathbf M_n(L)$ 的 $K$-形式。由习题 6(d) 下降与 Skolem–Noether，$\operatorname{Aut}_L(\mathbf M_n(L))=\mathrm{PGL}_n(L)$，给出所求双射。

**边界和加法。** 习题 5(c)、(d) 说明 $\partial_n$ 为零恰是平凡类，即 $A$ 为矩阵代数。对两阶分别选提升 $U_\sigma,V_\sigma$，张量模型用提升 $U_\sigma\otimes V_\sigma$，其标量因子是两标量因子的乘积。因此 $\delta_{pq}(A\otimes B)=\delta_p(A)+\delta_q(B)$。矩阵代数对应零，这说明映射兼容正向极限，且其核为零。

**满射。** 令 $c$ 为给定乘法二次闭链，$U_\sigma(e_\tau)=c(\sigma,\tau)e_{\sigma\tau}$。在 $e_\rho$ 上计算
$$
U_\sigma\sigma(U_\tau)e_\rho
=\sigma(c(\tau,\rho))c(\sigma,\tau\rho)e_{\sigma\tau\rho}
=c(\sigma,\tau)U_{\sigma\tau}e_\rho.
$$
故投影到 $\mathrm{PGL}_{|G|}(L)$ 得闭链，其边界为 $[c]$。

**与正文 $\Phi$ 的比较。** 正文让 $\Phi$ 将交叉乘积 $A_c$ 的类送到 $[c]$，其中 $u_\sigma u_\tau=c(\sigma,\tau)u_{\sigma\tau}$ 且 $u_\sigma a=\sigma(a)u_\sigma$。把 $A_c$ 视为右 $L$-空间，左乘配合右标量给 $A_c\otimes_KL\simeq\operatorname{End}_L(A_c)$。在此模型，$T_\sigma:x\mapsto xu_\sigma^{-1}$ 是 $\sigma$-半线性的，且共轭实现固定左乘算子、在标量上作用 $\sigma$ 的下降。因 $T_\sigma T_\tau(x)=x(u_\sigma u_\tau)^{-1}=T_{\sigma\tau}(x)c(\sigma,\tau)^{-1}$，上述边界约定给 $\delta([A_c])=-[c]$，即 $\delta=-\Phi$。若将边界取为逆标量，符号随约定反转。

**全 Brauer 群和限制。** 每个中心单代数都有有限可分分裂域，再取 Galois 闭包，故 $\operatorname{Br}(K)$ 是相对群之并。$L$ 增大时可用同一组分裂同构及矩阵，将闭链沿 Galois 群商映射膨胀并扩大系数，因此同调极限与该并相同；膨胀同态对应相对群包含而单射。对中间域 $F$，$A_F$ 的下降只需将闭链限制到 $\Gamma=\operatorname{Gal}(L/F)$，这给出所述交换图（右上角和竖箭头下标应为 $\operatorname{Br}(L/F)$、$\delta_{L/F}$）。标量扩张核恰是被 $F$ 分裂的类，故得到所述限制核同构。

---
