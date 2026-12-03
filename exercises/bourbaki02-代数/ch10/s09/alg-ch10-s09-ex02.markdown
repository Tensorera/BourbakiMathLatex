## 题面

设 A 为一个环， $u: \mathbf{L} \to \mathbf{M}$ 是 A-模的一个同态。

a) 我们用 $\varepsilon$ 表示 $\mathbf{Z}^2$ 上的由 $\varepsilon(\alpha, \beta) = \alpha_2 \beta_2$ （$\alpha, \beta \in \mathbf{Z}^2$ ， $\alpha = (\alpha_1, \alpha_2)$ ， $\beta = (\beta_1, \beta_2)$ ）所定义的交换因子。证明存在唯一的 (A, $\varepsilon$ )-导子（III，第 118 页） $d$ ，它是双分次代数 $\mathbf{S}(M) \otimes_A \symbf{\Lambda}(L)$ 的次数为 $(1, -1)$ 的导子，使得有 $d(1 \otimes x) = u(x) \otimes 1$ （$x \in L$ ）。证明 $d \circ d = 0$ ，从而 $\mathbf{S}(M) \otimes_A \symbf{\Lambda}(L)$ ——配备由 $\symbf{\Lambda}(L)$ 的分次诱导的分次以及微分 $d$ ——定义了一个复形 $\mathbf{K}(u)$ 。

b) 如果 M = L 且 u = $ld_{L}$ ，证明 $\mathbf{K}(u)$ 等于在第 151 页第 3 号中定义的复形。

c) 设 $\mathbf{B} = \mathbf{S}_{\mathbf{A}}(\mathbf{M})$ ，并设 $\overline{u}: \mathbf{B} \otimes_{\mathbf{A}} \mathbf{L} \to \mathbf{B}$ 是由 $u$ 导出的 B-同态。证明 $\mathbf{K}(u)$ 典范地等同于复形 $\mathbf{K}^{\mathbf{B}}(\overline{u})$ 。

d) 设 $u': L' \to M'$ 是第二个 A-同态。证明复形 $K(u \oplus u')$ 与 $K(u) \otimes_{A} K(u')$ 是同构的。

e) 设 $f: \mathbf{L} \to \mathbf{L}'$ 和 $g: \mathbf{M} \to \mathbf{M}'$ 是两个 A-同态，使得 $g \circ u = u' \circ f$ 。证明同态 $\mathbf{S}(g) \otimes \symbf{\Lambda}(f)$ 是一个从 $\mathbf{K}(u)$ 到 $\mathbf{K}(u')$ 的复形态射。特别地，若 $v: \mathbf{M} \to \mathbf{P}$ 是一个 A-同态，使得 $v \circ u = 0$ ，我们得到一个复形态射 $h: \mathbf{K}(u) \to \mathbf{S}_{\mathbf{A}}(\mathbf{P})$ 。

f) 我们假设序列 $0 \rightarrow L \xrightarrow{u} M \xrightarrow{v} P \rightarrow 0$ 是平坦 A-模的一个正合列。证明 h 是同构（化归到 L、M、P 为有限生成自由模的情形，并利用 d)）。由此推出，对每个 $n \geqslant 1$ ，我们有正合列

$$
0 \rightarrow \Lambda^ {n} L \rightarrow M \otimes_ {A} \Lambda^ {n - 1} L \rightarrow \dots \rightarrow S ^ {n - 1} M \otimes_ {A} L \rightarrow S ^ {n} M \rightarrow S ^ {n} P \rightarrow 0.
$$

## 解答

**(a)** 记对称因子中的 $u(x)$ 仍为 $u(x)$。所求导子必在对称因子上为零（目标的外次数会是负数），在外积上必为
$$
d(b\otimes x_1\wedge\cdots\wedge x_q)
 =\sum_{i=1}^q(-1)^{i-1}bu(x_i)\otimes x_1\wedge\cdots\widehat{x_i}\cdots\wedge x_q .
$$
右边对外生成元交错，在有重复时对应的两项抵消，其余项因含重复因子而为零。因而公式良定义。把外积的因子分成两组即可核对带外次数符号的 Leibniz 公式。再次施 $d$ 时，每对被删指标以相反符号出现两次，故 $d^2=0$。生成元上的值亦给出唯一性。

**(b)** $u=1_L$ 时，上式正是第 3 小节的对称 Koszul 复形公式。

**(c)** 自然的标量扩张同构 $\Lambda_B^q(B\otimes_A L)\simeq B\otimes_A\Lambda_A^q L$ 把 $\bar u$ 的缩并公式变为 (a) 的公式，故逐次同构相容于微分。

**(d)** 对称代数把直和变为普通张量积，外代数把直和变为带符号张量积。依次把 $L$ 的因子排在 $L'$ 的前面，所得代数同构在生成元上保持 $d$，因而给出 $K(u\oplus u')\simeq K(u)\otimes_A K(u')$，其中总微分有通常的外次数符号。

**(e)** $\mathbf S(g)\otimes\Lambda(f)$ 在外生成元上与微分交换，恰因 $g u=u'f$；它在对称生成元上亦交换，故处处交换。取目标态射 $0\to P$、$f=0$、$g=v$，即得 $h$。

**(f)** 这里的“同构”是同调同构。例如 $L=M=A,\ u=1,\ P=0$ 时，链复形本身仍有非零的一次项。为证同调结论，由平坦性把 $P$ 写为有限秩自由模 $P_i$ 的滤过余极限。拉回给出分裂的正合列 $0\to L\to M_i\to P_i\to0$，其滤过余极限为原列。对分裂列，由 (d) 得 $K(L\to M_i)\simeq K(1_L)\otimes_A S(P_i)$。$L$ 也由有限秩自由模滤过得到；自由情形的 $K(1_L)$ 是多项式变量的 Koszul 分解，故一般平坦 $L$ 的 $K(1_L)\to A$ 也是同调同构。这里用到滤过余极限正合且与对称幂、外幂及张量积相容。由于 $S(P_i)$ 自由，分裂列的 $h$ 为同调同构，取极限即得原列的结论。最后 $d$ 保持总次数，取总次数 $n$ 的增广分量即是题末正合列。

---
