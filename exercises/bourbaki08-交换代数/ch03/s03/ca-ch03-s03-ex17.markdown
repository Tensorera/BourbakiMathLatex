## 题面

**第 17 题** ¶

(a) 设 K 为交换域，A = K[[X₁, …, Xₙ]] 为系数在 K 中的 n 个不定元的形式幂级数环，V 为 K 上的向量空间。用第 2 节，第 6 节，例 1 的记号，令 V[[X₁, …, Xₙ]] 表示向量空间 Vⁿ，并赋予如下定义的 A-模结构：

$$
\left(\sum_ {\alpha} c _ {\alpha} \mathbf {X} ^ {\alpha}\right) (v _ {\alpha}) = (w _ {\alpha}),
$$

其中 $w_{\alpha} = \sum_{\beta + \gamma = \alpha} c_{\beta} v_{\gamma}$。证明若 V 有一个以 I 为指标集的基，则 A-模 $V[[X_1, \ldots, X_n]]$ 在 I 有限时同构于 $A^I$，在 I 无限时同构于习题 16 中定义的 A-模 $A_1$。推出 $V[[X_1, \ldots, X_n]]$ 是平坦 A-模，并且当 V 不约化为 0 时是忠实平坦的。

**(b)** 设 L 是 K 的扩域。由 (a) 推出形式幂级数环 $L[[X_{1},\ldots,X_{n}]]$ 是环 $K[[X_{1},\ldots,X_{n}]]$ 上的忠实平坦模。若 L 在 K 上秩有限，则 $L[[X_{1},\ldots,X_{n}]]$ 同构于 $L\otimes_{K}K[[X_{1},\ldots,X_{n}]]$。

**(c)** 若 $\mathbf{L}$ 是 $\mathbf{K}$ 的代数扩张，证明形式幂级数环 $\mathbf{L}[[\mathbf{X}_1, \ldots, \mathbf{X}_n]]$ 是环

$$
\mathbf {L} \otimes_ {\mathbf {K}} \mathbf {K} [ [ \mathbf {X} _ {1}, \dots , \mathbf {X} _ {n} ] ]
$$

（将 L 看作其在 K 上有限秩子扩张的直接极限，并使用第一章，第 2 节，第 7 节，命题 9）。推出环

$$
\mathbf {B} = \mathbf {L} \otimes_ {\mathbf {K}} \mathbf {K} [ [ \mathbf {X} _ {1}, \dots , \mathbf {X} _ {n} ] ]
$$

是一个 Noether 局部环，其完备化被识别为 $\mathbf{L}[[\mathbf{X}_1,\ldots ,\mathbf{X}_n]]$。要使 $\hat{\mathbf{B}} = \mathbf{B}$，充要条件是 $n = 0$ 或 $[\mathbf{L}:\mathbf{K}] < +\infty$。

## 解答

**(a)** 用给定的 $K$ 基逐系数展开 $V$ 值级数。对每个总次数界 $d$，低于 $d$ 的单项式有限，且每个 $V$ 系数只用有限个基元。故所得 $A$ 系数族只有有限个坐标在 $\mathfrak m^d$ 外，其中 $\mathfrak m=(X_1,\ldots,X_n)$。反过来，这个趋零条件保证每个单项式的系数只用有限个基元。两种操作互逆并与卷积乘法相容。有限基时已是普通有限积；无限基时为第 16 题的 $A_I$。这里 $\mathfrak m$ 为 Jacobson 根，故第 16 题 (c) 的忠实平坦结论适用。零空间给零模亦平坦，非零时忠实。

**(b)** 取 $V=L$ 得忠实平坦；有限基时每个系数展开仅用固定有限个基元，故自然的 $L\otimes_K A\to L[[X_1,\ldots,X_n]]$ 是代数同构。

**(c)** 题面应读为大级数环对所列 $B$ 忠实平坦。把代数扩张 $L$ 写成有限子扩张 $L_i$ 的过滤并，由 (b) 得
$$
B=\bigcup_i L_i[[X_1,\ldots,X_n]]\subseteq D=L[[X_1,\ldots,X_n]].
$$
$D$ 在每个小级数环上平坦，故也在并上平坦：任何有限系数的关系已在某个小环上可用平坦方程判据分解。$B$ 局部，因为常数项非零的元素可在包含它的同巢小级数环中求逆；极大理想由各 $X_i$ 生成，扩张到 $D$ 仍为真理想。因此 $D$ 忠实平坦，而 $D$ Noether，理想扩张再收缩保留原理想，故 $B$ Noether。每个相应有限阶截断中，两环相同，因为有限个系数在某个共同有限子扩张，故 $\hat B=D$。若 $n=0$ 或 $L/K$ 有限，显然 $B=D$。若 $n\ge1$ 且 $[L:K]=\infty$，用无限线性无关的 $a_j\in L$ 构造 $\sum_j a_jX_1^j$；其系数不会全在某一个有限子扩张，故不属于 $B$。

---
