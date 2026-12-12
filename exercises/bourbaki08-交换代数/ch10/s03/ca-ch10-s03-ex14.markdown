## 题面

**第 14 题**

设 $\mathrm{A}$ 为满足条件 (GM) 的 Noether 局部环（习题 13），M 为一个具有有限投射维数的有限生成 A-模。

**a)** 证明不等式

$$
\dim (A) \leqslant \mathrm{dp} _ {A} (M) + \dim (M) \quad \dim (A) - \operatorname{prof} (A) \leqslant \dim (M) - \operatorname{prof} (M).
$$

若此外模 M 是完满的（习题 4），则有 $\dim(A) = \mathrm{dp}_{A}(M) + \dim(M)$ （利用 § 1 的习题 15）。

**b)** 设 $\mathfrak{p} \in \mathrm{Supp}(M)$ ；若 $\mathrm{A}_{\mathfrak{p}}$ -模 $\mathrm{M}_{\mathfrak{p}}$ 是 Macaulay 的，则环 $\mathrm{A}_{\mathfrak{p}}$ 是 Macaulay 环。特别地，当 $\mathfrak{p}$ 是 $\mathrm{Supp}(M)$ 的一个极小素理想时即属此情形。

**c)** 设 $\mathbf{x} = (x_{1},\ldots ,x_{r})$ 为 $\mathfrak{m}_{\mathrm{A}}$ 中元素的一个正则序列，它生成一个具有有限投射维数的理想 J。证明序列 $\mathbf{x}$ 对 A 是完全正则的（设 $\mathfrak{p}\in V(J)$ ，并设 $\mathfrak{q}\subset \mathfrak{p}$ 为 $V(J)$ 的一个极小素理想；注意有 $\mathrm{prof}(A_{\mathfrak{p}})\geqslant \mathrm{dp}_{A_{\mathfrak{p}}}(A_{\mathfrak{p}} / J_{\mathfrak{p}})\geqslant \mathrm{dp}_{A_{\mathfrak{q}}}(A_{\mathfrak{q}} / J_{\mathfrak{q}})$ ，且有 $\mathrm{dp}_{A_{\mathfrak{q}}}(A_{\mathfrak{q}} / J_{\mathfrak{q}})\geqslant r$ （依 $b$ ）），从而最终有 $\mathrm{prof}_{\mathrm{A}}(\mathrm{J};\mathrm{A})\geqslant r$ ；借助 § 1, 第 3 节的定理 1 的推论 1，断定 $\mathbf{x}$ 是完全正则的）。

**d)** 证明每个 M-正则序列都是 A-正则的。（证明 A 的每个零化子非零的元素 a 都不是 M-正则的；为此，通过局部化化为 Supp(M) ∩ Supp(a) = $\{\mathfrak{m}_{A}\}$ 的情形；把习题 13 a) 应用于复形 $L \otimes_A A/p$（其中 L 是 M 的一个自由分解，而 p 是 a 的一个相伴素理想），证明不等式 $\operatorname{prof}(A) \leqslant \dim(A/p) \leqslant \operatorname{dp}_{A}(M)$ ，并由此推出 prof(M) = 0。）

**e)** 为使 A 是整环，必要且充分的是它含有一个投射维数 $< +\infty$ 的素理想（若 $\mathrm{dp}_{\mathrm{A}}(\mathfrak{p}) < +\infty$ ，证明 A 可等同于正则环 $\mathrm{A}_{\mathfrak{p}}$ 的一个子环）。

## 解答

设 $M$ 为非零模。

**a)** 对习题 13(c) 取 $N=A$ 得第一式，再代入 Auslander–Buchsbaum 得第二式。若完满，§1 习题 15 给 $\operatorname{pd}M+\dim M=\operatorname{grade}M+\dim M\le\dim A$，合并即等号。

**b)** (GM) 可应用于各 $A$ 的局部化及其局部代数，$M_\mathfrak p$ 投射维数有限。在该局部环用第二式，右边在 $M_\mathfrak p$ Macaulay 时为零，故局部环 Macaulay。极小支撑点的模维数零，所以自动满足。

**c)** 若按中文题面已假设 $\mathbf x$ 是 $A$-正则序列，其 Koszul 复形就在正次数无同调，故它完全割。法文原页 AC X.162 假设的是割序列（sécante），即 $\mathbf x$ 是一组参数的开头。以下证明这个更强的版本。

取 $A$ 的平衡大 Cohen–Macaulay 代数 $B$。于是 $\mathfrak m_AB\ne B$，并且 $A$ 的每个参数序列在 $B$ 上正则。设 $F_\bullet$ 为 $A/J$ 的有限极小自由分解。Buchsbaum–Eisenbud 判据给出各微分的预期秩 $r_i$，且 $r_i$ 阶子式理想 $I_i$ 为单位理想或含长 $i$ 的 $A$-正则序列。后一序列可补成一组参数，因为在局部环中模掉一个极大理想内的非零因子恰使 Krull 维数下降一。故它在 $B$ 上仍正则。基变换后大于 $r_i$ 阶的子式仍为零，而 $I_iB$ 仍为单位理想或含长 $i$ 的 $B$-正则序列。对非 Noether 环的同一无环判据适用，得到 $F_\bullet\otimes_A B$ 是 $B/JB$ 的自由分解。[平衡大 Cohen–Macaulay 代数的存在性](https://arxiv.org/pdf/1801.10006#page=6)，[Hochster 的无环判据讲义](https://sites.lsa.umich.edu/hochster/wp-content/uploads/sites/1337/2024/12/AcylcityCrit.pdf)。

令 $K_\bullet=K(\mathbf x;A)$，构造链映射 $K_\bullet\to F_\bullet$ 提升 $A/J$ 的恒等映射，逐次用 $F_\bullet$ 的正次正合即可。因 $\mathbf x$ 在 $B$ 上正则，基变换后的两个复形都是 $B/JB$ 的自由分解，所以所得链映射是链同伦等价。再模掉 $\mathfrak m_AB$，双方微分全为零，故该映射逐次为同构。由于 $B/\mathfrak m_AB$ 是剩余域上的非零代数，原链映射模 $\mathfrak m_A$ 逐次已是同构。由 Nakayama 引理及自由模秩相同，$K_\bullet\to F_\bullet$ 本身逐次是同构。故 $K_\bullet$ 在正次数无同调，$\mathbf x$ 完全割。

**d)** 设 $a$ 为 $A$ 的零因子，取 $\mathfrak q$ 为 $\operatorname{Supp}M\cap\operatorname{Supp}(0:_A a)$ 的极小点，局部化到该点。再取 $(0:_A a)$ 的一个相伴素点 $\mathfrak p$，它也是 $A$ 的相伴点。现在 $M\otimes A/\mathfrak p$ 的支撑只含闭点。因此习题 13(c) 给 $\dim(A/\mathfrak p)\le\operatorname{pd}M$，深度局部化不等式给 $\operatorname{prof}A\le\dim(A/\mathfrak p)$。由 Auslander–Buchsbaum 得 $\operatorname{prof}M=0$。此时 $a$ 属极大理想而杀掉 $M$ 的非零 socle，故在原处也不可能单射。于是每个 $M$-正则元都是 $A$-正则元。模掉一个同时正则的极大理想元素后，自由分解可基变换给商模的有限投射维数，且 (GM) 可向下用，故逐次得到极大理想中序列的断言。

**e)** 若素理想 $\mathfrak p$ 有有限投射维数，则 $M=A/\mathfrak p$ 也有。每个 $a\notin\mathfrak p$ 在 $M$ 上单射，由 d) 的单元素论证在 $A$ 上也单射，故 $A\hookrightarrow A_\mathfrak p$。后者的剩余域有有限投射维数，所以是正规局部环，特别为整环。故其子环 $A$ 整。反之整环的零理想就是所求素理想。

---
