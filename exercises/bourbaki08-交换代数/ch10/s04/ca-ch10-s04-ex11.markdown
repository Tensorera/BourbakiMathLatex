## 题面

**第 11 题**

设 A 为环 $\mathbf{Z}[\mathbf{X}]$，其中 $\mathbf{X} = (X_i)_{i\in I}$ 为一个有限的未定元族。设 J 为 A 的一个由单项式生成的理想。

**a)** 设 $i \in I$；设生成 J 的单项式为 $\mathrm{P}_{1}, \ldots, \mathrm{P}_{r}$ 与 $\mathrm{Q}_{1}, \ldots, \mathrm{Q}_{s}$，其中 $\mathrm{P}_{j}$ 被 $\mathrm{X}_{i}$ 整除而 $\mathrm{Q}_{k}$ 则否。证明传递子 J: $\mathrm{X}_{i}$（由满足 $\mathrm{X}_{i} \mathrm{P} \in \mathrm{J}$ 的元素 P 所组成的 A 的理想）由单项式 $\mathrm{X}_{i}^{-1} \mathrm{P}_{1}, \ldots, \mathrm{X}_{i}^{-1} \mathrm{P}_{r}$ 与 $\mathrm{Q}_{1}, \ldots, \mathrm{Q}_{s}$ 生成。

**b)** 由此推出：若 $J: X_i$ 等于 $J$ 或 $A$ 对每个 $i \in I$ 成立，则 $J$ 是变量 $X_i$（它们属于 $J$）所生成的理想。

**c)** 设 M 为一个 A-模，p 为一个整数。假设 $\operatorname{Tor}_{p}^{A}(A/J',M)$（相应地，$\operatorname{Ext}_{A}^{p}(A/J',M)$）对每个理想 $J'$（包含 J 且由某些 $X_{i}$ 生成）均为零。证明 $\operatorname{Tor}_{p}^{A}(A/J,M)$（相应地，$\operatorname{Ext}_{A}^{p}(A/J,M)$）为零（取一个理想 $J'$，它包含 J、由单项式生成、使 $\operatorname{Tor}_{p}^{A}(A/J',M) \neq 0$ 且对这些性质为极大；由正合列

$$
0 \rightarrow \mathrm{A} / (\mathrm{J} ^ {\prime}: \mathrm{X} _ {i}) \longrightarrow \mathrm{A} / \mathrm{J} ^ {\prime} \longrightarrow \mathrm{A} / (\mathrm{J} ^ {\prime} + \mathrm{AX} _ {i}) \rightarrow 0
$$

以及 b) 推出 J' 由它所包含的元素 $X_{i}$ 生成，这与假设矛盾）。

**d)** 由此推出不等式 $\mathrm{dp}_{\mathrm{A}}(\mathrm{A}/\mathrm{J}) \leqslant \mathrm{Card}(\mathrm{I})$。

**e)** 设 A 为环，$\mathbf{x} = (x_{i})_{i \in I}$ 为 A 中元素的一个有限族；假设对 I 的每个子集 I′，族 $(x_{i})_{i \in I'}$ 对 A 是完全割的。设 J 为由元素 $x^{\alpha}$ 生成的 A 的理想，其中 $\alpha$ 取遍 $N^{1}$ 的一个有限子集 F。证明不等式 dp $_{A}$(A/J) ≤ Card(I)（设 J $_{0}$ 为环 A $_{0}$ = Z[(X $_{i}$) $_{i \in I}$] 中由诸 $X^{\alpha}$（$\alpha \in F$）生成的理想；由 c) 推出 Tor $_{p}^{A_{0}}$(A $_{0}$/J $_{0}$, A) 为零，并考虑 A $_{0}$-模 A $_{0}$/J $_{0}$ 的一个长度 ≤ n 的投射分解来完成证明）。

## 解答

---
