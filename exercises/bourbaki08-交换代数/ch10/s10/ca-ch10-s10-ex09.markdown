## 题面

**第 9 题**

设 A 为 Noether 局部环，d 为其维数，$\mathbf{x} = (x_{1}, \ldots, x_{d})$ 为 $m_{A}$ 中元素的一个极大割序列。

**a)** 证明存在整数 $m_0$，使得当 $m \geqslant m_0$ 且 $n \geqslant 0$ 时，有 $(x_1^m \ldots x_d^m)^n \not\in (x_1^{m(n+1)}, \ldots, x_d^{m(n+1)})$（利用习题 4 与 7, b)）。

**b)** 假设 $\Lambda$ 包含一个特征为 $p$ 的域。证明有 $(x_{1} \ldots x_{d})^{n} \notin (x_{1}^{n+1}, \ldots, x_{d}^{n+1})$ 对每个 $n \geqslant 0$ 成立，即 A 满足条件 (CM)（§ 2 习题 3；考察自同态 $x \mapsto x^p$）。因此，每个包含域的 Noether 局部环都满足条件 (CM) $^{1}$。

**c)** 再假设 A 是正则的；设 $\rho: A \to B$ 为一个单的环同态，使 B 成为有限生成的 A-模。证明 A-模 $\rho(A)$ 是 B 的直因子（参见 § 2, 习题 3）；化为 B 是整环从而是局部的情形，并应用 § 4 习题 8）。

**原书注 1** 当时尚不清楚是否每个 Noether 局部环都满足条件 (CM)。

## 解答

**a)** 由习题 4 和 8(c)，$\varinjlim_m A/(x_1^m,\ldots,x_d^m)$ 非零。某阶段 $m_0$ 映向该极限的映射非零，且阶段模循环，所以 $1$ 的像非零。对任意 $m\ge m_0$，该映射经阶段 $m$ 因子分解，故阶段 $m$ 的 $1$ 之像也非零。把它送到阶段 $m(n+1)$，即得所述单项式的类非零。

**b)** 若反而 $(x_1\cdots x_d)^n\in(x_1^{n+1},\ldots,x_d^{n+1})$，在特征 $p$ 对关系施行 $p^e$ 次幂，得到 a) 在 $m=p^e$ 时所排除的关系。因此等特征正特征时成立。

若 $A$ 含特征零的域，先完备化，再商去一个使维数仍为 $d$ 的极小素理想，两步保持参数系与任何假设的单项式关系。所得完备局部整环有系数域 $k$，且有限于 $R=k[[x_1,\ldots,x_d]]$（由完备性提取有限个模参数理想的基的提升），此映射因两侧等维而单射。有限分式域扩张的迹在 $R$ 上取值，因为被迹元素整于正规环 $R$。将迹除以非零的域扩张次数即为 $R$-线性回缩。故单项式关系会下降到 $R$，在那里比较系数即知不可能。这样覆盖所有含域情形。原书脚注所问的混合特征情形现也成立，可由一般直因子定理推出。[André 的直因子定理论文](https://pmihes.centre-mersenne.org/articles/10.1007/s10240-017-0097-9/)

**c)** 特征零时，令 $K=\operatorname{Frac}(A)$，从非零有限 $K$-代数 $K\otimes_A B$ 取一个域商 $L$。由 $B\to L$ 与除以 $[L:K]$ 的分式域迹复合得到回缩，取值在 $A$ 的理由同 b)。

特征 $p$ 时，取 $A$-线性映射 $\varphi:B\to A$，使 $c=\varphi(1)\ne0$。先在有限维 $K$-向量空间 $K\otimes_A B$ 中选对 $1$ 取值 $1$ 的线性泛函，再用 $B$ 的有限生成性清分母即可。对任意理想 $J$ 与 $a\in JB\cap A$，升到 $q=p^e$ 次幂再施 $\varphi$，得 $ca^q\in J^{[q]}$，其中 $J^{[q]}$ 由所有 $q$ 次幂生成。正则性使 Frobenius 平坦，因此将求核映射 $A\xrightarrow{a}A/J$ 作 Frobenius 换基得 $(J^{[q]}:a^q)=(J:a)^{[q]}$。若 $a\notin J$，这会使 $c\in\mathfrak m^q$ 对每个 $q$ 成立，违背 Krull 交定理。所以 $JB\cap A=J$。[Kunz 定理](https://stacks.math.columbia.edu/tag/0EC0)

有限模回缩可在完备化后构造：$\operatorname{Hom}_A(B,A)\to A$ 取在 $1$ 的值，其满射性在忠实平坦换基下可检验。于是可取 $A$ 完备。对正则坐标系的各幂参数理想用刚证的交等式，按习题 8(c) 取极限，得 $H_A^d(A)\hookrightarrow H_A^d(B)$。记 $E=H_A^d(A)$；习题 1(c) 给 $H_A^d(B)=E\otimes_A B$，而习题 2 或局部对偶给 $E$ 是 Matlis 模。对该单射用 $\operatorname{Hom}_A(-,E)$，再用 $\operatorname{End}_A(E)=A$（完备性），得到满射 $\operatorname{Hom}_A(B,A)\to A$，恰是取在 $1$ 的值。原证明提示中的「整环所以局部」不必使用；一般的有限整环扩张可以只有半局部性。

---
