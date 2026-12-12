## 题面

**第 6 题** ¶

在下列习题中，假设 §5 的假设和记号成立。F 表示自由群 $\mathrm{F}(\mathbf{X})$，g 表示从 F 到 Magnus 群 $\Gamma(\mathbf{X})$ 的唯一同态，满足 $g(x)=1+x$ 对所有 $x\in X$ 成立（参见~定理 1）。

令 P 是素数集合，令 $S_P$ 为 P-整数的集合（§4，习题 14），令 $Z_P = S_P^{-1}Z$。

**(a)** 假设对所有 $s \in S_{P}$，映射 $k \mapsto sk$ 都是 K 到自身的双射；这等价于说 K 可以赋予 $Z_{P}$-代数结构。

沿用习题 5 的记号，证明对所有 $s \in S_{\mathbb{P}}$，映射 $a \mapsto a^s$ 将 $\Gamma$ 双射到自身，并且商群 $\Gamma / \Gamma_n$ 对每个 $n \geqslant 1$ 也具有同样性质。若 $t \in \mathbf{Z}_{\mathbb{P}}$ 且 $a \in \Gamma$（相应地，$a \in \Gamma / \Gamma_n$），则按 §4 习题 16 定义 $a^s$；将 $a$ 写成 $1 + \alpha$ 的形式，其中 $\alpha \in \hat{\mathrm{A}}_1(\mathrm{X})$，证明

$$
a ^ {t} = (1 + \alpha) ^ {t} = \sum_ {n = 0} ^ {\infty} \binom {t} {n} \alpha^ {n}.
$$

（注意系数 $\binom{t}{n}$ 属于 $\mathbf{Z}_{\mathrm{P}}$，参见~习题 4。）

**(b)** 现在假设 $\mathbf{K} = \mathbf{Z}_{\mathrm{P}}$。令 $c$ 是满足 $\geqslant 1$ 的整数。将群 $\mathbf{F}^c = \mathbf{F} / \mathbf{C}^c\mathbf{F}$ 与 $\Gamma /\Gamma_c$ 的一个子群相识别，所用的是由 $g$ 取商得到的同态（定理 2 的记号）。群 $\Gamma / \Gamma_c$ 是类 $< c$ 的 P-无挠、P-可除群。令 $F_P^c$ 为 $F^c$ 在 $\Gamma / \Gamma_c$ 中的 P-饱和（§4，习题 14），并令 $i$ 是从 $F^c$ 到 $F_P^c$ 的嵌入。序对 $(i, F_P^c)$ 是 $F^c$ 的 P-包络（§4，习题 15）。推出每个幂零群都有 P-包络（注意每个类 $< c$ 的幂零群都是某个适当 X 的群 $F^c$ 的商，并使用§4 习题 15 的 (b) 部分）。

**(c)** 若 $n \leqslant c$，令 $\mathbf{F}_{\mathbf{P},n}^{\mathrm{c}}$ 为 $\mathbf{F}_{\mathbf{P}}^{\mathrm{c}}$ 与 $\Gamma_{n}/\Gamma_{c}$ 的交；若 $n \geqslant c$，记 $\mathbf{F}_{\mathbf{P},n}^{\mathrm{c}} = \{e\}$。证明 $\mathbf{F}_{\mathbf{P},n}^{\mathrm{c}}$ 是 $\mathbf{C}^{\mathrm{c}}\mathbf{F}^{\mathrm{c}}$ 在 $\Gamma/\Gamma_{c}$ 中的 P-饱和。滤过 $(\mathbf{F}_{\mathbf{P},n}^{\mathrm{c}})$ 是 $\mathbf{F}_{\mathbf{P},n}^{\mathrm{c}}$ 的整中心滤过；令 $\text{gr}(\mathbf{F}_{\mathbf{P}}^{\mathrm{c}})$ 为与此滤过相伴的分次模。证明若 $n < c$，则 $\text{gr}_{\mathbf{n}}(\mathbf{F}_{\mathbf{P}}^{\mathrm{c}})$ 在 $\text{gr}_{\mathbf{n}}(\Gamma) = \mathbf{A}_{\mathbf{Z}_{\mathbf{P}}}^{n}(\mathbf{X})$ 中的像是 $\mathbf{S}_{\mathbf{P}}^{-1}. \mathbf{L}_{\mathbf{Z}}^{n}(\mathbf{X}) = \mathbf{L}_{\mathbf{Z}_{\mathbf{P}}}^{n}(\mathbf{X})$。推出李代数 $\text{gr}(\mathbf{F}_{\mathbf{P},n}^{\mathrm{c}})$ 由其次数为 1 的元素生成，从而 $\mathbf{F}_{\mathbf{P},n} = \mathbf{C}^{n}(\mathbf{F}_{\mathbf{P}}^{\mathrm{c}})$ 对所有 $n$ 都成立（$\S 4$，习题 1）。证明群 $\mathbf{F}_{\mathbf{P}}^{\mathrm{c}}$ 由 $x^{1/s}$（其中 $x \in \mathbf{X}$、$s \in \mathbb{S}_{\mathbf{P}}$）生成（注意这些元素在 $\text{gr}_1(\mathbf{F}_{\mathbf{P}}^{\mathrm{c}}) \simeq \mathbf{Z}_{\mathbf{P}}^{(X)}$ 中的像生成群 $\text{gr}_1(\mathbf{F}_{\mathbf{P}}^{\mathrm{c}})$，并应用 $Algebra$ 第一章 §6 第 3 号命题 8 的推论 3）。

**(d)** 令 $\mathrm{H}$ 是相对于 $\mathbf{X}$ 的 Hall 集（§2，第 10 号），令 $\mathrm{H}(c)$ 为由 $\mathrm{H}$ 中长度 $< c$ 的元素组成的子集。对 $m \in \mathrm{H}(c)$，令 $\phi_c(m)$ 表示基本换位子在 $\mathbf{F}^c$ 中的像；这里的基本换位子是 $\phi(m)$，由 $m$ 定义（参见~第 4 号的注）。证明对所有 $w \in \mathbf{F}_P^c$，存在唯一的 $\alpha \in \mathbf{Z}_{\mathbf{P}}^{\mathbf{H}(c)}$，使得

$$
w = \prod_ {m \in H (c)} \phi_ {c} (m) ^ {\alpha (m)}.
$$

（使用上面得到的 gr(F $_{P}^{c}$ ) 的刻画。）

## 解答

**(a)** 设 $s\in S_P$，可先取 $s>0$。为解 $b^s=a$，写 $b=1+\sum_{j\ge1}b_j$，按次比较。次数 $j$ 的未知项只出现在 $sb_j$ 中，其余项仅依赖较低次，故因 $s$ 在 $K$ 可逆，可逐次唯一求解。截断到次数 $<n$ 同样成立，负 $s$ 再结合取逆。对 $t=u/s\in\mathbb Z_P$，候选 $\sum_{j\ge0}\binom tj\alpha^j$ 的系数在 $\mathbb Z_P$（第 4 题），且在次数滤过中收敛。其 $s$ 次幂为 $(1+\alpha)^u$，这是有理形式单变量二项式恒等式，系数既已在 $\mathbb Z_P$，可在该环再代入 $\alpha$。由唯一性，候选即 $a^t$，商环中的公式也同理。

**(b)** 本节定理 2 给出 $F^c\hookrightarrow\Gamma/\Gamma_c$。后者类小于 $c$，因为交换子使阶相加；(a) 表明它是 $P$-无挠且 $P$-可除。由 §4 第 14、15 题，$F^c$ 的饱和是 $P$-可除子群、继承 $P$-无挠，连同该嵌入构成所求包络。每个类小于 $c$ 的群都是适当 $F^c$ 的商；取核的饱和后再由 §4 第 15 题 (b) 得到商的包络。

**(c)** 此处饱和的应是 $C^n F^c$。$\Gamma_n/\Gamma_c$ 本身在 $\Gamma/\Gamma_c$ 中 $P$-饱和，因为若某个 $s$ 次幂在其中，其像在 $\Gamma/\Gamma_n$ 中为单位，而后者由 (a) $P$-无挠。因此 $F_P^c\cap(\Gamma_n/\Gamma_c)$ 恰是 $F^c\cap(\Gamma_n/\Gamma_c)=C^nF^c$ 的 $P$-饱和。这里用定理 2 给出最后的等式。由环境中心滤过，交所得的是 $F_P^c$ 的中心滤过。当 $n<c$，若 $u^s\in C^nF^c$，则 $u$ 的次数 $n$ 类等于 $u^s$ 的类除以 $s$，故其像落在 $S_P^{-1}L^n_{\mathbb Z}(X)$。反过来每个这样的分式可选分子的提升 $v\in C^nF^c$，再取它在环境中的唯一 $s$ 次根，便得到该分次类。Hall 基或自由李代数的标量扩张给出 $S_P^{-1}L^n_{\mathbb Z}=L^n_{\mathbb Z_P}$。

该分次李代数由一次项生成（系数 $\mathbb Z_P$ 的倍数可在一次因子上分配），且滤过在 $c$ 处终止。由 §4 第 1 题，它就是下中心列。最后各 $x^{1/s}$ 的类在一次交换化上生成：相同字母允许取整数倍与加法，故得到每个 $\mathbb Z_P$ 系数。幂零群中若一个子群满射到一次交换化，则等于全群：从一次满射推出长度 $n$ 交换子用子群的元素提升，从而逐级满射到各下中心分次项，再利用该列有限终止。故这些根生成整个 $F_P^c$。

**(d)** 按 Hall 顺序（先按长度）排列，$\alpha$ 应是有限支撑的族，每个有限长度段都只涉及有限个非零指数。逐级看 $w$ 在 $C^n/C^{n+1}$ 的类，由 (c) 以长度 $n$ 的 Hall 基唯一展开，选择对应 $\phi_c(m)^{\alpha(m)}$ 的有序乘积作为提升，然后从余项除去它，继续到下一阶。由于 $C^c=1$，过程在 $c-1$ 阶结束，得到所求式。每一级的展开唯一，故全部指数也唯一。

---
