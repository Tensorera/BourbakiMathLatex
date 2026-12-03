## 题面

¶ 设 A 是一个交换环，B 是一个交换 A-代数，G 是 A-代数 B 的自同构所成的一个有限群。假设 B 是一个有限生成、投射、忠实的 A-模，且 A-线性同态 $\psi : \mathrm{B} \otimes_{\mathrm{A}} \mathrm{B} \to \mathrm{B}^{\mathrm{G}}$（由 $\psi(b \otimes b') = (\sigma(b)b')_{\sigma \in \mathrm{G}}$ 定义的）是双射。

a) 设 N 是一个 B-模（赋予一个同态 $\sigma \mapsto u_{\sigma}$（从 G 到 $\mathrm{Aut}_{\mathrm{A}}(\mathrm{N})$ 的），它满足 $u_{\sigma}(bx) = \sigma(b)u_{\sigma}(x)$（对 $\sigma \in \mathrm{G}$、$b \in \mathrm{B}$、$x \in \mathrm{N}$））。设 M 是 N 中由元素 $x$（满足 $u_{\sigma}(x) = x$，对每个 $\sigma \in \mathrm{G}$）所成的 A-子模。证明典范 B-同态 $\mathrm{B} \otimes_{\mathrm{A}} \mathrm{M} \to \mathrm{N}$ 是双射（利用 VIII, 第 270 页的习题 7, $d$ ) 化归为 B 是积代数 $\mathrm{A}^{\mathrm{G}}$（G 通过置换诸因子在其上作用）的情形）。

b) 设 S 是一个 A-代数，M 是 B-代数 $\mathrm{S}_{(\mathrm{B})}$ 的自同构群，G 在其上通过 $\sigma\varphi = (\mathrm{Id}_{\mathrm{S}} \otimes \sigma) \circ \varphi \circ (\mathrm{Id}_{\mathrm{S}} \otimes \sigma)^{-1}$ 作用。推广习题 6 的构造，以定义一个双射，从偶 $(T,u)$（其中 T 是一个 A-代数，而 u 是从 $T_{(B)}$ 到 $S_{(B)}$ 的一个同构）的同构类所成之集到集合 $Z^{1}(G,M)$，并定义一个双射，从使得 B-代数 $T_{(B)}$ 与 $S_{(B)}$ 同构的 A-代数 T 的同构类所成之集到 $H^{1}(G,M)$。

c) 从现在起假设每个投射 B-模都是自由的。修改习题 8 的推理以构造一个同构 $\theta : \mathrm{Br}(\mathrm{B} / \mathrm{A}) \to \mathrm{H}^2(\mathrm{G}, \mathrm{B}^*)$。

## 解答

此处 $\psi$ 的目标 $B^G$ 表示按 $G$ 编号的积环，以下把不变子环写作 $B^{\mathrm{inv}}$。由忠实平坦性，$A$ 是两映射 $B\rightrightarrows B\otimes_A B$ 的等化子。在 $\psi$ 下它们在第 $\sigma$ 项为 $\sigma(b),b$，故 $B^{\mathrm{inv}}=A$。

a) 选 $\sum_i a_i\otimes b_i$ 为 $\psi$ 下单位群元坐标的特征函数之原像，即 $\sum_i b_i\sigma(a_i)=\delta_{\sigma,1}$。定义 $T(y)=\sum_\sigma u_\sigma(y)\in M$。则
$$
\sum_i b_i T(a_i x)=\sum_\sigma\left(\sum_i b_i\sigma(a_i)\right)u_\sigma(x)=x.
$$
所以 $x\mapsto\sum_i b_i\otimes T(a_i x)$ 是乘法映射的一侧逆。对 $x=bm$、$m\in M$，有 $T(a_i b m)=\operatorname{Tr}(a_i b)m$ 且 $\operatorname{Tr}(a_i b)\in A$。又 $\sum_i b_i\operatorname{Tr}(a_i b)=b$（对同一特征函数恒等式乘 $\sigma(b)$ 后求和），故另一侧也是逆。

b) 将 $T_B$ 的标量半线性作用经 $u$ 传到 $S_B$，它写作 $c(\sigma)\sigma$，定义给出 $c(\sigma)=u\,\sigma(u)^{-1}$。群作用等价于闭链条件。反之从 $c$ 取此作用的不变子代数，a) 保证扩张回去得到 $S_B$，且保留指定的同构。这给出带指定同构的双射；改变指定同构以 $S_B$ 的自同构共轭闭链，所以忘掉指定同构后取 $H^1$。

c) 引用实际对应习题 7 的矩阵下降论证。若一个 Azumaya $S$ 的类被 $B$ 分裂，习题 12(b) 给 $S_B=\operatorname{End}_B(P_B)$，由假设可写为 $\mathbf M_n(B)$。其 $B$-自同构全是内自同构：将标准矩阵单位通过自同构作用在 $B^n$，对角投影的像是互相同构的秩一投射模（在每个剩余域上检验），假设使它们自由；选一个的基再由非对角矩阵单位送到各分量，所得基即给内共轭。内共轭核为标量 $B^\times$。故 b) 和 $1\to B^\times\to\mathrm{GL}_n(B)\to\operatorname{Aut}_B(\mathbf M_n(B))\to1$ 给出标量二次闭链。

如果因子集为零类，可调整提升得到真 $\mathrm{GL}_n$-闭链。a) 使其半线性模下降为有限投射忠实 $A$-模 $P$（这些性质可忠实平坦下降），下降的代数为 $\operatorname{End}_A(P)$，故类为零。张量乘积使因子相乘。若两个代表 $S,T$ Morita 等价，则各已分裂且 $S\otimes T^{\mathrm{op}}$ 是 $\operatorname{End}_A(P)$，后者的因子集为零，因为 $P_B$ 的下降给出真闭链；反代数用对偶矩阵给相反类。故因子集在 Brauer 类上良定义，且给出单群同态。对任一乘法二次闭链 $b$，在 $B^{|G|}$ 上令 $U_\sigma e_\tau=b(\sigma,\tau)e_{\sigma\tau}$。上链条件给 $U_\sigma\sigma(U_\tau)=b(\sigma,\tau)U_{\sigma\tau}$。其内共轭下降为 $A$-代数，Azumaya 性由忠实平坦下降，而因子集恰为 $b$，故满射。该构造对相容的环和群映射自然。

---
