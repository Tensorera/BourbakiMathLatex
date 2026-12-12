## 题面

**第 16 题**

设 A 是 Prüfer 整环，K 是它的分式域，L 是 K 的一个（有限或非有限）代数扩张；证明 A 在 L 中的整闭包 A' 是 Prüfer 整环。（取 $x \in L$，设 $a_{0}X^{n} + a_{1}X^{n-1} + \cdots + a_{n}$ 是 A[X] 中以 x 为根的多项式；若我们写成

$$
a _ {0} \mathrm{X} ^ {n} + a _ {1} \mathrm{X} ^ {n - 1} + \dots + a _ {n} = (\mathrm{X} - x) (b _ {0} \mathrm{X} ^ {n - 1} + \dots + b _ {n - 1}),
$$

证明 $b_{i}$ 和 $b_{i}x$ 属于 $A'$，使用 §1，习题 12 (a)。若 $a = \sum_{i=0}^{n} A a_{i}$，$b = \sum_{j=0}^{n-1} B b_{j}$，证明理想 $b.B a^{-1}$ 是 $B + B x$ 的逆理想。）

## 解答

记 $B=A'$。每个 $x\in L$ 乘以适当的 $A$ 中非零元后在 $A$ 上整，故 $\operatorname{Frac} B=L$。若
$$
F(T)=(T-x)G(T),\qquad
F=\sum a_iT^{n-i}\in A[T],\qquad G=\sum b_jT^{n-1-j}\in L[T],
$$
则对任意 $L$ 上含 $A$ 的赋值环，Gauss 最小系数值满足
$$
v(F)=\min(0,v(x))+v(G)\ge0.
$$
故 $v(b_j)\ge0$ 且 $v(xb_j)\ge0$。对所有这些赋值环取交（整闭包的赋值刻画），得 $b_j,xb_j\in B$。这是第 1 节习题 12 (a) 所用的 Gauss 论证在本题的形式。

令 $\mathfrak a$ 为 $F$ 在 $A$ 上的系数理想、$\mathfrak b$ 为 $G$ 在 $B$ 上的系数理想。$\mathfrak a$ 可逆，故 $\mathfrak a B$ 可逆且除性。显然 $\mathfrak a B\subseteq \mathfrak b(B+Bx)$，因为 $a_i$ 是 $b_j$ 与 $xb_j$ 的差。反之，若主分式理想 $uB$ 包含 $\mathfrak a B$，则 $F/u$ 的系数均在 $B$；对
$F/u=(T-x)(G/u)$ 用上述赋值论证，得 $b_j/u,xb_j/u\in B$。于是 $\mathfrak b(B+Bx)$ 包含于所有这类 $uB$，即包含于 $\mathfrak a B$ 的除性包，而后者就是它自身。所以
$$
\mathfrak b(B+Bx)=\mathfrak a B.
$$
从而 $\mathfrak b\,(\mathfrak a^{-1}B)$ 是 $B+Bx$ 的逆。习题 12 $(\varepsilon)$ 对每个 $x$ 成立，故 $B$ 为 Prüfer 环。

---
