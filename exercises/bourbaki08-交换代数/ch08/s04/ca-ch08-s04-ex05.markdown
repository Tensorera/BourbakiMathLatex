## 题面

**第 5 题**

**a)** 令 H 为 N-型分次环，满足 $H_{0}$ 是域且 H 是有限生成的 $H_{0}$-代数。令 M 和 N 为两个有限生成分次 H-模。置 $T_{i} = \operatorname{Tor}_{i}^{\mathrm{H}}(\mathbf{M}, \mathbf{N})$。证明等式

$$
\sum_ {i = 0} ^ {\infty} (- 1) ^ {i} \mathrm{P} _ {\mathrm{T} _ {i}} = \frac {\mathrm{P} _ {\mathrm{M}} \cdot \mathrm{P} _ {\mathrm{N}}}{\mathrm{P} _ {\mathrm{H}}}.
$$

**b)** 令 A 为诺特局部环，M 和 N 为两个 A-模。证明：若对于 $m \in Z$ 和 $i \geqslant 1$，$\operatorname{Tor}_{i}^{\operatorname{gr}_{m}(A)}(\operatorname{gr}_{m}(M), \operatorname{gr}_{m}(N))$ 为零，则 $\operatorname{Tor}_{i}^{A}(M, N) = 0$ 对于 $i \geqslant 1$ 成立，并且 $H_{M \otimes_{A} N, m} = \frac{H_{M, m} \cdot H_{N, m}}{H_{A, m}}$ 对于 $m \in Z$ 成立。

## 解答

**a)** 取 $M$ 的极小分次自由分解 $F_\bullet$，每项有限生成，存在性来自逐次选取模 $H_+$ 的齐次基。相邻微分的系数在 $H_+$，所以生成元最低次数在每一步至少增加 $1$（极小生成的关系模包含在 $H_+F_j$）。因此对任一指定内部次数，$F_\bullet$ 和 $F_\bullet\otimes_H N$ 只在有限多个同调次数有项。设 $b_j(T)$ 是 $F_j$ 的生成元度数之和式，则 $P_{F_j}=b_jP_H$、$P_{F_j\otimes N}=b_jP_N$。在内部次数逐项取 Euler 特征得
$$
P_M=P_H\sum_j(-1)^jb_j,\qquad
\sum_j(-1)^jP_{T_j}=P_N\sum_j(-1)^jb_j.
$$
第一式除以常数项为 $1$ 的 $P_H$，代入即得。

**b)** 原题若容许任意模则不成立。取 $A=k[[t]]$、$M=k((t))/A$、$N=k$。乘 $t$ 在 $M$ 上满，所以 $\operatorname{gr}_{\mathfrak m}M=0$；所设分次 Tor 全消失，但 $\operatorname{Tor}^A_1(M,k)=0:_M t$ 非零。

$M,N$ 有限生成时，先由忠实平坦完备化归约到 $A$ 完备；Tor 换基且各 Hilbert 系数不变。为 $M$ 造一个带过滤的自由分解，使其相伴分次为 $\operatorname{gr} M$ 的自由分解。具体地，升起每步分次核的一组齐次生成元，相应移位自由生成元；在完备情形，逐次修正首项的收敛求和给过滤上的严格满射。各核有限且诱导过滤由 Artin–Rees 分离完备，故可继续。首项对 $M$ 可用全在零次的生成元。与 $N$ 张量时在每个移位自由直和使用 $N$ 的移位 $\mathfrak m$ 过滤，则相伴分次是计算题设分次 Tor 的复形。

若正次分次同调为零，任何正次循环的首项可由边界消去。反复做并利用完备性，即把原循环写成边界，故原 Tor 消失。同一论证说明 $d_1$ 严格：若 $d_1(y)$ 落入比 $y$ 更深的过滤项，则 $y$ 的首项是正一次循环，可从 $y$ 减一个二次边界提升其过滤阶且不改像，迭代至所需阶。因此零次的相伴分次同调等于 $\operatorname{gr}(M\otimes_A N)$；其商过滤是 $\mathfrak m$ 进过滤，因为自由分解首项生成元均在零次。应用 a) 到这些分次模，所有正次项消失，得到 $H_{M\otimes_A N,\mathfrak m}=H_{M,\mathfrak m}H_{N,\mathfrak m}/H_{A,\mathfrak m}$。

---
