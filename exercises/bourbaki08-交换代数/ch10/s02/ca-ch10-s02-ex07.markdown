## 题面

**第 7 题** ¶

设 A 为 Noether 局部环，M 为有限生成 A-模。我们称序列 $(x_1, \ldots, x_n)$ 对 M 是弱正则的，如果对 $i = 1, \ldots, n$ ，以 $x_{i+1}$ 为比的乘法映射（在 $\mathrm{M}/(x_1\mathrm{M} + \ldots + x_i\mathrm{M})$ 中的）的核被 $\mathfrak{m}_A$ 零化。

**a)** 若 $n \leqslant \dim(M)$，证明对 M 弱正则的序列 $(x_{1}, \ldots, x_{n})$ 对 M 是割的（对 n 用归纳法推理）。给出一个弱正则但不割的序列的例子（可取 $\mathrm{A} = M = k[X]/(X^{2})$ （其中 k 是一个域）。

**b)** 我们称 M 为 Buchsbaum 模，如果对 M 割的每个序列都对 M 弱正则。Macaulay 模是 Buchsbaum 模；若 M 是 Buchsbaum 模，则 $A_{\mathfrak{p}}$ -模 $M_{\mathfrak{p}}$ （对每个素理想 $p \neq \mathfrak{m}_{\mathrm{A}}$）是 Macaulay 的。 c) 设 M 为 Buchsbaum 模，$(x_{1}, \ldots, x_{n})$ 为对 M 割的一个序列；证明 $\mathrm{M}/(x_{1}\mathrm{M} + \ldots + x_{n}\mathrm{M})$ 是一个 Buchsbaum 模。

$d$ ) 为使 M 是 Buchsbaum 模，必要且充分的是：对 M 的每个极大割序列 $(x_{1},\ldots ,x_{n})$ ，在 $\mathrm{M}_n = \mathrm{M} / (x_1\mathrm{M} + \dots +x_{n - 1}\mathrm{M})$ 中有等式 $\mathrm{Ker}(x_n)_{\mathrm{M}_n} = \mathrm{Ker}(x_n^2)_{\mathrm{M}_n}$ （先处理 $n = 1$ 的情形，注意此时 $\mathrm{Ker}(x_1)_{\mathrm{M}}$ 具有有限长度，并对这个长度用归纳法推理。在一般情形，把每个割序列 $(x_{1},\ldots ,x_{i})$ 补全为极大割序列 $(x_{1},\ldots ,x_{n})$ ，并考虑序列 $(x_{1},\ldots ,x_{i - 1},x_{i + 1}^{k},\ldots ,x_{n}^{k},x_{i})$ （对 $k\geqslant 1$ ）。）

## 解答

---
