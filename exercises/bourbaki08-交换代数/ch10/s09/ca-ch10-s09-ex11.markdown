## 题面

**第 11 题** ¶

设 A 为 Noether 环。

**a)** 假设 $\Lambda$ 是局部的。设 P, Q 为有界平坦 A-复形。假设 $\mathrm{H}(\mathrm{P}\otimes_{\mathrm{A}}\mathrm{Q})$ 在次数 $\neq 0$ 处为零，在次数 0 处是秩 1 的自由模。证明存在一个整数 $p\in \mathbf{Z}$ 以及拟同构 $\mathrm{A}\to \mathrm{P}(p)$ 与 $\mathrm{A}\to \mathrm{Q}(-p)$。

（利用 A, X 第~66 页的引理 1 与第~62 页的命题 1，化为 P 与 Q 在右边为零的情形；利用该处的命题 1 与 II, § 5, 第 4 节的定理 3，然后构造复形 P' 与 Q' 使 P = A ⊕ P' 且 Q = A ⊕ Q'，并证明有 H(P') = H(Q') = 0。）

**b)** 设 I, J 为对偶化 A-复形（习题 10）。若 A 是局部的，证明存在一个整数 n 以及一个从 J 到 I(n) 上的拟同构（设 P = Homgr $_A$ (I, J)，Q = Homgr $_A$ (J, I)；利用第 7 节的态射 $\nu$ 以及相对于对偶化复形 1 的拟同构 $\alpha_{J}$ : J → Homgr $_A$ (Q, I)，构造一个同态 P ⊗ $_A$ Q → A，并应用 a)）。

**c)** 在一般情形，证明存在一个整数 n、一个秩 1 的投射 A-模 L，以及一个从 J 到 $I \otimes_{A} L(n)$ 上的同态（设 $L = H(\text{Homgr}_{A}(I, J))$，并应用 b)）。

## 解答

**a)** 在导出范畴中 $P\otimes_A^{\mathbf L}Q\simeq A$。因此张量 $P$、$Q$ 是互逆等价，并且二者都保持直和。由 $A$ 紧，$P$ 与 $Q$ 也紧，故都是完美复形（[紧对象的完美性](https://stacks.math.columbia.edu/tag/07LQ)）。在局部环上可以用有限自由复形表示它们，并不断消去微分含单位元给出的可缩直和项，直至微分系数均在极大理想内。将两复形模 $\mathfrak m$，微分为零，而其张量的同调仅为零次的一维空间。因此两者都只在各自一个次数非零，且秩均为一，两个次数相反。这在导出范畴中给所求同构。直接在相应次数选取代表同调生成元的循环，即可得到由 $A$ 到两个移位复形的拟同构。

**b)** 写 $P=\operatorname{RHom}_A(I,J)$、$Q=\operatorname{RHom}_A(J,I)$，由题给有界内射代表计算。Noether 环上两内射模的 Hom 为平坦模（§8 习题 6），故 $P,Q$ 可由有界平坦复形表示。又它们的同调有限，故可取有限投射分解，并用有限平坦振幅在充分左侧截断为有界有限投射复形，所以二者完美。记 $Q^\vee=\operatorname{RHom}_A(Q,A)$。$I$ 对 $J$ 的双对偶给
$$
J\simeq \operatorname{RHom}_A(Q,I)\simeq Q^\vee\otimes_A^{\mathbf L}I.
$$
完美复形的张量换位与 $I$ 的规范同构 $\operatorname{RHom}_A(I,I)\simeq A$ 给出 $P\simeq Q^\vee$，且
$$
A\simeq\operatorname{RHom}_A(J,J)
\simeq Q\otimes_A^{\mathbf L}Q^\vee\otimes_A^{\mathbf L}\operatorname{RHom}_A(I,I)
\simeq Q\otimes_A^{\mathbf L}P .
$$
所以 a) 说明 $P$ 是 $A$ 的某个移位，进而 $J\simeq I(n)$。以有界内射复形为靶，导出同构可取为实际的链映射，所得 $J\to I(n)$ 是拟同构。

**c)** 单一整数 $n$ 在 $\operatorname{Spec}(A)$ 连通时成立。一般情形需要局部常值移位。例如 $A=k\times k$、$I=A$，而 $J$ 在两个分量分别为 $k$、$k[1]$，两者都对偶化，但任何单一移位均不能匹配两个分量。

准确的一般形式如下。仍令 $P=\operatorname{RHom}_A(I,J)$；上面证明它完美且可逆，在各局部环上是若干移位之一。每个 $H^i(P)$ 有限表示，局部秩为 $0$ 或 $1$，故为有限投射模。仅有限多个次数出现，秩为 $1$ 的支撑形成开闭分解。为各个同调选取从投射模到循环模的提升，得 $P\simeq\bigoplus_i H^i(P)[-i]$。由 b) 中已得到的 $J\simeq P\otimes_A^{\mathbf L}I$，即在这些开闭分量上分别张量秩一投射模并逐分量移位。若谱连通，只剩一项，故有题称 $L$ 和 $n$。

---
