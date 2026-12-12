## 题面

**第 7 题** ¶

设 A 为 Noether 局部环，M 为有限生成 A-模。我们称序列 $(x_1, \ldots, x_n)$ 对 M 是弱正则的，如果对 $i = 1, \ldots, n$ ，以 $x_{i+1}$ 为比的乘法映射（在 $\mathrm{M}/(x_1\mathrm{M} + \ldots + x_i\mathrm{M})$ 中的）的核被 $\mathfrak{m}_A$ 零化。

**a)** 若 $n \leqslant \dim(M)$，证明对 M 弱正则的序列 $(x_{1}, \ldots, x_{n})$ 对 M 是割的（对 n 用归纳法推理）。给出一个弱正则但不割的序列的例子（可取 $\mathrm{A} = M = k[X]/(X^{2})$ （其中 k 是一个域）。

**b)** 我们称 M 为 Buchsbaum 模，如果对 M 割的每个序列都对 M 弱正则。Macaulay 模是 Buchsbaum 模；若 M 是 Buchsbaum 模，则 $A_{\mathfrak{p}}$ -模 $M_{\mathfrak{p}}$ （对每个素理想 $p \neq \mathfrak{m}_{\mathrm{A}}$）是 Macaulay 的。 c) 设 M 为 Buchsbaum 模，$(x_{1}, \ldots, x_{n})$ 为对 M 割的一个序列；证明 $\mathrm{M}/(x_{1}\mathrm{M} + \ldots + x_{n}\mathrm{M})$ 是一个 Buchsbaum 模。

$d$ ) 为使 M 是 Buchsbaum 模，必要且充分的是：对 M 的每个极大割序列 $(x_{1},\ldots ,x_{n})$ ，在 $\mathrm{M}_n = \mathrm{M} / (x_1\mathrm{M} + \dots +x_{n - 1}\mathrm{M})$ 中有等式 $\mathrm{Ker}(x_n)_{\mathrm{M}_n} = \mathrm{Ker}(x_n^2)_{\mathrm{M}_n}$ （先处理 $n = 1$ 的情形，注意此时 $\mathrm{Ker}(x_1)_{\mathrm{M}}$ 具有有限长度，并对这个长度用归纳法推理。在一般情形，把每个割序列 $(x_{1},\ldots ,x_{i})$ 补全为极大割序列 $(x_{1},\ldots ,x_{n})$ ，并考虑序列 $(x_{1},\ldots ,x_{i - 1},x_{i + 1}^{k},\ldots ,x_{n}^{k},x_{i})$ （对 $k\geqslant 1$ ）。）

## 解答

采用章内的定义，弱正则要求 $\mathfrak m_A$ 中的各 $x_i$ 在模掉前 $i-1$ 项之后的乘法核被 $\mathfrak m_A$ 杀掉。题首下标 $x_{i+1}$ 应改为 $x_i$ 并相应改前项数。

**a)** 若当前维数 $d>0$，对任意支撑中的最高维极小素点 $\mathfrak p$，$\mathfrak p\ne\mathfrak m_A$，故弱正则的核局部化后为零。$\mathfrak p$ 为相伴点，说明该元素不能在 $\mathfrak p$ 内。因而模该元素后维数严格下降。主理想维数界使它正好下降一。逐次递推即可。维数条件确有用：$k[X]/(X^2)$ 作为自己的模时，单项 $X$ 的核 $(X)$ 被极大理想杀掉，但该非零模和该商维数都为零，没有割维。

**b)** Macaulay 模的一切部分参数序列正则，故弱正则。若 $M$ Buchsbaum，取 $\mathfrak p\ne\mathfrak m$ 在支撑中，令 $d_\mathfrak p=\dim M_\mathfrak p$。在已经选好的 $i<d_\mathfrak p$ 项后，当前模在 $\mathfrak p$ 的局部维数为 $d_\mathfrak p-i>0$，故 $\mathfrak p$ 不是其极小支撑点。任何全局极小支撑素点也不能包含 $\mathfrak p$，因为 $\mathfrak p$ 本身仍在当前支撑内。因此由素避可取下一项在 $\mathfrak p$ 内且避开全部全局极小支撑点。它也避开所有局部极小支撑点，故全局与局部维数均恰降一。这样选择 $d_\mathfrak p$ 项，得到全局割序列和局部极大割序列。全局弱正则的乘法核被 $\mathfrak m$ 杀掉，在 $\mathfrak p$ 局部化后为零，所以局部序列正则，给 Macaulay 性。

**c)** 在商中任取割序列并接在原序列后，按维数下降它仍是 $M$ 的割序列。其后半部的弱正则性即商上的弱正则性。

**d)** 若是 Buchsbaum，对末参数换成平方，$\ker(x_n^2)$ 被 $\mathfrak m$ 杀掉，所以它已经等于 $\ker x_n$。反之先处理维数一。有限长度子模 $H=H^0_\mathfrak m(M)$ 上参数 $t$ 幂零；$\ker t=\ker t^2$ 迫使 $\ker t^j=\ker t$ 对一切 $j$，故 $tH=0$。每个 $y\in\mathfrak m$ 可写成两个参数的差：固定参数 $t$，取大 $N$，对每个非极大极小支撑素点，$t^N+y$ 都避开它（若 $y$ 不在其中，用该整商的 Krull 交定理，若在其中则显然）。于是 $\mathfrak mH=0$。每个参数的核都在 $H$ 内，给维数一结论。一般情形，把部分割序列补成极大参数序列。对任意 $i$，令 $L=M/(x_1,\ldots,x_{i-1})M$。对每个 $k$，商 $L/(x_{i+1}^k,\ldots,x_n^k)L$ 为一维，且试验条件适用于其一切参数，故其各参数的乘法核被 $\mathfrak m$ 杀掉。特别地 $x_i$ 如此。将 $\ker(x_i:L\to L)$ 映进去，得其被 $\mathfrak m$ 乘后的像落在所有 $(x_{i+1}^k,\ldots,x_n^k)L$ 之交。该交由 Krull 交为零，所以每项弱正则。

---
