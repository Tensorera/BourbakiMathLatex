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

---
