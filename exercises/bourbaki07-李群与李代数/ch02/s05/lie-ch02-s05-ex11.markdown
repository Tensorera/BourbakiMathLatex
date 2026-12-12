## 题面

**第 11 题** ¶

在下列习题中，假设 §5 的假设和记号成立。F 表示自由群 $\mathrm{F}(\mathbf{X})$，g 表示从 F 到 Magnus 群 $\Gamma(\mathbf{X})$ 的唯一同态，满足 $g(x)=1+x$ 对所有 $x\in X$ 成立（参见~定理 1）。

(a) 令 A 是满足 §4 第 5 号条件的滤过代数，令 $\Gamma = A^{*} \cap (1 + A_{0}^{+})$。在 A 上的滤过诱导出 $\Gamma$ 上的滤过（同上，命题 2）。证明若 K 是特征为 $p > 0$ 的域，则 $(\Gamma_{\alpha})$ 是受限滤过（习题 10），并且同上命题 3 所定义的 $\mathrm{gr}(\Gamma)$ 到 $\mathrm{gr(A)}$ 的嵌入与李 $p$-代数结构相容；这些结构分别定义在 $\mathrm{gr}(\Gamma)$ 和 $\mathrm{gr(A)}$ 上。

**(b)** 假设 $\mathbf{K} = \mathbf{F}_p$。将上述结果应用于滤过代数 $\hat{\mathbf{A}}(\mathbf{K})$，其中 $\mathrm{F} = \mathrm{F}(\mathrm{X})$ 借助同态 $g$ 嵌入。滤过 $(\Gamma_n)$ 的 $\Gamma$ 诱导出滤过 $(\mathbb{F}_n)$，该滤过定义在 $\mathbf{F}$ 上，这是一个受限滤过。李 $p$-代数 $\operatorname{gr}(\mathbf{F})$ 可识别为一个李 $p$-子代数 $\mathrm{A}(\mathbf{X})$，其中含有 $\mathbf{X}$。推出 $\operatorname{gr}(\mathbf{F})$ 含有自由李 $p$-代数 $\mathrm{L}(\mathbf{X}, p)$，参见~§ 3，习题 4(e)。

**(c)** 令 $\mathbf{H}$ 是关于 $\mathbf{X}$ 的 Hall 集；对每个整数 $i$，令 $\mathbf{H}_i$ 为 $\mathbf{H}$ 中长度为 $i$ 的元素所成的集合。令 $w \in \mathbf{F}$，并令 $\alpha_i \in \mathbf{Z}^{(\mathbf{H}_i)}$ 满足

$$
w \equiv \prod_ {i = 1} ^ {n} \prod_ {m \in H_i} \phi (m) ^ {\alpha_ {i} (m)} \mod C ^ {n + 1} F
$$

对所有 $n$ 均成立，参见~第 4 号。对每个 $m \in \mathbf{H}$，令 $l(m)$ 表示 $m$ 的长度，令 $q(m, w)$ 表示 $p$ 的最大次幂，使其整除 $\alpha_{1}(m)$，其中 $i = l(w)$（若 $\alpha_{1}(m) = 0$，约定 $q(m, w) = +\infty$）。令 $\mathrm{N} = \inf_{m \in \mathbb{H}} (l(m).q(m, w))$。证明 $\phi(m)^{\alpha_{1}(m)}$ 属于 $\mathrm{F}_{\mathrm{N}}$，并且甚至属于 $\mathrm{F}_{\mathrm{N+1}}$（当 $l(w).q(m, w) > \mathrm{N}$ 时）。证明若 $l(w).q(m, w) = \mathrm{N}$，则 $\phi(m)^{\alpha_{1}(m)}$ 在 $\mathrm{gr}_{\mathrm{N}}(\hat{\mathrm{A}}(\mathbf{X})) = \mathrm{A}^{\mathrm{N}}(\mathbf{X})$ 中的像是 $\overline{m}^{q(m, w)}$ 的非零倍数，其中 $\overline{m}$ 是 $\mathrm{L}(\mathbf{X})$ 中由 $m$ 定义的元素（$\S 2$，第 11 号）。现在这些元素线性无关（$\S 3$，习题 4）；推出 $w$ 在 $\mathrm{gr}_{\mathrm{N}}(\mathbf{F})$ 中的像是 $\neq 0$ 且属于 $\mathrm{L}(\mathbf{X}, p)$，从而 $\mathrm{gr}(\mathbf{F}) = \mathrm{L}(\mathbf{X}, p)$。

## 解答

**(a)** 若 $1+a\in\Gamma_\alpha$，则 $a\in A_\alpha$，且特征 $p$ 下 $(1+a)^p=1+a^p$、$a^p\in A_{p\alpha}$。故滤过受限。分次嵌入由 $1+a\mapsto[a]$ 给出，交换子的首部给出李括号相容，上式又给出在每个齐次分量的 $p$ 运算相容。由受限运算的加法与标量公理，全部元素上的相容性也成立。

**(b)** 对 $A=\widehat A_{\mathbb F_p}(X)$，限制 Magnus 滤过到 $g(F)$ 并用 (a)，得受限李嵌入 $\operatorname{gr}(F)\to A_{\mathbb F_p}(X)$。一次类由 $g(x)=1+x$ 知包含每个字母。由 §3 第 4 题，它因而包含由字母受限生成的最小李子代数 $L(X,p)$。

**(c)** 下标应取 $i=l(m)$，即 $\alpha_i(m)$。若该指数非零，写为 $q a$，其中 $q=p^r$、$p\nmid a$。设 $g(\phi(m))=1+u$，$u$ 的首次数为 $i$，首项为 $\bar m$。则
$$
g(\phi(m)^{q a})=(1+u^q)^a,
$$
首正次数为 $i q$，首项为 $a\bar m^q$。这对负 $a$ 也成立，由逆幂的二项式展开即可。若 $\alpha_i(m)=0$，这一因子为单位。

设 $w\ne1$。由于下中心列分离且 Hall 坐标逐级唯一，某个指数非零，故所定义的 $N$ 有限。Hall 收集取普通次数至少截至 $N$，余词在 $C^{N+1}F$，其 Magnus 阶至少 $N+1$。所以所有 Hall 因子的阶至少 $N$，阶恰为 $N$ 的首项为上述非零倍数 $\bar m^q$，而乘积的首项是它们的和。由 §3 第 4 题 (a)，这些是线性无关的 PBW 单项式，故和非零且属于 $L(X,p)$。同时 $w=1$ 时不产生任何非零分次项。因此每个非零分次类都在 $L(X,p)$ 中，结合 (b) 得等号。

---
