## 题面

**第 16 题**

设 A 为 Noether 局部环。对每个有限生成 A-模 M，用 $t_{\mathrm{A}}(\mathrm{M})$ 或简称 $t(\mathrm{M})$ 表示 $\kappa_{A}$ -向量空间 $\operatorname{Ext}_{\mathrm{A}}^{p}(\kappa_{\mathrm{A}},\mathrm{M})$ 的维数，其中 $p=\operatorname{prof}(\mathrm{M})$ 。

**a)** 设 $(x_{1},\ldots,x_{r})$ 为 $m_{A}$ 中对 M 完全割的元素组成的一个序列，它生成一个理想 J。我们有 $t(\mathrm{M})=t(\mathrm{M}/\mathrm{JM})$ 。

**b)** 设 $\rho : A \to B$ 为 Noether 局部环之间的一个局部同态；设 M 为一个有限生成 A-模，并设 N 为一个在 A 上平坦的有限生成 B-模。证明公式 $t_{B}(M \otimes_{A} N) = t_{A}(M)t_{B}(\kappa_{A} \otimes_{A} N)$ （利用 $a$ 化为 $\mathrm{prof}_{\mathrm{B}}(M \otimes_{A} N) = \mathrm{prof}_{\mathrm{A}}(M) = \mathrm{prof}_{\mathrm{B}}(\kappa_{\mathrm{A}} \otimes_{\mathrm{A}} N) = 0$ 的情形）。

## 解答

**a)** 对一个正则元 $x\in\mathfrak m_A$，设 $p=\operatorname{prof}M>0$。由 $0\to M\xrightarrow{x}M\to M/xM\to0$，以及 $x$ 在 $\operatorname{Ext}_A^i(k_A,M)$ 上作用为零，得
$\operatorname{Ext}_A^{p-1}(k_A,M/xM)\simeq\operatorname{Ext}_A^p(k_A,M)$。
逐次应用即得。

**b)** 先取 $M$ 的极大正则序列；$N$ 平坦，故张量后也正则，a) 使双方的类型都可在模掉此序列后计算。于是可设 $M$ 深度零。再在纤维 $N\otimes_A k_A$ 中取极大正则序列并提升到 $B$。对每个提升元，局部平坦性判据给它在 $N$ 上正则且所取商仍在 $A$ 上平坦；同一判据也给它在 $M\otimes_A N$ 上正则，可由 $N/xN$ 平坦后对正合列张量得到。再用 a) 化到纤维也深度零。

现在 $0:_{M\otimes N}\mathfrak m_A=(0:_M\mathfrak m_A)\otimes_A N$，因为可用有限多个极大理想生成元求共同核，平坦换基保持核。右端为 $t_A(M)$ 份纤维 $N\otimes k_A$。再求 $\mathfrak m_B$ 的零化空间，其维数即 $t_A(M)t_B(N\otimes k_A)$，且非零，因此总张量深度零，等式成立。类型只需定义于所涉及的非零模。

---
