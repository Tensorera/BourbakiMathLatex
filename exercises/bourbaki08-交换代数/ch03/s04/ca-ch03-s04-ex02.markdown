## 题面

**第 2 题**

设 A 为局部环，m 为其极大理想，k = A/m 为其剩余域，$f: A \to k$ 为典范同态。令 $P \in A[X]$ 为次数为 n 的首一多项式。~记 $B = A[X]/P \cdot A[X]$，并以 x 表示 X 在 B 中的典范像。

**(a)** 设 $\mathbf{Q}, \mathbf{Q}'$ 是 $\mathbf{A}[\mathbf{X}]$ 中两个强互素的首一多项式，满足 $\mathbf{P} = \mathbf{QQ}'$。证明环 $\mathbf{B}$ 是理想 $\mathbf{B}. \mathbf{Q}(x)$ 和 $\mathbf{B}. \mathbf{Q}'(x)$ 的直和。

**(b)** 反之，设 $B = b \oplus b'$ 是 B 作为两个理想直和的分解。证明存在多项式 Q、$Q'$ 在 A[X] 中，满足 (a) 的假设，并且 $\mathfrak{b} = \mathrm{B}.Q(x)$、$\mathfrak{b}' = \mathrm{B}.Q'(x)$。（先证明 b/mb 和 $b'/mb'$ 由首一多项式 $Q_{0} \in \bar{f}^{-1}(\mathfrak{b})$、$Q'_{0} \in \bar{f}^{-1}(\mathfrak{b}')$ 在 B/mB 中的像生成，并满足

$$
\bar {f} (\mathrm{P}) = \bar {f} (\mathrm{Q} _ {0}) \bar {f} (\mathrm{Q} _ {0} ^ {\prime}).
$$

令 $r = \deg(Q_0)$、$s = \deg(Q_0')$。证明 b 是以 $Q_0(x)$、$xQ_0(x)$、$\ldots$、$x^{s-1}Q_0(x)$ 为基的自由 A-模（使用第二章，第 3 节，第 2 节，命题 5）；于是可写成 $x^sQ_0(x) = a_0Q_0(x) + a_1xQ_0(x) + \cdots + a_{s-1}x^{s-1}Q_0(x)$，其中 $a_i \in A$（$0 \leqslant i \leqslant s-1$）；证明若写成

$$
\mathrm{Q} ^ {\prime} (\mathrm{X}) = \mathrm{X} ^ {s} - (a _ {0} + a _ {1} \mathrm{X} + \dots + a _ {s - 1} \mathrm{X} ^ {s - 1}),
$$

则 $\bar{f}(\mathbf{P}) = \bar{f}(\mathbf{Q}_0)\bar{f}(\mathbf{Q}')$，且 $\mathbf{Q}'\in \bar{f}^{-1}(\mathfrak{b}')$。同样从 $\mathbf{Q}$ 和 $\mathbf{Q}'$ 出发定义 $\mathbf{Q}_0$，并使用第 1 节命题 2，证明 $\mathbf{Q}$ 和 $\mathbf{Q}'$ 解决此问题。）

## 解答

**(a)** 强互素即 $(Q)+(Q')=A[X]$。于是 $(Q)\cap(Q')=(QQ')=(P)$，且在商 $B$ 中两理想之和为全体，交为零，得到直和。

**(b)** 两个直因子都是有限生成投射 $A$ 模，在局部环上自由。设 $Q'$ 是在 $\mathfrak b$ 上乘 $x$ 的特征多项式，$Q$ 是在 $\mathfrak b'$ 上的特征多项式。乘 $x$ 在 $B$ 的基 $1,x,\ldots,x^{n-1}$ 上为 $P$ 的伴随矩阵，故按直和分块有 $P=QQ'$。模 $\mathfrak m$ 后，$k[X]/(\bar P)$ 的直和分解由互素首一因子给出（在 $k[X]$ 中取两个理想的原像并用中国剩余定理）。该分解的两个因子分别为相应首一多项式的循环商，所以此时的特征多项式 $\bar Q,\bar Q'$ 正是那两个互素因子。它们的 Sylvester 矩阵模 $\mathfrak m$ 可逆，故在 $A$ 上行列式为单位，从而给出 $Q,Q'$ 的 Bézout 等式，说明强互素。

由 Cayley–Hamilton，$Q(x)$ 零化 $\mathfrak b'$，$Q'(x)$ 零化 $\mathfrak b$。在环的直积分解里，零化对方因子等价于属于自己的因子（乘对方的单位即可），所以 $BQ(x)\subseteq\mathfrak b$、$BQ'(x)\subseteq\mathfrak b'$。Bézout 等式令两边生成的理想之和为 $B$，故这两包含分别为等号。零因子的特征多项式约定为 $1$，涵盖平凡分解。

---
