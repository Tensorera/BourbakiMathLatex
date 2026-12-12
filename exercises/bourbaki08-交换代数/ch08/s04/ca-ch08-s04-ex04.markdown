## 题面

**第 4 题**

置身于第 4 节第 2 号定理 1 的情形，记 C 为分次 H-模的同构类集合，其中各分量作为 $\mathbf{H}_0$-模具有有限长度，并记相应的 Grothendieck 群为 $\mathrm{K}(\mathbb{C})$。

**a)** 对于每个上述 H-模 M，证明存在有限长度的 $H_{0}$-分次模 $M_{0}$ 以及满射分次同态 $p:H\otimes_{H_{0}}M_{0}\to M$。由此推出每个上述 H-模 M 都有一个由 H-模组成的分次分解（A, X，第~56页）：

$$
\dots \rightarrow \mathrm{H} \otimes_ {\mathrm{H} _ {0}} \mathrm{M} _ {1} \rightarrow \mathrm{H} \otimes_ {\mathrm{H} _ {0}} \mathrm{M} _ {0} \rightarrow \mathrm{M} \rightarrow 0
$$

其中对所有 $i$，$M_{i}$ 都是有限长度的 $H_{0}$-分次模。

**b)** 使用 H-模 $\mathbf{H}_0$ 的 Koszul 分解（A, X，第~152页），证明对于每个分次 H-模 M，$\mathrm{Tor}_j^{\mathrm{H}}(\mathrm{H}_0,\mathrm{M})$ 都自然带有一个分次；且 $\mathrm{Tor}_j^{\mathrm{H}}(\mathrm{H}_0,\mathrm{M}) = 0$ 对 $j > \mathrm{Card}(\mathrm{I})$ 成立；并且 $\mathrm{Tor}_j^{\mathrm{H}}(\mathrm{H}_0,\mathrm{P}\otimes_{\mathrm{H}_0}\mathrm{H})$ 是具有有限长度的 $\mathbf{H}_0$-模（对每个 $j$），其中 P 是具有有限长度的 $\mathbf{H}_0$-模。

**c)** 证明对于每个 $j$，当 M 为 C 型时，$\mathrm{Tor}_{j}^{\mathrm{H}}(\mathrm{H}_{0}, \mathrm{M})$ 是具有有限长度的 $\mathrm{H}_{0}$-分次模。（可对 $j$ 作归纳来证明。若 $j = 0$，使用 a) 和 b)。一般情形下，使用正合序列 $0 \to \mathbf{N} \to \mathbf{H} \otimes_{\mathrm{H}_{0}} \mathbf{M}_{0} \to \mathbf{M} \to 0$、归纳假设和 b)。）

**d)** 对于每个 C 型 H-模 M，置

$$
e (\mathbf {M}) = \sum_ {p \in \mathbf {Z}} \sum_ {j = 0} ^ {\infty} (- 1) ^ {j} [ \operatorname{Tor} _ {j} ^ {\mathrm{H}} (\mathrm{H} _ {0}, \mathbf {M}) _ {p} ] \mathrm{T} ^ {p},
$$

从而得到 $\mathbf{K}(\mathcal{C}_{0})[\mathrm{T},\mathrm{T}^{-1}]$ 中的一个元素，其中 $\mathbf{K}(\mathcal{C}_{0})$ 是有限长度 $\mathrm{H}_{0}$-模的 Grothendieck 群。证明 $\mathbf{M}\mapsto e(\mathbf{M})$ 在分次 H-模的正合序列上可加，从而 $\mathbf{M}\mapsto e(\mathbf{M})$ 确定一个群同态

$$
e: \mathrm{K} (\mathfrak {C}) \to \mathrm{K} (\mathfrak {C} _ {0}) [ \mathrm{T}, \mathrm{T} ^ {- 1} ].
$$

对于每个有限长度的 $H_{0}$-分次模 P，置

$$
\tau (\mathrm{P}) = [ \mathrm{H} \otimes_ {\mathrm{H} _ {0}} \mathrm{P} ] \in \mathrm{K} (\mathbb {C}).
$$

证明 $\mathbf{P} \mapsto \tau(\mathbf{P})$ 在正合序列上可加，从而 $\mathbf{P} \mapsto \tau(\mathbf{P})$ 确定相应 Grothendieck 群之间的一个同态

$$
\tau : \mathrm{K} (\mathbb {C} _ {0}) [ \mathrm{T}, \mathrm{T} ^ {- 1} ] \rightarrow \mathrm{K} (\mathbb {C}).
$$

证明 $e$ 与 $\tau$ 互为逆群同构。（首先证明 $e \circ \tau$ 是恒等映射。为证明这一断言，只需证明 $\tau$ 是满射；也就是说，只需证明对于每个 C 型 H-模 M，[M] 属于 $\tau$ 的像。注意到 M 有一个有限滤过，其相邻商被 $H_0$ 的某个极大理想湮没；并且一个被 $H_0$ 的极大理想 m 湮没的 C 型 H-模 M 有一个由有限生成自由 H/mH-模组成的有限分次分解（A, X，第~56页）。）

**e)** 令 M 为 C 型 H-模。证明在 K(C) 中有

$$
[ \mathbf {M} ] = \sum_ {i \geqslant 0} (- 1) ^ {i} [ \mathrm{H} \otimes_ {\mathrm{H} _ {0}} \operatorname{Tor} _ {i} ^ {\mathrm{H}} (\mathrm{H} _ {0}, \mathbf {M}) ].
$$

**f)** 令 $\Gamma$ 为交换群，$\Phi : K(\mathbb{C}) \to \Gamma$ 为群同态。对于每个有限长度的 $H_0$ -模 P，置

$$
\psi (\mathrm{P}) = \Phi ([ \mathrm{H} \otimes_ {\mathrm{H} _ {0}} \mathrm{P} ]).
$$

证明对于每个 C 型 H-模 M，有

$$
\Phi ([ \mathbf {M} ]) = \sum_ {j \geqslant 0} (- 1) ^ {j} \psi (\operatorname{Tor} _ {j} ^ {\mathrm{H}} (\mathrm{H} _ {0}, \mathbf {M})).
$$

特别地，采用第 4 节第 2 号备注 4 的记号，证明有

$$
\mathrm{Q} _ {\mathbf {M}} = \sum_ {j = 0} ^ {r} (- 1) ^ {j} \mathrm{P} _ {\mathrm{T} _ {j}},
$$

并从而有

$$
c _ {\mathbf {M}} = \sum_ {j = 0} ^ {r} (- 1) ^ {j} \mathrm{long} _ {\mathrm{H} _ {0}} (\mathrm{Tor} _ {j} ^ {\mathrm{H}} (\mathrm{H} _ {0}, \mathbf {M})).
$$

**g)** 使用前面的结果，给出第 4 节第 1 号定理 1 的一个新证明。

**h)** 令 Γ 为交换群。用从 Specmax(H₀) × Z 到 Γ 的映射描述所有定义在 C 型 H-模上、取值于 Γ 的可加映射 M ↦ Φ(M)。

**i)** 假设 H₀ 是域。令 A 为环。描述所有可加映射 $M\mapsto C(M)$，其取值于 $A$，并满足 $C(M)\cdot C(N) = \sum_j(-1)^j C(\operatorname{Tor}_{j}^{\mathrm{H}}(M,N))$，其中 M 和 N 为任意一对有限生成分次 H-模。

## 解答

这里沿用 §4 no.2 的假设，$H=H_0[X_i:i\in I]$ 为带权多项式环。对固定的 $M$，有限个齐次生成元张成有限长度的 $H_0$-模 $P$，它的零化子就等于 $M$ 在 $H_0$ 的零化子。$H_0/\operatorname{Ann}_{H_0}P$ 嵌入 $P^a$（以 $P$ 的有限组生成元作倍乘），故为 Artin 环。于是 $M$ 可视为 Noether 多项式环上的有限模，所用分次子模也有限。

**a)** 取上段的 $P$ 为 $M_0$，并用乘法给满射。源在各度有限长度（因同权多项式环的各齐次分量有限自由），核有限且各分量亦有限长度。对核重复即得相应分解。

**b)** 变量 $X_i$ 构成正则序列，带有相应度数移位的 Koszul 复形分解 $H_0$，故为 Tor 给出规范分次且只用 $0$ 到 $|I|$ 次。对诱导模 $H\otimes P$，可用同一 Koszul 复形：分解作为 $H_0$-模的复形是分裂的，因为它的正合列可在单项式多重次数上分解为自由单纯形链复形（每个非零多重次数的活跃变量给一个可缩 Koszul 小复形）。等价地，$H$ 在 $H_0$ 上平坦，取 $P$ 的自由分解再诱导后用 $H_0\otimes_H-$，直接得到 $\operatorname{Tor}_{>0}^H(H_0,H\otimes P)=0$，零次是 $P$。所以各项有限长度。

**c)** Koszul 同调由每个 $X_i$ 零化，且作为 Noether 多项式环上的有限模仍有限生成。作为由 $H_0$ 作用的分次模，它只能占有限多个次数；每个分量又是有限长度 Koszul 项的子商。因此总长度有限。

**d)** 用 Tor 的分次长正合列和 Euler 特征，$e$ 对短正合列可加。$\tau$ 由 $H$ 对 $H_0$ 平坦而可加。b) 说明 $e\tau=1$。欲证满射，在上段的 Artin 系数商环中，取其正则模的一个组成列 $0=J_0\subset\cdots\subset J_t=H_0/\operatorname{Ann}M$。$J_iM$ 的相邻商被对应的某个极大理想 $\mathfrak m$ 杀掉。因此只须考虑 $H/\mathfrak m H$ 上的有限分次模。该环为域上的带权多项式环，分次 Hilbert 上合定理给有限个移位自由模的有限分解；每个自由项来自 $\tau$ 应用于一个移位的 $H_0/\mathfrak m$。交替求和给其类，故 $\tau$ 满。

**e)** 应用 $\tau e=1$，按分次合并，即为所列恒等式。

**f)** 对有限长度的分次 $H_0$-模 $P$，此处 $\psi(P)$ 要保留其分次（或逐次数加总各移位的值）。对 e) 施 $\Phi$ 即得。取 $\Phi$ 为 $Q_M=P_M\prod_i(1-T^{d_i})$，因 $Q_{H\otimes P}=P_P$（各项的单项式秩作卷积），得到 $Q_M=\sum_j(-1)^jP_{T_j}$，代 $T=1$ 得长度式。

**g)** f) 表明 $Q_M$ 是有限支撑 Laurent 多项式。若原分次环由有限个正次齐次元生成，则把其模沿多项式环的满射看作上述模，得 Hilbert–Serre 结论；变量为一次时再用习题 2 即得充分大次数的多项式式。

**h)** 有限长度分次系数模的 Grothendieck 群是以各 $(\mathfrak m,n)$ 为自由基的加法群，基元为在第 $n$ 度的简单模 $H_0/\mathfrak m$，由 Jordan–Hölder 定理。用 d) 的同构，任意向 $\Gamma$ 的可加函数恰由这些基元的任意值指定。

**i)** 域上多项式环的分次自由分解有限，$K(\mathcal C)$ 在导出张量的交替 Tor 乘法下经 $e$ 识别为 $\mathbf Z[T,T^{-1}]$（对自由移位直接核对 $T^aT^b=T^{a+b}$，再用正合列）。题条件等价于一个不必保单位的环同态 $\mathbf Z[T,T^{-1}]\to A$。它由幂等元 $u=C(H)$ 及在有单位 $u$ 的角环 $uAu$ 中的可逆元 $z=C(H(-1))$ 指定，给 $C(M)=\sum_n [T^n]e(M)\,z^n$（$z^0=u$，负次在角环取逆）。若另要求保单位，则 $u=1_A$。

---
