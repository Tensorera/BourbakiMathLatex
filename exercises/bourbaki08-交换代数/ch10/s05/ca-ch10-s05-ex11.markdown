## 题面

**第 11 题** ¶

在以下习题中，用 B* 表示 A-模 Hom $_{A}$(B, A)，并赋予其自然的 B-模结构。

保留上一习题的记号；假设环 A 与 B 都是局部的且完备的。

**a)** 证明 B 同构于形式幂级数代数 $S = A[[X_{1}, \ldots, X_{n}]]$ 对一个含于 $(X_{1}, \ldots, X_{n})$ 的理想 a 的商；可取 $n = \dim_{\kappa_{A}}(\mathfrak{n}/\mathfrak{n}^{2})$，其中 n 为 $m_{B}$ 在 $B/m_{A}B$ 中的像。

**b)** 证明下列条件等价：

**(i)** B 是有限平坦 A-代数且是完全交环；

**(ii)** 理想 a 由一个序列 $(\mathrm{P}_{1},\ldots,\mathrm{P}_{n})$ 生成，该序列对 $\kappa_{A}\otimes_{A}S$ 完全割。

（参见习题 5。）

**c)** 若这些条件满足，证明有 $\eta(B) = \gamma(B) = v(\varepsilon(\det(\frac{\partial P_i}{\partial X_j})))$（利用习题 9 与 10，$d$）。

**d)** 证明可以找到 a 中元素的一个序列 $(f_{1},\ldots,f_{n})$，它对 $\kappa_{A}\otimes_{A}S$ 完全割，使 A-代数 $\mathrm{B}^{\prime}=\mathrm{S}/(f_{1},\ldots,f_{n})$ 满足 $\gamma(\mathrm{B}^{\prime})=\gamma(\mathrm{B})$。

（由正合列 $\mathfrak{a}/\mathfrak{a}^{2}\to\Omega_{\mathrm{A}}(\mathrm{S})\otimes_{\mathrm{S}}\mathrm{B}\to\Omega_{\mathrm{A}}(\mathrm{B})\to0$（A, III, 第~137 页）导出 A-模的正合列 $\mathfrak{a}/\mathfrak{a}^{2}\otimes_{\mathrm{S}}\mathrm{A}\to\Omega_{\mathrm{A}}(\mathrm{S})\otimes_{\mathrm{S}}\mathrm{A}\to\mathrm{I}/\mathrm{I}^{2}\to0$；取元素 $f_{1},\ldots,f_{n}$（取自 $\mathfrak{a}$），使其在 $\Omega_{\mathrm{A}}(\mathrm{S})\otimes_{\mathrm{S}}\Lambda$ 中的像构成 $\mathfrak{a}/\mathfrak{a}^{2}\otimes_{\mathrm{S}}\mathrm{A}$ 的像在 A 上的一个基。）

**e)** 于是，利用习题 10, e)，我们有 $\gamma(B) \geqslant \eta(B)$，且等号成立当且仅当 B 是完全交环。

## 解答

**a)** $\varepsilon$ 使剩余域为 $\kappa_A$，且 $\mathfrak m_B=(\varpi)+I$。从 $I$ 提升纤维极大理想的一个极小生成系 $x_1,\ldots,x_n$，它们连同 $\varpi$ 生成 $\mathfrak m_B$。完备性使连续同态 $S=A[[X_1,\ldots,X_n]]\to B$ 满射：在各 Maximal-进分次上可由所给生成元提升，再逐层取极限。复合 $\varepsilon$ 是在 $\mathbf X=0$ 处代值，故核 $\mathfrak a$ 在 $(\mathbf X)$ 内。

**b)** $S$ 正则局部，维数 $n+1$。若 $B$ 有限平坦且完全交，维数一，所以 $\mathfrak a$ 由长 $n$ 的正则序列生成（习题 5）。$\varpi$ 在 $B$ 正则，故把它加在该序列末后，再置换到最前，知其余各元在 $\kappa_A\otimes S$ 上正则。反向若纤维序列完全割，则 $\varpi,P_1,\ldots,P_n$ 在 $S$ 中正则，故商 $B$ 完全交且 $\varpi$ 正则，作为 DVR 模平坦。纤维为零维，故 $B$ 的 $\varpi$-进与极大理想进拓扑等价；用纤维的一组有限基逐层提升，完备性使 $B$ 有限于 $A$。

**c)** 增广理想模平方是自由 $A$-模 $A^n$ 除掉各 $P_i$ 的线性部分。这正是 Jacobian 矩阵在 $\varepsilon$ 下的余核。因 $\gamma$ 有限，Smith 形给其长度为行列式的赋值。习题 9 说明 Jacobian 在 $B$ 中生成微差，习题 10(d) 又给同一赋值等于 $\eta$，所以三式相同。

**d)** 这里以及 e) 需假定 $B$ 是有限平坦 $A$-代数。若不要求有限，例如 $B=A[[X]]/(\varpi X)$，其增广余正规模长度一，且满足习题 10(a)，但 $\mathfrak a$ 在剩余域的像为零，无法选到给纤维割维的单个元素。

设满足该假定。取 $\mathfrak a$ 在线性项模 $(\mathbf X)^2$ 中的像 $L\subset A^n$。它满秩且自由（因为 $A^n/L$ 长度有限），取 $f_i^0$ 提升它的一个基。改动 $f_i^0$ 加 $(\mathbf X)\mathfrak a$ 中的元素，不改变线性项。此改动的理想在纤维 $k[[\mathbf X]]$ 上为极大理想根理想，因为 $B$ 的纤维为零维。逐次选择使新序列在纤维正则：在前面各项的商中，当前各相伴素点是正维极小点，先选一个 $t$ 属于上述改动理想并避开全部这些素点。可在充分大的 $N$ 时令 $f_i^0+t^N$ 同时避开它们（若 $f_i^0$ 在所考素点，直接用 $t$；否则在对应局部整商用 Krull 交定理）。把改动提升回 $(\mathbf X)\mathfrak a$。于是 $f_i$ 在纤维为参数正则序列，给 $B'$ 有限平坦且完全交。它与 $B$ 的线性像同为 $L$，故 $\gamma(B')=\gamma(B)$。

**e)** 由 b)–d)，$\gamma(B)=\gamma(B')=\eta(B')\ge\eta(B)$。$B'$ 局部且完全交，因而 Gorenstein；若 $B'\to B$ 有非零核，习题 10(e) 的局部版本给严格不等式。故等号迫使该映射同构，从而 $B$ 完全交；反向已在 c)。若省去平坦假设，等号未必意味着完全交：$B=A[[X]]/(\varpi X,X^2)$ 具有 $\gamma=\eta=1$，但其高度一的定义理想最少需两个生成元，所以不是完全交。

---
