## 题面

**第 6 题** ¶

设 A 为具有对偶化模 Ω 的局部 Noether 环；设 M 为投射维数有限的有限生成 A-模。

**a)** 证明有 $\operatorname{Tor}_{i}^{\mathrm{A}}(\Omega, \mathrm{M}) = 0$ 对 $i > 0$ 成立（对 $\dim(\mathrm{A})$ 作归纳，考察一个正合序列 $0 \to \mathrm{N} \to \mathrm{L} \to \mathrm{M} \to 0$，其中 $\mathrm{L}$ 是有限型自由模。若 $x$ 是 $\mathfrak{m}_{\mathrm{A}}$ 中一个非零因子的元素，则由归纳假设推出 $\operatorname{Tor}_{i}^{\mathrm{A}}(\Omega, \mathrm{N})$ 当 $i > 0$ 时为零，由此得 $\operatorname{Tor}_{i}^{\mathrm{A}}(\Omega, \mathrm{M}) = 0$ 对 $i > 1$ 成立；又比率为 $x$ 的乘法映射在 $\Omega \otimes_{\mathrm{A}} \mathrm{N}$ 中是单射，由此推出每个素理想 $\mathfrak{p}$（与 $\operatorname{Tor}_{1}^{\mathrm{A}}(\Omega, \mathrm{M})$ 相伴）都是 $\operatorname{Spec}(\mathrm{A})$ 中的极小理想；注意在这样的 $\mathfrak{p}$ 处，$\mathrm{A}_{\mathfrak{p}}$-模 $\mathrm{M}_{\mathfrak{p}}$ 是自由的）。

**b)** 证明 A-模 $\Omega\otimes_{\mathrm{A}}\mathrm{M}$ 的内射维数有限。

**c)** 证明映射 $\theta: \mathrm{M} \to \mathrm{Hom}_{\Lambda}(\Omega, \Omega \otimes_{\Lambda} \mathrm{M})$（它由 $\theta(m)(w) = w \otimes m$ 对 $m \in \mathrm{M}$、$w \in \Omega$ 定义）是同构（借助一个投射分解化为 M 为自由模的情形）。

$d$ ) 映射 $[\mathrm{T}] \mapsto [\mathrm{Hom}_{\mathrm{A}}(\Omega, \mathrm{T})]$ 与 $[\mathrm{M}] \mapsto [\Omega \otimes_{\mathrm{A}} \mathrm{M}]$ 在内射维数有限的有限生成 A-模的同构类所成的集合与投射维数有限的有限生成 A-模的同构类所成的集合之间定义了互逆的双射，*并且在相应的范畴之间定义了拟逆的范畴等价*。

## 解答

**a)** 对 $d=\dim A$ 归纳。$d=0$ 时有限投射维数的有限模自由。设 $d>0$，取 $0\to N\to F\to M\to0$，$F$ 有限自由。对 $\mathfrak m_A$ 中任意 $A$-正则元 $x$，它也在 $N$ 与 $\Omega$ 上正则。有限自由分解模 $x$ 后表明 $N/xN$ 在 $A/xA$ 上仍有有限投射维数。$\Omega/x\Omega$ 是商环的对偶化模，故归纳给 $\operatorname{Tor}^{A/xA}_{>0}(\Omega/x\Omega,N/xN)=0$。用前述分解，这也是 $\operatorname{Tor}^A_{>0}(\Omega/x\Omega,N)=0$。在 $0\to\Omega\xrightarrow{x}\Omega\to\Omega/x\Omega\to0$ 的 Tor 长列中，高次 $\operatorname{Tor}^A_i(\Omega,N)$ 因乘 $x$ 满射而由 Nakayama 为零，且 $x$ 在 $\Omega\otimes_A N$ 上单射。

因此对 $i>1$ 有 $\operatorname{Tor}^A_i(\Omega,M)=0$，而 $\operatorname{Tor}_1^A(\Omega,M)\subset\Omega\otimes_A N$ 的伴随素中不能含任何 $A$-正则元。由于 $A$ 是 Cohen–Macaulay，由素避让，这些素只能是极小素。局部化到这样的素时，$M_{\mathfrak p}$ 有限投射维数并因 $\dim A_{\mathfrak p}=0$ 而自由，所以该 Tor 也为零。

**b)** 将有限自由分解用 $\Omega$ 张量，a) 表明所得列正合。各项是有限个 $\Omega$ 的直和，内射维数有限。沿正合列用 Ext 长列即得 $\Omega\otimes_A M$ 的内射维数有限。

**c)** 在 b) 的正合列中，各截断的像也有有限内射维数，因为它们有同样形式的有限分解。习题 5(a) 因此让 $\operatorname{Hom}_A(\Omega,-)$ 保持这些短正合列。又 $\operatorname{Hom}_A(\Omega,\Omega\otimes_A F_i)\simeq F_i$，同构逐项由 $\theta$ 给出。取零次同调即得所求同构。

**d)** 习题 5 与 b) 保证两个函子落在指定范畴。c) 的 $\theta$ 是伴随的单位，习题 5(b) 的评价是余单位，二者都为自然同构，给出所求等价。

---
