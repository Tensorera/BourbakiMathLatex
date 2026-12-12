## 题面

**第 13 题** ¶

设 $p$ 为素数，$q$ 为 $p$ 的一个幂。设 A 为特征 $p$ 的约化 Noether 局部环。用 $\mathrm{A}^q$ 表示由诸元素 $a^q$（$a \in \mathrm{A}$）组成的 A 的子环。证明：为使 A 正则，必须且只需 $\mathrm{A}^q$-模 A 是平坦的。

（化为 A 为完备的情形，于是 A 是形式幂级数代数 $B = \kappa_{A}[[X_{1}, \ldots, X_{n}]]$ 对某个理想 b 的商，该理想可假设含于 $m_{B}^{2}$。若 A 正则，则 b = 0。若 A 在 $A^{q}$ 上平坦，设 $x_{i}$ 为 $X_{i}$ 在 A 中的像；证明族 $(x_{1}^{q}, \ldots, x_{n}^{q})$ 是 A-无关的（习题 12），由此推出等式 $\lg_{\mathrm{A}}(\mathrm{A}/(x_{1}^{q}, \ldots, x_{n}^{q})) = q^{n}$。证明这蕴含 $b \subset (X_{1}^{q}, \ldots, X_{n}^{q})$；类似地证明对每个 s 有 $b \subset (X_{1}^{q^{s}}, \ldots, X_{n}^{q^{s}})$，从而最终 b = 0。）

## 解答

需有 $q=p^e$、$e\ge1$。若允许 $q=1$，任一非正则约化局部环（例如 $k[[X,Y]]/(XY)$）也满足所写的平坦性。由于约化，$a\mapsto a^q$ 单射，题述平坦性等同于此 Frobenius 幂作为环映射平坦。

若 $A$ 正则，则 $\widehat A=k[[X_1,\ldots,X_n]]$，其 $q$ 次幂子环是 $k^q[[X_1^q,\ldots,X_n^q]]$。按各变量指数模 $q$ 分块，$\widehat A$ 是 $k[[X_1^q,\ldots,X_n^q]]$ 上有限自由。后者在 $k^q[[X_1^q,\ldots,X_n^q]]$ 上平坦：它是平坦系数扩张模 $k\otimes_{k^q}k^q[[X_1^q,\ldots,X_n^q]]$ 的变量进完备化，Noether 环上这种平坦模的完备化仍平坦。故 $\widehat A$ 的 Frobenius 幂平坦。把 $A\to\widehat A$ 与该映射复合，再由目标完备化忠实平坦下降，得 $A$ 的 Frobenius 幂平坦。

反之设平坦。各迭代的 Frobenius 幂均平坦。取 $\mathfrak m$ 的极小生成族 $\mathbf x$，它是 $A$-无关族。对 Frobenius 幂作平坦换基，保存理想与其平方的商，故 $\mathbf x^{q^s}$ 仍无关。由习题 12 的因子分拆及长度公式，一次降低一个指数即可得到
$$
\ell_A(A/(x_1^{q^s},\ldots,x_n^{q^s}))=(q^s)^n.
$$
具体地，对指数 $r>1$ 把 $x_i^r$ 拆作 $x_i\cdot x_i^{r-1}$，两个新族仍独立；重复并用 $\ell(A/(\mathbf x))=1$。在完备化中取 Cohen 表示 $\widehat A=k[[X_1,\ldots,X_n]]/\mathfrak b$，其中 $X_i$ 映到 $x_i$。模 $(X_i^{q^s})$ 的幂级数商本身长度就是 $(q^s)^n$，而其到对应 $\widehat A$ 商的满射也有该长度，故为同构。这给 $\mathfrak b\subset(X_i^{q^s})$ 对所有 $s$。各理想之交为零，故 $\mathfrak b=0$，$\widehat A$ 正则，从而 $A$ 正则。

---
