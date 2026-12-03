## 题面

**第 57 题**

在以下各习题中，p 是一个固定的素数，且 Witt 向量环都是相对于这个素数而言的。

设 $m$, $n$ 是两个 $\geqslant 1$ 的整数。对每个特征为 $p$ 的环 A，用 $_{m}\mathrm{W}_{n}(\mathrm{A})$ 表示 $\mathrm{F}^{m}$（$\mathrm{W}_{n}(\mathrm{A})$ 的自同态）的核。

**a)** 当 $m \geqslant 2$ 且 $n \geqslant 1$ 时，下图是交换的

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part001_6a9997c3.jpg)

其中映射 V，F 分别由位移同态与 Frobenius 同态诱导，I 是自然单射，R 是自然投影。

**b)** 对 $n \geqslant 1$ 以及 $a = [a_0, \ldots, a_{n-1}]$（属于 $W_n(A)$），用 $\tilde{a}$ 表示 $(a_0, \ldots, a_{n-1}, 0, \ldots)$，即 $W(A)$ 的元素。

设 $a \in_{m} W_{n}(A)$，$b \in_{n} W_{m}(A)$。令

$$
\langle \boldsymbol {a}, \boldsymbol {b} \rangle = \mathrm{E} (\omega_ {\mathrm{A}} (\tilde {\boldsymbol {a}}) \omega_ {\mathrm{A}} (\tilde {\boldsymbol {b}}), 1)
$$

（记号 E 参见第 57 页习题 43，记号 $\omega_{\mathbf{A}}$ 参见第 54 页习题 40。）证明映射 $(\boldsymbol{a}, \boldsymbol{b}) \mapsto \langle \boldsymbol{a}, \boldsymbol{b} \rangle$（从 ${}_{m}W_n(A) \times {}_{n}W_m(A)$ 到 $A^*$）是 $\mathbf{Z}$-双线性的。c) 采用 a) 中的记号，我们有

$$
\langle \boldsymbol {a}, \mathrm{V} \boldsymbol {b} \rangle = \langle \mathrm{F} \boldsymbol {a}, \boldsymbol {b} \rangle . \text { for } \quad \boldsymbol {a} \in_ {m} \mathrm{W} _ {n} (\mathrm{A}) \quad \text { and } \quad \boldsymbol {b} \in_ {n} \mathrm{W} _ {m - 1} (\mathrm{A})
$$

以及

$$
\langle \mathbf {R} \boldsymbol {a}, \boldsymbol {b} \rangle = \langle \boldsymbol {a}, \mathbf {I} \boldsymbol {b} \rangle \quad \text { for } \quad \boldsymbol {a} \in_ {m} \mathrm{W} _ {n} (\mathrm{A}) \quad \text { and } \quad \boldsymbol {b} \in_ {n - 1} \mathrm{W} _ {m} (\mathrm{A}).
$$

## 解答

---
