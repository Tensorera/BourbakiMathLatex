## 题面

¶ 设 K 是一个极大有序域，E 是 K 上一个 n 维向量空间，Φ 是 E 上一个非退化对称双线性型，其符号差 (s, t) 不同于 (n, 0) 与 (0, n)。设 (ei) 是 Φ 的一个正交基，使得对 1 ≤ i ≤ s 有 Φ(ei, ei) = 1，对 s + 1 ≤ i ≤ n 有 Φ(ei, ei) = -1。对每个正交变换 u ∈ U(Φ)，设

$$
U = \left( \begin{array}{c c} M & N \\ P & Q \end{array} \right)
$$

$u$ 关于 $(e_{i})$ 的矩阵，把它写成矩阵的方块阵列的形式，对应于把 $[1, n]$ 分为 $[1, s]$ 与 $[s + 1, n]$ 的分划。

a) 证明下列关系式

$$
\begin{array}{r l} ^ {t} M. M - ^ {t} P. P & = I _ {s} \\ ^ {t} Q. Q - ^ {t} N. N & = I _ {t} \\ ^ {t} M. N - ^ {t} P. Q & = 0. \end{array}
$$

b) 设 R 是 K 上一个 t 行 s 列矩阵，使得 $I_{s} - ^{t}R \cdot R$ 是一个正非退化埃尔米特型（在 $K^{s}$ 上）的矩阵。证明 det $(M + \lambda NR)$ 在 K 中对 $-1 \leqslant \lambda \leqslant 1$ 不变号（利用 a)，证明 $^{t}(M + \lambda NR)(M + \lambda NR)$ 是一个正非退化对称型的矩阵）。

c) 置 $\sigma(u) = \sigma(U) = \operatorname{sgn}(\det M)$；证明对任意两个元素 $u$、$\nu$（属于正交群 $\mathbf{U}(\Phi)$），有 $\sigma(u\nu) = \sigma(u)\sigma(\nu)$（利用 $a$ 与 $b$）。由此推出特殊正交群 $\mathbf{SU}(\Phi)$ 的换位子群不同于 $\mathbf{SU}(\Phi)$（参见 § 10 习题 9）。

## 解答

**a)** 将正交等式 $U^t\operatorname{diag}(I_s,-I_t)U=\operatorname{diag}(I_s,-I_t)$ 按块相乘，其左上、右下及左上到右下的交叉块正给出题中三式。

**b)** 对任意 $x\ne0$，向量 $(x,\lambda Rx)$ 在原不定型下有严格正的自配对，因为
$$
x^t(I_s-\lambda^2R^tR)x=x^t(I_s-R^tR)x+(1-\lambda^2)\|Rx\|^2>0.
$$
经 $U$ 后第一块为 $(M+\lambda NR)x$。若它为零，则配对非正，矛盾。因此该矩阵在整个区间可逆，且其 Gram 矩阵正定。其行列式是 $\lambda$ 的无零多项式，实闭域上的多项式介值性质说明符号在此区间恒定。

**c)** 对另一矩阵 $U'$，令其左列块为 $M',P'$。由 a) 知 $M'$ 可逆，令 $R=P'(M')^{-1}$，则 $I_s-R^tR=(M')^{-t}(M')^{-1}$ 正定。乘积的左上块是 $(M+NR)M'$，由 b) 知 $\det(M+NR)$ 与 $\det M$ 同号。因此 $\sigma(uv)=\sigma(u)\sigma(v)$。在 $s,t$ 均正时，取在第一正坐标和第一负坐标上取负、其余位置恒等的对角变换。它的总行列式为 $1$，但 $\sigma=-1$。故 $\sigma$ 在特殊正交群上给出非平凡交换商，从而其换位子群为真子群。

---
