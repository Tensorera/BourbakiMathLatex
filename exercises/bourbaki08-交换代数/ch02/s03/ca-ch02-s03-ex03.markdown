## 题面

**第 3 题** ¶

设 A 是一个局部环（不必交换，参看习题 1），m 是它的 Jacobson 根。

**(a)** 设 L 是一个自由左 A-模，$x \neq 0$ 是 L 的一个元素。设 $(e_{\iota})_{\iota \in I}$ 是 L 的一个基，对于它，x 的 $\neq 0$ 分量的个数尽可能地小；若 $x = \sum_{\iota \in I} \xi_{\iota} e_{\iota}$ ，设 J 是 $\iota \in I$ 中使 $\xi_{\iota} \neq 0$ 的元素组成的集合。证明：诸 $\xi_{\iota} (\iota \in J)$ 中任何一个都不属于 A 中由其余分量生成的右理想。

**(b)** 在 (a) 的假设与记号下，设 P、Q 是 L 的两个互补子模，且 $x \in P$ ；对每个 $\iota \in I$ ，写 $e_{\iota} = y_{\iota} + z_{\iota}$ ，其中 $y_{\iota} \in P$ ，$z_{\iota} \in Q$ 。证明：诸 $y_{\iota}$ （其中 $\iota \in J$ ）与诸 $e_{\iota}$ （其中 $\iota \notin J$ ）构成的族是 L 的一个基。（利用 (a) 证明：若 $z_{\kappa} = \sum_{\iota \in I} \zeta_{\kappa_{\iota}} e_{\iota}$ ，则分量 $\zeta_{\kappa_{\iota}}$ （其中 $\kappa \in J$ 且 $\iota \in J$ ）必属于 m，并利用命题 4 的推论 2。）由此推出：存在 P 的一个自由子模，它包含 x 且是 P 的直因子。

**(c)** 证明每个投射 A-模 P 都是自由的（利用 Kaplansky 定理（《代数》第 II 章 § 2 习题 4），归结到 P 由可数多个元素生成的情形，并对该情形应用 (b)）。

**(d)** 给出一个局部环 A 和一个平坦 A-模 M 的例子，使 M 不是自由的且满足 mM = M（取 $A = \mathbf{Z}_{(p)}$ ）。*（在第 III 章 § 3 中，我们将给出 Noether 局部环 A 上的非自由忠实平坦 A-模的例子。）*

**(e)** 设 A 是一个局部环，M 是一个有限生成平坦 A-模。证明 M 是自由 A-模（利用第 I 章 § 2 习题 23 (e)）。

## 解答

**(a)** 若某个 $\xi_i=\sum_{j\in J\setminus\{i\}}\xi_j a_j$，将基中的 $e_j$（$j\ne i$）换成 $e_j+a_j e_i$（取有限多个非零改动），保留 $e_i$，仍为基。此时 $x$ 只使用 $j\ne i$ 的向量，与其支撑极小性矛盾。

**(b)** 从 $x\in P$ 得 $\sum_{\kappa\in J}\xi_\kappa z_\kappa=0$。对任意坐标 $\iota$，若某个 $\zeta_{\kappa\iota}$ 为单位，则方程 $\sum_{\kappa\in J}\xi_\kappa\zeta_{\kappa\iota}=0$ 可右乘其逆，得到 (a) 排除的表示。因此这些系数都在 $\mathfrak m$ 中，尤其在有限方块 $J\times J$ 上如此。把 $e_\kappa$ 换成 $y_\kappa=e_\kappa-z_\kappa$（$\kappa\in J$）的变换，在商掉由其余 $e_\iota$ 生成的子模后，是模 $\mathfrak m$ 为恒等的有限方阵，故在局部环上可逆（有限秩 Nakayama 或有限方阵的单位判准）。变换又在保留的子模上为恒等，故整个变换可逆。这给出所述基。诸 $y_\kappa$ 的自由张成 $L_0$ 在 $P$ 中包含 $x$，且是 $L$ 的直因子，所以由 $L=L_0\oplus L_1$ 限制得 $P=L_0\oplus(P\cap L_1)$。

**(c)** 按 Kaplansky 定理把投射模写成可数生成投射模的直和。对一个可数生成的 $P$，取一列生成元。嵌入某自由模作直因子，第一个生成元按 (b) 放入一个有限秩自由直因子。随后将下一个生成元投影到余下的投射直因子，再对它使用 (b)，并依次进行（若投影为零则跳过）。所得自由直因子的和是直和，且每个生成元在某个有限阶段已被包含，故其并的和等于 $P$。所以 $P$ 自由。

**(d)** 取 $A=\mathbb Z_{(p)}$、$M=\mathbb Q$，这是局部化，故平坦。$p\mathbb Q=\mathbb Q$，但非零自由 $A$-模模 $p$ 后仍为非零向量空间，故它不自由。

**(e)** 由第 I 章 §2 练习 23(e)，有限生成平坦模若模包含于 Jacobson 根的双边理想后是自由的，则原模自由。在这里取该理想为 $\mathfrak m$，$M/\mathfrak m M$ 是除环上的有限维向量空间，故应用此结论。

---
